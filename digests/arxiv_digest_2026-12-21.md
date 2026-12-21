# arXiv Daily Digest - 2026-12-21

Total papers: 350

---

## cs.AI

**50 papers**

### 1. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

**Authors:** Rui Li, Zexin He, Chengkai Jin, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31345v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31345v1)

**Summary:** While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We furth...

---

### 2. SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions

**Authors:** Ethan Mendes, Syrine Belakaria, Alan Ritter, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31328v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31328v1)

**Summary:** Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environme...

---

### 3. DispatchEvolve: Autonomous Policy Evolution for Industrial Ride-Hailing Dispatch Engines with Multi-Objective Constraints

**Authors:** Zirui Yuan, Tongfei Lyu, Kai Wan, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31313v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31313v1)

**Summary:** Ride-hailing dispatch engines must continually adapt to changing demand, supply, and driver behavior while protecting multiple coupled business objectives. Remaining gains are concentrated in specific operating scenarios, yet which scenarios and policies to modify are unknown, and locally promising edits often conflict when integrated. We formulate this task as constrained multiobjective dispatch engine evolution and propose DispatchEvolve. In each round, Trace-Grounded Local Policy Evolution di...

---

### 4. Can Misalignment Spiral out of Control in AI Agent Teams?

**Authors:** Maria-Florina Balcan, Avrim Blum

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31309v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31309v1)

**Summary:** Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others.   In this work, we initiate the analysi...

---

### 5. QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding

**Authors:** Zhi-Kai Chen, Mo-Han Ding, Wen-Hao Guo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31275v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31275v1)

**Summary:** Autoregressive decoding generates one token at a time, limiting the speed of language model inference. In speculative decoding, a smaller model drafts tokens, and the target model verifies them in parallel. Acceptance and correction rules preserve the target distribution. In multi-candidate speculative decoding, the draft model independently samples a group of candidates for the next token, and accepting any one of them lets decoding continue along its draft branch. We aim to maximize the probab...

---

### 6. Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?

**Authors:** Haizhou Shi, Srijan Bansal, Zeyu Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31265v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31265v1)

**Summary:** Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration. Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration. We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight models, five benchmarks, and two harnesses. We find that increased parallel activity...

---

### 7. PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?

**Authors:** Shangxu Ren, Qiguang Chen, Yao Lai, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31262v1)

**Summary:** While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in isolation, obscuring how spatial layouts dictate pin escape, dynamic signal return, and 3-...

---

### 8. Discovery of Adversarial Endgame Chess Positions

**Authors:** Jonathan Rosenthal, Ananth Shreekumar, Ruoyu Song, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31237v1)

**Summary:** Modern chess engines are widely treated as ground-truth oracles, yet in specific adversarial positions they choose moves that change the game-theoretic outcome. Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth. Our core contribution is a data-driven characterization of the error landscape: adversarial positions are not uniformly distributed but instead form dense local clu...

---

### 9. LLM as a Privacy Agent: Investigating Interdependent Privacy Decisions

**Authors:** Wesley H. Kwan, Fabiha Neaz, Dev Mayank Thakkar, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31206v1)

**Summary:** Large language models (LLMs) are increasingly being considered to be used as privacy agents, making data-sharing decisions on behalf of their owners. However, in many cases, data subjects may include other people in addition to the owner. This gives rise to interdependent privacy (IDP), a condition in which an individual's privacy is affected not only by their own decisions but also by the data-sharing behaviors of others. As LLMs increasingly make privacy decisions, it is crucial to understand ...

---

### 10. Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers

**Authors:** Ruihua Luo, Yuan Guo, Jiaxuan Li, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31191v1)

**Summary:** Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability. We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data. Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry ...

---

### 11. Decision Certificates Without a Shared Snapshot: Budgeted Evidence Planning for Tool-Using Agents

**Authors:** K. Bhargavi, Muralidhar Kurni

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31172v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31172v1)

**Summary:** Tool-using agents often face a decision after reading independent systems at different times. When those systems expose only aggregates, the agent must decide which additional counts to request and when the available evidence cannot justify a verdict. We introduce a certificate for threshold rules over a matched roster and an evidence planner with a fixed observation budget. Two local revision fences bound the observation window at each source. A dynamic program computes the strongest bounds the...

---

### 12. Thaw: A Continuous-Time World for Cooperative AI Research

**Authors:** Jeffrey Kent, Robert Ronan, Gerasimos Lampouras

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31169v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31169v1)

**Summary:** While a language model on a team is reasoning, its teammates keep acting and the world keeps changing. Existing environments either pause the world while an agent thinks or are built for trained policies acting at a fixed rate, so the cost of deliberation and the demands of cooperation are rarely studied together, and seldom with humans on the same team. We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied. A scenario file...

---

### 13. AI Negotiators on eBay: Market Data versus General Intelligence

**Authors:** Matt Backus, Dirk Bergemann, Soheil Ghili, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31168v1)

**Summary:** We build AI negotiators for a real market, eBay's Best Offer platform, and measure them against the humans who trade there. Using millions of negotiations, we first fine-tune a language model to reproduce how buyers and sellers bargain and what they write. This clone of the market matches held-out negotiations closely and serves as our laboratory: in it we bound traders' unobserved reservation prices, put frontier large language models (LLMs) in the place of human traders, and train a small nego...

---

### 14. Villanova-2B: European Open Multilingual and Multimodal Language Models

**Authors:** Stefano Simonazzi, Kamyar Zeinalipour, Matteo Gabburo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31152v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31152v1)

**Summary:** The rapid progress of large language models has been concentrated in English-centric, often closed systems, leaving many European languages underserved and limiting the transparency, sovereignty, and reproducibility that open development affords. To help close this gap, we present Villanova-2B, a family of open language models focusing on five European languages (English, German, French, Italian, and Spanish), spanning text and vision-language understanding. We describe the full development pipe...

---

### 15. Certified Taps: Private White-Box Monitoring for Agentic Supply Chains

**Authors:** Mark Chen, Andrés Fábrega, James Austgen, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31144v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31144v1)

**Summary:** Frontier machine learning (ML) labs today increasingly rely on white-box monitoring mechanisms for runtime safety interventions. Such mechanisms introspect into the internals of a model, allowing for more accurate and cost-effective safety decisions. However, modern agentic systems are assembled via complex software supply chains, that combine components from many different providers. Deploying white-box mechanisms across multi-provider agentic systems remains a challenge, as component providers...

---

### 16. Evidence-Guided Scientific Agents for Molecular Photophysics

**Authors:** Kuo-cheng Wu, Zexin Wei, Zijie Qiu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31142v1)

**Summary:** LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, an...

---

### 17. Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics

**Authors:** Avirup Das, Jaeyoung Lee, Samuel Kaski

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31136v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31136v1)

**Summary:** Joint-embedding predictive world models learn visual representations and latent dynamics without reconstructing observations, offering a compact space for planning and optimal control. However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics. We study these properties using a relation-Dirichlet objective to shape the geometry of the learned representation. For an analytical VICReg formulation with soft anti-collapse regul...

---

### 18. CulturalSynth: Bridging the WEIRD Gap for More Equitable Cross-Cultural Opinion Predictions

**Authors:** Haijiang Liu, Chao Gao, Muzhi Zhou, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31127v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31127v1)

**Summary:** As large language models become global infrastructure, predicting balanced cross-cultural human opinion distributions is critical for equitable social simulation. However, current LLMs underperform on distributional prediction in non-WEIRD (Western, Educated, Industrialized, Rich, Democratic) countries because they lack verifiable cultural grounding and coherent rationales that connect context to predictions. We introduce Cultural Synthesis (CulturalSynth), a coupled knowledge--reasoning system ...

---

### 19. A scalable architecture for learning economic world models

**Authors:** Arnau Quera-Bofarull, Sebastian Towers, Sophia Davies, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31123v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31123v1)

**Summary:** The economy is an evolving self-organized complex adaptive system for which improvements in prediction and control would enable better public policy, business, and financial decisions. Despite this, the accuracy of macroeconomic forecasts has hardly improved in the last fifty years. While the AI revolution has led to breakthroughs in many other domains, this has not yet happened in economics. This paper discusses the challenges in applying machine learning and inference to economic phenomena and...

---

### 20. Hardware-Aware Language Model Quantization for a Many-Core AI Inference Accelerator

**Authors:** Muhammad Ahmad, Khurram Usman Mazher, Taimur Ahmad, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31117v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31117v1)

**Summary:** Edge accelerators for ML/AI workloads are designed around trade-offs between peak performance, memory capacity and bandwidth, power, and cost, with vendor economics driven by volume rather than per-unit margin. Because deployed silicon cannot be refreshed on the cadence of model releases, gains must increasingly come from the algorithmic side: pushing out the Pareto frontier of accuracy, memory footprint, and throughput within the constraints of hardware already in the field. Given the extensive...

---

### 21. Frequencies Rank, Probabilities Allocate: Calibrated Draft Trees for Drafter-Free Speculative Decoding

**Authors:** Chenyu Wang, Yi Liu, Baoqing Li, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31111v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31111v1)

**Summary:** In drafter-free speculative decoding, n-gram frequencies can rank continuations from the prompt, prior output or a datastore correctly yet misallocate the draft budget. We prove that a continuous, strictly increasing map of edge scores preserves best-first allocation on all trees if and only if it is a power map. Even perfect sibling rankings can lose a factor of $K$ in expected accepted draft tokens. Errors in conditional acceptance probabilities along root paths bound this loss. To correct mis...

---

### 22. SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing

**Authors:** Rifat Rafiuddin, Faria Zarin Subah

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31107v1)

**Summary:** Knowledge edits should change a requested behavior without perturbing unrelated behavior, yet a low-rank adapter can alter broad internal directions despite updating few parameters. We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA optimization. Normalized edit-loss gradients select the smallest bounded latent set covering a target attribution mass; only the edit gradient is routed through this fixed set, while preservation gradie...

---

### 23. Physiological world models need an explicit model of observation

**Authors:** Nicholas Konz, Geffen Cooper, Jie Peng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31082v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31082v1)

**Summary:** Physiological world models (PWMs) represent a person's evolving internal physiological state from incomplete measurements. By predicting how variables such as blood pressure, heart rate, or glucose evolve between observations and respond to treatments, behavioral changes, or environmental exposures, PWMs could anticipate clinically significant physiological changes. Yet, clinical decisions, sensor conditions, and resource constraints also shape which measurements are obtained, when, and how reli...

---

### 24. Governed Generation Compared Against High-Quality Instructional Materials: An Expert Test of Grade 6 Mathematics Lessons

**Authors:** Jason Schweid, Peter Coe, Lisa Keller, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31081v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31081v1)

**Summary:** Resolve is a curriculum engine. It builds explicit curriculum blueprints from libraries of psychometric, cognitive science, and instructional design specifications, and then uses large language models to generate lessons, supports, and assessments. We call this governed generation. Its specifications build on cognitive diagnostic assessment in the evidence-centered design tradition. Governance makes every part of a lesson traceable. Before such an engine can matter, it must be shown that governa...

---

### 25. Think Smarter, Focus Wisely: Adaptive Cognitive Allocation for LLM Reasoning

**Authors:** Haosheng Chen, Yun Hua, Xiangfeng Xu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31065v1)

**Summary:** Encouraging longer chains of thought is a common design practice for improving LLM reasoning. However, recent studies show that thinking more can backfire. In response, prior studies have typically employed augmented reasoning strategies to enhance performance. While these approaches often improve reasoning robustness and yield higher accuracy, they may also generate excessively long chains, which introduce redundant checks, demand disproportionate reasoning effort, and ultimately lead to ineffi...

---

### 26. ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback

**Authors:** Zikai Wang, Zhilu Zhang, Zhixiong Ma, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31059v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31059v1)

**Summary:** Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop through an iterative execute-feedback-refine cycle. By running both demonstrated...

---

### 27. Diagnosing Medical Domain Adaptation in Vision-Language Models via Partial Information Decomposition

**Authors:** Zeruo Yang, Chao Gao, Ting-Chih Chen, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31046v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31046v1)

**Summary:** Medical domain adaptation improves the performance of large vision--language models (LVLMs) on medical visual question answering (VQA), yet how adaptation changes multimodal information use remains poorly understood. We introduce MedAdapt-PID, an information-theoretic framework that decomposes decision-related information into redundant, visual-unique, textual-unique, and synergistic components. We evaluate neural BATCH and discrete BROJA, identify reliability limitations in BATCH, and adopt a d...

---

### 28. Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression

**Authors:** Patrik P. Süli, Gergő Szabó, György Eigner, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31030v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31030v1)

**Summary:** Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them usin...

---

### 29. Designing Digital Journalistic Agents: A Three-Country Experiment on Audience Preferences for AI Interlocutors in the News

**Authors:** Tobias Rohrbach, Yulia Kukles, Victoria Vziatysheva, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31028v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31028v1)

**Summary:** Newsrooms are experimenting with audience-facing artificial intelligence (AI), yet little is known about how such applications, for instance, digital journalistic agents, should be designed. We contrast two alternative logics of expectation transfer: interaction transfer, which carries general principles of human-technology interaction, such as humanlike cues raising social presence, over to journalism, and normative transfer, which applies to AI interlocutors the norms audiences hold toward jou...

---

### 30. Thinking Slow about Ethics: Theory of Mind and the Limits of Neural Moral Reasoning

**Authors:** Jessica Ciupa, Nijesh Upreti, Vaishak Belle, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31018v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31018v1)

**Summary:** Kahneman's distinction between automatic System~1 and deliberative System 2 reasoning offers a unifying, functional frame for three open problems in ethical AI: measuring what large language models do, verifying when their reasoning is auditable, and specifying the cognitive structure moral agency requires. We argue as a hypothesis extending Kahneman's framework, as previously applied to reasoning in AI, arguing that moral coordination between agents cannot be reduced to an individual-agent capa...

---

### 31. Incoherent Feedback: Eliminating Residual-Stream Massive Activations in Orthogonalized Pretraining

**Authors:** Peng Xu, Jiacheng Sun

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31016v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31016v1)

**Summary:** Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW. We trace these massive activations to a three-link feedback loop with the language-model head: cross-entropy calibration injects a token-shared gradient along the hidden-state mean (with or without explicit vocabulary biases), head-side AdamW b...

---

### 32. Where Should Observations Enter? Dual-Path Integration for Continuing Sensing with Recurrent Gaussian States

**Authors:** Huaxi Huang, Jiaming Liu, Xi Zhou, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31009v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31009v1)

**Summary:** Reconstructing dense unsteady flow fields from sparse measurements near an object is an underdetermined inverse problem, as most of the field is never directly observed. A common latent-state design for sparse flow reconstruction compresses the available measurements into a single latent state and decodes every requested coordinate from that state. Although efficient for temporal propagation, this design couples state updating with query readout: when the latent state is the decoder's sole inter...

---

### 33. Exact, Batch-Invariant and Fast Test-Time Query Optimization for Late-Interaction Retrieval

**Authors:** Chenyu Wang, Yi Liu, Baoqing Li, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31005v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31005v1)

**Summary:** Test-time query optimization (TTO) refines a query embedding with a few gradient steps against a frozen candidate pool. With late-interaction retrievers, the outcome depends on how each step's scans are executed: TF32 tensor cores change maxima and selected vectors, and the batch shape can change the reduction order of FP32 matrix products, so the same request can return different rankings under different traffic or kernels. We present ExactTTO, an executor whose TTO runs are bitwise identical t...

---

### 34. MedCOBE: Diagnosing LLMs' Collaboration Failures before Clinical Deployment

**Authors:** Kai Tzu-iunn Ong, Juhyun Park, Eun Young Choi, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30989v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30989v1)

**Summary:** Large language models are increasingly deployed as collaborative partners in the clinical domain, supporting clinicians through interaction. Yet their evaluation often relies on MedQA-style benchmarks that assess LLM knowledge in non-interactive, standalone settings. This evaluation-deployment gap raises a question: does an LLM's standalone performance reflect its ability to support clinicians through interaction? Across 20 LLMs, we observe large performance drops in deployment-like interactions...

---

### 35. LLM-based Multi-Agent Coordination for Supply Chain Disruption Recovery under Partial Information

**Authors:** Ge Zheng, Guangya Hao, Lea Karbevska, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30988v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30988v1)

**Summary:** Supply chain disruption recovery requires timely coordination among firms with partial information. We investigate large language model (LLM)-based coordination in simulated production recovery involving a buyer, supplier, and carrier. We evaluate three LLM-based multi-agent settings (baseline, decision aids, and decision aids with guardrails) against a rule-based benchmark using 192 disruption cases. Baseline LLM agents incur higher operating costs than the benchmark. The setting with decision ...

---

### 36. ReFactor: Reflection-Augmented Agentic Video Generation

**Authors:** Hohei Chan, Mingxuan Zhu, Shiyuan Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30972v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30972v1)

**Summary:** Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narr...

---

### 37. Which Function First? Evaluating Code LLMs for Pre-Confirmation Security Review Prioritisation

**Authors:** Radowanul Haque, Aftab Ali, Sally McClean, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30962v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30962v1)

**Summary:** Code LLMs can identify potential source-code vulnerabilities, but this does not answer a practical security-review question: which unconfirmed function should be inspected first? Unlike vulnerability recognition, review urgency also depends on attacker reachability, access constraints, and potential consequences. We investigate whether independent code-LLM judgements can induce urgency-sensitive review queues from code and operational context available before vulnerability confirmation. We const...

---

### 38. Conformal Preference Weighting for Label-Noise-Robust Direct Preference Optimization

**Authors:** Hussein M. Ali, Abdulhady Abas Abdulla, Moloud Abdar, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30959v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30959v1)

**Summary:** Direct Preference Optimization (DPO) and its uncertainty-aware variants assume the preference label attached to each response pair is correct. In real-world alignment corpora and automated pipelines, however, label corruption is pervasive; a flipped preference actively inverts the pairwise gradient, training the policy toward the very response it should reject. Existing heuristics such as TUR-DPO attempt to mitigate this through model-internal uncertainty scores. We reveal that under determinist...

---

### 39. UREA: Read Like a Chemist, Commit Like a Compiler

**Authors:** Minzhou Li, Shuntao Yao, Jinze Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30952v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30952v1)

**Summary:** Chemical synthesis papers distribute reaction details across schemes, tables, captions, and experimental procedures, making faithful automated extraction difficult. We present UREA (UREA Reaction Extracting Agent), an agentic framework for whole-document multimodal reading. A general-purpose vision-language model cross-references figures with text, inspects local regions at will, and maintains a shared compound ledger, while a deterministic chemistry compiler resolves these definitions into stru...

---

### 40. SpatialAfford: Unified Spatial Context Parsing for 3D Affordance Grounding

**Authors:** Zengran Wang, Huiqun Wang, Chunjie Wang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30950v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30950v1)

**Summary:** 3D affordance grounding aims to localize fine-grained actionable regions in 3D scenes from natural-language instructions. It remains challenging due to spatial ambiguity among similar entities and localization uncertainty caused by sparse, irregular, and partially visible affordance regions. Existing methods primarily exploit scene context for target identification, leaving its role in subsequent affordance localization underexplored. To address these challenges, we propose SpatialAfford, a unif...

---

### 41. Musical Concepts in the Latent Space of Symbolic Music LLMs

**Authors:** Federico Simonetta, J. J. Morgado-Vega, Esteban \maketitle

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30933v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30933v1)

**Summary:** Pretrained symbolic-music models output embedding spaces whose geometry may reflect musically meaningful dimensions. We test this idea with an anchor-based projection method that builds a one-dimensional axis from a small set of labeled examples and predicts target values from positions along that axis. We compare handcrafted symbolic descriptors extracted with musif (which includes jSymbolic and music21 features) against global MIDI embeddings from the pretrained ARIA and CLaMP3 models. We eval...

---

### 42. AION: Agentic Intent-Driven Orchestration for AI-Native 6G

**Authors:** Dani Termaat, Marios Avgeris, Chrysa Papagianni

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30927v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30927v1)

**Summary:** Zero-touch management of 6G services requires reconciling the intents of service customers, service providers, and network operators across technological and administrative domains. Intent translation alone, however, does not address how the resulting objectives are grounded, coordinated, and fulfilled. In response, this work presents AION, an agentic intent-driven orchestration framework for AI-native 6G. AION translates heterogeneous stakeholder intents into measurable objectives grounded in 3...

---

### 43. Beyond AI for Software Engineering: When Agent Skills Leave the Codebase

**Authors:** Matteo Vaccargiu, Giuseppe Destefanis, Daniel Graziotin

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30917v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30917v1)

**Summary:** Generative AI reaches people as patients, clients, and citizens, and software agents extend what it does for them through skills: natural-language instruction files that tell an agent what to do and when. The skill format was designed for software engineering (SE) tasks and carries none of the review that SE applies to code, yet millions of skill files have appeared on GitHub, and which domains they serve is unknown. If skills encode procedures from medicine or law, the format has reached people...

---

### 44. SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination

**Authors:** Anjie Le, Zhiyuan Zhu, Can Peng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30897v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30897v1)

**Summary:** Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation,...

---

### 45. A four-branch contrastive learning framework for metabolite identification from tandem mass spectra

**Authors:** Manuel Ruiz-Botella, Jordi Capellades, Roger Giné, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30890v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30890v1)

**Summary:** Assigning chemical structures to metabolites measured by tandem mass spectrometry (MS/MS) is essential for drug discovery from natural samples, clinical biomarker identification, and the mapping of biochemical pathways. However, structure annotation remains difficult because a single molecular formula can correspond to hundreds of isomeric candidates, and fragmentation spectra provide only a partial view of the underlying molecule. Here we introduce QuadCoMS, a four-branch contrastive learning f...

---

### 46. Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs

**Authors:** Luca Müller, Rolf Drechsler

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30879v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30879v1)

**Summary:** Formal verification is a standard part of circuit design, but its runtime is unpredictable in the general case. Polynomial Formal Verification (PFV) addresses this problem by proving that the verification of a whole class of circuits takes polynomial time, e.g., with Binary Decision Diagrams (BDDs). However, these bounds rest on long pen-and-paper case analyses over BDD sizes, and none of them has been proved by machine for all input widths. In this work, we formalize the adder results of previo...

---

### 47. Drifting and Merging: The Dynamics of LLM Degeneration

