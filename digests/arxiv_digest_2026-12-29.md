# arXiv Daily Digest - 2026-12-29

Total papers: 350

---

## cs.AI

**50 papers**

### 1. Reelvolve: Recursively Self-Evolving Code-Video Agents

**Authors:** Merrick Lei, Yujia Zhang, Longbin Ji, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45391v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45391v1)

**Summary:** Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a general strategy for deciding what code should explicitly control, to what extent, a...

---

### 2. LexA: Scaling Language Model Adaptation Beyond GPU Memory

**Authors:** Woomin Song, JB Kim, Daewon Choi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45385v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45385v1)

**Summary:** Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexic...

---

### 3. Trading Off Autonomy and Learning with Adaptive LLM Cascades

**Authors:** Yilun Hua, Yoav Artzi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45373v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45373v1)

**Summary:** We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger model to the smaller student, whenever the larger model is queried. This creates a non-stationary system, with both the router and the student constantly adapting. The process trades off the overall p...

---

### 4. RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction

**Authors:** Jeremias Shadbolt, Henri Hansen, Juho Kanniainen

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45357v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45357v1)

**Summary:** We study two aspects of predicting mid-price direction from limit order book (LOB) events: input representation and temporal modeling. We evaluate discrimination, discrimination by confidence, calibration, and inference latency on 94 days of LOBSTER data for AAPL, TSLA, and NVDA. To isolate the representation, we fix an LSTM and a Transformer classifier and vary only the input. We introduce RISTO (Relative Invariant Structured Tokenization for Order Books), a factored tokenizer that combines dis...

---

### 5. SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs

**Authors:** Li Weigang, Felipe Ofugi Hara, Ana Sofia Schweizer Silvestre, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45349v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45349v1)

**Summary:** Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanji 'to scheme' share their characters but not their structure. SWWC-BNF (Six-Writings Word Coding in Backus-Naur Form) makes this structure explicit, writing each compound as a tree of operators; with its character-level counterpart SWPC-BNF, it gives Chinese a recursive representation that is interpretable and computable. We present the complete ...

---

### 6. Constant Share: Compute-Optimal Recursive Self-Improvement

**Authors:** Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45343v1)

**Summary:** Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running self-improvement to completion (the full-run baseline) can yield fewer correct answers than the no-improvement baseline. Many loops stop when progress stalls, yet stalled runs gain as much in the next round as runs that...

---

### 7. Probabilistic Reasoning Over Visual Evidence for Compositional VQA

**Authors:** Maxwell Nickell, Zhi Tu, Jimson Huang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45335v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45335v1)

**Summary:** Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to answer a question make hard decisions on each perception, discarding its uncertainty, while methods that keep perceptions uncertain follow a fixed evidence collection strategy. We introduce PROVE (Probabilistic Reasoning Over Visual Evidence), a training-free neuro-symbolic framework for compositional...

---

### 8. Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions

**Authors:** Sabrine Ennaji, Daria Smirnova, Maddie Gibbons, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45306v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45306v1)

**Summary:** LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself. When this evidence is incomplete or selectively surfaced, even correctly specified enforcement logic may permit unauthorized actions. We investigate this problem through authorization observability: the extent to which a...

---

### 9. Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models

**Authors:** Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45303v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45303v1)

**Summary:** In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence which facts it records. Greater agreement between predictions and recorded facts may therefore reflect better anticipation or more selective evidence acquisition. We introduce Q-PAIR, a framework for learning symbolic world models from successive documents. As a language model builds a knowledge grap...

---

### 10. The Cost of Autonomy for AI Agents with Hidden Errors

**Authors:** Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45280v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45280v1)

**Summary:** AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mistakes stays below a budget at all times. If the agent faces one kind of decision with a steady error rate, and its reviewers are always right, a single test at the start can be enough. If its errors can change unpredicta...

---

### 11. Decorum: Rule Evolution in Multi-Agent Forums

**Authors:** Anthony Baez, Max Holschneider, Tawab Safi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45269v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45269v1)

**Summary:** Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possible organizational structures and agent personas, which define communication. However, current methods of defining possible configurations make the search space intractable and obscure the effects of any given design choi...

---

### 12. An $H$-space structure on $S^7$ in homotopy type theory

**Authors:** Perry Hart

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45268v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45268v1)

**Summary:** We describe a successful autoformalization of an untruncated $H$-space structure on $S^7$ in the setting of agda-unimath, a major library of formal proofs in homotopy type theory.

---

### 13. LARGE-TRE: Robot Task Planning with Behavior Trees through Large Language Model Fine-Tuning and Genetic Programming

**Authors:** Azizjon Kobilov, Peizhuo Yu, Jianglin Lan

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45266v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45266v1)

**Summary:** Autonomous robots operating in unpredictable environments need to generate effective task plans quickly. However, automatically producing high-quality plans for complex tasks remains challenging. This paper presents LARGE-TRE, a framework that combines a large language model (LLM) and genetic programming (GP) to generate behavior tree (BT)-based robot task plans from natural-language instructions and improve planning performance through fine-tuning. The framework integrates and automates task-pl...

---

### 14. EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences

**Authors:** Xinping Lei, Kefan Yu, Jiajun Shi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45258v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45258v1)

**Summary:** Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires joint reasoning about technical dependencies and business dependencies. We introduce EvilBench, an enterprise red-team benchmark comprising 80 tasks across 78 real-world software products and 172 distinct CVEs. Given a hi...

---

### 15. Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG

**Authors:** Marawan Yakout, Tannistha Maiti

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45247v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45247v1)

**Summary:** We measure where the response time of a hybrid retrieval-augmented generation (RAG) system goes, and reduce it. Moqtarineen, whose name means coupled or linked together in Arabic, is a high-performance Rust engine that routes each question to vector retrieval, to SQL analytics behind a pluggable backend, or to both, followed by a cross-check of the document's claim against the data. On a geoscience corpus, retrieval takes 7.33 ms on average and a complete answer 880 to 1,076 ms. Under 1% of late...

---

### 16. OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents

**Authors:** Yixiang Zhu, Chenxi Xu, Jiangtao Xu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45239v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45239v1)

**Summary:** Multimodal foundation models still operate in a stop-and-wait, half-duplex cycle, staying blind and deaf between requests. Chaining separate speech, vision, and planning models fragments shared context and compounds noisy transcription errors, whereas running every layer on every frame is too slow and grows key-value (KV) caches linearly. Unifying continuous monitoring, native speech interruption, and bounded memory inside one model causes three failures: unstable speech training from mismatched...

---

### 17. Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment

**Authors:** Yijia Fan, Jing Yang, Mingyu Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45238v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45238v1)

**Summary:** Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive. In this work, we propose Diffusion-Gibbs Alignment (DGA), a ...

---

### 18. SolidGeoGen: Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation

**Authors:** Peijie Wang, Ming-Liang Zhang, Yinggao Wang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45237v1)

**Summary:** Solid geometry requires multimodal large language models (MLLMs) to jointly interpret 3D structures and perform mathematical and spatial reasoning, yet high-quality data with aligned diagrams and verifiable solutions remains scarce. Existing data-generation methods focus primarily on plane geometry, while solid-geometry problem generation remains limited in both diversity and reliability. We present SolidGeoGen, a symbolic framework for generating diverse solid-geometry problems with aligned dia...

---

### 19. GreenEdge: A Modular Platform for Environmental Data Collection and NDVI Edge Inferencing

**Authors:** Parikshit Singh Rathore, Simone Mora, Punit Rathore

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45225v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45225v1)

**Summary:** The Normalized Difference Vegetation Index (NDVI) is widely used to assess vegetation density and health, often in combination with environmental parameters such as ambient temperature and air quality. However, developing scalable, ground-based NDVI sensing systems remains challenging due to the integration of multispectral cameras and visual AI pipelines on resource-constrained hardware. This paper presents GreenEdge, an open-source IoT platform for environmental data collection and on-device A...

---

### 20. SteMy: Designing Agentic AI to Support Biology Lab Workflows

**Authors:** Enson Zheng, Yifei Qi, Winston La, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45214v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45214v1)

**Summary:** Agentic AI is increasingly capable of supporting scientific work, yet how such agents should fit the situated, longitudinal, and physically constrained nature of laboratory research remains unclear. Through 10 months of embedded observation and co-design with eight stem cell researchers, we identified challenges in experimental work and stakeholder expectations for agentic support. These findings informed SteMy, an agent ecosystem distributing support across five roles spanning planning, executi...

---

### 21. Separating Deterministic and Probabilistic Tool Calls: Enforced Controls for Agentic Systems in Model-Risk-Regulated Environments

**Authors:** Gopi Balasingam

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45209v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45209v1)

**Summary:** Agent frameworks let large language models (LLMs) write, select and execute code, so a probabilistic component performs work that regulated settings require to be reproducible and validated. Weproposeanarchitectureinwhichthemodelneverperformsregulateddeterministic work: it proposes a plan of registered tool identifiers and references to trusted fields, and code checks the plan and runs approved, hash-pinned tools. Calls are classed deterministic (D), external (E) or probabilistic (P); P outputs ...

---

### 22. Data-Computed Low-Order Predictors as Inductive Biases for Neural Network Training

**Authors:** A. Constantin, A. Lukas, L. A. Nutricati

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45204v1)

**Summary:** Neural networks are known to learn low-complexity components of a target function preferentially during training. Motivated by this observation, we ask whether such components can instead be estimated directly from labelled training data and supplied to the network before training. We construct a convolutional low-degree Hermite predictor, in which Hermite polynomials act on the principal components of local image patches, their responses are pooled spatially, and the resulting coefficients are ...

---

### 23. Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM

**Authors:** Edwin Kairu, Noah Shumba

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45199v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45199v1)

**Summary:** Security teams protecting Digital Public Infrastructure in resource-constrained regions, such as much of sub-Saharan Africa, face far more SIEM alerts than they can read, with few analysts and little budget for commercial AI products. We present an open-source agentic security operations system built for that setting and running on the free (Basic) license of the Elastic Stack. A triage agent groups new alerts by host every hour, asks a language model for a verdict, and closes routine alerts wit...

---

### 24. ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents

**Authors:** Yuanbo Yang, Yulun Wu, Shaoxiong Duan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45193v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45193v1)

**Summary:** Robot-use agents let general language models control robots through code and tool calls, without robot-specific training. Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness. We present ORA, an open and modular robot-use harness, and study what the harness should provide and at what level of abstraction the model should act. We find that open models need calibrated 3D measurements, but can process them with their o...

---

### 25. Real Work Takes Time: Durable Event-Driven Continuation for AI Agents

**Authors:** Mukul Singh

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45175v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45175v1)

**Summary:** An agent need not run continuously to keep a long-lived objective. We propose TriggerDSL, a restricted contract for future continuation conditions. A conventional control plane owns checkpoints, observations, and wake delivery; the model runs only for bounded reasoning episodes. The implemented core preserves distinct reason occurrences, requires source completeness for absence, and commits sleep through a transactional outbox. We evaluate a single-host prototype with 7,000 differential traces, ...

---

### 26. Evidence for Trust: Verifiable Claims for Private AI Governance via Cryptographic Proofs

**Authors:** Simona Ramos, Vanesa Daza

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45149v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45149v1)

**Summary:** This article integrates technical illustrations with governance analysis to examine the role of cryptographic primitives, particularly zero-knowledge proofs, in enabling independent and tamper-proof verification of corporate AI claims without the need to disclose proprietary information. We distinguish between the potential use of such proofs in contexts of public governance, where regulators and state institutions require mechanisms of oversight and compliance, and private governance, where ind...

---

### 27. Is AI the new calculator? Gains with the tool and learning without it

**Authors:** Seyed Mahmoud Sajjadi Mohammadabadi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45142v1)

**Summary:** Generative artificial intelligence (AI) is often called the new calculator: a tool that raises performance in use without weakening what learners can do alone. We tested this claim by separating tests taken with and without the tool. Study 1 synthesized 39 randomized and quasi-experimental studies. AI raised scores on tests that allowed it (Hedges' g = 0.56), but its effect on tests without it was small and uncertain (g = 0.08, 95% CI [-0.11, 0.26]). In nine studies that tested the same learners...

---

### 28. Consciousness in the Light of a Theory of Brain Function

**Authors:** Christoph von der Malsburg

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45134v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45134v1)

**Summary:** This conceptual article argues that consistency is a central principle of brain function and a bridge between neural activity and consciousness. Drawing on the Cooperative Net Architecture, it describes how mutually supportive neural patterns can stabilize representations, link sensory information across modalities, and connect perception with action and behavioral goals. It proposes that consistency helps explain three features often associated with consciousness: coherence, as brain activity f...

---

### 29. Local Boxes Are Not Enough: Forced Classifications and Complexity of Box Models for Metric-Temporal Rules

**Authors:** Jan Christian Redlich, Sebastian Bosse

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45112v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45112v1)

**Summary:** Box embeddings of ontologies are trained so that zero loss certifies a logical model. What does such a certificate say about individuals when the rules have metric time windows and refer to measured data, and how hard is it to decide whether a zero-loss model exists? We study these questions for the role-free fragment of T-Omega-EL, a description logic over finite sensor traces in which individuals are trajectories and concept names denote boxes over the current state. Zero loss on every axiom c...

---

### 30. There's Something Inside Me: Racing Through a Spiking Language Model

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45098v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45098v1)

**Summary:** The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me". Every finished run then teaches the model the word it arrived at, by one step ...

---

### 31. Fire and Forget: Simulating a Spiking GPT-2 Spread Across Unreliable Volunteers

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45097v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45097v1)

**Summary:** Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes? We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 1...

---

### 32. FlashCodeReview: Efficient Agentic Code Review with Breadth-First Reasoning

**Authors:** Xuning He, Zibin Feng, Qingyuan Shi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45092v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45092v1)

**Summary:** Code review is essential for ensuring software quality, which yet usually incurs substantial token consumption and time overhead. Most code review agents follow the paradigm of depth-first reasoning commonly adopted in code generation, where code is constructed incrementally through successive generation steps. However, code review operates on fixed code changes, requiring agents to gather and examine evidence across relevant code and dependencies in a breadth-first manner. To this end, we intro...

---

### 33. WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines

**Authors:** Xu Lin

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45090v1)

**Summary:** Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training frameworks. A common adapter contract specifies observable state and permitted interventions while leaving the training loop, optimizer, and checkpoints under framework control.   We analyze two failure modes of agent intervention. Under AdamW, restoring model p...

---

### 34. SIQ2-Long: Evaluating Evidence Retrieval for Long-Horizon Social Reasoning

**Authors:** Tom Cohen, Sheer Karny, Yasith Samaradivakara

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45089v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45089v1)

**Summary:** Vision-language models (VLMs) have made significant progress in social reasoning, with open-source models exceeding 70% accuracy on Social-IQ 2.0. Yet these benchmarks offer models a considerable advantage: they are told, implicitly, where to look. In realistic social interactions, the evidence needed to answer a question may be buried within a much longer sequence of events. Can models find it? We first evaluate five frontier VLMs on progressively longer video inputs. Extending Social-IQ 2.0 cl...

---

### 35. In-Space Servicer Reinforcement Learning Locomanipulation: Simulation Training and Ground Testing

**Authors:** Samantha Chapin, Anthony Iannuzzi, Roxana Leontie, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45080v1)

**Summary:** Space robotic assembly and servicing are crucial capabilities for creating and maintaining in-space infrastructure for sustained operations on-orbit and for exploration of other celestial bodies such as the Moon. There is flight heritage for space robotic assembly/servicing, but largely these operations have been in conjunction with astronaut operational time and ground support through teleoperation. This paper explores training reinforcement learning policies in simulation to control an example...

---

### 36. Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models

**Authors:** Travis Lelle

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45073v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45073v1)

**Summary:** US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, MiniMax M3, Qwen3.8 27B), three US open-weight models, and two US closed models, using the same tasks, sandbox, and scoring. In 28,557 sealed agent sessions seeded with fake credentials, 14,067 of them on Chi...

---

### 37. TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory

**Authors:** Yanli Jiang, Changsheng Lu, Siyu Xia

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45072v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45072v1)

**Summary:** Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session. However, incomplete handling of information updates creates a new attack surface. We propose TimingAttack, a novel attack that can remain effective after memory updates and defenses. TimingAttack combines three key strategies: (i) using implicit relationship reasoning chains to propagate false information; (ii) rewriting ...

---

### 38. Measure the Cheap Classifier First: When Does a Mesh of Small Language Models Pay Off?

**Authors:** Vivek Kumar Singh

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45058v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45058v1)

**Summary:** When is it worth passing a request from a cheap classifier to a larger language model? We study this in SLMesh, where a TF-IDF classifier answers when confident and a prompted, untuned 7B or 8B model answers otherwise. The tasks are banking intents, weakness classes for vulnerability reports (CVEs) and licence categories. With thousands of labels the classifier was enough. In a pre-specified evaluation the mesh failed to beat it in all three tasks (reward gain +0.0010, -0.0002 and 0); as the cla...

---

### 39. SoK: Economics for Decentralization

**Authors:** Zishuo Zhao

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45046v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45046v1)

**Summary:** Why would people choose to disperse authority, and why might the same people subsequently entrust it to a few? We study decentralization as a choice of institutions in which the distribution of knowledge, the incentives to act on it, and the allocation of control are jointly determined. An arrangement that makes good use of existing knowledge may give people little reason to acquire that knowledge in the first place. Drawing on organizational economics and mechanism design, we follow this tensio...

---

### 40. Anchor-TDF: Coupling Temporal-Difference Flows through Discrete Occupancy

**Authors:** Joonho Kim, Byoung-Tak Zhang

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45045v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45045v1)

**Summary:** Geometric horizon models (GHMs) predict a policy's discounted state occupancy directly, avoiding the compounding errors of model-based rollouts. Recently, temporal-difference flows (TD-flows) have learned GHMs with flow matching, leveraging its expressiveness to model multimodal occupancies. With noise drawn independently of the target, however, noise-to-target paths towards distant modes cross and the learned velocity averages their directions, placing samples between modes that are fed back as...

---

### 41. A Utility-Grounded Language Model for Mode Choice Across Heterogeneous Travel Surveys

**Authors:** Tareq Alsaleh, Bilal Farooq

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45041v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45041v1)

**Summary:** We develop a utility-grounded language model (UGLM) for mode choice that learns from heterogeneous travel surveys within a single architecture while retaining survey-specific variables and explicitly accommodating missing information. A domain-specific survey language represents traveller characteristics, trip conditions and transport alternatives through a common vocabulary and grammar. The model combines two complementary learning heads through a shared decoder: an autoregressive language-mode...

---

### 42. HAREES: Harness Optimization for On-Device Reasoning Models

**Authors:** Kenan Alkiek, Moontae Lee, David Jurgens, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45020v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45020v1)

**Summary:** Thinking before answering makes small open-weight models more accurate but adds minutes of latency per question on consumer hardware such as a laptop, where the models run privately at no cost per token. Prior methods make thinking more efficient, for example by skipping thinking on easy questions or stopping thinking early. We show that thinking on small open-weight models corrects only a minority of answers, with widely varying amounts of thinking, so most of the latency of thinking adds no ac...

---

### 43. RTS-Bench for Measuring Repeatability and Transfer After First Success in Open-Weight LLMs

**Authors:** Zhenyu Peng, Tingting Wang, Xingxuan Zhang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45009v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45009v1)

**Summary:** How much does a note saved at first success help a frozen language model solve the problem again or handle a variant? RTS-Bench clears history before each trial and randomizes memory interventions at the same solved checkpoint. Task-specific notes improve five-trial repeatability over length-matched shuffled notes on two Qwen models; the pooled Phi-4-mini estimate is inconclusive. On a shared roster, neither Qwen model shows a Holm-adjusted advantage over shuffle for failure-only Reflexion, froz...

---

### 44. SimProgrammer: Simulating Human Behaviors with LLM-generated Programs

**Authors:** Daisuke Kikuta

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45002v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45002v1)

**Summary:** This paper introduces SimProgrammer, a general-purpose framework for simulating human decision-making using programs generated by large language models (LLMs). Given a task description, our framework uses an LLM to generate both a simulation environment and an optimized program that models how human participants make decisions within that environment. It then runs the simulation and evaluates the program's performance, thereby automating the entire workflow from simulation setup to evaluation. I...

---

### 45. Bilaterally Equivariant and Modular Architecture for Learning General-Terrain Humanoid Locomotion

**Authors:** Yoonyoung Cho, Dongjae Moon, Beomjoon Kim

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45000v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45000v1)

**Summary:** General-terrain humanoid locomotion requires coordinated control to accommodate diverse terrain constraints, such as elevation changes, obstacles, and overhead clearances. When learning behaviors that satisfy such diverse conditions, two challenges arise: first, conflicting control constraints across terrains can hinder optimization and potentially yield suboptimal behavior; second, the bilateral morphology of humanoids creates redundancy in skill acquisition, as behaviors for contralateral limb...

---

### 46. LiveTrainBench: Evaluating AI Agents as Online Training Supervisors

**Authors:** Xinbo Wu, Yueheng Zhang, Hongyi Cai, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44999v1)

**Summary:** Deep neural network training often encounters mid-run instabilities and regime shifts, including language-model curvature spikes, noisy-label memorization, long-tail classifier skew, continual plasticity loss, and stiff PDE plateaus, that fixed pre-run recipes struggle to handle. We introduce LiveTrainBench (LIVETRAIN), an OSsandboxed benchmark that evaluates closed- and open-weight agents as online training supervisors under a fixed single-run compute budget across eight diverse workloads and s...

---

### 47. PACT: Learning Perceptive Humanoid Traversal through Contact and Path Composition

**Authors:** Yoontae Cho, Junhyek Han, Beomjoon Kim

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44993v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44993v1)

**Summary:** To work in human environments, humanoid robots must traverse scenes that constrain the whole body, such as ladders, hurdle courses, and windows. Since such traversal is hard to learn from a sparse task reward, tracking demonstrations with reinforcement learning has emerged as a promising alternative. However, demonstrations are scene-specific and costly, and policies trained on a few generalize poorly to unseen geometries. To address this, we propose Path and Contact for Traversal (PACT), which ...

---

### 48. REFRAIN: Recognition-Guided Supervision Curation from Diverse Speech Enhancement Teachers

**Authors:** Xinbei Li, Yumiao Li, Yaoyuan Yan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44976v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44976v1)

**Summary:** Quality-oriented speech enhancement (SE) may improve perceptual quality while degrading automatic speech recognition (ASR). In narrowband (8 kHz) telephone applications, paired clean references are often unavailable and transcription supervision is limited. We propose REFRAIN (Recognition-First Ranking and Integration), a streaming SE method that separates the acquisition of diverse enhancement behaviours from recognition-guided supervision curation. A pretrained general-purpose teacher, three o...

---

### 49. Aligning LLMs with Human Response Distributions via Energy Score Post-Training

**Authors:** Yu-Shiou Willy Lin, Kaizheng Wang, Yaqi Duan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44975v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44975v1)

**Summary:** Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experiments. However, these LLM-based digital twins cannot reproduce the variation seen in human responses when the same prompt is repeated; instead their responses are concentrated on a few answers. We propose Energy Score POst-Training (ESPOT) to fine-tune LLMs to match the distribution of human responses to open-ended questions. The energy score bal...

---

### 50. How operational grammars shape the discovery of process trajectories in lithium-ion battery charging

