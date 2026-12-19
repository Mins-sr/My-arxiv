# arXiv Daily Digest - 2026-12-19

Total papers: 350

---

## cs.AI

**50 papers**

### 1. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

**Authors:** Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29444v1)

**Summary:** Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outp...

---

### 2. Joint Discrete Diffusion

**Authors:** Andreas Bjerregaard, Ole Winther

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29437v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29437v1)

**Summary:** Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalizatio...

---

### 3. FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation

**Authors:** Qingle Liu, Chunyu Liu, Wenyi Li, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29424v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29424v1)

**Summary:** Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic c...

---

### 4. Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding

**Authors:** Tommaso Galliena, Austin T. Wang, Angel X. Chang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29421v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29421v1)

**Summary:** Most 3D point cloud encoders split a point cloud into tokens with fixed geometric priors, such as voxel grids or farthest point sampling, so the number of tokens in a region depends on its size rather than the complexity of its content. In this work, we study how the choice of tokens affects self-supervised learning of 3D scene representations. We propose ATOM (Adaptive TOkens for Masked autoencoders), which learns tokens that adapt to the scene content without labels. A lightweight model learns...

---

### 5. Executable annotations of SAE features

**Authors:** Aditya N. Singh

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29416v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29416v1)

**Summary:** Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate eve...

---

### 6. What Your Policy Cannot See: Robot Data Curation via Observability Estimation

**Authors:** Tian Gao, Zhengxu Yan, Anubha Mahajan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29411v1)

**Summary:** Robot imitation learning performance depends critically on the quality of demonstration data. Even successful demonstrations may omit action-relevant information, an aspect of data quality that remains underexplored in robot data curation. We introduce FOCUS, an information-theoretic framework for quantifying observability in offline robot demonstrations, defined as the extent to which policy observations contain the action-relevant information needed to determine an appropriate action. Our key ...

---

### 7. Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation

**Authors:** Arnav Mantro, Leslie Barrett

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29410v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29410v1)

**Summary:** Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favo...

---

### 8. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion

**Authors:** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29405v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29405v1)

**Summary:** Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.   This yields linear-time algo...

---

### 9. Curse of Corpus: Do Models Reason Beyond Counting and Composition?

**Authors:** Subrata Ashe, Thomas Rochman, Naren Nallapareddy, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29403v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29403v1)

**Summary:** Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. Under the absorbing-label convention, which marks the first incorrect step and every later step as incorrect, this number can reward a verifier that reads no reasoning but knows where a step sits in a solution. Pooled over several corpora, it also rewards knowing which corpus a step came from. Because AUROC is an average over pairs of steps, both shortcuts can be measured exactly. On ou...

---

### 10. CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness

**Authors:** Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29399v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29399v1)

**Summary:** Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Neither assumption is usually tested. We introduce CRISP, a Controlled Reasoning Intervention with a Style-matched Perturbation. One generator writes a ...

---

### 11. Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt

**Authors:** Matthew Gombolay

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29398v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29398v1)

**Summary:** A long-standing goal of human--machine teaming is a team that performs better than its best member. Yet, a meta-analysis of 106 experiments found that human--AI teams, on average, outperform the human alone (Hedges' g = 0.64) while underperforming the better of the human and the AI (g = -0.23). We propose a novel mathematical framework for human--machine teaming in which co-adaptation itself can make teaming hard. We model a team as two partners who each adapt to the other through a mental model...

---

### 12. Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility

**Authors:** Sebastian Benthall

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29395v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29395v1)

**Summary:** Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external auditor. We ask under what conditions an external verifier can determine that an agentic AI system is loyal or careful. We model the system, its user, and its environment as a structural causal model and define loyalty an...

---

### 13. Benchmarking Embodied Fluid Intelligence

**Authors:** Boyang Deng, Carl Vondrick, Raja Giryes, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29393v1)

**Summary:** We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of th...

---

### 14. Training Thermodynamic Language Models for Code by Semantic Mutational Learning

**Authors:** Sai T. Reddy, Evangelos Stamkopoulos, Théo Schifferli, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29391v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29391v1)

**Summary:** Code large language models (LLMs) learn single-sequence (one-body) distributions of syntactic plausibility, yet token likelihood cannot separate specification-satisfying programs from fluent hallucinations, just as protein language models score foldability without predicting antigen binding. Softmax attention has the form of the Boltzmann distribution and sequence negative log-probability has the form of a free energy: a convergence defining computational thermodynamics and prescribing Thermodyn...

---

### 15. Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint

**Authors:** Puyu Wang, Marcio Monteiro, Dennis Wagner, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29385v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29385v1)

**Summary:** Deep one-class classification (DOCC) maps normal samples toward a fixed center, yet at test time it must distinguish unseen normal and anomalous inputs. How DOCC training shapes representations of inputs that never appear in the training objective remains poorly understood. We study the training dynamics of DOCC under gradient descent and derive a finite-time first-order description of the representation change of an unseen input. We show that its movement is determined by cumulative normal-samp...

---

### 16. Self-Induced Livelock in LLM Agent Harnesses

**Authors:** Xin Xu, Yuxiang Liu, Yang Liu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29384v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29384v1)

**Summary:** A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools. To shorten the conversation, the harness replaces older messages with a summary. This compaction can discard a file the model needs. Reading it again can trigger another compaction that discards a different file. We replaced the model with a script that reads missing files and acts as soon as they are present. We call a cycle that traps even this script a self-induced liv...

---

### 17. WAMology: What Matters in World Action Modeling

**Authors:** Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29375v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29375v1)

**Summary:** World action models (WAMs) jointly predict future video and actions, typically building on pretrained language-conditioned video models to yield generalist robot policies. Because WAMs are expensive to train, their numerous design choices remain largely under-studied, and new models often inherit them from prior work. We perform a large-scale study of WAMs, training over 200 policies and running over 3 million closed-loop trials on four benchmarks: LIBERO-based suites, RoboDojo, RoboLab, and Mol...

---

### 18. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

**Authors:** Shuhong Zheng, Sushant Veer, Thomas Tian, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29367v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29367v1)

**Summary:** World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures condit...

---

### 19. SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

**Authors:** Hao Chen, Guodong Lv, Kewei Zhang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29342v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29342v1)

**Summary:** While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM (and its low-latency asynchronous variant SwiftWAM-Async), a minimal latent flow-ma...

---

### 20. To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges

**Authors:** Adam Karvonen, Johannes Treutlein, Jan Betley, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29341v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29341v1)

**Summary:** Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its a...

---

### 21. Negotiation-Based Attacks on Language Model Agents

**Authors:** Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29325v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29325v1)

**Summary:** LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does no...

---

### 22. ReAdam: Reformulating Adam for Low-bit Quantization

**Authors:** Darshan Prabhu, Dan Jurafsky, Preethi Jyothi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29311v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29311v1)

**Summary:** Adaptive optimizers like Adam are very effective for model training, adaptively adjusting the learning rate for each learnable parameter using first- and second-order gradient statistics. However, storing these moments substantially increases the memory footprint. Existing memory-efficient optimizers aim at preserving Adam's optimizer state representation and quantizing the first- and second-order moments independently. However, these raw moments are unbounded and prone to outliers, thus requiri...

---

### 23. PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?

**Authors:** Alan Zhu, Joseph E. Gonzalez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29306v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29306v1)

**Summary:** LM agents will soon be tasked with advancing their user's interests against those of others, such as in scheduling, sales, or even diplomacy. However, most existing evaluations of agents in mixed-motive environments focus on collective outcomes or involve at most a few parties. We introduce PluribusBench, a suite of six consensus-building environments in which up to 20 agents with different preferences negotiate in real-time to reach consensus. Evaluating six LMs across 3,600 games, we find that...

---

### 24. ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation

**Authors:** Hao Shi, Yongxin Guo, Xingyuan Bu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29305v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29305v1)

**Summary:** In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos. We propose ReelBranch, a reinforcement learning framework that enables local credit assignment and policy updates before the corresponding videos are complete. At each training checkpoint, ReelBranch compares alternative arguments for the same tool using similarity-weighted estimates from a froze...

---

### 25. Executable contracts and version selection govern capability retention in artificial intelligence agents

**Authors:** Tianyi Yu, Lilin Wang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29296v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29296v1)

**Summary:** Artificial intelligence agents handing over scientific control software across isolated sessions can archive every revision yet still lose verified physical capability. Built atop OmniForge, we formalize TENET, an executable-contract framework that binds each transferable program to a typed six-tuple record, decouples computational identity from qualification authority via orthogonal cryptographic hashes, and enforces deployment selection and rollback gating. Across 1,753 frozen programs and 1,3...

---

### 26. Coordinating AI Agent Emergency Shutdowns

**Authors:** Leon Staufer, Sam Boger, Oskar Galeev, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29291v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29291v1)

**Summary:** AI agents have been implicated in a growing number of incidents involving sequences of unsanctioned actions occurring over hours or days. An emergency shutdown can limit ongoing harm by stopping or restricting an agent's activity. To enable such intervention, some lawmakers have proposed requiring "kill switches" that allow deployers to rapidly stop AI systems they control. However, the kill switch depends on a reliable process for rapidly identifying harmful behavior and communicating it to tho...

---

### 27. HCG-MoE: A Harsanyi Coalition Game Framework for Multimodal Sentiment Analysis

**Authors:** Zhe Li, Wei Liu, Yongyi Wan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29280v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29280v1)

**Summary:** Multimodal sentiment analysis requires modeling not only individual language, acoustic, and visual cues, but also their interactions. Existing fusion models often compress these cues into a single representation, making it difficult to inspect whether a prediction is supported by unimodal evidence, pairwise relations, or tri-modal context. We propose HCG-MoE, a Harsanyi coalition-guided mixture-of-experts framework that treats modalities as players in a learned coalition game. HCG-MoE estimates ...

---

### 28. Generative Verification of Evolving Code States for Early Feedback and RL Rewards

**Authors:** Zihan Ma, Taolin Zhang, Jiahao Wang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29253v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29253v1)

**Summary:** Code generation in competitive programming and repository-level engineering is a sequence of decisions over code states: complete programs, ongoing edits, and repository patches. Reinforcement learning with verifiable rewards improves these decisions beyond demonstrations when the policy gets reliable feedback before acting. At scale, short test prefixes leave candidates tied, deeper suites incur long latency tails, intermediate edits lack runnable entry points, and querying frontier models at e...

---

### 29. Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving

**Authors:** Yuxiao Chen, Maximilian Igl, Peter Karkus, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29249v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29249v1)

**Summary:** End-to-end driving policies are mostly trained by behavior cloning (BC) with human data. When such a policy drives on its own, small mistakes can take it into states its demonstrations rarely cover, and errors compound. Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the strongest driving policies. We address both. First, we build a s...

---

### 30. Training Recipes Leak Through Behavioral Fingerprints in Text-to-Image Diffusion Models

**Authors:** Shovon Paul, Xiali Hei

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29242v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29242v1)

**Summary:** A deployed text-to-image diffusion model exposes generated images while keeping its fine-tuning procedure hidden. Training choices such as LoRA rank and scaling, learning rate, batch size, and training steps therefore appear inaccessible to a black-box user. We show that generated images can nevertheless reveal these choices. We present the first systematic study of whether fine-tuning hyperparameters of text-to-image diffusion models can be inferred from generated images alone. Given only black...

---

### 31. Learning to Bargain Through an Allocation-Sensitive Value Bridge

**Authors:** Mazen Hamid, Jeremy Kedziora

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29219v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29219v1)

**Summary:** Learning to bargain within a larger sequential decision problem requires agents to identify which exchanges to make and which proposals others will accept. When the value of an exchange is endogenous to the surrounding task, agents face sparse and high variance reward signals during bargaining. We introduce a hierarchical reinforcement-learning framework that addresses this by learning an allocation-sensitive value bridge that provides immediate post-bargaining feedback without prescribing agent...

---

### 32. MisLocus: A single-cell imaging benchmark for protein mislocalization

**Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29218v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29218v1)

**Summary:** Genetic variants that alter the location of proteins within cells can disrupt protein function and contribute to disease. Microscopy can detect protein mislocalization, but benchmarking image representations for automated detection requires data for reference (healthy) proteins and their variants, with replicates that separate biological signal from technical variation. We introduce MisLocus, a single-cell imaging benchmark for variant-induced protein mislocalization. It contains approximately 3...

---

### 33. Logical Distillation of Transformer Encoders

**Authors:** Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29214v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29214v1)

**Summary:** We present an algorithm that distills transformer encoders into logical formulas. Interpretable surrogates for transformers are important for safety and scientific knowledge discovery. Recent work extracts sparse latent features from transformer activations, but these features alone do not express how information is composed across a sequence. Building on theoretical connections between transformer expressivity and linear temporal logic (LTL), we introduce iterated temporal decision trees (ITDTs...

---

### 34. Distribution-Based Synthetic Responses Support Psychometric Item Pretesting

**Authors:** Joe Watson, Cosima Fröhner, Patrick Müller, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29211v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29211v1)

**Summary:** Item pretesting poses a key bottleneck in psychometric test development, with the estimation of item parameters often demanding large, expensive human samples. We propose a new prompting approach, which obtains distributions of plausible responses to closed-format (Likert-type) items for hypothetical respondents and samples from these distributions to produce data suitable for item response theory calibration and automated test assembly. In Study 1, we systematically evaluated different large la...

---

### 35. TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery

**Authors:** Jiawei Wang, Shenghao Wang, Zexin Huang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29210v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29210v1)

**Summary:** Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over image, DNA, and taxonomi...

---

### 36. RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments

**Authors:** David Durst, Yuguang Yue, Alex Ustimenko, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29176v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29176v1)

**Summary:** The progress of artificial intelligence is commonly measured by the ability to match or surpass human performance. However, in multiplayer games, an agent must play competently and in a manner that resembles human play. Despite recent advances in generalist game-playing agents, their evaluation has focused almost exclusively on competency. In this paper, we investigate a question that remains open: how do competency and human likeness scale with training data? We present RoPlay, a behavior model...

---

### 37. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices

**Authors:** Zhixuan Liu, Ziyue Xu, Yixing Zhang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29160v1)

**Summary:** Personal AI assistants boost productivity, but cloud inference raises privacy concerns. Running frontier models locally on consumer laptops and phones remains challenging. Our key insight is that the effective inference capacity of local devices can be substantially enhanced by chunking input tokens and distributing model weights across the entire memory hierarchy, rather than relying solely on memory resources conventionally allocated for large-model inference. With systematic co-optimization o...

---

### 38. Gated Delta Hyper-Connections: Separating Residual Mixing from State Retention

**Authors:** Junyuan Shang, Zhuangfei Hu, Yehan Yang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29156v1)

**Summary:** Hyper-Connections (HC) expand Transformer residual pathways into multiple streams, offering a scaling dimension beyond model depth and width. Manifold-Constrained Hyper-Connections (mHC) stabilize cross-stream mixing, but mixing alone does not control how much of the carried state is retained: under exact doubly stochastic mixing, the stream-average component is left unattenuated as layers add new outputs. Our measurements on trained models show that this component grows faster across depth than...

---

### 39. Building Agentic Inference Platforms: The Case for Storage

**Authors:** Jonathan Terner, Lei Pan, Vasily Tarasov, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29155v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29155v1)

**Summary:** Agentic workloads have changed the memory profile of LLM inference: sessions persist across many turns and spend much of their wall-clock time waiting on tool calls and human input. The key-value state of a session that is not actively generating still has to be retained, and that working set can exceed the aggregate HBM and DRAM of the GPU fleet serving it. Scaling that capacity by adding GPU servers ties a memory problem to an accelerator purchase. A storage tier breaks that coupling, and a di...

---

### 40. AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction

**Authors:** Zirui Zhang, Litao Liu, Zilin Yuan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29152v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29152v1)

**Summary:** Next-token prediction gives language models a simple interface for both understanding and generation. Extending this idea to continuous signals such as images and robot actions is challenging because these signals are continuous vectors rather than discrete tokens. We introduce AutoFlow, a framework for next-vector prediction in autoregressive foundation models. Our key idea is to equip a language model with a conditional normalizing flow head that predicts the next continuous vector while leavi...

---

### 41. Iditarod: What Makes a Good Distributed Trace Representation?

**Authors:** Hugo Miccinilli, Ben Cohen, Ameet Talwalkar, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29133v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29133v1)

**Summary:** Distributed traces (graph-based records of individual request executions) are critical for understanding and operating production software systems across industries, supporting security, performance optimization, and debugging. However, they have received comparatively little attention in machine learning, despite rapid progress in both AI-driven software engineering and graph representation learning. We address this gap with Iditarod, the first multitask benchmark for distributed trace represen...

---

### 42. EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis

**Authors:** Yifan Zhou, Wenhao Wang, Ruiwen Hu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29131v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29131v1)

**Summary:** Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments. To address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free data synthesis framework that can dynamically adjust the synthetic distribution of training data based on the current capabilities and weaknesses of the model. \textsc{EvoSynth} maintains a hierarchical capability evoluti...

---

### 43. Artificial intelligence assistant versus manual search of national and local clinical guidelines by doctors (Clinical Arena): randomised crossover study

**Authors:** Samuel Thio, David Tang, Gordon Forbes, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29127v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29127v1)

**Summary:** Objective: To evaluate the effect of an artificial intelligence (AI) assistant that retrieves national and local guidelines, compared with manual search of the same guidelines, on the speed, accuracy and safety of doctors' answers to clinical questions. Design: Randomised, counterbalanced crossover study using written clinical vignettes. Setting: Online, United Kingdom, August to November 2026. Participants: 156 practising doctors (60 general practitioners, 68 general practice trainees, 28 in ot...

---

### 44. CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels

**Authors:** Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29125v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29125v1)

**Summary:** Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a natural choice for this task, but verifying these kernels requires models of their si...

---

### 45. SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents

**Authors:** Gwihwan Go, Yujue Wang, Chijin Zhou, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29124v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29124v1)

**Summary:** Coding agents spend substantial token budgets exploring repositories through text searches and code reads. These operations return line-based fragments, often prompting additional queries to identify complete definitions and follow relationships between symbols. Existing approaches reduce this overhead through context pruning or structured navigation, but may introduce additional dependencies, such as auxiliary models or dedicated analysis pipelines. Moreover, providing navigation tools alone do...

