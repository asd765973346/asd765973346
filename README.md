# 粟泽力 / Zeli Su

## About

I'm a master's student in Electronic Information at Minzu University of China. My research focuses on **LLM post-training, agentic reinforcement learning, and recursive self-improvement (RSI)**. I work on training data for agents, supervised fine-tuning, and reinforcement learning.

My selected publications include six papers accepted at AAAI, ACL, and EMNLP. I lead the open-source projects Paper2Any and Open-NotebookLM. I'm interested in research internships in LLM post-training and agent learning.

我是中央民族大学电子信息专业硕士生，研究方向聚焦于**大模型后训练、Agentic RL 以及递归自我改进（RSI）**。具备 Agent 训练数据构建、SFT 及强化学习训练经验。

下列 6 篇代表作获 AAAI、ACL、EMNLP 录用，主导 Paper2Any、Open-NotebookLM 等开源项目。目前希望寻找大模型后训练与 Agent 训练方向的科研实习机会。

## Research Interests

- LLM post-training, supervised fine-tuning, and reinforcement learning with verifiable rewards
- Agent training data, tool use, and evaluation across command-line and graphical interfaces
- Recursive self-improvement and evaluation of agent-generated training environments
- Instruction following, semantic rewards, and low-resource language modeling

## Research Internships

- **Seed, ByteDance** · Algorithm Intern · Aug 2026 – Present\
  I help build and validate long-horizon agent tasks, evaluate the resulting data in reinforcement learning experiments, and design evaluations for agents that create their own training environments.

- **Ling Foundation Model Group, Ant Group** · Algorithm Intern · Oct 2025 – Aug 2026\
  I developed DistractionIF to study instruction following under distraction. I also selected key actions from verified financial task trajectories for supervised fine-tuning and studied how to reduce the cost of successful agent runs.

## Selected Publications

- **The Curse of Helpfulness: An Inverse-Scaling Trend in Robustness to Distractor Instructions via DistractionIF**\
  AAAI 2027, first author. A diagnostic benchmark and analysis of instruction-following robustness under distracting pseudo-instructions in reference text, with GRPO-based robustness recovery. [[arXiv]](https://arxiv.org/abs/2605.29491)

- **Source-Grounded Semantic Reinforcement Learning for Low-Resource Target-Language Generation**\
  EMNLP 2026 Main, first author. A source-grounded semantic RL framework for reference-free low-resource target-language generation. [[arXiv]](https://arxiv.org/abs/2605.29502)

- **Reinforcement Learning with Semantic Rewards Enables Low-Resource Language Expansion without Alignment Tax**\
  ACL 2026 Findings, first author. A GRPO-based semantic-reward post-training method for capability expansion while preserving general alignment. [[arXiv]](https://arxiv.org/abs/2605.14366)

- **Multilingual Encoder Knows more than You Realize: Shared Weights Pretraining for Extremely Low-Resource Languages**\
  ACL 2025 Main, first author. A shared-weight pretraining framework for adapting multilingual encoders to extremely low-resource generation tasks. [[arXiv]](https://arxiv.org/abs/2502.10852) [[Code/Model]](https://github.com/asd765973346/xlm-swcm)

- **CMHG: A Dataset and Benchmark for Headline Generation of Minority Languages in China**\
  EMNLP 2025 Main, co-first author (advisor first author). A dataset and benchmark for headline generation in Tibetan, Uyghur, and Mongolian. [[arXiv]](https://arxiv.org/abs/2509.09990) [[Dataset]](https://huggingface.co/datasets/KEVVVV/CMHG)

- **FTibSuite: A Comprehensive Resource Suite for Tibetan Vision-Language Modeling**\
  ACL 2026 Findings, co-first and corresponding author. A resource suite for Tibetan vision-language modeling, including data, benchmarks, and baseline models. [[arXiv]](https://arxiv.org/abs/2605.26601)

### Collaborative Work

- **SA-Bench: Evaluating Semantic Alignment in LLM-Based Paper Reproduction**\
  EMNLP 2026 Findings, third author. A benchmark for measuring semantic drift between research papers and agent-generated reproduction repositories. [[arXiv]](https://arxiv.org/abs/2608.24252) [[Code]](https://github.com/kernel-14/SA-Bench) [[Dataset]](https://huggingface.co/datasets/kernel-14/SemanticAlign-Bench)

- **ReproAgent: Contract-Guided Paper-to-Code Reproduction**\
  EMNLP 2026 Findings, fifth author. A contract-guided agent framework for preserving paper requirements through planning, code generation, validation, and repair. [[arXiv]](https://arxiv.org/abs/2608.24291) [[Code]](https://github.com/kernel-14/ReproAgent)

- **DataCross: A Unified Benchmark and Agent Framework for Cross-Modal Heterogeneous Data Analysis**\
  EMNLP 2026 Findings, fourth author. A benchmark and collaborative agent framework for insight-driven analysis across structured and visual data sources. [[arXiv]](https://arxiv.org/abs/2601.21403)

## Preprints and Ongoing Research

- **Evaluating Agent Capability Transfer from CLI to GUI on Professional Tasks**\
  Ongoing, first author. I compare how the same model handles professional tasks through a command line and a visual desktop, holding the task materials and grading criteria fixed.

- **SHRP: Specialized Head Routing and Pruning for Efficient Encoder Compression**\
  Preprint, first author. I study how routing and pruning attention heads and feed-forward layers affect encoder throughput and accuracy. [[arXiv]](https://arxiv.org/abs/2512.20635)

- **Base-model Agent-Potential Monitoring: Probing ReAct-like Interaction Ability in Pretrain and Midtrain Models**\
  Ongoing, first author. I use multi-turn tool-use tasks to distinguish action parsing errors, tool execution failures, and decision errors across model checkpoints.

## Open Source

- **Paper2Any**: An open-source system that turns papers, images, and text into editable research figures, technical route diagrams, and presentation materials. I contributed to DrawIO/PPT generation, PPTPolish, and knowledge-enhanced generation modules. [[GitHub]](https://github.com/OpenDCAI/Paper2Any) [![GitHub stars](https://img.shields.io/github/stars/OpenDCAI/Paper2Any?style=social)](https://github.com/OpenDCAI/Paper2Any)

- **Open-NotebookLM**: An open-source document-centered knowledge system supporting semantic retrieval, evidence-grounded QA, AI-assisted note generation, mind maps, slides, podcasts, quizzes, and deep research reports. I contributed to multi-source document ingestion and generation modules for slides, mind maps, DrawIO diagrams, podcasts, quizzes, and deep research reports. [[GitHub]](https://github.com/OpenDCAI/Open-NotebookLM) [![GitHub stars](https://img.shields.io/github/stars/OpenDCAI/Open-NotebookLM?style=social)](https://github.com/OpenDCAI/Open-NotebookLM)

## Contact

- GitHub: [@asd765973346](https://github.com/asd765973346)
- Email: rickamorty@muc.edu.cn
