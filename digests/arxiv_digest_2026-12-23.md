# arXiv Daily Digest - 2026-12-23

Total papers: 350

---

## cs.AI

**50 papers**

### 1. Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies

**Authors:** Adnan Faisal, Shiti Chowdhury, Ajwad Abrar

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37735v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37735v1)

**Summary:** Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupational stereotypes and reinforce traditional social roles through imbalanced representations of gender, age, and race. Although previous studies have examined demographic bias and mitigation, integrated evaluations across model architectures, demographic classifiers, and prompting contexts remain limi...

---

### 2. FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation

**Authors:** Zhiyang Chen, Fan Long, Zhendong Su

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37731v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37731v1)

**Summary:** LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically w...

---

### 3. Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions

**Authors:** Mona Schirmer, Edward Eichhorn, Metod Jazbec, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37726v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37726v1)

**Summary:** LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evaluation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers use to solve technical challenges evolves over time. Surprisingly, decades-old statistical technique...

---

### 4. VoxWM: A Self-Evolving Voxel World Model

**Authors:** Xingjian Tian, Zhehan Tan, Hongyi Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37697v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37697v1)

**Summary:** Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addres...

---

### 5. Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information

**Authors:** Chunyan Mu, Muhammad Najib, Nir Oren

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37674v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37674v1)

**Summary:** Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochastic games with imperfect information, augmented with records of agents' perceptions. We separate causal contribution, measured by a Shapley-style counterfactual measure applied to policies and to individual acts on a reali...

---

### 6. Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection

**Authors:** Ahmed Mujtaba, Gleb Radchenko, March Masana, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37660v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37660v1)

**Summary:** Federated distillation enables collaborative learning across heterogeneous client models by exchanging soft labels on a shared proxy dataset. Advanced methods employ density-ratio estimators to learn each client's data distribution and filter out-of-distribution (OOD) proxy samples, adding a distribution-learning stage whose cost grows from linear to cubic with the number of samples, overloading resource-constrained edge platforms. We propose Fed-OOD, which applies post-hoc OOD detection to prox...

---

### 7. About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents

**Authors:** Dimitri Staufer, Meira Gilbert, Mareike Lisker, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37647v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37647v1)

**Summary:** Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why CTPs are referenced in messages to CAs, we introduce DRIP, a taxonomy that categorises CTP-related messages along four dimensions: Domain (the social context of the request, e.g., legal or financial), Referent (the kind ...

---

### 8. ReSyst: Model-Agnostic Systematic Coded Inference with Generalized Reed-Solomon Decoding

**Authors:** Ramy E. Ali

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37644v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37644v1)

**Summary:** Prediction serving systems must return timely, accurate predictions, although workers may straggle or return erroneous predictions from hardware faults or malicious behavior. Replication tolerates $S$ stragglers and $E$ such Byzantine workers with $S+2E+1$ copies of each of $K$ queries. Coded inference saves workers by sending query combinations, but for nonlinear models, the prediction on a combination can differ from the same combination of predictions. Two approaches address this coding misma...

---

### 9. RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping

**Authors:** Bo Yan, Qianhong Zhao, Peng Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37619v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37619v1)

**Summary:** World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model. However, additional rounds can keep lowering the predicted goal cost while the executed plan gets worse. Choosing the number of rounds for a new task is difficult, because tuning it requires success labels or scene resets, and stopping rules that monitor the predicted cost keep searching as long as that cost fall...

---

### 10. Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs

**Authors:** Ryan Faulkner, Stanisław Szufa, Dan Hoyer, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37618v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37618v1)

**Summary:** Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw o...

---

### 11. DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?

**Authors:** Yuanyi Wang, Xuhuan Li, Pengkai Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37611v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37611v1)

**Summary:** We introduce DeepSWE-Pro, a long-horizon software engineering benchmark that extends DeepSWE with more demanding repository-level tasks centered on interdependent requirements. It comprises 227 original tasks across 94 repositories and 22 programming languages. We study how coding agents' ability to satisfy these requirements varies with engineering demands and task structure, and which requirements remain unmet even when agents pass most functional checks. Our iterative pipeline combines automa...

---

### 12. Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

**Authors:** Geyi Fan, Yuji Wang, Yi Su, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37610v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37610v1)

**Summary:** When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction....

---

### 13. AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

**Authors:** Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37607v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37607v1)

**Summary:** Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the receiver's context. Moreover, the receiver may need only part of the message during decoding. KV handoff therefore poses two receiver-side resource decisions: where to spend recomputation and which transferred entries to ...

---

### 14. Learning from Partially Corrected Labels: A Framework for Human-in-the-Loop Data Curation with Statistical Guarantees

**Authors:** Ren Yin, Katsuhiko Ishiguro, Masaharu Hirose, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37605v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37605v1)

**Summary:** Large language models rely heavily on high-quality data, making annotation and curation central to their development. As models become more capable, curation is increasingly shifting from labeling from scratch toward reviewing, correcting, or rejecting existing outputs. These workflows naturally produce before/after correction records, a structure largely overlooked in conventional learning from noisy labels. We formalize this setting as \emph{Learning from Partially Corrected Labels} (PCL), whe...

---

### 15. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation

**Authors:** Wangyu Feng, Ziyu Chen, Zheyuan Yang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37602v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37602v1)

**Summary:** We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known...

---

### 16. Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

**Authors:** Shengda Fan, Zihao Tang, Shengze Huang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37570v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37570v1)

**Summary:** Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Emp...

---

### 17. Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible

**Authors:** Xinjie Zhao

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37566v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37566v1)

**Summary:** Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically possible?" and "allowed?", locate the unqualified answer between feasibility and permission. When a rule forbids the action, models deny that...

---

### 18. Value Anchored Reinforcement Learning in Many-Agent Systems

**Authors:** Bikramjit Banerjee, Madan K. C

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37546v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37546v1)

**Summary:** Mean-field RL and its variants have served as a foundation for scalable learning in many-agent systems. We note this approach has built-in assumptions of homogeneity (in the agents' knowledge of the joint action space) and that agents are able to observe the mean-field distribution. We propose a radically different approach--Value Anchored Master Equation-based modeling of joint actions (VAME)--that relaxes these assumptions. Instead of observing/estimating other agents' actions or the mean-fiel...

---

### 19. Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model

**Authors:** Ciem Cornelissen, David Vander Mijnsbrugge, Pieter Simoens

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37544v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37544v1)

**Summary:** World models can plan towards goals a few steps away, but a goal far away requires knowing where to go over the whole distance and how to act along the way. Existing methods answer both by training additional models. We show that two components suffice. A diffusion planner, trained on observations without actions, proposes several paths to the goal, and a frozen world model turns them into actions through standard model predictive control. Combining the two is not trivial: the planner does not k...

---

### 20. Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents

**Authors:** Heng You, Jinyi Liu, Haoran Li, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37536v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37536v1)

**Summary:** Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the EvalFramework end-to-end evaluation framework and the MemoraX-MemBench private benchmark. Our...

---

### 21. A Goal-Driven Agentic AI Framework for Autonomous Partial Wave Analysis

**Authors:** Benhou Xiang, Shuangshi Fang, Beijiang Liu

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37520v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37520v1)

**Summary:** Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron states by fitting coherent amplitude models to data. With increasing data statistics and model complexity, PWA becomes time-consuming and computationally demanding, posing a major challenge for conventional expert-driven analyses. We present \texttt{Auto-PWA}, a goal-driven agentic AI framework in which a large language mode...

---

### 22. Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents

**Authors:** Fabio Giampaolo, Stefano Izzo, Sara Amitrano, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37502v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37502v1)

**Summary:** How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some...

---

### 23. Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment

**Authors:** Akshat Naik, Thierry Blankenstein, Aditya Sinha, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37493v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37493v1)

**Summary:** As LLM agents work longer with less supervision, oversight increasingly depends on monitors to detect scheming. Prior work typically employs scheming monitors that run asynchronously after the trajectory has completed, at which point harm may be irreversible. We build online black-box, action-only monitors that assess trajectories as they unfold. For this purpose, we construct a pipeline to augment datasets with per-step labels, and introduce timely metrics that credit a flag only while the harm...

---

### 24. Nonmonotone Scaling of Best-of-N under Reward Misalignment

**Authors:** Ujval Misra, Nivasini Ananthakrishnan, Meena Jagadeesan

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37479v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37479v1)

**Summary:** Optimizing an imperfect proxy reward can lead to a decline in the true reward (i.e., reward hacking), or even lead to richer nonmonotonicities. We study this phenomenon in best-of-N selection, asking more generally how often expected true reward can change direction as the number of candidates N increases. We characterize the number of such turning points using the tail alignment between proxy quantile and true reward. Specifically, the number of sign changes in the tail alignment upper bounds t...

---

### 25. Conformal Packet Delay Budget Estimation for TSN-5G Networks

**Authors:** Gourav Prateek Sharma

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37468v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37468v1)

**Summary:** Integrating 5G into Time-Sensitive Networking (TSN) requires the wireless network to expose a packet delay budget (PDB) for TSN schedule computation. A static PDB either over-provisions the schedule or fails to stay reliable as wireless conditions change. We formulate PDB estimation for a mobile TSN-5G endpoint as an epoch-updated quantile estimation problem and propose a conformal prediction based estimator. We show that a condition-agnostic conformal estimator provides only marginal coverage a...

---

### 26. Visibility Patterns as a Source of Identifiability in Causal Representation Learning

**Authors:** Shang Gao, Bernhard Sick

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37461v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37461v1)

**Summary:** Partial observability can make a system's current state harder to estimate. Yet the pattern of partial observations can help identify the causal factors that make up that state. We show that changing which factors are measured together can make them individually identifiable even when each factor is measured just as often as before. We study a class of nonlinear systems in which each channel measures a known subset of factors. The channels sometimes cover the full state, and the noise terms are ...

---

### 27. Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization

**Authors:** Sicheng Zhao

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37458v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37458v1)

**Summary:** Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real progress is also capable of shifting its own measurement. We study this problem in CUDA kernel optimization, where the objective is physical, late gains amount to fractions of a percent, and spurious gains leave measurable...

---

### 28. Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech

**Authors:** Pritish Chandna, Jordi Janer

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37452v1)

**Summary:** Speech denoising is an active field of research with several data driven models being published in the recent years. Indeed, the field also has high commercial application as well with the increase in online communication in both professional and personal domains. Depending on the domain, the nature of the communication can be more emotive, with spontaneous shouts or laughter, or it could be more narrative as in a business meeting. While the state of the art in speech denoising has seen remarkab...

---

### 29. MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers

**Authors:** Andrew Bond, Hakan Çapuk, Riad Shahbazov, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37440v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37440v1)

**Summary:** Many pretrained vision transformers produce representations that can be decoded into structured outputs through their task-specific heads. For example, VGGT maps a shared representation to depth maps, camera poses, and 3D point maps. We show that these representations can themselves be generated directly, turning a pretrained transformer into a generative model whose existing frozen heads decode the generated samples. We introduce MIRAGE (Multi-modal Implicit Representation Aligned GEneration), ...

---

### 30. BioSerenity-H1: Pretraining EEG Foundation Models with Entropy-Based Deep Clustering

**Authors:** Antoine Honoré, Mohamed Rahmouni, Samuel Graepler, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37439v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37439v1)

**Summary:** Foundation models pretrained without labels on large EEG corpora promise representations that transfer to clinical tasks, where labeled recordings are scarce. Most of them are pretrained by masked reconstruction, which gives no explicit control over the structure of their embedding space. We introduce BioSerenity-H1, a family of EEG foundation models that adds an entropy-based clustering regularizer of the embeddings to masked reconstruction. The clustering loss treats each embedding as cluster ...

---

### 31. This Decision Could Have Gone Either Way: Communicating Decision Stability in AI-Assisted Decision-Making

**Authors:** Gilles Eerlings, Seppe Vandenberk, Sebe Vanbrabant, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37433v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37433v1)

**Summary:** Model multiplicity states that predictive models with similar performance can disagree on individual cases, meaning predictions depend on the selected model. To address this in AI-assisted decision-making, we evaluated three decision-support interfaces in a between-subjects study with 53 participants completing 16 simulated credit-risk assessments: a single-model baseline, an interface that adds decision stability, and one that additionally adds decision-path-stability. Decision stability summar...

---

### 32. CARE3R: Contact-Aware Feed-Forward 3D Reconstruction for Surgical Endoscopy

**Authors:** Beilei Cui, Yiming Huang, Zhiwei Fang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37408v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37408v1)

**Summary:** Three-dimensional reconstruction from endoscopic video supports surgical planning, intraoperative navigation, augmented visualization, and robotic assistance. Yet a reconstruction can be accurate pixel by pixel and still place the instrument tip at the wrong distance from the tissue. Three variants trained with different forms of instrument supervision have nearly identical depth, pose, and reconstruction scores, including similar tissue depth errors on the stereo validation clips. Yet their con...

---

### 33. Experience-Guided Behavior Adaptation for Large Language Models

**Authors:** Iknoor Singh, Harjot Singh, Abhishek Tripathi, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37377v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37377v1)

**Summary:** Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. Retrieval-augmented generation and memory-based approaches attempt to leverage past interactions but typically rely on semantic similarity alone and ignore whether experiences actually improve performance. We introduce an uncertainty-aware guidance framework that distills compact guidance from past failures and selects it via a contextual bandit formulation. Each guidance item maintains a Bet...

---

### 34. PANSci: Physics-Aware Neuro-Symbolic Program Synthesis for Computational Science

**Authors:** Vansh Sharma, Zheng Guo, Xinyu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37372v1)

**Summary:** Scientific program synthesis requires translating physical descriptions into executable sequences of numerical operations. A substantial part of this process involves resolving implementation choices that are constrained by the physical quantities and computational procedures involved. Here we introduce PANSci, a physics-aware neuro-symbolic framework that combines language-model reasoning with type-directed symbolic search. The language model proposes a program structure and alternative impleme...

---

### 35. Info-Store: Multimodal Information Stores for Long Context Compression

**Authors:** Anastasios Tsetsilas, Soroush Seifi, Rahaf Aljundi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37363v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37363v1)

**Summary:** Long multimodal context compression enables the reuse of compact multimodal document representations across multiple queries, avoiding repeated full-context processing. However, existing methods, including trainable memories, often suffer substantial performance degradation compared to full-context processing. We propose info-store, a framework that decouples document knowledge retention from extraction. Document-specific soft-prompt memories are distilled through question-free self-study to pre...

---

### 36. StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations

**Authors:** Chen Zhao, Mengyuan Yu, Fan Yang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37361v1)

**Summary:** Autonomous data-center operations require agents to interpret heterogeneous telemetry and manage faults that propagate across physical facilities and the IT stack. In modern operational environments, redundant and fragmented telemetry complicates reasoning while increasing context and computational costs. We propose StateBundle, a hierarchical, cause-centered evidence-selection method that constructs compact observation bundles for operational agents. StateBundle selects nonredundant evidence an...

---

### 37. Keep the Whole in Mind: Metacognition-guided Visual Evidence Selection for Edge--Cloud Inference

**Authors:** Wenhao Li, Jiamei Li, Ruozhao Yang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37344v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37344v1)

**Summary:** Edge--cloud collaborative inference supports resource-constrained devices by selecting informative visual features locally and transmitting them to a powerful cloud model for reasoning. Removing unnecessary features reduces communication overhead and cloud-side computation. However, feature selection can concentrate on a few highly attended objects or regions, retaining redundant details while overlooking complementary evidence required to answer the question. We propose a metacognition-guided v...

---

### 38. Evolutionary-Potential-Aware Iterative Preference Learning for LLM-Based Automatic Heuristic Design

**Authors:** Jiawei Xu, Zhuo-Yong Huang, Feng-Feng Wei, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37335v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37335v1)

**Summary:** Automatic Heuristic Design (AHD) uses large language models (LLMs) to construct heuristics for complex optimization problems. Existing LLM adaptation methods largely learn from the immediate performance of generated heuristics, overlooking the longer-term evolutionary potential revealed by their descendants. Search trees naturally preserve parent--descendant relationships and the outcomes of subsequent exploration, providing preference supervision. We propose an evolutionary-potential-aware iter...

---

### 39. CourtCode: When and What - Thinking with a Spatiotemporal Code for VLM-Grounded Basketball Event Understanding

**Authors:** Zhengyi Lu, Aswini Sivakumar, Lanyu Xu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37331v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37331v1)

**Summary:** Understanding an untrimmed basketball broadcast means answering, for every event, when it happens and what it is. Existing approaches remain limited. Traditional sports pipelines are domain-specific and closed-taxonomy, while vision-language models (VLMs) struggle with multi-player geometry and long inputs. Recent "spatial code" approaches capture static frames but omit event dynamics and temporal boundaries. We propose CourtCode, which reasons over a spatiotemporal code compiled by a training-f...

---

### 40. Recursive Label-Driven Retrieval for Multi-Hop Question Answering

**Authors:** Sara Mazaheri, Ali Dadashzadeh, Arash Niroomand Alankesh, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37322v1)

**Summary:** Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents. Retrieval-augmented generation (RAG) can ground large language models (LLMs) in external evidence, but standard retrieval primarily ranks passages by semantic or lexical similarity to the original query. This can miss intermediate evidence whose relevance becomes apparent only after earlier retrieval steps. We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framew...

---

### 41. KokoroChat-M$^3$: A Multimodal, Multi-Session Japanese Role-Playing Counseling Dataset with Moment-Level Client Feedback

**Authors:** Zhiyang Qi, Fujio Toriumi, Michimasa Inaba

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37320v1)

**Summary:** Psychological counseling is a complex, evolving interactive process: clients convey their states through words, facial expressions, voice, and pauses, and change emerges over multiple sessions. However, counseling datasets involving human participants remain scarce and predominantly text-only, and the few multimodal ones cover single sessions or cannot be redistributed due to privacy concerns. We present KokoroChat-M$^3$, a multimodal, multi-session Japanese counseling dataset with moment-level ...

---

### 42. Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve

**Authors:** Wenhao Dong, Huashuo Lei, Yudi Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37318v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37318v1)

**Summary:** Agent frameworks increasingly package procedural knowledge as reusable skills that agents select from a library and execute on demand. Yet even a correctly selected skill can be misapplied. A successful retry can reveal when to switch skills or how to apply the same skill more effectively. The final reward alone obscures this distinction. We introduce SPIRE (Skill and Policy Improvement from Recovery Experience), a framework that uses the same recovery experience to revise skills and train the a...

---

### 43. Multi-BF: Multi-candidate Beyond-View Vectorized Map Generation

**Authors:** Clara Gomez, Alberto Jaenal, Jorge Villagra

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37314v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37314v1)

**Summary:** Safe navigation for autonomous driving requires High Definition (HD) maps, representations of the environment that demand high human and data costs during their creation, maintenance and scalability. Recently, learning-based methods provide a less computationally expensive alternative, generating accurate maps through onboard sensor measurements. However, their predictions are restricted to the range of view of the platform, hindering long-range planning. We present Multi-BF, an autoregressive e...

---

### 44. LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models

**Authors:** Filippo Cantucci, Rino Falcone

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37295v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37295v1)

**Summary:** LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, and on the adequacy of the context, which can affect delegation although it is not a characteristic of the trustee. We present two studies examining whether LLMs rely on these components when evaluating a trustee and when ...

---

### 45. When Does Blocking a Copy Repair Code in Masked Diffusion Language Models?

**Authors:** Chang Wu, Junfeng Wu, Hengrong Han, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37294v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37294v1)

**Summary:** A masked diffusion model can confidently restore its own bug after remasking. When does blocking that copy repair code, and when do local edits repay a shorter retry? Choosing positions before penalizing copies gives an exact switch threshold at commitment and tight bounds of $k+1$ parallel or $2^k$ sequential trajectories for $k$ sites ($2T$ when penalty coupling shifts one target's priority over $T$ rounds). The parallel bound yields a tuning-free, one-pass two-site fallback evaluated through ...

---

### 46. LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking

**Authors:** Yuan Tang, Kaiwen Zhang, Chonglin Sun, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37273v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37273v1)

**Summary:** In embodied visual tracking (EVT), robots reason over scenes, target history, and actions to follow a language-specified person amid occlusions and distractors. Textual chain-of-thought (CoT) supports such reasoning at a decoding cost; compact localization or target-selection outputs lack intermediate semantic supervision. We present LatentTrack, a structured latent CoT framework that represents scene analysis, history summary, tracking progress, and action reasoning with four role-specific late...

---

### 47. World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis

**Authors:** Ziyi Liu, Bingrui Gong, Yizao Tang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37228v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37228v1)

**Summary:** Generative text-to-video synthesis has achieved striking visual realism, yet current models still struggle to ensure that scene geometry supports the requested interaction and that the resulting motion follows physical laws. Faithfully modeling the world requires understanding not only visual appearance, but also object geometry and material properties, physical states and interactions, and the causal dynamics that govern how these states evolve -- knowledge that is difficult to acquire implicit...

---

### 48. Measuring and Improving Drawing Abilities in Vision-Language Models through the Lens of Human Cognition

