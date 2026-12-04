# TrustAsia — 独立证书的 ACME 签发

英文原文：[TrustAsia.md](TrustAsia.md)

TrustAsia 运营测试 MTC CA。本文是签发报告。存储、字节保留和安装见 [CertLocker 报告](certlocker.zh-CN.md)。仓库索引是 [README](README.zh-CN.md)。

![TrustAsia](images/trustasia-logo.png)

## 1. 实现与测试范围

| 项目 | 详情 |
| --- | --- |
| 角色 | 互操作测试环境的 ACME 服务器和 MTC CA |
| ACME 目录 | `https://acme.mtc-staging.trustasia.com/acme/v2/directory` |
| ACME 目录和 profile 页面的观察日期 | 2026 年 11 月 18 日 |
| 客户端互操作运行 | 2026 年 8 月，与 [CertLocker](certlocker.zh-CN.md) 一起，对应域名 `mtc.certlocker.dev`，profile 名称 `mtc-47d-07` |
| 对应 MTC Draft 版本 | [draft-ietf-plants-merkle-tree-certs-08](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-08.html)（2026 年 11 月 1 日） |
| 对应 ACME Draft 版本 | [draft-ietf-acme-profiles](https://datatracker.ietf.org/doc/draft-ietf-acme-profiles/) |
| 目标草案 | [draft-elkins-plants-enterprise-mtc-deployment-01](https://datatracker.ietf.org/doc/html/draft-elkins-plants-enterprise-mtc-deployment-01) 的第 5.1 节、第 5.3.11.3 节，以及第 11 节测试 1 的签发一半 |

针对不同版本的两次测试：

- 2026 年 7 月 18 日，TrustAsia 对照 [draft-ietf-plants-merkle-tree-certs-05](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) 部署了测试环境。相关内容也出现在 PQWS 研讨会 [slides-pqws-s26-00](https://www.ietf.org/slides/slides-pqws-s26-00.pdf) 中。
- 2026 年 11 月 18 日获取的公开演示 [mtcdemo.trustasia.cn](https://mtcdemo.trustasia.cn/) 说明，该 MTC CA 实现的是第 07 版草案的 MTC 证书部署。

因此，8 月的 CertLocker 订单获取的是 TrustAsia 根据第 05 版草案实现的 MTC CA 所签发的证书，其 profile 名称为 `mtc-47d`。第 7 节中的目录文档是 2026 年 11 月 18 日的服务器，这是根据 07 版本草案实现的更新后的服务。

第 5.3.11.3 节：**已测试的互操作性仅限测试环境**。测试 MTC CA 和 TrustAsia Mirror 列在 Chrome 抗量子测试根计划中，状态为 `UNTRUSTED_VALIDATION_ONLY`。就第 5.3.11.3 节而言，正式生产部署有待依赖方默认分发这些信任锚，并有待围绕支持这些信任锚的客户端。

TrustAsia 还维护一个支持 MTC 的 acme.sh：[`trustasia-com/acme.sh`，分支 `feat/mtc-certificate-support`](https://github.com/trustasia-com/acme.sh/tree/feat/mtc-certificate-support)。该客户端独立于 CertLocker。8 月的结果是针对同一测试环境的另一个独立的 ACME 客户端。

## 2. 测试 CA 签发了什么

该服务有两个测试 CA issuance logs。子树共签与地标分配都发生在日志追加之后，如 MTC 草案第 6.3 节所述。同一日志条目的地标相对证书和 Landmark 一同产生，并从同一个 ACME 订单提供，如第 9.2 节所述。

profile 页面给出产品区别：

| profile | 有效期 | 吊销 | CA 与共签方算法 |
| --- | --- | --- | --- |
| `mtc-7d`，以及草案第 07 版名称 `mtc-7d-07` | 7 天 | 豁免 | ML-DSA-44 |
| `mtc-47d`，以及草案第 07 版名称 `mtc-47d-07` | 47 天 | 必需 | ML-DSA-44 |

Profile 页面上的 Algorithm 一行指定的是 CA cosigner 与 mirroring cosigner（镜像联署方）的签名算法。具体的终端实体公钥算法属于每张已签发证书的属性，会在添加示例 PEM 时随该 PEM 一同记录。

以下列出测试环境的 CA、签发日志和镜像共签方标识符。不同类型的标识符用于不同配置和协议操作：

| 实体 | OID |
| --- | --- |
| 7 天 CA ID | `1.3.6.1.4.1.44494.3.1.3` |
| 47 天 CA ID | `1.3.6.1.4.1.44494.3.1.4` |
| 7 天 Log ID | `1.3.6.1.4.1.44494.3.1.3.0.1` |
| 47 天 Log ID | `1.3.6.1.4.1.44494.3.1.4.0.1` |
| Mirror Cosigner ID | `1.3.6.1.4.1.44494.3.2.1` |

如 PQWS 笔记所述，独立证书需要两个签名。因此，独立证书除 TrustAsia 镜像之外还带有一个外部共签 Geomys。

## 3. 支持 MTC 证书，ACME 改变了什么

### 未变化的 ACME 流程

账户注册、订单创建、授权、挑战、最终确认、订单的 `certificate` URL、吊销和密钥更换，都是 RFC 8555 资源。目录还公布 `renewalInfo`（[RFC 9773](https://www.rfc-editor.org/rfc/rfc9773)）。续期调度是后续测试；此处记录目录已公布该端点以供客户端参考，它不属于 8 月的签发结果。

2026 年 11 月 18 日获取的目录 `meta` 对象包含 `termsOfService`、`website`、`caaIdentities`（`trustasia.com`）和 `profiles`。它不包含 `externalAccountRequired`。

还存在一个额外的目录字段。它的值是 Let's Encrypt 关于随机目录条目的讨论：`https://community.letsencrypt.org/t/adding-random-entries-to-the-directory/33417`。要求严格校验字段集合的客户端会在这台服务器上失败。忽略未知目录成员的客户端可以互操作。该成员名称不是稳定的 API。

### 变化的 ACME 流程

客户端通过把 `newOrder` 上的 `profile` 设为目录当前公告的名称来请求 MTC CA。profile 页面说明，未知或不兼容的字段活值会产生 `invalidProfile`。

本环境实现的服务器行为遵循 MTC 草案第 9.2 节：

1. 独立证书就绪时，订单变为 `valid`。订单的 `certificate` URL 提供该独立证书。
2. 独立证书响应携带一个指向地标相对证书的 `acme-optional-alternate` 链接。
3. 在下一个地标生成之前，该 URL 以 HTTP 202 和 `Retry-After` 响应。
4. 地标生成之后，同一 URL 提供地标相对证书。
5. 支持 MTC 的客户端发送 `Accept: application/pem-certificate-chain-with-properties`，并收到 `CertificatePropertyList`，其中包含独立证书和地标相对证书的信任锚标识符。

8 月的 CertLocker 订单获取了独立证书，随后又获取了地标相对证书。该结果符合这一形态。那次运行获取的 `Link` 头和 `CertificatePropertyList` 尚未进入本仓库，因此本文不引用那些内容。下面的目录和 profile 已经获取并加以引用。

### profile 名称带有修订

profile 页面记录四个名称：

- `mtc-7d` 和 `mtc-47d`，不带草案后缀的名称。
- `mtc-7d-07` 和 `mtc-47d-07`，被描述为草案第 07 版的 profile，各自有自己的 CA 和日志。

该页面还说明过渡规则：保留的 profile 继续为已接受的订单和证书提供服务，新订单只使用公告的 profile。

2026 年 11 月 18 日，目录只公告：

```text
mtc-7d-07
mtc-47d-07
```

8 月的互操作选择了 `mtc-47d`。仍在新订单上发送 `mtc-47d` 的客户端会收到 `invalidProfile`。想要同一种 47 天产品的客户端应发送 `mtc-47d-07`，并以目录公布的内容为准，而不是跟随缓存的名称。

## 4. 服务器返回的内容

两种证书都是 X.509 证书，其证明是 MTC 证明，如 MTC 草案第 6.2 节所述。

| 证书类型 | 何时提供 | 携带什么 |
| --- | --- | --- |
| 独立证书 | 订单变为 `valid` 之后的订单 `certificate` URL | 指向已共签子树的包含证明，以及依赖方接受该子树所需的共签。第 6.3 节。 |
| 地标相对证书 | 地标分配之后的 `acme-optional-alternate` URL | 指向地标子树的包含证明。共签被省略，因为依赖方已经持有该地标的相关信息。第 6.4 节。 |

独立证书是部署草案第 5.1 节要求客户端取回的完整证书。地标相对证书是同一次签发的第二种证书，在同一订单上返回。它更小，但是尚未持有该地标相关信息的依赖方无法验证。

服务器当前的 profile 页面把 7 天和 47 天的草案第 07 版 profile 都描述为各有自己的 CA 和日志。在 `mtc-47d` 下签发的证书和在 `mtc-47d-07` 下签发的证书，不是来自同一条日志的可互换工件。客户端与证书资产库应将 profile 名称与证书原始数据一并存储。

## 5. 演示环境上的 TLS 握手

ACME 服务返回证书。[mtcdemo.trustasia.cn](https://mtcdemo.trustasia.cn/) 在 TLS 层处理默克尔树证书。

该演示环境为一个域名持有三种证书：一条传统 X.509 链、一张独立证书 和 一张地标相对证书。每次 TLS 1.3 握手，它读取 ClientHello 中的 `trust_anchors` 并选择其中一种，如 MTC 草案第 8 节所述：

| ClientHello | 服务器发送的证书 |
| --- | --- |
| 包含本证书的地标标识符或地标组 | 地标相对证书 |
| 包含匹配的 MTC CA，但没有可用的地标 | 独立证书 |
| 没有匹配的 MTC CA，或省略 `trust_anchors` 的 ClientHello | 传统 X.509 链 |

CertLocker 的应用 Trust 可以和演示环境进行握手。当 Trust 支持 MTC 是，演示环境返回 MTC 证书。该行为见 [CertLocker 报告](certlocker.zh-CN.md)。

2026 年 9 月 3 日，带有 MTC 测试标志和 `cosigners.json` 2.0.6 的 Chrome Canary 155.0.8039.0，在该环境上验证了一张带有 Geomys 共签的独立证书，以及一张地标相对证书。

## 6. 互操作发现

| 发现 | 实现者应如何做 |
| --- | --- |
| profile 标识符增加了后缀。8 月的证书是通过 `mtc-47d` 签发的。新订单需要 `mtc-47d-07` 或 `mtc-7d-07`。 | 新的订单在遇到 `invalidProfile` 时需要修改 profile，使用`mtc-47d-07` 或 `mtc-7d-07`。 |
| 已公布 `renewalInfo`。 | ARI 与地标取回分开实现。`acme-optional-alternate` 上的 `Retry-After` 是当前订单第二张证书的延迟。`renewalInfo` 是下一笔订单的续期窗口。 |
| 7 天证书和 47 天证书在吊销、有效期、CA 和日志上不同。 | 把 profile 和 CA ID 与证书一起存储。7 天证书属于免于吊销的类别。47 天证书属于携带吊销信息的类别。 |
| 草案第 07 版的 profile 与较早版本的 CA 和日志名称不同。 | 为较早版本的测试 CA 配置的信任锚不会自动覆盖 `mtc-47d-07`。应在已签发证书中确认 CA ID。 |
| 地标相对证书晚于独立证书 | 独立证书就绪时把订单置为 `valid`。把地标作为可选替代证书提供。该 URL 上的 HTTP 202 是规定的等待状态。 |

## 7. 可复现的服务器证据

2026 年 11 月 18 日以未认证的 `GET` 收集。编写本说明时未创建账户。

### 目录

`GET https://acme.mtc-staging.trustasia.com/acme/v2/directory`

响应 `200`，`content-type: application/json`。部分目录字段已省略；它的值是第 3 节引用的 URL。其余每个字段均按返回原样列出：

```json
{
  "newNonce": "https://acme.mtc-staging.trustasia.com/acme/v2/new-nonce",
  "newAccount": "https://acme.mtc-staging.trustasia.com/acme/v2/new-account",
  "newOrder": "https://acme.mtc-staging.trustasia.com/acme/v2/new-order",
  "revokeCert": "https://acme.mtc-staging.trustasia.com/acme/v2/revoke-cert",
  "keyChange": "https://acme.mtc-staging.trustasia.com/acme/v2/key-change",
  "renewalInfo": "https://acme.mtc-staging.trustasia.com/acme/v2/renewal-info",
  "meta": {
    "termsOfService": "https://repository.trustasia.com/repo/sa/TrustAsia-SA_EN_V1.2.3.pdf",
    "website": "https://acme.mtc-staging.trustasia.com/",
    "caaIdentities": ["trustasia.com"],
    "profiles": {
      "mtc-7d-07": "https://acme.mtc-staging.trustasia.com/acme/v2/profiles#mtc-7d-07",
      "mtc-47d-07": "https://acme.mtc-staging.trustasia.com/acme/v2/profiles#mtc-47d-07"
    }
  }
}
```

### profile 文档

`GET https://acme.mtc-staging.trustasia.com/acme/v2/profiles` 返回 `text/html`，描述 `mtc-7d`、`mtc-47d`、`mtc-7d-07` 和 `mtc-47d-07`，并说明新订单跟随目录。

该页对 `newOrder` 的图示使用了当前目录不再公告的名称：

```json
{
  "profile": "mtc-7d",
  "identifiers": [{"type": "dns", "value": "www.example.org"}]
}
```

针对 2026 年 11 月 18 日所观察目录的新订单，使用一个已公布的名称：

```json
{
  "profile": "mtc-47d-07",
  "identifiers": [{"type": "dns", "value": "www.example.org"}]
}
```

`www.example.org` 是文档标识符。它不是 8 月运行所用的名称。8 月的名称是 `mtc.certlocker.dev`，`"profile": "mtc-47d"`。

### 重复服务器观察的步骤

1. `GET` 目录 URL。记录 `meta.profiles` 和日期。
2. `GET` `meta.profiles` 所链接的 profile URL。记录有效期、吊销类别，以及 HTML 仍在记录哪些名称。
3. 把公告集合与任何从较早订单保存的 profile 名称相比较。
4. 要重复签发，注册账户，用一个已公告的 profile 创建订单，为测试者所控制的名称完成质询，并最终化。保存订单 URL、包含 `Link` 头的 `certificate` 响应、`acme-optional-alternate` URL 的第一次响应，以及最终的地标响应。在提交到本仓库之前，去掉账户密钥和订户联系数据。

### 本签发报告的已知限制

- 所引用的服务器文档来自 2026 年 11 月 18 日。8 月的证书在 `mtc-47d` 下签发，当时目录尚未缩减为 `-07` 名称。
- 经过脱敏的独立证书、它的 `Link` 头、HTTP 202 地标响应，以及地标相对证书，尚未进入本仓库。
- 终端实体密钥算法、证明长度和共签方集合需要那份 PEM。此处不作推断。
- 演示主机上的握手选择见第 5 节。ARI 续期、吊销和故障恢复仍是进一步测试。
- 测试环境的联系方式是 `mtc@trustasia.com`。

## 8. 参考文献

- MTC 草案：<https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/>
- 第 9.2 节，ACME：<https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-08.html#section-9.2>
- 第 5.1 节，CA 标识符：<https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-08.html#section-5.1>
- ACME profiles：<https://datatracker.ietf.org/doc/draft-ietf-acme-profiles/>
- 部署草案，第 5.1 节、第 5.3.11.3 节和第 11 节：<https://datatracker.ietf.org/doc/html/draft-elkins-plants-enterprise-mtc-deployment-01>
- 预发目录：<https://acme.mtc-staging.trustasia.com/acme/v2/directory>
- profile 页面：<https://acme.mtc-staging.trustasia.com/acme/v2/profiles>
- 演示：<https://mtcdemo.trustasia.cn/>
