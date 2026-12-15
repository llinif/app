# 首个力量举模板：许可、证据来源与可落实边界

> 调研日期：2026-12-15。对应研究票 #4「查清首个力量举模板的许可与证据来源」。本笔记是选型前的证据快照，不是用户决定、模板选定或法律意见；#5 需要自行取舍。以下列出实际读到的一手文本、只读到摘要的论文，以及未能读取的页面。

## 1. 结论先行

1. **可核对许可且有完整力量举处方的最强候选，是 depot.fitness 在 GitHub 公开的 depot-strength-programs 数据快照。** 仓库 HEAD 为 915ac6bd5dc9ed5d8a71e1b35ffdf505ae7e577f；实际发布内容的 commit 为 0f38e0e582400b33c00971644013994f7b04fa4c，提交时间为 2026-10-13T19:11:18Z（[GitHub commit](https://github.com/AlonDrilich/depot-strength-programs/commit/0f38e0e582400b33c00971644013994f7b04fa4c)）。该 repo 根 LICENSE 是正式 CC BY 4.0 文本；所核 README 标版本 2026.10.13，并声明数据集 CC BY 4.0。因此，在保留署名等许可条件的前提下，内容可用于复制、分享及改编（含商业闭源 App 的内容层）；许可并不要求开放 App 源代码，也不授权名号或暗示背书。
2. **五份免费完整处方中，Classic 5×5 Strength 是唯一在数据目标字段中只列力量目标的条目。** 数据集元信息为 12 周、每周 3 个训练日；按 A/B/A 一周循环，CSV 给出深蹲、卧推、杠铃划船、过顶推举、硬拉的动作、固定组次和组间休息。数据集记录每周总工作组 41；这是处方量，不是用户实际完成量或效果。它属于有训练细节的可改编文本，但**不是一套完整到可直接自动调重/自动调整的规则**：未规定初始重量、热身、%1RM、RPE/RIR、停滞定义、减载后如何回升、健康筛查等。
3. **版权许可不等于科学验证，也不等于没有安全性缺口。** 该数据集的 README 自己强调库描述的是被处方的文本，不是实际训练结果或总体样本。本次检索未找到针对这一精确模板的对照干预试验或独立效果评价；这不证明它不存在，也不能推出它无效。ACSM 2026 健康成人抗阻训练立场声明支持渐进超负荷、较高负荷、足够频率和总训练量等一般原则；但主张达到足以接近力竭的程度去用力，不要求每组力竭；对于精确 RPE/RIR 目标、力竭、组结构、动作时长、周期化的证据并不支持一套普适至优方案。它不能证明某份 5×5 最强，也不是医学安全认证。
4. **可落实的结论是「已有可授权的科学邻接文本，尚非经验证模板」。** 若后续 #5 选择改编，许可合规和科学依据要分开处理：来源、版本、原作者署名、修改声明可随 App 保留；未规定的参数必须标为未知或项目原创设计，不可伪称来自 depot 或 ACSM。若需要每组负荷/自动调整都可解释、可验证，一个备选路径是以公共指南原则原创项目自己的表达与调整规则，做可用性和安全评审；这同样不能直接宣称效果已被试验证实。

## 2. 证据等级与检索边界

| 标记 | 材料 | 在本笔记中的用法 |
|---|---|---|
| L1 规范性一手 | 实际 LICENSE 原文、固定 commit 的 README、程序处方 CSV；Creative Commons 官方法律文本 | 支持许可条款、数据内容、版本及字段含义；不是疗效或安全证据 |
| S1 权威指南/概述 | ACSM 2026 立场声明（PMC 开放正文，本文只选择性核读摘要、主要结果与讨论段落） | 支持一般训练原则及证据分歧的概览；不逐项审计其纳入的综述 |
| S2 系统综述/立场背景 | 仅读到 PubMed/NCBI 摘要的系统综述或 2009 立场声明摘要 | 可报告纳入研究数量、比较方向和摘要限定；未读全文，不展开方法学细节 |
| S3 初级观察/小样本 | 仅读到摘要的 RPE/RIR 与速度相关研究 | 说明概念有初步证据及样本边界，不当作普适剂量或模板验证 |
| 非有效性证据 | 作者实践、商业产品标签、代码内查表、可许可本身 | 仅说明存在、机制或来源背景；不能证明最佳、有效或安全 |

- **实际读到**：候选仓库的 LICENSE、README、固定版本 CSV、相关软件文件片段或全文；四类 CC 官方英文法律文本的授权及条件段；ACSM 2026 PMC 正文的上述主要段落。
- **仅读到摘要**：下列 2009 年立场声明、系统综述、2016 及 2017 年 RPE 研究。使用 NCBI Eutilities 的 PubMed 记录核对书目信息（[efetch 接口示例](https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=28834797,35044672,41843416,26049792,27243918,28933024,29470825,19204579&retmode=xml)）；没有据此声称读过论文全文。
- **检索限制**：这是定向的来源尽职调查，不是系统综述；未查遍全球所有计划、数据库、商标或法律管辖。depot.fitness 的动态数据页、about、terms 及具体模板页在本次请求均返回 404，因此未读到官网动态条款；依赖 GitHub 固定快照。

## 3. 许可：能做什么，不能推出什么

### 3.1 条款对照（实际读取 Creative Commons 官方英文法律文本）

| 许可类型 | 对复制、改编与再分发的含义 | 对开源 App 的设计含义 | 一手来源 |
|---|---|---|---|
| **CC BY 4.0** | §2(a)(1) 授予复制、分享原件及生产、复制、分享改编作品的权利，含商业场景；须按 §3(a) 署名、给链接、标修改。 | 可用在闭源/商业 App 的内容层；必须把署名、许可链接和修改说明当产品规范，不可称为原作者背书。 | [官方 legalcode.txt](https://creativecommons.org/licenses/by/4.0/legalcode.txt)、[法律文本 HTML](https://creativecommons.org/licenses/by/4.0/legalcode.en) |
| **CC BY-SA 4.0** | §2(a)(1) 同样允许改编与分享；§3(b) 要求分享所制作的改编材料时适用相同版权要素的 CC 许可、后续版本或兼容许可，并提供该许可链接。 | 不是「不准商用」；但若 App 分发改编内容，ShareAlike 义务会约束该改编的分享方式，不能仍假设仅署名即可。与独立程序代码的边界需按实际混合作品判断，不能据此断言一定传染闭源代码。本笔记不提供法律结论。 | [官方 legalcode.txt](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt) §2、§3(b) |
| **CC BY-NC 4.0（及含 NC 的 BY-NC-SA）** | §2(a)(1) 只授予为非商业目的复制、分享原件及生产、分享改编；§1 将 NonCommercial 定义为并非主要为商业利益或金钱报酬而作。 | 默认不适合有收费、广告等商业目的的 App 内容；是否属于 NC 依赖具体使用，不能把「代码开源」当作 NC 豁免。若有商业分发计划，应取得单独授权或避开该内容。 | [BY-NC 官方 legalcode.txt](https://creativecommons.org/licenses/by-nc/4.0/legalcode.txt) §1、§2(a)(1) |
| **CC BY-ND 4.0** | §2(a)(1) 允许复制、分享原件以及生产、复制改编材料，但**不允许分享改编材料**；§3(a) 的署名适用于分享原件。 | 可在署名等条件下原样分享；要公开发布修改后的中文释义、重构训练流程或其他改编，不应假定 ND 允许。只有内部制作/复制并非当然可继续分发。 | [官方 legalcode.txt](https://creativecommons.org/licenses/by-nd/4.0/legalcode.txt) §2(a)(1)、§3(a) |

**共同边界（CC BY 4.0 及同类 4.0 文本已核）**：§2(a)(6) 不允许暗示原作者与使用者有关联、赞助、认可或官方地位；§2(b)(1) 精神权、公开权等不由本许可授予（法律允许范围内有豁免）；§2(b)(2) 专利及商标权不在许可范围内。§5 为按现状、无保证，包括不保证适合特定目的或准确；这既说明许可不是科学验证，也不替代产品安全、责任与合规评估。§6 有违约终止与纠正机制，别把「不可撤销」误读为可不受条件使用。[CC BY 4.0 原文](https://creativecommons.org/licenses/by/4.0/legalcode.txt)

### 3.2 直接候选核查

| 项目/快照 | 实际许可与能用的部分 | 判断 |
|---|---|---|
| **AlonDrilich/depot-strength-programs**（发布快照 0f38e0…） | 根 [LICENSE](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/LICENSE) 为完整 CC BY 4.0；[README](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/README.md) 和作者关联的 [depot-fitness-mcp 说明](https://github.com/AlonDrilich/depot-fitness-mcp) 均指向数据 CC BY 4.0。5 份全量免费计划 + 其余聚合统计；本次备选主要看力量目标模板。 | **首选可授权文本候选**，有完整处方细节和明确许可；科学有效性与完整自动调整没有随之获得。 |
| **classy-giraffe/BuffBook** | [README](https://github.com/classy-giraffe/BuffBook) 与 [LICENSE](https://github.com/classy-giraffe/BuffBook/blob/cbe5ad1670406e4402217edfb82d2c56af7e8631/LICENSE) 确认为 CC BY-NC-SA 4.0；实际条文允许 NonCommercial 的前述权利。 | 有 NC、SA 两项约束，不符无约束商业再分发的候选要求；README 定位为增肌 wiki，非首选完整力量举计划。 |
| **alexcheuk/proof-531** | [README](https://github.com/alexcheuk/proof-531) 称 5/3/1 + BBB 跟踪；[LICENSE](https://raw.githubusercontent.com/alexcheuk/proof-531/main/LICENSE) 是 Source Available 风格的自定金限制，仅个人非商业查看、研究、运行；源代码或二进制的分发、再许可及商业使用须作者书面许可，改与不改均受约束。 | 不符可以自由再分发的开源许可条件；方案训练内容、商标与再分发权也未随追踪软件一并证明，排除直接用作模板内容。 |
| **mohamadSherif/OpenFitness** | [README](https://github.com/mohamadSherif/OpenFitness) 与 LICENSE 为 CC0；仓库只有许可和未来数据共享格式草案。 | 可自由使用软件/文件的部分不等于有可实施的训练处方；没有所需组次、频率或进展规则。 |
| **mladenjovanovic/STMr** | [DESCRIPTION](https://raw.githubusercontent.com/mladenjovanovic/STMr/master/DESCRIPTION) v0.1.7 标明 MIT + file LICENSE；README 自述 R 工具箱，以 Epley/Brzycki 等估算、调整、进展和方案生成函数为主。 | 是软件工具许可，不是已整理好的力量举模板；未查到独立效果验证，默认估算系数也不是科学推荐剂量。 |
| **engineering-this/RPEcalc** | 根 [LICENSE](https://raw.githubusercontent.com/engineering-this/RPEcalc/master/LICENSE) 为 MIT；实际 [app.js](https://raw.githubusercontent.com/engineering-this/RPEcalc/master/app.js) 内嵌 RPE×reps 百分比表，用 1RM 估目标重量。 | MIT 使代码可再使用，但只是计算器，不是完整训练方案；查表值未见其原始科学来源，不应作为模板处方科学证据。 |
| **mattwelson/gzclp** | [LICENSE](https://raw.githubusercontent.com/mattwelson/gzclp/master/LICENSE) 为 2017 的 MIT 软件许可；README 介绍 GZCLP 跟踪，并指向原方法讨论帖。 | 许可证覆盖软件代码，不能推定原作者方法、文本或 GZCLP 名号已授权；未把论坛方法稿当作已核实模板纳入。 |

### 3.3 若选 depot：许可落实清单

- **固定许可原件与出处**：锁定 commit 0f38e0e582400b33c00971644013994f7b04fa4c（而非浮动的 main）。LICENSE blob `da6ab6cc8f333d7e89a99812866df8f24374d47c`，README 版本 2026.10.13；README 说明这是快照并提示比较版本。上游 main 在 2026-11-09 有更新（含 Zenodo 徽章），未来条款或内容需重新核验。
- **署名与许可通知**：按 CC BY 4.0 §3(a)(1) 保留适用的创作者身份、版权、许可提示、无保证提示、原件 URI；标注是否修改及先前修改；在合理方式下保留先前修改标记，并给出当前适用许可的名称/链接。App「关于与数据来源」页与随包第三方通知适合承载这些信息；作者指定的准确署名应取自 README/CITATION.cff 原文，本次不臆造。仅加一个库名或源链接通常不等于完成全部条件。
- **修改透明**：把 depot 处方与项目自行补的规则区分开；比如若添加热身、初重流程、RPE、自动减载阈值，应写「项目改编/原创新增，非上游已验证内容」，注明原作者不为这些修改背书。
- **名号与背书**：§2(b)(2) 不授权商标；不把 App 叫成 depot、depot.fitness 官方产品，不用其名称/标识宣传为认可。中性写「训练数据分析自 depot.fitness Strength Programs，按 CC BY 4.0」并署名不等于背书。**5×5 是否为注册商标本次未查，不对其注册状态下结论**；不把通用数字或动作名称的可用性混同于对某品牌名号的使用。
- **授权链 diligence**：CC 许可证只覆盖许可人有权许可的权利（§1 Licensed Rights 定义）。该快照未见逐份原始投稿授权文件或独立贡献者权利声明；虽发布者归属、仓库 LICENSE 和官方关联文档提供强证据，发布者是否已覆盖全部上游作者权利，不能由本次公开文本自行证明。商业发布前可向维护者索取/确认投稿与再授权许可链；这不等于当前已发现许可无效。depot-fitness-mcp 说明 Pro 为付费数据解锁、代码不开源，也提示「文档 MIT」不覆盖数据和付费边界。
- **程序与数据库分开**：CC BY 4.0 §4 补充 sui generis database rights；翻译/改编的数据应与 App 原创代码分开记录来源许可，不把 CC BY 误称软件 copy-left。开源 App 自身许可证由项目另行决定，本笔记不替它选。

## 4. depot 数据快照、处方可落实细节与缺口

### 4.1 数据来源等级

README 对数据性质的限定比营销描述更有用：这是**被处方内容库**，不是对真实人群的观察性样本，不能推断训练者普遍会练或会这样练；programs.csv 统计覆盖 101 个计划，但**只有五份免费计划全量提供 CSV 处方，其余是汇总级记录**。README 明确：周期以「一周、重复 duration_weeks」描述；各组次不含热身；进展说明可为自由文本；没有计划规定 RPE 或 RIR；进展规则不证明有效性。故数据集是 L1 原文来源，不是 S1/S2 临床干预证据。

固定发布树（[GitHub tree](https://api.github.com/repos/AlonDrilich/depot-strength-programs/git/trees/0f38e0e582400b33c00971644013994f7b04fa4c)）关键文件：

| 文件 | Git blob SHA（可核内容） | 用途 |
|---|---|---|
| [README.md](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/README.md) | 764f5204fcc1b5b2f97540cb1f4d5dbf349bdd7c | 许可、方法、版本、字段语义与限制 |
| [LICENSE](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/LICENSE) | da6ab6cc8f333d7e89a99812866df8f24374d47c | CC BY 4.0 官方文本 |
| [programs.csv](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/programs.csv) | 96ad3442c479f15aa3dafb3989387664eb440c5f | 计划级元信息、目标与摘要 |
| [prescriptions-free-programs.csv](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/prescriptions-free-programs.csv) | 4c96ee62d28f4f1b19a9bc21f8b7a3d99dba1ca4 | 五份免费计划的逐行动作处方 |
| [exercises.csv](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/exercises.csv) | b3b6ad84fceb1b34e96b1fc540e2c60c6ba5ec9a | 动作规范标识的参考；本次逐项力量行以处方 CSV 为准 |
| [CITATION.cff](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/CITATION.cff) | 05ed11aef2e47b9b9788304bdfa65fcc5881c0ba | 引用信息；未来开发应从中如实取值 |

固定快照的五个完整免费条目（只用于说明候选范围，不替 #5 排序）：**Classic 5×5 Strength** 为 12 周、3 训练日、力量目标、杠铃/全健身房；**PPL Beginner Program** 8 周、3 训练日；**Full Body Beginner** 8 周、3 训练日；**Bodyweight Anywhere** 8 周、4 训练日；**Dumbbell Only** 10 周、4 训练日。数据统计分别为 41/41/42/73/64 个每周工作组；其中有些目标同时含增肌或一般健身，不能把它们都叫作纯粹力量举计划。来源：[programs.csv](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/programs.csv) 与 [README](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/README.md)。

### 4.2 Classic 5×5 Strength 的逐行处方

以下来自固定快照 prescriptions-free-programs.csv 的 `strength-5x5` 行组。数据标签自身写 Classic 5×5 Strength，属该数据来源的名称；不表示本笔记替该品牌做商标结论。各列为数据字段，**组内次数是每次 5 次，合计组数需单独算**；rest_seconds 保留原值（秒）。

| 周内第几训练日（day_number） | 日名与主题（day_name / day_focus） | 动作（exercise_name 原文） | 工作 sets | 每组 reps | 次数类型（reps_kind） | 组间 rest_seconds |
|---|---|---|---:|---:|---|---:|
| 1 | Workout A（Squat & Bench） | Barbell Squat | 5 | 5 | fixed | 240 |
| 1 | 同上（Squat & Bench） | Bench Press | 5 | 5 | fixed | 240 |
| 1 | 同上（Squat & Bench） | Barbell Row | 5 | 5 | fixed | 180 |
| 2 | Workout B（Squat & OHP） | Barbell Squat | 5 | 5 | fixed | 240 |
| 2 | 同上（Squat & OHP） | Overhead Press | 5 | 5 | fixed | 240 |
| 2 | 同上（Squat & OHP） | Deadlift | 1 | 5 | fixed | 300 |
| 3 | Workout A（Squat & Bench） | Barbell Squat | 5 | 5 | fixed | 240 |
| 3 | 同上（Squat & Bench） | Bench Press | 5 | 5 | fixed | 240 |
| 3 | 同上（Squat & Bench） | Barbell Row | 5 | 5 | fixed | 180 |

- **处方量**：一天 A 为 15 个工作组，一天 B 为 11 个工作组，再一天 A 为 15 个，合计一周 41 个工作 set，与计划汇总一致。Deadlift 是 1 组还是多组必须按 1×5 保留；不可因为别项 5×5 而改成 5 组。
- **安排**：元信息为 3 training days/week、duration_weeks=12；顺序是 A → B → A，然后下一周重复。数据没有给固定星期几或休息日间隔；不宜自行画成周一/三/五。若机械按一周重复，则第 3 日 A 后紧接 next week 的 A，连续两个训练日都含 A 的全部动作；这是对文本循环的顺序后果，不等于已经查明作者的真实恢复编排，也不应擅自插入未写明的恢复周。
- **进展原文**：

> Add 2.5kg to every lift every session. When you stall, deload by 10% and work back up.

  对应同一快照 CSV 的 `progression_note`。英文「every lift every session」和「stall」「work back up」都是自由文本；下面单列它们留下什么。

### 4.3 可执行到哪一步：字段、未知和不可代填

| 实现关注点 | 数据集实际给了什么 | 不能从这份材料推出的内容 / 若补齐应标为何种假设 |
|---|---|---|
| 训练日、动作与顺序 | 每周三个有序训练日 A/B/A；5 个不同杠铃动作；A 重复两次；动作规范 ID（back-squat、bench-press、barbell-row、overhead-press、deadlift） | 星期几、A→A 周际连续是否应调整、请假/缺训如何补、是否有热身或技巧练习均未给。规范化 ID 不等于动作教学/安全筛查已审核。 |
| 组次、休息、节奏 | 9 行动作处方；固定 5×5，硬拉 1×5；组间 180–300 秒；进度规则为文本 | 未定义每次动作速度/节奏、是否力竭、RPE/RIR、呼吸或 Valsalva、疼痛/异常反应停练规则。不能从 5 次直接推定 %1RM 或 RIR。 |
| 起始重量与递增 | 每次训练每个动作加 2.5 kg 的文字规则 | 没有初重、测试流程、可用器械最小增量、四舍五入、是否适用于 1×5 硬拉、技术合格后何时加重等。2.5 kg 规则是上游文本，不是科学通用常量；初重与舍入若实施须原创决策，不能伪托来源。 |
| 停滞、减载与回归 | 停滞则减载 10%，再练回去 | 未定义怎样算 stall（连续几次未达哪个目标、是否只算 A 或所有动作、若只个别动作失败是否全计划减）、减哪个基数、如何舍入、维持几周、每次回升多少、是否停加重。10% 是该文本的具体内容，未找到它来自何种试验或指南的精确剂量证据；是待验证设计点。 |
| 周期化与 12 周终点 | 版本标 12 周，重复一周模板；有被动的 stall 文字 | 未提供计划性恢复周、线性/波动周期、终点测试、12 周后去向，也无自动动态调整程序；不能把循环 12 周说成 12 个不同阶段或已证实的周期化。 |
| RPE、自动调节与效果反馈 | README 明确没有程序规定 RPE 或 RIR | 不得在模板标签中宣称 RPE 处方；若 App 新增，须作为原创功能并说明阈值来自何处、如何测试和告知用户；不能把自行填的表当作者原文。 |
| 用户画像与安全 | 标 beginner，数据只陈述文本设计 | 未给年龄/疾病/训练经历筛查、伤病史、技术标准、妊娠等特殊人群边界、临床转介规则、效果指标。健康成人指南不能给所有患者或未成年人开绿灯；App 不能仅凭标签宣称普适。 |

## 5. 科学证据：哪些原则有支持，哪些只是邻接

### 5.1 2026 ACSM 健康成人抗阻训练立场声明（S1）

Currier 等，**Resistance Training Prescription for Muscle Function, Hypertrophy, and Physical Performance in Healthy Adults: An Overview of Reviews**，官方发表期刊为 *Medicine & Science in Sports & Exercise* 58(4):851–872（2026），DOI [10.1249/MSS.0000000000003897](https://doi.org/10.1249/MSS.0000000000003897)，[PubMed 41843416](https://pubmed.ncbi.nlm.nih.gov/41843416/)，[PMC 全文 PMC12965823](https://pmc.ncbi.nlm.nih.gov/articles/PMC12965823/)。摘要报告纳入 137 篇系统综述、超过 30,000 名健康成人（≥18 岁且无已定义疾病，覆盖不同训练状态），抗阻训练干预至少 6 周，纳入综述的干预跨约 6–52 周；主要结局包括力量、肌肉量/功能、功率和身体功能表现。**已读范围**是 PMC 摘要、主要结果和讨论段落，未逐篇核对 137 篇原始综述或各效应量。

- 相较不运动，抗阻训练在多个适能终点有获益；指南概述强调最终处方需适配目标、能力、依从性与安全，并非每个参数存在唯一最优。
- 对**力量**，摘要/结果段强调渐进超负荷、较高负荷（概述所引证据涉及 ≥80%1RM 一类高负荷）、全活动范围、足够训练量与频率等。对**增肌**，总训练量是重要变量；精确最小/最优周组数不能由该综述定死，收益可递减。不能把「每周至少若干组/某个次数区间」直接当成通用阈值。
- **渐进超负荷不必只等于每次加固定公斤数**：指南讨论可增加负荷、次数/容量、频率、动作选择或动作时长等，或通过定期测试及主观用力量表调整相对和绝对负荷。对健康成人，维持进展对长期获益重要；但具体加多少、多快、何时必须加重，不能由一般原则推出本计划「每 session +2.5 kg」为普遍最佳。
- **频率**：足够每周频次是原则；在总容量相当时差距趋于缩小，频率的独立剂量效应与最优值仍有不确定性。因此一周三次不是天然优于其他频率；A/B/A 每周三练是可实施安排，但并非已证最优。
- **力竭与 RPE/RIR**：无需每组做到 momentary failure；足够接近力竭的用力可能取得训练刺激，但精确 RPE/RIR 目标及不同人校准的证据不足。这里不写死任何「合格 RIR 区间」作 App 默认处方。若 RPE 用于调节负荷，定位为辅助监测与个体校准，而不是普适真值。
- **周期化与其他变量**：对健康成人的一般增力/增肌，没有稳定显示复杂周期化必需优于非周期化；力竭、器械/复杂度、组结构、节奏等也未一致决定效果。训练状态与目标可能改变结论，不可反推「随便练都行」「linear 5×5 已验证」。固定重复模板的适用期、停滞时调整方案仍需具体验证。
- **引用与再利用分开**：本次打开 PMC 页面看到该开放获取页面标 CC BY-NC-ND 4.0。可阅读、引用和讨论，不把 NC-ND 页面正文/表格/图片直接搬进要公开发布或商业化的 App；事实和一般原则可作科学参考，App 应采用项目原创表达，是否使用其他许可文本需单独查。期刊官网/PMC显示时的许可状态未经法律核验，不在本笔记复制文章表格。

### 5.2 2009 年立场声明的历史参考（S2，摘要限定）

American College of Sports Medicine，**Progression Models in Resistance Training for Healthy Adults**，*Med Sci Sports Exerc* 41(3):687–708（2009），DOI [10.1249/MSS.0b013e3181915670](https://doi.org/10.1249/MSS.0b013e3181915670)，[PubMed 19204579](https://pubmed.ncbi.nlm.nih.gov/19204579/)。只读摘要。它把渐进超负荷作为针对目标的必要条件，按训练状态给出 RM/训练频率进阶建议，并提到在达到规定次数目标时增加负荷；其具体新手次数区间和频率等数值属于当时立场、针对健康成人，不是本模板的临床试验证据，也不应盖过 2026 更新对多种剂量和不确定性的综合。其有用原则是「根据目标、能力及训练状态进展」，不是把单次 +2.5 kg 或任意固定处方从指南中倒推出来。

### 5.3 频率、休息、负荷与周期化的综述（S2，全部仅摘要）

1. **频率** — Grgic 等，*Effect of Resistance Training Frequency on Gains in Muscular Strength: A Systematic Review and Meta-Analysis*，*Sports Med* 48(5):1207–1220（2018），DOI [10.1007/s40279-018-0872-x](https://doi.org/10.1007/s40279-018-0872-x)，[PubMed 29470825](https://pubmed.ncbi.nlm.nih.gov/29470825/)。摘要纳入 22 项研究；总体频率有显著效应，但把总容量纳入比较后不显著（摘要报告 p=0.421），作者倾向解释为多数效果由容量驱动；多数证据来自未训练者，训练者需更多研究。它不支持直接从「一周三练」推出增益更大，也不否定在容量合适时采用一周三练。
2. **组间休息** — Grgic 等，*Effects of Rest Interval Duration in Resistance Training on Measures of Muscular Strength: A Systematic Review*，*Sports Med* 48(1):137–151（2018），DOI [10.1007/s40279-017-0788-x](https://doi.org/10.1007/s40279-017-0788-x)，[PubMed 28933024](https://pubmed.ncbi.nlm.nih.gov/28933024/)。摘要纳入 23 项研究、491 名参与者（413 男/78 女）；极短休息（<60 秒）仍可增力，但较长休息（>2 分钟）似乎更利于最大化训练者力量，未训练者较短至中等休息可足够。它使 180–300 秒休息对希望减轻短休息限制的人看来合理，不能证明该模板每个动作必须休息这些秒数，也不能把一个训练者研究背景下的结论直接当作新手最优剂量。
3. **高低负荷与力竭条件** — Schoenfeld 等，*Strength and Hypertrophy Adaptations Between Low- vs. High-Load Resistance Training: A Systematic Review and Meta-analysis*，*J Strength Cond Res* 31(12):3508–3523（2017），DOI [10.1519/JSC.0000000000002200](https://doi.org/10.1519/JSC.0000000000002200)，[PubMed 28834797](https://pubmed.ncbi.nlm.nih.gov/28834797/)。摘要报告纳入 21 项研究，比较低负荷（≤60%1RM）与高负荷（>60%1RM），各研究所有组均练到暂时肌肉力竭；力量增益更倾向高负荷，肌肥大差异不显著，均有健康成人及至少约 6 周等条件。这支持为最大力量目标提供足够高刺激有理由，但不支持只要做 5 次即为高负荷，更不支持模板的力竭或最优性。该综述条件不是本模板条件（模板未规定 %1RM 或力竭）。
4. **周期化** — Moesgaard 等，*Effects of Periodization on Strength and Muscle Hypertrophy in Volume-Equated Resistance Training Programs: A Systematic Review and Meta-analysis*，*Sports Med* 52(7):1647–1666（2022），DOI [10.1007/s40279-021-01636-1](https://doi.org/10.1007/s40279-021-01636-1)，[PubMed 35044672](https://pubmed.ncbi.nlm.nih.gov/35044672/)。摘要报告 35 项研究、容量配平比较；周期化相对非周期化在 1RM 上效应小（报告 ES 0.31，95%CI 0.04–0.57，p=0.02），肌肥大差异不显著（ES 0.13，CI −0.10–0.36，p=0.27）。线性与波动周期在力量上合并效应倾向波动（ES 0.31，CI 0.02–0.61，p=0.04）；分层训练者波动 vs 线性的估计接近边界（ES 0.61，CI 0.00–1.22，p=0.05），未训练者不显著，肌肥大不显著；作者解释训练者可能更受益于更频繁变化，新手可能不必要。均为摘要所见，未核原始研究偏倚，不能据此说「线性 5×5 不如波动」或「非周期固定 12 周无效」；但也不能用「周期化高级」给简单重复模板加未经验证的正当性。简单模板的停滞规则是本计划唯一动态机制，却缺定义。

### 5.4 RPE/RIR 与训练经验的初步证据（S3，仅摘要）

1. **Zourdos 等**，*Novel Resistance Training-Specific Rating of Perceived Exertion Scale Measuring Repetitions in Reserve*，*J Strength Cond Res* 30(1):267–275（2016），DOI [10.1519/JSC.0000000000001049](https://doi.org/10.1519/JSC.0000000000001049)，[PubMed 26049792](https://pubmed.ncbi.nlm.nih.gov/26049792/)。摘要为 29 人：15 名有经验者（训练龄均值约 5.2±3.5 年）与 14 名新手（约 0.4±0.6 年），在深蹲 1RM 后做 60/75/90%1RM 单次及 70% 的 8 次，研究新式 RPE 与 RIR 的对应（RPE10 对应 0 RIR、RPE9 对应 1 RIR，余类推）；速度与 RPE 为负相关、经验者与新手高强速度存在差异。支持这是一个用于抗阻训练、关联 RIR/速度的实用自评工具；不是对任何计划或自动负荷算法的外部验证，未见此处有跨动作、多周期或长期临床结局，不能把单一深蹲研究外推到所有动作/新手或硬编码「必须到某 RPE」。
2. **Helms 等**，*RPE and Velocity Relationships for the Back Squat, Bench Press, and Deadlift in Powerlifters*，*J Strength Cond Res* 31(2):292–297（2017），DOI [10.1519/JSC.0000000000001517](https://doi.org/10.1519/JSC.0000000000001517)，[PubMed 27243918](https://pubmed.ncbi.nlm.nih.gov/27243918/)。摘要样本仅 15 名力量举者（3 女、12 男，平均约 28.4±8.5 岁）；各动作测 1RM，记录所有组 RPE，横断相关显示各动作 %1RM 与 RPE 相关约 r=0.88–0.91；1RM 时 RPE 均值约 9.6–9.7，作者仍认为 RPE 是实用工具但**不能替代 %1RM**，负荷—速度曲线存在个体差异。支持有经验力量举者可用 RPE 监测，不支持一般新手可以未经校准就精确靠 RPE 反推训练负荷；样本与设计不支持因果、长期增力或本模板验证。

### 5.5 把证据映射回模板特征

| 数据集的写法/候选特征 | 可用的科学依据 | 证据不能承担的主张 |
|---|---|---|
| 杠铃深蹲、卧推、硬拉加推举/划船，复合动作，每周 3 次 | 渐进刺激、足够频率/容量、较大负荷对力量有一般支持；动作学习与负担需个体适配 | 「这五个动作组合是唯一或已试验最有效」；不能证明 A/B/A 日程最佳。 |
| 每组 5 次，多组 | 力量目标的高负荷训练有支持；2026 指南不要求千篇一律 | 数据未规定 %1RM、动作速度、离力竭距离，因此不能断言实际是高负荷/刚好足够或每组必须力竭。 |
| 休息 180–300 秒 | 较长休息对训练者最大化力量可能有用 | 并非唯一有效休息，对未训练者或本模板中每项动作的最优区间未证实。 |
| 每训练日加 2.5 kg | 渐进超负荷与负荷个体化是原则 | 未发现精确到本规则的研究；非所有动作可等量加、长期新手未必需要或能够每 session 加；需技术、器械和个体反应校验。 |
| 停滞减 10% 后练回、12 周循环、无明确恢复周 | 反应性减量是合理设计假设；周期化不必复杂 | 未找到「stall」定义或减载 10% 的精确试验证据；没有证据证明无计划恢复周有害或安全，只能列为未知。 |
| 未写 RPE | 不把不存在的指标包装成处方；RPE 研究只提供有限校准证据 | 既不因「作者没写」而无效，也不能靠自创 RPE 数值就变得科学验证；RPE 可有可无、需个体校准。 |

## 6. 对后续规格（非本轮实现）的含义

1. **模板实体先存事实，不存臆测默认值**：每组/次数/休息、A/B/A 顺序、12 周、原始进展说明与版本应为来源字段；缺失的初重算法、RPE、停滞阈值、技术/健康筛查保持空值并让规格明确声明。UI 不显示看似由上游给出的 1RM%、RPE 或最佳周期。若以后填默认值，每一值的 origin 应标为项目设计/专业审核/临床规则，而不是数据源。
2. **证据定位与许可声明分开显示**：「授权：CC BY 4.0（固定版本）」与「有效性：一般抗阻训练原则有科学支持，该精确模板未找到直接验证；不保证结果」是两类信息。不写「ACSM认证」「临床验证」「最佳」。可要求用户基于医生/运动专业建议调整，但不能把免责声明当作安全性证据或代替筛查设计。
3. **来源可追溯是产品数据**：至少保留上游 URL、版本 commit、许可链接、作者指定署名、修改历史；当 App 更新规则或翻译表格时继续展示先前修改指示。若选了别的计划，同样逐项查它自己的许可，而非只信本笔记这轮检索。
4. **若目标是首个可运行模板，#5 应把内容和证据负担一起评估**：depot 候选优势是直接可核许可及已写好的力量处方；主要短板是缺初重/自动调重关键定义、无直接试验、存在健康安全边界未知。需要决定的是接受「仅展示并记录、把调整留给用户/专业人员」，还是投入自行设计可验证规则；不能把「数据许可齐全」等同于「自动个性化已经设计完成」。
5. **若需要比一个候选更稳的可验证实现，应另做原创备选而非灌入名人计划**：先基于公共权威指南提出最少原则，再定义自己的动作进度、记录与提醒；执行可用性、安全、依从性测试，效果声明必须与实际验证匹配。此备选并非本次已在仓库选择的方案，#5 仍需决定；也不应为了凑「科学」而堆高门槛的未读论文。

## 7. 如有必要：以公共一手原则为依据的原创备选路径

以下仅说明「允许在可许可候选不足时」如何避免无许可抄袭；本次实际找到了可授权候选，故这不是必须新建模板的建议，更不是替用户选型。

**可引用为原则（经本笔记核实范围）**：抗阻训练总体可改善健康成人的力量等功能；长期继续进步通常以渐进超负荷为原则；负荷/次数/频率/容量需围绕目标与训练状态个体化；足够接近力竭的努力可能获得训练刺激，不要求每组力竭；休息、周期化等没有单一普适最优。引 ACSM 2026 作为原则的评论来源，不复用 NC-ND 正文表格或图片，不伪称它验证本项目。

**必须由项目原创设计的部分（不是来源事实）**：具体动作顺序、起始重量确定、每组努力程度采集方式、每次何时加量/减量以及如何回退、暂停/不适时怎么处理、筛查和转介流程、提醒依从性设计。它们可来源于合格运动/医疗专业人员的设计审查与可用性测试，不能仅仅引用某研究就证明安全有效。若采用 RPE/RIR 作为用户自评，仅作为可校准的辅助信息；不设未经检验的硬阈值，不用未经验证的查表自动推出负荷。若采用简化的线性加量，应说明它是设计选择，并考虑动作/器械可用增量和个体差异；10% 或 2.5kg 等剂量不能从本笔记当作原创科学常量。反复未达目标后减量是待检验的疲劳管理假设；没有从本笔记推得具体次数或时长。

**可先做的最小验证**：检查规则是否每项都有明确输入/未知处理、没有盗用未许可计划或指南表达、能区分模板文本与项目改编、能记录工作 sets/reps/负荷/自评而无伤害诱导；在真正推向用户前请适当专业人员评估技术、筛查与边界情形，并用原型验证记录与调整规则的可理解性。若要宣称降低伤害或改善 1RM，需另行适当设计的前瞻性研究/临床监督，不能靠内部测试或许可证明完成。

## 8. 未知与待验证清单（提交下游前逐项认领）

- [ ] **许可权限链**：向 depot 维护者确认聚合数据/模板投稿作者与授权依据；本次公开资料足以识别 CC BY 声明，但不能保证上游所有作者权利已清理。确认计划名和图形标识的商标使用边界；本次未做商标注册检索。
- [ ] **官方动态条款**：depot.fitness 相关动态页面本次 404，未读官网可能存在的免责声明/服务条款；若上线时依赖它们，重新查官方可访问来源。固定 repo 快照内容、LICENSE、README 证据不因网页暂时不可达而消失，但版本已固定。
- [ ] **精确模板有效性**：本次未找到直接试验；若需「有效」强声明，应系统检索并读原始研究全文，不把本笔记的空结果或一般综述当效果证明。
- [ ] **缺失训练参数**：初重/技术入门/热身/%1RM/RIR/每组是否到力竭/Valsalva与呼吸/停滞定义/减载后回升/舍入/硬拉专属规则/请假补训/终止与评估计划均未知，不能自数据字段读出。
- [ ] **时间与剂量**：A→A 周际安排是否为作者本意、频次最优、每次加量 2.5 kg 和 stall 减 10% 是否有直接依据，均需独立产品/专业判断，不把字面推断冒充上游意图。
- [ ] **人群与伤害**：仅数据标 beginner，没有临床筛查、禁忌、异常反应、未成年人/特殊人群规则；健康成人功能指标不能证明任何伤害率或普适安全。
- [ ] **论文阅读范围**：除 ACSM 2026 PMC 选择性核读主要正文外，其余为摘要；未核各系统综述原始偏倚、异质性、单研究全文及所有效应量。需要更强证据等级或具体阈值时必须读全文/原文表格再引用。
- [ ] **来源等级边界**：depot 是经公开许可的一手内容库与可实施文本，却不是外部验证的干预；RPE 表和开源工具不会自动成为证据。任何后续新增自动调整都应标为设计假设并检验。

## 9. 直接查阅的主要来源汇总

- **实际许可文本与原始数据**：[depot-strength-programs 固定 LICENSE](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/LICENSE) · [固定 README](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/README.md) · [固定完整处方 CSV](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/prescriptions-free-programs.csv) · [固定计划汇总 CSV](https://raw.githubusercontent.com/AlonDrilich/depot-strength-programs/0f38e0e582400b33c00971644013994f7b04fa4c/programs.csv) · [作者关联仓库说明](https://github.com/AlonDrilich/depot-fitness-mcp)；[CC BY 4.0 官方条款](https://creativecommons.org/licenses/by/4.0/legalcode.txt)。
- **其他实际核查过的许可/代码示例**：[BuffBook LICENSE](https://github.com/classy-giraffe/BuffBook/blob/cbe5ad1670406e4402217edfb82d2c56af7e8631/LICENSE) · [proof-531 LICENSE](https://raw.githubusercontent.com/alexcheuk/proof-531/main/LICENSE) · [OpenFitness README](https://github.com/mohamadSherif/OpenFitness) · [STMr DESCRIPTION](https://raw.githubusercontent.com/mladenjovanovic/STMr/master/DESCRIPTION) · [RPEcalc LICENSE](https://raw.githubusercontent.com/engineering-this/RPEcalc/master/LICENSE) · [RPEcalc app.js](https://raw.githubusercontent.com/engineering-this/RPEcalc/master/app.js) · [gzclp LICENSE](https://raw.githubusercontent.com/mattwelson/gzclp/master/LICENSE)。
- **主要科学来源**：[ACSM 2026 立场声明 PMC 全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC12965823/)（[DOI](https://doi.org/10.1249/MSS.0000000000003897)）；[ACSM 2009 立场声明摘要](https://pubmed.ncbi.nlm.nih.gov/19204579/)；[Grgic 2018 频率](https://pubmed.ncbi.nlm.nih.gov/29470825/)；[Grgic 2018 组间休息](https://pubmed.ncbi.nlm.nih.gov/28933024/)；[Schoenfeld 2017 高低负荷](https://pubmed.ncbi.nlm.nih.gov/28834797/)；[Moesgaard 2022 周期化](https://pubmed.ncbi.nlm.nih.gov/35044672/)；[Zourdos 2016 RPE/RIR 量表](https://pubmed.ncbi.nlm.nih.gov/26049792/)；[Helms 2017 力量举者 RPE/速度](https://pubmed.ncbi.nlm.nih.gov/27243918/)。
