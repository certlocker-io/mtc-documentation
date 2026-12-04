# 独立 MTC 的 ACME 互操作性

英文原文：[README.md](README.md)

本文记录通过 ACME 签发和获取独立默克尔树证书（Merkle Tree Certificate，MTC），以及存储和安装独立证书与后续地标相对证书的实现证据。

本仓库是 [TrustAsia](TrustAsia.zh-CN.md)（签发）与 [CertLocker](certlocker.zh-CN.md)（存储与安装）的联合说明。

本文假定读者已了解 ACME（[RFC 8555](https://www.rfc-editor.org/rfc/rfc8555)）以及 PLANTS 默克尔树证书相关工作。

## 规范

| 文档 | 在本报告中的作用 |
| --- | --- |
| [draft-ietf-plants-merkle-tree-certs-08](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) | 核心协议规范。ACME 签发及 `acme-optional-alternate` 获取方式见第 9 节；CA 标识符见第 5.1 节；独立证书与地标相对证书的构造见第 6.3 节和第 6.4 节。 |
| [draft-ietf-acme-profiles](https://datatracker.ietf.org/doc/draft-ietf-acme-profiles/) | 客户端如何在 `newOrder` 请求中指定所申请的 MTC 证书。 |
| [draft-elkins-plants-enterprise-mtc-deployment-01](https://datatracker.ietf.org/doc/html/draft-elkins-plants-enterprise-mtc-deployment-01) | 提出本实现证据要求的部署草案。 |

以下结果为该部署草案中下列部分提供实现证据：

- [第 5.1 节](https://datatracker.ietf.org/doc/html/draft-elkins-plants-enterprise-mtc-deployment-01#section-5.1)：完整独立证书的签发与获取，以及证书管理器对该证书的留存。
- [第 5.3.11.3 节](https://datatracker.ietf.org/doc/html/draft-elkins-plants-enterprise-mtc-deployment-01#section-5.3.11.3)：由实际执行测试的各方提供的厂商测试结果，包含明确的支持级别、版本及依赖项。
- [第 11 节](https://datatracker.ietf.org/doc/html/draft-elkins-plants-enterprise-mtc-deployment-01#section-11)测试 1 中的签发与获取部分：向兼容的 CA 申请一张独立证书，并在证书管理器中完整保存证书原始字节与元数据。

## 报告

| 参与方 | 范围 | 报告 |
| --- | --- | --- |
| [![TrustAsia](images/trustasia-logo.png)](TrustAsia.zh-CN.md) | ACME 服务器、签发日志、共签、独立证书以及后续的地标相对证书。联系方式：[mtc@trustasia.com](mailto:mtc@trustasia.com) | [TrustAsia.zh-CN.md](TrustAsia.zh-CN.md) |
| [![CertLocker](images/certlocker-logo.svg)](certlocker.zh-CN.md) | Profile 选择、证书获取、原始字节留存、成对关联记录以及两张证书的安装。联系方式：[mtc@certlocker.io](mailto:mtc@certlocker.io) | [certlocker.zh-CN.md](certlocker.zh-CN.md) |

## 实测验证内容

2026 年 8 月，CertLocker 通过 TrustAsia 的 MTC 测试 CA（staging），使用 profile 名称 `mtc-47d`，为域名 `mtc.certlocker.dev` 完成了一笔 ACME 订单。该工作流先记录了独立证书，经过等待后又记录了地标相对证书，并将两条记录关联起来。此次实测属于测试环境的互操作性结果。这些测试 CA 已列入 Chrome 抗量子根计划，状态为 `UNTRUSTED_VALIDATION_ONLY`。

2026 年 11 月 18 日，同一测试目录为新订单公布的 profile 为 `mtc-7d-07` 和 `mtc-47d-07`。8 月使用的 profile 名称仍为已受理的订单保留。详细信息及目录文档见 TrustAsia 报告。

[mtcdemo.trustasia.cn](https://mtcdemo.trustasia.cn/) 在 TLS 层处理默克尔树证书。该服务器持有一张传统证书、一张独立证书 和一张地标相对证书，并根据 ClientHello 中的 `trust_anchors` 选择其中一张。CertLocker 的 Trust 应用会对该握手进行探测；当握手支持 MTC 时，Trust 会提供 MTC 证书。

## 支持级别

支持级别分类遵循部署草案第 5.3.11.3 节。

| 能力 | 支持级别 | 详见文档 |
| --- | --- | --- |
| TrustAsia 测试 CA：ACME 订单、域名控制权验证、签发独立证书，以及同一订单后续签发的地标相对证书 | 已测试的互操作性，仅限测试环境 | [TrustAsia.zh-CN.md](TrustAsia.zh-CN.md) |
| CertLocker：选择目录 profile、存储独立证书、等待后存储地标相对证书，并保持两条记录关联 | 已测试的互操作性，仅限测试环境 | [certlocker.zh-CN.md](certlocker.zh-CN.md) |
| 在证书管理器中完整保存证书原始字节与签发元数据 | 已按成对关联的证书资产记录完成测试。本仓库暂未收录字节级示例 | [certlocker.zh-CN.md](certlocker.zh-CN.md) |
| 依赖方对包含证明和共签的验证 | 此处仅体现证书管理器的存储结果；实际验证仍由依赖方负责 | [certlocker.zh-CN.md](certlocker.zh-CN.md) |
| TLS 握手期间在传统证书、独立证书与地标相对证书之间选择证书 | 已在 [mtcdemo.trustasia.cn](https://mtcdemo.trustasia.cn/) 上测试 | [TrustAsia.zh-CN.md](TrustAsia.zh-CN.md) |
| Trust 探测 TLS 握手，并在握手支持 MTC 时提供 MTC 证书 | 已测试的互操作性，测试环境演示 | [certlocker.zh-CN.md](certlocker.zh-CN.md) |
| 在证书有效期达到 75% 时续期，并在临近过期时告警 | Trust 的默认行为。探测功能会比对已存储的指纹与当前提供服务的证书指纹 | [certlocker.zh-CN.md](certlocker.zh-CN.md) |
| 多节点部署 | CertLocker 已支持通过单条自动化任务将同一张证书安装到所有选定的主机 | [certlocker.zh-CN.md](certlocker.zh-CN.md) |
| 吊销、紧急撤回、故障恢复 | 针对测试 6、7 和 12，有待进一步测试 | 两份报告 |

## 进一步测试

Trust 用于对演示主机执行实时握手检查：探测握手过程，在握手支持 MTC 时提供 MTC 证书，并通过比对指纹来确认安装结果。默认情况下，Trust 会在证书有效期达到 75% 时执行续期，并在临近过期时发出告警。吊销与故障恢复仍待按照第 11 节测试 6、7 和 12 做进一步测试。
