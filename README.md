# Ruipeng LU · 盧瑞鵬

**English** · [繁體中文](#繁體中文) · [Videos / 影片](VIDEOS.md) · [Maintenance / 維護清單](MAINTENANCE.md) · [Q&A / 問答](https://github.com/lzhs1995/multi-agent-collaboration/discussions)

PhD student in Gerontology at **Renmin University of China**.

I study adult children's marital relationships and intergenerational relations
using longitudinal survey data and latent-variable models. I also develop tools
for the research workflow: shared statistical sessions, evidence-traced writing,
native Word revision and coordination between coding agents.

## Research tools

Grouped by workflow. Most projects have a short demo; see [Videos](VIDEOS.md).

### Stata

| Project | Purpose |
| --- | --- |
| [Stata Workbench](https://github.com/lzhs1995/stata-workbench-shared-session) | A visible Stata session shared by a person and agents |
| [Stata Workbench skill](https://github.com/lzhs1995/stata-workbench-shared-session-skill) | Agent skill for running Stata in that shared session; every run leaves a receipt |
| [Stata Workbench Next](https://github.com/lzhs1995/stata-workbench-next) | Development preview with up to five isolated Stata sessions and token-authenticated agent access |

Each has its own role and version; the preview runs separately from the current runtime.

### R and Mplus

| Project | Purpose |
| --- | --- |
| [RStudio agent workbench](https://github.com/lzhs1995/clauder-rstudio-workbench) | ClaudeR connections, `compareGroups` descriptive tables, paired `CMAverse` mediation and `MplusAutomation` R+Mplus workflows |
| [`mplusautomation-guide` skill](https://github.com/lzhs1995/clauder-rstudio-workbench/tree/main/skills/mplusautomation-guide) | Calling Mplus from RStudio via `MplusAutomation` across 12 dyadic and latent-variable families (APIM, MED/MOD, LPA/LTA/MS-LTA, PP-LGCM) with R visualization and tables; absorbs **archived** [`mplus-methods-notes`](https://github.com/lzhs1995/mplus-methods-notes) |

### Thesis writing

| Project | Purpose |
| --- | --- |
| [Thesis refiner](https://github.com/lzhs1995/thesis-refiner) | Evidence-traced revision of empirical manuscripts with local verification and NotebookLM review |
| [Academic Word revision](https://github.com/lzhs1995/officecli-word-revision) | Native Word revisions, thesis-format checks and Zotero field preservation |
| [Research framework diagrams](https://github.com/lzhs1995/yang-ppt-framework) | Agent skill for academic framework diagrams laid out as native PowerPoint boxes and connectors |
| [Academic LLM wiki](https://github.com/lzhs1995/academic-llm-wiki) | A research-vault template for Obsidian, shared by several agents, with citation and link validators |

[RUC thesisdown](https://github.com/lzhs1995/RUC-thesisdown) is a **planned** bookdown
template. Template source files have not been published yet.

### Agent operations

| Project | Purpose |
| --- | --- |
| [CCC](https://github.com/lzhs1995/ccc) | Session continuation for agents in cmux and Herdr |
| [Terminal multi-agent collaboration](https://github.com/lzhs1995/multi-agent-collaboration) | Codex and Claude Code handoffs in macOS terminals through Herdr and cmux |
| [Cross-device remote](https://github.com/lzhs1995/cross-device-remote) | Runs authorized work on a Windows PC from a Mac agent and brings back verified results |
| [Agent ops skills](https://github.com/lzhs1995/agent-ops-skills-public) | Verified Baidu Netdisk transfers and bounded local disk maintenance |
| [Runtime recovery kit](https://github.com/lzhs1995/runtime-recovery-kit) | Synthetic recovery checks and bounded diagnostics for agent runtimes |

[Jui-peng](https://github.com/Jui-peng) is the Pragma engineering space for websites, community services, model services and operations. Projects retain separate repositories.

For installation, supported platforms and limitations, use each project's README
and versioned releases. Development and preview labels describe work in progress.

---

## 繁體中文

**中國人民大學老年學博士生。**

研究成年子女的婚姻關係與代際關係，使用追蹤調查資料及潛變量模型。
我也開發研究過程中使用的工具，涵蓋共用統計工作階段、依證據修稿、
Word 原生修訂，以及程式代理之間的協作。

### 研究工具

依工作流程分組。多數專案附有簡短示範，見[影片](VIDEOS.md)。

#### Stata

| 專案 | 用途 |
| --- | --- |
| [Stata 工作臺](https://github.com/lzhs1995/stata-workbench-shared-session) | 人與代理共用、可視的 Stata 工作階段 |
| [Stata 操作技能](https://github.com/lzhs1995/stata-workbench-shared-session-skill) | 讓代理在這個共用工作階段中執行 Stata，每次執行都留下回執 |
| [Stata Next 預覽版](https://github.com/lzhs1995/stata-workbench-next) | 開發中的預覽版，最多五個隔離的 Stata 工作階段，代理以權杖驗證存取 |

各自維護版本；預覽版與現役執行環境分開運作。

#### R 與 Mplus

| 專案 | 用途 |
| --- | --- |
| [RStudio 代理工作臺](https://github.com/lzhs1995/clauder-rstudio-workbench) | ClaudeR 連接、`compareGroups` 描述統計表、配對 `CMAverse` 中介與 `MplusAutomation` R+Mplus 流程 |
| [`mplusautomation-guide` 技能](https://github.com/lzhs1995/clauder-rstudio-workbench/tree/main/skills/mplusautomation-guide) | 在 RStudio 透過 `MplusAutomation` 呼叫 Mplus（12 類雙系與潛變量家族：APIM、中介／調節、LPA/LTA/MS-LTA、PP-LGCM）並以 R 出圖製表；已吸收**唯讀封存**舊庫 [`mplus-methods-notes`](https://github.com/lzhs1995/mplus-methods-notes) |

#### 論文寫作

| 專案 | 用途 |
| --- | --- |
| [論文精煉助手](https://github.com/lzhs1995/thesis-refiner) | 依證據修訂實證論文，結合本機核查與 NotebookLM 審閱 |
| [學術 Word 修訂工具](https://github.com/lzhs1995/officecli-word-revision) | Word 原生修訂、論文格式檢查與 Zotero 引文欄位保留 |
| [研究架構圖](https://github.com/lzhs1995/yang-ppt-framework) | 學術框架圖與原生 PowerPoint 方框連線排版的代理技能 |
| [學術 LLM 知識庫](https://github.com/lzhs1995/academic-llm-wiki) | 多個代理共用的 Obsidian 研究知識庫模板，附引用與連結驗證器 |

[人大論文範本](https://github.com/lzhs1995/RUC-thesisdown)為 **bookdown 範本規劃**，
目前尚未發布範本原始碼。

#### 代理維運

| 專案 | 用途 |
| --- | --- |
| [CCC 續跑管理器](https://github.com/lzhs1995/ccc) | 管理 cmux 與 Herdr 中代理工作階段的接續 |
| [終端多代理協作](https://github.com/lzhs1995/multi-agent-collaboration) | Codex 與 Claude Code 經由 Herdr 與 cmux 在 macOS 終端分工與交件 |
| [跨裝置遠端](https://github.com/lzhs1995/cross-device-remote) | 讓 Mac 上的代理在 Windows 電腦執行已授權工作，並取回經校驗的結果 |
| [代理維運技能](https://github.com/lzhs1995/agent-ops-skills-public) | 百度網盤傳輸驗證與有界的本機磁碟維護 |
| [執行環境復原工具](https://github.com/lzhs1995/runtime-recovery-kit) | 代理執行環境的合成復原檢查與有界診斷 |

[Jui-peng](https://github.com/Jui-peng) 是 Pragma 的工程空間，涵蓋網站、社群服務、模型服務與維運；各專案維持獨立倉庫。

安裝方式、支援平台與限制請以各專案 README 及版本發行紀錄為準。
標示為開發中或預覽的內容仍在持續驗證。

---

<a id="videos"></a>

## Videos · 影片

Each project README describes what its video shows; the Pragma tour is described on its YouTube page. Lengths are as shown by the YouTube player.
各專案 README 說明影片的內容；Pragma 導覽的說明見其 YouTube 頁面。片長以 YouTube 播放器顯示為準。

### Stata

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=o5j_lmpXTs0"><img src="https://i.ytimg.com/vi/o5j_lmpXTs0/maxresdefault.jpg" alt="Stata × VS Code × Codex｜共用同一會話 / One shared session" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/stata-workbench-shared-session">stata-workbench-shared-session</a></b>
<br>Synthetic data loaded in VS Code and a do-file sent to the same Stata session, through to a regression and its receipt.
<br>在 VS Code 載入合成資料，再把 do 檔送入同一 Stata 會話，直到迴歸與回執。
<br><sub><a href="https://www.youtube.com/watch?v=o5j_lmpXTs0">Overview / 概覽 0:30</a> · <a href="https://www.youtube.com/watch?v=L7Q0aul5MkE">Walkthrough / 完整示範 3:20</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=A7YuiUoPKx4"><img src="https://i.ytimg.com/vi/A7YuiUoPKx4/maxresdefault.jpg" alt="Stata 共享會話實測：Codex 回執、退出碼與 Stop 復原｜Stata Workbench Skill" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/stata-workbench-shared-session-skill">stata-workbench-shared-session-skill</a></b>
<br>An agent runs a do-file on data already loaded in Stata, reads the execution receipt and stops a second job.
<br>代理對 Stata 已載入的資料執行 do 檔、讀取執行回執，再停止第二項工作。
<br><sub><a href="https://www.youtube.com/watch?v=A7YuiUoPKx4">Demo / 示範 1:30</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=tabven3H5X4"><img src="https://i.ytimg.com/vi/tabven3H5X4/maxresdefault.jpg" alt="兩個 Stata 會話能同時跑嗎？｜Stata Workbench Next 開發線預覽" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/stata-workbench-next">stata-workbench-next</a></b>
<br>Two named Stata sessions run concurrently on separate ports and keep their datasets independent.
<br>兩個具名 Stata 工作階段透過不同連接埠並行執行，並各自保留自己的資料集。
<br><sub><a href="https://www.youtube.com/watch?v=tabven3H5X4">Demo / 示範 1:36</a></sub>
</td>
</tr>
</table>

### R and Mplus · R 與 Mplus

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=KRqlsSRlL88"><img src="https://i.ytimg.com/vi/KRqlsSRlL88/maxresdefault.jpg" alt="Short overview(clauder-rstudio-workbench)" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/clauder-rstudio-workbench">clauder-rstudio-workbench</a></b>
<br>Codex connects to a named RStudio session, audits the data, builds a table asynchronously and passes independent validation.
<br>Codex 連到具名 RStudio 會話，審計資料、以非同步方式出表，並通過獨立校驗。
<br><sub><a href="https://www.youtube.com/watch?v=KRqlsSRlL88">Overview / 概覽 0:33</a> · <a href="https://www.youtube.com/watch?v=1LlXHFMx1-Q">Walkthrough / 完整示範 3:16</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=r0wtwrbc3PQ"><img src="https://i.ytimg.com/vi/r0wtwrbc3PQ/maxresdefault.jpg" alt="五個 Mplus 模型，各該讀哪一行？｜Five Mplus examples with synthetic data" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/clauder-rstudio-workbench/tree/main/skills/mplusautomation-guide">skills/mplusautomation-guide</a></b> (absorbs archived <a href="https://github.com/lzhs1995/mplus-methods-notes">mplus-methods-notes</a>)
<br>Five Mplus models with synthetic data and which output line to read before moving to R <code>MplusAutomation</code> pipelines.
<br>五個以合成資料估計的 Mplus 模型與輸出行判讀（已併入 <code>mplusautomation-guide</code> R+Mplus 管線）。
<br><sub><a href="https://www.youtube.com/watch?v=r0wtwrbc3PQ">Demo / 示範 1:48</a></sub>
</td>
</tr>
</table>

### Thesis writing · 論文寫作

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=SltgxIEEnI0"><img src="https://i.ytimg.com/vi/SltgxIEEnI0/maxresdefault.jpg" alt="Thesis Refiner｜修訂文字，也核對數字來源 / Trace the numbers" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/thesis-refiner">thesis-refiner</a></b>
<br>Local tracing of the numbers in a synthetic chapter, from the failed original check to the corrected result.
<br>以合成短章示範本地數字溯源，從原稿的失敗檢查到修訂後結果。
<br><sub><a href="https://www.youtube.com/watch?v=SltgxIEEnI0">Overview / 概覽 0:34</a> · <a href="https://www.youtube.com/watch?v=hlrzT_IOQVk">Walkthrough / 完整示範 4:16</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=jhrOrnbdLlM"><img src="https://i.ytimg.com/vi/jhrOrnbdLlM/maxresdefault.jpg" alt="OfficeCLI Academic Word｜30 秒看懂 DOCX 結構檢查 / 30-second overview" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/officecli-word-revision">officecli-word-revision</a></b>
<br>Read-only structure checks on synthetic academic DOCX files, including four negative cases.
<br>對合成學術 DOCX 做唯讀結構檢查，含四個負例。
<br><sub><a href="https://www.youtube.com/watch?v=jhrOrnbdLlM">Overview / 概覽 0:30</a> · <a href="https://www.youtube.com/watch?v=Y5JtJIIkwZU">Walkthrough / 完整示範 3:19</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=Vth0ChlOHFw"><img src="https://i.ytimg.com/vi/Vth0ChlOHFw/maxresdefault.jpg" alt="一張研究架構圖怎麼改稿？從關係追問到 PPT 一框一線｜Revising a Research Diagram" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/yang-ppt-framework">yang-ppt-framework</a></b>
<br>How the two drafts of case C02 were revised, and how one PowerPoint connector binds two boxes.
<br>案例 C02 的兩版圖稿怎樣改，以及 PowerPoint 的一條連接線怎樣綁定兩個框。
<br><sub><a href="https://www.youtube.com/watch?v=Vth0ChlOHFw">Demo / 示範 1:20</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=2HO0NvnPHAc"><img src="https://i.ytimg.com/vi/2HO0NvnPHAc/maxresdefault.jpg" alt="Academic LLM Wiki｜掃描書裡的一句引文，怎樣查回原頁？" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/academic-llm-wiki">academic-llm-wiki</a></b>
<br>One quotation traced from OCR line 29 back to page 4 of the scanned PDF, then saved as an excerpt with its source version.
<br>把一句引文從 OCR 第 29 行查回掃描 PDF 第 4 頁，再存成附來源版本的摘錄。
<br><sub><a href="https://www.youtube.com/watch?v=2HO0NvnPHAc">Demo / 示範 1:42</a></sub>
</td>
</tr>
</table>

### Agent operations · 代理維運

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=_T-k7GqMz0M"><img src="https://i.ytimg.com/vi/_T-k7GqMz0M/maxresdefault.jpg" alt="CCC｜代理續跑前的證據檢查 / Guarded continuation in 34 seconds" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/ccc">ccc</a></b>
<br>Earlier offline demos: five synthetic scenarios inject faults into a pinned version of the guard.
<br>早期版本的離線示範：用五組合成測試資料，在固定版本的守衛中注入故障。
<br><sub><a href="https://www.youtube.com/watch?v=_T-k7GqMz0M">Overview / 概覽 0:34</a> · <a href="https://www.youtube.com/watch?v=PD9xPhSQZvQ">Walkthrough / 完整示範 3:20</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=wdnxgLSzQDc"><img src="https://i.ytimg.com/vi/wdnxgLSzQDc/maxresdefault.jpg" alt="Multi-Agent Collaboration｜交接要有證據 / Handoffs with evidence" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/multi-agent-collaboration">multi-agent-collaboration</a></b>
<br>Six offline cases of the transport code with synthetic terminal and transcript fixtures, covering sending and receipt.
<br>以合成終端與轉錄夾具測試傳輸程式的六個案例，涵蓋送出與收件。
<br><sub><a href="https://www.youtube.com/watch?v=wdnxgLSzQDc">Overview / 概覽 0:30</a> · <a href="https://www.youtube.com/watch?v=TQ26dOofnvs">Walkthrough / 完整示範 3:03</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=6u7ZBgJi7BA"><img src="https://i.ytimg.com/vi/6u7ZBgJi7BA/maxresdefault.jpg" alt="cross-device-remote｜30 秒看懂 Mac 提交、Windows RStudio 計算" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/cross-device-remote">cross-device-remote</a></b>
<br>A Mac submits an R job to Windows RStudio and retrieves two group means calculated from eight synthetic readings.
<br>從 Mac 提交 R 作業到 Windows RStudio，再取回以八筆合成讀數算出的兩組平均數。
<br><sub><a href="https://www.youtube.com/watch?v=6u7ZBgJi7BA">Overview / 概覽 0:30</a> · <a href="https://www.youtube.com/watch?v=6mEuAU9DO8Y">Walkthrough / 完整示範 2:00</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=2yx7o8pbXxM"><img src="https://i.ytimg.com/vi/2yx7o8pbXxM/maxresdefault.jpg" alt="百度網盤備份真的還原了嗎？用 SHA-256 驗證｜Baidu Netdisk round-trip check" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/agent-ops-skills-public">agent-ops-skills-public</a></b>
<br>Receipts from a real Baidu Netdisk transfer: the sample downloaded into an empty directory has the original SHA-256.
<br>回讀一次真實百度網盤傳輸的收據：下載到空目錄的示範檔與原件 SHA-256 相同。
<br><sub><a href="https://www.youtube.com/watch?v=2yx7o8pbXxM">Demo / 示範 1:24</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=S-13Qtys5m4"><img src="https://i.ytimg.com/vi/S-13Qtys5m4/maxresdefault.jpg" alt="Runtime Recovery Kit｜游標消失時，怎樣驗證終端已復原？" width="360"></a>
<br><b><a href="https://github.com/lzhs1995/runtime-recovery-kit">runtime-recovery-kit</a></b>
<br>A scratch terminal reports its cursor and focus-event modes before and after reset.
<br>測試終端機在重設前後回報游標與焦點事件模式。
<br><sub><a href="https://www.youtube.com/watch?v=S-13Qtys5m4">Demo / 示範 1:24</a></sub>
</td>
</tr>
</table>

### Pragma · Jui-peng

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=zDE2Fpnpqgo"><img src="https://i.ytimg.com/vi/zDE2Fpnpqgo/maxresdefault.jpg" alt="Pragma 訪客導覽｜從研究流程目錄找到 DID 文獻復現案例" width="360"></a>
<br><b><a href="https://github.com/Jui-peng">Jui-peng</a></b>
<br>A visitor goes from the Pragma community homepage to a research case in the gallery and its related Garden page.
<br>從社群首頁進入案例展示，沿著一個研究案例找到對應的 Garden 頁面。
<br><sub><a href="https://www.youtube.com/watch?v=zDE2Fpnpqgo">Public site tour / 公開網站導覽 1:18</a></sub>
</td>
</tr>
</table>
