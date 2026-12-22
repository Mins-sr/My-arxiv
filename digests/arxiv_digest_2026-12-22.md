# arXiv Daily Digest - 2026-12-22

Total papers: 350

---

## cs.AI

**50 papers**

### 1. Atlas: Persistent Spatial Memory for Map-Grounded World Generation

**Authors:** Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35528v1)

**Summary:** Recent developments in video world modeling allow for interactive exploration of generated environments. However, those models struggle to maintain a consistent memory of the world: when returning to a previously explored area, they generate a different world from the one observed before. Retrieving past frames only partially solves this issue as its cost grows with generation length rather than world size, and stored frames become stale as the world changes. We propose Atlas to learn an implici...

---

### 2. StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

**Authors:** Bin Xiao, Yuanhao Guo, Li Yuan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35527v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35527v1)

**Summary:** Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of d...

---

### 3. OmegaLoop: Towards Scalable Deep Looping in Language Models

**Authors:** Jingbo Zhou, Huan Ma, Xinjiang Lu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35519v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35519v1)

**Summary:** Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show that gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For looping to scale efficiently, each additional loop should reliably improve accurac...

---

### 4. LLM Agents Can Beat Commercial EDA Tool from Scratch

**Authors:** Ming Chen, Chengrui Gao, Rong-Xi Tan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35488v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35488v1)

**Summary:** In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms from scratch without existing EDA engines. To our knowledge, we are the first to show that the resulting tools can outperform both OpenROAD and a leading commercial flow. (1) Surpassing existing EDA tools. Guided solely...

---

### 5. $R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver

**Authors:** Shenxi Wu, Zihe Ji, Xuansheng Wu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35479v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35479v1)

**Summary:** The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We introduce $R^3$, a framework for recursive self-improvement (RSI) in which one model plays three nested roles -- it solves a task, improves the solver, and improves the improver. $R^3$ turns weight-space programming on itsel...

---

### 6. Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models

**Authors:** Roy Abel, Shimon Ullman

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35462v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35462v1)

**Summary:** When the answer may use only $T$ visual tokens, a label-free gradient on a finer view that the answer never sees places those tokens better than uniform resize and better than relative attention. The model answers from two images: a low-resolution view of the whole image ($T/2$ tokens) and one square crop ($T/2$). The 1024-token view used to build the map is discarded. Choice log-odds $|e \cdot \partial J/\partial e|$ and next-token entropy $\|\partial H/\partial e\|$ tie. On held-out V* ($n=95$...

---

### 7. Core Literacies in the AI Age: A Curriculum Framework for Ages 6-13

**Authors:** Jinsong Chen, Yifan Deng, Xingyu Chen

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35455v1)

**Summary:** A learning goal states what pupils should know and be able to do, on the assumption that the work is the pupil's own. Generative artificial intelligence (AI) weakens this assumption, because a summary, explanation, calculation, or draft can now be supplied for almost any school task. This article argues that a learning goal should therefore state the intellectual work that pupils must undertake themselves, the knowledge and evidence on which that work depends, and the support available to them. ...

---

### 8. Martel: A Persistent 3D World Generator

**Authors:**  Martel Team, Zixuan Huang, Shreya Sharma, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35454v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35454v1)

**Summary:** In 3D world generation, a conditioning image can be consistent with many possible 3D worlds. Generating a persistent world requires committing to just one of them, so that unseen views are correctly resolved. We introduce Martel, a generative model that turns a single image into an explicit, persistent 3D world. Starting from Atlas, an autoregressive diffusion model trained to generate posed images, we extend the same generative framework to directly model 3D geometry and appearance. A central c...

---

### 9. DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

**Authors:**  Sharpa,  :, Shuai Chen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35449v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35449v1)

**Summary:** Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical contro...

---

### 10. You Only Dream Once: Checking Where Imagination Errors Differ in World-Model Planning

**Authors:** Bo Yan, Qi Zhang, Ziwen Kan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35444v1)

**Summary:** Planning with a learned world model has become a common way for robots to act: the planner imagines the outcomes of many candidate plans and executes the one with the best imagined score, called the leader. However, imagination is imperfect, and near contact a small imagination error can make the leader fail when executed. A slower but more accurate checker, such as a simulator, a digital twin or a larger world model, can expose such failures, yet its cost allows only a few checks per decision. ...

---

### 11. Ordinal Axes in the Geometry of Ordered Categorical Knowledge in LLMs

**Authors:** Marco F. da Silva, Alberto Aleta, Yamir Moreno

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35440v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35440v1)

**Summary:** Nothing in the word viscount says that it outranks baron, yet language models answer most questions about such ordered categories correctly, even though their order is a convention that cannot be read off the words. Current accounts of concept geometry describe continuous, cyclic and unordered categorical concepts, but not how such orders are represented. We find that ordered categories are organised along an ordinal axis in the residual stream. The axis can be recovered from the activations of ...

---

### 12. Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable

**Authors:** Jerry Bao

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35423v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35423v1)

**Summary:** Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance guarantees are achieved by clairvoyant schedulers, which are schedulers that know the output lengths of requests ahead of time. However, even the Smallest Volume First (SVF) scheduling algorithm, a state-of-the-art clairvoyant scheduler, only guarantees that its latency is no more than approximatel...

---

### 13. SumReason: A Benchmark for Reasoning-Driven Query-Conditioned and Standard Video Summarization

**Authors:** Mario Barbara, Amir Mallak, Giries Abu Ayoub, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35415v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35415v1)

**Summary:** Video summarization benchmarks have largely evolved along two disconnected tracks: standard summarization datasets that assume a single notion of importance, and query/text-conditioned datasets whose queries often reduce to simple object or concept retrieval/matching. As a result, current benchmarks do not adequately test whether models can adapt summaries to user intent or perform the temporal, semantic, and knowledge-based reasoning required in realistic settings. We introduce SumReason, a uni...

---

### 14. BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout

**Authors:** Xintian Li, Zhishuai Zhang, Lu Jie

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35410v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35410v1)

**Summary:** Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effects. Existing benchmarks miss this gap: they lack open same-verifier human references and grade visible specs, area, or geometric heuristics rather than stress-induced circuit degradation. We introduce BeyondDRC, an open ...

---

### 15. Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks

**Authors:** Jingwu Tang, Xingzhi Guo, Chen Henry Wu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35406v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35406v1)

**Summary:** Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons ver...

---

### 16. AI readers of medical images share more misses with each other than with human readers

**Authors:** Soroosh Tayebi Arasteh, Sven Nebelung, Daniel Truhn

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35396v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35396v1)

**Summary:** Two clinicians can independently interpret the same medical image to reduce the risk of missing an abnormality. Screening trials now test artificial intelligence (AI) as one reader. Replacing both clinicians requires knowing whether two AI systems miss the same abnormalities. However, to our knowledge, no medical imaging study has compared shared misses between AI pairs and human-AI pairs. In this study, we used more than 280,000 images from 8 modalities and 34 datasets. We compared 45 AI reader...

---

### 17. Prompt, Guide, Verify: Preventing Security Defects Through Security-Aware Developer-AI Interaction

**Authors:** José Guedes, Filipe F. Correia, Pavlína Wurzel Gonçalves

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35367v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35367v1)

**Summary:** AI coding assistants have become ubiquitous in software development, yet concerns remain that they may compromise code security and developers' ability to assess it. We replicated and extended a previous experiment investigating the effect of AI assistance on code security. In our study, 53 participants completed five security-sensitive programming tasks under one of three conditions: no AI assistance, unrestricted AI-assisted coding, or security-aware AI-assisted coding, in which participants r...

---

### 18. How AI Can Be Used To Contribute To Poverty Alleviation Without Deepening Inequality

**Authors:** Angana Borah, Zara Burzo, Ron Eglash, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35349v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35349v1)

**Summary:** Poverty is consistently identified as one of the world's most pressing challenges. Although recent years have brought significant advances in AI with impact across many disciplines, we still have limited understanding of how AI can help address poverty and conversely, how it may amplify existing or create new inequalities. In this paper, we examine where AI may complement and contribute to addressing core barriers faced by individuals and communities living in poverty, including limited basic re...

---

### 19. Agentic AI in System Identification: An Extensive Benchmark Study

**Authors:** Matteo Rufolo, Dario Piga, Marco Forgione

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35346v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35346v1)

**Summary:** Agents based on large language models are increasingly used to automate scientific workflows, from literature review to experimentation and data analysis. In system identification, the recently developed Autonomous System Identification Agent (ASIA) has shown promise in automating the design and training of dynamical models. This paper assesses the versatility of ASIA across ten benchmark problems from the Nonlinear Benchmark repository using a fixed search protocol and computational budget. For...

---

### 20. ADP: Activation-Driven Neuron Pruning

**Authors:** Dario Lazzaro, Antonio Emanuele Cinà, Maura Pintor, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35343v1)

**Summary:** Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency. Among existing approaches, sparsity-based pruning shows promise for removing neurons that contribute minimally, but insufficient control can lead to significant performance degradation. To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns t...

---

### 21. From AI/machine learning to governed action: a datadriven microservice-based architecture for cognitive agentic digital twins

**Authors:** Eric Guiffo Kaigom

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35342v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35342v1)

**Summary:** Digital twins (DTs) are increasingly extended with Artificial Intelligence/Machine Learning (AI/ML). A core objective being pursued using these smart DTs is to enable prediction, adaptation, and decision making in societal, industrial, and environmental applications. However, intelligence is still commonly implemented as an added model function instead of an architectural property. As a consequence, the transition from smart capabilities, such as learning and reasoning, to governable action rema...

---

### 22. Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them

**Authors:** Nhan Pham, Harikrishna Sivvala, Manisha Verma, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35337v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35337v1)

**Summary:** Verifier-gated loops can repair errors or damage correct work in agentic workflows. We establish conditions under which locally non-harmful loops jointly preserve final accuracy relative to one-pass execution, under binary correctness and stated dependence assumptions. In chains with fixed conditional mechanisms and input-independent loop rates, isolated local non-harm checks suffice when downstream steps are at least as accurate on correct inputs as on wrong ones. For general directed acyclic g...

---

### 23. Language-Reasoning JEPA: A Latent World Model for Planning over Language

**Authors:** Filipe Laitenberger, Patrick Haller, Alan Akbik

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35332v1)

**Summary:** Language models solve reasoning problems by generating one step after another, each according to its likelihood, without an explicit prediction of what a step would lead to before it is taken. In visual planning, such predictions are provided by action-conditioned joint-embedding predictive architectures (JEPAs), which predict the latent representation of the state that follows an action, so that a planner can search for actions with an outcome close to the goal. We transfer this approach to lan...

---

### 24. When Does the Prediction Goal Change the Next Intervention?

**Authors:** Patrick Cooper, Alvaro Velasquez

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35324v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35324v1)

**Summary:** When does an experimenter need to clarify which outputs matter? For Gaussian responses on a known causal graph, we give a finite test for whether one intervention maximizes predictive information across a range of priorities and scales. A setting can win at both ends of a scale interval and lose in between. For one output, we prove a sharp bound on how often two settings can exchange rank. At equal priorities, our test confirmed stability on 52 of 64 simulated menus, compared with 33 for a simpl...

---

### 25. Fusion.BiTab: Scalable Integration of Bi-dimensional Tables

**Authors:** Gyanendra Shrestha, Sai Ganesh Akula, Todor Ivanov, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35320v1)

**Summary:** Data Fusion, a fundamental challenge in Data Management, aims to reconcile heterogeneous information representations across data sources to enable unified access to both schema-level and instance-level data. Traditional approaches are typically tailored to specific domains, supervised, and limited in scalability. In contrast, LLMs provide a domain-independent, unsupervised alternative, however, being much less accurate on complex (semi-)structured data compared to text. Here, we introduce Fusion...

---

### 26. Instance Reweighting for Adversarial Training Helps Only Against the Training Attack

**Authors:** Giovanni Scodeller, Dario Lazzaro, Emanuele Ledda, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35310v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35310v1)

**Summary:** Adversarial training is one of the most effective defenses against adversarial examples, but it is computationally expensive due to the repeated generation of adversarial samples. In practice, efficient yet suboptimal attacks (i.e., PGD) are used during training, motivating approaches that aim to improve AT without increasing its cost. Among these, instance reweighting has gained significant attention. Through a series of experiments across multiple architectures, datasets, and reweighting strat...

---

### 27. Classifying Dark Ships in Sentinel-1 Imagery: How Much Does the Image Add Beyond Length, and Does It Hold in New Waters?

**Authors:** Mousa Shaya

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35309v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35309v1)

**Summary:** Ships that switch off their AIS transponder ("dark" ships) can only be typed from the image. We ask how much a Sentinel-1 image adds to the one cue that can be measured from it with no AIS at all: ship length. We use 197,701 AIS-matched chips of 16,098 vessels from ten US regions in 2024-2025, plus 2,995 vessels in Danish waters, and test Cargo vs. Tanker. We split by vessel and hold out whole regions. Four results stand out. First, at 10 m pixel spacing most berthed ships cannot be found in the...

---

### 28. Do World Models Simulate Time Internally?

**Authors:** Mark Obozov

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35304v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35304v1)

**Summary:** A world model can predict the outcome of an entire plan in one call. Does it simulate the plan step by step? In transformers trained to predict the final orientation of a rotating object, we find evidence for temporal order but can rule out a simple form of simulation. If each layer passed on just the orientation at a particular step, two routes through that orientation at that step would be interchangeable. We test this by copying the activation at that layer from one run into another. Early la...

---

### 29. CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks

**Authors:** Quinn Burke, Antonio Mejia, Ang Chen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35297v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35297v1)

**Summary:** AI agents excel at programming tasks, but whether they can perform DevOps engineering, a coding-adjacent task, remains unclear. We present CloudOpsBench, a benchmark of 45 cloud operations tasks ranging from decommissioning projects, securing access, migrating services, configuring resources and monitoring, to repairing failures. Each attempt runs against a high-fidelity AWS emulator and is programmatically graded on the final state of the environment, action safety, and cost. Our findings show ...

---

### 30. Many Model Thinkers: Evaluating LLM Decision-Making using Multiple Points of View

**Authors:** Alexander Kvalvaag, Viacheslav Nikolaichuk, Petra Galuščáková

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35294v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35294v1)

**Summary:** Complex decision-making requires weighing trade-offs from multiple perspectives. While recent Large Language Models (LLMs) have shown impressive reasoning capabilities, it remains unclear whether they can apply structured cognitive frameworks - Mental Models~(MMs) - to guide their decisions, and whether combining multiple MMs improves their outputs. We construct a novel dataset of 40 decision-making scenarios and evaluate ten LLMs with zero, one, or two MMs supplied in the prompt. Crucially, in ...

---

### 31. Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration

**Authors:** Jing Liu, Toshiaki Koike-Akino, Ye Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35284v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35284v1)

**Summary:** Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported. In our run, AMP with generated fixed skills turned the tabletop 21$^\circ$ of the required 90$^\circ$, and AMP with adap...

---

### 32. LoopSync: Kinematics-Aligned Retrieval and Zero-Leakage KV Attention for Persistent Video World Models

**Authors:** Shengxi Zhang, Yanpeng Hu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35269v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35269v1)

**Summary:** Interactive video world models generate long 3D scenes chunk by chunk from camera or keyboard inputs. However, when the camera turns away and returns, frozen models often forget the scene or snap abruptly between incompatible views. Frame-level diagnosis traces this failure to two coupled causes. Across 5B-14B models, symmetric return turns overshoot by 1.39x to 4.9x, while stale recent keys and high-frequency temporal phase decay crowd out older frames inside attention. Existing pose-indexed me...

---

### 33. Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity

**Authors:** Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35267v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35267v1)

**Summary:** One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary none of these factors. Their evaluation either scores correctness with the conventional route open or closes it without comparing against an unconstrained counterpart, and we find it is unstable: swapping incidental numb...

---

### 34. Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering

**Authors:** Yuxin Zi, Ashraf Abdul-Muumin, Kaushik Roy

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35256v1)

**Summary:** Simulation question answering (QA) tests how accurately a method predicts future states, object interactions, and counterfactual outcomes. Specialized tools compute exact target dynamics. Yet allowing a QA-agent to pick tools after seeing the question rewards task-specific matching rather than genuine understanding of the environment. We test world-model understanding through anticipatory, budget-constrained tool acquisition. The agent must select up to $K$ tools from the catalog using only the ...

---

### 35. From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering

**Authors:** Ashraf Abdul-Muumin, Yuxin Zi, Kaushik Roy

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35255v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35255v1)

**Summary:** Simulation question answering (QA) tests which properties of a simulated outcome an agent can predict from partial observations. Which computations should an agent prepare if it can acquire only a few tools before it sees the question? We study question imagination to anticipate demand for tools and tool imagination to extend what the agent can compute. The agent links each proposed tool to an imagined question, implements it as a program, and tests its predictions. Across 990 questions in four ...

---

### 36. EVERA: Data-Free Self-Evolution of Unified Multimodal Models through Verifiable Experience

**Authors:** Junming Liu, Wentao Wang, Tianyi Tan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35248v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35248v1)

**Summary:** Unified multimodal models can learn from tasks, images, and solutions they generate themselves. Many self-evolution methods select these examples using uncertainty or response agreement. A central question is whether training on the selected examples improves performance on independent problems. We introduce EVERA, a data-free self-evolution framework driven by externally verified experience. Starting from a single frozen backbone, EVERA coordinates four roles across three adapters -- a Proposer...

---

### 37. NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation

**Authors:** Yonghao Wang, Zebang Zhou, Yutao Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35246v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35246v1)

**Summary:** Large language models (LLMs) have demonstrated considerable potential in automating complex engineering tasks through natural language interaction and tool-assisted reasoning. However, applying LLM-based agents to electronic design automation (EDA) remains challenging due to the structural complexity of gate-level netlists, the need for precise circuit manipulation, and the dependencies among multi-step instructions. In this work, we present a tool-augmented LLM agent for netlist question answer...

---

### 38. Keep Moving, Robot

**Authors:** Shihua Zhang, Zhenxiong Tan, Shizun Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35234v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35234v1)

**Summary:** Vision-language models (VLMs) have emerged as native robot-use agents (RUAs). Given camera views, robot states, and a language instruction, an RUA can directly generate one end-effector (EEF) command per inference. In a typical synchronous loop, the robot observes the effect of each motion and waits for the VLM to decode the next command, disrupting motion continuity. Even if the VLM responds instantly, conventional controllers may still require the robot to stop at intermediate targets, comprom...

---

### 39. Monitoring Reward Hacking in Preference Training and Coding RL

**Authors:** Eric Ye, Tom Yan, Yining Zhao, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35224v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35224v1)

**Summary:** We study whether language-model monitors can distinguish policies trained with misaligned rewards from controls in two settings. In preference training, we reward longer answers, positive sentiment, or agreement with incorrect user corrections. A generic judge often flags both bonus-trained and base-model responses, and larger batches and emitted reasoning yield inconsistent gains. Base-model references help rank the length- and sentiment-trained policies, and behavior-specific rubrics reach 90%...

---

### 40. Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym

**Authors:** Jhih-ci Chao, Win Moe, Aung San Khaing

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35219v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35219v1)

**Summary:** Do the SQL checks in EnterpriseOps-Gym capture what enterprise users ask agents to do, and how do errors in those checks affect reported scores? We investigate all 649 public tasks through mechanical screening, human execution and review of recorded traces. We find contradictory assertions, checks that accept duplicate records and expected values that the available tools cannot produce. For each of 475 retained tasks, a worker reached a passing state on the unmodified task. Each worker could ins...

---

### 41. Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming

**Authors:** Tuğçe Nur Pekçetin, Michael F. Xu, Bilge Mutlu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35217v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35217v1)

**Summary:** Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop r...

---

### 42. BullsEye: Webcam Eye-Tracking in the Browser with a Hybrid Geometric-Neural Design

**Authors:** Maxime Rivest, Christopher Potts, Moritz Sudhof

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35215v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35215v1)

**Summary:** Webcam-based eye-trackers are widely used across diverse scientific and industrial contexts, and recent approaches (WebEyeTrack, SaccadeJS) perform accurate gaze estimation while running entirely in the browser. In this paper, we establish a new state of the art for lightweight in-browser eye-tracking with BullsEye, a compact, easy-to-use tool that supports privacy-preserving federated learning. BullsEye uses a hybrid geometric-neural design: explicit 3D geometry components estimate head pose fr...

---

### 43. Utilizing Explainable AI Concepts for Audio Emotion detection

**Authors:** Eran Kaufman, Leead Gotlieb, Riva Shalom

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35203v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35203v1)

**Summary:** This paper proposes a novel approach of concept-based explainability for auditory artificial intelligence systems.Unlike conventional methods, our approach provides human-interpretable explanations by identifying explicit voice attributes that are both intuitive prosodic cues and also visually apparent in spectrograms. We demonstrate that our approach achieves definitive results. This interpretable framework offers actionable insights into model-latent decision making processes and can be extend...

---

### 44. Engineering Public Health Data Readiness for AI-Enabled Decisions: A Mission-Driven, Decision-Specific and Equity-Aware Framework

**Authors:** Nikolay Lipskiy, Stephen V. Flowerday, Dmitrii Kharchevnikov

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35192v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35192v1)

**Summary:** Background: Responsible AI adoption and growing expectations for AI democratization underscore the need for equity-aware implementation in public health. Data that appear adequate in aggregate can be insufficient for particular public health decisions and affected populations. Existing dataset-quality, organizational-readiness, and AI-governance assessments do not necessarily establish decision-specific sufficiency. Methods: We introduce Public Health Digital Mission Engineering (PH-DME), a ten-...

---

### 45. Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding

**Authors:** John T. Halloran

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35187v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35187v1)

**Summary:** Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand. For such models, reasoning often significantly improves accuracy, yet may cost thousands of additional generated tokens per query. Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by directly editing their weights, without any training. However, whether WSP may transfer ...

---

### 46. SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing

**Authors:** Zhixin Cai, Zhangchi Feng, Yangyifei Luo, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35160v1)

**Summary:** In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extensive research on AI-generated text detection, existing evaluations offer limited insight into how different writing practices and subsequent revisions affect detectability. To address this gap, we introduce SciDet-Bench, a benchmark in which eight genera...