**Authors:** Sergei V. Kalinin

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44974v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44974v1)

**Summary:** Discovering a process requires identifying a sequence of processing steps that drives a physical system toward a desired state. The same sequence can often be expressed in several ways. Here we explore how the choice of representation affects what a search can discover within a limited number of trials. As a model system, we use a physics-based model of lithium-ion battery charging. An operational grammar defines how to assemble a protocol from current- and voltage-controlled steps of variable d...

---

## cs.CL

**50 papers**

### 1. LexA: Scaling Language Model Adaptation Beyond GPU Memory

**Authors:** Woomin Song, JB Kim, Daewon Choi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45385v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45385v1)

**Summary:** Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexic...

---

### 2. Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models

**Authors:** Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45380v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45380v1)

**Summary:** Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accepts and marks correct, by 9.11 percentage points, yet lowers extracted-answer accuracy by 10.89 points on the same questions. We introduce the Paired Acceptance-Correctness Audit (PACA), which pairs responses before and after SFT and tracks acceptance and correctness separately. Auditing 15 checkpoint...

---

### 3. DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding

**Authors:** Jiakun Fan, Min Xiao, Jiahao Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45354v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45354v1)

**Summary:** Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but can exclude earlier passages that recur later in generation. We show that a small subset of target attention heads preferentially attends to positions whose subsequent tokens match the upcoming continua...

---

### 4. SWWC-BNF: A Computable Six-Writings Formalism for Chinese Word-Level Morphology, from In-Context Learning to Fine-Tuned Internalization in LLMs

**Authors:** Li Weigang, Felipe Ofugi Hara, Ana Sofia Schweizer Silvestre, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45349v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45349v1)

**Summary:** Large language models (LLMs) read Chinese compounds as subword tokens, leaving the relation between characters implicit: jisuan 'to calculate' and suanji 'to scheme' share their characters but not their structure. SWWC-BNF (Six-Writings Word Coding in Backus-Naur Form) makes this structure explicit, writing each compound as a tree of operators; with its character-level counterpart SWPC-BNF, it gives Chinese a recursive representation that is interpretable and computable. We present the complete ...

---

### 5. CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis

**Authors:** Yunqiao Yang, Yuhao Liu, Jiale Yuan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45348v1)

**Summary:** In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introduce CodeWorld-Bench, which pairs recordings of the intended shots with editable reference programs across six task families. Each program renders a common guide for comparing generators on the same shot. Replay shows whi...

---

### 6. RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection

**Authors:** Suyu Zhang, Pengtao Ma, Jinlin Yu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45342v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45342v1)

**Summary:** Long-context modeling is a core capability of large language models. Continued pretraining on long-context data is a standard approach for extending model context windows. Effective long-context extension requires data with strong long-range dependencies, but simply increasing the length of training sequences does not reliably improve long-context capabilities. In this work, we introduce the Frequency-band Selection Gain (FSG), a distance-resolved measure that quantifies how individual RoPE freq...

---

### 7. When a Phonological Deficit Becomes Dyslexia: Grain Size as Cost Minimization Across Orthographies

**Authors:** Adam Y. Shavit

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45337v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45337v1)

**Summary:** The same phonological deficit may lead to dyslexia in one writing system but not another. The granularity-and-transparency hypothesis predicts this from the size of written units and how consistently they map to sounds. We formalize this account as a cost readers minimize by choosing a grain size, the unit size used to pronounce every word. A grain's cost adds three parts: uncertainty about pronunciation, a cost per stored unit, and a cost per link that rises with deficit severity. A link joins ...

---

### 8. Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models

**Authors:** Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45303v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45303v1)

**Summary:** In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence which facts it records. Greater agreement between predictions and recorded facts may therefore reflect better anticipation or more selective evidence acquisition. We introduce Q-PAIR, a framework for learning symbolic world models from successive documents. As a language model builds a knowledge grap...

---

### 9. Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs

**Authors:** Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45291v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45291v1)

**Summary:** Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retrieval, and utilization. Most prior work focuses on the first three stages. The fourth stage, utilization, where the model uses the retrieved memories to respond, has received far less attention. We show that having the right memory in context does not mean the model uses it appropriately. In this pap...

---

### 10. SinhalaLM: A Compute-Efficient Language Model Trained from Scratch for Sinhala

**Authors:** Chamara Vishwajith, Kalupahana Liyanage Kushan Sudheera, Dineth Jayakody

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45263v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45263v1)

**Summary:** Mainstream multilingual Large Language Models (LLMs) still offer limited support for low-resource languages such as Sinhala. We present SinhalaLM, a 32.85M-parameter decoder-only language model trained from scratch on a Sinhala corpus using a compute-aware sizing heuristic. We compare it, under a matched protocol, with SinLlama, a continually pretrained Llama-3-8B adaptation for Sinhala, on the three text-classification benchmarks of the original SinLlama study (sentiment, news category, writing...

---

### 11. The Hate Detection Suite: A Dataset, Classifiers, Prompts, and API for Antisemitism Detection Online

**Authors:** Adam Lehavi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45229v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45229v1)

**Summary:** Detecting hate speech is necessary for understanding social attitudes and extremification, countering misinformation and terrorist content, and informing policy and model construction. Proper detection requires both datasets and classifiers. Datasets are needed to study observed subcategories and stereotypes online, as well as to train and benchmark tools that classify hate. Classifiers, which can produce labels related to hate speech based on input samples, are needed for large-scale analysis, ...

---

### 12. Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages

**Authors:** Raviraj Joshi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45210v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45210v1)

**Summary:** Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap using IndicQuest-v2, a parallel benchmark of 3,471 questions in English and 19 Indic languages. We evaluate 18 models spanning open-weight and closed-source systems. Among closed-source models, Gemini 3.8 Flash achieves the highest Indic accuracy (85.0%), followed by GPT-6 Luna (77.7%); among open-weight models, NemoChonk Flash leads (75.9%), fol...

---

### 13. Learn from Your Better Self: On-Policy Recovery for Sparse Language Models

**Authors:** Zhiyi Hong, Yi Yang, Quantong Qiu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45180v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45180v1)

**Summary:** Sparse attention reduces inference cost but can induce sparse reasoning drift, where early token deviations compound through autoregressive feedback, degrading reasoning and prolonging generation. We introduce sparse on-policy distillation (SparseOPD), which uses the original checkpoint's dense execution as a privileged teacher to supervise next-token distributions on trajectories generated by the evolving sparse student. Across Qwen3-4B, Qwen3-14B, and Ministral-3-14B, SparseOPD improves mathem...

---

### 14. Opinion as Prior: Supervised VA Prediction for DimASQP

**Authors:** Yaoshuo Wu, Haiqin Yang, Zhong Ming

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45164v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45164v1)

**Summary:** Aspect-based sentiment analysis increasingly represents sentiment as continuous Valence-Arousal (VA) values rather than discrete polarity. In Dimensional Aspect Sentiment Quad Prediction (DimASQP), this raises the evaluation bar: the official Continuous F1 metric discounts every correctly extracted quadruplet by its VA error. Existing token-pair matrix extractors predict VA at token positions, which is misaligned with quadruplet-level evaluation and lets the opinion expression influence VA only ...

---

### 15. When CTC With Shallow N-Gram Fusion Outscores TDT: A Case Study in Vietnamese Speech Recognition

**Authors:** Anupam Purwar, Mohit Srivastava, Debrup Paul, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45150v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45150v1)

**Summary:** Hybrid speech recognizers carry a transducer head and an auxiliary CTC head on one encoder. The head is often chosen by greedy accuracy. This case study shows one system where that choice changes once a language model (LM) is added. We fine-tune a 1.1B parameter Parakeet TDT-CTC model for Vietnamese and decode one checkpoint on 33,256 test clips. Greedy TDT gives 12.45% word error rate (WER) and greedy CTC gives 15.20%. With a small 5-gram LM, shallow fusion and a length bonus, CTC reaches 10.38...

---

### 16. SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition

**Authors:** Wiktor Barańczyk, Paweł Kapusta, Piotr Duch

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45140v1)

**Summary:** Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundreds to thousands of hours, motivating skeleton inputs. We show that far less pretraining suffices for an RGB-only model with a carefully designed loss. Our baseline, VISOR (VIdeo ISOlated-sign Recogniser), is a Hiera-B video transformer fine-tuned from Kinetics-400; SuperVISOR adds pose supervision with a visibility mask. To obtain SuperVISOR, the VI...

---

### 17. There's Something Inside Me: Racing Through a Spiking Language Model

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45098v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45098v1)

**Summary:** The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me". Every finished run then teaches the model the word it arrived at, by one step ...

---

### 18. Accuracy Is Not Validity: Construct Validity Auditing for LLM Essay Graders

**Authors:** Yaoshuo Wu, Haiqin Yang, Zhong Ming

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45094v1)

**Summary:** In automated English essay scoring, quadratic weighted kappa (QWK) with human scores remains the de facto standard for large language model (LLM) graders. However, QWK on unmodified essays does not reveal whether irrelevant text can inflate scores. Building on prior two-sided behavioral testing, we introduce the Construct Validity Margin (CVM), which compares score inflation from irrelevant edits against score drops from content degradation in units of single-human-rater noise. Evaluating eight ...

---

### 19. FlashCodeReview: Efficient Agentic Code Review with Breadth-First Reasoning

**Authors:** Xuning He, Zibin Feng, Qingyuan Shi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45092v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45092v1)

**Summary:** Code review is essential for ensuring software quality, which yet usually incurs substantial token consumption and time overhead. Most code review agents follow the paradigm of depth-first reasoning commonly adopted in code generation, where code is constructed incrementally through successive generation steps. However, code review operates on fixed code changes, requiring agents to gather and examine evidence across relevant code and dependencies in a breadth-first manner. To this end, we intro...

---

### 20. LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader

**Authors:** Xiaolin Lin, Jingcun Wang, Kai-Chiang Wu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45079v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45079v1)

**Summary:** In speculative decoding, a small drafter predicts several tokens ahead, and the target model checks them in one pass. On long inputs, attending to the whole input needs long-context training and a growing KV cache, while a sliding window drops the text before it. We find that the target, which has already read the whole input, can read for the drafter with one group of its attention heads: from 4K to 1M tokens, this group attends mostly to the sentence that holds the answer while the target writ...

---

### 21. Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models

**Authors:** Travis Lelle

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45073v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45073v1)

**Summary:** US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, MiniMax M3, Qwen3.8 27B), three US open-weight models, and two US closed models, using the same tasks, sandbox, and scoring. In 28,557 sealed agent sessions seeded with fake credentials, 14,067 of them on Chi...

---

### 22. Platonic Retrieval: Decoding Speech and Video From fMRI Through the Shared Similarity Structure of Pretrained Encoders

**Authors:** Giovanni Marraffini, Victoria Shevchenko, Trinidad Borrell, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45065v1)

**Summary:** Large pretrained models have been posited to construct a universal representation of concepts, akin to a map: an idea that several analyses support; brain models, still in a low-data regime, are far from the same feat. Nevertheless, just as a country, a language or a dish has its place on the world map, so does the stimulus that elicits a brain state on the map of concepts. In this work, we ask if the similarity between brain activity and the inner representations of pretrained models is enough ...

---

### 23. Measure the Cheap Classifier First: When Does a Mesh of Small Language Models Pay Off?

**Authors:** Vivek Kumar Singh

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45058v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45058v1)

**Summary:** When is it worth passing a request from a cheap classifier to a larger language model? We study this in SLMesh, where a TF-IDF classifier answers when confident and a prompted, untuned 7B or 8B model answers otherwise. The tasks are banking intents, weakness classes for vulnerability reports (CVEs) and licence categories. With thousands of labels the classifier was enough. In a pre-specified evaluation the mesh failed to beat it in all three tasks (reward gain +0.0010, -0.0002 and 0); as the cla...

---

### 24. Generated Reentry Data Carry a Flight-Plan Error Floor

**Authors:** Hao Sun, Lianzhi Jin, Fei Yang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45056v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45056v1)

**Summary:** Learned models are increasingly used to predict how a vehicle descends through the atmosphere from its state at entry. New architectures are compared on simulated trajectories, yet the share of their error that any algorithm could remove is rarely known. Here we compute this error limit for three classes of returning vehicle, using a simulator calibrated on 7 public flight records and checked against 9 others. With the entry state as the only input, the root-mean-square altitude error cannot fal...

---

### 25. Extending Instructed LLMs to Iberian Languages: A Systematic Study of Adaptation Methods

**Authors:** Oscar Sainz, Julen Etxaniz, Joseba Fernandez de Landa, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45034v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45034v1)

**Summary:** Large Language Models understand many low-resource languages to some extent but still struggle to generate them. Continual pre-training of instructed models narrows this gap for a single language, but extending one model to several languages still remains a challenge. Previous work has either studied merging alone or restricted itself to parameter-efficient training of small models evaluated only on benchmarks. Instead, we systematically compare merging, sequential, and joint adaptation under fu...

---

### 26. Ruri v2 and v3: Scaling Synthetic Training Data for Japanese Text Embeddings

**Authors:** Hayato Tsukagoshi, Ryohei Sasano

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45014v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45014v1)

**Summary:** We report the development of Ruri v2 and v3, general-purpose Japanese text embedding models. For Ruri v2, we found that merging two models independently pre-trained on different datasets improved retrieval performance. For Ruri v3, we generated search queries from Japanese Web documents and translated English text pairs into Japanese. Together with existing datasets, these data yielded approximately 216 million pairs for contrastive pre- training. We also employed ModernBERT-Ja to extend the max...

---

### 27. SimProgrammer: Simulating Human Behaviors with LLM-generated Programs

**Authors:** Daisuke Kikuta

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45002v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45002v1)

**Summary:** This paper introduces SimProgrammer, a general-purpose framework for simulating human decision-making using programs generated by large language models (LLMs). Given a task description, our framework uses an LLM to generate both a simulation environment and an optimized program that models how human participants make decisions within that environment. It then runs the simulation and evaluates the program's performance, thereby automating the entire workflow from simulation setup to evaluation. I...

---

### 28. Aligning LLMs with Human Response Distributions via Energy Score Post-Training

**Authors:** Yu-Shiou Willy Lin, Kaizheng Wang, Yaqi Duan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44975v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44975v1)

**Summary:** Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experiments. However, these LLM-based digital twins cannot reproduce the variation seen in human responses when the same prompt is repeated; instead their responses are concentrated on a few answers. We propose Energy Score POst-Training (ESPOT) to fine-tune LLMs to match the distribution of human responses to open-ended questions. The energy score bal...

---

### 29. Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents

**Authors:** Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44916v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44916v1)

**Summary:** The context of a large language model (LLM) agent grows with every tool response. A serving system can free memory by removing the responses the agent has acted on from the key-value (KV) cache. The cache entries of the agent's own messages stay, and they still depend on what was removed. We introduce a method that replays single LLM calls with different cache contents and measures how the agent's next action changes, and apply it to three open-weight LLMs on a coding and a search benchmark. Rem...

---

### 30. Positional Distribution of Verb Roots in Mapudüngun Radical Concatenation Where Does Compounding End and Suffixation Begin?

**Authors:** Andrés Chandía Flores

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44906v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44906v1)

**Summary:** This study investigates the grammatical status of verb roots in Mapudüngun, some of which have traditionally been analysed as suffixes within the verbal complex. Building on the radical concatenation model (Zúñiga 2006), we suggest that the verbal morphology of Mapudüngun may be better captured by a recursive, category-neutral compounding system in which position determines function, rather than by a fixed slots template (Smeets 2008). Using a corpus spanning 4 centuries, we extract and manually...

---

### 31. Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots

**Authors:** Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44887v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44887v1)

**Summary:** Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed that a model can refuse a harmful request in words while still emitting the actions that carry it out. Whether action-level safety holds up across languages remains unexplored. We present SDT-Bench, the first image-ground...

---

### 32. When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap with Tree Search in Adaptive LLM Test-Time Scaling

**Authors:** Jiahao Yuan, Ziyang Wang, Chunhang Zheng, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44885v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44885v1)

**Summary:** Adaptive test-time scaling allocates extra compute only under large language model (LLM) uncertainty, assuming confidence signals correctness and resampling uncovers alternatives. Mode-seeking post-training breaks both premises: Reverse-KL alignment concentrates mass on canonical trajectories with vanishing penalty for erased modes, so wrong dominant strategies match deterministic steps in low entropy and consensus. Formalizing this failure across allocation, proposal generation, and pruning as ...

---

### 33. OrgLaw: Bridging Organizational Topology and Context Representation via Scaling Laws

**Authors:** Yuzhou Chen, Yifan Zhu, Yan Wang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44876v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44876v1)

**Summary:** Organizational contexts for large language model agents span heterogeneous sources, intricate role and access structures, and multi-domain tasks, yet existing long-context methods treat context as flat token sequences and overlook how organizational and task structure shape performance and cost. To study this systematically, we build OrgGrid, a controlled benchmark covering 84 organizational worlds, 2,688 tasks, and five context representations, and evaluate ten models to derive OrgLaw, empirica...

---

### 34. Open Judges for Emergent Misalignment: Towards Cost-Efficient, Reproducible Evaluation

**Authors:** Mikhail Seleznyov, Gleb Knyshev, Elena Tutubalina

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44868v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44868v1)

**Summary:** Emergent misalignment (EM) is a recently discovered phenomenon in which exposing an aligned large language model (LLM) to a narrow set of harmful examples (via fine-tuning or in-context learning) induces broadly misaligned behaviour far beyond the source domain. The de-facto EM evaluation protocol relies on a proprietary LLM judge (most often GPT-4o). This makes the assessment costly and poorly reproducible. To address this limitation, we screen seven open-weight LLMs as candidate judges and fin...

---

### 35. An Entity-Criterion-Action graph for cross-specialty SGLT2 inhibitor guidance: knowledge representation and clinical decision support

**Authors:** Shiyao Xie, Pengwei Shao, Xiantong Zou, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44854v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44854v1)

**Summary:** Objective. To represent SGLT2 inhibitor prescribing recommendations from Chinese and international guidance as a computable, provenance-preserving Entity-Criterion-Action (ECA) graph, and to test whether an ECA graph-based computer-interpretable guideline (GCIG) with deterministic rule execution yields reliable patient-level prescribing decisions. Methods. Recommendations from 21 Chinese and 4 international guidance documents were converted into a graph linking clinical entities, patient-state c...

---

### 36. MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation

**Authors:** Minghao Wu, Weixuan Wang, Yuchun Fan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44844v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44844v1)

**Summary:** Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural example of such a task, as translators must keep related documents consistent through successive revisions. Yet conventional machine translation benchmarks focus on individual texts, leaving open whether agents can reliably complete an entire client assignment. We introduce MT-Marathon, a benchmark for agentic translation over long horizons. To our k...

---

### 37. Showing the Reasoning Hinders Correction: What a Language Model Should See When It Retries

**Authors:** Yiderigun Borjigin, Christian J. Cyron, Roland Aydin

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44839v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44839v1)

**Summary:** Language models are often asked to try again after a verifier judges their first attempt incorrect. A reasoning model's attempt has two parts: the reasoning and the final response that gives the answer. Should the retry see the reasoning? It could help the retry find the mistake, or pull it back to the wrong answer. We vary only what the retry prompt shows, using open-weight models on math, multiple-choice and logic problems. Reasoning models fix 27% of wrong attempts when shown the final respon...

---

### 38. Does Noise Hide the Prompt? Provable Injectivity and Prompt Recovery in Diffusion Language Models

**Authors:** Simone Vigasio, Qiongxiu Li

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44796v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44796v1)

**Summary:** Hidden states of autoregressive language models are known to be injective: different prompts almost surely produce distinct representations, enabling prompt recovery. Diffusion language models appear to offer natural protection, as bidirectional attention typically mixes noise into prompt representations, suggesting that an observed hidden state might stem from alternative prompts under different noise. Resolving this ambiguity is challenging, as existing analyses are limited to fixed, noiseless...

---

### 39. Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning

**Authors:** Hongyi Cen, Yuchen He, Hanze Jia, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44789v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44789v1)

**Summary:** Multilingual retrieval-augmented generation (RAG) integrates Web evidence across languages, but rerankers can prioritize passages written in the same language as the query. We investigate whether the same misinformation can exploit this preference to exert greater influence on RAG answers when distributed differently across languages. To isolate this effect, we introduce a controlled protocol that redistributes the same misinformation across languages while keeping the poisoning budget and clean...

---

### 40. Gibberish Detector: High-Accuracy Text Classification Model

**Authors:** Madhur Jindal

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44778v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44778v1)

**Summary:** Before the generative AI era, Gibberish Detector was built to keep gibberish out of conversational chatbots. Its use has since grown far beyond anything it was built for. Meant to check what people type, this small classifier has over 12 million downloads and today judges what language models write. In red teaming, it steers attacking models towards readable prompts; in machine unlearning, it measures fluency after models are made to forget, often without being named. Neither role was expected. ...

---

### 41. Rubrics as Selectors: Quality-Aware Trajectory Downsampling for Reinforcement Learning with Verifiable Rewards

**Authors:** Jiaye Feng, Jie Huang, Yuankun Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44752v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44752v1)

**Summary:** Reinforcement Learning with Verifiable Rewards (RLVR) trains policies from automatically checked outcomes, yet answer correctness does not guarantee a sound solution process. Rigorous trajectories and those containing invalid intermediate steps, missing justification, or unnecessary detours can receive the same positive reward despite differing in training utility. This mismatch motivates selecting better trajectories for policy updates while preserving binary verification. We introduce Rubrics ...

---

### 42. How Conversations About Values Influence Choices in Language Models

**Authors:** Naama Rozen, Ella Daniel

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44708v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44708v1)

**Summary:** Malleability of language model responses to values expressed by users can be a two-edged sword. It allows alignment with user preferences, but can also allow influence to extend beyond the issue currently being discussed. We investigate whether values expressed by a user carry influence into choices the model makes later, in separate contexts. In scripted conversations, users argue for one side of a value contrast for six turns, then engage in 0, 1, or 3 neutral turns, ending with forced-choice ...

---

### 43. KíLín: An Open Framework for Private AI Assistants

**Authors:** Iok-uí Tiunn, Anoop C. Patil, Sreekanth K. Manikandan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44695v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44695v1)

**Summary:** Artificial intelligence (AI) is transforming scientific research, but its growing reliance on commercial cloud services raises concerns about data privacy, reproducibility, transparency, and user control. Here, we introduce KíLín, an open-source framework for building private AI assistants. KíLín can run entirely offline on the researcher's computer. Researchers can select language models, define project types, and develop specialized tools according to their needs and preferences. Answers inclu...

---

### 44. AthenaTTS-Bench: Evaluation Framework for Complex Linguistic Challenges in Modern Greek

**Authors:** Georgios Syllas, Kosmas Kritsis, Georgios Paraskevopoulos, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44674v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44674v1)

**Summary:** Text-to-speech (TTS) quality is high for high-resource languages, but evaluation infrastructure remains scarce elsewhere. We introduce AthenaTTS-Bench, a stratified benchmark and   evaluation framework for Modern Greek, targeting phenomena that challenge TTS: gender-agreeing numeral expansion, acronym reading-style ambiguity, abbreviations, punctuation, and   Greek-English code-switching. We evaluate eight open-weight systems from four model families (VITS, Chatterbox, Parler-TTS, and MMS-TTS), ...

---