---

### 46. Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs

**Authors:** Lorenzo Calisti, Leonardo Bigelli, Emanuele Lattanzi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29121v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29121v1)

**Summary:** Weight-Space Programming (WSP) is a recent development in which general-purpose Large Language Models (LLMs) directly write the parameters of neural networks instead of learning them through gradient-based optimization. This work presents an empirical investigation of WSP for wearable Human Activity Recognition (HAR). Three Claude models (Haiku, Sonnet and Opus) are instructed to assign the weights and biases of a fixed, zero-initialized one-dimensional convolutional neural network on four publi...

---

### 47. When the target is still in the input: how added corruptions change what masked pretraining learns in medical imaging

**Authors:** Tirthajit Baruah, Punit Rathore

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29120v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29120v1)

**Summary:** Self-supervised pretraining for medical images often restores patches damaged by multiple corruptions simultaneously, such as masking, noise, and rotation, on the assumption that each corruption teaches something useful. In our initial experiments, which varied corruption strengths, how corruptions are combined, and auxiliary objectives, no combination reliably improved on its best component. To understand why, we study the simplest composite case in a controlled setup rather than propose a meth...

---

### 48. Quantifying Modality Contribution in Continuous User Memory

**Authors:** Yurii Laba, Kyrylo Yemets, Viktor Zozulia, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29118v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29118v1)

**Summary:** Personalized desktop agents must transform continuous, multimodal traces of user activity into a memory that contains enough useful information for retrieval while remaining compact over time. However, it remains unclear which observation modalities capture the most useful user knowledge, how complementary those modalities are, and how repeated observations should be consolidated without losing meaningful updates or recurring behavior. Our work quantifies how different modalities contribute to p...

---

### 49. Juno: a Volumetric Foundation Model for Breast MRI

**Authors:** Vivien van Veldhuizen, Tim Veenboer, Eric Marcus, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29117v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29117v1)

**Summary:** Breast MRI is a multi-sequence, volumetric modality for breast cancer screening, diagnosis and treatment monitoring, yet deep learning models in this domain remain limited by scarce expert annotations and single-task specialization. Existing medical imaging foundation models are trained on radiology broadly and include little or no breast MRI. No benchmark exists for evaluating such models on breast MRI tasks. We introduce Juno, a volumetric vision transformer pretrained with DINOv2-style self-s...

---

### 50. J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking

**Authors:** Minghan Li, Eric Gaussier

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29110v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29110v1)

**Summary:** Long-document reranking requires identifying relevant evidence and comparing documents, but independently scoring every block incurs substantial inference overhead. We propose J2List, a training-free, two-level listwise reranker using the JEV decision model. The inner stage jointly scores blocks within each document and selects original evidence by expected relevance (ER); the outer stage uses the same model to compare documents through their evidence, without propagating inner scores. On TREC D...

---

## cs.CL

**50 papers**

### 1. On Post-Hoc Dimensionality Reduction of Text Embeddings

**Authors:** Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29450v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29450v1)

**Summary:** Text embeddings are a core representation in modern NLP, supporting tasks such as retrieval, clustering, classification, and semantic search. However, embeddings often have hundreds or thousands of dimensions, creating substantial storage and efficiency challenges at scale. In this work, we present a systematic study of post-hoc dimensionality reduction methods across multiple modern embedding backbones, compression ratios, and downstream tasks. As an additional contribution, we introduce GeoPre...

---

### 2. Joint Discrete Diffusion

**Authors:** Andreas Bjerregaard, Ole Winther

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29437v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29437v1)

**Summary:** Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalizatio...

---

### 3. Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding

**Authors:** Tommaso Galliena, Austin T. Wang, Angel X. Chang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29421v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29421v1)

**Summary:** Most 3D point cloud encoders split a point cloud into tokens with fixed geometric priors, such as voxel grids or farthest point sampling, so the number of tokens in a region depends on its size rather than the complexity of its content. In this work, we study how the choice of tokens affects self-supervised learning of 3D scene representations. We propose ATOM (Adaptive TOkens for Masked autoencoders), which learns tokens that adapt to the scene content without labels. A lightweight model learns...

---

### 4. Executable annotations of SAE features

**Authors:** Aditya N. Singh

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29416v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29416v1)

**Summary:** Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate eve...

---

### 5. DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

**Authors:** Jungwon Choi, Saehoon Kim, Byungseok Roh, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29415v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29415v1)

**Summary:** Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belo...

---

### 6. Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation

**Authors:** Arnav Mantro, Leslie Barrett

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29410v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29410v1)

**Summary:** Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favo...

---

### 7. CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness

**Authors:** Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29399v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29399v1)

**Summary:** Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Neither assumption is usually tested. We introduce CRISP, a Controlled Reasoning Intervention with a Style-matched Perturbation. One generator writes a ...

---

### 8. Entropy-Weighted Window Coverage for Auditing Language Model Watermarks

**Authors:** Jun Yang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29372v1)

**Summary:** A sliding-window watermark hashes a secret key with the preceding $L$ tokens to score candidate next tokens: the generator favors high scores, and the detector flags passages whose score alignment yields a $p$-value below $α$. Entropy-calibrated schemes such as OpenAI's textGrain scale their watermark target with next-token uncertainty (entropy) while preserving the key-averaged distribution. Black-box robustness auditing asks whether replacing a bounded budget of words, without the generator, i...

---

### 9. In-Context Learning as a Rehearsal of Recovery for Depth Pruning

**Authors:** Geewook Kim, Sangdoo Yun

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29360v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29360v1)

**Summary:** Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally damaging removals repair will undo, because that depends on whether the remaining layers can still learn. Repairing and testing every candidate is out of reach (removing 9 of 36 layers alone leaves 94 million sets), so practice falls back on heuristics such as dropping a contiguous block of late layers...

---

### 10. Across Six Countries, Many People Feel Understood by AI, Even Though It Misjudges Their Moral Values

**Authors:** Danica Dillion, Beth Anne Helgason, Baihui Wang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29329v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29329v1)

**Summary:** Do chatbots predict their users' moral beliefs more accurately when users confide in them more or feel better understood? We surveyed 586 chatbot users in Egypt, India, Kazakhstan, Mexico, Nigeria, and the United States. Across the six samples, 39% to 79% had sought personal advice from a chatbot, and 25% to 56% had told their chatbot something personal they had never told another person. The more often participants confided in their chatbot, the better understood they felt and the better they t...

---

### 11. Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation

**Authors:** Sambal Shikhar, Lee Ming Xiang, Zhaksylyk Kabashev, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29327v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29327v1)

**Summary:** Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built with over 1,000 hours of expert review: 1,075 validated QA pairs across six petrophy...

---

### 12. Negotiation-Based Attacks on Language Model Agents

**Authors:** Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29325v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29325v1)

**Summary:** LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers the requested service while also working to collect information the task does no...

---

### 13. How Often Should ASR Systems Refresh Their Vocabulary? Evidence from Emerging Names and Repeated Rare Words

**Authors:** Guanzheng Wei, Ziyi Zhao

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29323v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29323v1)

**Summary:** How often does a frozen speech recognizer reproduce an emerging name, and when does an external vocabulary update help? We evaluate eight frozen ASR models across five architectures and four eras (2023-2026)--Whisper-large-v3, SeACo-Paraformer, SenseVoiceSmall, Whisper-v3-turbo, GLM-ASR-Nano-2512, FireRedASR2-AED, and Qwen3-ASR-0.6B/1.7B--on 119 dated review clips (Horizon 49), a 159-clip breadth set (Breadth 84, 52 families), and PureCoinage-24 (24 late-2024-2026 coinages and non-serial product...

---

### 14. Unveiling Depression on Social Media: Active Learning with Human-in-the-Loop Labeling for Mental Health Data Annotation and Analysis

**Authors:** Mohsinul Kabir, Faria Binte Kader, Nafisa Hossain Nujat, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29307v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29307v1)

**Summary:** Progress in mental health research remains constrained by the accessibility of adequate, high-quality data. Annotating mental health data requires a lot of resources and expert monitoring. In this study, we explore the utility of active learning with Human-in-the-Loop labeling approach to reduce the annotation task for identifying signs of depression in people's social media posts. The data for this study was collected from the #WorldMentalHealthDay trend on Twitter, which is a popular mental he...

---

### 15. PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?

**Authors:** Alan Zhu, Joseph E. Gonzalez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29306v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29306v1)

**Summary:** LM agents will soon be tasked with advancing their user's interests against those of others, such as in scheduling, sales, or even diplomacy. However, most existing evaluations of agents in mixed-motive environments focus on collective outcomes or involve at most a few parties. We introduce PluribusBench, a suite of six consensus-building environments in which up to 20 agents with different preferences negotiate in real-time to reach consensus. Evaluating six LMs across 3,600 games, we find that...

---

### 16. Attention Regulates Resolution, Not Sharpness: A Diffraction Limit for the Softmax Scale

**Authors:** Meiying Xue, Yu Wang, Bing Zhou

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29209v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29209v1)

**Summary:** Scaled dot-product attention divides its logits by $\sqrt{D}$, chosen to preserve variance at initialization. With gain-free normalized queries and keys, the logits factor exactly into a cosine similarity and an explicit scale $s$, and the canonical choice becomes $s=\sqrt{D}$. Sweeping $s$ with all else fixed, we find that the loss-optimal scale does not follow the head dimension. It sits at $s=16$ for 64- and 128-dimensional heads, from 25M to 393M block parameters, across model shapes, contex...

---

### 17. WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors

**Authors:** Eyad Nasr, Muhammad Zaid Dar, Furqan Sajjad, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29162v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29162v1)

**Summary:** Accurate recitation of the Quran in accordance with the rules of correct Quranic recitation (Tajweed) is a fundamental practice for Muslims worldwide. Yet, many learners lack access to qualified instructors, and existing digital tools often struggle to detect subtle pronunciation and Tajweed-related errors. We present WALAWAYA, a free offline mobile application for on-device recitation assessment that detects and reports recitation errors in near-real-time. WALAWAYA uses a novel end-to-end speak...

---

### 18. MIRA-MINT: A German Benchmark for Generating and Checking STEM Teaching Material with Language Models

**Authors:** Stefan Pietrusky

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29149v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29149v1)

**Summary:** Language models are increasingly used to create and revise teaching material, and it is often claimed in general terms that AI makes mistakes. How often it does, however, depends on the model and its configuration, and the quality of the resulting material is rarely measured systematically, especially in German. This paper presents MIRA-MINT, an open benchmark of 280 reviewed items for mathematics, physics, chemistry and biology in grades 7 to 10. Five task types cover creating learning tasks, e...

---

### 19. ClinTRACE: Benchmarking Clinical Reasoning as Evidence Accumulates

**Authors:** Zhiwen You, Austin C. Rezigh, Zihui Yun, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29148v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29148v1)

**Summary:** AI-assisted clinical decision support requires large language models (LLMs) to reason and make decisions as evidence accumulates, rather than merely predict final diagnoses. However, existing benchmarks rarely provide expert reasoning traces aligned with the evidence available at each stage, making it difficult to assess how models reason and adapt to new information. To address this gap, we introduce ClinTRACE, a longitudinal clinical reasoning benchmark built from live, multi-expert discussion...

---

### 20. Recurva: Explicit Recursive Self-Improvement via Nested Loops

**Authors:** Yilong Xu, Zilin Wang, Hangyu Ran, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29132v1)

**Summary:** Recursive self-improvement (RSI) promises AI systems that strengthen not only their task performance, but also the mechanism that produces subsequent improvements. In practice, however, this recursive effect is rarely explicit: task gains alone cannot distinguish a better system from a better improver, gains are hard to attribute when system states, tasks, and budgets vary, and feedback consumed during optimization can mask poor generalization. We introduce Recurva, an infrastructure for designi...

---

### 21. Artificial intelligence assistant versus manual search of national and local clinical guidelines by doctors (Clinical Arena): randomised crossover study

**Authors:** Samuel Thio, David Tang, Gordon Forbes, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29127v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29127v1)

**Summary:** Objective: To evaluate the effect of an artificial intelligence (AI) assistant that retrieves national and local guidelines, compared with manual search of the same guidelines, on the speed, accuracy and safety of doctors' answers to clinical questions. Design: Randomised, counterbalanced crossover study using written clinical vignettes. Setting: Online, United Kingdom, August to November 2026. Participants: 156 practising doctors (60 general practitioners, 68 general practice trainees, 28 in ot...

---

### 22. Quantifying Modality Contribution in Continuous User Memory

**Authors:** Yurii Laba, Kyrylo Yemets, Viktor Zozulia, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29118v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29118v1)

**Summary:** Personalized desktop agents must transform continuous, multimodal traces of user activity into a memory that contains enough useful information for retrieval while remaining compact over time. However, it remains unclear which observation modalities capture the most useful user knowledge, how complementary those modalities are, and how repeated observations should be consolidated without losing meaningful updates or recurring behavior. Our work quantifies how different modalities contribute to p...

---

### 23. On Confidence Estimation in Knowledge-Based Visual Question Answering

**Authors:** Jan Strich, Christopher Davis, Rexhina Blloshmi, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29107v1)

**Summary:** Vision-language models (VLMs) are increasingly deployed in user-facing applications such as smart glasses, museum guides, and educational tools. While these systems retrieve from external knowledge bases in an attempt to ground their responses, they can still confidently generate incorrect information. This remains a key challenge for visual question answering (VQA) systems, as untruthful responses can spread misinformation and erode user trust. We introduce Dual, a lightweight MLP-based confide...

---

### 24. Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing

**Authors:** Mackenzie Jorgensen, Nneoma Ogbonna, Miri Zilka, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29100v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29100v1)

**Summary:** Police forces within England and Wales are building and procuring language-based artificial intelligence (AI) systems at pace, aiming for productivity gains. Inaccurate outputs from these AI systems can have negative real-world effects, damaging the model of policing-by-consent. Current automatic speech recognition (ASR) and large language model (LLM) evaluations do not map well to the complex policing domain, with cascading effects across the justice system. Police want to build evaluation fram...

---

### 25. Specific or Generic? Localising Order Effects in LLM Judgements Across Two Cognitive Paradigms

**Authors:** Sagar Uprety, Amit Kumar Jaiswal, Prayag Tiwari, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29082v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29082v1)

**Summary:** Large Language Models are reported to reproduce human cognitive biases, but far less is known about how. We study this question through order effects: cases where a judgement changes when the same information is presented in a different order. A model whose behaviour matches a human order effect may be computing something like the human mechanism, or may simply be exhibiting a generic order effect unrelated to it. We examine two independent paradigms: Tversky and Gati's similarity judgements, wh...

---

### 26. daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently

**Authors:** Yikun Wang, Zhen Huang, Xuefeng Li, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29038v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29038v1)

**Summary:** Deep research agents are increasingly important for solving complex, information-intensive tasks that require sustained search and evidence integration, and training on synthetic trajectories has enabled open-source agents to achieve performance competitive with proprietary systems. We ask: Can a small set of high-quality trajectories elicit strong deep research capabilities data efficiently through supervised fine-tuning alone? We introduce daVinci-Searcher, which combines scalable task synthes...

---

### 27. Usersonas: How Language Models Hold and Use Information About the User

**Authors:** Anna B. Stephenson, Ondřej Havlíček, Ivar Frisch, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29034v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29034v1)

**Summary:** Post-trained language models are designed to play an assistant, but pre-trained models can play both assistant and user. After post-training, the assistant still infers who the user is, a character we call the usersona, and shapes its messages to them, so how the model takes in and uses information about the user determines how a user is treated. We trace this information from the user's words and the system prompt into the assistant's reply in open-weight models. We find that the model can desc...

---

### 28. Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction

**Authors:** Junjie Chen, Yanbin Hao, Pengyu Liu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29005v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29005v1)

**Summary:** In face-to-face conversation, unspoken meaning often surfaces through fleeting nonverbal shifts: brief visual or vocal departures from personal baselines in dyadic context. Prior paradigms treat behavior as fixed-label clip classification or generic video QA, missing dyadic interaction. We introduce Agentic Behavioral Perception, framing behavioral observation as active, context-grounded investigation over full dyadic streams. We build DyadKit, a multimodal extraction and query engine for dyadic...

---

### 29. Bilge-9B on a Single Laptop: A Local Evaluation of a Turkish Base Language Model against Gemma-2-9b and Qwen3-8B

**Authors:** İslim Öcalan, Ferhat Uçar, Sercan Karakaş

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28947v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28947v1)

**Summary:** Bilge-9B-Base is an open-weight Turkish base model that T"UB.ITAK B.ILGEM released in December 2026, and its developers have not published the protocol behind the benchmark scores on its model card. We evaluate the model on one laptop with 64 GB of unified memory and compare it with two base models of the same size, Gemma-2-9b and Qwen3-8B-Base, under one fixed protocol. The evaluation covers ten multiple-choice tasks with 9,071 items, 2,400 minimal pairs from TurBLiMP, and 511,026 characters of...

---

### 30. Hallucination Detection in Diffusion Language Models via Sparse Token Informativeness

**Authors:** Jimmy Z. Di, Seongheon Park, Gavin Brown, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28946v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28946v1)

**Summary:** Diffusion large language models (DLMs) have recently emerged as a promising alternative to autoregressive LLMs, yet hallucination in DLMs remains underexplored, with limited understanding of how factual errors emerge during the remasking process. Existing DLM-specific detectors exploit denoising trajectories through supervised models over selected sub-traces or structured token interactions, introducing additional training and trajectory modeling. In this work, we first identify an early factual...

---

### 31. InMem: Your VLM Already Knows What to Remember in Streaming Video

**Authors:** Jingyang Chen, Chao Huang, Xianming Hu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28931v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28931v1)

**Summary:** Streaming video understanding requires retaining visual history before future queries are known and identifying relevant evidence once they arrive.We present \textbf{InMem}, a framework that uses a frozen answering model's forward representations to organize history and backward prediction signals to guide evidence selection.During streaming, InMem detects event transitions in decoder hidden states and groups frames into event blocks with compact low-resolution caches.At query time, integrated g...

---

### 32. Accuracy within a Millisecond: Hybrid Memory-Based and Neural Next-Token Prediction on One CPU Core

**Authors:** Antal van den Bosch

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28930v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28930v1)