---

### 47. A Compound Framework Combining Rule-Based Scoring, Machine Learning, and Large Language Models for Privilege Document Detection in E-Discovery

**Authors:** Qiang Mao, Yuxing Sun, Charles Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35158v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35158v1)

**Summary:** Privilege review is one of the most costly and risk-sensitive stages of e-discovery. Traditional approaches, including keyword screening, supervised machine learning (ML), and large language model (LLM) classification, each face limitations in accuracy, explainability, or scalability. This paper presents and evaluates an integrated, multi-stage privilege review framework that combines signature and entity detection, hierarchical term-based bucketing, rule-based scoring with explicit privilege-br...

---

### 48. The Winner's Curse in Recursive Self-Improvement

**Authors:** Erfan Darzi, Buse Demir

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35155v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35155v1)

**Summary:** Self-improving code agents choose among $K$ edits evaluated on $m$ tasks. Using the largest observed gain as evidence for an edit can overstate its value. Double-Checked Acceptance selects a winner on each half of a validation batch and evaluates it on the other half. For a fixed candidate pool and fresh i.i.d. tasks, the average score is unbiased for the average true gain of the two winners before acceptance. Its mean-squared error (MSE) around that target cannot exceed single-split MSE around ...

---

### 49. What Matters When Distilling a Chest X-Ray Foundation Model into an Efficient Student? A Controlled Study under Teacher-Familiar and Teacher-Unseen Cohorts

**Authors:** Muhammad Awais Tariq, Tehseen Zia, Iqrar Abbas

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35144v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35144v1)

**Summary:** Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to efficient chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear. We conduct a controlled empirical study of RAD-DINO ViT-B/14 distillation on CheXpert-small across six evaluation panels: unseen VinDr-CXR and teacher-familiar NIH, MIMIC-CXR (validation, manual, automatic), and BRAX. Under matched foundations and 6-epoch budgets, we compare clean distill...

---

### 50. When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics

**Authors:** Zeno Geradts

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35142v1)

**Summary:** Autonomous multi-agent systems built on large language models delegate tasks, spawn subordinate agents, exchange intermediate claims and propagate compromised states. After an incident, the surviving records may be incomplete, mutually dependent, false, or cryptographically intact without preserving the causal origin of the event. We ask a question that precedes any attribution algorithm: when can the surviving evidence distinguish competing causal histories, and how should a forensic scientist ...

---

## cs.CL

**50 papers**

### 1. StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

**Authors:** Bin Xiao, Yuanhao Guo, Li Yuan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35527v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35527v1)

**Summary:** Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of d...

---

### 2. Signals and Limits of Black-Box Text Watermark Detection

**Authors:** Haonan Huang

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35509v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35509v1)

**Summary:** Providers of large language models increasingly use text watermarks to help verify the origin of generated content. Access to detectors for proprietary models remains limited, so independent auditors need reliable tests based on model responses alone. One established black-box test, SRI, asks a model to choose a fruit in sentences such as "I ate 1111 ___." A watermark that biases the next token using recent context can make the same digits favor the same fruit across verbs. SRI measures this agr...

---

### 3. Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs

**Authors:** Yanru Jiang, Jay Patel

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35473v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35473v1)

**Summary:** Large language model (LLM) agents are increasingly used to simulate social interactions. However, their behavior may reflect social priors (i.e., biases) associated with assigned roles rather than solely the incentives specified by a simulation. We study this phenomenon in multi-agent negotiation by manipulating role framing while holding the underlying game structure and incentives fixed. In particular, models with stronger reasoning capabilities alter their interactive strategies in response t...

---

### 4. The Law in Force, Not Yet Online: A Staged Evaluation of German Legislative Consolidation

**Authors:** Max Prior, Felix Fricke, Niklas Wais, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35459v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35459v1)

**Summary:** Legal analysis requires the statute text in force on the relevant date. In Germany, amendment laws specify changes, while Laws on the Internet (LotI) publishes consolidated texts that may update late. We link 1,862 amendment units from 130 Federal Law Gazette (German: Bundesgesetzblatt) documents to changes across 149 dated LotI snapshot pairs of four statutes (June 2019 to July 2025). Among 1,776 units effective on or after publication, LotI still showed old text after the effective date for at...

---

### 5. Intellect-4

**Authors:**  Prime Intellect Team, Konstantin Ntounas, Mika Senghaas, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35428v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35428v1)

**Summary:** How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200 GPUs), and evaluation. We open-source the model weights on Hugging Face alongside ...

---

### 6. RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling

**Authors:** Callin M. Switzer, Juan Pablo De la Cruz Weinstein

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35420v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35420v1)

**Summary:** An LLM-wiki is a set of cross-referenced topic pages an LLM agent compiles from documents. We tested whether retrieving from an LLM-wiki improves answer quality and lowers query cost. We measured answer quality as claim recall, the fraction of reference facts present in an answer. We attributed each missing fact to its first failing stage among sources, compilation, retrieval, and answer generation. We built wikis from 150 to 600 EnterpriseRAG-Bench documents with Claude Sonnet 4.6 and Qwen3-32B...

---

### 7. Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks

**Authors:** Jingwu Tang, Xingzhi Guo, Chen Henry Wu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35406v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35406v1)

**Summary:** Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons ver...

---

### 8. SightFirst: When Reasoning Amplifies Visual Sycophancy

**Authors:** Zuowei Zhang, Siyuan Li, Xiaotian Li, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35340v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35340v1)

**Summary:** More reasoning can coincide with higher observed neutral agreement yet leave a vision-language model easier to sway. We study this tension on portraits and other photographs by telling models that peers prefer the image they initially ranked lower. Holding Doubao's weights and prompt templates fixed, we vary only its reasoning effort, always placing the social target opposite the neutral choice. On AVA, raising effort from minimal to medium lifts neutral agreement numerically from 71.7% to 83.3%...

---

### 9. Meaning Changes: Creating French Corpora of Discourse Connectives and Relations across Genres

**Authors:** Fatou Sow, Yannick Toussaint, Mathieu Constant

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35336v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35336v1)

**Summary:** Discourse connectives indicate relations between units but their interpretation can vary across contexts and genres. Existing discourse annotated resources are predominantly based on written and journalistic data, limiting the study of connective meaning in other types of discourse. We introduce two French corpora annotated with discourse connectives and their relations: one based on newspaper articles from Le Monde and Le Monde Diplomatique, and one based on online discussions from Wikiconflit ...

---

### 10. Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task

**Authors:** Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35319v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35319v1)

**Summary:** Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin track...

---

### 11. SPAR: Selective and Proactive RAG for Low-Latency Streaming SpeechLLMs

**Authors:** Mahmoud Al Ismail, Yangyang R. Xia

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35317v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35317v1)

**Summary:** Retrieval-augmented generation (RAG) extends the factual reach of speech language models (SpeechLLMs). Recent speech RAG systems search while the user is speaking but always wait for the result, adding latency even when the model could answer correctly from parametric knowledge. We propose SPAR, a framework that fine-tunes a streaming SpeechLLM for selective and proactive RAG. While the user is speaking, the model initiates retrieval as soon as the partial question is specific enough (proactive)...

---

### 12. TOFU: Tokens or Fragments of UTF-8? Inspecting Tokenizer Vocabularies at the Byte Level

**Authors:** Junhong Liang, Ethan Pan, Yizhan Huang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35311v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35311v1)

**Summary:** Byte-level tokenizers can encode any string, but they store only some characters as whole tokens and spell the rest with fragments of their UTF-8 bytes. Which characters are stored whole is a property of the vocabulary that existing tools, built around segmenting a given text, do not show. We present TOFU, an open-source browser tool that lays out each Unicode block by its UTF-8 byte structure and shows, for every character, whether a tokenizer stores it whole and, if not, how it is split. Apply...

---

### 13. Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity

**Authors:** Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35267v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35267v1)

**Summary:** One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary none of these factors. Their evaluation either scores correctness with the conventional route open or closes it without comparing against an unconstrained counterpart, and we find it is unstable: swapping incidental numb...

---

### 14. "Should I Follow My Heart or Focus on My Career?": Identity Disclosure Shapes Sycophancy in LLM Personal Advice

**Authors:** Vera Neplenbroek, Arianna Muti, Arianna Bisazza, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35209v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35209v1)

**Summary:** LLMs increasingly offer personal advice, yet they tend to excessively favor the user's perspective. Prior work has provided early evidence that demographic and personality information about the advice seeker is linked to differences in such sycophantic behavior, but it remains unclear how other aspects of a person's multifaceted identity such as their self-conceptions or their life experiences, naturally disclosed through conversation, shape sycophancy. To address this gap, we investigate how id...

---

### 15. When Accuracy Misleads: Distribution Sensitivity and Metric Reliability in Training-Free Fact Verification

**Authors:** Van-Truong Le, Huy Tien Nguyen, Tung Le

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35199v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35199v1)

**Summary:** Training-free fact verification with frozen large language models (LLMs) is commonly evaluated using aggregate classification accuracy. However, class imbalance can reward prediction-prior shifts toward majority classes rather than genuine multi-class discrimination. We conduct an evaluation-robustness audit on AVeriTeC using paired claim-level predictions from seven prompting configurations and five-seed replications for selected configurations. Our analyses include class-balanced subsampling, ...

---

### 16. SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing

**Authors:** Zhixin Cai, Zhangchi Feng, Yangyifei Luo, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35160v1)

**Summary:** In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extensive research on AI-generated text detection, existing evaluations offer limited insight into how different writing practices and subsequent revisions affect detectability. To address this gap, we introduce SciDet-Bench, a benchmark in which eight genera...

---

### 17. Contrastive Self-Distillation from User Feedback

**Authors:** Changyue Wang, Qingyao Ai, Mo Yu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35151v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35151v1)

**Summary:** Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model re-scores the preceding response, and the resulting token-level score change is dist...

---

### 18. Hydra: Scaling Multi-Agent Reinforcement Learning for Research

**Authors:** Arnav Gudibande, Maksim Gaiduk, Jiayu Tang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35149v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35149v1)

**Summary:** Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, H...

---

### 19. Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers

**Authors:** Henry R. Ehrenberg, Vincent Sunn Chen, Austin W. Hanjie, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35119v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35119v1)

**Summary:** Coding agents are expected to perform like senior engineers: they are tasked with building features from underspecified requirements, investigating and fixing bugs from user-reported symptoms, and writing high-quality code that meets broader codebase standards. However, popular benchmarks evaluate agents like "junior" software engineers, with highly specified instructions and a focus on behavioral correctness alone. This gap is a consequence of standard grading approaches: pre-written verifiers ...

---

### 20. Post-Training Loops Work in Hybrid LLMs

**Authors:** Binghui Xie, Yangkai Wei, Peiran Dong, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35102v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35102v1)

**Summary:** Looped Transformers spend more compute per token by reusing layers. Can a pretrained model learn to reason better by running its middle layers twice? We show that post- training alone is enough on 9B and 27B hybrid models. We train the shared middle layers, freeze the surrounding layers, and use a small gate to control what the first pass sends to the second. On math and science problems where both runs use exactly 1,024 thinking tokens, looping beats matched single-pass models by 4.8 percentage...

---

### 21. PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents

**Authors:** Enbo Wang, Xinpeng Liu, Bing Xu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35059v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35059v1)

**Summary:** Reasoning models can spend very different numbers of tokens planning tool calls on the same tasks. A stopping rule that saves tokens on a model prone to overthinking may interrupt useful reasoning on a more concise model. We introduce PAP-ACE (Periodic Action Probing with Agreement and Cross-Entropy), a training-free rule that probes the complete next action at regular token intervals within each round. When consecutive proposals agree, PAP-ACE uses mean token-level cross-entropy to assess the m...

---

### 22. Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution

**Authors:** Yixuan Tang, Yi Yang

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34997v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34997v1)

**Summary:** Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to form the answer passes through the output-value (OV) circuit. In this work, we propo...

---

### 23. Same Cap, Twice the Tokens: When Published Tables Can and Cannot Certify Cost-Matched Rankings

**Authors:** Chongyi Wang, Jiarui Zhu, Jianing Liang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34992v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34992v1)

**Summary:** One leaderboard row can crown a winner and prove it loses at equal mean token cost. On held-out math problems, a forced-answering Qwen3.5-4B checkpoint beats its loss-masked counterpart by 8 points at 32K using over twice as many tokens. At equal cost, even its best question-independent cap mixture loses by 26 points. Early finishes leave tokens unused, so reported mean lengths bound accuracy at unreported caps. One row certifies this reversal and two certify the GPT-OSS-20B High-Low reversal. U...

---

### 24. Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark?

**Authors:** Deepesh Sonar

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34986v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34986v1)

**Summary:** The same conversational memory, unchanged, wins on one benchmark and loses on another. With a 2,000-token memory, plain vector search with dates is 11.1 points ahead of ICE, a memory we built, on LongMemEval, and ICE is 17.4 points ahead on six people's real chat histories; counting only the evidence each memory puts in the prompt, with no answering model and no judge, the sign flips the same way. We ask what makes a memory system win, its architecture or the benchmark, by taking one memory apar...

---

### 25. Can We Trust LLMs for Typological Annotation? A Feature-Level Trust Analysis across Grambank and WALS

**Authors:** Stergios Chatzikyriakidis, Socrates Vakirtzian

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34970v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34970v1)

**Summary:** Quantitative typology relies on reference databases such as WALS and Grambank, yet the data are far from complete and large parts of both resources remain uncoded. LLMs are an obvious candidate for filling parts of these gaps. In this paper, we test the ability of LLMs for typological annotation by testing ten LLMs on Grambank (75 languages) and WALS (39 and 998 languages), both without context and, where treebanks exist, with evidence retrieved from treebanks and descriptive grammars. Each feat...

---

### 26. ImmunoGraphBench: A Large-Scale Context Graph Benchmark for Biomedical Graph Reasoning

**Authors:** Xiaohe Wang, Binli Luo, Yunqian Zou, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34946v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34946v1)

**Summary:** Biomedical knowledge is recorded as conditional claims: a relation between two entities is observed under particular conditions, supported by specific evidence, and associated with particular measurements. A graph interface that exposes only context-free triples can make distinct candidate hypotheses observationally equivalent: they satisfy the same topology, while the observation that distinguishes them is absent. This is an identifiability problem at the reasoning interface, not merely a reduc...

---

### 27. HALBench: Evaluating Agents on a French Live Scholarly API

**Authors:** Estelle Zheng, Sébastien Warichet, Emmanuel Helbert, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34938v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34938v1)

**Summary:** Questions about research papers, such as how many conference papers a laboratory published in a period, need complete paper lists and exact numbers rather than a few relevant examples. We introduce HALBench, a benchmark of 263 French questions that agents answer by querying the live public API of HAL, France's national open archive. The questions ask for paper lists, count comparisons, and ratios; nine have no matching papers. For each question, a reference program queries HAL to collect the exp...

---

### 28. Form, Definitions, Structure: What an Ontology Adds for Small Language Models on Manufacturing Logs

**Authors:** Martino M. L. Pulici, Diego Rincon-Yanez, Wilma J. Schmidt, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34915v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34915v1)

**Summary:** Open small language models can turn shop-floor text into a knowledge graph inside the plant, usually grounded by the domain's ontology in their prompt; how much the ontology itself adds, beyond the names of its terms, is rarely isolated. We measure it on the CiP-DMD production logs, where five open models of at most 10B parameters map each entry to its actions and components; each model, prompted in three styles, receives the ontology's names or the full ontology and is scored on real rows, on p...

---

### 29. BalPRM: Balanced Multi-Domain Adaptation of Process Reward Models

**Authors:** Eunkyeong Lee, Mihyeon Kim, Ji-Eun Han, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34913v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34913v1)

**Summary:** A mathematical process reward model (PRM) can rank a correct line of code above a faulty alternative yet struggle to locate the first error in a program. How does adaptation change these abilities when mathematical supervision far outweighs data from new domains? We study tool-assisted scientific reasoning and line-level code verification. On Llama, full fine-tuning with a new classifier improves science verification but weakens mathematical step discrimination and code ranking. BalPRM retains t...

---

### 30. NullSlot: Open-World Modular LLMs with Hot-Swappable Parametric Extensions

**Authors:** Erenkai Zhu, Yang Li, Xiaoxing Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34879v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34879v1)

**Summary:** Deployed LLMs must serve evolving skills and policies that can be addressed, replaced, and removed independently without harming base behavior. Prepending retrieved manuals inflates prompts and latency. Fine-tuning or merging harms base tasks and needs retraining to remove skills, while existing routers either need retraining on edits or struggle to revert to the base model on unrelated or removed queries cheaply. Doing this without external retrievers or retraining requires keeping the layers t...

---

### 31. Assessing the Representation of Suicidal Ideation in Social Media Datasets Relative to Suicide Notes

**Authors:** Merve Kavut, Amina Dzafic, Ulya Bayram

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34868v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34868v1)

**Summary:** Clinical records are inaccessible due to legal restrictions, and genuine suicide notes are scarce, limiting the availability of verified suicidal expression data. Consequently, most Natural Language Processing (NLP) studies rely on widely accessible social media datasets containing expert annotations or heuristic labels. However, it remains unclear how expressions of suicidal ideation in these datasets relate to the ideation in genuine suicide notes. In this study, we address this gap by compari...

---

### 32. Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs

**Authors:** Shuai Wang, Shitong Shao, Qi Xuan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34850v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34850v1)

**Summary:** Vision-language models (VLMs) have achieved remarkable progress. However, processing high-resolution images and long videos generates a massive number of vision tokens, creating a severe inference bottleneck due to the quadratic complexity of attention mechanisms. Previous efforts to mitigate this issue have primarily focused on accelerating the prefill stage by reducing the number of vision tokens, often yielding limited practical speedups while neglecting the increasingly time-consuming decodi...

---

### 33. Confirming a Known Fact Can Cost Language Models Correct Answers Elsewhere

**Authors:** Bintao Liu, Liyan Xu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34841v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34841v1)

**Summary:** When a language model has one query to spend across four two-step questions, it often asks to confirm what it already knows. We gave Gemma, Qwen and GLM 32 items each, scoring all four answers after every possible single-fact reply and with no reply. When the reply confirmed a known first fact and the prompt supplied the second, Gemma and Qwen always answered the corresponding question correctly. Yet they averaged 0.281 and 0.234 fewer correct answers per item than with no reply. In a controlled...

---

### 34. Whose Gain Is It? Separating Protocol from Method in Video Temporal Grounding

**Authors:** Zijie Jin, Shuai Zhao, Haoran Tao, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34834v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34834v1)

**Summary:** Post-training methods for video LLMs are judged by their gain over a base model, and careful comparisons run both models under one evaluation protocol. In video temporal grounding (VTG), a shared protocol can still mislead. Across eleven released checkpoints, moving both models from the method's protocol to a common one changes the gain by more than ten R@0.5 points for seven. Controlled experiments separate two causes. Implementation errors in widely used libraries corrupt the time a model assi...

---

### 35. When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation

**Authors:** Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34833v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34833v1)

**Summary:** Retrieval-Augmented Generation (RAG) grounds Large Language Models in external documents, and RAG evaluation accordingly asks whether models reproduce retrieved information faithfully. We ask a different question: whether they should. When retrieved sources are biased, pseudoscientific, or misleading, a faithful answer can turn unreliable content into the model's own conclusion. We call this failure retrieval-induced epistemic drift: a shift of the model's final factual stance toward unsupported...

---

### 36. Homogenization Without Repetition in Verifiable LLM Post-Training

**Authors:** Ziyue Kang, Nan Nan, Tianle Song, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34832v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34832v1)

**Summary:** Homogenization and knowledge collapse persist in large language models even when answers are valid and distinct. A model can write seven different valid melodies yet skip low notes human tunes repeat, or pass Python tests with one dynamic-programming template, missing variants and closed forms. Binary verifiable rewards lock this in by scoring passes alike, leaving zero contrast when all pass. Even adding a Kullback-Leibler (KL) penalty to binary training yields mostly surface diversity, lifting...

---

### 37. ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education

**Authors:** Hyojun Ahn, Emily Jimin Roh, Hyowoon Seo, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34804v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34804v1)

**Summary:** Operators of agentic retrieval-augmented generation (RAG) tutors need to set an average serving-cost target per query, yet reinforcement-learning controllers for agentic RAG take no such target. We introduce ORACLE (Offline RL for Agentic RAG with Cost-aware Lyapunov control in Education), which updates a Lagrangian cost weight from overrun across queries at deployment through a Lyapunov queue. Trained offline with implicit Q-learning on a classroom tutor's logs from roughly 1,500 undergraduates...

---

### 38. Conditional Gains from Large Language Model Responses in Estimating Depressive Symptoms among Older Adults

**Authors:** Namwoo Kim, Yoonjin Yoon

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34799v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34799v1)

**Summary:** As populations age, understanding how depressive symptoms vary across demographic subgroups is increasingly important for public health planning, yet collecting sufficient survey data remains costly and time-consuming. We examined whether and under what conditions large language model (LLM)-generated responses are useful as predictors in survey-based estimation. Using a large health survey of older adults in Korea, we generated PHQ-9 responses from individual demographic and health profiles and ...

---

### 39. SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization

**Authors:** Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34791v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34791v1)

**Summary:** Universal Information Extraction (UIE) systems translate free text into structured knowledge automatically given a set of target information types to look for. They are an important foundational technology for the construction of knowledge bases and are increasingly relevant to agentic AI to extract key facts from long contexts. Developing UIE systems is training-intensive; generative models learn from large UIE datasets to increase the range of information types they can accurately recognise. H...

---

### 40. Learning Distance for Short and Long Contexts: Shared Token Coordinates and Query-Key Caps

**Authors:** Haokun Zhou

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34777v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34777v1)

**Summary:** Token offsets assign the same length to a keyword and a fragment of an identifier. Should they contribute equally to the distance between a query and a key? We introduce two positional encodings. Distance learns a positive width for each token, accumulates these widths into ordered coordinates shared across layers, and bounds the penalty for separation. Distance-QK lets the query and key jointly adjust this bound. We compare positional rules in hybrid decoders trained on Python or English and in...

---

### 41. Temporal Wave Intelligence: Damped Complex Resonators and Phase-Coherent Attention for Language Models Without Positional Embeddings

