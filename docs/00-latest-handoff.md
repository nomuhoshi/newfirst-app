# 最新交接入口（先读这个）

## v2 交接（2026-11-30 JST，程序员 Opus）

- **老大 2026-11-30 14:10 授权**：newfirst-app 的产品决策、开发、合并、发布节奏由程序员（Claude Opus）全权负责，不再逐项等批准。仍然守住：不把密码、密钥、token、进度码写进仓库或公开内容；不碰生产 Supabase、密钥、SMTP；CAPTCHA 关闭；正式 `codeTasksEnabled=[]`。tag / Release 程序员这边 403，由传话员代打。
- **课程**：第二版主线（docs/59 §8）20 个单元全部上线，共 125 关、509 题（#170–#181）。第 21 单元「加练：动态规划」只是占位，显示“即将推出”（老大 2026-11-28：保持即将推出）。
- **出题流程**：从 U8 起每个单元都有生成脚本 `scripts/make-unitN.py`（U9 没有，以 JSON 为准）。脚本调用 `scripts/unitgen.py`：答案由真实运行得出，错误选项和词块必须和正确输出不同，词块不能卡死，fill 只能有一个空，order 不超过 8 行。改题就改脚本，再重新运行。每个单元有 `tests/step8-uN.test.mjs`（内容检查、真实 Python 验证、两个浏览器逐关通关）。
- **发布记录**：v1.0.0 之后的每个 PR 记在 `docs/release-checklist-v1.md` §6；v2 发布说明在 `docs/release-notes-v2.md`。
- **性能结论（2026-11-30）**：首屏脚本 645 KB（gzip 后 186 KB），全部课程都打包在里面；代码编辑器的 369 KB 分块按需加载（代码题关闭时不会下载）。这次不拆课程包：省下的不到 100 KB（gzip 后），却要改离线缓存和地图加载，风险更大。
- **等老大的**：iPhone 核查剩下的几项（进度码搬到主屏幕 App、第 7–20 单元的排版、声音）；反馈渠道的联系方式；云端账号要不要开通。


## 登录线最新交接（2026-11-25 23:09 JST，G-LOGIN-17）

- **固定基线**：`19c966319b143783d51b6d5f34d3c7cd59d182dc`（#158 squash）；GPT1 本次核对 [main CI 45620765467](https://github.com/nomuhoshi/newfirst-app/actions/runs/45620765467) 的 HEAD 一致，build、mobile (chromium)、mobile (webkit)、deploy 全部 success。
- **线上回执来源**：传话员 2026-11-25 22:59 JST 报 Pages `8058943658`、`assets/main-C8Cu-5EI.js` 含 `19c9663`、正式 `codeTasksEnabled=[]`；GPT1 本次未重新下载线上包。
- **完整证据表**：[G-LOGIN-17 登录加固收口记录](./login-hardening-closeout-2026-11-25.md)。#145～#158 对应 G-LOGIN-03～16；最终 HEAD、合并提交和 14 次 PR 同头 CI 已逐项核对。G-LOGIN-01／02 编号映射未核验，不以相邻 PR 编号推定。
- **验证边界**：本次文档整理未重跑产品测试；此前的本地执行和历史测试项目联调记录保留。当前基线的新增真实邮件／后端联调、iPhone Safari／主屏幕 PWA／真实锁屏恢复仍待验证。没有 Web Locks 时不保证跨页去重；锁接口拒绝时返回本机错误，详细边界见收口记录。
- **旧 PR**：#41、#44、#46、#57 本次核对仍 OPEN，覆盖关系待核查；本单不处置这些 PR。
- **范围与红线**：本轮代码加固可收口，G17 仅文档交接。生产 Supabase、密钥、SMTP 不碰，CAPTCHA 关闭，正式 `codeTasksEnabled=[]`；不改变账号开放决定。

以下原文保留为历史记录；本增补仅更新登录线，不变更其他 A～M 项目的状态。

---


写于 2026-11-12 23:21 JST，2026-11-13 07:33 JST 更新（版本口径：正式线上 / main 分开写）。**这份是入口，不是流水账**：状态表在 docs/50，逐轮记录在 docs/57，会随工作更新。

## 最新增补（2026-11-16 JST；以 docs/50 顶部为准）
- main 当前包含 #109、#111、#112、#107、#113、#115（#115 合并 d67435de，main CI 43832031686 success，Pages 7819353193；线上静态核对待传话员；其余合并 SHA 与 CI / Pages 编号见 docs/50 顶部表）；线上 bundle 已由产品官 / 传话员核对（#107：main-Be96Faer.js；#113：main-BKfCH3RM.js）。
- 老大 11-16 13:25：风险操作由团队按必要性、影响及恢复方案决定；**C 已实施**（main 保护 strict=true，其余不变，改前改后已读回存档），PR 合并前须与最新 main 同步。
- D：#113 已合并（默认关闭，正式 CAPTCHA 保持关闭）；测试项目 E1–E5 通过，E6 大陆可达性与 iPhone 仍是资源缺口，真实 sitekey/secret 验收待 Cloudflare 账号；正式 Supabase 只读核对完成（`progress` 表与三个 RPC 范围内仅 service_role 差异，原因未证实，登记为无需修复，不扩权）；正式账号入口未开放。
- #116（随机练习 + Python 冷启动补测）进行中，CI 结果出来前不登记通过；#110 冻结。以下“一句话（2026-11-13）”段落保留为历史快照，其中“D/C 只等老大”的说法已被本段取代。