**Authors:** Marco Cipriano, Hannah Gao, Idan Shenfeld, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37223v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37223v1)

**Summary:** Alongside language, drawing is a fundamental means by which humans communicate ideas and reason visually. Despite growing interest in giving AI systems this capability, what it means for a model to draw remains poorly defined. Existing methods focus on individual drawing tasks, leaving open whether AI systems can acquire general-purpose drawing abilities. Building on research in human cognition, we introduce a unified drawing task space organized along two dimensions: the source of visual conten...

---

### 49. InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification

**Authors:** Wei Yao, Jing Xia, Ziwei Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37219v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37219v1)

**Summary:** Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead. Visual token pruning offers a promising approach to improving inference efficiency. \rev{Beyond reducing token count, efficient VLA inference requires maximizing information gain for action prediction under constrained visual token budgets.} In this paper, we introduce InfoGainVLA, an action guided multi-view sparsificatio...

---

### 50. CER: Generative Referring Expression Grounding as Compositional Evidence-Guided Ranking

**Authors:** Jiaqi Wu, Jianhua Liu, Kangqing Shen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37216v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37216v1)

**Summary:** Referring expression comprehension localizes the image region that jointly satisfies a natural-language description. Existing proposal-based visual grounding methods typically feed the complete expression together with all candidate regions into a vision-language model and compress each candidate into a single matching score. When the expression contains multiple interdependent conditions, however, these conditions compete within a single forward decision: the model may base its prediction on on...

---

## cs.CL

**50 papers**

### 1. Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions

**Authors:** Mona Schirmer, Edward Eichhorn, Metod Jazbec, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37726v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37726v1)

**Summary:** LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evaluation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers use to solve technical challenges evolves over time. Surprisingly, decades-old statistical technique...

---

### 2. Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games

**Authors:** Dylan Bouchard, Huiwen Hu

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37656v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37656v1)

**Summary:** Large language models (LLMs) increasingly make strategic decisions in settings where optimal actions depend on the behavior of other decision-makers. While prior work has examined the strategic rationality of LLMs, considerably less is known about what their uncertainty reveals about individual decisions and collective outcomes in strategic games. We evaluate uncertainty quantification methods based on self-consistency, reflexive assessment, and token-probabilities across nine classical game fam...

---

### 3. PurpAgent: Integrating Security Reasoning into Coding Agents

**Authors:** Yifeng Ding, Zhe Wang, Haoyu Zhai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37651v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37651v1)

**Summary:** Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security ...

---

### 4. Do LLM Debaters Mention the Votes That Change Their Answers?

**Authors:** Yaroslav Rogoza

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37633v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37633v1)

**Summary:** When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a model judged each of 499 argument pairs. After a two-to-one split, we replayed the dissenter's decision eight times with the votes and eight times without them. The relative reduction in switches when we hid the votes estimates the minimum share that required the message. Across three models, this bound exceeded the share of explanations with a ...

---

### 5. Quality- and Difficulty-Aware Data Selection for Multilingual Extraction

**Authors:** Duong Minh Le, Wei Xu, Alan Ritter

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37620v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37620v1)

**Summary:** Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are ...

---

### 6. Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs

**Authors:** Ryan Faulkner, Stanisław Szufa, Dan Hoyer, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37618v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37618v1)

**Summary:** Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw o...

---

### 7. Evidence Grounding Without the Global Caution Shortcut

**Authors:** Leiyue Chen, Hailun Xu, Kun Xu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37616v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37616v1)

**Summary:** Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.   We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate wi...

---

### 8. AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

**Authors:** Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37607v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37607v1)

**Summary:** Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the receiver's context. Moreover, the receiver may need only part of the message during decoding. KV handoff therefore poses two receiver-side resource decisions: where to spend recomputation and which transferred entries to ...

---

### 9. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation

**Authors:** Wangyu Feng, Ziyu Chen, Zheyuan Yang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37602v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37602v1)

**Summary:** We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known...

---

### 10. Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible

**Authors:** Xinjie Zhao

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37566v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37566v1)

**Summary:** Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically possible?" and "allowed?", locate the unqualified answer between feasibility and permission. When a rule forbids the action, models deny that...

---

### 11. When Do System One Models Pay Off? Diagnosing and Adapting Typed Decision Models for Code-Mixed Classification

**Authors:** BHVSP Subrahmanyam, Neeraj Choudhary, C Krishna Mohan

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37559v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37559v1)

**Summary:** Typed decision models, often called System One models, return a probability for each of several described options, so they need no training labels. With a few labels, practitioners could instead fine-tune a small encoder. We ask when the typed model pays off, using 13 code-mixed classification datasets in 8 language pairs. English versions of the messages fix only 12-37% of zero-shot errors. On multiclass tasks, most errors that persist repeat the same wrong label, suggesting the models misapply...

---

### 12. GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing

**Authors:** Hong Liu, Junhan Shi, Lin Niu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37542v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37542v1)

**Summary:** DeepSeek Sparse Attention (DSA) attends to only a few keys per query, but its indexer still scans the entire prefix for every query. This scan can dominate long-context prefill. Reusing selections across layers or activating fewer indexer heads offers speedups bounded by the number of layers or heads, respectively. Filtering key blocks trades summary resolution for recall. Sharing a scan across neighboring queries has no such fixed architectural limit: the group size can vary with query similari...

---

### 13. Correlation structures in English through the lens of large language models

**Authors:** Colin Scheibner, Lindsay M. Smith, William Bialek

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37392v1)

**Summary:** The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For...

---

### 14. Experience-Guided Behavior Adaptation for Large Language Models

**Authors:** Iknoor Singh, Harjot Singh, Abhishek Tripathi, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37377v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37377v1)

**Summary:** Large language models (LLMs) cannot accumulate experience across interactions without parameter updates. Retrieval-augmented generation and memory-based approaches attempt to leverage past interactions but typically rely on semantic similarity alone and ignore whether experiences actually improve performance. We introduce an uncertainty-aware guidance framework that distills compact guidance from past failures and selects it via a contextual bandit formulation. Each guidance item maintains a Bet...

---

### 15. PANSci: Physics-Aware Neuro-Symbolic Program Synthesis for Computational Science

**Authors:** Vansh Sharma, Zheng Guo, Xinyu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37372v1)

**Summary:** Scientific program synthesis requires translating physical descriptions into executable sequences of numerical operations. A substantial part of this process involves resolving implementation choices that are constrained by the physical quantities and computational procedures involved. Here we introduce PANSci, a physics-aware neuro-symbolic framework that combines language-model reasoning with type-directed symbolic search. The language model proposes a program structure and alternative impleme...

---

### 16. LOGOS v1.5: Integrating Scientific and Natural Languages in a Unified Foundation Model

**Authors:** Yurou Liu, Mingyang Li, Kun Fu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37338v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37338v1)

**Summary:** In LOGOS v1, we introduced an autoregressive scientific modeling paradigm based on a unified scientific grammar, achieving cross-domain generation within a shared discrete space and taking a pioneering step toward general-purpose scientific foundation models. Continuing this paradigm, we present LOGOS v1.5, extending purely scientific-language generation into a unified scientific foundation model that deeply integrates scientific and natural languages, while incorporating DNA and RNA modalities ...

---

### 17. Recursive Label-Driven Retrieval for Multi-Hop Question Answering

**Authors:** Sara Mazaheri, Ali Dadashzadeh, Arash Niroomand Alankesh, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37322v1)

**Summary:** Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents. Retrieval-augmented generation (RAG) can ground large language models (LLMs) in external evidence, but standard retrieval primarily ranks passages by semantic or lexical similarity to the original query. This can miss intermediate evidence whose relevance becomes apparent only after earlier retrieval steps. We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framew...

---

### 18. KokoroChat-M$^3$: A Multimodal, Multi-Session Japanese Role-Playing Counseling Dataset with Moment-Level Client Feedback

**Authors:** Zhiyang Qi, Fujio Toriumi, Michimasa Inaba

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37320v1)

**Summary:** Psychological counseling is a complex, evolving interactive process: clients convey their states through words, facial expressions, voice, and pauses, and change emerges over multiple sessions. However, counseling datasets involving human participants remain scarce and predominantly text-only, and the few multimodal ones cover single sessions or cannot be redistributed due to privacy concerns. We present KokoroChat-M$^3$, a multimodal, multi-session Japanese counseling dataset with moment-level ...

---

### 19. Provenance-Verified Training Signals for Executable Table Reasoning

**Authors:** Qi Hao, Mingyu Lu,  Pengyang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37298v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37298v1)

**Summary:** Executable program generation provides a verifiable approach to table reasoning, where models produce programs whose executions yield final answers. However, existing answer-only supervision verifies only execution outcomes and treats all answer-correct programs equally, even when they rely on different table evidence. We argue that execution correctness alone does not fully characterize a successfully verified program and introduce execution provenance as an additional source of supervision. Ba...

---

### 20. When Does Blocking a Copy Repair Code in Masked Diffusion Language Models?

**Authors:** Chang Wu, Junfeng Wu, Hengrong Han, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37294v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37294v1)

**Summary:** A masked diffusion model can confidently restore its own bug after remasking. When does blocking that copy repair code, and when do local edits repay a shorter retry? Choosing positions before penalizing copies gives an exact switch threshold at commitment and tight bounds of $k+1$ parallel or $2^k$ sequential trajectories for $k$ sites ($2T$ when penalty coupling shifts one target's priority over $T$ rounds). The parallel bound yields a tuning-free, one-pass two-site fallback evaluated through ...

---

### 21. Mi:dm K 3.0 Pro: From Intelligence to Action - Efficient AI for Korean Enterprises

**Authors:** AX Future Technology Institute

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37199v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37199v1)

**Summary:** KT develops Mi:dm K 3.0 Pro as a foundation model for solving complex problems and carrying out practical tasks in Korean. Building on Mi:dm K 2.5 Pro, released in March 2026, we revise the model architecture, training data, training methods, and inference stack. We focus on domain-specific knowledge in Korean, reasoning on difficult problems, long-context understanding, and agentic capabilities. With a context window of up to 256K tokens and access to a range of tools, the model substantially i...

---

### 22. More Than Meets the Label: An Outlet-Level Framework for Estimands, Inference and Evaluation in Source-Labeled News

**Authors:** Ana-Maria Luisa Mocanu, Ciprian-Octavian Truica, Elena-Simona Apostol

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37174v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37174v1)

**Summary:** Misinformation research often compares groups of outlets defined by source labels by pooling their articles, often without stating whether it estimates a group's content or its typical outlet, and testing as if articles or outlets were exchangeable. We propose an outlet-level methodology: two explicit estimands and the condition under which they diverge, a model-based check of candidate tests under the observed design, and outlet-disjoint evaluation of classifiers. Across 144 simulated designs, ...

---

### 23. KV Thickets: Task Experts from Random Prefix-Cache Perturbations

**Authors:** Liyao Wu, Gutao Tao, Ruixuan Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37173v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37173v1)

**Summary:** Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown. We therefore introduce KV Thickets, which searches the neighborhood of given key-value (KV) states by independently sampling perturbations, selecting candidates on labeled examples, and reusing them across inputs. Under a matched search protocol, KV achieves a higher mean expert density t...

---

### 24. MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters

**Authors:** Dongxu Yang, Yuyu Luo, Youmin Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37124v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37124v1)

**Summary:** Agentic retrieval-augmented generation (RAG) often assigns retrieval, reranking, and search planning to separate models. We ask how far these stages can specialize through their inputs and computational depth while sharing one set of weights. In multi-hop search, the agent's current query often names the entity that connects a passage to the original question. On identical candidate sets from later hops in MuSiQue, a 12-layer reranker given both the question and the query outperforms a 32-layer ...

---

### 25. When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice

**Authors:** Jennifer Hsia, Zachary C. Lipton, Aarti Singh

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37107v1)

**Summary:** Giving advice based on a policy or regulation requires more than correctly interpreting the rule: the advice must also apply to the user's circumstances. Whether a rule applies to someone can depend on a single fact about them, and when a user leaves that fact out, language-model assistants usually say that the answer depends on it. We ask what happens when the user still leaves the fact out but claims that the rule applies to them, for example by saying that they are eligible. Using 63 scenario...

---

### 26. Weighing the scales: Language models as judges of regulatory impact assessments

**Authors:** Maxwell Wegelin Sarmento de Carvalho, Flavio Saab, Luiz Felipe Monteiro Seixas, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37043v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37043v1)

**Summary:** Choosing a language model to evaluate regulatory impact assessments requires deciding which judgment it should reproduce. We compare five models with a human reference across 21 Brazilian reports and 50 criteria; three other judges scored seven of these reports. The models agree with one another more than with the reference. Where the reference gives zero, they give a positive score in about two-thirds of evaluations. The human judges also diverge: the model that agreed most with the reference w...

---

### 27. One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement

**Authors:** Paul-Peter Arslan

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37014v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37014v1)

**Summary:** Label-free self-improvement rewards a language model for agreeing with itself. This breaks down on systematic errors: when the model counts both ends of every date interval, its majority answer is the error, and the reward reinforces it. We show that no reward computed from the model alone can correct such errors in general, and that a label can, if it is spent to identify rather than to supervise. Diagnose-Then-Repair (DTR) uses a label to identify which candidate procedure is correct, includin...

---

### 28. Looping Can Improve LLM Self-Assessment

**Authors:** Shiyu Ni, Minghao Tang, Sunhao Dai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36998v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36998v1)

**Summary:** Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects self-assessment remains largely unexplored. We systematically investigate self-assessm...

---

### 29. Ossa: A compact vision-language model trained on 2.36 million question-answer pairs for musculoskeletal radiograph interpretation

**Authors:** Jihun Kim, Dong Hyun Kim, Youngmin Kim, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36975v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36975v1)

**Summary:** Most artificial intelligence systems for musculoskeletal radiographs address one region and one finding, and the field lacks the large image-report and question-answer collections that underpin chest radiograph vision-language models (VLMs). Here we show that a compact VLM fine-tuned on curated multisource data can interpret musculoskeletal radiographs across body regions and tasks. We converted hospital reports, public labels, literature figures and CT projections into 2.36 million question-ans...

---

### 30. Investigating AI Behaviors and User Interpretation in Romantic Interactions

**Authors:** Xi Zheng, Yulin Jin, Yao Li, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36965v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36965v1)

**Summary:** People are increasingly forming romantic relationships with AI systems. While research has examined why people enter these relationships and their effects on people's lives, less is known about what happens inside these relationships---what behaviors AI exhibits that shape the relationships and how people interpret these behaviors. We surveyed 56 participants in Mainland China self-identified in romantic relationships with AI, collected 424 conversation screenshots, and conducted semi-structured...

---

### 31. Mean, Attention, Classification Token, or Statistics? Comparing Acoustic Pooling for Automated Speaking Assessment

**Authors:** Nhan Phan, Mikko Kurimo

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36931v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36931v1)

**Summary:** Automated speaking assessment (ASA) systems often pool acoustic sequences into compact summaries, but pooling methods have rarely been systematically compared. We compare five operators: mean pooling (M), mean and standard deviation pooling (M-SD), learned-query attention pooling, classification token pooling (CLS), and a hybrid combining CLS with M-SD (CLS-M-SD). We evaluate each over ten random seeds using a content-acoustic scorer (CASA) on English Speak & Improve (S&I) 2025 and acoustic-only...

---

### 32. Learning to Surpass: Training Tool-Using Agents with Anchored Feedback

**Authors:** John Gkountouras, Fengjun Wang, Angelantonio Castelli, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36912v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36912v1)

**Summary:** Training tool-using agents for planning is challenging when high-quality demonstrations exist only as final outcomes without the intermediate tool traces that produced them. A common response is to impute traces and apply imitation learning, but this approach is indirect and structurally limited to matching the reference rather than improving upon it. We propose anchored comparative feedback: rather than imitating a reference plan, we train agents to surpass it under a comparative LLM judge whil...

---

### 33. WorkX: A Privacy-first and Cost-efficient AI Assistant

**Authors:**  DreamX Team, Yong Wang, Xiangxiang Chu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36899v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36899v1)

**Summary:** As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models. We present WorkX, a desktop agent that integrates on-device and cloud inference. At each turn, WorkX selects a model based on reasoning comp...

---

### 34. RAPID: Relaxed Acceptance for KL-Bounded Speculative Decoding with Target-Trajectory Distillation in Text-to-Speech

**Authors:** Seungbeom Kim, Junwon Moon, Hoseong Ahn, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36890v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36890v1)

**Summary:** Speculative decoding (SD) accelerates autoregressive inference by verifying multiple tokens proposed by a lightweight draft model, but strict verification yields low acceptance rates in LLM-based text-to-speech (TTS), limiting the achievable speedup. Existing SD relaxation methods increase draft-token acceptance but may cause the output distribution to deviate substantially from the target distribution, degrading generation quality. We propose RAPID, which formulates relaxed SD as a KL-constrain...

---

### 35. Language Models Weigh Reasons: Mechanistic Evidence of Moral Competence

**Authors:** Pierre Beckmann, Matthieu Queloz, André Freitas

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36859v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36859v1)

**Summary:** Language models increasingly face choices, as advisors and as agents. Are these choices grounded in moral competence, a responsiveness to what matters in the situation, or merely in surface-level statistical associations? We build a bank of over a thousand normative concepts, spanning values, duties, virtues, emotions and decision procedures, and extract them as linear directions in three open-weight models. We then trace how the models use these concepts on moral dilemmas, both when they answer...

---

### 36. Not All Ambiguities Are Created Equal: Characterizing Latent Ambiguity Signals via Layerwise Probing

**Authors:** Adil Bahaj, Mounir Ghogho

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36855v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36855v1)

**Summary:** Large Language Models (LLMs) typically return a single answer even for ambiguous prompts. We investigate whether information predictive of ambiguity is encoded in pre-answer hidden states by training lightweight probes across decoder layers of frozen Llama and Qwen models (0.8B--9B, base and instruction-tuned) using five benchmarks. Through exhaustive experiments, we demonstrate that: \textbf{(1) Depth:} Probe accuracy peaks in mid-to-late layers; \textbf{(2) Scale:} Performance gains are modest...

---

### 37. CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs

**Authors:** Félix Rosseeuw, Adil Bahaj, Mounir Ghogho

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36830v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36830v1)

**Summary:** Instead of relying on traditional answer variability across query reformulations, we evaluate natural language ambiguity in large language models directly through model-generated clarifications. We hypothesize that vague inputs induce greater uncertainty, manifesting as increased semantic diversity in the clarifying questions an LLM produces. By applying simple semantic similarity metrics to these clarifications without requiring downstream answers, we identified a consistent, model-dependent re...

---

### 38. Sphota-Kosh: Multilingual Byte-Level BPE for Smaller Language Models

**Authors:** Parshva Runwal, Durga Sankari S., Lakshya Saini, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36773v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36773v1)

**Summary:** Existing multilingual tokenizers often struggle to balance vocabulary size and tokenization efficiency across Indic languages, international text, and code. We introduce Sphota-Kosh, a multilingual byte-level byte-pair encoding (BPE) tokenizer designed for smaller language models. Starting from the Mistral-Nemo tokenizer, we prune its vocabulary and extend it with new merges learned from native-script Indic text, while preserving its original pre-tokenizer and decoder. With a vocabulary of 144,0...

---

### 39. Do LLMs Fail for the Same Reason? Diagnosing Reasoning Weaknesses Through Physics

**Authors:** Leyi Tang, Peipei Yang, Peijie Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36769v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36769v1)

**Summary:** When large language models (LLMs) fail on a problem, what does this tell us about their reasoning weaknesses? A model may fail initially but solve the same problem correctly in later attempts. It may also fail on a related problem for a different reason. Physics offers a natural setting for this investigation, combining diverse reasoning challenges with scientific constraints for validation. We introduce PACE (Probe-based Assessment and Characterization of Errors), which audits failures, constru...

---

### 40. FineCtrl-TTS: Fine-Grained Evaluation and Control for Customer-Service Speech Synthesis

**Authors:** Yueyi Chen, Xitong Chen, Yichen Xu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36760v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36760v1)

**Summary:** Customer-service TTS requires natural, speaker-consistent speech, role-appropriate styles, controllable non-verbal events, and realistic dialogue delivery. However, conventional perceptual-quality and speaker-similarity metrics do not directly measure these behaviors. We present FineCtrl-TTS, a model-agnostic framework that combines utterance-level style and pace instructions with token-aligned non-verbal tags. We further construct FineCustomer, comprising 3,135 structured training pairs and 1,0...

---

### 41. Prepare to Commit: Four-State On-Policy Self-Distillation for Proactive Video Response Timing

**Authors:** Wenxuan Zhao, Xiaokun Feng, Rongkang Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36752v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36752v1)

**Summary:** Proactive video assistants often decide at each step whether to respond or remain silent. If an event appears imminent but never occurs, an assistant can ignore the changing evidence and still predict every binary label correctly. We introduce Prepare to Commit (P2C), a four-state controller that can wait, prepare a response, cancel that preparation, or respond. Supervised fine-tuning (SFT) combines binary labels with reviewed four-state annotations. Since only pending preparations can be cancel...

---