**Authors:** Xin Du, Shan Yin, Bin He

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30866v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30866v1)

**Summary:** An LLM can continue generating long after its output has stopped making meaningful progress. What determines whether generation continues to develop the text or becomes generic, incoherent, or repetitive? Since Holtzman et al. (2020), much research has focused on decoding and fine-tuning methods to reduce these problems, but how they develop during generation remains poorly understood. We organize these forms of text degeneration through two autoregressive effects: drifting moves the distributio...

---

### 48. TrieDecision: A Hierarchically Decoupled Architecture for Open-Set Multimodal Decisions

**Authors:** Jiao Li, Xiaoshuang Huang, Wensen Feng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30851v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30851v1)

**Summary:** High-throughput multimodal decision tasks require single-pass candidate probability estimation rather than slow autoregressive generation. However, existing decision-making paradigms rely on coarse partitions, causing a fundamental sharing granularity mismatch with the natural three-level hierarchy of shared context, multiple questions, and variable candidates in the real world. By conflating context reuse with representational coupling, they induce unwanted lateral unidirectional flow across si...

---

### 49. The Cluster Count Conundrum: A Systematic Benchmark and Best Practices Guide for Determining the Number of Clusters

**Authors:** Collin Leiber, Anri Patron, Suhas Thejaswi, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30845v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30845v1)

**Summary:** A central challenge in unsupervised clustering lies in the heavy dependence of algorithmic performance on hyperparameter configurations. Without external guidance, navigating this parameter selection is non-trivial. Arguably the most crucial choice is the number of clusters $k$, which must be known a priori for many algorithms. Although the optimal $k$ can depend on task-specific factors such as interpretability constraints, it often must be inferred from unlabeled data alone. Solutions to this ...

---

### 50. A mazing swarm transports a payload to target using embodied and decentralized interactions

**Authors:** Eduardo Calvo, Luco Buise, Matan Yah Ben Zion

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30835v1)

**Summary:** Cooperative transport in complex environments prevails in ants, but remains difficult to implement in robotic swarms. Here we propose a decentralized approach where a swarm cooperatively transports a payload to a target in a complex maze. We show that combining mechanical interactions embodied in the robots' physical design with a distributed information-relaying-protocol between neighbors successfully guides a payload to a target. The embodied design makes the robots independent of explicit sen...

---

## cs.CL

**50 papers**

### 1. SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions

**Authors:** Ethan Mendes, Syrine Belakaria, Alan Ritter, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31328v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31328v1)

**Summary:** Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environme...

---

### 2. LARVAE: Lightweight Aligned Residual Variational Autoencoders

**Authors:** Levon Papikyan, Elliot Lichtman, Awni Altabaa, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31244v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31244v1)

**Summary:** The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder a...

---

### 3. From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration

**Authors:** Wanyu Du, Sandesh Swamy, Min Bai

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31243v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31243v1)

**Summary:** Natural language (NL) policy authoring systems translate NL policies into domain-specific languages (DSLs) for automated enforcement, providing an important safety layer for AI agents. However, NL policy statements are often ambiguous: in ''Deny large refunds'' the action to take is clear, but what counts as 'large' is left open. It admits multiple valid interpretations, such as ''amount > $10,000'' or ''amount > max_daily_amount'', each yielding a different enforcement outcome. Most systems eit...

---

### 4. jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities

**Authors:** Florian Hönicke, Saba Sturua, Quentin Herreros, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31221v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31221v1)

**Summary:** We introduce jina-embeddings-v5.1-omni-nano (0.95B parameters) and jina-embeddings-v5.1-omni-small (1.56B), two omni-modal embedding models for text, image, documents, video and audio. We evaluate both models on five benchmarks spanning text, image, audio, video and mixed modalities (MTEB Multilingual v2, MIEB, MAEB, MVEB and MMEB-V3). We extend jina-embeddings-v5-omni through staged continued training while mitigating forgetting of existing capabilities. Whereas v5-omni trains only modality pro...

---

### 5. Easy Scaling with Batched Transformers

**Authors:** Yuhang Zhou, Jianyu Wang, Xiangjun Fan, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31170v1)

**Summary:** Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane...

---

### 6. Villanova-2B: European Open Multilingual and Multimodal Language Models

**Authors:** Stefano Simonazzi, Kamyar Zeinalipour, Matteo Gabburo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31152v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31152v1)

**Summary:** The rapid progress of large language models has been concentrated in English-centric, often closed systems, leaving many European languages underserved and limiting the transparency, sovereignty, and reproducibility that open development affords. To help close this gap, we present Villanova-2B, a family of open language models focusing on five European languages (English, German, French, Italian, and Spanish), spanning text and vision-language understanding. We describe the full development pipe...

---

### 7. Evidence-Guided Scientific Agents for Molecular Photophysics

**Authors:** Kuo-cheng Wu, Zexin Wei, Zijie Qiu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31142v1)

**Summary:** LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, an...

---

### 8. PolyClone: Probe-Anchored Multi-Domain Model Extraction

**Authors:** Jeonghyun Lee, Seungjin Ryu

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31139v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31139v1)

**Summary:** The value of a large language model (LLM) lies in its breadth: one model translates, summarizes, writes code, and answers expert questions. Research on model extraction, however, still targets one domain at a time. This lags behind practice and understates the threat: an adversary wants an LLM's combined ability across many domains, not its performance on a single task. We present PolyClone, to our knowledge the first LLM extraction method that covers several domains under a single query budget....

---

### 9. CulturalSynth: Bridging the WEIRD Gap for More Equitable Cross-Cultural Opinion Predictions

**Authors:** Haijiang Liu, Chao Gao, Muzhi Zhou, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31127v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31127v1)

**Summary:** As large language models become global infrastructure, predicting balanced cross-cultural human opinion distributions is critical for equitable social simulation. However, current LLMs underperform on distributional prediction in non-WEIRD (Western, Educated, Industrialized, Rich, Democratic) countries because they lack verifiable cultural grounding and coherent rationales that connect context to predictions. We introduce Cultural Synthesis (CulturalSynth), a coupled knowledge--reasoning system ...

---

### 10. Pólya Grammars

**Authors:** Léon Bottou, Yann Viegas

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31121v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31121v1)

**Summary:** A Pólya grammar is a stochastic process that generates strings in the language of a given context-free grammar (CFG) and can predict the output of any consistent probabilistic context-free grammar (PCFG). This construction is motivated by a desire to understand under which circumstances a learning system can recover compositional structures without supervision.   This paper defines Pólya grammars and proves that they halt with probability one, that is, the probabilities of their finite outputs s...

---

### 11. Content or Position? How Task Sharing Changes State Tracking Inside Language Models

**Authors:** Xin Zhang, Ruoyu Xu, Hanyao Zeng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31118v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31118v1)

**Summary:** Training often groups questions sharing a fact, and the model answers them all correctly. However, is the model looking for the fact, or where it usually appears? If the latter, the model still answers ordinary test questions correctly but fails once the fact is moved. We fix a target question asking who holds an object and vary the ratio of auxiliary questions about this object to those about another. We keep the meaning of possession constant and measure how replacing its representation at eac...

---

### 12. Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving

**Authors:** Jaeyeong Park, Changjo Lee, Myeonggyun Han

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31105v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31105v1)

**Summary:** Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches. However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding. We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape. Our system predicts candidate acceptance and decoding-round cost ...

---

### 13. Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference

**Authors:** Changjo Lee, Suhwan Kim, Myeonggyun Han

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31103v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31103v1)

**Summary:** Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference. However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching. Existing approaches reduce expert weight demand through expert skipping and mixed-precision quantization, but largely leave the input-dependent trade-of...

---

### 14. Small fine-tuned language models can be used to infer hidden personal information from people

**Authors:** Lennart Luettgau, Jorge Perez, Punya Syon Pandey, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31094v1)

**Summary:** People often wish to conceal personal information from conversation partners. Here, we asked whether large language models (LLMs) could infer demographic attributes from a live multi-turn dialogue with people who were describing themselves in either accurate or misleading terms. In two studies involving over 24,000 participants, we observed that frontier LLMs can infer concealed personal information more accurately than human baselines, and that this capability is growing over time and with mode...

---

### 15. GO-KGC: A Family of Compact Open LLMs for Knowledge Graph Extraction from Text

**Authors:** Fina Polat, Ilaria Tiddi, Paul Groth

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31092v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31092v1)

**Summary:** Extracting knowledge from text is central to building and maintaining knowledge graphs. This requires a number of steps ranging from relation extraction to entity linking. However, extraction is challenging in practice because: (1) existing methods can be difficult to use, and usually cover only part of the task, leaving out, for example entity typing or entity linking; (2) many models are tied to a fixed schema; and (3) using frontier LLMs, while flexible, has issues in terms of costs and priva...

---

### 16. Language Model Adaptation for the French Defense Domain

**Authors:** Ismaël Rousseau, Claire Perroux, Pierre Adam, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31031v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31031v1)

**Summary:** Adapting language models to domains is essential for real-world applications while preserving general language capabilities. In this work, initiated in the context of the EvalLLM2025 challenge organized by AMIAD, we address the double challenge of domain and language adaptation by adapting large language models for the French defense sector. We frame this setting as a practical trade-off between domain knowledge acquisition, preservation of instruction-following abilities, and adaptation cost. O...

---

### 17. How Do Stories Influence Online Conversations?

**Authors:** Joel Mire, Sophie Wu, Karina H. Halevy, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31017v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31017v1)

**Summary:** How does informal storytelling influence diverse online discourse? Narrative communication has been theorized as a means of persuasion and perspective-taking, yet prior research has mostly relied on lab experiments or narrow observational settings, limiting ecological validity. To address this gap, we conduct a matched observational study of narrative influence on various forms of reader perspective in $25{,}458$ conversations across $48$ online communities, using context-grounded LLM prediction...

---

### 18. Defending Against a Diverse Attack Vector with Low-Rank Adaptation (LoRA) Adapters

**Authors:** Chris Tava

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30999v1)

**Summary:** Adaptive red teaming trains an attacker to find failures in a defender. A previous experiment showed that successful attacker training can narrow the generated attack distribution. This work includes providing a reward to the attacker to maintain a broad attack array. Then it was up to the defenders to provide and retain a strong defense on both frozen plus newly generated attacks. This study co-trains one Qwen3.5-9B attacker with three defenders: Llama-3.1-8B-Instruct, Phi-4-mini-instruct, and ...

---

### 19. Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large Language Models

**Authors:** Jorge Martínez Martín, Jordi Duch, Alejandro Mata Ali, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30995v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30995v1)

**Summary:** Post-training compression via low-rank matrix factorizations and tensor networks offers an efficient way to reduce the memory and inference costs of large language models (LLMs) without retraining. However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions. Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth...

---

### 20. Automatic Transliteration of Aljamiado (Spanish Ajami) Historical Documents

**Authors:** Matthias Gille Levenson, Olivier Brisville-Fertin, Thibault Clérice

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30986v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30986v1)

**Summary:** Aljamiado, Spanish written in Arabic script by the Muslim minorities of late medieval and early modern Iberia, remains difficult for non-specialists to access. Because the Arabic abjad leaves vowels and word boundaries underspecified, rule-based transliteration into Latin script is inherently ambiguous. Due to the lack of a sufficient amount of parallel data, we build synthetic training pairs from early modern Spanish texts, converted into abjad with an expert rule table and a noise model, and e...

---

### 21. CoTWatch: Activation Oracles as Chain-of-Thought Monitors

**Authors:** Danial Namazifard, Peter Schneider-Kamp, Lukas Galke Poech

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30946v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30946v1)

**Summary:** Activation oracles (AOs) are models trained to answer natural-language questions about a model's activations. Here, we investigate to what extent activation oracles are suitable as chain-of-thought (CoT) monitors to flag potentially dangerous reasoning traces. Crucially, we study AOs' efficacy on CoT-related tasks, whether AOs are able to extract more information than surfaced in the reasoning trace, and to what extent trained monitors are robust against distribution shift. To facilitate our exp...

---

### 22. Language Differences in Large Language Model Responses to Personality Assessment using Situational Judgment Tests: Evidence for partial cross-language consistency of ChatGPT using a Situational Judgement Test (SJT) to measure personality

**Authors:** Maximilian Paul, Patrick Mussel

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30924v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30924v1)

**Summary:** Research on the output of large language models (LLMs) when prompted with personality measures developed for the assessment of human personality has pinpointed the problem of demanding introspection from a model designed to make predictions from context. In order to systematically study typical LLM behavior along a psychologically meaningful concept in a contextualized setting, we assess the output of a legacy model (GPT-3.5 Turbo) when repeatedly prompted over 100 calls with a Situational Judge...

---

### 23. Toward LLM-PROMs: Reconstructing Standardized Vision Health Questionnaire Scores from Open-Ended Human-AI Dialogues

**Authors:** Tobias Schneider, Corinna Schmalohr, Lorenz Sparrenberg, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30914v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30914v1)

**Summary:** Patient-reported outcome measures (PROMs) capture the patient's perspective on their health, but their repetitive, static questionnaire format burdens patients and limits compliance. We investigate LLM-PROMs, where an LLM conducts a free-form, personalized interview in place of fixed questionnaire items, and study whether standardized PROM scores can be reconstructed from the resulting dialogue. Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset o...

---

### 24. Can large language models assess how well behaviour change techniques are delivered? Proof-of-concept study of exercise coaching transcripts

**Authors:** Felix Jozsa, Julia Ive, Chloe Macpherson, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30902v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30902v1)

**Summary:** Background: Assessing whether behaviour change interventions are delivered as intended is essential to interpreting trials. Large language models (LLMs) could make fidelity assessment scalable, but their reliability is untested.   Objective: To develop and evaluate a proof-of-concept pipeline using locally hosted LLMs to score delivery of behaviour change techniques (BCTs) and communication styles, in line with the Behaviour Change Intervention Ontology, and to explore stakeholder views. Methods...

---

### 25. SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination

**Authors:** Anjie Le, Zhiyuan Zhu, Can Peng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30897v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30897v1)

**Summary:** Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation,...

---

### 26. Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support

**Authors:** Ming Xu, Yiding Sun, Linfang Shang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30884v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30884v1)

**Summary:** Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the current account and dated excerpts from the conversation. In a two-week A/B test,...

---

### 27. The Principal-Agent Problem in Language Models: Small White-Box LMs Audit Black-Box LMs

**Authors:** Paul Youssef, Zhixue Zhao, Jörg Schlötterer, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30868v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30868v1)

**Summary:** As agentic AI systems built on foundation models become widely adopted, the interests of their users and providers can diverge, giving rise to a principal-agent problem. For example, providers may benefit from outputs that are unnecessarily long or deceptive, while users want honest, and concise answers. Detecting such behavior is challenging when the user has only black-box access to the remote language model (LM). We propose an approach in which the user employs much smaller local LMs, with wh...

---

### 28. Drifting and Merging: The Dynamics of LLM Degeneration

**Authors:** Xin Du, Shan Yin, Bin He

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30866v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30866v1)

**Summary:** An LLM can continue generating long after its output has stopped making meaningful progress. What determines whether generation continues to develop the text or becomes generic, incoherent, or repetitive? Since Holtzman et al. (2020), much research has focused on decoding and fine-tuning methods to reduce these problems, but how they develop during generation remains poorly understood. We organize these forms of text degeneration through two autoregressive effects: drifting moves the distributio...

---

### 29. Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning

**Authors:** Haoyu Wang, Guangyuan Dong, Xiaoguang Zhu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30824v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30824v1)

**Summary:** Test-time computation strengthens large language model reasoning only when the additional work changes the answer that the system ultimately returns, so deciding where and how much to recompute is central to compute-efficient inference. Existing methods face two challenges in making this decision. First, they target candidate correctness, continuation progress, or search coverage, yet a frozen selector can reject a repair or let a higher-scoring error replace a correct answer, so better generati...

---

### 30. CorticAll: A Universal Intracortical Decoder For Communication BCIs

**Authors:** Michal Olak, Margarida Sousa, Tommaso Boccato, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30820v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30820v1)

**Summary:** Intracortical brain-computer interfaces (BCIs) for communication remain difficult to scale across participants because their input is heterogeneous: individuals differ in the number and placement of implanted arrays, and each channel samples a distinct neural population. Decoders are therefore typically trained one participant at a time, forgoing the benefits of pooled data. We introduce CorticAll, a multimodal intracortical decoder that accepts heterogeneous channel sets and supports speech, ha...

---

### 31. IterUI: Learning DOM-Grounded Local Visual Code Editing for UI-to-Code

**Authors:** Guanzhong He, Yunjia Qi, Zhen Yang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30813v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30813v1)

**Summary:** Vision-language models (VLMs) can generate executable webpages from UI screenshots, yet correcting their remaining visual discrepancies remains challenging. Existing full-page refinement treats each correction as another page-generation step, leaving the correspondence between a local visual error and its responsible code implicit and potentially disturbing already-correct regions. We instead formulate UI refinement as local visual code editing, where each action pairs a grounded DOM component w...

---

### 32. Anchoring Meaning, Controlling Linguistic Realization: Healthy-Control Mixing for Wernicke-Associated Transcript Generation

**Authors:** Yuming Zhuang, Jingyu Zhang, Lingxi Fan

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30779v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30779v1)

**Summary:** Controlled pairs of healthy and aphasic responses to the same question are useful for testing clinical NLP tools and building teaching examples in speech-language pathology (SLP), without recording new patients for every scenario. However, making a language model merely sound aphasic is not real control. A model can fake disfluency simply by dropping key facts or drifting off topic. To evaluate both meaning and style separately, we formulate paired conditional control: given one interviewer ques...

---

### 33. AnnotateLLM: A Web Application Tool for LLM-based Text Annotation

**Authors:** Maxim Filimonov, Yuefeng Shi, Jose Camacho-Collados

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30774v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30774v1)

**Summary:** We present AnnotateLLM, an interactive web application developed to support domain experts in various fields to use LLMs for text annotation purposes. The system combines a user-friendly interface with many LLM-specific settings that users can adjust to optimise their particular tasks based on accuracy, cost, and time necessary to perform annotations. Crucially, the tool enables users to understand the implications of different LLM choices and variations in their annotations. In this paper, we d...

---

### 34. When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization

**Authors:** Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30771v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30771v1)

**Summary:** Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks. However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined. We conduct an empirical investigation of LLM as teacher contrastive distillation along these two axes. First, we evaluate m...

---

### 35. A Tiny Head Is All You Need: Quality Estimation Head for Frozen LLMs

**Authors:** Tu Anh Dinh, Liling Tan, Christian Federmann

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30741v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30741v1)

**Summary:** Quality Estimation (QE) aims to provide an estimated quality score alongside a model's output. Prior work has shown that self-evaluating, model-intrinsic QE methods can be more robust in out-of-domain settings than a general external evaluator. In this work, we propose TokenGauge, a model-intrinsic QE head trained on top of a frozen language model. TokenGauge operates at the token level: it takes the model's last hidden state together with the unembedding vector of a candidate token, and predict...

---

### 36. When Does Grammar Help Quantum Natural Language Processing? A Controlled Study of Hindi Sentiment and Negation

**Authors:** Gautami Sanjay Naik, Krishna Bhatia, Aswath Babu

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30698v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30698v1)

**Summary:** Quantum natural language processing (QNLP) in the DisCoCat tradition uses grammatical reductions to compose word representations. Whether that structure improves prediction, rather than merely defining a circuit, remains an empirical question. We examine Hindi sentiment using 700 manually typed sentences across seven constructions, of which 696 pass grammatical verification. A fixed-width hybrid classifier couples a frozen lexical model to a grammar-conditioned quantum residual. Across five seed...

---

### 37. OmniRefill: Reclaiming Audio KV Budgets for Active Visual Refilling in Omni-Modal Videos

**Authors:** Zhiruo Zhou, Zelin Li, Xiwen Chen, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30684v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30684v1)

**Summary:** Unified omni-modal language models store dense audio streams and sparse video frames in a shared key-value (KV) cache. Existing training-free compressors only prune cached tokens and cannot recover missed visual details. Across three model generations, white-box probes and random-eviction controls reveal the bottleneck: audio tokens occupy 61.9% to 77.8% of audio-visual slots and proportionally crowd out visual attention. To reverse this trade-off, we propose OmniRefill, a training-free framewor...

---

### 38. Gated Task Arithmetic: Controlling Task-Specific Input Information Flow in Model Merging

**Authors:** Seungho Lee, Kyungsu Lee, Zuchi Bazarvaani, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30663v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30663v1)

**Summary:** Data-free model merging combines multiple fine-tuned models into a single model without access to the original training data. A central challenge is to preserve task-specific knowledge while reducing interference among task vectors. Existing methods typically modify task vectors without explicitly controlling which input representations they act on. After merging, each task vector may therefore act on representations associated with other tasks. We propose Gated Task Arithmetic (GTA), which assi...

---

### 39. THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules

**Authors:** Jin Nakamura, Naoki Takahashi, Yoshihide Sawada, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30616v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30616v1)

**Summary:** We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims; it evaluates what agents write, not their internal states. Across four models, err...

---

### 40. Normative Reasoning from Humans to Vision-Language Models

**Authors:** Sichao Li, Sai Ma, Daniel Kilov, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30604v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30604v1)

**Summary:** Vision-language models (VLMs) can recognize what is happening in a scene yet miss what a person has reason to do next. Drawing on the philosophy of practical reasoning, moral theory, and the reasonable person standard, we ask how well VLMs can identify and justify reasonable actions in everyday situations. We present NoRA, a benchmark of 1,420 first-person video clips. Models propose candidate next actions and justify each one through a graph linking visible facts, reasons, and actions. Across 1...

---

### 41. Context or Mini-Labels? The Utility and Limits of Unlabeled Text in LLM Classification

**Authors:** Yong Guo

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30587v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30587v1)

**Summary:** Large language models (LLMs) can use unlabeled text as natural language context for classification without updating their parameters. Motivated by the role of context in social science research, we examine whether unlabeled texts from the same corpus improve classification across three datasets, three LLMs, and three retrieval depths. Of the 81 metric comparisons in the main experiment, 21 yielded 95% paired bootstrap intervals entirely above zero, all for the small model. The effect of retrievi...

---

### 42. DeeperSWE: Same Repository, Deeper Tasks for Coding Agents

**Authors:** Sicong Li, Zhaoyang Zhu, Zihan Liao, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30583v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30583v1)