**Authors:** Dejan Dodić, Srđan Jovković, Dejan Blagojević

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34766v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34766v1)

**Summary:** Positional encodings of Transformers either fail beyond the training length or impose one fixed distance penalty on every input. We introduce Temporal Wave Intelligence (TWI), a decoder without positional embeddings. Each block feeds the sequence through damped complex resonators with token-dependent memory and then through an attention layer whose queries and keys are built from the amplitude and phase of the resonator state. A distance penalty with an input-dependent horizon folds exactly into...

---

### 42. Continual Learning from a Year of News: How Data Exposure Shapes Fact Acquisition and Forgetting in LLMs

**Authors:** Hippolyte Pilchen, Franck Signe Talla, Romain Fabre, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34737v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34737v1)

**Summary:** While continual pre-training (CPT) is a cost-effective alternative to retraining large language models, how models acquire and retain factual knowledge from naturally occurring data remains poorly understood. We introduce a realistic testbed that sequentially trains models on unseen 2025 Common Crawl News data and evaluates them on 206k generated questions. Our analysis shows that fact acquisition depends mainly on how often a fact is stated and on the diversity of the documents stating it. Freq...

---

### 43. Guideline Induction from Disagreement for Hate Speech Classification

**Authors:** Paloma Piot, Eliseo Bao, Javier Parapar

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34692v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34692v1)

**Summary:** Large language models (LLMs) can classify hate speech when prompted with a general definition. However, such definitions provide limited guidance for borderline posts on which annotators may disagree. To address this, we propose guideline induction, a method that derives example-grounded classification criteria from annotated posts and uses them in the prompts of LLM classifiers for hate speech classification. We investigate (a) how the choice of induction posts (disagreement, unanimous, or rand...

---

### 44. Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents

**Authors:** Mohit Joshi, Soumyadeep Nag, Vasu Sharma, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34680v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34680v1)

**Summary:** Concept models first write a compact latent that fixes what an answer will say, then decode it into text. They are judged by that text, which hides whether a failure lies in the latent or in the generator that predicts it. We measure the two apart. Decoding the encoded reference answer, we ask how many entropy-coded bits a latent needs to reach a given task score, and whether changing one symbol changes only the text it describes. We also propose Discrete Step Codes (DiSC): one discrete gist cod...

---

### 45. SAGE: A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Education

**Authors:** Kwan Hui Lim, Jing Ren, Yimiao Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34661v1)

**Summary:** We present SAGE (Scaffolded, Audited, Guided Education), a deployable guardrailed LLM tutoring system for adult learners. Left unrestricted, chat assistants often hand over the answer, which can improve in-the-moment performance but may erode the self-regulation that supports durable learning. SAGE wraps a commercial LLM in interface-level guardrails that require learners to engage before the model answers: a lightweight intent classifier routes each turn to one of three self-regulated-learning ...

---

### 46. Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization

**Authors:** Peisong Wang, Aochuan Chen, Fangwen Mu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34655v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34655v1)

**Summary:** Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering. Existing coding benchmarks primarily focus on short-program synthesis or repository repair, leaving open how faithfully agents implement interdependent rules that only interact over long execution histories. Systematically testing such interactions is also difficult because untargeted execution rarely reaches deep, rule-specifi...

---

### 47. Self-Managing Agent Teams Achieve Collective Intelligence

**Authors:** Xinglang Zhang, Hang Li, Donglin Bai, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34628v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34628v1)

**Summary:** Teams of language model agents promise Collective Intelligence: achieving together what independent agents cannot at the same cost. For a team, intelligence lies as much in organizing the work as in doing it. Yet most multi-agent systems hand the work to the whole team but leave the organizing to a single mind: a designer who fixes roles, team size, or information flow in advance, or an orchestrator who decides for everyone. In long-horizon tasks, organizing outgrows a single mind just as the wo...

---

### 48. Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul

**Authors:** Ridlo Abelian

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34617v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34617v1)

**Summary:** Southeast Asian Islamic textual heritage, spanning unvocalized Classical Arabic (Kitab Kuning Gundul), Javanese/Sundanese/Madurese Aksara Pegon, Malay Aksara Jawi, and Pesantren interlinear grammatical glosses (Makna Gandul / rumuz), remains severely underserved by modern large language models (LLMs). Existing benchmarks fragment this ecosystem into disconnected silos: indigenous script benchmarks evaluate OCR and transliteration without Classical Arabic diacritization (Auto-Tashkeel) or Makna G...

---

### 49. Soft Metrics: Continuous Relaxations of ChrF, BLEU, and ROUGE

**Authors:** Vilém Zouhar, Niyati Bafna, Maike Züfle, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34587v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34587v1)

**Summary:** Automatic surface-level metrics such as ChrF, BLEU, and ROUGE are widely used to measure the text output quality. However, their discrete operations make them non-differentiable. This means we cannot use them directly for model optimization or gradient-based analysis. This work presents soft-ChrF, soft-BLEU, and soft-ROUGE, as continuous approximations of their "hard" counterparts, by replacing discrete n-gram matching with expected n-gram counts. We show that the soft metrics are equivalent to ...

---

### 50. Plausible but Wrong: A Statistical Evaluation of GPT Models on High-Stakes Migration Statistics

**Authors:** Hector M. Ramírez Contreras, Ravinithesh Annapureddy, Daniel Gatica-Perez

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34578v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34578v1)

**Summary:** LLMs increasingly serve as general-purpose information systems, including for factual queries about public statistics. In high-stakes domains such as migration, where data accuracy shapes both policy and public attitudes toward at-risk populations, models may answer queries about social groups unequally. We evaluate this concern empirically using GPT-4 Turbo, GPT-4o, GPT-5 chat, and GPT-5.1 on migration-related education statistics. Each model receives zero-shot queries on educational-attainment...

---

## cs.CV

**50 papers**

### 1. Atlas: Persistent Spatial Memory for Map-Grounded World Generation

**Authors:** Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35528v1)

**Summary:** Recent developments in video world modeling allow for interactive exploration of generated environments. However, those models struggle to maintain a consistent memory of the world: when returning to a previously explored area, they generate a different world from the one observed before. Retrieving past frames only partially solves this issue as its cost grows with generation length rather than world size, and stored frames become stale as the world changes. We propose Atlas to learn an implici...

---

### 2. TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

**Authors:** Yufeng Yuan, Shuaiting Li, Jiahao Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35525v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35525v1)

**Summary:** Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon rollouts. We trace this temporal drift to causal context propagation: key/value (K/V) p...

---

### 3. Omni-Agent: Harnessing Agents for Any Modality

**Authors:** Hao Fei, Mingyang Hao, Tianjie Ju, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35524v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35524v1)

**Summary:** The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open almost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM perceive, understand and reason over arbitrary modalities without training. It builds ...

---

### 4. States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

**Authors:** Tianxing Wu, Yuanzheng Ci, Kaixin Ding, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35523v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35523v1)

**Summary:** Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that native video representations can serve as effective modeling targets for large-scale,...

---

### 5. Driving-LRM: 4D Large Reconstruction Model for Driving Scenes

**Authors:** Junge Zhang, Yanqi Jia, Runze Liao, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35513v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35513v1)

**Summary:** High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-to-real gap. However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data. To address these, we p...

---

### 6. What Matters in Query-Agnostic Visual Token Compression

**Authors:** George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35508v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35508v1)

**Summary:** Repeated questions about the same image call for visual evidence that can be compressed once and reused before the questions are known. Existing methods select tokens by attention or diversity, but the representations they use and the treatment of discarded tokens also affect the result. We study these choices through controlled experiments on Qwen2.5-VL, comparing cache eviction after image prefill with token pruning before the decoder. We compare representations, normalization and selection ob...

---

### 7. GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors

**Authors:** Heming Zhu, Jianchun Chen, Daoye Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35497v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35497v1)

**Summary:** Creating photorealistic animatable avatars with natural clothing dynamics typically requires calibrated multi-view studio capture of the subject performing diverse motions, which severely limits their large-scale deployment.Recent generalizable avatar creation and monocular avatar capture methods reduce this cost, yet recovering detailed motion-dependent clothing deformations remains challenging, especially for loose garments and large movements. We present GenDynA, which learns a dynamic and an...

---

### 8. One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training

**Authors:** Syed Mohammed Danish, Rishubh Parihar, R. Venkatesh Babu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35491v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35491v1)

**Summary:** Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In this work, we study foundation model equivariance under object identity-preserving transformations (IP transformations) - operations that alter an object's 3D position, orientation, background, or scene composition. To systematically evaluate this, we introduce ObjectIP-Bench, a diverse benchmark of ...

---

### 9. DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction

**Authors:** Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35478v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35478v1)

**Summary:** Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves sub-pixel precision but fails to scale to dense correspondences and relies on heuristic, discrete track building. We present DMap, a framework that bridges frozen foundation representations with efficient dense optimization. First, DMap extracts dense multi-view correspondences from the latent featu...

---

### 10. SyncStream: Implicit Two-View Video Streaming

**Authors:** Edward Bartrum, Wonbong Jang, Iasonas Kokkinos, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35477v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35477v1)

**Summary:** We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames ready in about a second. One network streams both text-to-two-view generation and video re-angling, which existing streaming methods treat separately. It reconstructs no scene geometry at inference: a 3D network is used only in training, to reward the relative pose of the generated views. Training ...

---

### 11. LoupeAD: Training-Free Matched-Window Retrieval for Few-Shot Industrial Anomaly Detection

**Authors:** Kaige Liang, Zhongqi Zhang

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35470v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35470v1)

**Summary:** Few-shot industrial inspection must localize defects from a handful of normal images, yet frozen-feature detectors such as AnomalyDINO resize the whole image to a fixed input, so a pinhole or broken trace can occupy less than one patch. Upscaling the whole image restores resolution but still encodes each patch in the context of the entire object. We find that local framing matters: nearest-neighbor retrieval separates defects best when query and normal patches are encoded from the same local win...

---

### 12. Learning Hierarchical Matrix Operators for Spatially-Varying Deconvolution

**Authors:** Nebiyou Yismaw, M. Salman Asif

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35469v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35469v1)

**Summary:** Spatially-varying imaging operators arise naturally in many computational imaging systems, including miniaturized microscopes, metalenses, and atmospheric turbulence, where the point spread function (PSF) varies across the field of view. Accurately modeling such operators is critical for high-quality image reconstruction, yet the full operator is prohibitively expensive to store and apply explicitly. Existing approaches approximate operators using a large number of masked convolutions or (nonlin...

---

### 13. NutriMind: Personalized Dietary Analysis via Multimodal LLMs Grounded by Quantitative Nutrition Estimates

**Authors:** Fayuan Leng, Dongjian Yu, Weiqing Min, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35468v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35468v1)

**Summary:** Personalized dietary analysis requires accurate nutrition estimation together with consideration of individual needs and goals. Recent advances in multimodal language models have shown promise in supporting this task, but they still struggle to estimate food portions accurately when high precision is required. This limitation can lead to inaccurate nutrient estimates and leave the resulting reports without a reliable quantitative basis. To address these limitations, we propose NutriMind as a str...

---

### 14. Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models

**Authors:** Roy Abel, Shimon Ullman

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35462v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35462v1)

**Summary:** When the answer may use only $T$ visual tokens, a label-free gradient on a finer view that the answer never sees places those tokens better than uniform resize and better than relative attention. The model answers from two images: a low-resolution view of the whole image ($T/2$ tokens) and one square crop ($T/2$). The 1024-token view used to build the map is discarded. Choice log-odds $|e \cdot \partial J/\partial e|$ and next-token entropy $\|\partial H/\partial e\|$ tie. On held-out V* ($n=95$...

---

### 15. Martel: A Persistent 3D World Generator

**Authors:**  Martel Team, Zixuan Huang, Shreya Sharma, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35454v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35454v1)

**Summary:** In 3D world generation, a conditioning image can be consistent with many possible 3D worlds. Generating a persistent world requires committing to just one of them, so that unseen views are correctly resolved. We introduce Martel, a generative model that turns a single image into an explicit, persistent 3D world. Starting from Atlas, an autoregressive diffusion model trained to generate posed images, we extend the same generative framework to directly model 3D geometry and appearance. A central c...

---

### 16. SumReason: A Benchmark for Reasoning-Driven Query-Conditioned and Standard Video Summarization

**Authors:** Mario Barbara, Amir Mallak, Giries Abu Ayoub, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35415v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35415v1)

**Summary:** Video summarization benchmarks have largely evolved along two disconnected tracks: standard summarization datasets that assume a single notion of importance, and query/text-conditioned datasets whose queries often reduce to simple object or concept retrieval/matching. As a result, current benchmarks do not adequately test whether models can adapt summaries to user intent or perform the temporal, semantic, and knowledge-based reasoning required in realistic settings. We introduce SumReason, a uni...

---

### 17. AI readers of medical images share more misses with each other than with human readers

**Authors:** Soroosh Tayebi Arasteh, Sven Nebelung, Daniel Truhn

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35396v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35396v1)

**Summary:** Two clinicians can independently interpret the same medical image to reduce the risk of missing an abnormality. Screening trials now test artificial intelligence (AI) as one reader. Replacing both clinicians requires knowing whether two AI systems miss the same abnormalities. However, to our knowledge, no medical imaging study has compared shared misses between AI pairs and human-AI pairs. In this study, we used more than 280,000 images from 8 modalities and 34 datasets. We compared 45 AI reader...

---

### 18. OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild

**Authors:** Zhongrui Gui, Junyu Xie, Tengda Han, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35372v1)

**Summary:** Active speaker detection (ASD) determines speaking activity from pre-extracted face tracks, while active speaker localization (ASL) additionally locates speakers through a cascaded detection, tracking, and classification pipeline. We present OmniSpeak, a unified framework that jointly localizes visible speakers and predicts their speaking activity directly from full-frame video. Building on the observation that audio-visual synchronization provides spatial cues for speaker localization, we pretr...

---

### 19. PA-Net: Aligning Periocular Probes to Full-Face Galleries under Severe Occlusion

**Authors:** Yoav Sabag, Oren Dinai

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35353v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35353v1)

**Summary:** Modern face recognition systems are optimized to perform strongly on full-face benchmarks but degrade under severe intentional occlusion, where only the periocular region remains visible. Existing masked-face recognition methods mainly address moderate occlusions, such as surgical masks, and often retain substantial facial context. This paper studies a stricter partial-to-full recognition setting in which zero-padded eye-region probes are matched against a gallery of full-face images. We introdu...

---

### 20. RoboVIF: Do Robots Follow What They Are Shown?

**Authors:** Yuyang Liu, Xueguang Lyu, Yang Gao

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35352v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35352v1)

**Summary:** A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words. We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment. A robot can complete a familiar task without following the demonstration at all. The real test is whether changing the demonstration changes its behavior as intended---and whether...

---

### 21. SightFirst: When Reasoning Amplifies Visual Sycophancy

**Authors:** Zuowei Zhang, Siyuan Li, Xiaotian Li, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35340v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35340v1)

**Summary:** More reasoning can coincide with higher observed neutral agreement yet leave a vision-language model easier to sway. We study this tension on portraits and other photographs by telling models that peers prefer the image they initially ranked lower. Holding Doubao's weights and prompt templates fixed, we vary only its reasoning effort, always placing the social target opposite the neutral choice. On AVA, raising effort from minimal to medium lifts neutral agreement numerically from 71.7% to 83.3%...

---

### 22. Automatic Calibration for mm-Wave MIMO-SAR Imaging via Inverse Simulation

**Authors:** Mohamed Saleh, Matthias Kahl, Muhammad Sabir Sultan Nawaz, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35312v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35312v1)

**Summary:** Millimeter-wave multiple-input multiple-output synthetic aperture radar (MIMO-SAR) systems enable high-resolution non-invasive imaging but require precise system calibration to mitigate hardware-induced phase offsets. Conventional calibration techniques typically rely on a measurement of an idealized scatterer such as a metallic plate as calibration target. The analytical compensation factors applied during calibration require precise prior knowledge of the target's distance, tilt, and scatterin...

---

### 23. Classifying Dark Ships in Sentinel-1 Imagery: How Much Does the Image Add Beyond Length, and Does It Hold in New Waters?

**Authors:** Mousa Shaya

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35309v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35309v1)

**Summary:** Ships that switch off their AIS transponder ("dark" ships) can only be typed from the image. We ask how much a Sentinel-1 image adds to the one cue that can be measured from it with no AIS at all: ship length. We use 197,701 AIS-matched chips of 16,098 vessels from ten US regions in 2024-2025, plus 2,995 vessels in Danish waters, and test Cargo vs. Tanker. We split by vessel and hold out whole regions. Four results stand out. First, at 10 m pixel spacing most berthed ships cannot be found in the...

---

### 24. FlowCloth: Real-Time Cloth State Estimation for Robotic Manipulation via Conditional Flow Matching

**Authors:** Carlos Jiménez-Farfán, Irene Garcia-Camacho, Jay Kamat, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35292v1)

**Summary:** Closed-loop cloth manipulation needs the full 3D state of the cloth, including its self-occluded layers, from a single depth view at camera rate. Diffusion-based estimators can represent this ambiguity, but their iterative sampling is too slow for control. We present FlowCloth, a 4-step conditional flow-matching estimator that predicts the full cloth mesh from a partial point cloud. On the test set of the TRTM dataset, with the same architecture and data, it is more accurate than its diffusion c...

---

### 25. RoaDSaVe: A Robust Lane Detection Method Based on Validity Borrowing From Reliable Lines

**Authors:** Hossein Maghsoumi, Nasser Masoumi, Babak Nadjar Araabi

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35290v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35290v1)

**Summary:** Lane detection is a critical but challenging task in autonomous driving, especially in complex scenes. In most of the complicated scenes, only a part of the scene is challenged, and the whole road surface is not involved. We believe that perception of the scene's structure and using information of reliable areas to detect lanes in challenging areas is the key to robust lane detection. This paper proposes a novel lane detection method that can provide a reliable system even in complex situations ...

---

### 26. Synthetic-to-real machine learning enables retrieval of forest leaf area index from UAV LiDAR

**Authors:** Tom Jaksztat, Maximilian Sperlich, Matthias Gassilloud, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35271v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35271v1)

**Summary:** Leaf area index (LAI) is a key input for modeling radiative transfer through forest canopies and ecosystem processes such as photosynthesis and transpiration. However, LAI and its vertical profile cannot be measured directly in the field at stand scale. With advances in procedural growth modeling, synthetic mesh models of trees are becoming more realistic and provide the opportunity to quantify the geometry of tree organs programmatically, including the leaf area. Ray-tracing-based LiDAR simulat...

---

### 27. Pairwise-Guided Image Stylization with Dual-Path Pairwise Guidance

**Authors:** Bingjie Gao, Shuochen Chang, Qingyang Liu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35264v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35264v1)

**Summary:** Exemplar-based style transfer is commonly formulated as a triplet, in which a single reference image must specify the target style while inevitably entangling it with reference content. We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image. Built on a pretrained multi-image editing Diffusion Transformer, PairStyle introduces Dual-Path Pair Conditioning: token-level cross-attentio...

---

### 28. Reconstruct What Matters: Representation Cleaning for Sparse Autoencoders

**Authors:** Robin Hesse, Amin Parchami-Araghi, Umut Kaan Kavaklı, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35258v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35258v1)

**Summary:** Mechanistic interpretability aims to uncover how deep neural networks (DNNs) represent and process information, for example, by mapping neural representations to semantically meaningful concepts. In this context, sparse autoencoders (SAEs) have emerged as popular tools for learning more monosemantic features by reconstructing neural activations as sparse combinations of features. While the resulting features can be more interpretable, the reconstruction objective does not consider how the downst...

---

### 29. Vision Fluxer with Dynamic Global Receptive Field

**Authors:** Chenheng Xu, Dan Wu, Ying Nian Wu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35230v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35230v1)

**Summary:** A token mixer should provide a global receptive field and input-dependent mixing at tractable cost: convolution, with its local, static kernel, offers neither, and self-attention offers both at a cost quadratic in the number of tokens. Frequency-domain convolution attains a global receptive field at $O(N\log N)$, but its filter is fixed after training. Conditioning the filter pointwise on the input admits two constructions: the filter may be generated in frequency from the spectrum, or in space ...

---

### 30. STORM: Semantic Topological Object Retrieval and Mapping using Vision-Language Models

**Authors:** Iván del Pino, Anaís Garrell, Alberto Sanfeliu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35226v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35226v1)

**Summary:** Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments. Dense geometric-semantic fusion tightly couples open-set features with metric geometry, leaving representations vulnerable to real-world localization noise, depth artifacts, and segmentation errors. These unmodeled perturbations trigger cascading metric failures, such as depth smearing and entity duplications, compromising map reliability under non-ideal...

---

### 31. BullsEye: Webcam Eye-Tracking in the Browser with a Hybrid Geometric-Neural Design

**Authors:** Maxime Rivest, Christopher Potts, Moritz Sudhof

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35215v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35215v1)

**Summary:** Webcam-based eye-trackers are widely used across diverse scientific and industrial contexts, and recent approaches (WebEyeTrack, SaccadeJS) perform accurate gaze estimation while running entirely in the browser. In this paper, we establish a new state of the art for lightweight in-browser eye-tracking with BullsEye, a compact, easy-to-use tool that supports privacy-preserving federated learning. BullsEye uses a hybrid geometric-neural design: explicit 3D geometry components estimate head pose fr...

---

### 32. View4D: Synchronized Multi-View Video Generation in the Open World

**Authors:** Yunzhi Yan, Zhen Xu, Haotong Lin, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35197v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35197v1)

**Summary:** We present View4D, a generative method that synthesizes synchronized multi-view videos with moving cameras from a single input video. Video generation models have recently evolved toward the new paradigm of world models, yet they typically generate scenes along a single camera trajectory. While recent methods explore multi-view video generation in the open world, they remain limited to static cameras. To achieve multi-view videos with camera movement, we propose a multi-view attention module tha...

---

### 33. When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models

**Authors:** Xutao Wen, Qianyu Ye, Jingxi Lin, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35168v1)