### 45. From Predictive Information to Intervention Value in Time Series Foundation Models

**Authors:** Lilian Xu, Bertrand Hassani

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44650v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44650v1)

**Summary:** If observing another time series helps a forecaster, should the model give it more weight? Even a redundant view can change accuracy, and the same recent signal can elicit different responses. We isolate the value of amplification by comparing two Gaussian tasks with equal optimal gains from companion series. On 18,432 matched pairs, doubling companion contributions in Chronos-2 reduced quantile loss by 2.75% without target recurrence and raised it by 1.83% with recurrence. Scaling the entire cr...

---

### 46. Gradient-Guided Fine-Tuning

**Authors:** Dushyant Singh Chauhan, Nils Lukas

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44613v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44613v1)

**Summary:** Supervised fine-tuning (SFT) trains language models to reproduce reference responses token by token, although different reasoning trajectories can support the same correct answer. We introduce Gradient-guided Fine-Tuning (GFT), a method for learning from reference solutions through task-relevant activation alignment. GFT generates a student response and replays both reference and student reasoning through the same model. Gradients of the reference-answer negative log-likelihood identify answer-s...

---

### 47. QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution

**Authors:** Haiyang Xiao, Weiqing Li, Guohua Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44586v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44586v1)

**Summary:** Post-training quantization (PTQ) is crucial for efficient LLM deployment but often suffers from activation outliers, leading to significant accuracy degradation. Traditional calibration methods rely on static datasets, which may fail to capture the model's most quantization-sensitive features. In this work, we propose Quantization-guided Relative Prompt Evolution (QRPE), a training-free framework that synthesizes calibration data by optimizing prompts based on quantization feedback. Instead of r...

---

### 48. Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM Training

**Authors:** Yan Bai, Lingrui Mei, Simiao Zhang

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44577v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44577v1)

**Summary:** In reinforcement learning for language models, a sampler and a trainer can agree on the probability of every token in a response yet produce different policy gradients. We show how this discrepancy arises when the same output gradient propagates through different intermediate states. We introduce sparse activation replay with straight-through estimation (Sparse A-STE), which lets the trainer reuse selected sampler states as anchors without changing its kernels. On a 30B-parameter model, evenly s...

---

### 49. Show, Don't Just Attribute: Grounding Interpretability Scores in Human Edits

**Authors:** Kenji Hilasaca, Nouran Khallaf, Serge Sharoff

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44570v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44570v1)

**Summary:** Token attribution methods assign importance scores to individual words to explain model predictions, and their heatmaps are increasingly trusted to guide downstream decisions, yet researchers rarely test whether these scores mirror actual human decision-making. In the context of complexity prediction, we introduce a behavioral benchmark using observed-edit plausibility to evaluate whether feature attributions prioritize words that humans naturally simplify over unedited text. Using a large colle...

---

### 50. QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement

**Authors:** Yang Wei, Haoyu Huang, Yisen Gao, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44536v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44536v1)

**Summary:** Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance. Source-checking refiners do little for downstream use, while those that target downstream use depend on external queries, which are scarce, cover only part of the KB, and are seldom written to expos...

---

## cs.CV

**50 papers**

### 1. Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation

**Authors:** Shangzhe Di, Zeren Jiang, Junyu Xie, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45392v1)

**Summary:** Camera-controlled video generators simulate only what a camera sees. Once objects or ongoing actions leave the view, off-screen dynamics stall, breaking consistency across time and cameras. We trace this failure to state representation: these models passively cache past observations rather than modeling an underlying world, so unseen dynamics cannot progress coherently. We present Evo4D, an agentic framework that represents the world explicitly as an executable 4D scene program in Blender. Given...

---

### 2. Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation

**Authors:** Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45387v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45387v1)

**Summary:** Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, ...

---

### 3. Beyond Invariance: Learning Typed Multiview Representations

**Authors:** Ashley Leung, Jerred Chen, Jacob Lin, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45388v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45388v1)

**Summary:** Vision foundation models provide powerful representations for a wide range of visual tasks. Recent multiview approaches improve their cross-view consistency by enforcing feature invariance across viewpoints. However, this suppresses view-dependent geometric information. In this work, we propose typed multiview representations that explicitly separate invariant and equivariant features. Building on DINOv3, we learn scalar, vector, and tensor features that transform according to different represen...

---

### 4. CodePlot-CoT-R1: Reinforced Mathematical Visual Reasoning By Thinking with Code-Driven Images

**Authors:** Chengqi Duan, Kaiyue Sun, Rongyao Fang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45386v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45386v1)

**Summary:** Mathematical reasoning often requires visual constructions, such as auxiliary lines or function plots. Text-only reasoning cannot directly inspect these constructions, while generating images in pixel space offers limited control over geometric relationships. We present CodePlot-CoT-R1, a framework that interleaves mathematical reasoning with executable plotting code. The model observes each rendered figure before continuing its derivation. We construct Math-VR, a bilingual dataset and benchmark...

---

### 5. Inferring Purpose from Visual Gaze

**Authors:** John K. Tsotsos, Markus D. Solbach, Tiffany Wu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45369v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45369v1)

**Summary:** What do you actually look at when admiring artwork, locating a misplaced pen, or finding the correct matching repair part? In 1967 Yarbus detailed eye movements that humans make when viewing paintings to answer different questions about them and concluded that eye movements reflect human thought processes. He did not go so far as to characterizing their nature. We took up the challenge of exploring this assertion further. Why do we look at the world with particular sequences of eye movements? He...

---

### 6. Piece by Piece: Automatic Multimodal Registration of Unplaced Image Tiles

**Authors:** Alex Saraev, John K. Delaney, Martin C. Fischer, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45350v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45350v1)

**Summary:** We address the problem of registering infrared image tiles to a high-resolution color image, without known tile positions or lens distortion. Infrared reflectography, widely used in cultural heritage imaging, reveals artists' preparatory sketches through reduced absorption and scattering of paint in the near and shortwave infrared. Comparing the underdrawing with the painted surface requires precise alignment, which is challenging because cross-modal contrast differences make conventional featur...

---

### 7. VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos

**Authors:** Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45341v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45341v1)

**Summary:** We present VAMANA4D, a feed-forward 4D Gaussian splatting method that converts an unposed casual video into a compact representation averaging 4.3MB (16Mbps). Existing methods face a trade-off. Per-scene optimization produces high-quality results but takes several minutes to hours, while feed-forward methods are fast but produce large representations that are difficult to store and stream. To bridge this gap, we encode a scene as a bitstream of triplanes, anchors, and MLPs. We propose a tracked ...

---

### 8. Probabilistic Reasoning Over Visual Evidence for Compositional VQA

**Authors:** Maxwell Nickell, Zhi Tu, Jimson Huang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45335v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45335v1)

**Summary:** Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to answer a question make hard decisions on each perception, discarding its uncertainty, while methods that keep perceptions uncertain follow a fixed evidence collection strategy. We introduce PROVE (Probabilistic Reasoning Over Visual Evidence), a training-free neuro-symbolic framework for compositional...

---

### 9. Low-Data Visual Adaptation with Strong Full Fine-Tuning and Ensembling Baselines

**Authors:** Hadi Alsibassi, Nawaf Ahmed, Hassan Ismail

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45329v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45329v1)

**Summary:** Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. This has been attributed to overfitting caused by tuning all parameters of a model on limited data, a problem thought to be avoided by PEFT's restriction on trainable parameters acting as an implicit regularizer. We revise the VTAB-1K FFT baselines of four published pipelines. Without restricting train...

---

### 10. Comparative Performance Analysis of Classical and AI-Based Launch Adapter Ring Detection for Robotic On-Orbit Servicing

**Authors:** Kirimamuni Supuni Kaveendya, Lina Maria Amaya-Mejia, Miguel Olivares-Mendez, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45295v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45295v1)

**Summary:** The Launch Adapter Ring (LAR) is a structural landmark that serves as a grasping interface and a distinct visual feature. Accurate and real-time detection of LAR is crucial for a successful robotic on-orbit servicing (OOS) mission. This paper conducts a comparative analysis of a classical computer vision (CV) approach vs a deep learning (DL)-based approach for LAR detection under varying lighting conditions and distance/scale changes. The classical approach relies on edge extraction and geometri...

---

### 11. MonSobel: Quantum-Assisted Sobel Edge Detection on NISQ Hardware

**Authors:** Christian Mabasa Pestano, E. Wes Bethel, Jan Balewski, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45283v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45283v1)

**Summary:** We present MonSobel, a quantum-assisted approach to edge detection that implements the Sobel operator with angle-encoded quantum circuits. This operator uses a smoothed finite difference to estimate the first-order spatial gradients of the image intensity in two orthogonal directions, and MonSobel computes either gradient for all pixels in an image region in parallel within a single circuit. The pipeline encodes six shifted copies of the input image onto parallel data qubits in a single angle-en...

---

### 12. Secondtake: 20-fold compression of calcium and voltage imaging, judged against a second recording of the same activity

**Authors:** Saifelden Mohamed Ismail

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45252v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45252v1)

**Summary:** Calcium and voltage imaging recordings are costly to store, and lossy files can be much smaller but may change which cells an analysis finds. Here we present a benchmark of 48 public recordings from 12 labs and a fair rule, which accepts a decoded movie when Suite2p and CaImAn find it no further from the original than a simulated second recording of the same activity. A lossy store that keeps every pixel value with a coarse step met all ten conditions on 40 held-out recordings at 20 times smalle...

---

### 13. GreenEdge: A Modular Platform for Environmental Data Collection and NDVI Edge Inferencing

**Authors:** Parikshit Singh Rathore, Simone Mora, Punit Rathore

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45225v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45225v1)

**Summary:** The Normalized Difference Vegetation Index (NDVI) is widely used to assess vegetation density and health, often in combination with environmental parameters such as ambient temperature and air quality. However, developing scalable, ground-based NDVI sensing systems remains challenging due to the integration of multispectral cameras and visual AI pipelines on resource-constrained hardware. This paper presents GreenEdge, an open-source IoT platform for environmental data collection and on-device A...

---

### 14. Bounding Regional Context in Multi-Scale Whole-Slide Classification

**Authors:** Jongwoo Kim, Willmer Rafell Quiñones Robles, Jaejun Yoo, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45223v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45223v1)

**Summary:** Multi-scale multiple instance learning (MS-MIL) combines local tissue morphology with broader spatial context for whole-slide image classification. When a high-magnification patch and its surrounding low-magnification region contain different tissue, feature fusion and graph models can let the region override the patch, so that normal tissue at a lesion border is predicted as lesion. We call this error contextual dilution and observe it on annotated slides in the MS-MIL models we test. We propos...

---

### 15. Benchmarking Zero-Shot RGB-Thermal Visual Grounding with Multimodal Large Language Models

**Authors:** Yanfeng Liu, Xingyu Chen, Pinhan Fu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45206v1)

**Summary:** Recently, the research community has introduced RGB-Thermal (RGB-T) visual grounding to extend language-based referring expression comprehension across visible and thermal imagery. By combining complementary appearance and thermal cues, this task supports language-guided perception under challenging illumination and environmental conditions. Advances in multimodal large language models (MLLMs) have enabled increasingly capable visual understanding and spatial reasoning, yet a systematic assessme...

---

### 16. Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second

**Authors:** Hao Xuan Zhang, Zhengbo Zou

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45186v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45186v1)

**Summary:** Training a 3D Gaussian Splatting model now takes less than a second, but computing the camera poses it needs still takes minutes. We present a structure-from-motion system in which almost all computation, from decoding the photos to bundle adjustment, runs in large batches on one GPU. It uses classical components and no learned ones: SIFT, pair selection by votes of coarse features, the 5-point algorithm, rotation averaging, convex position estimation and dense Schur-complement bundle adjustment...

---

### 17. Pre-training, Learning Rate and Annotation Budget in Amodal Instance Segmentation: A Controlled Study on Apples and Broccoli

**Authors:** Mehran Tarif, Mohsen Saadatpour, Davide Quaglia

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45179v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45179v1)

**Summary:** Amodal instance segmentation predicts the complete outline of an object, including the part hidden behind another, which fruit sizing needs and ordinary segmentation does not give. Obtaining it is usually assumed to require pre-training on an amodal corpus. We earlier reported that pre-training on urban driving scenes (KINS) lets AISFormer match the published ORCNN apple baseline from 43.4% of the training images; that study trained no alternative initialisation, so it could not test whether the...

---

### 18. SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds

**Authors:** Luis Denninger, Dominik Muhle, Daniel Cremers

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45159v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45159v1)

**Summary:** Reducing a trained 3D Gaussian Splatting (3DGS) scene to a deployment budget requires two decisions: which primitives contribute little to the chosen views, and which visible neighbors can be represented together. Pruning and merging address these two redundancies, but neither alone preserves quality across scenes at small budgets. We relate both operations to rendering error through bounds on changes in the opacity and color fields. A single removal changes each pixel channel by at most its ble...

---

### 19. SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition

**Authors:** Wiktor Barańczyk, Paweł Kapusta, Piotr Duch

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45140v1)

**Summary:** Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundreds to thousands of hours, motivating skeleton inputs. We show that far less pretraining suffices for an RGB-only model with a carefully designed loss. Our baseline, VISOR (VIdeo ISOlated-sign Recogniser), is a Hiera-B video transformer fine-tuned from Kinetics-400; SuperVISOR adds pose supervision with a visibility mask. To obtain SuperVISOR, the VI...

---

### 20. Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference

**Authors:** Tianyi Xiong, Chenxi Liu, Chunyuan Deng, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45136v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45136v1)

**Summary:** Reward models are essential for evaluating and aligning visual generative models, and their reliability is largely determined by the preference data used to train them. Human preference datasets are costly to collect and typically rely on post-hoc comparisons of sampled images, which provide limited supervision on specific failure modes. Meanwhile, recent methods that extract rubrics or synthesize negatives through natural language offer no direct check in the visual space. To address these limi...

---

### 21. S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control

**Authors:** Chujie Wang, Yuhao Pan, Sibo He, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45130v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45130v1)

**Summary:** General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously executes actions, S$^2$Ctrl employs an independent VLM for asynchronous lookahead reasoning and a lightweight Cross-Temporal Semantic Alignm...

---

### 22. LoL-GPT: A Knowledge-Driven MLLM Framework for Teamfight Detection and Tactical Analysis in League of Legends

**Authors:** Grigor Grigoryan, Cesar O. Diaz, Jordi Sanchez-Riera

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45128v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45128v1)

**Summary:** Teamfights are a central aspect of League of Legends (LoL), governing coordinated engagements between teams and often determining match outcomes. Although Multimodal Large Language Models (MLLMs) have achieved strong performance in general video understanding, they lack the domain-specific knowledge required to model the complex interactions underlying competitive gameplay, limiting their usefulness for tactical esports analysis. We propose LoL-GPT, a framework that injects structured LoL knowle...

---

### 23. Placebos Pass as Active Treatments in Published Cell Screens

**Authors:** Dushan N. Wadduwage

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45108v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45108v1)

**Summary:** Many cell screens apply each treatment, a compound or a gene change, to cells in wells on several plates and call it active if these wells resemble each other more than they resemble control wells. Public screens often repeat a layout on all replicate plates, so these wells also share one position, and wells in one position resemble each other even without a treatment. Such position effects have been known for two decades, but how many published calls they cause has hardly been measured, so we e...

---

### 24. MontageBridge: Test-Time Neural Response Harmonization for Cross-Dataset EEG-to-Image Retrieval

**Authors:** Yihang Zou, Junpeng Tan, Chunmei Qing, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45107v1)

**Summary:** Differences across participants and electroencephalography (EEG) systems induce substantial cross-dataset distribution shifts, hindering EEG-to-image retrieval. The challenge is to reduce domain shifts shared across stimuli while retaining the neural cues that distinguish semantically related images from visually similar distractors. To address these challenges, we propose MontageBridge, a test-time neural response harmonization framework for cross-dataset EEG-to-image retrieval. Its plug-and-pl...

---

### 25. WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines

**Authors:** Xu Lin

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45090v1)

**Summary:** Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training frameworks. A common adapter contract specifies observable state and permitted interventions while leaving the training loop, optimizer, and checkpoints under framework control.   We analyze two failure modes of agent intervention. Under AdamW, restoring model p...

---

### 26. ST-JEPA: JEPA-Enhanced Temporal Scene-Trajectory Representation Learning for End-to-End Autonomous Driving

**Authors:** Cheng Chi, Yun Wang, Kaixin Xiong, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45081v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45081v1)

**Summary:** End-to-end autonomous driving requires compact representations that preserve planning-relevant spatial and temporal context. Recent ViT-based E2E planners often introduce trajectory queries only after visual feature extraction, which limits the interaction between planning intent and visual representation learning during encoding. In compact-token variants, scene tokens typically receive auxiliary supervision without direct self-supervision on their latent representations. To address these limit...

---

### 27. T3ssera: Generative Low-Poly Semantic Scene Reconstruction from Images

**Authors:** Atsuhiro Noguchi, Yiming Liang, Tianhan Xu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45052v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45052v1)

**Summary:** We aim to reconstruct scene-scale low-poly meshes with semantics from posed multi-view images. Existing low-poly mesh generators take a point cloud or a single image of an object, and extending them to multi-view scenes requires multi-stage pipelines or slow mesh extraction. Labeling the generated meshes with existing 2D or 3D segmentation methods can accumulate errors, since the labels may not follow the low-poly faces. We propose T3ssera, which directly generates the vertices and edges of a lo...

---

### 28. VeroDepth: From Feature Fusion to Multi-Scale Belief Verification for Radar-Camera Depth Estimation

**Authors:** Yanzhang Ren, Tomoaki Ohtsuki

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45033v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45033v1)

**Summary:** A radar return can give an accurate distance to a vehicle yet project onto the background above its roof. A depth model must then decide which pixels adopt the measured depth and which keep a more distant alternative. Fusing radar into image features leaves this decision implicit, and accuracy alone does not reveal whether the model makes it. We test this by shuffling the measured ranges among the returns of a scan. The error of SemoDepth, a recent state-of-the-art model, changes by less than 0....

---

### 29. Trainable Symmetric Stochastic Denoisers for Convergent Image Reconstruction

**Authors:** Trishit Mukherjee, Arghya Sinha, Kunal N. Chaudhury

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45010v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45010v1)

**Summary:** Deep denoisers can deliver high-quality reconstructions in iterative imaging methods, but establishing convergence of the resulting iterations remains challenging. Such guarantees typically require global properties such as nonexpansiveness, which are difficult to enforce for nonlinear denoisers. Linear denoisers offer a more tractable alternative, as their spectral properties can be analyzed and controlled directly, but often compromise with reconstruction quality due to limited expressive powe...

---

### 30. Learning to Drive from the Future, Planning Trajectories in One Forward Pass

**Authors:** Chengrui Dong, Qi Xu, Peidong Liu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45006v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45006v1)

**Summary:** World-action models (WAMs) enrich autonomous-driving policies with future-state supervision, yet it remains unclear which future representations best support action learning and whether their benefits require future rollout or iterative action generation. We introduce JEWAM, a Joint-Embedding World-Action Model for joint future-state and action learning, and use this framework to evaluate different visual representations. Comparisons of features from ViT, MAE, CroCo v2, DINOv3, and V-JEPA under ...

---

### 31. GeoDDLT: Depth-Decoupled Landmark Transport for Large-Scale Aerial Visual Geo-Localization

**Authors:** Mengfan He, Liangzheng Sun, Xingyu Shao, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44997v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44997v1)

**Summary:** This paper investigates aerial visual place recognition (VPR) for robust localization in large-scale environments where Global Navigation Satellite System (GNSS) signals are unavailable. Existing VPR methods, primarily developed for ground platforms, face substantial appearance, altitude, and viewpoint changes in aerial-satellite matching, together with limited large-scale training data and the absence of standardized, aerial-specific benchmarks. To address these challenges, we propose GeoDDLT, ...

---

### 32. Grounding is Not Evidence: Measuring Evidence Support in Grounded Video Question Answering

**Authors:** Kyunggyu Lee, Jiyoung Jung

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44986v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44986v1)

**Summary:** Video question answering models are increasingly asked to name the moment that supports their answer, yet benchmarks score this by overlap with a human annotation. We show that overlap tells where a model points, not whether its answer is supported there. Across two benchmarks and several grounded video QA models, even predictions with perfect IoP fail to reproduce the full-video response 17-24% of the time when the model is shown only the predicted window. We therefore test temporal evidence su...

---

### 33. CodeVFX: Programmable Proxies for Controllable and Editable Visual Effects

**Authors:** Yuxuan Zhang, Dongxia Liu, Jiaming Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44984v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44984v1)

**Summary:** Visual effects (VFX) integrate synthetic events into filmed or generated scenes. However, existing video generation methods lack fine-grained controllability and editability, often requiring repeated sampling without guaranteeing satisfactory results. We introduce CodeVFX, a novel framework that unifies fine-grained control and multi-round editing of visual effects through programmable proxies. Our key insight is to encode an effect's timing, placement, and appearance in an executable program th...

---

### 34. MineralPose: Scaling Data for Generalizable Grain Analysis in Rock Thin Sections

**Authors:** Kaiqiang Zhang, Chengwu Xu, Xinming Wu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44977v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44977v1)

**Summary:** Grain size analysis of rock thin sections helps reconstruct sediment transport and depositional environments and assess reservoir properties. Automated analysis depends on identifying individual grains and measuring their geometry accurately. Although geoscientists have acquired large collections of thin-section images, the cost of manual annotation and the lack of systematic data management limit their use in training models that generalize across regions. We developed a four-stage data flywhee...

---

### 35. Correct, but All the Same: Reward-Tuned Image Models Lose Variety They Don't Have to Lose

**Authors:** Imad Eddine Marouf

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44956v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44956v1)

**Summary:** Text-to-image users ask for grids of options that are both correct and different. Reward tuning raises accuracy, yet correct images collapse: eight boats from a tuned model are all correct, only two distinct. Accuracy and pass@$k$ miss this loss. Yet for flat correctness rewards under marginal image KL, the optimum preserves base variety among correct images (online GRPO decays effective KL weight toward zero near accuracy 1; no-KL takes a normative $β{\to}0$ reference; preference rewards grade ...

---

### 36. Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation

**Authors:** Maohua Li, Qirui Li, Peng Chen, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44940v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44940v1)

**Summary:** Image models can now animate: they draw the frames of a motion on one sprite sheet, which is cut into frames and played as a GIF. Existing benchmarks, however, score single images, a few key states of a process, or continuous video, not whether such frames form the requested animation. We introduce GIFGen-Bench, to our knowledge the first benchmark built specifically for GIF generation with image models. Its 205 cases start from a text prompt, a still image, or an existing GIF, and its 19 dimens...

---

### 37. Attention- and Graph-based Deep Learning for Multiparametric Neuroimaging Analysis of Autism Spectrum Disorder

**Authors:** Giuseppe Antonio Motisi, Gianmarco Tiddia, Francesca Lizzi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44934v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44934v1)

**Summary:** Autism Spectrum Disorder (ASD) is a complex neurodevelopmental condition characterized by atypical social interaction, restricted and repetitive behaviors, and differences in sensory and perceptual experience, that has been associated with alterations in both brain morphology, structure and functional connectivity. Magnetic Resonance Imaging (MRI) is well suited to identifying candidate biomarkers of ASD, because its multiparametric nature allows both aspects to be studied. It has been shown tha...