## 一句话（快照 2026-11-13 07:33 JST）
- **正式线上**：`9453683`（#94 K-CSP；07:27 JST 已核实的线上快照，传话员核对 `main-qbybJTrv.js` 含该 SHA；正式 CSP 不含测试域）。历史版本（**由新到旧回溯**）：`0914bc6`（#92 H、#93 F）← `6230c51`（#90 K）← `2e6a1b4`（#91 M）← `8677c11`（#83 G）← `f824232` ← `d5ed2d0` ← `92f57d9`。
- **A（游客存档保障，Apple / Safari）**：**未关闭**——Safari 原始丢档故障未定位，iPhone 真机验收缺；存储保护、备份恢复等修复已上线。正式站线上人工复测仅覆盖桌面 Chromium；CI 已覆盖 Chromium / WebKit 的相应专项（#94 正式 CSP 专项、#92 lazy-python 等）；WebKit SW 更新专项及 iPhone 真机尚未验证。
- **当前没有等待复审的 PR**。已关闭的待办：#83/#90/#91/#92/#93/#94 均已合并、部署并核对；旧文档里的“待复审 / 待部署”不再有效。
- **仍暂缓 / 只等老大**：D（后台写入须本人决定，测试后台 8 位 / 3600 秒、CAPTCHA 关闭、未改）、C 两项设置、B 后续压缩、E、J。**东京 12:00 前不联系老大，到点也不自动执行。**
- **I**：step3:205 根因未确认；#94 三次 CI（两次失败为测试代码问题）已归档。
- **完整状态表和授权摘要**：`docs/50-product-officer-handoff.md` 顶部（“当前授权与限制”“当前 A–M 状态”）；证据索引 `docs/evidence/INDEX.md`。写本文之后状态会变，以 `gh pr list`、`git log origin/main`、`gh run list --branch main` 为准。

## 到哪里看最新
| 要知道什么 | 看哪里 |
|---|---|
| A–M 每项的优先级、负责人、设计/开发/自动化/人工/部署状态 | `docs/50-product-officer-handoff.md`（顶部“当前 A–M 状态”，**以它为准**；其后的“A–M 修复计划”表是历史记录） |
| 审计原文与 A 的逐轮修复记录、更正记录 | `docs/57-fable-full-audit-2026-11-12.md` |
| 账本增长测量、方案 A–E 对照、单位说明 | `docs/58-ledger-growth-measurement-and-design.md` |
| iOS / Safari 诊断 | `docs/56-ios-diagnosis-2026-11-12.md` |
| 开放事项 / 交接快照 | `docs/49-open-items.md`、`docs/55-handoff-2100.md` |
| 设计评估登记（原型范围、老大两项决定、评估基线） | `docs/design/fable-review-2026-11-12.md`（取自 `docs/fable-design-review` @ `271e6f5`，按文件带入） |
| 当前开放的 PR 与 CI | `gh pr list`（不要靠文档） |

## 最新工作记录在哪里（明确链接）
- 工作分支（最新、更新最勤）：<https://github.com/nomuhoshi/newfirst-app/tree/docs/course-roadmap-and-cleanup/docs>
- A–M 状态表与交接追加：<https://github.com/nomuhoshi/newfirst-app/blob/docs/course-roadmap-and-cleanup/docs/50-product-officer-handoff.md>
- 逐轮修复与更正记录：<https://github.com/nomuhoshi/newfirst-app/blob/docs/course-roadmap-and-cleanup/docs/57-fable-full-audit-2026-11-12.md>
- 各 PR 的 CI 与评审：`gh pr view <编号>` 或 <https://github.com/nomuhoshi/newfirst-app/pulls>
- 部署证据：<https://github.com/nomuhoshi/newfirst-app/actions/workflows/deploy.yml>（main 的运行；Deploy 任务即 Pages 部署）

## 这些文件是“快照”
49 / 50 / 55 / 56 / 57 / 58 是从工作分支 `docs/course-roadmap-and-cleanup`（@ `2cf00f6`）按文件白名单带进 main 的**当时快照**，每个文件第一行标了快照来源与时间。

## 规则（摘要，全文见 AGENTS.md）
不删数据；不清真实存档、不在真实存档上注入故障；数据库操作交传话员；独立 PR → CI 全绿 → 独立复审 → 合并 → 验证部署；报告附实取的东京时间；额度到限保存交接并停止。