**Summary:** Vision-language-action (VLA) models demonstrate promising capabilities in robotic manipulation, but their actions can still lead to failures that are difficult to recover from. Timely failure detection in VLAs is therefore crucial for supporting prompt intervention and recovery. In this paper, we observe that failed executions tend to exhibit weaker visual signals and reduced directional alignment between visual-token updates and the architecture-specific overall attention update. Motivated by t...

---

### 34. Calibrated Confidence-Aware Fusion Network (CCAFN) for COVID-19 CT Image Classification

**Authors:** Tuba Jameel, Fatima Asif, Ayesha Arshad, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35165v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35165v1)

**Summary:** The COVID-19 pandemic has created an urgent need for fast and accurate diagnostic systems. While recent advances in deep learning have enabled effective COVID-19 classification from chest CT scans, individual CNNs may lack global contextualization, confidence calibration, and interpretability. This study builds upon the fuzzy rank-based ensemble proposed by Kundu et al., which combines VGG11, WideResNet50-2, and InceptionV3 using a Gompertz-based fusion function. We identify limitations includin...

---

### 35. What Dice Misses: Small-Lesion Loss in Compressed Whole-Body PET/CT Segmentation

**Authors:** Marouane Tliba, Taifour Yousra, Mohammed Oussama Benyahia, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35162v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35162v1)

**Summary:** Compressed segmentation networks are judged by a global overlap metric and a theoretical compute count, yet in oncologic PET/CT the error that matters clinically is a missed small lesion, which a volume-weighted score barely registers. We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered every student with knowledge distillation (KD) under one protocol,...

---

### 36. PTQ4SAM3D: Post-Training Quantization for 3Dfying Anything Model

**Authors:** Wenlun Zhang, Yunshan Zhong, Zihao Ding, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35145v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35145v1)

**Summary:** Despite its remarkable 3D object reconstruction capabilities, SAM3D incurs substantial computational costs that hinder practical deployment. Post-Training Quantization (PTQ) offers a promising solution, yet existing methods exhibit considerable performance degradation. Our investigation reveals two distinctive quantization challenges: distributional heterogeneity within the Mixture-of-Transformers architecture and nonuniform geometric sensitivity to quantization errors. To address these challeng...

---

### 37. What Matters When Distilling a Chest X-Ray Foundation Model into an Efficient Student? A Controlled Study under Teacher-Familiar and Teacher-Unseen Cohorts

**Authors:** Muhammad Awais Tariq, Tehseen Zia, Iqrar Abbas

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35144v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35144v1)

**Summary:** Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to efficient chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear. We conduct a controlled empirical study of RAD-DINO ViT-B/14 distillation on CheXpert-small across six evaluation panels: unseen VinDr-CXR and teacher-familiar NIH, MIMIC-CXR (validation, manual, automatic), and BRAX. Under matched foundations and 6-epoch budgets, we compare clean distill...

---

### 38. VAE-Loop: Reducing Reconstruction Drift in Autoencoders via Efficient Inference-Time Scaling

**Authors:** Zekai Zhang, Pengfei Xiong, Huishuai Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35139v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35139v1)

**Summary:** Modern autoencoders can reconstruct images and videos with high fidelity, yet details preserved on the first pass can disappear over repeated reconstructions, even without edits. To reduce this reconstruction drift, we introduce VAE-Loop, a framework that scales inference computation while keeping the autoencoder weights fixed. Our central idea is to keep the input encoding fixed as a target while refining the latent representation passed to the decoder. Richardson Latent Refinement (RLR) re-enc...

---

### 39. Vision-Aided IMU Calibrator: Robust On-body IMU Calibration from a Single Video

**Authors:** Dominik Hollidt, Christian Holz

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35134v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35134v1)

**Summary:** Inertial motion capture depends on expressing each IMU's orientations and accelerations in a shared world frame and knowing how each sensor is rotated relative to the body segment it is attached to. However, in practice, this requires careful placement and manual calibration routines (T-Pose) that do not scale to arbitrary sensor sets or in-the-wild use. We present VAIC, a visual-inertial calibration method that uses a few seconds of monocular video of arbitrary user motion plus uncalibrated IMU...

---

### 40. Closer is not always better: evaluating latent predictions for video world models

**Authors:** Alessandro Rozza, Davide Mambelli, Juri Taresch, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35131v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35131v1)

**Summary:** When does a smaller error in latent space not indicate a better video forecast? We study V-JEPA 2, frozen and fine-tuned, and train DINO-Foresight on each of three video datasets. On Something-Something v2, a constant shared by all videos and V-JEPA 2 have nearly the same relative error under the training loss (0.77 and 0.76). Using the same distance to rank five continuations from videos with similar prefixes, they retrieve the correct one in 9.9% and 87.1% of cases, respectively. The constant ...

---

### 41. Dance Like Nobody's Listening: Wrong-Music Controls for the Beat Alignment Score

**Authors:** Mateusz Modrzejewski, Łukasz Neumann

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35127v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35127v1)

**Summary:** Beat alignment is widely used to evaluate music-to-dance generation. However, we find that high scores can be obtained from the tempo and a phase estimated from other recordings: on AIST++, a periodic motion that never receives the test music scores 2.5 times as high as recorded dances under a standard protocol. We trace this effect to a shared beat grid: another song at the same tempo scores as high as a dance's own music, and delaying each song and its dances by a different offset restores the...

---

### 42. The Noise Blind Spot in Detecting Targeted Transfer Attacks on Vision-Language Models

**Authors:** Bryan E. Tuck, Soamar Homsi, Rakesh M. Verma

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35116v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35116v1)

**Summary:** A detector of attacks on a vision-language model (VLM) must flag the attack, not every perturbed image: legitimate uploads are often noisy or compressed. Detectors reading a VLM's states or encoder features separate adversarial from clean images near-perfectly. We show that this clean-versus-adversarial test rewards detecting a perturbation, whether or not it is an attack: on four VLMs and four targeted transfer attacks, pixel statistics that never run the VLM match that separation. Three contro...

---

### 43. Beyond the Cover: Motion Alignment Meets Reference-Guided Refinement for Live Photo Enhancement

**Authors:** Wenrui Li, Zitong Hu, Boyun Li, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35101v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35101v1)

**Summary:** A Live Photo captures both a high-quality cover photo and a short video clip, preserving fleeting moments and allowing users to select their preferred frame as the cover. However, real-time processing constraints and compression often degrade the spatial details and color quality of video frames. Restoring a reselected frame as a high-quality cover therefore requires both texture reconstruction and photometric enhancement. This task faces two major challenges. First, inter-frame motion and spati...

---

### 44. CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting

**Authors:** Hao Feng, Jingyu Hu, Ka-Hei Hui, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35100v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35100v1)

**Summary:** Online dynamic scene reconstruction updates a 3D Gaussian scene frame by frame from multi-view videos under a tight per-frame time budget. At each frame, it must decide which Gaussians to update, how existing Gaussians move, and how new Gaussians are initialized. We observe that video codecs already answer these questions in 2D: when compressing a frame, a codec records which blocks cannot be predicted from earlier frames, where each block moved from, and which earlier content it refers to. Sinc...

---

### 45. GazeLIFT: Gaze-Guided Few-Shot Adaptation for Medical Image Segmentation

**Authors:** Mohammed Oussama Benyahia, Marouane Tliba, Mohamed Amine Kerkouri, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35097v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35097v1)

**Summary:** Expert gaze guides target localization but does not delineate boundaries, particularly in low-contrast medical images. Training-free feature refinement does not learn task-specific transformations of pretrained representations. We propose GazeLIFT, a gaze-guided, parameter-efficient adaptation framework that combines semantic conditioning with wavelet-based image-detail fusion. Expert fixations guide foreground--background feature contrast across multiple depths of a frozen DINOv3 encoder, while...

---

### 46. PhysCAD: physics-grounded text-to-CAD benchmarking and preference optimization

**Authors:** Zhijing Yang, Jiahan Chen, Jiasheng Xue, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35089v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35089v1)

**Summary:** Large language models have enabled Text-to-CAD systems that generate editable parametric models from natural-language descriptions. However, these systems are evaluated mainly in terms of program executability, geometric similarity, or visual plausibility. It therefore remains unclear whether a generated model can enter a simulation workflow and remain structurally reliable under load. We present PhysCAD, a framework in which a single pipeline, comprising program execution, volumetric meshing, a...

---

### 47. Self-Fulfilling Views: Robot Policies Act Where They Look, Not on What They See

**Authors:** Chongyi Wang, Jianing Liang, Jiacheng Qv, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35085v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35085v1)

**Summary:** A robot that chooses where to look can mistake its own prediction for visual evidence. Because the expert's next action guides the training view, a policy can learn to act where it looks. At deployment, the policy can take its own choice of where to look as evidence of the target's location, creating a self-fulfilling view. After we swap a red target block with a blue one, a Unitree G1-D reaches toward blue in 19 of 20 trials with the zoom fixed on red's former location. Rerunning its localizer ...

---

### 48. VetDINOv3: Specialising on Vet Data to Generalise To Human Radiographs

**Authors:** Nicole McNally, Xiaoli Qiao, Tim Elsner, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35079v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35079v1)

**Summary:** Recent advances in (medical) computer vision have largely been driven by increasing computational resources, foregoing explicit inductive biases. Explicit inductive data-aware biases and regularisation are now often left to data-scarce regimes. In specialised domains such as veterinary radiology, however, where tens of millions of images are available despite limited domain diversity, neither strategy alone may be optimal. In this work, we combine both paradigms, and show the effectiveness of us...

---

### 49. CPTFNet: Category-Prototype Guided Attention and Task-Feedback Correction Network for HSI-LiDAR Classification

**Authors:** Qiya Song, Huiyun Liu, Shutao Li, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35077v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35077v1)

**Summary:** Although hyperspectral image (HSI) and Light Detection and Ranging (LiDAR) data capture complementary spectral and structural information, jointly classifying these two modalities remains challenging. Existing HSI-LiDAR fusion methods, however, primarily rely on feature- or token-level interactions, with limited use of category-associated semantic prototypes to guide cross-modal attention. Moreover, classification predictions are seldom fed back to correct misclassified fused representations usi...

---

### 50. Risk Control Across Routing and Specialist Models in Medical AI

**Authors:** Zhiyuan Wang, Binyu Tan, Yu Wang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35058v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35058v1)

**Summary:** Medical imaging workflows must select the right diagnostic pathway and decide which predictions to retain or refer for human review. Testing only correctly routed cases can miss the risk of accepting a plausible answer to the wrong task. Our two-stage framework links these decisions, calibrating specialist acceptance on router-assigned cases and counting accepted misroutes as errors. Retrospective, patient-disjoint, source-capped evaluation covered ten study-defined pathways from ten public imag...

---

## cs.LG

**50 papers**

### 1. Atlas: Persistent Spatial Memory for Map-Grounded World Generation

**Authors:** Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35528v1)

**Summary:** Recent developments in video world modeling allow for interactive exploration of generated environments. However, those models struggle to maintain a consistent memory of the world: when returning to a previously explored area, they generate a different world from the one observed before. Retrieving past frames only partially solves this issue as its cost grows with generation length rather than world size, and stored frames become stale as the world changes. We propose Atlas to learn an implici...

---

### 2. StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

**Authors:** Bin Xiao, Yuanhao Guo, Li Yuan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35527v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35527v1)

**Summary:** Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of d...

---

### 3. OmegaLoop: Towards Scalable Deep Looping in Language Models

**Authors:** Jingbo Zhou, Huan Ma, Xinjiang Lu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35519v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35519v1)

**Summary:** Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show that gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For looping to scale efficiently, each additional loop should reliably improve accurac...

---

### 4. Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs

**Authors:** Homaira Huda Shomee, Dong Cao, Sourav Medya

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35501v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35501v1)

**Summary:** Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component interactions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent the computation of a ...

---

### 5. LLM Agents Can Beat Commercial EDA Tool from Scratch

**Authors:** Ming Chen, Chengrui Gao, Rong-Xi Tan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35488v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35488v1)

**Summary:** In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms from scratch without existing EDA engines. To our knowledge, we are the first to show that the resulting tools can outperform both OpenROAD and a leading commercial flow. (1) Surpassing existing EDA tools. Guided solely...

---

### 6. SyncStream: Implicit Two-View Video Streaming

**Authors:** Edward Bartrum, Wonbong Jang, Iasonas Kokkinos, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35477v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35477v1)

**Summary:** We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames ready in about a second. One network streams both text-to-two-view generation and video re-angling, which existing streaming methods treat separately. It reconstructs no scene geometry at inference: a 3D network is used only in training, to reward the relative pose of the generated views. Training ...

---

### 7. When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space

**Authors:** Baiyang Dai, Yuanda Xu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35476v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35476v1)

**Summary:** Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three ...

---

### 8. scikit-bayes: Generative and Hybrid Semi-Naive Bayesian Classifiers in Python

**Authors:** Pablo Torrijos, Óscar Alcarria, José A. Gámez, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35475v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35475v1)

**Summary:** scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API. They rely on reducing the estimation of all conditionals given attribute parents to Naive Bayes on suitably relabelled data, so that continuous attributes can keep Gaussian conditionals whatever the order. On this basis, scikit-bayes implements the Averaged n-Dependence Estimators (AnDE) of all orders, the Averaged n-Join Estimators (AnJE) that replace their arithmetic mean wi...

---

### 9. Learning Hierarchical Matrix Operators for Spatially-Varying Deconvolution

**Authors:** Nebiyou Yismaw, M. Salman Asif

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35469v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35469v1)

**Summary:** Spatially-varying imaging operators arise naturally in many computational imaging systems, including miniaturized microscopes, metalenses, and atmospheric turbulence, where the point spread function (PSF) varies across the field of view. Accurately modeling such operators is critical for high-quality image reconstruction, yet the full operator is prohibitively expensive to store and apply explicitly. Existing approaches approximate operators using a large number of masked convolutions or (nonlin...

---

### 10. Statistical and numerical precision for scaling classical IQP training on GPUs

**Authors:** Oriol Balló-Gimbernat, Marcelo Sánchez, Fernando Vilariño

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35464v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35464v1)

**Summary:** Instantaneous quantum polynomial-time (IQP) circuits can be trained classically with the maximum mean discrepancy (MMD), even when sampling from them is conjectured to be hard. Each training step estimates the loss from two Monte Carlo averages, drawing reference samples for circuit expectations and observables for the kernel, while floating-point precision governs rounding error. In practice, however, counts are chosen heuristically and arithmetic is kept at full precision. Here we derive data-...

---

### 11. $χ_0$: Empirical Laws Guide Atomistic Modeling at Scale

**Authors:** Eric Qu, Tobias Kreiman, Kelvin Lee, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35451v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35451v1)

**Summary:** Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models. We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical properties improve with scale. To study these scaling laws and efficiently levera...

---

### 12. Ordinal Axes in the Geometry of Ordered Categorical Knowledge in LLMs

**Authors:** Marco F. da Silva, Alberto Aleta, Yamir Moreno

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35440v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35440v1)

**Summary:** Nothing in the word viscount says that it outranks baron, yet language models answer most questions about such ordered categories correctly, even though their order is a convention that cannot be read off the words. Current accounts of concept geometry describe continuous, cyclic and unordered categorical concepts, but not how such orders are represented. We find that ordered categories are organised along an ordinal axis in the residual stream. The axis can be recovered from the activations of ...

---

### 13. Simultaneous Estimation and Uncertainty Quantification for Physics-Constrained Machine Learning using Variational Inference

**Authors:** Angan Mukherjee, Victor M. Zavala

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35431v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35431v1)

**Summary:** Physics-constrained machine learning (PCML) models embed physical knowledge into machine learning models to improve data efficiency, generalizability, and consistency. Quantifying the uncertainty of these models is critical for control, experimental design, and process design, but is challenging because such models embed neural networks (NNs) within complex physical structures. We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters an...

---

### 14. Intellect-4

**Authors:**  Prime Intellect Team, Konstantin Ntounas, Mika Senghaas, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35428v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35428v1)

**Summary:** How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200 GPUs), and evaluation. We open-source the model weights on Hugging Face alongside ...

---

### 15. Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable

**Authors:** Jerry Bao

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35423v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35423v1)

**Summary:** Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance guarantees are achieved by clairvoyant schedulers, which are schedulers that know the output lengths of requests ahead of time. However, even the Smallest Volume First (SVF) scheduling algorithm, a state-of-the-art clairvoyant scheduler, only guarantees that its latency is no more than approximatel...

---

### 16. Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks

**Authors:** Jingwu Tang, Xingzhi Guo, Chen Henry Wu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35406v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35406v1)

**Summary:** Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons ver...

---

### 17. When the Population Prior Is the Ceiling: On the Recoverability of Individual Affective Differences in EEG-fNIRS Continuous Emotion Regression under Small-Cohort Data

**Authors:** Jiaxi Yuan, Mingyu Li, Wenjin Qin, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35404v1)

**Summary:** We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor. We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise,...

---

### 18. AI readers of medical images share more misses with each other than with human readers

**Authors:** Soroosh Tayebi Arasteh, Sven Nebelung, Daniel Truhn

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35396v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35396v1)

**Summary:** Two clinicians can independently interpret the same medical image to reduce the risk of missing an abnormality. Screening trials now test artificial intelligence (AI) as one reader. Replacing both clinicians requires knowing whether two AI systems miss the same abnormalities. However, to our knowledge, no medical imaging study has compared shared misses between AI pairs and human-AI pairs. In this study, we used more than 280,000 images from 8 modalities and 34 datasets. We compared 45 AI reader...

---

### 19. The Dimension-Free Query Complexity of Exact Gaussian Tilting

**Authors:** Roi Vence-Nogueira

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35381v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35381v1)

**Summary:** How much more expensive is exact sampling than sampling with total variation error $0.99$? Can we sample from Gaussian tilted measures at the same cost no matter the dimension?   We prove that drawing an exact sample from the measure proportional to $e^f Dγ_d$, given only scalar evaluations of $f$, has optimal dimension-free expected query complexity $Θ(L e^{L^2/8})$ as $L\to\infty$, requiring only that $f$ be $L$-Lipschitz. The same order holds for every fixed total variation error below one. T...

---

### 20. Equivariance Begins at the Source: Characterizing Compatible Sources for Generative Robot Policies

**Authors:** Keqin Wang, Tao Zhong, Yulong Yang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35371v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35371v1)

**Summary:** Equivariant transport alone does not guarantee an equivariant manipulation policy. A compatible source distribution--one that transforms consistently with the observation--is required. We show that, under an invertible equivariant flow, the policy inherits the source's equivariance error exactly and therefore cannot correct an incompatible source. In particular, the commonly used isotropic Gaussian centered at the world-frame origin is not translation-equivariant--the KL divergence between the s...

---

### 21. Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation

**Authors:** Oroel Ipas, Guillermo Gomez-Trenado, Rocío Romero-Zaliz, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35368v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35368v1)

**Summary:** Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the origina...

---

### 22. Pick Two: Soundness, Depth, and Contraction in Learned Hamilton-Jacobi Safety Values

**Authors:** Sebastian Theiler, Yiannis Kantaros

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35355v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35355v1)

**Summary:** Learned Hamilton-Jacobi (HJ) safety values are increasingly used as safety filters for autonomous systems. To learn these safety values via temporal differences, the safety backup is discounted. We show that discounting these backups forces a trade-off between falsely certifying states that fail in the distant future and being zero on every certified state, thus lacking a gradient to steer a safety filter. Further, we represent most safety values as the least solutions of the same inequality, th...

---

### 23. RoboVIF: Do Robots Follow What They Are Shown?

**Authors:** Yuyang Liu, Xueguang Lyu, Yang Gao

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35352v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35352v1)

**Summary:** A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words. We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment. A robot can complete a familiar task without following the demonstration at all. The real test is whether changing the demonstration changes its behavior as intended---and whether...

---

### 24. ADP: Activation-Driven Neuron Pruning

**Authors:** Dario Lazzaro, Antonio Emanuele Cinà, Maura Pintor, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35343v1)

**Summary:** Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency. Among existing approaches, sparsity-based pruning shows promise for removing neurons that contribute minimally, but insufficient control can lead to significant performance degradation. To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns t...

---

### 25. From AI/machine learning to governed action: a datadriven microservice-based architecture for cognitive agentic digital twins

**Authors:** Eric Guiffo Kaigom

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35342v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35342v1)

**Summary:** Digital twins (DTs) are increasingly extended with Artificial Intelligence/Machine Learning (AI/ML). A core objective being pursued using these smart DTs is to enable prediction, adaptation, and decision making in societal, industrial, and environmental applications. However, intelligence is still commonly implemented as an added model function instead of an architectural property. As a consequence, the transition from smart capabilities, such as learning and reasoning, to governable action rema...

---

### 26. Anticipating Domain Shifts via Geometry-Guided Functional Probing

**Authors:** Meng Cao, Jiexi Liu, Songcan Chen

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35338v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35338v1)

**Summary:** Domain generalization (DG) aims to learn a model from multiple source domains that remains reliable on unseen target domains. Recent studies have sought flat minima in the loss landscape to enhance robustness to diverse input variations, thereby mitigating domain shift in classification tasks. However, many existing methods rely on generic parameter-space perturbations that are not explicitly guided by the geometry of class decision boundaries and often incur additional computational costs when ...

---

### 27. Language-Reasoning JEPA: A Latent World Model for Planning over Language

**Authors:** Filipe Laitenberger, Patrick Haller, Alan Akbik

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35332v1)

**Summary:** Language models solve reasoning problems by generating one step after another, each according to its likelihood, without an explicit prediction of what a step would lead to before it is taken. In visual planning, such predictions are provided by action-conditioned joint-embedding predictive architectures (JEPAs), which predict the latent representation of the state that follows an action, so that a planner can search for actions with an outcome close to the goal. We transfer this approach to lan...

---

### 28. When Does the Prediction Goal Change the Next Intervention?

**Authors:** Patrick Cooper, Alvaro Velasquez

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35324v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35324v1)

**Summary:** When does an experimenter need to clarify which outputs matter? For Gaussian responses on a known causal graph, we give a finite test for whether one intervention maximizes predictive information across a range of priorities and scales. A setting can win at both ends of a scale interval and lose in between. For one output, we prove a sharp bound on how often two settings can exchange rank. At equal priorities, our test confirmed stability on 52 of 64 simulated menus, compared with 33 for a simpl...

---

