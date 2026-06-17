# Knowledge Document

## Knowledge Profile

### Primary Topic

Agent智能体开发

### Secondary Topics

- Workflow Agent（工作流智能体）
- ReAct Agent（推理行动智能体）
- Function Calling（函数调用）
- Agent架构设计
- Action Design（动作设计）
- Context Engineering（上下文工程）
- Chain of Thought（思维链）
- Agent工具/Skill设计

### One-line Summary

本文主要讲解【Agent智能体开发】，解决【如何构建不同类型的Agent、如何控制Agent的准确性与可控性、如何让Agent自主完成复杂任务】，帮助掌握【Workflow Agent与ReAct Agent的设计原理、Action设计方法、Agent工具系统集成能力】。

### Core Problems

1. 如何控制Agent中大语言模型的幻觉，保证结果的准确性和可控性？
2. 对于无法预定义步骤的复杂任务，如何让Agent自主推理并完成？
3. 如何设计ReAct Agent的Action集合，使其排列组合完成场景内所有任务？
4. 如何解决Agent运行过程中提示词越来越长导致的上下文溢出问题？
5. 如何让Agent具备自我纠正能力，即使单步出错也能最终得到正确结果？

### Key Takeaways

1. Agent的核心哲学：在设计智能体时，决定给LLM多大的自由度空间——自由度越小可控性越强，自由度越大能处理的任务越复杂
2. 模型提供智能，Agent保证结果——LLM提供大脑般的决策能力，Agent通过工具、工作流、提示词等机制保证输出质量
3. Workflow Agent将LLM限制在极小的决策空间内（仅决策调用哪个工具），适合准确性要求极高的场景
4. ReAct Agent由推理（Reasoning）→ 行动（Acting）→ 整理反馈（Observation）三步循环构成，给LLM更大的自主空间
5. LLM只会说不会做——只能输出文字决策，所有实际执行都依赖人类预开发的工具/代码/模块
6. LLM不擅长数学计算和数字比较，应让LLM写代码来完成计算任务而非直接计算
7. ReAct Agent中选错没关系——反馈循环机制让Agent能自我纠正，错误步骤的结果会帮助后续轮次避免重蹈覆辙
8. Context Engineering是ReAct Agent的关键工程挑战——执行记录越来越长，需要压缩、摘要化、删除早期记录
9. ReAct Agent最高阶的工作是Action的抽象设计——定义哪几种Action的排列组合能完成场景内一切任务
10. 思维链（Chain of Thought）通过让LLM先思考再输出结论，显著提高Agent推理阶段的决策质量

---

## Core Knowledge

### Agent基础架构

#### Agent内部组成

##### Agent核心组件

###### DPAR Card

**Definition：**

Agent（智能体）是一个以LLM为中枢大脑，集成工具/技能（Skill）、提示词/提示词模板、数据库/向量库/知识库、触发器、外部接口等组件的自动化系统。用户通过交互界面（网页/APP/小程序）提出任务，Agent内部自动协调各组件完成任务。

**Principle：**

LLM作为主模型充当大脑，负责决策和推理。系统提示词描述各工具的调用条件和功能，LLM根据用户任务自主决策调用哪些工具。工具的调用结果会被拼接到提示词中，与系统提示词合并后再次交给LLM，形成完整的决策-执行-反馈闭环。

**Application：**

- **Applicable Scenarios**
  - 需要自动化处理用户任务的场景
  - 需要整合多种数据源和工具的场景
  - 对话类助手、自动化工作流、AI编程等

- **Best Practices**
  - LLM是唯一可作为大脑使用的模型类型，其他模型（生图/生视频/生音频）无法承担决策职责
  - 工具可以是自开发的、第三方的、或互联网上找到的现成功能模块

- **Cautions**
  - Agent内部组件越多，系统复杂度越高，调试难度越大
  - 各工具之间的数据格式需要统一处理

**Related：**
- Function Calling → Agent核心组件
- Agent核心组件 → Workflow Agent
- Agent核心组件 → ReAct Agent

---

##### Agent与RAG的关系

###### DPAR Card

**Definition：**

RAG（检索增强生成）是Agent内部的一个子组件，以知识库的形式存在于Agent架构中。Agent的概念大于RAG，Agent可以包含RAG，也可以不包含RAG。

**Principle：**

RAG通过向量检索从知识库中召回相关知识片段，拼接到提示词中供LLM使用。在Agent架构中，知识库是LLM可调用的工具之一，LLM根据用户问题自主决策是否需要检索知识库。

**Application：**