**Summary:** Repository-level coding benchmarks and reinforcement learning (RL) datasets draw many tasks from pull requests where fixes touch only one or two functions because surrounding helper logic is already in place. As agents master these localized fixes, benchmarks lose discriminative power and within-group RL reward variance vanishes, while collecting new pull requests or synthesizing specifications risks prompt-test mismatch, reward hacking, and costly container setup. We introduce SWE-Carve, a dete...

---

### 43. Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation

**Authors:** Ruitao Feng, Xudong Hong, Mayank Jobanputra, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30538v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30538v1)

**Summary:** Data-to-text (D2T) generation describes the task of verbalizing data, often given as attribute-value pairs. While this task is relevant for many different data domains beyond the traditionally well-explored tasks of weather forecasting, restaurant recommendations, and sports reporting, a major challenge to the applicability of data-to-text generation methods is typically data sparsity. For many applications, there is extremely little training data in terms of attribute-value inputs and target la...

---

### 44. Evaluating Cultural Knowledge and Reasoning in LLMs Through Persian Allusions

**Authors:** Melika Nobakhtian, Yadollah Yaghoobzadeh, Mohammad Taher Pilehvar

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30536v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30536v1)

**Summary:** Allusion recognition, a task demanding contextual activation of cultural knowledge, serves as a critical test of LLMs' ability to deploy stored information in open-ended, figurative settings. We introduce a framework for evaluating Persian literary allusions through (1) classical poetry annotations and (2) LLM-generated texts incorporating allusions in novel contexts. By combining knowledge assessments, multiple-choice tasks, and open-ended recognition, we analyze whether failures stem from know...

---

### 45. R$^2$-Transfer: Evidence-Grounded Verbal Reflection for Cross-City Few-Shot Forecasting

**Authors:** Haichen Lyu, Tong Li, Bo Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30525v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30525v1)

**Summary:** Cross-city few-shot forecasting transfers spatio-temporal knowledge to data-scarce cities, yet adaptation under limited target-city feedback faces attribution ambiguity and uncertain edit applicability. In this paper, we propose R$^2$-Transfer, an evidence-grounded verbal reflection framework that learns reliably from cross-city errors. Specifically, to resolve attribution ambiguity, R$^2$-Transfer retrieves aligned entries from a knowledge base and generates forecasts with explicit reasoning tr...

---

### 46. The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists

**Authors:** Bruno Nad, Paulo Sankovic, Ivan Muzic

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30496v1)

**Summary:** A newsroom that puts a language model behind a writing tool needs to know how often that model's stories can be published without correction, how long an editor waits for them and what they cost. General benchmarks answer none of these questions, and audits of consumer assistants show that a problem exists without saying which model to use. We describe the method behind the NewsLabs Leaderboard, which measures models on the work itself. The test instances are requests that editors made in the Ne...

---

### 47. RIGI-1: Hill-Climbing Medicine

**Authors:** Saikiran Akkapaka, Elias Baumann, Bogdan Danciu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30445v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30445v1)

**Summary:** We present RIGI-1, a 122B-parameter assistant for healthcare professionals that rivals frontier models. Across nine medical benchmarks, seven of them public, RIGI-1 scores 72.9 on average, up from 64.4 for its base model, Qwen3.5-122B, and within 1.4 points of GPT-6.1 Sol, the highest-scoring model in our evaluation. RIGI-1 has the highest mean score among the open-weight medical models we evaluate, including one several times its size. On MEDEC, NOHARM, AgentClinic and SCT-Public, it scores hig...

---

### 48. Cross Encoders for Natural Logic: Data and Models

**Authors:** Maximilian Petrowitsch, David Bourget, Chris Kapulkin

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30435v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30435v1)

**Summary:** Natural language inference is almost always treated as a three-way task with the labels entailment, contradiction and neutral. Natural logic distinguishes seven relations instead, separating for example equivalence from entailment and the denial of a sentence from a merely incompatible sentence, but there is almost no data to learn them from. We build a seven-way training corpus from existing three-way and paraphrase datasets. Each human annotation fixes a set of possible relations, and an LLM d...

---

### 49. VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding

**Authors:** Zha Zhongyi, Jiawen Wei, Guangrui Ma, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30433v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30433v1)

**Summary:** Integrating continuous time series with a discrete language-model vocabulary requires a representation that supports both numerical patterns and textual context. We propose VQ-LLMTS, which learns hierarchical temporal codes through residual vector quantization and adds them to an LLM's input and output vocabulary. A hybrid synthetic generator trains the temporal codebooks, followed by joint next-token alignment on synthetic tasks and real-world univariate series. The generative model produces te...

---

### 50. Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search

**Authors:** Philipp Schwartenbeck, Ke Tran, Srivani Kambhampati, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30423v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30423v1)

**Summary:** Efficient agentic search matters as web answer tools and deep-research assistants interleave reasoning with tool calls on complex search problems. Test-time scaling methods such as beam search raise agent accuracy by spending more inference compute to explore candidate actions at every turn. In agentic search this is costly, because each candidate can issue its own tool calls and grow a long trajectory. Much of this cost is wasted: models repeat themselves, so different trajectories often follow...

---

## cs.CV

**50 papers**

### 1. Delta3R: Delta Memory for Streaming 3D Reconstruction

**Authors:** Yang Liu, Zhenwei Wang, Yijia Guo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31363v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31363v1)

**Summary:** Streaming 3D reconstruction recovers camera poses and scene geometry online from video streams. Its central challenge is to preserve long- and short-range geometric evidence with bounded memory and per-frame computation, while limiting error accumulation over long sequences. To address this challenge, we present Delta3R, a streaming reconstruction model built around Frame-wise Delta Attention (FDA). FDA jointly updates a fixed-size recurrent state using all tokens in an incoming frame, with cont...

---

### 2. Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges

**Authors:** Shengqiong Wu, Yu Zhao, Tianjie Ju, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31362v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31362v1)

**Summary:** The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling, spatial intelligence spans a broad range of research domains and applications. This handbook offers a systematic and forward-looking overview of spatial intelligence, bridging insights across comput...

---

### 3. WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion

**Authors:** Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31360v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31360v1)

**Summary:** Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each refe...

---

### 4. FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires

**Authors:** Niklas Christoph Koser, Patryk Bartkowiak, Helge Wrede, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31316v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31316v1)

**Summary:** Wildfire preparedness depends on knowing where fire may arrive and how that risk accumulates over days to weeks. We formulate wildfire forecasting as a dense, discrete-time survival prediction task. Our model, FireWatch, uses a spatiotemporal transformer with a neural operator head and a survival loss trained on Earth observation data. This lets us predict the probability of first active-fire detection for each pixel and image patch on each forecast day. The daily hazard value combines local ign...

---

### 5. IWCAE: Importance-Weighted Conditional Autoencoders for Domain-Adaptive Generative Modeling

**Authors:** Xiaoyi Wen, Fei Jiang

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31306v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31306v1)

**Summary:** Generative models characterize full data distributions and support a broad range of downstream tasks, but their performance may deteriorate when the training and testing distributions differ. Existing domain adaptation methods are often developed under covariate shift or label shift assumptions, which may be restrictive under substantial domain shift. We instead consider a more flexible setting in which there exists a representation under which the conditional response distribution is invariant ...

---

### 6. FennecLens: Open Estimation of Age, Sex, Height and Weight from CT

**Authors:** Mohammed El Amine Mokhtari, Nour Islam Mokhtari

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31303v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31303v1)

**Summary:** Age, sex, height and weight are needed to interpret CT, but they are often missing or wrong in image headers, and the best published estimators are trained on private scans. We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets. It combines anatomical measurements from automatic segmentations with an ImageNet-pretrained 2D network that reads front and side projections of the scan, and it answers "unknown" when the scan lacks the anatomy...

---

### 7. Whose Motion Is It? Learning Motion-Source Attribution in Vision-Language Models

**Authors:** Yao Fu, Kanglei Zhou, Ziyi Chang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31264v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31264v1)

**Summary:** Video-language reasoning requires understanding how visual content evolves over time. Yet such changes may arise from camera motion, target-object dynamics, or both, making their physical source ambiguous. We identify a recurring failure mode in current video-language models (VLMs), termed motion-source misattribution, where observed changes are attributed to the wrong physical source. Our empirical analysis shows that motion judgments are not reliably bound to the queried target, source informa...

---

### 8. WebSfM: photogrammetry in a browser tab

**Authors:** Felix Dahle

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31255v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31255v1)

**Summary:** Structure-from-Motion and multi-view stereo software asks its users to install a desktop application or to upload their images to a server. We present WebSfM, an open-source photogrammetric pipeline that runs entirely in a web browser, from photographs to georeferenced dense point clouds, digital elevation models, orthophotos and textured meshes, with nothing installed and nothing uploaded. Its kernels are written in Rust, compiled to WebAssembly and run in parallel web workers, using the graphi...

---

### 9. Contact Compensates for Occlusion: Adapting Pose Trackers with Contacts

**Authors:** Irmak Guzey, Blake Chang, Matthew Chang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31204v1)

**Summary:** 6D object pose trackers often fail during hand-object interaction because the hand occludes the object. Yet when the hand pose is known, contact provides a strong 3D cue about the object's pose. We present Contact CO., which fine-tunes FoundationPose to use this information for tracking under occlusion. We represent 3D contact points as an additional input channel aligned with the tracker's RGB-D crops and add a contact loss that aligns the predicted object surface with these points. We derive t...

---

### 10. Hidden Transform Reuse as a Risk Factor for Multi-Exposure Face Template Linkage

**Authors:** Luigi Colluto, Manish Raj Moriche, Sani M. Abdullahi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31185v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31185v1)

**Summary:** Cancelable face templates are typically evaluated one record at a time, but in practice, an attacker may gain access to multiple protected records belonging to the same person. This study investigates whether the reuse of hidden transforms across multiple records increases linkage risk when attackers are trained on paired examples drawn from the same transform pool, using identity-disjoint training and testing. We evaluate IoM-GRP and PolyProtect on the MOBIO and SCface datasets under a fixed ev...

---

### 11. Emerging new metrics to link Optical Quality and Computer Vision Performance

**Authors:** Alexander Braun

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31153v1)

**Summary:** The optical quality of camera systems is characterised by the modulation transfer function (MTF), usually reduced to a single-point metric such as MTF50. These metrics were devised for human viewers and are limited predictors of neural-network performance in computer vision. The gap matters most in automotive end-of-line testing, where millions of camera modules are accepted or scrapped against such a metric. This review traces a development that began decades ago in photographic science and med...

---

### 12. A VLM and SAM 3 Pipeline for the VistaQA Zero-Shot Grounding Challenge

**Authors:** Beomjin Ahn

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31126v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31126v1)

**Summary:** VistaQA asks a vision-language system to answer a free-form question and to segment the pixels that support the answer. Its GROVE metric takes the per-sample geometric mean of answer correctness and mask quality, so that neither can compensate for the other. We describe our system submitted to the VistaQA Zero-Shot Grounding Challenge at the VLM4RWD workshop. A single reasoning call to Gemini 4 Argon checks the question's premise, answers, and boxes the evidence its answer refers to. SAM 3 turns...

---

### 13. Fast INR Training by NTK Preconditioning without the NTK

**Authors:** Ido Nitzan Hidekel, Dan Raviv

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31098v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31098v1)

**Summary:** Implicit neural representations (INRs) learn fine detail slowly. Gradient training favors the large-eigenvalue directions of the network's neural tangent kernel (NTK), which typically correspond to low frequencies, so high frequencies are learned last, a phenomenon called spectral bias. Preconditioning the gradients can balance the NTK spectrum and speed up convergence, but current methods build and eigendecompose a sampled kernel at every step, which is expensive and grows quickly with resoluti...

---

### 14. Multiple frozen encoders with language nuisance projection and supervised contrastive alignment for cross-lingual face-voice association

**Authors:** Mubashra Fayyaz, Rauf Ahmed Shams Malick

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31077v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31077v1)

**Summary:** This paper describes the FAST-Fair submission to the FLAG 2027 face-voice association challenge. All pretrained encoders are kept frozen. Faces are represented by CLIP ViT-L/14 embeddings and voices by the concatenated embeddings of six pretrained speech models, from which a nuisance attribute projection removes eight directions related to language. A head with separate face and voice branches is trained with an identity classification loss, an orthogonal projection loss and a supervised contras...

---

### 15. DARTCache: Dual-Stage Temporal Reuse Planning for Efficient Inversion-Based Editing

**Authors:** Yiming Liu, Ben Wan, Jinbao Xue, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31063v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31063v1)

**Summary:** Inversion-based image editing requires repeated model evaluations during both inversion and denoising, making inference computationally expensive. Training-free caching can reduce this cost, but applying caching policies independently to the two stages leaves a shared-budget planning problem unresolved: where to refresh predictions within each stage and how to allocate computation between stages. We propose \textbf{DARTCache}, a training-free framework that jointly plans these two decisions usin...

---

### 16. Streak2Inverse: Measurement-Consistent Zero-Shot Denoising for Dark-Field Computed Tomography

**Authors:** Ahmed Kallala, Daniel Frey, Theresa Hiu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31054v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31054v1)

**Summary:** With the development of the first human-scale dark-field computed tomography (DFCT) prototype, clinical translation of functional pulmonary imaging based on small-angle X-ray scattering has become increasingly feasible. However, incomplete sampling in the continuously rotating Talbot$\unicode{x2013}$Lau interferometer causes pronounced streak artifacts in reconstructions. We propose Streak2Inverse, a zero-shot per-scan dark-field signal enhancement framework that extends the Noise2Inverse princi...

---

### 17. Diagnosing Medical Domain Adaptation in Vision-Language Models via Partial Information Decomposition

**Authors:** Zeruo Yang, Chao Gao, Ting-Chih Chen, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31046v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31046v1)

**Summary:** Medical domain adaptation improves the performance of large vision--language models (LVLMs) on medical visual question answering (VQA), yet how adaptation changes multimodal information use remains poorly understood. We introduce MedAdapt-PID, an information-theoretic framework that decomposes decision-related information into redundant, visual-unique, textual-unique, and synergistic components. We evaluate neural BATCH and discrete BROJA, identify reliability limitations in BATCH, and adopt a d...

---

### 18. A Neuron Is Not a Feature, and a Feature Has No Edge: Building Elements in One Block of FLUX.2

**Authors:** Daniel Koehler

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31026v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31026v1)

**Summary:** Whether the hidden neurons of a large network can be read one by one is disputed: one account, superposition, holds that features are directions shared among polysemantic neurons, another that most neurons have one job. We put both to the native MLP neurons of an image generator, FLUX.2 [dev], in one early block, with a building element that can be marked in the image from outside the model: the chimney. Read from its strongest images, a neuron looks like a chimney neuron; counted from 503 marke...

---

### 19. Underwater Uncertainty: A Multi-Annotator Image Dataset for Benthic Habitat Classification

**Authors:** Galadrielle Humblot-Renaux, Anders Skaarup Johansen, Jonathan Eichild Schmidt, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31022v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31022v1)

**Summary:** Continuous inspection and mapping of the seabed allows for monitoring the impact of anthropogenic activities on benthic ecosystems. Compared to traditional manual assessment methods which are impractical at scale, computer vision holds great potential for widespread and long-term monitoring. We deploy an underwater remotely operated vehicle (ROV) in Jammer Bay, a heavily fished area in the Greater North Sea, and capture videos of the seabed for habitat classification. The collected JAMBO dataset...

---

### 20. FAHA-SR: A Frequency-Aware Hybrid Attention Framework For Efficient Image Super-Resolution

**Authors:** Ying Liang, Yunhao Zeng, Xinning Chai, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31011v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31011v1)

**Summary:** Hybrid attention mechanisms have emerged as a promising paradigm in computer vision, offering superior long-range and local modeling capabilities with reduced complexity. In this work, we propose FAHA-SR, a lightweight Frequency-Aware Hybrid Attention framework for image super-resolution. FAHA-SR strategically integrates Swin Transformer Blocks (STBs) for fine-grained local feature extraction and Linear Attention Blocks (LABs) for efficient global context modeling, achieving a favorable trade-of...

---

### 21. One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates

**Authors:** Mengqi He, Xin Shen, Xinyu Tian, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30987v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30987v1)

**Summary:** Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimod...

---

### 22. ReFactor: Reflection-Augmented Agentic Video Generation

**Authors:** Hohei Chan, Mingxuan Zhu, Shiyuan Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30972v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30972v1)

**Summary:** Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narr...

---

### 23. hudini: Recovering da Vinci Xi System State from the Heads-Up Display in Surgical Video

**Authors:** Claas de Boer, Gregor Just, Alexander C. Jenke, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30969v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30969v1)

**Summary:** Video from robot-assisted surgery can capture more than the endoscopic scene. Da Vinci Xi recordings may include the heads-up display, an optional overlay showing the robotic system state, including mounted instruments, arms under surgeon control, energy-pedal activation, and instrument location relative to the endoscope. Proprietary robot logs are often unavailable, yet these recordings already hold this state in their pixels. We present hudini, an open-source framework that recovers this state...

---

### 24. SpatialAfford: Unified Spatial Context Parsing for 3D Affordance Grounding

**Authors:** Zengran Wang, Huiqun Wang, Chunjie Wang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30950v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30950v1)

**Summary:** 3D affordance grounding aims to localize fine-grained actionable regions in 3D scenes from natural-language instructions. It remains challenging due to spatial ambiguity among similar entities and localization uncertainty caused by sparse, irregular, and partially visible affordance regions. Existing methods primarily exploit scene context for target identification, leaving its role in subsequent affordance localization underexplored. To address these challenges, we propose SpatialAfford, a unif...

---

### 25. Simple Baselines for Action Recognition Under Visual Detail Loss: Training, Capacity, and Fusion

**Authors:** Md Ashik Khan, Sawrav Das, Jungpil Shin, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30940v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30940v1)

**Summary:** Action recognition models evaluated on clean video may fail when downsampling, blur, or compression removes visual detail. Architectures proposed to address this are usually also trained on different data, so their reported robustness cannot be credited to the architecture alone. This study holds the training distribution fixed and asks what remains. Frozen ResNet-50, CLIP, Temporal Shift Module (TSM), and VideoMAE features are first compared on UCF101, HMDB51, and Tiny-VIRAT-v2 across nine qual...

---

### 26. EMDiT: A Multimodal Diffusion Transformer for Unified EEG Decoding

**Authors:** Weihao Li, Jiaxin Qi, Shaofeng Zhang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30935v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30935v1)

**Summary:** A fundamental challenge in EEG-based brain-computer interfaces (BCIs) is to model the relationships among stimulus-evoked neural responses, perceived visual content, and natural language. However, existing frameworks typically treat EEG image reconstruction and EEG captioning as separate tasks, training task-specific models independently and leaving shared image-text semantics underexploited. To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly mo...

---

### 27. SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency

**Authors:** Yunheng Li, Hao Li, Yi Zhang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30876v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30876v1)

**Summary:** Previous spatial understanding approaches typically rely on vision-language models (VLMs) to generate spatial answers either directly from video or with the aid of geometric features and tools. However, we observe that these methods often give different answers to semantically equivalent questions about the same scene, revealing an inconsistency between their predictions and the geometry of the referenced objects that is a key bottleneck for their performance. In this paper, we propose SpaceNeXt...

---

### 28. Trajectory-Aware Universal Adversarial Attack against Query-Based Multi-Object Tracking

**Authors:** Yifan Hu, Ziqi Zhou, Lulu Xue, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30853v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30853v1)

**Summary:** Query-based multi-object tracking (MOT) integrates object detection and trajectory association into a unified framework. Its query propagation mechanism improves temporal modeling but also introduces new robustness risks. MOT processes long videos and therefore requires perturbations that transfer across videos. However, existing attacks lack a unified framework to exploit transferable vulnerabilities in the coupling between perception and propagation. To address this gap, we propose AdvMOT, a u...

---

### 29. ViSPaC: Visual Spatial Pose Codec for Camera-Controlled Video Generation

**Authors:** Jiawei Zhang, Yu Liu, Luyang Tang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30852v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30852v1)

**Summary:** Camera encodings and scene geometry have enabled substantial progress in camera-controlled video generation. We view camera control as a representation problem of relating geometric motion to visual dynamics, and propose ViSPaC, a Visual Spatial Pose Codec for joint modeling of camera motion and video. ViSPaC represents camera trajectories as evolving projections of colored landmarks in a synthetic 3D reference structure. These projections expose the visual effects of camera motion, while landma...

---

### 30. SphereSplint: Fuse the Signal, Not the Noise, for $360^\circ$ Panorama Generation

**Authors:** Mathis Koroglu, Hugo Caselles-Dupré, Matthieu Cord

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30847v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30847v1)

**Summary:** Training-free methods generate $360^\circ$ panoramas with a frozen diffusion model: they denoise overlapping perspective views of the sphere and fuse them at every step. Two operations of this loop damage what the model receives: averaging views whose noises differ leaves less noise than the model expects, and interpolating latents blurs them a little more at every step. SphereSplint keeps the diffusion model and its autoencoder frozen and splits its state on the sphere into a signal and a noise...

---

### 31. Res-JEPA: Residual Prediction for Latent World Modeling

**Authors:** Dongao Cai, Bohan Hou, Jiahua Dong, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30832v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30832v1)

**Summary:** Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences. Existing latent world models typically predict complete future latent representations entangling persistent scene content with action-induced changes and making it less direct to focus on the changes that determine task progress. To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which ret...

---

### 32. RestoreSteer: Adaptive Flow Control for Faithful Image Restoration

**Authors:** Jinwen Liang, Jie Liu, Jie Tang

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30822v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30822v1)

**Summary:** Flow-based image editors provide strong generative priors for image restoration, but perceptually plausible outputs can deviate from the scene supported by a degraded observation, limiting restoration fidelity. We regard a restoration as faithful when it preserves scene information supported by the observation without reproducing the degradation itself. The available evidence and safely editable quantities change along the sampling trajectory: early states permit changes to scene formation but e...

---

### 33. IterUI: Learning DOM-Grounded Local Visual Code Editing for UI-to-Code

**Authors:** Guanzhong He, Yunjia Qi, Zhen Yang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30813v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30813v1)

