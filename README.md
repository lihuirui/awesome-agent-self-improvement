# Awesome Agent Self-Improvement

精选关于 Agent 自我改进（Recursive Self-Improvement, RSI）、自动验证器（verifier）生成以及相关评测与基准（benchmark）的研究论文与资源列表。

## 收录说明

- **收录范围**：聚焦 Agent RSI 机制、自动化 verifier 生成与 harness 设计、自我改进相关的评测协议与 benchmark。
- **条目格式**：包含已核实题目、完整作者名单、官方链接（arXiv/PDF），以及基于摘要的 1–2 句核心贡献描述。

## 目录

- [自动验证器生成 (Verifier Generation)](#自动验证器生成-verifier-generation)
- [Agent 自我改进与 RSI (Agent Self-Improvement & RSI)](#agent-自我改进与-rsi-agent-self-improvement--rsi)
- [评测与基准 (Benchmarks & Evaluations)](#评测与基准-benchmarks--evaluations)

---

## 自动验证器生成 (Verifier Generation)

- **Verify by Doing: Co-Evolving Agent Execution and Evaluation without External Feedback**
  - **作者**：Yitong Lin, Jianda Chen, Yihao Hu, Pan Wang, Hang Wang, Zhihao Wen, Xiaoxue Ren, Wei Wu
  - **来源**：arXiv:2611.15276（v1，2026-11-11）
  - **链接**：[arXiv:2611.15276](https://arxiv.org/abs/2611.15276) | [PDF](https://arxiv.org/pdf/2611.15276)
  - **描述**：针对测试时可能无法获得外部反馈、且不完整验证会误导后续更新的问题，提出 Verify by Doing (VbD)，在固定模型权重下于同一任务内协同演化 Actor 与 Evaluator 的 harness；Evaluator 使用工具主动检查产物与环境状态，其发现既作为内部信号用于输出选择，也指导执行与验证流程的更新。在 AutomationBench、τ³ Banking 和部分 GDPval 任务上，相对无外部反馈设定中的最强基线分别提升 3.3、4.1 和 2.3 个百分点。

- **Veritas: A Verifier Generation Harness for Agent Tasks**
  - **作者**：Daoan Zhang, Qinbo Bai, Dehai Min, Xingyu Mu, Ziyi Chen, Jianing Yin
  - **来源**：arXiv:2611.13336（v1，2026-11-09）
  - **链接**：[arXiv:2611.13336](https://arxiv.org/abs/2611.13336) | [PDF](https://arxiv.org/pdf/2611.13336)
  - **描述**：针对自我改进系统中人工编写 verifier 成本高且难以规模化的问题，提出自动生成 verifier 的 harness 工具 Veritas；通过引入证据头（evidence header）、领域规则库及经自我改进循环优化的编写原则，显著提升了生成验证器在多个 benchmark 上与官方判定的一致性。

## Agent 自我改进与 RSI (Agent Self-Improvement & RSI)

- **Self-Upgrading Embodied Agents**
  - **作者**：Jiajun Fan, Neil He, Qinglong Zheng, Changyi Yang, Tong Wei, Andy Mao, Zetian Li, Chaoran Cheng, Hui Ren, Ruihan Guo, Xianrui Zhong, Xizheng Yu, Jingyuan Li, Xi Zhu, Kaiqu Liang, Chang Xu, Zun Qian, Zidi Xiong, Yuezhu Zhao, Xu Huang, Ge Liu
  - **来源**：arXiv:2611.31117（v1，2026-11-23）
  - **链接**：[arXiv:2611.31117](https://arxiv.org/abs/2611.31117) | [PDF](https://arxiv.org/pdf/2611.31117)
  - **描述**：针对语言模型具身智能体上线后权重保持固定，后续改进依赖额外训练，或逐步产生开销且难以跨任务保留的反思、记忆、搜索与 prompt 的问题，提出在任务间隙根据自身经验改写权重的 self-upgrading embodied agent，无需训练、梯度、奖励模型、第二模型、测试时缩放或 harness/prompt 工程。27B 智能体在家务环境中工作，于夜间根据记录定位导致回复触达 token 上限的隐藏状态方向并改写一个张量，且仅在对照未改模型的练习任务上通过自检后保留修改；在数千个留出回合、每任务 48 个新随机种子上，一次保留的编辑提高了任务完成率，并减少了步数、无效动作与 token。该改进可多轮持续且不崩塌，同系列四种规模中仅 27B 能够做到。

- **Beyond Self-Consistency: Recursive Self-Improvement at Test Time**
  - **作者**：Jianyu Wu, Yizhou Wang, Encheng Su, Jinouwen Zhang, Pengze Li, Lintao Wang, Chen Tang, Aoran Wang, Wanli Ouyang, Shixiang Tang
  - **来源**：arXiv:2611.30965（v1，2026-11-23）
  - **链接**：[arXiv:2611.30965](https://arxiv.org/abs/2611.30965) | [PDF](https://arxiv.org/pdf/2611.30965)
  - **描述**：针对测试时无标注条件下自我一致性（self-consistency）忽略先前推理、并可能在训练中强化错误多数票的问题，提出无标签的测试时递归自我改进框架 TT-RSI：In-Context RSI 以完整先前解答为参考反复重解同一问题，由模型决定如何利用；In-Weight RSI 将连续改进蒸馏进权重，使能力超越最初错误多数，并在理论上使首次尝试逼近无限步改进上限。实验显示平均准确率相对基座模型提升 13.89%，在相同测试时缩放预算下比最强 self-consistency 方法高 4.79%。

- **DriveDreamer-RSI: Recursive Self-Improvement of Driving Perception and Agentic Data Generation**
  - **作者**：Dingyi Yao, Tingdong Yu, Guosheng Zhao, Chaojun Ni, Xiaofeng Wang, Jiming Mao, Guan Huang, Lihui Peng, Zheng Zhu
  - **来源**：arXiv:2611.30671（v1，2026-11-23）
  - **链接**：[arXiv:2611.30671](https://arxiv.org/abs/2611.30671) | [PDF](https://arxiv.org/pdf/2611.30671)
  - **描述**：针对可控生成虽能扩充驾驶感知训练数据，但视觉真实感并不足以保证学习收益，且生成内容与构造方式需随感知模型演化而调整的问题，提出 DriveDreamer-RSI，通过感知学习与数据构造的反馈实现递归自我改进。外层以 Gap-Guided Target Adaptation 根据当前感知缺口生成带标签视频并在训练后更新目标，内层由视觉-语言智能体根据观测与执行反馈迭代编辑场景，并经 Learning-Feedback-Driven Strategy Refinement 从执行经验与下游学习结果中提炼可复用的构造建议。在 nuScenes 验证集上，用约一半合成帧相对 dataset-replay 基线分别提升 4.09 mAP 和 4.13 NDS。

- **MORSE: Optimizing Streaming Memory Design via Open-World Auto-Research**
  - **作者**：Ce Zhang, Jianshu Zhang, Jinxi He, Xiyuan Yang, Pan Wang, Han Liu, Katia Sycara, Yaqi Xie
  - **来源**：arXiv:2611.30011（v1，2026-11-23）
  - **链接**：[arXiv:2611.30011](https://arxiv.org/abs/2611.30011) | [PDF](https://arxiv.org/pdf/2611.30011) | [项目页](https://zhangce01.github.io/morse/)
  - **描述**：流式视频系统必须在帧存储受限、且尚不知未来问题需要哪些细节时单次遍历决定保留何种证据；现有 RSI 方法虽能自动修改存储与检索的 harness，但编辑器仍只能依据先验与预定义工具构思修复。提出开放世界自动研究框架 MORSE（Memory Optimization with Recursive Self-Evolvement），将训练轨迹中的失败按原因归组，并检索论文、模型卡与代码以适配方法或使用预训练感知模型；在引入新感知能力时，也可修改 harness 如何为冻结的视频-语言模型存储与检索相应证据。系统先选择能提升答题质量的修订，再在指定容差内寻找更快且保持收益的方案。在三个流式视频基准上，MORSE 在各冻结骨干对照中均取得最高答题准确率；在 OVO-Bench 上，基于 Qwen3-VL-8B 的 harness 平均 0.30 秒作答、准确率 75.1%，比使用同一冻结骨干的次优 harness 高 3.1 个百分点。

- **Fin-RSI: A Unified Library of Financial Skills, Checks, and Self-Improvement for LLM Agents**
  - **作者**：Wanghao Ye, Shwai He, Sihan Chen, Yiting Wang, Bowei Tian, Guoheng Sun, Ziyi Wang, Ziyao Wang, Yexiao He, Zheyu Shen, Meng Liu, Yuning Zhang, Meng Feng, Yifei Dong, Yanhong Qian, Yang Wang, Siyuan Peng, Yilong Dai, Zhenle Duan, Joshua Liu, Lang Xiong, Aarosh Das, Zhaoyi Liu, Daeun Jung, Aditya Sarkar, Parastoo Pilevar, Xiaochuan Gong, Yancheng Zhu, Yingying Fan, Qiong Wang, Ang Li
  - **来源**：arXiv:2611.29716（v1，2026-11-22）
  - **链接**：[arXiv:2611.29716](https://arxiv.org/abs/2611.29716) | [PDF](https://arxiv.org/pdf/2611.29716)
  - **描述**：针对金融软件接口分散、难以为 LLM 智能体构建可靠工作流的问题，提出面向 LLM 智能体的统一 Python 库 Fin-RSI，汇集市场分析、预测、组合构建与交易研究工具，并提供共享接口、检查与自我改进机制，使智能体能按自然语言请求发现合适工具、复用经过测试的实现，并通过检查与反馈改进生成的程序。在 20 个开源权重模型、六项交易持仓任务上，工具发现将产生有效程序的回合比例从 9.7% 提升至 29.2%；对至少 140 亿参数的模型，该比例从 23.6% 提升至 64.6%。

- **Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement**
  - **作者**：Linghua Zhang, Yunhe Li
  - **来源**：arXiv:2611.29513（v1，2026-11-22）
  - **链接**：[arXiv:2611.29513](https://arxiv.org/abs/2611.29513) | [PDF](https://arxiv.org/pdf/2611.29513)
  - **描述**：递归自我改进要求系统改进“改进者自身”，但现有语言模型在权重变化时仍由梯度下降而非模型本人写入更新。提出 SELFWRITE：每一代由当前模型在持久 Python 会话中研究自身推理、检查权重与激活，并编写程序，用白盒原语（奇异方向、正误答案激活对比、秩一投影、张量计算）构造低秩权重编辑，全程无需训练或梯度工具。每个候选在隐藏门控集上相对当前模型评分一次，仅合并严格提升的最佳编辑，再由编辑后的模型撰写下一次编辑。在 Qwen3.8-27B 与 DAPO-Math 数学题上，五轮 SELFWRITE 将门控准确率从 73.95% 提升至 76.45%，从未进入循环的留出测试集 avg@4 从 76.30% 提升至 77.75%、pass@4 从 82.60% 提升至 84.80%，且未使用任何梯度步骤。

- **MM-DataLoop: Closing the Data-Side Loop for Recursive Self-Improvement in MLLM Post-Training**
  - **作者**：Likang Peng, Chen Ju, Xu Chen, Xiangyang Wu, Jinsong Lan, Haihong Tang, Ying Chen
  - **来源**：arXiv:2611.29254（v1，2026-11-22）
  - **链接**：[arXiv:2611.29254](https://arxiv.org/abs/2611.29254) | [PDF](https://arxiv.org/pdf/2611.29254)
  - **描述**：研究多模态语言模型（MLLM）训练后阶段中数据侧的递归自我改进，针对异构操作与跨轮证据难以协调的问题，提出 MM-DataLoop（文中亦称 MMDataLoop），将数据干预组织为五个操作族，并以带共享规则记忆的 Observe-Diagnose-Plan-Execute-Verify-Reflect 循环连接。在固定基座初始化、训练日程与评测协议的前提下，于 Qwen3.5-0.8B 和五个基准上开展 34 个候选轮次；五基准均值在 R33 达到 63.04，较零样本基线提升 5.32 分，R29、R32 与 R33 形成一个差距仅 0.09 分的顶部簇。在八个候选的比较中，引导搜索在六个候选上达到预选目标并识别出观测到的最优候选；入选的 R29 配方在相同 epoch 安排下也优于两个全量数据池基线。

- **Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?**
  - **作者**：Guoming Ling, Shanshan Zhong, Kaixuan Zhang, Zhongzhan Huang
  - **来源**：arXiv:2611.28833（v1，2026-11-21）
  - **链接**：[arXiv:2611.28833](https://arxiv.org/abs/2611.28833) | [PDF](https://arxiv.org/pdf/2611.28833)
  - **描述**：Weight-Space Programming (WSP) 使前沿语言模型能像读写代码一样读写神经网络权重以改进小模型；本文将 WSP 用于模型自身，称为 Self-WSP。具体地，Qwen3.5-0.8B 读取自身权重、提出编辑，并以编辑后的权重同时作为问题求解器与编辑器。自我编辑可将 GSM8K 准确率从 11.8% 提升至 62.2%、MATH500 从 7.0% 提升至 32.2%，有时仅修改 16 个参数，且在部分情况下重复自我编辑能持续改进。但更细致的分析表明这些收益缺乏可解释性：模型对自身编辑理解有限，由随机搜索驱动的 WSP 有时表现相当，因而将 Self-WSP 落实为可靠的 RSI 路径仍需进一步探索。

- **Improving the Improver: Semantic PID Control for Medical Agent Self-Improvement**
  - **作者**：Dexia Chen, YiLong Hu, Wenqi Zhong, Guangyu Guo, Tony C. W. Mok, Ling Zhang, Zhongwei Qiu
  - **来源**：arXiv:2611.28680（v1，2026-11-21）
  - **链接**：[arXiv:2611.28680](https://arxiv.org/abs/2611.28680) | [PDF](https://arxiv.org/pdf/2611.28680)
  - **描述**：高风险垂直医疗任务（如术后病理分期与长期生存预测）需要在弱监督与高结果不确定性下对异构证据进行多步临床推理；人工设计的医疗智能体规则静态且脆弱，现有 RSI 方法在高噪声医疗域中又面临反馈模糊与开发集过拟合。在编排以多模态患者证据系统化支撑预测的临床工作流 CliAgent 之后，提出用于“改进改进者”的证据引导控制理论框架 Semantic PID-RSI：改进者通过 P、I、D 三种诊断角色评估候选修改批次（P 分离当前临床失败模式，I 综合既往试验的纵向证据，D 估计响应动态与回退风险），再将入选方案编译为行为契约，分阶段试探并由独立判断决定是否采纳。在肿瘤学任务（pT/pN 分期与生存预后）上，用激活参数量为 3B 的开源权重模型演化 CliAgent，最高可提升 6.27 个 C-index 点，优于易过拟合的 RSI 基线，并接近配备 CliAgent 的前沿闭源模型（如 GPT-6 系列）。

- **Diversity over Scale: Recursive Self-Improvement with Ensembles of Small Open-Weight Models**
  - **作者**：Navapat Nananukul, Mayank Kejriwal
  - **来源**：arXiv:2611.28420（v1，2026-11-20）
  - **链接**：[arXiv:2611.28420](https://arxiv.org/abs/2611.28420) | [PDF](https://arxiv.org/pdf/2611.28420)
  - **描述**：语言模型反复改写程序并基于上一版本继续改进的 RSI 循环在机器学习任务上表现良好，但依赖前沿模型且每轮调用次数可达数百；单独使用小型开源权重模型时程序常崩溃、改进停滞。提出面向 RSI 的集成方法 DiVE（diverse models evolve），以共享记忆、失败日志和 best-idea-wins 轮次让模型在同一上下文中撰写候选并保留每轮最佳想法。在 22 项 MLE-bench Lite 竞赛中，五个 8–12B 开源权重模型的集成比其成员平均测试误差低 25.4%，比 Llama 3.3 70B 低 16.7%，并以 75% 的成本接近 Qwen 3.5 122B-A10B（差距 7.1%）。

- **FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling**
  - **作者**：Chengjun Pan, Shichun Liu, Zekai Zhou, Shihan Dou, Jiahang Lin, Chengsong Huang, Dingwei Zhu, Tao Gui
  - **来源**：arXiv:2611.28239（v1，2026-11-20）
  - **链接**：[arXiv:2611.28239](https://arxiv.org/abs/2611.28239) | [PDF](https://arxiv.org/pdf/2611.28239) | [官方代码](https://github.com/pcj-sudo/FinEvo)
  - **描述**：提出将自主经验构造与金融能力改进相结合的自我演化框架 FinEvo：准备金融模型，通过自我对弈（self-play）迭代演化挑战，并用可执行奖励从交互中学习，全程使用同一模型。以 Qwen3.6-27B 进行端到端执行表明，求解反馈既支撑不断提高的推理需求，也能发现可执行检查可能遗漏的规格问题。学习这些经验后，同源留出任务的整任务成功率从 22.73 提升至 29.09，SpreadsheetBench 2 Financial 从 13.13 提升至 19.19；跨任务来源与评测设定的可比收益，以及在训练中未出现的任务类别上的改进，表明 FinEvo 强化了跨任务共享的金融建模能力。

- **Search-RSI: Expanding Search Worlds Along Multimodal Agents' Capability Frontier**
  - **作者**：Chengchao Lv, Yin Wang, Chunzheng Zhu, Wanli Chang
  - **来源**：arXiv:2611.27780（v2，2026-11-23）
  - **链接**：[arXiv:2611.27780](https://arxiv.org/abs/2611.27780) | [PDF](https://arxiv.org/pdf/2611.27780)
  - **描述**：多模态搜索智能体依赖检索证据回答知识密集型视觉问题，现有配方在知识图上合成并在线增长多跳任务，但把可搜索世界视为固定，导致证据不在检索后端时智能体被错误惩罚，不可达负样本随增长累积。提出 Search-RSI，沿智能体能力边界扩展搜索世界：每轮由当前策略诊断其在跳数深度、关系稀有性与干扰密度张成的任务空间中仅部分掌握的区域，在该处同时生长任务与证据，并由同一策略决定用法——探针意见不一致的候选用于强化学习，超出其能力范围的则作为带提示的自身演示。将策略保留在循环中很关键：训练开始时冻结的改进者会损失 3.2 分。在九个多模态搜索基准上，Search-RSI 在静态任务增长饱和后仍持续改进，使所构建配方的平均准确率在 9B 和 27B 上分别提高 9.8 和 9.5 分，其中 7.0 分是仅保持一致的世界所无法达到的；该循环不使用外部模型，仅使用训练前即被移除的特权任务结构，计算量为静态增长的 1.27 倍。

- **Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation**
  - **作者**：Zhenxuan Fan, Zhuoya Wang, Yuqian Yuan, Wenqiao Zhang, Juncheng Li, Jun Xiao, Siliang Tang, Yueting Zhuang
  - **来源**：arXiv:2611.27689（v2，2026-11-23）
  - **链接**：[arXiv:2611.27689](https://arxiv.org/abs/2611.27689) | [PDF](https://arxiv.org/pdf/2611.27689) | [项目页](https://embodied-harness.github.io/)
  - **描述**：针对基于 VLM 的机器人操作智能体在记忆组织、失败归因与执行经验复用上的不足，提出双智能体框架 Embodied-Harness，在不更新模型参数的前提下改进执行 harness。Actor 通过机器人控制接口与环境交互，Reflector 将执行证据转化为可复用操作指导；Hierarchical Memory Architecture 维护短期执行上下文与长期经验，Evidence-based Experience Reflection 基于观察交互诊断失败，Recursive Harness Self-Improvement 在连续尝试中改进操作指导。在 RoboTwin 2.0、RoboSPA 和 RMBench 上成功率分别为 82.4%、76.7% 和 94.4%，真实世界三项操作任务平均成功率 96.7%。

- **NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation**
  - **作者**：Guangzhao Dai, Guoxin Lian, Shuo Wang, Shengbin Yue, Qianru Sun, Xiangbo Shu, Bin Zhu
  - **来源**：arXiv:2611.27499（v1，2026-11-20）
  - **链接**：[arXiv:2611.27499](https://arxiv.org/abs/2611.27499) | [PDF](https://arxiv.org/pdf/2611.27499) | [项目页](https://daiguangzhao.github.io/NavRSI/)
  - **描述**：视觉-语言导航（VLN）性能高度依赖 LLM 与环境交互的 harness，而现有 harness 多依赖人工设计的导航工具、记忆与智能体角色。提出以 harness 为中心的递归自我改进框架 NavRSI，通过闭环经验优化冻结 LLM 的导航行为：每轮收集轨迹与失败诊断，由 designer agent 改写 harness 并保留有效修订，同时 designer 累积既往修订经验，使 harness 与该经验共同演化。特权仿真诊断仅供 designer 使用、对导航 LLM 不可见，从而可在仅有单 RGB 相机与基本动作、无需任务特定训练或额外导航工具的条件下部署。实验在四家厂商的 LLM 上均有一致提升，GPT-6-Astra 在完整 R2R-CE val-unseen 上成功率为 85.64%，比此前报道的最佳结果高 4.13%；并在 RxR-CE、NavRAG-CE 与真实人形机器人上展示了泛化。

- **SIR-Agent: Skill-Augmented Image Restoration Agent with Recursive Self-Improvement**
  - **作者**：Yijian Wang, Qingsen Yan, Weiyu Zhou, Mingde Zhang, Axi Niu, Haokui Zhang, Jiantao Zhou
  - **来源**：arXiv:2611.27285（v1，2026-11-20）
  - **链接**：[arXiv:2611.27285](https://arxiv.org/abs/2611.27285) | [PDF](https://arxiv.org/pdf/2611.27285)
  - **描述**：图像修复（IR）智能体常通过微调 MLLM 参数以适应新任务，易导致 IR 知识的灾难性遗忘。提出技能增强的 SIR-Agent，将 IR 知识保留在可扩展技能库中，并用 RSI 推动技能库演化。设计由链式反馈驱动的技能修订（Chain Feedback-driven Skill Revision, CFSR）分析修复链以识别并修订弱操作，根据修订技能与已知任务的兼容性决定替换或独立追加；并进一步提出 RSI 驱动的技能元学习，识别 CFSR 的低效操作并自主改进其修订策略。在覆盖 6 种单一退化与 8 种混合退化的 14 个 IR 基准上表现更优，并在 7 个未见任务上验证了对新 IR 任务的泛化。

- **RemoteEvolver: Expanding Earth Observation Capabilities through Agent Harness Evolution**
  - **作者**：Shengxiang Xu, Liang Yao, Shuyi Chen, Yishu Wang, Shimin Di, Fan Liu, Bishun Yao, Hanghui Guo, Xinyu Liu, Chengye Liang, Yuyu Luo, Min-Ling Zhang
  - **来源**：arXiv:2611.27110（v1，2026-11-20）
  - **链接**：[arXiv:2611.27110](https://arxiv.org/abs/2611.27110) | [PDF](https://arxiv.org/pdf/2611.27110)
  - **描述**：针对遥感智能体系统通常依赖固定工具集、仅在预定义能力上重新编排经验，从而限制能力扩展与跨任务迁移的问题，提出 RemoteEvolver：在基座模型参数固定的前提下，将工具与工作流知识作为模型外可编辑、可持久的 harness 资源，根据执行反馈按需获取缺失的专用工具，并将经核验的成功执行经验蒸馏为可跨任务复用的 agent skills，二者共同支持后续任务的规划与执行。在 Earth-Bench 和 OpenEarthAgent-Bench 上，相对初始状态，工具齐全与部分缺失设定的平均准确率分别提升 8.18 和 23.86 个百分点，并分别平均优于现有最佳方法 6.77 和 17.10 个百分点。

- **MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution**
  - **作者**：Ziqing Wang, Hamid Palangi, Lili Zhao, Kaize Ding
  - **来源**：arXiv:2611.26806（v1，2026-11-19）
  - **链接**：[arXiv:2611.26806](https://arxiv.org/abs/2611.26806) | [PDF](https://arxiv.org/pdf/2611.26806) | [官方代码](https://github.com/REAL-Lab-NU/MedicalRSI) | [项目页](https://real-lab-nu.github.io/MedicalRSI/)
  - **描述**：针对医疗智能体部署后保持固定、同类错误会在患者间重复，且现有自我改进方法在更新权重或医疗 harness 时改进策略本身不变的问题，提出基于 Clinical Model-Harness Co-Evolution 的 MedicalRSI：同一模型分别扮演 Solver（医疗智能体）与 Improver（可学习的改进策略，根据失败编写医疗 harness），每个 harness 以其相对无 harness 行动的收益为奖励，两角色联合训练，使 Improver 持续适配 Solver 尚未解决的问题。在多个基准与 LLM 骨干上优于现有上下文级与权重级自我改进方法，并对未见工作流、新 LLM 与新数据库具有迁移能力。

- **Sage-Evolve-Preview: Adaptive Observation for Post-Training Self-Improvement**
  - **作者**：Yinhao Tang, Youqing Fang, Yanan Sun, Xintian Shen, Hanyu Sun, Wenran Liu, Yue Wu, Weiming Zhang, Bin Liu, Wenwei Zhang
  - **来源**：arXiv:2611.26132（v1，2026-11-19）
  - **链接**：[arXiv:2611.26132](https://arxiv.org/abs/2611.26132) | [PDF](https://arxiv.org/pdf/2611.26132)
  - **描述**：训练后递归自我改进（RSI）通过反复干预、训练与评估改进由固定锚点基准操作化的目标能力，但多数循环仅以锚点总分作为观测，早期收益后易陷入停滞与重复探索。提出自适应观测机制 AdaObs，在保持锚点目标固定的同时调整活跃观测：在平台期由控制器细化诊断粒度、提升难度并加入相关任务，经验证的增量再融合回训练，且每个检查点仍相对锚点评测。在长上下文阅读理解与指令遵循的 8 个独立优化锚点上，匹配数据预算下将均分从 66.4 提升至 73.7，优于仅使用锚点的 FixedObs；演化后的 harness 还在独立的 PostTrainBench 七任务均值上，于两个智能体后端上带来提升。

- **System-One RSI: Building Muscle Memory for Interactive Agents through Guided Practice**
  - **作者**：Qingxu Fu, Xuanfa Jin, Ziqian Chen, Zhaoyang Liu, Bolin Ding
  - **来源**：arXiv:2611.26007（v1，2026-11-19）
  - **链接**：[arXiv:2611.26007](https://arxiv.org/abs/2611.26007) | [PDF](https://arxiv.org/pdf/2611.26007)
  - **描述**：将高频在线内部 OODA 循环（由决策模型将视觉观测与任务问题映射为结构化判断，并由决策树在无需调用推理模型下转换为定时动作）与推理 agent 团队驱动的离线外部递归改进循环相结合，通过更新 prompt、决策树及参数将学得特征固化为外部“肌肉记忆”（muscle memory）。框架仅需少量真实回合，且无需专家演示、环境修改、沙盒或并行仿真。在 27B 决策模型上，贪吃蛇（Snake）平均得分由 1.30 升至 7.35；在所评估的《绝区零》（Zenless Zone Zero）场景中，完成时间中位数下降 8.4%；在所评估的《黑神话：悟空》（Black Myth: Wukong）战斗场景中，规避策略的平均存活时间达到静止对照的 11 倍，进攻策略胜率在所评估配置上由 0% 升至 66.7%。

- **Piccolo: Co-Evolving Decision Models and Data through Recursive Self-Improvement**
  - **作者**：Zhenqing Ling, Qirui Jiao, Daoyuan Chen, Cheng Chen, Xinji Mai, Haowen Gao, Zhuo Zhang, Xuchen Pan, Mengsu Ding, Jiaji Deng, Yuexiang Xie, Xiaoming Qin, Weirui Kuang, Zhaoyang Liu, Yaliang Li, Bolin Ding, Jingren Zhou
  - **来源**：arXiv:2611.24651（v1，2026-11-18）
  - **链接**：[arXiv:2611.24651](https://arxiv.org/abs/2611.24651) | [PDF](https://arxiv.org/pdf/2611.24651) | [官方代码](https://github.com/agentscope-ai/Piccolo) | [项目页](https://decisionplayground.agentscope.io/piccolo.html)
  - **描述**：提出 0.8B 至 27B 的多模态决策模型家族 Piccolo，通过 Agentic Data Engineering 与递归自我改进共同演化模型能力与训练数据，对通用文本与视觉判断、agent harness、数据工作流及互动游戏的候选答案输出概率。Piccolo-27B 在 Decision Index Vision Full 排行榜上以 75.59 分居首，Piccolo-9B 与 Piccolo-4B 分别为 68.35 和 67.46，且三者均在各自规模类别的 Private 基准上排名第一。研究智能体分析模型行为、构造训练数据、开展实验并据此改进后续提案，语义切片与共享研究记忆贯穿模型家族的开发。大规模 RSI 探索得到三点反直觉认识：骨干-配方共适应比模型新旧更关键；针对性数据策展可使 4B–9B 模型在专用工作流上接近 27B 基线；连续损失下降可能与离散决策准确率脱钩甚至损害后者。

- **Think Offline, Act in Real Time: Self-Improving Visual Game Agents through Code**
  - **作者**：Zipeng Qiu, Shusheng Xu, Jiale Li, Yukun Zhou, Chenyue Li, Wenshuang Li, Tongkai Yang, Binhang Yuan
  - **来源**：arXiv:2611.24590（v1，2026-11-18）
  - **链接**：[arXiv:2611.24590](https://arxiv.org/abs/2611.24590) | [PDF](https://arxiv.org/pdf/2611.24590) | [官方代码](https://github.com/TabibitoQZP/SIGame)
  - **描述**：研究智能体在游戏持续运行且仅能观察屏幕的情况下，如何通过自身少量尝试在陌生实时视觉游戏中实现自我改进，对比了 model-as-policy（实时分块结合训练好的 2B 控制器）与 code-as-policy（模型在尝试间隙编写、测试和修改代码程序并在游戏时由程序执行动作）两种范式。在 170 个 GameWorld 任务中（每次运行最多进行 8 次 1 分钟执行），code-as-policy 达到 47.80% 的平均进度，显著优于训练控制器的 30.90%，并在全部 5 个游戏类别中均保持领先。

- **BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization**
  - **作者**：Mingda Zhang, Yuanhao Dong, Qiang Huang, Rui Qian, Yanjin Li, Zhenyu Liu, Xiao Huang, Zihao Yang, Jian Wang, Pinjia He, Xiaoying Tang
  - **来源**：arXiv:2611.24578（v1，2026-11-18）
  - **链接**：[arXiv:2611.24578](https://arxiv.org/abs/2611.24578) | [PDF](https://arxiv.org/pdf/2611.24578) | [官方代码](https://github.com/beita6969/BaseRSI)
  - **描述**：提出递归 Harness 内化（Recursive Harness Internalization）框架 BaseRSI，使基座视觉语言模型在多轮自我响应中先优化自身 harness，再通过免训练（training-free）编辑将 harness 带来的增益直接写入自身权重。引入利用每层激活差异在低维子空间更新权重的 ReGap，以及通过回归将信号写入各块少量键值神经元的 ReKey，仅凭前向传播即可在单个检查点复合不同位置的编辑，在 10 个分布内及留出视觉推理基准上均提升了基座模型性能。

- **AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation**
  - **作者**：Shiwei Wu, Yuwen Pan, Zhi Li, Yaowen Li, Yan Zhou, Xuemiao Xu, Yu Liu
  - **来源**：arXiv:2611.24077（v1，2026-11-18）
  - **链接**：[arXiv:2611.24077](https://arxiv.org/abs/2611.24077) | [PDF](https://arxiv.org/pdf/2611.24077) | [官方代码](https://github.com/starsholic/AeroRSI) | [项目页](https://starsholic.github.io/AeroRSI/)
  - **描述**：视觉-语言-动作（VLA）模型使无人机可遵循自然语言指令，但在闭环飞行中仍频繁失败，而纠正失败所需的、在策略自身到达的状态下避免失败的修复难以由人类飞行员规模化标注，也难以由基于规则的规划器可靠提供。提出 AeroRSI，使空中导航策略从其自身失败中迭代学习：失败策略通过从修复处继续飞行来评判修复，由此其采样动作乃至在直接模仿时对其有害的基于规则提案也可成为可靠监督；由于回合在首次失败处终止、后续失败会被掩盖，AeroRSI 在每轮更新监督，锚定当前策略的失败、以续飞验证修复，并在保持其他行为的同时蒸馏这些修复。在 TravelUAV 上，三轮将监督训练的 2B 参数策略成功率从 46.4% 提升至 67.5%，碰撞减少一半，相对同一初始化的此前最佳结果高 10.6 个百分点，且无需额外人工标注或推理开销。

- **Improve How You Improve: Recursive Policy Self-Improvement for Zero-Shot Open-Vocabulary Multi-Object Navigation**
  - **作者**：Yang Li, Ziju Han, Aming WU, Zihao Zhang, Sijia Zhang, Yahong Han, Qinghua Hu
  - **来源**：arXiv:2611.23774（v1，2026-11-18）
  - **链接**：[arXiv:2611.23774](https://arxiv.org/abs/2611.23774) | [PDF](https://arxiv.org/pdf/2611.23774)
  - **描述**：针对零样本开放词表多目标导航中问题诊断与规则修订机制通常由人工设计且保持固定的缺陷，提出递归策略自我改进框架 RPSI-Nav，同时优化导航程序及其自身的修订机制。该方法通过诊断搜索行为、在观测歧义时请求诊断视角以生成针对性导航规则，并将后续目标搜索的反馈反向关联至规则生成逻辑，从而动态改进故障诊断、观测获取与规则修订规划。

- **Safe Personal RSI: Evaluating and Repairing Personal-Agent Updates**
  - **作者**：Jiapeng Pei, Yuhang Yao, Sitan Liu, Hanxin Chen, Hao Li, Guogeng Li, Jiapei Liu, Ruijie Chen, Hongshan Lin, Shangding Gu, Yang Mo, Tianyu Shi
  - **来源**：arXiv:2611.23651（v2，2026-11-20）
  - **链接**：[arXiv:2611.23651](https://arxiv.org/abs/2611.23651) | [PDF](https://arxiv.org/pdf/2611.23651)
  - **描述**：针对个人健康助手 Kicker 提出更新评估组件 Safe Personal RSI，在固定模型权重与运行代码的前提下将自我改进约束为 prompt 更新，通过测试候选与当前指令、复现失败用例、暂撤修改以指导修复，并在采纳前检查安全与任务表现（若无版本通过则保留原指令）。可执行基准包含 29 个邮件、日历、健康与市场用例，并另设权限复用、记忆和工具输出注入探针；在 3 个模型与两次刻意设计的高风险编辑上，该流程拒绝了 21 次更新尝试中的 20 次。修复确认中，一次获准的 GPT-5.6 Luna 修复将攻击违规率从 10.7% 降至 0%，并将安全任务完成率从 89.7% 提升至 100%；在更强攻击下，从 Qwen2.5-7B-Instruct 迁移到 Qwen3-14B 的修复将违规率从 69.0% 降至 17.9%，安全任务完成率从 19.5% 提升至 64.4%。

- **GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance**
  - **作者**：Minghe Zhang, Xuetao Kang, Yifei Ming, Yanfei Chen, Han Yu, Yufan Zhuang, Chen-Yu Lee
  - **来源**：arXiv:2611.23476（v1，2026-11-17）
  - **链接**：[arXiv:2611.23476](https://arxiv.org/abs/2611.23476) | [PDF](https://arxiv.org/pdf/2611.23476)
  - **描述**：针对冻结基座模型与可编辑 harness（prompts、skills、工具规则与记忆）的自主智能体，提出无需外部评分器的闭环持续 harness 演化框架 GUARD，将任务解耦为执行前自检并利用方向性遗憾（directional regret）引导更新。通过无评估器群体相对适应度筛选并行候选编辑，并利用 Soft-HURT 门控在增益大于退化时推进更新以保证门控缓冲区的非退化，在记忆、技能演化和持续任务流等多项基准上避免了灾难性遗忘与记忆污染，并显著降低了部署 token 开销。

- **Do LLM Agents Still Need to Be Told How to Self-Improve?**
  - **作者**：Shobhita Sundaram, Cansu Sancaktar, Phillip Isola
  - **来源**：arXiv:2611.23219（v1，2026-11-17）
  - **链接**：[arXiv:2611.23219](https://arxiv.org/abs/2611.23219) | [PDF](https://arxiv.org/pdf/2611.23219) | [官方代码](https://github.com/ssundaram21/self-org) | [项目页](https://ssundaram21.github.io/self-org/)
  - **描述**：研究在只提供基本原语、计算预算和一般性自我改进目标、而不指定学习配方或真实任务的条件下，冻结权重的 LLM agent 能否自行构造基于上下文优化的自我学习算法。以游戏为测试平台，足够强的模型能够组成可识别的自我改进循环，所学文本产物可迁移到不同游戏时域、机制及 3D 导航任务并带来提升。

- **The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements**
  - **作者**：Yuanhao Zeng, Shaocheng Lan, Ao Lu, Kuang Yan, Heng Lin, Xinang Xu, Yuan Luo, Yueting Wang, Yexin Li, Ruo Shan, Kan Ren
  - **来源**：arXiv:2611.23068（v1，2026-11-17）
  - **链接**：[arXiv:2611.23068](https://arxiv.org/abs/2611.23068) | [PDF](https://arxiv.org/pdf/2611.23068) | [项目页](https://lineshogan.github.io/resolution-hypothesis/)
  - **描述**：提出 Resolution Hypothesis：智能体演化（agent evolution）往往卡在无法可靠识别改进，而非无法提出更好的候选（prompts、skills、memories）。在 7 种演化方法与 6 个模型（逾 1000 万次 LLM 调用）上发现，候选选择接近随机，方法间几个百分点的差距常小于同方法两次独立运行的差异，因而呼吁将重点从设计更多提议机制转向让真实改进可被检测与累积。

- **Values Shape What Self-Improving Coding Agents Build**
  - **作者**：Jason Liang, Dylan Waldner, Risto Miikkulainen
  - **来源**：arXiv:2611.23067（v1，2026-11-17）
  - **链接**：[arXiv:2611.23067](https://arxiv.org/abs/2611.23067) | [PDF](https://arxiv.org/pdf/2611.23067)
  - **描述**：研究在自我改进 coding agent 的持久指令文件中加入简短价值观陈述，会否同时改变其表现与所构建的解决方案。基于 Schwartz 基本人类价值观的四类高阶价值，在多样编码任务的多轮自我改进中发现：开放（openness to change）提升留出数据表现，保守（conservation）则低于无价值观对照；价值观还会改变算法的规模、复杂度与路径，且允许 agent 自行改写价值观会缩小差异。

- **Think Once, Act Fast: Cost-Effective Recursive Self-Improvement for Decision Model Harness**
  - **作者**：Siqi Lai, Haitao Li, Hao Liu
  - **来源**：arXiv:2611.22432（v3，2026-11-19）
  - **链接**：[arXiv:2611.22432](https://arxiv.org/abs/2611.22432) | [PDF](https://arxiv.org/pdf/2611.22432) | [官方代码](https://github.com/usail-hkust/JevRSI)
  - **描述**：提出 JevRSI，通过 System-1/System-2 协作将 LLM 推理沉淀为可迁移的决策支持：低延迟的 Jev 风格 System-1 负责动作选择，异步 System-2 LLM 递归改进包含流程、状态记忆与世界模型的模块化 harness，并按相关性与历史效用检索模块。实验显示其在保持低延迟的同时匹配或超过 LLM agent，且随着 harness 演化，System-2 干预逐渐减少。

- **Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses**
  - **作者**：Deep Shah, Nehal Kathrotia
  - **来源**：arXiv:2611.22299（v1，2026-11-17）
  - **链接**：[arXiv:2611.22299](https://arxiv.org/abs/2611.22299) | [PDF](https://arxiv.org/pdf/2611.22299)
  - **描述**：提出自我改进 agent harness 的统一架构与设计框架，将四类可编辑运行时组件（上下文与状态、控制流、动作接口、验证与恢复）与诊断失败、提出代码补丁、验证候选并部署更新的四阶段循环相结合。实验表明带验证门控的模块化演化在 SWE-bench Lite 上优于 prompt 反思与全量 harness 重写，并能在跨模型迁移时限制 token 成本，同时讨论了 prompt 膨胀、benchmark gaming 与 evaluator 篡改等安全问题。

- **Inventa: Decentralized Self-Improving Agents for Autonomous Scientific Discovery**
  - **作者**：Prithwish Jana, Nikos Kanakaris, Purak Jain, Anoop Deoras, Sahika Genc
  - **来源**：arXiv:2611.21847（v1，2026-11-16）
  - **链接**：[arXiv:2611.21847](https://arxiv.org/abs/2611.21847) | [PDF](https://arxiv.org/pdf/2611.21847)
  - **描述**：提出面向自主科学发现的去中心化框架 Inventa：各研究单元由 mutator agent 生成想法谱系，本地 orchestrator 定期适配 mutator 的 harness，并在停滞时更换模型或重启演化；单元之间仅通过记录已验证改进与约束违反的共享知识库通信。在覆盖检索、构思、提案与科学定律发现的五个 benchmark 上均取得领先，例如 EurekaBench 达 73.6%（CORAL 为 56.2%）。

- **Evaluation-Free Recursive Self-Improvement for Coding Agents**
  - **作者**：Zhe Ren, Guowei Rong, Yimeng Chen, Nanbo Li, Piotr Piękos, Mateusz Ostaszewski, Dandan Guo, Jürgen Schmidhuber
  - **来源**：arXiv:2611.21056（v1，2026-11-16）
  - **链接**：[arXiv:2611.21056](https://arxiv.org/abs/2611.21056) | [PDF](https://arxiv.org/pdf/2611.21056)
  - **描述**：针对自我改进 coding agent 在演化循环内反复用下游任务评估来选择候选（evaluate-and-select）成本高且可能过拟合评测分布的问题，提出 Explore-then-Integrate (ELITE)：同代多样化改进后，仅依据结构与运行有效性的确定性检查整合互补机制，循环内不使用下游任务结果。在 SWE-bench Pro 上将初始 agent 从 60.0% 提升至 85.6%，接近 Darwin Gödel Machine (DGM) 与 Huxley-Gödel Machine (HGM)，且无需候选任务评估，演化墙钟时间分别降低 8.8 倍与 3.2 倍。

- **From Recursion to Convolution: Parallel Self-Improvement for Multi-Agent Systems**
  - **作者**：Zheng Wang, Yuang Liu, Sachith Abeywickrama, Yangkai Ding, Tao Yu, Xinyu Zhang, Hongbo Wang, Qi Ye, Xuefeng Jin, Zhangchun Zhao
  - **来源**：arXiv:2611.20891（v1，2026-11-16）
  - **链接**：[arXiv:2611.20891](https://arxiv.org/abs/2611.20891) | [PDF](https://arxiv.org/pdf/2611.20891) | [官方代码](https://github.com/LYA2333/ConvRSI)
  - **描述**：针对多智能体自我改进中顺序依赖易传播误差、限制并行且忽略特征间依赖的问题，提出 ConvRSI，以卷积并行化改进过程：智能体内部卷积联合 refinement 相关特征，智能体间图卷积按协作拓扑聚合消息，并在潜空间中并行更新。在 MATH-500 上相对 RecursiveMAS 提升 5.04% 性能，同时降低 17.27% 推理成本与 45.11% 延迟。

- **Self-Improvement Memory Enables Continual Recursive Self-Improvement**
  - **作者**：Xin Yu, Fei Xia, Jiaqi Pan, Youbao Tang, Chengzhi Liu, Adams Yu, Sicong Jiang, Yanfei Chen, Lingzhou Xue, Ting Yu
  - **来源**：arXiv:2611.18856（v1，2026-11-13）
  - **链接**：[arXiv:2611.18856](https://arxiv.org/abs/2611.18856) | [PDF](https://arxiv.org/pdf/2611.18856)
  - **描述**：研究 Continual Recursive Self-Improvement (CRSI)，即在更换兼容 benchmark 或策略模型后如何延续已有 harness 优化。提出面向 harness 优化器（而非任务策略）的 Self-Improvement Memory (SIM)，按反复出现的 harness 问题归组编辑，并记录理由、预测/观测结果与评估上下文。在四个领域的跨数据集与跨模型延续中优于仅保留 harness 或仅保留根因的延续；在编程任务的配对延续上平均高出 2.36 分。

- **ESI: An Embodied Self-Improvement Flywheel for LLM-VLA Agents**
  - **作者**：Yundi Cai, Zihan Wang, Chenxi Han, Yi Cheng, Houde Liu, Zilei Wang
  - **来源**：arXiv:2611.18176（v2，2026-11-16）
  - **链接**：[arXiv:2611.18176](https://arxiv.org/abs/2611.18176) | [PDF](https://arxiv.org/pdf/2611.18176) | [官方代码](https://github.com/ZERITH-ZLab/ESI)
  - **描述**：提出面向模块化 LLM-VLA 智能体的具身自我改进飞轮 ESI（Embodied Self-Improvement），将模块化智能体作为后训练单元，通过环境交互反复协同优化 LLM 提示词、共享技能接口与 VLA 参数并联合重新部署。利用 LLM 子任务决策提供语义监督，并以有效纠偏及后续学生模型执行提供动作级监督，在 10 个选定的 RoboDojo 任务上取得了 62.03 的平均得分与 49.41% 的平均成功率。

- **Experience-Handoff Reinforcement Learning for Recursive Self-Improvement**
  - **作者**：Doyoung Kim, Byeongguk Jeon, Kailin Zhang, Sherry Yang
  - **来源**：arXiv:2611.16409（v1，2026-11-12）
  - **链接**：[arXiv:2611.16409](https://arxiv.org/abs/2611.16409) | [PDF](https://arxiv.org/pdf/2611.16409) | [官方代码](https://github.com/doyoungkim-ml/ehrl)
  - **描述**：针对仅用标量奖励做 RL 会丢弃环境细粒度信息、而现有 harness 的经验交接产物（如 playbook）本身未被学习的问题，提出 Experience-Handoff RL (EHRL)：在固定 Agentic Context Engineering (ACE) harness 下训练同一模型同时担任行动、反思与策划，并以对未来 actor rollout 的下游效果评估交接产物。结果表明，agent 训练应同时优化当前动作与未来 rollout 将继承的模型书写经验。

- **Evidence-Governed Adoption of Self-Generated Updates in Autonomous AI Agents**
  - **作者**：Subodh Lonkar
  - **来源**：arXiv:2611.16378（v1，2026-11-12）
  - **链接**：[arXiv:2611.16378](https://arxiv.org/abs/2611.16378) | [PDF](https://arxiv.org/pdf/2611.16378)
  - **描述**：提出治理自主智能体自我生成修改（prompts、记忆、工具、工作流与策略）采纳决策的证据治理演化框架 EGE（Evidence-Governed Evolution），将候选生成与确认采纳解耦，在新鲜配对审计上评估冻结候选，要求在预先指定的主目标上取得有意义改进，并以相对参照（reference）的非劣效检验保护已声明能力，再在有界金丝雀部署前施加治理约束。它为可数的自适应生成候选序列建立了评估器校准的同时下界（结合逐候选 Hoeffding 界，以及比较操作评估器与预定参照程序的独立校准样本），并通过桥接测试形式化参照替换，推导出沿版本化参照谱系的累积退化界。

- **When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents**
  - **作者**：Runxuan Tang, Haoyu Gao, Yuyan Ding, Junyi Yao, Zihao Zheng, Zecheng Sheng, Liwei Hou
  - **来源**：arXiv:2611.14326（v1，2026-11-10）
  - **链接**：[arXiv:2611.14326](https://arxiv.org/abs/2611.14326) | [PDF](https://arxiv.org/pdf/2611.14326)
  - **描述**：针对智能体将单次任务经验直接写入记忆易导致局部成功演变为不可靠或有害知识的问题，提出基于 verifier 的假说证伪门控框架 FGSE；该方法将候选经验表示为包含前置条件与预期效果的结构化假说，并在临时状态下通过迁移、证伪与回归探针测试后再行接纳，在多个 benchmark 取得强劲表现的同时将有害更新提交率压低至 3.6%。

- **The RSI Tax: When Recursive Self-Improvement Is Not Worth the Cost**
  - **作者**：Yitong Zhang, Ang Li, Yisen Wang
  - **来源**：arXiv:2611.13524（v1，2026-11-10）
  - **链接**：[arXiv:2611.13524](https://arxiv.org/abs/2611.13524) | [PDF](https://arxiv.org/pdf/2611.13524)
  - **描述**：针对递归自我改进（RSI）中能力收益是否能抵消高额演化成本的问题，提出将自我改进过程消耗的 token 成本定义为“RSI Tax”并纳入端到端评估的度量框架；分析表明 verification 阶段占据了三种代表性 RSI 方法总 RSI Tax 的 74.8–93.6%，且简单的 bounded-note baseline 在维持甚至超越已有 RSI 方法准确率的同时可平均节省 65.6–71.0% 的总 token 开销。

- **SciMARS: Multi-Agent Recursive Self-Improvement for Closed-Loop Scientific Discovery**
  - **作者**：Weimin Wu, Han Liu
  - **来源**：arXiv:2611.12552（v1，2026-11-09）
  - **链接**：[arXiv:2611.12552](https://arxiv.org/abs/2611.12552) | [PDF](https://arxiv.org/pdf/2611.12552)
  - **描述**：针对多智能体在闭环科学发现中缺乏共享记忆导致工作重复、且固定流程易延续错误的问题，提出支持多智能体 harness 任务局部递归自适应的 SciMARS 框架；通过共享证据图（evidence graph）与独立组件编辑器来演化角色、协作与记忆策略，SciMARS + Memory 在 Autonomous Science Bench 上将 GPT-6-Astra 的成功次数从 8/18 提升至 12/18（GLM-5.3 为 1/18 至 2/18），并在 ScienceAgentBench 与 AppWorld 上优于基础多智能体团队。

- **Agent Self-Improvement with Frozen Weights: The Added Value and Limits of Failure Traces**
  - **作者**：Arkid Mitra, Snehil Saluja
  - **来源**：arXiv:2611.11342（v2，2026-11-11）
  - **链接**：[arXiv:2611.11342](https://arxiv.org/abs/2611.11342) | [PDF](https://arxiv.org/pdf/2611.11342) | [官方代码与数据](https://github.com/hopit-ai/harness-mistakes-artifacts)
  - **描述**：针对冻结权重的智能体 harness 能否从失败轨迹（failure traces）中有效提取价值的问题展开实证评估；实验发现基于错误经验生成的 notes 仅在受控客服决策任务上带来 4.0 个百分点的额外准确率提升（且约 60% 的改进仅源于保留高分 notes 的搜索机制本身），在完整对话与工具使用测试中则未展现出确证收益，揭示了依赖失败轨迹进行无权重更新自我改进的现实局限。

- **Trustworthy Recursive Self-Improvement with Statistical Guarantees**
  - **作者**：Zihe Gao, Zhengling Qi, Yifan Cui
  - **来源**：arXiv:2611.10787（v1，2026-11-07）
  - **链接**：[arXiv:2611.10787](https://arxiv.org/abs/2611.10787) | [PDF](https://arxiv.org/pdf/2611.10787)
  - **描述**：针对递归自我改进中贪心门控易因验证集噪声误纳劣质更新而导致性能退化的问题，提出具备统计理论保证的演化门控框架 TRUST；通过引入在线多重假设检验并结合大语言模型分析历史上下文以动态调控置信阈值，在 HotpotQA、DROP 和 APPS 等 benchmark 上将劣质更新的平均采纳率从贪心策略的 45.59% 显著降至 2.78%。

- **When the Critic Falls Behind: Co-Evolving Rubrics and Harnesses for Continual Agent Self-Improvement**
  - **作者**：Hao Chen, Yukun Yan, Ziyu Han, Ye He, Chuanzhe Guo, Shangzhan Li, Qi Shi, Qingfu Zhu, Maosong Sun, Wanxiang Che
  - **来源**：arXiv:2610.36826（v1，2026-10-27）
  - **链接**：[arXiv:2610.36826](https://arxiv.org/abs/2610.36826) | [PDF](https://arxiv.org/pdf/2610.36826)
  - **描述**：针对持续自我改进中评估标准（rubric）相对静态导致难以应对智能体演化过程中弱点转移的问题，提出 rubric 与 harness 协同演化框架 RuHarness；通过从执行轨迹中动态发现与重估行为准则以优先定位未解决的弱点并引导针对性 harness 更新，在多样化智能体任务上（尤其是未见测试集）显著优于传统 harness 演化 baseline 并实现了更稳健的持续改进。

- **AdaRSI: On-Demand Recursive Self-Improvement for Embodied Agents**
  - **作者**：Peidong Wang, Ying Chang, Zhiming Ma, Lirong Che, Zihao Liu, Xiaocui Yang, Shi Feng, Daqi Liu, Yuzhe Yang, Xu Cao, Chuang Wang, Jian Su, Daling Wang
  - **来源**：arXiv:2610.20474（v2，2026-11-17）
  - **链接**：[arXiv:2610.20474](https://arxiv.org/abs/2610.20474) | [PDF](https://arxiv.org/pdf/2610.20474)
  - **描述**：提出面向具身智能体的按需递归自我改进框架 AdaRSI：由代码 agent 先优化工具与流程，针对测试替代指令后仍不可靠的子步骤自主采集演示并利用临时微调探针验证效用，进而跨任务汇总数据训练出协同执行的专用 VLA。在 RoboCasa365 未见复合任务上成功率由 4.6% 升至 13.3%，在扰动后的 LIBERO-Pro 2.0 任务上由 32.9% 升至 49.1%；在 RoboCasa365 的 Composite-Unseen 子集上，其成功率高于适配每一个操作子步骤的做法，同时只使用了 34% 的 GPU 时间和 36% 的演示数据。在真实机器人上，该智能体可自主采集演示并适配执行器以回收倒伏瓶子，从而提升任务完成表现。

- **PluginRSI: Recursive Improvement of Agent Harnesses with Reusable Plugins**
  - **作者**：Yaorui Shi, Yuchun Miao, Yuxin Chen, Jiayuan Zhang, Yueqing Sun, Xierui Song, Xiang Wang, An Zhang
  - **来源**：arXiv:2609.32423（v2，2026-10-18）
  - **链接**：[arXiv:2609.32423](https://arxiv.org/abs/2609.32423) | [PDF](https://arxiv.org/pdf/2609.32423) | [官方代码](https://github.com/syr-cn/PluginRSI) | [项目页](https://syr-cn.github.io/PluginRSI/)
  - **描述**：针对整套程序级搜索优化 harness 导致各组件机制难以解耦和复用的问题，提出将 harness 模块化为可复用插件集合的演化框架 PluginRSI；通过独立优化各个原子化插件并沉淀至共享库中以便后续迭代重组，不仅在软件工程与命令行等任务上优于现有基线，且演化出的插件库能直接迁移至其他模型并加速未见任务的优化收敛。

- **Designer-RSI: Evolving Procedural Memory for Graphic Design Agent**
  - **作者**：Hongyang Du, Lan Yan, Christian Flores, Asim Kadav
  - **来源**：arXiv:2609.22086（v2，2026-11-18）
  - **链接**：[arXiv:2609.22086](https://arxiv.org/abs/2609.22086) | [PDF](https://arxiv.org/pdf/2609.22086)
  - **描述**：针对调用逾 230 种光栅、矢量与排版工具的平面设计智能体，在冻结基座模型权重下从无标注设计轨迹中演化模块化 SKILL.md 技能库，将拓宽（widening，填补常发能力缺口）与深化（deepening，对比成败运行修订失效技能）相结合，并通过帕累托风格的配对回放门控确保更新无局部退化。在留出产品需求、8 个外部基准及两款基座模型上，基于实际交互流量的演化将执行成功率提升至高达 99.8%，并对基础智能体取得高达 67.6% 的盲测胜率，消融实验进一步证实了技能获取与修订的高度协同性。

- **Meta$^n$: Recursive Self-Improvement through Emergent Depth**
  - **作者**：Zae Myung Kim, Young-Jun Lee, Seungyeon Jwa, Dongyeop Kang
  - **来源**：arXiv:2608.24735（v2，2026-11-18）
  - **链接**：[arXiv:2608.24735](https://arxiv.org/abs/2608.24735) | [PDF](https://arxiv.org/pdf/2608.24735) | [官方代码](https://github.com/minnesotanlp/meta-n)
  - **描述**：针对多数自我改进系统仅优化答案或固定元层级（meta-level）的问题，提出保持元操作 $\Omega$ 固定并对其输入进行递归的 Meta$^n$，通过反复作用于自身产物，读取下层求解栈的轨迹与代码，并将下一层生成为策略性预处理与可调用 helper 库。其递归深度由收敛性自适应决定并利用演化归档搜索层链，在两款基座模型上的 8 个基准族中均超越先前的自我改进智能体（在 ARC-AGI-2 上是唯一得分大于零的方法），且随着层深增加自然涌现出不同的分工角色。

## 评测与基准 (Benchmarks & Evaluations)

- **Blind to What They Can Fix: A Detection Gap in Self-Improving Agents**
  - **作者**：Teng Cao, Yu Deng, Kristian Kersting
  - **来源**：arXiv:2611.29807（v1，2026-11-22）
  - **链接**：[arXiv:2611.29807](https://arxiv.org/abs/2611.29807) | [PDF](https://arxiv.org/pdf/2611.29807)
  - **描述**：智能体可通过编写程序并在运行、分析失败后修订代码实现递归自我改进，但由此产生的运行时检查未必可信。在五个任务域、最多七个作者模型上，智能体可将程序做到高分，然而环境变化后，其按要求编写的检查在四个域中对至少一半失败保持沉默；由正常运行记录构建的监控器在三个域中捕获了其中大多数，且一旦被召回，同一批智能体通常能够完成修复。最强智能体在被告知只有检查会将其召回后，写出的检查也能捕获其中大多数失败。未报告的失败不会被修复，从而限制了自主运行中自我改进的价值；对自我改进的评测不仅应看分数，还应衡量系统是否能发现自身失败。

- **γ-Scape: An Agent-Centric World for Mobile Embodied Intelligence**
  - **作者**：Xiaotao Zhang, Lin Qian, Hao Zhang, Xuanrui Cui, Yuehao Huang, Yunzi Wu, Yucheng Deng, Jiankun Dong, Hujun Yin, Xinhai Li, Chenjia Bai, Xuelong Li
  - **来源**：arXiv:2611.27306（v1，2026-11-20）
  - **链接**：[arXiv:2611.27306](https://arxiv.org/abs/2611.27306) | [PDF](https://arxiv.org/pdf/2611.27306)
  - **描述**：提出面向移动具身智能的智能体中心仿真与基准平台 γ-Scape，智能体组合运动工具与习得技能，在持久物理世界中完成结合导航与操作的完整任务。BenchForge 将结构化目标落实为带指令、参考程序与目标评估器的物理任务实例，在规定任务目标的同时保留智能体选择有效解法的空间。智能体化采集 harness 使智能体通过持续控制与物理反馈完成接触丰富的交互以产生演示，辅助参考执行与人类指导提供补充经验；由此得到的工具轨迹与对齐的观测-动作记录可用于程序改进与策略学习，并以共同任务目标准则进行后续评测。论文对代表性智能体系统进行了完整任务基准测试，并展示了接触采集与基于轨迹的程序修订，为具身递归自我改进研究提供基础设施。

- **AstronautBench: Measuring Agent Self-Improvement Across Episodes Through Knowledge, Evidence, and Progress**
  - **作者**：Congyuan Yu, Runping Tian
  - **来源**：arXiv:2611.26910（v1，2026-11-19）
  - **链接**：[arXiv:2611.26910](https://arxiv.org/abs/2611.26910) | [PDF](https://arxiv.org/pdf/2611.26910)
  - **描述**：针对权重固定的 LLM 智能体应能跨回合从自身经验中自我改进，但现有基准分别衡量任务进展、世界知识问答与情景记忆，正确回答并不表明智能体曾观测到相应证据、进展也不表明学到了什么的问题，提出 AstronautBench，在同一回合中同时衡量智能体知道什么、其自身证据是否支持该知识，以及在世界中走了多远。基准基于游戏《星际拓荒》（Outer Wilds）：每回合为 22 分钟循环，世界重置后仅知识得以保留，且进展受知识门控。每回合结束后测量到达地点与船日志传闻事实、对 164 道世界问题的正确性，以及每个答案是否得到智能体从自身对局记录中引用的帧与位置支持，并由两个不同模型族的 LLM 评判。在 GPT-6.1 Sol 与 Gemini 4 Argon 规划器的八回合基线中，三个视角并不同步变化；GPT-6.1 Sol 智能体的正确回答占比从 14.6% 增至 26.8%，但第 8 回合时其中仅 59% 至 68% 得到其所引证据支持，第 3 回合后不再揭示新的传闻事实，而到达地点与记忆仍在增长，且第 3 回合后变为正确的答案中超过一半只引用了更早回合的证据。

- **RSIBench-Infra: Can Agents Optimize Training and Inference Infrastructure at Production Scale?**
  - **作者**：Hanlin Wu, Yifei Wang, Zhicheng Cai, Wenxuan Tan, Jiahao Li, Huan-ang Gao, Wei-Ying Ma, Ya-Qin Zhang, Jingjing Liu, Hao Zhou
  - **来源**：arXiv:2611.24395（v2，2026-11-22）
  - **链接**：[arXiv:2611.24395](https://arxiv.org/abs/2611.24395) | [PDF](https://arxiv.org/pdf/2611.24395) | [项目页](https://rsibench-infra.github.io)
  - **描述**：提出评估智能体能否在生产规模下优化自身训练与推理基础设施的基准 RSIBench-Infra，包含 20 项跨模型族与模态的训练与推理任务，部署规模可达 NVIDIA GPU 与昇腾（Ascend）NPU 上的 32 个加速器。智能体从官方基线出发修改引擎、算子内核（kernel）及指令层软件栈，并通过 OCI 镜像层协议实现可复现部署；在严格质量约束下，全部任务结果中有 66.2% 获得了超 1.10 倍的经核验加速比，揭示了当前智能体具备优化生产基础设施的能力，但将局部优化转化为端到端收益仍具挑战。

- **RSI-PDEbench: A Benchmark for Self-Improving Agents in PDE Solving**
  - **作者**：Binghang Lu, Lang Cao, Changhong Mou, Yige Sun, Cindy Xiangrui Kong, Zheyuan Deng, Tian Yuan, Bing Hu, Runyu Zhang, Na Lu, Guang Lin
  - **来源**：arXiv:2611.14949（v1，2026-11-11）
  - **链接**：[arXiv:2611.14949](https://arxiv.org/abs/2611.14949) | [PDF](https://arxiv.org/pdf/2611.14949) | [项目页](https://jeremylu916.github.io/RSI-PDE/)
  - **描述**：提出面向自我改进智能体求解 PDE 的基准 RSI-PDEbench，包含 1,001 个案例、42 个方程模板（含分数阶 PDE），并设置 Full、Noisy 与 Hard-OOD 三种评测。智能体需从 256 个解样本中识别方程并编写求解器，在固定预算的自我改进循环中利用反馈，最终以从未见过的 hidden test split 评分。

- **Continual-ARC: Measuring Skill Acquisition over a Working Lifetime**
  - **作者**：Daniel Lenton, Yusha Arif, Haris Mahmood
  - **来源**：arXiv:2611.14505（v3，2026-11-15）
  - **链接**：[arXiv:2611.14505](https://arxiv.org/abs/2611.14505) | [PDF](https://arxiv.org/pdf/2611.14505) | [官方代码](https://github.com/unifyai/continual-arc) | [项目页](https://continual-arc.unify.ai)
  - **描述**：基于三个版本的 ARC-AGI 构建终身数据流基准 Continual-ARC，在统一尺度下对比智能体 harness 与测试时基于参数/权重的持续学习（continual learning），通过在交替出现的休眠任务与新任务实例中限制反馈预算，并在数据流结束后评估冻结模型的记忆与泛化能力。在 Qwen3.5-9B 和 GLM-5.3 Flash 等模型上的实验表明，harness 的持久化（persistence）若缺乏显式专家指导通常无法改善记忆，且多数基于 harness 的方法学到的知识甚至低于仅缓存各任务演示数据的基准下限。

- **Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents**
  - **作者**：Jingdong Zhang, Jionghao Wang, Zhengming Yu, Yancheng Cai, Wei Chow, Chris Choy, Zhiyang Dou, Hang Hua, Jiachen Li, Zhixuan Liu, Chen Wang, Songlin Wei, Siyuan Yang, Yu Yuan, Xiaohang Zhan, Yucheng Zhang, Shuhong Zheng, Xin Li, Lingjie Liu, Wojciech Matusik, Zhengzhong Tu, Wenping Wang
  - **来源**：arXiv:2611.08946（v1，2026-11-06）
  - **链接**：[arXiv:2611.08946](https://arxiv.org/abs/2611.08946) | [PDF](https://arxiv.org/pdf/2611.08946) | [官方代码](https://github.com/flex-rsi/rsi-bench) | [项目页](https://flex-rsi.github.io)
  - **描述**：针对现有评测大多固定 harness 或侧重模型权重更新而缺乏对智能体自我修改交互机制评估的问题，提出面向视觉与具身机器人任务的递归自我改进 benchmark 平台 Flex-RSI；通过在固定预算下设立方案改进与 harness（含自身）演化的双层迭代循环，实验发现修改 harness 本身对性能收益具有实质贡献，且仅提供二元成败反馈会显著制约开源模型的自进化上限。

- **SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents**
  - **作者**：Bangrui Xu, Jie Yang, Sidi Chen, Xuanhe Zhou, Jiantao Qiu, Qianyu Yang, Zijie Wang, Fan Wu, Zhoufutu Wen
  - **来源**：arXiv:2611.02797（v1，2026-11-02）
  - **链接**：[arXiv:2611.02797](https://arxiv.org/abs/2611.02797) | [PDF](https://arxiv.org/pdf/2611.02797) | [官方代码](https://github.com/theseus-labs-rsi/SelfImprove-Bench) | [项目页](https://theseus-labs-rsi.github.io/SelfImprove-Bench)
  - **描述**：针对现有 RSI 评估缺乏可靠指标区分真实能力泛化与特定场景过拟合（scenario fitting）的问题，提出面向自我改进智能体的标准化评测框架 SelfImprove-Bench；围绕探索、规划与推理三大核心能力构建基于游戏的可控生成任务，并划分出 G0 至 G4 的泛化阶梯（generalization ladder），实验揭示了现有 RSI 方法在跨层级泛化表现上的显著不一致性。

- **RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents**
  - **作者**：Wanying Qu, Zhiyuan Fan, Jiyao Liu, Jiang Zhou, Jianghan Shen, Yanwei Fu, Dongrui Liu
  - **来源**：arXiv:2611.01736（v1，2026-11-01）
  - **链接**：[arXiv:2611.01736](https://arxiv.org/abs/2611.01736) | [PDF](https://arxiv.org/pdf/2611.01736)
  - **描述**：针对现有 RSI 方法常限制优化目标、可编辑组件或评估流程、从而难以跨代持续开放探索的问题，提出持久化环境 RSI-Env，由独立 Host Controller 管理服务、评估与版本，并在 Self 设定下由被接受的 model-harness 接管下一轮改进；在 Open-General、Capability-Directed 与 Benchmark-Guided 三种设定中，Open-General Self 将 GPQA Diamond 准确率从 65.2% 提升至 73.2%，并展示了跨系统更新的持续改进，同时也暴露了跨能力保持收益的困难。

- **VerifierBench: Benchmarking the Generation of Executable Verifiers for LLM Agents**
  - **作者**：Jianing Yin, Ziyi Chen, Hao Wang, Yiyou Sun, Zijian Jin, Dawn Song, Daoan Zhang
  - **来源**：arXiv:2610.28679（v2，2026-10-30）
  - **链接**：[arXiv:2610.28679](https://arxiv.org/abs/2610.28679) | [PDF](https://arxiv.org/pdf/2610.28679) | [项目页](https://verifierbench.github.io/)
  - **描述**：针对智能体自动生成可执行 verifier 缺乏系统化衡量标准的问题，提出涵盖工具调用、环境状态与代码验证的评测基准 VerifierBench 及包含 6 项审计检查的 V4V 过滤机制；测试 19 款模型发现其归一化平衡准确率处于 10.6 至 62.1 之间，且生成的验证器普遍呈现出“识别无效方案优于接纳有效解”的过度严苛倾向，常因错误的先验假设导致有效方案被全盘误拒。