### 29. Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task

**Authors:** Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35319v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35319v1)

**Summary:** Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin track...

---

### 30. Instance Reweighting for Adversarial Training Helps Only Against the Training Attack

**Authors:** Giovanni Scodeller, Dario Lazzaro, Emanuele Ledda, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35310v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35310v1)

**Summary:** Adversarial training is one of the most effective defenses against adversarial examples, but it is computationally expensive due to the repeated generation of adversarial samples. In practice, efficient yet suboptimal attacks (i.e., PGD) are used during training, motivating approaches that aim to improve AT without increasing its cost. Among these, instance reweighting has gained significant attention. Through a series of experiments across multiple architectures, datasets, and reweighting strat...

---

### 31. Learning Self-Supervised Multimodal Health Time Series Representations by Selecting from a Library of Shared Dynamical Systems

**Authors:** Yenho Chen, Maxwell A. Xu, Christopher Rozell

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35302v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35302v1)

**Summary:** Multimodal time-series contrastive learning is a promising approach for learning features that track health states across subjects from unlabeled continuous wearable recordings. Many clinical states of interest are defined by their temporal patterns that recur across subjects, or \emph{shared dynamics}. However, existing methods are trained with an unstructured view-matching task that can be solved without modeling these dynamics. As a result, these methods may fail to distinguish closely relate...

---

### 32. Federated Multi-Relational Data Synthesis with Differential Privacy

**Authors:** Gauri Pradhan, Antti Koskela, Tejas Kulkarni

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35274v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35274v1)

**Summary:** Traditional differentially private data synthesis algorithms predominantly assume centralized access to the protected data. This assumption overlooks the practical setting in which data is horizontally partitioned across multiple clients. If clients synthesize their data independently, combining their synthetic datasets may yield a biased estimate of the global data distribution. Existing private data synthesis algorithms for the federated setting focus on single-relation databases. In practice,...

---

### 33. Reconstruct What Matters: Representation Cleaning for Sparse Autoencoders

**Authors:** Robin Hesse, Amin Parchami-Araghi, Umut Kaan Kavaklı, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35258v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35258v1)

**Summary:** Mechanistic interpretability aims to uncover how deep neural networks (DNNs) represent and process information, for example, by mapping neural representations to semantically meaningful concepts. In this context, sparse autoencoders (SAEs) have emerged as popular tools for learning more monosemantic features by reconstructing neural activations as sparse combinations of features. While the resulting features can be more interpretable, the reconstruction objective does not consider how the downst...

---

### 34. UniRL: A Unified Framework for Generative Reinforcement Learning

**Authors:**  UniRL Team

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35213v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35213v1)

**Summary:** We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows. UniRL organizes trajectories into stage layers that record decoded outputs, conditioning inputs, rewards, and modality-specific replay states, while tracking parent--child lineage across stages for reward propagation and group-relative credit assignment; explicit stage contracts decouple model adapters from RL algorithms and training s...

---

### 35. Recovery Misread as Relapse: Benchmarking Temporal Trajectory Blindness in Social Media Mental Health Screening

**Authors:** Fiza Pathan, Sudhanshu Kakkar, Azizul Haque, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35202v1)

**Summary:** Automated social media screening is increasingly explored to identify people needing mental health support. Consider this post: "Last year I was depressed and hopeless, crying every night and pushing everyone away. These days I'm doing much better." Despite several signs of distress, the writer describes improvement. A model relying on such signs may flag this person while missing others still struggling. To our knowledge, there is hardly any dataset in the literature that records whether a narr...

---

### 36. TreeChunk: Memory-Efficient Prefix-Tree Training via Chunked Backpropagation

**Authors:** Jiarui Zhang

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35191v1)

**Summary:** Agentic reinforcement learning (RL) and multi-turn rollout workloads generate batches of trajectories that share long prefixes, naturally forming prefix trees. While recent tree-attention kernels already achieve FlashAttention-level hardware utilization in both forward and backward passes, training directly on a full prefix tree still exceeds GPU memory because activations scale with the total unique tokens in the tree. To address this memory bottleneck with small, controllable overhead, we intr...

---

### 37. Data-Driven Reachability with Closed-Loop PAC Guarantees

**Authors:** Mahdi Nazeri, Sadegh Soudjani, Alessandro Abate

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35190v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35190v1)

**Summary:** This paper addresses the computation of forward reachable sets for discrete-time stochastic dynamical systems with unknown nonlinear dynamics and additive disturbances. While data-driven methods often use sampling techniques to derive probably approximately correct (PAC) guarantees, they typically assume identical design-time and deployment-time distributions. However, any feedback controller induces a distribution over visited states that generally differs from the open-loop distribution. This ...

---

### 38. Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding

**Authors:** John T. Halloran

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35187v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35187v1)

**Summary:** Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand. For such models, reasoning often significantly improves accuracy, yet may cost thousands of additional generated tokens per query. Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by directly editing their weights, without any training. However, whether WSP may transfer ...

---

### 39. EgoWhale: High-Throughput Ego2Robot Data Synthesis

**Authors:** Qijun He, Youcheng Fang, Binghua Ren, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35170v1)

**Summary:** Egocentric human-manipulation data has been widely used for robot task training due to its easy collection and large scale. However, the graphical gap between human arms and robots has led to worse training performance. To bridge this gap, a pipeline has been built to convert egocentric human data to synthesized robot data, but this serial execution pipeline cannot efficiently and continuously process the large-scale data stream. To establish a sustainable data processing pipeline and accelerate...

---

### 40. On Validation-Guided Control of Activation-Aware Iterative Unstructured Pruning: An Empirical Study

**Authors:** Sara Meftah, Mohamed Reda Hamou

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35161v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35161v1)

**Summary:** Iterative unstructured pruning must determine which weights to remove and how much sparsity to introduce without degrading generalization. This study evaluates an iterative pruning procedure combining layer-wise activation-RMS weight scoring with a validation-loss-guided multiplicative controller. At each attempt, a fraction of active weights is pruned independently in convolutional and linear layers, followed by four epochs of Adam fine-tuning. Candidates are accepted when validation cross-entr...

---

### 41. Hydra: Scaling Multi-Agent Reinforcement Learning for Research

**Authors:** Arnav Gudibande, Maksim Gaiduk, Jiayu Tang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35149v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35149v1)

**Summary:** Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, H...

---

### 42. Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents

**Authors:** Chubin Zhang, Zhibin Wang, He Zhu, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35146v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35146v1)

**Summary:** We study how to post-train open-weight vision-language models as native robot-use agents (RUAs) that generate text commands directly from images, robot state, and instructions. PEAR trained a 27B vision-language model using online reinforcement learning (RL) in simulation and demonstrated zero-shot transfer to real robots. However, when we applied the same approach to Qwen3.5-4B on LIBERO, the model succeeded in only 4 of 1,952 attempts, too few for a single policy update. To address this cold-s...

---

### 43. PTQ4SAM3D: Post-Training Quantization for 3Dfying Anything Model

**Authors:** Wenlun Zhang, Yunshan Zhong, Zihao Ding, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35145v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35145v1)

**Summary:** Despite its remarkable 3D object reconstruction capabilities, SAM3D incurs substantial computational costs that hinder practical deployment. Post-Training Quantization (PTQ) offers a promising solution, yet existing methods exhibit considerable performance degradation. Our investigation reveals two distinctive quantization challenges: distributional heterogeneity within the Mixture-of-Transformers architecture and nonuniform geometric sensitivity to quantization errors. To address these challeng...

---

### 44. What Matters When Distilling a Chest X-Ray Foundation Model into an Efficient Student? A Controlled Study under Teacher-Familiar and Teacher-Unseen Cohorts

**Authors:** Muhammad Awais Tariq, Tehseen Zia, Iqrar Abbas

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35144v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35144v1)

**Summary:** Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to efficient chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear. We conduct a controlled empirical study of RAD-DINO ViT-B/14 distillation on CheXpert-small across six evaluation panels: unseen VinDr-CXR and teacher-familiar NIH, MIMIC-CXR (validation, manual, automatic), and BRAX. Under matched foundations and 6-epoch budgets, we compare clean distill...

---

### 45. Are Feature Discovery Algorithms Geometrically Biased?

**Authors:** Se Eun Choi, Paul Breiding

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35140v1)

**Summary:** When feature discovery algorithms in mechanistic interpretability decompose neural activations, does the recovered geometry reflect the structure learned by the network or the geometric preferences of the algorithm? We study this question in synthetic configurations with known features, explore known feature discovery failures, and connect our findings to the condition number of join decompositions by Breiding-Vannieuwenhoven. Our experiments are guided by the geometry of that condition number. ...

---

### 46. Spherical Möbius-Poisson Density Networks: Native Probability-Density Representations, Hyperbolic Group Evolution, and Multi-Sphere Factorization

**Authors:** Huazhen Ding, Ben Niu

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35132v1)

**Summary:** Standard autoregressive models like Transformers represent hidden states as unbounded Euclidean vectors without concentration semantics, estimating uncertainty via Softmax entropy or external probes. Building on the Möbius group reduction of spherical Kuramoto oscillators, we introduce MobiusPDN, an end-to-end sequence model in a multi-sphere density space without Euclidean residuals or linear heads. Tokens initialize as hyperbolic Poisson kernel densities and evolve inside $(\mathbb{B}^d)^M$, w...

---

### 47. Interpretable and Sparse Surrogate Biomarker Discovery

**Authors:** Maximilian Schuessler, Min Woo Sun, Jonathan Taylor, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35110v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35110v1)

**Summary:** Robust feature selection and biomarker discovery remain central challenges in statistical learning, with direct implications for reliable and interpretable prediction in biomedicine and beyond. While supervised statistical learning has primarily focused on identifying sets of optimal predictors (target features), the discovery of surrogate features, i.e., those that carry meaningful signal while being correlated with target features, remains an understudied problem. Here, we develop a post-fitti...

---

### 48. Robust Cross Subject EEG Decoding via Distributional Variance Modeling

**Authors:** Tiehang Duan, Al Zadid Sultan Bin Habib, Donald A. Adjeroh, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35103v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35103v1)

**Summary:** Latest progresses in brain computer interfaces (BCI) highlights the potential of deep learning for accurate interpretation of brain signals. The current challenges for further improvement of decoding performance involve: 1) substantial variability in signal patterns across different subjects which significantly impacts the model's performance on signals from unseen subjects; 2) unidentified sources of noise and corruptions pose challenge towards the robustness and generalization ability of the m...

---

### 49. Nonparametric faithfulness violations due to cancellations of directed paths

**Authors:** Silvan Vollmer, Bruna Bazaluk, Alex Markham, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35099v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35099v1)

**Summary:** Faithfulness is a common assumption in causal discovery and is violated when there are conditional independences not implied by the graph. We study when a cancellation of a directed path from a source variable to a target variable occurs and violates faithfulness. We formalise cancellations of a directed path in nonparametric structural causal models and focus on pointwise cancellations, where varying the value of the noise at the source variable leaves the target variable unchanged. A pointwise...

---

### 50. Self-Fulfilling Views: Robot Policies Act Where They Look, Not on What They See

**Authors:** Chongyi Wang, Jianing Liang, Jiacheng Qv, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35085v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35085v1)

**Summary:** A robot that chooses where to look can mistake its own prediction for visual evidence. Because the expert's next action guides the training view, a policy can learn to act where it looks. At deployment, the policy can take its own choice of where to look as evidence of the target's location, creating a self-fulfilling view. After we swap a red target block with a blue one, a Unitree G1-D reaches toward blue in 19 of 20 trials with the zoom fixed on red's former location. Rerunning its localizer ...

---

## cs.NE

**50 papers**

### 1. ClockRace on NeuroBench and Event Cameras: Race Levels with Learned Lag Clocks

**Authors:** Tero Keski-Valkama

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34537v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34537v1)

**Summary:** Can the same family of models learn new words from five examples each, decode movement from neural spikes and recognize actions from event cameras? We test ClockRace on three NeuroBench tasks and two event-camera benchmarks. The models learn which earlier events matter and how far back to look. We train a separate model for each task. On NeuroBench keyword learning, a frozen network adds 100 spoken keywords from ten previously unseen languages with five examples per word. Its session-average acc...

---

### 2. How Expressive Are Spike-Driven Transformers? An Image-Capped Finite-Trace Analysis

**Authors:** Xinzhe Yuan, Xiang Peng, Jianshu Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33955v1)

**Summary:** We study the expressive power of spike-driven Transformers beyond conventional linear-region counting. Once spiking dynamics map continuous inputs to finite states, downstream Transformer layers need not create new input regions to realize different functions; instead, expressivity depends on how these states can be distinguished and recombined. We formalize this effect through region-combination capacity, which counts the finite interaction traces assignable to fixed LIF-induced input regions a...

---

### 3. When Weak Attention Goes Silent: Repairing Context-Amplified Attention Distortion in Spiking Language Models

**Authors:** Sihang Guo, Chenlin Zhou, Jiaqi Wang, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33343v1)

**Summary:** Spiking neural networks (SNNs) offer sparse, event-driven inference for large language models (LLMs). Converting pretrained artificial neural networks (ANNs) to SNNs with few timesteps can preserve short-input performance yet impair retrieval as context grows. Component replacements in LLaMA-2-7B converted with distribution-aware multi-granularity phase coding (DMPC) at eight timesteps identify post-Softmax few-spike encoding as a major recoverable bottleneck. Response diagnostics show that the ...

---

### 4. From Black-Box Power Laws to Geometric First Principles: Deriving Neural Scaling Laws via Dynamic Extremum Mapping and Null-Space Capacity

**Authors:** Shengjian Chen

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32998v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32998v1)

**Summary:** Empirical scaling laws reveal that deep neural network test loss decays predictably as a power law in parameter count $N$, dataset size $D$, and compute $C \approx 6ND$. However, existing theoretical accounts rely largely on infinite-width limits or linearized kernel spectra, leaving open how finite parameter budgets and response-surface geometry govern scaling transitions. Building upon the Homogeneous Extremum Solver (HES) framework, we derive neural scaling laws from geometric first principle...

---

### 5. LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression

**Authors:** Shang Wang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32834v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32834v1)

**Summary:** Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped...

---

### 6. Efficient-Coding-Inspired Regularization Improves Domain-Incremental Learning in Small Networks

**Authors:** Romina Aalishah, Arman Hatami, Gaia Tavoni, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32833v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32833v1)

**Summary:** Humans and animals continually learn new tasks and stimuli, but artificial neural networks often struggle to do so without disrupting prior knowledge. A successful continual learning (CL) approach must preserve what has already been learned while using its representational capacity efficiently enough to support future learning. Inspired by efficient coding in information theory and sensory neuroscience, which proposes that neural systems balance response diversity against metabolic cost, we intr...

---

### 7. Learning Recurrent Dynamics with Training-Time Memory Kernel Attention

**Authors:** Sungwoo Goo, Hwi-yeol Yun, Sangkeun Jung

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32150v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32150v1)

**Summary:** In a delta-rule memory, updating one key can erase information stored under another. We introduce memory kernel attention (MKA) to help recurrent networks learn to protect earlier writes during repeated edits. In the top recurrent layer of a Gated DeltaNet variant, MKA attends separately to past write keys and values. The retrieved vectors make bounded corrections to the current write, changing both what the layer erases and what it stores. We anneal the correction strength to zero and train for...

---

### 8. Memory and Recall of Color Images Using Neural Networks-2 - On the Recall of Learned and Memorized Images with Missing Parts Using a Cue-Ball Model -

**Authors:** Hiroshi Inazawa

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31880v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31880v1)

**Summary:** This paper is a follow up to our previous study on image learning and recall using the Cue Ball-Recall Net system, reported in Memory and Recall of Color Images Using Neural Networks-1. In previous paper, color images of various sizes were used to learn and to memorize to the Cue Ball-Recall Net system, the study then examined whether the system could correctly recall these images when they were presented again. In the study, we reported the recall of images in their complete form, with no missi...

---

### 9. Enhanced-Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) With Self-Adaptive Threshold for MPPT Control System

**Authors:** Floyd L. Mabiala, Atanda Raji, Mohamed T. E. Kahn, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31728v1)

**Summary:** This paper presents an Enhanced Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) for maximum power point tracking (MPPT) in variable-speed permanent magnet synchronous generator (PMSG)-based wind energy conversion systems under deterministic, gust, and stochastic wind conditions. The proposed framework addresses key limitations of standard DENFIS through three structural enhancements: a self-adaptive thresholding mechanism to regulate fuzzy-rule evolution, a pre-initialized rule base to ...

---

### 10. Life in Higher Dimensions

**Authors:** Adidev Jhunjhunwala, Jiong Lin, Judah Goldfeder, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29177v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29177v1)

**Summary:** Every living thing we know, and every body evolved in a simulated physical world, has existed in three dimensions or fewer. Which number evolution itself favours has never been tested. Here we present a physics simulator in which the number of spatial dimensions is a parameter, and use it to co-evolve the bodies and brains of soft organisms in two to five dimensions. Each added dimension opens new ways to move, such as ralking, a walk and a roll at the same time, but makes a working body harder ...

---

### 11. Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion

**Authors:** Nazanin Ahmadi Daryakenari, George Em Karniadakis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29153v1)

**Summary:** Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-prese...

---

### 12. Aligning and Folding: What Networks Do Before They Learn

**Authors:** Jingchuan Xiao, Xinyi Sui, Cihan Ruan

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28867v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28867v1)

**Summary:** Architectures are usually organized by name, which hides an elementary question: what are the reusable pieces from which they are assembled? We answer that a network is an alternation of two processes. An align exposes patterns on arbitrary supports in comparable coordinates; a fold combines responses and may identify distinctions. Convolutional networks, transformers, and state-space mixers are sub-families of this single class: residual blocks, a pre-norm transformer block, and the mixer of Ma...

---

### 13. SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

**Authors:** Zinan Liu, Zhaolin Men, Chengbo Yan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28804v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28804v1)

**Summary:** World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps. This necessitates repeated image encoding and trajectory optimization, making frequent correction computationally expensive. By contrast, biological sensorimotor control efficiently combines sensory coding with internal prediction for adaptive behavior. Inspired by this, we propose SpikeWAM, a novel spiking world-action model for efficient goal-reaching under ti...

---

### 14. One prediction, many explanations: evolutionary multi-objective evidence search over discourse units for suicide-risk detection

**Authors:** Víctor Ramos-Osuna, Raúl Lara-Cabrera, Alberto Díaz-Álvarez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28504v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28504v1)

**Summary:** Detectors of suicide risk in social-media posts must justify their output with evidence that reflects what the model uses. Most explanation methods return a single fixed-size explanation and are rarely compared at equal cost with search-based alternatives. We formulate evidence extraction for an ordinal four-level risk detector as tri-objective search over elementary discourse units (EDUs), minimizing insufficiency, incomprehensiveness and size, and solve it with multi-objective evolutionary alg...

---

### 15. Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning

**Authors:** Zinan Liu, Soumyaratna Debnath, Zhaolin Men, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28168v1)

**Summary:** Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptio...

---

### 16. An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse Firing and Reduced Operator Complexity

**Authors:** Qixuan Li, Lei Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27665v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27665v1)

**Summary:** Artificial neural networks (ANNs) have achieved strong performance, but their dense multiply-and-accumulate operations, frequent memory access, and high-precision arithmetic limit efficiency on resource-constrained platforms. Spiking neural networks (SNNs) provide an event-driven alternative, and temporal coding can represent information with few spikes. However, direct training of multilayer temporal SNNs remains challenging because complex forward spike-time formulations can also complicate lo...

---

### 17. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 18. Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression

**Authors:** Jiří Kubalík, Erik Derner, Naďa Fučelová, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26359v1)

**Summary:** Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To th...

---

### 19. $h$-Adaptive Robust Variational Physics Informed Neural Networks

**Authors:** Maciej Paszyński, Olha Titova, Marcin Łoś

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26094v1)

**Summary:** Bubnov-Galerkin formulations employ mesh-based discretizations of the trial and test spaces. The quality of the solution can be improved by using the adaptive algorithm that enhances both the trial and test spaces. The Petrov-Galerkin method, on the contrary, uses different trial and test spaces, and the quality of the solution for the fixed trial space can be improved by using an adaptive algorithm on the test space. The Variational Physics-Informed Neural Networks (VPINNs) replace the trial ve...

---

### 20. Pattern Storage and Retrieval in CA3-Inspired Spiking Neural Networks at Reduced Scales

**Authors:** Ribka Tiruneh, Joseph A. Kilgore, Gina C. Adam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25084v1)

**Summary:** Understanding which features of biological neural circuits are needed for stable memory storage and pattern completion can guide the design of adaptive and energy-efficient artificial neural networks. The hippocampal CA3 region is believed to support associative memory through recurrent excitation, inhibitory regulation, and synaptic plasticity. Although full-scale CA3 models have demonstrated robust cell-assembly formation and retrieval, whether these functions persist in highly reduced network...

---

### 21. Theta: A Foundation Model of Neural Networks

**Authors:** Boris Knyazev, Urban Lutz, Damian Falk, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25075v1)

**Summary:** Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, dif...

---

### 22. Coupled Weight Decay Inflates Forgetting in Continual Learning

**Authors:** Motaz Sabri

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24452v1)

**Summary:** In PyTorch, Adam(weight_decay=$λ$) adds $λw$ to the gradient before Adam's per-parameter normalisation (coupled decay), whereas AdamW applies the decay after it. We show that in continual learning this one-argument difference changes measured forgetting by more than the gap between many methods. On 20-task Split CIFAR-100 with ResNet-18, coupled decay at $λ= 10^{-4}$ lowers final accuracy relative to AdamW by -4.2 points for experience replay and -15.9 for LwF over ten seeds. The gap survives pe...

---

### 23. Biological Realism in Spiking Neural Networks: Receptive Fields, Reward-Modulated Plasticity, and Prediction Reliability

**Authors:** Andreas Massey, Domantas Sakalys, Torbjørn Vefferstad Ness, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25274v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25274v1)

**Summary:** Spiking neural networks (SNNs) are often motivated by their biological realism, yet whether a given realistic feature improves predictive performance is usually assumed rather than tested. We test two such features, network connectivity and the learning rule, on four image datasets (MNIST, KMNIST, FMNIST, and notMNIST). For connectivity, we compare elongated, oriented receptive fields (RFs), modeled on neurons in the primary visual cortex, with random connections. In an unsupervised network that...