### 42. BASH@GermEval Shared Task 2026: Transformer Ensembles for German Harmful Content Detection in Social Media

**Authors:** Max Krüger, Patrick Gustav Blaneck, Christian Rene Thelen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36733v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36733v1)

**Summary:** Harmful content detection in social media is important for supporting moderation and the empirical analysis of online political communication. In German social media, such detection remains challenging because calls to action (C2A), attacks on the liberal democratic basic order (DBO), violence-related content (VIO), and defamatory offenses (DEF) can be expressed indirectly and can be ambiguous. We present team BASH's approaches to the GermEval 2026 Shared Task on Harmful Content Detection in Soc...

---

### 43. How Quiet is an Ant Pissing on Cotton? Metaphor, Creativity and Semantic Emergence in J-Space

**Authors:** Yair Neuman

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36712v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36712v1)

**Summary:** The idea of metaphor as mapping has been challenged by emergentist theories, proposing that metaphors creatively generate meaning rather than map pre-established attributes from a source domain. This paper introduces J-space, a recently identified latent workspace in large language models, as a novel platform for studying this emergence. Limited to an in-depth analysis of a few literary metaphors, I analyze the concepts activated by a metaphor's source and target domains, alone and in combinatio...

---

### 44. Title Anchors Help, Tested Co-occurrence Edges Do Not: A Component Analysis of LLM-Free Entity Graphs on Wikipedia Multi-Hop Benchmarks

**Authors:** Yawar Azad

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36692v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36692v1)

**Summary:** Graph-based retrieval for multi-hop question answering often builds entity graphs with large language models (LLMs). We ask which components of an LLM-free passage-entity graph, built from named-entity mentions and walked with personalized PageRank from dense seeds, improve retrieval. We tested topic-conditioned co-occurrence nulls for edge selection in simplified all-null synthetic corpora at a nominal false-discovery rate (FDR) of 0.10. After tuning on 3,000 previously evaluated questions, we ...

---

### 45. Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus

**Authors:** Zou Li, Jinzhi Liao, Hao Guo, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36631v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36631v1)

**Summary:** LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball from low to high, a rise often started by habitual skeptics (users who doubted in earlier events). Compared with the same real users, LLMs given a profile flatten the doubt gap between habitual skeptics and others, while those reading past comments caricature it. Simulated crowds doubt too early, damping the snowball or overshooting it once offic...

---

### 46. What Do Named Embedding Scores Measure? A Framework for Validating Their Interpretation in Psychological Measurement

**Authors:** Jinsong Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36608v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36608v1)

**Summary:** Psychometrics measures people from their responses but usually describes the materials they respond to by experts' codes or word counts. Named scores derived from text embeddings describe each text on many named coordinates, yet the usual evidence, accurate prediction of item difficulty, reproducibility and correspondence with learners' responses, would remain unchanged if the names were reassigned. This study proposes a framework of three perspectives, Foundation, Interpretation and Application...

---

### 47. Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent

**Authors:** Qize Yu, Yue Chen, Hongming Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36607v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36607v1)

**Summary:** Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, live mid-task voice steering, and near-instantaneous action responsiveness, yet it remains closed-source while open efforts only wrap off-the-shelf models. Training an open-source native full-duplex voice CUA is hard becaus...

---

### 48. One Model, Two Roles: Integrating Input Moderation into Conversational Language Models

**Authors:** Çağrı Yeşil

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36593v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36593v1)

**Summary:** Deployed large language models (LLMs) are usually protected by a separate guard model that classifies each request before the assistant answers. This dual-model design introduces additional memory requirements, inference computation, and operational complexity, as both networks must be deployed and maintained. We ask whether one model can do both jobs. We fine-tune Qwen3-1.7B to begin every response with a short safety tag, <safety>safe|unsafe</safety>, that classifies the user's request, follow...

---

### 49. Why Can More Uncertain Language Models Generate Less Diverse Outputs?

**Authors:** Hangyu Liu

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36575v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36575v1)

**Summary:** Increasing token entropy is a common way to encourage exploration in on-policy RL, yet it does not guarantee more diverse rollouts. The reason is that local randomness is not global diversity: when effective memory is limited, next-token prediction becomes more uncertain (higher token entropy), but long-range correlations weaken. Without cross-token consistency, local lexical fluctuations average out over a sequence, making word frequencies more similar across responses. In a two-source Bernoull...

---

### 50. Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability

**Authors:** Zeyu Zhang, Yutong Ke, Yansu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36559v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36559v1)

**Summary:** Large language models (LLMs) have demonstrated remarkable progress in various domains, but their increasing capabilities have also introduced various safety concerns. One such concern is verbatim memorization, which can lead to serious risks of privacy and copyright problems. Although previous studies have investigated the mechanisms underlying verbatim memorization and proposed corresponding mitigation strategies, methodological limitations have led prior studies to focus primarily on attention...

---

## cs.CV

**50 papers**

### 1. EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

**Authors:** Kyungwon Cho, Byungjun Kim, Shengze Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37754v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37754v1)

**Summary:** In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video...

---

### 2. ConvNets Beat Transformers in Parameter-Matched Looped Vision Models

**Authors:** Chaohao Yang, Jin Hong Moon, Anand Bhattad

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37755v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37755v1)

**Summary:** Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to interact in a single layer, a conventional ConvNet typically requires many layers to do the same. Looping offers a simple solution. By repeatedly applying the same local filters, the receptive field grows with every pass, with no additional layers or parameters. We introduce Looped ConvNeXt, a ConvNeXt V2...

---

### 3. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation

**Authors:** Minghui Guo, Linghao Liu, Meng Luo, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37753v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37753v1)

**Summary:** Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production. The harness packages production knowledge as 99 Skills and seven Pipelines over 33 ...

---

### 4. CoWTracker2: Motion-Aware Sparse Point Tracking by Warping

**Authors:** Zihang Lai, Tom Monnier, Andrea Vedaldi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37752v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37752v1)

**Summary:** Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to sparse tracking. The key is to restore the local context that sparse tracking loses by co-tracking support points around the queries. We use the fact that warping preserves raw image features to predict whether e...

---

### 5. Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

**Authors:** Chongjun Tu, Wei Cheng, Peng Ye, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37744v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37744v1)

**Summary:** Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained M...

---

### 6. VOVR: Effective Vision-Only Video Restoration

**Authors:** Yujing Sun, Rongyuan Wu, Lingchen Sun, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37737v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37737v1)

**Summary:** Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of the T2I or T2V backbones, even finetuned on low-quality (LQ) and high-quality (HQ) paired data, can m...

---

### 7. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction

**Authors:** Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37736v1)

**Summary:** Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface ma...

---

### 8. Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies

**Authors:** Adnan Faisal, Shiti Chowdhury, Ajwad Abrar

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37735v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37735v1)

**Summary:** Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupational stereotypes and reinforce traditional social roles through imbalanced representations of gender, age, and race. Although previous studies have examined demographic bias and mitigation, integrated evaluations across model architectures, demographic classifiers, and prompting contexts remain limi...

---

### 9. CompSteer: Controllable Video Compositing via Spatiotemporal Interaction Maps

**Authors:** Peiqing Yang, Yijun Li, Qing Liu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37723v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37723v1)

**Summary:** Video compositing aims to seamlessly integrate foreground (FG) and background (BG) footage captured under different conditions. Achieving realistic composites requires modeling bidirectional FG-BG photometric interactions: the BG lighting determines how different parts of the FG appear, while the FG induces effects such as shadows and reflections on the BG. Existing methods often focus on one direction or implicitly rely on generative priors, without explicitly modeling or controlling these inte...

---

### 10. Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking

**Authors:** Zeyuan Yang, Jiaben Chen, Yuncong Yang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37717v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37717v1)

**Summary:** During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decisions requires understanding both the user's intent and the evolving visual context. We present Bandera, a cascaded multimodal full-duplex system that decouples reasoning from real-time turn-taking. A vision-language model interprets user requests and specifies what visual events to monitor, while a sep...

---

### 11. Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing

**Authors:** Gal Fiebelman, Ishay Be'ery, Ianir Ideses, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37715v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37715v1)

**Summary:** Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth. We present Camsistency, a training-free framework that adds no geometry estimation to the backbone,...

---

### 12. Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models

**Authors:** Yansong Zhu, Shaohao Rui, Xiaofeng Mao, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37707v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37707v1)

**Summary:** Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return. Existing memory metrics can assign similar scores to distinct recovery failures. We introduce a phase-aware evaluation protocol that separately measures entity reappearance, identity consistency, and post-re-entry temporal stability. Using this protocol, we find that recovery failures persist even ...

---

### 13. Shape from Radar: Panoramic Point Splatting for 3D Geometry and Novel Views from Rotating mmWave Radar Apertures

**Authors:** Adnan Armouti, Rajalakshmi Nandakumar

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37699v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37699v1)

**Summary:** Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry. Rotating radar apertures instead record hundreds of 360-degree views. Existing differentiable radar renderers synthesize novel views and geometry but render only real-valued power and ignore the rotating aperture's phase coherence and image formation. Signal processing methods recover geometry bu...

---

### 14. VoxWM: A Self-Evolving Voxel World Model

**Authors:** Xingjian Tian, Zhehan Tan, Hongyi Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37697v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37697v1)

**Summary:** Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addres...

---

### 15. Frontier Models are Strong Closed-Loop Drivers

**Authors:** Liangyu Zhong, Joachim Sicking, Yi Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37685v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37685v1)

**Summary:** Recent advances in frontier vision-language models (VLMs) have demonstrated their potential for embodied decision-making, yet their capabilities in closed-loop driving remain largely unexplored. In this work, we systematically evaluate frontier generalist VLMs such as GPT-6.2-Astra and Claude Fable 5.2 as standalone driving agents without driving-specific fine-tuning or architectural modifications. Using a natural-language interface that translates visual observations and navigation instructions...

---

### 16. Source-Relative Conditioning for Learning Solution Operators in Heterogeneous Media

**Authors:** Junheng Gao, Qi Xie, Jiangjun Peng

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37678v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37678v1)

**Summary:** A surrogate for a localized source must predict how the entire solution field changes when the source moves. We study how to communicate the source position to a convolutional network that also receives a heterogeneous coefficient field. At each of five resolutions, we map the signed displacement from the source to each feature location into channelwise multipliers. We compare this construction with broadcasting a learned source vector at the same five sites in a quarter-turn equivariant archite...

---

### 17. Trust, but Countersign: Building the Laboratory Around Pathology Agents

**Authors:** Wenhao Zhang, Zhongliang Zhou, Yi Ping, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37636v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37636v1)

**Summary:** When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that search independently of the agent's own account? With the search record fixed, 12 of 15 evaluable LLM judges gave incorrect answers higher scores on average after we added an unsupported claim of complete screening. To address this problem, we draw on the division of labor in a pathology laboratory, ...

---

### 18. MORSE: Moving-Object Segmentation and Metric Localization via Radar-Visual Bundle Adjustment

**Authors:** Astik Srivastava, Avinash Sharma, Madhava Krishna

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37628v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37628v1)

**Summary:** In this work we propose MORSE, a real-time pipeline for simultaneous moving object segmentation (MOS), ego motion estimation and mapping that utilizes radar, stereo images and an optional IMU. Radar Doppler measures metric ego velocity independently of vision, so ego motion and object velocities can be estimated in sequence. Doppler also makes the stereo scale observable, so a stereo calibration error is corrected online. This also enables robust localization in visually degenerate environments ...

---

### 19. RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping

**Authors:** Bo Yan, Qianhong Zhao, Peng Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37619v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37619v1)

**Summary:** World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model. However, additional rounds can keep lowering the predicted goal cost while the executed plan gets worse. Choosing the number of rounds for a new task is difficult, because tuning it requires success labels or scene resets, and stopping rules that monitor the predicted cost keep searching as long as that cost fall...

---

### 20. Evidence Grounding Without the Global Caution Shortcut

**Authors:** Leiyue Chen, Hailun Xu, Kun Xu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37616v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37616v1)

**Summary:** Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.   We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate wi...

---

### 21. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation

**Authors:** Wangyu Feng, Ziyu Chen, Zheyuan Yang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37602v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37602v1)

**Summary:** We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known...

---

### 22. CooperTrace: Cooperative Multi-Modal End-to-End Motion Prediction via V2X Communication

**Authors:** Bo Wu, Dylan Wong, Jerry Li, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37560v1)

**Summary:** Modern autonomous driving stacks transition from modular pipelines to end-to-end learning frameworks. Equipped with diverse sensing modalities, autonomous vehicles are increasingly robust to sensor degradation and long-tail events. In the meantime, leveraging Vehicle-to-everything (V2X) communication, recent cooperative autonomy research also expands from perception to downstream tasks, demonstrating the benefits of situational awareness beyond individual sensing range. However, it is unclear ho...

---

### 23. Wasserstein-Barycenter Parts for Robust Visual Retrieval

**Authors:** Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37547v1)

**Summary:** Visual retrieval has to work under severe nuisance more and more often, where changes in sensor, viewpoint or modality alter the pixels but not the identity of the target. Such changes wash out texture and colour, while the layout of recurring local parts often survives. Part-based methods already find these parts, but they usually summarise each part with a single mean vector, the slot mean. We argue that this is insufficient: after this averaging step only the part mean is retained, which is n...

---

### 24. Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization

**Authors:** Zizhuo Li, Yifan Lu, Jiajun Le, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37525v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37525v1)

**Summary:** 3D Gaussian Splatting (3DGS) has emerged as a powerful scene representation for visual localization, enabling direct matching between 2D image keypoints and 3D Gaussian primitives as well as efficient rendering for pose refinement. Existing direct matching methods typically assign the center of a matched Gaussian to the query keypoint. However, a Gaussian represents a volumetric region, and its center generally differs from the observed scene point. That is to say, a correct Gaussian match can t...

---

### 25. RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

**Authors:** Xingwu Zhang, Jingyi Zhang, Yuxi Wei, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37516v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37516v1)

**Summary:** Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesse...

---

### 26. PACE: Probabilistic Atom Coding and Entropy-Aware Selection for Zero-Shot Codebook-Based Video Compression

**Authors:** Mattia Mondino, Gabriele Spadaro, Marco Grangetto, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37478v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37478v1)

**Summary:** Zero-shot codebook-based video codecs turn a pretrained diffusion model into a codec. At every denoising step, the encoder selects a few noise vectors, called atoms, from a codebook shared with the decoder. Their indices and signs form the bitstream and steer the denoising toward the input video. Existing codecs, such as GVCC, write these indices and signs with fixed-length codes, so every selection costs the same number of bits. They also select the atoms only by their alignment with the residu...

---

### 27. GICE: Generalized Image Contrast Enhancement with Diffusion Priors

**Authors:** Ruodai Cui, Shuaizheng Liu, Rongyuan Wu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37444v1)

**Summary:** Real-world photographs often exhibit mixed contrast degradations induced by challenging illumination conditions (e.g., low light, backlighting, and over-exposure), together with local corruptions such as noise, blur, and compression artifacts, reducing visibility and obscuring fine image details. Most existing methods target a single enhancement setting, which, however, often leads to brittle behavior when multiple degradations coexist within an image. In this work, we present Generalized Image ...

---

### 28. LAMP: Language-Modulated Geometric Preservation for Multi-Modal Object Re-Identification

**Authors:** Shuying Li, Chao Su, Yongxiang Li, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37443v1)

**Summary:** Multi-modal object Re-Identification (ReID) aims to achieve robust all-weather perception by leveraging complementary information across heterogeneous modalities. However, existing fusion methods often overlook modality quality differences, while point-wise feature alignment can suppress discriminative information and introduce cross-modal inconsistencies. We propose LAMP, a unified framework that combines language-modulated control with geometry-consistent alignment. A Semantic-Assisted Feature...

---

### 29. MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers

**Authors:** Andrew Bond, Hakan Çapuk, Riad Shahbazov, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37440v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37440v1)

**Summary:** Many pretrained vision transformers produce representations that can be decoded into structured outputs through their task-specific heads. For example, VGGT maps a shared representation to depth maps, camera poses, and 3D point maps. We show that these representations can themselves be generated directly, turning a pretrained transformer into a generative model whose existing frozen heads decode the generated samples. We introduce MIRAGE (Multi-modal Implicit Representation Aligned GEneration), ...

---

### 30. AURA: An Autonomous Retouching Agent with Photographic Visual Thinking

**Authors:** Shuaizheng Liu, Fangzhou Han, Jiarong Liao, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37436v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37436v1)

**Summary:** Professional image retouching is a sequential and reasoning-driven process. Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual outcome. Recent MLLM-empowered retouching agents either predict global parameters or respond to user-provided retouching instructions. Although showing impressive results, they lack the capacity for auto...

---

### 31. POT-RAG: Patch-Level Optimal Transport for Retrieval-Augmented Long Video Generation

**Authors:** Zhizun Zeng, Dongsheng Wang, Dandan Guo, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37429v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37429v1)

**Summary:** Retrieval-augmented (RAG) long video generation has recently attracted increasing attention for its ability to maintain temporal coherence by incorporating relevant historical information under a limited context budget. However, existing learning-based retrieval approaches often rely on frame-level representations and carefully designed training objectives, potentially overlooking fine-grained spatiotemporal information and introducing dependence on task-specific supervision. In this paper, we p...

---

### 32. DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset

**Authors:** Xiang Li, Wenhui Song, Chao Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37418v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37418v1)

**Summary:** Dynamic 3D Gaussian Splatting (3DGS) is becoming an important representation for dynamic scene rendering and reusable 3D content. Yet most existing dynamic-scene resources are released as videos or synchronized multi-view observations rather than as native Gaussian assets. This limits their utility for asset-level studies, where researchers operate directly on reconstructed dynamic Gaussian primitives and would otherwise need to introduce an additional reconstruction and export stage before any ...

---

### 33. CARE3R: Contact-Aware Feed-Forward 3D Reconstruction for Surgical Endoscopy

**Authors:** Beilei Cui, Yiming Huang, Zhiwei Fang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37408v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37408v1)

**Summary:** Three-dimensional reconstruction from endoscopic video supports surgical planning, intraoperative navigation, augmented visualization, and robotic assistance. Yet a reconstruction can be accurate pixel by pixel and still place the instrument tip at the wrong distance from the tissue. Three variants trained with different forms of instrument supervision have nearly identical depth, pose, and reconstruction scores, including similar tissue depth errors on the stereo validation clips. Yet their con...

---

### 34. Self-Authenticating Diffusion Watermarking for Provenance Verification and Tamper Localization

**Authors:** Xiaoxi Kong, Jiajie Wu, Qi Chang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37383v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37383v1)

**Summary:** Diffusion watermarks enable robust provenance verification for AI-generated images. However, this desirable robustness can also create attribution ambiguity: a maliciously edited image may remain linked to its original source, causing provenance evidence to be mistaken for evidence of content integrity. A watermark payload is embedded by retaining or swapping pairs of initial latent values, preserving the latent value multiset and empirical marginal distribution. During decoding, inverted latent...

---

### 35. VAgentX: Unifying Video Agent Capabilities and Evaluation

**Authors:** Yuxi Chen, Yingrui Wang, Yan Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37373v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37373v1)

**Summary:** Specialized video agents tell multi-shot stories through structured production workflows, and general-purpose agent harnesses can now load such workflows as reusable skills. Benchmarks that score only the final video cannot tell whether these mechanisms survive the transfer, or what an agent does once generation goes wrong. We introduce VAgentX, a process-aware benchmark for video-generation agents built on 150 original task specifications and on repair cases derived from 30 base films. It cover...

---

### 36. Foundation Models and Natural Benchmarks for Image Vertical Federated Learning: When Is One Upload Enough?

**Authors:** Xavier Desprez, Oudom Kem

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37342v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37342v1)

**Summary:** Few public image datasets are naturally partitioned across parties, so image vertical federated learning (VFL) methods are mostly evaluated on synthetic splits of centralized datasets. Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. We curate three natural benchmarks from existing datasets, in which parties hold different observations of each entity (satellite revisits, two satellite sensors, and ...

---

### 37. CourtCode: When and What - Thinking with a Spatiotemporal Code for VLM-Grounded Basketball Event Understanding

**Authors:** Zhengyi Lu, Aswini Sivakumar, Lanyu Xu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37331v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37331v1)

**Summary:** Understanding an untrimmed basketball broadcast means answering, for every event, when it happens and what it is. Existing approaches remain limited. Traditional sports pipelines are domain-specific and closed-taxonomy, while vision-language models (VLMs) struggle with multi-player geometry and long inputs. Recent "spatial code" approaches capture static frames but omit event dynamics and temporal boundaries. We propose CourtCode, which reasons over a spatiotemporal code compiled by a training-f...

---

### 38. Procedural Small-Body Generation and Camera-Driven Image Modeling

**Authors:** Umberto Mondini, Paolo Panicucci, Oscar Fuentes-Muñoz, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37317v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37317v1)

**Summary:** Small-body missions rely on their cameras for both science and navigation. Images may be used to reconstruct the shape of the target, count its boulders, map its albedo, and estimate the position of the spacecraft. Before arrival, however, most characteristics of the target are unknown. Ground-based observations may constrain its spin state, a coarse shape, and its spectral type, but cannot resolve its surface. The unknown characteristics cannot be transferred from visited bodies either, since t...