**Summary:** Vision-language models (VLMs) can generate executable webpages from UI screenshots, yet correcting their remaining visual discrepancies remains challenging. Existing full-page refinement treats each correction as another page-generation step, leaving the correspondence between a local visual error and its responsible code implicit and potentially disturbing already-correct regions. We instead formulate UI refinement as local visual code editing, where each action pairs a grounded DOM component w...

---

### 34. Hierarchical CNNs for Imbalanced Galaxy Morphology Classification in SDSS Images

**Authors:** Clara Valle, Carlos Dafonte, Manuel G. Penedo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30806v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30806v1)

**Summary:** Studies on SDSS galaxy classification have explored multiple image classification strategies, such as different CNN-based approaches, with increasing levels of detail. However, research in astronomy using CNNs faces several limitations, including a frequent reliance on large pretrained architectures, which require substantial computational resources. In addition, these models tend to achieve extremely low accuracy for similar and underrepresented classes, such as cigar-shaped and edge-on galaxie...

---

### 35. Rectifying Class-Agnostic Supervision for Open-Vocabulary 3D Occupancy Prediction

**Authors:** Minwoo Kim, Sanghyeok Choi, Woosang Jeon, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30791v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30791v1)

**Summary:** Self-supervised open-vocabulary 3D occupancy prediction aims to learn scene geometry and semantics without manual 3D annotations or a fixed set of classes. Class-agnostic supervision pursues this goal by distilling foundation-model features into 3D without assigning semantic classes, and its targets become dense when LiDAR sweeps are aggregated over time. Without annotated 3D boxes or semantic masks to align moving objects, however, naive aggregation leaves ghosting around them and underrepresen...

---

### 36. Pl@ntDINO: Learning from Crowdsourced Plant Images at Global Scale

**Authors:** Ilyass Moummad, Hervé Goëau, Jean-Christophe Lombardo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30777v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30777v1)

**Summary:** Plant monitoring increasingly relies on images collected by citizens, scientists, and farmers, but annotating them requires botanical expertise that does not scale. Self-supervised learning (SSL) can exploit such images without labels, yet general-purpose SSL models trained on web images capture only part of the fine-grained cues distinguishing plant species, varieties, and disease symptoms. We introduce Pl@ntDINO, a ViT-L foundation model for plant images, obtained by continuing DINOv3 SSL on 2...

---

### 37. A Single Label is All You Need: Density-based Label Propagation on Vision Transformer Embeddings

**Authors:** Sebastian Salwig, Till Kahlke, Jörg Lücke

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30763v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30763v1)

**Summary:** We address the task of image classification with extremely few labels by combining state-of-the-art graph-based semi-supervised learning (GSSL) with state-of-the-art self-supervised image embeddings. Concretely, we employ an ensemble approach based on a GSSL method that constructs sparse graphs for label propagation on flexible mixtures of factor analyzers. To obtain high-quality embeddings, we leverage recent self-supervised vision transformers, particularly DINOv3. Our approach combines large-...

---

### 38. WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention

**Authors:** Pengfei Wang, Zhenwei Wang, Yijia Guo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30758v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30758v1)

**Summary:** Feed-forward reconstruction models such as VGGT perform well on small- and medium-scale scenes but degrade in both accuracy and efficiency on large-scale scenes, largely due to the use of global attention, whose cost grows quadratically with the number of views. We present WorldMirror 3, a feed-forward model that remains accurate, generalizable, and efficient from small to large scenes with thousands of views. Our key insight is to allocate attention according to how geometry emerges across netw...

---

### 39. SAGE: A Few-Shot Adaptive Model for Semantic-Geometric Scene Understanding

**Authors:** Arda Eren Dogru, Gabriele Rosi, Fabio Cermelli, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30745v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30745v1)

**Summary:** Autonomous robots require real-time, multi-task scene understanding from raw sensor data, yet existing models demand large annotated datasets and full retraining whenever the deployment environment changes. We introduce a new few-shot multi-task scene understanding setting in which a single model is adapted to a new environment from a handful of annotated images, and propose SAGE, a few-shot adaptive model designed for this setting. SAGE jointly predicts semantic segmentation, depth, and surface...

---

### 40. Automatic Die Studies Benchmark

**Authors:** Hervé Le Borgne, Héloïse Aumaître, Clément Cornet, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30691v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30691v1)

**Summary:** In the domain of numismatics and ancient economy, die studies are the best way to understand the mint outputs and therefore the relation of coinage to Politics and History. For large series, it is humanly impossible, thus motivating to do it automatically, in particular with computer vision approaches. Several such approaches exist but each is evaluated on different data, that is most of the time kept private, making hard to compare them. We thus release several sets of coin images, with the cor...

---

### 41. OmniRefill: Reclaiming Audio KV Budgets for Active Visual Refilling in Omni-Modal Videos

**Authors:** Zhiruo Zhou, Zelin Li, Xiwen Chen, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30684v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30684v1)

**Summary:** Unified omni-modal language models store dense audio streams and sparse video frames in a shared key-value (KV) cache. Existing training-free compressors only prune cached tokens and cannot recover missed visual details. Across three model generations, white-box probes and random-eviction controls reveal the bottleneck: audio tokens occupy 61.9% to 77.8% of audio-visual slots and proportionally crowd out visual attention. To reverse this trade-off, we propose OmniRefill, a training-free framewor...

---

### 42. Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs

**Authors:** Hua Hu, Zikang Zhou, Chengtai Cao, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30683v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30683v1)

**Summary:** World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states. Across diverse visual conditioning layouts, existing WAMs typically ground action prediction through dense action-to-world attention at every DiT layer. This raises an underexplored question: which visual tokens do noisy action tokens attend to during denoising? Analyzing WAMs under mainstream co...

---

### 43. PICS: a billion-scale 3D point cloud dataset of synthetic indoor environments

**Authors:** Maxime Mérizette, Nicolas Audebert, Pierre Kervella, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30678v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30678v1)

**Summary:** Semantic and instance segmentation of 3D point clouds is fundamental to applications such as autonomous driving, robotics, and Building Information Modeling (BIM). Indoor point clouds in particular remain challenging due to their high density of small objects. Benefiting from deep learning in these scenarios requires alleviating the cost of point cloud acquisition and labeling at a large scale. We present PICS (Procedural Indoor Point Cloud Synthesis), a dataset entirely generated and labeled wi...

---

### 44. Off-the-Shelf CLIP and DINOv2 Embeddings for Ocular Age and Gender Estimation

**Authors:** Mahmoud Alibrahim, Kevin Hernandez-Diaz, Fernando Alonso-Fernandez

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30668v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30668v1)

**Summary:** Estimating age and gender from the ocular region is challenging due to the limited facial information available. This paper investigates the use of general-purpose foundation models for ocular soft-biometric estimation without task-specific adaptation of the feature extractors. We evaluate frozen visual embeddings from CLIP and DINOv2 using four downstream classification methods: LinearSVC, five-shot SVM, five-shot cosine similarity, and cosine similarity to class-mean embeddings computed from t...

---

### 45. Gated Task Arithmetic: Controlling Task-Specific Input Information Flow in Model Merging

**Authors:** Seungho Lee, Kyungsu Lee, Zuchi Bazarvaani, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30663v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30663v1)

**Summary:** Data-free model merging combines multiple fine-tuned models into a single model without access to the original training data. A central challenge is to preserve task-specific knowledge while reducing interference among task vectors. Existing methods typically modify task vectors without explicitly controlling which input representations they act on. After merging, each task vector may therefore act on representations associated with other tasks. We propose Gated Task Arithmetic (GTA), which assi...

---

### 46. Can Action-Free Vision Mislead World-Action Models?

**Authors:** Zihang Lyu, Rui Zhang, Feng Ye, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30659v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30659v1)

**Summary:** World-action models (WAMs) are trained to predict future observations alongside actions and can therefore leverage action-free videos to improve policy learning. Such videos may contain visual conditions absent from action-labelled demonstrations. In this work, we study whether future supervision alone can mislead a WAM. When fine-tuning a WAM in simulation, we add a visual marker to selected training examples, remove their action labels, and replace their future targets with a static scene, lea...

---

### 47. Agentic Proofreading for Live-Cell Microscopy Tracking

**Authors:** Yu Zhou, Justin Sonneck, Hang Yin, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30657v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30657v1)

**Summary:** Live-cell tracking in time-lapse microscopy is an essential task in modern biomedicine for studying cell migration, proliferation, and lineage dynamics. Yet mainstream analysis software still relies predominantly on a two-stage segmentation-then-linking pipeline. In practice, upstream segmentation errors such as merged cells, split fragments, and missed detections directly trigger downstream linking and division failures that even error-aware linking algorithms alone cannot fully resolve. Reliab...

---

### 48. Not All Fakes Are Equal: Grading AI-Generated Image Detection by Content Sensitivity

**Authors:** Simone Teglia, Davide Bazzana, Claudio Schiavella, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30652v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30652v1)

**Summary:** Not all fake images are equally dangerous: a fake landscape does little harm, while a fake disaster can move public opinion. The most harmful fakes show war, disasters, violence and injury, and such emotionally charged content is also the most likely to spread. Yet AI-generated image detection benchmarks treat all images as equally important. To address this gap, we introduce the Content Sensitivity Scale (CSS), a four-level scale from everyday to graphic content that draws on insights across di...

---

### 49. Compression, Selection, and Gating: Towards Efficient Medical Image De-annotation

**Authors:** Tao Huang, Zhiwei Wang, Wentao Jiang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30647v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30647v1)

**Summary:** Clinical annotations in medical images obscure anatomy and induce spurious correlations; their removal requires anatomically coherent restoration. Existing two-stage pixel-space reconstruction methods rely on predicted masks to define restoration regions, causing localization errors to propagate directly to the recovered content. Diffusion-based latent-space restoration is a promising alternative, offering high fidelity at reduced computational cost. Representation Autoencoders (RAE) push this f...

---

### 50. PSWS: Learning Predictive Semantic World State for Multimodal Understanding

**Authors:** Chunlei Meng, Jacqueline J. Pang, Chih-Ting Liao, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30646v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30646v1)

**Summary:** Most multimodal understanding models optimize representations for recognizing the semantic label of the current observation. Such supervision, however, does not explicitly require the representation to preserve evidence that is predictive of subsequent semantic changes. We formalize this limitation as Semantic Transition Aliasing (STA): histories with the same current label but different next-label transitions may remain insufficiently separated in the learned state space. We propose Predictive ...

---

## cs.LG

**50 papers**

### 1. CaRP: Confidence and Reliability in Parsing

**Authors:** Morgan Fung, Mohammed Wazir Adain, Ritvik Pandey

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31361v1)

**Summary:** Document parsers can achieve high overall accuracy while still making errors in individual words and blocks. Confidence scores are intended to indicate the reliability of these predictions. Despite this, well-calibrated scores can still provide little information about which predictions are wrong.   We introduce CaRP (Confidence and Reliability in Parsing), a benchmark for evaluating calibration, error discrimination, and high-confidence errors at the word and block levels. We define the correct...

---

### 2. WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion

**Authors:** Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31360v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31360v1)

**Summary:** Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each refe...

---

### 3. Optimal Sequential Calibration

**Authors:** Georgy Noarov

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31356v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31356v1)

**Summary:** We exactly characterize the minimax exponent $γ^*$ for sequential binary calibration in terms of the sign preservation with reuse (SPR) game and a closely related weighted game, and give an efficient anytime forecaster that attains this exponent without knowing its value. Against every adaptive adversary, the forecaster's cumulative $\ell_1$ calibration error is at most $T^{γ^*+o(1)}$ in expectation and with high probability. It randomizes over at most two forecasts per round, takes logarithmic ...

---

### 4. Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts

**Authors:** Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31348v1)

**Summary:** Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes. To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensi...

---

### 5. One Bond Away: In Silico Training Spectra Turn De Novo Structure Elucidation Into Analog Recall

**Authors:** Karol Musielinski, Fanurs Chi-En Teh, Artur Dubrawski

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31335v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31335v1)

**Summary:** MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs. In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit. To measure the effect of this exposure, we removed either all test analogs or the same number of molecules at random from a common pool. Across three paired...

---

### 6. FrameSig-MMD: an SE(3) signature kernel distributional metric for protein backbones

**Authors:** Barbora Barancikova, Cristopher Salvi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31333v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31333v1)

**Summary:** In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD. It sees a backbone as a path in SE(3) made of the relative motions between consecutive residues, and compares two sets of backbones by the maximum mean discrepancy (MMD) of a signature kernel for Lie-group-valued paths. The metric is invariant under rigid motions by construction, uses no trained network, has an unbiased estimator, and is approximately an order of ma...

---

### 7. SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions

**Authors:** Ethan Mendes, Syrine Belakaria, Alan Ritter, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31328v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31328v1)

**Summary:** Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into self-supervised tasks that train agents to reason about how actions play out in the environme...

---

### 8. A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach

**Authors:** Mikele Gajda, Bissan Ghaddar, Olivier Gallay

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31324v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31324v1)

**Summary:** We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD). Inspired by omnichannel and multi-retail delivery systems, we consider a fleet of vehicles with compartmentalized capacity serving multiple customer orders simultaneously. Each order consists of products, possibly with different pickup locations, and potential delivery points with specific time windows. We formulate the problem as a Mixed Integer Linear Prog...

---

### 9. FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires

**Authors:** Niklas Christoph Koser, Patryk Bartkowiak, Helge Wrede, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31316v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31316v1)

**Summary:** Wildfire preparedness depends on knowing where fire may arrive and how that risk accumulates over days to weeks. We formulate wildfire forecasting as a dense, discrete-time survival prediction task. Our model, FireWatch, uses a spatiotemporal transformer with a neural operator head and a survival loss trained on Earth observation data. This lets us predict the probability of first active-fire detection for each pixel and image patch on each forecast day. The daily hazard value combines local ign...

---

### 10. Can Misalignment Spiral out of Control in AI Agent Teams?

**Authors:** Maria-Florina Balcan, Avrim Blum

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31309v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31309v1)

**Summary:** Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others.   In this work, we initiate the analysi...

---

### 11. IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication

**Authors:** Swagatika Sahoo, Hamidreza Fereidouni, Abdelhakim Senhaji Hafid

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31308v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31308v1)

**Summary:** The rapid growth of Internet of Things (IoT) devices calls for authentication that is private, scalable and decentralized at the same time. Current frameworks often rely on centralized trust, disclose user data, or incur high computation and communication overhead. This paper proposes IoTAuth, a blockchain-enabled federated authentication framework for IoT systems. IoTAuth integrates four mechanisms. (1) Cheon-Kim-Kim-Song (CKKS) homomorphic encryption evaluates behavioral features on ciphertext...

---

### 12. IWCAE: Importance-Weighted Conditional Autoencoders for Domain-Adaptive Generative Modeling

**Authors:** Xiaoyi Wen, Fei Jiang

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31306v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31306v1)

**Summary:** Generative models characterize full data distributions and support a broad range of downstream tasks, but their performance may deteriorate when the training and testing distributions differ. Existing domain adaptation methods are often developed under covariate shift or label shift assumptions, which may be restrictive under substantial domain shift. We instead consider a more flexible setting in which there exists a representation under which the conditional response distribution is invariant ...

---

### 13. FennecLens: Open Estimation of Age, Sex, Height and Weight from CT

**Authors:** Mohammed El Amine Mokhtari, Nour Islam Mokhtari

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31303v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31303v1)

**Summary:** Age, sex, height and weight are needed to interpret CT, but they are often missing or wrong in image headers, and the best published estimators are trained on private scans. We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets. It combines anatomical measurements from automatic segmentations with an ImageNet-pretrained 2D network that reads front and side projections of the scan, and it answers "unknown" when the scan lacks the anatomy...

---

### 14. A comprehensive benchmark for water with foundation machine learned interatomic potentials

**Authors:** Scott Kaiser, Yuxing Peng, Franco Pellegrini, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31292v1)

**Summary:** Foundation machine learned interatomic potentials (FMLIPs) may provide for transferable and accurate simulations of complex chemical systems where polarization, charge transfer, and bond rearrangements can be important. Their ability to faithfully reproduce the competing many-body interactions that govern liquid water is crucial for their application to condensed phase aqueous simulation, and a test of FMLIP capability in its own right. We benchmark here a number of frontier FMLIPs against exper...

---

### 15. Polynomial-Time Handovers from Strict and Degenerate Saddles to Local Polyak-Lojasiewicz Basins in Deep Learning

**Authors:** Arunselvan Ramaswamy, Parav Solanki

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31290v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31290v1)

**Summary:** Training deep neural networks requires navigating complex non-convex loss landscapes shaped by the geometry of the mountain pass theorem. While extensive literature addresses escaping strict saddle points via first- and second-order methods, Anandkumar and Ge established that deterministic lower-order information is fundamentally insufficient to escape higher-order degenerate saddles. Furthermore, existing escape guarantees rarely address the risk of sliding back into unstable saddle regions pos...

---

### 16. Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?

**Authors:** Haizhou Shi, Srijan Bansal, Zeyu Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31265v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31265v1)

**Summary:** Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration. Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration. We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight models, five benchmarks, and two harnesses. We find that increased parallel activity...

---

### 17. Learned wait predictions at battery swap stations: online updating helps riders while nightly retraining harms them

**Authors:** Toan Thang Nguyen, Daniel Chung, Duc Tran Trung, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31238v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31238v1)

**Summary:** Swap stations for electric motorbikes publish how many charged batteries each cabinet holds, but the display reaches riders with a delay. Riders acting on the same old display can empty the cabinets it shows as full. An app could instead learn the wait at each cabinet from the waits that riders actually meet. We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days. The app predicts the wait from the delayed display and...

---

### 18. Discovery of Adversarial Endgame Chess Positions

**Authors:** Jonathan Rosenthal, Ananth Shreekumar, Ruoyu Song, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31237v1)

**Summary:** Modern chess engines are widely treated as ground-truth oracles, yet in specific adversarial positions they choose moves that change the game-theoretic outcome. Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth. Our core contribution is a data-driven characterization of the error landscape: adversarial positions are not uniformly distributed but instead form dense local clu...

---

### 19. Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers

**Authors:** Ruihua Luo, Yuan Guo, Jiaxuan Li, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31191v1)

**Summary:** Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability. We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data. Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry ...

---

### 20. Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment

**Authors:** Dingyang Lin, Chenglong Wang, Yingfeng Luo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31173v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31173v1)

**Summary:** Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next. If preferred and rejected actions receive explanations generated under different conditions, rationale wording can reveal the training label. Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment. WebContrast tests this effect on 5...

---

### 21. Easy Scaling with Batched Transformers

**Authors:** Yuhang Zhou, Jianyu Wang, Xiangjun Fan, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31170v1)

**Summary:** Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane...

---

### 22. Thaw: A Continuous-Time World for Cooperative AI Research

**Authors:** Jeffrey Kent, Robert Ronan, Gerasimos Lampouras

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31169v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31169v1)

**Summary:** While a language model on a team is reasoning, its teammates keep acting and the world keeps changing. Existing environments either pause the world while an agent thinks or are built for trained policies acting at a fixed rate, so the cost of deliberation and the demands of cooperation are rarely studied together, and seldom with humans on the same team. We introduce Thaw, an open, deterministic, continuous-time world in which a team of scientists keeps a remote outpost supplied. A scenario file...

---

### 23. ALP-FINEv1.0: Investigating kilometre-scale super-resolution for bias-corrected climate projections over Switzerland

**Authors:** Shivanshi Asthana, Erwan Koch, Sven Kotlarski, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31163v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31163v1)

**Summary:** Regional climate models (RCMs) remain too coarse for local impact assessments, while km-scale dynamical ensembles remain expensive to run routinely. Machine-learning super-resolution (SR) could bridge this gap, but SR is mostly evaluated in idealised 'paired' settings, with coarse inputs derived from fine-scale observations. However, climate projections often require applying SR to bias-corrected (BC) runs with no daily correspondence to observations ('unpaired' setup). It is unclear what BC, SR...

---

### 24. Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book

**Authors:** Sreraman Muralidharan

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31148v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31148v1)

**Summary:** The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure. DeepLOB, a widely used reference architecture, processes LOB features through a shared convolutional pathway, without separate normalization of price and volume information, explicit conditioning on the instantaneous market state, or attention-based temporal aggregation. This paper investigates three novel architectures, each targeting one of these characteristics....

---

### 25. FlashTransducer: Memory-Efficient RNN-T with IO Awareness

**Authors:** Matthew Zhang, Conor Williams

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31146v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31146v1)

**Summary:** Transducer models are ubiquitous in streaming and low-latency automatic speech recognition (ASR), but are notoriously memory-hungry. Their joint network materialises hidden activations and vocabulary logits at every cell of the $T \times U$ alignment lattice, requiring $\mathcal{O}(BTU(V+H))$ memory, which reaches tens of gigabytes at typical scales. Several operations on these logits, such as the LogSumExp and the logit gradient, are also memory-bandwidth-bound. We introduce FlashTransducer, a ...

---

### 26. CLASP: Elastic Shape Clustering of Closed Curves

**Authors:** Samuel V. Singh

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31135v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31135v1)

**Summary:** We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry. Our framework features an ambient Gauss-Newton retraction onto the closure manifold, whose Gram matrix we show to be uniformly well conditioned; an FFT-based seed search whose candidate set provably contains the optimal starting point whenever its width bounds...

---

### 27. External Knowledge Augmented Anomaly Detection

**Authors:** Ryan Berry, Haiping Xu, Donghui Yan

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31122v1)

**Summary:** Anomaly detection is an important problem in pattern classification and data mining. It is often an essential part of many business operations and mission-critical tasks. As the data scales in size and complexity, it is becoming increasingly challenging. Instead of attempting to learn about the underlying data distribution, we tackle the problem by examining the locality of data points. Our random projection forests based approach can efficiently learn about the local neighborhood of data points...

---

### 28. Content or Position? How Task Sharing Changes State Tracking Inside Language Models

**Authors:** Xin Zhang, Ruoyu Xu, Hanyao Zeng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31118v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31118v1)

**Summary:** Training often groups questions sharing a fact, and the model answers them all correctly. However, is the model looking for the fact, or where it usually appears? If the latter, the model still answers ordinary test questions correctly but fails once the fact is moved. We fix a target question asking who holds an object and vary the ratio of auxiliary questions about this object to those about another. We keep the meaning of possession constant and measure how replacing its representation at eac...

