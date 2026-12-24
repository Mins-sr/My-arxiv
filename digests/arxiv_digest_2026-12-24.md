# arXiv Daily Digest - 2026-12-24

Total papers: 350

---

## cs.AI

**50 papers**

### 1. Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work

**Authors:** Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39769v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39769v1)

**Summary:** Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, but the agent is still given this task alone, whereas in real use such a request arrives in the middle of other work. We build a simulated food-delivery platform and run six classic experiments on obedience, conformity and helping in three forms: the original procedure, a stand-alone task transposed t...

---

### 2. MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula

**Authors:** Yen-Jen Wang, Shuying Deng, Haozhe Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39768v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39768v1)

**Summary:** We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures. While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average. Closing these remaining failures within minutes is difficult because failed clips vary across random seeds...

---

### 3. Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict

**Authors:** Jihyuk Byun, Jungmyung Wi, Geewook Kim

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39754v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39754v1)

**Summary:** Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H2WA, a benchmark of 283 tasks...

---

### 4. New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis

**Authors:** Shang Li, Muheng Li, Mohan Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39749v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39749v1)

**Summary:** We asked two teams of AI agents to tighten the ground-state energy bound for the 76-orbital model of nitrogenase's iron-molybdenum cofactor (FeMoCo). Although the exact energy is unknown, each trial wavefunction gives a verifiable upper bound. One team discovered response compression, a method for choosing orbitals in density matrix renormalization group (DMRG) calculations. Small-scale DMRG selects a reference determinant. Coupled-cluster amplitudes then guide orbital rotations and ordering to ...

---

### 5. Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses

**Authors:** Lennart Röstel, Johannes Pitz, Leon Sievers, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39744v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39744v1)

**Summary:** We study purely tactile, goal-conditioned in-hand reorientation: a multi-fingered robotic hand manipulates an object to a desired goal pose using only joint position and torque measurements, without vision. Unlike prior work, we give the agent no information about the initial object pose, so it must identify the pose through manipulation before it can reorient the object, all without dropping it. Our agent combines a learned particle-filter state estimator with a reinforcement learning policy co...

---

### 6. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts

**Authors:** Hongbo Zhao, Fanhu Zeng, Mingkun Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39741v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39741v1)

**Summary:** Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important for merging: \textit{(i)} apparent sparsity under low-precision representation, an...

---

### 7. The Harness: One Agent Harness for Anything that Acts

**Authors:** Sihan Xu, Zilin Wang, Hui Shen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39739v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39739v1)

**Summary:** Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodimen...

---

### 8. Auditing language models trained to deny their behaviors: What statement likelihoods reveal

**Authors:** Yosef Sokol

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39708v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39708v1)

**Summary:** Developers and auditors need to detect behaviors that language models were trained to deny. Current auditing techniques typically require either prompting the model to generate revealing text or accessing its internal activations. We present a black-box method that requires neither, and we evaluate it in four preregistered experiments. Given a list of candidate hidden behaviors, we write one-sentence statements describing each one, compute the model's token log-probabilities for them relative to...

---

### 9. EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback

**Authors:** Vijayaraghavan Murali, Shubham Ugare, Pengcheng Yin, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39703v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39703v1)

**Summary:** Reinforcement learning (RL) with execution feedback has improved coding agents on public benchmarks, where each task comes with a test. Such feedback could help agents adapt to languages and frameworks underrepresented in their training data. In proprietary codebases, however, most real-world editing tasks come without tests. Even when available, tests can miss a common consequence of unfamiliarity with the codebase: invalid API calls on unexecuted paths. We present EditRL, which adapts coding a...

---

### 10. ResearchTree: Measuring the Research Horizon of Language Models

**Authors:** Zechen Zhang, Yikun Ding, Junkai Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39702v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39702v1)

**Summary:** How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper. The model under test answers every problem independently, and a judge scores each answer against the paper's derivation beneath it. Two measurements follow. ...

---

### 11. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

**Authors:** Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39699v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39699v1)

**Summary:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled d...

---

### 12. Session Master Kit: Running a Long-Lived Autonomous Loop

**Authors:** Leszek Sliwko

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39690v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39690v1)

**Summary:** Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions...

---

### 13. WSDM Cup: Writing Agents for Community Notes

**Authors:** Brad Miller, Nikil Selvam, Jay Baxter, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39668v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39668v1)

**Summary:** Community Notes is a crowd-sourced fact-checking system that allows contributors to annotate misleading information without relying on centralized editorial control. Following launch on X, platforms including Facebook, Instagram, TikTok and YouTube have adopted similar approaches, sometimes displacing professional fact-checkers. Contributors rate proposed notes, often containing one or two sentences with supporting links. An open-source algorithm identifies notes rated Helpful from different per...

---

### 14. Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability

**Authors:** Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39664v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39664v1)

**Summary:** LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across six models, five benchmarks, and a grid of temperature and top-$p$ values. Our analysis reveals a sharp disconnect between accuracy and stability: within the commonly used temperature range of $0 \leq T \leq 1$, benchmark ...

---

### 15. Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention

**Authors:** Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39658v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39658v1)

**Summary:** A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features wi...

---

### 16. From Artificial Intelligence to Synthesized Intelligence: Toward Honest, Capable, and Deterministic Cognition

**Authors:** Kevin McNamara

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39655v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39655v1)

**Summary:** Contemporary artificial intelligence systems compress the surface regularities of human-generated data and continue them with remarkable fluency, yet routinely generate plausible but fabricated content. Recent theoretical work has hardened this into formal bounds: calibrated language models must hallucinate at rates bounded below by training-data singleton statistics; generative error is at least as hard as validity classification while prevailing benchmarks reward confident guessing over absten...

---

### 17. Expert Learning and Aggregation for ECG Classification: Accurate Without Pre-training

**Authors:** Ya Zhou, Mengyu Duan, Xiangjie Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39629v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39629v1)

**Summary:** Deep learning has substantially advanced automated electrocardiogram (ECG) analysis, with recent approaches increasingly leveraging large-scale pretraining. However, large-scale pretraining often requires substantial training data and computational resources. In this work, we propose ELA-ECG, a two-stage framework that combines expert learning and aggregation for ECG classification without relying on large-scale pretraining. In the first stage, we develop tailored training strategies for xresnet...

---

### 18. Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence

**Authors:**  Venus Team, Weizhi Chen, Sunhao Dai, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39625v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39625v1)

**Summary:** As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and Agent-Venus-35BA3B) spanning diverse agentic domains alongside corresponding execution...

---

### 19. SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models

**Authors:** San Kim, Jihyun Lee, Yejin Jeon, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39601v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39601v1)

**Summary:** Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observe...

---

### 20. Recovering identifiable principal eigenvectors: sparsity, regularized autoencoders, and independent principal component analysis (part I: linear perspective)

**Authors:** Fahdi Kanavati, Lucy Katsnith

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39595v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39595v1)

**Summary:** Principal component analysis (PCA) is intrinsically connected to linear autoencoders. This connection does not disappear when autoencoders are regularized. In this manuscript, we present a view for understanding regularized autoencoders, including sparse autoencoders, through PCA. This begins with understanding when linear PCA fails to be identifiable. Linear PCA recovers orthonormal principal eigenvectors of the covariance matrix by successively maximizing projected variance, resulting in uncor...

---

### 21. Improving Speech Recognition with Deep Cross-Layer Attention and Encoder Looping

**Authors:** Amit Kumar Singh Yadav, Kratika Bhagtani, Robert Xu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39586v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39586v1)

**Summary:** In Transformer- and Conformer-based speech recognition models, each encoder block processes the output of the preceding block. When a speaker is far from the microphone, or speaking in a noisy environment, subtle acoustic features are important for recognizing the speech. We show that these frame-level acoustic features are, on average, harder to predict from the last encoder block than from the first. To address this, we propose Deep Cross-Layer Attention (DCA) to give later blocks access to sp...

---

### 22. Intuit-WAM: An Intuition-First World Action Model That Predicts Only What Its Memory Lacks

**Authors:** Haoyi Zhang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39582v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39582v1)

**Summary:** A world action model (WAM) predicts how a scene will evolve together with the actions of the robot, and this prediction makes every decision expensive. The cost is uniform, whereas the need for prediction is not: a WAM computes as much for a situation that it has handled many times as for a situation that is new. Existing accelerations shorten the computation inside the WAM or learn a switch that skips its prediction, so that the fast path remains a part of the WAM and the switch often requires ...

---

### 23. OcMAE: Ocean Masked Autoencoders for Biogeochemistry Prediction

**Authors:** Zuchuan Li, Kaishan Song, Changyou Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39547v1)

**Summary:** Learning from sparse labeled data remains a central challenge in machine learning. While large-scale pretraining has driven major advances in domains such as computer vision and natural language processing, its potential for scientific data remains largely unexplored. We introduce Ocean Masked Autoencoders (OcMAE), a self-supervised framework that learns representations from large-scale satellite observations spanning 2003-2023 to improve downstream prediction tasks in ocean biogeochemistry. OcM...

---

### 24. NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents

**Authors:**  NextDuplex Team, Zheqian Chen, Jiaqiang Hong, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39541v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39541v1)

**Summary:** Telephone customer-service agents operate over narrowband channels with background bystander speech, mid-utterance pauses, overlapping turns, and strict real-time latency budgets. Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulations diverge once two agents respond differently, preventing matched turn-level comparisons. We present NextDuplex, a three-tier benchmark for Chinese contact-center voice agents. Tier P1 benchmarks nine standalone tasks sp...

---

### 25. From Observed Trade-Offs to Learned Behavior in Autonomous Driving

**Authors:** Mohammad Elayan, Yongju Kim, Soyoung Ahn, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39539v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39539v1)

**Summary:** Autonomous vehicles (AVs) in mixed traffic face a fundamental tension: risk, flow, and smoothness compete at every timestep, and the right balance depends on context. Most control approaches collapse this tension into a single scalar objective shaped by engineering judgment. This paper takes a different path. We extract behavioral trade-offs from naturalistic AV trajectory data, formalize them as an empirical Pareto surface, and let a reinforcement learning agent discover how to navigate them. S...

---

### 26. ChromaMirrorHub and CycleARC: Geometric, Chromatic, and Forward-Inverse Inductive Biases for Pure-Scratch Visual Abstract Reasoning

**Authors:** Harish Santhanalakshmi Ganesan

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39531v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39531v1)

**Summary:** Pure-neural models trained from scratch on ARC-AGI-1 and ARC-AGI-2 offer a compact alternative to frontier LLMs,   yet single-grid task-token models hide hundreds of millions of per-puzzle embedding parameters and overfit   few-shot demos, while generic Transformers lack geometric reflection priors, cross-pair color equivariance, and   bidirectional verification. We introduce ChromaMirror-Hub + CycleARC, a pure-scratch (29.4M parameters; no   pretrained LLM, DSL, or puzzle-ID table) multi-pair H...

---

### 27. Provably Unforgettable RL: Formal Guarantees for Mitigating Catastrophic Forgetting in Continual Reinforcement Learning

**Authors:** Maksim Anisimov, Matthew Wicker, Francesco Belardinelli

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39528v1)

**Summary:** In continual reinforcement learning (CRL), it is often important to reduce the risk of losing the agent's previously acquired skills, commonly known as catastrophic forgetting. Most existing methods attempt to solve this problem with heuristics based on regularisation, replay or policy architecture. Instead, we propose a method which provides formal guarantees for catastrophic forgetting mitigation when training one shared policy without access to old-task data. We introduce Provably Unforgettab...

---

### 28. Modelling Trust through Interaction: Value-Based Reasoning for Trust Evaluation

**Authors:** Filip Cano, Tomasz Zurek, Thomas A. Henzinger

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39527v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39527v1)

**Summary:** Trust in multi-agent systems is often represented as a single reputation score, obscuring its task-dependent, relational, and belief-based nature. This paper introduces a formal framework for modelling trust through repeated interactions under partial observability. The framework distinguishes trust, understood as a trustor's evolving belief, from trustworthiness, represented through three latent dimensions: competence, benevolence, and integrity. The interaction process is formulated as a parti...

---

### 29. Assessing the capabilities of modern LLMs for Guarani: From tokenization to language understanding, reasoning, and speech recognition

**Authors:** Jorge Saldivar, Marvin Aguero, Luca Cernuzzi

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39523v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39523v1)

**Summary:** Advances in multilingual language models have considerably expanded the range of languages and tasks addressed by natural language processing (NLP) technologies. However, the unequal representation of languages in NLP research and AI development continues to limit the extent to which these advances benefit low-resource languages. This paper presents a comprehensive empirical assessment of contemporary AI technologies for Guarani, an indigenous, low-resource language in NLP. Through four independ...

---

### 30. S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor

**Authors:** Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39510v1)

**Summary:** Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a compute-investment problem and show theoretically that probability calibration and...

---

### 31. The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains

**Authors:**  Fidian Team, Ahmad Beirami, Mert Cemri, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39507v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39507v1)

**Summary:** Frontier agent leaderboards and optimization pipelines assume that official benchmark verifiers accurately measure task success. We test this assumption across 20 frontier agent benchmarks and 17 frontier models over ~50,000 rollouts, introducing a reference Oracle (agentic verification with human-in-the-loop expert review, ~94% accuracy) to audit official grades. Official grading rejects 31% of valid solutions (69% Recall) while 20% of accepted solutions are invalid (80% Precision), and only 5 ...

---

### 32. Arguing with a Peer or an AI? Designing an LLM-driven Argumentation Agent to Foster Critical Thinking

**Authors:** Chenyang Wang, Filippo Forte, Léane Wettstein, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39477v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39477v1)

**Summary:** Enabling students to argue a position can foster higher-order thinking skills such as critical thinking. However, educators often struggle to scale argumentation exercises, especially in large classes, due to limited class time, difficulties in matching suitable peers, and students' reluctance to genuinely disagree. We present ArgueSpark, an LLM-powered agent designed to support peer-argumentation exercises. ArgueSpark engages students in structured argumentative dialogue by presenting opposing ...

---

### 33. RadFACETS: A Multi-Modality Resource of Physician Ratings of Generated Reports for Validating Report Evaluation Metrics

**Authors:** Johannes Moll, Jean-Philippe Corbeil, Ruochen Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39475v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39475v1)

**Summary:** Report generation now extends beyond chest X-ray to CT, MRI, ultrasound and histopathology. However, the automatic metrics used to evaluate these reports were mostly designed, trained and validated on chest X-ray reports, and their validity for other modalities is largely untested. No public expert-annotated set rates both the overall quality and individual aspects of system outputs from several modalities and body regions with one rubric. We present RadFACETS, a resource for developing and vali...

---

### 34. FPDou: Mastering DouDizhu with Fictitious Play

**Authors:** Hongming Zhang, Fengshuo Bai, Sijia Cui, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39450v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39450v1)

**Summary:** DouDizhu is a challenging three-player imperfect-information game involving competition and cooperation. While existing reinforcement learning (RL) methods have achieved strong performance, they typically rely on heuristic designs that overlook the non-stationary nature of three-player simultaneous learning, which fundamentally hinders best-response convergence. To address this, we introduce FPDou, a principled self-play algorithm that draws inspiration from Generalized Weakened Fictitious Play ...

---

### 35. BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models

**Authors:** Xiyao Wang, Peijiang Yuan, Haoran Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39449v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39449v1)

**Summary:** Compressing a vision-language model's visual key-value (KV) cache before subsequent questions arrive can discard fine-grained details needed in later turns. BatonKV allocates visual KV along the grouped-query attention (GQA) head dimension: a static binary mask retains every visual position on selected KV groups and four uniform spatial anchors on remaining groups, keeping all text KV intact with zero online selection overhead. To select groups offline from 24 GUI and 24 document answer-only pro...

---

### 36. Where to Place a Rank-One Update in a Frozen Looped Language Model

**Authors:** Haoyuan Zhu, Jie Zhang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39444v1)

**Summary:** Where should a trainable update act in a frozen language model that runs the same block twice? We fit separate rank-one maps between the two loops of Ouro-1.4B and just before readout. Each map has 4,096 trainable parameters, and the two runs for each seed share initial values, training batches and a schedule of 1,250 steps. On 1,000 sealed addition problems, teacher-forced exact match averages 90.33% between loops, 81.73% before readout and 81.40% without an update. The earlier placement gains ...

---

### 37. Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors:** Zihao Guo, Yiding Shi, Xia Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39417v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39417v1)

**Summary:** Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP ...

---

### 38. SPM-Nav: Persistent Space--Portal Memory for Zero-Shot Object Navigation

**Authors:** Yi Liu, Hongda Zhang, Zhongxue Gan, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39390v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39390v1)

**Summary:** Zero-shot object navigation requires long-horizon search in unseen environments, where effective decisions depend on both target likelihood and accumulated search history. However, existing spatial representations often leave search evidence and progress fragmented, limiting the persistence and reuse of search experience across revisits. To address this issue, SPM-Nav presents a zero-shot object navigation framework centered on Persistent Space-Portal Memory. Each Space maintains a persistent re...

---

### 39. Coordinating Domain-Specialized LLM Agents for Multi-City Travel Planning

**Authors:** Yaoxin Wu, Yue Yu, Hexiang Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39379v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39379v1)

**Summary:** Multi-city travel planning is a tightly coupled, multi-scale decision problem requiring mobility, accommodation, and activity choices to remain jointly feasible under temporal, spatial, budget, and user-specific constraints. We propose a structured agentic framework that explicitly coordinates these interdependent decisions while separating semantic reasoning from deterministic execution. Domain-specialized LLM agents select from grounded candidates and encode their choices, alternatives, eviden...

---

### 40. Benchmarking Tool-Grounded Intent Classification of Multimodal Agents with Everyday Requests and Twin Tools

**Authors:** Jungmyung Wi, Jihyuk Byun, Geewook Kim

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39366v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39366v1)

**Summary:** Users rarely name the tool they need. They write "take the hat off my cat," not "run object removal." An agent in a real service must map such a request to an action over a long tool list: call the right tool, ask a question, say it cannot help, or answer directly, for instance from an attached image, video, or audio file. We call this tool-grounded intent classification. Real tool lists make it hard because they are long and contain twins, tools that differ in one property, such as object remov...

---

### 41. With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay

**Authors:** Mattia Tamiazzo, Tommaso Danieli, Simone Milani

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39364v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39364v1)

**Summary:** Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accurac...

---

### 42. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate

**Authors:** Guanxu Chen, Qihao Lin, Jingyi Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39353v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39353v1)

**Summary:** We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting further enables agents to iterate on their own improvement methods. The Unified Gate ...

---

### 43. BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail

**Authors:** Aravind S, Harsh Kasyap

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39352v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39352v1)

**Summary:** Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent, therefore, read different texts. A note appended to the description for the normaliz...

---

### 44. FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving

**Authors:** YongShun Wang, Yong Ma

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39343v1)

**Summary:** Serving long-context agents and multi-thousand-step reasoning models requires offloading historical KV caches beyond GPU HBM, yet same-layer (d=0) sparse selectors leave physical NVMe SSD random-read latency fully exposed on the decode critical path.   While continued pre-training systems hide SSD latency via a 1.5-layer post-attention (2-M) lookahead window and an 18 B/tok/layer single shared key head, we find that distilling such cross-head-collapsed keys onto a 100% frozen dense GQA backbone ...

---

### 45. Contrastive Learning via Geometric Variational Analysis of Score Landscapes

**Authors:** Weikun Zhou, Haiqing Fu, Yu Zang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39334v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39334v1)

**Summary:** We study contrastive learning in tasks where predictions are selected from a learned score landscape and correctness is defined by task-specific tolerances. We develop a geometric bridge from these tolerances to parameter-space learning directions, providing a task-derived reference for evaluating comparison-based updates. Specifically, we quantify the extent of acceptable hypotheses that outrank all unacceptable alternatives, turning the model's realization of task tolerance into a regional obj...

---

### 46. Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems

**Authors:** Kashyap Manjusha, Murali Emani

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39325v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39325v1)

**Summary:** AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerators, connected through vendor-specific scale-up links and competing scale-out networks. However, when does such heterogeneity improve performance under an equal-power budget, and how sensitive are conclusions to modeling fidelity? We develop a constraint-aware analytical evaluator that captures vendor-specific connectivity restrictions, inter-partit...

---

### 47. Strategic Planning for Full Clearances in Chinese Eight-Ball Billiards

**Authors:** Dehan Yuan, Yixuan Li, Lifan Mei

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39292v1)

**Summary:** Clearing a billiard table requires both accurate shot execution and careful planning of ball order and cue-ball positioning. In Chinese Eight-Ball (Heyball), players can pocket the balls in their assigned group in any order, and the easiest shot is not necessarily the best choice for completing a clearance. Moreover, even when the intended ball is successfully pocketed, small execution errors may alter the final cue-ball position and affect subsequent shot selection. We present a decision suppor...

---

### 48. Evolvable Out-Of-Distribution Detection

**Authors:** Haiyun Yao, Tingting Yu, Rui Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39268v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39268v1)

**Summary:** Out-of-distribution (OOD) detection is crucial for the reliable deployment of machine learning models. Traditional methods typically rely on fixed knowledge acquired during training, which limits their ability to generalize across diverse and unpredictable OOD scenarios encountered in real-world deployment. To address this limitation, we propose a novel framework that enables OOD detectors to continuously evolve and learn from test environments after deployment. Our approach represents OOD knowl...