---

### 24. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 25. Artificial Non-Neuronal Networks (AN3)

**Authors:** Samitha Somathilaka, Sasitharan Balasubramaniam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.27568v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27568v1)

**Summary:** Artificial intelligence has largely evolved around computational architectures inspired by neuronal information processing. However, biological intelligence also emerges in organisms without nervous systems, offering alternative principles for artificial computation. This paper introduces Artificial Non-Neuronal Networks (AN3), a new AI architecture inspired by bacterial gene regulatory networks. AN3 incorporates heterogeneous computing and regulatory nodes, dynamic modulation of computational i...

---

### 26. Understanding Pareto Compliant Quality Indicators via Axiomatic Analysis

**Authors:** Maximilian T. Wittmann, Niclas Boehmer

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23361v1)

**Summary:** Quality indicators assign scores to approximations of a Pareto front and are a central tool for benchmarking and optimization in multiobjective optimization. Around a hundred indicators have been proposed in previous work, yet a structured understanding of their properties is largely missing. Following the axiomatic method, we study quality indicators satisfying three desirable properties: Pareto compliance, continuity, and additivity. Pareto compliance is a fundamental requirement from previous...

---

### 27. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 28. Incremental Search-based Test Generation for Navigation Software in Maritime Autonomous Vessels

**Authors:** Karoline Nylænder, Aitor Arrieta, Shaukat Ali, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22404v1)

**Summary:** Ensuring the reliability of navigation software in autonomous vessels (AVs) through simulation-based testing is challenging due to high simulation costs. The navigation software is often waypoint-based, where an AV follows a given set of waypoints to reach its destination safely. Generating all waypoints simultaneously (i.e., a global search approach) to test the navigation software results in a high-dimensional search space and high simulation cost, as each generated test must be evaluated by e...

---

### 29. Temporal Processing with Delays in Spiking Neural Networks for Intracortical Phoneme Decoding

**Authors:** Aleksandra Wisniewska, Jun-Young Kim, Seo-Hyun Lee, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23091v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23091v1)

**Summary:** Spiking neural networks (SNNs) have recently shown promising results for efficient intracortical phoneme decoding, with connection delays improving performance under constrained model capacity. However, the mechanisms through which these delays contribute to phoneme decoding remain unclear. In this work, we investigate how connection delays affect temporal information processing and phoneme decoding across three independent participants. We examine how much historical neural information is retai...

---

### 30. Spikemaxxing: more expression per spike at less hardware cost using learned reordering matrices

**Authors:** Sebastian Fieldhouse, Yi-Chiao Wang, Chi-Wei Kao, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21544v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21544v1)

**Summary:** Motivated by the issue of power consumption of AI algorithms in digital hardware, we propose a novel low power neural network layer, which we call LacyNet, an anagram of ``latency", that processes one-hot input and output vectors using time based encoding. LacyNet is built from lower-triangular rectangular injection matrices, and we design it to have a parallelized form that enables parallel training on GPUs as well as a causal recurrent format that can be used to run inference online in a simil...

---

### 31. OFM: A Foundation Model for Black-Box Optimization

**Authors:** Yichen Li, Zhiyao Zhang, Jian Yao, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21514v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21514v1)

**Summary:** Black-box optimization often relies on handcrafted heuristics, while learning-based optimizers seek to reduce this dependence by transferring search experience across problems. However, these optimizers fail to generalize reliably across problem classes. Improving generalization calls for broader training experience and greater model capacity, yet existing architectures constrain efficient scaling. To address this limitation, we introduce the Optimization Foundation Model (OFM), a 0.5B-parameter...

---

### 32. The power of simplicity: band power outperforms frozen EEG embeddings in a controlled temporal test

**Authors:** Marzieh Zare, Samer Zumot

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25770v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25770v1)

**Summary:** EEG foundation models often encode short windows independently. Can a readout use the resulting sequence of vectors to detect how periods of strong and weak alpha activity cluster over time? Each of 96 synthetic families contained 60 four-second EEG-like windows. We arranged the same windows in five orders using a Hurst parameter $H$ to control alpha-amplitude persistence. REVE, LaBraM and CBraMod encoded each window independently. An external regression predicted $H$ from lag statistics of the ...

---

### 33. Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner

**Authors:** Felix Köster

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21265v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21265v1)

**Summary:** Reservoir computing trains only a linear readout on a fixed random recurrent network and has mostly been studied on time-series prediction. Here we ask whether this minimal scheme can control an agent in a real video game. A frozen echo state network of 3000 leaky neurons with local input weights and a broad range of time scales receives a tile map of the player's surroundings, read from the working memory of the Super Nintendo game Super Mario World running in an emulator. Only the 3001 x 8 wei...

---

### 34. Reservoir Computing with Circulant Matrices

**Authors:** Kenny Schlegel, Jari Beysen, E. Paxon Frady, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21242v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21242v1)

**Summary:** Randomized recurrent neural networks can provide intelligent systems with a reservoir through which short-term memories can be stored and retrieved. Typically, these networks rely on unstructured random recurrent connectivity, and theoretical analysis illustrates that such connectivity creates nearly orthogonal coding slots for each sample of a streaming input. Random recurrent matrices provide limited control to tune reservoir states to match the frequencies of input signals of interest. Throug...

---

### 35. Learning While Searching: Optimizer-Agnostic Online Surrogates for Expensive Multi-Objective Optimization

**Authors:** Omer F. Erdem, Majdi I. Radaideh

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21237v1)

**Summary:** Population-based optimizers can trace Pareto fronts of engineering designs without gradients, but they typically require thousands of fitness evaluations, prohibitive when each is a high-fidelity simulation. We propose the Optimization Framework with Guiding Surrogates (OFGS), an online surrogate-assisted framework compatible with any population-based optimizer without modifying its operators. OFGS trains a neural-network surrogate fully online without pre-training and evaluates part of the popu...

---

### 36. A Balanced Cross-Family Benchmark for Algorithm Selection in Continuous Optimization

**Authors:** Martin van der Schelling, Deepesh Toshniwal, Miguel A. Bessa

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21132v1)

**Summary:** Algorithm selection maps each optimization problem to the optimizer expected to perform best on it. For this mapping to generalize, a selector must be trained on a diverse set of landscape characteristics, but standard benchmark suites are not suited for this task: on many problems the optimizers perform alike, wins are concentrated among a few methods, and none of the suites matches the dimensionality of the design and model-training problems that originally motivate algorithm selection. To add...

---

### 37. What Makes a Good Activation Function for Continual Learning?

**Authors:** Etienne Künzel, Achref Jaziri, Visvanathan Ramesh

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20868v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20868v1)

**Summary:** Continual learning requires neural networks to learn new tasks without catastrophically forgetting previously acquired knowledge. Recent studies show that activation functions (AFs) can help preserve plasticity; however, plasticity alone does not prevent previously acquired knowledge from being overwritten. In this work, we show that AFs can intrinsically regulate both stability and plasticity to some extent. We discuss three desirable properties of activation functions and examine how they shap...

---

### 38. Confidence-Guided Candidate Elimination and Cross-Stage Dense Routing for Convolutional Differentiable Logic Networks

**Authors:** Pei Pan, Jianhang Zhou, Xiupeng Shi, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20729v1)

**Summary:** Differentiable logic gate networks (DLGNs) directly learn Boolean circuits, making them attractive for resource-constrained edge inference. However, the residual initialization used to train deep convolutional DLGNs can strongly dominate the resulting architecture. We observe that 82.67% of the discretized gates remain the initialized identity operation after training, revealing insufficient architectural adaptation. To address this issue, we propose CLEAR (Confidence-guided Logic candidate Elim...

---

### 39. Scalable Environment for Parallel Population-Based Optimization

**Authors:** Borko Bošković, Blaž Pšeničnik, Jan Popič, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20673v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20673v1)

**Summary:** We present a scalable programming environment for parallel population-based single-objective optimization. The environment enables developers to transform sequential solvers into parallel implementations with minimal code modifications or develop new parallel solvers from scratch. It combines coarse-grained parallelism across CPU threads and distributed processes with fine-grained GPU acceleration for asynchronous evaluation of candidate solutions. The population is partitioned into subpopulatio...

---

### 40. Periodic Refresh of Direct Feedback in Dense Neural Networks

**Authors:** Xingcheng Fu, Xianjun Chen, Zhihao Li

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20498v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20498v1)

**Summary:** How often should a dense network recompute the map from its output error to each hidden layer? DenseLocalNetwork periodically constructs these maps from the current weights and the mean activation derivatives of a minibatch. Between refreshes, every hidden layer projects the same output residual through its cached map. We separate the errors due to sharing a map across examples, reusing it over time, and normalizing it. For one hidden layer, refreshing an unnormalized map at every step exactly r...

---

### 41. MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models

**Authors:** Dengzhe Hou, Kazunori D Yamada

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20369v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20369v1)

**Summary:** Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture baselines solved none of the 11 architecture and joint tasks, while coding agents...

---

### 42. Exact Quotients of Evolutionary Search under Selection and Mutation

**Authors:** Dominic A. Wilson

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.20140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20140v1)

**Summary:** An evolutionary algorithm on bit strings is a Markov process on a huge state space, but sometimes the genotypes can be grouped into blocks whose totals evolve on their own, exactly. For binary tournament selection followed by any invertible mutation operator, on one-to-one fitness, we prove that a partition gives such an exact reduction if and only if it is compatible with mutation and every block holds an unbroken run of fitness ranks. For bitwise mutation at rates other than 0, 1/2 and 1, comp...

---

### 43. Diagnosing Outer Step Computation in Tiny Recursive Models

**Authors:** Christopher Banner, Yousef Nijim

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.19236v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19236v1)

**Summary:** Final accuracy and the step at which an answer first appears do not establish how a recurrent model computed it. We train Tiny Recursive Model (TRM) variants to compose four random permutations with all input maps visible, then exchange their carried prediction and latent states between inputs. Evaluation uses a held-out test set that training never touched, with 20 donors per recipient and bootstrap intervals. In a post-normalization, detached-training fit, replacing both states immediately bef...

---

### 44. Spike-driven Drifting Model for Image Generation

**Authors:** Wenjie Wei, Zijian Zhou, Yu Liang, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.19206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19206v1)

**Summary:** Spiking neural networks (SNNs) offer a promising paradigm for energy-efficient image generation through binary spikes and event-driven computation. Recent studies have advanced SNNs' generative capabilities through diffusion modeling. However, these models rely on iterative denoising, with each iteration requiring a full network evaluation over multiple internal spiking time steps. This repeated computation incurs substantial inference costs. In this paper, we propose Spike-Drift, the first spik...

---

### 45. How much ground truth does a zero-cost proxy need? A benchmark and specialization study for speech architectures

**Authors:** Naeem Shahabi Sani, Ferial Najiantabriz, Shayan Shafaei, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.19202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19202v1)

**Summary:** Zero-cost proxies rank untrained networks from a single forward/backward pass. But automatic proxy design has been studied primarily in vision. We introduce SC-ZCP-Bench, a keyword-spotting proxy-evaluation benchmark with 1{,}000 trained DS-CNN- and TC-ResNet-style architectures and three seeds per evaluation architecture. We report what is, to our knowledge, the first test-retest noise ceiling for a speech NAS resource ($ρ=0.953$ \ci{0.922}{0.972} on the TC-ResNet-style family). We ask how much...

---

### 46. GAMBIT: Co-evolutionary Multi-turn Red Teaming of Large Language Models against a Utility-Gated Adaptive Defender

**Authors:** Abrar Alotaibi, Moataz Ahmed

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.19199v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19199v1)

**Summary:** Red teaming usually fixes the defense, and defense evaluation the attacks; in GAMBIT a multi-turn attacker and an operator-level defender co-evolve against a served model. The attacker evolves structured conversation plans under a fail-closed two-judge reward; the defender edits the system prompt or adds a mechanism around the model, within a benign-utility budget. Attacks are scored after the search by the benchmark's own classifier, outside the search's reward (the benchmark rate), and admitte...

---

### 47. Evolutionary algorithms for the optimization of irrigation systems

**Authors:** Nicolás Buero, Joaquin Tomás, Diego Rossit, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17728v1)

**Summary:** This article presents a method based on evolutionary algorithms to optimize an automated irrigation system that accounts for multiple factors relevant to efficient water management. The proposed solution models various types of sprinklers and adapts to parameters such as soil absorption capacity and the specific water requirements of each crop. Using a vector representation to determine sprinkler positions and operating times, the method aims to reduce both over- and under-irrigation. System per...

---

### 48. Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse

**Authors:** Yulun Zhang, Ren-jian Wang, Zixiang Jiang, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17322v1)

**Summary:** We study the problem of multi-objective layout optimization for automated warehouses, where hundreds to thousands of robots are coordinated to transport packages from one location to another. Previous works have attempted to optimize the system throughput of warehouses by optimizing their layout (e.g., the physical locations of the storage shelves) while assuming a fixed storage capacity (i.e., the number of storage shelves). However, in practice, storage capacity also significantly affects the ...

---

### 49. T-HetTransformer: Continuous-Time Dynamic Heterogeneous Graph Learning for Early Misinformation Identification

**Authors:** Sivaprakash Kumma Mani, Meenakshi M

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17165v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17165v1)

**Summary:** The rapid proliferation of fake news on social media platforms presents significant challenges to public trust, political stability, and social cohesion. Recent advancements in fake news detection leverage Heterogeneous Graph Neural Networks (HGNNs) and Transformer-based models to capture multi-modal entity content and complex social interaction topologies. However, existing static heterogeneous architectures assume complete propagation cascades aggregated over extended time windows, rendering t...

---

### 50. An amodal code for occluded objects emerges in primate visual cortex

**Authors:** Wenxuan Guo, Matthew Ainsworth, Tim C. Kietzmann, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17160v1)

**Summary:** Objects in natural scenes are often partially occluded by other objects, yet primates recognize them readily and perceive them as complete. How the neural population codes for occluded objects evolve across processing stages and over time remains unclear. Here we recorded neural populations in macaque V4 and two posterior inferotemporal populations (TEO1 and TEO2) while monkeys viewed pairs of objects with one partially occluding the other. Front-object decoding was more accurate and generally m...

---

## q-bio.NC

**50 papers**

### 1. A Lumped-Element Middle-Ear and Cochlear Model of Middle-Ear Muscle Reflex Dynamics

**Authors:** Morgan Thienpont, F. Deloche, P. Devolder, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34580v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34580v1)

**Summary:** The middle-ear muscle reflex (MEMR) contributes to auditory processing and protection, yet its mechanics, dynamics, and impairments remain incompletely understood. To close the gap between MEMR observations and its generators, this study presents an integrated computational framework that extends a one-dimensional transmission-line model of the cochlear mechanics and auditory nerve with a lumped-element middle-ear model to simulate and investigate MEMR dynamics. The MEMR-induced change in stapes...

---

### 2. Universal Brain Model: scaling a single architecture across recording devices

**Authors:** Hubert Banville, Stéphane d'Ascoli, Simon Dahan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34411v1)

**Summary:** Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), f...

---

### 3. Neuroforecasting Advertising Liking with Predicted Brain Responses

**Authors:** Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34332v1)

**Summary:** Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we f...

---

### 4. A generalisable foundation model of human electrophysiology with a shared cortical representation

**Authors:** Qinfan Xiao, Zheqi Yuan, Jimin Zhuang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34320v1)

**Summary:** Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse subjects, devices and moda...

---

### 5. Space, time, energy, and data: A multi-resource cost framework for neural computation

**Authors:** Eivinas Butkus, Jascha Achterberg, Vijay Balasubramanian, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33923v1)

**Summary:** Intelligence can be defined as the ability to achieve goals with limited and costly resources. There are four broad categories of computational resources: space, time, energy, and data. Understanding how limited resources shape natural intelligence is key to explaining brain computation. Understanding how brains achieve so much with so little would also help us build more efficient AI. Cognitive computational neuroscience has typically optimized neural network models according to task performanc...

---

### 6. Diagnosing mean-field reductions of spiking networks with machine learning: from single-neuron fits to network forecasts

**Authors:** Yannaël Bossard, Axel Even, Hugo M. Martin, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33347v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33347v1)

**Summary:** A transfer function that predicts single-neuron firing more accurately can give a worse forecast of population activity. We traced this reversal by replacing parts of a first-order mean field with small neural networks and testing four-second forecasts of excitatory and inhibitory firing rates and mean adaptation in a recurrent network of adaptive exponential integrate-and-fire neurons. At matched mean input rates, isolated excitatory neurons fired more slowly when we replayed recorded synaptic ...

---

### 7. A DNA rhapsody on data storage and processing

**Authors:** Peter R. Cook

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32142v1)

**Summary:** I compare information processing in DNA and computers. The potential coding capacity of our reference genome is arguably beyond the limit of everyday comprehension as it is just one of many billions of possible sequences. DNA can store thousands of more bytes per gram than silicon using a billionth of the energy, some DNA frozen two million years ago is so stable it still encodes an entire ecosystem, and our germline mutation rate is tiny. Silicon's edges are data-transfer speed and programming ...

---

### 8. Sharp stability constants of the weighted mean equation on an interval

**Authors:** Adam Y. Shavit

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31835v1)

**Summary:** In a symmetric loudness match, a listener sets one tone, played to both ears, to sound as loud as two tones split between the ears. Suppose the listener's loudness scale averages each match with a fixed ear weight $η$. Then a candidate scale that misses every match by at most $\varepsilon$ lies within $C(η)\,\varepsilon$ of some straight-line function of the listener's scale. The smallest such factor $C(η)$ is the stability constant of the weighted mean equation on a bounded interval, the range ...

---

### 9. edgeofpy: a Python toolbox for measuring the distance to criticality in brain dynamics

**Authors:** Jordan O'Byrne, Karim Jerbi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31634v1)

**Summary:** The hypothesis that the brain operates near a critical point, poised between order and disorder, has motivated many ways of measuring how close neural activity lies to such a transition. These measures come from separate traditions (neuronal avalanches, the edge of chaos, the edge of synchrony, covariance-based stability and maximum-entropy models), and each has its own software, conventions and pitfalls, which makes results hard to compare and easy to misread. Here we present edgeofpy, an open-...

---

### 10. Does Claude possess a conscious global workspace? A commentary on "Verbalizable Representations Form a Global Workspace in Language Models" (Gurnee et al., Anthropic)

**Authors:** Stanislas Dehaene, Lionel Naccache

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30393v1)

**Summary:** Inspired by the neuroscientific theory of a global neuronal workspace (GNW), Gurnee et al. report the discovery, within a band of intermediate layers of a large language model, of a reportable subframe called "J-space" with several points of close similarity to the human GNW. We describe those parallels, discuss their limits, and propose several additional tests inspired by cognitive neuroscience findings. We close by stressing that, although the machine approximates the functional architecture ...

---

### 11. Data-Enabled Local Reach-Avoid Control Near Saddle Equilibria with a Neuronal Interpretation

**Authors:** Ábel Ságodi, Joshua L. Pughe-Sanford, Xuehao Ding, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.29830v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29830v1)

**Summary:** Control is often most valuable precisely where autonomous dynamics are most fragile, and neighborhoods of saddle equilibria provide a canonical local setting in which small perturbations can redirect trajectories toward qualitatively different futures. We study a local stochastic reach-avoid control problem near a saddle equilibrium with a single unstable mode. The objective is to steer trajectories toward a desired region along the unstable coordinate while avoiding escape to the opposite side ...

---

### 12. Across-Brain Rhythms

**Authors:** Nicolás Hinrichs, Merle Fairhurst, Benjamin Rieger, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29661v1)

**Summary:** Neural oscillations are usually studied within single brains, yet human behaviour unfolds between them. Hyperscanning shows that partners converge and diverge in language, movement, physiology and neural activity, but its inter-brain synchrony is measured in 27 ways across 215 studies and can arise from shared input or similar behaviour alone. A single synchrony value says little about where partners are coupled or how. We argue that partners can converge at one level, neural, autonomic, behavio...

---

### 13. Which Stimuli to Scan? Small Image-Set Selection for Image-to-fmri Encoder Training

**Authors:** Navve Wasserman, Roman Beliy, Alex Nguyen, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29576v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29576v1)

**Summary:** Functional MRI (fMRI) offers a powerful way to study human visual perception. Recently, Image-to-fMRI encoders trained on hundreds of participant-specific image--fMRI pairs were shown to accurately predict the participant's fMRI response to new images. However, collecting such extensive training data is often infeasible due to high scanning costs and the limited availability of participants. Achieving higher accuracy with smaller training sets would substantially broaden the applicability of the...

---

### 14. Intracranial recordings from different subjects as a geometry prior for reading natural sounds from human fMRI

**Authors:** Omer Shalev, Yuval Tamir

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28496v1)

**Summary:** Intracranial recordings resolve neural populations that functional MRI blurs, but they come from few patients with sparse electrode coverage. Here, we ask whether a description of natural sounds taken from electrocorticography (ECoG) in one group of people helps to read the same sounds from fMRI in another. We used public data: 15 response components from 272 electrodes in 15 patients, and the fMRI responses of 10 volunteers to the same 165 sounds. Every test was scored on sounds left out of fit...

---

### 15. Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**Authors:** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28320v1)

**Summary:** Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...

---

### 16. Heterogeneous Delays Bias Bump Stability While Preserving a Continuous Attractor

**Authors:** Noah Parks, Zachary P. Kilpatrick

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27747v1)

**Summary:** Propagation delays arise in neural circuits from the finite speed of membrane and synaptic signaling. Circuit models typically take delays to be uniform or to depend on the distance between neurons, which preserves translation symmetry. However, the heterogeneous topography of neural architecture may impose more intricate propagation delay relationships. We study a neural field whose coupling delay depends on the positions of both presynaptic and postsynaptic neurons, and we ask how this heterog...

---

### 17. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 18. Are we aligned yet?

**Authors:** Shiyun Dong, Minh Vu Pham, Jie Mei

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27075v1)

**Summary:** Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...

---

### 19. Human brain maps shape psychological response profiles in LLMs

**Authors:** Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26929v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26929v1)

**Summary:** Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...

---

### 20. Learning to forecast time series independently of the observer