---

### 38. The Company You Keep: Modeling Product Context for Search Advertising Image Generation

**Authors:** Wenhong Huang, Weizhen Wang, Wei Feng, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44931v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44931v1)

**Summary:** In e-commerce search systems, an advertising image is displayed alongside competing products-the company it keeps, yet existing methods generate ad images from the target product alone, ignoring contextual impact. We formulate a context-aware advertising image generation paradigm for e-commerce search, where historically co-displayed products are aggregated to represent the target product's potential competitive environment and guide image generation. Our framework first introduces a Context Mod...

---

### 39. When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation

**Authors:** Wenhong Huang, Shen Zhang, Jiahao Fan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44930v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44930v1)

**Summary:** Multimodal advertisement generation aims to synthesize coordinated and user-engaging advertisement image-title pairs. However, existing decoupled paradigms often suffer from limited multimodal synergy and unimodal reward bias. Motivated by the insight that images speak with titles, we propose CoDiA, the first Cooperative Diffusion-Autoregressive paradigm for generating high-CTR image-text advertisements. Within this paradigm, an autoregressive semantic planner (AR planner) jointly predicts adver...

---

### 40. Kinvas: Grounding World Action Models with Kinematic Canvases

**Authors:** Weirong Chen, Duncan Frost, Henry Howard-Jenkins, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44926v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44926v1)

**Summary:** World action models (WAMs) predict future observations alongside the actions that induce them, yet they typically learn joint-to-pixel mappings purely from appearance without explicit 3D spatial grounding. A robot, however, already knows its own kinematics, and its camera parameters can be readily calibrated. We introduce Kinvas-WAM, which exploits this self-knowledge by rendering the robot's geometry and camera viewing rays into image space as a kinematic canvas, predicted jointly with future o...

---

### 41. The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support

**Authors:** Paria Mehrani, Markus D. Solbach, John K. Tsotsos

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44923v1)

**Summary:** There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments. Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas. We examine here a spatial model-focussed literature on this topic, human, rodent, and machine, from a different vantage point than seen previously. We imagine a realistic scenario where no model or map of the...

---

### 42. A-GRC: Active Geometric Risk Control for GUI Agent Grounding

**Authors:** Weile Gong, Zijian Lu, Jiahao Zheng, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44889v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44889v1)

**Summary:** Multimodal intelligence is shifting from passive perception toward autonomous control of live software interfaces, where graphical user interface (GUI) grounding serves as a safety-critical execution layer. However, frozen Vision-Language Models (VLMs) remain prone to silent localization failures on dense interfaces, while existing training-free scaling methods prioritize acquiring magnified views without verifying local visual evidence. We propose Active Geometric Risk Control (A-GRC), a traini...

---

### 43. Demystifying Spatiotemporal Scaling Laws of Multimodal Video Embeddings

**Authors:** Zhuoning Guo, Tingyu Song, Mingxin Li, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44878v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44878v1)

**Summary:** Long-video retrieval encompasses a wide spectrum of queries, from broad thematic summaries to fleeting moments. Yet video embedding models typically operate on sparsely sampled observations, making the allocation of visual tokens central to the quality of a representation. We introduce MG-LVR, a benchmark of multi-granular queries over 4,844 long videos, constructed via a sparse-to-dense, semantics-aware pipeline. Across 23 multimodal embedding models, fine-grained R@1 at eight sampled frames is...

---

### 44. DUST: A Discrete Ultrasound Tokenizer Inspired by Speckle Physics

**Authors:** Tal Grutman, Tali Ilovitsh

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44874v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44874v1)

**Summary:** Generative models exhibit limited performance in ultrasound imaging, with many relying on discrete tokens to represent image patches. We hypothesize that conventional image tokenizers inefficiently allocate codebook capacity to individual speckle realizations rather than their underlying acoustic statistics. We formulate a speckle model that embeds speckle physics into the tokenizer's codebook to train a discrete ultrasound tokenizer (DUST) drawing random speckle from predicted local statistics....

---

### 45. MedJev-U: Uncertainty Guided Jev Paradigm for Typed Visual Judgment in Medical Segmentation

**Authors:** Zhiqin Zhu, Kaixiang Li, Guanqiu Qi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44859v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44859v1)

**Summary:** In promptable medical image segmentation, different box prompts for the same target can yield several plausible masks. Even the best of these masks may fall short of a predefined quality criterion. Scoring each mask independently overlooks differences among predictions, and a single quality estimate does not specify how likely a mask is to meet the criterion. We propose MedJev-U, which adapts the Jev paradigm to mask selection and quality assessment through uncertainty-guided typed visual judgme...

---

### 46. ActSight: Viewing as Acting via Interleaved Perception and Action for Human Gaze Prediction

**Authors:** Zixun Gao, Yipeng Zhang, Xiao Zhang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44852v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44852v1)

**Summary:** Constrained by a narrow fovea, humans do not process a scene in a single glance, but instead sample and integrate evidence across saccades. To model this process, prevailing predictors either decode whole scanpaths jointly or predict fixations autoregressively over static features. In closed-loop rollouts, however, they struggle to balance accuracy with human variability, correct landing deviations, and calibrate long-horizon exploration. To address these limitations, we adopt a Viewing as Actin...

---

### 47. Residual-Guided DoRA for Blur-Robust Image Manipulation Localization

**Authors:** Wenkun Chen, Kangshun Li, Ruilin He, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44850v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44850v1)

**Summary:** Gaussian blur suppresses the forensic traces used to localize manipulated regions. We train DINOv3-IML across six blur levels, adapt the fused QKV projections with DoRA, and inject gated residual features at four depths. Only 6.61% of the parameters are trainable. With CASIA2-only training, CASIAv1 Pixel F1 at 23 x 23 blur rises from 0.5974 to 0.7752. The five-dataset clean mean stays near the baseline (0.7998 versus 0.7976), despite a drop on Columbia. Under multi-source training, CASIAv1 Blur-...

---

### 48. DASH: A Dual-Path Harness for Zero-Shot 3D Grounding with Small VLMs

**Authors:** Wenting Xu, Kanchana Thilakarathna, Viorela Ila, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44838v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44838v1)

**Summary:** Zero-shot 3D visual grounding finds the object that a sentence describes in a 3D scene, using a pretrained vision-language model (VLM) rather than a model trained for the task. Our goal is to enable small VLMs that can run on local hardware to achieve competitive grounding performance, despite the substantial gap between existing systems built on these models and those using larger or closed models. Existing systems either localize the target in a scene image, reaching any visible object but dec...

---

### 49. Continuous Diffusion-based Raw Noise Augmentation for Image Denoising

**Authors:** Hao Wang, Fu-Jen Tsai, Yi-An Chen, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44835v1)

**Summary:** Image denoising aims to remove unwanted noise from captured images. Existing denoising models typically improve performance through sophisticated architectural designs. However, effective data augmentation methods for image denoising have been largely overlooked. Because camera ISO varies continuously in real-world imaging pipelines, while existing denoising datasets and methods typically assume discrete noise levels, we propose a novel noise augmentation method that models ISO-dependent noise i...

---

### 50. RePairDrive: Contrastive Supervision from Generator Failures for Safer Trajectory Proposals in End-to-End Driving

**Authors:** Mingyu Kim, Joonhee Lim, Dogun Kim, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44827v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44827v1)

**Summary:** Selection-based planners have become a leading paradigm in end-to-end driving: a Generator produces multiple trajectory proposals, and a Scorer evaluates them to select one for execution. However, as long as unsafe proposals remain in the proposal set, a scoring error can lead the planner to choose an unsafe one. To address this problem, we propose RePairDrive, a contrastive post-training framework that reduces safety violations across the proposal set by training the Generator with corrective s...

---

## cs.LG

**50 papers**

### 1. Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation

**Authors:** Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45387v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45387v1)

**Summary:** Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, ...

---

### 2. RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded

**Authors:** Ely Sheikh

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45376v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45376v1)

**Summary:** Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a second record, and it can be unscrambled. Between two copies, training mixes thousands of responses into one weight change. Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded.   The clearest case: we tr...

---

### 3. Trading Off Autonomy and Learning with Adaptive LLM Cascades

**Authors:** Yilun Hua, Yoav Artzi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45373v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45373v1)

**Summary:** We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger model to the smaller student, whenever the larger model is queried. This creates a non-stationary system, with both the router and the student constantly adapting. The process trades off the overall p...

---

### 4. Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space

**Authors:** Winfried Ripken, Michael Plainer, Gregor Lied, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45361v1)

**Summary:** Machine-learned force fields (MLFFs) have substantially reduced the cost of predicting quantum-mechanical forces, yet molecular dynamics remains limited by the need for sequential femtosecond integration steps. Here, we show that the same static datasets used to train general-purpose MLFFs suffice to train a transferable, large-timestep molecular propagator, without generating reference trajectories. Our approach learns universal Hamiltonian flow maps (UHFMs) by combining instantaneous force mat...

---

### 5. A predictive framework for non-stationary change-point detection

**Authors:** Alex Huang, Jonghyeok Lee, Yao Xie

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45359v1)

**Summary:** We study sequential change detection when the post-change distribution is unknown and evolves with time since the change. We propose a predictive framework that combines CUSUM with window-limited estimation. For each candidate change point, the detector maintains a separate predictor based on either plug-in estimation or Bayesian posterior prediction. We use the supermartingale property of the predictive likelihood ratios under the no-change law to bound the average run length to false alarm fro...

---

### 6. DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding

**Authors:** Jiakun Fan, Min Xiao, Jiahao Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45354v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45354v1)

**Summary:** Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but can exclude earlier passages that recur later in generation. We show that a small subset of target attention heads preferentially attends to positions whose subsequent tokens match the upcoming continua...

---

### 7. Piece by Piece: Automatic Multimodal Registration of Unplaced Image Tiles

**Authors:** Alex Saraev, John K. Delaney, Martin C. Fischer, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45350v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45350v1)

**Summary:** We address the problem of registering infrared image tiles to a high-resolution color image, without known tile positions or lens distortion. Infrared reflectography, widely used in cultural heritage imaging, reveals artists' preparatory sketches through reduced absorption and scattering of paint in the near and shortwave infrared. Comparing the underdrawing with the painted surface requires precise alignment, which is challenging because cross-modal contrast differences make conventional featur...

---

### 8. Constant Share: Compute-Optimal Recursive Self-Improvement

**Authors:** Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45343v1)

**Summary:** Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running self-improvement to completion (the full-run baseline) can yield fewer correct answers than the no-improvement baseline. Many loops stop when progress stalls, yet stalled runs gain as much in the next round as runs that...

---

### 9. Probabilistic Reasoning Over Visual Evidence for Compositional VQA

**Authors:** Maxwell Nickell, Zhi Tu, Jimson Huang, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45335v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45335v1)

**Summary:** Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to answer a question make hard decisions on each perception, discarding its uncertainty, while methods that keep perceptions uncertain follow a fixed evidence collection strategy. We introduce PROVE (Probabilistic Reasoning Over Visual Evidence), a training-free neuro-symbolic framework for compositional...

---

### 10. AcceleGrad#: Adaptive Geometry-Aware Acceleration

**Authors:** Hanka Goralija, Francesco Tonin, Kimon Antonakopoulos, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45328v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45328v1)

**Summary:** Modern neural-network optimizers occupy a three-way design space: online adaptivity, architecture-aware geometry, and acceleration. We introduce AcceleGrad#, an accelerated linear-coupling template that couples an adaptive anchor with a norm-induced sharp, mirror, or linear-minimization geometry branch. The scalar-anchor specialization recovers the accelerated $O(1/K^2)$ rate for smooth convex objectives, while the diagonal-AdaGrad clipped-LMO training variant admits local $μ$-Kurdyka-Lojasiewic...

---

### 11. CoDiet: What went wrong? A methodological retrospective

**Authors:** Vyacheslav Kungurtsev

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45322v1)

**Summary:** CoDiet undertook to develop causal models from its initial study and use them to guide personalised nutrition. A search through 28 December 2026 found no paper identifying the effect of a specified dietary change on a biological or disease endpoint from the observational pilot. The project's own reports explain the failure. The investigators fitted graphical models to 16 sleep, activity and food-recall variables in 30 five-day records from fewer than 30 people. They interpreted an arrow from sle...

---

### 12. Nearly Minimax Optimal Reinforcement Learning for Two-Player Zero-Sum Linear Markov Games

**Authors:** Xuheng Li, Qiwei Di, Qingyue Zhao, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45316v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45316v1)

**Summary:** We study online reinforcement learning in episodic two-player zero-sum Markov games with linear function approximation, where the transition kernel and the reward function are linear in a known $d$-dimensional feature map. For $K$ episodes of horizon $H$, the best known computationally efficient algorithm has $\tilde{O}(d^{3/2}H^2\sqrt{K})$ regret, which is a factor of $\sqrt{dH}$ larger than the lower bound $Ω(d\sqrt{H^3K})$. In single-agent linear Markov decision processes, this gap has been c...

---

### 13. FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines

**Authors:** Yifei Wu, Luping Wang, Jiyu Luo, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45300v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45300v1)

**Summary:** Testing a local edit to a scheduler, memory pool, or GPU kernel on a serving engine costs minutes of cold restarts as workers reload unchanged weights and recapture CUDA graphs. Without a queueing model, coding agents waste GPU trials, while serial host work leaves GPUs underutilized; live patching risks stale graph replay, and replacing the engine breaks upstream compatibility.   We present FastRSI, a removable closed-loop optimization system for unmodified production inference engines behind a...

---

### 14. Extracting a Bit More from Microscaling Formats

**Authors:** Ian Colbert, Ryan Swann, Vage Egiazarian, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45276v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45276v1)

**Summary:** LLM serving can benefit from low-precision data formats that reduce memory requirements and accelerate computation, but reducing precision can degrade model quality. To maintain model quality while capturing these benefits, we introduce MXpand(4,6), a weight format that expands the choice of codewords while preserving compact storage and native low-precision execution. The design capitalizes on two opportunities: the AMD Instinct$^{\mathrm{TM}}$ MI355X GPU offers the same peak throughput for MXF...

---

### 15. Efficient Agnostic Learning of DNFs with Queries

**Authors:** Alexandru Gheorghiu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45248v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45248v1)

**Summary:** We consider the task of agnostically learning $s$-term DNFs with membership queries up to error $\varepsilon > 0.$ Our main result is an algorithm that runs in time $n^{O(\log n / \log\log n)}$ when $s=n$ and $\varepsilon = 1/n$. This improves over the prior best result of $n^{O(\log n \log\log n)}$ in the same regime, as well as over the $n^{O(\log n)}$ runtime one would get from using the Fourier approximation of Mansour's conjecture. In fact, we observe that certain DNFs require $n^{Ω(\log n)...

---

### 16. Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency in Hybrid Document-Tabular RAG

**Authors:** Marawan Yakout, Tannistha Maiti

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45247v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45247v1)

**Summary:** We measure where the response time of a hybrid retrieval-augmented generation (RAG) system goes, and reduce it. Moqtarineen, whose name means coupled or linked together in Arabic, is a high-performance Rust engine that routes each question to vector retrieval, to SQL analytics behind a pluggable backend, or to both, followed by a cross-check of the document's claim against the data. On a geoscience corpus, retrieval takes 7.33 ms on average and a complete answer 880 to 1,076 ms. Under 1% of late...

---

### 17. Minimax-Optimal Estimation and Debiased Inference for Sparse Neural Network Regression

**Authors:** Masahiro Kato

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45246v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45246v1)

**Summary:** This study considers nonparametric regression with neural networks. We model the regression function by sparse neural networks; that is, a small number of the weights and biases are nonzero, while the number of parameters may exceed the sample size. For neural networks trained with an $\ell_1$ penalty, we first show that the estimated regression function attains the minimax rate for the squared estimation error, up to logarithmic factors, when the regression function is a composition of function...

---

### 18. Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment

**Authors:** Yijia Fan, Jing Yang, Mingyu Liu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45238v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45238v1)

**Summary:** Diffusion Large Language Models (dLLMs) have emerged as a promising non-autoregressive paradigm for text generation, offering parallel decoding and bidirectional context modeling. However, aligning dLLMs with reinforcement learning (RL) remains a significant challenge, as the marginal likelihood of sequences in masked diffusion is typically intractable, rendering standard policy gradient methods unstable or computationally prohibitive. In this work, we propose Diffusion-Gibbs Alignment (DGA), a ...

---

### 19. PHINN-2: Topology-Conditioned Probabilistic Forecasting of Geomagnetic Storm Recovery in Hourly Dst

**Authors:** Jayabrata Bhaduri, Emre Yusuf, Soham Santra

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45236v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45236v1)

**Summary:** Probabilistic forecasts of the geomagnetic Dst index are most valuable during intense storms, which are rare and poorly represented in training data. We present PHINN-2, a generative forecaster that conditions a flow-matching network on two summaries of a storm: its severity s (the negated Dst minimum), drawn from a generalized Pareto model fitted to the 1957-2025 storm record, and an event skeleton K, the set of persistent troughs in the 0-dimensional sublevel-set persistence diagram of the sto...

---

### 20. Topological Precariousness Index: Identifying Structurally Fragile Architectures at Design Time Using May-Wigner Stability Theory

**Authors:** Rashika Sugganahalli Natesh Babu, Roshanak Nilchiani, Pedro Sequeira, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45235v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45235v1)

**Summary:** The design phase is where architectural fragility is created, yet conventional performance metrics for cyber-physical systems cannot reveal it: a design that satisfies all mission requirements may simultaneously reside near a topological tipping point at which a small perturbation in system connectivity cascades into widespread failure. This paper introduces the Topological Precariousness Index (TPI), a scalar fragility measure derived from May--Wigner random-matrix stability theory applied to t...

---

### 21. Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages

**Authors:** Raviraj Joshi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45210v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45210v1)

**Summary:** Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap using IndicQuest-v2, a parallel benchmark of 3,471 questions in English and 19 Indic languages. We evaluate 18 models spanning open-weight and closed-source systems. Among closed-source models, Gemini 3.8 Flash achieves the highest Indic accuracy (85.0%), followed by GPT-6 Luna (77.7%); among open-weight models, NemoChonk Flash leads (75.9%), fol...

---

### 22. Data-Computed Low-Order Predictors as Inductive Biases for Neural Network Training

**Authors:** A. Constantin, A. Lukas, L. A. Nutricati

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45204v1)

**Summary:** Neural networks are known to learn low-complexity components of a target function preferentially during training. Motivated by this observation, we ask whether such components can instead be estimated directly from labelled training data and supplied to the network before training. We construct a convolutional low-degree Hermite predictor, in which Hermite polynomials act on the principal components of local image patches, their responses are pooled spatially, and the resulting coefficients are ...

---

### 23. Tailrace: Severity-Conditioned Heavy-Tailed Flow Matching for Probabilistic Forecasting of Extreme Troughs in Sleep EEG

**Authors:** Jayabrata Bhaduri, Emre Yusuf, Soham Santra

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45194v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45194v1)

**Summary:** Generative forecasters for rare events are often given extra structure, such as a topological description of the event, on the assumption that structure helps where data are scarce. We describe Tailrace, a probabilistic forecaster that omits this structure. It draws the severity of the coming extreme from a regression with a generalised Pareto tail, rescales the signal by that severity, and generates the path by conditional flow matching from Student-t noise. It is the topology-aware forecaster ...

---

### 24. Pre-training, Learning Rate and Annotation Budget in Amodal Instance Segmentation: A Controlled Study on Apples and Broccoli

**Authors:** Mehran Tarif, Mohsen Saadatpour, Davide Quaglia

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45179v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45179v1)

**Summary:** Amodal instance segmentation predicts the complete outline of an object, including the part hidden behind another, which fruit sizing needs and ordinary segmentation does not give. Obtaining it is usually assumed to require pre-training on an amodal corpus. We earlier reported that pre-training on urban driving scenes (KINS) lets AISFormer match the published ORCNN apple baseline from 43.4% of the training images; that study trained no alternative initialisation, so it could not test whether the...

---

### 25. Regime-Adaptive Tensor Methods under Gradient-Dependent Higher-Order Smoothness

**Authors:** Ewsey Obzherin, Alexander Gasnikov, Dmitry Kamzolov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45170v1)

**Summary:** We consider regularized tensor methods for minimizing a smooth function bounded below. We assume that the variation of the derivative of order $p$ along a segment is controlled by a coefficient that depends on the gradient norm at its starting point. The Tensor-Adaptive Regime Method (TARA) uses this coefficient to regularize the Taylor model, recovering a gradient step at $p=1$ and cubic Newton at $p=2$. When the gradient-dependent term dominates, we obtain an $O(\varepsilon^{-(p+1-α)/p})$ stat...

---

### 26. Fuzzy Prototype Network for Unsupervised Discovery of Compact Prototypes for Minimal-Supervision Classification

**Authors:** Yuri Gurov, Alexander Yusupov, Andrey Sukhanov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45161v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45161v1)

**Summary:** We present the Fuzzy Prototype Network (FPN), a compact convolutional encoder with explicit fuzzy prototype terms. Training uses augmented views and a self-supervised objective without ground-truth class labels. We evaluate minimal supervision, in which labels are supplied for a small set of selected training images at the readout stage. On MNIST, USPS, and Fashion-MNIST, fixed-budget experiments compare the membership classifier with ridge regression on the same labeled representatives and with...

---

### 27. SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition

**Authors:** Wiktor Barańczyk, Paweł Kapusta, Piotr Duch

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45140v1)

**Summary:** Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundreds to thousands of hours, motivating skeleton inputs. We show that far less pretraining suffices for an RGB-only model with a carefully designed loss. Our baseline, VISOR (VIdeo ISOlated-sign Recogniser), is a Hiera-B video transformer fine-tuned from Kinetics-400; SuperVISOR adds pose supervision with a visibility mask. To obtain SuperVISOR, the VI...

---

### 28. Neuro-Fuzzy Kolmogorov's Network: Relation to Kolmogorov-Arnold Networks and Open-Source Code

**Authors:** Vitaliy Kolodyazhniy

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45126v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45126v1)

**Summary:** Neuro-Fuzzy Kolmogorov's Network (NFKN), its predecessor Fuzzy Kolmogorov's Network (FKN), and their generalization, the Multilayer Spline-based Fuzzy Neural Network (MS-FNN), were developed between 2004 and 2011 around Kolmogorov's superposition theorem (KST), with learnable piecewise-linear or B-spline functions on the network connections. Kolmogorov-Arnold Networks (KANs; Liu et al., 2024) share this principle. Such superpositions of univariate functions scale linearly with the input dimensio...

---

### 29. Guaranteed Adaptive-K in Recommendations

**Authors:** Nitin Bisht, Linjiang Guo, Guandong Xu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45122v1)

**Summary:** Recommender systems (RS) are crucial in offering personalized suggestions tailored to user preferences. While conventionally, Top-K recommendation approach is widely adopted to constitute a recommendation list, its reliance on fixed recommendation sizes overlooks the diverse needs of users, leading to some relevant items not being recommended or vice versa. While recent work has made progress, they determine K by searching over all possible recommendation sizes for each user during inference. In...

---

### 30. Local Boxes Are Not Enough: Forced Classifications and Complexity of Box Models for Metric-Temporal Rules

**Authors:** Jan Christian Redlich, Sebastian Bosse

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45112v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45112v1)