---

### 49. Rethinking Inference Acceleration for Instruction-Based Image Editing: Disentangling Quality, Fidelity, and Computational Cost

**Authors:** Aman Mussa, Yuan Gao, Jiawen Wu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39266v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39266v1)

**Summary:** Editing a photo from a written instruction with Qwen-Image-Edit-2511 takes about 80s on one A800 GPU. Four families of training-free methods reduce this computation: fewer steps, caching, fewer guidance branches and fewer tokens. A speedup over the full sampler alone, however, does not show whether a method improves on simply taking fewer steps at the same latency. We compare these methods with the original sampler at fewer steps and similar measured latency on Qwen-Image-Edit-2511 and FLUX.2-kl...

---

### 50. MV-JEPA: A World Model for Planning across Observation Conditions

**Authors:** Kaibo Xiang, Qingfeng Liu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39254v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39254v1)

**Summary:** Goal-conditioned planning can fail when the current observation and the goal image differ in camera pose or background, even if the world model has encountered both observation conditions during training. We propose the Multi-View Joint-Embedding Predictive Architecture (MV-JEPA), a latent world model for planning across observation conditions. The key idea is cross-view prediction. Given synchronized views of a trajectory, MV-JEPA makes a single action-conditioned prediction per view at each ti...

---

## cs.CL

**50 papers**

### 1. Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work

**Authors:** Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39769v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39769v1)

**Summary:** Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, but the agent is still given this task alone, whereas in real use such a request arrives in the middle of other work. We build a simulated food-delivery platform and run six classic experiments on obedience, conformity and helping in three forms: the original procedure, a stand-alone task transposed t...

---

### 2. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

**Authors:** Yuxuan Zhang, Yiwen Xie, Haoxiang Cao, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39766v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39766v1)

**Summary:** Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that matches its appearance and behavior. The agent can revisit the reference website throughout development but has no access to its source code. We evaluate reconstructions using 46,916 hidden tests covering page responses, v...

---

### 3. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts

**Authors:** Hongbo Zhao, Fanhu Zeng, Mingkun Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39741v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39741v1)

**Summary:** Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important for merging: \textit{(i)} apparent sparsity under low-precision representation, an...

---

### 4. Marlin: Recurrent KV Memory for Looped Language Models

**Authors:** Konstantinos Sarantinos, Gregory Sarantinos

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39723v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39723v1)

**Summary:** Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden stat...

---

### 5. Auditing language models trained to deny their behaviors: What statement likelihoods reveal

**Authors:** Yosef Sokol

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39708v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39708v1)

**Summary:** Developers and auditors need to detect behaviors that language models were trained to deny. Current auditing techniques typically require either prompting the model to generate revealing text or accessing its internal activations. We present a black-box method that requires neither, and we evaluate it in four preregistered experiments. Given a list of candidate hidden behaviors, we write one-sentence statements describing each one, compute the model's token log-probabilities for them relative to...

---

### 6. The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer

**Authors:** Talal Ashraf Butt, Muhammad Iqbal

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39682v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39682v1)

**Summary:** Retrieval-augmented models can be steered to a wrong answer by poisoned passages. Recent defences resist this by drawing on what the model knows without retrieval, most simply by stating its closed-book answer in the prompt. That answer helps only on questions the model knows. Elsewhere it is the model's own error, and it can pull the model away from correct passages. None of the defence evaluations we found splits clean-passage accuracy by what the model knows, and an average over all questions...

---

### 7. Learning Efficient Linguistic Protocols for Agent Communication

**Authors:** Zheng Wei Lim, Ivan Titov

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39676v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39676v1)

**Summary:** Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs. We propose Efficient Linguistic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of communication efficiency: sender output length, receiver processing effort, and architecture...

---

### 8. Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability

**Authors:** Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39664v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39664v1)

**Summary:** LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across six models, five benchmarks, and a grid of temperature and top-$p$ values. Our analysis reveals a sharp disconnect between accuracy and stability: within the commonly used temperature range of $0 \leq T \leq 1$, benchmark ...

---

### 9. Interpretable Speaker Verification via a Structured Speaker World Model

**Authors:** Yang Liu, Florian Pinel, Li Wan, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39660v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39660v1)

**Summary:** Speaker verification (SV) typically compresses an utterance into a discriminative embedding, providing limited access to the speech factors and temporal structure underlying the representation. We instead formulate SV through a structured speaker world model, where frozen self-supervised speech observations are mapped to speaker-, content-, and environment-oriented latent states whose temporal evolution is explicitly predicted. To promote factor selectivity without directly supervising latent se...

---

### 10. Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence

**Authors:**  Venus Team, Weizhi Chen, Sunhao Dai, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39625v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39625v1)

**Summary:** As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and Agent-Venus-35BA3B) spanning diverse agentic domains alongside corresponding execution...

---

### 11. Polyphase Looped Language Models

**Authors:** Zekun Wang, Shijie Geng, Huiyuan Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39608v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39608v1)

**Summary:** A language model can be viewed as a latent-variable model that infers a latent state from the context and decodes the next token from it. Looped language models use looping as an inductive bias for this inference. They apply one block of layers to the latent state repeatedly, so that the state converges before the next token is decoded, in the hope of better reasoning. No matter how many rounds the loop runs, the state it converges to is a point estimate of the latent state. People, in contrast,...

---

### 12. Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning

**Authors:** Eran Nahum, Alaa Maalouf

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39602v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39602v1)

**Summary:** Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT). Moreover, prior studies report substantially different benefits of SDFT: on the same model and task, one reports 11.1 points less forgetting than SFT, while...

---

### 13. SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models

**Authors:** San Kim, Jihyun Lee, Yejin Jeon, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39601v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39601v1)

**Summary:** Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observe...

---

### 14. Positional Inference for Stronger Attacks on Language Models

**Authors:** Chia Wei Fong, Matthew Wicker

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39591v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39591v1)

**Summary:** Optimization-based adversarial attacks on large language models (LLMs) perform coordinate descent over a fixed set of token positions. While seminal works focus exclusively on suffix-based attacks, recent studies suggest that inserting tokens into alternate positions (prefix and infix) can achieve higher attack success rates (ASR). Although methods that move beyond suffixes often improve ASR, their position selection usually relies on architecture-dependent heuristics. We cast position selection...

---

### 15. Improving Speech Recognition with Deep Cross-Layer Attention and Encoder Looping

**Authors:** Amit Kumar Singh Yadav, Kratika Bhagtani, Robert Xu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39586v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39586v1)

**Summary:** In Transformer- and Conformer-based speech recognition models, each encoder block processes the output of the preceding block. When a speaker is far from the microphone, or speaking in a noisy environment, subtle acoustic features are important for recognizing the speech. We show that these frame-level acoustic features are, on average, harder to predict from the last encoder block than from the first. To address this, we propose Deep Cross-Layer Attention (DCA) to give later blocks access to sp...

---

### 16. Majstroj: Benchmarking Machine Translation from Classical Chinese into Esperanto with Limited Parallel Data

**Authors:** Junhong Liang, Bochuan Li

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39538v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39538v1)

**Summary:** Esperanto was designed as a neutral second language, and translation into it makes a text available to readers of many first languages on equal terms. Machine translation resources for Esperanto, however, pair it with European languages, and no public benchmark pairs it with Classical Chinese, a language that leaves implicit much of what Esperanto grammar must mark. We introduce Majstroj, a benchmark of 6,194 parallel sentence groups from four foundational works of early Chinese philosophy, the ...

---

### 17. Assessing the capabilities of modern LLMs for Guarani: From tokenization to language understanding, reasoning, and speech recognition

**Authors:** Jorge Saldivar, Marvin Aguero, Luca Cernuzzi

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39523v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39523v1)

**Summary:** Advances in multilingual language models have considerably expanded the range of languages and tasks addressed by natural language processing (NLP) technologies. However, the unequal representation of languages in NLP research and AI development continues to limit the extent to which these advances benefit low-resource languages. This paper presents a comprehensive empirical assessment of contemporary AI technologies for Guarani, an indigenous, low-resource language in NLP. Through four independ...

---

### 18. S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor

**Authors:** Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39510v1)

**Summary:** Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a compute-investment problem and show theoretically that probability calibration and...

---

### 19. RadFACETS: A Multi-Modality Resource of Physician Ratings of Generated Reports for Validating Report Evaluation Metrics

**Authors:** Johannes Moll, Jean-Philippe Corbeil, Ruochen Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39475v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39475v1)

**Summary:** Report generation now extends beyond chest X-ray to CT, MRI, ultrasound and histopathology. However, the automatic metrics used to evaluate these reports were mostly designed, trained and validated on chest X-ray reports, and their validity for other modalities is largely untested. No public expert-annotated set rates both the overall quality and individual aspects of system outputs from several modalities and body regions with one rubric. We present RadFACETS, a resource for developing and vali...

---

### 20. E-LongRAG: Adaptive Post-Retrieval Filtering for Efficient Long-Context Retrieval-Augmented Generation

**Authors:** Pranav Vinodh

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39410v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39410v1)

**Summary:** Retrieval-Augmented Generation (RAG) faces a trade-off between preserving multi-document context and controlling inference cost. Short-passage retrieval (100-300 tokens) fragments multi-hop evidence, while LongRAG (~4,000-token chunks) improves recall at the cost of long prompts, high pre-fill latency, and distractor noise. We present E-LongRAG, a post-retrieval filtering pipeline that separates coarse retrieval from prompt construction. It combines multi-passage pooled dense indexing with Okapi...

---

### 21. Toward autonomous curation of large-scale thermoelectric plot data

**Authors:** Yifan Sun, Zhi Li, Heyang Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39387v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39387v1)

**Summary:** Reliable machine learning and data-driven discovery of thermoelectric materials need large amounts of experimental data. In thermoelectrics, much of this data is locked in plots in papers, and digitizing them by hand is prone to error and cannot keep pace with the growing literature. Here we show for the first time, using 50 literature-style figures redrawn from real experimental data, that language models can extract thermoelectric plot data with high accuracy. Closed models are more accurate t...

---

### 22. Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model

**Authors:** Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39360v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39360v1)

**Summary:** We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents, Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public, synthetic and private school data and then trained with three small rounds of reinforcement learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against 49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead over Typhoon ...

---

### 23. BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail

**Authors:** Aravind S, Harsh Kasyap

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39352v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39352v1)

**Summary:** Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent, therefore, read different texts. A note appended to the description for the normaliz...

---

### 24. myFineNER: A Fine-Grained Burmese NER Benchmark with Transformer Models and Multilingual LLM Evaluation

**Authors:** Hein Min Thu, Phoo Phoo Thit, Pyae Bhone Moe, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39351v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39351v1)

**Summary:** Burmese Named Entity Recognition (NER) remains challenging due to limited annotated resources, ambiguous word boundaries, lack of capitalization, and fine-grained semantic distinctions. We introduce myFineNER, a fine-grained Burmese NER benchmark with parallel POS annotation, covering 18 entity types across formal news-style and spoken/colloquial Burmese. The corpus contains 4,918 sentences, labeled with an LLM-assisted pipeline and then corrected token-by-token by native speakers. Inter-annotat...

---

### 25. Evaluating Domain-Specific Language Models for Medical Report-Trial Linkage on a Large Expert-Curated Dataset: A Case Study on Schizophrenia Trials

**Authors:** Joshua Oehms, Alessandro Rodolico, Juraj Vladika, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39258v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39258v1)

**Summary:** In evidence-based medicine, published reports on clinical trials are often never linked to their corresponding trial, a gap that undermines the systematic reviews and meta-analyses built on this evidence. Because no suitable benchmark existed to study this problem, we constructed one from a Cochrane-originating schizophrenia study-based register, spanning 23,696 reports and 16,125 trials, and use it to evaluate state-of-the-art general-purpose and biomedical embedding models under a realistic, n...

---

### 26. From Static Compression to Query-Adaptive Representation for Efficient Visual Document Retrieval

**Authors:** Ao Zhou, Zechen Sun, Zhiwei Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39255v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39255v1)

**Summary:** Visual document retrieval aims to efficiently identify fine-grained query-relevant evidence from long and visually rich documents. Multi-vector retrieval models are effective at localizing such evidence through fine-grained late interaction, but storing and matching hundreds of vectors per page incurs substantial memory and computation costs. Existing compression methods reduce this overhead through pruning or merging, yet the resulting page representations are typically fixed during offline ind...

---

### 27. Does Reasoning Really Make LLMs Safer? A Capability-Dependent Study under Adversarial Inference

**Authors:** Po-Hsuan Wen, Jia-Chi Liou, Zhi-Yi Chin, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39218v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39218v1)

**Summary:** Explicit reasoning is increasingly promoted as a test-time safety mechanism, on the intuition that a model that "thinks before answering" will catch and refuse harmful requests. We show this intuition is wrong as often as it is right: whether structured reasoning helps or hurts depends on model scale within a family and differs across families, and end-to-end metrics hide why. Freezing one structured trace and reusing it across all Best-of-N (BoN) candidates, we separate whether a model keeps it...

---

### 28. How Many Lives Does Your Cat Have? On the Objective Evaluation of Cross-Lingual Knowledge Collapse in LLMs

**Authors:** Katharina Sommer, Fabian Karl, Florian Matthes

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39187v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39187v1)

**Summary:** Cross-lingual consistency is widely treated as a desirable property in large language models (LLMs), yet many answers objectively differ across languages (e.g., proverbially, a cat has nine lives in English but seven in German). Evaluating models solely for language-invariant answers therefore risks penalizing or overwriting local knowledge with dominant defaults. Unlike benchmarks expecting translated answers or probing country-cued customs, we introduce a native-speaker-validated benchmark of ...

---

### 29. Taming the Wild Evolution: Aligning Multi-Modal Temporal Knowledge Graphs

**Authors:** Runhao Zhao, Weixin Zeng, Ziqian Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39186v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39186v1)

**Summary:** Multi-modal temporal knowledge graphs (MTKGs) store multi-modal knowledge that evolves over time. MTKGs from different sources are often incomplete, making entity alignment essential for integrating distributed knowledge. However, existing alignment methods assume that the attributes of an entity are static or observed at the same time, whereas in MTKGs the multi-modal information of an entity (e.g., images, text, audio, and video) is recorded at different times and differs between sources. We i...

---

### 30. MARPLE: Large Language Models Are Scalable Robot Policy Learners

**Authors:** Shijie Lian, Dongnan Gui, Bin Yu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39169v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39169v1)

**Summary:** Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations. However, scaling this approach across embodiments presents several challenges, including heterogeneous action spaces, redundant supervision in dense trajectories, and the computational cost of autoregressive action generation. We introduce MARPLE, a unified framework for learning robot policies through next-waypoint prediction. MARPLE uses synchronous Eu...

---

### 31. ufakzeka-2: Building and Evaluating a 1.5B-Parameter Turkish-First Language Model

**Authors:** Sait Furkan Teke

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39131v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39131v1)

**Summary:** ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turkish chat, tool calling, answering from a given text, spoken replies and maths, keeping seven stages as weight blends chosen by paired tests and ending with a self-contrast preference pass against...

---

### 32. Multilingual LLM Judges Reward Agreement with the Prompt's Language

**Authors:** Hyunjung Byun, Minkyoung Kim, Yoonhyuk Choi, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39126v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39126v1)

**Summary:** LLM judges label preference data and rank models across languages, and may favor English. Earlier comparisons often let language vary with correctness or content, so they cannot tell English preference from prompt agreement. We separate the two with content-matched responses and a prompt-only intervention in 22 judge configurations and 23 language subsets. Translating only the prompt into English, with both responses fixed, raises selection of a fully English response from 1.5-3.9% to 71.0-76.4%...

---

### 33. The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training

**Authors:** Di Yin, Junru Lu, Xinyi Dai, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39124v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39124v1)

**Summary:** Training corpora drawn from the same sources can supply different supervision. Extracting a table as prose may retain its values but lose their units. Keeping a search result in an agent's context does not require training the model to predict that result. We survey how such decisions shape text and visual data for pretraining and mid-training, including continued pretraining and annealing. For text, we examine web pages, specialist documents, books, code, and synthetic corpora, followed by mult...

---

### 34. Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents

**Authors:** Can Wang, Haoran Chen, Yicheng Liu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39101v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39101v1)

**Summary:** A deep research agent receives an open-ended task, that is, the pairing of a query and a rubric, retrieves multi-source evidence, and writes a long answer that can be checked. Training commonly uses the rubric-item pass rate as the trajectory reward. After the dataset is fixed, once a task is mastered, the scores of trajectories on that task pack together, and the relative update in the group becomes weak. Existing methods mostly rewrite only the rubric items while keeping the original query, to...

---

### 35. Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding

**Authors:** Kai Syun Hou, James Kwok

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39087v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39087v1)

**Summary:** Parallel drafters such as DFlash achieve state-of-the-art speedups in speculative decoding. However, they are target-specific because they condition on the hidden states of the target LLM. Training a new drafter from scratch for every target is costly, while new LLMs are released frequently. We therefore propose DraftPort, a simple method that reuses trained DFlash drafters for new targets. With a small calibration set, DraftPort learns an affine map from the new target's hidden states to those ...

---

### 36. Production Debiasing of Open Multilingual MoE Models: Same-Base Distillation, Orthogonal Merging, and Safety Recovery

**Authors:** Yunho Maeng

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39059v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39059v1)

**Summary:** Aligning compact Mixture-of-Experts models for multilingual neutrality requires suppressing biased assertions and evasive refusals without eroding safety or degrading tool calling, translation, and knowledge. We present LarsAI (Qwen4-35B-A3B-LarsAI, Apache 2.0), an open en/ko/zh adaptation of Qwen4-35B-A3B (3B active) trained on one 128 GB workstation. Rather than distilling from frontier APIs, we generate neutral examples from a same-base model with reduced refusal conditioned on fact notes, fi...

---

### 37. Answer Graders in LLM Math Reasoning Repositories

**Authors:** Ehsan Rassekh

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39009v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39009v1)

**Summary:** Research on mathematical reasoning with large language models (LLMs) depends on answer graders: small programs that decide whether a model answer matches the reference answer. These programs are often copied from one repository to another. This paper studies 57 popular repositories; grader files are found in 25 of them. Copies are rarely edited after they are added, and 12 of the 25 repositories contain a file that calls eval(), a pattern linked to a published vulnerability. Graders from differe...

---

### 38. AttEv-DE: A dataset on the attention to climate-related events abroad in German news from 2000 to 2024

**Authors:** Brielen Madureira, Andreas Niekler, Mariana Madruga de Brito

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39006v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39006v1)

**Summary:** This paper releases AttEv-DE, a novel dataset of attention to worldwide climate-related events in German news. It comprises time series of daily observations from 250+ news outlets for (wild)fires, floods and landslides in 209 countries from 2000 to 2024, grouped into more than 23k news events and various attention measures. With this contribution, we offer the community a ready-to-use resource that does not require the creation or replication of elaborate text processing pipelines. The paper de...

---

### 39. HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs

**Authors:** Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38990v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38990v1)

**Summary:** Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive by gathering resources, crafting weapons, building shelter, and hunting animals. We immerse the target agent in a swarm of red- and blue-team agents. Red-team agents introduce evaluation pressure by suggesting that the t...

---

### 40. From Linear Sequences to Conceptual Graphs: Structural Topology of Chain-of-Thought Reasoning in Large Reasoning Models

**Authors:** Tushar Abhishek, Anant Khandelwal, Manish Gupta

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38979v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38979v1)

**Summary:** Large reasoning models (LRMs) emit long chain-of-thought (CoT) traces, yet it is unclear which structural properties separate valid derivations from meandering failures. We introduce Reasoning Flow Networks (RFN), which split a mathematical reasoning trace into steps, label each step with one of 12 functional roles, and summarize the trace through three views: (1) Sequence view of role proportions, entropy, and diversity, ignoring step order; (2) Markov Transition Graph giving the probability th...

---

### 41. DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation

**Authors:** Andrew Brown, Christopher Baker, Karen Rafferty, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38955v1)

**Summary:** Purpose: We present DocLayout-MM-RAG Bench, a provenance-linked benchmark for evaluating retrieval-augmented generation (RAG) over visually structured documents across document-structure representation, supporting-evidence retrieval, and answer generation. Methods: The benchmark contains 80 reports and 1,559 evidence-linked question-answer instances. Six layout systems are evaluated against a human-refined reference representation, retrieval is assessed across lexical, dense, structure-aware, mu...

---

### 42. Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)

**Authors:** Yael Baron, Eran Shachar, Shai Rozenberg, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38937v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38937v1)

**Summary:** Large language models accept contexts of hundreds of thousands of tokens, but serving them at that length remains costly: the key-value (KV) cache grows linearly with the input, so memory, not model quality, is often what bounds the context a deployment can afford. KV cache eviction reduces that cost by retaining only part of the cache, but most methods fix the retained budget, or a cumulative-attention target, before the prompt is seen. We propose using attention statistics produced during pref...

---

### 43. FRED-SemBench: Evaluating Semantic Reliability in LLM Access to Macroeconomic Data