---

### 29. Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining

**Authors:** Honglin Li, Ang Li, Haifeng Liu, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31108v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31108v1)

**Summary:** EEG foundation models aim to learn general-purpose latent representations from raw recordings, yet different physiological structures are not equally easy to discover in a single signal space. We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space. Although a deterministic change of feature space adds no infor...

---

### 30. SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing

**Authors:** Rifat Rafiuddin, Faria Zarin Subah

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31107v1)

**Summary:** Knowledge edits should change a requested behavior without perturbing unrelated behavior, yet a low-rank adapter can alter broad internal directions despite updating few parameters. We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA optimization. Normalized edit-loss gradients select the smallest bounded latent set covering a target attribution mass; only the edit gradient is routed through this fixed set, while preservation gradie...

---

### 31. Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving

**Authors:** Jaeyeong Park, Changjo Lee, Myeonggyun Han

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31105v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31105v1)

**Summary:** Fixed-shape execution enables reproducible large language model (LLM) serving by maintaining consistent target-model execution conditions across varying batches. However, when the active batch is smaller than the fixed execution capacity, reserved token positions are wasted as padding. We present a deterministic LLM serving system that reuses these positions for speculative verification without changing the target execution shape. Our system predicts candidate acceptance and decoding-round cost ...

---

### 32. Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference

**Authors:** Changjo Lee, Suhwan Kim, Myeonggyun Han

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31103v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31103v1)

**Summary:** Mixture-of-Experts (MoE) models offer high model capacity with relatively low computation per token, making them attractive for on-device large language model inference. However, their large memory footprint necessitates expert offloading on memory-constrained devices, where storage I/O remains a major bottleneck despite caching and prefetching. Existing approaches reduce expert weight demand through expert skipping and mixed-precision quantization, but largely leave the input-dependent trade-of...

---

### 33. Fast INR Training by NTK Preconditioning without the NTK

**Authors:** Ido Nitzan Hidekel, Dan Raviv

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31098v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31098v1)

**Summary:** Implicit neural representations (INRs) learn fine detail slowly. Gradient training favors the large-eigenvalue directions of the network's neural tangent kernel (NTK), which typically correspond to low frequencies, so high frequencies are learned last, a phenomenon called spectral bias. Preconditioning the gradients can balance the NTK spectrum and speed up convergence, but current methods build and eigendecompose a sampled kernel at every step, which is expensive and grows quickly with resoluti...

---

### 34. One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated Decision Modes

**Authors:** Wenliang Zhong, Qi Li, Kushal Kumar, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31084v1)

**Summary:** Modern Language Models (LMs) have shown remarkable capabilities in industrial applications. LMs with reasoning are proven to be even more powerful but the expensive and time-consuming reasoning process and uncalibrated decisions undermine their practicality in large-scale production data. Recent calibrated decision models, are trained to make fast calibrated decisions which are promising in large-scale use cases. However, their capability is hindered by the lack of deep thinking. In this paper, ...

---

### 35. Physiological world models need an explicit model of observation

**Authors:** Nicholas Konz, Geffen Cooper, Jie Peng, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31082v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31082v1)

**Summary:** Physiological world models (PWMs) represent a person's evolving internal physiological state from incomplete measurements. By predicting how variables such as blood pressure, heart rate, or glucose evolve between observations and respond to treatments, behavioral changes, or environmental exposures, PWMs could anticipate clinically significant physiological changes. Yet, clinical decisions, sensor conditions, and resource constraints also shape which measurements are obtained, when, and how reli...

---

### 36. State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions

**Authors:** Arturo Fiorellini-Bernardis, Sebastien Boyer, Oliver Bent

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31051v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31051v1)

**Summary:** Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to. We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention...

---

### 37. Machine-learning-based thunderstorm guidance from NWP: Quantification of the benefit of convection-permitting simulations

**Authors:** Kianusch Vahid Yousefnia, Guido Schröder, Manuel Baumgartner, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31047v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31047v1)

**Summary:** Convection-permitting ensembles are expected to provide better thunderstorm guidance than convection-parameterizing ensembles, but their computational cost limits domain and ensemble sizes. We investigate whether machine-learning (ML) postprocessing changes the relative value of the two model types for hourly lightning forecasts up to 48 h. We compare forecasts over Central Europe from the convection-permitting ICON-D2-EPS (2 km, 20 members) and the convection-parameterizing ICON-EU-EPS (13 km, ...

---

### 38. Robust neural inference for gravitational waves through test-time adaptation

**Authors:** Maximilian Dax, Stephen R. Green, Annalena Kofler, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31042v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31042v1)

**Summary:** We improve the efficiency, robustness, and scope of neural gravitational-wave inference. Building on networks pretrained on simulations, we develop two techniques that refine their predictions at test time, using the likelihood for the specific observation of interest. First, we introduce unchaining, a neural framework for likelihood marginalization, which here averages out network errors on all parameters that do not enter the waveform model. This raises typical importance sampling efficiencies...

---

### 39. Convergence-theory-aligned learning for multigrid smoothers: generalization from minimal data

**Authors:** Cuong T. Nguyen, Suvranu De

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31040v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31040v1)

**Summary:** Machine learning for partial differential equations has largely sought to replace numerical solvers with learned approximations. Physics-informed neural networks require problem-specific optimization; neural operators learn solution maps over problem families but need substantial offline solution data; neither inherits the convergence and error-control properties of classical methods. A complementary strategy keeps the discretization and solver, learning only components that are hard to design o...

---

### 40. Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression

**Authors:** Patrik P. Süli, Gergő Szabó, György Eigner, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31030v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31030v1)

**Summary:** Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them usin...

---

### 41. A Competitive Mean Absolute Error Does Not Demonstrate Localization: Control Protocol and Benchmarks for Sensor-Agnostic Underwater Acoustic Localization With Prior-Data Fitted Networks

**Authors:** Fernando Fernández Salvador, Philipp Dahlinger, Juan Parras, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31029v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31029v1)

**Summary:** Learned underwater acoustic localizers are usually compared by their mean absolute error (MAE). On a simulated benchmark, however, a competitive MAE does not show that a model localizes from the acoustics: it can also be reached through shortcuts the generator leaves open, such as recognizing source trajectories seen in training or extrapolating a track. We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite. Replacing the acoustic signal with noise multiplies the ...

---

### 42. A Neuron Is Not a Feature, and a Feature Has No Edge: Building Elements in One Block of FLUX.2

**Authors:** Daniel Koehler

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31026v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31026v1)

**Summary:** Whether the hidden neurons of a large network can be read one by one is disputed: one account, superposition, holds that features are directions shared among polysemantic neurons, another that most neurons have one job. We put both to the native MLP neurons of an image generator, FLUX.2 [dev], in one early block, with a building element that can be marked in the image from outside the model: the chimney. Read from its strongest images, a neuron looks like a chimney neuron; counted from 503 marke...

---

### 43. Challenging the Limits of Reliable CNN Classification for a Hidden Long-Range Order

**Authors:** Patrick Falk, Christoph Räth, Markus Lange, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31014v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31014v1)

**Summary:** Hyperuniform materials represent an exotic state of matter that can combine short-range disorder with a hidden long-range order, suppressing density fluctuations as in perfect crystals. While this duality yields exceptional physical properties, it poses a significant challenge for convolutional neural networks (CNNs). This work demonstrates that the reliance of CNNs on local receptive fields creates an inductive bias that renders them ill-equipped to detect global correlations that do not manife...

---

### 44. Defending Against a Diverse Attack Vector with Low-Rank Adaptation (LoRA) Adapters

**Authors:** Chris Tava

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30999v1)

**Summary:** Adaptive red teaming trains an attacker to find failures in a defender. A previous experiment showed that successful attacker training can narrow the generated attack distribution. This work includes providing a reward to the attacker to maintain a broad attack array. Then it was up to the defenders to provide and retain a strong defense on both frozen plus newly generated attacks. This study co-trains one Qwen3.5-9B attacker with three defenders: Llama-3.1-8B-Instruct, Phi-4-mini-instruct, and ...

---

### 45. iPFN: Prior-Fitted Networks for Individualized and Average Causal Effect Estimation under Network Interference

**Authors:** Chengdong Xu, Zhiyi Huang, Suo Li, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30997v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30997v1)

**Summary:** Accurate estimates of individual treatment effects help decision makers identify who benefits from an intervention and allocate limited resources. Under network interference, however, an individual's outcome can depend on treatments assigned to others. Modeling these dependencies and individual responses often requires substantial domain knowledge and statistical expertise. We introduce iPFN, a prior-fitted network for estimating individual and average causal effects under network interference. ...

---

### 46. Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large Language Models

**Authors:** Jorge Martínez Martín, Jordi Duch, Alejandro Mata Ali, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30995v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30995v1)

**Summary:** Post-training compression via low-rank matrix factorizations and tensor networks offers an efficient way to reduce the memory and inference costs of large language models (LLMs) without retraining. However, standard decompositions minimize unweighted reconstruction error in weight space, overlooking the anisotropic nature of input activation distributions. Through layer-wise sensitivity analyses, we show that functional degradation under compression is highly non-uniform across transformer depth...

---

### 47. One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates

**Authors:** Mengqi He, Xin Shen, Xinyu Tian, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30987v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30987v1)

**Summary:** Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimod...

---

### 48. Lagrangian Neural Fields: Mesh-Agnostic Riemannian Learning of Infinite-Dimensional Lagrangian Dynamics

**Authors:** Riccardo Morandi, Seungyeon Kim, Noémie Jaquier

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30953v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30953v1)

**Summary:** Modeling the dynamics of continuum systems, such as deformable objects and nonlinear waves, is challenging due to their infinite-dimensional nature. Existing approaches either ignore the variational structure of the dynamics, leading to physically inconsistent predictions, or rely on a fixed spatial discretization, limiting generalization to unseen resolutions and sampling locations. This paper develops a differential-geometric framework for structure-preserving model order reduction directly on...

---

### 49. 3-Colorability of Graphs of Diameter 2 in Quasi-Polynomial Time via PAC List Learning

**Authors:** Julian Albert, Christoph Brause, Maximilian Krone, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30951v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30951v1)

**Summary:** We present a deterministic quasipolynomial-time algorithm for 3-coloring graphs of diameter 2. Previously, the best known running time was $2^{O(n^{1/3} \log^2 n)}$ (Dębski, Piecyk, and Rzążewski). We first show that for any diameter-2 graph, the set of proper 3-colorings has VC dimension at most $\log(n+1)$. This implies that proper 3-colorings are PAC list learnable (Charikar and Pabbaraju); from this one can build a sample compression scheme and brute-force over all compressed representations...

---

### 50. Inspectable Control for Structure-Preserving Software Regeneration

**Authors:** Alexey Gavrilov, Alan-Barsag Gazzaev, Mikhail Mozikov, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30947v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30947v1)

**Summary:** Software-engineering workflows such as constrained repair, staged refinement, and structure-preserving modification require control over what changes and what remains fixed. Token-level generation is a weak control surface for these operations because it constrains local surface text rather than the coarse structural invariants that software engineering often aims to preserve. We study hierarchical discrete latents as an inspectable intermediate representation for software artifacts: a hierarchi...

---

## cs.NE

**50 papers**

### 1. Life in Higher Dimensions

**Authors:** Adidev Jhunjhunwala, Jiong Lin, Judah Goldfeder, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29177v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29177v1)

**Summary:** Every living thing we know, and every body evolved in a simulated physical world, has existed in three dimensions or fewer. Which number evolution itself favours has never been tested. Here we present a physics simulator in which the number of spatial dimensions is a parameter, and use it to co-evolve the bodies and brains of soft organisms in two to five dimensions. Each added dimension opens new ways to move, such as ralking, a walk and a roll at the same time, but makes a working body harder ...

---

### 2. Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion

**Authors:** Nazanin Ahmadi Daryakenari, George Em Karniadakis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29153v1)

**Summary:** Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-prese...

---

### 3. Aligning and Folding: What Networks Do Before They Learn

**Authors:** Jingchuan Xiao, Xinyi Sui, Cihan Ruan

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28867v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28867v1)

**Summary:** Architectures are usually organized by name, which hides an elementary question: what are the reusable pieces from which they are assembled? We answer that a network is an alternation of two processes. An align exposes patterns on arbitrary supports in comparable coordinates; a fold combines responses and may identify distinctions. Convolutional networks, transformers, and state-space mixers are sub-families of this single class: residual blocks, a pre-norm transformer block, and the mixer of Ma...

---

### 4. SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

**Authors:** Zinan Liu, Zhaolin Men, Chengbo Yan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28804v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28804v1)

**Summary:** World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps. This necessitates repeated image encoding and trajectory optimization, making frequent correction computationally expensive. By contrast, biological sensorimotor control efficiently combines sensory coding with internal prediction for adaptive behavior. Inspired by this, we propose SpikeWAM, a novel spiking world-action model for efficient goal-reaching under ti...

---

### 5. One prediction, many explanations: evolutionary multi-objective evidence search over discourse units for suicide-risk detection

**Authors:** Víctor Ramos-Osuna, Raúl Lara-Cabrera, Alberto Díaz-Álvarez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28504v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28504v1)

**Summary:** Detectors of suicide risk in social-media posts must justify their output with evidence that reflects what the model uses. Most explanation methods return a single fixed-size explanation and are rarely compared at equal cost with search-based alternatives. We formulate evidence extraction for an ordinal four-level risk detector as tri-objective search over elementary discourse units (EDUs), minimizing insufficiency, incomprehensiveness and size, and solve it with multi-objective evolutionary alg...

---

### 6. Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning

**Authors:** Zinan Liu, Soumyaratna Debnath, Zhaolin Men, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28168v1)

**Summary:** Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptio...

---

### 7. An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse Firing and Reduced Operator Complexity

**Authors:** Qixuan Li, Lei Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27665v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27665v1)

**Summary:** Artificial neural networks (ANNs) have achieved strong performance, but their dense multiply-and-accumulate operations, frequent memory access, and high-precision arithmetic limit efficiency on resource-constrained platforms. Spiking neural networks (SNNs) provide an event-driven alternative, and temporal coding can represent information with few spikes. However, direct training of multilayer temporal SNNs remains challenging because complex forward spike-time formulations can also complicate lo...

---

### 8. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 9. Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression

**Authors:** Jiří Kubalík, Erik Derner, Naďa Fučelová, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26359v1)

**Summary:** Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To th...

---

### 10. $h$-Adaptive Robust Variational Physics Informed Neural Networks

**Authors:** Maciej Paszyński, Olha Titova, Marcin Łoś

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26094v1)

**Summary:** Bubnov-Galerkin formulations employ mesh-based discretizations of the trial and test spaces. The quality of the solution can be improved by using the adaptive algorithm that enhances both the trial and test spaces. The Petrov-Galerkin method, on the contrary, uses different trial and test spaces, and the quality of the solution for the fixed trial space can be improved by using an adaptive algorithm on the test space. The Variational Physics-Informed Neural Networks (VPINNs) replace the trial ve...

---

### 11. Pattern Storage and Retrieval in CA3-Inspired Spiking Neural Networks at Reduced Scales

**Authors:** Ribka Tiruneh, Joseph A. Kilgore, Gina C. Adam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25084v1)

**Summary:** Understanding which features of biological neural circuits are needed for stable memory storage and pattern completion can guide the design of adaptive and energy-efficient artificial neural networks. The hippocampal CA3 region is believed to support associative memory through recurrent excitation, inhibitory regulation, and synaptic plasticity. Although full-scale CA3 models have demonstrated robust cell-assembly formation and retrieval, whether these functions persist in highly reduced network...

---

### 12. Theta: A Foundation Model of Neural Networks

**Authors:** Boris Knyazev, Urban Lutz, Damian Falk, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25075v1)

**Summary:** Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, dif...

---

### 13. Coupled Weight Decay Inflates Forgetting in Continual Learning

**Authors:** Motaz Sabri

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24452v1)

**Summary:** In PyTorch, Adam(weight_decay=$λ$) adds $λw$ to the gradient before Adam's per-parameter normalisation (coupled decay), whereas AdamW applies the decay after it. We show that in continual learning this one-argument difference changes measured forgetting by more than the gap between many methods. On 20-task Split CIFAR-100 with ResNet-18, coupled decay at $λ= 10^{-4}$ lowers final accuracy relative to AdamW by -4.2 points for experience replay and -15.9 for LwF over ten seeds. The gap survives pe...

---

### 14. Biological Realism in Spiking Neural Networks: Receptive Fields, Reward-Modulated Plasticity, and Prediction Reliability

**Authors:** Andreas Massey, Domantas Sakalys, Torbjørn Vefferstad Ness, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25274v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25274v1)

**Summary:** Spiking neural networks (SNNs) are often motivated by their biological realism, yet whether a given realistic feature improves predictive performance is usually assumed rather than tested. We test two such features, network connectivity and the learning rule, on four image datasets (MNIST, KMNIST, FMNIST, and notMNIST). For connectivity, we compare elongated, oriented receptive fields (RFs), modeled on neurons in the primary visual cortex, with random connections. In an unsupervised network that...

---

### 15. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 16. Artificial Non-Neuronal Networks (AN3)

**Authors:** Samitha Somathilaka, Sasitharan Balasubramaniam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.27568v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27568v1)

**Summary:** Artificial intelligence has largely evolved around computational architectures inspired by neuronal information processing. However, biological intelligence also emerges in organisms without nervous systems, offering alternative principles for artificial computation. This paper introduces Artificial Non-Neuronal Networks (AN3), a new AI architecture inspired by bacterial gene regulatory networks. AN3 incorporates heterogeneous computing and regulatory nodes, dynamic modulation of computational i...

---

### 17. Understanding Pareto Compliant Quality Indicators via Axiomatic Analysis

**Authors:** Maximilian T. Wittmann, Niclas Boehmer

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23361v1)

**Summary:** Quality indicators assign scores to approximations of a Pareto front and are a central tool for benchmarking and optimization in multiobjective optimization. Around a hundred indicators have been proposed in previous work, yet a structured understanding of their properties is largely missing. Following the axiomatic method, we study quality indicators satisfying three desirable properties: Pareto compliance, continuity, and additivity. Pareto compliance is a fundamental requirement from previous...

---

### 18. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 19. Incremental Search-based Test Generation for Navigation Software in Maritime Autonomous Vessels

**Authors:** Karoline Nylænder, Aitor Arrieta, Shaukat Ali, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22404v1)

**Summary:** Ensuring the reliability of navigation software in autonomous vessels (AVs) through simulation-based testing is challenging due to high simulation costs. The navigation software is often waypoint-based, where an AV follows a given set of waypoints to reach its destination safely. Generating all waypoints simultaneously (i.e., a global search approach) to test the navigation software results in a high-dimensional search space and high simulation cost, as each generated test must be evaluated by e...

---

### 20. Temporal Processing with Delays in Spiking Neural Networks for Intracortical Phoneme Decoding

**Authors:** Aleksandra Wisniewska, Jun-Young Kim, Seo-Hyun Lee, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23091v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23091v1)

**Summary:** Spiking neural networks (SNNs) have recently shown promising results for efficient intracortical phoneme decoding, with connection delays improving performance under constrained model capacity. However, the mechanisms through which these delays contribute to phoneme decoding remain unclear. In this work, we investigate how connection delays affect temporal information processing and phoneme decoding across three independent participants. We examine how much historical neural information is retai...

---

### 21. Spikemaxxing: more expression per spike at less hardware cost using learned reordering matrices

**Authors:** Sebastian Fieldhouse, Yi-Chiao Wang, Chi-Wei Kao, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21544v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21544v1)

**Summary:** Motivated by the issue of power consumption of AI algorithms in digital hardware, we propose a novel low power neural network layer, which we call LacyNet, an anagram of ``latency", that processes one-hot input and output vectors using time based encoding. LacyNet is built from lower-triangular rectangular injection matrices, and we design it to have a parallelized form that enables parallel training on GPUs as well as a causal recurrent format that can be used to run inference online in a simil...

---

### 22. OFM: A Foundation Model for Black-Box Optimization

**Authors:** Yichen Li, Zhiyao Zhang, Jian Yao, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21514v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21514v1)

**Summary:** Black-box optimization often relies on handcrafted heuristics, while learning-based optimizers seek to reduce this dependence by transferring search experience across problems. However, these optimizers fail to generalize reliably across problem classes. Improving generalization calls for broader training experience and greater model capacity, yet existing architectures constrain efficient scaling. To address this limitation, we introduce the Optimization Foundation Model (OFM), a 0.5B-parameter...

---

### 23. The power of simplicity: band power outperforms frozen EEG embeddings in a controlled temporal test

**Authors:** Marzieh Zare, Samer Zumot

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25770v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25770v1)

**Summary:** EEG foundation models often encode short windows independently. Can a readout use the resulting sequence of vectors to detect how periods of strong and weak alpha activity cluster over time? Each of 96 synthetic families contained 60 four-second EEG-like windows. We arranged the same windows in five orders using a Hurst parameter $H$ to control alpha-amplitude persistence. REVE, LaBraM and CBraMod encoded each window independently. An external regression predicted $H$ from lag statistics of the ...

---

### 24. Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner

**Authors:** Felix Köster

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21265v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21265v1)

**Summary:** Reservoir computing trains only a linear readout on a fixed random recurrent network and has mostly been studied on time-series prediction. Here we ask whether this minimal scheme can control an agent in a real video game. A frozen echo state network of 3000 leaky neurons with local input weights and a broad range of time scales receives a tile map of the player's surroundings, read from the working memory of the Super Nintendo game Super Mario World running in an emulator. Only the 3001 x 8 wei...

---

### 25. Reservoir Computing with Circulant Matrices

**Authors:** Kenny Schlegel, Jari Beysen, E. Paxon Frady, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21242v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21242v1)

**Summary:** Randomized recurrent neural networks can provide intelligent systems with a reservoir through which short-term memories can be stored and retrieved. Typically, these networks rely on unstructured random recurrent connectivity, and theoretical analysis illustrates that such connectivity creates nearly orthogonal coding slots for each sample of a streaming input. Random recurrent matrices provide limited control to tune reservoir states to match the frequencies of input signals of interest. Throug...

---

### 26. Learning While Searching: Optimizer-Agnostic Online Surrogates for Expensive Multi-Objective Optimization

**Authors:** Omer F. Erdem, Majdi I. Radaideh

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21237v1)