- **Applicable Scenarios**
  - 需要私有知识支撑的对话场景
  - Agent需要领域知识辅助决策的场景

- **Cautions**
  - 不能将所有问题都依赖知识库解决，需要识别知识库无法覆盖的棘手问题

**Related：**
- RAG → Agent核心组件
- 知识库 → Agent工具/Skill

---

##### LLM只会说不会做

###### DPAR Card

**Definition：**

LLM（大语言模型）只能接收文字输入并输出文字，无法直接执行任何实际操作（如打开文件、访问网页、运行代码、操作数据库等）。LLM在Agent中仅承担决策和推理的"嘴"和"脑"的角色。

**Principle：**

LLM的本质是文本生成模型，其输入和输出都是文本。当LLM"决定"要执行某个操作时，它实际上只是输出一段描述该操作的结构化文本（如JSON格式的函数调用指令）。真正的执行需要由人类预先开发好的代码/工具/模块来解析这段文本并完成实际操作。

**Application：**

- **Applicable Scenarios**
  - 所有需要LLM参与决策的Agent系统
  - 理解Agent中LLM与工具的分工边界

- **Best Practices**
  - 不要期望LLM直接执行操作，必须为每种操作开发对应的工具
  - LLM输出的决策文本需要被代码解析后才能触发实际执行

- **Cautions**
  - 这是Agent开发中最容易混淆的概念——分不清是AI在给人类干活，还是人类在给AI干活

**Related：**
- LLM只会说不会做 → Function Calling
- LLM只会说不会做 → ReAct行动阶段

---

##### Agent自由度哲学

###### DPAR Card

**Definition：**

Agent自由度是指在设计智能体时，赋予LLM的决策空间和自主发挥程度。自由度从极小（仅决策调用哪个工具）到极大（自主规划、自主推理、自主纠错）形成一个光谱，不同Agent类型处于光谱的不同位置。

**Principle：**

自由度与可控性成反比：给LLM的空间越小，Agent的可控性越强、幻觉越低、精准度越高，但能处理的任务类型越有限；给LLM的空间越大，Agent能处理的任务越复杂，但可控性下降、运行速度变慢、出错概率增加。

**Application：**

- **Applicable Scenarios**
  - 准确性要求高的业务场景 → 低自由度（Workflow Agent）
  - 任务复杂、步骤无法预定义的场景 → 高自由度（ReAct Agent）

- **Best Practices**
  - 根据场景的准确性要求和任务复杂度选择合适的自由度
  - 可以在同一个Agent中混合使用不同自由度的组件

**Related：**
- Agent自由度哲学 → Workflow Agent（低自由度）
- Agent自由度哲学 → ReAct Agent（高自由度）

---

### Workflow Agent

#### 定义与特点

##### Workflow Agent定义

###### DPAR Card

**Definition：**

Workflow Agent（工作流智能体）是按照人类预先定义的步骤顺序执行的Agent类型。工作流中的每个步骤执行什么工作、调用什么工具、如何处理数据，都由人类设计者事先规定。LLM在工作流中仅承担有限的决策和文本处理任务。

**Principle：**

人类设计者根据对业务场景的深入分析，将任务拆解为确定性的步骤序列。每个步骤对应一个具体的功能模块（代码/API/工具）。LLM仅在特定步骤中被调用（如决策调用哪个工具、生成文本、整理格式等），其自由度被严格限制在预设的步骤框架内。

**Application：**

- **Applicable Scenarios**
  - 准确性要求极高的业务场景
  - 任务流程可预先定义的场景
  - 需要极强可控性的生产环境

- **Cautions**
  - 工作流只能处理预先设计好的场景，遇到未覆盖的情况无法自主应对

**Related：**
- Workflow Agent定义 → Agent自由度哲学
- Workflow Agent定义 → Workflow Agent设计流程

---

#### Workflow Agent设计流程

###### DPAR Card

**Definition：**

Workflow Agent设计流程是从场景分析到工具开发再到系统集成的系统化方法，核心是识别知识库无法独立解决的棘手问题，并为每个问题开发对应的功能模块。

**Principle：**

1. 梳理业务场景，识别所有用户可能提出的问题类型
2. 区分哪些问题可以靠知识库解决，哪些是棘手的（知识库无法解决的）
3. 为每种棘手问题设计并开发一个专门的功能模块（工作流/代码/API）
4. 在系统提示词中描述：什么条件下调用什么工具，该工具能解决什么问题
5. LLM根据提示词中的描述自主决策调用时机

**Application：**

