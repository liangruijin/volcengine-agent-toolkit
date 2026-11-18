---
name: volcengine-nlb
description: >-
  火山引擎网络型负载均衡（NLB）配置和排查。用户提到 NLB 托管安全组、用户安全组、
  指定来源 IP 才能访问 TCP 监听端口、拦截后 VIP 不通或 ICMP 探测异常，查询 TLS 监听器绑定的证书、
  到期时间或证书中心元数据，或者想通过 nlb-、lsn-、rsp-、secp-、tls_cipher_policy_ 等 ID
  判断资源类型、归属或确认 TLS 监听器绑定的安全策略时使用。
license: MIT
---

# 火山引擎网络型负载均衡（NLB）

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
