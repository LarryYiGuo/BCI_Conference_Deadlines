# 🧠 BCI Conference Deadlines

**Live site:** https://larryyiguo.github.io/BCI_Conference_Deadlines/

A publishing & research tracker for **BCI / EEG / brain-signal** researchers. The home page is a
**tools grid** with a site-wide search; the list page ([`deadlines.html`](deadlines.html)) has three
views, switchable from its top nav — **Conferences · Journals · Datasets** — plus an optional
per-venue **recent-paper index**. Editorial style inspired by
[hci-deadlines](https://hci-deadlines.github.io/) and [ccfddl](https://ccfddl.com/).

## Conferences

- **Live countdowns** to every upcoming deadline, grouped into *Upcoming / TBA / Passed*
- **Registration and submission shown separately** — abstract/registration (blue) and
  full-paper submission (red) get their own countdowns and a per-conference **timeline**,
  so the two dates can't be misread as one; multi-round venues are labeled (*Round 1*, *Cycle 1*)
- **Add to calendar** — Google Calendar link and `.ics` download for every deadline
- **Paper template / author kit** — each venue carries a 📄 **format** link (LaTeX/Word
  template, author kit, or abstract guidelines)
- **Auto-updated** — dates sync weekly from the
  [ccfddl dataset](https://github.com/ccfddl/ccf-deadlines); venues outside it are watched on
  their official sites and flagged when a CFP changes. Closed deadlines move to *TBA*
- **Metrics** — CCF rank, CORE rank, and the Google Scholar h5-index

## Journals

- **53 BCI/EEG-relevant journals**, rolling submission (open year-round, no deadline)
- **Metrics** — JCR quartile, **impact factor**, CCF journal rank and CAS quartile
  (中科院分区), plus publisher and an open-access flag; sorted by impact factor

## Datasets

- **112 public BCI/EEG/MEG/fNIRS datasets**, grouped by era (*Wave 1/2/3*) and filtered by
  **paradigm** (MI / Vision / Emotion / Speech / Cognitive / Sleep / ERP-SSVEP / Clinical)
- Each card shows subject count (**N**), modality, cohort and tags; clinical and
  invasive/consumer-grade datasets are flagged

## Papers (toggle)

- A **📄 Papers** toggle in the nav (Conferences & Journals views) expands a *recent BCI/EEG
  papers* index under each venue card — **213 representative 2021-2026 papers across 57
  venues**, each linking to a Google Scholar search
- Curated from a top-venue paper list plus source-verified parallel search; **fully
  bilingual** (titles + one-line descriptions in EN/中文)

## EEG Atlas

- An **EEG Atlas** button in the nav (after Datasets) opens an interactive atlas mapping
  **EEG waveforms ↔ electrodes ↔ brain regions** — oscillations, evoked paradigms, clinical/
  sleep, abnormal/epileptiform patterns, seizures and artifacts light up a scalp map with a
  schematic waveform; 10-20/10-10 naming toggle and step-by-step electrode placement
- **Schematic illustrations for teaching, not real recordings**; bilingual EN/中文

## Artifact Simulator (beta)

- [`EEG_Artifact_Simulator/`](EEG_Artifact_Simulator/) (English / Chinese, **beta — still being tested**) synthesizes 8-channel background EEG at 250 Hz
  plus twelve common artifacts and states in real time; switch between raw, 0.5–50 Hz and 5–50 Hz
  (the OpenBCI default) to see each one in the waveform, spectrum and band-power map; mains noise
  can be set to 50 or 60 Hz, and the notch filter follows
- Export the 5 s on screen as CSV: the 8 mixed channels plus the same 8 channels of clean EEG
  (250 Hz, µV, unfiltered), to measure artifact removal in MNE-Python
- Four tabs: **simulator** · **removal** (what filtering can and cannot remove, and what to do with the
  rest) · **real recordings** (four annotated 32-channel screenshots, boxes linked to the artifact list) ·
  **notes & sources**
- **The simulator is synthetic, not real data**; the real-recording annotations are read from screenshots

## Processing Pipeline (beta)

- [`EEG_Processing_Pipeline/`](EEG_Processing_Pipeline/) (English / Chinese, **beta**) generates synthetic P300 data in the browser and runs it through filtering, ICA blink removal,
  epoching, xDAWN and shrinkage LDA, with 5-fold cross-validation, ablations, an xDAWN filter-count control
  and a shuffled-label leakage test
- The computational core is checked step by step against SciPy, scikit-learn and pyRiemann; a tested
  MNE + pyRiemann + scikit-learn version of the same pipeline is on the page
- **The data are synthetic, not real recordings**

## Shared

- **Home page** = tools grid (three columns, each tile shows a live count) + **site-wide search**
  (`/` or ⌘K) over conferences, journals and datasets; a result opens the list page at that item
- List page URLs: `deadlines.html?mode=journal|dataset&q=…`; old root links with `?sub=` / `?mode=` / `?q=`
  redirect there

- **EN / 中文** toggle, first-visit language auto-picked by IP (CN → 中文, else English)
- **China-specific ranks are Chinese-only** — CCF and CAS quartile show in Chinese mode
  only; English mode keeps international metrics (conferences: CORE + h5; journals: JCR + IF)
- Color themes shaded by rank/quartile; shareable filter URLs (`deadlines.html?sub=ML,CV&lang=en`)
- **Auto-maintenance** — a weekly GitHub Action syncs deadlines and health-checks the
  conference deadline links, format/template links and dataset source links, opening an
  issue when any breaks

## Data

Pure static site, no build step. All data is in [`data/`](data/):
[`conferences.yml`](data/conferences.yml), [`journals.yml`](data/journals.yml),
[`datasets.yml`](data/datasets.yml), [`papers.yml`](data/papers.yml). Edit the YAML and the
site updates. Conference dates marked *Est.* are projected from past cycles; journal IFs and
quartiles shift yearly — confirm before submitting.

```bash
# local preview
python3 -m http.server 8000   # open http://localhost:8000
```

## License

MIT

---

# 🧠 BCI 会议截稿日历

**在线访问:** https://larryyiguo.github.io/BCI_Conference_Deadlines/

面向 **BCI / EEG / 脑信号** 研究者的投稿与科研追踪。首页是**功能九宫格**加全站搜索;列表页
([`deadlines.html`](deadlines.html))顶部导航三个视图——**会议 · 期刊 · 数据集**,另有可开关的**各 venue 近年论文索引**。风格参考
[hci-deadlines](https://hci-deadlines.github.io/) 与 [ccfddl](https://ccfddl.com/)。

## 会议

- 所有会议下一届截止的**实时倒计时**,按「即将截止 / 待公布 / 已截止」分组
- **报名与截稿分开显示** —— 报名(摘要/注册,蓝)与全文截稿(红)各有独立倒计时 + 时间轴,
  两个日期不会被误读成一个;多轮会议带轮次标签(*Round 1*、*Cycle 1*)
- **一键加日历** —— 每条截稿支持 Google Calendar 链接和 `.ics` 下载
- **论文模板 / author kit** —— 每个会议附 📄 **format** 链接(LaTeX/Word 模板、author kit 或摘要格式说明)
- **自动更新** —— 日期每周从 [ccfddl 数据集](https://github.com/ccfddl/ccf-deadlines) 同步;
  不在该数据集的会议监视官网,CFP 变化即标记;截稿过后进入「待公布」
- **指标** —— CCF 等级、CORE 等级、Google Scholar h5-index

## 期刊

- **53 本 BCI/EEG 相关期刊**,滚动投稿(全年可投,无截稿日)
- **指标** —— JCR 分区、**影响因子 IF**、CCF 推荐期刊目录等级、中科院分区,
  另附出版商与开放获取(OA)标记;按 IF 降序

## 数据集

- **112 个公开 BCI/EEG/MEG/fNIRS 数据集**,按时代(*Wave 1/2/3*)分组,按**范式**过滤
  (运动想象 / 视觉 / 情绪 / 语音 / 认知负荷 / 睡眠 / ERP-SSVEP / 临床)
- 卡片显示被试数(**N**)、模态、cohort 与标签;临床、侵入式/消费级数据集会标记

## 论文(开关)

- 导航栏 **📄 论文** 开关(会议与期刊视图)在每个 venue 卡片下展开*近年 BCI/EEG 论文*索引——
  **213 篇 2021-2026 代表作,覆盖 57 个 venue**,每篇链到 Google Scholar 搜索
- 整理自顶会论文清单 + 带来源核验的并行检索;**完全中英双语**(标题 + 一句话说明)

## EEG 图谱

- 导航栏 **EEG 波形** 按钮(数据集之后)打开交互式图谱,把 **脑电波形 ↔ 电极 ↔ 脑区** 对应起来
  —— 脑节律、刺激范式、临床/睡眠、异常/癫痫样放电、发作、伪迹,选中即在头皮图上点亮并播放示意波;
  支持 10-20/10-10 命名切换与电极放置分步画法
- **波形为教学示意图,非真实记录**;中英双语

## 伪迹模拟器(Beta)

- [`EEG_Artifact_Simulator/`](EEG_Artifact_Simulator/)(中文 / 英文,**Beta,还在测试**)用 8 个电极、250 Hz 实时合成背景脑电和十二种常见伪迹与状态,
  在原始 / 0.5–50 Hz / 5–50 Hz(OpenBCI 默认)三种滤波之间切换,看它们在波形、频谱和频段功率上的样子;
  工频可选 50 或 60 Hz,陷波滤波跟着换
- 屏幕上的 5 秒可以导出成 CSV:8 列混合信号,加同一时刻的 8 列干净脑电(250 Hz,µV,未滤波),
  可以在 MNE-Python 里量去伪迹的效果
- 分四页:**模拟器** · **去伪迹**(哪些能靠滤波去掉、其余怎么处理) · **实图分析**(四张 32 导截图逐个标注,
  标注框与伪迹清单互相跳转) · **其他**(电极选择、幅度校准、来源)
- **模拟器是合成信号,不是真实数据**;实图分析的标注是读截图得出的

## 处理管线(Beta)

- [`EEG_Processing_Pipeline/`](EEG_Processing_Pipeline/)(中文 / 英文,**Beta,还在测试**)在浏览器里合成一组 P300 数据,
  走完滤波、ICA 去眨眼、切段、xDAWN、收缩 LDA,并用 5 折交叉验证、消融、xDAWN 滤波器个数和打乱标签检验每一步
- 计算核心与 SciPy、scikit-learn、pyRiemann 逐步对拍过;页面上附一份测过的 MNE + pyRiemann + scikit-learn 版本
- **数据是合成的,不是真实记录**

## 通用

- **首页** = 功能九宫格(三列,每格带实时计数)+ **全站搜索**(`/` 或 ⌘K),搜会议、期刊、数据集;
  点结果直接打开列表页并定位到那一条
- 列表页地址:`deadlines.html?mode=journal|dataset&q=…`;根目录带 `?sub=` / `?mode=` / `?q=` 的旧链接会自动转过去

- **中英文切换**,首次访问按 IP 自动选语言(中国 → 中文,其他 → 英文)
- **中国特有评级仅中文显示** —— CCF 与中科院分区只在中文模式出现;英文模式只留国际指标
  (会议:CORE + h5;期刊:JCR + IF)
- 颜色按等级/分区深浅;过滤条件可分享(`deadlines.html?sub=ML,CV&lang=en`)
- **自动维护** —— GitHub Action 每周同步截稿日期,并对会议官网、format 模板链接、数据集源链接
  做健康检查,失效自动开 Issue

## 数据

纯静态站点,无构建步骤。所有数据在 [`data/`](data/):
[`conferences.yml`](data/conferences.yml)、[`journals.yml`](data/journals.yml)、
[`datasets.yml`](data/datasets.yml)、[`papers.yml`](data/papers.yml),改完 YAML 即生效。
会议标「预估」的日期为按往年规律推测;期刊 IF 与分区逐年变动,投稿前请复核。

```bash
# 本地预览
python3 -m http.server 8000   # 打开 http://localhost:8000
```

## License

MIT