---

### 39. Invalid Depth Is Not Missing Depth

**Authors:** Yucheng Xiao, Tinghe Zhang, Haojia Xiang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37311v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37311v1)

**Summary:** A missing depth measurement is not a measurement of zero. Common RGB-D pipelines for unseen object instance segmentation encode invalid pixels as XYZ=(0,0,0), placing them at the optical centre. On OCID and OSD, 11-24% of pixels lack depth, whereas the synthetic training data are complete. Controlled interventions within frozen checkpoints show that invalid-depth handling can confound robustness comparisons. In UCN with validity filtering disabled, removing just 0.5% of valid pixels independentl...

---

### 40. Ego4Wrist: What the Wrist Sees from Egocentric Videos

**Authors:** Tomoya Kaichi, Daichi Yashima, Ryosuke Watanabe, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37306v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37306v1)

**Summary:** Wrist-mounted observations provide detailed visual information about hand-object interactions and are widely used in robot manipulation policies. However, despite the growing availability of human egocentric videos for manipulation learning, most are captured from head-mounted cameras, leaving wrist-view videos comparatively scarce. To address this gap, we propose Ego4Wrist, a framework that leverages head-mounted egocentric recordings for human wrist-view video synthesis, enabling existing data...

---

### 41. SERA-D: Mapping Canopy Height Change Directly from Sentinel Time Series

**Authors:** Thomas Boudras, Ibrahim Fayad, Jean-Pierre Wigneron, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37275v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37275v1)

**Summary:** Monitoring forest growth and disturbances is essential for carbon accounting and forest management. Most products derived from satellite imagery map tree cover loss as a binary label at 10 to 30 m resolution. They largely miss small disturbances and do not capture vertical growth. Other products compare canopy height maps predicted at different dates, but this approach is often affected by noise in the individual predictions. We present SERA-D, a deep learning super-resolution model that directl...

---

### 42. LatentTrack: Structured Latent Reasoning for Embodied Visual Tracking

**Authors:** Yuan Tang, Kaiwen Zhang, Chonglin Sun, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37273v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37273v1)

**Summary:** In embodied visual tracking (EVT), robots reason over scenes, target history, and actions to follow a language-specified person amid occlusions and distractors. Textual chain-of-thought (CoT) supports such reasoning at a decoding cost; compact localization or target-selection outputs lack intermediate semantic supervision. We present LatentTrack, a structured latent CoT framework that represents scene analysis, history summary, tracking progress, and action reasoning with four role-specific late...

---

### 43. Beyond i.i.d. Streams: Exploiting Label Persistence in Test-Time Adaptation of Vision-Language Models

**Authors:** Meghna P Ayyar, Jenny Benois-Pineau, Akka Zemmari

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37250v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37250v1)

**Summary:** Test-time adaptation (TTA) enables vision-language models such as CLIP to adapt to distribution shifts using unlabelled test images. Recent training-free adapters update their state after each image but are typically evaluated on i.i.d. streams, obtained by shuffling the test set. Test images need not arrive in a random order, and consecutive images can share a label, a property we call label persistence. To exploit this structure, we propose Persist, a lightweight Bayesian filter that models la...

---

### 44. What Do MRI Pixels Add to Vestibular Schwannoma Growth Prediction? Paired Tests of Image Content and Growth Labels

**Authors:** May Mei

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37247v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37247v1)

**Summary:** A convolutional network can alter a growth forecast with blank inputs. What does MRI add? Given released vestibular schwannoma masks, we fitted separate models for UCSD (115 pretreatment intervals, 63 patients) and MC-RC2 (82 surveillance intervals, 36 patients). Earlier five-fold image model evaluations covered all 99 patients and 73 others later reserved for validation or testing and excluded here. For each growth definition we froze its geometry model, paired four corrections across 20 seeds ...

---

### 45. Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation

**Authors:** Jiyuan Xu, Jiahao Nie, Shuai Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37236v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37236v1)

**Summary:** Referring video object segmentation requires identifying a language-specified target and preserving its identity throughout a video. However, mean segmentation accuracy alone provides limited insight into system reliability and the sources of failure. In this work, we investigate target preservation in a multimodal large language model-based pipeline by tracing frame-level proposals, reference masks, and propagated predictions. We find that reference errors often originate before mask generation...

---

### 46. vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models

**Authors:** Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37224v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37224v1)

**Summary:** Image-to-video generation is now a commercial product category, yet the leaderboards that rank these models remain easy to game and hard to interpret: public prompt suites leak into training data, and centralized human arenas can be cherry-picked or quietly steered. We introduce vFedBench, a federated, auditable image-to-video benchmark, in which independent institutions generate private test items from a shared seeded prompt template, collect blind pairwise votes alongside an eight-item failure...

---

### 47. InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification

**Authors:** Wei Yao, Jing Xia, Ziwei Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37219v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37219v1)

**Summary:** Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead. Visual token pruning offers a promising approach to improving inference efficiency. \rev{Beyond reducing token count, efficient VLA inference requires maximizing information gain for action prediction under constrained visual token budgets.} In this paper, we introduce InfoGainVLA, an action guided multi-view sparsificatio...

---

### 48. CER: Generative Referring Expression Grounding as Compositional Evidence-Guided Ranking

**Authors:** Jiaqi Wu, Jianhua Liu, Kangqing Shen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37216v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37216v1)

**Summary:** Referring expression comprehension localizes the image region that jointly satisfies a natural-language description. Existing proposal-based visual grounding methods typically feed the complete expression together with all candidate regions into a vision-language model and compress each candidate into a single matching score. When the expression contains multiple interdependent conditions, however, these conditions compete within a single forward decision: the model may base its prediction on on...

---

### 49. 3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis

**Authors:** Suhyeon Ha, Woobin Im, Woo Jae Kim, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37198v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37198v1)

**Summary:** Recent advances in 3D scene synthesis based on Neural Radiance Fields (NeRF) and 3D Gaussian Splatting (3DGS) raise concerns about their potential misuse in fraudulent operations, such as deepfake crimes involving photorealistic yet malicious face swapping and scene manipulation. To counter this threat, we first ask whether rendered imagery carries an intrinsic spectral characteristic that separates it from camera-captured photographs. Our analysis across various NeRF/3DGS methods reveals that r...

---

### 50. DriftRect: Selective Trajectory Rectification for Faithful Flow-Based Image Editing

**Authors:** Xiaotian Zheng, Zhenbo Yu, Jimin Dai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37181v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37181v1)

**Summary:** Text-guided image editing aims to follow target instructions while preserving unrelated source content. Inversion-free methods enable direct editing but may introduce unwanted changes, whereas inversion-based methods can better preserve source structure at the cost of editing flexibility. We propose DriftRect, a selective trajectory rectification framework that combines the strengths of both approaches. DriftRect retains the native source-target velocity difference as its editing drive and uses ...

---

## cs.LG

**50 papers**

### 1. Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

**Authors:** Chongjun Tu, Wei Cheng, Peng Ye, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37744v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37744v1)

**Summary:** Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained M...

---

### 2. DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin

**Authors:** Mehrdad Mohammadi, Douglas G. Simpson

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37718v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37718v1)

**Summary:** Dynamic prediction in longitudinal studies often conditions on age or disease duration measured from an estimated rather than observed origin, leading to systematic timing errors. We propose distributional registration (DReg), a modular approach that constructs a calibrated age from pre-landmark biomarker histories before modeling residual event risk. The method aligns individual biomarker histories with age-indexed population templates through a weighted maximum mean discrepancy criterion betwe...

---

### 3. FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding

**Authors:** Marianne Arriola, Yonggan Fu, Nicolai Oswald, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37709v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37709v1)

**Summary:** Standard speculative decoding methods typically rely on lightweight auxiliary drafters whose limited capacity can constrain proposal quality. We introduce FuseSpec, a speculative decoding framework that uses the target model itself to verify the current proposal and draft next-round proposals in a single forward pass. Our framework equips the frozen target model with a LoRA adapter that enables parallel token drafting. Our key insight is that features already produced during drafting, such as dr...

---

### 4. VoxWM: A Self-Evolving Voxel World Model

**Authors:** Xingjian Tian, Zhehan Tan, Hongyi Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37697v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37697v1)

**Summary:** Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addres...

---

### 5. Learning Conditional and Joint Transmitter Placement from City Maps

**Authors:** Çağkan Yapar

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37681v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37681v1)

**Summary:** Transmitter placement is usually solved by search, from classical optimization to reinforcement learning, which evaluates a propagation model for many candidate deployments of every new map. We instead train networks to place interacting transmitters directly from the city map, so that a new map needs no search beyond ranking a shortlist of candidates. We study adding a transmitter next to an existing one whose radio map is known (conditional placement) and placing two transmitters jointly. For ...

---

### 6. Source-Relative Conditioning for Learning Solution Operators in Heterogeneous Media

**Authors:** Junheng Gao, Qi Xie, Jiangjun Peng

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37678v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37678v1)

**Summary:** A surrogate for a localized source must predict how the entire solution field changes when the source moves. We study how to communicate the source position to a convolutional network that also receives a heterogeneous coefficient field. At each of five resolutions, we map the signed displacement from the source to each feature location into channelwise multipliers. We compare this construction with broadcasting a learned source vector at the same five sites in a quarter-turn equivariant archite...

---

### 7. OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths

**Authors:** Lorenzo Benedetti, Simone Magistri, Aniello Panariello, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37670v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37670v1)

**Summary:** Task vectors encode task-specific adaptations as layer-wise differences between fine-tuned and pre-trained model weights. Existing re-basin methods transfer task vectors from a source to a target architecture by aligning layer representations, but rely on predefined layer correspondences when model depths differ. To relax this constraint, we extend these methods with a weighted formulation that assigns correspondence weights between source and target layers. For each target layer, these weights ...

---

### 8. Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection

**Authors:** Ahmed Mujtaba, Gleb Radchenko, March Masana, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37660v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37660v1)

**Summary:** Federated distillation enables collaborative learning across heterogeneous client models by exchanging soft labels on a shared proxy dataset. Advanced methods employ density-ratio estimators to learn each client's data distribution and filter out-of-distribution (OOD) proxy samples, adding a distribution-learning stage whose cost grows from linear to cubic with the number of samples, overloading resource-constrained edge platforms. We propose Fed-OOD, which applies post-hoc OOD detection to prox...

---

### 9. PurpAgent: Integrating Security Reasoning into Coding Agents

**Authors:** Yifeng Ding, Zhe Wang, Haoyu Zhai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37651v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37651v1)

**Summary:** Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security ...

---

### 10. Unified Adversarial Discovery of Discrete and Continuous Symmetries

**Authors:** Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37641v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37641v1)

**Summary:** Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about them a priori (their group structure and whether they are continuous or discrete). Such symmetries must, therefore, be discovered from data directly. Existing discovery methods, adversarial or generative, require the symmetry regime to be specified in advance, or require some user-provided hypothesis...

---

### 11. RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping

**Authors:** Bo Yan, Qianhong Zhao, Peng Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37619v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37619v1)

**Summary:** World-model planners choose a robot's actions by refining candidate action sequences over a fixed number of search rounds, and each round evaluates every candidate with the world model. However, additional rounds can keep lowering the predicted goal cost while the executed plan gets worse. Choosing the number of rounds for a new task is difficult, because tuning it requires success labels or scene resets, and stopping rules that monitor the predicted cost keep searching as long as that cost fall...

---

### 12. Evidence Grounding Without the Global Caution Shortcut

**Authors:** Leiyue Chen, Hailun Xu, Kun Xu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37616v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37616v1)

**Summary:** Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.   We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate wi...

---

### 13. AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference

**Authors:** Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37607v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37607v1)

**Summary:** Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the receiver's context. Moreover, the receiver may need only part of the message during decoding. KV handoff therefore poses two receiver-side resource decisions: where to spend recomputation and which transferred entries to ...

---

### 14. Jet Geometry and Ratchet Flow: A Scale-Native Analysis of Neural Networks

**Authors:** Takuo Hamaguchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37603v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37603v1)

**Summary:** What geometry do neural networks natively inhabit? Smooth-manifold calculus breaks down across activation kinks and unit symmetries, splitting learning into three apparent paradoxes: how discrete updates extract features across depth from blind randomness, why overparameterized networks generalize, and why the same architecture memorizes random labels effortlessly yet generalizes on structured tasks. Continuum limits---infinite width, infinitesimal steps, and uniform hypothesis suprema---fragmen...

---

### 15. Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

**Authors:** Shengda Fan, Zihao Tang, Shengze Huang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37570v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37570v1)

**Summary:** Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Emp...

---

### 16. When Do System One Models Pay Off? Diagnosing and Adapting Typed Decision Models for Code-Mixed Classification

**Authors:** BHVSP Subrahmanyam, Neeraj Choudhary, C Krishna Mohan

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37559v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37559v1)

**Summary:** Typed decision models, often called System One models, return a probability for each of several described options, so they need no training labels. With a few labels, practitioners could instead fine-tune a small encoder. We ask when the typed model pays off, using 13 code-mixed classification datasets in 8 language pairs. English versions of the messages fix only 12-37% of zero-shot errors. On multiclass tasks, most errors that persist repeat the same wrong label, suggesting the models misapply...

---

### 17. Wasserstein-Barycenter Parts for Robust Visual Retrieval

**Authors:** Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37547v1)

**Summary:** Visual retrieval has to work under severe nuisance more and more often, where changes in sensor, viewpoint or modality alter the pixels but not the identity of the target. Such changes wash out texture and colour, while the layout of recurring local parts often survives. Part-based methods already find these parts, but they usually summarise each part with a single mean vector, the slot mean. We argue that this is insufficient: after this averaging step only the part mean is retained, which is n...

---

### 18. Value Anchored Reinforcement Learning in Many-Agent Systems

**Authors:** Bikramjit Banerjee, Madan K. C

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37546v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37546v1)

**Summary:** Mean-field RL and its variants have served as a foundation for scalable learning in many-agent systems. We note this approach has built-in assumptions of homogeneity (in the agents' knowledge of the joint action space) and that agents are able to observe the mean-field distribution. We propose a radically different approach--Value Anchored Master Equation-based modeling of joint actions (VAME)--that relaxes these assumptions. Instead of observing/estimating other agents' actions or the mean-fiel...

---

### 19. Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training

**Authors:** Andrea Miele, Riccardo Tripodi, Robin Faro, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37545v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37545v1)

**Summary:** We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about $2\times10^{21}$ FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped,...

---

### 20. GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing

**Authors:** Hong Liu, Junhan Shi, Lin Niu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37542v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37542v1)

**Summary:** DeepSeek Sparse Attention (DSA) attends to only a few keys per query, but its indexer still scans the entire prefix for every query. This scan can dominate long-context prefill. Reusing selections across layers or activating fewer indexer heads offers speedups bounded by the number of layers or heads, respectively. Filtering key blocks trades summary resolution for recall. Sharing a scan across neighboring queries has no such fixed architectural limit: the group size can vary with query similari...

---

### 21. Sparse Quantum Linear Bandits with Polylogarithmic Regret

**Authors:** Jiarui Hu, Wenzhi Chen, Lijun Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37509v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37509v1)

**Summary:** We study sparse linear bandits with an unknown $s$-sparse parameter $θ\in\mathbb{R}^d$ under quantum reward access, where the learner queries actions through oracles that encode reward distributions. For rewards with variance at most $σ^2$, quantum mean estimation (QME) estimates a reward mean to accuracy $\varepsilon$ using $\widetilde{O}(σ/\varepsilon)$ oracle queries, compared with $\widetilde{O}(σ^2/\varepsilon^2)$ samples for classical estimation. We study how this reduction in query comple...

---

### 22. Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents

**Authors:** Fabio Giampaolo, Stefano Izzo, Sara Amitrano, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37502v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37502v1)

**Summary:** How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights to change is central to this process, less is known about how agents determine the strength of an intervention. Machine unlearning offers a natural setting for studying this question, since removing the influence of some...

---

### 23. Sequential Data Assimilation using Rolling Diffusion Models with Editable History

**Authors:** Weibin Chen, Taos Transue, Bohan Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37501v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37501v1)

**Summary:** Data assimilation (DA) combines dynamical models with observations to estimate the hidden states of complex systems. Classical methods such as the ensemble Kalman filter struggle under highly non-Gaussian dynamics, while existing diffusion-based approaches are either fixed-window smoothers or bias-prone online filters. We introduce Rolling Diffusion Data Assimilation (RDA), which uses rolling diffusion models for forecasting, and assimilating data sequentially by guiding the denoising process wi...

---

### 24. Square-Root Bounds for Strong Regret and Violation in Linear CMDPs without Strict Feasibility

**Authors:** Zihan Zhou

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37497v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37497v1)

**Summary:** We study online learning in linear constrained Markov decision processes when the utility target can equal the largest attainable utility. We bound strong regret and strong constraint violation, which count reward and utility shortfalls separately in each episode. With one observed trajectory per episode, our algorithm achieves $\widetilde{O}(d^{5/2}H^2\sqrt{K})$ for both criteria with high probability, simultaneously over all episode counts $K$, where $d$ is the feature dimension and $H$ the ho...

---

### 25. Scaling Graph Neural Bandits to Million-Molecule Virtual Screening

**Authors:** Zakaria Shams Siam, Yongchan Hong, Vsevolod Katritch, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37496v1)

**Summary:** Molecules are naturally represented as graphs, making graph neural networks well suited for virtual screening. However, scaling graph-bandit methods to millions of molecules remains computationally challenging. Graph neural network phased elimination (GNN-PE) is theoretically grounded but repeatedly retrains its model and rescans the entire candidate pool for uncertainty-based exploration and confidence-based elimination. We introduce ScaleGNN-PE, which makes phased-elimination graph bandits pra...

---

### 26. Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment

**Authors:** Akshat Naik, Thierry Blankenstein, Aditya Sinha, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37493v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37493v1)

**Summary:** As LLM agents work longer with less supervision, oversight increasingly depends on monitors to detect scheming. Prior work typically employs scheming monitors that run asynchronously after the trajectory has completed, at which point harm may be irreversible. We build online black-box, action-only monitors that assess trajectories as they unfold. For this purpose, we construct a pipeline to augment datasets with per-step labels, and introduce timely metrics that credit a flag only while the harm...

---

### 27. Non-parametric diffusion models for proteins

**Authors:** Wujie Wang, Junhao Xiong, Liam Bai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37480v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37480v1)

**Summary:** Most modern generative protein design methods rely on neural networks. Can new proteins instead be generated directly from data? Diffusion models offer a natural setting for non-parametric generation: recurring local geometry in proteins can guide denoising across scales without copying training structures. We introduce OracleDiff, a family of protein diffusion models that constructs an approximate denoiser from known structures. At each step, OracleDiff retrieves and averages fragments across u...

---

### 28. Visibility Patterns as a Source of Identifiability in Causal Representation Learning

**Authors:** Shang Gao, Bernhard Sick

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37461v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37461v1)

**Summary:** Partial observability can make a system's current state harder to estimate. Yet the pattern of partial observations can help identify the causal factors that make up that state. We show that changing which factors are measured together can make them individually identifiable even when each factor is measured just as often as before. We study a class of nonlinear systems in which each channel measures a known subset of factors. The channels sometimes cover the full state, and the noise terms are ...

---

### 29. Duality-Based Neural Warm Starts for TV-Minimization

**Authors:** Alex Kaltenbach, Tatjana Schreiber

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37449v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37449v1)

**Summary:** In this paper, we construct primal-dual neural warm starts for the nonsmooth total variation (TV) minimization problem. An edge-based primal-dual graph neural network predicts admissible primal-dual pairs in the Crouzeix--Raviart/Raviart--Thomas finite element spaces, where a feasibility map preserves normal continuity of the dual flux while ensuring that its element-wise averages have norm at most one. Using discrete strong duality, we show that the unregularized discrete primal-dual gap equals...

---

### 30. BioSerenity-H1: Pretraining EEG Foundation Models with Entropy-Based Deep Clustering

**Authors:** Antoine Honoré, Mohamed Rahmouni, Samuel Graepler, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37439v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37439v1)

**Summary:** Foundation models pretrained without labels on large EEG corpora promise representations that transfer to clinical tasks, where labeled recordings are scarce. Most of them are pretrained by masked reconstruction, which gives no explicit control over the structure of their embedding space. We introduce BioSerenity-H1, a family of EEG foundation models that adds an entropy-based clustering regularizer of the embeddings to masked reconstruction. The clustering loss treats each embedding as cluster ...

---

### 31. Beyond the Smoothness-Recall Paradox: Dual-Regime Composable NTK Memory for Long-Context Transformers

**Authors:** Xiaoyu Li, Chiwun Yang, Penghao Jiang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37426v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37426v1)