**Authors:** Wilson Wang, Chandler Han, Peter Zhang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38919v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38919v1)

**Summary:** Access to authoritative financial data does not ensure semantically correct answers: a language model may retrieve a valid observation associated with the wrong series, transformation, unit, or temporal interpretation. We introduce FRED-SemBench, a 200-question benchmark candidate over independently selected Federal Reserve Economic Data (FRED) concepts that separates retrieval failures from semantic data-access failures. We also instantiate Iris, an ontology-backed semantic layer whose versione...

---

### 44. LFBx: A Fluency Benchmark from Post-Edits and Synthetic Distractors for 23 European Languages

**Authors:** Tapio Nojonen, Maria Barrett, Jonathan Burdge, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38906v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38906v1)

**Summary:** We introduce the Multilingual Lingsoft Fluency Benchmark (LFBx), which tests whether models identify the most fluent continuation in context. It uses professional post-edits of machine-translated EU legal summaries in 23 European languages. We create a linguistically motivated definition of fluency and manually identify fluency-only post-edits in eight languages. We then extend coverage to the remaining 15 languages using LLMs with in-context learning. LFBx consists of two tasks: continuation-sc...

---

### 45. Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling

**Authors:** Shuyao Xu, Xinyu Zhu, Wei-Lin Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38896v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38896v1)

**Summary:** Language agents are increasingly deployed in complex environments, and every deployment leaves behind trajectories. Rebuilding the environment for post-training, as reinforcement learning requires, is often impractical: it may be proprietary, involve real users, or be too expensive to run again. Environment-free learning, which improves an agent from these trajectories alone, is therefore an important problem. A natural approach is to relabel the trajectories: at every step, a teacher shows what...

---

### 46. Acting Less, Solving Well: Benchmarking Resource Allocation in Tool-Augmented Reasoning

**Authors:** Anzhe Lyu, Liuji Chen, Qiang Liu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38889v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38889v1)

**Summary:** Accuracy alone cannot tell whether a tool-augmented language model reached a correct answer economically or through many unnecessary calls. We present ALSW (Acting Less, Solving Well), a resource-allocation benchmark of 2,000 questions in five categories, each assigned one of four empirical resource levels by how often five reference models solve it under tiered output-token and tool-call budgets. Our metric, QScore, gives incorrect answers no credit and discounts correct answers that exceed the...

---

### 47. Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training

**Authors:** Thomas De Min, Dawid J. Kopiczko, Stéphane Lathuilière, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38888v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38888v1)

**Summary:** Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two checkpoints. We propose a different way to approach this problem, investigating how the ...

---

### 48. Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers

**Authors:** Prabal Gupta

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38874v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38874v1)

**Summary:** Historical archives preserve thousands of diplomatic and personal letters written in substitution ciphers, and many remain unread. Automated decipherment is hard when the ciphertext has no boundaries between cipher elements. It gets harder when one cipher element can stand for more than one letter, several cipher elements can stand for the same letters (homophones), and others stand for no letters at all (nulls and word breaks). Existing tools generally expect segmented ciphertext. We present an...

---

### 49. SymbolicLight V3: Native Activation-Sparse Dual-Path Language Modeling, Gaussian Sparsity Fixed Points, and Cross-Tier Hardware Execution

**Authors:** Ting Liu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38845v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38845v1)

**Summary:** Activation sparsity speeds up language decoding only when zero inputs are omitted from arithmetic and memory traffic while preserving model quality. SymbolicLight V1 (arXiv:2605.21333) trained at high sparsity but ran slower on dense GPUs, whereas SymbolicLight V2 (arXiv:2609.09772) lowered fixed-checkpoint FPGA/ARM energy while trailing a same-budget dense GPT-2 194M control by ~18% in perplexity. We present SymbolicLight V3 (197.45M parameters), a natively pre-trained three-site activation-spa...

---

### 50. The Style-Authorship Trade-off: Stopping Contrastive Content-Robust Authorship learning before style degrades

**Authors:** Javier Huertas-Tato, Adrián Girón, Pablo Miralles-González, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38836v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38836v1)

**Summary:** While contrastive authorship learning teaches effective style representations, there is a misalignment between style and authorship. Prior work frequently points out that models wrongly correlate authorship with topic preference but few look at a degrading style direction. Authorship embeddings have plenty applications in fields such as education, forensics and humanities; thus computational understanding of their numerical representation holds strong significance to the academic community. We p...

---

## cs.CV

**50 papers**

### 1. SolarWM-Lite: Less Is More for Interactive World Models

**Authors:** Junchao Huang, Shengju Qian, Zixin Zhang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39765v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39765v1)

**Summary:** Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional training, teacher-forced training, and DMD. We present SolarWM-Lite, a training framework, and SolarWM-H3-Lite, its 33B camera-controlled world model. For data, we curate 67k clips, under 5% of a 1.43M-clip corpus, balancing event-rich dynamics, aligned audio, and clean camera motion. This reduces FVD by 23% with one-fift...

---

### 2. ALBUM: Asset Localization By Unified Matching

**Authors:** Huachen Gao, Xin Zhang, Youjia Zhang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39740v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39740v1)

**Summary:** We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a sha...

---

### 3. The Harness: One Agent Harness for Anything that Acts

**Authors:** Sihan Xu, Zilin Wang, Hui Shen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39739v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39739v1)

**Summary:** Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodimen...

---

### 4. Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation

**Authors:** Qinfeng Xiao, Chenhan Jiang, Wenyi Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39734v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39734v1)

**Summary:** Frontier MLLMs excel at structured mechanical CAD modeling, yet how well they transcribe arbitrary, in-the-wild 3D objects into artist-grade procedural code remains unclear. To bridge this gap, we introduce Code2Object across three core contributions. First, we construct Code2Object-Bench for wild-to-procedural 3D coding over 368 artist-authored assets across 11 categories, 40 subcategories, and diverse modeling styles, totaling 1,104 tasks with paired 3D ground truth under Multi-view-to-3D (MV-...

---

### 5. TriCycleJEPA: Committing Skeleton Tokens to a Recurrent Tri-Modal Human State

**Authors:** Xinshun Wang, Yangting Lin, Jincheng Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39669v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39669v1)

**Summary:** Autoregressive skeleton models unify 3-D pose estimation, forecasting and in-betweening through discrete code generation. We present TriCycleJEPA, which couples code commitment with a recurrent human state trained by tri-modal joint-embedding prediction. Frame-level transitions advance the state, and joint-level corrections incorporate selected codes. Two training-only cycles across motion, pose-indexed appearance and language predict frozen target representations. At inference, state readouts a...

---

### 6. Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention

**Authors:** Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39658v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39658v1)

**Summary:** A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features wi...

---

### 7. SPAR: Learning VLM Risk from Structured Peer Agreement

**Authors:** Yuyang Liu, Meng Cao, Jian Zhang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39637v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39637v1)

**Summary:** Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when the...

---

### 8. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs

**Authors:** Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39604v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39604v1)

**Summary:** Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix. In contrast, our core idea is to shift video editing from pixels to execu...

---

### 9. On the Transmission of Image Quality Cues in Vision Encoders

**Authors:** Jiangcan Jia, Zihan Gu, Anran Ding, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39597v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39597v1)

**Summary:** No-reference image quality assessment relies on localized perceptual cues that recognition encoders discard. We study how intermediate quality representations reach a pretrained encoder's output and how quality supervision alters that transmission. Through counterfactual weight transplants between CLIP and its quality-adapted counterpart under a fixed output pipeline, we uncover a transfer reversal: localized updates that improve external quality ranking in the frozen backbone degrade transfer w...

---

### 10. When the Data Pipeline Decides the Architecture: A Controlled Study of Mask Conditioning for Dermoscopic Lesion Classification

**Authors:** Anastasia Agafina, Dmitry Ryabtsev, Hadi Saleh, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39584v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39584v1)

**Summary:** Segmentation-then-classification is a common medical-imaging pipeline, justified in dermoscopy by a documented failure mode: classifiers latch onto background skin, rulers and ink marks instead of the lesion. A predicted mask should suppress those cues, yet the evidence is thin: few mechanisms, single runs, in-distribution data only. We compare twelve ResNet50 configurations: an image-only baseline, nine mask-conditioning mechanisms, and two pre-specified controls (a mask-free attention module, ...

---

### 11. WorldVerse: Any Views To Compose, One World To Traverse

**Authors:** Yuxue Yang, Chenjie Cao, Yisu Zhang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39578v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39578v1)

**Summary:** Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organiz...

---

### 12. EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS

**Authors:** Florian Hahlbohm, Linus Franke, Lukas Radl, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39566v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39566v1)

**Summary:** Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volu...

---

### 13. When Where Obscures What: Positional Shortcuts in Masked Image Modeling

**Authors:** Gabriel Y. Arteaga, Marius Aasan, Athinoulla Konstantinou, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39544v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39544v1)

**Summary:** Masked image modeling trains visual representations by predicting teacher features at hidden patch locations, but absolute position offers a shortcut that does not require visual content. We show that this shortcut shapes prototype assignments in state-of-the-art self-supervised learning paradigms and influences how the prototype vocabulary is learned. To address this, we introduce a training-time intervention that learns a low-dimensional positional subspace and suppresses its contribution to t...

---

### 14. ChromaMirrorHub and CycleARC: Geometric, Chromatic, and Forward-Inverse Inductive Biases for Pure-Scratch Visual Abstract Reasoning

**Authors:** Harish Santhanalakshmi Ganesan

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39531v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39531v1)

**Summary:** Pure-neural models trained from scratch on ARC-AGI-1 and ARC-AGI-2 offer a compact alternative to frontier LLMs,   yet single-grid task-token models hide hundreds of millions of per-puzzle embedding parameters and overfit   few-shot demos, while generic Transformers lack geometric reflection priors, cross-pair color equivariance, and   bidirectional verification. We introduce ChromaMirror-Hub + CycleARC, a pure-scratch (29.4M parameters; no   pretrained LLM, DSL, or puzzle-ID table) multi-pair H...

---

### 15. Variational Imaging with Total Deep Variation: A Foundational Regularizer for Inverse Problems

**Authors:** Johannes Hertrich, Erich Kobler, Lisa Krimbacher, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39524v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39524v1)

**Summary:** Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regularizers work with any forward model but have lagged behind in performance. We close this gap by extending total deep variation (TDV) to a noise-conditioned smooth energy model and train it on denoising alone with a bilevel scheme. It can be applied to any inverse problem by plugging in the correspo...

---

### 16. Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models

**Authors:** Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39485v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39485v1)

**Summary:** A crater lit from one side looks like a dome lit from the other. Humans resolve this ambiguity by assuming that light comes from above. We show that many monocular depth foundation models behave as if they made the same assumption, and that this has a practical cost. Maps and orthophotos are shown north up, so at northern latitudes the Sun is near the bottom of the image, and some of these models turn ridges into valleys. We use orbital images of Mars and the Moon and aerial images of Earth, whe...

---

### 17. Glassmaker: Reconstructing Complex Transparent Objects From Images

**Authors:** Yue Yin, Dylan Campbell

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39476v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39476v1)

**Summary:** Reconstructing transparent objects from posed images is challenging because refraction violates straight-line multi-view consistency. Even everyday objects, like a glass of white wine, can be complex, due to strong refraction, multiple transparent materials, and tinting. Here, internal interfaces are difficult to infer from appearance alone, and refracted rays are highly sensitive to small changes in geometry, making local optimization highly dependent on initialization and prone to converge to ...

---

### 18. Before the Question Arrives: Causal Evidence Budgeting for Streaming Video Understanding

**Authors:** Xusheng He, Wei Liu, Zhengkang Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39466v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39466v1)

**Summary:** Streaming video understanding is crucial for AI systems to interpret dynamic environments, yet providing accurate, real-time responses remains challenging. Models must process a growing visual history within limited context and memory budgets. Existing methods reduce this pressure through visual-token compression or key-value (KV) cache management, but they often fix what to retain at frame arrival, before considering earlier and later evidence together. Such early decisions can discard evidence...

---

### 19. SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation

**Authors:** Sicheng Yang, Hongqiu Wang, Haipeng Zhou, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39464v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39464v1)

**Summary:** Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary...

---

### 20. BevGAN: Generative Fisheye Cross-View Transformers

**Authors:** Rania Benaissa, Antonyo Musabini, Rachid Benmokhtar, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39462v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39462v1)

**Summary:** Current parking assistance and monitoring systems synthesize Bird Eye View (BEV) images to improve drivers visibility. These BEV images are created using a popular perspective transform called Inverse Perspective Mapping (IPM), which projects pixels of surround-view images captured by onboard fisheye cameras onto a flat plane. However, IPM faces challenges in accurately representing objects with varying heights and seamlessly stitching together the projected surround-views due to its reliance on...

---

### 21. S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes

**Authors:** Kang Du, Teng Yan, Chaozheng Guo, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39461v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39461v1)

**Summary:** Drones routinely survey the same area at different times of day. We aim to reconstruct such a scene once and re-render it at any time within the captured span, with cast shadows that follow the sun. This requires an albedo with minimal cast-shadow contamination and a sun direction determined by time rather than fitted to the pixels: methods that absorb changing light into a flexible sky or a per-image appearance code can reproduce the inputs while leaving the sun non-physical, so relighting to a...

---

### 22. Beyond Annotator Agreement: A Calibrated Three-Family Ensemble with Crop Refinement for Solar Filaments

**Authors:** Vedran Hrabar

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39455v1)

**Summary:** This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observations. On the training labels, one annotator scored against another reaches a Panoptic Quality (PQ) of only 0.34. Post-processing is calibrated on pooled out-of-fold maps, apart from one cut set by leaderboard probes, and each change is compared against a matching control. In the $\texttt{final}$ vari...

---

### 23. BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models

**Authors:** Xiyao Wang, Peijiang Yuan, Haoran Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39449v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39449v1)

**Summary:** Compressing a vision-language model's visual key-value (KV) cache before subsequent questions arrive can discard fine-grained details needed in later turns. BatonKV allocates visual KV along the grouped-query attention (GQA) head dimension: a static binary mask retains every visual position on selected KV groups and four uniform spatial anchors on remaining groups, keeping all text KV intact with zero online selection overhead. To select groups offline from 24 GUI and 24 document answer-only pro...

---

### 24. Plug-in Posteriors: From Point Estimates to Structured and Interpretable Uncertainty

**Authors:** Teo Deveney, Ivor Simpson, Neill Campbell

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39430v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39430v1)

**Summary:** Reconstructions from imaging inverse-problem solvers typically come with little or no usable notion of uncertainty. In this work we propose plug-in posteriors, a lightweight postprocessing method that can be added to any baseline reconstruction method to provide accurately structured and interpretable uncertainty quantification. Our method defines a local prior distribution, that is specified around an existing reconstruction and endows it with a learned, data-geometry-aware Gaussian trained to ...

---

### 25. AlignDet: Adaptive Geometric Alignment for High-IoU Object Detection

**Authors:** Yihao Yang, Shuxiao Li

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39426v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39426v1)

**Summary:** High-precision object localization remains challenging for two-stage detectors: on MS COCO, a 12-epoch Cascade R-CNN baseline reaches 57.0% AP50 but only 41.4% AP75, reflecting a persistent gap under strict localization criteria. We attribute this bottleneck to two structural limitations: (i) cross-scale feature misalignment in the detection neck, where element-wise fusion cannot reconcile mismatched semantic abstraction and spatial localization demands across object scales; and (ii) scale-insen...

---

### 26. Temporal Prediction and Perception-Guided Compression of Roadside LiDAR Features for Cooperative 3D Detection and Tracking

**Authors:** Zhenwei Yang, Ruiguo Liu, Yibo Ai, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39400v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39400v1)

**Summary:** Roadside LiDAR provides geometric information on vehicles that are occluded or outside the field of view of an onboard camera. During transmission, a moving vehicle may travel several meters from its observed position. In this article, we propose a temporal prediction and perception-guided compression method for cooperative 3D detection and tracking under a limited message budget. Given a scheduled query time, the roadside unit estimates a velocity field from two successive scans. A learned gate...

---

### 27. Toward autonomous curation of large-scale thermoelectric plot data

**Authors:** Yifan Sun, Zhi Li, Heyang Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39387v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39387v1)

**Summary:** Reliable machine learning and data-driven discovery of thermoelectric materials need large amounts of experimental data. In thermoelectrics, much of this data is locked in plots in papers, and digitizing them by hand is prone to error and cannot keep pace with the growing literature. Here we show for the first time, using 50 literature-style figures redrawn from real experimental data, that language models can extract thermoelectric plot data with high accuracy. Closed models are more accurate t...

---

### 28. SAIL-JEPA: Bounded Latent Cost Augmentation for Nonlinear Predictive Control of Autonomous Sailboats under Plant Mismatch

**Authors:** Cosimo Distante

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39384v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39384v1)

**Summary:** When can a learned forecast change a sailing decision, and does that change improve navigation? SAIL-JEPA uses a joint-embedding predictive architecture to forecast vessel motion over 20\,s for candidate rudder and wingsail flap commands. A physical model screens the commands. A convex quadratic fitted to their forecast scores augments the nonlinear predictive control objective. Bounding its coefficients limits which physical preferences can be reversed before flap trim. In six-degree-of-freedom...

---

### 29. M2E: Lightweight Motion-to-Emotion Inference for Edge-Oriented Micro-Expression Recognition

**Authors:** Jing He, Minghui Zhang, Tingting Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39371v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39371v1)

**Summary:** Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial resource overhead and offering limited process-level interpretability. In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional...

---

### 30. Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model

**Authors:** Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39360v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39360v1)

**Summary:** We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents, Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public, synthetic and private school data and then trained with three small rounds of reinforcement learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against 49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead over Typhoon ...

---

### 31. Contrastive Learning via Geometric Variational Analysis of Score Landscapes

**Authors:** Weikun Zhou, Haiqing Fu, Yu Zang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39334v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39334v1)

**Summary:** We study contrastive learning in tasks where predictions are selected from a learned score landscape and correctness is defined by task-specific tolerances. We develop a geometric bridge from these tolerances to parameter-space learning directions, providing a task-derived reference for evaluating comparison-based updates. Specifically, we quantify the extent of acceptable hypotheses that outrank all unacceptable alternatives, turning the model's realization of task tolerance into a regional obj...

---

### 32. Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset

**Authors:** Zhuoyu Wu, Wenhui Ou, Qinchen Wu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39286v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39286v1)

**Summary:** Endoscopic polyp segmentation models are commonly trained as still-image segmenters, yet their clinical deployment faces video-style failures caused by camera displacement, motion blur, transient defocus, and quality fluctuation. Static augmentation can diversify appearances, but it still treats each manual mask as an isolated supervision event. We propose MEPVA, a motion-cued pseudo-video augmentation framework that turns one static image-mask pair into a short mask-consistent episode with cont...

---

### 33. Spatial Supervision from Reference Masks for 3D Hippocampal Segmentation under Limited Training Budgets

**Authors:** Filippo Focaccia, Luca Bergamin, Fabio Aiolli, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39278v1)

**Summary:** Hippocampal segmentation supports measurements of structure size and shape, but expert annotations are costly and three-dimensional training can be computationally demanding. We study whether geometry already present in a small set of reference masks can make supervision more effective under limited training budgets. Four auxiliary objectives emphasize boundary membership, signed changes between neighboring predictions, classwise signed distance, and depth-weighted class errors. They require no ...

---

### 34. Rethinking Inference Acceleration for Instruction-Based Image Editing: Disentangling Quality, Fidelity, and Computational Cost

**Authors:** Aman Mussa, Yuan Gao, Jiawen Wu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39266v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39266v1)

**Summary:** Editing a photo from a written instruction with Qwen-Image-Edit-2511 takes about 80s on one A800 GPU. Four families of training-free methods reduce this computation: fewer steps, caching, fewer guidance branches and fewer tokens. A speedup over the full sampler alone, however, does not show whether a method improves on simply taking fewer steps at the same latency. We compare these methods with the original sampler at fewer steps and similar measured latency on Qwen-Image-Edit-2511 and FLUX.2-kl...

---

### 35. NIFS: Neuro-Inspired Interpretable Image-to-fMRI Synthesis via Semantic Probes

**Authors:** Guoying Sun, Weiyu Guo, Tong Shao, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39262v1)

**Summary:** Neural encoding models aim to synthesize brain responses from visual stimuli, providing a computational perspective on human visual understanding. Functional magnetic resonance imaging (fMRI) offers high spatial resolution, but predicting fMRI responses from images is challenging because of the semantic gap between pixels and neural activations and the scarcity of costly fMRI data. Conventional approaches rely on pretrained feature spaces optimized for vision-language tasks rather than neural al...

---

### 36. See2Work: Benchmarking Working Agents in Realistic Visual Workspaces

**Authors:** Zhen Fang, Xinyu Liu, Zhiming Zhang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39200v1)

**Summary:** AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and produce structured deliverables that satisfy professional requirements. We introduce See2Work, a benchmark of 120 visual working tasks across nine occupational domains and 24 scenarios. The tasks connect observations fr...

---

### 37. ConWise-FT: Fine-Tuning and Blending the Image Projector for Few-Shot Biomedical VLM Adaptation