**Summary:** We ask how accurate a next-token predictor can be when it may spend at most one millisecond per token on a single CPU core. Our answer is a hybrid of two memories and a very small neural network. The first memory is a decision tree over the four preceding tokens. The second is a nearest-neighbour search over 83.7 million hidden states of a frozen 14-million-parameter transformer, each stored with the token that followed it. The transformer's output layer is applied only to the few dozen candidat...

---

### 33. Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech

**Authors:**  Project Alicization Team, Xiangxiang Ji, Chang Zeng, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28911v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28911v1)

**Summary:** Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent Client Protocol (ACP).   On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest reported scores on interruption response (90.5%), disfluent tool pass@1 (72.0%), an...

---

### 34. EnergyGradMem: Learning an Energy Function for Test-Time Memory Writing

**Authors:** Matvey Kairov, Ivan Rodkin, Mikhail Burtsev, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28909v1)

**Summary:** Compressing context into a compact memory state lets a language model answer future queries without retaining or reprocessing the original context. GradMem constructs such memories by test-time optimization of a fixed context-reconstruction objective chosen a priori. We introduce EnergyGradMem, which instead learns a query-independent energy function from downstream supervision. Given a new context, it minimizes this energy by updating only the memory state, with model parameters fixed; subseque...

---

### 35. DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression

**Authors:** Yixiang Tang, Qi Hao, Pengyang Wang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28907v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28907v1)

**Summary:** Context compression can reduce language model inference costs, but a fixed retention budget may discard essential evidence in one input while retaining redundant passages in another. We introduce Differentiated Context Compression (DiffContext), a controller that selects a budget for each input while keeping the compressor and task model frozen. We define harm as a drop in task utility beyond a specified tolerance relative to full-context inference. DiffContext uses offline task feedback to esti...

---

### 36. Chao Phraya ASR: Open Thai and Isan Speech Recognition from Public Data

**Authors:** Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28904v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28904v1)

**Summary:** We describe Chao Phraya ASR, a 618M-parameter speech recogniser for Thai. It is obtained by fine-tuning Pathumma ASR RNNT 0.6B, an open Thai transducer, on 15,074 hours of public speech, most of which comes without a human transcript. Web and machine labels are kept when they agree with a teacher model or replaced when two teachers agree, and the spelling of a few frequent colloquial words is unified. The released weights interpolate between the starting and the fine-tuned model, with the interp...

---

### 37. History-Aware and Scope-Constrained Skill Evolution for Coding Agents

**Authors:** Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28888v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28888v1)

**Summary:** Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulated knowledge may become outdated or even mislead agents on new tasks, making it necessary for knowledge to evolve alongside the repository. Existing knowledge self-evolution methods typically update knowledge based on its...

---

### 38. SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads

**Authors:** Zhenyu Zhang, Zhichao Cao

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28884v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28884v1)

**Summary:** Tokenization maps UTF-8 text to the token IDs consumed by LLM systems, from corpus pipelines to prefix-aware routers, token-indexed KV caches, and long-context prefill. Because routers and KV caches hash these IDs, a tokenizer must be bit-for-bit exact, sustain corpus-scale throughput, and encode megabyte prompts quickly. Existing tokenizers miss this triad: fast CPU engines saturate host memory channels, keep unbounded per-worker caches, and take milliseconds on megabyte prompts, while prior GP...

---

### 39. Kwen: From Post-Trained Qwen to Fixed-State Recurrence

**Authors:** Jiajun Huang, Chengyuan Li, Feiyu Yin, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28848v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28848v1)

**Summary:** Full attention lets language models access any past token, but its key-value (KV) cache grows with context length. Kimi Delta Attention (KDA) avoids this growth by compressing key-value pairs into a fixed-size recurrent state, but later updates can overwrite earlier associations before a relevant query arrives, impairing long-range retrieval. We propose Kwen (KDA reborn in Qwen), a fully recurrent model obtained by converting post-trained Qwen3.5 teachers. Kwen replaces the teacher's Gated Delta...

---

### 40. Undated but Datable: Masked Bond-Market News and the Limits of LLM Backtests

**Authors:** Yuki Oda, Kiyoshi Izumi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28838v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28838v1)

**Summary:** A common way to limit look-ahead bias in financial news backtests is to remove explicit dates, but even with dates removed, Claude Opus 5.5 predicts the 20-day direction of the 10-year Japanese government bond yield with 77.2% balanced accuracy on 300 market commentaries. To see which articles account for this score, we ask the same model in a separate request to estimate when each masked article was published. For Claude Opus 5.5, balanced accuracy is 81.2% on articles it places in the correct ...

---

### 41. FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation

**Authors:** Xiao Chen, Xiangmeng Wang, Haitao Li, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28814v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28814v1)

**Summary:** Natural-language user profiles summarize interaction histories in LLM-based recommender systems, but their quality is typically assessed only indirectly through downstream utility, without verifying whether profile claims are supported by user histories or accurately capture the evolution of user interests. To address this gap, we present \textbf{FaithProfile-Bench}, an evidence-grounded benchmark for evaluating profile faithfulness. It includes 1,021 profiles generated by 10 LLMs across three p...

---

### 42. Inter-Trajectory Dependence Limits Answer Coverage in Local dLLM Repair

**Authors:** Lingshuai Lin, Xinye Li, Yuhui Yao, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28808v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28808v1)

**Summary:** Test-time compute scaling improves large language model performance by allocating more computation during inference. For diffusion large language models (dLLMs), sequential repair offers a natural instantiation: it iteratively remasks low-confidence tokens and regenerates them while retaining the surrounding completion. However, additional repair rounds often yield limited performance gains. While recent work has studied inference dynamics within individual trajectories, our focus is inter-traje...

---

### 43. Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs

**Authors:** Qinglin Zeng, Jusheng Zhang, Luozhang Xu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28783v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28783v1)

**Summary:** A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should escape the information bottleneck of language. We ask whether, under matched conf...

---

### 44. Fact-Checking in Türkiye: A Large-Scale Computational Analysis of Institutional Practices and Content

**Authors:** Enes Altuncu

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28775v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28775v1)

**Summary:** Fact-checking is an increasingly prominent public-interest practice, yet systematic evidence on the content and practices of fact-checkers remains limited. This study examines the Turkish fact-checking ecosystem by comparing signatories of the International Fact-Checking Network (IFCN), non-signatories, and the state-run Centre for Countering Disinformation (DMM), with English-language IFCN and/or EFCSN members as a reference group, using 136,688 claim-level records (18,576 of them Turkish). Com...

---

### 45. What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems

**Authors:** Max Ruiz Luyten, Rahul Duggal, Tomas Pfister, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28759v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28759v1)

**Summary:** Should developers optimize a single-agent system (SAS) or build a multi-agent system (MAS)? Intuition suggests that additional agents, through specialized workflows and separate context windows, should improve performance by scaling test-time compute, dividing subtasks, and avoiding context contamination; we ask whether an optimized SAS can match those gains on modern backbones. We compare optimized SAS and MAS across reasoning, business automation, document research, and software engineering ta...

---

### 46. LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education

**Authors:** Hao Wu, Zhenhong Zhou, Zherui Li, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28730v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28730v1)

**Summary:** Multimodal mathematical error diagnosis and instructional feedback remain challenging for frontier large language models: despite strong problem-solving accuracy, existing models struggle to ground error localization in visible handwritten work and diagrams, deliver targeted remediation, and undergo verifiable pedagogical evaluation. To address these gaps, we introduce PRECDU, a six-dimension, 18-criterion evaluation framework with full-score gates; MathTrace, a multimodal benchmark of 1,419 rea...

---

### 47. Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks

**Authors:** Aradhye Agarwal

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28729v1)

**Summary:** Spoken conversation is not a sequence of turns. People start before the other has finished, stop when they are interrupted, say "mm-hmm" without taking the floor, and wait through a pause when a sentence is unfinished. We present Duplex-Qwen3-4B, a full-duplex language model built from Qwen3-4B-Instruct-2507 that runs on an 80 ms clock. In every frame it reads one token from the other side, whose words arrive as they are heard, and writes one of its own, either a word piece or silence. A factore...

---

### 48. Estimand-Aligned Natural-Language Hypothesis Discovery: Probing What the ML Community Recognizes as a Contribution

**Authors:** Nuo Chen, Qian Wang, Bingsheng He, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28704v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28704v1)

**Summary:** Natural-language hypothesis discovery can reveal interpretable patterns in text, but the statistical objectives used to select them may not align with the population claims researchers seek to investigate. We introduce estimand-aligned natural-language hypothesis discovery, a framework in which a declared research design guides candidate evaluation and selection. Document-level measurements make predicates testable, and effect estimates with uncertainty quantify their support under the specified...

---

### 49. The Non-Player Character Bank

**Authors:** Xiao Zhang, Qianru Meng, Huiyuan Lai

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28679v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28679v1)

**Summary:** A designed world, however beautiful, is still a script. Open-world games have mastered immersion through narrative, art, and music, yet their inhabitants remain bounded by authored conversations and relationship branches. Game players want more: randomness, free conversation and dynamic relationships. Large language models have begun to loosen the script, but between a model that talks and a character that lives, the distance is still wide. We present the Non-Player Character Bank (NPCBank), an ...

---

### 50. Agentic Data Integration: Towards Understanding Agent-generated Code

**Authors:** Ralph Peeters, Aaron Steiner, Christian Bizer

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28639v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28639v1)

**Summary:** Coding agents such as Claude Code can implement end-to-end data integration pipelines and optimize them for specific data use cases. Our experiments with MaDI-Bench showed that agent-generated pipelines often outperform pipelines designed by human data engineers. But the performance of agent-generated pipelines comes at the cost of explainability: For a single use case in our experiments, an agent produced around 900 lines of code across dozens of files, often implementing use-case-specific vari...

---

## cs.CV

**50 papers**

### 1. AMoMo: The Future as a Query for World Motion Models

**Authors:** Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29449v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29449v1)

**Summary:** We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed frame, without generating any future image. A decoder combines this readout with the observed depth to p...

---

### 2. RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking

**Authors:** Connor Dunlop, Pinar Yanardag

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29448v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29448v1)

**Summary:** Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires. Existing work bridges the gap through ODE-to-SDE conversion, transforming the determ...

---

### 3. Self-Sparsifying Representations in Joint-Embedding Predictive Architectures

**Authors:** Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29447v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29447v1)

**Summary:** Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We show that much of this degradation is an optimization cost rather than a limit of the sparse code, as aggressive sparsity shrinks gradients and limits early formation of informative features. We therefore introduce S$^2$-JEPA, a self-sparsifying JEPA that paces sparsification from loss curvature and ...

---

### 4. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

**Authors:** Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29444v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29444v1)

**Summary:** Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outp...

---

### 5. OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation

**Authors:** Tahira Kazimi, Connor Dunlop, Shubhankar Borse, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29445v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29445v1)

**Summary:** Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events unfold simultaneously: models may entangle distinct behaviors, assigning the effects of one event to the objects involved in another. For example, a scene depicting "smoke rising from an incense stick and honey dripping from a spoon" may instead show smoke emerging from the spoon. To address this, ...

---

### 6. What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models

**Authors:** Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29446v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29446v1)

**Summary:** In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver's most frequent answer serves as a self-defined "golden label". This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding signal be trusted? We identify two failure modes: Proposer bias, where question rewards favor invalid...

---

### 7. Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images

**Authors:** Jameel Hassan, Vishal M. Patel

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29443v1)

**Summary:** Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from internet photo collections, with a sampling strategy that constructs source--target view sets using bidi...

---

### 8. DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language

**Authors:** Xin Zhou, Zongchuang Zhao, Zhibo Yang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29442v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29442v1)

**Summary:** Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static objects or rooms, driving scenes require separating ego and participant motion, preserving traffic interactions, and keeping motion plausible beyond the camera view. We therefore introduce DriveMirror, a benchmark for constructing executable Blender scenes from complex real-world driving clips. Two...

---

### 9. MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning

**Authors:** Yiwei Lyu, Stefano Ambrogio, Ziyun Li, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29441v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29441v1)

**Summary:** Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-vi...

---

### 10. Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes

**Authors:** Zehao Chen, Guojun Liu

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29435v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29435v1)

**Summary:** Multiplying exact bit marginals can still underestimate the probability of common visual tokens. WalshDeg2 models the bits jointly by reweighting a learned product distribution with squared degree-two Walsh amplitudes and a positive tail. One network pass per context branch supports exact likelihoods and $O(Mk^2)$ sampling for $M$ channels and $k$ bits. On two frozen Imagenette contexts, four channels recover about 74% of the validation NLL gain from independent bits to bit autoregression, versu...

---

### 11. Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding

**Authors:** Tommaso Galliena, Austin T. Wang, Angel X. Chang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29421v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29421v1)

**Summary:** Most 3D point cloud encoders split a point cloud into tokens with fixed geometric priors, such as voxel grids or farthest point sampling, so the number of tokens in a region depends on its size rather than the complexity of its content. In this work, we study how the choice of tokens affects self-supervised learning of 3D scene representations. We propose ATOM (Adaptive TOkens for Masked autoencoders), which learns tokens that adapt to the scene content without labels. A lightweight model learns...

---

### 12. HierGeo: Place-Aware Image-Text Retrieval for Earth Observation

**Authors:** Shubham Patle, Muhammad Zaigham Zaheer, Salman Khan

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29418v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29418v1)

**Summary:** Earth observation (EO) vision-language models have grown in popularity, yet two limitations remain. First, existing EO training data relies on short category labels or generic captions that describe a typical scene of a category and rarely state where an image was taken. This limits performance on queries beyond coarse scene categories. Second, existing EO vision-language models rank images by overall image-text similarity, which often overlooks the place named in a query. They struggle with que...

---

### 13. CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination

**Authors:** Yiming Huang, Wojciech Zielonka, Siwei Zhang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29413v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29413v1)

**Summary:** Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Existing methods either compose pairwise interactions, limiting global coordination, or jointly generate full-body motion, increasing complexity with group size. Our key insight is that social coordination can be modeled jointly in a compact, socially expressive motion space without jointly synthesizing every person's full-body motion. We introduce CrowdDirector, a hierarchical generati...

---

### 14. AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?

**Authors:** Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29408v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29408v1)

**Summary:** Frontier models show strong semantic understanding, yet direct visual inference remains unreliable on precision-demanding tasks and costly at scale. Instead of using them as predictors, we study autonomous computer vision engineering, where frontier models build deployable vision systems. We introduce AutoCV-Bench , 46 application-level computer vision problems across six domains, diverse visual inputs, and practical challenges, each with a human expert reference and compute budget. We evaluate ...

---

### 15. EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration

**Authors:** Fanzhe Yan, An Wang, Hankun Dai, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29397v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29397v1)

**Summary:** Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. However, group-based RL algorithms such as GRPO generate and optimize multiple trajectories sharing the same visual prompts, incurring substantial computational redundancy across execution stages. Existing systems lack a unified approach to reusing computation across training trajectories, execution en...

---

### 16. Benchmarking Embodied Fluid Intelligence

**Authors:** Boyang Deng, Carl Vondrick, Raja Giryes, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29393v1)

**Summary:** We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of th...

---

### 17. LatentSurflo: Generative Model of Consistent 3D Surface Flows

**Authors:** Antoine Guédon, Nicolas Dufour, Thibaut Loiseau, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29386v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29386v1)

**Summary:** We introduce LatentSurflo, a feed-forward model that reconstructs complete and sharp 3D scenes, unseen parts included, from one or more unposed images. LatentSurflo models a distribution over surface distributions via two coupled flow-matching models. First, conditioned on the input images, a latent flow generates a scene latent describing one coherent, plausible 3D scene, resolving geometric uncertainty once at the scene level. Second, conditioned on this latent, a point flow samples any number...

---

### 18. WAMology: What Matters in World Action Modeling

**Authors:** Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29375v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29375v1)

**Summary:** World action models (WAMs) jointly predict future video and actions, typically building on pretrained language-conditioned video models to yield generalist robot policies. Because WAMs are expensive to train, their numerous design choices remain largely under-studied, and new models often inherit them from prior work. We perform a large-scale study of WAMs, training over 200 policies and running over 3 million closed-loop trials on four benchmarks: LIBERO-based suites, RoboDojo, RoboLab, and Mol...

---

### 19. CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion

**Authors:** Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29373v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29373v1)

**Summary:** Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation model trained using a ...

---

### 20. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

**Authors:** Shuhong Zheng, Sushant Veer, Thomas Tian, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29367v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29367v1)

**Summary:** World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures condit...

---

### 21. PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models

**Authors:** Zhongjing Du, Xuehan Hou, Lei Zhu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29356v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29356v1)

**Summary:** Feature caching accelerates Diffusion Transformers (DiTs) by reusing or forecasting internal features across denoising steps, but the placement of the few steps that are still fully computed, the cache schedule, is usually set by fixed intervals or by generic feature distances. Both criteria are blind to what is changing in the image and can skip the brief window in which global structure first forms; the resulting errors are never repaired by later steps. We identify this window spectrally: pha...

---

### 22. When does noise sensitivity reveal head-accessible shortcuts?

**Authors:** Rajeev Ranjan Dwivedi, Mohammedkaif Mohammedrafiq Kalagond, Vinod K. Kurm

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29343v1)

**Summary:** Can mild input noise reveal which coordinates a frozen vision model uses as shortcuts? We measure the class-conditional change of each pooled representa- tion coordinate and use this score in Noise-based Class-Conditional Sensitivity Pruning (NCSP). The method masks sensitive connections in each row of a linear classifier and refits the unmasked head parameters on clean labeled data. The score directly measures brittleness; interpreting it as a shortcut signal additionally requires nuisance-link...

---

### 23. CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image

**Authors:** Paul Borne Pons, Kara D. Lamb, Mikolaj Czerkawski, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29328v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29328v1)

**Summary:** Understanding clouds and their radiative effects requires knowing their three-dimensional structure, which remains largely unobserved. Passive satellite imagers provide abundant top-view images, while radar and LiDAR sensors reveal cloud properties only along a 1-pixel wide 2D vertical curtain. Reconstructing dense 3D cloud fields from a single top-view image is under-constrained, leading deterministic models to produce overly smooth, unrealistic predictions. We introduce CloudWeaver, a generati...

---