- **Best Practices**
  - 先梳理清楚有多少种棘手问题，再逐一设计解决方案
  - 不要把所有文件都做成知识库，要根据实际查询逻辑选择最佳方案（如坐标计算、数据库查询等）

- **Cautions**
  - 一个工作流通常只能应对一种棘手问题，多种棘手问题需要多个工作流

**Related：**
- Workflow Agent设计流程 → Agent工具/Skill
- Workflow Agent设计流程 → Function Calling

---

##### 棘手问题识别

###### DPAR Card

**Definition：**

棘手问题是指在特定业务场景中，单纯依靠知识库检索无法准确回答的用户问题。这类问题通常需要实时数据查询、数学计算、外部API调用等额外能力。

**Principle：**

知识库的检索本质是基于文本相似度的匹配。当用户的问题涉及动态数据（如地理位置）、需要计算（如距离计算）、需要实时查询（如库存检查）时，知识库中不可能预存所有可能的答案组合，因此无法通过检索解决。

**Application：**

- **Applicable Scenarios**
  - 涉及地理位置查询的问题（如"附近有什么"）
  - 需要实时数据的问题（如"当前价格"、"库存多少"）
  - 需要数学计算的问题（如"哪个最便宜"、"距离多远"）

- **Best Practices**
  - 在构建Agent前，系统性地列出所有可能的棘手问题类型
  - 每种棘手问题对应一个专门的处理方案

**Related：**
- 棘手问题识别 → Workflow Agent设计流程
- 棘手问题识别 → Agent工具/Skill

---

### Function Calling

###### DPAR Card

**Definition：**

Function Calling（函数调用/工具调用）是大语言模型的一种能力，使LLM能够自主决策：是否需要调用工具、调用哪个工具、以什么参数结构调用该工具。这是Agent能够使用工具的基础能力。

**Principle：**

LLM在接收到用户任务后，结合系统提示词中对各工具的描述（触发条件、功能说明、参数格式），自主判断当前任务是否需要调用工具。如果需要，LLM会输出结构化的调用指令（通常是JSON格式），包含要调用的工具名称和参数。外部的代码解析该指令并执行实际的工具调用，将结果返回给LLM。

**Application：**

- **Applicable Scenarios**
  - 所有需要LLM使用外部工具的Agent系统
  - Workflow Agent中LLM决策调用哪个工作流
  - ReAct Agent中LLM决策执行哪个Action

- **Best Practices**
  - 工具描述要清晰准确：什么时候调用、能解决什么问题、需要什么参数
  - LLM的决策依据完全来自提示词中的工具描述，描述质量直接影响调用准确度

- **Cautions**
  - 不同模型的Function Calling能力有差异，需要针对目标模型测试

**Related：**
- Function Calling → Agent工具/Skill
- Function Calling → Workflow Agent设计流程
- Function Calling → ReAct Action设计

---

### ReAct Agent

#### ReAct核心概念

##### ReAct定义

###### DPAR Card

**Definition：**

ReAct Agent（Reasoning + Acting Agent）是一种以"推理→行动→整理反馈"三步循环为核心机制的智能体类型。Reasoning指LLM的思考决策过程，Acting指执行预开发工具的行动过程，Observation（整理反馈）指将执行结果整理回提示词的过程。三个步骤不断循环，直到任务完成。

**Principle：**

ReAct给LLM更大的自由度空间，让LLM在每一轮循环中自主决策下一步做什么。LLM通过推理分析当前状态，选择一个可用的Action执行，执行结果作为反馈整理到提示词中，下一轮LLM基于更新后的提示词继续推理。这种循环机制使Agent能处理步骤无法预先定义的复杂任务，且具备自我纠正能力。

**Application：**

- **Applicable Scenarios**
  - 任务步骤无法预先定义的复杂场景（如文件翻找、网络问题排查）
  - 需要多轮探索和试错的场景
  - AI编程、自动化研究、数据分析等

- **Cautions**
  - 运行速度较慢（一个任务可能需要十几分钟到半小时）
  - 需要设置最大轮次/超时限制防止死循环

**Related：**
- ReAct定义 → Agent自由度哲学（高自由度）
- ReAct定义 → ReAct三步循环
- ReAct定义 → Context Engineering

---

##### ReAct三步循环

###### DPAR Card

**Definition：**

ReAct三步循环由推理（Reasoning）、行动（Acting）、整理反馈（Observation）三个步骤组成，是ReAct Agent的核心运行机制。每一轮循环中，LLM仅在推理阶段工作（输出决策文本），行动阶段由预开发的工具执行，反馈阶段将执行结果整理到提示词末尾供下一轮使用。

**Principle：**