**Authors:** Alper Bahcekapili, Emre Akbas

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39196v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39196v1)

**Summary:** Recent methods for few-shot adaptation of biomedical vision-language models (VLMs) add prompts, prototype learners or adapters to the model. These additions complicate training and, in some methods, inference as well, often unnecessarily. We propose ConWise-FT, a new few-shot adaptation method that fine-tunes only the image projection layer of BiomedCLIP and adds no new parameters. It keeps the image encoder and the full text pipeline frozen and updates the image projection layer with a cross-en...

---

### 38. Clarus: Semantically Grounded Targets for Masked Image Modeling

**Authors:** Gabriel Y. Arteaga, Marius Aasan, Thalles Silva, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39192v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39192v1)

**Summary:** We show that DINOv2's masked image modeling (MIM) objective exhibits progressive loss of semantic structure in its learned prototype space. To address this, we introduce Clarus, which grounds prototype learning in directly observed visual content through visible-token alignment while stopping its gradients at the encoder to discourage local shortcuts that exploit low-level visual cues, such as color and texture. Through an information-theoretic analysis and empirical evaluation, we show that Cla...

---

### 39. CineRef: Cinematic Reference-Guided Video Generation

**Authors:** Qihang Zhou, Chuming Lin, Bin-Bin Gao, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39190v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39190v1)

**Summary:** Cinematic reference-guided video generation synthesizes videos conditioned on reference images and audio under complex cinematic scenarios. A key challenge lies in establishing strong and persistent connections between references and generated content, particularly under large camera motions and frequent shot transitions. However, existing open-source methods primarily treat references as passive conditioning signals, making reference following unreliable. Explicitly supervising reference-to-gen...

---

### 40. DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

**Authors:** Haobo Li, Yanhong Zeng, Zeyu Lou, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39173v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39173v1)

**Summary:** Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation. In these settings, a prediction is useful only if it faithfully reflects the consequences of the given actions. We observe that pretrained ACWMs frequently violate this requirement: under identical observations and actions, changing only the sampling seed can alter the predicted interact...

---

### 41. MARPLE: Large Language Models Are Scalable Robot Policy Learners

**Authors:** Shijie Lian, Dongnan Gui, Bin Yu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39169v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39169v1)

**Summary:** Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations. However, scaling this approach across embodiments presents several challenges, including heterogeneous action spaces, redundant supervision in dense trajectories, and the computational cost of autoregressive action generation. We introduce MARPLE, a unified framework for learning robot policies through next-waypoint prediction. MARPLE uses synchronous Eu...

---

### 42. Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos

**Authors:** Junlin He, Zikang Wang, Delin Zhao, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39166v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39166v1)

**Summary:** Spatial reasoning is an important problem for world modeling and embodied AI. Despite recent progress, most existing approaches operate on a fixed set of sampled frames, lacking in-depth exploration of the relevant 3D space in videos for reliable reasoning. To alleviate this problem, we introduce Re3D, a training-free agent system for spatial reasoning via Recursive 3D-guided evolution, which alternates between measuring on a 3D map and updating this map with newly selected frames. Specifically,...

---

### 43. TECU-Net: Target-Time Event Conditioning and Color Unmixing for Intra-Exposure Image Reconstruction

**Authors:** Xingzhen Song, Chun Xie, Qingyu Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39141v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39141v1)

**Summary:** Event-based intra-exposure image reconstruction aims to recover sharp RGB images at arbitrary times within the exposure interval from a single motion-blurred RGB image and its corresponding event stream. Existing methods use temporal information from events to model motion during exposure, but aggregating event features across time can obscure the spatial displacements between each temporal bin and the target time. Color mixing can also persist near motion boundaries in the reconstructed frames....

---

### 44. MUDA-PAAL: Multi-Source Unsupervised Domain Adaptation with Prototype Aggregation and Adversarial Learning

**Authors:** Xuwen Zhang, Fuwei Zhang, Zijian Lu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39119v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39119v1)

**Summary:** Visual recognition systems often encounter an unlabeled target domain that differs from multiple labeled source domains. Multi-source unsupervised domain adaptation (MUDA) transfers knowledge from these sources, but many methods treat class correspondence and source relevance separately, which can align target features with wrong classes or unreliable sources. This paper proposes Multi-source Unsupervised Domain Adaptation with Prototype Aggregation and Adversarial Learning (MUDA-PAAL), a protot...

---

### 45. CoastWM: Cross-Modal Outage-Aware Spatiotemporal World Model for Visible-Thermal Tracking

**Authors:** Hongrui Liang, Yunfeng Yan

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39117v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39117v1)

**Summary:** Dual-modality tracking over visible and thermal infrared imagery relies on current-frame appearance matching and therefore loses targets during prolonged simultaneous outages. To bridge such outages, we propose CoastWM, a 17.69M-parameter Cross-Modal Outage-Aware Spatiotemporal World Model pairing a frozen dual-modality observer with a learnable dynamics module. From a short observation history, CoastWM sequentially predicts optical flow, warps observer features via forward splatting to estimate...

---

### 46. Balanced Supervoxel Clustering for Large-Scale Urban Meshes

**Authors:** Qiaoyu Zhu, Guoqing Yang, Hui Huang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39108v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39108v1)

**Summary:** We present a balanced supervoxel clustering framework for large-scale urban meshes. Our method operates directly on mesh faces and combines mesh-aware feature learning with differentiable region partitioning. Under a target region budget, the partitioning loop alternates geometry-aware soft face assignments with updates of feature, spatial, and normal region representatives, while face adjacency supports feature propagation and regularizes assignments during training. After hard assignment, a li...

---

### 47. StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render

**Authors:** Yanzuo Lu, Tian Ye, Yitong Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39090v1)

**Summary:** Interactive worlds must maintain deterministic state transitions under user input while synthesizing coherent, photorealistic video in real time. Purely neural world models offer flexible visual appearance, while struggling with exact geometry, physics, and persistent map consistency over long play sessions. Conventional game engines enforce executable rules and reliable state, though visual fidelity still relies on bespoke 3D assets and shaders. We present StreamRender-H3, a real-time interacti...

---

### 48. Rethinking EEG-to-Image Decoding: From Fine-Grained Temporal Encoding to Hierarchy-Consistent Design

**Authors:** Yuchen Wang, Yu Guo, Haonan Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39051v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39051v1)

**Summary:** Existing EEG-to-image methods commonly use specialized encoders, cross-modal alignment, and generative decoders, but it remains unclear what each stage actually requires or whether added model complexity helps. In this work, we systematically revisit each stage of this common pipeline and introduce TRACE (Temporal Resolution-Aware Complementary EEG Decoding) based on our analysis. At the encoder level, controlled comparisons reveal a counterintuitive trend where a minimal MLP outperforms Transfo...

---

### 49. Difficulty Is Not Capability: A Systematic Study of Specialist-VLM Fusion under Accuracy-Cost Constraints

**Authors:** Vlad-Cristian Miclea, Anca Chetan, Paul Pop, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39045v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39045v1)

**Summary:** Combining specialised perceptual models with generative vision-language models (VLMs) can exploit complementary visual capabilities. However, difficulty for one model does not necessarily indicate that another can provide a useful or cost-effective alternative. We analyse heterogeneous fusion through a common correction-breakage framework that separates complementary competence, harmful overrides and inference cost. This framework guides a systematic study of four connected decisions: when to fu...

---

### 50. InkFlow: Beyond Style Transfer via Writing Flow Learning for Online Handwriting Generation

**Authors:** Wei Pan, Xuhan Zheng, Hiuyi Cheng, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39032v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39032v1)

**Summary:** Stylized handwriting generation aims to synthesize new content with specific writer characteristics from reference handwriting samples. Existing methods typically follow the style transfer paradigm, extracting content-independent style features from reference handwriting and fusing them with target text features to generate stylized handwriting. In contrast, we view handwriting style as being reflected in the consistent writing patterns of a writer across different texts. A complete text--trajec...

---

## cs.LG

**50 papers**

### 1. Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact

**Authors:** Kamrul Hasan

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39747v1)

**Summary:** Flow-based intrusion detection datasets are usually cleaned by dropping identifiers and the timestamp column. We show that this does not remove capture time, and measure what the remaining time does to detection results. We define five channels through which time reaches flow features and audit six public releases. The four audited releases from one provider (BCCC) all carry a fault of the NTLFlowLyzer flow meter, also reported in concurrent work: when a flow direction holds a single packet, its...

---

### 2. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts

**Authors:** Hongbo Zhao, Fanhu Zeng, Mingkun Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39741v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39741v1)

**Summary:** Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important for merging: \textit{(i)} apparent sparsity under low-precision representation, an...

---

### 3. Characterizing and Optimizing LLM Serving on Chiplet GPUs

**Authors:** Chihan Cui, Yang Zhou, Ming Liu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39729v1)

**Summary:** The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations. Modern serving systems overlook physically distributed compute, memory, and I/O resources, causing performance anomalies during concurrent computation and communication. Diagnosing these anomalies is challenging because interference spans chiplet boundaries and depends on transfer direction, concurrency, synchronization, and placement. Existing solutions lack visibility into cross-chiplet inte...

---

### 4. A harness for evaluating coding agents that build surrogate models

**Authors:** Maxwell Bolt, Maurice Reimer, Ilias Bilionis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39727v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39727v1)

**Summary:** Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to create an approximate model that computes a forward solve in milliseconds. Powerful reasoning large language models with coding agent software, such as Codex and Claude Code, provide the foundation to automate time-intensi...

---

### 5. Axisymmetry-informed Neural Operators

**Authors:** Hao Tang, Jianwei Chen, Jiongyu Zhu, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39725v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39725v1)

**Summary:** Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases. However, such transformation laws are limited in characterizing the diverse physical responses. In this work, we explore a complementary principle: directly constructing neural operators from known physical response structures. We instantiate this principle through axisymmetry, a common physical structure in which system re...

---

### 6. Marlin: Recurrent KV Memory for Looped Language Models

**Authors:** Konstantinos Sarantinos, Gregory Sarantinos

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39723v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39723v1)

**Summary:** Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden stat...

---

### 7. Auditing language models trained to deny their behaviors: What statement likelihoods reveal

**Authors:** Yosef Sokol

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39708v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39708v1)

**Summary:** Developers and auditors need to detect behaviors that language models were trained to deny. Current auditing techniques typically require either prompting the model to generate revealing text or accessing its internal activations. We present a black-box method that requires neither, and we evaluate it in four preregistered experiments. Given a list of candidate hidden behaviors, we write one-sentence statements describing each one, compute the model's token log-probabilities for them relative to...

---

### 8. Deriving communication, navigation, and surveillance requirements from a loss-of-separation target: mixed-variable level-set estimation for decentralised UAV separation assurance

**Authors:** Muhammad Fazlur Rahman, Kemas Zakaria, Joost Ellerbroek, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39707v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39707v1)

**Summary:** Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR). Deriving CNS requirements therefore requires identifying combinations of performance that allow a given CDR system to meet a safety target. This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $...

---

### 9. ResearchTree: Measuring the Research Horizon of Language Models

**Authors:** Zechen Zhang, Yikun Ding, Junkai Wang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39702v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39702v1)

**Summary:** How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper. The model under test answers every problem independently, and a judge scores each answer against the paper's derivation beneath it. Two measurements follow. ...

---

### 10. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

**Authors:** Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39699v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39699v1)

**Summary:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled d...

---

### 11. What Does Domain Knowledge Add to a Small Protein Language Model?

**Authors:** Ramayanam Naga Achyuth, Hitaeshi Sehgal, Tirtharaj Dash, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39698v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39698v1)

**Summary:** Protein language models (pLMs) learn from sequences alone, while much of what is known about proteins is held in curated resources such as the Gene Ontology (GO) and UniProt. Adding such knowledge is common; what it adds is often unclear. We give a formal account that separates knowledge computed from the sequence, knowledge from independent evidence and knowledge that shares its source with the labels, and that predicts a different pattern of gains for each. We tested these patterns on ESM-2 (8...

---

### 12. Gradient Descent is Optimal for Nonconvex Optimization when $d \geq 7$

**Authors:** Huanjian Zhou, Chengchang Liu, Taiji Suzuki

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39689v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39689v1)

**Summary:** We study the first-order query complexity of finding an $\varepsilon$-stationary point of an unconstrained nonconvex function with a $β$-Hölder continuous gradient. For $β=1$ and $d=7$, we prove that any randomized algorithm requires $Ω(\varepsilon^{-2})$ queries in the worst case to succeed with probability at least $1/2$ on every instance. This shows that gradient descent is minimax optimal in every dimension $d\ge 7$, even when each query returns both the function value and the gradient. More...

---

### 13. Interpretable Speaker Verification via a Structured Speaker World Model

**Authors:** Yang Liu, Florian Pinel, Li Wan, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39660v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39660v1)

**Summary:** Speaker verification (SV) typically compresses an utterance into a discriminative embedding, providing limited access to the speech factors and temporal structure underlying the representation. We instead formulate SV through a structured speaker world model, where frozen self-supervised speech observations are mapped to speaker-, content-, and environment-oriented latent states whose temporal evolution is explicitly predicted. To promote factor selectivity without directly supervising latent se...

---

### 14. Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention

**Authors:** Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39658v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39658v1)

**Summary:** A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features wi...

---

### 15. Calibration Without a Calibration Set: Analytic Leave-One-Out Temperature Scaling for Ridge Classifiers

**Authors:** Farhad Pourkamali-Anaraki, Nisar R. Ahmed

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39656v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39656v1)

**Summary:** Ridge classifiers provide an analytic approach to adapting pretrained models to downstream classification tasks by learning a linear prediction head through regularized least squares on frozen feature representations. However, applying softmax directly to their class scores can produce substantially underconfident predictions, even when classification accuracy is high. To address this problem, we propose an analytic calibration framework that requires no separate calibration set. The framework r...

---

### 16. SPAR: Learning VLM Risk from Structured Peer Agreement

**Authors:** Yuyang Liu, Meng Cao, Jian Zhang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39637v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39637v1)

**Summary:** Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when the...

---

### 17. The Geometry of Action-Induced Change in World Models

**Authors:** Yupu Yao, Lu Cheng

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39633v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39633v1)

**Summary:** World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show that these two requirements need not share the same dimensionality. Counterfactual simulator probes across four visual control benchmarks reveal that immediate action-induced latent responses are locally low-dimensional even when states are high-dimensional, and that the dominant response subspaces rot...

---

### 18. Finding the Zeitgeist in Time Series Foundation Models

**Authors:** Felix Divo, Paul Rabich, Maurice Kraus, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39630v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39630v1)

**Summary:** Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable tem...

---

### 19. Expert Learning and Aggregation for ECG Classification: Accurate Without Pre-training

**Authors:** Ya Zhou, Mengyu Duan, Xiangjie Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39629v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39629v1)

**Summary:** Deep learning has substantially advanced automated electrocardiogram (ECG) analysis, with recent approaches increasingly leveraging large-scale pretraining. However, large-scale pretraining often requires substantial training data and computational resources. In this work, we propose ELA-ECG, a two-stage framework that combines expert learning and aggregation for ECG classification without relying on large-scale pretraining. In the first stage, we develop tailored training strategies for xresnet...

---

### 20. Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning

**Authors:** Eran Nahum, Alaa Maalouf

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39602v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39602v1)

**Summary:** Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT). Moreover, prior studies report substantially different benefits of SDFT: on the same model and task, one reports 11.1 points less forgetting than SFT, while...

---

### 21. Recovering identifiable principal eigenvectors: sparsity, regularized autoencoders, and independent principal component analysis (part I: linear perspective)

**Authors:** Fahdi Kanavati, Lucy Katsnith

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39595v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39595v1)

**Summary:** Principal component analysis (PCA) is intrinsically connected to linear autoencoders. This connection does not disappear when autoencoders are regularized. In this manuscript, we present a view for understanding regularized autoencoders, including sparse autoencoders, through PCA. This begins with understanding when linear PCA fails to be identifiable. Linear PCA recovers orthonormal principal eigenvectors of the covariance matrix by successively maximizing projected variance, resulting in uncor...

---

### 22. Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness

**Authors:** Kazuki Fujii, Hayate Iso, Yueying Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39594v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39594v1)

**Summary:** Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness ($W_{\max}$), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We formalize how the node ratio shifts execution between train-bound and rollout-bound regimes and determines step tim...

---

### 23. Improving Speech Recognition with Deep Cross-Layer Attention and Encoder Looping

**Authors:** Amit Kumar Singh Yadav, Kratika Bhagtani, Robert Xu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39586v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39586v1)

**Summary:** In Transformer- and Conformer-based speech recognition models, each encoder block processes the output of the preceding block. When a speaker is far from the microphone, or speaking in a noisy environment, subtle acoustic features are important for recognizing the speech. We show that these frame-level acoustic features are, on average, harder to predict from the last encoder block than from the first. To address this, we propose Deep Cross-Layer Attention (DCA) to give later blocks access to sp...

---

### 24. Integrating Heterogeneous Wearable Datasets for Fall Detection: An Empirical Evaluation with Federated Mobile Crowd Learning

**Authors:** Pijush Kanti Dutta Pramanik, Zhongming Zhao

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39575v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39575v1)

**Summary:** Adults over 60 have the highest death rates from falls, and prompt caregiver alerts can shorten the time a person remains unattended. Training detectors on pooled acceleration recordings raises privacy concerns, because the recordings reveal how people move through the day. This study examines fall detection as a case of Federated Mobile Crowd Learning (FMCL), in which phones and wearables keep their recordings and share only model updates. We compared federated averaging, FedProx and SCAFFOLD w...

---

### 25. Trajectory-Adaptive Stopping Rules for Muon and its Variants

**Authors:** Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39558v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39558v1)

**Summary:** We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of ...

---

### 26. OcMAE: Ocean Masked Autoencoders for Biogeochemistry Prediction

**Authors:** Zuchuan Li, Kaishan Song, Changyou Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39547v1)

**Summary:** Learning from sparse labeled data remains a central challenge in machine learning. While large-scale pretraining has driven major advances in domains such as computer vision and natural language processing, its potential for scientific data remains largely unexplored. We introduce Ocean Masked Autoencoders (OcMAE), a self-supervised framework that learns representations from large-scale satellite observations spanning 2003-2023 to improve downstream prediction tasks in ocean biogeochemistry. OcM...

---

### 27. From Observed Trade-Offs to Learned Behavior in Autonomous Driving

**Authors:** Mohammad Elayan, Yongju Kim, Soyoung Ahn, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39539v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39539v1)

**Summary:** Autonomous vehicles (AVs) in mixed traffic face a fundamental tension: risk, flow, and smoothness compete at every timestep, and the right balance depends on context. Most control approaches collapse this tension into a single scalar objective shaped by engineering judgment. This paper takes a different path. We extract behavioral trade-offs from naturalistic AV trajectory data, formalize them as an empirical Pareto surface, and let a reinforcement learning agent discover how to navigate them. S...

---

### 28. Provably Unforgettable RL: Formal Guarantees for Mitigating Catastrophic Forgetting in Continual Reinforcement Learning

**Authors:** Maksim Anisimov, Matthew Wicker, Francesco Belardinelli

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39528v1)

**Summary:** In continual reinforcement learning (CRL), it is often important to reduce the risk of losing the agent's previously acquired skills, commonly known as catastrophic forgetting. Most existing methods attempt to solve this problem with heuristics based on regularisation, replay or policy architecture. Instead, we propose a method which provides formal guarantees for catastrophic forgetting mitigation when training one shared policy without access to old-task data. We introduce Provably Unforgettab...

---

### 29. Machine learning holomorphic modular forms via eta products

**Authors:** Bastien Duboeuf, Abhiram Kidambi, Axel Kleinschmidt

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39526v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39526v1)

**Summary:** We address the question of whether machines can learn to reconstruct holomorphic modular forms from a finite set of sequential Fourier coefficients. Under the assumption of modularity, we show that a transformer architecture that we trained on a suitable dataset can reliably reproduce and predict eta products and sums of eta products. We discuss applications and extensions of our methods. We also provide explanations of classical arguments and algorithms for how one can do this exactly in simple...

---

### 30. Variational Imaging with Total Deep Variation: A Foundational Regularizer for Inverse Problems

**Authors:** Johannes Hertrich, Erich Kobler, Lisa Krimbacher, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39524v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39524v1)

**Summary:** Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regularizers work with any forward model but have lagged behind in performance. We close this gap by extending total deep variation (TDV) to a noise-conditioned smooth energy model and train it on denoising alone with a bilevel scheme. It can be applied to any inverse problem by plugging in the correspo...

---

### 31. Distributed Natural Policy Gradients with Poissonized Determinantal Averaging

**Authors:** Beining Zhang, Zhengkai Sun, Yihe Zhou, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39511v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39511v1)

**Summary:** Natural Policy Gradients (NPG) can exploit the low-rank structure of the empirical Fisher via the Woodbury identity, replacing a parameter-space solve with a sample-space system. While computationally attractive, this formulation incurs $O(Bd)$ memory for $B$ samples and $d$ parameters. Data parallelism can reduce this cost, but naively averaging local empirical NPG directions does not recover the pooled-batch estimator due to finite-sample bias from Fisher inversion and Fisher-gradient coupling...

---

### 32. S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor

**Authors:** Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39510v1)

**Summary:** Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a compute-investment problem and show theoretically that probability calibration and...

---

### 33. The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains

**Authors:**  Fidian Team, Ahmad Beirami, Mert Cemri, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39507v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39507v1)

**Summary:** Frontier agent leaderboards and optimization pipelines assume that official benchmark verifiers accurately measure task success. We test this assumption across 20 frontier agent benchmarks and 17 frontier models over ~50,000 rollouts, introducing a reference Oracle (agentic verification with human-in-the-loop expert review, ~94% accuracy) to audit official grades. Official grading rejects 31% of valid solutions (69% Recall) while 20% of accepted solutions are invalid (80% Precision), and only 5 ...

---

### 34. Renewable sparse tensor-on-tensor regression with modewise subspace correction

**Authors:** Wenxing Guo, Linglong Kong, Bei Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39497v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39497v1)

**Summary:** Low-rank tensor regression reduces coefficient complexity but leaves the quadratic storage cost of historical Gram matrices unresolved. We propose modewise renewable tensor regression with subspace correction (MRT-SC) for sparse tensor-on-tensor regression with streaming data. Combining additive modewise second moments with empirical Gram actions on a fixed multilinear subspace yields a positive semidefinite Gram surrogate that preserves the loss and gradient along retained directions, maintains...

---

### 35. Learning Dynamics Reveal Adversarial Distance and Membership Risk

**Authors:** Aprameyo Chakrabartty, Krishnopreya Chakraborty, Arjun Roy, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39494v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39494v1)

**Summary:** Deep neural networks memorize individual training samples to different degrees, with consequences for both adversarial robustness and privacy. Yet sample-level adversarial distance and membership vulnerability are expensive to measure at scale because they typically require iterative attacks, auxiliary models, or repeated retraining. We show that both quantities are encoded in the learning trajectory itself. We study Cumulative Sample Loss (CSL) and Cumulative Sample Gradient (CSG), which summar...

---

### 36. Beyond Annotator Agreement: A Calibrated Three-Family Ensemble with Crop Refinement for Solar Filaments

**Authors:** Vedran Hrabar

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39455v1)

**Summary:** This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observations. On the training labels, one annotator scored against another reaches a Panoptic Quality (PQ) of only 0.34. Post-processing is calibrated on pooled out-of-fold maps, apart from one cut set by leaderboard probes, and each change is compared against a matching control. In the $\texttt{final}$ vari...

---

### 37. Learning Theory of Mini-Batch SGD for Two-Layer Kolmogorov-Arnold Networks

**Authors:** Puyu Wang, Junyu Zhou, Philipp Liznerski, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39443v1)

**Summary:** In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases. We establish general reference-point bounds for both optimization and population risk. The analysis combines refined control of stochastic gradient fluctuations, which ensures trajectory localization, with localized on-aver...

---

### 38. Finite Difference Based Numerics-Informed Neural Networks for the Heat Equation

**Authors:** George Chumbipuma, Adrian Celaya, Beatrice Riviere

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39432v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39432v1)

**Summary:** A neural network method is analyzed for solving the time-dependent elliptic equations on Cartesian grids. The proposed method utilizes a pocket U-Net architecture and an objective function that minimizes the residual of the backward Euler finite difference method. Error bounds are derived that are optimal in the time step and mesh size if the optimizer error is controlled. Numerical results confirm the optimal rates for various grid sizes, appropriate time step sizes and two optimizers. If train...

---

### 39. Plug-in Posteriors: From Point Estimates to Structured and Interpretable Uncertainty

**Authors:** Teo Deveney, Ivor Simpson, Neill Campbell

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39430v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39430v1)

**Summary:** Reconstructions from imaging inverse-problem solvers typically come with little or no usable notion of uncertainty. In this work we propose plug-in posteriors, a lightweight postprocessing method that can be added to any baseline reconstruction method to provide accurately structured and interpretable uncertainty quantification. Our method defines a local prior distribution, that is specified around an existing reconstruction and endows it with a learned, data-geometry-aware Gaussian trained to ...

---

### 40. Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors:** Zihao Guo, Yiding Shi, Xia Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39417v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39417v1)

**Summary:** Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP ...

---

### 41. Multiparameter Persistent Topological Laplacians for Drug Discovery

**Authors:** Md Joshem Uddin, Kaiyue He, Guo-Wei Wei

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39413v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39413v1)

**Summary:** Drug discovery benefits from computational methods that connect molecular structure with target binding, biological activity, and safety-related properties to support compound screening and prioritization. Topological methods have demonstrated utility for these tasks. However, many existing approaches rely on single-parameter filtrations, which impose a single ordering on the data and can limit the joint exploration of complementary molecular attributes. We develop a multiparameter persistent to...

---

### 42. IFICON: Spike-driven in-context operator learning with graded spike-count neurons

**Authors:** Sanjith Thirunavukkarasu, Eric C. Cyr, George Em Karniadakis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39403v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39403v1)

**Summary:** In-context operator networks (ICON) learn a family of differential-equation solution operators with one transformer that infers each operator from a few input-output examples, without weight updates. This suits spiking hardware, where on-chip training is hard, but existing spiking operator learners learn one operator at a time. We present IFICON, a spike-driven in-context operator network: every backbone synapse receives only integer spike counts from graded integrate-and-fire (IF) neurons, atte...

---

### 43. Learning of neural network field theory

**Authors:** Koji Hashimoto, Taiga Miyachi, Satsuki Nishimura, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39401v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39401v1)

**Summary:** Neural Network Field Theory (NNFT) is a framework in which configurations of a Euclidean quantum field are identified with outputs of a random neural network. To numerically implement NNFT on a computer, it is essential to find proper weight distributions to reproduce a given field theory and to study finite width scaling of the neural network. In this paper, taking the most popular example of the 2-point function of a single quantum harmonic oscillator, we explicitly study the learning of NNFT....

---

### 44. Marginal Optimization Value of Evidence for Constrained Allocation

**Authors:** Hengguan Huang, Yixuan Zhang, Yang Song, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39396v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39396v1)

**Summary:** Allocating limited resources under incomplete information requires choosing which evidence to acquire before choosing an allocation. Yet reducing uncertainty need not resolve which feasible allocation is preferable. We introduce Marginal Optimization Value of Evidence (MOVE), an acquisition rule that targets uncertainty in utility differences between feasible allocations. MOVE pairs predicted covariance reduction with the sensitivity of an entropy-smoothed allocation value, so that constraints s...

---

### 45. PARA: Patch-based Adaptive multi-Resolution, time-Advancing and scale-equivariant neural hyperbolic PDE solver

**Authors:** Christopher Sven Olsson, Chi-Keung Tang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39386v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39386v1)

**Summary:** We present PARA, a simple and yet effective unified framework for advancing multi-resolution states of hyperbolic PDEs. By representing the spatial solution as a tree of independent local patches at varying resolutions (TreeGrid), PARA shifts structural complexity out of the neural network. The future state of each patch is predicted concurrently using a lightweight network from its localized neighborhood (stencil). Restricting the network to the stencil of a patch gives it an inductive bias tow...

---

### 46. Least Squares for Robust Value Function Learning

**Authors:** Hao Cheng, Lican Kang, Jerry Zhijian Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39376v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39376v1)

**Summary:** In this work, we study robust optimal action-value function estimation from offline observations on continuous state and action spaces. The unknown transition kernel prevents direct evaluation of the robust Bellman operator. We propose a framework that separates conditional transition modeling from robust value learning. A conditional diffusion model learns the nominal transition distribution, and samples from the fitted model are used to construct empirical robust Bellman operators for Kullback...

---

### 47. M2E: Lightweight Motion-to-Emotion Inference for Edge-Oriented Micro-Expression Recognition

**Authors:** Jing He, Minghui Zhang, Tingting Li, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39371v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39371v1)

**Summary:** Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial resource overhead and offering limited process-level interpretability. In this paper, we propose M2E, a lightweight MER framework that encodes compensated facial dynamics as a compact, semantically explicit 12-dimensional...

---

### 48. Cluster Structure Predicts and Improves Transfer Across Graphs

**Authors:** Ayan Chatterjee

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39367v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39367v1)

**Summary:** Graph foundation models (GFMs) must classify the nodes of graphs they were not trained on, from a few labels per class. We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes. At test time, we treat the clusters of the target graph, found without labels, as domains under label shift. We prove that re-weighting a model's posterior by the class prior of its cluster is then at leas...

---

### 49. With Secret Steps, Thou Walkest: Privacy-Aware Continual Gait Recognition with Task-Specific Modulation and Wavelet Replay

**Authors:** Mattia Tamiazzo, Tommaso Danieli, Simone Milani

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39364v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39364v1)

**Summary:** Continual learning allows biometric identification systems to enroll new subjects without full retraining, but sequential fine-tuning causes catastrophic forgetting. Moreover, the shared parameters that retain old knowledge also expose information about the training samples to membership inference attacks (MIA). Code Division Modulation Layers (CDML) conceal task embeddings behind secret pseudo-random sequences reducing MIA success, but the limits introduced by a shared backbone decrease accurac...

---

### 50. Towards Minimax Optimal Regret Bounds for Stochastic Contextual MDPs

**Authors:** Orin Levy, Aviv Rosenberg, Alon Cohen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39355v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39355v1)

**Summary:** We study regret minimization in stochastic Contextual Markov Decision Processes (CMDPs), where the learner accesses finite realizable function classes $\mathcal{F}$ and $\mathcal{P}$ through offline regression oracles for the squared loss and the log loss. In this setting, the best known regret bound that is tight in the numbers of states $|S|$ and actions $|A|$ scales as $H^4$ in the horizon $H$, while the best known lower bound assumes known dynamics and scales as $\sqrt{H}$. We present OVI-CM...

---

## cs.NE

**50 papers**

### 1. Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors:** Zihao Guo, Yiding Shi, Xia Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39417v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39417v1)

**Summary:** Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP ...

---

### 2. IFICON: Spike-driven in-context operator learning with graded spike-count neurons

**Authors:** Sanjith Thirunavukkarasu, Eric C. Cyr, George Em Karniadakis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39403v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39403v1)

**Summary:** In-context operator networks (ICON) learn a family of differential-equation solution operators with one transformer that infers each operator from a few input-output examples, without weight updates. This suits spiking hardware, where on-chip training is hard, but existing spiking operator learners learn one operator at a time. We present IFICON, a spike-driven in-context operator network: every backbone synapse receives only integer spike counts from graded integrate-and-fire (IF) neurons, atte...

---

### 3. SERESA: Selective Recurrence Restriction for State Space Duality Acceleration

**Authors:** Byoungchan Ko, Minseok Kang, Keonyoung Lee, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39043v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39043v1)

**Summary:** Mamba-2's State Space Duality (SSD) enables hardware-efficient chunk-wise recurrence, yet its computational efficiency does not translate proportionally into prefill latency. Despite accounting for less than 5% of FLOPs, SSD consumes nearly 20% of prefill latency, motivating us to examine temporal dependencies across SSD heads. While SSD applies full recurrence uniformly, recurrent contributions to the SSD output vary substantially in temporal range across heads. We quantify this heterogeneity b...

---

### 4. EvoFFT: Evolutionary Multi-Objective Design Space Exploration of Mixed-Precision FFT Architectures for RISC-V Systems

**Authors:** Shaivi Nandi, H. Rohan Kamath, Madhav Rao

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38323v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38323v1)

**Summary:** As edge-computing demands increasingly dense on-chip digital signal processing (DSP) acceleration, navigating the trade-offs among precision, power dissipation, silicon area, and latency presents a massive design space intractable for manual optimization. This paper presents EvoFFT, an automated system-level design space exploration (DSE) framework for mixed-precision Fast Fourier Transform (FFT) processors using the NSGA-II algorithm. We have developed a closed-loop pipeline comprising a parame...

---

### 5. How Reliable is Validation Accuracy for Estimating Surrogate Model Generalization in Surrogate-Assisted Evolutionary Algorithms?

**Authors:** Yuki Hanawa, Tomohiro Harada, Yukiya Miura

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38132v1)

**Summary:** Surrogate-assisted evolutionary algorithms (SAEAs) address expensive optimization problems using surrogate models to approximate computationally expensive evaluation functions. To develop effective SAEAs, evaluating the generalization performance of surrogate models during the search process is crucial. In practice, surrogate accuracy is typically estimated using validation accuracy computed from a holdout subset of the limited training data. This estimate is then used to guide parameter tuning ...

---

### 6. Temporal moments at the SNN-ANN interface: what rate readout loses in event-based vision

**Authors:** Alfaj Uddin Ahmed, Shoaib Ahmed Dipu, Md. Shaown Miah, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37888v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37888v1)

**Summary:** Hybrid spiking-analog (SNN-ANN) event-camera pipelines run a spiking front-end in continuous time and invoke an analog head once per window on accumulated spikes. We formalise this handoff as a finite-dimensional linear sketch of a point process and show that the conventional choice can discard, in the worst case, exactly what event cameras exist to deliver. A leak-free integrate-and-fire front-end is count-determined, so rate readout can be blind to the sign of motion: we construct stimuli whos...

---

### 7. On Unifying Biophysical Neuronal Dynamics, Predictive Coding, and Thousand Brains Theory for Neuromorphic Systems

**Authors:** Rafiad Sadat Shahir, Md. Golam Rabiul Alam

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37822v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37822v1)

**Summary:** Neuromorphic computing seeks to reduce the costs of computation and data transfer in artificial intelligence by leveraging biological principles such as neuronal dynamics, local learning mechanisms, and parallel network architectures. However, many existing learning approaches for neuromorphic neural networks rely on simplified neuronal models, surrogate gradient approximations, or non-local error propagation mechanisms. The study introduces an exploratory brain-inspired neural architecture that...

---

### 8. Exploring Simple Emergent Intelligence through Organic Learning

**Authors:** Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37237v1)

**Summary:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence. We built a learner from the parts of a simple nervous system with a focus on th...

---

### 9. Morphogenesis as Attractor Dynamics in a Learned Cellular Medium

**Authors:** Claus Metzner, Achim Schilling, Andreas Maier, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36814v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36814v1)

**Summary:** During morphogenesis, local cellular interactions give rise to reproducible spatial structures. We study induced morphogenesis using a neural cellular automaton in which polarized cells with multidimensional internal states form a pre-existing, dynamically active tissue. A transient perturbation of a single cell acts as a morphogenetic organizer. We train the system to generate and maintain a prescribed binary pattern without specifying the underlying developmental mechanisms. In the selected tr...

---

### 10. Right Feature, Right Place: Residual-Driven Construction of Cauchy-Adaptive Physics-Informed Neural Networks

**Authors:** Xin Li, Yunyang Li, Zhihong Jeff Xia

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.38473v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38473v1)

**Summary:** At finite network size, physics-informed neural networks must represent distinct spatial structures that coexist and evolve. We introduce Cauchy-Adaptive Physics-Informed Neural Networks (CAPINN), which use PDE residuals to jointly select feature families, locations, and scales from a supplied Cauchy, tanh-derived, and Gaussian dictionary. Selected geometry is frozen, coefficients are jointly refitted, and bases are reconstructed across time intervals without interior solution labels. Candidate ...

---

### 11. One Nervous System, Two Bodies: A Controlled Comparison of Inertial and Oscillatory Motion Kernels in Neurodynamics-Inspired Adaptive-Drift Swarm Optimization

**Authors:** Xu He, Xiaolin Meng, Youdong Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36591v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36591v1)

**Summary:** Nature-inspired metaheuristics are widely criticized as nominal innovations that add new names but limited testable content. Whether neurodynamics can contribute beyond metaphor remains open, and this paper answers in the affirmative at three levels. In approach, the leaky-integrate-and-fire (LIF) and threshold reset mechanism of spike-frequency adaptation (SFA) is turned into stagnation accumulation and threshold escape in optimization. The resulting slow adaptation channel is mounted on the in...

---

### 12. End-to-End Polynomial-Time Deep Neural Network Construction via Cascaded Layer-Wise Extremum Alignment

**Authors:** Shengjian Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36560v1)

**Summary:** Constructing deep neural networks without gradient-based iterative backpropagation remains a foundational challenge in machine learning. While the Homogeneous Extremum Solver (HES) achieves deterministic polynomial-time weight construction at the output stage by aligning first-order spatial gradients ($\nabla_x h = 0$) within a null-space linear program, extending exact extremum alignment to intermediate hidden layers ($u < n$) previously required non-convex heuristic backtracking due to coupled...

---

### 13. Expanding the Expressive Power of Optical Computing For Universal Function Approximation Through Phase-keyed Temporal Processing

**Authors:** Nicholas Ganino, Parnian Ghapandar Kashani, Ary Portes, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36455v1)

**Summary:** Diffractive optical processors can approximate nonlinear functions without nonlinear optical materials, but their expressive power is constrained by available computational degrees of freedom. Here, we introduce phase-keyed temporal processing to expand the expressive power of optical processors for universal function approximation. Nonlinear input-output mappings arise from phase encoding at the input, while light propagation remains linear. Input-independent phase keys enable distinct spatiall...

---

### 14. Image Learning with Exponentially Fewer Probabilistic Bits than Pixels

**Authors:** Travis Wanless, Yuriy Bandera, Stephen H. Foulger, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36427v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36427v1)

**Summary:** Networks of probabilistic bits (p-bits), stochastic binary units with a logistic response to their input, sample the Boltzmann distribution set by their biases and couplings. Hardware p-bit networks have learned such distributions from data. Image classifiers built from p-bits, however, have used one p-bit per pixel and have been tested on black-and-white images of handwritten digits. Here we show that p-bits can learn and classify a grayscale image represented as a probability distribution over...

---

### 15. Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment

**Authors:** Si Yong Lee, Hawon Park, Ryangjin Lee, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36394v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36394v1)

**Summary:** Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware. We present Firefly, a spike-driven state-space model that we deploy as a fully multiplier-free integer pipeline, bit-exact on a real neuromorphic system-on-chip (SoC). Every heavy weight layer consumes binary spikes and the inter-block residual is itself a spike stream, so the backbone...

---

### 16. Evolutionary Search for Epistatic Circuits in LLMs

**Authors:** Aviral Chawla, Giorgio Boccarella, Juniper Lovato

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35760v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35760v1)

**Summary:** We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find tha...

---

### 17. ClockRace on NeuroBench and Event Cameras: Race Levels with Learned Lag Clocks

**Authors:** Tero Keski-Valkama

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34537v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34537v1)

**Summary:** Can the same family of models learn new words from five examples each, decode movement from neural spikes and recognize actions from event cameras? We test ClockRace on three NeuroBench tasks and two event-camera benchmarks. The models learn which earlier events matter and how far back to look. We train a separate model for each task. On NeuroBench keyword learning, a frozen network adds 100 spoken keywords from ten previously unseen languages with five examples per word. Its session-average acc...

---

### 18. How Expressive Are Spike-Driven Transformers? An Image-Capped Finite-Trace Analysis

**Authors:** Xinzhe Yuan, Xiang Peng, Jianshu Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33955v1)

**Summary:** We study the expressive power of spike-driven Transformers beyond conventional linear-region counting. Once spiking dynamics map continuous inputs to finite states, downstream Transformer layers need not create new input regions to realize different functions; instead, expressivity depends on how these states can be distinguished and recombined. We formalize this effect through region-combination capacity, which counts the finite interaction traces assignable to fixed LIF-induced input regions a...

---

### 19. When Weak Attention Goes Silent: Repairing Context-Amplified Attention Distortion in Spiking Language Models

**Authors:** Sihang Guo, Chenlin Zhou, Jiaqi Wang, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33343v1)

**Summary:** Spiking neural networks (SNNs) offer sparse, event-driven inference for large language models (LLMs). Converting pretrained artificial neural networks (ANNs) to SNNs with few timesteps can preserve short-input performance yet impair retrieval as context grows. Component replacements in LLaMA-2-7B converted with distribution-aware multi-granularity phase coding (DMPC) at eight timesteps identify post-Softmax few-spike encoding as a major recoverable bottleneck. Response diagnostics show that the ...

---

### 20. Rethinking World Models: Turning Intermediate Results into Premises

**Authors:** Mohan Liu

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.35533v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35533v1)

**Summary:** We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks b...

---

### 21. From Black-Box Power Laws to Geometric First Principles: Deriving Neural Scaling Laws via Dynamic Extremum Mapping and Null-Space Capacity

**Authors:** Shengjian Chen

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32998v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32998v1)

**Summary:** Empirical scaling laws reveal that deep neural network test loss decays predictably as a power law in parameter count $N$, dataset size $D$, and compute $C \approx 6ND$. However, existing theoretical accounts rely largely on infinite-width limits or linearized kernel spectra, leaving open how finite parameter budgets and response-surface geometry govern scaling transitions. Building upon the Homogeneous Extremum Solver (HES) framework, we derive neural scaling laws from geometric first principle...

---

### 22. LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression

**Authors:** Shang Wang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32834v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32834v1)

**Summary:** Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped...

---

### 23. Efficient-Coding-Inspired Regularization Improves Domain-Incremental Learning in Small Networks

**Authors:** Romina Aalishah, Arman Hatami, Gaia Tavoni, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32833v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32833v1)