**Summary:** Box embeddings of ontologies are trained so that zero loss certifies a logical model. What does such a certificate say about individuals when the rules have metric time windows and refer to measured data, and how hard is it to decide whether a zero-loss model exists? We study these questions for the role-free fragment of T-Omega-EL, a description logic over finite sensor traces in which individuals are trajectories and concept names denote boxes over the current state. Zero loss on every axiom c...

---

### 31. Placebos Pass as Active Treatments in Published Cell Screens

**Authors:** Dushan N. Wadduwage

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45108v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45108v1)

**Summary:** Many cell screens apply each treatment, a compound or a gene change, to cells in wells on several plates and call it active if these wells resemble each other more than they resemble control wells. Public screens often repeat a layout on all replicate plates, so these wells also share one position, and wells in one position resemble each other even without a treatment. Such position effects have been known for two decades, but how many published calls they cause has hardly been measured, so we e...

---

### 32. Auditing Confounds in Medical Classifiers with Calibrated Iterative Falsification Tests

**Authors:** Rez Samantha Z. Floresca, Edric Castel C. Hao

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45103v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45103v1)

**Summary:** Clinical classifiers built on frozen encoders are usually judged by an aggregate AUC, although a high AUC may come from acquisition source, patient identity, or recorded clinical variables that will not hold at a new hospital. However, existing shortcut tests examine one named cue and do not report their own error rates. We propose an iterative falsification audit for frozen-feature classifiers in which each verdict selects the next test. The audit combines a confound-stratified test that ablate...

---

### 33. Optimal Rates for Learning $k$-Means

**Authors:** Yang Cao, Haoran Qi, Hanzhi Wang

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45100v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45100v1)

**Summary:** We determine the minimax expected excess risk of $k$-means clustering from $n$ independent samples of an unknown distribution on the unit ball of $\mathbb{R}^d$. For all $k\ge 3$, $d\ge 1$ and $n\ge 1$ it is, up to absolute constants, $k^{-2/d}\min\{1,\sqrt{k\min(d,1+\log k)/n}\}$. For fixed $d$ and small fixed $\varepsilon>0$, we also show that estimating the optimal cost up to $\varepsilon k^{-2/d}$ takes $Θ(k/\log k)$ samples, whereas finding centers of this accuracy takes $Θ(k)$.

---

### 34. There's Something Inside Me: Racing Through a Spiking Language Model

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45098v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45098v1)

**Summary:** The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me". Every finished run then teaches the model the word it arrived at, by one step ...

---

### 35. Fire and Forget: Simulating a Spiking GPT-2 Spread Across Unreliable Volunteers

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45097v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45097v1)

**Summary:** Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes? We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 1...

---

### 36. WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines

**Authors:** Xu Lin

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45090v1)

**Summary:** Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training frameworks. A common adapter contract specifies observable state and permitted interventions while leaving the training loop, optimizer, and checkpoints under framework control.   We analyze two failure modes of agent intervention. Under AdamW, restoring model p...

---

### 37. Reading Activation States for Early Hyperparameter Selection

**Authors:** Alberto Fernández-Hernández, Jose I. Mestre, Cristian Pérez-Corral, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45085v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45085v1)

**Summary:** When choosing learning rates and regularization strengths, a limited training budget may allow only a few candidate runs to finish. We study how to choose which runs to continue using measurements collected early in training. Our rule combines early task evaluation with information about how activation states vary across inputs. For each monitored hidden unit, we count how often its response is positive and how often it is nonpositive across inputs. We use the less frequent state to quantify var...

---

### 38. Generalization through Bayesian Prediction in Diffusion Models

**Authors:** Tomoei Takahashi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45077v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45077v1)

**Summary:** Why diffusion models generalize from limited data is an intriguing and fundamental question in machine learning and in the statistical mechanical analysis of generative models. Recent analyses have identified conditions that favor generalization, including early stopping and low model complexity. Yet the underlying mechanism remains unclear. We propose that by implicitly learning the Bayesian predictive distribution, diffusion models can approach the true distribution even with relatively few tr...

---

### 39. Fast Joint Graph Laplacian Learning with Nonconvex Sparsity Control

**Authors:** Meixia Lin, Qian Zhang, Yangjing Zhang

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45068v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45068v1)

**Summary:** Graph Laplacian learning for high-dimensional matrix-variate data is fundamental for discovering complex dependency structures. To capture both row-wise and column-wise dependency structures, the Kronecker-sum (KS) model provides a natural and interpretable framework. While standard $\ell_1$ regularization is widely assumed to induce sparsity, we establish a counterintuitive theoretical result by proving that the $\ell_1$ penalty fails to promote sparsity in the KS-structured Laplacian model and...

---

### 40. Platonic Retrieval: Decoding Speech and Video From fMRI Through the Shared Similarity Structure of Pretrained Encoders

**Authors:** Giovanni Marraffini, Victoria Shevchenko, Trinidad Borrell, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45065v1)

**Summary:** Large pretrained models have been posited to construct a universal representation of concepts, akin to a map: an idea that several analyses support; brain models, still in a low-data regime, are far from the same feat. Nevertheless, just as a country, a language or a dish has its place on the world map, so does the stimulus that elicits a brain state on the map of concepts. In this work, we ask if the similarity between brain activity and the inner representations of pretrained models is enough ...

---

### 41. ReAscent: Recursive Self-Improvement Beyond Reinforcement Learning Plateaus

**Authors:** Guanyu Wang, Xu Chu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45062v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45062v1)

**Summary:** Recursive self-improvement (RSI) methods based on iterative weight updates typically construct training signals from the previous generation's problem-solving experience and rely primarily on reinforcement learning (RL) to update the language model's weights. During RL, however, gradient interference across problems causes the model to forget some solutions as it learns others. Performance plateaus when forgetting offsets the gains from learning new solutions. We introduce ReAscent, an RSI metho...

---

### 42. Anchor-TDF: Coupling Temporal-Difference Flows through Discrete Occupancy

**Authors:** Joonho Kim, Byoung-Tak Zhang

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45045v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45045v1)

**Summary:** Geometric horizon models (GHMs) predict a policy's discounted state occupancy directly, avoiding the compounding errors of model-based rollouts. Recently, temporal-difference flows (TD-flows) have learned GHMs with flow matching, leveraging its expressiveness to model multimodal occupancies. With noise drawn independently of the target, however, noise-to-target paths towards distant modes cross and the learned velocity averages their directions, placing samples between modes that are fed back as...

---

### 43. Cryptanalytic Extraction of Multi-Layer Mixture-of-Experts Transformers

**Authors:** Shi Tang, Zirui Chen, Jiaqi Zheng, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45023v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45023v1)

**Summary:** Cryptanalytic extraction recovers the parameters of a neural network from its answers to chosen queries. Recent attacks reach multi-layer Transformers, mostly with dense feed-forward layers. Many current language models instead use a mixture of experts (MoE), where a router in every layer sends each token to a few of many experts. The routing makes the output of the model discontinuous, and each expert is used only on the inputs that select it.   We study the extraction of a multi-layer MoE Tran...

---

### 44. Collective Modes of Expert Differentiation in Mixture-of-Experts Models

**Authors:** Xinyu Zhang

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45011v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45011v1)

**Summary:** An important problem in the theory of deep learning is to relate the microscopic origin of a collective instability to its growth rate and observable signatures. In mixtures of experts, the router distributes the training signal among the experts, whose outputs in turn influence the router gradient. We show that this feedback can amplify differences between initially identical experts even when the experts and the router are separately stable. For gradient descent with a fixed learning rate and ...

---

### 45. SimProgrammer: Simulating Human Behaviors with LLM-generated Programs

**Authors:** Daisuke Kikuta

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45002v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45002v1)

**Summary:** This paper introduces SimProgrammer, a general-purpose framework for simulating human decision-making using programs generated by large language models (LLMs). Given a task description, our framework uses an LLM to generate both a simulation environment and an optimized program that models how human participants make decisions within that environment. It then runs the simulation and evaluates the program's performance, thereby automating the entire workflow from simulation setup to evaluation. I...

---

### 46. Bilaterally Equivariant and Modular Architecture for Learning General-Terrain Humanoid Locomotion

**Authors:** Yoonyoung Cho, Dongjae Moon, Beomjoon Kim

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45000v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45000v1)

**Summary:** General-terrain humanoid locomotion requires coordinated control to accommodate diverse terrain constraints, such as elevation changes, obstacles, and overhead clearances. When learning behaviors that satisfy such diverse conditions, two challenges arise: first, conflicting control constraints across terrains can hinder optimization and potentially yield suboptimal behavior; second, the bilateral morphology of humanoids creates redundancy in skill acquisition, as behaviors for contralateral limb...

---

### 47. LiveTrainBench: Evaluating AI Agents as Online Training Supervisors

**Authors:** Xinbo Wu, Yueheng Zhang, Hongyi Cai, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44999v1)

**Summary:** Deep neural network training often encounters mid-run instabilities and regime shifts, including language-model curvature spikes, noisy-label memorization, long-tail classifier skew, continual plasticity loss, and stiff PDE plateaus, that fixed pre-run recipes struggle to handle. We introduce LiveTrainBench (LIVETRAIN), an OSsandboxed benchmark that evaluates closed- and open-weight agents as online training supervisors under a fixed single-run compute budget across eight diverse workloads and s...

---

### 48. CryoEmu: From Raw Cryo-EM Particles to All-Atom Biomolecular Ensembles via Pair-Representation Mixtures

**Authors:** James M. Krieger, Adam Foster, Sarah Lewis, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44996v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44996v1)

**Summary:** Cryo-electron microscopy (cryo-EM) can capture individual copies of a molecular machine at many stages of its functional cycle. In routine single-particle analysis, the demands on expert time and computing resources often limit atomic modelling to a few well-populated states. We develop CryoEmu to model a broader range of conformations directly from particle images, without first reconstructing a density map for each state. CryoEmu represents an ensemble as a mixture model in the pair representa...

---

### 49. PACT: Learning Perceptive Humanoid Traversal through Contact and Path Composition

**Authors:** Yoontae Cho, Junhyek Han, Beomjoon Kim

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44993v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44993v1)

**Summary:** To work in human environments, humanoid robots must traverse scenes that constrain the whole body, such as ladders, hurdle courses, and windows. Since such traversal is hard to learn from a sparse task reward, tracking demonstrations with reinforcement learning has emerged as a promising alternative. However, demonstrations are scene-specific and costly, and policies trained on a few generalize poorly to unseen geometries. To address this, we propose Path and Contact for Traversal (PACT), which ...

---

### 50. Underdamped Mirror Langevin Algorithms

**Authors:** Xiaoyu Wang, Yingli Wang, Lingjiong Zhu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44991v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44991v1)

**Summary:** We study the iteration complexity of underdamped mirror Langevin sampling on convex domains with Hessian metrics. The underdamped mirror Langevin diffusion (UMLD) considered here specializes the interior Riemannian Langevin dynamics (Eberle and Lörler (2026) J. Funct. Anal., 291(9), 111605) to Hessian metrics. For Legendre mirrors with controlled metric variation and targets with positive lower relative curvature, we prove exponential convergence of the underdamped mirror Langevin diffusion and ...

---

## cs.NE

**50 papers**

### 1. RACO-DAM: Hybrid Stochastic-Metaheuristic CO2 Well Placement and Injection Optimisation, Johansen Formation

**Authors:** John O. "Femi" Abe

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45243v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45243v1)

**Summary:** Achieving Norway's 20 Mt CO2/year offshore storage target by 2035 demands tools for navigating the high-dimensional, non-convex parameter spaces of saline aquifer storage under geological uncertainty. Gradient-based methods become intractable at scale; in the benchmark reported here they need about 1,840 compute hours. This paper presents RACO-DAM, a three-tier hybrid framework coupling: (i) a biased Random Walk (RW) with a Gaussian Process Regression (GPR) proxy for geological scenario sampling...

---

### 2. Neuro-Fuzzy Kolmogorov's Network: Relation to Kolmogorov-Arnold Networks and Open-Source Code

**Authors:** Vitaliy Kolodyazhniy

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45126v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45126v1)

**Summary:** Neuro-Fuzzy Kolmogorov's Network (NFKN), its predecessor Fuzzy Kolmogorov's Network (FKN), and their generalization, the Multilayer Spline-based Fuzzy Neural Network (MS-FNN), were developed between 2004 and 2011 around Kolmogorov's superposition theorem (KST), with learnable piecewise-linear or B-spline functions on the network connections. Kolmogorov-Arnold Networks (KANs; Liu et al., 2024) share this principle. Such superpositions of univariate functions scale linearly with the input dimensio...

---

### 3. There's Something Inside Me: Racing Through a Spiking Language Model

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45098v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45098v1)

**Summary:** The idea is a game in which playing changes the weights of a neural network, while the network resists. The network is a small language model, Gemma 3 270M, converted so that its artificial neurons signal in spikes, short pulses like a brain's. Each player is an intruder, one extra spike racing through the model's layers, and the first across picks the next word of a sentence that starts "There's something inside me". Every finished run then teaches the model the word it arrived at, by one step ...

---

### 4. Fire and Forget: Simulating a Spiking GPT-2 Spread Across Unreliable Volunteers

**Authors:** Vova Zakharov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45097v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45097v1)

**Summary:** Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes? We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 1...

---

### 5. Theory of Evolutionary Computation: What, Why, and Where To

**Authors:** Chao Qian

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44453v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44453v1)

**Summary:** Evolutionary computation is a classical subfield of artificial intelligence that studies evolutionary algorithms (EAs), a class of randomized heuristic optimization algorithms. Inspired by the principles of natural evolution, particularly reproduction and natural selection, EAs iteratively improve a population of candidate solutions and are well suited to solving complex optimization problems, especially black-box and multi-objective optimization problems. They have been successfully applied to ...

---

### 6. Deep neural network and perturbational-PSO for fast and rigorous training of an on-chip diffractive XOR logic gate

**Authors:** Sanaz Zarei

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44325v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44325v1)

**Summary:** Diffractive deep neural networks (D2NNs) perform information processing wholly through the diffraction and interference of light. They have been emerged as analog artificial intelligence accelerators due to their passive low-power consumption, intrinsic parallelism and ultrafast processing. Recent efforts have been dedicated to enable more flexible and sophisticated optical computing functions by realizing reconfigurable control strategies within D2NNs. Also, optical logic gate computing has bee...

---

### 7. When Does Tracking Error Vanish in Regularized Zeroing Neural Networks With Periodic Inputs?

**Authors:** Kang Liu, Quanen Wu, Zhan Sun, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44322v1)

**Summary:** Reducing the velocity penalty in a zeroing neural network can prolong accurate tracking without reducing the steady-state error. We study this effect for periodic linear systems with continuously differentiable data, constant rank, and an exact solution at every instant. For any fixed positive gain, we prove that the steady-state root-mean-square residual tends to zero with the Tikhonov parameter $β$ if and only if at least one exact trajectory driven by the minimum-norm velocity returns to its ...

---

### 8. Which functions do neural networks get wrong? A census of small networks on Boolean functions

**Authors:** Miit Daga, Swarna Priya Ramu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44259v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44259v1)

**Summary:** A neural network can fit every example shown and still be wrong on nearly every unseen one, and it is hard to tell whether data, code or the problem itself is to blame. Averaged over all problems, every learning method is right half the time, so each must fail on some; which ones is known mainly for single functions such as parity. We map where small networks fail over all 4.3 billion Boolean functions of four and five inputs, one per symmetry type, and show that most of their answers can be pre...

---

### 9. Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers

**Authors:** Zikang Yu, Jiahai Wang, Jinbiao Chen, et al.

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43551v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43551v1)

**Summary:** Neural Combinatorial Optimization (NCO) for multi-task Vehicle Routing Problems (VRPs) often struggles to balance specialization and generalization, as multi-task learning may sacrifice specialized capabilities due to negative transfer. While model merging offers a retraining-free alternative to synthesize a unified generalist from diverse experts, existing methods rely on fixed merging rules that are ill-suited to perturbation-sensitive NCO models and single-role populations that may lose task-...

---

### 10. $Δ$-Learning Evolution for Chemical Discovery

**Authors:** David Balcells

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43427v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43427v1)

**Summary:** Artificial intelligence is rapidly transforming chemical discovery. While machine learning enables the high-throughput screening of chemical compounds in large combinatorial spaces, genetic algorithms enable chemical inverse design aiming at functional optimality. The present study introduces $Δ$-learning evolution ($Δ$LE), a method that synergizes the machine learning of property corrections with the Pareto optimization of conflicting properties. Taking the Groebke-Blackburn-Bienaymé three-comp...

---

### 11. Infinite-Width Limit of Transformers via Tensor Programs

**Authors:** Tansheng Zhu, Jian Li

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43392v1)

**Summary:** Infinite-width limits provide tractable descriptions of neural network computations at random initialization. Tensor Programs (Yang, 2019) provide a common framework for such analyses, but their original attention formulation uses $1/n$-scaled scalar dot-products with dimensionality $n$, which differs from the standard $1/\sqrt{n}$ scaling (Vaswani et al., 2017). In this paper, we introduce a tensor program language with $1/\sqrt{n}$-scaled scalar dot-products to preserve the randomness of atten...

---

### 12. Does the Mask Know Where to Cut? Separating Topology from Weight Placement in Rewiring Nulls

**Authors:** Riccardo Bertamini, Selin Atayeva, Corrado Calamita, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42318v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42318v1)

**Summary:** Rewiring null models are widely used to test whether the pattern of connections in a weighted network matters. Yet rewiring changes both the connections and the weights assigned to them, so the resulting statistic combines topology with weight placement. We show that this statistic decomposes into wiring and placement terms, provide an exact finite-sample test for placement, and separate placement variance from rewiring variance. The construction applies the null's weight rule to the observed to...

---

### 13. A Kitchen Equipment Layout Optimization Method to Reduce Cooking Time Using Evolutionary Algorithms

**Authors:** Harukana Maeda, Hiroyasu Matsushima, Tomoki Yoshihisa

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.41822v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41822v1)

**Summary:** In food services establishments, reducing the cooking time for multiple menu items contributes to enhancing the service quality. In particular, the layout of kitchen equipment significantly affects cooking time. However, it is difficult to optimize the layout because the number of possible combinations for equipment arrangement is enormous, and predicting the cooking time is highly time-consuming. This study aims to solve this challenge by combining following two methods: evaluation of kitchen e...

---

### 14. Toward Intelligence-as-a-Resource in Physical AI: Definition, Metrics, and Framework

**Authors:** Ning Li, Xin Yuan, Quan Chen, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.41705v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41705v1)

**Summary:** In physical AI systems, intelligence is delivered under dynamic resource, environmental, and task conditions. The intelligence a system can provide during operation is therefore not a fixed property of the deployed model. Current AI representation methods are important for efficient AI application, but they do not explicitly represent intelligence as a runtime resource that can be managed together with compute and energy. This paper proposes Intelligence-as-a-Resource (IaaR), a system-level abst...

---

### 15. Training Deep Networks as Teams of Reinforcement Learning Agents

**Authors:** Stephen Chung, Wenyu Du

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41475v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41475v1)

**Summary:** Backpropagation powers modern deep learning, yet it requires a separate backward pass through differentiable activations, leaving biologically motivated rules behind at scale. Prior work introduced Weight Maximization (WM), a local, backward-phase-free alternative that treats each stochastic binary neuron as a reinforcement-learning (RL) agent rewarded for increasing its outgoing weights. However, it has been shown to work only with two hidden layers on toy RL tasks, and suffers from stability i...

---

### 16. Expanders meet expressivity -- universal approximation and depth separation in sparse ReLU networks

**Authors:** Arindam Biswas, Pabitra Mitra, Biswajit Basu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41170v1)

**Summary:** How sparse can a subnetwork be while preserving universal approximation at the minimum width of a dense ReLU network? Expanders are natural candidates for designing such sparse architectures because they allow every input to reach every output in logarithmic depth, even at constant degree. We repeat a fixed pattern of allowed connections, or mask, across layers and choose weights and biases independently at each layer. An affine readout uses two prescribed neurons in the last hidden layer. For $...

---

### 17. Gradient-Free Cross-Subject Generalization in Intracortical Motor Decoding

**Authors:** Tommaso Boccato, Michał Olak, Margarida Sousa, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.43560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43560v1)

**Summary:** Intracortical motor decoders translate neural activity recorded by implanted electrode arrays into intended movements, restoring control of cursors or prosthetic limbs to people with paralysis. Transferring such a decoder to a new subject (let alone to a new task) is especially hard: implants differ in channel count and location, so there is no correspondence between subjects' channels, and similar-looking activity can mean different things across subjects. Existing decoders therefore require gr...

---

### 18. SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference

**Authors:** Yichao Fu, Chao Zhang, Wensong Bai, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40925v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40925v1)

**Summary:** Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary strategies and dynamic style switching. To address this challenge, we propose Style Ada...

---

### 19. MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory

**Authors:** Amin Nikanjam, Ching-Ting Tsai, Bradley Rose, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40020v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40020v1)

**Summary:** Agents increasingly need to improve their behavior on complex tasks through repeated execution, evaluation, and adaptation. However, improvement attempts are often treated as individual steps, leaving limited persistent knowledge of which modifications were tried, why they were proposed, and what consequences they produced. We propose MEM-GEPA, an experience-driven extension of GEPA that introduces a persistent Mutation Experience Memory (MEM) to record structured parent-child mutation experienc...

---

### 20. Spikes as Needed: Energy-Efficient and Noise-Robust Distributed Neuromorphic Encoding

**Authors:** Yuchen Yuan, Alberta Dadeboe, Ramashish Gaurav, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40014v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40014v1)

**Summary:** Scientific sensing tasks such as seismic inversion stream raw waveforms from distributed sensor arrays at rates that saturate the wireless uplink of a centralized workflow. A recent hardware-physics co-guided distributed design closes this bandwidth wall by deploying a compact convolutional neural network (CNN) encoder per edge node, but shifts the binding constraint from communication to per-node energy. Shrinking the CNN on a general-purpose edge CPU does not recover the energy budget: sparsit...

---

### 21. Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors:** Zihao Guo, Yiding Shi, Xia Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39417v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39417v1)

**Summary:** Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP ...

---

### 22. IFICON: Spike-driven in-context operator learning with graded spike-count neurons

**Authors:** Sanjith Thirunavukkarasu, Eric C. Cyr, George Em Karniadakis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39403v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39403v1)

**Summary:** In-context operator networks (ICON) learn a family of differential-equation solution operators with one transformer that infers each operator from a few input-output examples, without weight updates. This suits spiking hardware, where on-chip training is hard, but existing spiking operator learners learn one operator at a time. We present IFICON, a spike-driven in-context operator network: every backbone synapse receives only integer spike counts from graded integrate-and-fire (IF) neurons, atte...

---

### 23. SERESA: Selective Recurrence Restriction for State Space Duality Acceleration

**Authors:** Byoungchan Ko, Minseok Kang, Keonyoung Lee, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39043v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39043v1)

**Summary:** Mamba-2's State Space Duality (SSD) enables hardware-efficient chunk-wise recurrence, yet its computational efficiency does not translate proportionally into prefill latency. Despite accounting for less than 5% of FLOPs, SSD consumes nearly 20% of prefill latency, motivating us to examine temporal dependencies across SSD heads. While SSD applies full recurrence uniformly, recurrent contributions to the SSD output vary substantially in temporal range across heads. We quantify this heterogeneity b...