**Summary:** Compressing long prefix key-value (KV) caches into compact parametric operators promises $O(1)$-memory inference, as recently formulated by NTK-Attention (Liang et al., 2025). However, scaling static Neural Tangent Kernel (NTK) prefix operators to factual retrieval and multi-hop reasoning exposes a fundamental Smoothness---Recall Paradox: a rank-$D_{\mathrm{eff}}$ static operator achieves $1 - O(1/M)$ output cosine similarity on diffuse queries as prefix length $M$ grows, yet incurs an irreducib...

---

### 32. Two-pass Trajectory Calibration for Post-training Quantization

**Authors:** Josep Peiró Ramos, Ola Karlstad, Adrian Duric, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37417v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37417v1)

**Summary:** In post-training quantization (PTQ), learned per-row codebooks are typically fitted once on the weights where an error compensation engine such as GPTQ or LDLQ starts from. The engine, however, does not round those weights: after each column is rounded, the remaining columns are updated to compensate for its rounding error. By the time a later column is rounded, its values have therefore already been shifted by the compensation from every column rounded before it. We call this sequence of shifte...

---

### 33. Distance Profile Distance Hierarchy for Gromov--Wasserstein

**Authors:** YoonHaeng Hur, Yuehaw Khoo, Jinxin Wang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37398v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37398v1)

**Summary:** The distance profile distance (DPD) is a computable lower bound on the Gromov--Wasserstein (GW) distance, but it can vanish between non-isomorphic metric measure spaces. In this paper, we introduce a hierarchy of \emph{higher-order} DPDs, in which the order-$k$ DPD compares the joint law of the distances from a random point to $k$ reference points. For compact metric measure spaces, the hierarchy is nondecreasing in $k$ and converges to the bilinear relaxation of GW; the limit equals GW whenever...

---

### 34. How Communication Shapes Convergence and Generalization in Decentralized Training: A Feature Learning Perspective

**Authors:** Guangyu Li, Meng Ding, Youming Tao, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37375v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37375v1)

**Summary:** As data, model, and client populations continue to grow, decentralized learning has emerged as an important paradigm for training without a central server. Despite its practical relevance, existing theory has largely focused on optimization and consensus, with generalization typically studied through algorithmic stability. It remains unclear how decentralized communication shapes feature learning in neural networks and, in turn, affects the generalization of individual client models. To fill thi...

---

### 35. Shattering, Stars, and Thresholds

**Authors:** Steve Hanneke, Amirreza Shaeiri

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37345v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37345v1)

**Summary:** We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dependence on $d$ in the exponent cannot be improved. These three parameters are tied to PAC, active, and online learning, respectively. On a domain of $m$ points, both $\mathfrak{s}$ and $\mathfrak{t}$ are at most $m$, so we recover the polynomial growth in the Sauer-Shelah-Perles ...

---

### 36. Foundation Models and Natural Benchmarks for Image Vertical Federated Learning: When Is One Upload Enough?

**Authors:** Xavier Desprez, Oudom Kem

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37342v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37342v1)

**Summary:** Few public image datasets are naturally partitioned across parties, so image vertical federated learning (VFL) methods are mostly evaluated on synthetic splits of centralized datasets. Such splits can make parties strongly complementary: on CIFAR-100, four quadrants give 17 to 22 accuracy points more than one with frozen encoders. We curate three natural benchmarks from existing datasets, in which parties hold different observations of each entity (satellite revisits, two satellite sensors, and ...

---

### 37. SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring

**Authors:** Hongjian Zhou, Sean Wu, Jinge Wu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37326v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37326v1)

**Summary:** A safety monitor may need to check the same conversation for several behaviours, including some that are hard to infer from the reply alone. SafeJev-9B compresses a frozen language model's activations once and scores a batch of trained yes/no questions over the resulting vectors. Across six detection tasks on Llama-3.3-70B, it achieves a mean AUROC of 0.768 versus 0.692 for a prompted probe. The gain comes from detecting knowledge denial (0.873 versus 0.378). Without that task the means are 0.74...

---

### 38. Defending Against Partial-Label Backdoor Attacks via Feature Regularization and Label Confusion

**Authors:** Hao Wei, Haoran Xu, Zhifang Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37313v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37313v1)

**Summary:** Partial-label learning (PLL) is an important weakly supervised learning paradigm that allows each training example to be equipped with a set of candidate labels where only one is the true label. In practice, the PLL training datasets are often crawled from the Internet, making them inevitably exposed to backdoor attacks, where adversaries can poison training samples with maliciously crafted triggers to manipulate the learned model to produce the adversary-desirable target label. In this paper, w...

---

### 39. When Does Blocking a Copy Repair Code in Masked Diffusion Language Models?

**Authors:** Chang Wu, Junfeng Wu, Hengrong Han, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37294v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37294v1)

**Summary:** A masked diffusion model can confidently restore its own bug after remasking. When does blocking that copy repair code, and when do local edits repay a shorter retry? Choosing positions before penalizing copies gives an exact switch threshold at commitment and tight bounds of $k+1$ parallel or $2^k$ sequential trajectories for $k$ sites ($2T$ when penalty coupling shifts one target's priority over $T$ rounds). The parallel bound yields a tuning-free, one-pass two-site fallback evaluated through ...

---

### 40. Error analysis of PINNs for HJB equations via forward-backward splitting

**Authors:** Samuele Cipriani, Philipp Schmocker

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37292v1)

**Summary:** We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity. Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian m...

---

### 41. ORGANIC-BO: Learning a Non-Additive Coupling-Graph Representation of the Search Space for Chemical Reaction Planning

**Authors:** Yuhanqiu He, Xianwei Wu, Yuexiao Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37281v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37281v1)

**Summary:** Incorporating semantic priors and predictive pseudo-labels into Bayesian optimization (BO), as in ChemBOMAS, helps accelerate chemical reaction planning under limited budgets. Although its tree partition implicitly captures non-additive dependencies, it lacks an explicit, revisable representation of pairing-level interactions, where specific variable combinations exhibit synergy or antagonism beyond individual effects. To learn a structured search-space representation that captures these depende...

---

### 42. When Does Physical Information Help Learning? Minimax Rates for Regression under an Approximate Physical Law

**Authors:** Davit Gogolashvili

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37278v1)

**Summary:** We consider the problem of estimating a regression function from the observations contaminated by random noise when the function satisfies a known linear physical law only approximately. Our estimator is based on physics-informed kernel ridge regression (PI-KRR), where the squared residual of the law is added to the objective of kernel ridge regression. We derive non-asymptotic upper bounds for the expected squared prediction error of this estimator. When the kernel and the physical operator sha...

---

### 43. Beyond i.i.d. Streams: Exploiting Label Persistence in Test-Time Adaptation of Vision-Language Models

**Authors:** Meghna P Ayyar, Jenny Benois-Pineau, Akka Zemmari

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37250v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37250v1)

**Summary:** Test-time adaptation (TTA) enables vision-language models such as CLIP to adapt to distribution shifts using unlabelled test images. Recent training-free adapters update their state after each image but are typically evaluated on i.i.d. streams, obtained by shuffling the test set. Test images need not arrive in a random order, and consecutive images can share a label, a property we call label persistence. To exploit this structure, we propose Persist, a lightweight Bayesian filter that models la...

---

### 44. Theory-Improved Simulation-Based Inference: Calculate What You Can, Learn the Rest

**Authors:** Vishal Ngairangbam, Michael Spannowsky

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37245v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37245v1)

**Summary:** Simulation-based inference uses simulated experiments to determine which values of a model's parameters are consistent with measured data. A neural network may learn the combined effect of several physical processes and the detector response. Improving the calculation of one process can then require new simulations and retraining. We develop a theory-improved version of simulation-based inference (TI-SBI), where the physical quantities linking successive simulation stages guide what the model le...

---

### 45. Exploring Simple Emergent Intelligence through Organic Learning

**Authors:** Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37237v1)

**Summary:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence. We built a learner from the parts of a simple nervous system with a focus on th...

---

### 46. A Big BARK for a TinyDog: Kinematic Instinct for Locomotion and Recovery

**Authors:** Jordan Dowdy, Nicolas Kosanovic, Jean Chagas Vaz

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37229v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37229v1)

**Summary:** We present BARK (Barlow Alignment and Rank Regularization for Joint Kinematics), a recurrent locomotion policy for TinyDog, a 12-degree-of-freedom quadruped that uses joint position feedback from encoders as its only source of measured robot state. We call the capability it targets kinematic instinct: inferring foot contact, body attitude, and ground height from joint-motion history without inertial, force, or exteroceptive sensing. During training, two privileged teachers distill kinematic inst...

---

### 47. What Transformer FFNs Never See: Theory, Diagnosis, and Lightweight Remediation

**Authors:** Tinghe Zhang, Yucheng Xiao, Alex Lamb

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37213v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37213v1)

**Summary:** In Transformer attention, distinct weight vectors can yield the same aggregated representation. When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads. The feed-forward layer then receives identical inputs and must produce identical outputs, which limits computation that depends on the attention source, including multi-hop reasoning, attribution, and retrieval. Depth, wid...

---

### 48. When World Models Stall: Execution-Conditioned Planning in Latent Space

**Authors:** Chen Lin, Hongwei Wang, Yiyang Tu, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37206v1)

**Summary:** Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried. When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, trapping the active controller in a closed-loop limit cycle...

---

### 49. HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent

**Authors:** Yufei Chen, Yukun Zhao, Lingyong Yan, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37194v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37194v1)

**Summary:** On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding a student's context to a teacher for dense token-level supervision. OPD faces two limitations: (i) unconditional alignment with the teacher restricts exploration and copies redundant habits; and (ii) forward teacher dis...

---

### 50. Mode-Avoiding Unlearning via Negative-Order Rényi Divergence

**Authors:** Efstratios Zaradoukas, Yuxiao Li, Davide Gabrielli, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37178v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37178v1)

**Summary:** Recent work on continual learning in Large Language Models (LLMs) shows that on-policy finetuning is implicitly biased toward the solution of minimal KL divergence from the base model, allowing reverse-KL-driven objectives to learn new knowledge while largely preserving prior capabilities. We argue that unlearning can be viewed as the inverse analogue of continual learning: rather than adding a mode while preserving the rest of the distribution, it must remove a specific forget mode while leavin...

---

## cs.NE

**50 papers**

### 1. Exploring Simple Emergent Intelligence through Organic Learning

**Authors:** Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37237v1)

**Summary:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence. We built a learner from the parts of a simple nervous system with a focus on th...

---

### 2. Morphogenesis as Attractor Dynamics in a Learned Cellular Medium

**Authors:** Claus Metzner, Achim Schilling, Andreas Maier, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36814v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36814v1)

**Summary:** During morphogenesis, local cellular interactions give rise to reproducible spatial structures. We study induced morphogenesis using a neural cellular automaton in which polarized cells with multidimensional internal states form a pre-existing, dynamically active tissue. A transient perturbation of a single cell acts as a morphogenetic organizer. We train the system to generate and maintain a prescribed binary pattern without specifying the underlying developmental mechanisms. In the selected tr...

---

### 3. One Nervous System, Two Bodies: A Controlled Comparison of Inertial and Oscillatory Motion Kernels in Neurodynamics-Inspired Adaptive-Drift Swarm Optimization

**Authors:** Xu He, Xiaolin Meng, Youdong Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36591v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36591v1)

**Summary:** Nature-inspired metaheuristics are widely criticized as nominal innovations that add new names but limited testable content. Whether neurodynamics can contribute beyond metaphor remains open, and this paper answers in the affirmative at three levels. In approach, the leaky-integrate-and-fire (LIF) and threshold reset mechanism of spike-frequency adaptation (SFA) is turned into stagnation accumulation and threshold escape in optimization. The resulting slow adaptation channel is mounted on the in...

---

### 4. End-to-End Polynomial-Time Deep Neural Network Construction via Cascaded Layer-Wise Extremum Alignment

**Authors:** Shengjian Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36560v1)

**Summary:** Constructing deep neural networks without gradient-based iterative backpropagation remains a foundational challenge in machine learning. While the Homogeneous Extremum Solver (HES) achieves deterministic polynomial-time weight construction at the output stage by aligning first-order spatial gradients ($\nabla_x h = 0$) within a null-space linear program, extending exact extremum alignment to intermediate hidden layers ($u < n$) previously required non-convex heuristic backtracking due to coupled...

---

### 5. Expanding the Expressive Power of Optical Computing For Universal Function Approximation Through Phase-keyed Temporal Processing

**Authors:** Nicholas Ganino, Parnian Ghapandar Kashani, Ary Portes, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36455v1)

**Summary:** Diffractive optical processors can approximate nonlinear functions without nonlinear optical materials, but their expressive power is constrained by available computational degrees of freedom. Here, we introduce phase-keyed temporal processing to expand the expressive power of optical processors for universal function approximation. Nonlinear input-output mappings arise from phase encoding at the input, while light propagation remains linear. Input-independent phase keys enable distinct spatiall...

---

### 6. Image Learning with Exponentially Fewer Probabilistic Bits than Pixels

**Authors:** Travis Wanless, Yuriy Bandera, Stephen H. Foulger, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36427v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36427v1)

**Summary:** Networks of probabilistic bits (p-bits), stochastic binary units with a logistic response to their input, sample the Boltzmann distribution set by their biases and couplings. Hardware p-bit networks have learned such distributions from data. Image classifiers built from p-bits, however, have used one p-bit per pixel and have been tested on black-and-white images of handwritten digits. Here we show that p-bits can learn and classify a grayscale image represented as a probability distribution over...

---

### 7. Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment

**Authors:** Si Yong Lee, Hawon Park, Ryangjin Lee, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36394v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36394v1)

**Summary:** Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware. We present Firefly, a spike-driven state-space model that we deploy as a fully multiplier-free integer pipeline, bit-exact on a real neuromorphic system-on-chip (SoC). Every heavy weight layer consumes binary spikes and the inter-block residual is itself a spike stream, so the backbone...

---

### 8. Evolutionary Search for Epistatic Circuits in LLMs

**Authors:** Aviral Chawla, Giorgio Boccarella, Juniper Lovato

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35760v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35760v1)

**Summary:** We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find tha...

---

### 9. ClockRace on NeuroBench and Event Cameras: Race Levels with Learned Lag Clocks

**Authors:** Tero Keski-Valkama

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34537v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34537v1)

**Summary:** Can the same family of models learn new words from five examples each, decode movement from neural spikes and recognize actions from event cameras? We test ClockRace on three NeuroBench tasks and two event-camera benchmarks. The models learn which earlier events matter and how far back to look. We train a separate model for each task. On NeuroBench keyword learning, a frozen network adds 100 spoken keywords from ten previously unseen languages with five examples per word. Its session-average acc...

---

### 10. How Expressive Are Spike-Driven Transformers? An Image-Capped Finite-Trace Analysis

**Authors:** Xinzhe Yuan, Xiang Peng, Jianshu Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33955v1)

**Summary:** We study the expressive power of spike-driven Transformers beyond conventional linear-region counting. Once spiking dynamics map continuous inputs to finite states, downstream Transformer layers need not create new input regions to realize different functions; instead, expressivity depends on how these states can be distinguished and recombined. We formalize this effect through region-combination capacity, which counts the finite interaction traces assignable to fixed LIF-induced input regions a...

---

### 11. When Weak Attention Goes Silent: Repairing Context-Amplified Attention Distortion in Spiking Language Models

**Authors:** Sihang Guo, Chenlin Zhou, Jiaqi Wang, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33343v1)

**Summary:** Spiking neural networks (SNNs) offer sparse, event-driven inference for large language models (LLMs). Converting pretrained artificial neural networks (ANNs) to SNNs with few timesteps can preserve short-input performance yet impair retrieval as context grows. Component replacements in LLaMA-2-7B converted with distribution-aware multi-granularity phase coding (DMPC) at eight timesteps identify post-Softmax few-spike encoding as a major recoverable bottleneck. Response diagnostics show that the ...

---

### 12. Rethinking World Models: Turning Intermediate Results into Premises

**Authors:** Mohan Liu

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.35533v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35533v1)

**Summary:** We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks b...

---

### 13. From Black-Box Power Laws to Geometric First Principles: Deriving Neural Scaling Laws via Dynamic Extremum Mapping and Null-Space Capacity

**Authors:** Shengjian Chen

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32998v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32998v1)

**Summary:** Empirical scaling laws reveal that deep neural network test loss decays predictably as a power law in parameter count $N$, dataset size $D$, and compute $C \approx 6ND$. However, existing theoretical accounts rely largely on infinite-width limits or linearized kernel spectra, leaving open how finite parameter budgets and response-surface geometry govern scaling transitions. Building upon the Homogeneous Extremum Solver (HES) framework, we derive neural scaling laws from geometric first principle...

---

### 14. LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression

**Authors:** Shang Wang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32834v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32834v1)

**Summary:** Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped...

---

### 15. Efficient-Coding-Inspired Regularization Improves Domain-Incremental Learning in Small Networks

**Authors:** Romina Aalishah, Arman Hatami, Gaia Tavoni, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32833v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32833v1)

**Summary:** Humans and animals continually learn new tasks and stimuli, but artificial neural networks often struggle to do so without disrupting prior knowledge. A successful continual learning (CL) approach must preserve what has already been learned while using its representational capacity efficiently enough to support future learning. Inspired by efficient coding in information theory and sensory neuroscience, which proposes that neural systems balance response diversity against metabolic cost, we intr...

---

### 16. Learning Recurrent Dynamics with Training-Time Memory Kernel Attention

**Authors:** Sungwoo Goo, Hwi-yeol Yun, Sangkeun Jung

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32150v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32150v1)

**Summary:** In a delta-rule memory, updating one key can erase information stored under another. We introduce memory kernel attention (MKA) to help recurrent networks learn to protect earlier writes during repeated edits. In the top recurrent layer of a Gated DeltaNet variant, MKA attends separately to past write keys and values. The retrieved vectors make bounded corrections to the current write, changing both what the layer erases and what it stores. We anneal the correction strength to zero and train for...

---

### 17. Memory and Recall of Color Images Using Neural Networks-2 - On the Recall of Learned and Memorized Images with Missing Parts Using a Cue-Ball Model -

**Authors:** Hiroshi Inazawa

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31880v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31880v1)

**Summary:** This paper is a follow up to our previous study on image learning and recall using the Cue Ball-Recall Net system, reported in Memory and Recall of Color Images Using Neural Networks-1. In previous paper, color images of various sizes were used to learn and to memorize to the Cue Ball-Recall Net system, the study then examined whether the system could correctly recall these images when they were presented again. In the study, we reported the recall of images in their complete form, with no missi...

---

### 18. Enhanced-Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) With Self-Adaptive Threshold for MPPT Control System

**Authors:** Floyd L. Mabiala, Atanda Raji, Mohamed T. E. Kahn, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31728v1)

**Summary:** This paper presents an Enhanced Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) for maximum power point tracking (MPPT) in variable-speed permanent magnet synchronous generator (PMSG)-based wind energy conversion systems under deterministic, gust, and stochastic wind conditions. The proposed framework addresses key limitations of standard DENFIS through three structural enhancements: a self-adaptive thresholding mechanism to regulate fuzzy-rule evolution, a pre-initialized rule base to ...

---

### 19. SAT Solving with Neural Cellular Automata

**Authors:** Linus Eickhoff, Ehsan Pajouheshgar, Thomas Bourgeat, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.35903v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35903v1)

**Summary:** Can a solver learn from failed searches on small Boolean satisfiability (SAT) instances and find solutions on much larger ones? We introduce CAssata, a neural cellular automaton that learns a 30K-parameter local rule for each problem family. At each step, the same rule updates a random subset of literal occurrences in parallel. CAssata generates its own training targets without externally supplied solutions. A single failed search can supply many labeled training examples. When a proposed assign...

---

### 20. Critical Period Order Shapes Representational Learning in Connected Sensory Pathways

**Authors:** Jonathan Kubik, Devon Jarvis, Jie Mei

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.36985v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36985v1)

**Summary:** During development, the primary somatosensory, auditory and visual cortices undergo critical periods of heightened plasticity, during which they are strongly shaped by sensory experience. Strikingly, the order in which different sensory cortices mature is conserved across a wide range of species. Using artificial neural networks with predictive local learning rules, we show that feedforward connections between sensory areas can cause destructive interference, which is mitigated if the area with ...

---

### 21. NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient

**Authors:** Peter Fulle

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.36984v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36984v1)

**Summary:** NeuraTensor is an open-source PyTorch library for sequence models in which a layer of leaky integrate-and-fire neurons feeds a selective state-space layer: the binary spike vector is the only input of that layer and also sets its step size and projections. We describe the block and its implementation and measure a 414,436-parameter instance against an LSTM, a GRU and a Transformer of the same size on two byte-level corpora, with one training recipe and five seeds. As released (version 4.3.0), th...

---

### 22. Life in Higher Dimensions

**Authors:** Adidev Jhunjhunwala, Jiong Lin, Judah Goldfeder, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29177v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29177v1)

**Summary:** Every living thing we know, and every body evolved in a simulated physical world, has existed in three dimensions or fewer. Which number evolution itself favours has never been tested. Here we present a physics simulator in which the number of spatial dimensions is a parameter, and use it to co-evolve the bodies and brains of soft organisms in two to five dimensions. Each added dimension opens new ways to move, such as ralking, a walk and a roll at the same time, but makes a working body harder ...