**Summary:** Humans and animals continually learn new tasks and stimuli, but artificial neural networks often struggle to do so without disrupting prior knowledge. A successful continual learning (CL) approach must preserve what has already been learned while using its representational capacity efficiently enough to support future learning. Inspired by efficient coding in information theory and sensory neuroscience, which proposes that neural systems balance response diversity against metabolic cost, we intr...

---

### 24. Learning Recurrent Dynamics with Training-Time Memory Kernel Attention

**Authors:** Sungwoo Goo, Hwi-yeol Yun, Sangkeun Jung

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32150v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32150v1)

**Summary:** In a delta-rule memory, updating one key can erase information stored under another. We introduce memory kernel attention (MKA) to help recurrent networks learn to protect earlier writes during repeated edits. In the top recurrent layer of a Gated DeltaNet variant, MKA attends separately to past write keys and values. The retrieved vectors make bounded corrections to the current write, changing both what the layer erases and what it stores. We anneal the correction strength to zero and train for...

---

### 25. Memory and Recall of Color Images Using Neural Networks-2 - On the Recall of Learned and Memorized Images with Missing Parts Using a Cue-Ball Model -

**Authors:** Hiroshi Inazawa

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31880v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31880v1)

**Summary:** This paper is a follow up to our previous study on image learning and recall using the Cue Ball-Recall Net system, reported in Memory and Recall of Color Images Using Neural Networks-1. In previous paper, color images of various sizes were used to learn and to memorize to the Cue Ball-Recall Net system, the study then examined whether the system could correctly recall these images when they were presented again. In the study, we reported the recall of images in their complete form, with no missi...

---

### 26. Enhanced-Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) With Self-Adaptive Threshold for MPPT Control System

**Authors:** Floyd L. Mabiala, Atanda Raji, Mohamed T. E. Kahn, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31728v1)

**Summary:** This paper presents an Enhanced Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) for maximum power point tracking (MPPT) in variable-speed permanent magnet synchronous generator (PMSG)-based wind energy conversion systems under deterministic, gust, and stochastic wind conditions. The proposed framework addresses key limitations of standard DENFIS through three structural enhancements: a self-adaptive thresholding mechanism to regulate fuzzy-rule evolution, a pre-initialized rule base to ...

---

### 27. SAT Solving with Neural Cellular Automata

**Authors:** Linus Eickhoff, Ehsan Pajouheshgar, Thomas Bourgeat, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.35903v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35903v1)

**Summary:** Can a solver learn from failed searches on small Boolean satisfiability (SAT) instances and find solutions on much larger ones? We introduce CAssata, a neural cellular automaton that learns a 30K-parameter local rule for each problem family. At each step, the same rule updates a random subset of literal occurrences in parallel. CAssata generates its own training targets without externally supplied solutions. A single failed search can supply many labeled training examples. When a proposed assign...

---

### 28. Critical Period Order Shapes Representational Learning in Connected Sensory Pathways

**Authors:** Jonathan Kubik, Devon Jarvis, Jie Mei

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.36985v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36985v1)

**Summary:** During development, the primary somatosensory, auditory and visual cortices undergo critical periods of heightened plasticity, during which they are strongly shaped by sensory experience. Strikingly, the order in which different sensory cortices mature is conserved across a wide range of species. Using artificial neural networks with predictive local learning rules, we show that feedforward connections between sensory areas can cause destructive interference, which is mitigated if the area with ...

---

### 29. NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient

**Authors:** Peter Fulle

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.36984v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36984v1)

**Summary:** NeuraTensor is an open-source PyTorch library for sequence models in which a layer of leaky integrate-and-fire neurons feeds a selective state-space layer: the binary spike vector is the only input of that layer and also sets its step size and projections. We describe the block and its implementation and measure a 414,436-parameter instance against an LSTM, a GRU and a Transformer of the same size on two byte-level corpora, with one training recipe and five seeds. As released (version 4.3.0), th...

---

### 30. Life in Higher Dimensions

**Authors:** Adidev Jhunjhunwala, Jiong Lin, Judah Goldfeder, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29177v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29177v1)

**Summary:** Every living thing we know, and every body evolved in a simulated physical world, has existed in three dimensions or fewer. Which number evolution itself favours has never been tested. Here we present a physics simulator in which the number of spatial dimensions is a parameter, and use it to co-evolve the bodies and brains of soft organisms in two to five dimensions. Each added dimension opens new ways to move, such as ralking, a walk and a roll at the same time, but makes a working body harder ...

---

### 31. Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion

**Authors:** Nazanin Ahmadi Daryakenari, George Em Karniadakis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29153v1)

**Summary:** Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-prese...

---

### 32. Aligning and Folding: What Networks Do Before They Learn

**Authors:** Jingchuan Xiao, Xinyi Sui, Cihan Ruan

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28867v2) | 📄 [PDF](https://arxiv.org/pdf/2612.28867v2)

**Summary:** What can we determine about a neural network before it learns? We propose a unified framework in which networks are compositions of two fundamental processes: aligning exposes patterns on arbitrary supports in comparable coordinates, and folding combines responses and may discard distinctions. Convolutional networks, transformers, and state-space mixers arise as special cases. Our framework rests on two empirical postulates. Information is pattern: a task is generated by finitely many admissible...

---

### 33. SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

**Authors:** Zinan Liu, Zhaolin Men, Chengbo Yan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28804v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28804v1)

**Summary:** World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps. This necessitates repeated image encoding and trajectory optimization, making frequent correction computationally expensive. By contrast, biological sensorimotor control efficiently combines sensory coding with internal prediction for adaptive behavior. Inspired by this, we propose SpikeWAM, a novel spiking world-action model for efficient goal-reaching under ti...

---

### 34. One prediction, many explanations: evolutionary multi-objective evidence search over discourse units for suicide-risk detection

**Authors:** Víctor Ramos-Osuna, Raúl Lara-Cabrera, Alberto Díaz-Álvarez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28504v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28504v1)

**Summary:** Detectors of suicide risk in social-media posts must justify their output with evidence that reflects what the model uses. Most explanation methods return a single fixed-size explanation and are rarely compared at equal cost with search-based alternatives. We formulate evidence extraction for an ordinal four-level risk detector as tri-objective search over elementary discourse units (EDUs), minimizing insufficiency, incomprehensiveness and size, and solve it with multi-objective evolutionary alg...

---

### 35. Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning

**Authors:** Zinan Liu, Soumyaratna Debnath, Zhaolin Men, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28168v1)

**Summary:** Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptio...

---

### 36. An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse Firing and Reduced Operator Complexity

**Authors:** Qixuan Li, Lei Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27665v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27665v1)

**Summary:** Artificial neural networks (ANNs) have achieved strong performance, but their dense multiply-and-accumulate operations, frequent memory access, and high-precision arithmetic limit efficiency on resource-constrained platforms. Spiking neural networks (SNNs) provide an event-driven alternative, and temporal coding can represent information with few spikes. However, direct training of multilayer temporal SNNs remains challenging because complex forward spike-time formulations can also complicate lo...

---

### 37. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 38. Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression

**Authors:** Jiří Kubalík, Erik Derner, Naďa Fučelová, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26359v1)

**Summary:** Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To th...

---

### 39. $h$-Adaptive Robust Variational Physics Informed Neural Networks

**Authors:** Maciej Paszyński, Olha Titova, Marcin Łoś

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26094v1)

**Summary:** Bubnov-Galerkin formulations employ mesh-based discretizations of the trial and test spaces. The quality of the solution can be improved by using the adaptive algorithm that enhances both the trial and test spaces. The Petrov-Galerkin method, on the contrary, uses different trial and test spaces, and the quality of the solution for the fixed trial space can be improved by using an adaptive algorithm on the test space. The Variational Physics-Informed Neural Networks (VPINNs) replace the trial ve...

---

### 40. Pattern Storage and Retrieval in CA3-Inspired Spiking Neural Networks at Reduced Scales

**Authors:** Ribka Tiruneh, Joseph A. Kilgore, Gina C. Adam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25084v1)

**Summary:** Understanding which features of biological neural circuits are needed for stable memory storage and pattern completion can guide the design of adaptive and energy-efficient artificial neural networks. The hippocampal CA3 region is believed to support associative memory through recurrent excitation, inhibitory regulation, and synaptic plasticity. Although full-scale CA3 models have demonstrated robust cell-assembly formation and retrieval, whether these functions persist in highly reduced network...

---

### 41. Theta: A Foundation Model of Neural Networks

**Authors:** Boris Knyazev, Urban Lutz, Damian Falk, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25075v1)

**Summary:** Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, dif...

---

### 42. Coupled Weight Decay Inflates Forgetting in Continual Learning

**Authors:** Motaz Sabri

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24452v1)

**Summary:** In PyTorch, Adam(weight_decay=$λ$) adds $λw$ to the gradient before Adam's per-parameter normalisation (coupled decay), whereas AdamW applies the decay after it. We show that in continual learning this one-argument difference changes measured forgetting by more than the gap between many methods. On 20-task Split CIFAR-100 with ResNet-18, coupled decay at $λ= 10^{-4}$ lowers final accuracy relative to AdamW by -4.2 points for experience replay and -15.9 for LwF over ten seeds. The gap survives pe...

---

### 43. Biological Realism in Spiking Neural Networks: Receptive Fields, Reward-Modulated Plasticity, and Prediction Reliability

**Authors:** Andreas Massey, Domantas Sakalys, Torbjørn Vefferstad Ness, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25274v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25274v1)

**Summary:** Spiking neural networks (SNNs) are often motivated by their biological realism, yet whether a given realistic feature improves predictive performance is usually assumed rather than tested. We test two such features, network connectivity and the learning rule, on four image datasets (MNIST, KMNIST, FMNIST, and notMNIST). For connectivity, we compare elongated, oriented receptive fields (RFs), modeled on neurons in the primary visual cortex, with random connections. In an unsupervised network that...

---

### 44. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 45. Artificial Non-Neuronal Networks (AN3)

**Authors:** Samitha Somathilaka, Sasitharan Balasubramaniam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.27568v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27568v1)

**Summary:** Artificial intelligence has largely evolved around computational architectures inspired by neuronal information processing. However, biological intelligence also emerges in organisms without nervous systems, offering alternative principles for artificial computation. This paper introduces Artificial Non-Neuronal Networks (AN3), a new AI architecture inspired by bacterial gene regulatory networks. AN3 incorporates heterogeneous computing and regulatory nodes, dynamic modulation of computational i...

---

### 46. Understanding Pareto Compliant Quality Indicators via Axiomatic Analysis

**Authors:** Maximilian T. Wittmann, Niclas Boehmer

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23361v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23361v1)

**Summary:** Quality indicators assign scores to approximations of a Pareto front and are a central tool for benchmarking and optimization in multiobjective optimization. Around a hundred indicators have been proposed in previous work, yet a structured understanding of their properties is largely missing. Following the axiomatic method, we study quality indicators satisfying three desirable properties: Pareto compliance, continuity, and additivity. Pareto compliance is a fundamental requirement from previous...

---

### 47. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 48. Evolution Strategies in Place of Diffusion Generate Tabular Data in CPU Seconds

**Authors:** Nguyen Viet Tuan Kiet, Tran Cong Dao, Huynh Thi Thanh Binh

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.35702v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35702v1)

**Summary:** Diffusion models now generate tables of impressive quality, but they train a neural network on every noise level for hours and denoise each row over many steps. Since this process is known to be an evolutionary algorithm, we ask the converse question: can an evolution strategy stand in for reverse diffusion as a generator of data? The obstacle is that evolution needs a fitness function, while data offers only samples. We show that a reverse step is selection by a density ratio, and that on the n...

---

### 49. Incremental Search-based Test Generation for Navigation Software in Maritime Autonomous Vessels

**Authors:** Karoline Nylænder, Aitor Arrieta, Shaukat Ali, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22404v1)

**Summary:** Ensuring the reliability of navigation software in autonomous vessels (AVs) through simulation-based testing is challenging due to high simulation costs. The navigation software is often waypoint-based, where an AV follows a given set of waypoints to reach its destination safely. Generating all waypoints simultaneously (i.e., a global search approach) to test the navigation software results in a high-dimensional search space and high simulation cost, as each generated test must be evaluated by e...

---

### 50. Temporal Processing with Delays in Spiking Neural Networks for Intracortical Phoneme Decoding

**Authors:** Aleksandra Wisniewska, Jun-Young Kim, Seo-Hyun Lee, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23091v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23091v1)

**Summary:** Spiking neural networks (SNNs) have recently shown promising results for efficient intracortical phoneme decoding, with connection delays improving performance under constrained model capacity. However, the mechanisms through which these delays contribute to phoneme decoding remain unclear. In this work, we investigate how connection delays affect temporal information processing and phoneme decoding across three independent participants. We examine how much historical neural information is retai...

---

## q-bio.NC

**50 papers**

### 1. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

**Authors:** Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39699v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39699v1)

**Summary:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled d...

---

### 2. Assessing consciousness during text processing: Neural correlates of the J-space in large language models

**Authors:** Pierre Orhan, Laurent Bonnasse-Gahot, Lina Jeantin, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38943v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38943v1)

**Summary:** When we attend to a story, which brain operations unfold unconsciously, and which encode the current content of our consciousness? To address this issue, we evaluated the neural correlates of the J-space, a subframe of large language models (LLMs) which contains reportable contents. We tested the hypothesis that the J-space is analogous to the conscious Global Neuronal Workspace (GNW) thought to underlie conscious processing in humans. During fMRI, while participants heard or read naturalistic s...

---

### 3. An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center

**Authors:** Maximilian Kalcher, Mario Tachikawa, Murezi Capaul, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38557v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38557v1)

**Summary:** Electroencephalography (EEG) is central to diagnosing epilepsy and other neurological diseases, yet laborious to read and only moderately reproducible between experts. Foundation models could ease this burden by learning one representation reusable across many clinical tasks. Existing models, however, are limited in pretraining scale, rely on EEG-specific architectures and are often evaluated on data seen in pretraining. We pretrained a generic hierarchical vision transformer (EPI-250K), without...

---

### 4. How minimal is the minimal theory of adaptive perception? Comment on "On the minimal theory of consciousness implicit in active inference" by Whyte et al

**Authors:** Shervin Safavi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37999v1)

**Summary:** Whyte et al. offer a constructive and, in our view, rather appealing proposal on the adaptive nature of perception. Instead of building a theory around a favored experimental paradigm, they start from a normative framework that casts perception and action as approximate Bayesian inference in a generative model (active inference), and ask what account of conscious processing is already implicit in the models that have been built within it. The resulting synthesis has several features that we find...

---

### 5. Adapting Pretrained ASR Models for Brain-to-Text Decoding

**Authors:** Joseph T. Costello, Prateeksunder C. Pinchi, Matthew S. Willsey

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37829v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37829v1)

**Summary:** Intracortical brain-computer interfaces that transcribe text from neural activity were first introduced by cascading a phoneme decoder with a language model converting phonemes to words. However, in the field of automatic speech recognition (ASR), many decoders transcribe audio using an end-to-end encoder-decoder architecture, in which the encoder produces flexible latent representations that the decoder converts into words. We introduce Whisper-NEURAL, which adapts Whisper, an encoder-decoder A...

---

### 6. Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate

**Authors:** Mathis Immertreu, Achim Schilling, Thomas Kinfe, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37772v1)

**Summary:** Animals remember where they found water and return when thirsty. Such behaviour requires integrating information about the external world and the body's internal state. Whether model-free reinforcement learning agents spontaneously develop such interacting representations remains largely unexplored. We probed and edited the recurrent state of agents trained to survive in a partially observable multi-agent environment under a homeostatic reward. The state encoded the agent's bodily condition, pos...

---

### 7. From Semblions to Language in the Motivated Emotional Mind Model

**Authors:** Wieslaw L. Galus, Vladimir Veselov

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37634v1)

**Summary:** We extend the Motivated Emotional Mind (MEM) model to describe cognitive and communicative development in embodied agents. Semblions, hierarchical associative memory structures, link sign forms to sensory content, context, needs and possible actions. The model addresses meaning acquisition, representational reconstruction, role binding, partner modelling and the transmission of conventions. We distinguish executive and representational closure and define thresholds for loss of stability, effecti...

---

### 8. A witness of nonclassical information integration in artificial and living systems

**Authors:** Daniele Faccio

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37608v2) | 📄 [PDF](https://arxiv.org/pdf/2612.37608v2)

**Summary:** A defining feature of many complex systems, from biological brains to artificial neural networks, is their ability to combine information distributed across their constituent parts into a coherent whole. Integrated information seeks to quantify this collective property. A fundamental question then is whether quantum mechanics allows physical systems to integrate information in ways that are inaccessible to classical systems with equivalent local resources. Establishing the presence of quantum pr...

---

### 9. Plasticity, dynamical stability, and criticality as distinct coordinates of change

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37466v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37466v1)

**Summary:** Whether a contextual input changes a system depends not only on its direction and magnitude but also on the system's capacity to respond. I argue that this capacity requires three distinct coordinates: plasticity, the inverse of the configurational constraint on reconfiguration, dynamical stability, describing how rapidly perturbations decay or grow, and position relative to criticality, indicating the system's collective organization relative to change. Analytical results on network models of c...

---

### 10. The other side of plasticity: when change turns inside

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37413v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37413v1)

**Summary:** Plasticity is defined as inverse configurational constraint. When all structural coefficients keep their relative proportions, higher plasticity lowers every positive finite structural barrier that separates the current state of a system from its alternatives. This is only one side of its effect. The same constraint also limits partial alternatives, in which a part of the system changes functional state while the rest retains its own. Here I show that, under the same condition, the barriers towa...

---

### 11. Correlation structures in English through the lens of large language models

**Authors:** Colin Scheibner, Lindsay M. Smith, William Bialek

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37392v1)

**Summary:** The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For...

---

### 12. Probing the Representational Structure of Food and Social Craving in the Human Brain

**Authors:** Anna Palatkina, Jie Mei

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37204v1)

**Summary:** Fasting and social isolation can each induce state-specific cravings. Previous studies have investigated if food cues after fasting and social cues after isolation elicit similar neural activations in midbrain. How these states shape the relationships among neural representations of different visual cues across various brain regions remains unclear. We reanalyzed fMRI data from a cohort of 32 participants who viewed food, flowers and social cues following baseline, fasting and social isolation s...

---

### 13. A systems-level perspective on C. elegans sensorium through entropy triangles and concept lattices

**Authors:** Emma Reyner-Fuentes, Carmen Peláez-Moreno, Francisco J. Valverde-Albacete

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36894v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36894v1)

**Summary:** Caenorhabditis elegans encodes diverse chemicals with eleven sensory neuron pairs through graded, distributed responses that vary with stimulus intensity. How this code is organized remains unclear. Analysis requires tracking each stimulus and neuron across response strengths.   We introduce CLasIC (Concept Lattices as Information Channels), a neuro-symbolic framework that treats each K-Formal Concept Analysis lattice as an information channel from odorants to neurons. Varying the threshold of e...

---

### 14. Does deterministic inversion of diffusion models reproduce human brightness illusions?

**Authors:** Naoyuki Awano

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36202v1)

**Summary:** Many brightness illusions have been explained by difference-of-Gaussians (DoG) models, which predict their direction, size dependence and spatial form. Diffusion models have been reported to change images in the direction of these illusions during deterministic inversion. Stimuli of six illusions were inverted with ten diffusion models (diffusion and flow-matching formulations, in latent and pixel space), and decoded luminance changes were evaluated against five criteria: human direction, magnit...

---

### 15. Inductive Biases in Natural Systems

**Authors:** Michael J. Tarr

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36167v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36167v1)

**Summary:** Contemporary AI has achieved remarkable progress through scale and empirical trial and error, yet this paradigm leaves models to learn computational solutions from scratch for problems that evolution has already solved. Natural intelligence takes a different path, distilling evolutionary adaptations into genetically encoded inductive biases that shape neural architecture and guide experience-dependent learning. Here, I examine four biological forms of inductive bias and their implications for ar...

---

### 16. Active 3D Visuomotor Problem-Solving: Block-Copying Revisited

**Authors:** Markus D. Solbach, Mohit Goyal, Sakar Khattar, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36156v1)

**Summary:** Although humans and now machines (let alone many animals) can perform interesting and useful visual tasks using single images as the only input, the full breadth of human visual intelligence depends on our dynamic connection with the physical world around us. We both visually probe our 3D world and manipulate its spatial geometry depending on how we seek to achieve our goals. This study, extending the seminal work of the Ballard-Hayhoe lab and collaborators, investigates human visual problem-sol...

---

### 17. Collective Field Theory of Neural Systems.III. Nonequilibrium Collective Dynamics and Phase Organization

**Authors:** Byung Gyu Chae

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36129v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36129v1)

**Summary:** Biological neural systems exhibit collective dynamics, including oscillations, temporal coherence, and dynamical transitions across diverse scales. Building on the theory of collective neural order in Part I and internal structural dynamics in Part II, we extend Cognitive Field Theory to nonequilibrium collective dynamics and phase organization. From microscopic neural dynamics with nonreciprocal interactions, we derive a collective field theory with a matrix-valued memory kernel and frequency-d...

---