**Summary:** Population-based optimizers can trace Pareto fronts of engineering designs without gradients, but they typically require thousands of fitness evaluations, prohibitive when each is a high-fidelity simulation. We propose the Optimization Framework with Guiding Surrogates (OFGS), an online surrogate-assisted framework compatible with any population-based optimizer without modifying its operators. OFGS trains a neural-network surrogate fully online without pre-training and evaluates part of the popu...

---

### 27. A Balanced Cross-Family Benchmark for Algorithm Selection in Continuous Optimization

**Authors:** Martin van der Schelling, Deepesh Toshniwal, Miguel A. Bessa

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21132v1)

**Summary:** Algorithm selection maps each optimization problem to the optimizer expected to perform best on it. For this mapping to generalize, a selector must be trained on a diverse set of landscape characteristics, but standard benchmark suites are not suited for this task: on many problems the optimizers perform alike, wins are concentrated among a few methods, and none of the suites matches the dimensionality of the design and model-training problems that originally motivate algorithm selection. To add...

---

### 28. What Makes a Good Activation Function for Continual Learning?

**Authors:** Etienne Künzel, Achref Jaziri, Visvanathan Ramesh

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20868v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20868v1)

**Summary:** Continual learning requires neural networks to learn new tasks without catastrophically forgetting previously acquired knowledge. Recent studies show that activation functions (AFs) can help preserve plasticity; however, plasticity alone does not prevent previously acquired knowledge from being overwritten. In this work, we show that AFs can intrinsically regulate both stability and plasticity to some extent. We discuss three desirable properties of activation functions and examine how they shap...

---

### 29. Confidence-Guided Candidate Elimination and Cross-Stage Dense Routing for Convolutional Differentiable Logic Networks

**Authors:** Pei Pan, Jianhang Zhou, Xiupeng Shi, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20729v1)

**Summary:** Differentiable logic gate networks (DLGNs) directly learn Boolean circuits, making them attractive for resource-constrained edge inference. However, the residual initialization used to train deep convolutional DLGNs can strongly dominate the resulting architecture. We observe that 82.67% of the discretized gates remain the initialized identity operation after training, revealing insufficient architectural adaptation. To address this issue, we propose CLEAR (Confidence-guided Logic candidate Elim...

---

### 30. Scalable Environment for Parallel Population-Based Optimization

**Authors:** Borko Bošković, Blaž Pšeničnik, Jan Popič, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20673v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20673v1)

**Summary:** We present a scalable programming environment for parallel population-based single-objective optimization. The environment enables developers to transform sequential solvers into parallel implementations with minimal code modifications or develop new parallel solvers from scratch. It combines coarse-grained parallelism across CPU threads and distributed processes with fine-grained GPU acceleration for asynchronous evaluation of candidate solutions. The population is partitioned into subpopulatio...

---

### 31. Periodic Refresh of Direct Feedback in Dense Neural Networks

**Authors:** Xingcheng Fu, Xianjun Chen, Zhihao Li

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20498v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20498v1)

**Summary:** How often should a dense network recompute the map from its output error to each hidden layer? DenseLocalNetwork periodically constructs these maps from the current weights and the mean activation derivatives of a minibatch. Between refreshes, every hidden layer projects the same output residual through its cached map. We separate the errors due to sharing a map across examples, reusing it over time, and normalizing it. For one hidden layer, refreshing an unnormalized map at every step exactly r...

---

### 32. MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models

**Authors:** Dengzhe Hou, Kazunori D Yamada

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20369v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20369v1)

**Summary:** Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture baselines solved none of the 11 architecture and joint tasks, while coding agents...

---

### 33. Exact Quotients of Evolutionary Search under Selection and Mutation

**Authors:** Dominic A. Wilson

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.20140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20140v1)

**Summary:** An evolutionary algorithm on bit strings is a Markov process on a huge state space, but sometimes the genotypes can be grouped into blocks whose totals evolve on their own, exactly. For binary tournament selection followed by any invertible mutation operator, on one-to-one fitness, we prove that a partition gives such an exact reduction if and only if it is compatible with mutation and every block holds an unbroken run of fitness ranks. For bitwise mutation at rates other than 0, 1/2 and 1, comp...

---

### 34. Diagnosing Outer Step Computation in Tiny Recursive Models

**Authors:** Christopher Banner, Yousef Nijim

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.19236v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19236v1)

**Summary:** Final accuracy and the step at which an answer first appears do not establish how a recurrent model computed it. We train Tiny Recursive Model (TRM) variants to compose four random permutations with all input maps visible, then exchange their carried prediction and latent states between inputs. Evaluation uses a held-out test set that training never touched, with 20 donors per recipient and bootstrap intervals. In a post-normalization, detached-training fit, replacing both states immediately bef...

---

### 35. Spike-driven Drifting Model for Image Generation

**Authors:** Wenjie Wei, Zijian Zhou, Yu Liang, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.19206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19206v1)

**Summary:** Spiking neural networks (SNNs) offer a promising paradigm for energy-efficient image generation through binary spikes and event-driven computation. Recent studies have advanced SNNs' generative capabilities through diffusion modeling. However, these models rely on iterative denoising, with each iteration requiring a full network evaluation over multiple internal spiking time steps. This repeated computation incurs substantial inference costs. In this paper, we propose Spike-Drift, the first spik...

---

### 36. How much ground truth does a zero-cost proxy need? A benchmark and specialization study for speech architectures

**Authors:** Naeem Shahabi Sani, Ferial Najiantabriz, Shayan Shafaei, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.19202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19202v1)

**Summary:** Zero-cost proxies rank untrained networks from a single forward/backward pass. But automatic proxy design has been studied primarily in vision. We introduce SC-ZCP-Bench, a keyword-spotting proxy-evaluation benchmark with 1{,}000 trained DS-CNN- and TC-ResNet-style architectures and three seeds per evaluation architecture. We report what is, to our knowledge, the first test-retest noise ceiling for a speech NAS resource ($ρ=0.953$ \ci{0.922}{0.972} on the TC-ResNet-style family). We ask how much...

---

### 37. GAMBIT: Co-evolutionary Multi-turn Red Teaming of Large Language Models against a Utility-Gated Adaptive Defender

**Authors:** Abrar Alotaibi, Moataz Ahmed

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.19199v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19199v1)

**Summary:** Red teaming usually fixes the defense, and defense evaluation the attacks; in GAMBIT a multi-turn attacker and an operator-level defender co-evolve against a served model. The attacker evolves structured conversation plans under a fail-closed two-judge reward; the defender edits the system prompt or adds a mechanism around the model, within a benign-utility budget. Attacks are scored after the search by the benchmark's own classifier, outside the search's reward (the benchmark rate), and admitte...

---

### 38. Evolutionary algorithms for the optimization of irrigation systems

**Authors:** Nicolás Buero, Joaquin Tomás, Diego Rossit, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17728v1)

**Summary:** This article presents a method based on evolutionary algorithms to optimize an automated irrigation system that accounts for multiple factors relevant to efficient water management. The proposed solution models various types of sprinklers and adapts to parameters such as soil absorption capacity and the specific water requirements of each crop. Using a vector representation to determine sprinkler positions and operating times, the method aims to reduce both over- and under-irrigation. System per...

---

### 39. Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse

**Authors:** Yulun Zhang, Ren-jian Wang, Zixiang Jiang, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17322v1)

**Summary:** We study the problem of multi-objective layout optimization for automated warehouses, where hundreds to thousands of robots are coordinated to transport packages from one location to another. Previous works have attempted to optimize the system throughput of warehouses by optimizing their layout (e.g., the physical locations of the storage shelves) while assuming a fixed storage capacity (i.e., the number of storage shelves). However, in practice, storage capacity also significantly affects the ...

---

### 40. T-HetTransformer: Continuous-Time Dynamic Heterogeneous Graph Learning for Early Misinformation Identification

**Authors:** Sivaprakash Kumma Mani, Meenakshi M

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17165v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17165v1)

**Summary:** The rapid proliferation of fake news on social media platforms presents significant challenges to public trust, political stability, and social cohesion. Recent advancements in fake news detection leverage Heterogeneous Graph Neural Networks (HGNNs) and Transformer-based models to capture multi-modal entity content and complex social interaction topologies. However, existing static heterogeneous architectures assume complete propagation cascades aggregated over extended time windows, rendering t...

---

### 41. An amodal code for occluded objects emerges in primate visual cortex

**Authors:** Wenxuan Guo, Matthew Ainsworth, Tim C. Kietzmann, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17160v1)

**Summary:** Objects in natural scenes are often partially occluded by other objects, yet primates recognize them readily and perceive them as complete. How the neural population codes for occluded objects evolve across processing stages and over time remains unclear. Here we recorded neural populations in macaque V4 and two posterior inferotemporal populations (TEO1 and TEO2) while monkeys viewed pairs of objects with one partially occluding the other. Front-object decoding was more accurate and generally m...

---

### 42. M-EAX: Matrix-Based Edge Assembly Crossover for Hierarchical Replenishment Routing

**Authors:** Jun Zhang, Tong Qian, Wei-Jie Yu, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16852v2) | 📄 [PDF](https://arxiv.org/pdf/2612.16852v2)

**Summary:** In national logistics, cities both demand and supply goods, and vehicles detour to served cities to reload. We study hierarchical multi-visit replenishment routing, where per-capita storage and allowed visits decrease geometrically with population level. The genetic algorithm with edge assembly crossover excels on the traveling salesman problem, but we prove its premises fail: the replenishment cost depends on the travel direction and is not a sum of arc costs, whereas the algorithm assumes undi...

---

### 43. Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design

**Authors:** Niki van Stein

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16837v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16837v1)

**Summary:** Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how ...

---

### 44. Ask Before You Guess: Using Belief Rule Bases of Expert Knowledge to Warm Start EMO

**Authors:** Giovanni Misitano

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16759v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16759v1)

**Summary:** Evolutionary multiobjective optimization (EMO) methods often start from a random population, assuming minimal prior knowledge on the problem being solved. However, in some cases, an expert with rich knowledge on the problem is available. For instance, an engineer who modeled the problem knows from past attempts which way each variable pushes each output, which designs fail, and what to change first when they do. We propose a semi-structured interview that can be used to elicit this knowledge fro...

---

### 45. ELOCK: Elite Locking in Maximum-Likelihood Gaussian Estimation-of-Distribution Algorithms

**Authors:** Jun Zhang, Tong Qian, Weijie Yu

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16647v2) | 📄 [PDF](https://arxiv.org/pdf/2612.16647v2)

**Summary:** Gaussian estimation-of-distribution algorithms (EDAs) that combine elitism, maximum-likelihood (ML) estimation and adaptive variance scaling can stall on long slopes. Classical variance-collapse analyses contain no elite and do not explain this stall. We identify the stall as a distinct state, elite locking (ELOCK), and derive a quantitative theory of it. It has three parts: a gap map, a locking criterion and sampling probes. The gap map follows the standardised gap between the elite and the mea...

---

### 46. Full-Dimensional Many-Objective Benchmarks for Discrete Multi-Objective Optimization

**Authors:** Benjamin Doerr, Martin S. Krejca, Dieks Scholten

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16605v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16605v1)

**Summary:** The mathematical runtime analysis of multi-objective evolutionary algorithms has made huge progress in the last years. Yet, most results regard bi-objective problems only. The few existing many-objective benchmarks are mostly obtained by defining classic bi-objective benchmarks on disjoint sets of decision variables. This leads to specific structural properties, among others, that only even numbers $m$ of objectives can occur, and that the Pareto front of such problems is an only $m/2$ dimension...

---

### 47. SHD-MEIS: When to Limit and When to Debunk an Online Rumor

**Authors:** Jun Zhang, Xiao-Kun Wu, Tong Qian

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16489v2) | 📄 [PDF](https://arxiv.org/pdf/2612.16489v2)

**Summary:** Containing an online rumor requires deciding when to limit its visibility and when to rebut it. Models that treat the discussion as one stream do not show which part of it an intervention changes. This paper views the discussion as Fourier analysis views a waveform, as a weighted superposition of components, and estimates the components and schedules interventions on them. A spectral-Hawkes decomposition writes the intensities of spreading and doubting messages as the response to the original po...

---

### 48. No One-Size-Fits-All: Context-Shaped Neuronal Differentiation for Fully Spike-Driven LLM Conversion

**Authors:** Sihang Guo, Chenlin Zhou, Jiaqi Wang, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16361v1)

**Summary:** Converting pretrained large language models (LLMs) into spiking neural networks (SNNs) offers a path toward event-driven inference. Existing fully spike-driven conversion methods, however, typically share an interval partition and temporal code across instances of a nonlinear primitive. We call this a phenotype-context mismatch when instances across layers and module sites differ in afferent distribution and downstream sensitivity to matched local approximation errors. We introduce Context-Shape...

---

### 49. A Hybrid Discrete Differential Evolution Algorithm with Tardiness-Guided Destroy-and-Repair Local Search for the Customer Order Scheduling Problem with Missing Operations

**Authors:** Gaurav Srivastava, Tanmesh Singh, Krishna Pratap Singh, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16315v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16315v1)

**Summary:** This paper addresses the customer order scheduling problem with missing operations, in which a customer order need not be processed on every machine and the objective is to minimize the total tardiness of the orders. The problem is $\mathcal{NP}$-hard and the size of its search space makes exact optimization impractical for the instances encountered in industrial practice. In this paper, we have proposed a hybrid discrete differential evolution algorithm for this problem. The mutation and crosso...

---

### 50. What Is a Domain Theory Worth? Data Efficiency of Rule-Compiled Networks Trained by Abductive Local Credit

**Authors:** Diego Armando Resendez Prado

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16069v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16069v1)

**Summary:** Many problems come with expert rules but few labelled examples. We ask what such rules are worth to a neural network, measured in data, parameters and computation. Rules written as AND/OR/m-of-n theories are compiled into a network whose units carry a learned certainty and a possibly non-monotone verdict. The network is trained by abductive local credit: the repair logic of symbolic theory revision assigns targets to its rule units, example by example, and each unit learns toward its target with...

---

## q-bio.NC

**50 papers**

### 1. Does Claude possess a conscious global workspace? A commentary on "Verbalizable Representations Form a Global Workspace in Language Models" (Gurnee et al., Anthropic)

**Authors:** Stanislas Dehaene, Lionel Naccache

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30393v1)

**Summary:** Inspired by the neuroscientific theory of a global neuronal workspace (GNW), Gurnee et al. report the discovery, within a band of intermediate layers of a large language model, of a reportable subframe called "J-space" with several points of close similarity to the human GNW. We describe those parallels, discuss their limits, and propose several additional tests inspired by cognitive neuroscience findings. We close by stressing that, although the machine approximates the functional architecture ...

---

### 2. Data-Enabled Local Reach-Avoid Control Near Saddle Equilibria with a Neuronal Interpretation

**Authors:** Ábel Ságodi, Joshua L. Pughe-Sanford, Xuehao Ding, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.29830v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29830v1)

**Summary:** Control is often most valuable precisely where autonomous dynamics are most fragile, and neighborhoods of saddle equilibria provide a canonical local setting in which small perturbations can redirect trajectories toward qualitatively different futures. We study a local stochastic reach-avoid control problem near a saddle equilibrium with a single unstable mode. The objective is to steer trajectories toward a desired region along the unstable coordinate while avoiding escape to the opposite side ...

---

### 3. Across-Brain Rhythms

**Authors:** Nicolás Hinrichs, Merle Fairhurst, Benjamin Rieger, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29661v1)

**Summary:** Neural oscillations are usually studied within single brains, yet human behaviour unfolds between them. Hyperscanning shows that partners converge and diverge in language, movement, physiology and neural activity, but its inter-brain synchrony is measured in 27 ways across 215 studies and can arise from shared input or similar behaviour alone. A single synchrony value says little about where partners are coupled or how. We argue that partners can converge at one level, neural, autonomic, behavio...

---

### 4. Which Stimuli to Scan? Small Image-Set Selection for Image-to-fmri Encoder Training

**Authors:** Navve Wasserman, Roman Beliy, Alex Nguyen, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29576v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29576v1)

**Summary:** Functional MRI (fMRI) offers a powerful way to study human visual perception. Recently, Image-to-fMRI encoders trained on hundreds of participant-specific image--fMRI pairs were shown to accurately predict the participant's fMRI response to new images. However, collecting such extensive training data is often infeasible due to high scanning costs and the limited availability of participants. Achieving higher accuracy with smaller training sets would substantially broaden the applicability of the...

---

### 5. Intracranial recordings from different subjects as a geometry prior for reading natural sounds from human fMRI

**Authors:** Omer Shalev, Yuval Tamir

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28496v1)

**Summary:** Intracranial recordings resolve neural populations that functional MRI blurs, but they come from few patients with sparse electrode coverage. Here, we ask whether a description of natural sounds taken from electrocorticography (ECoG) in one group of people helps to read the same sounds from fMRI in another. We used public data: 15 response components from 272 electrodes in 15 patients, and the fMRI responses of 10 volunteers to the same 165 sounds. Every test was scored on sounds left out of fit...

---

### 6. Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**Authors:** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28320v1)

**Summary:** Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...

---

### 7. Heterogeneous Delays Bias Bump Stability While Preserving a Continuous Attractor

**Authors:** Noah Parks, Zachary P. Kilpatrick

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27747v1)

**Summary:** Propagation delays arise in neural circuits from the finite speed of membrane and synaptic signaling. Circuit models typically take delays to be uniform or to depend on the distance between neurons, which preserves translation symmetry. However, the heterogeneous topography of neural architecture may impose more intricate propagation delay relationships. We study a neural field whose coupling delay depends on the positions of both presynaptic and postsynaptic neurons, and we ask how this heterog...

---

### 8. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 9. Are we aligned yet?

**Authors:** Shiyun Dong, Minh Vu Pham, Jie Mei

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27075v1)

**Summary:** Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...

---

### 10. Human brain maps shape psychological response profiles in LLMs

**Authors:** Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26929v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26929v1)

**Summary:** Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...

---

### 11. Learning to forecast time series independently of the observer

**Authors:** Divyansh Gupta, Robert L. Peach, Adam Gosztolai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26736v1)

**Summary:** Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an under...

---

### 12. When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory

**Authors:** José R. Portillo, Fernando Soler-Toscano

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26452v1)

**Summary:** Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems...

---

### 13. Spike Train Spotting: a novel method to infer synaptic connectivity in brain organoids

**Authors:** Gregorio Rebecchi, Moses Mugonza, Gilles Scarella, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26256v1)

**Summary:** Background Inferring synaptic connectivity from extracellular spike train recordings is a challenge in neuroscience, with direct implications for understanding how neural circuits learn, adapt, evolve. High-density microelectrode arrays (HD-MEAs) now enable to record hundreds to thousands of neurons simultaneously, yet the problem of reliably reconstructing the underlying connectivity from such data remains open New method We develop a new connectivity inference method based on Hawkes processes ...

---

### 14. ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**Authors:** Jun Ye, Yuting Li

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25973v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25973v1)

**Summary:** Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer,...

---

### 15. Few-Shot Cross-Day Neural Decoding of Attempted Handwriting

**Authors:** Yue Chen, Menghan Li, Tatsuo S. Okubo

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25948v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25948v1)

**Summary:** Intracortical brain-computer interfaces (iBCIs) can restore movement and communication, but neural drift can degrade performance across recording sessions and make frequent recalibration burdensome. Conventional approaches jointly train a shared decoder with session-specific input layers, but their effectiveness when only limited calibration data are available for a new session remains unclear. Here, we compare conventional joint training using session-specific input-layer parameters against a t...

---

### 16. An information budget for neural decoding

**Authors:** Michael X Cohen

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25541v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25541v1)

**Summary:** Decoding accuracy is used as evidence for neural representations, as the objective of brain-computer interfaces, and as the premise of neural-data regulation, yet it confounds how much information a recording contains with how well a decoder extracts it. We present a decoding information budget that follows an explicit neural code from spikes to electrodes, and computes the information available to an ideal observer at each stage. The budget separates the losses due to the physics of the measure...

---

### 17. A foundation model of visual brain activity across modalities and species

**Authors:** Dongyang Li, Fan Ye, Liyuan Wang, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24909v1)

**Summary:** Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potential...

---

### 18. How recurrent networks learn from many patterns: a forward-backward dynamical mean-field theory

**Authors:** Mauricio Diaz-Ortiz, Christian Keup, Pietro Rotondo, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24853v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24853v1)

**Summary:** Recurrent networks learn by reshaping the weights that govern their dynamics, and how they do so, when the number of training patterns is comparable to the number of neurons, has remained beyond the reach of existing theories. In this work, we develop a dynamical mean-field theory of Bayesian learning in this regime. For linear networks trained on sequences of T steps, learning is described by a single T x T matrix, the covariance of the readout weights carried backward through the dynamics, who...

---

### 19. Neural Decoding for Brain-Machine Interfaces: A Review and Roadmap via the Lens of Signal Separation

**Authors:** Yangang Li, Yueming Wang

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24729v1)

**Summary:** Neural decoding for intracortical brain-machine interfaces (BMIs) faces two persistent challenges: achieving high within-domain accuracy and maintaining cross-domain robustness. Substantial trial-to-trial variability and limited understanding of complex neural structures and their behavioral roles complicate decoder design, while cross-session nonstationarity undermines robustness. We classify and analyze existing decoders through two complementary lenses: neural signal separation and the model-...

---

### 20. Developmental Reorganization of Neuronal Activity from One-Mode to Many-Mode Criticality

**Authors:** Gustavo Menesse, Joaquín J. Torres, Enrique G. Toribio, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24200v1)

**Summary:** In the developing brain, spontaneous activity guides circuit formation, with highly synchronized bursts progressively giving way to weakly correlated, sparse activity as inhibition matures. How this transition reshapes the collective and informational organization of neural activity beyond the reduction in mean pairwise correlations, and which circuit changes underlie it, remain unclear. Combining longitudinal two-photon calcium imaging of developing mouse somatosensory cortex, adult recordings ...

---

### 21. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 22. Subgroup Specific Explainable Multimodal AI for Precision Diagnosis of Mild Cognitive Impairment in Alzheimer's Disease and Related Dementias

**Authors:** Selva Kumar Maran, Anirudh Sowrirajan, Nagaraj D Halemani, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25772v1)