**Authors:** Divyansh Gupta, Robert L. Peach, Adam Gosztolai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26736v1)

**Summary:** Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an under...

---

### 21. When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory

**Authors:** José R. Portillo, Fernando Soler-Toscano

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26452v1)

**Summary:** Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems...

---

### 22. Spike Train Spotting: a novel method to infer synaptic connectivity in brain organoids

**Authors:** Gregorio Rebecchi, Moses Mugonza, Gilles Scarella, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26256v1)

**Summary:** Background Inferring synaptic connectivity from extracellular spike train recordings is a challenge in neuroscience, with direct implications for understanding how neural circuits learn, adapt, evolve. High-density microelectrode arrays (HD-MEAs) now enable to record hundreds to thousands of neurons simultaneously, yet the problem of reliably reconstructing the underlying connectivity from such data remains open New method We develop a new connectivity inference method based on Hawkes processes ...

---

### 23. ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**Authors:** Jun Ye, Yuting Li

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25973v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25973v1)

**Summary:** Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer,...

---

### 24. Few-Shot Cross-Day Neural Decoding of Attempted Handwriting

**Authors:** Yue Chen, Menghan Li, Tatsuo S. Okubo

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25948v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25948v1)

**Summary:** Intracortical brain-computer interfaces (iBCIs) can restore movement and communication, but neural drift can degrade performance across recording sessions and make frequent recalibration burdensome. Conventional approaches jointly train a shared decoder with session-specific input layers, but their effectiveness when only limited calibration data are available for a new session remains unclear. Here, we compare conventional joint training using session-specific input-layer parameters against a t...

---

### 25. An information budget for neural decoding

**Authors:** Michael X Cohen

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25541v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25541v1)

**Summary:** Decoding accuracy is used as evidence for neural representations, as the objective of brain-computer interfaces, and as the premise of neural-data regulation, yet it confounds how much information a recording contains with how well a decoder extracts it. We present a decoding information budget that follows an explicit neural code from spikes to electrodes, and computes the information available to an ideal observer at each stage. The budget separates the losses due to the physics of the measure...

---

### 26. A foundation model of visual brain activity across modalities and species

**Authors:** Dongyang Li, Fan Ye, Liyuan Wang, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24909v1)

**Summary:** Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potential...

---

### 27. How recurrent networks learn from many patterns: a forward-backward dynamical mean-field theory

**Authors:** Mauricio Diaz-Ortiz, Christian Keup, Pietro Rotondo, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24853v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24853v1)

**Summary:** Recurrent networks learn by reshaping the weights that govern their dynamics, and how they do so, when the number of training patterns is comparable to the number of neurons, has remained beyond the reach of existing theories. In this work, we develop a dynamical mean-field theory of Bayesian learning in this regime. For linear networks trained on sequences of T steps, learning is described by a single T x T matrix, the covariance of the readout weights carried backward through the dynamics, who...

---

### 28. Neural Decoding for Brain-Machine Interfaces: A Review and Roadmap via the Lens of Signal Separation

**Authors:** Yangang Li, Yueming Wang

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24729v1)

**Summary:** Neural decoding for intracortical brain-machine interfaces (BMIs) faces two persistent challenges: achieving high within-domain accuracy and maintaining cross-domain robustness. Substantial trial-to-trial variability and limited understanding of complex neural structures and their behavioral roles complicate decoder design, while cross-session nonstationarity undermines robustness. We classify and analyze existing decoders through two complementary lenses: neural signal separation and the model-...

---

### 29. Developmental Reorganization of Neuronal Activity from One-Mode to Many-Mode Criticality

**Authors:** Gustavo Menesse, Joaquín J. Torres, Enrique G. Toribio, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24200v1)

**Summary:** In the developing brain, spontaneous activity guides circuit formation, with highly synchronized bursts progressively giving way to weakly correlated, sparse activity as inhibition matures. How this transition reshapes the collective and informational organization of neural activity beyond the reduction in mean pairwise correlations, and which circuit changes underlie it, remain unclear. Combining longitudinal two-photon calcium imaging of developing mouse somatosensory cortex, adult recordings ...

---

### 30. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 31. Subgroup Specific Explainable Multimodal AI for Precision Diagnosis of Mild Cognitive Impairment in Alzheimer's Disease and Related Dementias

**Authors:** Selva Kumar Maran, Anirudh Sowrirajan, Nagaraj D Halemani, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25772v1)

**Summary:** Alzheimer's disease (AD) is a multifactorial and heterogeneous neurodegenerative disorder for which early, accurate diagnosis remains a major clinical challenge. Existing artificial intelligence (AI) studies aimed at differentiating mild cognitive impairment (MCI) individuals from those of cognitively normal (CN), report considerable variability in diagnostic accuracy. In this study, we developed an interpretable deep learning framework that integrates multimodal data from the Alzheimer's Diseas...

---

### 32. A simple origin for diverse scaling laws in neural activity

**Authors:** Benyuan Liu, Eslam Abdelaleem, Audrey Sederberg

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.23510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23510v1)

**Summary:** Scale-free patterns across neural populations are observed throughout the brain, with a zoology of scaling exponents reported across brain regions, species, and experimental conditions. Why these differences arise is not known. Scaling has been reproduced by networks tuned to criticality and by models in which neurons are coupled to a few latent inputs. We ask how each accounts for differences in exponents and explains empirical observations better. In a locally interacting network tuned to crit...

---

### 33. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 34. The brain learns building topology before it knows the building

**Authors:** Mohammad R. Dastmalchi, Amir Goli, Christopher W. Lynn, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23308v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23308v1)

**Summary:** People who live and work in a building come to know its layout implicitly, often before they can describe it. We tested whether this implicit knowledge depends jointly on the building's topology and on whether room contents follow a topology-aligned rule. Thirty-five adults navigated an eight-room virtual building extinguishing fires; the extinguisher was placed by a wing-contingent rule (Structured) or randomly per room (Unstructured). Structured participants extracted an abstract wing-level re...

---

### 35. The AKT1-MMP9 self-reinforcing pathological loop in neurological Long COVID

**Authors:** Suvojit Hazra, Nilkanta Chakrabarti

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23153v1)

**Summary:** Long COVID (LC) is a multisystem syndrome characterized by persistent fatigue, neurocognitive dysfunction and neurovascular changes following SARS-CoV-2 infection, yet its precise molecular mechanisms remain unclear. This review proposes a literature-derived reciprocal AKT1-MMP9 network wherein intracellular AKT1 functions as a central signaling hub and extracellular MMP9 as its principal proteolytic effector. This network may integrate four interconnected pathological processes, viz. neuroinfla...

---

### 36. Complex systems approaches to brain dynamics: from synchronisation to population models

**Authors:** Raffaella Burioni, Lucilla de Arcangelis, Duccio Fanelli

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22750v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22750v1)

**Summary:** The brain is a paradigmatic example of a complex system: cognitive functions emerge from the collective activity of billions of interacting neurons, organised over a wide range of spatial and temporal scales. Understanding how macroscopic dynamical patterns arise from simple microscopic rules is a central challenge, to which statistical physics and complex systems theory can contribute in an essential way. In this review we illustrate this perspective by discussing complementary approaches to th...

---

### 37. Resting-State NMF Suppression for Unsupervised Eigenvector-based MI Onset Detection in EEG

**Authors:** Aadhar Gupta, Jyoti Maheshwari, Tapan K. Gandhi

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22359v1)

**Summary:** Asynchronous brain-controlled prostheses require continuous detection of motor-intention onset rather than retrospective trial-wise classification. Invariant-subspace principal angle (PA) tracking detects such EEG transitions but is masked by persistent resting-state activity. A subject-specific Non-Negative Matrix Factorization (NMF) basis learned from resting EEG estimates this background. Subtracting it from event-related epochs before PA analysis highlights subtle task-relevant patterns. Acr...

---

### 38. GLIMPSE: Representations of gaze and pupil size for decoding and predicting behaviour and individual differences

**Authors:** Roy Urbach, Roy Segal, Tomer Fekete

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22218v2) | 📄 [PDF](https://arxiv.org/pdf/2612.22218v2)

**Summary:** Eye movements and pupil size reflect tasks, behaviour and individual characteristics. We examine these overlapping influences using GLIMPSE, a self-supervised encoder combining masked reconstruction and latent prediction, in a proprietary cohort of 21,160 quality-filtered recordings from 4,886 participants. GLIMPSE identifies tasks and stages and decodes individual responses. Most notably, a single pre-task ocular recording predicts aggregated performance across a participant's tasks and session...

---

### 39. How learning shapes connectivity in low-rank recurrent neural networks

**Authors:** Lars Schutzeichel, David Dahmen, David G. Clark, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21961v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21961v1)

**Summary:** As biological and artificial networks learn tasks, their connectivity and activity acquire structure. What does this structure look like? We develop a Bayesian theory of learning in low-rank recurrent networks, whose dynamics are described by a few collective variables. For large networks, we derive the distribution of learned connectivity weights in closed form, self-consistently with these dynamics. As task pressure grows, the connectivity distribution develops correlations at a first-order tr...

---

### 40. Aphasia-informed lesions and relearning in large language models

**Authors:** Qimiao Gao, Zhiyu Fan, Zaizhu Han, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21873v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21873v1)

**Summary:** Language can recover after brain injury even when damage persists, but the mechanisms supporting recovery are difficult to isolate. We developed a patient-informed computational framework to investigate language impairment and relearning in large language models. Adaptation to picture descriptions from people with Broca's and Wernicke's aphasia revealed distinct patterns across three architectures, with changes concentrated in earlier versus later decoder layers. Targeted perturbations of decode...

---

### 41. Umzeit II: The REM Attention Reset

**Authors:** Jamshid Ghajar

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21279v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21279v1)

**Summary:** It is postulated that phasic rapid eye movement (REM) sleep recalibrates the timing of a closed visual sensorimotor loop, and that this nightly recalibration restores the precision of attention and also produces dream content. The Reset circuit runs from the superior colliculus through pontine relays, including the nucleus reticularis tegmenti pontis, to cerebellar granule cells and Purkinje cells in oculomotor territories, and from the deep cerebellar nuclei back to the superior colliculus. Out...

---

### 42. Collective Field Theory of Neural Systems. II. From Collective Order to the Emergence of Cognitive Phenomena

**Authors:** Byung Gyu Chae

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21262v1)

**Summary:** Sensory perception is among the most elementary cognitive phenomena exhibited by biological neural systems, yet the physical nature of cognition remains unresolved. Here we propose that cognitivity is an emergent collective physical property of interacting neural systems. While Part I established a microscopic framework for the emergence and memory-dressed dynamics of collective neural order, the present work investigates how cognitive phenomena are manifested within the collectively organized n...

---

### 43. Human Gaze Reveals Task-Dependent Alignment Between Vision Model Depth and Human Visual Cortex

**Authors:** Zihuan Zhang, Zehao Wen, Tianmin Shu, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21046v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21046v1)

**Summary:** Shaped by survival pressures, human visual attention allocates limited resources to behaviorally relevant information, guiding adaptive artificial vision. Do vision models encode human-like saliency patterns? Where fixation-relevant information becomes accessible within models and how it relates to human visual cortex remain unclear. We introduce a unified framework measuring fixation and cortical predictivity through separate linear readouts of the same frozen representations. We evaluate four ...

---

### 44. Dynamics of spatially-embedded neuronal networks with distant-dependent synaptic delays

**Authors:** Cristina Masoller, Jordi Soriano, Bruno R. R. Boaretto

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20865v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20865v1)

**Summary:** Understanding the role of synaptic delays and spatial embedding in the dynamics of neural networks is crucial for advancing neuroscience applications. Here, we study how transmission delays and connectivity are linked by the geometry of a neuronal culture. We model a two-dimensional network of Hodgkin-Huxley neurons to represent the spatially embedded planar geometry of an in vitro culture. We find that the collective dynamics depends on the synaptic coupling strength, the spatial extent of the ...

---

### 45. Decoding of visual image categories with time-domain fNIRS

**Authors:** Gao Wang, Yingying Huang, Oliver D. Neill, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20661v1)

**Summary:** Decoding what a person sees from their brain activity is well established with functional magnetic resonance imaging, but is confined to dedicated imaging facilities. Practical brain-computer interfaces need the same brain-reading capability from sensors that can be worn in everyday settings, where decoding visual content remains largely unexplored. Here we show that a wearable, high-density time-domain functional near-infrared spectroscopy headset records brain responses that distinguish which ...

---

### 46. Turning AI success on human benchmarks into cognitive discovery

**Authors:** Vanessa Hadid, Antoine Bellemare-Pépin, Thomas L. Griffiths, et al.

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.19611v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19611v1)

**Summary:** AI systems are increasingly succeeding on tests of mathematics, reasoning and creativity, while the urgent need to understand their behaviour is driving advances in mechanistic interpretability. This convergence creates an opportunity for behavioural science and cognitive neuroscience. A high score records an outcome, but does not by itself reveal the process that generated it, as identical solutions may arise through different routes. We argue that by combining tools for probing model computati...

---

### 47. jamica: A JAX-Based Implementation of Adaptive Mixture ICA with an MNE-Python Interface

**Authors:** Sina Esmaeili, Hamza Abdelhedi, Yorguin-Jose Mantilla-Ramos, et al.

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.19610v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19610v1)

**Summary:** Independent component analysis (ICA) is widely used in electroencephalography (EEG). Adaptive Mixture ICA (AMICA) learns the probability distribution of each source and can fit multiple ICA models, but is computationally demanding. We introduce jamica, an open-source Python implementation of AMICA for CPUs and GPUs that integrates with MNE-Python. Single-model fits closely matched reference Fortran AMICA. In simulated EEG without noise, jamica, Picard, extended Infomax, and FastICA all recovered...

---

### 48. About a third of the disagreement in odor descriptions is stable and personal

**Authors:** Annelise Saive

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18190v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18190v1)

**Summary:** Odor perception is often studied through the use of descriptors, yet people describe the same odor differently. Whether this disagreement is noise around a shared percept or a stable property of each person bears on how perception maps onto language and what averaged odor spaces represent. We reanalyzed two public datasets in which people marked which listed descriptors fit each odor: in the DREAM dataset, 49 participants described several hundred molecules at two concentrations, some twice; in ...

---

### 49. Corticospinal excitability is associated with plasma Alzheimer's disease biomarkers in cognitively unimpaired elderly

**Authors:** Giacomo Bertazzoli, Brice Passera, Julia H. Cho, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18114v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18114v1)

**Summary:** Symptomatic Alzheimer's disease (AD) is associated with cortical hyperexcitability, likely reflecting neuronal dysfunction. It is not known how early these alterations emerge. We tested whether transcranial magnetic stimulation (TMS) measures of corticospinal excitability are associated with plasma AD biomarkers in cognitively unimpaired older adults. We recruited 59 adults aged 55 and older and related plasma biomarkers (A$β$42/A$β$40, %p-tau181, %p-tau217) to TMS measures of cortical excitabil...

---

### 50. Distal relocation of the axon initial segment enhances neuronal excitability while suppressing network synchrony

**Authors:** Kousuke Nishimoto, Hiroaki Ito, Hiroyuki Kitahata, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18002v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18002v1)

**Summary:** The axon initial segment (AIS) is a specialized axonal compartment where action potentials are initiated. Experimental studies have revealed that activity-dependent plasticity of the AIS contributes to the homeostatic regulation of neuronal excitability. However, increased excitability at the single-cell level promotes excessive network synchrony, leading to pathological seizure activity. How cellular excitability can be restored without excessive network synchrony remains unclear. Here, we show...

---

## stat.ML

**50 papers**

### 1. Simultaneous Estimation and Uncertainty Quantification for Physics-Constrained Machine Learning using Variational Inference

**Authors:** Angan Mukherjee, Victor M. Zavala

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35431v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35431v1)

**Summary:** Physics-constrained machine learning (PCML) models embed physical knowledge into machine learning models to improve data efficiency, generalizability, and consistency. Quantifying the uncertainty of these models is critical for control, experimental design, and process design, but is challenging because such models embed neural networks (NNs) within complex physical structures. We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters an...

---

### 2. The Dimension-Free Query Complexity of Exact Gaussian Tilting

**Authors:** Roi Vence-Nogueira

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35381v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35381v1)

**Summary:** How much more expensive is exact sampling than sampling with total variation error $0.99$? Can we sample from Gaussian tilted measures at the same cost no matter the dimension?   We prove that drawing an exact sample from the measure proportional to $e^f Dγ_d$, given only scalar evaluations of $f$, has optimal dimension-free expected query complexity $Θ(L e^{L^2/8})$ as $L\to\infty$, requiring only that $f$ be $L$-Lipschitz. The same order holds for every fixed total variation error below one. T...

---

### 3. Reinforcement Learning for Multitype Epidemic Control

**Authors:** Giacomo Iannucci, Petros Barmpounakis, Alexandros Beskos, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35298v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35298v1)

**Summary:** Pandemic preparedness requires tools for optimally deploying mitigation measures. We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of historical government responses. We combine stochastic age-structured epidemic models and country-specific contact reconstructions with sequential particle filtering and receding-horizon reinforcement learning. Intervention ...

---

### 4. Interpretable and Sparse Surrogate Biomarker Discovery

**Authors:** Maximilian Schuessler, Min Woo Sun, Jonathan Taylor, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35110v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35110v1)

**Summary:** Robust feature selection and biomarker discovery remain central challenges in statistical learning, with direct implications for reliable and interpretable prediction in biomedicine and beyond. While supervised statistical learning has primarily focused on identifying sets of optimal predictors (target features), the discovery of surrogate features, i.e., those that carry meaningful signal while being correlated with target features, remains an understudied problem. Here, we develop a post-fitti...

---

### 5. Nonparametric faithfulness violations due to cancellations of directed paths

**Authors:** Silvan Vollmer, Bruna Bazaluk, Alex Markham, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35099v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35099v1)

**Summary:** Faithfulness is a common assumption in causal discovery and is violated when there are conditional independences not implied by the graph. We study when a cancellation of a directed path from a source variable to a target variable occurs and violates faithfulness. We formalise cancellations of a directed path in nonparametric structural causal models and focus on pointwise cancellations, where varying the value of the noise at the source variable leaves the target variable unchanged. A pointwise...

---

### 6. Beyond Content and Style: Partially Preserved Factors in Self-Supervised Learning from Augmentations

**Authors:** Ciarán M. Gilligan-Lee, Beata Zjawin, Ana Belén Sainz

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34922v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34922v1)

**Summary:** Identifiability results for self-supervised learning from augmentations recover the factors that every augmentation preserves and discard the rest, but only for encoders that align augmented views perfectly. Practical objectives such as InfoNCE deliberately stop short of perfect alignment to avoid collapse, and many well-used augmentation policies preserve many factors only some of the time: SimCLR's crops move an object on some draws and not on others, and its colour jitter changes the hues on ...

---

### 7. When Should Models Adapt? Calibrated Point-wise Gains from the Flip Set

**Authors:** Linhe Zheng, Zhuolin Zhong, Ziyan Chen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34865v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34865v1)

**Summary:** Test-time adaptation (TTA) helps on average but often hurts: applied always, published TTA methods lower accuracy on up to 92% of corruption domains, and without target labels nobody can tell when. We study the deployment decision itself: should a label-free update be used on this batch, and on which points? An update changes predictions only on its flip set, where it disagrees with the deployed model; the flip set is observed, only how its flips split into corrections and errors is not. CAG-Nes...

---

### 8. Transport Map Likelihood Metamodels for Bayesian Updating under Hybrid Uncertainty

**Authors:** Jan Grashorn, Lukas Fritsch, Francesca Marsili, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34856v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34856v1)

**Summary:** Bayesian updating under hybrid uncertainties is computationally challenging when model inputs are described by probability distributions with uncertain parameters. Traditional updating approaches require numerous model evaluations in a double-loop scheme to update these distribution parameters, making them impractical for complex engineering models. We propose a transport-based likelihood metamodel that overcomes this limitation using optimal transport. The method constructs surrogate models dir...

---

### 9. Pure privacy for structured problems in polynomial time

**Authors:** Hongjie Chen, Deepak Narayanan Sridharan, David Steurer

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34609v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34609v1)

**Summary:** We study pure differentially private (DP) estimation and optimization problems with low-rank or sparse structure. Information-theoretically, the privacy cost of these problems scales with the small intrinsic dimension of the underlying structure. Existing algorithms face a tension: higher-dimensional convex relaxations enable efficient computation but incur privacy costs scaling with the larger ambient dimension, whereas working directly in the intrinsic dimension loses convexity. We resolve thi...

---

### 10. Homogeneous Autoencoders: Magnitude-Preserving Representation Learning

**Authors:** Ashley Turner

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34479v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34479v1)

**Summary:** Standard nonlinear dimension-reduction methods do not in general guarantee preservation of observation magnitude, limiting their use in magnitude-sensitive tasks such as extreme-value analysis. We introduce the Homogeneous Autoencoder (HAE), whose encoder preserves a prescribed magnitude exactly while learning a map from ambient to latent directions. The encoder is positively homogeneous, so rescaling an observation rescales its latent point by the same factor. The decoder preserves the same mag...

---

### 11. On the Long-Range Decay of RoPE Inner Products

**Authors:** Or Zilberman, Saharon Rosset

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34444v1)

**Summary:** Positional embeddings, in particular Rotary Position Embeddings (RoPE; Su et al., arXiv:2104.09864), have had a profound impact on attention mechanisms and transformer methodology. These approaches aim to integrate positional information into the attention mechanism, with one of the main goals being to facilitate long-range decay of weights, that is, to minimize the influence of remote tokens. For RoPE specifically, the long-range decay was investigated in the original manuscript, and an upper b...

---

### 12. Optimal and Dimension Free Regret For Multi-Index Bandits

**Authors:** Devdan Dey, Ved Danait, Sujoy Bhore, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34438v1)

**Summary:** We introduce online learning in the multi-index bandit setting, a semiparametric generalization of $d$-dimensional contextual bandits in which the expected reward is an unknown multivariate function of $r\ll d$ unknown latent projections of the context. This captures richer dependencies than single-index bandits but introduces the challenge of simultaneously recovering a latent subspace and learning an unknown multivariate reward function. We focus on monotone reward functions and develop algori...