### 18. When Good Brain Predictors Make Bad Brain Controllers: A Regression Theory of Prediction-Control Dissociation

**Authors:** Binxu Wang, Jacob S. Prince, Margaret S. Livingstone, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36122v1)

**Summary:** Deep neural networks are increasingly used both as encoding models of visual cortex and as controllers that synthesize images to drive neural responses toward desired states. Recent in vivo experiments reveal a striking dissociation: models with nearly identical held-out accuracy can generate qualitatively different stimuli and differ sharply in control; across models, control performance is more closely associated with input-gradient structure than with predictive accuracy. We develop a geometr...

---

### 19. Motivated Emotional Mind: Selective Reactivation of Sensory Maps

**Authors:** Vladimir Veselov, Wieslaw L. Galus

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.36029v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36029v1)

**Summary:** Within the Motivated Emotional Mind (MEM) model, we investigate a circuit inspired by the organisation of the visual cortex. It connects a lower-level sensory map, as in primary visual cortex, to a higher-level population that integrates object features. The feedforward pathway conveys sensory signals, and descending projections can reactivate a pattern corresponding to a learned feature. We derive a two-level feedback model with delay from the MEM equations and identify the threshold at which t...

---

### 20. Why a conscious workspace might benefit from quantum memory

**Authors:** Christoph Simon

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.37411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37411v1)

**Summary:** Quantum entanglement has been proposed as a physical basis for the unity of conscious experience. I suggest that the same entangled state could serve as working memory in a conscious workspace. I propose that the workspace uses this memory to recognize patterns in recent changes that can direct attention and thereby guide action. I illustrate this possibility with a task called distributed Fourier sampling. The memory encodes an earlier observation. When a new observation arrives, the readout re...

---

### 21. A Lumped-Element Middle-Ear and Cochlear Model of Middle-Ear Muscle Reflex Dynamics

**Authors:** Morgan Thienpont, F. Deloche, P. Devolder, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34580v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34580v1)

**Summary:** The middle-ear muscle reflex (MEMR) contributes to auditory processing and protection, yet its mechanics, dynamics, and impairments remain incompletely understood. To close the gap between MEMR observations and its generators, this study presents an integrated computational framework that extends a one-dimensional transmission-line model of the cochlear mechanics and auditory nerve with a lumped-element middle-ear model to simulate and investigate MEMR dynamics. The MEMR-induced change in stapes...

---

### 22. Universal Brain Model: scaling a single architecture across recording devices

**Authors:** Hubert Banville, Stéphane d'Ascoli, Simon Dahan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34411v1)

**Summary:** Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), f...

---

### 23. Neuroforecasting Advertising Liking with Predicted Brain Responses

**Authors:** Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34332v1)

**Summary:** Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we f...

---

### 24. A generalisable foundation model of human electrophysiology with a shared cortical representation

**Authors:** Qinfan Xiao, Zheqi Yuan, Jimin Zhuang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34320v1)

**Summary:** Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse subjects, devices and moda...

---

### 25. Space, time, energy, and data: A multi-resource cost framework for neural computation

**Authors:** Eivinas Butkus, Jascha Achterberg, Vijay Balasubramanian, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33923v1)

**Summary:** Intelligence can be defined as the ability to achieve goals with limited and costly resources. There are four broad categories of computational resources: space, time, energy, and data. Understanding how limited resources shape natural intelligence is key to explaining brain computation. Understanding how brains achieve so much with so little would also help us build more efficient AI. Cognitive computational neuroscience has typically optimized neural network models according to task performanc...

---

### 26. Diagnosing mean-field reductions of spiking networks with machine learning: from single-neuron fits to network forecasts

**Authors:** Yannaël Bossard, Axel Even, Hugo M. Martin, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33347v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33347v1)

**Summary:** A transfer function that predicts single-neuron firing more accurately can give a worse forecast of population activity. We traced this reversal by replacing parts of a first-order mean field with small neural networks and testing four-second forecasts of excitatory and inhibitory firing rates and mean adaptation in a recurrent network of adaptive exponential integrate-and-fire neurons. At matched mean input rates, isolated excitatory neurons fired more slowly when we replayed recorded synaptic ...

---

### 27. A DNA rhapsody on data storage and processing

**Authors:** Peter R. Cook

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32142v1)

**Summary:** I compare information processing in DNA and computers. The potential coding capacity of our reference genome is arguably beyond the limit of everyday comprehension as it is just one of many billions of possible sequences. DNA can store thousands of more bytes per gram than silicon using a billionth of the energy, some DNA frozen two million years ago is so stable it still encodes an entire ecosystem, and our germline mutation rate is tiny. Silicon's edges are data-transfer speed and programming ...

---

### 28. Sharp stability constants of the weighted mean equation on an interval

**Authors:** Adam Y. Shavit

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31835v1)

**Summary:** In a symmetric loudness match, a listener sets one tone, played to both ears, to sound as loud as two tones split between the ears. Suppose the listener's loudness scale averages each match with a fixed ear weight $η$. Then a candidate scale that misses every match by at most $\varepsilon$ lies within $C(η)\,\varepsilon$ of some straight-line function of the listener's scale. The smallest such factor $C(η)$ is the stability constant of the weighted mean equation on a bounded interval, the range ...

---

### 29. edgeofpy: a Python toolbox for measuring the distance to criticality in brain dynamics

**Authors:** Jordan O'Byrne, Karim Jerbi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31634v1)

**Summary:** The hypothesis that the brain operates near a critical point, poised between order and disorder, has motivated many ways of measuring how close neural activity lies to such a transition. These measures come from separate traditions (neuronal avalanches, the edge of chaos, the edge of synchrony, covariance-based stability and maximum-entropy models), and each has its own software, conventions and pitfalls, which makes results hard to compare and easy to misread. Here we present edgeofpy, an open-...

---

### 30. Critical Period Order Shapes Representational Learning in Connected Sensory Pathways

**Authors:** Jonathan Kubik, Devon Jarvis, Jie Mei

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.36985v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36985v1)

**Summary:** During development, the primary somatosensory, auditory and visual cortices undergo critical periods of heightened plasticity, during which they are strongly shaped by sensory experience. Strikingly, the order in which different sensory cortices mature is conserved across a wide range of species. Using artificial neural networks with predictive local learning rules, we show that feedforward connections between sensory areas can cause destructive interference, which is mitigated if the area with ...

---

### 31. Does Claude possess a conscious global workspace? A commentary on "Verbalizable Representations Form a Global Workspace in Language Models" (Gurnee et al., Anthropic)

**Authors:** Stanislas Dehaene, Lionel Naccache

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30393v1)

**Summary:** Inspired by the neuroscientific theory of a global neuronal workspace (GNW), Gurnee et al. report the discovery, within a band of intermediate layers of a large language model, of a reportable subframe called "J-space" with several points of close similarity to the human GNW. We describe those parallels, discuss their limits, and propose several additional tests inspired by cognitive neuroscience findings. We close by stressing that, although the machine approximates the functional architecture ...

---

### 32. Data-Enabled Local Reach-Avoid Control Near Saddle Equilibria with a Neuronal Interpretation

**Authors:** Ábel Ságodi, Joshua L. Pughe-Sanford, Xuehao Ding, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.29830v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29830v1)

**Summary:** Control is often most valuable precisely where autonomous dynamics are most fragile, and neighborhoods of saddle equilibria provide a canonical local setting in which small perturbations can redirect trajectories toward qualitatively different futures. We study a local stochastic reach-avoid control problem near a saddle equilibrium with a single unstable mode. The objective is to steer trajectories toward a desired region along the unstable coordinate while avoiding escape to the opposite side ...

---

### 33. Across-Brain Rhythms

**Authors:** Nicolás Hinrichs, Merle Fairhurst, Benjamin Rieger, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29661v1)

**Summary:** Neural oscillations are usually studied within single brains, yet human behaviour unfolds between them. Hyperscanning shows that partners converge and diverge in language, movement, physiology and neural activity, but its inter-brain synchrony is measured in 27 ways across 215 studies and can arise from shared input or similar behaviour alone. A single synchrony value says little about where partners are coupled or how. We argue that partners can converge at one level, neural, autonomic, behavio...

---

### 34. Which Stimuli to Scan? Small Image-Set Selection for Image-to-fmri Encoder Training

**Authors:** Navve Wasserman, Roman Beliy, Alex Nguyen, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29576v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29576v1)

**Summary:** Functional MRI (fMRI) offers a powerful way to study human visual perception. Recently, Image-to-fMRI encoders trained on hundreds of participant-specific image--fMRI pairs were shown to accurately predict the participant's fMRI response to new images. However, collecting such extensive training data is often infeasible due to high scanning costs and the limited availability of participants. Achieving higher accuracy with smaller training sets would substantially broaden the applicability of the...

---

### 35. Intracranial recordings from different subjects as a geometry prior for reading natural sounds from human fMRI

**Authors:** Omer Shalev, Yuval Tamir

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28496v1)

**Summary:** Intracranial recordings resolve neural populations that functional MRI blurs, but they come from few patients with sparse electrode coverage. Here, we ask whether a description of natural sounds taken from electrocorticography (ECoG) in one group of people helps to read the same sounds from fMRI in another. We used public data: 15 response components from 272 electrodes in 15 patients, and the fMRI responses of 10 volunteers to the same 165 sounds. Every test was scored on sounds left out of fit...

---

### 36. Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**Authors:** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28320v1)

**Summary:** Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...

---

### 37. Heterogeneous Delays Bias Bump Stability While Preserving a Continuous Attractor

**Authors:** Noah Parks, Zachary P. Kilpatrick

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27747v1)

**Summary:** Propagation delays arise in neural circuits from the finite speed of membrane and synaptic signaling. Circuit models typically take delays to be uniform or to depend on the distance between neurons, which preserves translation symmetry. However, the heterogeneous topography of neural architecture may impose more intricate propagation delay relationships. We study a neural field whose coupling delay depends on the positions of both presynaptic and postsynaptic neurons, and we ask how this heterog...

---

### 38. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 39. Are we aligned yet?

**Authors:** Shiyun Dong, Minh Vu Pham, Jie Mei

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27075v1)

**Summary:** Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...

---

### 40. Human brain maps shape psychological response profiles in LLMs

**Authors:** Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26929v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26929v1)

**Summary:** Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...

---

### 41. Learning to forecast time series independently of the observer

**Authors:** Divyansh Gupta, Robert L. Peach, Adam Gosztolai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26736v1)

**Summary:** Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an under...

---

### 42. When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory

**Authors:** José R. Portillo, Fernando Soler-Toscano

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26452v1)

**Summary:** Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems...

---

### 43. Spike Train Spotting: a novel method to infer synaptic connectivity in brain organoids

**Authors:** Gregorio Rebecchi, Moses Mugonza, Gilles Scarella, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26256v1)

**Summary:** Background Inferring synaptic connectivity from extracellular spike train recordings is a challenge in neuroscience, with direct implications for understanding how neural circuits learn, adapt, evolve. High-density microelectrode arrays (HD-MEAs) now enable to record hundreds to thousands of neurons simultaneously, yet the problem of reliably reconstructing the underlying connectivity from such data remains open New method We develop a new connectivity inference method based on Hawkes processes ...

---

### 44. ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**Authors:** Jun Ye, Yuting Li

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25973v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25973v1)

**Summary:** Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer,...

---

### 45. Few-Shot Cross-Day Neural Decoding of Attempted Handwriting

**Authors:** Yue Chen, Menghan Li, Tatsuo S. Okubo

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25948v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25948v1)

**Summary:** Intracortical brain-computer interfaces (iBCIs) can restore movement and communication, but neural drift can degrade performance across recording sessions and make frequent recalibration burdensome. Conventional approaches jointly train a shared decoder with session-specific input layers, but their effectiveness when only limited calibration data are available for a new session remains unclear. Here, we compare conventional joint training using session-specific input-layer parameters against a t...

---

### 46. An information budget for neural decoding

**Authors:** Michael X Cohen

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25541v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25541v1)

**Summary:** Decoding accuracy is used as evidence for neural representations, as the objective of brain-computer interfaces, and as the premise of neural-data regulation, yet it confounds how much information a recording contains with how well a decoder extracts it. We present a decoding information budget that follows an explicit neural code from spikes to electrodes, and computes the information available to an ideal observer at each stage. The budget separates the losses due to the physics of the measure...

---

### 47. A foundation model of visual brain activity across modalities and species

**Authors:** Dongyang Li, Fan Ye, Liyuan Wang, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24909v1)

**Summary:** Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potential...

---

### 48. How recurrent networks learn from many patterns: a forward-backward dynamical mean-field theory

**Authors:** Mauricio Diaz-Ortiz, Christian Keup, Pietro Rotondo, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24853v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24853v1)

**Summary:** Recurrent networks learn by reshaping the weights that govern their dynamics, and how they do so, when the number of training patterns is comparable to the number of neurons, has remained beyond the reach of existing theories. In this work, we develop a dynamical mean-field theory of Bayesian learning in this regime. For linear networks trained on sequences of T steps, learning is described by a single T x T matrix, the covariance of the readout weights carried backward through the dynamics, who...

---

### 49. Neural Decoding for Brain-Machine Interfaces: A Review and Roadmap via the Lens of Signal Separation

**Authors:** Yangang Li, Yueming Wang

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24729v1)

**Summary:** Neural decoding for intracortical brain-machine interfaces (BMIs) faces two persistent challenges: achieving high within-domain accuracy and maintaining cross-domain robustness. Substantial trial-to-trial variability and limited understanding of complex neural structures and their behavioral roles complicate decoder design, while cross-session nonstationarity undermines robustness. We classify and analyze existing decoders through two complementary lenses: neural signal separation and the model-...

---

### 50. Developmental Reorganization of Neuronal Activity from One-Mode to Many-Mode Criticality

**Authors:** Gustavo Menesse, Joaquín J. Torres, Enrique G. Toribio, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24200v1)

**Summary:** In the developing brain, spontaneous activity guides circuit formation, with highly synchronized bursts progressively giving way to weakly correlated, sparse activity as inhibition matures. How this transition reshapes the collective and informational organization of neural activity beyond the reduction in mean pairwise correlations, and which circuit changes underlie it, remain unclear. Combining longitudinal two-photon calcium imaging of developing mouse somatosensory cortex, adult recordings ...

---

## stat.ML

**50 papers**

### 1. Which Observations Should AI Label? Optimal Query Strategy for Optimal Statistical Inference

**Authors:** Jiawei Shan, Chi-Shian Dai, Jiwei Zhao

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39758v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39758v1)

**Summary:** Synthetic labels generated by AI models are increasingly used to enhance statistical inference when gold-standard labels are scarce. However, obtaining synthetic labels at scale can be prohibitively expensive or time-consuming, especially when the unlabeled pool is massive and the label generation involves processing unstructured data such as images or texts. How to make the best use of a limited query budget, namely which units to query and how to use the resulting synthetic labels, remains lar...

---

### 2. Calibration Without a Calibration Set: Analytic Leave-One-Out Temperature Scaling for Ridge Classifiers

**Authors:** Farhad Pourkamali-Anaraki, Nisar R. Ahmed

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39656v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39656v1)

**Summary:** Ridge classifiers provide an analytic approach to adapting pretrained models to downstream classification tasks by learning a linear prediction head through regularized least squares on frozen feature representations. However, applying softmax directly to their class scores can produce substantially underconfident predictions, even when classification accuracy is high. To address this problem, we propose an analytic calibration framework that requires no separate calibration set. The framework r...

---

### 3. Trajectory-Adaptive Stopping Rules for Muon and its Variants

**Authors:** Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39558v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39558v1)

**Summary:** We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of ...

---

### 4. Renewable sparse tensor-on-tensor regression with modewise subspace correction

**Authors:** Wenxing Guo, Linglong Kong, Bei Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39497v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39497v1)

**Summary:** Low-rank tensor regression reduces coefficient complexity but leaves the quadratic storage cost of historical Gram matrices unresolved. We propose modewise renewable tensor regression with subspace correction (MRT-SC) for sparse tensor-on-tensor regression with streaming data. Combining additive modewise second moments with empirical Gram actions on a fixed multilinear subspace yields a positive semidefinite Gram surrogate that preserves the loss and gradient along retained directions, maintains...

---

### 5. Learning Theory of Mini-Batch SGD for Two-Layer Kolmogorov-Arnold Networks

**Authors:** Puyu Wang, Junyu Zhou, Philipp Liznerski, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39443v1)

**Summary:** In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases. We establish general reference-point bounds for both optimization and population risk. The analysis combines refined control of stochastic gradient fluctuations, which ensures trajectory localization, with localized on-aver...

---

### 6. Active Estimation and Inference for Logistic Regression with Imbalanced Data

**Authors:** Lehao Fu, Yang Ning

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39416v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39416v1)

**Summary:** We study logistic regression with a vanishing minority class proportion $δ$ when covariates are available for a pool of $N$ observations but only $n$ labels can be acquired in expectation. We propose a two-stage active sampling algorithm that first obtains a pilot estimator from a random sample and then samples observations from an active set near the estimated Bayes decision boundary. Our results reveal that active sampling substantially alleviates the degeneracy of the Fisher information under...

---

### 7. Least Squares for Robust Value Function Learning

**Authors:** Hao Cheng, Lican Kang, Jerry Zhijian Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39376v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39376v1)

**Summary:** In this work, we study robust optimal action-value function estimation from offline observations on continuous state and action spaces. The unknown transition kernel prevents direct evaluation of the robust Bellman operator. We propose a framework that separates conditional transition modeling from robust value learning. A conditional diffusion model learns the nominal transition distribution, and samples from the fitted model are used to construct empirical robust Bellman operators for Kullback...

---

### 8. A New Definition of True Negatives in Multiclass Classification

**Authors:** Spencer Angus Thomas

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39271v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39271v1)

**Summary:** In classification tasks, a true negative (TN) is defined as an instance correctly identified as not pertaining to the target class. This conventional definition is sufficient for binary cases, though when extending to multiclass problems is unreliable and inflates TN-based performance scores. We demonstrate with a range of classification models and datasets that non-TN based metrics decrease with increasing number of classes, while TN-based performance metrics remain near constant due to increas...

---

### 9. Bounded-Memory Dirichlet Process Posterior Sampling: Logarithmic Regret Where Parametric Approximations Stall

**Authors:** Sumit Vashishtha, Odalric-Ambrym Maillard

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39248v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39248v1)

**Summary:** Thompson Sampling achieves logarithmic frequentist regret in conjugate exponential families, yet real-world bandit rewards are often multimodal, heavy-tailed, or lack known support bounds. In these settings, parametric Laplace approximations frequently freeze on suboptimal arms, whereas Non-Parametric Thompson Sampling (NPTS) and full-history Dirichlet Process Posterior Sampling (DPPS) require linear $\mathcal{O}(t)$ per-step computation and, for NPTS, a known reward upper bound. We first clarif...

---

### 10. Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?

**Authors:** Nicholas Chen

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39205v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39205v1)

**Summary:** AI agents increasingly propose scientific experiments, and scientists often decide which ones to pursue before outcomes are available. One criterion for delegating this review to a model is whether it agrees with a scientist as often as two independent reviews by that scientist agree with each other. We show that this criterion can certify a worse decision rule while rejecting a perfectly accurate one. We study a reviewer who sometimes correctly identifies whether an experiment would produce a h...

---

### 11. Probabilistic Robust Multi-Objective Bayesian Optimization via Path-wise Risk Measures of the Realized Front

**Authors:** Alireza Hosseinzadeh, Mauricio A. Álvarez, Richard Allmendinger

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39133v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39133v1)

**Summary:** Real-world optimization often involves multiple conflicting objectives that are highly sensitive to input perturbations and requires risk-averse guarantees. For expensive black-box objectives, Bayesian optimization is widely used, and its probabilistic robust multi-objective form commonly scores a set of designs by the hypervolume of the union of their multivariate value-at-risk (MVaR) sets. This study identifies two limitations of that score. Points within a single MVaR set are thresholds met b...

---

### 12. Binary Imbalanced Classification under Random Classification Noise

**Authors:** Dimitrios I. Diochnos, Keng-Hung Steven Lin, Ting-Hung Yu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39080v1)

**Summary:** We study binary classification in Leslie Valiant's Probably Approximately Correct (PAC) model of learning with the additional requirements of establishing high recall and high precision. We do so when the training examples have been corrupted by random classification noise, as in the model of Angluin and Laird, and neither the noise rate $η<1/2$ nor the minority-class prevalence $p$ is known ahead of time. Under the assumption that a hypothesis space $\mathcal{H}$ of finite VC dimension is at le...

---

### 13. When Combining Sources Improves Estimation but Hurts Retrieval

**Authors:** Anuar Aimoldin, Ayana Mussabayeva, Yankai Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39071v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39071v1)

**Summary:** Combining a few relevant examples with an independent source can improve our estimate of what to look for yet leave us with fewer relevant results. We study few-shot retrieval in a high-dimensional Gaussian model. In the large-pool limit, we show when competition from irrelevant records creates two thresholds in the fraction returned. Below the first, the examples alone maximize precision, while the weight best for estimation helps only above the second. In between, that weight hurts retrieval, ...

---

### 14. Distance to Drift for Financial Boundary Monitoring