- **推理阶段**：LLM接收完整提示词（系统提示词 + 所有历史执行记录），经过思考后输出结构化决策（选择哪个Action，附带什么参数）
- **行动阶段**：预先开发好的代码解析LLM的决策文本，调用对应的工具/模块执行实际操作
- **反馈阶段**：将LLM的决策和工具的执行结果以特定格式（如"Step N: 你的选择是X，结果是Y"）追加到提示词末尾

每一轮的提示词都比上一轮多出最新的执行记录，LLM基于越来越完整的信息做出更准确的决策。

**Application：**

- **Best Practices**
  - 反馈格式要统一且包含完整信息（LLM的选择 + 执行结果）
  - 每一轮只允许LLM选择一个Action
  - 所有历史执行记录都要保留在提示词中（直到实施Context Engineering策略）

- **Cautions**
  - 提示词会随着轮次增加越来越长，最终可能超出模型的上下文窗口限制

**Related：**
- ReAct三步循环 → ReAct提示词模板
- ReAct三步循环 → Context Engineering
- ReAct三步循环 → ReAct Action设计

---

#### ReAct Action设计

###### DPAR Card

**Definition：**

ReAct Action设计是为特定场景抽象出一组有限且完备的动作集合的过程。每种Action代表一种LLM可以执行的操作类型（如列出文件、打开文档、分析数据等），所有Action的排列组合应能完成该场景内的一切任务。这是ReAct Agent最高阶的核心工作。

**Principle：**

LLM在每一轮循环中只能从预定义的Action清单中选择一个执行。Action集合的设计需要满足：（1）完备性——所有可能的任务都能通过Action的组合完成；（2）有限性——Action数量不能无限膨胀；（3）正交性——各Action之间功能不重叠。每个Action需要明确定义名称、参数和返回结果，并开发对应的执行工具。

**Application：**

- **Applicable Scenarios**
  - 文件翻找场景：list_file_name、ask_document、inspect_excel、analysis_excel、finish（5种Action）
  - AI编程场景：创建文件、写代码、创建数据库表、运行代码等
  - 浏览器操作场景：打开页面、点击、输入、截图等

- **Best Practices**
  - 需要抽象思维——用最少的Action覆盖最多的任务
  - 不同类型场景的Action清单完全不同
  - 每个Action都需要开发对应的工具/代码/模块

- **Cautions**
  - Action数量过少可能导致无法完成某些任务
  - Action数量过多会增加LLM的决策难度和出错概率
  - 这已经是Agent领域比较高阶的工作

**Related：**
- ReAct Action设计 → ReAct三步循环
- ReAct Action设计 → Agent工具/Skill
- ReAct Action设计 → Function Calling

---

#### ReAct提示词模板

###### DPAR Card

**Definition：**

ReAct提示词模板是一种预定义的结构化提示词，包含固定部分（引导推理的指令、可用Action清单、约束规则）和动态部分（用户任务、历史执行记录）。运行时将用户任务和执行记录填入模板，形成每一轮的完整提示词。

**Principle：**

提示词模板由三大板块组成：
1. **推理引导**：指导LLM如何思考——拆解概念、反思、分析关系、推理、计划、校验等
2. **Action清单**：列出LLM可以选择的所有动作，每个Action附带名称、参数说明和功能描述
3. **任务执行记录**：动态追加每一轮的决策和结果（"当前最新的任务执行记录："后追加Step 0、Step 1...）

约束规则包括：每轮只能选一个Action、只能从清单中选、任务完成必须输出finish、输出必须为指定格式（如JSON）。

**Application：**

- **Best Practices**
  - Action描述要精确——LLM完全依赖描述来理解决策依据
  - 执行记录格式要统一——便于LLM理解历史
  - 对LLM输出格式做强校验——未输出指定格式则要求重新输出

- **Cautions**
  - 模型可能不遵守输出格式要求，需要代码层面的强校验（Context Engineering的范畴）
  - 不同模型对同一提示词的表现差异较大

**Related：**
- ReAct提示词模板 → ReAct三步循环
- ReAct提示词模板 → Prompt Engineering

---

#### ReAct自我纠正机制

###### DPAR Card

**Definition：**

ReAct自我纠正机制是指Agent在执行过程中，即使某一步选择了错误的Action或生成了错误的代码，通过反馈循环将错误结果展示给LLM，使其在后续轮次中自动修正方向的能力。

**Principle：**

