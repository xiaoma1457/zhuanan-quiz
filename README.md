# 注安原文题库 · 原文刷题

面向手机的纯静态做题网站，**纯单选、原文出题、答案也是原文**，答后展示逐字原文依据与原 PDF 页码。当前收录两个来源、共 **7705 题**：

- 技术基础：《注册安全工程师技术科目贾若冰》5 份讲义，3510 题；
- 独立科目《安全生产法律法规》：《注册安全工程师管理及法规/01-73（法律法规）(1).pdf》，4195 题（该科目不拆章节，作为一个独立卡片）。

《安全生产管理》与法规分开，尚未出题，留待后续单独接入。

## 立即预览

**线上地址（GitHub Pages，已上线）：https://xiaoma1457.github.io/zhuanan-quiz/**

仓库：https://github.com/xiaoma1457/zhuanan-quiz

本地预览服务已启动：**http://127.0.0.1:8787/**

以后需要重新启动时，双击工作区根目录的 `开始本地预览.cmd`，或在终端运行：

```powershell
& 'C:\Users\86156\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe' tools/serve.mjs quiz-site 8787
```

> 必须通过 HTTP 访问（本地预览地址或 GitHub Pages），不要直接双击 `index.html` 以 `file://` 打开，否则浏览器会拦截题库 JSON 请求。

已打包可直接上传任意静态托管的压缩包：`dist/zhuanan-quiz-static-v3.zip`（解压后为 `zhuanan-quiz/` 目录，含页面、6 个科目/章节 JSON 共 7705 题与本说明）。旧版压缩包已移除。

## 题库规模与覆盖

| 章节 | 讲义文件 | 有效页数 | 题量 |
| --- | --- | ---: | ---: |
| 第一章 机械安全技术 | 第1章-机械安全技术(1).pdf | 71 | 836 |
| 第二章 电气安全技术 | 第2章-电气安全技术(1).pdf | 65（去重后） | 894 |
| 第三章 特种设备安全技术 | 第3章-特种设备安全技术(1).pdf | 58（去重后） | 923 |
| 第四章 防火防爆安全技术 | 第4章-防火防爆安全技术(1).pdf | 39 | 493 |
| 第五章 危险化学品安全基础知识 | 第5章-危险化学品安全基础知识(1).pdf | 20 | 364 |
| 安全生产法律法规（独立科目） | 01-73（法律法规）(1).pdf | 282（283页，p6清洗后空白） | 4195 |
| **合计** | 6 份讲义 | **535** | **7705** |

- 原始 PDF 共 300 页；第 2 章有整段重复页（p23–31、p59–62、p63–85），第 3 章 p7–17 与 p18–27 重复，已逐段比对去重后作为出题底本，不丢新增内容。
- 技术基础 253 个有效页全部被至少一条原文引文引用覆盖（包括第 3 章 p35 的换行尾字，由跨页连续引文自然覆盖）；每道题带 `quote`（逐字连续原文）、`page`（原 PDF 页码）、`tag`（小节/法规名称）与 `ex`（原文依据）。
- 扩题后正文约 12.5 万字、3510 题，平均约 35.8 字原文对应 1 道题，较首版 1078 题新增 2432 题；各分段长清单、并列条款、数字/参数、分类与举例均逐项拆成独立单选题。
- 法规讲义原始 283 页约 38.4 万字，含网页转 PDF 产生的重复描边字；清洗掉重复行/页脚后约 30.6 万字，282 个有正文页全部被引文覆盖（p6 清洗后为空白，p1-5 等导学宣传内容仅少量命题）。内部按页码分 20 段出题共 4209 题，构建时全局去除 14 道跨段完全重复题干，最终 4195 题；tag 按法规名称/讲次标注，但前端不拆章节，只有一个独立“安全生产法律法规”卡片。
- 答案位置经确定性洗牌后分布：A/B/C/D = 1988/1925/1915/1877，较均衡，作答后选项顺序固定。

> 说明：讲义属于个人学习资料。所有有正文的要点、清单项、数字、分类、例外与举例均已尽量单独成题；原文只有标题没有正文展开、或原文只写“公式如下”却未给出公式的条目，没有编造内容，也未为纯标题强行设题。仅供学习练习，不代表官方题库，最终以最新官方教材和现行规定为准。

## 功能