**Authors:** Abdullah Karasan, Gerhard-Wilhelm Weber

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39067v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39067v1)

**Summary:** Effective financial monitoring should not only identify when a boundary is crossed, but also assess how close a series is to that boundary and how likely it is to reach it. To address this problem, we introduce the Distance to Drift, which connects the volatility-scaled distance of a series from its review boundary with crossing probabilities, the time to crossing and monitoring priorities. The approach combines a Brownian benchmark that provides analytical first-passage approximations with an a...

---

### 15. When Independent Noise Outranks Correlated Signal: Max-Selection Bias in Random Forests

**Authors:** Alison Durst, Benedikt Fröhlich, Merle Behr

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38959v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38959v1)

**Summary:** Random forests (RF) grow trees greedily, choosing at every node the candidate split with the largest impurity decrease. We show that this max-selection step is a source of bias when features are correlated, and that the bias carries over to feature-importance (FI) scores. Correlated features induce similar candidate impurity decreases and therefore compete for splits as though they were fewer, whereas independent features keep the advantage of nearly independent draws. Consequently, independent ...

---

### 16. Robust Operator Learning under Realistic Noise

**Authors:** Ramzi Dakhmouche, Lydia Aslanidou, Ivan Lunati, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38722v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38722v1)

**Summary:** Neural operators are transforming scientific computing, promising to compress hours of numerical simulation into milliseconds of inference across fluid dynamics, climate science, and biomedicine. Yet this promise quietly assumes something real instruments rarely deliver: clean, perfectly measured data. Sensor faults, motion artifacts, and environmental interference corrupt real measurements with heavy-tailed, spatially or temporally correlated noise. Here we show that robustness does not have to...

---

### 17. Regret Lower Bounds for Best-of-Both-Worlds Bandits under Self-Bounding Constraints

**Authors:** Masahiro Kato, Kei Nakagawa

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38682v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38682v1)

**Summary:** We study regret lower bounds for best-of-both-worlds bandits under a self-bounding constraint. For $K$ arms and $T$ rounds, the constraint requires regret to be at least the gap parameter $Δ$ times the expected number of selections of arms other than a fixed arm $i^*$ minus the corruption level $C$. When losses may depend on past actions, we prove a minimax lower bound of order $\sqrt{CS\log(TΔ/C)}$ over all policies for an intermediate range of $C$, where $S=(K-1)/Δ$. Our bound matches the lead...

---

### 18. Optimal Spend Perturbation for Campaign Budget Allocation

**Authors:** Eunseok Yang, Gibeom Kwon, Kyung-Min Kim

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38547v1)

**Summary:** An advertising budget allocator must learn how each campaign's value responds to spend as these responses drift over time. This learning requires exploration, which improves estimates of marginal returns but reduces short-term value. Existing bandit allocators set how much to explore through confidence widths or posterior spreads, which are not tied to what exploration costs or gains. We propose Optimal Spend Perturbation (OSP), which perturbs spend by zero-sum random amounts whose variances bal...

---

### 19. Optimal Sliced Wasserstein via Slicing Measures

**Authors:** Khai Nguyen

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38371v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38371v1)

**Summary:** Existing variants of sliced Wasserstein (SW) distances integrate the one-dimensional projected Wasserstein distance with respect to a slicing distribution over the projection function. As a result, they might form loose lower bounds of Wasserstein distance. We go beyond slicing distributions and consider a slicing measure, which is a nonnegative measure over the projection function that is only required to yield a lower bound of Wasserstein distance. We define Optimal Sliced Wasserstein (OSW) di...

---

### 20. Beyond Uniform Fisher Non-Degeneracy: Exploratory Compatible Regression for Policy Optimization

**Authors:** Ankur Naskar, Naman Saxena, Swetha Ganesh, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38297v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38297v1)

**Summary:** Global convergence analyses of policy gradient methods often rely on uniform Fisher non-degeneracy and strong function approximation assumptions. We show that a widely used combination of these assumptions, when imposed at every parameter, restricts the objective landscape and forces the objective to be constant when approximation error is zero. We relax these requirements by controlling average underestimation rather than mean-squared approximation error, and requiring the update estimation pro...

---

### 21. Threshold Kernels: How Discrete Jumps Govern Dense Low-Bit Training

**Authors:** Arian Eamaz

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38260v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38260v1)

**Summary:** A network with binary weights and activations has identical cross-entropy on two datasets at every weight setting. Yet straight-through training drives loss to zero on one, while loss on the other grows at least linearly in cumulative step size over an interval that lengthens with width. Backpropagation treats rounding as the identity, so an ignored input coordinate affects updates and gradient inner products reverse the ranking. Our threshold kernel predicts deployed loss in dense three-layer n...

---

### 22. Testing High-Dimensional Forecasts against Autoregressive Benchmarks

**Authors:** Hasan Fallahgoul

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38230v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38230v1)

**Summary:** Out-of-sample tests of whether many predictors improve on an autoregressive benchmark credit the larger model with the variance of its estimation noise. When the benchmark regresses on lags of the target, as the HAR does in volatility forecasting, the forecast weights depend on the innovations they multiply and the credit is miscentred. I integrate by parts in the standardised shocks of a GARCH recursion with Student-$t$ shocks and obtain a corrected forecast-encompassing statistic that has cond...

---

### 23. Robust Federated Newton Methods via Convex Hull Search

**Authors:** Yikai Xu, Zhao Chen, Christina Dan Wang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38183v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38183v1)

**Summary:** In modern massive data analysis, federated learning plays a critical role in enhancing scalability, efficiency and privacy protection. Heterogeneity and robustness are key aspects related to the accuracy and reliability of a federated learning algorithm. In this work, we first introduce the convex hull search method. The core technical insight in convex hull search is that we can reformulate the distributed Newton (or least-squares) problem with a convex hull constraint as a weight optimization ...

---

### 24. Stochastic Bandit Convex Optimization with Blocking Constraints

**Authors:** Ping Li, Canzhe Zhao, Yuko Kuroki, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38178v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38178v1)

**Summary:** We study stochastic bandit convex optimization with blocking constraints. After an action is selected, all actions within distance $\varepsilon$ become unavailable for the next $p-1$ rounds, where $p$ is the blocking period. Since repeatedly selecting a minimizer is, in general, infeasible, we measure regret against an offline benchmark defined by the infimum average loss over feasible cycles of $p$ actions. We show that the convexity of the loss function and the action set allows the search for...

---

### 25. Learning Gaussian Mixture Models using PSD Density Fitting

**Authors:** Sitan Chen, Alkis Kalavasis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38154v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38154v1)

**Summary:** We study the problems of density evaluation and learning to sample from a mixture of $k$ Gaussian components in $d$ dimensions with unknown means and covariances, without any separation assumptions on the underlying mixture components. We give an algorithm that learns a density evaluator from i.i.d. samples drawn from the true Gaussian mixture model (GMM) with minimum weight $λ_{\min}$ within accuracy $\varepsilon$ in total variation distance using \[ d^{\mathrm{poly}(1/λ_{\min})\log(1/\varepsil...

---

### 26. The Price of Noise in Online Imitation Learning

**Authors:** Donghoon Lee, Hyeonwoo Gil, Shinjin Kang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38141v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38141v1)

**Summary:** An expert can teach by example even if it makes mistakes. In online imitation learning, the learner attempts the task and asks the expert what to do in every situation it reaches. We let each answer come from a known corruption distribution with probability $η$ and ask how many episodes the learner needs to match the trajectories of the clean expert. Known guarantees grow with $H^2$ for the horizon $H$ or with the number $|Π|$ of candidate policies. Does the cost come from frequent mistakes or f...

---

### 27. TASK: Scalable Task-Aware Training Set Selection with Kernels

**Authors:** Youhui Ye, Liang Shi, Lanxin Xiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38090v1)

**Summary:** Large-scale datasets often contain many redundant or noisy samples, making training data selection important. We propose Task-aware Selection with Kernels (TASK), a scalable framework that selects training cases using kernel similarities. TASK learns selection weights through a kernel-based objective that balances sample representativeness and diversity across the candidate pool. To improve scalability, TASK builds a low-rank kernel approximation from a small set of landmark cases, yielding line...

---

### 28. Distribution-Free Regularity Bounds for Diffusion Models

**Authors:** Yuan Gao, Yuling Jiao

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37978v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37978v1)

**Summary:** Gaussian smoothing makes the optimal noise predictor in diffusion models infinitely differentiable for any target distribution. Yet small changes in the noisy observation can shift posterior mass between widely separated regions of data space. We study how this competition affects the regularity of the predictor and the local discretization error of diffusion samplers. By analyzing how Gaussian likelihoods cancel under complex perturbations, we characterize the sharp trade-off between the radii ...

---

### 29. Source Alignment or Signal Strength? The Value of Side Information in Direction Estimation

**Authors:** Anuar Aimoldin, Ayana Mussabayeva, Yankai Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37971v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37971v1)

**Summary:** A learner estimates a mean vector's direction from a noisy observation and a source direction of unknown accuracy. Which helps more, knowing the mean's length or its angle to the source? We score estimates by their expected cosine with the true direction. Our benchmark is the best score a learner given both numbers can guarantee. Minimax regret is the smallest worst-case shortfall from this benchmark. Under isotropic Gaussian noise, a normalized James-Stein rule uses neither number yet matches t...

---

### 30. Quickly approximating a learning algorithm while preserving its statistical rate

**Authors:** Salvador V. Balkus, Nima S. Hejazi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37967v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37967v1)

**Summary:** In many statistical problems, especially in semi-parametric estimation for missing data and causal inference, estimators of nuisance parameters are required to converge in loss-based dissimilarity to the true underlying function at a "fast" rate. Non-parametric estimators possessing favorable convergence rates may be constructed using a tensor product model or some other form with an extremely large number of parameters. As such, they are often too computationally intensive to fit on modern data...

---

### 31. DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin

**Authors:** Mehrdad Mohammadi, Douglas G. Simpson

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37718v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37718v1)

**Summary:** Dynamic prediction in longitudinal studies often conditions on age or disease duration measured from an estimated rather than observed origin, leading to systematic timing errors. We propose distributional registration (DReg), a modular approach that constructs a calibrated age from pre-landmark biomarker histories before modeling residual event risk. The method aligns individual biomarker histories with age-indexed population templates through a weighted maximum mean discrepancy criterion betwe...

---

### 32. Non-parametric diffusion models for proteins

**Authors:** Wujie Wang, Junhao Xiong, Liam Bai, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37480v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37480v1)

**Summary:** Most modern generative protein design methods rely on neural networks. Can new proteins instead be generated directly from data? Diffusion models offer a natural setting for non-parametric generation: recurring local geometry in proteins can guide denoising across scales without copying training structures. We introduce OracleDiff, a family of protein diffusion models that constructs an approximate denoiser from known structures. At each step, OracleDiff retrieves and averages fragments across u...

---

### 33. Distance Profile Distance Hierarchy for Gromov--Wasserstein

**Authors:** YoonHaeng Hur, Yuehaw Khoo, Jinxin Wang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37398v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37398v1)

**Summary:** The distance profile distance (DPD) is a computable lower bound on the Gromov--Wasserstein (GW) distance, but it can vanish between non-isomorphic metric measure spaces. In this paper, we introduce a hierarchy of \emph{higher-order} DPDs, in which the order-$k$ DPD compares the joint law of the distances from a random point to $k$ reference points. For compact metric measure spaces, the hierarchy is nondecreasing in $k$ and converges to the bilinear relaxation of GW; the limit equals GW whenever...

---

### 34. Shattering, Stars, and Thresholds

**Authors:** Steve Hanneke, Amirreza Shaeiri

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37345v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37345v1)

**Summary:** We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dependence on $d$ in the exponent cannot be improved. These three parameters are tied to PAC, active, and online learning, respectively. On a domain of $m$ points, both $\mathfrak{s}$ and $\mathfrak{t}$ are at most $m$, so we recover the polynomial growth in the Sauer-Shelah-Perles ...

---

### 35. Error analysis of PINNs for HJB equations via forward-backward splitting

**Authors:** Samuele Cipriani, Philipp Schmocker

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37292v1)

**Summary:** We combine physics-informed neural networks (PINNs) with forward-backward (FB) splitting to solve Hamilton--Jacobi--Bellman (HJB) equations in stochastic optimal control. We establish consistency using universal approximation in weighted Sobolev spaces and derive quantitative rates assuming spectral Barron regularity. Under suitable ellipticity and regularity conditions, we obtain $L^2$-stability estimates bounding the approximation error by the PDE residual, terminal mismatch, and Hamiltonian m...

---

### 36. When Does Physical Information Help Learning? Minimax Rates for Regression under an Approximate Physical Law

**Authors:** Davit Gogolashvili

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37278v1)

**Summary:** We consider the problem of estimating a regression function from the observations contaminated by random noise when the function satisfies a known linear physical law only approximately. Our estimator is based on physics-informed kernel ridge regression (PI-KRR), where the squared residual of the law is added to the objective of kernel ridge regression. We derive non-asymptotic upper bounds for the expected squared prediction error of this estimator. When the kernel and the physical operator sha...

---

### 37. Nonconvergent Nesterov Trajectories for Smooth Convex Objectives

**Authors:** Peyman Morteza

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36924v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36924v1)

**Summary:** For every $0<α<3$, we construct a smooth, convex function $f:\R^2\to\R$ such that both $f$ and its gradient are globally Lipschitz. The minimizers of $f$ form a line segment, and a bounded Nesterov trajectory has this entire segment as its set of accumulation points, while its velocity and objective values converge to zero. We also construct a smooth convex objective with the same Lipschitz properties for which the minimizers form a ray and the trajectory escapes to infinity. Our results show th...

---

### 38. Hidden Probabilistic Structures in Depth-2 Neural Networks

**Authors:** Raian Suzuki, Saori Morimoto, Makoto Katori

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.39320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39320v1)

**Summary:** We reveal hidden probabilistic structures in depth-2 neural networks with the hyperbolic tangent activation function. Inspired by the ensemble description in statistical mechanics, we represent deterministic target functions through ensemble averages of neural network outputs. The target function spaces are Gaussian-weighted $L^2$ spaces in arbitrary dimensions and the standard $L^2$ space in one dimension. We construct families of exact representations for their Gaussian-weighted Hermite and ge...

---

### 39. A Modular Law of Robustness: Heterogeneous Mixtures, Vector-Valued Predictors, and Dependent Data

**Authors:** Tobias J. Peter

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36590v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36590v1)

**Summary:** Bubeck and Sellke's law of robustness says that fitting $n$ noisy samples $\varepsilon$ below the conditional-noise level with a $p$-parameter class forces Lipschitz scale $\varepsilon\sqrt{nd/Q}$, where $Q$ is the logarithmic parameter complexity. We retain this rate while relaxing, in turn, a common isoperimetric constant for all mixture components, scalar output, and sample independence. Heterogeneous mixtures depend on the weighted average of their component constants, subject to composition...

---

### 40. When Does Looping Help? Adaptive Depth and Risk Reversal in Neural Networks

**Authors:** Xinyu Tian, Xiaotong Shen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36453v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36453v1)

**Summary:** Looping can reduce worst-case prediction risk at the expense of making noise easier to fit. We quantify this tradeoff for looped and untied residual ReLU networks trained by least squares under Gaussian regression. Subject to a shared budget on distinct parameters, and given sufficient width and precision, a loop of appropriate depth achieves the minimax rate over a Holder ball of smoothness greater than one. Yet at this depth, every near-minimizer of the training objective suffers risk of the s...

---

### 41. High-Order Perturbation and Inference for Low-Rank Models: A Unified and Deterministic Framework

**Authors:** Ziliang Samuel Zhong, Shuyang Ling

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36419v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36419v1)

**Summary:** Low-rank models arise in a wide range of problems, including principal component analysis, the Procrustes problem, and low-rank matrix recovery. Many such problems can be formulated as the minimization of a nonconvex empirical objective over a matrix manifold, where the objective admits a decomposition into population and perturbation components. Classical perturbation theory primarily studies the estimation error, namely, how close an empirical global minimizer is to its population counterpart....

---

### 42. Non-Stationary Quantum Bandits under a Variation Budget

**Authors:** Jiarui Hu, Sourav Chakraborty, Lijun Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36392v1)

**Summary:** We study stochastic multi-armed bandits whose mean rewards change over time. Quantum mean estimation can use fewer queries than classical sampling. It produces one estimate from many queries to the same arm. If the mean changes during the computation, the learner cannot give earlier queries less weight as it could with individual samples. We show that periodically restarting the learner preserves a quantum advantage. For $K$ arms with bounded rewards and known variation budget $V_T$, our algorit...

---

### 43. Pareto Variational Autoencoder

**Authors:** Mincheol Cho, Yedarm Seong, Joong-Ho Won

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36387v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36387v1)

**Summary:** This paper introduces a new class of multivariate power-law distributions---the symmetric Pareto (symPareto) distribution---which can be viewed as an $\ell_1$-norm-based counterpart of the multivariate $t$ distribution, with the motivation of capturing the heavy tail of the target distribution in generative modeling and bringing robustness to noise in downstream tasks such as image denoising. The symPareto distribution possesses many attractive information-geometric properties with respect to th...

---

### 44. Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule

**Authors:** Brian Jalaian, Venkat R. Dasari

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36359v1)

**Summary:** Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up. Recent work proposes better statistical tests for this keep-or-discard decision. We argue that the first problem is that nobody measures how noisy the score is, and we measure it in four ways. First, we re-run one production LLM distillation-and-quantization pipeline, unchanged, thirty times in each of sixteen settings (480 runs): run-to-run spread varies 3.7-fold across settings, and the i...

---

### 45. How Much of Agent-Benchmark Progress Is Certifiable?

**Authors:** Ayan Chatterjee

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36344v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36344v1)

**Summary:** Agent benchmarks are used both to build systems and to report them, so a reported gain is a gain after selection. We charge selection in bits and ask which claims survive. A benchmark score can support two claims: that a system does better on new tasks from the benchmark's own environments, and that it does better in new environments. For the second claim, selection costs far more. With $n$ environments and $b$ bits of selection, the smallest gain that can be certified when every environment sho...

---

### 46. Local Attraction to Every Effective Width in Shallow ReLU Regression

**Authors:** Lei Huang, Lingyou Pang, Tianyu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36301v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36301v1)

**Summary:** How many distinct break planes can training select if every ReLU unit stays active? We construct a single strongly convex polynomial target on a three-dimensional box for which every effective width from $1$ to $m$ is locally attracting in a shallow network of width $m$. With uniform inputs, trainable biases and signed output weights, population gradient flow and full-batch gradient descent can reach each prescribed allocation of units to planes from an open set of initial parameters with distin...

---

### 47. Structural Reinforcement Learning for Continuous-Time Mean-Variance Portfolio Selection with Latent Volatility

**Authors:** Ming Cheng, Zhao Chen, Christina Dan Wang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36300v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36300v1)

**Summary:** In continuous-time mean-variance portfolio selection, replacing spot variance with a consistent estimate based on realized variation can shift the limiting root of the martingale equation for policy evaluation. We derive the bias and show how common shocks to wealth and volatility can generate it. Averaging the instruments over a fixed window while retaining one-step value increments removes the asymptotic bias. We bound the difference between feasible and full-state moments for the same window....

---

### 48. Scalable Multi-object Tracking with STARS: A Structured Trans-dimensional Rao-Blackwellised Gibbs Sampler

**Authors:** Qing Li, Runze Gan, Sara Wade, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36289v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36289v1)

**Summary:** This paper proposes STARS, a structured trans-dimensional Rao-Blackwellised Gibbs sampler for joint multi-object detection and tracking in clutter under a non-homogeneous Poisson process measurement model. We formulate multi-object tracking directly in a variable-dimensional state space and perform Bayesian inference over object number, kinematic states, extents, and data associations without pre-specifying a maximum object count. STARS embeds reversible jump Markov chain Monte Carlo (RJMCMC) mo...

---

### 49. Rate-Optimal All-Time Wasserstein Generation by Fixed ReLU Recurrences

**Authors:** Lei Huang, Lingyou Pang, Tianyu Wang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36284v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36284v1)

**Summary:** We determine the worst-case Wasserstein error for a generator that repeatedly applies one fixed ReLU layer to a state initialized from a scalar uniform input. For any Borel law on $[0,1]^k$, a single real bias programs a rational layer of width $4k+29$ to attain $W_p$ error $O_{k,p}((1+t)^{-1/k})$ at every integer time $t\geq 0$ for all finite $p\geq 1$. A matching lower bound holds for the generated laws even if a fixed-width competitor chooses all parameters and a common stopping time anew for...

---

### 50. Augmented Projection Pursuit for Debiased High-Dimensional Causal Inference

**Authors:** Meilin Wang, Wei Huang, Zheng Zhang

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36245v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36245v1)

**Summary:** High-dimensional causal inference is often complicated by nuisance estimation errors that propagate into first-order bias in the target estimator. Density ratio estimation is central to many weighting-based causal and semiparametric procedures, but is typically optimized on its own, without accounting for how its estimation error affects the downstream inferential target.   We propose Augmented Projection Pursuit Density Ratio Estimation (APPDRE), an outcome-augmented density-ratio learning fram...

---