**Summary:** Alzheimer's disease (AD) is a multifactorial and heterogeneous neurodegenerative disorder for which early, accurate diagnosis remains a major clinical challenge. Existing artificial intelligence (AI) studies aimed at differentiating mild cognitive impairment (MCI) individuals from those of cognitively normal (CN), report considerable variability in diagnostic accuracy. In this study, we developed an interpretable deep learning framework that integrates multimodal data from the Alzheimer's Diseas...

---

### 23. A simple origin for diverse scaling laws in neural activity

**Authors:** Benyuan Liu, Eslam Abdelaleem, Audrey Sederberg

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.23510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23510v1)

**Summary:** Scale-free patterns across neural populations are observed throughout the brain, with a zoology of scaling exponents reported across brain regions, species, and experimental conditions. Why these differences arise is not known. Scaling has been reproduced by networks tuned to criticality and by models in which neurons are coupled to a few latent inputs. We ask how each accounts for differences in exponents and explains empirical observations better. In a locally interacting network tuned to crit...

---

### 24. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 25. The brain learns building topology before it knows the building

**Authors:** Mohammad R. Dastmalchi, Amir Goli, Christopher W. Lynn, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23308v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23308v1)

**Summary:** People who live and work in a building come to know its layout implicitly, often before they can describe it. We tested whether this implicit knowledge depends jointly on the building's topology and on whether room contents follow a topology-aligned rule. Thirty-five adults navigated an eight-room virtual building extinguishing fires; the extinguisher was placed by a wing-contingent rule (Structured) or randomly per room (Unstructured). Structured participants extracted an abstract wing-level re...

---

### 26. The AKT1-MMP9 self-reinforcing pathological loop in neurological Long COVID

**Authors:** Suvojit Hazra, Nilkanta Chakrabarti

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23153v1)

**Summary:** Long COVID (LC) is a multisystem syndrome characterized by persistent fatigue, neurocognitive dysfunction and neurovascular changes following SARS-CoV-2 infection, yet its precise molecular mechanisms remain unclear. This review proposes a literature-derived reciprocal AKT1-MMP9 network wherein intracellular AKT1 functions as a central signaling hub and extracellular MMP9 as its principal proteolytic effector. This network may integrate four interconnected pathological processes, viz. neuroinfla...

---

### 27. Complex systems approaches to brain dynamics: from synchronisation to population models

**Authors:** Raffaella Burioni, Lucilla de Arcangelis, Duccio Fanelli

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22750v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22750v1)

**Summary:** The brain is a paradigmatic example of a complex system: cognitive functions emerge from the collective activity of billions of interacting neurons, organised over a wide range of spatial and temporal scales. Understanding how macroscopic dynamical patterns arise from simple microscopic rules is a central challenge, to which statistical physics and complex systems theory can contribute in an essential way. In this review we illustrate this perspective by discussing complementary approaches to th...

---

### 28. Resting-State NMF Suppression for Unsupervised Eigenvector-based MI Onset Detection in EEG

**Authors:** Aadhar Gupta, Jyoti Maheshwari, Tapan K. Gandhi

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22359v1)

**Summary:** Asynchronous brain-controlled prostheses require continuous detection of motor-intention onset rather than retrospective trial-wise classification. Invariant-subspace principal angle (PA) tracking detects such EEG transitions but is masked by persistent resting-state activity. A subject-specific Non-Negative Matrix Factorization (NMF) basis learned from resting EEG estimates this background. Subtracting it from event-related epochs before PA analysis highlights subtle task-relevant patterns. Acr...

---

### 29. GLIMPSE: Representations of gaze and pupil size for decoding and predicting behaviour and individual differences

**Authors:** Roy Urbach, Roy Segal, Tomer Fekete

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22218v2) | 📄 [PDF](https://arxiv.org/pdf/2612.22218v2)

**Summary:** Eye movements and pupil size reflect tasks, behaviour and individual characteristics. We examine these overlapping influences using GLIMPSE, a self-supervised encoder combining masked reconstruction and latent prediction, in a proprietary cohort of 21,160 quality-filtered recordings from 4,886 participants. GLIMPSE identifies tasks and stages and decodes individual responses. Most notably, a single pre-task ocular recording predicts aggregated performance across a participant's tasks and session...

---

### 30. How learning shapes connectivity in low-rank recurrent neural networks

**Authors:** Lars Schutzeichel, David Dahmen, David G. Clark, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21961v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21961v1)

**Summary:** As biological and artificial networks learn tasks, their connectivity and activity acquire structure. What does this structure look like? We develop a Bayesian theory of learning in low-rank recurrent networks, whose dynamics are described by a few collective variables. For large networks, we derive the distribution of learned connectivity weights in closed form, self-consistently with these dynamics. As task pressure grows, the connectivity distribution develops correlations at a first-order tr...

---

### 31. Aphasia-informed lesions and relearning in large language models

**Authors:** Qimiao Gao, Zhiyu Fan, Zaizhu Han, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21873v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21873v1)

**Summary:** Language can recover after brain injury even when damage persists, but the mechanisms supporting recovery are difficult to isolate. We developed a patient-informed computational framework to investigate language impairment and relearning in large language models. Adaptation to picture descriptions from people with Broca's and Wernicke's aphasia revealed distinct patterns across three architectures, with changes concentrated in earlier versus later decoder layers. Targeted perturbations of decode...

---

### 32. Umzeit II: The REM Attention Reset

**Authors:** Jamshid Ghajar

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21279v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21279v1)

**Summary:** It is postulated that phasic rapid eye movement (REM) sleep recalibrates the timing of a closed visual sensorimotor loop, and that this nightly recalibration restores the precision of attention and also produces dream content. The Reset circuit runs from the superior colliculus through pontine relays, including the nucleus reticularis tegmenti pontis, to cerebellar granule cells and Purkinje cells in oculomotor territories, and from the deep cerebellar nuclei back to the superior colliculus. Out...

---

### 33. Collective Field Theory of Neural Systems. II. From Collective Order to the Emergence of Cognitive Phenomena

**Authors:** Byung Gyu Chae

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21262v1)

**Summary:** Sensory perception is among the most elementary cognitive phenomena exhibited by biological neural systems, yet the physical nature of cognition remains unresolved. Here we propose that cognitivity is an emergent collective physical property of interacting neural systems. While Part I established a microscopic framework for the emergence and memory-dressed dynamics of collective neural order, the present work investigates how cognitive phenomena are manifested within the collectively organized n...

---

### 34. Human Gaze Reveals Task-Dependent Alignment Between Vision Model Depth and Human Visual Cortex

**Authors:** Zihuan Zhang, Zehao Wen, Tianmin Shu, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21046v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21046v1)

**Summary:** Shaped by survival pressures, human visual attention allocates limited resources to behaviorally relevant information, guiding adaptive artificial vision. Do vision models encode human-like saliency patterns? Where fixation-relevant information becomes accessible within models and how it relates to human visual cortex remain unclear. We introduce a unified framework measuring fixation and cortical predictivity through separate linear readouts of the same frozen representations. We evaluate four ...

---

### 35. Dynamics of spatially-embedded neuronal networks with distant-dependent synaptic delays

**Authors:** Cristina Masoller, Jordi Soriano, Bruno R. R. Boaretto

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20865v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20865v1)

**Summary:** Understanding the role of synaptic delays and spatial embedding in the dynamics of neural networks is crucial for advancing neuroscience applications. Here, we study how transmission delays and connectivity are linked by the geometry of a neuronal culture. We model a two-dimensional network of Hodgkin-Huxley neurons to represent the spatially embedded planar geometry of an in vitro culture. We find that the collective dynamics depends on the synaptic coupling strength, the spatial extent of the ...

---

### 36. Decoding of visual image categories with time-domain fNIRS

**Authors:** Gao Wang, Yingying Huang, Oliver D. Neill, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20661v1)

**Summary:** Decoding what a person sees from their brain activity is well established with functional magnetic resonance imaging, but is confined to dedicated imaging facilities. Practical brain-computer interfaces need the same brain-reading capability from sensors that can be worn in everyday settings, where decoding visual content remains largely unexplored. Here we show that a wearable, high-density time-domain functional near-infrared spectroscopy headset records brain responses that distinguish which ...

---

### 37. Turning AI success on human benchmarks into cognitive discovery

**Authors:** Vanessa Hadid, Antoine Bellemare-Pépin, Thomas L. Griffiths, et al.

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.19611v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19611v1)

**Summary:** AI systems are increasingly succeeding on tests of mathematics, reasoning and creativity, while the urgent need to understand their behaviour is driving advances in mechanistic interpretability. This convergence creates an opportunity for behavioural science and cognitive neuroscience. A high score records an outcome, but does not by itself reveal the process that generated it, as identical solutions may arise through different routes. We argue that by combining tools for probing model computati...

---

### 38. jamica: A JAX-Based Implementation of Adaptive Mixture ICA with an MNE-Python Interface

**Authors:** Sina Esmaeili, Hamza Abdelhedi, Yorguin-Jose Mantilla-Ramos, et al.

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.19610v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19610v1)

**Summary:** Independent component analysis (ICA) is widely used in electroencephalography (EEG). Adaptive Mixture ICA (AMICA) learns the probability distribution of each source and can fit multiple ICA models, but is computationally demanding. We introduce jamica, an open-source Python implementation of AMICA for CPUs and GPUs that integrates with MNE-Python. Single-model fits closely matched reference Fortran AMICA. In simulated EEG without noise, jamica, Picard, extended Infomax, and FastICA all recovered...

---

### 39. About a third of the disagreement in odor descriptions is stable and personal

**Authors:** Annelise Saive

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18190v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18190v1)

**Summary:** Odor perception is often studied through the use of descriptors, yet people describe the same odor differently. Whether this disagreement is noise around a shared percept or a stable property of each person bears on how perception maps onto language and what averaged odor spaces represent. We reanalyzed two public datasets in which people marked which listed descriptors fit each odor: in the DREAM dataset, 49 participants described several hundred molecules at two concentrations, some twice; in ...

---

### 40. Corticospinal excitability is associated with plasma Alzheimer's disease biomarkers in cognitively unimpaired elderly

**Authors:** Giacomo Bertazzoli, Brice Passera, Julia H. Cho, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18114v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18114v1)

**Summary:** Symptomatic Alzheimer's disease (AD) is associated with cortical hyperexcitability, likely reflecting neuronal dysfunction. It is not known how early these alterations emerge. We tested whether transcranial magnetic stimulation (TMS) measures of corticospinal excitability are associated with plasma AD biomarkers in cognitively unimpaired older adults. We recruited 59 adults aged 55 and older and related plasma biomarkers (A$β$42/A$β$40, %p-tau181, %p-tau217) to TMS measures of cortical excitabil...

---

### 41. Distal relocation of the axon initial segment enhances neuronal excitability while suppressing network synchrony

**Authors:** Kousuke Nishimoto, Hiroaki Ito, Hiroyuki Kitahata, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18002v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18002v1)

**Summary:** The axon initial segment (AIS) is a specialized axonal compartment where action potentials are initiated. Experimental studies have revealed that activity-dependent plasticity of the AIS contributes to the homeostatic regulation of neuronal excitability. However, increased excitability at the single-cell level promotes excessive network synchrony, leading to pathological seizure activity. How cellular excitability can be restored without excessive network synchrony remains unclear. Here, we show...

---

### 42. The Structure of Natural Action Predicts Physical Perception

**Authors:** Abdul-Rahim Deeb, Jason Fischer, Leyla Isik

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17641v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17641v1)

**Summary:** Human perception extends far beyond the particular experiences from which it develops. How the statistical structure of experience supports generalization across distinct physical events remains a fundamental problem in cognitive science. Here we show that the relational structure of everyday experience can quantitatively predict human perception of physical events. We introduce Patchwork, a nonparametric computational framework in which relationships among experienced features support generaliz...

---

### 43. In Silico Analysis of Visual Property Representations Across Cortical Regions and Representational Metrics

**Authors:** Navve Wasserman, Colin Conwell

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17289v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17289v1)

**Summary:** Visual neuroscience often faces a tradeoff between experimental control and stimulus richness: tightly controlled studies typically probe a small number of properties, whereas natural-image datasets provide scale and realism, but contain many entangled sources of variation. We introduce an in silico framework that combines generative image editing with image-to-fMRI models to study controlled variation in naturalistic face images. We vary one facial property at a time within matched image sets a...

---

### 44. An amodal code for occluded objects emerges in primate visual cortex

**Authors:** Wenxuan Guo, Matthew Ainsworth, Tim C. Kietzmann, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17160v1)

**Summary:** Objects in natural scenes are often partially occluded by other objects, yet primates recognize them readily and perceive them as complete. How the neural population codes for occluded objects evolve across processing stages and over time remains unclear. Here we recorded neural populations in macaque V4 and two posterior inferotemporal populations (TEO1 and TEO2) while monkeys viewed pairs of objects with one partially occluding the other. Front-object decoding was more accurate and generally m...

---

### 45. Training Mask Design Influences Generalization More Than Training Accuracy in Neuron Segmentation

**Authors:** Gerard Villarroya-Piqué, Víctor M. González, Esther Serrano-Pertierra, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16931v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16931v1)

**Summary:** Expert annotations are commonly treated as the optimal ground truth for training deep learning (DL) models. How they influence model robustness and cross-domain generalization is not well understood. In this work, we investigate how the geometric characteristics of segmentation labels affect the ability of DL models to generalize. Several YOLOv11-based instance segmentation models were trained and evaluated under progressively more challenging conditions, including cross-validation on differentl...

---

### 46. Memory Formation and Organization in Adaptive Mechanical Networks

**Authors:** Fabrizio Scarpa, Abdulla Alhembar, Chrystel D L Remillat, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16764v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16764v1)

**Summary:** We investigate adaptive mechanical networks composed of nonlinear mechanical neurons coupled through memristive synapses with internal memory variables. Learning emerges from the competition between activity-dependent reinforcement and forgetting, which modifies the effective synaptic connectivity through a multistable memory landscape. Numerical simulations demonstrate memory formation and reconstruction in networks of Duffing, bistable and snap-through neurons. The learned states are character...

---

### 47. Auditing Biological Plausibility Claims in Neural Architectures with Structural--Functional Connectomic Assays

**Authors:** Yosuke Miyanishi, Toshihiro Ota, Keita Mitani

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16348v1)

**Summary:** Biological analogies can guide neural architecture design. Evaluating claims of biological plausibility requires distinguishing hypotheses about fixed wiring, stimulus-conditioned activity, and the link between structure and dynamics. We propose a claim-specific audit that pairs each hypothesis with a measured object, metric, control, and failure mode. The assays measure exact-zero structural sparsity, degree heterogeneity, weighted reciprocity, spectral scale, intrinsic timescales, same-input v...

---

### 48. A Nonlinear Filtering Model of Cross-Frequency Coupling (CFC)

**Authors:** Jiangjun Yu, Amirhossein Taghvaei, Howard Gritton, et al.

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15774v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15774v1)

**Summary:** Cross-frequency coupling (CFC) refers to interactions between neural oscillations at different frequencies. Extensive electrophysiological evidence of CFC has been reported in neural activity. A prominent example of CFC is phase-amplitude coupling (PAC), in which the phase of a low-frequency oscillation modulates the amplitude of a high-frequency oscillation. In this paper, a novel model of PAC is proposed. The latent (hidden) process comprises the phases of n oscillators arranged in a nested hi...

---

### 49. Reliability and stability of EEG features commonly used to predict neurodevelopmental outcomes

**Authors:** Roman Kessler, Michael A Skeide

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15354v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15354v1)

**Summary:** Features obtained from electroencephalography (EEG) need to be reliable within participants and to discriminate between participants to qualify as clinically relevant predictors of neurodevelopmental outcomes. Little is currently known about how reliability differs between commonly used experimental paradigms, such as visual evoked potentials, auditory oddball tasks, or face perception tasks. Moreover, it is unknown whether amplitude-related features obtained from classical event-related potenti...

---

### 50. Global Contraction and Relaxation in Inhibitory Noisy Integrate-and-Fire Networks

**Authors:** Dyuman Bhattacharya

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15302v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15302v1)

**Summary:** For the instantaneous nonlinear noisy leaky integrate-and-fire equation with constant diffusion, we prove global exponential relaxation at every inhibitory strength and every pair of reset and firing voltages. The initial density is a smooth compactly supported probability density below threshold. The result includes negative thresholds relative to the leakage equilibrium and places no smallness restriction on the inhibitory coupling or on the perturbation from equilibrium. Both the firing rate ...

---

## stat.ML

**50 papers**

### 1. LARVAE: Lightweight Aligned Residual Variational Autoencoders

**Authors:** Levon Papikyan, Elliot Lichtman, Awni Altabaa, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31244v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31244v1)

**Summary:** The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder a...

---

### 2. Topology of spatiotemporal trajectories

**Authors:** Katherine Benjamin, Oliver Gäfvert, Hamid Rahkooy, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31211v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31211v1)

**Summary:** Persistent homology (PH) is a tool in topological data analysis which describes the shape of data sets at multiple scales. While PH has been hugely successful, its applications have typically focused on static spatial behavior of natural systems. For real world applicability, it is often essential for data analytic tools to capture, simultaneously, dynamic and spatial behavior. Here we leverage recent theoretical developments in computational algebra and topology to implement a 3-parameter exten...

---

### 3. CLASP: Elastic Shape Clustering of Closed Curves

**Authors:** Samuel V. Singh

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31135v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31135v1)

**Summary:** We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry. Our framework features an ambient Gauss-Newton retraction onto the closure manifold, whose Gram matrix we show to be uniformly well conditioned; an FFT-based seed search whose candidate set provably contains the optimal starting point whenever its width bounds...

---

### 4. A scalable architecture for learning economic world models

**Authors:** Arnau Quera-Bofarull, Sebastian Towers, Sophia Davies, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31123v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31123v1)

**Summary:** The economy is an evolving self-organized complex adaptive system for which improvements in prediction and control would enable better public policy, business, and financial decisions. Despite this, the accuracy of macroeconomic forecasts has hardly improved in the last fifty years. While the AI revolution has led to breakthroughs in many other domains, this has not yet happened in economics. This paper discusses the challenges in applying machine learning and inference to economic phenomena and...

---

### 5. Score Learning for Riemannian Diffusion Models via Malliavin Calculus

**Authors:** Yusuke Morimoto

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30829v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30829v1)

**Summary:** Riemannian diffusion models extend Euclidean diffusion models to manifolds. This allows us to generate samples that respect the geometry and symmetries of the data. These models learn the score, defined as the logarithmic gradient of the marginal density of the forward process. Denoising score matching uses the logarithmic gradient of the transition density as a training target. However, transition densities on manifolds are generally unavailable in closed form, so these targets are difficult to...

---

### 6. A Single Label is All You Need: Density-based Label Propagation on Vision Transformer Embeddings

**Authors:** Sebastian Salwig, Till Kahlke, Jörg Lücke

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30763v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30763v1)

**Summary:** We address the task of image classification with extremely few labels by combining state-of-the-art graph-based semi-supervised learning (GSSL) with state-of-the-art self-supervised image embeddings. Concretely, we employ an ensemble approach based on a GSSL method that constructs sparse graphs for label propagation on flexible mixtures of factor analyzers. To obtain high-quality embeddings, we leverage recent self-supervised vision transformers, particularly DINOv3. Our approach combines large-...

---

### 7. Bayesian Inference for Block-Regularized Cross-Validation: Model Evaluation and Selection in Text Learning

**Authors:** Jihong Li, Yan Xue, Ruibo Wang, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30736v1)

**Summary:** Model evaluation and selection in supervised learning on text data are usually carried out by hold-out (HO) or $K$-fold cross-validation. Since annotated units attach to sentences or documents, the smallest split unit is a sentence or paragraph; random splitting readily yields inconsistent class-label distributions between the two sets, conclusions depend on a single split, reproducibility is low, and the modeling process lacks quantitative statistical inference.   This paper treats data splitti...

---

### 8. A Bias-Variance Perspective on Diffusion Models and Flow Matching

**Authors:** Riya Danait, Renyuan Xu, Rama Cont

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30701v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30701v1)

**Summary:** Diffusion models and flow matching can differ both in the velocity fields they target and in how accurately these fields are estimated from finite data. We study these differences through a bias-variance analysis of estimated velocity fields. For variance-preserving denoising score matching (VP-DSM) and independent straight-line flow matching (FM) estimators, we measure squared error relative to a common probability-flow reference after aligning each field by its own marginal path arc length, wh...

---

### 9. The information cost of depth in random ReLU networks

**Authors:** Simon Matzberger, Joscha Prochno

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30696v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30696v1)

**Summary:** We study random ReLU networks and investigate how their depth affects the accuracy with which one can recover an input from a noisy observation of the final activation vector. We assume that the biases vanish and that the Gaussian weights are known. In the infinite-width model the optimal worst-case error on a bounded symmetric star-shaped set of Euclidean radius $R$ is $\min\{R,η/a_L\}$, where $η$ is the noise level and $a_L\sim3π/(2L)$ as the depth $L$ tends to infinity. In particular, at nois...

---

### 10. Learning a Shared Beam-Pair Subset with Beamforming Gain Guarantees

**Authors:** Allahkaram Shafiei, Quan Zhou, Ming Zeng

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30613v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30613v1)

**Summary:** We study how to learn offline a small subset of transmit--receive beam pairs that can be shared across users. Our approach is motivated by the observation that, even when the optimal beam pair varies across users, the same pair can be near-optimal for many of them. Our goal is to minimize the subset size while ensuring that, for a new user, the subset contains a beam pair whose gain is within $ε$ dB of the full codebook optimum with probability at least $1-δ$. We rank beam pairs offline using hi...

---

### 11. FNUG: Factor-Neutral Update Gating for Anchored Option Hedging

**Authors:** Tenghan Zhong, Yuxuan Ouyang, Keyuan Wu

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30542v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30542v1)

**Summary:** Daily option chains contain rich cross-sectional information, but classical delta-vega hedges summarize the market through only a few local sensitivities. Neural policies can exploit the broader quote set, but unconstrained policies may overtrade and depart from classical delta-vega controls. We propose Factor-Neutral Update Gating (FNUG), which learns controlled hedge-set updates around a least-squares delta-vega hedge (LSDeltaVega) from irregular sets of observed option-chain quotes. The learn...

---