---

### 23. Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion

**Authors:** Nazanin Ahmadi Daryakenari, George Em Karniadakis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29153v1)

**Summary:** Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-prese...

---

### 24. Aligning and Folding: What Networks Do Before They Learn

**Authors:** Jingchuan Xiao, Xinyi Sui, Cihan Ruan

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28867v2) | 📄 [PDF](https://arxiv.org/pdf/2612.28867v2)

**Summary:** What can we determine about a neural network before it learns? We propose a unified framework in which networks are compositions of two fundamental processes: aligning exposes patterns on arbitrary supports in comparable coordinates, and folding combines responses and may discard distinctions. Convolutional networks, transformers, and state-space mixers arise as special cases. Our framework rests on two empirical postulates. Information is pattern: a task is generated by finitely many admissible...

---

### 25. SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

**Authors:** Zinan Liu, Zhaolin Men, Chengbo Yan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28804v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28804v1)

**Summary:** World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps. This necessitates repeated image encoding and trajectory optimization, making frequent correction computationally expensive. By contrast, biological sensorimotor control efficiently combines sensory coding with internal prediction for adaptive behavior. Inspired by this, we propose SpikeWAM, a novel spiking world-action model for efficient goal-reaching under ti...

---

### 26. One prediction, many explanations: evolutionary multi-objective evidence search over discourse units for suicide-risk detection

**Authors:** Víctor Ramos-Osuna, Raúl Lara-Cabrera, Alberto Díaz-Álvarez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28504v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28504v1)

**Summary:** Detectors of suicide risk in social-media posts must justify their output with evidence that reflects what the model uses. Most explanation methods return a single fixed-size explanation and are rarely compared at equal cost with search-based alternatives. We formulate evidence extraction for an ordinal four-level risk detector as tri-objective search over elementary discourse units (EDUs), minimizing insufficiency, incomprehensiveness and size, and solve it with multi-objective evolutionary alg...

---

### 27. Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning

**Authors:** Zinan Liu, Soumyaratna Debnath, Zhaolin Men, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28168v1)

**Summary:** Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptio...

---

### 28. An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse Firing and Reduced Operator Complexity

**Authors:** Qixuan Li, Lei Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27665v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27665v1)

**Summary:** Artificial neural networks (ANNs) have achieved strong performance, but their dense multiply-and-accumulate operations, frequent memory access, and high-precision arithmetic limit efficiency on resource-constrained platforms. Spiking neural networks (SNNs) provide an event-driven alternative, and temporal coding can represent information with few spikes. However, direct training of multilayer temporal SNNs remains challenging because complex forward spike-time formulations can also complicate lo...

---

### 29. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 30. Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression

**Authors:** Jiří Kubalík, Erik Derner, Naďa Fučelová, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26359v1)

**Summary:** Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To th...

---

### 31. $h$-Adaptive Robust Variational Physics Informed Neural Networks

**Authors:** Maciej Paszyński, Olha Titova, Marcin Łoś

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26094v1)

**Summary:** Bubnov-Galerkin formulations employ mesh-based discretizations of the trial and test spaces. The quality of the solution can be improved by using the adaptive algorithm that enhances both the trial and test spaces. The Petrov-Galerkin method, on the contrary, uses different trial and test spaces, and the quality of the solution for the fixed trial space can be improved by using an adaptive algorithm on the test space. The Variational Physics-Informed Neural Networks (VPINNs) replace the trial ve...

---

### 32. Pattern Storage and Retrieval in CA3-Inspired Spiking Neural Networks at Reduced Scales

**Authors:** Ribka Tiruneh, Joseph A. Kilgore, Gina C. Adam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25084v1)

**Summary:** Understanding which features of biological neural circuits are needed for stable memory storage and pattern completion can guide the design of adaptive and energy-efficient artificial neural networks. The hippocampal CA3 region is believed to support associative memory through recurrent excitation, inhibitory regulation, and synaptic plasticity. Although full-scale CA3 models have demonstrated robust cell-assembly formation and retrieval, whether these functions persist in highly reduced network...

---

### 33. Theta: A Foundation Model of Neural Networks

**Authors:** Boris Knyazev, Urban Lutz, Damian Falk, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25075v1)

**Summary:** Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, dif...

---

### 34. Coupled Weight Decay Inflates Forgetting in Continual Learning

**Authors:** Motaz Sabri

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24452v1)

**Summary:** In PyTorch, Adam(weight_decay=$λ$) adds $λw$ to the gradient before Adam's per-parameter normalisation (coupled decay), whereas AdamW applies the decay after it. We show that in continual learning this one-argument difference changes measured forgetting by more than the gap between many methods. On 20-task Split CIFAR-100 with ResNet-18, coupled decay at $λ= 10^{-4}$ lowers final accuracy relative to AdamW by -4.2 points for experience replay and -15.9 for LwF over ten seeds. The gap survives pe...

---

### 35. Biological Realism in Spiking Neural Networks: Receptive Fields, Reward-Modulated Plasticity, and Prediction Reliability

**Authors:** Andreas Massey, Domantas Sakalys, Torbjørn Vefferstad Ness, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25274v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25274v1)

**Summary:** Spiking neural networks (SNNs) are often motivated by their biological realism, yet whether a given realistic feature improves predictive performance is usually assumed rather than tested. We test two such features, network connectivity and the learning rule, on four image datasets (MNIST, KMNIST, FMNIST, and notMNIST). For connectivity, we compare elongated, oriented receptive fields (RFs), modeled on neurons in the primary visual cortex, with random connections. In an unsupervised network that...

---

### 36. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 37. Artificial Non-Neuronal Networks (AN3)

**Authors:** Samitha Somathilaka, Sasitharan Balasubramaniam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.27568v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27568v1)

**Summary:** Artificial intelligence has largely evolved around computational architectures inspired by neuronal information processing. However, biological intelligence also emerges in organisms without nervous systems, offering alternative principles for artificial computation. This paper introduces Artificial Non-Neuronal Networks (AN3), a new AI architecture inspired by bacterial gene regulatory networks. AN3 incorporates heterogeneous computing and regulatory nodes, dynamic modulation of computational i...

---

### 38. Understanding Pareto Compliant Quality Indicators via Axiomatic Analysis

**Authors:** Maximilian T. Wittmann, Niclas Boehmer

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23361v1)

**Summary:** Quality indicators assign scores to approximations of a Pareto front and are a central tool for benchmarking and optimization in multiobjective optimization. Around a hundred indicators have been proposed in previous work, yet a structured understanding of their properties is largely missing. Following the axiomatic method, we study quality indicators satisfying three desirable properties: Pareto compliance, continuity, and additivity. Pareto compliance is a fundamental requirement from previous...

---

### 39. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 40. Evolution Strategies in Place of Diffusion Generate Tabular Data in CPU Seconds

**Authors:** Nguyen Viet Tuan Kiet, Tran Cong Dao, Huynh Thi Thanh Binh

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.35702v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35702v1)

**Summary:** Diffusion models now generate tables of impressive quality, but they train a neural network on every noise level for hours and denoise each row over many steps. Since this process is known to be an evolutionary algorithm, we ask the converse question: can an evolution strategy stand in for reverse diffusion as a generator of data? The obstacle is that evolution needs a fitness function, while data offers only samples. We show that a reverse step is selection by a density ratio, and that on the n...

---

### 41. Incremental Search-based Test Generation for Navigation Software in Maritime Autonomous Vessels

**Authors:** Karoline Nylænder, Aitor Arrieta, Shaukat Ali, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22404v1)

**Summary:** Ensuring the reliability of navigation software in autonomous vessels (AVs) through simulation-based testing is challenging due to high simulation costs. The navigation software is often waypoint-based, where an AV follows a given set of waypoints to reach its destination safely. Generating all waypoints simultaneously (i.e., a global search approach) to test the navigation software results in a high-dimensional search space and high simulation cost, as each generated test must be evaluated by e...

---

### 42. Temporal Processing with Delays in Spiking Neural Networks for Intracortical Phoneme Decoding

**Authors:** Aleksandra Wisniewska, Jun-Young Kim, Seo-Hyun Lee, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23091v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23091v1)

**Summary:** Spiking neural networks (SNNs) have recently shown promising results for efficient intracortical phoneme decoding, with connection delays improving performance under constrained model capacity. However, the mechanisms through which these delays contribute to phoneme decoding remain unclear. In this work, we investigate how connection delays affect temporal information processing and phoneme decoding across three independent participants. We examine how much historical neural information is retai...

---

### 43. Spikemaxxing: more expression per spike at less hardware cost using learned reordering matrices

**Authors:** Sebastian Fieldhouse, Yi-Chiao Wang, Chi-Wei Kao, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21544v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21544v1)

**Summary:** Motivated by the issue of power consumption of AI algorithms in digital hardware, we propose a novel low power neural network layer, which we call LacyNet, an anagram of ``latency", that processes one-hot input and output vectors using time based encoding. LacyNet is built from lower-triangular rectangular injection matrices, and we design it to have a parallelized form that enables parallel training on GPUs as well as a causal recurrent format that can be used to run inference online in a simil...

---

### 44. OFM: A Foundation Model for Black-Box Optimization

**Authors:** Yichen Li, Zhiyao Zhang, Jian Yao, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21514v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21514v1)

**Summary:** Black-box optimization often relies on handcrafted heuristics, while learning-based optimizers seek to reduce this dependence by transferring search experience across problems. However, these optimizers fail to generalize reliably across problem classes. Improving generalization calls for broader training experience and greater model capacity, yet existing architectures constrain efficient scaling. To address this limitation, we introduce the Optimization Foundation Model (OFM), a 0.5B-parameter...

---

### 45. The power of simplicity: band power outperforms frozen EEG embeddings in a controlled temporal test

**Authors:** Marzieh Zare, Samer Zumot

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25770v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25770v1)

**Summary:** EEG foundation models often encode short windows independently. Can a readout use the resulting sequence of vectors to detect how periods of strong and weak alpha activity cluster over time? Each of 96 synthetic families contained 60 four-second EEG-like windows. We arranged the same windows in five orders using a Hurst parameter $H$ to control alpha-amplitude persistence. REVE, LaBraM and CBraMod encoded each window independently. An external regression predicted $H$ from lag statistics of the ...

---

### 46. Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner

**Authors:** Felix Köster

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21265v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21265v1)

**Summary:** Reservoir computing trains only a linear readout on a fixed random recurrent network and has mostly been studied on time-series prediction. Here we ask whether this minimal scheme can control an agent in a real video game. A frozen echo state network of 3000 leaky neurons with local input weights and a broad range of time scales receives a tile map of the player's surroundings, read from the working memory of the Super Nintendo game Super Mario World running in an emulator. Only the 3001 x 8 wei...

---

### 47. Reservoir Computing with Circulant Matrices

**Authors:** Kenny Schlegel, Jari Beysen, E. Paxon Frady, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21242v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21242v1)

**Summary:** Randomized recurrent neural networks can provide intelligent systems with a reservoir through which short-term memories can be stored and retrieved. Typically, these networks rely on unstructured random recurrent connectivity, and theoretical analysis illustrates that such connectivity creates nearly orthogonal coding slots for each sample of a streaming input. Random recurrent matrices provide limited control to tune reservoir states to match the frequencies of input signals of interest. Throug...

---

### 48. Learning While Searching: Optimizer-Agnostic Online Surrogates for Expensive Multi-Objective Optimization

**Authors:** Omer F. Erdem, Majdi I. Radaideh

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21237v1)

**Summary:** Population-based optimizers can trace Pareto fronts of engineering designs without gradients, but they typically require thousands of fitness evaluations, prohibitive when each is a high-fidelity simulation. We propose the Optimization Framework with Guiding Surrogates (OFGS), an online surrogate-assisted framework compatible with any population-based optimizer without modifying its operators. OFGS trains a neural-network surrogate fully online without pre-training and evaluates part of the popu...

---

### 49. A Balanced Cross-Family Benchmark for Algorithm Selection in Continuous Optimization

**Authors:** Martin van der Schelling, Deepesh Toshniwal, Miguel A. Bessa

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21132v1)

**Summary:** Algorithm selection maps each optimization problem to the optimizer expected to perform best on it. For this mapping to generalize, a selector must be trained on a diverse set of landscape characteristics, but standard benchmark suites are not suited for this task: on many problems the optimizers perform alike, wins are concentrated among a few methods, and none of the suites matches the dimensionality of the design and model-training problems that originally motivate algorithm selection. To add...

---

### 50. What Makes a Good Activation Function for Continual Learning?

**Authors:** Etienne Künzel, Achref Jaziri, Visvanathan Ramesh

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20868v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20868v1)

**Summary:** Continual learning requires neural networks to learn new tasks without catastrophically forgetting previously acquired knowledge. Recent studies show that activation functions (AFs) can help preserve plasticity; however, plasticity alone does not prevent previously acquired knowledge from being overwritten. In this work, we show that AFs can intrinsically regulate both stability and plasticity to some extent. We discuss three desirable properties of activation functions and examine how they shap...

---

## q-bio.NC

**50 papers**

### 1. From Semblions to Language in the Motivated Emotional Mind Model

**Authors:** Wieslaw L. Galus, Vladimir Veselov

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37634v1)

**Summary:** We extend the Motivated Emotional Mind (MEM) model to describe cognitive and communicative development in embodied agents. Semblions, hierarchical associative memory structures, link sign forms to sensory content, context, needs and possible actions. The model addresses meaning acquisition, representational reconstruction, role binding, partner modelling and the transmission of conventions. We distinguish executive and representational closure and define thresholds for loss of stability, effecti...

---

### 2. A witness of nonclassical information integration in artificial and living systems

**Authors:** Daniele Faccio

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37608v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37608v1)

**Summary:** A defining feature of many complex systems, from biological brains to artificial neural networks, is their ability to combine information distributed across their constituent parts into a coherent whole. Integrated information seeks to quantify this collective property. A fundamental question then is whether quantum mechanics allows physical systems to integrate information in ways that are inaccessible to classical systems with equivalent local resources. Establishing the presence of quantum pr...

---

### 3. Plasticity, dynamical stability, and criticality as distinct coordinates of change

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37466v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37466v1)

**Summary:** Whether a contextual input changes a system depends not only on its direction and magnitude but also on the system's capacity to respond. I argue that this capacity requires three distinct coordinates: plasticity, the inverse of the configurational constraint on reconfiguration, dynamical stability, describing how rapidly perturbations decay or grow, and position relative to criticality, indicating the system's collective organization relative to change. Analytical results on network models of c...

---

### 4. The other side of plasticity: when change turns inside

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37413v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37413v1)

**Summary:** Plasticity is defined as inverse configurational constraint. When all structural coefficients keep their relative proportions, higher plasticity lowers every positive finite structural barrier that separates the current state of a system from its alternatives. This is only one side of its effect. The same constraint also limits partial alternatives, in which a part of the system changes functional state while the rest retains its own. Here I show that, under the same condition, the barriers towa...

---

### 5. Correlation structures in English through the lens of large language models

**Authors:** Colin Scheibner, Lindsay M. Smith, William Bialek

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37392v1)

**Summary:** The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For...

---

### 6. Probing the Representational Structure of Food and Social Craving in the Human Brain

**Authors:** Anna Palatkina, Jie Mei

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37204v1)

**Summary:** Fasting and social isolation can each induce state-specific cravings. Previous studies have investigated if food cues after fasting and social cues after isolation elicit similar neural activations in midbrain. How these states shape the relationships among neural representations of different visual cues across various brain regions remains unclear. We reanalyzed fMRI data from a cohort of 32 participants who viewed food, flowers and social cues following baseline, fasting and social isolation s...

---

### 7. A systems-level perspective on C. elegans sensorium through entropy triangles and concept lattices

**Authors:** Emma Reyner-Fuentes, Carmen Peláez-Moreno, Francisco J. Valverde-Albacete

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36894v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36894v1)

**Summary:** Caenorhabditis elegans encodes diverse chemicals with eleven sensory neuron pairs through graded, distributed responses that vary with stimulus intensity. How this code is organized remains unclear. Analysis requires tracking each stimulus and neuron across response strengths.   We introduce CLasIC (Concept Lattices as Information Channels), a neuro-symbolic framework that treats each K-Formal Concept Analysis lattice as an information channel from odorants to neurons. Varying the threshold of e...

---

### 8. Does deterministic inversion of diffusion models reproduce human brightness illusions?

**Authors:** Naoyuki Awano

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36202v1)

**Summary:** Many brightness illusions have been explained by difference-of-Gaussians (DoG) models, which predict their direction, size dependence and spatial form. Diffusion models have been reported to change images in the direction of these illusions during deterministic inversion. Stimuli of six illusions were inverted with ten diffusion models (diffusion and flow-matching formulations, in latent and pixel space), and decoded luminance changes were evaluated against five criteria: human direction, magnit...

---

### 9. Inductive Biases in Natural Systems

**Authors:** Michael J. Tarr

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36167v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36167v1)

**Summary:** Contemporary AI has achieved remarkable progress through scale and empirical trial and error, yet this paradigm leaves models to learn computational solutions from scratch for problems that evolution has already solved. Natural intelligence takes a different path, distilling evolutionary adaptations into genetically encoded inductive biases that shape neural architecture and guide experience-dependent learning. Here, I examine four biological forms of inductive bias and their implications for ar...

---

### 10. Active 3D Visuomotor Problem-Solving: Block-Copying Revisited

**Authors:** Markus D. Solbach, Mohit Goyal, Sakar Khattar, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36156v1)

**Summary:** Although humans and now machines (let alone many animals) can perform interesting and useful visual tasks using single images as the only input, the full breadth of human visual intelligence depends on our dynamic connection with the physical world around us. We both visually probe our 3D world and manipulate its spatial geometry depending on how we seek to achieve our goals. This study, extending the seminal work of the Ballard-Hayhoe lab and collaborators, investigates human visual problem-sol...

---

### 11. Collective Field Theory of Neural Systems.III. Nonequilibrium Collective Dynamics and Phase Organization

**Authors:** Byung Gyu Chae

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36129v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36129v1)

**Summary:** Biological neural systems exhibit collective dynamics, including oscillations, temporal coherence, and dynamical transitions across diverse scales. Building on the theory of collective neural order in Part I and internal structural dynamics in Part II, we extend Cognitive Field Theory to nonequilibrium collective dynamics and phase organization. From microscopic neural dynamics with nonreciprocal interactions, we derive a collective field theory with a matrix-valued memory kernel and frequency-d...

---

### 12. When Good Brain Predictors Make Bad Brain Controllers: A Regression Theory of Prediction-Control Dissociation

**Authors:** Binxu Wang, Jacob S. Prince, Margaret S. Livingstone, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36122v1)

**Summary:** Deep neural networks are increasingly used both as encoding models of visual cortex and as controllers that synthesize images to drive neural responses toward desired states. Recent in vivo experiments reveal a striking dissociation: models with nearly identical held-out accuracy can generate qualitatively different stimuli and differ sharply in control; across models, control performance is more closely associated with input-gradient structure than with predictive accuracy. We develop a geometr...

---

### 13. Motivated Emotional Mind: Selective Reactivation of Sensory Maps

**Authors:** Vladimir Veselov, Wieslaw L. Galus

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.36029v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36029v1)

**Summary:** Within the Motivated Emotional Mind (MEM) model, we investigate a circuit inspired by the organisation of the visual cortex. It connects a lower-level sensory map, as in primary visual cortex, to a higher-level population that integrates object features. The feedforward pathway conveys sensory signals, and descending projections can reactivate a pattern corresponding to a learned feature. We derive a two-level feedback model with delay from the MEM equations and identify the threshold at which t...

---

### 14. Why a conscious workspace might benefit from quantum memory

**Authors:** Christoph Simon

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.37411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37411v1)

**Summary:** Quantum entanglement has been proposed as a physical basis for the unity of conscious experience. I suggest that the same entangled state could serve as working memory in a conscious workspace. I propose that the workspace uses this memory to recognize patterns in recent changes that can direct attention and thereby guide action. I illustrate this possibility with a task called distributed Fourier sampling. The memory encodes an earlier observation. When a new observation arrives, the readout re...

---

### 15. A Lumped-Element Middle-Ear and Cochlear Model of Middle-Ear Muscle Reflex Dynamics

**Authors:** Morgan Thienpont, F. Deloche, P. Devolder, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34580v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34580v1)

**Summary:** The middle-ear muscle reflex (MEMR) contributes to auditory processing and protection, yet its mechanics, dynamics, and impairments remain incompletely understood. To close the gap between MEMR observations and its generators, this study presents an integrated computational framework that extends a one-dimensional transmission-line model of the cochlear mechanics and auditory nerve with a lumped-element middle-ear model to simulate and investigate MEMR dynamics. The MEMR-induced change in stapes...

---

### 16. Universal Brain Model: scaling a single architecture across recording devices

**Authors:** Hubert Banville, Stéphane d'Ascoli, Simon Dahan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34411v1)

**Summary:** Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), f...

---

### 17. Neuroforecasting Advertising Liking with Predicted Brain Responses