错误步骤的执行结果会被如实记录在提示词的执行记录中。LLM在下一轮推理时能看到：（1）之前选择了什么Action；（2）该Action返回了什么结果；（3）结果是否符合预期。基于这些信息，LLM大概率不会重复选择同一个无效Action，转而尝试其他路径。代码执行错误时的报错信息同样会被反馈，LLM可以据此修正代码。

**Application：**

- **Best Practices**
  - 不要试图在Agent中加入避免选错的逻辑——选错是正常的
  - 确保每一步的执行结果（包括错误信息）都被完整记录到提示词中
  - 执行记录中的历史记录本身就是一种隐式的"不要重复"约束

- **Cautions**
  - 某些模型可能不承认之前的错误（不同模型特性不同）
  - 如果模型反复选错同一个Action，可能需要调整Action描述或增加约束

**Related：**
- ReAct自我纠正机制 → ReAct三步循环
- ReAct自我纠正机制 → Chain of Thought

---

### Agent工具/Skill

#### Skill的定义与组成

###### DPAR Card

**Definition：**

Skill（技能/工具）由两部分组成：（1）一段文字描述——告诉LLM什么时候应该调用这个Skill以及它能解决什么问题；（2）一个已经开发好的功能模块——可以是代码模块、第三方API、工作流或任何其他可执行的功能单元。两者合并在一起构成一个完整的Skill。

**Principle：**

文字描述是给LLM看的决策依据，LLM通过阅读描述来判断何时调用该Skill。功能模块是实际执行操作的实体，它接收LLM传递的参数并返回执行结果。描述的质量决定了LLM能否正确决策，功能模块的质量决定了执行结果的准确性。

**Application：**

- **Applicable Scenarios**
  - 知识库无法解决的棘手问题
  - 需要与外部系统交互（地图API、数据库、表单等）
  - 需要执行代码或数学计算

- **Best Practices**
  - 描述要精准：明确触发条件和功能说明
  - 功能模块可以包含AI能力（如ask_document内部调用另一个LLM来回答文档相关问题）

**Related：**
- Skill的定义与组成 → Function Calling
- Skill的定义与组成 → Workflow Agent设计流程
- Skill的定义与组成 → 含AI能力的Skill

---

#### 含AI能力的Skill

###### DPAR Card

**Definition：**

含AI能力的Skill是指功能模块内部也调用了LLM或其他AI模型的工具。这类Skill不是纯代码，而是在代码执行过程中嵌入了AI推理能力，形成Agent内部嵌套AI调用的架构。

**Principle：**

典型场景如ask_document：LLM要求打开一个文件并回答某个问题。执行模块先用代码打开文件提取内容，但文件可能很长，直接将全部内容塞入提示词会导致上下文过长。因此模块将文件内容和问题一起交给另一个LLM（通常选择支持更大上下文的模型），由该模型阅读文件内容后回答问题。这样既完成了任务，又控制了上下文长度。

**Application：**

- **Applicable Scenarios**
  - 需要理解和总结长文档的场景
  - 文件内容过大无法直接塞入提示词的场景
  - 需要在工具执行过程中进行语义理解的场景

- **Best Practices**
  - 当文件内容过长时，切换到大上下文窗口的模型处理
  - 用专门的模型处理文件内容，用主模型做全局决策

**Related：**
- 含AI能力的Skill → Skill的定义与组成
- 含AI能力的Skill → Context Engineering

---

#### LLM代码生成替代直接计算

###### DPAR Card

**Definition：**

LLM代码生成替代直接计算是一种Agent设计模式：当需要数学计算或数据处理时，不让LLM直接给出计算结果，而是让LLM生成代码（如Python），再由代码执行器运行该代码获得准确结果。

**Principle：**

LLM在数学计算和数字比较方面能力较差（如比较3.11和3.9的大小经常出错，因为Token划分导致将11和9当作整数比较）。但LLM生成代码的能力很强。通过让LLM写代码、代码执行器运行代码，可以绕过LLM在计算方面的弱点，获得准确的计算结果。

**Application：**

- **Applicable Scenarios**
  - 需要数学计算的场景（距离计算、金额汇总、数据筛选等）
  - 需要数据处理的场景（排序、过滤、聚合等）
  - 需要比较多次数值大小的场景

- **Best Practices**
  - 在提示词中提供数据结构说明和样例数据，帮助LLM写出正确的代码
  - 代码执行结果如有格式问题，可再加一个LLM节点整理格式

- **Cautions**
  - 如果代码可以复用，不必每次都让LLM重新生成——可以将验证过的代码固定下来
  - 代码执行可能报错，需要将报错信息反馈给LLM修正

**Related：**
- LLM代码生成替代直接计算 → LLM只会说不会做
- LLM代码生成替代直接计算 → ReAct自我纠正机制

