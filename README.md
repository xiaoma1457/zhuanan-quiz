# 注安技术 · 原文刷题

面向手机的纯静态做题网站，基于 `D:\桌面\公司制度及安规\注册安全工程师技术科目贾若冰` 下 5 份讲义整理。**纯单选、原文出题、答案也是原文**，答后展示逐字原文依据与原 PDF 页码。

## 立即预览

本地预览服务已启动：**http://127.0.0.1:8787/**

以后需要重新启动时，双击工作区根目录的 `开始本地预览.cmd`，或在终端运行：

```powershell
& 'C:\Users\86156\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe' tools/serve.mjs quiz-site 8787
```

> 必须通过 HTTP 访问（本地预览地址或 GitHub Pages），不要直接双击 `index.html` 以 `file://` 打开，否则浏览器会拦截题库 JSON 请求。

已打包可直接上传任意静态托管的压缩包：`dist/zhuanan-quiz-static-v1.zip`（约 127 KB，解压后为 `zhuanan-quiz/` 目录，含页面、5 个分章 JSON 与本说明）。

## 题库规模与覆盖

| 章节 | 讲义文件 | 有效页数 | 题量 |
| --- | --- | ---: | ---: |
| 第一章 机械安全技术 | 第1章-机械安全技术(1).pdf | 71 | 245 |
| 第二章 电气安全技术 | 第2章-电气安全技术(1).pdf | 65（去重后） | 310 |
| 第三章 特种设备安全技术 | 第3章-特种设备安全技术(1).pdf | 58（去重后） | 273 |
| 第四章 防火防爆安全技术 | 第4章-防火防爆安全技术(1).pdf | 39 | 150 |
| 第五章 危险化学品安全基础知识 | 第5章-危险化学品安全基础知识(1).pdf | 20 | 100 |
| **合计** | 5 份讲义 | **253** | **1078** |

- 原始 PDF 共 300 页；第 2 章有整段重复页（p23–31、p59–62、p63–85），第 3 章 p7–17 与 p18–27 重复，已逐段比对去重后作为出题底本，不丢新增内容。
- 253 个有效页全部被至少一条原文引文引用覆盖；每道题带 `quote`（逐字连续原文）、`page`（原 PDF 页码）、`tag`（小节）与 `ex`（原文依据）。
- 第 3 章 p35 仅有一个换行尾字“理。”，属于上一页的排版尾巴，不单独出题。
- 答案位置经确定性洗牌后分布：A/B/C/D = 248/292/249/289，较均衡，作答后选项顺序固定。

> 说明：讲义属于个人学习资料，题库已尽可能逐页、逐要点覆盖；少量边缘性举例、同质长清单的个别子项以综合题或引文上下文方式带出，未做到每一条款都单独成题。仅供学习练习，不代表官方题库，最终以最新官方教材和现行规定为准。

## 功能

- **随机组卷**：首页一键随机 20 题；支持 10 / 20 / 50 / 全部题量。
- **按章节练习**：五章独立卡片，显示已练进度与正确率，默认每组抽 20 题。
- **自选组卷**：范围（全部 / 五章任选）+ 题量（10 / 20 / 50 / 全部）。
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

1. **题库校验**：10 个分段全部 `RESULT: PASS`，0 errors；唯一 warning 是第三章 sparse 页 p35 的说明。
   - 每题恰 4 个选项且互不相同；正确选项逐字出现在 `quote` 中；`quote` 为底本连续原文；`page` 与引文起始页一致；每页均有引文覆盖。
2. **静态检查** `tools/static_check.py`：**ALL PASS**。
   - `index.html` 64.1 KB < 200 KB；head 恰 4 个 meta；无 manifest / apple-touch-icon / serviceWorker；无外链资源；全文无 `location.hash` / `pushState` / `replaceState`；单内联脚本语法通过。
   - 5 章 JSON 共 1078 题，ID 唯一、无 BOM、无 `undefined`/`NaN`、`ex` 含原文与页码。