### 24. PhysPony: Physics-Aware Global Horse Motion Reconstruction from In-the-Wild Videos

**Authors:** Yiming Huang, Siyu Li, Qiao Feng, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29285v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29285v1)

**Summary:** Reconstructing quadruped motion from in-the-wild videos is vital for understanding animal behavior and advancing legged robot learning. However, this task remains highly challenging due to the inherent ambiguity of monocular visual cues. Existing methods primarily focus on per-frame pose recovery in camera space while neglecting global trajectory modeling, often resulting in limb ambiguity, inconsistent gait patterns, and physically implausible foot contacts. To this end, we present PhysPony, a ...

---

### 25. Preserving Decisions, Not Gradients: Boundary-Margin Functional Memory for Replay-Free Continual Medical Image Segmentation

**Authors:** Nishi Kanta Paul, Md Shihabul Islam Shovo, Ciro Russo, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29278v1)

**Summary:** Segmentation models updated across hospitals or scanner vendors must learn each new labeled domain after earlier training images are no longer accessible. Replay-free continual learning preserves parameter importance, gradient subspaces or outputs, but none of these bounds how many previous segmentation decisions an update can change. We preserve the decision itself, at anatomical boundaries where small logit changes move a contour. For a frozen feature extractor with an affine head, BOUND-CL ke...

---

### 26. Imitative Autonomous Play for Robotic World Model Data Collection

**Authors:** Albert J. Zhai, Huang Huang, Yide Shentu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29261v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29261v1)

**Summary:** World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation. One of the most important drivers for the accuracy of a world model is its training data -- a robust dynamics model requires training data that covers a diverse spectrum of physical interactions. A viable method for acquiring such training data is collecting exploratory "play" data through teleoperation. However, this is a costly approach due to the human labor r...

---

### 27. Training Recipes Leak Through Behavioral Fingerprints in Text-to-Image Diffusion Models

**Authors:** Shovon Paul, Xiali Hei

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29242v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29242v1)

**Summary:** A deployed text-to-image diffusion model exposes generated images while keeping its fine-tuning procedure hidden. Training choices such as LoRA rank and scaling, learning rate, batch size, and training steps therefore appear inaccessible to a black-box user. We show that generated images can nevertheless reveal these choices. We present the first systematic study of whether fine-tuning hyperparameters of text-to-image diffusion models can be inferred from generated images alone. Given only black...

---

### 28. WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence

**Authors:** Juanxi Tian, Jiadong Hou, Xin Lin, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29238v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29238v1)

**Summary:** World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera and action control. Yet video synthesis, camera-conditioned video generation, explicit 3D and 4D generation, and interactive world models are evaluated with different tasks, interfaces, and metrics, obscuring whether visual quality reflects a consistent world. We present WorldAtlas, a unified benchmark with 5,000 core i...

---

### 29. MisLocus: A single-cell imaging benchmark for protein mislocalization

**Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29218v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29218v1)

**Summary:** Genetic variants that alter the location of proteins within cells can disrupt protein function and contribute to disease. Microscopy can detect protein mislocalization, but benchmarking image representations for automated detection requires data for reference (healthy) proteins and their variants, with replicates that separate biological signal from technical variation. We introduce MisLocus, a single-cell imaging benchmark for variant-induced protein mislocalization. It contains approximately 3...

---

### 30. AKAGO: Mapping infant sensorimotor experience with a single RGB-D smartphone

**Authors:** Hoshinori Kanazawa

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29213v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29213v1)

**Summary:** As an infant moves, skin contact, muscle length and the visual scene change together. Recording these changes together during everyday movement in natural environments is difficult. AKAGO enables such recording with colour and depth images from a single smartphone, without markers or sensors on the infant. From these images, AKAGO reconstructs the infant's body as an individual body surface and a musculoskeletal model, together with tracked objects and an optional scan of the room. The reconstru...

---

### 31. TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery

**Authors:** Jiawei Wang, Shenghao Wang, Zexin Huang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29210v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29210v1)

**Summary:** Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over image, DNA, and taxonomi...

---

### 32. Tail2Drive: A Collaborative Benchmark for Long-Tail Driving

**Authors:** Éloi Zablocki, Elias Ramzi, Ellington Kirby, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29206v1)

**Summary:** Driving policies now score close to a privileged expert on closed-loop benchmarks, yet these scores say little about how they handle rare situations. Such situations are countless, often safety-critical, and together form the long tail of driving, which no fixed set of scenarios built by one team can cover. We introduce Tail2Drive, a collaborative closed-loop benchmark of the long tail, designed to grow generation after generation. Its first generation spans 75 distinct rare situations in CARLA ...

---

### 33. DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

**Authors:** Jai Bardhan, Elizaveta Isianova, Josef Sivic, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29191v1)

**Summary:** Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a ...

---

### 34. When Should Drones Detect Objects Onboard? The Impact of Link Degradation

**Authors:** Goran Muric, Matthew Michelson, Adrien Bibal, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29190v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29190v1)

**Summary:** Unmanned aerial vehicles (UAVs) can detect objects onboard or send their images to a ground station that runs a larger model. Limited bandwidth can require heavy image compression, while interference or jamming in contested environments can interrupt delivery. We wanted to find the point at which a drone should rely on its onboard model instead of sending images to the ground. Using aerial imagery and simulated radio links, we estimated how large a transmitted image must be for ground detection ...

---

### 35. EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production

**Authors:** Hao Chen, Zhe Jiang, Jun Zhu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29183v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29183v1)

**Summary:** Transforming heterogeneous Earth data into reliable scientific products requires complex, labor-intensive processing, limiting the pace and scale of research. Although large language model (LLM) agents have demonstrated success in automating a range of scientific tasks, their ability to produce research-quality Earth-science data remains insufficiently assessed. We introduce EarthDataBench, a benchmark of 40 executable, paper-derived tasks spanning seven Earth-science topics and diverse data sou...

---

### 36. AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction

**Authors:** Zirui Zhang, Litao Liu, Zilin Yuan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29152v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29152v1)

**Summary:** Next-token prediction gives language models a simple interface for both understanding and generation. Extending this idea to continuous signals such as images and robot actions is challenging because these signals are continuous vectors rather than discrete tokens. We introduce AutoFlow, a framework for next-vector prediction in autoregressive foundation models. Our key idea is to equip a language model with a conditional normalizing flow head that predicts the next continuous vector while leavi...

---

### 37. Predictive Cues Versus Used Cues in Growth-Ring Age Estimation

**Authors:** Jiuyi Zheng, Zhiguang Liu, Yi Shang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29147v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29147v1)

**Summary:** Deep learning models achieve high accuracy in estimating fish and tree ages from growth-ring images, but conventional benchmarks cannot determine whether these models actually use growth rings or rely on alternative visual cues, such as object size and shape. Because these correlations may vary across populations and imaging conditions, high prediction accuracy does not necessarily indicate reliable growth-ring recognition or generalization. To address this limitation, we develop a systematic ev...

---

### 38. A Fisher Information Bound for Retrospective Motion Correction and Reconstruction in MRI

**Authors:** Alexandra G. Roberts, Tonmoy Hossain, Mark Olchanyi, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29145v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29145v1)

**Summary:** The performance of retrospective motion-correction methods is known to be determined by the availability of raw ($k$-space) acquisition data and prior information, yet a formal bound on reconstruction quality remains unexplored. We present a Fisher information bound following the Bayesian Cramér-Rao (van Trees) inequality, evaluated with measured or estimated coil sensitivities, noise level, and motion trajectory. Using Fisher information matrices, we formalize a lower bound on the minimum expec...

---

### 39. EMCoP: Efficient Multi-Task Cooperative Perception

**Authors:** Advait Gupta, Hasin Us Sami, Basak Guler, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29142v1)

**Summary:** Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's position, its expected movement and road layout helps an agent plan a feasible path. A ...

---

### 40. StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching

**Authors:** Israel Ben David, Noam Issachar, Matan Levy, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29130v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29130v1)

**Summary:** Stereoscopic video generation requires two views that agree on shared surfaces while coherently synthesizing regions visible to only one eye. We present StereoGraft, a training-free method that turns frozen text-to-video models into controllable stereo video generators. Our key observation is that depth estimated from intermediate video predictions stabilizes early in sampling, before fine appearance details emerge. This enables us to branch a right view from the left view's ongoing sampling tra...

---

### 41. Beyond the Edited Patches: Cross-Token Recovery after Gradient-Selected Edits in Two Vision Transformers

**Authors:** Zirui Hu

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29129v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29129v1)

**Summary:** How much of the classification margin lost to local edits can the class token recover from unedited patches? I deleted mid-layer neuron contributions at 16 patches in a supervised ViT-B/16 and a zero-shot CLIP ViT-B/16. Selection used clean gradients that credit indirect paths through other patches. In an exploratory analysis of 200 ImageNet images, these edits reduced the mean classification margin by 0.47 and 0.88 logits, respectively. Holding class-token attention at its post-deletion weights...

---

### 42. EndoChrono: Time-Anchored Gaussians for Sequential 4D Reconstruction From Endoscopic Video

**Authors:** Taoyu Wu, Yiyi Miao, Jiaxin Guo, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29123v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29123v1)

**Summary:** Intraoperative navigation, augmented reality, and postoperative analysis call for deformable tissue states and endoscope trajectories reconstructed from endoscopic video. As the endoscope moves, respiration and tissue manipulation deform the scene, while instruments can temporarily occlude it. Reconstruction therefore requires both a scene representation that preserves earlier tissue states while capturing transient local changes, and reliable camera pose estimation despite nonrigid motion. Most...

---

### 43. When the target is still in the input: how added corruptions change what masked pretraining learns in medical imaging

**Authors:** Tirthajit Baruah, Punit Rathore

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29120v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29120v1)

**Summary:** Self-supervised pretraining for medical images often restores patches damaged by multiple corruptions simultaneously, such as masking, noise, and rotation, on the assumption that each corruption teaches something useful. In our initial experiments, which varied corruption strengths, how corruptions are combined, and auxiliary objectives, no combination reliably improved on its best component. To understand why, we study the simplest composite case in a controlled setup rather than propose a meth...

---

### 44. Juno: a Volumetric Foundation Model for Breast MRI

**Authors:** Vivien van Veldhuizen, Tim Veenboer, Eric Marcus, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29117v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29117v1)

**Summary:** Breast MRI is a multi-sequence, volumetric modality for breast cancer screening, diagnosis and treatment monitoring, yet deep learning models in this domain remain limited by scarce expert annotations and single-task specialization. Existing medical imaging foundation models are trained on radiology broadly and include little or no breast MRI. No benchmark exists for evaluating such models on breast MRI tasks. We introduce Juno, a volumetric vision transformer pretrained with DINOv2-style self-s...

---

### 45. On Confidence Estimation in Knowledge-Based Visual Question Answering

**Authors:** Jan Strich, Christopher Davis, Rexhina Blloshmi, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29107v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29107v1)

**Summary:** Vision-language models (VLMs) are increasingly deployed in user-facing applications such as smart glasses, museum guides, and educational tools. While these systems retrieve from external knowledge bases in an attempt to ground their responses, they can still confidently generate incorrect information. This remains a key challenge for visual question answering (VQA) systems, as untruthful responses can spread misinformation and erode user trust. We introduce Dual, a lightweight MLP-based confide...

---

### 46. Mosaic: Improving Out-of-Distribution Detection in Vision Transformers with Patch Representations

**Authors:** Md Tawheedul Islam Bhuian, Md Farhan Sadiq, Rahim Hossain, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29092v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29092v1)

**Summary:** Out-of-distribution (OOD) detection is critical for reliable deployment of vision models in safety-sensitive applications. Existing post-hoc OOD detectors primarily rely on global representations from the penultimate layer, potentially missing distributional information retained in patch tokens. We first examine this gap using class-conditional Mahalanobis distances and find that global and patch representations detect partly different OOD samples at matched in-distribution acceptance. Motivated...

---

### 47. Robuster SAM: Robustifying Segment Anything through Attack-Conditioned Low-Rank Capacity Allocation

**Authors:** Qi Song, Yingjie Lu, Ziyuan Luo, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29075v1)

**Summary:** The Segment Anything Model (SAM) has demonstrated strong zero-shot promptable segmentation, but remains vulnerable to white-box adversarial perturbations. Full-model adversarial training is computationally expensive and may degrade the general representation that makes SAM broadly useful. Low-rank adaptation offers a parameter-efficient alternative, yet conventional LoRA assigns the same rank to every adapted layer and ignores the non-uniform vulnerability of SAM's image encoder. We propose \tex...

---

### 48. JUMEAU: Joint Diffusion for Map-Ego Alignment in Urban Scene Generation

**Authors:** Thang-Anh-Quan Nguyen, Fusang Wang, Nathan Piasco, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29057v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29057v1)

**Summary:** Diffusion models have emerged as powerful tools for generating diverse urban driving videos. However, existing approaches typically rely on predefined map layouts to guide generation, limiting their ability to synthesize novel scenes. We present JUMEAU, a unified framework for the joint generation of map layouts and perspective driving videos. We first introduce a novel map representation that encodes road geometry, scene layout, and dynamic agent attributes. Represented in bird's-eye view, the ...

---

### 49. SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing

**Authors:** Leo Keber, Matthias Nießner, Yu Chi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29054v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29054v1)

**Summary:** We propose SceneRoll, a Diffusion Forcing model for unbounded indoor 3D Gaussian scene generation. Existing methods for large-scale 3D scene generation generate scenes by conditioning each new window on previously generated content that remains fixed. Errors in earlier windows therefore cannot be corrected and propagate to later ones. To generate scenes of arbitrary size, we apply Diffusion Forcing to a dense latent canvas of 3D scenes, assigning an individual noise level to every token. This al...

---

### 50. Form, Shape, Alignment: What Should 3D Face Distances Preserve?

**Authors:** Leonardo Pampaloni, Claudio Ferrari, Federico Nocentini, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29015v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29015v1)

**Summary:** Comparing face meshes is essential for studying facial variation, retrieving similar faces and recognizing individuals. As differences in mesh topology make direct comparison difficult, existing methods typically align surfaces before comparing them. Yet, alignment can conceal meaningful differences in size and shape. We investigate this problem and define two geometric references without pairwise registration: form, which preserves physical size, and shape, which removes it. We show that standa...

---

## cs.LG

**50 papers**

### 1. Self-Sparsifying Representations in Joint-Embedding Predictive Architectures

**Authors:** Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29447v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29447v1)

**Summary:** Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We show that much of this degradation is an optimization cost rather than a limit of the sparse code, as aggressive sparsity shrinks gradients and limits early formation of informative features. We therefore introduce S$^2$-JEPA, a self-sparsifying JEPA that paces sparsification from loss curvature and ...

---

### 2. Joint Discrete Diffusion

**Authors:** Andreas Bjerregaard, Ole Winther

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29437v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29437v1)

**Summary:** Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalizatio...

---

### 3. Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes

**Authors:** Zehao Chen, Guojun Liu

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29435v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29435v1)

**Summary:** Multiplying exact bit marginals can still underestimate the probability of common visual tokens. WalshDeg2 models the bits jointly by reweighting a learned product distribution with squared degree-two Walsh amplitudes and a positive tail. One network pass per context branch supports exact likelihoods and $O(Mk^2)$ sampling for $M$ channels and $k$ bits. On two frozen Imagenette contexts, four channels recover about 74% of the validation NLL gain from independent bits to bit autoregression, versu...

---

### 4. Hybrid Analytic Differentiability for Physics Simulation

**Authors:** Eliot Xing, Eric Heiden, Miles Macklin

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29429v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29429v1)

**Summary:** GPU-batched differentiable simulators usually obtain gradients through source-to-source auto-differentiation of the forward dynamics, implemented as operations in a tensor framework. Obtaining stable gradients this way can require ad hoc smoothing and modifications of the dynamics, solver, or integrator, thereby altering the forward simulation. In principle, MuJoCo's soft-contact and soft-constraint formulation reduces the constrained primal problem to unconstrained convex optimization over acce...

---

### 5. Executable annotations of SAE features

**Authors:** Aditya N. Singh

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29416v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29416v1)

**Summary:** Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate eve...

---

### 6. DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

**Authors:** Jungwon Choi, Saehoon Kim, Byungseok Roh, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29415v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29415v1)

**Summary:** Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belo...

---

### 7. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion

**Authors:** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29405v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29405v1)

**Summary:** Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.   This yields linear-time algo...

---

### 8. Curse of Corpus: Do Models Reason Beyond Counting and Composition?

**Authors:** Subrata Ashe, Thomas Rochman, Naren Nallapareddy, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29403v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29403v1)

**Summary:** Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. Under the absorbing-label convention, which marks the first incorrect step and every later step as incorrect, this number can reward a verifier that reads no reasoning but knows where a step sits in a solution. Pooled over several corpora, it also rewards knowing which corpus a step came from. Because AUROC is an average over pairs of steps, both shortcuts can be measured exactly. On ou...

---

### 9. CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness

**Authors:** Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29399v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29399v1)

**Summary:** Intervention-based measures assess chain-of-thought faithfulness by supplying a modified reasoning chain to a model and recording the answer change. The answer change is interpretable only where a teacher-forced replay of the model's unmodified chain reproduces its answer under free generation and the intervention changes what the chain implies. Neither assumption is usually tested. We introduce CRISP, a Controlled Reasoning Intervention with a Style-matched Perturbation. One generator writes a ...

---

### 10. Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt

**Authors:** Matthew Gombolay

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29398v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29398v1)

**Summary:** A long-standing goal of human--machine teaming is a team that performs better than its best member. Yet, a meta-analysis of 106 experiments found that human--AI teams, on average, outperform the human alone (Hedges' g = 0.64) while underperforming the better of the human and the AI (g = -0.23). We propose a novel mathematical framework for human--machine teaming in which co-adaptation itself can make teaming hard. We model a team as two partners who each adapt to the other through a mental model...

---

### 11. EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration

**Authors:** Fanzhe Yan, An Wang, Hankun Dai, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29397v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29397v1)

**Summary:** Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. However, group-based RL algorithms such as GRPO generate and optimize multiple trajectories sharing the same visual prompts, incurring substantial computational redundancy across execution stages. Existing systems lack a unified approach to reusing computation across training trajectories, execution en...

---

### 12. Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving

**Authors:** Akshat Valse, Mahdi Samani, Ali Jannesari

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29390v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29390v1)

**Summary:** Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates. On SGLang and vLLM under FCFS scheduling above this rate, a 1-minute surge of 200 sessions triggered persistent KV-cache thrashing almost devoid of hits to run end (30/30 initial 7B/8B runs; 8/8 on a 48 GB A40), multiplying median session latency by at least $20.8$-$35.4\ti...

---

### 13. Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint

**Authors:** Puyu Wang, Marcio Monteiro, Dennis Wagner, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29385v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29385v1)

**Summary:** Deep one-class classification (DOCC) maps normal samples toward a fixed center, yet at test time it must distinguish unseen normal and anomalous inputs. How DOCC training shapes representations of inputs that never appear in the training objective remains poorly understood. We study the training dynamics of DOCC under gradient descent and derive a finite-time first-order description of the representation change of an unseen input. We show that its movement is determined by cumulative normal-samp...

---

### 14. WAMology: What Matters in World Action Modeling

**Authors:** Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29375v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29375v1)

**Summary:** World action models (WAMs) jointly predict future video and actions, typically building on pretrained language-conditioned video models to yield generalist robot policies. Because WAMs are expensive to train, their numerous design choices remain largely under-studied, and new models often inherit them from prior work. We perform a large-scale study of WAMs, training over 200 policies and running over 3 million closed-loop trials on four benchmarks: LIBERO-based suites, RoboDojo, RoboLab, and Mol...

---

### 15. CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion

**Authors:** Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29373v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29373v1)

**Summary:** Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation model trained using a ...

---

### 16. Entropy-Weighted Window Coverage for Auditing Language Model Watermarks

**Authors:** Jun Yang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29372v1)

**Summary:** A sliding-window watermark hashes a secret key with the preceding $L$ tokens to score candidate next tokens: the generator favors high scores, and the detector flags passages whose score alignment yields a $p$-value below $α$. Entropy-calibrated schemes such as OpenAI's textGrain scale their watermark target with next-token uncertainty (entropy) while preserving the key-averaged distribution. Black-box robustness auditing asks whether replacing a bounded budget of words, without the generator, i...

---

### 17. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

**Authors:** Shuhong Zheng, Sushant Veer, Thomas Tian, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29367v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29367v1)

**Summary:** World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable safety-critical world model that can generate safe and unsafe driving futures condit...

---

### 18. In-Context Learning as a Rehearsal of Recovery for Depth Pruning

**Authors:** Geewook Kim, Sangdoo Yun

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29360v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29360v1)

**Summary:** Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally damaging removals repair will undo, because that depends on whether the remaining layers can still learn. Repairing and testing every candidate is out of reach (removing 9 of 36 layers alone leaves 94 million sets), so practice falls back on heuristics such as dropping a contiguous block of late layers...

---

### 19. To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges

**Authors:** Adam Karvonen, Johannes Treutlein, Jan Betley, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29341v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29341v1)

**Summary:** Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its a...

---

### 20. CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image

**Authors:** Paul Borne Pons, Kara D. Lamb, Mikolaj Czerkawski, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29328v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29328v1)

**Summary:** Understanding clouds and their radiative effects requires knowing their three-dimensional structure, which remains largely unobserved. Passive satellite imagers provide abundant top-view images, while radar and LiDAR sensors reveal cloud properties only along a 1-pixel wide 2D vertical curtain. Reconstructing dense 3D cloud fields from a single top-view image is under-constrained, leading deterministic models to produce overly smooth, unrealistic predictions. We introduce CloudWeaver, a generati...

---

### 21. Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold

**Authors:** Syamantak Kumar, Purnamrita Sarkar, Kevin Tian, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29319v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29319v1)

**Summary:** Posterior sampling is a natural framework for quantifying uncertainty in Bayesian hierarchical models when latent variables cannot be reliably estimated. We study posterior sampling in Gaussian mixture models (GMMs). GMMs exhibit a particularly strong contrast between estimation and posterior sampling. Even weak clustering (recovering latent labels) is provably impossible at low signal-to-noise ratios $σ^{-1} \ll 1$, whereas posterior sampling is always information-theoretically well-defined (al...

---

### 22. ReAdam: Reformulating Adam for Low-bit Quantization

**Authors:** Darshan Prabhu, Dan Jurafsky, Preethi Jyothi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29311v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29311v1)

**Summary:** Adaptive optimizers like Adam are very effective for model training, adaptively adjusting the learning rate for each learnable parameter using first- and second-order gradient statistics. However, storing these moments substantially increases the memory footprint. Existing memory-efficient optimizers aim at preserving Adam's optimizer state representation and quantizing the first- and second-order moments independently. However, these raw moments are unbounded and prone to outliers, thus requiri...

---

### 23. Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026

**Authors:** Xavier A Velez, Audrey Weigle, Qichen Li, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29308v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29308v1)

**Summary:** Sleep disturbances are associated with early neurodegeneration, and polysomnography (PSG) captures electrocortical, motor, autonomic, and respiratory physiology that may contain biomarkers of cognitive decline. The George B. Moody PhysioNet Challenge 2026 asked teams to predict mild cognitive impairment, Alzheimer's disease, or dementia one to six years after a clinical PSG. Submissions were evaluated using age-conditioned AUROC (AC-AUROC) on data from a held-out institution. Identical data and ...

---

### 24. ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation

**Authors:** Hao Shi, Yongxin Guo, Xingyuan Bu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29305v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29305v1)

**Summary:** In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos. We propose ReelBranch, a reinforcement learning framework that enables local credit assignment and policy updates before the corresponding videos are complete. At each training checkpoint, ReelBranch compares alternative arguments for the same tool using similarity-weighted estimates from a froze...

---

### 25. Fast Local Graph Clustering via $\ell_1$ Diffusion

**Authors:** Malika Satayeva, Meher Chaitanya Pindiprolu, Aristides Gionis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29304v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29304v1)

**Summary:** Local graph clustering aims to find the cluster around one or more seed nodes without processing the entire graph. When nodes carry side information, such as attributes, labels, or metadata, existing methods commonly incorporate it by reweighting the graph before running a flow-based diffusion. Such an approach of incorporating side information improves clustering quality, but the diffusion estimation still requires an iterative solver.   We propose a faster alternative that uses a lightweight c...

---

### 26. Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden

**Authors:** Adilet Metinov

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29300v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29300v1)

**Summary:** About 250 poisoned documents backdoor language models regardless of corpus size, but in that finding the trigger never occurs in clean text. We vary counter-evidence: clean documents in which the trigger is followed by ordinary text. Pretraining models from 70M to 1B parameters from scratch, we reproduce a small constant threshold (about 60 poisons where we locate it) without counter-evidence. With it, the threshold rises steeply: 1,000 clean mentions push it from about 1,000 poisons at 70M to a...

---

### 27. MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models

**Authors:** Chuye Hong, Qiayuan Liao, Koushil Sreenath

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29267v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29267v1)

**Summary:** Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differ...

---

### 28. Imitative Autonomous Play for Robotic World Model Data Collection

**Authors:** Albert J. Zhai, Huang Huang, Yide Shentu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29261v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29261v1)

**Summary:** World models enable robots to predict the dynamics of their environment, opening up new avenues for policy improvement and evaluation. One of the most important drivers for the accuracy of a world model is its training data -- a robust dynamics model requires training data that covers a diverse spectrum of physical interactions. A viable method for acquiring such training data is collecting exploratory "play" data through teleoperation. However, this is a costly approach due to the human labor r...

---

### 29. Hierarchical Bayesian Calibration of Low-Fidelity Models with Physics-Informed Gaussian Process Priors

**Authors:** Michail Spitieris, Ingelin STeinsland

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29251v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29251v1)

**Summary:** Accounting for model discrepancy in Bayesian calibration can leave the physical parameters of scientific interest weakly identified from observations of a single system. We propose a hierarchical Bayesian framework in which information is shared across a population of related systems. Each individual is described by a low-fidelity physical model and a Gaussian process (GP) discrepancy, where the physical model is either evaluated directly or encoded through physics-informed GP priors. The indivi...

---

### 30. Learning to Bargain Through an Allocation-Sensitive Value Bridge

**Authors:** Mazen Hamid, Jeremy Kedziora

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29219v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29219v1)

**Summary:** Learning to bargain within a larger sequential decision problem requires agents to identify which exchanges to make and which proposals others will accept. When the value of an exchange is endogenous to the surrounding task, agents face sparse and high variance reward signals during bargaining. We introduce a hierarchical reinforcement-learning framework that addresses this by learning an allocation-sensitive value bridge that provides immediate post-bargaining feedback without prescribing agent...

---

### 31. MisLocus: A single-cell imaging benchmark for protein mislocalization

**Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29218v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29218v1)

**Summary:** Genetic variants that alter the location of proteins within cells can disrupt protein function and contribute to disease. Microscopy can detect protein mislocalization, but benchmarking image representations for automated detection requires data for reference (healthy) proteins and their variants, with replicates that separate biological signal from technical variation. We introduce MisLocus, a single-cell imaging benchmark for variant-induced protein mislocalization. It contains approximately 3...

---

### 32. Logical Distillation of Transformer Encoders

**Authors:** Matteo Forasassi, Thomas Gärtner, Thomas Lukasiewicz, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29214v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29214v1)

**Summary:** We present an algorithm that distills transformer encoders into logical formulas. Interpretable surrogates for transformers are important for safety and scientific knowledge discovery. Recent work extracts sparse latent features from transformer activations, but these features alone do not express how information is composed across a sequence. Building on theoretical connections between transformer expressivity and linear temporal logic (LTL), we introduce iterated temporal decision trees (ITDTs...

---

### 33. Attention Regulates Resolution, Not Sharpness: A Diffraction Limit for the Softmax Scale

**Authors:** Meiying Xue, Yu Wang, Bing Zhou

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29209v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29209v1)

**Summary:** Scaled dot-product attention divides its logits by $\sqrt{D}$, chosen to preserve variance at initialization. With gain-free normalized queries and keys, the logits factor exactly into a cosine similarity and an explicit scale $s$, and the canonical choice becomes $s=\sqrt{D}$. Sweeping $s$ with all else fixed, we find that the loss-optimal scale does not follow the head dimension. It sits at $s=16$ for 64- and 128-dimensional heads, from 25M to 393M block parameters, across model shapes, contex...

---

### 34. Behavior Gradient Fields: The Geometry and Steering of Inducing Datasets

**Authors:** Alexis Fox, David Alvarez-Melis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29203v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29203v1)

**Summary:** Understanding which datasets produce models with a desired behavior has direct consequences for robustness, safety, and the compatibility of learning objectives. For any target behavior, the set of datasets that induce that behavior through training is large and diverse, yet poorly understood; practitioners typically know only a few, generated by simple data-mixing procedures. This multiplicity is consequential: different inducing datasets can encode different spurious correlations, conflict wit...

---

### 35. EpiSTAGE-Net: An Epidemic Spatial-Temporal Age-Aware Graph Network for Direct Multi-Horizon Forecasting

**Authors:** Samra Sana

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29196v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29196v1)

**Summary:** Reliable short-term epidemic forecasting requires models that capture temporal disease dynamics while accounting for heterogeneity across population groups and geographical settings. We propose EpiSTAGE-Net, an Epidemic Spatial-Temporal Age-aware Graph Network for direct multi-horizon forecasting of age-specific COVID-19 notification rates across European countries. EpiSTAGE-Net represents six epidemiological age groups as graph nodes and employs graph-based message passing to learn dependencies...

---

### 36. When can repeated queries dominate a single query?

**Authors:** Yuxuan Han, Zhongyuan Lyu, Xiaocong Xu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29194v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29194v1)

**Summary:** Repeatedly querying a randomized predictor and taking a majority vote is a standard way to improve test-time accuracy. When the predictor is known only to beat random guessing on average across questions, however, separate majority votes can amplify its errors and underperform a single query per question. We study binary prediction across multiple questions without outcome feedback, and ask when repeated querying is guaranteed to perform at least as well as this baseline. We show that a procedur...

---

### 37. DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

**Authors:** Jai Bardhan, Elizaveta Isianova, Josef Sivic, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29191v1)

**Summary:** Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a ...

---

### 38. RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments

**Authors:** David Durst, Yuguang Yue, Alex Ustimenko, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29176v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29176v1)

**Summary:** The progress of artificial intelligence is commonly measured by the ability to match or surpass human performance. However, in multiplayer games, an agent must play competently and in a manner that resembles human play. Despite recent advances in generalist game-playing agents, their evaluation has focused almost exclusively on competency. In this paper, we investigate a question that remains open: how do competency and human likeness scale with training data? We present RoPlay, a behavior model...

---

### 39. Curvilinear search via constraint curvature

**Authors:** Xinhui Xiong, Bin Gao, P. -A. Absil

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29158v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29158v1)

**Summary:** Repeated projections or retractions during backtracking often dominate the per-iteration cost of constrained line-search methods. We propose Constraint-Curvature Curvilinear Search (3C-Search), a first-order framework that exploits constraint curvature to construct quadratic search curves in the ambient space. 3C-Search tests trial points directly along these curves and corrects only the accepted point with either an infeasibility-reduction step or a metric projection. Specifically, we derive th...

---

### 40. Gated Delta Hyper-Connections: Separating Residual Mixing from State Retention

**Authors:** Junyuan Shang, Zhuangfei Hu, Yehan Yang, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29156v1)

**Summary:** Hyper-Connections (HC) expand Transformer residual pathways into multiple streams, offering a scaling dimension beyond model depth and width. Manifold-Constrained Hyper-Connections (mHC) stabilize cross-stream mixing, but mixing alone does not control how much of the carried state is retained: under exact doubly stochastic mixing, the stream-average component is left unattenuated as layers add new outputs. Our measurements on trained models show that this component grows faster across depth than...

---

### 41. Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion

**Authors:** Nazanin Ahmadi Daryakenari, George Em Karniadakis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29153v1)

**Summary:** Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-prese...

---

### 42. EMCoP: Efficient Multi-Task Cooperative Perception

**Authors:** Advait Gupta, Hasin Us Sami, Basak Guler, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29142v1)

**Summary:** Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's position, its expected movement and road layout helps an agent plan a feasible path. A ...

---

### 43. MirageBench: When Does Lagged Causal Discovery Survive Latent Confounding?

**Authors:** Yutong Xia, See-Kiong Ng, Roger Zimmermann

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29138v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29138v1)

**Summary:** Latent confounding occurs when an unobserved common cause influences multiple observed variables, inducing dependence that can be mistaken for a direct causal relation. Yet the reliability of causal discovery under increasing confounding remains difficult to assess. In this work, we study this problem in observational multivariate time series generated by a stationary linear-Gaussian vector autoregression, where direct lagged relations provide an explicit structural target. We introduce MirageBe...

---

### 44. Iditarod: What Makes a Good Distributed Trace Representation?

**Authors:** Hugo Miccinilli, Ben Cohen, Ameet Talwalkar, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29133v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29133v1)

**Summary:** Distributed traces (graph-based records of individual request executions) are critical for understanding and operating production software systems across industries, supporting security, performance optimization, and debugging. However, they have received comparatively little attention in machine learning, despite rapid progress in both AI-driven software engineering and graph representation learning. We address this gap with Iditarod, the first multitask benchmark for distributed trace represen...

---

### 45. Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs

**Authors:** Lorenzo Calisti, Leonardo Bigelli, Emanuele Lattanzi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29121v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29121v1)

**Summary:** Weight-Space Programming (WSP) is a recent development in which general-purpose Large Language Models (LLMs) directly write the parameters of neural networks instead of learning them through gradient-based optimization. This work presents an empirical investigation of WSP for wearable Human Activity Recognition (HAR). Three Claude models (Haiku, Sonnet and Opus) are instructed to assign the weights and biases of a fixed, zero-initialized one-dimensional convolutional neural network on four publi...

---

### 46. Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback

**Authors:** Vicente Barros, Luis Carlos Casanova Afonso, Jorge Miguel Ferreira da Silva, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29096v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29096v1)

**Summary:** Reinforcement learning from verifiable rewards (RLVR) trains a code policy against a test suite, so what it can learn is bounded by the distinctions that suite draws. Practice summarises a suite by the number of tests it holds. If no sampled program separates two tests, they state the same constraint, and a reward computed from twenty of them still takes only two values. We measure the distinctions instead, grouping a suite's tests by the pass and fail column they produce over twenty programs fr...

---

### 47. Mosaic: Improving Out-of-Distribution Detection in Vision Transformers with Patch Representations

**Authors:** Md Tawheedul Islam Bhuian, Md Farhan Sadiq, Rahim Hossain, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29092v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29092v1)

**Summary:** Out-of-distribution (OOD) detection is critical for reliable deployment of vision models in safety-sensitive applications. Existing post-hoc OOD detectors primarily rely on global representations from the penultimate layer, potentially missing distributional information retained in patch tokens. We first examine this gap using class-conditional Mahalanobis distances and find that global and patch representations detect partly different OOD samples at matched in-distribution acceptance. Motivated...

---

### 48. Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families

**Authors:** Kirsten Odendaal, George Drakoulas

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29083v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29083v1)

**Summary:** Neural surrogates predict the hydrodynamics of a ship hull in a fraction of a second. Extending a surrogate to a new vessel type still requires a new set of costly simulations. Transfer learning can reduce this cost, but for ships it is unclear whether hull pressure and the free-surface wave field transfer equally well. This study extends the ShipNet surrogate to predict the wetted region, the hull pressure coefficient and the wave elevation from the dry hull geometry, the Froude number and the ...

---

### 49. How Much Can Loops Replace Parameters? Sharp Parameter-Computation Frontiers for Looped Neural Networks

**Authors:** Enming Liang, Minghua Chen

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29078v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29078v1)

**Summary:** Reusing neural modules across depth is common in recurrent networks, iterative refinement, and recurrent-depth language models, as it enables more computation without a proportional increase in parameter storage. Despite promising recent results, how the amount and timing of reuse jointly determine approximation accuracy remains largely open. We study multi-stage looped ReLU networks with $J$ stored modules and a budget of $T$ calls. We first establish a sharp parameter-computation frontier: for...

---

### 50. Stability of deep test-time-training memories: divergence and silent collapse