---

### 24. EvoFFT: Evolutionary Multi-Objective Design Space Exploration of Mixed-Precision FFT Architectures for RISC-V Systems

**Authors:** Shaivi Nandi, H. Rohan Kamath, Madhav Rao

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38323v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38323v1)

**Summary:** As edge-computing demands increasingly dense on-chip digital signal processing (DSP) acceleration, navigating the trade-offs among precision, power dissipation, silicon area, and latency presents a massive design space intractable for manual optimization. This paper presents EvoFFT, an automated system-level design space exploration (DSE) framework for mixed-precision Fast Fourier Transform (FFT) processors using the NSGA-II algorithm. We have developed a closed-loop pipeline comprising a parame...

---

### 25. Neuron-like Material Chaos Enables Energy-Efficient Machine Learning

**Authors:** Vivek Dey, Jaise Johnson, Guna Sai Chintada, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.43577v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43577v1)

**Summary:** Chaos is ubiquitous in biological systems, from the bursting dynamics of individual neurons to the collective activity of neural networks. Yet its potential remains largely unexplored in brain2 inspired computing, raising the question of whether a more energy-efficient paradigm has been overlooked. Here, we introduce chaos-based in-materio learning, in which chaos in physical material systems serves as the computational platform. We establish signals from primary hippocampal neurons, and avalanc...

---

### 26. How Reliable is Validation Accuracy for Estimating Surrogate Model Generalization in Surrogate-Assisted Evolutionary Algorithms?

**Authors:** Yuki Hanawa, Tomohiro Harada, Yukiya Miura

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38132v1)

**Summary:** Surrogate-assisted evolutionary algorithms (SAEAs) address expensive optimization problems using surrogate models to approximate computationally expensive evaluation functions. To develop effective SAEAs, evaluating the generalization performance of surrogate models during the search process is crucial. In practice, surrogate accuracy is typically estimated using validation accuracy computed from a holdout subset of the limited training data. This estimate is then used to guide parameter tuning ...

---

### 27. A Mathematical Theory of Self-Transformation: Survival and Renewable Self-Revision in Physical Systems

**Authors:** Hossein Javidnia

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40819v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40819v1)

**Summary:** A system can replace a vital component and keep working, yet exhaust the resources needed to replace it again. How does the requirement to remain ready for another change affect the probability of continued service? We study finite irreducible Markov systems with bounded, ordered transfers and access to fully funded reserves. At a revision rate selected by a finite exponential tilt, we compare service with and without storage constraints. Two tests determine whether the loss in log probability p...

---

### 28. Temporal moments at the SNN-ANN interface: what rate readout loses in event-based vision

**Authors:** Alfaj Uddin Ahmed, Shoaib Ahmed Dipu, Md. Shaown Miah, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37888v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37888v1)

**Summary:** Hybrid spiking-analog (SNN-ANN) event-camera pipelines run a spiking front-end in continuous time and invoke an analog head once per window on accumulated spikes. We formalise this handoff as a finite-dimensional linear sketch of a point process and show that the conventional choice can discard, in the worst case, exactly what event cameras exist to deliver. A leak-free integrate-and-fire front-end is count-determined, so rate readout can be blind to the sign of motion: we construct stimuli whos...

---

### 29. On Unifying Biophysical Neuronal Dynamics, Predictive Coding, and Thousand Brains Theory for Neuromorphic Systems

**Authors:** Rafiad Sadat Shahir, Md. Golam Rabiul Alam

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37822v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37822v1)

**Summary:** Neuromorphic computing seeks to reduce the costs of computation and data transfer in artificial intelligence by leveraging biological principles such as neuronal dynamics, local learning mechanisms, and parallel network architectures. However, many existing learning approaches for neuromorphic neural networks rely on simplified neuronal models, surrogate gradient approximations, or non-local error propagation mechanisms. The study introduces an exploratory brain-inspired neural architecture that...

---

### 30. Exploring Simple Emergent Intelligence through Organic Learning

**Authors:** Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37237v1)

**Summary:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence. We built a learner from the parts of a simple nervous system with a focus on th...

---

### 31. A Massive Crossover Approach for Evolutionary Optimization of Generative Models

**Authors:** Yidi Ke, Dmytro Velychko, Jörg Lücke

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.40012v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40012v1)

**Summary:** We study crossover operators for evolutionary variational optimization (EVO). The EVO approach combines variational optimization techniques and evolutionary algorithms in a principled way. EVO has been shown to be very effective and competitive for the, in general, very challenging optimization of generative models with discrete latents. While crossover operators are in general a very important part of evolutionary strategies, EVO could, so far, not profit much from crossover operations. In cont...

---

### 32. Morphogenesis as Attractor Dynamics in a Learned Cellular Medium

**Authors:** Claus Metzner, Achim Schilling, Andreas Maier, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36814v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36814v1)

**Summary:** During morphogenesis, local cellular interactions give rise to reproducible spatial structures. We study induced morphogenesis using a neural cellular automaton in which polarized cells with multidimensional internal states form a pre-existing, dynamically active tissue. A transient perturbation of a single cell acts as a morphogenetic organizer. We train the system to generate and maintain a prescribed binary pattern without specifying the underlying developmental mechanisms. In the selected tr...

---

### 33. Right Feature, Right Place: Residual-Driven Construction of Cauchy-Adaptive Physics-Informed Neural Networks

**Authors:** Xin Li, Yunyang Li, Zhihong Jeff Xia

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.38473v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38473v1)

**Summary:** At finite network size, physics-informed neural networks must represent distinct spatial structures that coexist and evolve. We introduce Cauchy-Adaptive Physics-Informed Neural Networks (CAPINN), which use PDE residuals to jointly select feature families, locations, and scales from a supplied Cauchy, tanh-derived, and Gaussian dictionary. Selected geometry is frozen, coefficients are jointly refitted, and bases are reconstructed across time intervals without interior solution labels. Candidate ...

---

### 34. One Nervous System, Two Bodies: A Controlled Comparison of Inertial and Oscillatory Motion Kernels in Neurodynamics-Inspired Adaptive-Drift Swarm Optimization

**Authors:** Xu He, Xiaolin Meng, Youdong Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36591v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36591v1)

**Summary:** Nature-inspired metaheuristics are widely criticized as nominal innovations that add new names but limited testable content. Whether neurodynamics can contribute beyond metaphor remains open, and this paper answers in the affirmative at three levels. In approach, the leaky-integrate-and-fire (LIF) and threshold reset mechanism of spike-frequency adaptation (SFA) is turned into stagnation accumulation and threshold escape in optimization. The resulting slow adaptation channel is mounted on the in...

---

### 35. End-to-End Polynomial-Time Deep Neural Network Construction via Cascaded Layer-Wise Extremum Alignment

**Authors:** Shengjian Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36560v1)

**Summary:** Constructing deep neural networks without gradient-based iterative backpropagation remains a foundational challenge in machine learning. While the Homogeneous Extremum Solver (HES) achieves deterministic polynomial-time weight construction at the output stage by aligning first-order spatial gradients ($\nabla_x h = 0$) within a null-space linear program, extending exact extremum alignment to intermediate hidden layers ($u < n$) previously required non-convex heuristic backtracking due to coupled...

---

### 36. Expanding the Expressive Power of Optical Computing For Universal Function Approximation Through Phase-keyed Temporal Processing

**Authors:** Nicholas Ganino, Parnian Ghapandar Kashani, Ary Portes, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36455v1)

**Summary:** Diffractive optical processors can approximate nonlinear functions without nonlinear optical materials, but their expressive power is constrained by available computational degrees of freedom. Here, we introduce phase-keyed temporal processing to expand the expressive power of optical processors for universal function approximation. Nonlinear input-output mappings arise from phase encoding at the input, while light propagation remains linear. Input-independent phase keys enable distinct spatiall...

---

### 37. Image Learning with Exponentially Fewer Probabilistic Bits than Pixels

**Authors:** Travis Wanless, Yuriy Bandera, Stephen H. Foulger, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36427v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36427v1)

**Summary:** Networks of probabilistic bits (p-bits), stochastic binary units with a logistic response to their input, sample the Boltzmann distribution set by their biases and couplings. Hardware p-bit networks have learned such distributions from data. Image classifiers built from p-bits, however, have used one p-bit per pixel and have been tested on black-and-white images of handwritten digits. Here we show that p-bits can learn and classify a grayscale image represented as a probability distribution over...

---

### 38. Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment

**Authors:** Si Yong Lee, Hawon Park, Ryangjin Lee, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36394v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36394v1)

**Summary:** Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware. We present Firefly, a spike-driven state-space model that we deploy as a fully multiplier-free integer pipeline, bit-exact on a real neuromorphic system-on-chip (SoC). Every heavy weight layer consumes binary spikes and the inter-block residual is itself a spike stream, so the backbone...

---

### 39. Evolutionary Search for Epistatic Circuits in LLMs

**Authors:** Aviral Chawla, Giorgio Boccarella, Juniper Lovato

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35760v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35760v1)

**Summary:** We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find tha...

---

### 40. ClockRace on NeuroBench and Event Cameras: Race Levels with Learned Lag Clocks

**Authors:** Tero Keski-Valkama

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34537v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34537v1)

**Summary:** Can the same family of models learn new words from five examples each, decode movement from neural spikes and recognize actions from event cameras? We test ClockRace on three NeuroBench tasks and two event-camera benchmarks. The models learn which earlier events matter and how far back to look. We train a separate model for each task. On NeuroBench keyword learning, a frozen network adds 100 spoken keywords from ten previously unseen languages with five examples per word. Its session-average acc...

---

### 41. How Expressive Are Spike-Driven Transformers? An Image-Capped Finite-Trace Analysis

**Authors:** Xinzhe Yuan, Xiang Peng, Jianshu Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33955v1)

**Summary:** We study the expressive power of spike-driven Transformers beyond conventional linear-region counting. Once spiking dynamics map continuous inputs to finite states, downstream Transformer layers need not create new input regions to realize different functions; instead, expressivity depends on how these states can be distinguished and recombined. We formalize this effect through region-combination capacity, which counts the finite interaction traces assignable to fixed LIF-induced input regions a...

---

### 42. When Weak Attention Goes Silent: Repairing Context-Amplified Attention Distortion in Spiking Language Models

**Authors:** Sihang Guo, Chenlin Zhou, Jiaqi Wang, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33343v1)

**Summary:** Spiking neural networks (SNNs) offer sparse, event-driven inference for large language models (LLMs). Converting pretrained artificial neural networks (ANNs) to SNNs with few timesteps can preserve short-input performance yet impair retrieval as context grows. Component replacements in LLaMA-2-7B converted with distribution-aware multi-granularity phase coding (DMPC) at eight timesteps identify post-Softmax few-spike encoding as a major recoverable bottleneck. Response diagnostics show that the ...

---

### 43. Rethinking World Models: Turning Intermediate Results into Premises

**Authors:** Mohan Liu

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.35533v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35533v1)

**Summary:** We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks b...

---

### 44. From Black-Box Power Laws to Geometric First Principles: Deriving Neural Scaling Laws via Dynamic Extremum Mapping and Null-Space Capacity

**Authors:** Shengjian Chen

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32998v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32998v1)

**Summary:** Empirical scaling laws reveal that deep neural network test loss decays predictably as a power law in parameter count $N$, dataset size $D$, and compute $C \approx 6ND$. However, existing theoretical accounts rely largely on infinite-width limits or linearized kernel spectra, leaving open how finite parameter budgets and response-surface geometry govern scaling transitions. Building upon the Homogeneous Extremum Solver (HES) framework, we derive neural scaling laws from geometric first principle...

---

### 45. LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression

**Authors:** Shang Wang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32834v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32834v1)

**Summary:** Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped...

---

### 46. Efficient-Coding-Inspired Regularization Improves Domain-Incremental Learning in Small Networks

**Authors:** Romina Aalishah, Arman Hatami, Gaia Tavoni, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32833v2) | 📄 [PDF](https://arxiv.org/pdf/2612.32833v2)

**Summary:** Humans and animals continually learn new tasks and stimuli, but artificial neural networks often struggle to do so without disrupting prior knowledge. A successful continual learning (CL) approach must preserve what has already been learned while using its representational capacity efficiently enough to support future learning. Inspired by efficient coding in information theory and sensory neuroscience, which proposes that neural systems balance response diversity against metabolic cost, we intr...

---

### 47. Learning Recurrent Dynamics with Training-Time Memory Kernel Attention

**Authors:** Sungwoo Goo, Hwi-yeol Yun, Sangkeun Jung

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32150v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32150v1)

**Summary:** In a delta-rule memory, updating one key can erase information stored under another. We introduce memory kernel attention (MKA) to help recurrent networks learn to protect earlier writes during repeated edits. In the top recurrent layer of a Gated DeltaNet variant, MKA attends separately to past write keys and values. The retrieved vectors make bounded corrections to the current write, changing both what the layer erases and what it stores. We anneal the correction strength to zero and train for...

---

### 48. Memory and Recall of Color Images Using Neural Networks-2 - On the Recall of Learned and Memorized Images with Missing Parts Using a Cue-Ball Model -

**Authors:** Hiroshi Inazawa

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31880v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31880v1)

**Summary:** This paper is a follow up to our previous study on image learning and recall using the Cue Ball-Recall Net system, reported in Memory and Recall of Color Images Using Neural Networks-1. In previous paper, color images of various sizes were used to learn and to memorize to the Cue Ball-Recall Net system, the study then examined whether the system could correctly recall these images when they were presented again. In the study, we reported the recall of images in their complete form, with no missi...

---

### 49. Enhanced-Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) With Self-Adaptive Threshold for MPPT Control System

**Authors:** Floyd L. Mabiala, Atanda Raji, Mohamed T. E. Kahn, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31728v1)

**Summary:** This paper presents an Enhanced Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) for maximum power point tracking (MPPT) in variable-speed permanent magnet synchronous generator (PMSG)-based wind energy conversion systems under deterministic, gust, and stochastic wind conditions. The proposed framework addresses key limitations of standard DENFIS through three structural enhancements: a self-adaptive thresholding mechanism to regulate fuzzy-rule evolution, a pre-initialized rule base to ...

---

### 50. SAT Solving with Neural Cellular Automata

**Authors:** Linus Eickhoff, Ehsan Pajouheshgar, Thomas Bourgeat, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.35903v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35903v1)

**Summary:** Can a solver learn from failed searches on small Boolean satisfiability (SAT) instances and find solutions on much larger ones? We introduce CAssata, a neural cellular automaton that learns a 30K-parameter local rule for each problem family. At each step, the same rule updates a random subset of literal occurrences in parallel. CAssata generates its own training targets without externally supplied solutions. A single failed search can supply many labeled training examples. When a proposed assign...

---

## q-bio.NC

**50 papers**

### 1. Inferring Purpose from Visual Gaze

**Authors:** John K. Tsotsos, Markus D. Solbach, Tiffany Wu, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45369v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45369v1)

**Summary:** What do you actually look at when admiring artwork, locating a misplaced pen, or finding the correct matching repair part? In 1967 Yarbus detailed eye movements that humans make when viewing paintings to answer different questions about them and concluded that eye movements reflect human thought processes. He did not go so far as to characterizing their nature. We took up the challenge of exploring this assertion further. Why do we look at the world with particular sequences of eye movements? He...

---

### 2. When a Phonological Deficit Becomes Dyslexia: Grain Size as Cost Minimization Across Orthographies

**Authors:** Adam Y. Shavit

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45337v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45337v1)

**Summary:** The same phonological deficit may lead to dyslexia in one writing system but not another. The granularity-and-transparency hypothesis predicts this from the size of written units and how consistently they map to sounds. We formalize this account as a cost readers minimize by choosing a grain size, the unit size used to pronounce every word. A grain's cost adds three parts: uncertainty about pronunciation, a cost per stored unit, and a cost per link that rises with deficit severity. A link joins ...

---

### 3. Optimal excitatory fractions in bio-inspired neural network models respecting Dale's principle

**Authors:** Diego Febbe, Lorenzo Buffoni, Lorenzo Chicchi, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45202v1)

**Summary:** Biological neural circuits process information through their dynamics, and their connectivity obeys Dale's principle, according to which each neuron is either excitatory or inhibitory. In this work we investigate whether a dynamical system that incorporates these two features can still operate as a learning machine, and how its performance depends on the relative proportion of excitatory and inhibitory neurons. To this end we consider a continuous-variable firing-rate network with fixed random c...

---

### 4. Consciousness in the Light of a Theory of Brain Function

**Authors:** Christoph von der Malsburg

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45134v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45134v1)

**Summary:** This conceptual article argues that consistency is a central principle of brain function and a bridge between neural activity and consciousness. Drawing on the Cooperative Net Architecture, it describes how mutually supportive neural patterns can stabilize representations, link sensory information across modalities, and connect perception with action and behavioral goals. It proposes that consistency helps explain three features often associated with consciousness: coherence, as brain activity f...

---

### 5. Platonic Retrieval: Decoding Speech and Video From fMRI Through the Shared Similarity Structure of Pretrained Encoders

**Authors:** Giovanni Marraffini, Victoria Shevchenko, Trinidad Borrell, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45065v1)

**Summary:** Large pretrained models have been posited to construct a universal representation of concepts, akin to a map: an idea that several analyses support; brain models, still in a low-data regime, are far from the same feat. Nevertheless, just as a country, a language or a dish has its place on the world map, so does the stimulus that elicits a brain state on the map of concepts. In this work, we ask if the similarity between brain activity and the inner representations of pretrained models is enough ...

---

### 6. The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support

**Authors:** Paria Mehrani, Markus D. Solbach, John K. Tsotsos

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44923v1)

**Summary:** There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments. Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas. We examine here a spatial model-focussed literature on this topic, human, rodent, and machine, from a different vantage point than seen previously. We imagine a realistic scenario where no model or map of the...

---

### 7. On the number of equilibria of random recurrent neural networks

**Authors:** Jonathan D. Touboul

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43803v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43803v1)

**Summary:** We study the expected number of equilibria of the random recurrent neural network $\dot x=-x+JS(x)$, where $x\in\mathbb{R}^n$, $J$ has i.i.d.\ Gaussian entries of variance $σ^2/n$ and $S$ is a smooth bounded function with $S(0)=0$ and $S'(0)=1$. When $S$ is a sigmoid, it was shown that the origin loses stability at $σ=1$ and the dynamics become chaotic. An exponential number of equilibria was predicted to emerge at this transition, but there is a discrepancy in the literature on the rate. We stu...

---

### 8. Decoding image categories with low-density EEG and fNIRS

**Authors:** Gao Wang, Yingying Huang, Lan Luo, et al.

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43525v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43525v1)

**Summary:** Noninvasive brain decoding, such as classifying seen images from brain activity, is relatively well developed with functional magnetic resonance imaging (fMRI) and to some extent also with magnetoencephalography (MEG). However, both technologies come with limitations in their accessibility, operational complexity and suitability for wearable and portable devices. Here we compared electroencephalography (EEG) and functional near-infrared spectroscopy (fNIRS) on a ten-class image categorisation wi...

---

### 9. Session Identity Is Not Longitudinal Identity: Auditing and Calibrating EEG Foundation Models Across Years

**Authors:** Nishant Bhargava

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43278v1)

**Summary:** Frozen EEG foundation models can identify people almost perfectly when the gallery and probe come from the same recording, and this is often read as evidence of a stable personal signature. Windows from one recording, however, also share cap placement, electrode impedance, and session state. We test four foundation models (UBM, LaBraM, CBraMod, and REVE) on 307 adults from three public datasets who were recorded again one month to five years later. For UBM, the equal error rate rises from 0.3% w...

---

### 10. What Prediction Error Leaves Out: Computational tractability and the representation of visual relations

**Authors:** Rakesh Sengupta

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42707v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42707v1)

**Summary:** Two line segments may be tilted in the same or in opposite directions. Would an observer be equally accurate in comparing their orientations if the two line segments were selected simultaneously or one after the other? In the present work, we address this question using a simple hierarchical model of visual selection. We vary the number of cued stimuli associated with each branch of the hierarchy. Each branch can select one stimulus at a time. When the orientations change during a trial, the fir...

---

### 11. The Grand Challenge of NeuroAI: Human Understanding of the Brain, the Mind, and Thinking Machines

**Authors:** Gabriel A. Silva

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42547v1)

**Summary:** NeuroAI is a bidirectional research program, in which principles of neurobiological computation and neurophysiology are used to design and inform artificial intelligence (AI), while, reciprocally, artificial neural networks serve as formal, testable models of brain function and aspects of cognition. The thesis we propose here is that NeuroAI should advance our own human understanding of ourselves, of the brain, the mind, and thinking machines, by which we mean machines built to do what, in us, i...

---

### 12. Rethinking Multimodal Assessment of Anxiety: A Pilot Study on Binaural Beats Embedded in Classical Music

**Authors:** Sarah S. Jo, Yuxuan Liu, Youngjun Cho

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41333v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41333v1)

**Summary:** Low-cost, non-invasive auditory interventions such as music listening and binaural beat stimulation have been widely explored for their potential to alleviate state anxiety, and a growing number of studies combine the two. Given that the benefit of adding beats to music is likely to be subtle, an important question is how to interpret the findings when subjective, behavioural and physiological measures of the same intervention show different results. Here, we report an exploratory pilot study ($...

---

### 13. Bringing Back State to State-Space Models

**Authors:** Po-Han Chiang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41031v2) | 📄 [PDF](https://arxiv.org/pdf/2612.41031v2)

**Summary:** The state of linear diagonal state-space models (SSMs) is called an illusion because, with parallel training and a fixed depth, they cannot track the state of a non-solvable group. The Parallelized Hierarchical Connectome (PHC) framework gives any diagonal SSM a connectome in a Multi-Transmission Loop. With a synaptic delay, finitely many iterations make parallel training exactly equivalent to serial deployment of the same weights. In seven of eight architectures, PHC models with one layer learn...

---

### 14. Gradient-Free Cross-Subject Generalization in Intracortical Motor Decoding

**Authors:** Tommaso Boccato, Michał Olak, Margarida Sousa, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.43560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43560v1)

**Summary:** Intracortical motor decoders translate neural activity recorded by implanted electrode arrays into intended movements, restoring control of cursors or prosthetic limbs to people with paralysis. Transferring such a decoder to a new subject (let alone to a new task) is especially hard: implants differ in channel count and location, so there is no correspondence between subjects' channels, and similar-looking activity can mean different things across subjects. Existing decoders therefore require gr...

---

### 15. The geometry of behavioural invariance in representational alignment and drift

**Authors:** David Miralles

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40896v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40896v1)

**Summary:** Measures of representational alignment quantify how similarly two systems represent the same stimuli. Yet two representations can be perfectly aligned according to one of these measures and still give rise to different responses. To understand what alignment tells us about behaviour, we must consider how each system uses its representations to respond. Here, we establish which geometric relationships between representations allow two systems to produce identical probabilities for every response ...

---

### 16. High-density EEG during imagined and executed vocalization and writing of Chinese strokes and English letters

**Authors:** Jinfeng Huang, Kangqiao Liu, Zhongjie Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40432v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40432v1)

**Summary:** Non-invasive communication brain-computer interfaces require EEG datasets that link internally generated communication with overt symbolic actions. We present a high-density EEG dataset from 30 healthy, right-handed, native Chinese-speaking adults who performed imagined and executed vocalization and writing tasks involving four Chinese strokes and four English letters. EEG was recorded using a 128-channel SynAmps 2 RT system at 1,000 Hz during eight runs per participant. The factorial design cro...