---

### Context Engineering

###### DPAR Card

**Definition：**

Context Engineering（上下文工程）是在Agent运行过程中管理和优化提示词上下文的工程实践。由于ReAct Agent每一轮循环都会将执行记录追加到提示词中，导致提示词越来越长，最终可能超出模型的上下文窗口限制，因此需要系统性地管理上下文。

**Principle：**

随着Agent运行轮次的增加，早期的执行记录可能已经失去价值（如已完成探索的路径），但仍然占用大量上下文空间。Context Engineering通过多种策略控制提示词长度：（1）删除早期无价值的执行记录；（2）将中间轮次的记录压缩为总结摘要；（3）将历史记录存入文件，需要时通过关键词检索捞回；（4）设置最大轮次或最大运行时间。

**Application：**

- **Applicable Scenarios**
  - 所有ReAct Agent的长期运行场景
  - 执行轮次较多（超过10轮）的复杂任务
  - 提示词接近模型上下文窗口限制时

- **Best Practices**
  - 对LLM输出格式做强校验——未按要求格式输出则要求重新输出，避免无效轮次浪费上下文
  - 综合考虑删除、摘要化、归档检索等多种策略

- **Cautions**
  - 删除执行记录可能导致LLM重复探索已失败的路径
  - 不同模型的上下文窗口大小不同，需要针对性设计策略

**Related：**
- Context Engineering → ReAct三步循环
- Context Engineering → 含AI能力的Skill
- Context Engineering → Prompt Engineering

---

### Chain of Thought（思维链）

###### DPAR Card

**Definition：**

Chain of Thought（思维链/链式思考/CoT）是一种提示词技术，引导LLM在输出最终结论前先进行推理和思考，输出中间推理过程。通过让LLM"絮叨一会儿"而非直接给出答案，可以显著提高输出结论的准确性。

**Principle：**

类似于人类面对复杂问题时先在草稿纸上分析推理再得出结论的过程。当LLM先输出推理过程的文字时，这些中间文字本身会作为上下文影响后续的输出，形成一种自我引导的推理链路。普通模型（如DeepSeek V3）可以通过提示词引导实现CoT；深度推理模型（如DeepSeek R1）则内置了强制推理过程，无论是否要求都会先推理再输出。

**Application：**

- **Applicable Scenarios**
  - Agent推理阶段的决策质量优化
  - 复杂问题的准确性提升
  - 需要多步骤分析的任务

- **Best Practices**
  - 在提示词中明确要求"先思考再给出结论"
  - 可以通过引导词结构化推理过程（如"拆解概念→反思→推理→计划"）

- **Cautions**
  - CoT会增加输出长度和Token消耗
  - 深度推理模型的推理过程不可控，可能消耗大量时间

**Related：**
- Chain of Thought → ReAct Agent推理阶段
- Chain of Thought → ReAct提示词模板
- Chain of Thought → Prompt Engineering

---

### 文件型Agent初始化

###### DPAR Card

**Definition：**

文件型Agent初始化是一种设计模式，在Agent首次接收文件时，先让LLM打开每个文件查看内容，然后重新命名文件或生成内容摘要。这样后续的任务执行不再依赖人类不可靠的文件命名，而是基于LLM对文件内容的理解。

**Principle：**

人类对文件的命名往往不规范、不可信——文件名可能无法反映文件的真实内容。如果Agent直接根据文件名来选择打开哪个文件，很可能做出错误决策。通过初始化阶段让LLM阅读每个文件内容后重新命名，可以将不可靠的文件名转换为可靠的、内容描述性的文件名，为后续的任务执行奠定基础。

**Application：**

- **Applicable Scenarios**
  - 用户文件目录中的文件搜索和提取
  - 云盘/网盘文件管理Agent
  - 任何依赖文件名进行决策的Agent场景

- **Best Practices**
  - 可以选择重新命名文件，也可以为每个文件生成一段内容摘要
  - 初始化只需在Agent首次运行时执行一次

**Related：**
- 文件型Agent初始化 → ReAct Action设计
- 文件型Agent初始化 → Agent工具/Skill

---

## Methodologies

### ReAct循环方法论

#### Core Idea

通过"推理→行动→整理反馈"三步不断循环，让LLM在每一轮自主决策下一步操作，通过执行反馈逐步逼近任务目标。即使单步出错，反馈机制也能引导Agent自我纠正。

#### Workflow

推理（LLM思考并选择Action）
↓
行动（预开发工具执行LLM选择的Action）
↓
整理反馈（将执行结果追加到提示词）
↓
循环（回到推理，直到LLM输出finish）