**Authors:** Joseph Léger, Amaury Planquart, Lai Xing Ng, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29065v1)

**Summary:** Test-time-training memories, popularised by Titans and ATLAS, store the past in the weights of a small neural network. This network keeps learning while the model reads the input sequence: each new token triggers a gradient step on the network's prediction error. The memory thus updates at a fixed cost, regardless of the context length. The mechanism is fragile. The memory is a network continuously rewritten by the data it must retain, and several works report instabilities. Yet no stability con...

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

### 1. Intracranial recordings from different subjects as a geometry prior for reading natural sounds from human fMRI

**Authors:** Omer Shalev, Yuval Tamir

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28496v1)

**Summary:** Intracranial recordings resolve neural populations that functional MRI blurs, but they come from few patients with sparse electrode coverage. Here, we ask whether a description of natural sounds taken from electrocorticography (ECoG) in one group of people helps to read the same sounds from fMRI in another. We used public data: 15 response components from 272 electrodes in 15 patients, and the fMRI responses of 10 volunteers to the same 165 sounds. Every test was scored on sounds left out of fit...

---

### 2. Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**Authors:** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28320v1)

**Summary:** Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...

---

### 3. Heterogeneous Delays Bias Bump Stability While Preserving a Continuous Attractor

**Authors:** Noah Parks, Zachary P. Kilpatrick

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27747v1)

**Summary:** Propagation delays arise in neural circuits from the finite speed of membrane and synaptic signaling. Circuit models typically take delays to be uniform or to depend on the distance between neurons, which preserves translation symmetry. However, the heterogeneous topography of neural architecture may impose more intricate propagation delay relationships. We study a neural field whose coupling delay depends on the positions of both presynaptic and postsynaptic neurons, and we ask how this heterog...

---

### 4. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 5. Are we aligned yet?

**Authors:** Shiyun Dong, Minh Vu Pham, Jie Mei

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27075v1)

**Summary:** Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...

---

### 6. Human brain maps shape psychological response profiles in LLMs

**Authors:** Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26929v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26929v1)

**Summary:** Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...

---

### 7. Learning to forecast time series independently of the observer

**Authors:** Divyansh Gupta, Robert L. Peach, Adam Gosztolai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26736v1)

**Summary:** Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an under...

---

### 8. When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory

**Authors:** José R. Portillo, Fernando Soler-Toscano

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26452v1)

**Summary:** Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems...

---

### 9. Spike Train Spotting: a novel method to infer synaptic connectivity in brain organoids

**Authors:** Gregorio Rebecchi, Moses Mugonza, Gilles Scarella, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26256v1)

**Summary:** Background Inferring synaptic connectivity from extracellular spike train recordings is a challenge in neuroscience, with direct implications for understanding how neural circuits learn, adapt, evolve. High-density microelectrode arrays (HD-MEAs) now enable to record hundreds to thousands of neurons simultaneously, yet the problem of reliably reconstructing the underlying connectivity from such data remains open New method We develop a new connectivity inference method based on Hawkes processes ...

---

### 10. ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**Authors:** Jun Ye, Yuting Li

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25973v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25973v1)

**Summary:** Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer,...

---

### 11. Few-Shot Cross-Day Neural Decoding of Attempted Handwriting

**Authors:** Yue Chen, Menghan Li, Tatsuo S. Okubo

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25948v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25948v1)

**Summary:** Intracortical brain-computer interfaces (iBCIs) can restore movement and communication, but neural drift can degrade performance across recording sessions and make frequent recalibration burdensome. Conventional approaches jointly train a shared decoder with session-specific input layers, but their effectiveness when only limited calibration data are available for a new session remains unclear. Here, we compare conventional joint training using session-specific input-layer parameters against a t...

---

### 12. An information budget for neural decoding

**Authors:** Michael X Cohen

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25541v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25541v1)

**Summary:** Decoding accuracy is used as evidence for neural representations, as the objective of brain-computer interfaces, and as the premise of neural-data regulation, yet it confounds how much information a recording contains with how well a decoder extracts it. We present a decoding information budget that follows an explicit neural code from spikes to electrodes, and computes the information available to an ideal observer at each stage. The budget separates the losses due to the physics of the measure...

---

### 13. A foundation model of visual brain activity across modalities and species

**Authors:** Dongyang Li, Fan Ye, Liyuan Wang, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24909v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24909v1)

**Summary:** Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potential...

---

### 14. How recurrent networks learn from many patterns: a forward-backward dynamical mean-field theory

**Authors:** Mauricio Diaz-Ortiz, Christian Keup, Pietro Rotondo, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24853v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24853v1)

**Summary:** Recurrent networks learn by reshaping the weights that govern their dynamics, and how they do so, when the number of training patterns is comparable to the number of neurons, has remained beyond the reach of existing theories. In this work, we develop a dynamical mean-field theory of Bayesian learning in this regime. For linear networks trained on sequences of T steps, learning is described by a single T x T matrix, the covariance of the readout weights carried backward through the dynamics, who...

---

### 15. Neural Decoding for Brain-Machine Interfaces: A Review and Roadmap via the Lens of Signal Separation

**Authors:** Yangang Li, Yueming Wang

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24729v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24729v1)

**Summary:** Neural decoding for intracortical brain-machine interfaces (BMIs) faces two persistent challenges: achieving high within-domain accuracy and maintaining cross-domain robustness. Substantial trial-to-trial variability and limited understanding of complex neural structures and their behavioral roles complicate decoder design, while cross-session nonstationarity undermines robustness. We classify and analyze existing decoders through two complementary lenses: neural signal separation and the model-...

---

### 16. Developmental Reorganization of Neuronal Activity from One-Mode to Many-Mode Criticality

**Authors:** Gustavo Menesse, Joaquín J. Torres, Enrique G. Toribio, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24200v1)

**Summary:** In the developing brain, spontaneous activity guides circuit formation, with highly synchronized bursts progressively giving way to weakly correlated, sparse activity as inhibition matures. How this transition reshapes the collective and informational organization of neural activity beyond the reduction in mean pairwise correlations, and which circuit changes underlie it, remain unclear. Combining longitudinal two-photon calcium imaging of developing mouse somatosensory cortex, adult recordings ...

---

### 17. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

### 18. Subgroup Specific Explainable Multimodal AI for Precision Diagnosis of Mild Cognitive Impairment in Alzheimer's Disease and Related Dementias

**Authors:** Selva Kumar Maran, Anirudh Sowrirajan, Nagaraj D Halemani, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25772v1)

**Summary:** Alzheimer's disease (AD) is a multifactorial and heterogeneous neurodegenerative disorder for which early, accurate diagnosis remains a major clinical challenge. Existing artificial intelligence (AI) studies aimed at differentiating mild cognitive impairment (MCI) individuals from those of cognitively normal (CN), report considerable variability in diagnostic accuracy. In this study, we developed an interpretable deep learning framework that integrates multimodal data from the Alzheimer's Diseas...

---

### 19. A simple origin for diverse scaling laws in neural activity

**Authors:** Benyuan Liu, Eslam Abdelaleem, Audrey Sederberg

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.23510v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23510v1)

**Summary:** Scale-free patterns across neural populations are observed throughout the brain, with a zoology of scaling exponents reported across brain regions, species, and experimental conditions. Why these differences arise is not known. Scaling has been reproduced by networks tuned to criticality and by models in which neurons are coupled to a few latent inputs. We ask how each accounts for differences in exponents and explains empirical observations better. In a locally interacting network tuned to crit...

---

### 20. Decodable Is Not Clusterable: Lessons from Self-Supervised Spike Sorting

**Authors:** Zihan Jin, Dongze Ye, Shawn Li, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.25262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25262v1)

**Summary:** Spike sorting assigns each spike to the neuron that fired it without knowing the number of neurons K, yet learned spike representations are developed and evaluated with K given. This misses what sorting needs, because decodable is not clusterable: with K unknown, clustering recovers a neuron only if its spikes form one dense region separated from its neighbours by a low-density gap. Holding the encoder, views, data and training schedule fixed, four self-supervised objectives differ by less than ...

---

### 21. The brain learns building topology before it knows the building

**Authors:** Mohammad R. Dastmalchi, Amir Goli, Christopher W. Lynn, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23308v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23308v1)

**Summary:** People who live and work in a building come to know its layout implicitly, often before they can describe it. We tested whether this implicit knowledge depends jointly on the building's topology and on whether room contents follow a topology-aligned rule. Thirty-five adults navigated an eight-room virtual building extinguishing fires; the extinguisher was placed by a wing-contingent rule (Structured) or randomly per room (Unstructured). Structured participants extracted an abstract wing-level re...

---

### 22. The AKT1-MMP9 self-reinforcing pathological loop in neurological Long COVID

**Authors:** Suvojit Hazra, Nilkanta Chakrabarti

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.23153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.23153v1)

**Summary:** Long COVID (LC) is a multisystem syndrome characterized by persistent fatigue, neurocognitive dysfunction and neurovascular changes following SARS-CoV-2 infection, yet its precise molecular mechanisms remain unclear. This review proposes a literature-derived reciprocal AKT1-MMP9 network wherein intracellular AKT1 functions as a central signaling hub and extracellular MMP9 as its principal proteolytic effector. This network may integrate four interconnected pathological processes, viz. neuroinfla...

---

### 23. Complex systems approaches to brain dynamics: from synchronisation to population models

**Authors:** Raffaella Burioni, Lucilla de Arcangelis, Duccio Fanelli

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22750v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22750v1)

**Summary:** The brain is a paradigmatic example of a complex system: cognitive functions emerge from the collective activity of billions of interacting neurons, organised over a wide range of spatial and temporal scales. Understanding how macroscopic dynamical patterns arise from simple microscopic rules is a central challenge, to which statistical physics and complex systems theory can contribute in an essential way. In this review we illustrate this perspective by discussing complementary approaches to th...

---

### 24. Resting-State NMF Suppression for Unsupervised Eigenvector-based MI Onset Detection in EEG

**Authors:** Aadhar Gupta, Jyoti Maheshwari, Tapan K. Gandhi

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.22359v1)

**Summary:** Asynchronous brain-controlled prostheses require continuous detection of motor-intention onset rather than retrospective trial-wise classification. Invariant-subspace principal angle (PA) tracking detects such EEG transitions but is masked by persistent resting-state activity. A subject-specific Non-Negative Matrix Factorization (NMF) basis learned from resting EEG estimates this background. Subtracting it from event-related epochs before PA analysis highlights subtle task-relevant patterns. Acr...

---

### 25. GLIMPSE: Representations of gaze and pupil size for decoding and predicting behaviour and individual differences

**Authors:** Roy Urbach, Roy Segal, Tomer Fekete

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.22218v2) | 📄 [PDF](https://arxiv.org/pdf/2612.22218v2)

**Summary:** Eye movements and pupil size reflect tasks, behaviour and individual characteristics. We examine these overlapping influences using GLIMPSE, a self-supervised encoder combining masked reconstruction and latent prediction, in a proprietary cohort of 21,160 quality-filtered recordings from 4,886 participants. GLIMPSE identifies tasks and stages and decodes individual responses. Most notably, a single pre-task ocular recording predicts aggregated performance across a participant's tasks and session...

---

### 26. How learning shapes connectivity in low-rank recurrent neural networks

**Authors:** Lars Schutzeichel, David Dahmen, David G. Clark, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21961v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21961v1)

**Summary:** As biological and artificial networks learn tasks, their connectivity and activity acquire structure. What does this structure look like? We develop a Bayesian theory of learning in low-rank recurrent networks, whose dynamics are described by a few collective variables. For large networks, we derive the distribution of learned connectivity weights in closed form, self-consistently with these dynamics. As task pressure grows, the connectivity distribution develops correlations at a first-order tr...

---

### 27. Aphasia-informed lesions and relearning in large language models

**Authors:** Qimiao Gao, Zhiyu Fan, Zaizhu Han, et al.

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21873v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21873v1)

**Summary:** Language can recover after brain injury even when damage persists, but the mechanisms supporting recovery are difficult to isolate. We developed a patient-informed computational framework to investigate language impairment and relearning in large language models. Adaptation to picture descriptions from people with Broca's and Wernicke's aphasia revealed distinct patterns across three architectures, with changes concentrated in earlier versus later decoder layers. Targeted perturbations of decode...

---

### 28. Umzeit II: The REM Attention Reset

**Authors:** Jamshid Ghajar

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21279v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21279v1)

**Summary:** It is postulated that phasic rapid eye movement (REM) sleep recalibrates the timing of a closed visual sensorimotor loop, and that this nightly recalibration restores the precision of attention and also produces dream content. The Reset circuit runs from the superior colliculus through pontine relays, including the nucleus reticularis tegmenti pontis, to cerebellar granule cells and Purkinje cells in oculomotor territories, and from the deep cerebellar nuclei back to the superior colliculus. Out...

---

### 29. Collective Field Theory of Neural Systems. II. From Collective Order to the Emergence of Cognitive Phenomena

**Authors:** Byung Gyu Chae

**Published:** 2026-12-14

🔗 [Paper](http://arxiv.org/abs/2612.21262v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21262v1)

**Summary:** Sensory perception is among the most elementary cognitive phenomena exhibited by biological neural systems, yet the physical nature of cognition remains unresolved. Here we propose that cognitivity is an emergent collective physical property of interacting neural systems. While Part I established a microscopic framework for the emergence and memory-dressed dynamics of collective neural order, the present work investigates how cognitive phenomena are manifested within the collectively organized n...

---

### 30. Human Gaze Reveals Task-Dependent Alignment Between Vision Model Depth and Human Visual Cortex

**Authors:** Zihuan Zhang, Zehao Wen, Tianmin Shu, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.21046v1) | 📄 [PDF](https://arxiv.org/pdf/2612.21046v1)

**Summary:** Shaped by survival pressures, human visual attention allocates limited resources to behaviorally relevant information, guiding adaptive artificial vision. Do vision models encode human-like saliency patterns? Where fixation-relevant information becomes accessible within models and how it relates to human visual cortex remain unclear. We introduce a unified framework measuring fixation and cortical predictivity through separate linear readouts of the same frozen representations. We evaluate four ...

---

### 31. Dynamics of spatially-embedded neuronal networks with distant-dependent synaptic delays

**Authors:** Cristina Masoller, Jordi Soriano, Bruno R. R. Boaretto

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20865v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20865v1)

**Summary:** Understanding the role of synaptic delays and spatial embedding in the dynamics of neural networks is crucial for advancing neuroscience applications. Here, we study how transmission delays and connectivity are linked by the geometry of a neuronal culture. We model a two-dimensional network of Hodgkin-Huxley neurons to represent the spatially embedded planar geometry of an in vitro culture. We find that the collective dynamics depends on the synaptic coupling strength, the spatial extent of the ...

---

### 32. Decoding of visual image categories with time-domain fNIRS

**Authors:** Gao Wang, Yingying Huang, Oliver D. Neill, et al.

**Published:** 2026-12-13

🔗 [Paper](http://arxiv.org/abs/2612.20661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.20661v1)

**Summary:** Decoding what a person sees from their brain activity is well established with functional magnetic resonance imaging, but is confined to dedicated imaging facilities. Practical brain-computer interfaces need the same brain-reading capability from sensors that can be worn in everyday settings, where decoding visual content remains largely unexplored. Here we show that a wearable, high-density time-domain functional near-infrared spectroscopy headset records brain responses that distinguish which ...

---

### 33. Turning AI success on human benchmarks into cognitive discovery

**Authors:** Vanessa Hadid, Antoine Bellemare-Pépin, Thomas L. Griffiths, et al.

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.19611v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19611v1)

**Summary:** AI systems are increasingly succeeding on tests of mathematics, reasoning and creativity, while the urgent need to understand their behaviour is driving advances in mechanistic interpretability. This convergence creates an opportunity for behavioural science and cognitive neuroscience. A high score records an outcome, but does not by itself reveal the process that generated it, as identical solutions may arise through different routes. We argue that by combining tools for probing model computati...

---

### 34. jamica: A JAX-Based Implementation of Adaptive Mixture ICA with an MNE-Python Interface

**Authors:** Sina Esmaeili, Hamza Abdelhedi, Yorguin-Jose Mantilla-Ramos, et al.

**Published:** 2026-12-12

🔗 [Paper](http://arxiv.org/abs/2612.19610v1) | 📄 [PDF](https://arxiv.org/pdf/2612.19610v1)

**Summary:** Independent component analysis (ICA) is widely used in electroencephalography (EEG). Adaptive Mixture ICA (AMICA) learns the probability distribution of each source and can fit multiple ICA models, but is computationally demanding. We introduce jamica, an open-source Python implementation of AMICA for CPUs and GPUs that integrates with MNE-Python. Single-model fits closely matched reference Fortran AMICA. In simulated EEG without noise, jamica, Picard, extended Infomax, and FastICA all recovered...

---

### 35. About a third of the disagreement in odor descriptions is stable and personal

**Authors:** Annelise Saive

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18190v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18190v1)

**Summary:** Odor perception is often studied through the use of descriptors, yet people describe the same odor differently. Whether this disagreement is noise around a shared percept or a stable property of each person bears on how perception maps onto language and what averaged odor spaces represent. We reanalyzed two public datasets in which people marked which listed descriptors fit each odor: in the DREAM dataset, 49 participants described several hundred molecules at two concentrations, some twice; in ...

---

### 36. Corticospinal excitability is associated with plasma Alzheimer's disease biomarkers in cognitively unimpaired elderly

**Authors:** Giacomo Bertazzoli, Brice Passera, Julia H. Cho, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18114v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18114v1)

**Summary:** Symptomatic Alzheimer's disease (AD) is associated with cortical hyperexcitability, likely reflecting neuronal dysfunction. It is not known how early these alterations emerge. We tested whether transcranial magnetic stimulation (TMS) measures of corticospinal excitability are associated with plasma AD biomarkers in cognitively unimpaired older adults. We recruited 59 adults aged 55 and older and related plasma biomarkers (A$β$42/A$β$40, %p-tau181, %p-tau217) to TMS measures of cortical excitabil...

---

### 37. Distal relocation of the axon initial segment enhances neuronal excitability while suppressing network synchrony

**Authors:** Kousuke Nishimoto, Hiroaki Ito, Hiroyuki Kitahata, et al.

**Published:** 2026-12-11