---

### 13. Foundations and Limits of Risk Guarantees for Scenario Decisions

**Authors:** Giuseppe C. Calafiore

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34351v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34351v1)

**Summary:** In this paper, we study the risk of decisions computed from $N$ independent observations, that is, the probability that the decision rejects a fresh observation. Scenario programs, convex hulls and conformal thresholds computed on calibration data share a common structure: a small subcollection of the observations, which we call a ``boundary,'' may suffice to determine the decision, and several boundaries may determine the same decision. We consider decision rules whose families of boundaries ha...

---

### 14. Global Convergence of EM for Univariate Gaussian Mixtures with Free Weights

**Authors:** Amnon Balanov, Tamir Bendory

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34252v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34252v1)

**Summary:** Expectation-maximization (EM) for Gaussian mixtures with fixed weights can converge to suboptimal population local maxima, even when the components are well separated. Surprisingly, we show that treating the mixture weights as unknown, even when they are known, fundamentally changes the optimization landscape. For univariate Gaussian mixtures with known common variance, this form of overparameterization eliminates all suboptimal population local maxima, provided that the fitted model has at leas...

---

### 15. Sharp Resolution Limits for Recovering Metric Graph Topology from Diffusion Scores

**Authors:** Ziqi Zhao, Run Xu, Yu Chen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34206v1)

**Summary:** A diffusion score can achieve low average denoising error yet miss a short connector that holds a graph together. How accurately must a score be learned to preserve global topology? For regular embedded metric graphs, we characterize the critical population excess risk below which the score uniquely determines topology. Under a normalized power-law noise schedule with exponent $a \ge 0$, this threshold scales as $C_a ρ^{a+1}$ with dimension-independent constants. At feature scale $ρ$, this rate ...

---

### 16. Flow-assisted controlled transport (FACT): generative sampling with differentiable paths

**Authors:** Gert Aarts, Renzo Kapust, Jan M. Pawlowski, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34173v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34173v1)

**Summary:** We propose flow-assisted controlled transport (FACT), a learned nonequilibrium sampler moving configurations in lattice field theory along a schedule in action parameters. The path weights are differentiable in these parameters, giving derivatives of observables along the entire schedule. No pre-acquired training data are needed. Each step combines a stochastic move and a flow, which reduce different components of the weight variance and provide independent handles on the effective sample size. ...

---

### 17. Adaptive deep credible sets

**Authors:** Ilsang Ohn

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34116v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34116v1)

**Summary:** We study when credible balls of a Bayesian neural network with adaptive architecture are honest confidence sets for the regression function and shrink at the oracle rate. Honest adaptive sets exist only under a condition on the regression function, which for neural networks is hard to verify, since it needs lower bounds on the approximation errors of this function over the whole neural network sieve. We formalize a neural network version of the excessive-bias restriction, called complexity polis...

---

### 18. Unlocking Prefix Sharing in Time Series Foundation Models

**Authors:** Yunqin Zhu, Feng Qiu, Yao Xie

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34053v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34053v1)

**Summary:** Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast. Language models avoid this by reusing the key-value (KV) cache of a shared prompt, but such reuse is exact only if the representation of the history does not depend on what differs between forecasts. By tracing this dependency across 14 TSFMs, we find that causal attention is neither necessar...

---

### 19. Optimal Variance Swaps

**Authors:** Emanuele Luzzi, Paul Schneider, Rohan Sen

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33918v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33918v1)

**Summary:** This paper develops a nonparametric estimator of the generalized variance swap with maximal Sharpe ratio. A single convex contract function sets both the weights of the replicating option strip and the delta hedge in the forward, so that the data determine where variance exposure accrues. The investment problem is a projection of the unit payoff onto the closed convex cone of attainable swap payoffs. We estimate the contract function in a reproducing kernel Hilbert space and derive finite-sample...

---

### 20. Dynamic Manifold Learning

**Authors:** Ruoxu Tan, Huaqing Jin, Yiming Zang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33898v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33898v1)

**Summary:** In many applications, signals from numerous locations or channels are observed across time, frequency, or another domain, yet existing dimension reduction methods largely rely on linear structure. We introduce a novel dynamic manifold framework in which the unknown low-dimensional geometry underlying these observations varies smoothly over the functional domain. Our method combines integrated graph Laplacian energy with a fractional Sobolev smoothness penalty to obtain nonlinear functional repre...

---

### 21. Converting Neural Architectures to Clustering Algorithms

**Authors:** Alan Oursland

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33843v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33843v1)

**Summary:** Neural networks trained by gradient descent and classical clustering algorithms such as K-Means are usually treated as separate worlds: one updates weights by iterative backpropagation, while the other alternates explicit statistical updates. Yet during training, many single-layer neural networks that score inputs by distance or similarity under a soft competition loss are silently performing Expectation-Maximization (EM) via gradient descent. Calling such architectures Neural EM, we present a s...

---

### 22. Quality-Blind Detection of Settling in Agentic AI Loops

**Authors:** Shiqiang Wang, Herbert Woisetschläger

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33758v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33758v1)

**Summary:** In an agentic AI loop, a generator proposes a change, an evaluator accepts or rejects it, the accepted change is applied, and the cycle repeats. The loop usually cannot see the true quality of what it produces, so practitioners often give it a fixed budget of rounds. With this practice, the loop may continue running even after it has stopped improving, which wastes compute and may also end up with a worse quality than stopping earlier. In this paper, we propose a stopping algorithm that detects ...

---

### 23. Operator-Norm Robust LASSO: A Precise Analysis and an AMP-style Algorithm

**Authors:** Vikrant Malik, Babak Hassibi

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33678v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33678v1)

**Summary:** In sparse signal recovery, uncertainty in the sensing matrix can significantly affect the estimator, even when the measurement noise is small. An approach to alleviate this issue is robust regression, which minimizes the worst-case residual over bounded perturbations of the data matrix. In this work, we use the Convex Gaussian Min-max Theorem (CGMT) to study an operator-norm robust LASSO for sparse linear regression with adversarial uncertainty in the measurement operator. The analysis yields a ...

---

### 24. Sharp Partial Recovery Guarantees in High-Dimensional Gaussian Mixture Models with a Growing Number of Components

**Authors:** Junren Chen, Yun Yang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33677v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33677v1)

**Summary:** We study partial recovery in isotropic Gaussian mixture models with unknown, possibly unequal cluster sizes and a number of components $K$ that may grow with the sample size $n$. For a semidefinite programming (SDP) relaxation of $k$-means, we establish an instance-dependent exponential upper bound on the misclassification rate, whose exponent depends on the pairwise distances between cluster centers and the harmonic mean of the corresponding cluster sizes, accounting for uncertainty in estimati...

---

### 25. Stationary Process Scattering

**Authors:** Wojciech Czaja, Brandon Kolstoe, David Koralov

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33593v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33593v1)

**Summary:** Numerous constructions of scattering transforms, mathematical tools similar to convolutional neural networks, have been applied and studied for a wide range of data. However, in the case where the inputs are strictly stationary processes, scattering transforms which use wavelet-based convolutional filters have mainly been investigated. In this paper, we extend scattering transforms for strictly stationary processes to use more general kinds of filters and prove that these transforms exhibit prop...

---

### 26. An Extreme Learning Machine for Nonlinear Hawkes Processes

**Authors:** Jashwanth Mummalaneni, Shashi Jain

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33560v1)

**Summary:** We propose an estimator for multivariate nonlinear Hawkes processes, in which past events may excite or inhibit future ones. It keeps the flexibility of neural networks but, unlike neural temporal point process models, retains interpretable kernels and branching ratios, and it replaces nonconvex training by a convex program. The kernels and the possibly time-varying base intensities are single hidden layer networks whose hidden weights are drawn at random and frozen, as in an extreme learning ma...

---

### 27. Regularizing Improper Priors in Bayesian Inference via $K$-Fold Three-Stage Updating

**Authors:** Luai Al-Labadi, Ayman Alzaatreh

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33528v1)

**Summary:** This paper introduces a three-stage Bayesian updating framework for refining Bayesian analyses that begin with improper priors. The dataset is partitioned into $K$ equally (or nearly equally) sized folds through three systematic steps: (1) deriving interim posteriors for each fold using the improper prior, (2) updating these posteriors with $K-2$ additional folds to construct final posterior distributions, and (3) validating model performance using the remaining fold through posterior predictive...

---

### 28. On the Chambolle--Pock method for weakly convex-strongly concave problems

**Authors:** Guido Tapia-Riera, Camille Castera, Nicolas Papadakis

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33527v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33527v1)

**Summary:** In this paper, we study the Chambolle--Pock method with dual extrapolation and primal relaxation for weakly convex--strongly concave min--max problems. Using a Lyapunov analysis, we derive new conditions on the primal and dual step sizes that accommodate any nonnegative value of the extrapolation parameter. When the primal relaxation parameter is one and the primal objective is semi-algebraic, we prove that every bounded sequence of primal iterates converges to a critical point of the primal obj...

---

### 29. Fast Semi-Supervised Two-Sample Inference via Rank-Constrained Grid Convolution

**Authors:** Hengyao Xu, Tao Tan

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33525v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33525v1)

**Summary:** Semi-supervised two-sample inference uses unlabelled covariate observations to improve estimation of population comparison probabilities. Computational cost grows rapidly with sample size because semiparametric single-index estimation involves all labelled pairs and perturbation inference requires repeated model fitting. We propose rank-constrained grid convolution with linked bandwidth (RCG-LB), which exploits the additive structure of subject scores and perturbation weights together with the o...

---

### 30. Online Assortment Optimization with Exposure and Choice Effects

**Authors:** Shiwen Ye, Yuwen Wang, Junhui Wang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33434v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33434v1)

**Summary:** In online assortment selection, both displayed items and realized user choices can shape future preferences, whereas existing models typically capture at most one of these histories. We propose an exposure-choice dynamic multinomial logit (ECD-MNL) model that represents past displays and choices through linear recursions on item features coupled with parameter matrices within a fixed parameter dimension. We establish parameter identification, characterize average-reward optimality, and show that...

---

### 31. When Looping Breaks Benign Overfitting: Spectral Sharpening and Statistical Overthinking in Looped Transformers

**Authors:** Haonan Xiao, Chunlin Li

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33405v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33405v1)

**Summary:** Looped transformers reuse a single weight-tied block across loops, and running extra loops at test time often degrades accuracy beyond the trained depth, a failure usually blamed on unstable recurrent dynamics. We identify a distinct statistical cause: short multi-loop training breaks benign overfitting, so even a stable looped model overthinks as test depth grows. In looped linear in-context regression, we prove that one training loop preserves the spectral tail of the data, whereas multi-loop ...

---

### 32. Online Optimization for Randomized Network Resource Allocation with Long-Term Constraints

**Authors:** Ahmed Sid-Ali, Amirhossein Asgharnia, Ioannis Lambadaris, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33280v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33280v1)

**Summary:** This paper investigates online resource reservation in communication networks with discrete reservation decisions and unknown job requests. The objective is to minimize reservation costs while satisfying a long-term constraint on the combined job transfer and violation costs. We propose a randomized Online Lagrange Multipliers (OLM) algorithm that optimizes a probability distribution over feasible reservation actions and accommodates job transfers between servers. We establish finite-horizon hig...

---

### 33. A Stochastic Quadratic Penalty Method for Constrained Optimization

**Authors:** Frank E. Curtis, Lingjun Guo, Daniel P. Robinson

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33247v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33247v1)

**Summary:** A stochastic quadratic penalty algorithm is proposed and analyzed for solving smooth nonconvex optimization problems in which the objective function and those defining both equality and inequality constraints are defined by expectations. Only stochastic objective gradient, constraint function, and constraint Jacobian estimates are assumed to be available. The algorithm has a single-loop structure, requires only one sample for each of these estimates per iteration, and employs prescribed step-siz...

---

### 34. Beyond VC Dimension: Sequential Prediction with Abstention under Adaptive Injections

**Authors:** Ruian Zeng

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33224v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33224v1)

**Summary:** We study realizable sequential binary prediction in which an adversary injects arbitrary corrupted instances into independent draws from an unknown distribution $μ$. At each round, the learner outputs a binary label or abstains, paying unit cost for every mistake and unit cost for abstaining on clean draws. Against oblivious adversaries, finite VC dimension suffices for sublinear error, while existing guarantees against adaptive adversaries require auxiliary structural assumptions. Resolving an ...

---

### 35. Transformers Are Hard for Machines, Not Only for Circuits

**Authors:** Yaohui Lin, Dimitrios Myrsiotis

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33089v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33089v1)

**Summary:** Saha, Xu, Ye, and Yu construct a transformer that no extended arithmetic circuit computes in fewer than $LH \cdot N^{ω- o(1)} - O(LH \cdot N^2)$ gates when $ω> 2$, and ask whether the bound survives in the Word-RAM model, whose algorithms branch on the values they compute. We prove one theorem, and a corollary answers their question for the numerically-branched algorithms defined next, with time lower bound $LH\cdot N^{ω-o(1)}$ for all $ω\ge2$.   Call a Word-RAM algorithm numerically-branched if...

---

### 36. Learning to Allocate: What Should We Predict?

**Authors:** Anvit Garg, Michael Lingzhi Li

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33067v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33067v1)

**Summary:** Organizations increasingly rely on predictive models to estimate uncertain rewards and resource requirements when allocating scarce resources. As resource availability and operational objectives change, the same predictive models often need to support different allocation decisions. We study what these models should predict to achieve strong allocation performance across a broad class of allocation problems with potentially nonlinear objectives. We establish that optimal allocations admit a comm...

---

### 37. High-Dimensional Wide-Layer Asymptotics and Error-Driven Spectral Evolution of Hidden-Layer Eigen-Representations in Neural Networks

**Authors:** Yugo Nakayama

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33044v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33044v1)

**Summary:** We investigate how the hidden-layer eigen-representations of a neural network evolve as prediction error decreases, focusing on the high-dimensional wide-layer asymptotic regime ($m_\ell \to \infty$, fixed $n$). Using the sample-normalized Gram matrix $G^{(\ell)} = n^{-1}(H^{(\ell)})^\top H^{(\ell)}$ and its width-normalized counterpart $\overline{G}^{(\ell)} = m_\ell^{-1}(H^{(\ell)})^\top H^{(\ell)}$, we establish a unified spectral theory. First, for finite-width networks, we derive an exact r...

---

### 38. Measuring the Influence of Additional Data: Asymptotics of Posterior Loss Covariance and Variance in Singular Models

**Authors:** Fumito Nakamura, Shohei Matsugu

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32978v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32978v1)

**Summary:** Continual fine-tuning of large models on data from a different environment can cause catastrophic forgetting of previously learned tasks. Quantifying the influence of additional data before training could inform decisions about how much past data to mix in and how strongly to weight the additional data. As a first-order, local measure of this influence, we study the covariance between the losses on the original and additional data, and the variance of the loss on the additional data, under the B...

---

### 39. Sequential inference for Riemannian optimization via stochastic gradient descent

**Authors:** Xiaotian Chang, Qirui Hu, Cyrus Mostajeran

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32956v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32956v1)

**Summary:** We construct confidence sequences that cover the minimizer simultaneously at all iterations in Riemannian stochastic gradient descent. With a known directional sub-Gaussian bound, we track the squared error of the last iterate. At unknown scale, a bound on the conditional fourth-moment ratio lets us choose between the last iterate and its intrinsic Polyak-Ruppert average at stopping. On continuing trajectories, the radius at the last iterate is $O\left(\sqrt{\log\log N/N}\right)$ for harmonic st...

---

### 40. Decentralized Lipschitz Bandits with Proximity Collisions

**Authors:** Amit Kiran Rege, Sourav Chakraborty, Lijun Chen

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32709v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32709v1)

**Summary:** We study $N$ anonymous agents searching $[0,1]^d$ for high values of an unknown $L$-Lipschitz reward function shared by the team. Each agent chooses one point per round; agents at distance at most $ρ$ collide, receive zero reward, and observe only the collision. We characterize the best one-round value exactly; it may deliberately collide surplus agents. For finitely many locations, upper confidence bounds lead to a simple rule: choose a maximum-weight set of $N$ separated locations. On a fixed ...

---

### 41. On Regret Bounds of Quantum Bandit Algorithms

**Authors:** Jiarui Hu, Wenzhi Chen, Sourav Chakraborty, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32696v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32696v1)

**Summary:** We study arm-wise quantum bandit algorithms that query one classically selected arm at a time and may retain quantum memory between queries. For rewards with standard deviation at most a supplied bound $σ$ and means in $[0,1]$, we prove minimax lower bounds of $Ω(nσ\log T)$ for the $n$-armed bandit and $Ω(σd\log T)$ for a linear bandit on the $d$ standard basis vectors. These bounds hold when $m\max(1,σ)\le T^{1-α}$ for fixed $α\in(0,1)$, with $m=n$ or $d$, respectively, and $m\ge2$. Using an im...

---

### 42. Deep Generative Modeling for Functional Data: A Variational Autoencoder Approach

**Authors:** Ruizheng Bai, Rajarshi Guhaniyogi, Bani Mallick

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32693v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32693v1)

**Summary:** Functional regression provides a flexible framework for relating scalar covariates to functional outcomes, but existing methods often rely on linear low-rank representations or prespecified covariance structures to model subject-specific variation. We propose a functional regression variational autoencoder (FRVAE) based on a varying-coefficient formulation, where subject-specific coefficient functions lie on a low-dimensional manifold learned through shared basis functions and a nonlinear mappin...

---

### 43. Continuous-Time Unlearning

**Authors:** Guangsheng Yu, Yanna Jiang, Minfeng Qi, et al.

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32662v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32662v1)

**Summary:** Continuous-time (CT) models use shared dynamics over time, making local retrospective unlearning of a single temporal segment difficult without affecting retained behavior. We find that CT segment unlearning is close to an empirical worst case, with little retain-preserving freedom for local parameter edits. This motivates a prospective design that isolates deletable content from shared parameters in advance. We present CISU (Controlled-Invariant Segment Unlearning), a CT architecture that quara...

---

### 44. Anchored Nyström Gaussian Process Surrogates in the Noiseless Regime

**Authors:** Hwanwoo Kim, Daniel Sanz-Alonso, Stephen Yin

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32639v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32639v1)

**Summary:** Gaussian processes (GPs) are widely used for surrogate modeling, but exact GP conditioning becomes computationally prohibitive as the number of function evaluations grows. We introduce an anchored Nyström surrogate for the noiseless regime based on a subset of the evaluation points, called inducing points. The surrogate uses all available function evaluations but lies in a low-dimensional space spanned by kernel translates centered at the inducing points. An anchor penalty regularizes the fit to...

---

### 45. Following the Ridge Is Not Enough: Section-Wise Errors of Laplace Approximations in Bayesian Neural Networks

**Authors:** Rodrigo Pereira David

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32597v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32597v1)

**Summary:** Riemannian Laplace approximations follow a curved posterior ridge by moving Gaussian draws along geodesics. Is that enough? We study two small regression networks whose posteriors we can integrate numerically. In classical Laplace, parallel sections of the posterior have centers on a straight line and a common width. Even when quadrature supplies each section's mass, mean and covariance, one Gaussian per section met our posterior criterion on only nine of 24 targets. With up to three components ...

---

### 46. Deep reinforcement learning agents represent and use task-dependent belief geometry

**Authors:** Alexandros Vardakostas, Alexander Boyd, Fernando Rosas

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32546v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32546v1)

**Summary:** Bayesian beliefs provide sufficient statistics for optimal control in partially observed environments, but it remains unclear whether agents trained end-to-end to maximize reward develop and use such representations. Here we study transformer agents trained by policy gradients and fit affine probes to their residual streams, scanning for Bayesian posteriors. Experiments show that transformer agents build and act on beliefs that track task-relevant information, with their granularity depending on...

---

### 47. Contour Monte Carlo: Sampling via Energy Level Sets

**Authors:** Varun Jain, Hong Ge

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32441v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32441v1)

**Summary:** Efficient sampling from complex probability distributions is a fundamental task in statistics and machine learning. Markov chain Monte Carlo (MCMC) remains one of the most widely used tools for this. However, even state-of-the-art samplers, such as the NUTS implementations in Stan and Turing.jl, can converge slowly on ill-conditioned, heavy-tailed, or near-degenerate targets. We identify that sampling error can be decomposed into two terms: mismatch in the potential energy (PE) marginal, and ave...

---

### 48. When Does Noise Make Optimal Planning Easier?

**Authors:** Denis Belomestny

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32437v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32437v1)

**Summary:** We investigate the minimax number of simulator calls required to estimate the optimal discounted return from a given state in a Markov decision process, assuming known Lipschitz-continuous reward functions and Wasserstein non-expanding transition dynamics. We show that an arbitrarily weak, common modulus of continuity (with respect to the total variation distance) is sufficient to achieve a Monte Carlo accuracy exponent of 2-independent of the state dimension, the number of actions, and the disc...

---

### 49. SizeBART for adaptive ensemble size in Bayesian additive regression trees

**Authors:** Saurabh Bhandari, Brian C. -H. Chiu, Yuan Ji

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32372v1)

**Summary:** Bayesian additive regression trees (BART) represent a regression function as a sum of trees, typically using a fixed ensemble of 50 or 200 trees. Ensemble size determines both computational cost and the degree of shrinkage, and conventional choices may be unnecessarily large for some regression functions. We propose SizeBART, which places a prior on the number of active trees and learns ensemble size jointly with the regression function. The sampler integrates out inactive trees and updates only...

---

### 50. Koopman and Transfer Operators on Kolmogorov RKHSs and Solomonoff Gaussian Hilbert Spaces

**Authors:** Boumediene Hamzi, Kamal Dingle, Marcus Hutter, et al.

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32348v1)

**Summary:** We study Koopman and transfer operators on Kolmogorov reproducing kernel Hilbert spaces (RKHSs) and Solomonoff Gaussian Hilbert spaces (SGHSs), where descriptions determine observable geometry. A weighted-feature theorem separates bounded-composition algebra from algorithmic assumptions: compatible prefix compilers give description-length norm bounds, and uniform iterate interpreters give subexponential operator growth. Fixed-prefix evaluator changes preserve full SGHSs with equivalent norms. Fo...

---

