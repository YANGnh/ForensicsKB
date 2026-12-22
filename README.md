# 取证资料库

个人电子数据取证笔记的整理版：**比赛复盘（WriteUp）+ 取证技巧/工具速查 + 法律法规/题库 + 鉴定文书模板**，共 63 篇 Markdown + 3,933 张图片，另附 4 份鉴定文书模板原件（PDF / DOCX / DOC，约 28 MB），合计约 243 MB。全部本地存储，Obsidian 可直接作为 vault 打开；AI 代理可直接读取检索。

- 源数据：`取证笔记/`（原始文件夹，只读，未修改）——2026-09 已由用户主动移出归档，本库为迁移后的工作副本
- 机器索引：`index.json`（由 `tools/build-index.ps1` 生成，禁止手改）
- 人读索引：`INDEX.md`

## 目录结构

```
取证资料库/
├── README.md            ← 本文件（AI/人 第一站）
├── INDEX.md             ← 全量文档索引表（脚本生成）
├── index.json           ← 机器可读索引（脚本生成）
├── 01-取证技巧/         ← 方法/工具/速查，按主题分 12 个子目录
│   ├── README.md        ← 主题导航 + 各文档一句话简介（脚本生成）
│   ├── 01-内存取证/ 02-网络取证/ 03-密码加密/ 04-隐写文件/ 05-应用分析/
│   ├── 06-数据库/ 07-服务器云/ 08-手机取证/ 09-介质磁盘/ 10-日志分析/
│   ├── 11-工具速查/ 99-培训记录/
├── 02-WriteUp/          ← 比赛复盘，按 年份/文档名/ 归档（md 与图片同目录）
│   ├── README.md        ← 年份 × 文档 总索引（脚本生成）
├── 03-理论知识/         ← 法律法规原文 + 客观题题库（342 题）
│   ├── README.md        ← 法规/题库/模板导航（脚本生成）
│   └── 鉴定文书样例/    ← 4 份鉴定文书模板原件（PDF / DOCX / DOC）
├── ocr_paddleocr/       ← Umi-OCR / PaddleOCR OCR（全部截图；<图片文件名>.txt）
├── templates/           ← writeup / technique 模板
└── tools/               ← 维护脚本（Windows PowerShell 5.1+，零第三方依赖）
```

## 元数据（每篇文档头部 YAML Frontmatter）

`title / type(writeup|technique|reference|training|quiz) / category / competition / year / stage / mode / tags / images / status / source / created / updated / summary`

受控词表以 `tools/tag-vocabulary.json` 为准（新增标签须登记；`check-integrity.ps1` 会把未登记标签列为警告）：
- 场景：服务器取证 / 内存取证 / 磁盘取证 / 手机取证 / 网络流量 / 数据库取证 / APK分析 / 隐写术 / 加解密 / 云原生 / 日志分析 / 注册表 / 介质分析 / 程序功能分析 / 恶意程序 / 邮件取证 / 区块链
- 比赛：美亚杯 / 数证杯 / FIC / 盘古石杯 / 龙信杯 / 獬豸杯 / 精武杯 / 平航杯 / 山东联赛 / 陕西联赛 / 广西职业技能大赛 / 能力验证 / 国赛 / 南宁
- 工具：Volatility / Wireshark / hashcat / CyberChef / WinHex / X-ways / FTK Imager / 010Editor / JADX / JEB / BurpSuite / exiftool / Foremost / VeraCrypt / Passware / SQLite / MySQL / Redis / Docker / K8s / kubectl / Telegram / IDA / blutter / Frida / phpMyAdmin / CobaltStrike / Laravel
- 技术：webshell / thinkphp / SQL注入 / 弱口令 / Windows日志 / 正则表达式 / 培训
- 主题：法律法规 / 电子数据 / 程序规定 / 民事诉讼 / 题库 / 理论题

> `tools/frontmatter-data.json` 是 `apply-frontmatter.ps1` 的输入清单，**不再决定索引范围**：`build-index.ps1` 会扫描 `01-取证技巧/`、`02-WriteUp/`、`03-理论知识/` 下的全部 md，缺 frontmatter 时直接报错终止。`apply-frontmatter.ps1 -Force` 仍会用 JSON **整体覆盖**文档现有 frontmatter——请先用 `-DryRun` 预览；正式运行前会把旧 frontmatter 备份到 `_reports/frontmatter-backup-*.txt`。