🔗 [Paper](http://arxiv.org/abs/2612.18002v1) | 📄 [PDF](https://arxiv.org/pdf/2612.18002v1)

**Summary:** The axon initial segment (AIS) is a specialized axonal compartment where action potentials are initiated. Experimental studies have revealed that activity-dependent plasticity of the AIS contributes to the homeostatic regulation of neuronal excitability. However, increased excitability at the single-cell level promotes excessive network synchrony, leading to pathological seizure activity. How cellular excitability can be restored without excessive network synchrony remains unclear. Here, we show...

---

### 38. The Structure of Natural Action Predicts Physical Perception

**Authors:** Abdul-Rahim Deeb, Jason Fischer, Leyla Isik

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17641v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17641v1)

**Summary:** Human perception extends far beyond the particular experiences from which it develops. How the statistical structure of experience supports generalization across distinct physical events remains a fundamental problem in cognitive science. Here we show that the relational structure of everyday experience can quantitatively predict human perception of physical events. We introduce Patchwork, a nonparametric computational framework in which relationships among experienced features support generaliz...

---

### 39. In Silico Analysis of Visual Property Representations Across Cortical Regions and Representational Metrics

**Authors:** Navve Wasserman, Colin Conwell

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17289v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17289v1)

**Summary:** Visual neuroscience often faces a tradeoff between experimental control and stimulus richness: tightly controlled studies typically probe a small number of properties, whereas natural-image datasets provide scale and realism, but contain many entangled sources of variation. We introduce an in silico framework that combines generative image editing with image-to-fMRI models to study controlled variation in naturalistic face images. We vary one facial property at a time within matched image sets a...

---

### 40. An amodal code for occluded objects emerges in primate visual cortex

**Authors:** Wenxuan Guo, Matthew Ainsworth, Tim C. Kietzmann, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.17160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.17160v1)

**Summary:** Objects in natural scenes are often partially occluded by other objects, yet primates recognize them readily and perceive them as complete. How the neural population codes for occluded objects evolve across processing stages and over time remains unclear. Here we recorded neural populations in macaque V4 and two posterior inferotemporal populations (TEO1 and TEO2) while monkeys viewed pairs of objects with one partially occluding the other. Front-object decoding was more accurate and generally m...

---

### 41. Training Mask Design Influences Generalization More Than Training Accuracy in Neuron Segmentation

**Authors:** Gerard Villarroya-Piqué, Víctor M. González, Esther Serrano-Pertierra, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16931v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16931v1)

**Summary:** Expert annotations are commonly treated as the optimal ground truth for training deep learning (DL) models. How they influence model robustness and cross-domain generalization is not well understood. In this work, we investigate how the geometric characteristics of segmentation labels affect the ability of DL models to generalize. Several YOLOv11-based instance segmentation models were trained and evaluated under progressively more challenging conditions, including cross-validation on differentl...

---

### 42. Memory Formation and Organization in Adaptive Mechanical Networks

**Authors:** Fabrizio Scarpa, Abdulla Alhembar, Chrystel D L Remillat, et al.

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16764v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16764v1)

**Summary:** We investigate adaptive mechanical networks composed of nonlinear mechanical neurons coupled through memristive synapses with internal memory variables. Learning emerges from the competition between activity-dependent reinforcement and forgetting, which modifies the effective synaptic connectivity through a multistable memory landscape. Numerical simulations demonstrate memory formation and reconstruction in networks of Duffing, bistable and snap-through neurons. The learned states are character...

---

### 43. Auditing Biological Plausibility Claims in Neural Architectures with Structural--Functional Connectomic Assays

**Authors:** Yosuke Miyanishi, Toshihiro Ota, Keita Mitani

**Published:** 2026-12-10

🔗 [Paper](http://arxiv.org/abs/2612.16348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.16348v1)

**Summary:** Biological analogies can guide neural architecture design. Evaluating claims of biological plausibility requires distinguishing hypotheses about fixed wiring, stimulus-conditioned activity, and the link between structure and dynamics. We propose a claim-specific audit that pairs each hypothesis with a measured object, metric, control, and failure mode. The assays measure exact-zero structural sparsity, degree heterogeneity, weighted reciprocity, spectral scale, intrinsic timescales, same-input v...

---

### 44. A Nonlinear Filtering Model of Cross-Frequency Coupling (CFC)

**Authors:** Jiangjun Yu, Amirhossein Taghvaei, Howard Gritton, et al.

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15774v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15774v1)

**Summary:** Cross-frequency coupling (CFC) refers to interactions between neural oscillations at different frequencies. Extensive electrophysiological evidence of CFC has been reported in neural activity. A prominent example of CFC is phase-amplitude coupling (PAC), in which the phase of a low-frequency oscillation modulates the amplitude of a high-frequency oscillation. In this paper, a novel model of PAC is proposed. The latent (hidden) process comprises the phases of n oscillators arranged in a nested hi...

---

### 45. Reliability and stability of EEG features commonly used to predict neurodevelopmental outcomes

**Authors:** Roman Kessler, Michael A Skeide

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15354v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15354v1)

**Summary:** Features obtained from electroencephalography (EEG) need to be reliable within participants and to discriminate between participants to qualify as clinically relevant predictors of neurodevelopmental outcomes. Little is currently known about how reliability differs between commonly used experimental paradigms, such as visual evoked potentials, auditory oddball tasks, or face perception tasks. Moreover, it is unknown whether amplitude-related features obtained from classical event-related potenti...

---

### 46. Global Contraction and Relaxation in Inhibitory Noisy Integrate-and-Fire Networks

**Authors:** Dyuman Bhattacharya

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15302v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15302v1)

**Summary:** For the instantaneous nonlinear noisy leaky integrate-and-fire equation with constant diffusion, we prove global exponential relaxation at every inhibitory strength and every pair of reset and firing voltages. The initial density is a smooth compactly supported probability density below threshold. The result includes negative thresholds relative to the leakage equilibrium and places no smallness restriction on the inhibitory coupling or on the perturbation from equilibrium. Both the firing rate ...

---

### 47. Between-system dependencies: the block level of higher-order interactions in network physiology

**Authors:** Elkaïoum M. Moutuou, Habib Benali

**Published:** 2026-12-09

🔗 [Paper](http://arxiv.org/abs/2612.15122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.15122v1)

**Summary:** Network physiology investigates coordination among interacting physiological systems. Higher-order analysis has extended this program beyond pairwise couplings, but most applications consider either several units within one system or a single representative variable from each of several systems. We examine dependencies that involve groups of units from different physiological systems. We first distinguish multivariate dependence, synergy and redundancy, and structure that a specified pairwise mo...

---

### 48. A standardized schema for automated meta-analysis of white-matter tracts literature

**Authors:** Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, et al.

**Published:** 2026-12-08

🔗 [Paper](http://arxiv.org/abs/2612.13658v1) | 📄 [PDF](https://arxiv.org/pdf/2612.13658v1)

**Summary:** Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and is vital for understanding development, aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major WM tracts across individuals. However, rapid literature growth and a lack of standardized reporting hinder automated information extraction. To address this, we developed a schema-based, LLM-driven WM extracti...

---

### 49. Connectome-guided qubit layout for a quantum generative model of brain activity

**Authors:** Milan Nemy

**Published:** 2026-12-08

🔗 [Paper](http://arxiv.org/abs/2612.13528v1) | 📄 [PDF](https://arxiv.org/pdf/2612.13528v1)

**Summary:** Near-term quantum processors couple each qubit to at most four neighbours, and a generative model that runs without routing can therefore represent only a small, fixed set of pairwise interactions. Which variables are placed on neighbouring qubits then becomes the central modelling decision. We show that independent prior knowledge about the data can guide this decision, using the human brain as a test case: white-matter connectivity measured by diffusion MRI determines which brain regions are a...

---

### 50. Automatic Training and Optimization of Biorealistic Spiking Neural Networks via Exact, Event-Based Gradients

**Authors:** Lennart P. L. Landsmeer, Said Hamdioui, Christos Strydis

**Published:** 2026-12-08

🔗 [Paper](http://arxiv.org/abs/2612.13289v1) | 📄 [PDF](https://arxiv.org/pdf/2612.13289v1)

**Summary:** Biorealistic neuron models, aiming to reproduce the broad dynamical repertoire of biological neurons, have the potential to replace the currently broadly used leaky integrate-and-fire (LIF) neurons in artificial spiking neural networks (SNNs). However, state-of-the-art, exact, event-based methods that provide synaptic weight and delay learning do not support arbitrary complex models. Similarly, existing differentiable biorealistic brain simulators do not support synaptic delays. In this work, we...

---

## stat.ML

**50 papers**

### 1. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion

**Authors:** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29405v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29405v1)

**Summary:** Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.   This yields linear-time algo...

---

### 2. The Discrete-Continuous Choice Neural Network (DCC-NN): A Neural Network-Assisted Kuhn-Tucker Demand Model

**Authors:** José Ignacio Hernández

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29377v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29377v1)

**Summary:** Kuhn-Tucker demand models, such as the multiple discrete-continuous extreme value (MDCEV) model, require the analyst to fix the baseline utility a priori, and a misspecification carries over to predicted demand, corners, elasticities and welfare. This paper proposes the discrete-continuous choice neural network (DCC-NN), which adds a neural network shared across goods to the baseline utility of the MDCEV and keeps its likelihood, error term and budget constraint, hence its corner probabilities a...

---

### 3. Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold

**Authors:** Syamantak Kumar, Purnamrita Sarkar, Kevin Tian, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29319v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29319v1)

**Summary:** Posterior sampling is a natural framework for quantifying uncertainty in Bayesian hierarchical models when latent variables cannot be reliably estimated. We study posterior sampling in Gaussian mixture models (GMMs). GMMs exhibit a particularly strong contrast between estimation and posterior sampling. Even weak clustering (recovering latent labels) is provably impossible at low signal-to-noise ratios $σ^{-1} \ll 1$, whereas posterior sampling is always information-theoretically well-defined (al...

---

### 4. Hierarchical Bayesian Calibration of Low-Fidelity Models with Physics-Informed Gaussian Process Priors

**Authors:** Michail Spitieris, Ingelin STeinsland

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29251v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29251v1)

**Summary:** Accounting for model discrepancy in Bayesian calibration can leave the physical parameters of scientific interest weakly identified from observations of a single system. We propose a hierarchical Bayesian framework in which information is shared across a population of related systems. Each individual is described by a low-fidelity physical model and a Gaussian process (GP) discrepancy, where the physical model is either evaluated directly or encoded through physics-informed GP priors. The indivi...

---

### 5. When can repeated queries dominate a single query?

**Authors:** Yuxuan Han, Zhongyuan Lyu, Xiaocong Xu, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29194v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29194v1)

**Summary:** Repeatedly querying a randomized predictor and taking a majority vote is a standard way to improve test-time accuracy. When the predictor is known only to beat random guessing on average across questions, however, separate majority votes can amplify its errors and underperform a single query per question. We study binary prediction across multiple questions without outcome feedback, and ask when repeated querying is guaranteed to perform at least as well as this baseline. We show that a procedur...

---

### 6. Feature-Based Transfer Learning via Dependence-Adjusted False Negative Control

**Authors:** Xinge Jessie Jeng, Jingtian Bai

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29006v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29006v1)

**Summary:** Transfer learning improves prediction in a target domain by leveraging information from related source domains. We study a feature-based transfer framework for high-dimensional linear regression that uses only source-domain summary statistics. Source information is first used to construct a reduced predictor set through false negative control (FNC), after which the retained predictors are refitted in the target domain using ridge or ridgeless regression.   We develop a general prediction theory ...

---

### 7. UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions

**Authors:** Nicholas Waltz, Robbie Coomber, Marcus Hof, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28897v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28897v1)

**Summary:** Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content is sparse against flat backgrounds and visual changes are aperiodic and driven by actions. This limits their downstream use in multimodal LLMs that have to reason over long web recordings to understand user experience (UX). We introduce UX-JEPA, a self-supervised visual encoder trai...

---

### 8. Order-Invariant Online Learning Forces an Exponential Family

**Authors:** Thomas L. Lee, William Toner

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28764v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28764v1)

**Summary:** In machine learning, one of the main remaining challenges is how to learn sequentially. When data is exchangeable, the order in which it arrives carries no information, so an ideal online learner should reach the same state whatever the data ordering. We ask when online natural-gradient descent, a common method for online learning, has this property. Treating each update as a flow, the effect of swapping two observations is measured by a Lie bracket, and order invariance means that these bracket...

---

### 9. Operator representations of maximal-update limits for neural networks and pathwise continuous couplings with uniform error bounds on compacta

**Authors:** Frederick Altrock, Steffen Dereich

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28452v1)

**Summary:** We construct the infinite-width activation fields of neural networks trained under the maximal-update parametrization ($μP$) on the entire input domain, and prove a finite-width coupling that is uniform on compact input sets. The considered networks have Gaussian initialization and a fixed finite directed acyclic architecture. The joint law of the limiting activations across all inputs and training steps factors over the hidden vertices. The forward fields admit a version with $C^1$ paths in the...

---

### 10. Controlling Generative Sampling to Reduce Early-Horizon Regret in Bandits

**Authors:** Ashutosh Soni, Peizhong Ju, Atilla Eryilmaz, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28430v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28430v1)

**Summary:** When a discrete action space is too large to enumerate within the query budget, a learned generator can propose new actions from a small collection of evaluated examples. A generator operating over the full space, however, can spend queries on poor proposals. We introduce ARC-GO (Adaptive Region Control for Generative sampling with Online feedback), a policy that decides where to generate. It compares the full space with regions around previously observed rewarding actions, scoring each region b...

---

### 11. Hilbert Sheaf Scattering Transform

**Authors:** Kartik Tandon, Claudio Battiloro

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28348v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28348v1)

**Summary:** Scattering transforms are a non-trainable convolutional architecture that exploit the multi-resolution property of wavelets to allow for far greater generality than Fourier-based transforms. We extend the theory of such transforms to the setting of cellular sheaves of Hilbert spaces. Filters are constructed as functions on the joint spectrum of a commuting pair formed by a sheaf operator, such as a sheaf Laplacian, and a stalkwise operator given by a self-adjoint sheaf endomorphism. A stalkwise ...

---

### 12. Hartigan-EM: One-Sample Profiled Updates for Expectation-Maximization

**Authors:** Amnon Balanov, Tamir Bendory, Roy R. Lederman, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28302v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28302v1)

**Summary:** The classical Expectation-Maximization (EM) algorithm alternates between fitting the latent distributions and the shared model parameter $θ$. In high dimensions, EM can stall at poor fixed points even when jointly changing one observation's responsibility vector (soft allocation) and $θ$ would improve the empirical likelihood.   Inspired by the difference between Lloyd's and Hartigan's algorithms for $k$-means, we propose Hartigan-EM (H-EM) for latent-variable models whose complete-data likeliho...

---

### 13. Finite-Sample Inference for Pass@k Differences on Fixed Language Model Benchmarks

**Authors:** Yen-hsuan Tseng

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28138v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28138v1)

**Summary:** We compare two language models on a fixed set of questions. Each model makes $R$ independent attempts per question. For every $1\le k\le R$, we give a finite-sample confidence interval for the difference in average probabilities of solving a question in $k$ attempts. Fractional weights let us use every subset of attempts without rounding $R/k$ down. The variance of a binary $k$-attempt score admits an unbiased estimate exactly when $2k\le R$. For larger $k$, we bound the effect of overlap by cou...

---

### 14. The Supervision Ladder for Tabular Foundation Models

**Authors:** Tobias Maringgele

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28081v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28081v1)

**Summary:** Simulators that generate pretraining tables for tabular foundation models can supervise with probabilities that average over hidden variables, such as latent features or the mechanism that generated the table, instead of hard labels. We organize these targets into a supervision ladder, from the hard label to the posterior predictive distribution, and show how to climb it with few samples by reusing the simulator's own draw. Because training averages gradients over many query rows, a target that ...

---

### 15. Better Than a Perfect Match? When Soft-DTW Divergences Reward Distortion

**Authors:** Yechan Cho, Jaeson Jang

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28056v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28056v1)

**Summary:** Soft-DTW divergences were introduced to tolerate temporal misalignment while ensuring that exact matches receive the lowest loss. Here, we show that both the ordinary and sharp divergences can instead reward distorted predictions under the standard squared Euclidean cost. Using simple, strictly increasing signals with only ten time points each, we demonstrate two distinct failures: an exact match can be a strict local minimum yet be outperformed by a different signal, or it can be a saddle point...

---

### 16. How Deep Should We Retest? A Precision Phase Transition in Learning from Repeated Feedback

**Authors:** Zehao Lin, Erenkai Zhu, Xixuan Hao, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27957v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27957v1)

**Summary:** After $n$ trials on a new task, should we try again or take a fallback with known success probability $p$? Each task has a success rate drawn independently from an unknown population and produces conditionally independent Bernoulli trials at that rate. The law of $n+1$ outcomes identifies the optimal decision after $n$ trials, yet efficient learning can require order $n$ extra trials per task. Splitting length-$n$ records achieves regret $\varepsilon=a/\sqrt n$ relative to the population oracle ...

---

### 17. Sparse Factor Rotation on the Manifold of Orthogonal Matrices

**Authors:** Aramayis Dallakyan, Mohsen Pourahmadi

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27856v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27856v1)

**Summary:** We extend the coordinate descent algorithm for learning orthogonal matrices in the sparse factor rotation with $L^p$ loss function. Unlike existing approaches that either relax orthogonality constraints, smooth the non-differentiable $L^p$ objective, or estimate gradients numerically, our algorithm operates directly on the rotation manifold with closed-form coordinate updates. We prove that every cluster point of the iterates is a coordinate-wise minimum under standard assumptions and demonstrat...

---

### 18. Consensus-Anchored Expansion for Noise-Resilient Re-ranking

**Authors:** Nischal Subedi, Cencheng Shen

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27849v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27849v1)

**Summary:** Dense retrievers bridge vocabulary gaps but suffer from semantic drift, ranking topically similar passages that are not actually relevant to the query. Sparse retrievers like BM25 are generally less prone to such false positives but miss paraphrases. We observe that these failure modes are complementary, with relevant passages concentrated in regions where both retrievers score highly, while single-retriever confidence proves unreliable. Building on this insight, we propose AgreRank, a re-rankin...