**Authors:** Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34332v1)

**Summary:** Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we f...

---

### 18. A generalisable foundation model of human electrophysiology with a shared cortical representation

**Authors:** Qinfan Xiao, Zheqi Yuan, Jimin Zhuang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34320v1)

**Summary:** Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse subjects, devices and moda...

---

### 19. Space, time, energy, and data: A multi-resource cost framework for neural computation

**Authors:** Eivinas Butkus, Jascha Achterberg, Vijay Balasubramanian, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33923v1)

**Summary:** Intelligence can be defined as the ability to achieve goals with limited and costly resources. There are four broad categories of computational resources: space, time, energy, and data. Understanding how limited resources shape natural intelligence is key to explaining brain computation. Understanding how brains achieve so much with so little would also help us build more efficient AI. Cognitive computational neuroscience has typically optimized neural network models according to task performanc...

---

### 20. Diagnosing mean-field reductions of spiking networks with machine learning: from single-neuron fits to network forecasts

**Authors:** Yannaël Bossard, Axel Even, Hugo M. Martin, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33347v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33347v1)

**Summary:** A transfer function that predicts single-neuron firing more accurately can give a worse forecast of population activity. We traced this reversal by replacing parts of a first-order mean field with small neural networks and testing four-second forecasts of excitatory and inhibitory firing rates and mean adaptation in a recurrent network of adaptive exponential integrate-and-fire neurons. At matched mean input rates, isolated excitatory neurons fired more slowly when we replayed recorded synaptic ...

---

### 21. A DNA rhapsody on data storage and processing

**Authors:** Peter R. Cook

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32142v1)

**Summary:** I compare information processing in DNA and computers. The potential coding capacity of our reference genome is arguably beyond the limit of everyday comprehension as it is just one of many billions of possible sequences. DNA can store thousands of more bytes per gram than silicon using a billionth of the energy, some DNA frozen two million years ago is so stable it still encodes an entire ecosystem, and our germline mutation rate is tiny. Silicon's edges are data-transfer speed and programming ...

---

### 22. Sharp stability constants of the weighted mean equation on an interval

**Authors:** Adam Y. Shavit

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31835v1)

**Summary:** In a symmetric loudness match, a listener sets one tone, played to both ears, to sound as loud as two tones split between the ears. Suppose the listener's loudness scale averages each match with a fixed ear weight $η$. Then a candidate scale that misses every match by at most $\varepsilon$ lies within $C(η)\,\varepsilon$ of some straight-line function of the listener's scale. The smallest such factor $C(η)$ is the stability constant of the weighted mean equation on a bounded interval, the range ...

---

### 23. edgeofpy: a Python toolbox for measuring the distance to criticality in brain dynamics

**Authors:** Jordan O'Byrne, Karim Jerbi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31634v1)

**Summary:** The hypothesis that the brain operates near a critical point, poised between order and disorder, has motivated many ways of measuring how close neural activity lies to such a transition. These measures come from separate traditions (neuronal avalanches, the edge of chaos, the edge of synchrony, covariance-based stability and maximum-entropy models), and each has its own software, conventions and pitfalls, which makes results hard to compare and easy to misread. Here we present edgeofpy, an open-...

---

### 24. Critical Period Order Shapes Representational Learning in Connected Sensory Pathways

**Authors:** Jonathan Kubik, Devon Jarvis, Jie Mei

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.36985v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36985v1)

**Summary:** During development, the primary somatosensory, auditory and visual cortices undergo critical periods of heightened plasticity, during which they are strongly shaped by sensory experience. Strikingly, the order in which different sensory cortices mature is conserved across a wide range of species. Using artificial neural networks with predictive local learning rules, we show that feedforward connections between sensory areas can cause destructive interference, which is mitigated if the area with ...

---

### 25. Does Claude possess a conscious global workspace? A commentary on "Verbalizable Representations Form a Global Workspace in Language Models" (Gurnee et al., Anthropic)

**Authors:** Stanislas Dehaene, Lionel Naccache

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30393v1)

**Summary:** Inspired by the neuroscientific theory of a global neuronal workspace (GNW), Gurnee et al. report the discovery, within a band of intermediate layers of a large language model, of a reportable subframe called "J-space" with several points of close similarity to the human GNW. We describe those parallels, discuss their limits, and propose several additional tests inspired by cognitive neuroscience findings. We close by stressing that, although the machine approximates the functional architecture ...

---

### 26. Data-Enabled Local Reach-Avoid Control Near Saddle Equilibria with a Neuronal Interpretation

**Authors:** Ábel Ságodi, Joshua L. Pughe-Sanford, Xuehao Ding, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.29830v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29830v1)

**Summary:** Control is often most valuable precisely where autonomous dynamics are most fragile, and neighborhoods of saddle equilibria provide a canonical local setting in which small perturbations can redirect trajectories toward qualitatively different futures. We study a local stochastic reach-avoid control problem near a saddle equilibrium with a single unstable mode. The objective is to steer trajectories toward a desired region along the unstable coordinate while avoiding escape to the opposite side ...

---

### 27. Across-Brain Rhythms

**Authors:** Nicolás Hinrichs, Merle Fairhurst, Benjamin Rieger, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29661v1)

**Summary:** Neural oscillations are usually studied within single brains, yet human behaviour unfolds between them. Hyperscanning shows that partners converge and diverge in language, movement, physiology and neural activity, but its inter-brain synchrony is measured in 27 ways across 215 studies and can arise from shared input or similar behaviour alone. A single synchrony value says little about where partners are coupled or how. We argue that partners can converge at one level, neural, autonomic, behavio...

---

### 28. Which Stimuli to Scan? Small Image-Set Selection for Image-to-fmri Encoder Training

**Authors:** Navve Wasserman, Roman Beliy, Alex Nguyen, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29576v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29576v1)

**Summary:** Functional MRI (fMRI) offers a powerful way to study human visual perception. Recently, Image-to-fMRI encoders trained on hundreds of participant-specific image--fMRI pairs were shown to accurately predict the participant's fMRI response to new images. However, collecting such extensive training data is often infeasible due to high scanning costs and the limited availability of participants. Achieving higher accuracy with smaller training sets would substantially broaden the applicability of the...

---

### 29. Intracranial recordings from different subjects as a geometry prior for reading natural sounds from human fMRI

**Authors:** Omer Shalev, Yuval Tamir

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28496v1)

**Summary:** Intracranial recordings resolve neural populations that functional MRI blurs, but they come from few patients with sparse electrode coverage. Here, we ask whether a description of natural sounds taken from electrocorticography (ECoG) in one group of people helps to read the same sounds from fMRI in another. We used public data: 15 response components from 272 electrodes in 15 patients, and the fMRI responses of 10 volunteers to the same 165 sounds. Every test was scored on sounds left out of fit...

---

### 30. Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**Authors:** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28320v1)

**Summary:** Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...

---

### 31. Heterogeneous Delays Bias Bump Stability While Preserving a Continuous Attractor

**Authors:** Noah Parks, Zachary P. Kilpatrick

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27747v1)

**Summary:** Propagation delays arise in neural circuits from the finite speed of membrane and synaptic signaling. Circuit models typically take delays to be uniform or to depend on the distance between neurons, which preserves translation symmetry. However, the heterogeneous topography of neural architecture may impose more intricate propagation delay relationships. We study a neural field whose coupling delay depends on the positions of both presynaptic and postsynaptic neurons, and we ask how this heterog...

---

### 32. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 33. Are we aligned yet?

**Authors:** Shiyun Dong, Minh Vu Pham, Jie Mei

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27075v1)

**Summary:** Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...

---

### 34. Human brain maps shape psychological response profiles in LLMs

**Authors:** Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26929v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26929v1)

**Summary:** Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...

---

### 35. Learning to forecast time series independently of the observer

**Authors:** Divyansh Gupta, Robert L. Peach, Adam Gosztolai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26736v1)

**Summary:** Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an under...

---

### 36. When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory

**Authors:** José R. Portillo, Fernando Soler-Toscano

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26452v1)

**Summary:** Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems...

---

### 37. Spike Train Spotting: a novel method to infer synaptic connectivity in brain organoids

**Authors:** Gregorio Rebecchi, Moses Mugonza, Gilles Scarella, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26256v1)

**Summary:** Background Inferring synaptic connectivity from extracellular spike train recordings is a challenge in neuroscience, with direct implications for understanding how neural circuits learn, adapt, evolve. High-density microelectrode arrays (HD-MEAs) now enable to record hundreds to thousands of neurons simultaneously, yet the problem of reliably reconstructing the underlying connectivity from such data remains open New method We develop a new connectivity inference method based on Hawkes processes ...

---

### 38. ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**Authors:** Jun Ye, Yuting Li

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25973v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25973v1)

**Summary:** Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer,...

---

### 39. Few-Shot Cross-Day Neural Decoding of Attempted Handwriting

**Authors:** Yue Chen, Menghan Li, Tatsuo S. Okubo

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25948v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25948v1)

**Summary:** Intracortical brain-computer interfaces (iBCIs) can restore movement and communication, but neural drift can degrade performance across recording sessions and make frequent recalibration burdensome. Conventional approaches jointly train a shared decoder with session-specific input layers, but their effectiveness when only limited calibration data are available for a new session remains unclear. Here, we compare conventional joint training using session-specific input-layer parameters against a t...

---

### 40. An information budget for neural decoding

**Authors:** Michael X Cohen

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25541v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25541v1)

**Summary:** Decoding accuracy is used as evidence for neural representations, as the objective of brain-computer interfaces, and as the premise of neural-data regulation, yet it confounds how much information a recording contains with how well a decoder extracts it. We present a decoding information budget that follows an explicit neural code from spikes to electrodes, and computes the information available to an ideal observer at each stage. The budget separates the losses due to the physics of the measure...

---

### 41. A foundation model of visual brain activity across modalities and species

**Authors:** Dongyang Li, Fan Ye, Liyuan Wang, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24909v1)

**Summary:** Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potential...

---

### 42. How recurrent networks learn from many patterns: a forward-backward dynamical mean-field theory

**Authors:** Mauricio Diaz-Ortiz, Christian Keup, Pietro Rotondo, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24853v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24853v1)

**Summary:** Recurrent networks learn by reshaping the weights that govern their dynamics, and how they do so, when the number of training patterns is comparable to the number of neurons, has remained beyond the reach of existing theories. In this work, we develop a dynamical mean-field theory of Bayesian learning in this regime. For linear networks trained on sequences of T steps, learning is described by a single T x T matrix, the covariance of the readout weights carried backward through the dynamics, who...

---

### 43. Neural Decoding for Brain-Machine Interfaces: A Review and Roadmap via the Lens of Signal Separation

**Authors:** Yangang Li, Yueming Wang

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24729v1)

**Summary:** Neural decoding for intracortical brain-machine interfaces (BMIs) faces two persistent challenges: achieving high within-domain accuracy and maintaining cross-domain robustness. Substantial trial-to-trial variability and limited understanding of complex neural structures and their behavioral roles complicate decoder design, while cross-session nonstationarity undermines robustness. We classify and analyze existing decoders through two complementary lenses: neural signal separation and the model-...

---

### 44. Developmental Reorganization of Neuronal Activity from One-Mode to Many-Mode Criticality

**Authors:** Gustavo Menesse, Joaquín J. Torres, Enrique G. Toribio, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24200v1)

**Summary:** In the developing brain, spontaneous activity guides circuit formation, with highly synchronized bursts progressively giving way to weakly correlated, sparse activity as inhibition matures. How this transition reshapes the collective and informational organization of neural activity beyond the reduction in mean pairwise correlations, and which circuit changes underlie it, remain unclear. Combining longitudinal two-photon calcium imaging of developing mouse somatosensory cortex, adult recordings ...

---

### 45. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 46. Subgroup Specific Explainable Multimodal AI for Precision Diagnosis of Mild Cognitive Impairment in Alzheimer's Disease and Related Dementias

**Authors:** Selva Kumar Maran, Anirudh Sowrirajan, Nagaraj D Halemani, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25772v1)

**Summary:** Alzheimer's disease (AD) is a multifactorial and heterogeneous neurodegenerative disorder for which early, accurate diagnosis remains a major clinical challenge. Existing artificial intelligence (AI) studies aimed at differentiating mild cognitive impairment (MCI) individuals from those of cognitively normal (CN), report considerable variability in diagnostic accuracy. In this study, we developed an interpretable deep learning framework that integrates multimodal data from the Alzheimer's Diseas...

---

### 47. A simple origin for diverse scaling laws in neural activity

**Authors:** Benyuan Liu, Eslam Abdelaleem, Audrey Sederberg

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.23510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23510v1)

**Summary:** Scale-free patterns across neural populations are observed throughout the brain, with a zoology of scaling exponents reported across brain regions, species, and experimental conditions. Why these differences arise is not known. Scaling has been reproduced by networks tuned to criticality and by models in which neurons are coupled to a few latent inputs. We ask how each accounts for differences in exponents and explains empirical observations better. In a locally interacting network tuned to crit...

---

### 48. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 49. The brain learns building topology before it knows the building

**Authors:** Mohammad R. Dastmalchi, Amir Goli, Christopher W. Lynn, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23308v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23308v1)

**Summary:** People who live and work in a building come to know its layout implicitly, often before they can describe it. We tested whether this implicit knowledge depends jointly on the building's topology and on whether room contents follow a topology-aligned rule. Thirty-five adults navigated an eight-room virtual building extinguishing fires; the extinguisher was placed by a wing-contingent rule (Structured) or randomly per room (Unstructured). Structured participants extracted an abstract wing-level re...

---

### 50. The AKT1-MMP9 self-reinforcing pathological loop in neurological Long COVID

**Authors:** Suvojit Hazra, Nilkanta Chakrabarti

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23153v1)

**Summary:** Long COVID (LC) is a multisystem syndrome characterized by persistent fatigue, neurocognitive dysfunction and neurovascular changes following SARS-CoV-2 infection, yet its precise molecular mechanisms remain unclear. This review proposes a literature-derived reciprocal AKT1-MMP9 network wherein intracellular AKT1 functions as a central signaling hub and extracellular MMP9 as its principal proteolytic effector. This network may integrate four interconnected pathological processes, viz. neuroinfla...

---

## stat.ML

**50 papers**

### 1. DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin

**Authors:** Mehrdad Mohammadi, Douglas G. Simpson

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37718v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37718v1)

**Summary:** Dynamic prediction in longitudinal studies often conditions on age or disease duration measured from an estimated rather than observed origin, leading to systematic timing errors. We propose distributional registration (DReg), a modular approach that constructs a calibrated age from pre-landmark biomarker histories before modeling residual event risk. The method aligns individual biomarker histories with age-indexed population templates through a weighted maximum mean discrepancy criterion betwe...

---

### 2. Non-parametric diffusion models for proteins

**Authors:** Wujie Wang, Junhao Xiong, Liam Bai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37480v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37480v1)

**Summary:** Most modern generative protein design methods rely on neural networks. Can new proteins instead be generated directly from data? Diffusion models offer a natural setting for non-parametric generation: recurring local geometry in proteins can guide denoising across scales without copying training structures. We introduce OracleDiff, a family of protein diffusion models that constructs an approximate denoiser from known structures. At each step, OracleDiff retrieves and averages fragments across u...

---

### 3. Distance Profile Distance Hierarchy for Gromov--Wasserstein

**Authors:** YoonHaeng Hur, Yuehaw Khoo, Jinxin Wang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37398v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37398v1)

**Summary:** The distance profile distance (DPD) is a computable lower bound on the Gromov--Wasserstein (GW) distance, but it can vanish between non-isomorphic metric measure spaces. In this paper, we introduce a hierarchy of \emph{higher-order} DPDs, in which the order-$k$ DPD compares the joint law of the distances from a random point to $k$ reference points. For compact metric measure spaces, the hierarchy is nondecreasing in $k$ and converges to the bilinear relaxation of GW; the limit equals GW whenever...

---

### 4. Shattering, Stars, and Thresholds

**Authors:** Steve Hanneke, Amirreza Shaeiri

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37345v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37345v1)

**Summary:** We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dependence on $d$ in the exponent cannot be improved. These three parameters are tied to PAC, active, and online learning, respectively. On a domain of $m$ points, both $\mathfrak{s}$ and $\mathfrak{t}$ are at most $m$, so we recover the polynomial growth in the Sauer-Shelah-Perles ...

---

### 5. Error analysis of PINNs for HJB equations via forward-backward splitting

**Authors:** Samuele Cipriani, Philipp Schmocker

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37292v1)

**Summary:** We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity. Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian m...

---

### 6. When Does Physical Information Help Learning? Minimax Rates for Regression under an Approximate Physical Law

**Authors:** Davit Gogolashvili

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37278v1)

**Summary:** We consider the problem of estimating a regression function from the observations contaminated by random noise when the function satisfies a known linear physical law only approximately. Our estimator is based on physics-informed kernel ridge regression (PI-KRR), where the squared residual of the law is added to the objective of kernel ridge regression. We derive non-asymptotic upper bounds for the expected squared prediction error of this estimator. When the kernel and the physical operator sha...

---

### 7. Nonconvergent Nesterov Trajectories for Smooth Convex Objectives

**Authors:** Peyman Morteza

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36924v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36924v1)

**Summary:** For every $0<α<3$, we construct a smooth, convex function $f:\R^2\to\R$ such that both $f$ and its gradient are globally Lipschitz. The minimizers of $f$ form a line segment, and a bounded Nesterov trajectory has this entire segment as its set of accumulation points, while its velocity and objective values converge to zero. We also construct a smooth convex objective with the same Lipschitz properties for which the minimizers form a ray and the trajectory escapes to infinity. Our results show th...

---

### 8. A Modular Law of Robustness: Heterogeneous Mixtures, Vector-Valued Predictors, and Dependent Data

**Authors:** Tobias J. Peter

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36590v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36590v1)

**Summary:** Bubeck and Sellke's law of robustness says that fitting $n$ noisy samples $\varepsilon$ below the conditional-noise level with a $p$-parameter class forces Lipschitz scale $\varepsilon\sqrt{nd/Q}$, where $Q$ is the logarithmic parameter complexity. We retain this rate while relaxing, in turn, a common isoperimetric constant for all mixture components, scalar output, and sample independence. Heterogeneous mixtures depend on the weighted average of their component constants, subject to composition...

---

### 9. When Does Looping Help? Adaptive Depth and Risk Reversal in Neural Networks

**Authors:** Xinyu Tian, Xiaotong Shen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36453v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36453v1)

**Summary:** Looping can reduce worst-case prediction risk at the expense of making noise easier to fit. We quantify this tradeoff for looped and untied residual ReLU networks trained by least squares under Gaussian regression. Subject to a shared budget on distinct parameters, and given sufficient width and precision, a loop of appropriate depth achieves the minimax rate over a Holder ball of smoothness greater than one. Yet at this depth, every near-minimizer of the training objective suffers risk of the s...

---

### 10. High-Order Perturbation and Inference for Low-Rank Models: A Unified and Deterministic Framework

**Authors:** Ziliang Samuel Zhong, Shuyang Ling

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36419v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36419v1)

**Summary:** Low-rank models arise in a wide range of problems, including principal component analysis, the Procrustes problem, and low-rank matrix recovery. Many such problems can be formulated as the minimization of a nonconvex empirical objective over a matrix manifold, where the objective admits a decomposition into population and perturbation components. Classical perturbation theory primarily studies the estimation error, namely, how close an empirical global minimizer is to its population counterpart....

---

### 11. Non-Stationary Quantum Bandits under a Variation Budget

**Authors:** Jiarui Hu, Sourav Chakraborty, Lijun Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36392v1)

**Summary:** We study stochastic multi-armed bandits whose mean rewards change over time. Quantum mean estimation can use fewer queries than classical sampling. It produces one estimate from many queries to the same arm. If the mean changes during the computation, the learner cannot give earlier queries less weight as it could with individual samples. We show that periodically restarting the learner preserves a quantum advantage. For $K$ arms with bounded rewards and known variation budget $V_T$, our algorit...

---

### 12. Pareto Variational Autoencoder

**Authors:** Mincheol Cho, Yedarm Seong, Joong-Ho Won

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36387v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36387v1)

**Summary:** This paper introduces a new class of multivariate power-law distributions---the symmetric Pareto (symPareto) distribution---which can be viewed as an $\ell_1$-norm-based counterpart of the multivariate $t$ distribution, with the motivation of capturing the heavy tail of the target distribution in generative modeling and bringing robustness to noise in downstream tasks such as image denoising. The symPareto distribution possesses many attractive information-geometric properties with respect to th...

---

### 13. Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule

**Authors:** Brian Jalaian, Venkat R. Dasari

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36359v1)

**Summary:** Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up. Recent work proposes better statistical tests for this keep-or-discard decision. We argue that the first problem is that nobody measures how noisy the score is, and we measure it in four ways. First, we re-run one production LLM distillation-and-quantization pipeline, unchanged, thirty times in each of sixteen settings (480 runs): run-to-run spread varies 3.7-fold across settings, and the i...

---

### 14. How Much of Agent-Benchmark Progress Is Certifiable?

**Authors:** Ayan Chatterjee

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36344v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36344v1)