## 给 AI 的使用说明

1. **优先用检索工具**：`.\tools\search.ps1 <关键词>` 一次搜完 63 篇正文 + 3,933 张截图 OCR（`ocr_paddleocr/`），可用 `-Type` / `-Competition` / `-Year` / `-Stage` / `-Tags` 过滤，`-List` 只看命中哪些文档。命中截图时会回指所属文档；若提示“有 N 篇语料未入索引”，先跑 `.\tools\build-index.ps1`。
2. 先读本 README，再读 `INDEX.md` 或 `index.json` 选择目标文档（`02-WriteUp/README.md`、`01-取证技巧/README.md`、`03-理论知识/README.md` 是分区导航）。`03-理论知识/鉴定文书样例/` 的 4 份模板是二进制原件，未转 Markdown、未做 OCR，也不参与全文检索，需要时直接打开原件。
3. 检索策略：按 `type` 过滤（writeup / technique / reference / training / quiz）→ 按 `competition`/`year`/`stage` 或 `tags` 过滤 → 打开文档。
4. 文档内图片为相对路径（相对 md 所在目录），按需打开查看；截图内容先查 `ocr_paddleocr/` 同名文本（Umi/PaddleOCR），再决定是否看图（L2 视觉层）。
5. **答案信源规则**：答案形态因赛事而异，不统一为单一行格式——2026 广西用 `**答案：**` 行；2024 FIC / 盘古石 / 精武 / 比武复盘把答案放在题干后紧邻的代码块；数证杯、美亚杯等用 `## **N.[题型]…**` 标题 + 正文叙述；部分文档只用 `flag{...}`。检索时以“题干后紧邻内容”为准；需要机器可读结果时跑 `python tools/extract-answers.py --all --json`；截图/OCR 只作证据与佐证，不用于提取答案（噪声隔离，见设计方案 §7.2.1）。
6. 多篇冲突时以 `status=完整` 且 `source=原创` 者优先，并注明来源文档。
7. 不确定时搜索 keywords（含 `ocr_paddleocr/` 全文，可命中截图内容）而非猜测。

## 维护（SOP）

> 脚本按 Windows PowerShell 5.1+ 编写，**Windows PowerShell 5.1 与 PowerShell 7 均可运行**（本机现为 PowerShell 7.6.9，`pwsh` 也可用）。下表用 `.\tools\xxx.ps1` 形式，在 PowerShell 中于本目录直接执行即可；若在 cmd / 资源管理器地址栏，请改用 `powershell -File tools\xxx.ps1`。
> 注：`ConvertTo-Json` 在 5.1 下缩进 4 空格、在 7 下缩进 2 空格，切换 PowerShell 版本重建索引会让 `index.json` 整文件重排（内容不变，JSON 仍合法）。

| 操作 | 命令 |
|---|---|
| 全文检索 | `.\tools\search.ps1 关键词`（可加 `-Competition 美亚杯` / `-Year 2025` / `-Tags Volatility`；`-OnlyOcr` 只搜截图，`-List` 只列文档） |
| 新增比赛复盘 | `.\tools\new-writeup.ps1 -Competition 美亚杯 -Year 2026 -Stage 决赛`，填模板 → 截图入文档目录 → `python tools/ocr-paddleocr.py --start` → `.\tools\build-index.ps1` |
| 新增复盘（多文件/Word/PDF） | ① `python tools/docx2md.py <x.docx> <tmp.md> <tmp-img>` / `python tools/pdf2md.py <x.pdf> <tmp.md> <tmp-img>`；② `.\tools\merge-writeup.ps1 -Out <目标md> -Files <列表>`；③ 图入文档目录 → `python tools/ocr-paddleocr.py --start` → 索引 |
| 新增技巧笔记 | 复制 `templates/technique-template.md` 到对应主题目录，填 frontmatter → 重建索引 |
| 重建索引 | `.\tools\build-index.ps1`（一并刷新 INDEX.md、index.json 与三个分区 README） |
| 体检 | `.\tools\check-integrity.ps1`（断链/缺frontmatter/缺H1/乱码/缺OCR/非受控标签） |
| 答案抽取 | `python tools/extract-answers.py --all --stats` 逐篇统计答案形态与对数；`--json` 输出结构化 pair（method/confidence），不改写原文 |
| 修 frontmatter | `python tools/fix-frontmatter.py --created-from-git --sync-images --drop-tags 标签A 标签B`（默认 dry-run；加 `--apply` 写入，保留 BOM/CRLF） |
| 图片 OCR | `python tools/ocr-paddleocr.py --start --workers 2`（Umi-OCR/PaddleOCR，输出 `ocr_paddleocr/`；退出自动结束 Umi-OCR 进程树） |
| 重生成 frontmatter | `.\tools\apply-frontmatter.ps1 -Force -DryRun` 先预览；确认后再去掉 `-DryRun`（会备份旧值并列出覆盖项） |