- **随机组卷**：首页一键随机 20 题；支持 10 / 20 / 50 / 全部题量。
- **按科目/章节练习**：6 张独立卡片（技术五章 + 法律法规独立科目），显示已练进度与正确率，默认每组抽 20 题。
- **自选组卷**：范围（全部 / 技术五章 / 法律法规任选）+ 题量（10 / 20 / 50 / 全部）。
- **错题优先**：组卷时最多约 70% 从错题本抽取，其余随机；不足时自动补足。
- **纯单选判分**：答后立即亮出对错、正确选项原文、逐字原文依据与 PDF 页码；作答后锁定选项。
- **错题本**：答错自动收录并计数；重练答对一次计数减一，归零自动移出；可展开看答案与依据、可重练、可清空。
- **成绩与统计**：组末给出答对 X/N 与正确率；首页与“我的”显示累计答题、正确率、错题数、分章进度与覆盖率。
- **续答与持久化**：每组进度、统计、错题本存浏览器 `localStorage`（键 `jrbQuiz.v1`）；中途退出或刷新后可继续上次练习。
- **导出 / 恢复备份**：生成并复制备份文本、下载备份 JSON、粘贴恢复（恢复前确认，无效备份不破坏现有记录）、清空全部记录（二次确认）。
- **弱网 / 失败可见**：按章按需加载，JSON 请求失败自动重试 3 次；仍失败时顶部红条显示“第 N 章题库没加载下来（原因）”并可重试；另有 9 秒启动看门狗与全局脚本错误提示。

## 目录结构

```text
quiz-site/                最终交付的纯静态站点
  index.html              单文件页面（64.1 KB，CSS/JS 全内联）
  d/ch1.json … ch5.json   分章节题库（首屏不拉全量，按需加载）
site_src/                 可维护源码（app.css / app.js / index.template.html）
tools/
  extract_jrb.py          抽取 5 份 PDF 全文（保留页标记）
  make_segments.py        去重并切分出题分段
  validate_bank.py        分段题库校验（原文、答案、选项、页码、覆盖）
  build_site.py           校验后的分段题库 → 合并/洗牌/编号 → quiz-site
  static_check.py         上线前静态自查
  browser_test.mjs        Edge 真浏览器 CDP 自动化 + 360px 截图
  deploy_github.py        GitHub Pages 部署脚本（curl + REST API，待授权后执行）
  serve.mjs               本地静态预览服务器
work/
  text/                   5 份讲义逐页原文
  segments/               去重后的出题底本（10 段）
  banks/                  10 个分段题库源文件（最终已合并进 quiz-site）
  shots/                  360px 真浏览器截图
  final-e2e.log           最终 E2E 日志
  test-report.json        最终 E2E 报告
  build-report.json       构建统计
README.md                 本说明
开始本地预览.cmd          双击启动本地预览
```

## 验证结果（2026-12-29）

1. **题库校验**：30 个内部题段全部 `RESULT: PASS`、0 errors。
   - 技术 10 段（ch1a 427、ch1b 409、ch2a 237、ch2b 400、ch2c 257、ch3a 285、ch3b1 271、ch3b2 367、ch4 493、ch5 364），全部 0 warnings。
   - 法规 20 段（fl01 260、fl02 262、fl03 180、fl04 179、fl05 292、fl06 220、fl07 220、fl08 288、fl09 200、fl10 222、fl11 220、fl12 213、fl13 180、fl14 200、fl15 190、fl16 180、fl17 163、fl18 180、fl19 180、fl20 180），合计 4209 题；仅 fl01 有 1 条 warning：第 6 页清洗后空白、无正文可引用。
   - 每题恰 4 个选项且互不相同；正确选项逐字出现在 `quote` 中；`quote` 为底本连续原文；`page` 与引文起始页一致；每页均有引文覆盖。
2. **静态检查** `tools/static_check.py`：**ALL PASS**。
   - `index.html` 64.6 KB < 200 KB；head 恰 4 个 meta；无 manifest / apple-touch-icon / serviceWorker；无外链资源；全文无 `location.hash` / `pushState` / `replaceState`；单内联脚本语法通过。
   - 6 个章节/科目 JSON 共 7705 题（约 4.37 MB，按需分文件加载），ID 唯一、无 BOM、无 `undefined`/`NaN`、`ex` 含原文与页码。