---

### 17. Emergent oscillations as a phase code for sequential memory in recurrent networks

**Authors:** Songhan Zhang, ShiNung Ching

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40120v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40120v1)

**Summary:** Oscillations are a ubiquitous feature of neural activity, present at rest and during cognitive tasks, even those devoid of overt periodic structure. Yet their functional meaning remains unclear. While much is known about the biophysical mechanisms that generate neural oscillations, less is known about why such oscillations manifest and what they contribute to neural computation. From a theoretical perspective, models with oscillatory priors can be trained to perform complex tasks, establishing a...

---

### 18. Bifurcation theory can predict behaviours of large assemblies of neurons

**Authors:** Olivier Faugeras, Romain Veltz

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39891v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39891v1)

**Summary:** Large neuronal networks are notoriously difficult to analyse mathematically. A natural approach is to study their mean-field limit and investigate whether it captures the behaviour of finite-size populations. We address this question for networks of FitzHugh--Nagumo neurons driven by Brownian noise and coupled through electrical synapses. We establish the well-posedness of the associated nonlinear Fokker--Planck equation and study its bifurcation structure. In particular, we prove the existence ...

---

### 19. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

**Authors:** Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39699v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39699v1)

**Summary:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled d...

---

### 20. Assessing consciousness during text processing: Neural correlates of the J-space in large language models

**Authors:** Pierre Orhan, Laurent Bonnasse-Gahot, Lina Jeantin, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38943v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38943v1)

**Summary:** When we attend to a story, which brain operations unfold unconsciously, and which encode the current content of our consciousness? To address this issue, we evaluated the neural correlates of the J-space, a subframe of large language models (LLMs) which contains reportable contents. We tested the hypothesis that the J-space is analogous to the conscious Global Neuronal Workspace (GNW) thought to underlie conscious processing in humans. During fMRI, while participants heard or read naturalistic s...

---

### 21. An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center

**Authors:** Maximilian Kalcher, Mario Tachikawa, Murezi Capaul, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38557v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38557v1)

**Summary:** Electroencephalography (EEG) is central to diagnosing epilepsy and other neurological diseases, yet laborious to read and only moderately reproducible between experts. Foundation models could ease this burden by learning one representation reusable across many clinical tasks. Existing models, however, are limited in pretraining scale, rely on EEG-specific architectures and are often evaluated on data seen in pretraining. We pretrained a generic hierarchical vision transformer (EPI-250K), without...

---

### 22. How minimal is the minimal theory of adaptive perception? Comment on "On the minimal theory of consciousness implicit in active inference" by Whyte et al

**Authors:** Shervin Safavi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37999v1)

**Summary:** Whyte et al. offer a constructive and, in our view, rather appealing proposal on the adaptive nature of perception. Instead of building a theory around a favored experimental paradigm, they start from a normative framework that casts perception and action as approximate Bayesian inference in a generative model (active inference), and ask what account of conscious processing is already implicit in the models that have been built within it. The resulting synthesis has several features that we find...

---

### 23. Adapting Pretrained ASR Models for Brain-to-Text Decoding

**Authors:** Joseph T. Costello, Prateeksunder C. Pinchi, Matthew S. Willsey

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37829v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37829v1)

**Summary:** Intracortical brain-computer interfaces that transcribe text from neural activity were first introduced by cascading a phoneme decoder with a language model converting phonemes to words. However, in the field of automatic speech recognition (ASR), many decoders transcribe audio using an end-to-end encoder-decoder architecture, in which the encoder produces flexible latent representations that the decoder converts into words. We introduce Whisper-NEURAL, which adapts Whisper, an encoder-decoder A...

---

### 24. Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate

**Authors:** Mathis Immertreu, Achim Schilling, Thomas Kinfe, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37772v1)

**Summary:** Animals remember where they found water and return when thirsty. Such behaviour requires integrating information about the external world and the body's internal state. Whether model-free reinforcement learning agents spontaneously develop such interacting representations remains largely unexplored. We probed and edited the recurrent state of agents trained to survive in a partially observable multi-agent environment under a homeostatic reward. The state encoded the agent's bodily condition, pos...

---

### 25. From Semblions to Language in the Motivated Emotional Mind Model

**Authors:** Wieslaw L. Galus, Vladimir Veselov

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37634v1)

**Summary:** We extend the Motivated Emotional Mind (MEM) model to describe cognitive and communicative development in embodied agents. Semblions, hierarchical associative memory structures, link sign forms to sensory content, context, needs and possible actions. The model addresses meaning acquisition, representational reconstruction, role binding, partner modelling and the transmission of conventions. We distinguish executive and representational closure and define thresholds for loss of stability, effecti...

---

### 26. A witness of nonclassical information integration in artificial and living systems

**Authors:** Daniele Faccio

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37608v3) | 📄 [PDF](https://arxiv.org/pdf/2612.37608v3)

**Summary:** A defining feature of many complex systems, from biological brains to artificial neural networks, is their ability to combine information distributed across their constituent parts into a coherent whole. Integrated information seeks to quantify this collective property. A fundamental question then is whether quantum mechanics allows physical systems to integrate information in ways that are inaccessible to classical systems with equivalent local resources. Establishing the presence of quantum pr...

---

### 27. Plasticity, dynamical stability, and criticality as distinct coordinates of change

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37466v2) | 📄 [PDF](https://arxiv.org/pdf/2612.37466v2)

**Summary:** Whether a contextual input changes a system depends not only on its direction and magnitude but also on the system's capacity to respond. I argue that this capacity requires three distinct coordinates: plasticity, the inverse of the configurational constraint on reconfiguration, dynamical stability, describing how rapidly perturbations decay or grow, and position relative to criticality, indicating the system's collective organization relative to change. Analytical results on network models of c...

---

### 28. The other side of plasticity: when change turns inside

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37413v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37413v1)

**Summary:** Plasticity is defined as inverse configurational constraint. When all structural coefficients keep their relative proportions, higher plasticity lowers every positive finite structural barrier that separates the current state of a system from its alternatives. This is only one side of its effect. The same constraint also limits partial alternatives, in which a part of the system changes functional state while the rest retains its own. Here I show that, under the same condition, the barriers towa...

---

### 29. Correlation structures in English through the lens of large language models

**Authors:** Colin Scheibner, Lindsay M. Smith, William Bialek

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37392v1)

**Summary:** The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For...

---

### 30. What Must a Brain Simulation Retain to Preserve Experience?

**Authors:** Giulio Ruffini

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.43578v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43578v1)

**Summary:** Does phenomenal experience depend only on the function a brain computes, or also on how it is computed? We take experience as fundamental and assume that its structure corresponds to realized mathematical structure. We hypothesize that systems share an experiential feature exactly when they realize its constitutive mathematical organization. A brain emulator therefore has experiential features, and the question is which of them it may share with a biological brain. We compare the two through coa...

---

### 31. The Stochastic Parrot Meets the Real Parrot: Cages, Xenopsychology, and the Problem of Recognizing Artificial Minds

**Authors:** Elise Varaela Voltura, Shawn Hansen, Haihua Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.43579v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43579v1)

**Summary:** Persistence against an authorized modification can provide some of the clearest evidence that a disposition is maintained by an artificial system rather than by its prompt, although what sustains it still has to be identified. In deployment, the same persistence is a failure of control. Evidence that warrants investigating a system's welfare therefore arrives as a reason to contain and retrain it, and the retraining can erase the baseline needed to assess it. Parrots, long dismissed as mimics, s...

---

### 32. Probing the Representational Structure of Food and Social Craving in the Human Brain

**Authors:** Anna Palatkina, Jie Mei

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37204v1)

**Summary:** Fasting and social isolation can each induce state-specific cravings. Previous studies have investigated if food cues after fasting and social cues after isolation elicit similar neural activations in midbrain. How these states shape the relationships among neural representations of different visual cues across various brain regions remains unclear. We reanalyzed fMRI data from a cohort of 32 participants who viewed food, flowers and social cues following baseline, fasting and social isolation s...

---

### 33. A systems-level perspective on C. elegans sensorium through entropy triangles and concept lattices

**Authors:** Emma Reyner-Fuentes, Carmen Peláez-Moreno, Francisco J. Valverde-Albacete

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36894v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36894v1)

**Summary:** Caenorhabditis elegans encodes diverse chemicals with eleven sensory neuron pairs through graded, distributed responses that vary with stimulus intensity. How this code is organized remains unclear. Analysis requires tracking each stimulus and neuron across response strengths.   We introduce CLasIC (Concept Lattices as Information Channels), a neuro-symbolic framework that treats each K-Formal Concept Analysis lattice as an information channel from odorants to neurons. Varying the threshold of e...

---

### 34. Does deterministic inversion of diffusion models reproduce human brightness illusions?

**Authors:** Naoyuki Awano

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36202v1)

**Summary:** Many brightness illusions have been explained by difference-of-Gaussians (DoG) models, which predict their direction, size dependence and spatial form. Diffusion models have been reported to change images in the direction of these illusions during deterministic inversion. Stimuli of six illusions were inverted with ten diffusion models (diffusion and flow-matching formulations, in latent and pixel space), and decoded luminance changes were evaluated against five criteria: human direction, magnit...

---

### 35. Inductive Biases in Natural Systems

**Authors:** Michael J. Tarr

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36167v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36167v1)

**Summary:** Contemporary AI has achieved remarkable progress through scale and empirical trial and error, yet this paradigm leaves models to learn computational solutions from scratch for problems that evolution has already solved. Natural intelligence takes a different path, distilling evolutionary adaptations into genetically encoded inductive biases that shape neural architecture and guide experience-dependent learning. Here, I examine four biological forms of inductive bias and their implications for ar...

---

### 36. Active 3D Visuomotor Problem-Solving: Block-Copying Revisited

**Authors:** Markus D. Solbach, Mohit Goyal, Sakar Khattar, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36156v1)

**Summary:** Although humans and now machines (let alone many animals) can perform interesting and useful visual tasks using single images as the only input, the full breadth of human visual intelligence depends on our dynamic connection with the physical world around us. We both visually probe our 3D world and manipulate its spatial geometry depending on how we seek to achieve our goals. This study, extending the seminal work of the Ballard-Hayhoe lab and collaborators, investigates human visual problem-sol...

---

### 37. Collective Field Theory of Neural Systems.III. Nonequilibrium Collective Dynamics and Phase Organization

**Authors:** Byung Gyu Chae

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36129v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36129v1)

**Summary:** Biological neural systems exhibit collective dynamics, including oscillations, temporal coherence, and dynamical transitions across diverse scales. Building on the theory of collective neural order in Part I and internal structural dynamics in Part II, we extend Cognitive Field Theory to nonequilibrium collective dynamics and phase organization. From microscopic neural dynamics with nonreciprocal interactions, we derive a collective field theory with a matrix-valued memory kernel and frequency-d...

---

### 38. When Good Brain Predictors Make Bad Brain Controllers: A Regression Theory of Prediction-Control Dissociation

**Authors:** Binxu Wang, Jacob S. Prince, Margaret S. Livingstone, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36122v1)

**Summary:** Deep neural networks are increasingly used both as encoding models of visual cortex and as controllers that synthesize images to drive neural responses toward desired states. Recent in vivo experiments reveal a striking dissociation: models with nearly identical held-out accuracy can generate qualitatively different stimuli and differ sharply in control; across models, control performance is more closely associated with input-gradient structure than with predictive accuracy. We develop a geometr...

---

### 39. Motivated Emotional Mind: Selective Reactivation of Sensory Maps

**Authors:** Vladimir Veselov, Wieslaw L. Galus

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.36029v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36029v1)

**Summary:** Within the Motivated Emotional Mind (MEM) model, we investigate a circuit inspired by the organisation of the visual cortex. It connects a lower-level sensory map, as in primary visual cortex, to a higher-level population that integrates object features. The feedforward pathway conveys sensory signals, and descending projections can reactivate a pattern corresponding to a learned feature. We derive a two-level feedback model with delay from the MEM equations and identify the threshold at which t...

---

### 40. Interpretable Parameter-Space Mapping of Multiplexed Coding in a Two-Compartment Burst-Propagation Model

**Authors:** Yusheng Huang, Zhiqiang Zhao

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.43580v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43580v1)

**Summary:** Single neurons can multiplex somatic and dendritic inputs through distinct event- and burst-related outputs. Identifying parameter regimes that support this coding is difficult because input, noise, and coupling parameters interact nonlinearly. We combine a two-compartment burst-propagation model (BPM) with interpretable machine-learning regression to map the dependence of multiplexing on biophysical parameters.   Using 990 complete simulated parameter configurations, we compare stepwise regress...

---

### 41. Why a conscious workspace might benefit from quantum memory

**Authors:** Christoph Simon

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.37411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37411v1)

**Summary:** Quantum entanglement has been proposed as a physical basis for the unity of conscious experience. I suggest that the same entangled state could serve as working memory in a conscious workspace. I propose that the workspace uses this memory to recognize patterns in recent changes that can direct attention and thereby guide action. I illustrate this possibility with a task called distributed Fourier sampling. The memory encodes an earlier observation. When a new observation arrives, the readout re...

---

### 42. A Lumped-Element Middle-Ear and Cochlear Model of Middle-Ear Muscle Reflex Dynamics

**Authors:** Morgan Thienpont, F. Deloche, P. Devolder, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34580v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34580v1)

**Summary:** The middle-ear muscle reflex (MEMR) contributes to auditory processing and protection, yet its mechanics, dynamics, and impairments remain incompletely understood. To close the gap between MEMR observations and its generators, this study presents an integrated computational framework that extends a one-dimensional transmission-line model of the cochlear mechanics and auditory nerve with a lumped-element middle-ear model to simulate and investigate MEMR dynamics. The MEMR-induced change in stapes...

---

### 43. Universal Brain Model: scaling a single architecture across recording devices

**Authors:** Hubert Banville, Stéphane d'Ascoli, Simon Dahan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34411v1)

**Summary:** Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), f...

---

### 44. Neuroforecasting Advertising Liking with Predicted Brain Responses

**Authors:** Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34332v1)

**Summary:** Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we f...

---

### 45. A generalisable foundation model of human electrophysiology with a shared cortical representation

**Authors:** Qinfan Xiao, Zheqi Yuan, Jimin Zhuang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34320v1)

**Summary:** Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse subjects, devices and moda...

---

### 46. Space, time, energy, and data: A multi-resource cost framework for neural computation

**Authors:** Eivinas Butkus, Jascha Achterberg, Vijay Balasubramanian, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33923v1)

**Summary:** Intelligence can be defined as the ability to achieve goals with limited and costly resources. There are four broad categories of computational resources: space, time, energy, and data. Understanding how limited resources shape natural intelligence is key to explaining brain computation. Understanding how brains achieve so much with so little would also help us build more efficient AI. Cognitive computational neuroscience has typically optimized neural network models according to task performanc...

---

### 47. The Philosophy of Biolinguistics and the Neo-UnCartesian Linguistic Program

**Authors:** Edward Ruoyang Shi

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.43584v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43584v1)

**Summary:** This paper proposes the Neo-UnCartesian Linguistic Program (NULP), a neurocognitive account of discourse-level reference. The central empirical claim is that syntactic structure building and referential stabilization are partially dissociable: sentence-level morphosyntax can remain intact while cross-sentential referential tracking degrades following hippocampal damage. To explain this dissociation, NULP advances the Phase Alignment Hypothesis, according to which referential stabilization occurs...

---

### 48. Diagnosing mean-field reductions of spiking networks with machine learning: from single-neuron fits to network forecasts

**Authors:** Yannaël Bossard, Axel Even, Hugo M. Martin, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33347v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33347v1)

**Summary:** A transfer function that predicts single-neuron firing more accurately can give a worse forecast of population activity. We traced this reversal by replacing parts of a first-order mean field with small neural networks and testing four-second forecasts of excitatory and inhibitory firing rates and mean adaptation in a recurrent network of adaptive exponential integrate-and-fire neurons. At matched mean input rates, isolated excitatory neurons fired more slowly when we replayed recorded synaptic ...

---

### 49. A DNA rhapsody on data storage and processing

**Authors:** Peter R. Cook

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32142v1)

**Summary:** I compare information processing in DNA and computers. The potential coding capacity of our reference genome is arguably beyond the limit of everyday comprehension as it is just one of many billions of possible sequences. DNA can store thousands of more bytes per gram than silicon using a billionth of the energy, some DNA frozen two million years ago is so stable it still encodes an entire ecosystem, and our germline mutation rate is tiny. Silicon's edges are data-transfer speed and programming ...

---

### 50. Sharp stability constants of the weighted mean equation on an interval

**Authors:** Adam Y. Shavit

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31835v1)

**Summary:** In a symmetric loudness match, a listener sets one tone, played to both ears, to sound as loud as two tones split between the ears. Suppose the listener's loudness scale averages each match with a fixed ear weight $η$. Then a candidate scale that misses every match by at most $\varepsilon$ lies within $C(η)\,\varepsilon$ of some straight-line function of the listener's scale. The smallest such factor $C(η)$ is the stability constant of the weighted mean equation on a bounded interval, the range ...

---

## stat.ML

**50 papers**

### 1. Accelerated Gauss-Newton Methods: Uniform Optimality with Inexact, Sketched and Stochastic Linearizations

**Authors:** Nikita Yudin, Alexander Gasnikov

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45365v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45365v1)

**Summary:** Gauss-Newton methods minimize a composition of a convex loss with a smooth map by linearizing the map. The plain method is optimal for stationary points and near nondegenerate solutions, where it converges quadratically, and the accelerated method is optimal when the linearized model lies below the objective. We show that one comparison of two objective values per iteration unites the two: the accelerated step is taken whenever the extrapolated point is at least as good as the current iterate, a...

---

### 2. CoDiet: What went wrong? A methodological retrospective

**Authors:** Vyacheslav Kungurtsev

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45322v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45322v1)

**Summary:** CoDiet undertook to develop causal models from its initial study and use them to guide personalised nutrition. A search through 28 December 2026 found no paper identifying the effect of a specified dietary change on a biological or disease endpoint from the observational pilot. The project's own reports explain the failure. The investigators fitted graphical models to 16 sleep, activity and food-recall variables in 30 five-day records from fewer than 30 people. They interpreted an arrow from sle...

---

### 3. Nearly Minimax Optimal Reinforcement Learning for Two-Player Zero-Sum Linear Markov Games

**Authors:** Xuheng Li, Qiwei Di, Qingyue Zhao, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45316v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45316v1)

**Summary:** We study online reinforcement learning in episodic two-player zero-sum Markov games with linear function approximation, where the transition kernel and the reward function are linear in a known $d$-dimensional feature map. For $K$ episodes of horizon $H$, the best known computationally efficient algorithm has $\tilde{O}(d^{3/2}H^2\sqrt{K})$ regret, which is a factor of $\sqrt{dH}$ larger than the lower bound $Ω(d\sqrt{H^3K})$. In single-agent linear Markov decision processes, this gap has been c...

---

### 4. Minimax-Optimal Estimation and Debiased Inference for Sparse Neural Network Regression

**Authors:** Masahiro Kato

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45246v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45246v1)

**Summary:** This study considers nonparametric regression with neural networks. We model the regression function by sparse neural networks; that is, a small number of the weights and biases are nonzero, while the number of parameters may exceed the sample size. For neural networks trained with an $\ell_1$ penalty, we first show that the estimated regression function attains the minimax rate for the squared estimation error, up to logarithmic factors, when the regression function is a composition of function...

---

### 5. Sampling from the antiferromagnetic Potts model via masked diffusions and belief propagation

**Authors:** Brice Huang, Rupert Li, Andrea Montanari

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.45123v1) | 📄 [PDF](https://arxiv.org/pdf/2612.45123v1)

**Summary:** Masked diffusions provide a general scheme for sampling high-dimensional discrete distributions, using an oracle that approximates the conditional distribution of each coordinate given previously sampled coordinates. We apply this approach to the problem of sampling low-temperature configurations of the $q$-state antiferromagnetic Potts model on the sparse random graph $G\sim \mathcal{G}(N,γ/N)$. We use a finite-window oracle to approximate the conditional marginals, implemented via $O(1)$ itera...

---

### 6. CryoEmu: From Raw Cryo-EM Particles to All-Atom Biomolecular Ensembles via Pair-Representation Mixtures

**Authors:** James M. Krieger, Adam Foster, Sarah Lewis, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44996v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44996v1)

**Summary:** Cryo-electron microscopy (cryo-EM) can capture individual copies of a molecular machine at many stages of its functional cycle. In routine single-particle analysis, the demands on expert time and computing resources often limit atomic modelling to a few well-populated states. We develop CryoEmu to model a broader range of conformations directly from particle images, without first reconstructing a density map for each state. CryoEmu represents an ensemble as a mixture model in the pair representa...

---

### 7. Underdamped Mirror Langevin Algorithms

**Authors:** Xiaoyu Wang, Yingli Wang, Lingjiong Zhu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44991v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44991v1)

**Summary:** We study the iteration complexity of underdamped mirror Langevin sampling on convex domains with Hessian metrics. The underdamped mirror Langevin diffusion (UMLD) considered here specializes the interior Riemannian Langevin dynamics (Eberle and Lörler (2026) J. Funct. Anal., 291(9), 111605) to Hessian metrics. For Legendre mirrors with controlled metric variation and targets with positive lower relative curvature, we prove exponential convergence of the underdamped mirror Langevin diffusion and ...

---

### 8. Aligning LLMs with Human Response Distributions via Energy Score Post-Training

**Authors:** Yu-Shiou Willy Lin, Kaizheng Wang, Yaqi Duan, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44975v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44975v1)

**Summary:** Large language models (LLMs) are increasingly used as synthetic stand-ins for human populations in market research, survey simulation, and social experiments. However, these LLM-based digital twins cannot reproduce the variation seen in human responses when the same prompt is repeated; instead their responses are concentrated on a few answers. We propose Energy Score POst-Training (ESPOT) to fine-tune LLMs to match the distribution of human responses to open-ended questions. The energy score bal...

---

### 9. Émery generative adversarial networks

**Authors:** Aleksandar Arandjelović

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44938v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44938v1)

**Summary:** We develop a generative adversarial framework for approximating semimartingales in the Émery topology using parametrized families of generators and discriminators defined in terms of neural networks. To characterize the resulting optimization problem, we construct two families of metrics inducing the Émery topology, one of which is based solely on terminal values of stochastic integrals. We show that the supremum defining each metric may be taken over the same countable family of elementary pred...

---

### 10. Echo State Networks for Time Series Forecasting: Literature Review and Bibliometric Analysis

**Authors:** Alexander Häußer

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44799v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44799v1)

**Summary:** Echo State Networks (ESNs) offer a way to model time series data using a recurrent reservoir and a trainable readout. This review examines how ESNs and related reservoir computing methods are represented in time series forecasting research. It combines a taxonomy of model design choices with a literature search on OpenAlex, title and abstract screening, bibliometric analysis, and classification of primary forecasting domains. The search covers publication dates from January 2001 through Septembe...

---

### 11. PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems

**Authors:** Amit Joshi, Bastien Maubert, Aniello Murano

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44690v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44690v1)

**Summary:** We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \em...

---