**Summary:** Agent benchmarks are used both to build systems and to report them, so a reported gain is a gain after selection. We charge selection in bits and ask which claims survive. A benchmark score can support two claims: that a system does better on new tasks from the benchmark's own environments, and that it does better in new environments. For the second claim, selection costs far more. With $n$ environments and $b$ bits of selection, the smallest gain that can be certified when every environment sho...

---

### 15. Local Attraction to Every Effective Width in Shallow ReLU Regression

**Authors:** Lei Huang, Lingyou Pang, Tianyu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36301v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36301v1)

**Summary:** How many distinct break planes can training select if every ReLU unit stays active? We construct a single strongly convex polynomial target on a three-dimensional box for which every effective width from $1$ to $m$ is locally attracting in a shallow network of width $m$. With uniform inputs, trainable biases and signed output weights, population gradient flow and full-batch gradient descent can reach each prescribed allocation of units to planes from an open set of initial parameters with distin...

---

### 16. Structural Reinforcement Learning for Continuous-Time Mean-Variance Portfolio Selection with Latent Volatility

**Authors:** Ming Cheng, Zhao Chen, Christina Dan Wang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36300v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36300v1)

**Summary:** In continuous-time mean-variance portfolio selection, replacing spot variance with a consistent estimate based on realized variation can shift the limiting root of the martingale equation for policy evaluation. We derive the bias and show how common shocks to wealth and volatility can generate it. Averaging the instruments over a fixed window while retaining one-step value increments removes the asymptotic bias. We bound the difference between feasible and full-state moments for the same window....

---

### 17. Scalable Multi-object Tracking with STARS: A Structured Trans-dimensional Rao-Blackwellised Gibbs Sampler

**Authors:** Qing Li, Runze Gan, Sara Wade, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36289v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36289v1)

**Summary:** This paper proposes STARS, a structured trans-dimensional Rao-Blackwellised Gibbs sampler for joint multi-object detection and tracking in clutter under a non-homogeneous Poisson process measurement model. We formulate multi-object tracking directly in a variable-dimensional state space and perform Bayesian inference over object number, kinematic states, extents, and data associations without pre-specifying a maximum object count. STARS embeds reversible jump Markov chain Monte Carlo (RJMCMC) mo...

---

### 18. Rate-Optimal All-Time Wasserstein Generation by Fixed ReLU Recurrences

**Authors:** Lei Huang, Lingyou Pang, Tianyu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36284v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36284v1)

**Summary:** We determine the worst-case Wasserstein error for a generator that repeatedly applies one fixed ReLU layer to a state initialized from a scalar uniform input. For any Borel law on $[0,1]^k$, a single real bias programs a rational layer of width $4k+29$ to attain $W_p$ error $O_{k,p}((1+t)^{-1/k})$ at every integer time $t\geq 0$ for all finite $p\geq 1$. A matching lower bound holds for the generated laws even if a fixed-width competitor chooses all parameters and a common stopping time anew for...

---

### 19. Augmented Projection Pursuit for Debiased High-Dimensional Causal Inference

**Authors:** Meilin Wang, Wei Huang, Zheng Zhang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36245v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36245v1)

**Summary:** High-dimensional causal inference is often complicated by nuisance estimation errors that propagate into first-order bias in the target estimator. Density ratio estimation is central to many weighting-based causal and semiparametric procedures, but is typically optimized on its own, without accounting for how its estimation error affects the downstream inferential target.   We propose Augmented Projection Pursuit Density Ratio Estimation (APPDRE), an outcome-augmented density-ratio learning fram...

---

### 20. Local Constraint-Based Causal Discovery in the Presence of Cycles and Latent Variables

**Authors:** Zheng Li, Feng Xie, Haocheng Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36205v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36205v1)

**Summary:** Local causal discovery is of practical importance because many practical needs call only for identifying the causal structure surrounding a single target variable, making recovery of the entire global structure unnecessary. However, existing local methods typically assume acyclicity or the absence of latent variables. We study local causal discovery when cycles and latent variables are both present. We first characterize a local region sufficient for target-specific structure learning and establ...

---

### 21. Matching Subsequence Counts Does Not Determine Whether a Network Learns

**Authors:** Jiaxuan Guo, Jingxin Yang, Youran Sun, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36159v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36159v1)

**Summary:** When a model trains on several data sources, an order with lower prediction risk (expected squared error) at a checkpoint can lose its lead later. Once two runs switch to the same data mixture and continue forever, how much of their earlier order determines the limiting risk? We count all subsequences of source labels up to a fixed length, adjacent or not. We prove that for any such length the counts can agree while the limiting risks differ. Two Gaussian sources and one hidden unit suffice, and...

---

### 22. Bayesian Active Ranking from Pairwise Comparisons: A Unified Framework for LLM Leaderboards

**Authors:** Muting He, Pangpang Liu, Will Wei Sun

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36136v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36136v1)

**Summary:** Chatbot Arena is a live platform that ranks large language models (LLMs) using human judgments of paired responses. Human judgments are costly and noisy, so the platform must use them efficiently and reassess the reliability of its leaderboard as votes arrive. Our Bayesian framework uses a joint posterior over model qualities to report rankings, quantify uncertainty, and plan comparison budgets. At each step, we report the ranking that minimizes the posterior expected Kemeny distance. We define ...

---

### 23. Gram Matrix Acceleration of Boosting-Based Temporal Response Function Estimation in Eelbrain

**Authors:** Xiao Shao

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36135v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36135v1)

**Summary:** Temporal response functions (TRFs) model the relationship between time-varying predictors and neural responses across different time delays. In Eelbrain, TRFs can be estimated using boosting, which repeatedly evaluates small changes to individual coefficients. This process becomes computationally expensive when long recordings and many neural response locations are analyzed. We present a Gram matrix formulation of L2 boosting that reduces the computational cost of each iteration from $O(TP)$ to ...

---

### 24. Multiscale Local Extended Nearest Neighbors via Bidirectional Evidence

**Authors:** Weiwei Xie, Bo Tang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36087v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36087v1)

**Summary:** Extended nearest neighbor (ENN) classification improves on ordinary k-nearest neighbors (KNN) by considering both the neighbors of a query and training samples for which the query becomes a neighbor. Its global coherence objective, however, uses one neighborhood scale and can be influenced by graph regions unaffected by a query. We introduce Multiscale Local Extended Nearest Neighbors (ML-ENN), which fuses locally radius-normalized forward and reverse class evidence over several neighborhood siz...

---

### 25. Statistical Obstructions and Algorithms in Learning with Partial Missingness

**Authors:** Constantine Caramanis, Alkis Kalavasis, Alexandros Kouridakis

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36050v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36050v1)

**Summary:** We consider parameter estimation tasks when high-dimensional observations have missing coordinates. We focus on the realizable contamination model, where an $\varepsilon$-fraction of the observations are subject to an arbitrary (and unknown) missing not at random mechanism, while the rest are missing completely at random. Prior work has focused on the important case where the missing patterns are all-or-nothing (i.e., each datapoint is either entirely missing or completely observed), leaving par...

---

### 26. Minimax estimation in entropic optimal transport

**Authors:** Pui Kuen Leung, Riku Okada, Samuel Lok-Hei Wong

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36049v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36049v1)

**Summary:** We study the minimax risk of estimating the entropic optimal transport cost and the density of its optimal coupling jointly in the sample size $n$ and the regularization parameter $\varepsilon$. For the cost $\|x-y\|^p$ on $[0,1]^d$ with $p>0$, $s=p\wedge2$, and $d>2s$, we establish the minimax rates $n^{-s/d}\wedge n^{-1/2}\varepsilon^{1-d/(2s)}$ and $1\wedge n^{-1/2}\varepsilon^{-d/(2s)}$ for estimating the cost under absolute loss and the coupling density under squared Hellinger loss, respect...

---

### 27. A Bayesian Framework for Evaluating Large Language Models as Synthetic Participants

**Authors:** Konstantina Sokratous, Niels L. Bracher, Jerry M. Huang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35815v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35815v1)

**Summary:** A central challenge in using large language models (LLMs) as synthetic participants is determining which inferences their responses can support. We introduce a general measurement framework that combines generative cognitive models, amortized Bayesian inference, and adaptive experimental design. It enables efficient assessment of reliability, human-likeness of inferred preferences, and cross-task consistency. Comparing valuations of risky and delayed rewards in 924 humans and five LLMs, we find ...

---

### 28. Simultaneous Estimation and Uncertainty Quantification for Physics-Constrained Machine Learning using Variational Inference

**Authors:** Angan Mukherjee, Victor M. Zavala

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35431v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35431v1)

**Summary:** Physics-constrained machine learning (PCML) models embed physical knowledge into machine learning models to improve data efficiency, generalizability, and consistency. Quantifying the uncertainty of these models is critical for control, experimental design, and process design, but is challenging because such models embed neural networks (NNs) within complex physical structures. We propose a variational inference (VI) framework for PCML models (VI-PCML) that simultaneously estimates parameters an...

---

### 29. The Dimension-Free Query Complexity of Exact Gaussian Tilting

**Authors:** Roi Vence-Nogueira

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35381v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35381v1)

**Summary:** How much more expensive is exact sampling than sampling with total variation error $0.99$? Can we sample from Gaussian tilted measures at the same cost no matter the dimension?   We prove that drawing an exact sample from the measure proportional to $e^f Dγ_d$, given only scalar evaluations of $f$, has optimal dimension-free expected query complexity $Θ(L e^{L^2/8})$ as $L\to\infty$, requiring only that $f$ be $L$-Lipschitz. The same order holds for every fixed total variation error below one. T...

---

### 30. Reinforcement Learning for Multitype Epidemic Control

**Authors:** Giacomo Iannucci, Petros Barmpounakis, Alexandros Beskos, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35298v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35298v1)

**Summary:** Pandemic preparedness requires tools for optimally deploying mitigation measures. We investigate whether adaptive non-pharmaceutical interventions could have reduced the health burden of COVID-19 in England, Belgium and California without exceeding the social contact cost of historical government responses. We combine stochastic age-structured epidemic models and country-specific contact reconstructions with sequential particle filtering and receding-horizon reinforcement learning. Intervention ...

---

### 31. Interpretable and Sparse Surrogate Biomarker Discovery

**Authors:** Maximilian Schuessler, Min Woo Sun, Jonathan Taylor, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35110v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35110v1)

**Summary:** Robust feature selection and biomarker discovery remain central challenges in statistical learning, with direct implications for reliable and interpretable prediction in biomedicine and beyond. While supervised statistical learning has primarily focused on identifying sets of optimal predictors (target features), the discovery of surrogate features, i.e., those that carry meaningful signal while being correlated with target features, remains an understudied problem. Here, we develop a post-fitti...

---

### 32. Nonparametric faithfulness violations due to cancellations of directed paths

**Authors:** Silvan Vollmer, Bruna Bazaluk, Alex Markham, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35099v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35099v1)

**Summary:** Faithfulness is a common assumption in causal discovery and is violated when there are conditional independences not implied by the graph. We study when a cancellation of a directed path from a source variable to a target variable occurs and violates faithfulness. We formalise cancellations of a directed path in nonparametric structural causal models and focus on pointwise cancellations, where varying the value of the noise at the source variable leaves the target variable unchanged. A pointwise...

---

### 33. Quantitative limits of tensor programs for backward passes and gradient descent

**Authors:** Eloy Mosig García

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.37191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37191v1)

**Summary:** We extend the quantitative theory of Gaussian-process limits of wide random neural network with arbitrary architectures to backward passes, which compute gradients of the hidden states of the network. Using the tensor programs formalism, we bound the Wasserstein distance between the joint law of the forward and backward variables of a finite-width network and its Gaussian limit. Under a non-degeneracy condition, the bound is of order inverse square-root of the widths, which is optimal in general...

---

### 34. Beyond Content and Style: Partially Preserved Factors in Self-Supervised Learning from Augmentations

**Authors:** Ciarán M. Gilligan-Lee, Beata Zjawin, Ana Belén Sainz

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34922v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34922v1)

**Summary:** Identifiability results for self-supervised learning from augmentations recover the factors that every augmentation preserves and discard the rest, but only for encoders that align augmented views perfectly. Practical objectives such as InfoNCE deliberately stop short of perfect alignment to avoid collapse, and many well-used augmentation policies preserve many factors only some of the time: SimCLR's crops move an object on some draws and not on others, and its colour jitter changes the hues on ...

---

### 35. When Should Models Adapt? Calibrated Point-wise Gains from the Flip Set

**Authors:** Linhe Zheng, Zhuolin Zhong, Ziyan Chen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34865v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34865v1)

**Summary:** Test-time adaptation (TTA) helps on average but often hurts: applied always, published TTA methods lower accuracy on up to 92% of corruption domains, and without target labels nobody can tell when. We study the deployment decision itself: should a label-free update be used on this batch, and on which points? An update changes predictions only on its flip set, where it disagrees with the deployed model; the flip set is observed, only how its flips split into corrections and errors is not. CAG-Nes...

---

### 36. Transport Map Likelihood Metamodels for Bayesian Updating under Hybrid Uncertainty

**Authors:** Jan Grashorn, Lukas Fritsch, Francesca Marsili, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34856v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34856v1)

**Summary:** Bayesian updating under hybrid uncertainties is computationally challenging when model inputs are described by probability distributions with uncertain parameters. Traditional updating approaches require numerous model evaluations in a double-loop scheme to update these distribution parameters, making them impractical for complex engineering models. We propose a transport-based likelihood metamodel that overcomes this limitation using optimal transport. The method constructs surrogate models dir...

---

### 37. Pure privacy for structured problems in polynomial time

**Authors:** Hongjie Chen, Deepak Narayanan Sridharan, David Steurer

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34609v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34609v1)

**Summary:** We study pure differentially private (DP) estimation and optimization problems with low-rank or sparse structure. Information-theoretically, the privacy cost of these problems scales with the small intrinsic dimension of the underlying structure. Existing algorithms face a tension: higher-dimensional convex relaxations enable efficient computation but incur privacy costs scaling with the larger ambient dimension, whereas working directly in the intrinsic dimension loses convexity. We resolve thi...

---

### 38. Homogeneous Autoencoders: Magnitude-Preserving Representation Learning

**Authors:** Ashley Turner

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34479v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34479v1)

**Summary:** Standard nonlinear dimension-reduction methods do not in general guarantee preservation of observation magnitude, limiting their use in magnitude-sensitive tasks such as extreme-value analysis. We introduce the Homogeneous Autoencoder (HAE), whose encoder preserves a prescribed magnitude exactly while learning a map from ambient to latent directions. The encoder is positively homogeneous, so rescaling an observation rescales its latent point by the same factor. The decoder preserves the same mag...

---

### 39. On the Long-Range Decay of RoPE Inner Products

**Authors:** Or Zilberman, Saharon Rosset

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34444v1)

**Summary:** Positional embeddings, in particular Rotary Position Embeddings (RoPE; Su et al., arXiv:2104.09864), have had a profound impact on attention mechanisms and transformer methodology. These approaches aim to integrate positional information into the attention mechanism, with one of the main goals being to facilitate long-range decay of weights, that is, to minimize the influence of remote tokens. For RoPE specifically, the long-range decay was investigated in the original manuscript, and an upper b...

---

### 40. Optimal and Dimension Free Regret For Multi-Index Bandits

**Authors:** Devdan Dey, Ved Danait, Sujoy Bhore, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34438v1)

**Summary:** We introduce online learning in the multi-index bandit setting, a semiparametric generalization of $d$-dimensional contextual bandits in which the expected reward is an unknown multivariate function of $r\ll d$ unknown latent projections of the context. This captures richer dependencies than single-index bandits but introduces the challenge of simultaneously recovering a latent subspace and learning an unknown multivariate reward function. We focus on monotone reward functions and develop algori...

---

### 41. Foundations and Limits of Risk Guarantees for Scenario Decisions

**Authors:** Giuseppe C. Calafiore

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34351v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34351v1)

**Summary:** In this paper, we study the risk of decisions computed from $N$ independent observations, that is, the probability that the decision rejects a fresh observation. Scenario programs, convex hulls and conformal thresholds computed on calibration data share a common structure: a small subcollection of the observations, which we call a ``boundary,'' may suffice to determine the decision, and several boundaries may determine the same decision. We consider decision rules whose families of boundaries ha...

---

### 42. Global Convergence of EM for Univariate Gaussian Mixtures with Free Weights

**Authors:** Amnon Balanov, Tamir Bendory

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34252v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34252v1)

**Summary:** Expectation-maximization (EM) for Gaussian mixtures with fixed weights can converge to suboptimal population local maxima, even when the components are well separated. Surprisingly, we show that treating the mixture weights as unknown, even when they are known, fundamentally changes the optimization landscape. For univariate Gaussian mixtures with known common variance, this form of overparameterization eliminates all suboptimal population local maxima, provided that the fitted model has at leas...

---

### 43. Sharp Resolution Limits for Recovering Metric Graph Topology from Diffusion Scores

**Authors:** Ziqi Zhao, Run Xu, Yu Chen, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34206v1)

**Summary:** A diffusion score can achieve low average denoising error yet miss a short connector that holds a graph together. How accurately must a score be learned to preserve global topology? For regular embedded metric graphs, we characterize the critical population excess risk below which the score uniquely determines topology. Under a normalized power-law noise schedule with exponent $a \ge 0$, this threshold scales as $C_a ρ^{a+1}$ with dimension-independent constants. At feature scale $ρ$, this rate ...

---

### 44. Flow-assisted controlled transport (FACT): generative sampling with differentiable paths

**Authors:** Gert Aarts, Renzo Kapust, Jan M. Pawlowski, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34173v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34173v1)

**Summary:** We propose flow-assisted controlled transport (FACT), a learned nonequilibrium sampler moving configurations in lattice field theory along a schedule in action parameters. The path weights are differentiable in these parameters, giving derivatives of observables along the entire schedule. No pre-acquired training data are needed. Each step combines a stochastic move and a flow, which reduce different components of the weight variance and provide independent handles on the effective sample size. ...

---

### 45. Adaptive deep credible sets

**Authors:** Ilsang Ohn

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34116v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34116v1)

**Summary:** We study when credible balls of a Bayesian neural network with adaptive architecture are honest confidence sets for the regression function and shrink at the oracle rate. Honest adaptive sets exist only under a condition on the regression function, which for neural networks is hard to verify, since it needs lower bounds on the approximation errors of this function over the whole neural network sieve. We formalize a neural network version of the excessive-bias restriction, called complexity polis...

---

### 46. Unlocking Prefix Sharing in Time Series Foundation Models

**Authors:** Yunqin Zhu, Feng Qiu, Yao Xie

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34053v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34053v1)

**Summary:** Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast. Language models avoid this by reusing the key-value (KV) cache of a shared prompt, but such reuse is exact only if the representation of the history does not depend on what differs between forecasts. By tracing this dependency across 14 TSFMs, we find that causal attention is neither necessar...

---

### 47. Optimal Variance Swaps

**Authors:** Emanuele Luzzi, Paul Schneider, Rohan Sen

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33918v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33918v1)

**Summary:** This paper develops a nonparametric estimator of the generalized variance swap with maximal Sharpe ratio. A single convex contract function sets both the weights of the replicating option strip and the delta hedge in the forward, so that the data determine where variance exposure accrues. The investment problem is a projection of the unit payoff onto the closed convex cone of attainable swap payoffs. We estimate the contract function in a reproducing kernel Hilbert space and derive finite-sample...

---

### 48. Dynamic Manifold Learning

**Authors:** Ruoxu Tan, Huaqing Jin, Yiming Zang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33898v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33898v1)

**Summary:** In many applications, signals from numerous locations or channels are observed across time, frequency, or another domain, yet existing dimension reduction methods largely rely on linear structure. We introduce a novel dynamic manifold framework in which the unknown low-dimensional geometry underlying these observations varies smoothly over the functional domain. Our method combines integrated graph Laplacian energy with a fractional Sobolev smoothness penalty to obtain nonlinear functional repre...

---

### 49. Converting Neural Architectures to Clustering Algorithms

**Authors:** Alan Oursland

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33843v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33843v1)

**Summary:** Neural networks trained by gradient descent and classical clustering algorithms such as K-Means are usually treated as separate worlds: one updates weights by iterative backpropagation, while the other alternates explicit statistical updates. Yet during training, many single-layer neural networks that score inputs by distance or similarity under a soft competition loss are silently performing Expectation-Maximization (EM) via gradient descent. Calling such architectures Neural EM, we present a s...

---

### 50. Quality-Blind Detection of Settling in Agentic AI Loops

**Authors:** Shiqiang Wang, Herbert Woisetschläger

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33758v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33758v1)

**Summary:** In an agentic AI loop, a generator proposes a change, an evaluator accepts or rejects it, the accepted change is applied, and the cycle repeats. The loop usually cannot see the true quality of what it produces, so practitioners often give it a fixed budget of rounds. With this practice, the loop may continue running even after it has stopped improving, which wastes compute and may also end up with a worse quality than stopping earlier. In this paper, we propose a stopping algorithm that detects ...

---