3. **Edge 真浏览器 E2E** `tools/browser_test.mjs`（headless Chromium via CDP，360×800 移动视口）：**91 passed, 0 failed**，控制台 0 报错、0 未捕获异常。
   - 覆盖：首页 6 张卡片、360px 无横向溢出、随机组卷 20 题、答对/答错判分与原文依据、作答后锁定、错题进入错题本、退出续答、刷新后 localStorage 持久化、错题重练答对移出、组末成绩、错题本展开、导出备份、粘贴恢复、无效备份保护、清空确认、章节 JSON 加载失败红条与重试、自选组卷范围/题量、错题优先抽取、**法律法规独立科目自选组卷 10 题全部来自法规题库**。
   - 截图见 `work/shots/`：`home-360.png`、`home-full-360.png`、`quiz-360.png`、`answered-360.png`、`wrong-answer-360.png`、`wrongbook-360.png`、`summary-360.png`、`me-360.png`、`load-error-360.png`。
4. **合并后质量审计** `tools/final_audit.py`（`work/final-audit.json`）：
   - 7705 题无重复题干、无“答案出现在题干中”的泄题、无“以上都对/都不对”类选项、无空字段、无纯标题题、无超长选项（>90 字）。
   - 184 组近重复题干多为刻意成对的易混考点（如居民区/非居民区、不同事故等级、不同年限/金额/比例、不同罪名刑期、不同倍数灭火系统等）；极少数法规跨段表述相近但非完全相同的题保留，便于多角度记忆。
   - 109 道极短 `quote` 与 46 个极短答案均来自底本的原表格单元格、颜色/等级/数字/主体等，答案为对应单元格原文。

复跑命令（工作区根目录）：

```powershell
$py='C:\Users\86156\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe'
& $py tools\build_site.py
& $py tools\static_check.py
& 'C:\Users\86156\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe' tools\browser_test.mjs
```

> `browser_test.mjs` 会临时占用 8789 / 9339 端口启动自己的服务与无头 Edge，结束后自动清理；不影响 8787 的预览服务。

## 上线 GitHub Pages（已上线）

站点已部署到 **https://xiaoma1457.github.io/zhuanan-quiz/**（仓库 `xiaoma1457/zhuanan-quiz`，Public，Pages 源为 `main` 分支根目录）。2026-12-29 首次上线；技术扩题至 3510 题后更新；现加入《安全生产法律法规》独立科目，共 7705 题并重新推送复核：

- 仓库文件已上传：`index.html`、`d/ch1.json`–`d/ch6.json`、`README.md`、`.nojekyll`。
- 7705 题版本上传后 `index.html` 与 6 个章节/科目 JSON 线上均返回 HTTP 200，`Content-Length` 与 SHA-256 均与本地文件逐字节一致。
- 线上 Edge 真浏览器 360×800 移动视口冒烟测试通过：HTTPS 首页启动、显示 7705 题 / 6 个科目章节、无横向溢出、随机组卷 20 题并渲染 4 个选项、运行时异常 0 条。日志见 `work/live-smoke.log`，截图见 `work/shots/live-quiz-360.png`。
- 本次部署通过 GitHub REST API 完成（本机无 `gh` / `git`）；用于部署的令牌在完成后应立即在 https://github.com/settings/personal-access-tokens 撤销，工作区中的 `github_token.txt` 也应删除。

首次部署用 `tools/deploy_github.py`（可创建仓库并尝试启用 Pages；开启 Pages 也可能需要在网页设置中操作）。日常更新内容用 `tools/update_github.py`，只需 Contents 读写权限，更新后自动轮询线上哈希：

```powershell
$env:GITHUB_TOKEN = '<最小权限 PAT>'
& $py tools\update_github.py --owner xiaoma1457 --repo zhuanan-quiz
```

脚本会逐个更新有变化的文件并核对 git blob sha1，然后下载线上 `index.html` 与 6 个章节/科目 JSON 比对 sha256。

**公开性提醒**：GitHub 免费账号的 Pages 仓库必须公开，题库 JSON 中含讲义原文摘录；原讲义页脚标注有版权声明，请确认你有权公开分享这些原文片段，或改用私有/仅自己可见的托管方式。

## 更新题库

- 直接修改 `quiz-site/d/chX.json` 即可更新线上数据；字段：`id, ch, t, tag, q, o[4], a, ex, quote, page`。
- 或修改 `work/banks/` 下分段题库后重新运行 `tools/build_site.py`（会自动校验格式、合并、重新编号、洗牌选项并写入 `quiz-site/`）。
- 修改界面/逻辑请改 `site_src/`，再运行 `tools/build_site.py` 重新内联生成 `quiz-site/index.html`。