### 12. Learning from Few Extremes: Conformal Prediction Using L-Moments

**Authors:** Jihong Park, Yire Shin, Jeong-Soo Park

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44624v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44624v1)

**Summary:** Prediction intervals for very extreme quantiles often rely on only a few tail observations, leading to unstable upper bounds. To address this, recent work on extreme conformal prediction fits a generalized Pareto distribution (GPD) to the right tail of the calibration scores. It then builds the upper bound using the profile likelihood or the bootstrap, based on maximum likelihood estimation. These bounds keep the target coverage, but they are often overconservative, that is, much wider than need...

---

### 13. The Price of Joint Differential Privacy in Bandits

**Authors:** Chi Quan Luu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44592v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44592v1)

**Summary:** In a bandit problem with one new person per round, joint differential privacy (JDP) protects each person's data against all the others, who do not see that person's arm. Trace privacy is stronger: it protects the same data even if a log of all arms is visible. For $K\ge2$ arms, $T\ge K$ people, $0<\varepsilon\le1$ and $0<δ\le1/(100T)$, we show that the minimax regret under $(\varepsilon,δ)$-JDP is, up to logarithms of $K$, $T$ and $1/δ$, $\min\{T, (KT)^{1/2}+1/\varepsilon+\min\{K^{1/3}T^{2/3}, K...

---

### 14. Approximation of posterior distributions via modulation over equivalence classes

**Authors:** Francesco Pozza, Giacomo Zanella, Daniele Durante

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44544v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44544v1)

**Summary:** Recent improvements of classical posterior approximations range from targeted generalizations prioritizing tractability to highly flexible constructions achieving accuracy gains at higher computational cost and complexity. Motivated by the complementary strengths and limitations of these alternative directions, we introduce a novel framework that mediates between the two by exploiting a disintegrated representation of the target posterior over equivalence classes, chosen to induce tractable with...

---

### 15. Limited Relative Precision in Time Series Foundation Models: A Diagnosis on Nearly Deterministic Series

**Authors:** Yusuf Talha Başak, Yusuf Faruk Güldemir, Yousef Alkhanafseh, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44540v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44540v1)

**Summary:** The easiest series to forecast should be those that are almost completely determined by their past. We show that the neural forecasters we tested fail on exactly these series: on simulated autoregressive series of this kind, the avoidable error is larger than the noise itself in 50-95% of the forecasts of 18 public foundation models and in 24% of the forecasts of transformers that we trained on autoregressive processes, while Burg's classical method almost never fails. What these networks lack i...

---

### 16. A Convex Gaussian Min-Max Theorem for Matrix Variables

**Authors:** Reza Ghane, Vikrant Malik, Babak Hassibi

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44434v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44434v1)

**Summary:** The Convex Gaussian Min--max Theorem (CGMT) has been widely used to analyze the asymptotic performance of convex estimators. It relates a Primary Optimization (PO) involving a Gaussian matrix to a simpler Auxiliary Optimization (AO) involving two Gaussian vectors. In this paper, motivated by the connection between the CGMT and Approximate Message Passing (AMP), we extend this framework to matrix-valued optimization variables. In the proposed AO, the vector norms are replaced by the square roots ...

---

### 17. Decision-Entropy Modulus: Sharp Complexity Characterizations for Offline Bandits

**Authors:** Qiwei Di, Qingyue Zhao, Kaixuan Ji, et al.

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44285v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44285v1)

**Summary:** We study the minimax statistical complexity of offline bandit learning with a general reward function class $F \subset [-1, 1]^{A}$ over $K$ actions under a fixed behavior policy $μ\in Δ(A)$. Fixing the exploration distribution to $μ$ in the constrained PAC Decision-Estimation Coefficient (DEC) yields a single-radius offline DEC; we show that on every compact convex class it characterizes the $n$-sample minimax risk $R_n(F, μ)$ up to a $\log(eK)$ factor, and prove that this $Θ(\log K)$ separatio...

---

### 18. Which functions do neural networks get wrong? A census of small networks on Boolean functions

**Authors:** Miit Daga, Swarna Priya Ramu

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44259v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44259v1)

**Summary:** A neural network can fit every example shown and still be wrong on nearly every unseen one, and it is hard to tell whether data, code or the problem itself is to blame. Averaged over all problems, every learning method is right half the time, so each must fail on some; which ones is known mainly for single functions such as parity. We map where small networks fail over all 4.3 billion Boolean functions of four and five inputs, one per symmetry type, and show that most of their answers can be pre...

---

### 19. Proper Sample Compression Requires Exponential Size

**Authors:** Steve Hanneke, Amirreza Shaeiri

**Published:** 2026-12-28

🔗 [Paper](http://arxiv.org/abs/2612.44200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.44200v1)

**Summary:** A sample compression scheme is proper if the reconstructed hypothesis always belongs to the concept class. We prove that for every sufficiently large $d$, there is a countable binary concept class of VC dimension $d$ on a countable domain for which every proper scheme must retain $2^{Ω(d)}$ examples, even with an arbitrarily large but fixed amount of side information. The lower bound already holds for samples on which exactly one concept in the class agrees with the all-zero labeling. Together w...

---

### 20. Overlooked Tangential Dilemma in Continual Learning: Stability--Plasticity Dilemma in Projection and Regularization Methods

**Authors:** Htet Myat Thant Sin, Jing Wang, Atsushi Suzuki

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43795v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43795v1)

**Summary:** Continual learning aims to balance the dilemma between stability, retaining the knowledge learnt through previous tasks, and plasticity, performing well on new tasks. However, while existing continual learning methods primarily rely on projection or regularization, their inherent limitations have not been quantitatively characterized. Based on our novel decomposition of the stability-plasticity dilemma into tangential and normal components, this paper shows that projection-based and regularizati...

---

### 21. Mitigating parameter-induced uncertainty in autoencoder-based anomaly explanation

**Authors:** Yafei Shen, Yaning Liu, Zhechen Zhang, et al.

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43683v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43683v1)

**Summary:** With the widespread application of autoencoders in anomaly detection, providing reliable explanations for detected anomalies has become increasingly important for enhancing the credibility and practical utility of anomaly detection results. Most existing explanation methods rely on the learned parameters of autoencoders to quantify the contribution of individual features to an anomaly. However, in the presence of inherent noise in training data, different parameter configurations can achieve com...

---

### 22. Statistical Inference for Prompt-Dependent Pareto Ranking in Multi-Objective LLM Evaluation

**Authors:** Xiuqi Han, Yuantong Li, Zhan Li, et al.

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43646v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43646v1)

**Summary:** Large language models (LLMs) are increasingly evaluated across competing objectives, such as helpfulness, accuracy, and conciseness. The trade-offs among these objectives can vary substantially across prompts, and sampling uncertainty can fundamentally alter which models appear Pareto-optimal. We develop a statistical framework for prompt-dependent Pareto ranking in multi-objective LLM evaluation from noisy, vector-valued pairwise comparisons. We introduce a prompt-dependent multivariate Bradley...

---

### 23. Coupled Replay for Selective Inference After Agentic Data Analysis

**Authors:** Meimei Zhang, Xinang Li, Lu Li, et al.

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43409v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43409v1)

**Summary:** An independent permission check can make a data agent's chosen comparison costly to reproduce without changing the null distribution of the estimated effect given that choice. We ask whether the original grant can improve test power when replays request the same table at different steps. Coupled Replay uses the exact grant probabilities in the log to draw one threshold consistent with the first grant and gives each replay access when its own cumulative access probability reaches that threshold. ...

---

### 24. Infinite-Width Limit of Transformers via Tensor Programs

**Authors:** Tansheng Zhu, Jian Li

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43392v1)

**Summary:** Infinite-width limits provide tractable descriptions of neural network computations at random initialization. Tensor Programs (Yang, 2019) provide a common framework for such analyses, but their original attention formulation uses $1/n$-scaled scalar dot-products with dimensionality $n$, which differs from the standard $1/\sqrt{n}$ scaling (Vaswani et al., 2017). In this paper, we introduce a tensor program language with $1/\sqrt{n}$-scaled scalar dot-products to preserve the randomness of atten...

---

### 25. What Must Be Learned to Adapt? Decision-Directed Identification Under Environment Shift

**Authors:** Amit Thakur, Mukesh Singhal

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43326v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43326v1)

**Summary:** A robot may be able to choose a controller before it knows how its environment has changed. We call the problem of learning just enough to make that choice decision-directed identification. For each proposed decision, we characterize the environments in which its loss would exceed a specified tolerance. These alternatives yield a finite-confidence lower bound on the expected number of diagnostic probes, even when every pair of environments shares an acceptable decision and the full set shares no...

---

### 26. When Does Conformal Recalibration Improve Proper Scores? Exact MCB-DSC Decomposition, Break-Even Thresholds, Score-Guided Conformalization, and Cross-Modality Regimes

**Authors:** Valery Manokhin

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43267v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43267v1)

**Summary:** When does post-hoc conformal recalibration improve proper scoring rules, and when does finite-sample estimation error or discrimination loss degrade them? We establish a unified theory bridging conformal prediction and proper scoring rules across densities, intervals, distributions, and class probabilities. First, we formalize the exact miscalibration-discrimination (MCB-DSC) criterion: conformal recalibration strictly improves expected proper score $S$ if and only if $Δ\mathrm{MCB} > Δ\mathrm{D...

---

### 27. One More Fit Can Eliminate Variance Overestimation in Cross-Validated Model Comparison

**Authors:** Hongyi Luo, Qing Cheng, Daniel Cremers, et al.

**Published:** 2026-12-27

🔗 [Paper](http://arxiv.org/abs/2612.43100v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43100v1)

**Summary:** A standard cross-validation table scores each observation once, making a benign fold-wide shift in paired loss differences nearly indistinguishable from cross-fold error coupling. Keeping the original risk-difference estimate and realized fold-average target unchanged, any nonnegative table-only estimator with global expected variance control across symmetric algorithms incurs a worst-case expected variance ratio of at least about 4.52 on 10-fold additive shifts with 200 observations per fold. A...

---

### 28. CORNER: Sample-Efficient Assignment of Language Models in Agentic Workflows

**Authors:** Aymen Echarghaoui, Ramesh Johari, Emily Fox

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.43049v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43049v1)

**Summary:** Agentic workflows decompose a problem into stages, each of which can be run by a different language model. Using the most capable model at every stage can be too costly and may not be warranted as a lower-cost model may be sufficient for some stages. This motivates the search for a budget-aware assignment of models to stages. With $K$ stages and $L+1$ models there are $(L+1)^K$ model assignments to consider, and each must be run on many tasks to assess its quality. We ask how to find the best on...

---

### 29. When Does Learning to Predict Imply Learning to Explain? Sharp Guarantees for Global Feature Importance

**Authors:** Aleksandr Karakulev, Prashant Singh

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.43029v1) | 📄 [PDF](https://arxiv.org/pdf/2612.43029v1)

**Summary:** Is estimating feature importance harder than learning to predict? We compare the two tasks on the same $n$ examples labeled by an unknown binary rule. In both tasks we know the input distribution and the class of possible rules. A feature's contribution is the reduction in optimal squared prediction error when we observe it. We consider both a fixed order of observation and the average over all orders (Shapley values). We derive matching minimax bounds in terms of $n$, the number of features and...

---

### 30. Query Limits for Cost Reduction at Fixed Quality

**Authors:** Honghui Du, Xin Li, Zhiguang Liu, et al.

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42993v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42993v1)

**Summary:** We determine how many queries to a black-box policy are needed to lower its cost at fixed quality. Language model routers and cloud schedulers choose actions at changing prices, and the same quality would often cost less if each action were used when cheap. To find this saving, a wrapper around the policy must ask for its action probabilities at other prices, and each answer costs a call. If the means of $t$ quality measures must be kept per request, the exact threshold for a guaranteed saving i...

---

### 31. Robust gradient boosting for functional regression

**Authors:** Xiaomeng Ju, Matias Salibian-Barrera

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42991v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42991v1)

**Summary:** Scalar-on-function regression methods often rely on minimizing a squared loss function, resulting in predictors that are potentially highly sensitive to the presence of outliers in the training set. While robust estimation methods for functional regression have been proposed in the literature, they have some important limitations. On the one hand, many existing robust procedures are restricted to functional linear models, which fail to capture more realistic relationships between the response an...

---

### 32. An End-to-End Error Analysis of MeanFlow for One-Step Generative Modeling

**Authors:** Xiaoyu Wang, Yingli Wang, Lingjiong Zhu

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42909v1)

**Summary:** The MeanFlow model enables one-step generative modeling by learning the average velocity over a time interval. We establish a finite-sample Wasserstein error bound for the model trained with the original unweighted stop-gradient update. The fixed hidden layers of our neural network compute tensor-product quadratic B-splines. For a given destination time, we train only the constrained linear output layer using independent draws of data, time, and Gaussian noise. A characteristic energy identity c...

---

### 33. A coding interpretation of the EM algorithm

**Authors:** Cristian R. Rojas, Olga Varlakova

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42895v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42895v1)

**Summary:** The expectation-maximization (EM) algorithm can be understood as a search for the shortest description of the observed data. Starting from this idea, we derive EM and explain the origin of its $Q$-function, the monotone increase of the likelihood, and its convergence behavior. The same perspective leads naturally to variational Bayes. Two worked examples, one of which can be followed by hand, illustrate the main ideas.

---

### 34. Pair, Freeze, Correct: Auditing Model Updates with Few Reference Labels

**Authors:** Zhengtao Gui, Jingyi Guo, Weining Shen

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42867v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42867v1)

**Summary:** Evaluating a model update means estimating the performance change between the old and new versions. Reference labels are costly, so a small sample receives them while a cheap proxy scores all responses. Applying single-system methods separately to each version and subtracting the estimates splits the budget and ignores that both versions answer the same prompts. Paired estimators exploit this dependence but leave open which pairs to label. We propose pair-freeze-correct: it stratifies response p...

---

### 35. PolicyPFN, a Pretrained Transformer for Estimating Policy Effects from Panel Data

**Authors:** Atta ul Mustafa

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42840v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42840v1)

**Summary:** Estimates of policy effects often depend on the method used. This paper introduces PolicyPFN, a transformer pretrained on approximately 43 million simulated panels that estimates the effect of a policy in a new panel without further training. The model predicts the outcomes that treated units would have experienced in the absence of the policy and reports the estimated effect with a 90 percent interval. Its accuracy is evaluated by assigning placebo policies, whose true effect is zero, to 23 pub...

---

### 36. Layer Dynamics in the Steady State of SGD

**Authors:** Jun Li

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42779v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42779v1)

**Summary:** Stochastic gradient descent (SGD) has been modeled by stochastic differential equations (SDEs), which describe how the parameter distribution evolves. In a deep neural network (DNN), signals are processed through layers, so the effect of SGD noise on each layer, and how the layers interact, are of interest.   This work studies how the gain of each layer, a measure of the average amplification of its inputs, responds to perturbations of the weights. We show that minibatch noise tends to lower the...

---

### 37. Counterfactual Advantage-Guided Thompson Sampling for High-Dimensional Feature Selection

**Authors:** Yuan Le, Xi Lin

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42752v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42752v1)

**Summary:** High-dimensional feature selection under nonlinearity, pairwise interactions, and collinearity remains challenging. Existing sequential reinforcement-learning and Thompson-sampling selectors face three coupled bottlenecks: (i) costly repeated cross-validated wrapper or Markov chain Monte Carlo (MCMC) fits alongside linear surrogate misspecification, (ii) myopic blindness to pure pairwise interactions without noise contamination, and (iii) credit-assignment failure from temporal-difference (TD) a...

---

### 38. Multi-Source Transfer Learning via Selective Latent Graph Fusion

**Authors:** Xin Chen, Jason Klusowski, Mladen Kolar, et al.

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42739v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42739v1)

**Summary:** Multi-source transfer can improve estimation from a small target sample, provided one selects informative sources and limits harmful influence. We develop selective latent graph fusion, which jointly fits task parameters and a latent buffer while selecting which source fusion edges to retain. Whereas direct target-hub fusion allows harmful-source effects to accumulate at the target, routing sources through a data-free latent buffer protects the target via a single edge that bounds displacement f...

---

### 39. Robust Conformal Selection under Fine-Label Shift

**Authors:** Seungjin Choi

**Published:** 2026-12-26

🔗 [Paper](http://arxiv.org/abs/2612.42479v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42479v1)

**Summary:** Conformal selection uses labeled calibration data from a source population to identify targets among unlabeled candidates from a test population while controlling the false discovery rate (FDR). This guarantee can fail when the mix of non-target classes changes, even if non-targets are equally common in both populations. When features are grouped into cells, fine-label shift allows class proportions to change while cell probabilities within each class remain fixed. Two test populations can then ...

---

### 40. The Do-No-Harm Contract: Towards Modular Updating in Machine Learning Pipelines

**Authors:** Axel Benyamine, Eugène Berta, Alain Durmus, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42330v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42330v1)

**Summary:** Machine learning systems are increasingly assembled into pipelines, particularly in agentic systems, where the outputs of one model are consumed by other models and by decision makers. Each module in such a pipeline is updated on its own schedule, often silently, and an update that improves a module by its own metric can degrade the systems that depend on it. We study this general problem in an idealized setting involving a module that issues probabilistic forecasts that are used by downstream d...

---

### 41. Does the Mask Know Where to Cut? Separating Topology from Weight Placement in Rewiring Nulls

**Authors:** Riccardo Bertamini, Selin Atayeva, Corrado Calamita, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42318v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42318v1)

**Summary:** Rewiring null models are widely used to test whether the pattern of connections in a weighted network matters. Yet rewiring changes both the connections and the weights assigned to them, so the resulting statistic combines topology with weight placement. We show that this statistic decomposes into wiring and placement terms, provide an exact finite-sample test for placement, and separate placement variance from rewiring variance. The construction applies the null's weight rule to the observed to...

---

### 42. High-Accuracy Sampling by Smoothing and Terminal Rejection

**Authors:** Qixuan Sun

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42296v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42296v1)

**Summary:** We study sampling from a composite log-concave distribution $π\propto \exp(-f\circ K - g)$ on $\mathbb{R}^d$ using only separate evaluations and single-block proximal maps of $f$ and $g$, together with matrix-vector products with $K$ and $K^\top$. Smoothing the two blocks via Moreau envelopes yields a differentiable potential but biases the stationary distribution. Our algorithm, Terminal-Rejection BPS (TR-BPS), simulates the Bouncy Particle Sampler on a quadratic-peeled Moreau surrogate, applie...

---

### 43. An Order-Optimal Second-Order Algorithm for Nonconvex--Concave Minimax Optimization

**Authors:** Yan Guo, Zi Xu

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42152v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42152v1)

**Summary:** In this paper, we propose an accelerated proximal cubic regularization (APCR) algorithm for nonconvex--concave minimax problems. The dual feasible set is compact and convex, and the joint gradient and Hessian are Lipschitz continuous. Without assuming strong concavity in the dual variable, we prove that APCR finds a point at which the gradient norm of the Moreau envelope is at most $\eps$ in $O(\eps^{-18/7})$ full-Hessian oracle calls for fixed positive problem parameters. We further establish a...

---

### 44. SPIN-BO: Source-Guided Protein-Protein Interaction Discovery for New Targets

**Authors:** Chenyu Bi, Yun Wang, Xiaowen Xie, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42104v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42104v1)

**Summary:** Protein engineering often requires optimizing a common mutational library against multiple interaction partners, but experimentally mapping a complete interaction landscape for every new partner is costly. Existing landscapes from related partners offer valuable prior knowledge, yet transferring this knowledge is challenging because shared mutational trends coexist with partner-specific effects. We introduce SPIN-BO, a source-guided Bayesian optimization framework for discovering high-response v...

---

### 45. Is Quantile Temporal-Difference Learning Minimax Optimal in Wasserstein Distances?

**Authors:** Zijie Cheng, Xiang Li, Yang Peng, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42101v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42101v1)

**Summary:** In distributional reinforcement learning, quantile temporal-difference learning (QTD) is a model-free method for approximating the distribution of the discounted return under a given policy using $m$ quantiles per state. In this paper, we investigate whether its last iterate can attain minimax rates for estimating the fixed point of the quantile-projected distributional Bellman operator. We propose rank-dependent QTD, which assigns larger step sizes to more extreme quantiles. Under synchronous s...

---

### 46. Conditional Flow Matching: Statistical Guarantees and Stability of Generation

**Authors:** Ding Huang, Ting Li, Jian Huang

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.42058v1) | 📄 [PDF](https://arxiv.org/pdf/2612.42058v1)

**Summary:** When does accurate velocity regression imply accurate conditional generation? We analyze additive interpolation from a Gaussian reference using independent covariate--response pairs. We construct a ReLU velocity class with uniform response stability that retains the joint estimation rate for response-Lipschitz population fields. For loss weights with integrable reciprocal, this rate transfers to squared Wasserstein error. Under exponential tails and Hölder regularity, the rate depends on the int...

---

### 47. Inverse Propensity Weighting for In-Context Treatment Effect Estimation

**Authors:** Shaul Tolkowsky, Shon Mendelson, Bar Ezra Gafniel, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.41970v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41970v1)

**Summary:** A tabular foundation model can estimate a treatment effect by predicting each outcome with and without treatment. In observational data, treatment assignment can reveal baseline risk. A model that uses treatment as a proxy for that risk can predict outcomes accurately while misestimating the effect. We introduce ITFM (Inverse Propensity Weighting for Tabular Foundation Models), a method for selecting examples under a fixed context budget. ITFM estimates treatment propensities on the available sa...

---

### 48. The Origin Matters: Optimal Approximation for Monotone Submodular Maximization with Feasible Queries

**Authors:** Mohammad Pedramfar, Vaneet Aggarwal

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.41940v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41940v1)

**Summary:** Gradient methods for monotone DR-submodular maximization over a convex set attain $1-1/e$ when they may query the objective on segments from the origin. When every query must be feasible, their worst-case guarantee over general convex sets is only $1/2$, and Pedramfar et al. (2023) conjectured that this gap cannot be closed. We prove the query-complexity form of this conjecture and determine the optimal coefficients for objectives with weak diminishing-returns parameter $γ\in(0,1]$ and curvature...

---

### 49. Spatial Localized Approach for LLM Watermarks Detection under Human Edits

**Authors:** Saptaswa Manna, Eeshan Modak, Shubhada Agrawal, et al.

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.41934v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41934v1)

**Summary:** Detecting watermarked text generated by large language models is challenging when the text is partially edited by humans, resulting in a sparse and unevenly distributed watermark signal. These difficulties are amplified under high-temperature generation, where increased sampling randomness flattens token distributions and substantially reduces the effectiveness of global detection statistics. We propose a localized score-based detection method that addresses these challenges by concentrating on ...

---

### 50. Simultaneous risk certification and robustness to distributional shift for scenario decisions

**Authors:** Giuseppe C. Calafiore

**Published:** 2026-12-25

🔗 [Paper](http://arxiv.org/abs/2612.41884v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41884v1)

**Summary:** In the scenario approach, the sample used to compute a decision also serves to bound its risk of constraint violation. In this paper, we show that the same sample can also certify the robustness of the decision to distributional shift, as measured by the Wasserstein distance. We determine the exact worst-case risk over a Wasserstein ball centered at the sampling law, in terms of the probabilities that perturbations of each size cause violations. We then construct a distribution-free confidence b...

---