3. **Edge 真浏览器 E2E** `tools/browser_test.mjs`（headless Chromium via CDP，360×800 移动视口）：**84 passed, 0 failed**，控制台 0 报错、0 未捕获异常。
   - 覆盖：首页、360px 无横向溢出、随机组卷 20 题、答对/答错判分与原文依据、作答后锁定、错题进入错题本、退出续答、刷新后 localStorage 持久化、错题重练答对移出、组末成绩、错题本展开、导出备份、粘贴恢复、无效备份保护、清空确认、章节 JSON 加载失败红条与重试、自选组卷范围/题量、错题优先抽取。
   - 截图见 `work/shots/`：`home-360.png`、`home-full-360.png`、`quiz-360.png`、`answered-360.png`、`wrong-answer-360.png`、`wrongbook-360.png`、`summary-360.png`、`me-360.png`、`load-error-360.png`。
4. **合并后质量审计** `tools/final_audit.py`（`work/final-audit.json`）：
   - 1078 题无重复题干、无“答案出现在题干中”的泄题、无“以上都对/都不对”类选项、无空字段、无纯标题题、无超长选项（>90 字）。
   - 7 组近重复题干均为刻意成对的易混考点（如居民区/非居民区、单相/三相、高/中/低灵敏度、第二类/第三类防雷），非重复出题。
   - 14 道极短 `quote`（主要是 IP 防护等级表单元格、人机工程分级表等）均为底本中的原表格行，答案为对应单元格原文，已人工复核。

复跑命令（工作区根目录）：

```powershell
$py='C:\Users\86156\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe'
& $py tools\build_site.py
& $py tools\static_check.py
& 'C:\Users\86156\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe' tools\browser_test.mjs
```

> `browser_test.mjs` 会临时占用 8789 / 9339 端口启动自己的服务与无头 Edge，结束后自动清理；不影响 8787 的预览服务。

## 上线 GitHub Pages（待确认后执行）

当前仅完成本地预览，**尚未上传任何内容到 GitHub**。确认预览后，部署需要：

1. 一个 GitHub 账号与仓库名（例如 `zhuanan-quiz`）。
2. 授权方式：本机没有 `gh` / `git`，可用最小权限的 Personal Access Token（对目标仓库的 Contents 读写权限；经典令牌为 `repo` 范围）通过 GitHub REST API 推送，部署完成后建议撤销令牌。
3. 若账号/网络访问 GitHub 受限，也可改用其他静态托管（纯静态文件夹可直接放 Gitee Pages、对象存储静态网站、自有服务器等）。

**公开性提醒**：GitHub 免费账号的 Pages 仓库必须公开，题库 JSON 中含讲义原文摘录；原讲义页脚标注有版权声明，上线前请确认你是否有权公开分享这些原文片段，或改用私有/仅自己可见的托管方式。

部署脚本已准备好并做过本地 `--dry-run`（不联网、不打印令牌）：拿到授权后执行

```powershell
$env:GITHUB_TOKEN = '<最小权限 PAT>'
& $py tools\deploy_github.py --owner <GitHub用户名> --repo zhuanan-quiz
```

脚本会校验令牌、在需要时创建公开仓库、逐个上传 8 个文件并核对 git blob sha1、启用 Pages、轮询构建到 `built`，最后下载线上 `index.html` 与 5 个章节 JSON 比对 sha256。

## 更新题库

- 直接修改 `quiz-site/d/chX.json` 即可更新线上数据；字段：`id, ch, t, tag, q, o[4], a, ex, quote, page`。
- 或修改 `work/banks/` 下分段题库后重新运行 `tools/build_site.py`（会自动校验格式、合并、重新编号、洗牌选项并写入 `quiz-site/`）。
- 修改界面/逻辑请改 `site_src/`，再运行 `tools/build_site.py` 重新内联生成 `quiz-site/index.html`。
