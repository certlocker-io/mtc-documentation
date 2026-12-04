# Trust — 创建 MTC 订单

英文原文：[trust.md](trust.md)

Trust 是 CertLocker 旗下的应用，用户可在 [trust.certlocker.io](https://trust.certlocker.io) 免费注册。本文介绍在该应用中创建默克尔树证书（Merkle Tree Certificate，MTC）订单的操作步骤。证书签发、测试环境（staging）目录和 profile 列表见 [TrustAsia 报告](TrustAsia.zh-CN.md)；证书存储、两条证书记录及安装说明见 [CertLocker 报告](certlocker.zh-CN.md)；仓库索引见 [README](README.zh-CN.md)。

MTC 订单本质上就是一个普通的 ACME 工作流，只是通过目录中的 profile 指定了 MTC 证书。Trust 中没有单独的 MTC 页面，订单直接在 **ACME → 出站订单（Outbound orders）** 中创建。

应用界面为英文，下文在中文名称后的括号中保留对应的英文界面标签。

## 1. 下单前准备

订单需通过 Trust 中已有的 ACME 客户端发起。

1. 打开 **ACME → ACME 客户端（ACME Clients）**。
2. 打开指向 MTC 目录的客户端。在互操作测试环境（staging）中，该目录地址为 `https://acme.mtc-staging.trustasia.com/acme/v2/directory`。
3. 在客户端详情页点击 **更新 Profile（Update Profiles）**。Trust 会从该目录刷新 `meta.profiles`，并将获取到的 profile 名称保存到该客户端中。
4. 确认该客户端未被暂停。已暂停的客户端无法在新订单中选择。

2026 年 11 月 18 日，该目录公布的 profile 名称为 `mtc-7d-07` 和 `mtc-47d-07`，新订单的 profile 列表中应显示这两个名称。8 月使用的名称 `mtc-47d` 已不再公布，在新订单中选择该名称会返回 `invalidProfile` 错误；保留的 profile 仍继续为先前已受理的订单提供服务。详见 [TrustAsia 报告](TrustAsia.zh-CN.md)。

`mtc-7d-07` 是 7 天有效期、豁免吊销的产品；`mtc-47d-07` 是 47 天有效期、携带吊销信息的产品。二者各自使用独立的 CA 和日志。

## 2. 打开订单表单

1. 打开 **ACME → 出站订单（Outbound orders）**。
2. 点击 **创建（Create）**。

Trust 会打开 **创建 ACME 订单（Create ACME order）** 表单。表单共分三步：**客户端（Client）**、**证书（Certificates）** 和 **自动化（Automation）**，可通过 **下一步（Next）** 和 **上一步（Back）** 在各步骤间切换。最后一步提供 **创建订单（Create order）** 按钮，点击后会提交 `POST /acme/workflow-create` 请求。若响应中包含工作流 ID，Trust 会自动打开该工作流。

## 3. 第 1 步 — 客户端（Client）

| 字段 | MTC 订单设置说明 |
| --- | --- |
| ACME 客户端（ACME client） | 选择第 1 节中准备好的客户端（必填）。选中后会自动加载该客户端对应的目录 profile。 |
| Profile（可选） | 选择目录当前公布的 MTC profile（`mtc-7d-07` 或 `mtc-47d-07`）。仅在选中包含 profile 的客户端后，该选项才会显示。默认的 **无 profile（No profile (default)）** 选项不会向 CA 请求 MTC 产品。 |
| 挑战类型（Challenge type） | 可选 HTTP-01、DNS-01 或 DNS-PERSIST-01（必填），用于指定每个域名授权的验证方式。 |
| DNS 客户端（DNS client，可选） | 选择 DNS-01 或 DNS-PERSIST-01 时显示，由 DNS 客户端负责创建 TXT 记录。不能与第 3 步的挑战自动化同时使用。 |

需先选择 ACME 客户端，才能点击 **下一步（Next）**。

## 4. 第 2 步 — 证书（Certificates）

两项证书设置均保持默认的“新建证书”选项即可。这样，签发完成后 Trust 会创建独立证书记录，待 CA 签发地标相对证书后再创建对应的地标相对证书记录。“关联已有记录”仅用于需要将订单关联至证书资产库中已有证书的场景。

| 字段 | 新 MTC 订单设置说明 |
| --- | --- |
| 独立证书（Standalone certificate，可选） | 选择 **新建独立证书（New standalone certificate）**。 |
| 地标相对证书（Landmark certificate，可选） | 选择 **新建地标相对证书（New landmark certificate）**。 |
| 证书算法（Certificate algorithm） | 可选 RSA、P-256 或 P-384，默认为 P-256。Trust 生成密钥对时使用该算法。 |
| 自动续期（Auto renew） | 默认开启。Trust 会在证书有效期已过 75% 时自动续期。 |
| 域名（Domains (one per line)） | 必填。本订单对应的域名（DNS 名称），每行填写一个，每行对应一条授权。 |
| 有效期（Expiry） | 可选。**不早于（Not before）** 和 **不晚于（Not after）** 必须为当天或之后的日期。 |
| 私钥（Private Key） | 可选。展开该面板可自行提供 PKCS#8 格式密钥；留空则由 Trust 在签发时自动生成。 |

需至少填写一个有效域名，才能点击 **下一步（Next）**。

## 5. 第 3 步 — 自动化（Automation）

本步骤中的所有选项均为可选，无需设置即可直接创建订单。

| 字段 | 触发时机与说明 |
| --- | --- |
| 挑战自动化（Challenge automation，可选） | 挑战就绪后触发，适用于任意挑战类型。不能与第 1 步的 DNS 客户端同时选择。 |
| 独立证书自动化（Standalone automation，可选） | 独立证书签发后触发。 |
| 地标相对证书自动化（Landmark automation，可选） | 地标相对证书签发后触发。 |
| 创建访问令牌（Create access token） | 勾选后，Trust 会为本订单生成的每张证书分别创建一个证书访问令牌。 |

点击 **创建订单（Create order）** 即可启动工作流。

## 6. 工作流展示内容

新订单会作为一条新记录出现在 **出站订单（Outbound orders）** 列表中，点击即可查看进度时间线。打开的工作流页面会随状态变化实时更新。页面上的每个卡片代表一条工作流历史记录，显示对应的状态以及 Trust 记录该状态的时间。

状态按顺序依次为：

1. 订单已调度（Order Scheduled）
2. 订单待处理（Order Pending）
3. 订单已提交（Order Submitted）
4. 挑战等待中（Challenges Waiting）
5. 挑战已触发（Challenges Triggered）
6. 挑战已验证（Challenges Verified）
7. 提交最终订单（Issue Final Order）
8. 等待订单（Wait for Order）
9. 证书已签发（Certificate Issued）
10. 等待地标（Wait for Landmark）
11. 地标已签发（Landmark Issued）
12. 完成（Complete）

对于 MTC 订单，最后四个状态是与传统证书工作流不同的部分：

- **证书已签发（Certificate Issued）**：Trust 已存储独立证书，点击该卡片可跳转至该证书记录。即使地标尚未就绪，独立证书也已可以先行安装。
- **等待地标相对证书（Wait for Landmark）**：CA 尚未分配地标。若 ACME 服务器返回了 `Retry-After`，在到达该时间前，卡片上会显示 **在此之后重试（Retry after）**。期间 Trust 会保留独立证书记录并持续轮询。
- **地标已签发（Landmark Issued）**：Trust 已将地标相对证书存为第二条记录，并关联至同一订单和同一域名，点击该卡片可跳转至该记录。原有的独立证书记录仍会保留。
- **完成（Complete）**：两条证书记录均已生成并完成关联。

工作流详情中还会显示所用的 ACME 客户端；如果使用了 DNS 客户端，也会一并显示；如果选择了 profile，则会展示该 profile 的名称和说明。

**等待订单（Wait for Order）** 和 **等待地标（Wait for Landmark）** 代表两个不同的等待阶段。**等待订单** 是签发独立证书前的等待阶段；**等待地标** 则是同一订单中签发第二张证书（地标相对证书）前的等待阶段。证书续期是由“自动续期（Auto renew）”触发的另一笔后续订单，与这里的等待地标无关。

工作流失败时，页面底部会在最后一个卡片下方显示提示消息、错误信息以及所有 ACME 错误子项（subproblems）。点击 **取消订单（Cancel order）** 可终止仍在进行中的工作流；点击 **删除订单（Delete order）** 则会删除该工作流记录。

## 7. 证书去向

“证书已签发”和“地标已签发”对应证书资产库中的两条记录，而非两笔订单。如果直接用地标相对证书的数据替换独立证书的数据，会丢失共签（cosignatures）信息——而尚未持有该地标的依赖方仍需要这些共签。因此，Trust 会同时保留两条记录并将它们关联起来。

profile 字符串会随订单一并存储。通过 `mtc-47d` 签发的证书与通过 `mtc-47d-07` 签发的证书来自不同的 CA 和日志，在证书资产库中属于相互独立的条目。

每条证书记录的安装方式，以及安装后 Trust 执行的握手探测，详见 [CertLocker 报告](certlocker.zh-CN.md)。