#### Applicable Scenarios

- 任务步骤无法预先定义的复杂探索型任务
- 需要多轮试错和信息积累的场景
- 文件搜索、问题排查、数据分析等

#### Advantages

- 能处理无法预定义步骤的复杂任务
- 具备自我纠正能力，单步出错不影响最终结果
- 灵活性高，能适应场景内的多种任务

#### Limitations

- 运行速度慢，一个任务可能需要多轮循环
- 可能陷入死循环，需要设置限制
- 提示词越来越长，需要Context Engineering
- Action集合的设计是高阶工作，设计不当会导致能力不足

---

### Workflow Agent设计方法论

#### Core Idea

通过深入分析业务场景，识别所有棘手问题，为每种问题开发对应的功能模块，以工作流的形式串联各步骤，将LLM限制在最小自由度内以保证结果的准确性和可控性。

#### Workflow

梳理业务场景，识别用户问题类型
↓
区分知识库可解决 vs 棘手问题
↓
为每种棘手问题开发功能模块
↓
设计系统提示词（描述工具触发条件和功能）
↓
LLM根据提示词自主决策工具调用

#### Applicable Scenarios

- 准确性要求极高的业务场景
- 任务流程可预先定义和标准化的场景
- 生产环境中需要稳定可靠输出的场景

#### Advantages

- 可控性极强，幻觉风险低
- 结果准确度高
- 易于调试和优化

#### Limitations

- 只能处理预先设计好的场景
- 遇到未覆盖的情况无法自主应对
- 每增加一种新场景都需要开发新的功能模块

---

## Best Practices

### 让LLM写代码替代直接计算

#### Scenario

Agent需要执行数学计算、数据比较、数据筛选等数值处理任务

#### Recommendation

让LLM生成Python代码，由代码执行器运行代码获得结果，而非让LLM直接给出计算结果

#### Reason

LLM在数学计算和数字比较方面能力较差（如比较3.11和3.9大小时经常出错，原因是Token划分将小数点后的数字当作整数比较）。LLM生成代码的能力远强于直接计算的能力。

#### Risk

代码可能包含错误，需要将执行报错信息反馈给LLM修正；每次重新生成代码效率较低，可考虑固定验证过的代码

---

### 识别并处理棘手问题

#### Scenario

基于知识库的对话助手无法回答某些用户问题（如涉及地理位置、实时数据、数学计算等）

#### Recommendation

系统性地梳理场景中所有棘手问题类型，为每种类型开发专门的功能模块（工作流/API/代码），在系统提示词中描述调用条件

#### Reason

知识库基于文本相似度检索，无法覆盖所有可能的查询组合（如成百上千个地点名称），也无法执行计算和实时查询

#### Risk

棘手问题种类可能遗漏，需要在实际运行中持续发现和补充

---

### 执行记录强校验

#### Scenario

ReAct Agent运行过程中LLM未按要求的格式输出决策（如应输出JSON但输出了普通文本）

#### Recommendation

在代码层面对LLM输出进行强校验：解析不到指定格式则要求LLM重新输出，不要将无效输出传递到下一步

#### Reason

格式不符的输出无法被后续代码解析和执行，传递无效输出会导致整个流程崩溃或产生死循环

#### Risk

反复要求重新输出可能浪费轮次，需要设置最大重试次数

---

### 文件目录初始化

#### Scenario

文件型Agent需要在用户文件目录中搜索和提取信息

#### Recommendation

Agent首次运行时让LLM打开每个文件查看内容，重新命名文件或生成内容摘要

#### Reason

人类的文件命名不可信，文件名可能无法反映文件的真实内容，直接依赖文件名做决策会导致选错文件

#### Risk

初始化过程需要额外的运行时间和LLM调用成本

---

## Case Studies

### 骑手招聘Workflow Agent

#### Situation

某外卖平台需要构建一个骑手招聘对话助手，用户可能询问包吃住、面试地点等问题。平台在北京有210+个站点，每个站点有名称、地址和经纬度坐标。

#### Task

当用户问"五道口附近有没有站点"时，需要准确推荐距离最近的站点信息，而非给出模糊回答。

#### Action

1. 使用RAG知识库处理常规问题（如"包吃住吗"）
2. 识别"地点附近站点查询"为棘手问题——知识库无法覆盖所有地点名称
3. 开发工作流：接收地点名称和城市名称 → 调用百度地图API获取经纬度 → 让LLM生成Python代码计算210+站点的距离并筛选3公里内站点 → 代码执行器运行代码 → LLM整理结果为可读格式
4. 在系统提示词中描述该工作流的触发条件

