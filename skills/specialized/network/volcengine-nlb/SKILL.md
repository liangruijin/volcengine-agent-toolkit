---
name: volcengine-nlb
description: >-
  火山引擎网络型负载均衡（NLB）配置和排查。用户要判断 NLB 实例是否托管、识别创建方云服务、
  排查后端服务器健康检查失败，或提到 NLB 托管安全组、用户安全组、TCP 来源 IP 白名单、
  VIP 不通或 ICMP 探测异常、TLS 监听器证书与有效期，以及通过 nlb-、lsn-、rsp-、secp-、
  tls_cipher_policy_ 等 ID 判断资源类型、归属或确认监听器绑定的安全策略时使用。
license: MIT
---

# 火山引擎网络型负载均衡（NLB）

## 判断 NLB 实例是否托管

托管 NLB 由其他火山引擎云服务创建，在 NLB 控制台仅支持查看。通过系统标签确认创建方，并到所属云服务侧管理配置。以下查询使用服务标识 `clb` 和 API 版本 `2020-04-01`。

1. 调用 `DescribeNetworkLoadBalancerAttributes`，传入 `LoadBalancerId`，检查 `Result.Tags[]` 中的 `Key`。存在 `sys:<服务名>:ServiceManaged` 即可确认该 NLB 实例为托管实例，标签键中的 `<服务名>` 是创建方云服务的标识。
2. 也可调用 `ListTagsForNLBResources`，指定 `ResourceType=nlb`、`ResourceIds.1=<NLB 实例 ID>`、`TagType=system`，在返回的 `ResourceTags[].TagKey` 中查找同一格式的标签。结果分页时继续读取 `NextToken`，直至查到该标签或查完。
3. 若详情未显示该标签，先用系统标签查询和所属服务的创建记录核对。VKE Service 可以新建 NLB，也可以关联已有实例，单凭关联关系无法确认托管归属。`ManagedSecurityGroupId` 表示关联的托管安全组，普通 NLB 也会自动关联此类安全组。