### 12. Generalized Tensor Factor Networks

**Authors:** Marco Bertolini, Djork-Arné Clevert

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30540v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30540v1)

**Summary:** Factor models explain data through a product of latent components, and with sparse factors each component selects a cluster of entries. For tensors of order $D \ge 3$, multi-dimensional clusters (polyclusters) arise from the sparse rank-one terms of a CANDECOMP/PARAFAC (CP) decomposition. Existing sparse CP methods fit point estimates under a fixed noise model and need hand-set thresholds to read out cluster members. We introduce Generalized Tensor Factor Networks (GTFNs), a class of probabilist...

---

### 13. Learning Quantum Boltzmann Machines from Certified Phase-Estimation Gibbs Samplers

**Authors:** Kourosh Mirsohi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30513v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30513v1)

**Summary:** Training a fully visible quantum Boltzmann machine (QBM) whose Hamiltonian is linear in its parameters requires Gibbs-state expectation values at each gradient step. Finite-resolution quantum phase estimation (QPE) can bias these values, so sampler design affects both learning accuracy and resource cost. We express the accepted state of a windowed QPE sampler as a Gibbs state reweighted by an energy-dependent distortion. Its logarithmic spread controls trace distance and gradient bias, yielding ...

---

### 14. BRAID: Weaving Multiple Solution Branches in Multi-Modal PDEs

**Authors:** Sawan Kumar, Souvik Chakraborty

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30443v1)

**Summary:** Multi-modal PDEs induce a mixture-like distribution over solutions, because several isolated solution branches can satisfy the same governing equations under the same physical parameters. Standard physics-informed neural solvers, neural operators, and single-branch variational posteriors often fail in this setting, collapsing to one branch and underestimating uncertainty. We introduce BRAID (Branch-aware Amortized Inducing Diffusion), to our knowledge the first purely physics-informed, data-free...

---

### 15. Consistent Hub Community Detection in Ultra-sparse Preferential-Attachment Networks

**Authors:** Yuwen Wang, Junhui Wang

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30402v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30402v1)

**Summary:** Preferential-attachment (PA) networks are prevalent in practice where new vertices preferentially link to already well-connected hub vertices, creating power-law degree distributions. They also exhibit substantial degree heterogeneity, with both prominent hub vertices and a large number of low-degree vertices, while remaining ultra-sparse with a bounded average degree. In this paper, we consider block PA networks that incorporate community structure and generate power-law degree distributions wi...

---

### 16. Post-Processing Guarantees for Classification under Linear-Fractional Performance Metrics

**Authors:** Andrea Della Vecchia

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30340v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30340v1)

**Summary:** This paper studies binary classification under generalized performance metrics, going beyond standard misclassification error. We focus on linear-fractional measures, including the F-score and Jaccard index, which are widely used in class-imbalanced settings. We first provide a unified characterization of the optimal classifier, showing that it admits a thresholding structure on the regression function. This reduces the original infinite-dimensional, non-decomposable optimization problem to the ...

---

### 17. When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation

**Authors:** Tenghan Zhong

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30107v1)

**Summary:** Selecting among models with similar performance can require many evaluations, especially when rare large losses affect their ranking. We study how evaluating models on common inputs changes the optimal rate of selection by Expected Shortfall (ES), the average loss over a fixed upper-tail fraction, and what remains achievable from independent evaluations. For $K$ candidates and one reference, we characterize model selection under synchronized evaluation on common inputs and independent evaluation...

---

### 18. Online Graph Classification with One-Bit Feedback: A Graph Convolutional Bandit Approach

**Authors:** Shuang Wu, Arash A. Amini

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30104v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30104v1)

**Summary:** We study online graph classification with one-bit feedback, where the learner observes only whether its predicted class is correct. We train a graph convolutional classifier using the selected-class Bernoulli likelihood and explore through upper confidence bound (UCB) or Thompson sampling (TS). As the graph encoder changes, the head's accumulated uncertainty can become inconsistent with the current features. Moment transport (MT) updates the joint head mean and covariance to account for this cha...

---

### 19. Reflected Fenchel-Young Conformal Calibration for Decision-Aware Contextual Robust Optimization

**Authors:** Lingjie Zhao, Hansheng Jiang, Wei Qi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30058v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30058v1)

**Summary:** Conformal prediction is commonly used to construct uncertainty sets for contextual robust optimization. However, residual-based calibration can enlarge these sets in response to prediction errors that do not affect the optimal decision, inducing unnecessary conservatism. This motivates calibrating the regret of the nominal decision directly. However, we show that, under regularity conditions, minimizing worst-case regret over the resulting regret set uniquely recovers the nominal decision, so ro...

---

### 20. Agent-Agnostic Inference

**Authors:** Luyuan Wang, Zhiqi Huang, Zijian Guo, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30056v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30056v1)

**Summary:** AI agents, particularly those powered by large language models (LLMs), are increasingly used to analyze data in scientific research. Delegating scientific investigations to AI agents introduces two fundamental challenges: systematic bias in how agents conduct and report analyses, and the difficulty of quantifying uncertainty arising from both data variation and variation in agents' analytical decisions. We introduce agent-agnostic inference, a framework for obtaining statistical guarantees that ...

---

### 21. Optimal All-Time Approximation and Width Separation in Fixed ReLU Recurrences

**Authors:** Lei Huang, Lingyou Pang, Chenglong Ye

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30035v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30035v1)

**Summary:** Given an input on the $d$-dimensional cube once, with no tolerance or time budget, one fixed recurrent ReLU layer with an affine readout can approximate a function at every integer step $t$, including intervening steps spent computing the next estimate. At sufficient fixed width, this recurrence attains the sharp smoothness-$s$ rate $(1+t)^{-s/d}$ uniformly on Hölder balls and in $L^p$ on strictly embedded Sobolev and Besov balls; within each regime, a single initialization bias encodes the targ...

---

### 22. ChronoSync: Recovering Long-Horizon Coupled Dynamics via Cross-Field Synchronization of Decoupled Diffusion Models

**Authors:** Somayajulu L. N. Dhulipala, Nicholas J. Forman, Purna Vindhya Kota, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30031v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30031v1)

**Summary:** Long-horizon prediction of coupled multiphysics PDEs is challenging even when fully coupled trajectories are available for training. We study a harder setting in which the target joint dynamics are unavailable during training and only decoupled conditional trajectories for individual physical fields are observed. We introduce ChronoSync, an inference algorithm that recovers coupled dynamics by synchronizing independently trained conditional Elucidated Rolling Diffusion Models. ChronoSync sequent...

---

### 23. Trust-Region Interior-Point Stochastic Sequential Quadratic Programming for Expectation Constrained Optimization with Heavy-Tailed Noise

**Authors:** Yuchen Fang, Sen Na, James Demmel, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.29905v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29905v1)

**Summary:** We propose a trust-region interior-point stochastic sequential quadratic programming (TR-IP-SSQP) method for solving stochastic nonlinear optimization problems with both equality and inequality expectation constraints, where the objective and constraint functions and their derivatives are not available exactly and can be accessed only through noisy stochastic samples. The trust-region framework enables the direct (unregularized) use of Hessian information, while inequality constraints are handle...

---

### 24. From Lyapunov Analysis to Algorithm Design in two-sided PL Minimax Optimization

**Authors:** Mansi Rankawat, Michael Muehlebach, Simon Lacoste-Julien, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29762v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29762v1)

**Summary:** We derive algorithms for smooth nonconvex nonconcave minimax optimization and establish linear convergence rates for problems that satisfy the two-sided Polyak-Lojasiewicz (PL) inequality. At the core of our approach is the observation that Lyapunov functions can be used not only to certify convergence a posteriori, but also to design algorithms. By replacing an idealized, intractable Lyapunov function with a computable surrogate based on gradient information, we derive TALDA (Tri-Action Lyapuno...

---

### 25. QC PRISM Atlas: Budgeted Active Mapping of Dynamical Regimes and Transition Boundaries

**Authors:** Harsh Milind Tirhekar, Chandrajit Bajaj

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29736v1)

**Summary:** Charting the phase map of a nonlinear dynamical system means finding its long-time behaviors across control parameters and locating the sharp boundaries between them. Unlike our companion paper (QC PRISM Search), which stops after one verified hit, mapping the full domain must certify broad interiors, narrow thin transitions, and bound unresolved regions. Doing so under a tight compute budget is difficult when each black-box trajectory is seen only through partial or noisy sensors. Short runs mi...

---

### 26. Optimizers through the Lens of Fixed-Point Iterations

**Authors:** Tao Jiang, Tong Yang, Yuejie Chi, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29715v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29715v1)

**Summary:** The variety of momentum used in deep learning optimizers requires a general framework to understand their effectiveness and develop more powerful schemes. We present a framework of fixed-point iterations---specifically, the inertial Krasnosel'skiĭ--Mann (iKM) iteration---and show that it subsumes many forms of momentum as special cases, including their combinations with different inner optimizers in both single- and double-loop algorithms. In addition, we derive a momentum-of-momentum (M2) optim...

---

### 27. L1-Regularized Logistic Regression and Conditional Mutual Information for Candidate Parent Selection in the K2 Algorithm

**Authors:** Mehryar Fallahnejad, Mohammad Kazemi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29687v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29687v1)

**Summary:** Learning the structure of Bayesian networks from data is a fundamental problem in machine learning and statistics. The K2 algorithm is among the most widely used structure-learning methods, but its performance strongly depends on the input node ordering. In this paper, we propose a novel approach to enhance the K2 algorithm by identifying candidate parents for each node. First, we estimate the Markov Blanket of each variable using L1-regularized logistic regression with a LASSO penalty. Next, we...

---

### 28. Selecting Weight Decay Parameters in a Single Pass

**Authors:** Camille Castera, Yann Traonmilin, Jean-François Aujol

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29615v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29615v1)

**Summary:** We propose an algorithm that selects the parameter of Tikhonov regularization, or weight decay, in a single pass of gradient descent, instead of solving the regularized problem for many values. Taking inspiration from Morozov's discrepancy principle, we fix a threshold on the sub-optimality of the loss and look for the largest regularization parameter that satisfies it, alternately updating the model and the regularization parameters. We prove linear convergence to the optimal parameter for leas...

---

### 29. Action-coordinate world models for precise control from offline data

**Authors:** Tobias Schmähling, Edgar Wolf, Tobias Windisch

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29612v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29612v1)

**Summary:** World models are trained to predict and then used to plan. Where the task demands precision, the two objectives come apart: a model that fits its observations can still leave the planner without a route to the target. We study tasks in which objects have to be placed precisely to maximize a signal, although their positions are never observed directly and a context both displaces them and distorts every movement. For them, we introduce action-coordinates, latent representations in which actions a...

---

### 30. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion

**Authors:** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29405v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29405v1)

**Summary:** Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.   This yields linear-time algo...

---

### 31. The Discrete-Continuous Choice Neural Network (DCC-NN): A Neural Network-Assisted Kuhn-Tucker Demand Model

**Authors:** José Ignacio Hernández

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29377v2) | 📄 [PDF](https://arxiv.org/pdf/2612.29377v2)

**Summary:** Kuhn-Tucker demand models, such as the multiple discrete-continuous extreme value (MDCEV) model, require the analyst to fix the baseline utility a priori, and a misspecification carries over to predicted demand, corners, elasticities and welfare. This paper proposes the discrete-continuous choice neural network (DCC-NN), which adds a neural network shared across goods to the baseline utility of the MDCEV and keeps its likelihood, error term and budget constraint, hence its corner probabilities a...

---

### 32. Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold

**Authors:** Syamantak Kumar, Purnamrita Sarkar, Kevin Tian, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29319v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29319v1)

**Summary:** Posterior sampling is a natural framework for quantifying uncertainty in Bayesian hierarchical models when latent variables cannot be reliably estimated. We study posterior sampling in Gaussian mixture models (GMMs). GMMs exhibit a particularly strong contrast between estimation and posterior sampling. Even weak clustering (recovering latent labels) is provably impossible at low signal-to-noise ratios $σ^{-1} \ll 1$, whereas posterior sampling is always information-theoretically well-defined (al...

---

### 33. Hierarchical Bayesian Calibration of Low-Fidelity Models with Physics-Informed Gaussian Process Priors

**Authors:** Michail Spitieris, Ingelin STeinsland

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29251v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29251v1)

**Summary:** Accounting for model discrepancy in Bayesian calibration can leave the physical parameters of scientific interest weakly identified from observations of a single system. We propose a hierarchical Bayesian framework in which information is shared across a population of related systems. Each individual is described by a low-fidelity physical model and a Gaussian process (GP) discrepancy, where the physical model is either evaluated directly or encoded through physics-informed GP priors. The indivi...

---

### 34. When can repeated queries dominate a single query?

**Authors:** Yuxuan Han, Zhongyuan Lyu, Xiaocong Xu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29194v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29194v1)

**Summary:** Repeatedly querying a randomized predictor and taking a majority vote is a standard way to improve test-time accuracy. When the predictor is known only to beat random guessing on average across questions, however, separate majority votes can amplify its errors and underperform a single query per question. We study binary prediction across multiple questions without outcome feedback, and ask when repeated querying is guaranteed to perform at least as well as this baseline. We show that a procedur...

---

### 35. Feature-Based Transfer Learning via Dependence-Adjusted False Negative Control

**Authors:** Xinge Jessie Jeng, Jingtian Bai

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29006v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29006v1)

**Summary:** Transfer learning improves prediction in a target domain by leveraging information from related source domains. We study a feature-based transfer framework for high-dimensional linear regression that uses only source-domain summary statistics. Source information is first used to construct a reduced predictor set through false negative control (FNC), after which the retained predictors are refitted in the target domain using ridge or ridgeless regression.   We develop a general prediction theory ...

---

### 36. UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions

**Authors:** Nicholas Waltz, Robbie Coomber, Marcus Hof, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28897v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28897v1)

**Summary:** Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content is sparse against flat backgrounds and visual changes are aperiodic and driven by actions. This limits their downstream use in multimodal LLMs that have to reason over long web recordings to understand user experience (UX). We introduce UX-JEPA, a self-supervised visual encoder trai...

---

### 37. Order-Invariant Online Learning Forces an Exponential Family

**Authors:** Thomas L. Lee, William Toner

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28764v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28764v1)

**Summary:** In machine learning, one of the main remaining challenges is how to learn sequentially. When data is exchangeable, the order in which it arrives carries no information, so an ideal online learner should reach the same state whatever the data ordering. We ask when online natural-gradient descent, a common method for online learning, has this property. Treating each update as a flow, the effect of swapping two observations is measured by a Lie bracket, and order invariance means that these bracket...

---

### 38. Maximal-update limits of neural networks: Operator representations, sample path regularity and uniform coupling bounds

**Authors:** Frederick Altrock, Steffen Dereich

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28452v2) | 📄 [PDF](https://arxiv.org/pdf/2612.28452v2)

**Summary:** We construct the infinite-width activation fields of neural networks trained under the maximal-update parametrization ($μP$) on the entire input domain, and prove a finite-width coupling that is uniform on compact input sets. The considered networks have Gaussian initialization and a fixed finite directed acyclic architecture. The joint law of the limiting activations across all inputs and training steps factors over the hidden vertices. The limiting forward fields admit a version with $C^1$ pat...

---

### 39. Controlling Generative Sampling to Reduce Early-Horizon Regret in Bandits

**Authors:** Ashutosh Soni, Peizhong Ju, Atilla Eryilmaz, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28430v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28430v1)

**Summary:** When a discrete action space is too large to enumerate within the query budget, a learned generator can propose new actions from a small collection of evaluated examples. A generator operating over the full space, however, can spend queries on poor proposals. We introduce ARC-GO (Adaptive Region Control for Generative sampling with Online feedback), a policy that decides where to generate. It compares the full space with regions around previously observed rewarding actions, scoring each region b...

---

### 40. Hilbert Sheaf Scattering Transform

**Authors:** Kartik Tandon, Claudio Battiloro

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28348v1)

**Summary:** Scattering transforms are a non-trainable convolutional architecture that exploit the multi-resolution property of wavelets to allow for far greater generality than Fourier-based transforms. We extend the theory of such transforms to the setting of cellular sheaves of Hilbert spaces. Filters are constructed as functions on the joint spectrum of a commuting pair formed by a sheaf operator, such as a sheaf Laplacian, and a stalkwise operator given by a self-adjoint sheaf endomorphism. A stalkwise ...

---

### 41. Hartigan-EM: One-Sample Profiled Updates for Expectation-Maximization

**Authors:** Amnon Balanov, Tamir Bendory, Roy R. Lederman, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28302v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28302v1)

**Summary:** The classical Expectation-Maximization (EM) algorithm alternates between fitting the latent distributions and the shared model parameter $θ$. In high dimensions, EM can stall at poor fixed points even when jointly changing one observation's responsibility vector (soft allocation) and $θ$ would improve the empirical likelihood.   Inspired by the difference between Lloyd's and Hartigan's algorithms for $k$-means, we propose Hartigan-EM (H-EM) for latent-variable models whose complete-data likeliho...

---

### 42. Finite-Sample Inference for Pass@k Differences on Fixed Language Model Benchmarks

**Authors:** Yen-hsuan Tseng

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28138v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28138v1)

**Summary:** We compare two language models on a fixed set of questions. Each model makes $R$ independent attempts per question. For every $1\le k\le R$, we give a finite-sample confidence interval for the difference in average probabilities of solving a question in $k$ attempts. Fractional weights let us use every subset of attempts without rounding $R/k$ down. The variance of a binary $k$-attempt score admits an unbiased estimate exactly when $2k\le R$. For larger $k$, we bound the effect of overlap by cou...

---

### 43. The Supervision Ladder for Tabular Foundation Models

**Authors:** Tobias Maringgele

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28081v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28081v1)

**Summary:** Simulators that generate pretraining tables for tabular foundation models can supervise with probabilities that average over hidden variables, such as latent features or the mechanism that generated the table, instead of hard labels. We organize these targets into a supervision ladder, from the hard label to the posterior predictive distribution, and show how to climb it with few samples by reusing the simulator's own draw. Because training averages gradients over many query rows, a target that ...

---

### 44. Better Than a Perfect Match? When Soft-DTW Divergences Reward Distortion

**Authors:** Yechan Cho, Jaeson Jang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28056v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28056v1)

**Summary:** Soft-DTW divergences were introduced to tolerate temporal misalignment while ensuring that exact matches receive the lowest loss. Here, we show that both the ordinary and sharp divergences can instead reward distorted predictions under the standard squared Euclidean cost. Using simple, strictly increasing signals with only ten time points each, we demonstrate two distinct failures: an exact match can be a strict local minimum yet be outperformed by a different signal, or it can be a saddle point...

---

### 45. How Deep Should We Retest? A Precision Phase Transition in Learning from Repeated Feedback

**Authors:** Zehao Lin, Erenkai Zhu, Xixuan Hao, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27957v2) | 📄 [PDF](https://arxiv.org/pdf/2612.27957v2)

**Summary:** After $n$ trials on a new task, should we try again or take a fallback with known success probability $p$? For independent tasks with rates drawn from an unknown population and conditionally i.i.d. Bernoulli trials, the law of $n+1$ outcomes identifies the optimal decision, yet learning it efficiently can require order $n$ extra trials per task. Splitting length-$n$ histories achieves regret $\varepsilon=a/\sqrt n$ relative to the population oracle at cost $O_a(\varepsilon^{-2})$ for any fixed $...

---

### 46. Sparse Factor Rotation on the Manifold of Orthogonal Matrices

**Authors:** Aramayis Dallakyan, Mohsen Pourahmadi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27856v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27856v1)

**Summary:** We extend the coordinate descent algorithm for learning orthogonal matrices in the sparse factor rotation with $L^p$ loss function. Unlike existing approaches that either relax orthogonality constraints, smooth the non-differentiable $L^p$ objective, or estimate gradients numerically, our algorithm operates directly on the rotation manifold with closed-form coordinate updates. We prove that every cluster point of the iterates is a coordinate-wise minimum under standard assumptions and demonstrat...

---

### 47. Consensus-Anchored Expansion for Noise-Resilient Re-ranking

**Authors:** Nischal Subedi, Cencheng Shen

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27849v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27849v1)

**Summary:** Dense retrievers bridge vocabulary gaps but suffer from semantic drift, ranking topically similar passages that are not actually relevant to the query. Sparse retrievers like BM25 are generally less prone to such false positives but miss paraphrases. We observe that these failure modes are complementary, with relevant passages concentrated in regions where both retrievers score highly, while single-retriever confidence proves unreliable. Building on this insight, we propose AgreRank, a re-rankin...

---

### 48. Natural Gradient Bayesian Filtering with Mixture of Gaussian Representation

**Authors:** Wenhan Cao, Haoning Wang, Zeju Sun, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27791v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27791v1)

**Summary:** In nonlinear Bayesian filtering, a finite mixture of Gaussians (MOG) can represent complex multimodal posteriors while retaining tractable Gaussian computations within each component. The natural gradient Gaussian approximation (NANO) filter offers an effective approach to nonlinear state estimation by directly optimizing the posterior mean and covariance over the single-Gaussian family. Extending this optimization framework to MOGs, however, poses two fundamental challenges. In prediction, the ...

---

### 49. Diagnosing Included Variable Bias from Mismeasured Confounders

**Authors:** Yingyao Hu, Matthew Shum

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27788v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27788v1)

**Summary:** We study regressions with a binary confounder proxied by a binary classifier prediction. Omitting the proxy leaves omitted variable bias; including it can introduce included variable bias. If the proxy error is uncorrelated with treatment and the proxy is informative, inclusion does not increase bias or change its sign. If the error is correlated with treatment, inclusion bias can have the opposite sign and be larger. We propose a test of this correlation that requires no validation data. With b...

---

### 50. Forecasting of dynamical systems with random feature maps: on numerical solvers, sampling methods and activation functions

**Authors:** Don Cheung, Pinak Mandal, Georg A. Gottwald

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27561v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27561v1)

**Summary:** Random feature maps have recently been shown to computationally efficiently learn surrogate maps for chaotic dynamical systems with forecast skills exceeding those of more complex architectures. Here we address several issues that may guide users in the implementation. First, we show that expressing the explicit least-square solution for the learnable outer weights using a singular value decomposition of the feature map achieves a remarkable increase in the forecasting horizon of over $50\%$ com...

---