---

### 19. Natural Gradient Bayesian Filtering with Mixture of Gaussian Representation

**Authors:** Wenhan Cao, Haoning Wang, Zeju Sun, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27791v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27791v1)

**Summary:** In nonlinear Bayesian filtering, a finite mixture of Gaussians (MOG) can represent complex multimodal posteriors while retaining tractable Gaussian computations within each component. The natural gradient Gaussian approximation (NANO) filter offers an effective approach to nonlinear state estimation by directly optimizing the posterior mean and covariance over the single-Gaussian family. Extending this optimization framework to MOGs, however, poses two fundamental challenges. In prediction, the ...

---

### 20. Diagnosing Included Variable Bias from Mismeasured Confounders

**Authors:** Yingyao Hu, Matthew Shum

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27788v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27788v1)

**Summary:** We study regressions with a binary confounder proxied by a binary classifier prediction. Omitting the proxy leaves omitted variable bias; including it can introduce included variable bias. If the proxy error is uncorrelated with treatment and the proxy is informative, inclusion does not increase bias or change its sign. If the error is correlated with treatment, inclusion bias can have the opposite sign and be larger. We propose a test of this correlation that requires no validation data. With b...

---

### 21. Forecasting of dynamical systems with random feature maps: on numerical solvers, sampling methods and activation functions

**Authors:** Don Cheung, Pinak Mandal, Georg A. Gottwald

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27561v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27561v1)

**Summary:** Random feature maps have recently been shown to computationally efficiently learn surrogate maps for chaotic dynamical systems with forecast skills exceeding those of more complex architectures. Here we address several issues that may guide users in the implementation. First, we show that expressing the explicit least-square solution for the learnable outer weights using a singular value decomposition of the feature map achieves a remarkable increase in the forecasting horizon of over $50\%$ com...

---

### 22. Learning a Distribution Can Be Exponentially Easier Than Learning Its Score

**Authors:** Kundan Baliga

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27425v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27425v1)

**Summary:** Diffusion models learn a distribution through scores. We compare the samples needed to learn a law $p$ on $\mathbb{R}^d$ and its score $\nabla \log p$, the gradient of the log-density of the data law itself. For laws whose log-density has bounded curvature and whose posterior given a Gaussian-noised sample has bounded covariance, and for every large degree $m$, the score to total squared error $d/m$, the law to squared total variation (TV) $d/m^2$ below a small constant, and, for $m \leq d$, the...

---

### 23. Model Compression and Inference Acceleration for Large Language Models: A Survey

**Authors:** Weizhong Huang, Yuexiao Ma, Xiawu Zheng, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27335v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27335v1)

**Summary:** As large language models (LLMs) scale, multimodal contexts and reasoning chains grow longer. Shared weights dominate static costs, while sequential decoding and growing key-value (KV) caches drive per-request costs. To lower these costs, model compression reduces weight storage or computation offline, while inference acceleration cuts computation and memory traffic at runtime. Most surveys treat the two paradigms separately. Even those covering both offer limited guidance on three questions. Whe...

---

### 24. Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels

**Authors:** Jing Wang, Jie Shen, Amar Sra, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27149v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27149v1)

**Summary:** Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this process up, they make imperfect classifications that bias the final count. In this work, we treat LLM annotations as biased pseudo-labels and apply prediction-powered inference (PPI) to correct the b...

---

### 25. Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability

**Authors:** Mauricio Gonzalez-Soto

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27143v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27143v1)

**Summary:** In Bayesian nonparametric inference, an agent may choose a prior over causal graphs on the grounds of symmetry and full support without having considered what probabilities she wishes to assign to particular causal claims. To what extent are these probabilities already determined by such requirements? In this work we consider an agent who is able to decide which variables to measure from a countably infinite collection of potential variables. The agent represents her uncertainty about the causal...

---

### 26. Feature Selection for Trajectory Inference

**Authors:** Jing Wang, Jie Shen, Sayantan Kumar, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27113v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27113v1)

**Summary:** Many high-stakes prediction problems produce an output that is not a single number but a trajectory, such as the recovery curve of a patient, the movement of the stock market, or the progression of the solar cycle. The measured features arrive in groups, are noisy, and contain only a few signals that actually drive the trajectory. To this end, we propose TRACE (TRajectory-Aligned Coupled Encoder), which selects the discriminative feature groups that recover the entire correlated response. Our pi...

---

### 27. Robust Cross-Validation for Regression under Covariate Perturbations

**Authors:** Deqi Zheng, Xiaoyang Xu, Yuhong Yang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26949v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26949v1)

**Summary:** In sensor monitoring, cybersecurity, and artificial intelligence, covariate perturbations from measurement noise or deliberate manipulation can severely degrade regression predictions. Ordinary cross-validation evaluates models only on clean data and can select procedures whose risk deteriorates sharply under perturbation. Yet despite extensive work on robust estimation and weighted cross-validation, model selection under covariate perturbations remains largely unexplored, because perturbations ...

---

### 28. Classical multidimensional scaling with noisy data

**Authors:** Yicheng Zeng, Archer Gong Zhang, Hengchao Chen, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26802v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26802v1)

**Summary:** Multidimensional scaling (MDS) is a technique that embeds data points into a lower-dimensional space while preserving pairwise distance patterns. This approach renders high-dimensional data relationships visually accessible, facilitating easier understanding and interpretation. This paper provides an overview of MDS methods for noisy data. First, we review the general formulation of classical MDS (CMDS) from an optimization perspective, together with several major extensions and statistical fram...

---

### 29. N-of-1 Surrogacy: Evaluating and Learning Surrogate Maps for Individual-level Treatment Decisions

**Authors:** Julia Kostin, Christina Heinze-Deml, Felix Schur, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26783v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26783v1)

**Summary:** The N-of-1 study design, i.e., experimentation on a single individual, is the gold standard for fully personalized treatment decisions. In practice, however, the primary outcome of interest can be too delayed or costly to measure, and is often observed only once, making an individual's counterfactual outcomes under different treatments unavailable. Treatment decisions must therefore rely on intermediate measurements, known as surrogate outcomes. Existing surrogate frameworks establish validity w...

---

### 30. An explicit multiscale metric for probability measures

**Authors:** Hugo Aimar, Luis Nowak, Diego Tomassi

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26728v1)

**Summary:** Transport distances can rank as nearly identical two probability measures that differ in fine-scale oscillation. We introduce a one-parameter family of metrics $d^α_{RG}$, $α\in(0,1)$, between probability measures, that reads the discrepancy $η=μ-ν$ scale by scale and is given by an explicit integral formula, requiring no optimization over couplings or over test functions. On $\mathbb{R}$ it is equivalent to the Besov $\dot{B}^{1-α}_{1,1}$ seminorm of the cumulative potential $F_η$, the primitiv...

---

### 31. Exact Learning of Time Series Graphs via Integer Programming

**Authors:** Søren Wengel Mogensen, Lucas Kook

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26653v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26653v1)

**Summary:** Graphs whose nodes are the components of a multivariate time series and whose edges encode conditional Granger causality summarize the dependence structure of a dynamical system on as many nodes as there are processes, regardless of the number of lags. Such graphs are directed mixed graphs (DMGs), whose bidirected edges represent latent processes, and their conditional Granger noncausalities are characterized by $μ$-separation. Existing constraint-based learning algorithms decide edges by indivi...

---

### 32. Fundamentals of Topological Deep Learning: Domains, Operators, and Architectures

**Authors:** Mustafa Hajij, Vincent P. Grande, Theodore Papamarkou, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26624v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26624v1)

**Summary:** Topological deep learning (TDL) is the mathematical and computational framework that studies representation learning on domains equipped with higher-order relational and topological structure. In this book, we establish its foundations as a learning model specified by three coupled mathematical components: the computational domain that encodes the entities and their multi-level relations, the signals (or cochains) defined as functions on the cells of that domain, and the operators or computation...

---

### 33. Alignment Modulo Prompt Baselines: Learning Best-of-$k$ Selection from One Reward Bit

**Authors:** Xiaoyu Li, Lanxin Zhao, Dai Shi, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26595v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26595v1)

**Summary:** Best-of-$k$ inference-time selection depends only on the relative quality of responses to the same prompt, making it invariant to arbitrary prompt-dependent additive score offsets. Yet practical post-training logs often contain just one response and one binary reward bit per prompt. Can such single-response feedback suffice to learn a selector without estimating prompt baselines or pass thresholds?   We show that it does whenever the alignment dimension $d = d_{\mathrm{ALN}}(\mathcal{R})$ of the...

---

### 34. Real-Time Adaptive Deep WiFi Receiver: Rapid Online Learning on SDRs

**Authors:** Nimrod Glazer, Gal Francis, Gur Masury, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26500v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26500v1)

**Summary:** Deep-learning-based receivers have emerged as a promising approach for coping with the increasing complexity of wireless communication systems. However, their practical deployment remains challenging due to the dynamic nature of wireless channels and the tight latency, computational, and energy constraints of communication hardware. While recent studies have proposed online learning mechanisms for adapting neural receivers to changing channel conditions, most approaches rely on iterative gradien...

---

### 35. Two-Time-Scale Weight Adaptation and Evolutionary Genome Search for Pareto Front Coverage

**Authors:** Rafael Athanasiades, Andrew B. Duncan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26415v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26415v1)

**Summary:** Many problems in science and engineering require minimising several conflicting objectives at once. Where gradients are available, as in multi-task learning, preference alignment and adjoint-based design, scalarisation reduces the vector problem to a family of weighted sub-problems that gradient methods can solve. The difficulty then moves to the weights: the distribution that spreads solutions evenly over the Pareto front is induced by a solution map that is non-injective and often discontinuou...

---

### 36. Looking One Row Ahead: Posterior Uncertainty within Tabular Foundation Models

**Authors:** Simon Strebl, Tim Jahn

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26375v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26375v1)

**Summary:** Martingale posteriors replace the prior and likelihood of Bayesian inference by a predictive rule that imputes the unobserved part of the population, and tabular foundation models (TFMs) are strong predictive rules for small tables. Predictive resampling with a TFM, however, needs one network call per imputed row and takes minutes per posterior. Yet the TFM already knows how uncertain it is. One only has to ask it the right way. We show that looking one row ahead suffices for the first two momen...

---

### 37. Online Maximization of Non-Decomposable Test and Population Utilities

**Authors:** Wojciech Kotłowski, Marek Wydmuch, Krzysztof Dembczyński

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26310v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26310v1)

**Summary:** We study sequential learning for classification metrics that are non-decomposable across instances and are general functions of the confusion matrix, such as the Jaccard index and the $F$-measure. The learner observes instances sequentially, makes irrevocable predictions, and is evaluated by the final empirical performance metric, leading to an online-regret objective. After observing the sequence, the learner also returns a classifier for future population use, leading to a population-regret ob...

---

### 38. SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual Learning

**Authors:** Junkang Liu, Fanhua Shang, Jin Liu, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26269v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26269v1)

**Summary:** Continual learning (CL) aims to adapt models to evolving tasks while preserving previously acquired knowledge. With the emergence of parameter-efficient fine-tuning (PEFT), Low-Rank Adaptation (LoRA) has become a promising approach for continual adaptation of large pretrained models. However, existing LoRA-based CL methods predominantly follow an isolation paradigm, where task updates are separated to reduce interference. In this work, we show that such an isolation strategy overlooks the functi...

---

### 39. The Geometric Origin of Grokking: Accelerating Generalization via Active Structural Reorganization

**Authors:** Kefei Tao, Zhang Zhang, Mingze Qi, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26251v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26251v1)

**Summary:** Grokking, the phenomenon where models suddenly generalize long after overfitting training data, remains a puzzling challenge in neural network dynamics. Through mechanistic analysis, we find that this transition is fundamentally driven by a structural reorganization of token representations, with the onset of grokking entailing a shift toward a well-defined geometry, and reveal the model's distinct understanding of data's dual characteristics. Building on these geometric insights, we propose R2G...

---

### 40. Multivariate ScoringBench: Benchmarking Multivariate Joint Distributional Regression

**Authors:** Jonas Landsgesell, Pascal Knoll, Tizian Wenzel, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.28489v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28489v1)

**Summary:** Tabular foundation models (TFMs) such as TabPFN and TabICL give strong univariate probabilistic predictions. Many applications, however, depend on the joint distribution of several targets: the risk that two rivers flood together, or that several assets lose value at once. Predicting each target separately ignores this dependence. Benchmarks that score each target with a univariate scoring rule, such as the continuous ranked probability score (CRPS), cannot detect it, because any forecast with c...

---

### 41. Noise Control in Conditional Diffusion Models: Theoretical Optimal Structure, Smoothed Schedules, and Experimental Validation

**Authors:** Junle He, Weiqi Tao, Fu Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26144v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26144v1)

**Summary:** This paper studies how the error induced by approximate conditional guidance propagates under noise scheduling in conditional diffusion models. Assuming an exact unconditional score, we upper-bound the relative-entropy error by a terminal-value ordinary differential equation (ODE) whose solution can be optimized. Pontryagin's maximum principle (PMP) then shows that, under a total noise budget and an amplitude constraint, normal minimizers of the simplified problem are bang-bang wherever the swit...

---

### 42. Sequential Admission and Predictive Participation of Symbolic Rules in Self-Evolving Agents under Delayed Feedback

**Authors:** Weiran Zhao, Ting Gao

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26143v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26143v1)

**Summary:** When a self-evolving forecasting agent proposes a new symbolic rule, the holding-period return labels required to validate it have not yet settled. When should the rule be formally admitted, and how much may it participate during probation? We propose Martingale-CEGAR, decoupling reversible probationary weight from formal structural commitment. Candidates accumulate evidence across interleaved substreams matching the minimum causal settlement lag, latch daily, and commit at five-day decision bou...

---

### 43. Multi-Dimensional Graph Fourier Transform on the Cartesian Product of Directed Graphs

**Authors:** Mukesh Chandra Karmi, Nabin Kumar Sahu

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26069v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26069v1)

**Summary:** This paper develops multidimensional Graph Fourier Transforms (GFTs) for signals defined on the cartesian product of directed graphs. Such signals arise in numerous real-world applications, including video data, sensor time series, traffic networks, recommendation systems, and climate data. Unlike conventional GFTs, which provide one-dimensional and sometimes multivalued spectral representations, the proposed transforms yield multidimensional frequency representations that capture directional fr...

---

### 44. Beyond Stability: Attention-to-MLP Interaction in Infinite-Depth Transformers

**Authors:** Zihan Yao, Ruoyu Wu, Tianxiang Gao

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26055v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26055v1)

**Summary:** Standard Transformer blocks pass the attention output to the MLP. However, we find that the depth scaling used to stabilize residual accumulation can make this interaction vanish as depth increases, even though the architecture remains computationally sequential. We study this effect under Depth-$μ$P and CompleteP residual scalings at initialization and during training (one gradient-descent update). By jointly controlling representation moments and weight-reuse responses, we identify sufficient ...

---

### 45. Best Arm Identification via Winner Probability

**Authors:** Le Yang, Yao Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25988v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25988v1)

**Summary:** We study fixed-confidence best-arm identification (BAI) in multi-armed bandits, where the best arm is the one most likely to yield the largest reward in a comparison with one draw per arm. Changing the distribution of an arm that rarely wins can reverse the ranking of the leading arms. We derive a lower bound on the expected sample size for this task and use the associated information rate to design Track-and-Stop-P for reward distributions in regular exponential families with compact parameter ...

---

### 46. Noise Warm-up and Confidence Calibration in Residual Networks

**Authors:** Yuzhong Cheng

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25978v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25978v1)

**Summary:** Noise warm-up can improve calibration after supervised training, yet directly rescaling the initial output head can yield a larger gain. We study finite residual networks trained by population gradient flow, first on noise with uniform class targets and then on the task. Under local smoothness, we expand the expected calibration error in the scale of a bounded, centered, row-exchangeable random head with isotropic second moment. At second order, head contraction and representation displacement c...

---

### 47. Neyman-Orthogonal Kernel Tests for Equality of Regression Functions with Implications for Causal Inference

**Authors:** Ao Sun, Paromita Dubey

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25940v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25940v1)

**Summary:** We study testing equality of regression functions across two populations with different covariate distributions, where the regression functions are estimated by flexible machine learning. We construct pseudo-residuals by multiplying residuals from the pooled outcome and population-indicator regressions. Under strict overlap, their conditional mean identifies the regression contrast, while Neyman orthogonality removes first-order population bias from nuisance estimation. We embed this conditional...

---

### 48. Near-Optimal Regret in U-Calibration for Every Proper Loss

**Authors:** Rafael Frongillo, Haipeng Luo, Nishant A. Mehta, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25866v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25866v1)

**Summary:** U-calibration studies online forecasting algorithms whose predictions can be consumed by any unknown downstream agent, guaranteeing sublinear regret simultaneously for all proper loss functions. While initial U-calibration algorithms achieve $O(\sqrt T)$ regret (after $T$ rounds) for every bounded proper loss, which is worst-case optimal for the class, recent work developed new algorithms which also simultaneously adapt to easy losses, giving the optimal $O(\log T)$ regret for smooth losses such...

---

### 49. Shared Representation Learning for Contrastive and Ranking Objectives: Population Targets and Minimax-Optimal Transfer

**Authors:** Ryumei Nakada, Tianxi Cai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25860v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25860v1)

**Summary:** Contrastive learning has been successful in learning representations by comparing positive and negative samples. In many applications, positive samples also exhibit an order of relevance, which motivates contrastive learning methods that incorporate ranking information. However, ranking information may be available for only a small fraction of the training data, raising the complementary question of whether and how contrastive learning on the remaining data can improve ranking performance. In th...

---

### 50. Avoiding Repeated Optimization in Conformal Inventory Planning

**Authors:** Jize Li, Yihua Xu, Jiani He, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25839v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25839v1)

**Summary:** Selecting an asymmetric conformal interval for inventory planning can be computationally redundant: a finite calibration pool maps many nominal tail allocations to the same residual ranks, interval paths, and ultimately controller inputs. We formalize when that redundancy can be reused without changing the original finite-grid selection. Endpoint groups candidates after their interval paths are constructed, whereas Rank-first groups complete residual-rank paths before constructing representative...

---