[什么是网络型负载均衡](https://docs.volcengine.com/docs/load-balancer/what-is-network-load-balancer?lang=zh) · [NLB 实例详情 API](https://docs.volcengine.com/docs/load-balancer/describe-network-load-balancer-attributes-viewing-the-details-of-nl-binstances?lang=zh) · [查询 NLB 系统标签](https://docs.volcengine.com/docs/LoadBalancer/ListTagsForNLBResources-Queryingthequalifiedtaginformation?lang=zh) · [VKE 创建和对接 NLB](https://docs.volcengine.com/docs/vke/configuring-an-nlb-service-using-annotations?lang=zh)

## 排查后端服务器健康检查失败

1. 在 NLB 控制台查看目标监听器的健康状态，或用 `ListenerId` 调用 `DescribeNLBListenerHealth`。有异常时记录服务器组和异常后端的 IP、端口、可用区及发生时间。`Error` 表示存在异常后端。`NoTarget` 时检查是否已添加后端，并在关闭跨可用区转发时核对可用区是否匹配。`Disabled` 时检查服务器组健康检查开关和关联实例状态。
2. 在服务器组详情中确认健康检查协议、端口、超时、间隔和阈值，区分使用后端端口和单独指定的健康检查端口。TCP 用 `ss -lntp` 确认服务监听地址，再从网络可达的机器用 `nc -vz <后端IP> <健康检查端口>` 测试。HTTP 用 `curl` 按实际配置复现 GET 或 HEAD、Host 和路径，核对状态码及响应耗时。UDP 用 `ss -lnup` 确认监听，检查实际配置的自定义请求和响应，以及 UDP、ICMP 或 ICMPv6 报文。
3. 后端健康检查流量来自 NLB 的 Local IP（LIP）。用 `DescribeNetworkLoadBalancerAttributes` 查看 `ZoneMappings[].Ipv4LocalAddresses` 和适用时的 `Ipv6LocalAddresses`。核对后端网卡安全组和主机防火墙是否放行相关 LIP 或子网网段、探测协议和端口。跨子网且配置了网络 ACL 时，分别检查探测和回包规则。跨 VPC、云下 IDC 或辅助网卡场景还需核对回到 LIP 的路由。
4. 在后端按 LIP 和探测端口抓包，覆盖多个探测周期。没有收到探测时，检查入向安全策略、路由和探测目标配置。收到 TCP SYN 但没有回 SYN-ACK 时，检查监听地址、端口和主机防火墙。后端已按时回包仍判异常时，核对回程和其他 LIP 的探测结果。调整后按配置等待达到连续健康阈值，再查询后端状态。
5. 若由 VKE 创建并托管，检查对应 Service 的健康检查 Annotation、事件和 EndpointSlice，按服务器组中实际登记的 Node 或 Pod 地址复测。需要调整探测配置时，从 VKE Service 侧更新。

[查询后端健康状态](https://docs.volcengine.com/docs/load-balancer/describe-nlb-listener-health-viewing-the-back-end-server-health-status?lang=zh) · [NLB 健康检查原理](https://docs.volcengine.com/docs/LoadBalancer/Healthcheckoverview-1?lang=zh) · [健康检查异常排查指导](https://docs.volcengine.com/docs/load-balancer/health-check-exception-troubleshooting-guide-1?lang=zh) · [后端安全组和网络 ACL](https://docs.volcengine.com/docs/load-balancer/configure-security-groups-and-network-ac-lforbackend-servers?lang=zh) · [VKE NLB 健康检查配置](https://docs.volcengine.com/docs/vke/configuring-an-nlb-service-using-annotations?lang=zh)

## 配置用户安全组的 TCP 白名单

1. 在 NLB 实例详情的「安全组」页签核对已关联的安全组，或读取 `DescribeNetworkLoadBalancerAttributes` 返回的 `ManagedSecurityGroupId` 和 `SecurityGroupIds`。系统自动关联并维护托管安全组。托管安全组全放通时，在目标 NLB 绑定的用户安全组（非托管安全组）配置访问限制。核对用户安全组是否与其他资源共用，以及关联规则中是否存在会抢先匹配的允许或拒绝。
2. 确认 NLB 实际看到的客户端源地址、监听协议、端口和地址族。为目标 TCP 端口设计一条全来源拒绝兜底，再配一条优先级更高的指定来源允许。优先级数值越小越先匹配。同优先级的拒绝规则优先。只添加允许规则时，其他来源仍可能被放通。
3. 例如仅允许 `203.0.113.10` 访问 TCP 443，使用下表的入方向规则。分步配置时，先让高优先级允许规则生效，再加拒绝兜底，避免规则下发期间中断白名单流量。双栈实例需要同时限制 IPv6 时，为 IPv6 单独设置 `::/0` 拒绝和对应的 `/128` 或业务网段允许。

   | 优先级 | 策略 | 协议 | 目的端口 | 源地址 |
   | --- | --- | --- | --- | --- |
   | 1 | 允许 | TCP | 443 | `203.0.113.10/32` |
   | 100 | 拒绝 | TCP | 443 | `0.0.0.0/0` |

4. 保留系统对 NLB 私网 VIP 的可用性探测。确认入方向允许来自 `100.64.0.0/10` 的 ICMP。双栈实例还需要允许来自 `fd00:64::/32` 的 ICMPv6。将白名单的拒绝兜底限定为 TCP，避免用 `ALL` 或 ICMP 拒绝规则拦住系统探测。探测被阻断时，VIP 可能被标为不健康，导致访问异常。VIP 探测与服务器组对后端的健康检查分别查看。
5. 变更后分别从允许和未允许的来源建立新的 TCP 连接，验证能否访问目标端口，同时检查各可用区的 VIP 健康状态（`ZoneMappings[].Ipv4HcStatus` 和适用时的 `Ipv6HcStatus`）。若仍无法访问，分别核对 NLB 子网网络 ACL、后端安全组和后端健康状态。

[管理关联安全组](https://docs.volcengine.com/docs/load-balancer/managing-the-associated-security-group?lang=zh) · [配置 NLB 安全组与网络 ACL](https://docs.volcengine.com/docs/load-balancer/configuring-the-security-group-and-network-ac-lfor-nlb?lang=zh) · [NLB 实例常见问题](https://docs.volcengine.com/docs/load-balancer/nlbinstance?lang=zh)

## 查询 TLS 证书并保护私钥

1. 查询监听器绑定时，用 `DescribeNLBListenerAttributes` 获取默认证书的 `CertificateSource` 和 `CertificateId` 或 `PCACertificateId`。用 `DescribeNLBListenerCertificates` 按 `ListenerId` 查关联的服务器证书及默认标记。
2. 根据证书来源查询证书中心。SSL 证书用 `CertificateGetInstanceList`（`certificate_service`，`2024-10-01`），在 POST 请求体的 `InstanceIds` 数组传入目标证书 ID。私有 CA 叶证书用 `GetLeafInstance`（`pca`，`2025-10-01`），传入 `InstanceId`。只查询证书信息时，选择列表或详情接口，避免调用下载或导出接口。
3. 调用前核对响应结构。优先选择仅返回元数据的接口。可能含密钥的响应须在进入工具回显前按白名单投影，仅保留任务需要的 ID、域名、签发者、有效期和状态等字段。SSL 列表可从 `Result.Instances[]` 选取 `InstanceId`、`CommonName`、`San`、`Issuer`、`NotBefore`、`NotAfter` 和 `Status`。私有证书字段以当前接口契约为准。
4. 私钥字段（如 `PrivateKey`、`EncryptPrivateKey`）、任何私钥 PEM 内容和可能包含私钥的归档字段（如 `TarballBytes`）都不可进入对话、调试日志、工具输出或落盘文件。关闭请求和响应体的调试回显，错误时只输出错误码和请求 ID 等已确认的安全字段。如果无法确认响应结构或无法在回显前过滤，改用证书中心控制台的元数据视图。

[NLB 监听器详情](https://docs.volcengine.com/docs/LoadBalancer/DescribeNLBListenerAttributes-Viewingthelistenerdetails?lang=zh) · [查询监听器的关联证书](https://docs.volcengine.com/docs/LoadBalancer/DescribeNLBListenerCertificates-QueryingthecertificateinformationforaspecifiedTLSlistener?lang=zh) · [SSL 证书实例列表](https://docs.volcengine.com/docs/certificate-center/certificate-get-instance-list-getting-the-certificate-instance-list?lang=zh) · [证书中心 API 概览](https://docs.volcengine.com/docs/CertificateCenter/APIoverview?lang=zh)

## 按资源 ID 判断类型和归属

先根据前缀选择对应的只读查询，再在资源所在的账号和地域核对返回的精确 ID。NLB 的以下 OpenAPI 使用服务标识 `clb`，版本为 `2020-04-01`。

| ID 示例 | 资源类型 | 查询方式 |
| --- | --- | --- |
| `nlb-<id>` | NLB 实例 | `DescribeNetworkLoadBalancerAttributes` 传 `LoadBalancerId`，核对实例名称和状态。 |
| `lsn-<id>` | 监听器 | `DescribeNLBListeners` 传 `ListenerIds.1`。已知父实例时同时传 `LoadBalancerId`。核对返回的 `ListenerId`、`LoadBalancerId` 和 `ServerGroupId`。 |
| `rsp-<id>` | 后端服务器组 | `DescribeNLBServerGroups` 传 `ServerGroupIds.1`，核对 `ServerGroupId` 和 `RelatedLoadBalancerIds`。服务器组可以尚未绑定实例，也可以关联多个实例。 |
| `secp-<id>` | TLS 自定义安全策略 | `DescribeNLBSecurityPolicies` 传 `SecurityPolicyIds.1`，核对 `SecurityPolicyId`，并通过 `RelatedListenerIds` 查看关联的监听器。 |
| `tls_cipher_policy_<name>` | TLS 系统预置安全策略 | `DescribeNLBSystemSecurityPolicies` 传 `SecurityPolicyIds.1`，核对返回的 `SecurityPolicyId`。 |

`DescribeNLBListenerAttributes` 传 `ListenerId`，用返回的 `SecurityPolicyId` 确认该 TLS 监听器实际绑定的策略。若返回 `SecurityPolicyType`，`custom` 对应自定义策略，`system` 对应系统预置策略。

`lsn-` 和 `rsp-` 可出现在其他负载均衡产品中，须通过 NLB 查询结果确认归属。`sg-` 是安全组 ID，须和实例详情中的托管、非托管安全组字段核对。`cert-` 或 `pca_leaf_` 指向证书中心资源，须和监听器上的证书关联核对。若给出的是后端 ECS、网卡或 IP，按已知服务器组查询 `DescribeNLBServerGroupAttributes` 并核对 `Servers`。只有 VIP 地址时，核对实例详情的 `ZoneMappings` 地址。查询无匹配时先核对账号、地域、权限和 ID 的完整性，再报告能确认的范围。

[查询 NLB 实例详情](https://docs.volcengine.com/docs/load-balancer/describe-network-load-balancer-attributes-viewing-the-details-of-nl-binstances?lang=zh) · [查询 NLB 监听器](https://docs.volcengine.com/docs/LoadBalancer/DescribeNLBListeners-Queryingthequalifiedlisteners?lang=zh) · [查询 NLB 后端服务器组](https://docs.volcengine.com/docs/LoadBalancer/DescribeNLBServerGroups-Queryingthequalifiedservergroups?lang=zh) · [查看服务器组详情](https://docs.volcengine.com/docs/load-balancer/describe-nlb-server-group-attributes-viewing-the-server-group-details?lang=zh)

[查看 TLS 监听器详情](https://docs.volcengine.com/docs/load-balancer/describe-nlb-listener-attributes-viewing-the-listener-details?lang=zh) · [查询自定义安全策略](https://docs.volcengine.com/docs/load-balancer/describe-nlb-security-policies-queryingthequalified-tls-custom-security-policy?lang=zh) · [查询系统预置安全策略](https://docs.volcengine.com/docs/load-balancer/describe-nlb-system-security-policies-queryingthe-tls-system-security-policy?lang=zh)