## git 版本管理（本地仓库 + GitHub 远程，2026-09-01）

仓库位于本目录，文本（md/json/ocr_paddleocr/脚本）普通入库，**图片由 Git LFS 管理**（见 `.gitattributes`）：PNG 已压缩为 WebP q90（视觉无损，241.9MB→约120MB），JPG 原样保留，共 3,933 个文件约 217MB。

```bash
git add -A && git commit -m "说明改了什么"   # 改完一批笔记就提交一次（存档）
git push                                    # 推送到 GitHub（图片走 LFS 上传）
git log --oneline                           # 看历史
git checkout -- <文件>                      # 误改后恢复该文件
```

远程：`origin` → https://github.com/YANGnh/ForensicsKB.git（私有仓库）。首次推送前本地需 `git lfs install`（已配置）；图片修改后 push 会自动走 LFS 上传。仓库级身份：`git config user.name / user.email`（当前为 Windows 用户名，可自行修改）。注意：GitHub LFS 免费额度为 1GB 存储 + 每月 1GB 下载流量（当前图片约 184MB，日常增量推送不受影响，频繁完整克隆会消耗流量）。

## 当前状态（2026-12-22）

- ✅ 2026-12-22：在 `03-理论知识/鉴定文书样例/` 原样收录 4 份鉴定文书模板原件（2 PDF + 1 DOCX + 1 DOC，约 28 MB）；未解析、未转 Markdown，已列入 `03-理论知识/README.md` 的模板清单
- ✅ 63 篇全部带 frontmatter / H1 / 统一图片语法（2026-10-29 新增 `03-理论知识` 4 篇：3 部法规原文 + 342 道客观题题库；2026-09-01 新增《2026广西职业技能大赛》初赛/决赛个人赛/决赛团队赛 3 篇，其中团队赛含 docx/pdf 转换，已完成清理与人工校对，status=完整）；2026-11-03 新增《2026 FIC 初赛》《2026 平航杯》《2026 盘古石杯 初赛》3 篇转载题解
- ✅ 索引：INDEX.md + index.json（63 篇；图片 3,933 张 / 3,961 处引用；index.json 为标准 JSON，可直接被 python/jq 解析）。4 份鉴定文书模板是附件，不计入 Markdown 索引
- ✅ 目录：`02-WriteUp/` 已按「年份/文档名/」归档，39 篇 md 与 3,907 张图片各自独占目录，正文引用保持裸文件名、零改动
- ✅ 分区导航：`02-WriteUp/README.md`（年份 × 文档名）+ `01-取证技巧/README.md`（主题 × 文档简介）+ `03-理论知识/README.md`（法规/题库/鉴定文书模板），随索引自动重建
- ✅ 图片 OCR：3,933 张图统一使用 `ocr_paddleocr/`（Umi-OCR/PaddleOCR；无文本图写“无可用文本”标记）；检索直接查该目录，查询做 NFKC/中文空格归一化。
- ✅ 工具链：`tools/search.ps1` 全文检索（正文 + 截图 OCR，支持元数据过滤；会提示未入索引的语料）；受控词表 `tools/tag-vocabulary.json` 由体检校验；`build-index.ps1` 改为扫描三个语料目录（不再依赖手工清单），缺 frontmatter 直接报错终止
- ⚠️ 待办：`2024-国赛-复盘.md` 因正文有损乱码已从语料排除（原始文件随 `取证笔记/` 一并移出归档，重录后可通过 `tools/new-writeup.ps1` 重新纳入）；若干转载文缺失原图（已注释标记）；个别 `status=待完善` 文档答案留白待补；关键截图 caption/kind 标注（L3 增强，可选）
- 📌 已完成：git 本地版本管理 + GitHub 私有远程（见上节"git 版本管理"）

*详见 [`取证资料库-设计方案.md`](取证资料库-设计方案.md)（本目录）。*