#### Result

Agent能够准确回答"五道口附近有没有站点"，返回"北京五道口站，地址在王庄路27号院八号楼"等精确信息，并主动推荐附近站点及距离。

---

### AutoGPT文件翻找ReAct Agent

#### Situation

用户的云盘/工作目录中有多个文件（PDF、Excel等），需要基于文件内容回答复杂问题（如"九月份销售额不达标的供应商是谁"）。

#### Task

Agent需要自主在文件目录中翻找、阅读、计算，最终给出准确答案。

#### Action

1. 初始化阶段：让LLM阅读每个文件内容后重新命名
2. 设计5种Action：list_file_name、ask_document、inspect_excel、analysis_excel、finish
3. 编写ReAct提示词模板，包含推理引导、Action清单和约束规则
4. Agent经过多轮循环：列出文件 → 打开PDF查达标标准（3万） → 探查Excel结构 → 写代码计算销售额 → 筛选不达标供应商 → 输出finish
5. 每轮将执行记录追加到提示词，供下一轮推理使用

#### Result

Agent经过5-7轮循环，自主找到答案：珠海健康科技有限公司九月份销售额18000元，低于3万元标准，是唯一不达标的供应商。

---

## Actionable Checklist

- [ ] 构建Agent前，梳理业务场景中所有用户问题类型，区分知识库可解决的和棘手的
- [ ] 为每种棘手问题开发对应的功能模块（工作流/代码/API）
- [ ] 在系统提示词中清晰描述每个工具的触发条件和功能，确保LLM能正确决策
- [ ] 根据场景准确性要求选择Agent类型：高准确性选Workflow Agent，复杂探索选ReAct Agent
- [ ] ReAct Agent：设计完备的Action集合，确保排列组合能覆盖场景内所有任务
- [ ] ReAct Agent：为每个Action开发对应的执行工具，包括含AI能力的工具
- [ ] ReAct Agent：设置最大轮次/超时限制，防止死循环
- [ ] 实现Context Engineering策略，管理提示词长度（删除/摘要化/归档检索）
- [ ] 对LLM输出格式做强校验，格式不符则要求重新输出
- [ ] 需要数学计算时让LLM写代码而非直接计算
- [ ] 文件型Agent实现文件初始化重命名或摘要流程

---

## Further Learning

1. **Context Engineering深入实践**：学习具体的上下文压缩算法、历史轮次摘要化策略、基于检索的历史恢复方法
2. **高阶Action设计**：研究AI编程Agent（如Claude Code、Cursor、Codex）的Action集合设计，学习如何为复杂场景抽象Action
3. **多Agent协作**：了解Multi-Agent架构，如何让多个Agent分工协作完成更复杂的任务
4. **Agent评测与优化**：学习如何系统性地评测Agent性能，识别薄弱环节并针对性优化
5. **MCP协议与工具生态**：了解Model Context Protocol等标准化工具协议，构建可复用的Agent工具生态

---

---

# Part 2：Knowledge Map

# Knowledge Map

```
Agent智能体开发
│
├── Agent基础架构
│   ├── Agent内部组成
│   │   ├── Agent核心组件（LLM/工具/提示词/数据库/触发器/外部接口）
│   │   ├── Agent与RAG的关系
│   │   ├── LLM只会说不会做
│   │   └── Agent自由度哲学
│   │
│   ├── Function Calling
│   │
│   └── Agent工具/Skill
│       ├── Skill的定义与组成
│       ├── 含AI能力的Skill
│       └── LLM代码生成替代直接计算
│
├── Workflow Agent
│   ├── Workflow Agent定义
│   ├── Workflow Agent设计流程
│   │   └── 棘手问题识别
│   └── 适用场景：准确性要求高、步骤可预定义
│
├── ReAct Agent
│   ├── ReAct核心概念
│   │   ├── ReAct定义（Reasoning + Acting）
│   │   ├── ReAct三步循环（推理→行动→整理反馈）
│   │   └── ReAct自我纠正机制
│   │
│   ├── ReAct Action设计
│   │
│   ├── ReAct提示词模板
│   │
│   ├── Context Engineering
│   │
│   └── 适用场景：步骤无法预定义、复杂探索
│
├── Chain of Thought（思维链）
│   ├── CoT定义与原理
│   ├── 普通模型CoT（提示词引导）
│   └── 深度推理模型CoT（内置推理）
│
└── 文件型Agent初始化
    ├── 文件重命名
    └── 文件内容摘要生成
```
