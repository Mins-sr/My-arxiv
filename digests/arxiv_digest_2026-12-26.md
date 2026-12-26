# arXiv Daily Digest - 2026-12-26

Total papers: 350

---

## cs.AI

**50 papers**

### 1. WorldShop: Training-Free Scene Editing for Interactive World Models

**Authors:** Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41455v1)

**Summary:** Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world...

---

### 2. WAM Beats VLA on Most Tasks in a Controlled Comparison

**Authors:** Ying Wu, Boxuan Dong, Heshuai Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41454v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41454v1)

**Summary:** Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA a...

---

### 3. Strongly Language-Centric Causal World Models

**Authors:** Shengqu Cai, Jiuhai Chen, Zhiyang Xu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41447v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41447v1)

**Summary:** World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language integration, how closely the language model and video generator work together. Arguing that language is ...

---

### 4. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

**Authors:** Zhexuan Xu, Yuchen Yan, Zuojun Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41437v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41437v1)

**Summary:** Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone ...

---

### 5. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure

**Authors:** Guanlin Mo, Kangke Cheng, Hu Ding

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41435v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41435v1)

**Summary:** Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a multi-agent system for sustained research. Ramulus keeps each line of research in a ...

---

### 6. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

**Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41432v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41432v1)

**Summary:** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, tr...

---

### 7. MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution

**Authors:** Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41428v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41428v1)

**Summary:** Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves competing objectives, such as maximizing task accuracy while minimizing inference cost. We propose Multi-Objective GEPA (MO-GEPA), which extends GEPA's Pareto-based optimization with Pareto-aware candid...

---

### 8. At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases

**Authors:** Mika Littor, Aakanksha Naik, Eric Horvitz, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41423v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41423v1)

**Summary:** Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and aut...

---

### 9. Finite Groups have no Nontrivial Periodic Automorphism Towers

**Authors:** Hazel Mak

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41408v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41408v1)

**Summary:** We show that, up to isomorphism, the automorphism tower $\mathrm{Aut}^n(G)$ of a finite group $G$ cannot be periodic unless it is constant. This answers a question of Simon Thomas in the negative. In other words, if the $n$-fold iterated automorphism group $\mathrm{Aut}^n(G)$ is isomorphic to $G$ for some $n\ge 1$, then already $\mathrm{Aut}(G)\cong G$. The core of the proof is a pair of inequalities for finite $p$-groups that may be of separate interest. First, the elementary abelian rank never...

---

### 10. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

**Authors:** Mehmet Iscan

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41406v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41406v1)

**Summary:** Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it ...

---

### 11. Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses

**Authors:** Muchan Deng, Xiaoyu Zhang, Shuai Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41397v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41397v1)

**Summary:** A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together ...

---

### 12. Waterproof River: An AI Tutor for Waterproof

**Authors:** Dick Arends, Pim Otte, Mikołaj Pujanek, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41392v1)

**Summary:** We introduce Waterproof River: An LLM-based tutor that augments the educational software Waterproof. In Waterproof, students can write proofs in controlled natural language. Waterproof River gives additional support with writing proofs in this form. We give an overview of its features, such as helping with syntax, asking for a hint, translating a free-form natural language proof to Waterproof syntax, and asking questions on the lecture notes. We present its implementation and discuss how such a ...

---

### 13. CoreCalc: A Core Sequent Calculus Tool

**Authors:** Jørgen Villadsen

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41391v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41391v1)

**Summary:** We present a tool for teaching classical propositional logic using the sequent calculus. The tool is a concise formalization in the Isabelle proof assistant. The formalization shows that the proof system is sound and complete. The tool has been used for several years as a gentle introduction to propositional logic and automated reasoning in courses for computer science students.

---

### 14. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

**Authors:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41368v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41368v1)

**Summary:** Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - ...

---

### 15. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support

**Authors:** Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41344v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41344v1)

**Summary:** Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to unders...

---

### 16. CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps

**Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41338v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41338v1)

**Summary:** Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the ...

---

### 17. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

**Authors:** Xinyuan Xie, Zheng Yu, Ruijie Zhang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41334v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41334v1)

**Summary:** Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework for diagnosing and mitigating numerical discrepancies across inference, supervised ...

---

### 18. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

**Authors:** Yuchi Wang, Xinyu Fang, Rongyao Fang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41332v1)

**Summary:** Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD ...

---

### 19. A Progressively Compensated Linear Indexer for Sparse Attention

**Authors:** Gramsci Li, Heng Xu, Lele Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41318v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41318v1)

**Summary:** A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set. We exploit this difference in the Progressively Compensated Linear Indexer (PCLI). A linear scan uses activation rates from completed query blocks. The variant PCLI$^\dagger$ restores nonlinear responses on successively smaller pools, prioritizing heads whose residuals varied most across keys in the preceding block. On 24 held-out LongBench v2 contexts with GLM-5.3...

---

### 20. When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State

**Authors:** Muralidhar Kurni, Ramesh Krishnamaneni

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41317v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41317v1)

**Summary:** An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable ALLOW and DENY decisions under a flexibility floor; this objective is distinct from action continuation. For independent policy modules with tree-shaped task interactions, adaptive channel-factored inference (ACFI) compu...

---

### 21. Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers

**Authors:** Hossein Sholehrasa, Xuan Xu, Shahzad Raza, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41316v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41316v1)

**Summary:** The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed approximately 20.7 million FAERS reports using a Parquet-DuckDB architecture. Stage 1...

---

### 22. Fisher-Informed Neural Operators for PDE-Constrained Inversion

**Authors:** Jeongjin Park, Grant Bruer, Huseyin Tuna Erdinc, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41307v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41307v1)

**Summary:** Scientific inverse problems often require repeated evaluations of high-dimensional PDE forward models, motivating neural surrogates as efficient alternatives to accurate numerical solvers. However, even when a surrogate closely approximates a numerical solver in $L^2$, using it as the forward model can yield highly inaccurate parameter estimates. Here, we study gradient-based minimization of observation error for parameter inversion and propose training neural surrogates using the leading eigenv...

---

### 23. MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions

**Authors:** Kefei Yan, Ziyi Yang, Hanlong Liu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41301v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41301v1)

**Summary:** Can an agent solve the same logic puzzle from a floor plan and from a written description of it? MurdokuBench pairs these views on 1,000 puzzles and includes 60 larger text puzzles. Agents can inspect and edit the board and run code. They must place every person correctly and identify the culprit. Three models solved 98.1-98.7% of the paired puzzles in a text interface and 47.3-71.0% in a screenshot interface. On 160 medium and hard puzzles, adding an accurate description to the first screenshot...

---

### 24. Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning

**Authors:** Jiaqi Wen, Xi Chen, Laixi Shi, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41298v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41298v1)

**Summary:** Distributionally robust offline RL addresses the challenge of distribution shift of deployment environment by optimizing policies against an uncertainty set of environment dynamics. The uncertainty-set design is critical: it should capture diverse distribution shifts for robustness while excluding unrealistic shifts that lead to overly pessimistic policies. Existing methods often assume rectangular uncertainty, which can combine locally worst-case transitions that cannot coexist in a single envi...

---

### 25. A Polynomial-Time Proportional and Committee-Monotone Rule for Ranked Ballots with Ties and General Constraints

**Authors:** Stanisław Kaźmierowski, Grzegorz Kwacz, Georgios Papasotiropoulos, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41297v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41297v1)

**Summary:** We study proportionality in elections where voters submit rankings over candidates, possibly with ties, and the selected set of candidates must satisfy given feasibility constraints. These constraints specify which sets are valid outcomes. They can impose lower and upper bounds on the number of candidates selected from different categories, or prevent or require the joint selection of particular candidates. The framework also captures participatory budgeting with separate funding pools and many ...

---

### 26. Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents

**Authors:** Suyang Xi, Songtao Hu, Shansong Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41292v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41292v1)

**Summary:** Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether the editing procedure has improved or patches have merely accumulated. Here we present ClinEvolve, in which a sandboxed meta-agent repairs executable clinical decision programs from observed failures and rewrites its own r...

---

### 27. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

**Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41291v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41291v1)

**Summary:** Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We introduce 3DGameAgentBench, a benchmark that follows 65 browser-based 3D games through 529 user requests. For each saved build, the request history determines which behaviors to test and what each tes...

---

### 28. HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models

**Authors:** Xuerui Qiu, FangZhi Zhong, Shaowei Gu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41283v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41283v1)

**Summary:** While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient attention must combine global context compression with exact token-level retrieval. Our ...

---

### 29. RL4BEM: a Reinforcement Learning Framework for Building Energy Management

**Authors:** Tiziano Tezze, Alessandro Farinelli, Alberto Castellini

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41278v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41278v1)

**Summary:** Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial uncertainty. Reinforcement Learning (RL) can address this challenge by learning adaptive control policies that respond to changing operating conditions while improving occupant comfort and reducing energy and maintenance co...

---

### 30. Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It

**Authors:** Aymen Fakhreddine

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41276v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41276v1)

**Summary:** We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall averages over violation type...

---

### 31. Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

**Authors:** Jiho Choi, Vijay Kumar BG, Sparsh Garg, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41273v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41273v1)

**Summary:** Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving veri...

---

### 32. SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model

**Authors:** Yuqi Chen, Sixuan Li, Qinglin He, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41259v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41259v1)

**Summary:** Must a large language model (LLM) reason about every individual to simulate a society accurately? We find that learning to predict individual actions can improve collective forecasts, yet accurate social simulation does not require reasoning about every individual. We introduce SocietyFold, which preserves individual interactions while adapting the scale of prediction. We train a unified social world model using Cross-Scale Social Reasoning (CSSR), a bottom-up approach that aggregates individual...

---

### 33. Dual-Contrastive Sparse Autoencoders Reveal Features of Musical Interpretation

**Authors:** Jan Chen, Manuel Cherep, Pattie Maes, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41246v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41246v1)

**Summary:** For decades, philosophers and musicologists have debated which features of a performance are constitutive of the work and which express how it is being interpreted. Computational evidence has been hard to assemble: audio embedding models conflate work identity with performance style, and existing interpretability tools for music generators recover flat dictionaries that mix the two. We address this gap with the dual-contrastive sparse autoencoder (DC-SAE), a two-branch sparse autoencoder that us...

---

### 34. Reversing the Matthew Split in KV Retention

**Authors:** GuoLi Wu, Zeyi Wen

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41245v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41245v1)

**Summary:** KV pairs are evicted once the cache exceeds its budget--a common practice in long-context serving. Existing compression methods default to greedy eviction on a single metric (e.g., accumulated attention). We observe that this greedy rule produces a bipolar "Matthew split" quality distribution: some retain or even surpass the uncompressed baseline, while others degrade significantly, so some answers markedly worsen. Motivated by this observation, we develop a training-free re-ranking post-process...

---

### 35. DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization

**Authors:** Zhexuan Gu, Zonglin Yang, Guan Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41241v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41241v1)

**Summary:** Post-training quantization (PTQ) substantially reduces the deployment costs of large language models (LLMs), yet preserving model quality remains challenging at extremely low bit widths. In this paper, we propose DuetQ, an efficient optimization framework that jointly optimizes the codebooks and assignments for PTQ. The key idea is to decouple continuous layer-wise reconstruction loss from discrete quantization by an equivalent reformulation. Importantly, the resulting quantization subproblems a...

---

### 36. Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following Under Code-Switching

**Authors:** Ramnath Kumar, Cho-Jui Hsieh

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41238v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41238v1)

**Summary:** Models that follow instructions in English often fail when a bilingual user mixes the same request with another language. A single score hides why. We present CS-IF, a benchmark of 5,977 conversations over ten language pairs, in which every code-switched (CS) conversation has an English twin with the same task and the same code-checked constraints. All 13 models we evaluate do worse under CS, by 24 to 56 percentage points. We split this loss into drift, replying in the wrong language, and parsin...

---

### 37. Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites

**Authors:** Jie Ying

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41229v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41229v1)

**Summary:** LLMs increasingly help both write and review scientific papers. This overlap raises a fairness question: do LLM reviewers favor LLM-rewritten manuscripts over human-written versions of the same work? Such a preference could disadvantage authors who do not use LLMs, even when the science is unchanged. A deeper concern is whether the response persists when a rewrite goes beyond the source evidence. We introduce AIRBench, a matched benchmark built from 117 accepted papers whose arXiv sources predat...

---

### 38. Parrot: Pareto-Guided Search for Compositional Perturbation Testing of Deep Learning Systems

**Authors:** Arooj Arif, Tobias Hartung, Elena Botoeva, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41227v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41227v1)

**Summary:** Deep learning models remain vulnerable to input perturbations, particularly when multiple corruptions co-occur. Compositional robustness testing poses two challenges: the combinatorial growth of the perturbation space and identifying configurations that expose model weaknesses without severely distorting the inputs. We present Parrot, a Pareto-guided framework for configuration-level compositional robustness testing. Parrot formulates testing as bi-objective optimisation, jointly maximising perf...

---

### 39. MIF-Diag: LLM-based metric-log fusion for metrics-insufficient fault diagnosis in big-data platforms

**Authors:** Xuewei Chen, Gou Tan, Pengfei Chen

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41219v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41219v1)

**Summary:** Fault diagnosis is important for timely recovery in big-data platforms. Existing multimodal methods combine metrics and logs for fault diagnosis. However, metrics collected within a monitoring window can provide limited information for distinguishing fault types. Existing studies mainly examine the effect of removing metrics and provide limited evidence about fault diagnosis under this condition. We define such cases as metrics-insufficient faults (MIFs) and construct HadoopMIF to evaluate fault...

---

### 40. AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

**Authors:** Haoyin Fan, Yifan Zhang, Xu Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41209v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41209v1)

**Summary:** Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations. Th...

---

### 41. Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints

**Authors:** Udvas Das, Achraf Azize, Debabrota Basu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41198v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41198v1)

**Summary:** In sequential decision-making tasks, such as adaptive clinical trials, we aim to identify a reward-maximising policy over possible decisions while abiding by safety and resource constraints, which might not be known a priori. We study these problems in terms of identifying a safe and optimal policy with a fixed confidence level in the multi-armed bandit setting, where pulling each arm yields correlated, noisy reward and cost signals. First, we characterise the statistical instability of exactly ...

---

### 42. When Should Robot-Use Agents Forget?

**Authors:** Yi Zhang, Linseng Zhang, Xiqiao Xiong, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41181v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41181v1)

**Summary:** Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution. Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a grasp holds or slips. On a balanced mix of physics-driven slips and intact holds for our primary robot-us...

---

### 43. Exploring Argumentative Knowledge in LLMs through Large-Scale Materialization

**Authors:** Martin Diller, Sarah Alice Gaggl, Yujia Hu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41160v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41160v1)

**Summary:** Large language models (LLMs) owe much of their success to internalized knowledge whose nature and scope remain poorly understood. This holds in particular for substantive argumentative knowledge - knowledge of arguments and counterarguments on controversial topics. Understanding the extent and quality of this knowledge is of particular interest as LLMs are increasingly used for argumentative tasks and for generating arguments in downstream applications, and as argumentation has also been propose...

---

### 44. Spatial World Model: Spatially Structured Latent Dynamics and Planning

**Authors:** Chi-Yao Huang, Xiangrui Liu, Sangmin Jung, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41156v1)

**Summary:** Latent world models have emerged as a compelling approach to learning environment dynamics through reward-free representation learning. However, their latent dynamics often remain entangled and geometrically unstructured, limiting their interpretability and utility for downstream planning. In this paper, we introduce Spatial World Model (SWM), a framework for learning spatially structured latent dynamics. SWM structures the latent space through two complementary geometric properties: orthogonali...

---

### 45. Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models

**Authors:** Mengqi Li, Xiao Li

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41143v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41143v1)

**Summary:** A looped Transformer reuses its layers across $R$ passes per token, writing new keys and values (KV) each pass. As each pass reads earlier KV and forwards its hidden state, even a discarded pass reshapes later writes, coupling how well a policy reads a cache with the cache it builds. Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 when each buil...

---

### 46. Deslopper

**Authors:** Siva Rajesh Kasa, Santhosh Kumar Kasa, Owais Makroo

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41139v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41139v1)

**Summary:** It has been widely observed that LLM-generated text, even when semantically equivalent to human writing, often exhibits an uncanny divergence from it. Such generated text could lead to a cognitive overload for an unfamiliar cold reader to decipher and appreciate the meaning (if any) in the generated text. Practitioners use the term \textit{\textbf{slop}} to loosely describe this distinct quality of AI-generated prose. While there are several commercial tools claiming to detect AI slop, given the...

---

### 47. Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation

**Authors:** Fengshi Zhang, Cong Xu, Xiyan Ding, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41137v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41137v1)

**Summary:** Semantic IDs (SIDs) allow generative recommenders to share information across items. With only a few tokens per item, each token should capture information that the others miss. Residual quantization can assign multiple tokens to similar attributes, while separate codebooks at successive levels limit token reuse across positions. We propose LARS-NTB, a framework that separates token selection from token ordering. Our tokenizer, LARS, represents each item embedding as a sparse linear combination ...

---

### 48. Post-hoc Pareto selection of trees for fairness-aware random forests

**Authors:** Guilherme Dean Pelegrina, Edward Abel, Sajid Siraj

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41119v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41119v1)

**Summary:** Random forests support decisions about people, where accuracy must be balanced against fairness between groups. The right fairness measure, and how much accuracy to give up, often become clear only after seeing the options, but most fairness methods fix these choices in advance and give one model for each choice. FairFront treats the trees of a trained forest as candidate models: it scores each tree on accuracy and on a group fairness measure chosen by the decision maker, sorts the trees into Pa...

---

### 49. DiffraCSP: Asynchronous Dual-Stream Flows for Crystal Generation and Diffraction Inversion

**Authors:** Hanyu Gao, Bin Cao, Chenlin Chai, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41067v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41067v1)

**Summary:** De novo crystal generation asks which structures could form, yet materials discovery often demands knowing which structure actually formed. We present DiffraCSP, a continuous-flow framework that unifies de novo generation with diffraction-based structure determination. Its dual-stream Transformer reconstructs 3D crystal structures directly from full 1D powder X-ray diffraction (PXRD) profiles and compositional constraints, without prior indexing or space-group assignment. On PXRD-Bench profiles ...

---

### 50. Turning Sampling Uncertainty into Risk Guarantees for MLLM-Based Video Temporal Grounding

**Authors:** Ao Li, Yongxin Ge, Huijun Liu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41065v1)

**Summary:** Multimodal large language models are now the prevailing approach to video temporal grounding, verbalizing the timestamps of a queried moment in a textual response. Such a response is equally fluent whether its timestamps are accurate or erroneous, providing no calibrated indication of how reliable the estimate is. In this paper, we formalize reliable temporal grounding as a risk control problem and turn the point estimate into an interval with a bound on the risk of missing the event. Making suc...

---

## cs.CL

**50 papers**

### 1. RSIBench: Can AI Agents Improve Their Own Harnesses?

**Authors:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41450v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41450v1)

**Summary:** Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness changes help? To answer these questions, we introduce RSIBench, a benchmark that tests...

---

### 2. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

**Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41432v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41432v1)

**Summary:** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, tr...

---

### 3. Auditing LLM-as-a-Judge Biases in Decision Models

**Authors:** Wanqiong Deng, Zixiang Xu, Yue Zhao

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41429v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41429v1)

**Summary:** Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it changes the outcome. Generative LLM judges favor an answer for its position, a majority, an authority, or self-authorship; decision models are trained from such LLMs, their backbones. Do they carry these biases, and how does training change them? We audit 20 decision models for seven biases, comparing ...

---

### 4. At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases

**Authors:** Mika Littor, Aakanksha Naik, Eric Horvitz, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41423v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41423v1)

**Summary:** Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and aut...

---

### 5. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

**Authors:** Mehmet Iscan

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41406v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41406v1)

**Summary:** Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it ...

---

### 6. Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses

**Authors:** Muchan Deng, Xiaoyu Zhang, Shuai Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41397v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41397v1)

**Summary:** A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together ...

---

### 7. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support

**Authors:** Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41344v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41344v1)

**Summary:** Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to unders...

---

### 8. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

**Authors:** Yuchi Wang, Xinyu Fang, Rongyao Fang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41332v1)

**Summary:** Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD ...

---

### 9. eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals

**Authors:** Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41323v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41323v1)

**Summary:** While clinical notes serve as a backbone for several research fields, access to large-scale real-world clinical text remains limited by privacy, governance, and data-quality challenges. We present eCREAM-medCorpus-v1.1, a large-scale dataset of de-identified emergency department clinical notes collected from five Italia hospitals, composed by 9.3 million free-text clinical notes and 293.6 million words. The resource is released1 under a Creative Common Attribution licence (CC-BY 4.0), and it is ...

---

### 10. Patch-Conditioned Regression Recovery from Partial Success in Coding Agents

**Authors:** Lang Hong Nguyet Anh, Ho Viet Duc Luong

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41320v1)

**Summary:** Autonomous coding agents are typically evaluated by whether they ultimately produce a patch that resolves a software issue. Yet an agent may reach an intermediate state that is neither a complete failure nor a correct solution: its edit can fix the requested behavior while introducing regressions in functionality that previously worked. We study recovery from such states through Patch-Conditioned Regression Recovery (PCRR), where an agent must repair the introduced regression without undoing the...

---

### 11. MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions

**Authors:** Kefei Yan, Ziyi Yang, Hanlong Liu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41301v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41301v1)

**Summary:** Can an agent solve the same logic puzzle from a floor plan and from a written description of it? MurdokuBench pairs these views on 1,000 puzzles and includes 60 larger text puzzles. Agents can inspect and edit the board and run code. They must place every person correctly and identify the culprit. Three models solved 98.1-98.7% of the paired puzzles in a text interface and 47.3-71.0% in a screenshot interface. On 160 medium and hard puzzles, adding an accurate description to the first screenshot...

---

### 12. SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model

**Authors:** Yuqi Chen, Sixuan Li, Qinglin He, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41259v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41259v1)

**Summary:** Must a large language model (LLM) reason about every individual to simulate a society accurately? We find that learning to predict individual actions can improve collective forecasts, yet accurate social simulation does not require reasoning about every individual. We introduce SocietyFold, which preserves individual interactions while adapting the scale of prediction. We train a unified social world model using Cross-Scale Social Reasoning (CSSR), a bottom-up approach that aggregates individual...

---

### 13. Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following Under Code-Switching

**Authors:** Ramnath Kumar, Cho-Jui Hsieh

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41238v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41238v1)

**Summary:** Models that follow instructions in English often fail when a bilingual user mixes the same request with another language. A single score hides why. We present CS-IF, a benchmark of 5,977 conversations over ten language pairs, in which every code-switched (CS) conversation has an English twin with the same task and the same code-checked constraints. All 13 models we evaluate do worse under CS, by 24 to 56 percentage points. We split this loss into drift, replying in the wrong language, and parsin...

---

### 14. Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites

**Authors:** Jie Ying

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41229v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41229v1)

**Summary:** LLMs increasingly help both write and review scientific papers. This overlap raises a fairness question: do LLM reviewers favor LLM-rewritten manuscripts over human-written versions of the same work? Such a preference could disadvantage authors who do not use LLMs, even when the science is unchanged. A deeper concern is whether the response persists when a rewrite goes beyond the source evidence. We introduce AIRBench, a matched benchmark built from 117 accepted papers whose arXiv sources predat...

---

### 15. Who Promised What? Role Binding in Three-Bit Messages

**Authors:** Zhiyang Niu, Shirong Cai, Weinan Zhang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41211v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41211v1)

**Summary:** A summary can identify who confirmed a booking while leaving the reader unable to tell whether anyone declined. We study a writer that summarizes three suppliers' replies before seeing the reader's question. One supplier confirms, one makes a conditional offer and one declines. We change one reply so that a role repeats. In 176 of 180 simulated bookings, a learned three-bit code correctly identifies who holds the remaining role both before and after the change. The writer detects repetition with...

---

### 16. Evolving Agent Expertise from Conversational Feedback

**Authors:** Changyue Wang, Runzhong Qiao, Qingyao Ai, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41207v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41207v1)

**Summary:** Deployed Large Language Model (LLM) agents accumulate extensive interaction logs in which user feedback implicitly signals where and how the model should improve. Learning from such feedback is difficult because the signal is both weak and mixed. It is weak because it arrives as free-form text with no success oracle, and because each remark covers only a fragment of what a task requires, so a reusable lesson emerges only after many remarks are aggregated. It is mixed because a single remark may ...

---

### 17. Right Rows, Wrong Rule? Testing Text-to-SQL Filters by Recombining Observed Values

**Authors:** Zhiyang Niu, Shirong Cai, Weinan Zhang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41206v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41206v1)

**Summary:** A text-to-SQL system can omit a condition from a question and still select exactly the right rows. Detecting the omission requires a record that violates just that condition. We study how a benchmark designer can supply such evidence before seeing any predictions. We form test rows by recombining values observed in each column. For filters that conjoin column intervals, we derive the minimum number of extra rows needed to certify agreement with a reference filter on all recombinations. If any co...

---

### 18. Silicon Politics: Predicting the Referendum Votes of Swiss Parliamentarians and Voters from Their Posts

**Authors:** Raymond Duch, Laurenz Guenther, Raymond Low

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41197v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41197v1)

**Summary:** Whether politicians share the views of the people they represent is a founding question of the study of representation, but politicians and voters are rarely measured on the same scale. We build a digital twin of each politician and voter (a language model conditioned on their public posts) and measure their policy positions with one instrument, checking the measurements against recorded behaviour on identical choices. Swiss referendums make this possible: members of parliament cast recorded vot...

---

### 19. GeoMo: Geometry Is Enough for Camera-Motion Recognition

**Authors:** Zeteng Lin, Xihui Wu, Mengyuan Ding

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41154v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41154v1)

**Summary:** Camera motion was first recognised by measuring it, with structure from motion and SLAM. On CameraBench the best of these, MegaSaM, reaches only 58.2 mAP. The field then moved to vision-language models (VLMs) fine-tuned on camera-motion questions. Since then, feed-forward 3D models have learned to recover depth and camera pose from ordinary video. Recent benchmarks also provide fine-grained labelled clips to train on. The VLMs use these tools only indirectly. They can still confuse motions disti...

---

### 20. Deslopper

**Authors:** Siva Rajesh Kasa, Santhosh Kumar Kasa, Owais Makroo

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41139v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41139v1)

**Summary:** It has been widely observed that LLM-generated text, even when semantically equivalent to human writing, often exhibits an uncanny divergence from it. Such generated text could lead to a cognitive overload for an unfamiliar cold reader to decipher and appreciate the meaning (if any) in the generated text. Practitioners use the term \textit{\textbf{slop}} to loosely describe this distinct quality of AI-generated prose. While there are several commercial tools claiming to detect AI slop, given the...

---

### 21. Role-aware clinical question answering using Large Language Models in Intensive Care: Dataset Development and Experimental Evaluation

**Authors:** Shweta Dayal, Ahmad Aghaebrahimian

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41123v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41123v1)

**Summary:** Background. Existing clinical question answering (QA) systems generally provide answers without considering the professional role of the user. In an intensive care unit (ICU), physicians, nurses, and medical students have different responsibilities. Therefore, the same clinical question may require a different answer for each role. Existing clinical QA datasets lack parallel role-specific answers, and previous studies using role prompting have reported mixed results. Methods. Questions were gene...

---

### 22. Do Critical Questions Improve Argument Evaluation? An Experimental Study

**Authors:** Blanca Calvo Figueras, Ramon Ruiz-Dolz, Clara Seyfried, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41090v1)

**Summary:** Artificial Intelligence (AI) systems increasingly support cognitive tasks, raising the challenge of designing systems that augment rather than replace human reasoning. We investigate this challenge by drawing on critical questions (CQs): cognitive tools from argumentation theory that support human reasoners by identifying potential weaknesses in arguments. Rather than producing judgments on users' behalf, our approach supports reflective reasoning by suggesting CQs while leaving the evaluation i...

---

### 23. Clarification Timing under a Fixed Search Budget

**Authors:** Zhimei Chen, Mu Chen

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41080v1)

**Summary:** Top-leading solutions for deep search let an agent issue many searches on behalf of a user and return a grounded answer, and increasingly let it ask a clarifying question when a request admits several readings. The agent must then decide when to ask: before the first search, or after a round of exploration, on the presumption that what it finds will make the question better informed. Whether this presumption holds matters, because searches and user turns are both metered, and exploration draws o...

---

### 24. FactorLLM1.0 Technical Report

**Authors:** Yuehan Jin, Ziyang Xu, Kaiqi Zhong, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41077v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41077v1)

**Summary:** We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt Qwen3.8-27B. To evaluate both factor-mining knowledge and the quality of generate...

---

### 25. Decomposing the Residue of Deletion Requests in Agent Memory

**Authors:** Zhimei Chen, Mu Chen

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41075v1)

**Summary:** Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains. Recent audits show that it often can, both from items derived from the deleted entry and from retained entries that support the same fact. Whether this residue calls fo...

---

### 26. Auditing the Evaluation of Sign Language Production with Known-Content Controls

**Authors:** Anton Pelykh, Ozge Mercanoglu Sincan, Richard Bowden

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41070v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41070v1)

**Summary:** Sign language is a dense temporal signal which carries meaning through the coordinated movement of hands, face and body. This makes the performance of sign language production (SLP) models difficult to evaluate. In the literature, it is typically measured in two ways: a distance between the generated motion and a reference sequence, and the ability of a sign language translation model to recover the intended sentence from the generated motion, known as back-translation. Both numbers are reported...

---

### 27. Nesterov Policy Optimization

**Authors:** Yuzhong Zhao, Lingjie Jiang, Yilin Jia, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41057v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41057v1)

**Summary:** Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In this regime, widely used algorithms such as GRPO and Score Centering variants suffe...

---

### 28. DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing

**Authors:** Deyu Kong, Ping Yu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41054v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41054v1)

**Summary:** Reasoning language models often continue thinking after their answers have stabilized, yet convergence does not guarantee correctness, and generating trial answers to check whether to stop adds decoding overhead and complicates state restoration in hybrid recurrent architectures. We present \textbf{DualGate}, an adaptive early-stopping framework that separates redundancy detection from correctness prediction through selective key-value (KV) cache probing. The first gate monitors representation d...

---

### 29. Is Explicit Phonetic Knowledge Worth It for Whisper? Cue Weighting and Knowledge Injection for the Korean Lenis-Aspirated-Fortis Contrast

**Authors:** Joon Park, Geonhwi Hwang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41034v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41034v1)

**Summary:** Large speech recognizers are trained without explicit phonetic knowledge. We test whether such knowledge adds to what Whisper has learned from data, using the Korean lenis-aspirated-fortis contrast in read speech. In Seoul Korean, the lenis-aspirated distinction is shifting from voice onset time (VOT), the cue that separates stop categories in many languages, to the fundamental frequency (F0) of the following vowel. Confusions within this series made up at most 1.01% of Whisper's character error...

---

### 30. EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?

**Authors:** Xiangjin Hu, Shaoxiong Yang, Yibo Fan, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41016v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41016v1)

**Summary:** Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn benchmark that supports fair, turn-by-turn comparisons of deep research agents' ability to adapt to evolving user requirements across 4 scenarios motivated by real-world research needs. Building on DRACO tasks and their ...

---

### 31. Creating Music as a Go Player: a Process Reward Model of Music Generation

**Authors:** Ziya Zhou, Hongrui Wang, Haotian Zhou, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41009v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41009v1)

**Summary:** Evaluating and aligning music generation systems remains challenged by the gap between static, outcome-level labels and the intrinsically dynamic, process-dependent nature of musical quality. Existing post-training methods rely primarily on coarse global rewards, restricting fine-grained policy optimization and leaving models incapable of localized error correction. Inspired by value function temporal difference (TD) learning in computer Go (e.g., AlphaGo)--where dense intermediate values are de...

---

### 32. OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL

**Authors:** Hongyi Fu, Bin Wen, Kai Cheng, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40984v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40984v1)

**Summary:** Building a unified critic for omni-modal video generation (multi-shot clips synthesized from text, reference images, reference videos, and audio) faces a dual non-stationarity: evolving diffusion generators shift defect modes, while downstream applications change evaluation rules. Prompt-driven workflows stay bounded by frozen multimodal LLM (MLLM) perception and bloat into scaffolds. Per-criterion reward models incur steep labeling costs and turn obsolete as label systems change. We present One...

---

### 33. SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models

**Authors:** Apurba Prasad Padhy, Fernando Camacho, Saibal Mukhopadhyay

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40980v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40980v1)

**Summary:** State-space language models replace a growing KV cache with a fixed-size recurrent state, but this state can still become a substantial inference cost at scale. Recent state-pruning methods show that the recurrent state dimension can be reduced considerably while retaining useful model quality, making state pruning a direct lever for reducing inference cost. We study an orthogonal question: once a pruning mask and state budget are fixed, can the surviving states be re-optimized to im- prove accu...

---

### 34. BenBiasEval: A Multi-Task Benchmark for Evaluating Social Bias in Language Models in Bengali

**Authors:** Ajwad Abrar, Md Kamrul Hasan, Hasan Mahmud

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40974v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40974v1)

**Summary:** We present BenBiasEval, a culturally grounded multi-task benchmark for social bias in Bengali language models. It comprises 12,000 prompts across four tasks: 9,000 natively authored Bengali question-answering prompts spanning 15 socially salient categories, and 3,000 English-to-Bengali translation prompts that probe honorific allocation, a bias channel English benchmarks have no equivalent for because Bengali marks deference obligatorily. We evaluate sixteen models and four prompt-based mitigati...

---

### 35. Omega Tide on Tranquillitatis II: Digit Recall Across 4,096 Tokens with 512 Bytes of State

**Authors:** Yide Lin, WhiteMoonsoil Omega-Lab Research Team

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40952v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40952v1)

**Summary:** We evaluate Omega Tide, a model built on Tranquillitatis II, on language prediction and delayed recall. Tide scored 2.2381 bits per byte on a shared panel of 192 documents and 2.3745 on a fresh sample of the same size. With 512 bytes of persistent state per language stream, it recovered the correct digit in 120 of 120 trials after a gap of 4,096 tokens. A separate bilingual test yielded 121 correct pairs in 128 histories. On LAMBADA, Tide completed only 27 of 3,849 targets without supplied candi...

---

### 36. Proxy-Robust Training-free Detection of LLM-Generated Text via Calibrated Neuron-Level Evidence

**Authors:** Jinghao An, Yihuai Xu, Yongwei Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40944v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40944v1)

**Summary:** Reliable detection of LLM-generated text is increasingly important for mitigating misinformation, academic misconduct, and other integrity risks. In black-box settings, training-free detectors typically adopt an accessible LLM as a proxy to score a text with its probability sequence or representations derived from the proxy. However, probability-based evidence can vary sharply with selected proxy LLMs, while existing representation-based methods aggregate entire hidden layers and thereby entangl...

---

### 37. Improving DiskANN Search Throughput with Residual Quantization, Query-Dependent Entry Points, and Block Reuse

**Authors:** Denis Zubarev, Dmitry Devyatkin, Sergey Volkov, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40938v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40938v1)

**Summary:** DiskANN enables approximate nearest neighbor search on datasets that exceed main memory capacity by storing the search graph on disk. We present a set of complementary extensions to DiskANN to improve search throughput, with a focus on offline batch processing. We combine residual quantization, which improves candidate distance estimates without increasing the per-vector code size, with query-dependent entry points that allow search to bypass the initial traversal from a medoid. We also implemen...

---

### 38. SherryOmni: How Far Can One GPU Take You? Parameter-Efficient Adaptation of Qwen4 for Spoken Dialogue

**Authors:** José Carlos García Ortega, Marta Barea-Sepúlveda

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40932v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40932v1)

**Summary:** Can a model answer spoken reasoning questions yet misunderstand "What is your name?" We adapted 14.95 million speech interface parameters on one RTX PRO 6000 Blackwell GPU, keeping a previously adapted Qwen4-35B-A3B frozen. SherryOmni 1.0 processes continuous speech without an intermediate transcript and voices only the visible answer. The BF16, FP8 and NVFP4 builds share the final acoustic checkpoint, transfer210 at step 1,000. At low reasoning effort the first BF16 run answered 938/1,000 BBH, ...

---

### 39. Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents

**Authors:** Yannick Limmer

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40924v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40924v1)

**Summary:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking. Yet a correct guess earns as much as a decision based on evidence, and rare denials give the agent few opportunities...

---

### 40. How Many Bits Does Intelligence Need? A Three-Term First-Principles Law Connecting Bit-Plane Arithmetic, Fisher Water-Filling, and Decision Flips

**Authors:** Keyao Zhang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40897v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40897v1)

**Summary:** Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% per-sample decision flips even when |Delta Acc| < 1 pp. We decouple computation drift from representation loss via associative fixed-point integer accumulation (Q32, KL_compute = 0) over columnar, hole-free Radix-16 INT4 bit-planes, deriving a closed-form Three-Term Master Law for the minimum average ...

---

### 41. Predicting Chain-of-Thought Correctness from Trajectory Geometry

**Authors:** Arjun Balaji

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40886v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40886v1)

**Summary:** We ask whether the geometry of a chain-of-thought (CoT) trace, meaning how it moves through semantic space beyond its raw length, predicts whether its final answer is correct, and whether that prediction is useful in practice. Across 2,800 traces from five language models on FOLIO, GSM8K, and PrOntoQA, we extract interpretable trajectory features (transition energy, path entropy, semantic drift, loopiness, discourse-graph spectra, and direction-sensitive drift) and predict per-trace correctness....

---

### 42. TailNLG: A Multilingual Benchmark Addressing Verbalization of Long-Tail Entities

**Authors:** Lia Draetta, Michael Oliverio, Virginia Ramón-Ferrer, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40836v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40836v1)

**Summary:** Automatic verbalization of structured knowledge is a key task for making knowledge graphs accessible to non-expert users and supporting Retrieval-Augmented Generation systems. Although recent advances in Data-to-Text generation have improved multilingual coverage, little attention has been paid to potential biases in the verbalization of rare entities, frequently known as long-tail entities. In this work, we present the first systematic study of long-tail entities in Data-to-Text generation. We ...

---

### 43. Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs

**Authors:** Guilong Li, Qionghua Liao, Yihong Tang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40806v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40806v1)

**Summary:** Even with recent advances in reasoning capabilities, large language models (LLMs) often exhibit greedy behavior when faced with the exploration$\unicode{x2013}$exploitation (EE) dilemma, prematurely committing to the option with the highest estimated value despite substantial remaining uncertainty. To investigate the underlying mechanisms, we adapt a computational model to quantify LLM choice behavior across three bandit settings with human reference. Across ten LLMs, we find that markedly great...

---

### 44. Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices

**Authors:** Sneha Deshmukh

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40754v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40754v1)

**Summary:** Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting. Advice on how to split this compute comes from cost models built for large-batch serving, where reading the model weights is shared across many requests. Kinetics, a recent scaling law of this kind, notes that its conclusions may not hold for local use, where weight reads can dominate. We test this on Apple Silicon laptops. Across 11 configur...

---

### 45. Ideomimicry: Language Models Adopt the Political Stance of What They Read and Whom They Talk To

**Authors:** Adib Sakhawat, Syed Rifat Raiyan

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40735v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40735v1)

**Summary:** Questionnaire audits assume that a language model's context-free answers reflect its own political views, whereas deployed models respond after processing retrieved text, user cues, and ongoing dialogue. We fix one questionnaire of 82 Voting Advice Application statements (48 unique) that place a model on the Chapel Hill Expert Survey (CHES) map of European parties, varying only the context around each question. Across 24 models (half of them decision models returning answer probabilities), conte...

---

### 46. Does Sparse Attention Fail the Heads That Copy?

**Authors:** Rivujit Das, Srirupa Datta

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40731v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40731v1)

**Summary:** Sparse attention makes long inputs cheaper by letting each token read only a small number of earlier tokens. DeepSeek Sparse Attention (DSA), used in recent large open models, chooses these tokens with a small network, the indexer, trained to mimic the model's full attention. All attention heads in a layer then read the same chosen tokens. However, a few heads do specialised jobs, such as induction heads, which copy a pattern seen earlier in the text. Tokens chosen to suit all heads together can...

---

### 47. Beyond Ranking: How Score Spacing Shapes Visual Token Pruning

**Authors:** Wujie Sun, Can Wang, Defang Chen

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40712v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40712v1)

**Summary:** Visual token pruning increasingly balances query relevance against visual diversity. We show that changing only the spacing between relevance scores can alter which tokens are retained and even reverse which selection rule performs better, despite leaving the ranking unchanged. We analyze two representative selection rules, determinantal point processes (DPP) and maximal marginal relevance (MMR). DPP relies on score ratios while MMR relies on score differences, so a rank-preserving transformatio...

---

### 48. Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked

**Authors:** Yu Wang, Xiaofei Zhou, Han Yan, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40708v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40708v1)

**Summary:** Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate these questions, we introduce the Fail or Foul Benchmark (FoFBench). We construct 720 task instances from 15 base tasks by varying failure conditions, pressure settings, server visibility, and access restrictions. Our e...

---

### 49. BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests

**Authors:** Yixuan Tang, Yi Yang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40707v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40707v1)

**Summary:** Evaluating AI agents requires testing how they act in real environments, which are costly to build and verify by hand. Existing automated methods either generate static question--answer sets or rely on agents to design and check tasks from scratch, which often yields unreliable tests. We introduce BenchSage, an autonomous pipeline that turns a plain-language request into a verified agent benchmark. BenchSage distills 1167 existing benchmark papers and repositories across 15 domains into 269 reus...

---

### 50. Do LLMs Transfer Structural Knowledge? Probing Structural Inference as a Cognitive Capability in LLMs

**Authors:** Minsung Hwang, Heehyeon Kim, Kyeongryul Lee, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40670v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40670v1)

**Summary:** Structural knowledge refers to relational patterns that capture an underlying organization beyond the specific entities and contexts in which those relations occur. While recent studies have examined cognitive biases and reasoning behaviors in large language models (LLMs), whether LLMs can infer such structures from natural language and transfer them across contexts remains unclear. We introduce INSTILL, a framework for INvestigating the STructural Inference in LLMs through tasks that require tr...

---

## cs.CV

**50 papers**

### 1. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

**Authors:** Shengqiong Wu, Michael Ying Yang, Long Chen, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41457v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41457v1)

**Summary:** Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. This survey exami...

---

### 2. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

**Authors:** Yiran Guan, Cheng Wang, Yuhan Liu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41456v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41456v1)

**Summary:** Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction. In a single causal pass over the incoming video, predicti...

---

### 3. WorldShop: Training-Free Scene Editing for Interactive World Models

**Authors:** Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41455v1)

**Summary:** Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world...

---

### 4. WAM Beats VLA on Most Tasks in a Controlled Comparison

**Authors:** Ying Wu, Boxuan Dong, Heshuai Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41454v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41454v1)

**Summary:** Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA a...

---

### 5. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning

**Authors:** You Qin, Bobo Li, Roger Zimmermann, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41453v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41453v1)

**Summary:** Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames. We present StreamFork, a dual-system framework for parallel streaming video reasoning. A lightweight monitor scores each decision without decoding and calls a frozen responder only when needed. Eac...

---

### 6. RGBX-SR: RGB-Guided Intrinsic Super-Resolution

**Authors:** George Z. Wei, Michael Fischer, Krishna Kumar Singh, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41449v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41449v1)

**Summary:** Intrinsic properties such as depth, surface normals, albedo, and irradiance support a range of vision and graphics tasks, yet existing prediction models often produce low-resolution outputs. We address the problem of upsampling and restoring low-resolution intrinsic maps using high-resolution RGB images as guidance. A key challenge is that boundaries in RGB images do not necessarily correspond to those in intrinsic maps, as different intrinsic properties exhibit distinct geometric, material, and...

---

### 7. Strongly Language-Centric Causal World Models

**Authors:** Shengqu Cai, Jiuhai Chen, Zhiyang Xu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41447v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41447v1)

**Summary:** World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language integration, how closely the language model and video generator work together. Arguing that language is ...

---

### 8. PixRenderer: VAE-Free Streaming Generative Reference Rendering

**Authors:** Guian Fang, Dongyue Lu, Shengju Qian, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41443v1)

**Summary:** Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with the colours of the reference, and takes longer to decode a chunk than few-step denoising takes to g...

---

### 9. Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?

**Authors:** Wei Cao, Hao Zhang, Jiapeng Tang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41441v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41441v1)

**Summary:** Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has a domain gap, multi-camera capture covers only recorded views, and most internet videos come from a...

---

### 10. Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots

**Authors:** Jonguk Cheon, Jeonghwa Heo, Seokjin Park, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41439v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41439v1)

**Summary:** Robots that repeatedly operate in one place should become seasoned, learning how users' activities change object arrangements. Studying this ability requires long histories linking object states to the activities behind their changes. We introduce Seasoned Place, a real-world benchmark spanning two rooms, 180 chronologically ordered sessions, and 362 object instances. It provides RGB-D, LiDAR, and IMU observations, persistent instance identities, per-session 6DoF poses and complete meshes, and e...

---

### 11. VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?

**Authors:** Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41416v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41416v1)

**Summary:** Video generation and editing models now take text, reference images, and source videos as input, yet benchmarks still judge each output in isolation. Many instructions instead define a relation: a no-op should change nothing, a repeated edit should add nothing, an undo should restore the start, and edits to different objects should commute. We introduce VideoGEAR, which tests six algebraic laws (Identity, Idempotence, Inverse, Commutativity, Non-commutativity, and Last-write-wins) across six tas...

---

### 12. GeoPlan: Geometric Foundation Model as a Planner

**Authors:** Zanming Huang, Zixun Huang, Cho-Ying Wu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41410v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41410v1)

**Summary:** We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-pose prediction capabilities, GeoPlan generates future trajectories without an additional planning head. Specifically, we introduce learnable prompts as placeholders for future image frames, enabling the GFM to predict the corresponding camera poses, which form a planned trajectory after scale recover...

---

### 13. DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos

**Authors:** Shengrong Gu, Peiyan Guan, Yequan Bie, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41409v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41409v1)

**Summary:** Video character replacement swaps people in a source video for reference identities while preserving motion, lighting, bystanders, and lip sync. Existing methods typically operate on short clips of 5-10 s and struggle to scale due to costly bidirectional attention, scarce paired long-video training data, and exposure bias in autoregressive generation. To address these challenges, we present DaCapo, an end-to-end, mask-free, and pose-free framework built around sparse anchoring and streaming synt...

---

### 14. Discriminative Flow Matching: A Teacher-Guided Feature Regularize

**Authors:** Om Govind Jha, Manoj Bamniya, Ayon Borthakur

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41405v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41405v1)

**Summary:** We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation. A conditional vector field is trained along linear interpolations between the two representations, while a sample-dependent scalar gate scales the predicted residual ...

---

### 15. Every Sign Counts: Human-in-the-Loop Mining for Sign Spotting in News Videos

**Authors:** Sumit Chaturvedi, Suvrat Chaturvedi, Julie Dorsey

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41394v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41394v1)

**Summary:** Progress in sign language translation has been driven by large corpora of subtitled continuous signing, most prominently for British Sign Language (BSL), where sign-spotting has further turned subtitles into sign-level annotations. Such co-articulated annotations, needed to train large-vocabulary sign recognition and shown to improve translation, do not exist for Indian Sign Language (ISL). We build the first, mining a subtitled news channel over several rounds. In each round, a backbone, initia...

---

### 16. Disease Foundation

**Authors:** Pedro R. A. S. Bassi, Szymon Płotka, Wenxuan Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41372v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41372v1)

**Summary:** Vision-language models (VLMs) for medical imaging are predominantly trained to match images with radiology reports using contrastive learning. However, this objective encourages coarse image-text alignment, while diseases may occupy only a few voxels in a 3D CT scan and a few words in a report. As a result, VLMs often miss diseases. We argue that medical foundation models should instead learn fine-grained disease detection and localization, two core tasks of clinical imaging. We introduce Diseas...

---

### 17. Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation

**Authors:** Gilhan Park, Tae-Young Kim, SuBeen Lee, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41358v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41358v1)

**Summary:** 3D scene segmentation aims to assign consistent instance labels to each element of a 3D representation, enabling applications like scene editing. Recent approaches built on 3D Gaussian Splatting (3DGS) achieve this by augmenting each Gaussian with a learnable feature vector. Since obtaining consistent instance annotations across multiple views is costly, these approaches commonly rely on 2D pseudo-labels from zero-shot tracking models to supervise Gaussian features and lift 2D instance identitie...

---

### 18. Allo3DLM: Video-Free Motion Captioning in the Context of Environment

**Authors:** Dominik Hollidt, Christian Holz

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41351v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41351v1)

**Summary:** Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes. Recognizing what a user is doing requires understanding their motion in relation to the environment to distinguish, for example, raising an arm from opening a cabinet. We introduce the task of environment-aware motion captioning using motion data situated in a pre-scanned, static 3D environment, without egocentric video at inference time. Our method Allo3...

---

### 19. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

**Authors:** Yuchi Wang, Xinyu Fang, Rongyao Fang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41332v1)

**Summary:** Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD ...

---

### 20. PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies

**Authors:** Dhrubo Saha, Chuanxia Zheng

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41311v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41311v1)

**Summary:** Neural simulators have emerged as a promising direction for physical AI, but existing approaches typically predict the motion of dense surface points autoregressively. In this paper, we introduce PHYSCAST: a simple, flexible, and general framework for accurate and efficient neural simulation of rigid bodies. To enforce rigidity, PHYSCAST directly predicts the SE(3) motion of each object, so that all of its surface points move together as a coherent whole. We also predict all future frames simult...

---

### 21. MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions

**Authors:** Kefei Yan, Ziyi Yang, Hanlong Liu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41301v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41301v1)

**Summary:** Can an agent solve the same logic puzzle from a floor plan and from a written description of it? MurdokuBench pairs these views on 1,000 puzzles and includes 60 larger text puzzles. Agents can inspect and edit the board and run code. They must place every person correctly and identify the culprit. Three models solved 98.1-98.7% of the paired puzzles in a text interface and 47.3-71.0% in a screenshot interface. On 160 medium and hard puzzles, adding an accurate description to the first screenshot...

---

### 22. WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity

**Authors:** Man Jiang, Zhenshan Tan, Jialin Guan, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41293v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41293v1)

**Summary:** Executable 3D worlds provide a controllable interface for video synthesis, with scene programs specifying geometry, motion, and camera trajectories. Translating these specifications into realistic videos requires preserving fine input structures and maintaining previously generated appearance across scene revisits. We present WorldGPT, a geometry-grounded video synthesis framework, together with a dataset suite for learning and evaluating both capabilities. The suite contains over 24K examples s...

---

### 23. AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion

**Authors:** Junbo Niu, Zhongyue Shi, Pengyiang Liu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41284v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41284v1)

**Summary:** Sparse attention reduces diffusion latency in long-sequence generation, but existing methods often cannot achieve very high sparsity at practical video sequence lengths, while their computational cost still scales quadratically. Some approaches further reduce computation by restricting attention to local windows, but the resulting artificial boundaries introduce visible grid-like artifacts and substantially degrade generation quality under resolution extrapolation. In this paper, we present AXEL...

---

### 24. Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

**Authors:** Jiho Choi, Vijay Kumar BG, Sparsh Garg, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41273v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41273v1)

**Summary:** Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving veri...

---

### 25. Mixture of Earths: A Layer-Selection Framework for Fusing Geospatial Foundation Models

**Authors:** Georgios Athanasiou, Carmen Oliver Huidobro, Christian Lange, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41252v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41252v1)

**Summary:** Geospatial foundation models (GFMs) capture different aspects of Earth observation data, yet fusing them is fragile: a poorly chosen strategy can perform worse than a single model. We treat every layer of every frozen GFM as one pool of candidate members and propose Mixture of Earths (MoEarths), a framework in which the downstream task decides which members to fuse and how many, by ranking members with the task's labels and choosing their number on validation. We compare its task-driven instance...

---

### 26. PointCRO: Class-Competition Relative Optimization for Point Cloud Segmentation

**Authors:** Xinxing Yu, Tianshun Han, Yuzhong Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41213v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41213v1)

**Summary:** Current regularization methods for point cloud segmentation typically rely on surrogate objectives defined over feature geometry or output distributions. Our diagnostics show that improvements in these objectives do not consistently translate into higher segmentation accuracy, motivating explicit modeling of point-wise class competition. We observe that many prediction errors arise from imbalanced competition among the ground-truth class, the most competitive incorrect class (TopWrong), and the ...

---

### 27. AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

**Authors:** Haoyin Fan, Yifan Zhang, Xu Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41209v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41209v1)

**Summary:** Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations. Th...

---

### 28. EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries for Collaborative Video Diffusion

**Authors:** Hengyi Zhang, Jiayu Chen, Minyu Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41193v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41193v1)

**Summary:** Diffusion Transformers (DiTs) achieve strong video generation quality but incur substantial inference costs due to repeated processing of dense spatiotemporal tokens. Existing large--small model collaboration methods reduce this cost by assigning different denoising stages to models of different capacities, while still treating the entire video uniformly at each step. We observe that the capability difference between large and small DiTs is highly non-uniform not only along the denoising traject...

---

### 29. One-shot contact-rich manipulation via keypoint-anchored retargeting

**Authors:** Xinjian Deng, Jianhua Liu, Haozhe Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41192v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41192v1)

**Summary:** Retargeting a demonstrated manipulation skill to a new scene requires millimeter-level precision even though the object's appearance, scale and pose have all changed - the situation of one-shot robot programming on short-batch lines, where a fixture is rebuilt every few days and no data budget exists to retrain a policy. We present a retargeting method that consumes one demonstration and trains nothing. It separates what is visually ambiguous from what is computable: a vision-language model answ...

---

### 30. Acquisition-Physics-Defined Joint-Embedding Multi-View Learning for 3D Computed Tomography

**Authors:** Fabian Drexel, Maren Frederike Stumpf, Xiufeng Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41174v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41174v1)

**Summary:** Many clinical questions in 3D computed tomography (CT) concern focal findings in a single organ, so the token representations of an encoder matter as much as scan-level summaries. Standard self-supervised CT encoder objectives focus on training token-level representations by predicting masked content from surrounding context. Because surrounding context cannot reliably predict focal findings, these objectives provide little token-level training signal for them. We introduce CT-JEM, a joint-embed...

---

### 31. $S^2$-POEM: Spiking Sparse Networks with Polarity-Encoded Motion Learning for Event-Based Small Object Detection

**Authors:** Rongsheng Xie, Shiman He, Shun Zhao, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41171v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41171v1)

**Summary:** Event-based small object detection (EVSOD) is crucial for scenarios involving high-speed motion and complex backgrounds, such as anti-UAV applications. Since small objects lack appearance cues, existing methods formulate detection as spatiotemporal segmentation. However, they treat polarity merely as a binary input, overlooking the motion cues it encodes. To address this limitation, we propose $S^2$-POEM, a novel spiking sparse convolutional framework for EVSOD. At its core is a POlarity-Encoded...

---

### 32. GeoMo: Geometry Is Enough for Camera-Motion Recognition

**Authors:** Zeteng Lin, Xihui Wu, Mengyuan Ding

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41154v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41154v1)

**Summary:** Camera motion was first recognised by measuring it, with structure from motion and SLAM. On CameraBench the best of these, MegaSaM, reaches only 58.2 mAP. The field then moved to vision-language models (VLMs) fine-tuned on camera-motion questions. Since then, feed-forward 3D models have learned to recover depth and camera pose from ordinary video. Recent benchmarks also provide fine-grained labelled clips to train on. The VLMs use these tools only indirectly. They can still confuse motions disti...

---

### 33. ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution

**Authors:** Alessio Spagnoletti, Yanhao Li, Pablo Arias, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41152v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41152v1)

**Summary:** Videos recorded at a low frame rate with long exposures are often motion-blurred, temporally aliased and of poor spatial resolution. Recovering a sharp video from such observations is severely ill-posed: it requires jointly deblurring and super-resolving them to a higher frame rate and pixel resolution. We propose ARTIST, the first one-step generative model for joint motion deblurring and space-time video super-resolution. We first analyze the temporal problem with variational models. Total-vari...

---

### 34. H&E Meets IHC: A Registered Breast Cancer Dataset and Correspondence-Guided Multi-Stain Learning

**Authors:** Mehran Hosseinzadeh, Hannes Armbruster, Johanna Kübler, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41145v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41145v1)

**Summary:** In routine breast cancer diagnostics, pathologists assess a tumor not only on the hematoxylin and eosin (H&E) slide but also on immunohistochemistry (IHC) stains. These include Ki-67, a marker measuring proliferation, and p53, a surrogate marker for TP53 mutational status, which is under evaluation as a potentially impactful diagnostic factor. Yet, most deep learning models predict slide-level outcomes from H&E alone, even when IHC slides were part of their pretraining, partly because no public ...

---

### 35. Contextualized Hypotheses for Real-Time Online Video Anomaly Detection

**Authors:** Riccardo Benevelli, Benedetta Liberatori, Alberto Ancilotto, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41140v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41140v1)

**Summary:** Video Anomaly Detection (VAD) in streaming settings must identify rare, open-ended, and scene-dependent events while operating online and at frame rate. Training-based VAD methods assume fixed distributions and predefined anomaly categories, limiting generalization to unseen events. In contrast, training-free approaches based on Multimodal Large Language Models (MLLMs) are more flexible but often rely on global temporal context or lack real-time throughput. We propose CHAD (Contextualized Hypoth...

---

### 36. C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting

**Authors:** Jiazhen Dong, Lei Liu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41138v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41138v1)

**Summary:** Recent feed-forward 3D Gaussian Splatting (3DGS) compression methods achieve substantial rate-distortion gains over directly compressing large sets of unordered Gaussian primitives by coding multi-view intermediate features. However, these view-wise latent streams are still entropy-coded independently, underexploiting cross-view redundancy and its strong dependence on inter-view geometry. To address this, we introduce C$^3$Splat, a Causal Cross-view Compression framework for feed-forward 3DGS, i...

---

### 37. FORA: Allocating Gaussians Across Time for Feed-Forward Driving Scene Reconstruction

**Authors:** Jiacheng Zuo, Xiaoyun Dong, Jianping Wang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41130v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41130v1)

**Summary:** A driving camera may observe the same stretch of road in every frame but glimpse a vehicle boundary only briefly. Assigning one Gaussian to each image pixel ties the representation to how often a surface is seen. We introduce FORA, which shares a foreground Gaussian budget across a video window. A preview localizes errors in the source images. Depth-consistent reprojection estimates how much evidence other frames provide for each location. A joint ranking then selects extra primitives at diminis...

---

### 38. Physics-Guided Parameter-Efficient Visible-to-Infrared Image Translation with Dual Inference Calibration

**Authors:** Jingqi Hou, Yongjian Deng

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41124v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41124v1)

**Summary:** Adapting a large RGB-to-infrared generator to multiple domains can duplicate model weights, while differences in image brightness can obscure errors in scene structure. We introduce PGC-IR, a physics-guided controller for infrared translation. A frozen thermal decomposition network (NTeV) supervises a ControlNet-XS branch on a shared, frozen SDXL backbone. Each domain adds 20.18M trainable parameters and 77.3 MiB of weights. We select guidance on validation pairs, then fit an affine correction t...

---

### 39. World2Code: Rethinking the Role of Video Diffusion in Code World Models

**Authors:** Xuechen Wang, Yangguang Zhang, Yanming Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41084v1)

**Summary:** Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency. Code World Models (CWMs) address these challenges through executable code and explicit 3D proxies. However, their reliance on detailed geometric proxies makes complex dynamics costly to model and often reduces video models to passive renderers. We introduce World2Code, a framework that integrates coarse-conditioned or free...

---

### 40. SAR Pixel Transformation using Custom-Loss U-Net for Glacier Facies Segmentation

**Authors:** Bikash C. Mahato, Gulab Singh

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41081v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41081v1)

**Summary:** Glacier facies segmentation in Synthetic Aperture Radar (SAR) images is critical for monitoring glacier health in all-weather conditions and understanding their response to climate change. SAR image segmentation is difficult due to high levels of coherent speckle noise, large within-class and small between-class variance in backscattering from glacier facies. Though U-Net models have revolutionized image segmentation by automating feature extraction, its training still suffers from lack of massi...

---

### 41. Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

**Authors:** Ye Tian, Chao Tang, Qingyu Shi, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41068v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41068v1)

**Summary:** Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit whe...

---

### 42. Turning Sampling Uncertainty into Risk Guarantees for MLLM-Based Video Temporal Grounding

**Authors:** Ao Li, Yongxin Ge, Huijun Liu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41065v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41065v1)

**Summary:** Multimodal large language models are now the prevailing approach to video temporal grounding, verbalizing the timestamps of a queried moment in a textual response. Such a response is equally fluent whether its timestamps are accurate or erroneous, providing no calibrated indication of how reliable the estimate is. In this paper, we formalize reliable temporal grounding as a risk control problem and turn the point estimate into an interval with a bound on the risk of missing the event. Making suc...

---

### 43. Signal or Spurious? The Diagnostic Trade-off of Debiasing Medical Vision Foundation Models

**Authors:** Ritvij Sharma

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41059v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41059v1)

**Summary:** Removing age and sex from a medical foundation model's features is a standard fairness intervention, and the accuracy it costs is usually read as a fairness-accuracy trade-off. The cost has two explanations. The model may use age or sex as a shortcut, or the disease may change the image along the same directions as aging, as glaucoma and aging both change the optic disc. Only the second is a trade-off against biology. We give a test that separates them: it pairs diseased and healthy patients of ...

---

### 44. Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery

**Authors:** Artem Vrenev, Artem Malyshko, Anton Kanev

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41051v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41051v1)

**Summary:** Oil spill detection in synthetic aperture radar (SAR) imagery is hindered by a long-tailed class distribution and the systematic confusion of oil slicks with look-alike phenomena. Convolutional networks have limited receptive fields, whereas transformer- and state-space model (SSM)-based methods gain global context at the cost of large parameter budgets. We propose Mamba-oil, a hybrid network that augments a compact visual state-space (VSS) encoder with three priors: a local-variance input chann...

---

### 45. Manicraft: Agentic Manipulation of Articulated Objects

**Authors:** Fernando Julio Cendra, Shangzhe Wu, Gül Varol

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41040v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41040v1)

**Summary:** Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent methods constructing articulated 3D assets as executable programs that an agent iter...

---

### 46. Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees

**Authors:** Yahav Cohen, Tom Tirer

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41004v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41004v1)

**Summary:** Text-to-image (T2I) diffusion and flow models spend substantial computation completing generations that may subsequently be rejected based on their quality. Early quality prediction can reduce this waste, but prediction accuracy alone provides no statistical guarantees on the quality of the retained outputs. In this paper, we propose an approach for efficient filtering and seed selection with statistical guarantees. We learn to predict a final-image quality metric from an early estimate of the c...

---

### 47. EmoLoop: A Looped Vision-Language Model for Emotion Recognition and Understanding

**Authors:** Zijia Song, Zhengyi Ma, Yelin Wang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40991v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40991v1)

**Summary:** Emotion recognition and understanding require integrating expressions, behaviors, and scene context to interpret subtle, complex affective cues. However, existing emotion vision-language models (VLMs) are constrained by single-pass forward inference, limiting fine-grained perception and deep reasoning. We therefore propose EmoLoop, a looped VLM that expands representation and reasoning depth via parameter-shared internal iteration without adding backbone layer parameters. Based on inter-layer re...

---

### 48. Correcting Stochastic Sampling in Coupled Flow Matching

**Authors:** Yingzhen Zhang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40989v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40989v1)

**Summary:** Coupling noise and data can straighten flow matching paths, yet the same operation changes the drift required for stochastic sampling. For linear interpolation from Gaussian noise, we characterize exactly when the standard velocity-to-score conversion preserves the flow marginals. Any strict reduction in mean squared pairing cost relative to independence violates this criterion. We derive a training-free correction from scale-wise moments of the flow and introduce PAIRADD, which estimates the co...

---

### 49. DRAFT: Detail Representations as Flow-generated continuous Text-latents for Image Generation

**Authors:** Bingyin Mei, Alexander Ye, Aziel Huang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40975v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40975v1)

**Summary:** Prompt expansion for text-to-image generation typically decodes text first and re-encodes it for the image generator. We present DRAFT (Detail Representations As Flow-generated continuous Text-latents), which generates a detailed description $D$ directly in the continuous space of a frozen text encoder and feeds it alongside the prompt $P$ into a pixel-space image flow within one shared model, reading $D$ out as text only when needed. A single backbone with 956M trainable parameters performs con...

---

### 50. MoRA-World: A World Robots Can Practice In

**Authors:** Ye Fang, Shuai Yang, Xin Ma, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40964v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40964v1)

**Summary:** Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and initial images, a video model built on MiniMax H3 predicts how objects in the sc...

---

## cs.LG

**50 papers**

### 1. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

**Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41432v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41432v1)

**Summary:** Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, tr...

---

### 2. MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution

**Authors:** Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41428v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41428v1)

**Summary:** Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves competing objectives, such as maximizing task accuracy while minimizing inference cost. We propose Multi-Objective GEPA (MO-GEPA), which extends GEPA's Pareto-based optimization with Pareto-aware candid...

---

### 3. Learning to Trade Efficiently with Financial World Models

**Authors:** Humzah Merchant, Bradford Levy, Randall Balestriero

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41421v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41421v1)

**Summary:** Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into predicting market outcomes and optimizing a portfolio given that knowledge. Despite known downstream objectives and readily available supervision, the signal-to-noise ratio is exceptionally low. We derive an optimal compute allocation between task-agnostic predictive learning and task-specific policy le...

---

### 4. Optimal Last-Iterate Rates for Strongly Convex Stochastic Gradient Descent

**Authors:** Filippo de Feo

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41420v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41420v1)

**Summary:** We study the optimal anytime convergence rate of the last iterate of stochastic gradient descent for nonsmooth strongly convex functions with predetermined step sizes. We prove that the optimal dimension-free anytime rate is $(\log t)/t$ for both deterministic and stochastic subgradients.

---

### 5. Distance based feature selection for microRNA-cancer classification

**Authors:** Aljosa Marjanovic, Annika Betken, Catharina Gerarda Maria Groothuis-Oudshoorn, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41404v1)

**Summary:** MicroRNA (miRNA) expression profiles are of interest as potential cancer biomarkers, but the large number of measured miRNAs and the need to consider combinations of features make informative panel selection challenging. We develop a geometry-driven feature selection framework that can be used to find subsets of miRNAs with significant distributional differences between groups in case/control studies. The method maximizes separation in the original feature space by comparing within-class and bet...

---

### 6. Improved Analysis of Stein Variational Gradient Descent

**Authors:** Zijian Liu, Soumyadip Ghosh, Yingdong Lu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41400v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41400v1)

**Summary:** Stein Variational Gradient Descent (SVGD) is a particle-based variational inference method that transports a collection of particles toward a target distribution through deterministic interacting updates. Existing convergence analyses of SVGD can broadly be divided into two regimes: Mean-Field SVGD, which studies the population (infinite-particle) limit of the algorithm, and Finite-Particle SVGD, which directly analyzes the practical algorithm with finitely many interacting particles. Despite su...

---

### 7. CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps

**Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41338v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41338v1)

**Summary:** Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the ...

---

### 8. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

**Authors:** Xinyuan Xie, Zheng Yu, Ruijie Zhang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41334v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41334v1)

**Summary:** Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework for diagnosing and mitigating numerical discrepancies across inference, supervised ...

---

### 9. When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State

**Authors:** Muralidhar Kurni, Ramesh Krishnamaneni

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41317v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41317v1)

**Summary:** An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable ALLOW and DENY decisions under a flexibility floor; this objective is distinct from action continuation. For independent policy modules with tree-shaped task interactions, adaptive channel-factored inference (ACFI) compu...

---

### 10. cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration Spaces in Machine Learning

**Authors:** Federico Ruggeri

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41309v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41309v1)

**Summary:** A machine learning study compares many configurations of an experiment, and may build on the models and data loaders of other projects. In Python configuration libraries, however, a configuration typically describes a single run. An invalid combination of parameter values may thus be detected only after other runs have completed, and a study that reuses the configuration of another project has to select or declare its alternative values again. We present cinnamon, an open-source Python library t...

---

### 11. Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning

**Authors:** Jiaqi Wen, Xi Chen, Laixi Shi, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41298v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41298v1)

**Summary:** Distributionally robust offline RL addresses the challenge of distribution shift of deployment environment by optimizing policies against an uncertainty set of environment dynamics. The uncertainty-set design is critical: it should capture diverse distribution shifts for robustness while excluding unrealistic shifts that lead to overly pessimistic policies. Existing methods often assume rectangular uncertainty, which can combine locally worst-case transitions that cannot coexist in a single envi...

---

### 12. Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It

**Authors:** Aymen Fakhreddine

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41276v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41276v1)

**Summary:** We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the assumed deployment distribution, but overall recall averages over violation type...

---

### 13. Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs

**Authors:** Guilong Li, Qionghua Liao, Junlin He, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41272v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41272v1)

**Summary:** Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language Model (LLM)-augmente...

---

### 14. Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs

**Authors:** Recep Kerem Çelik, Can Göloğlu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41268v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41268v1)

**Summary:** Joint-embedding models such as LeJEPA train an encoder to map data to a standard Gaussian while giving augmented views the same embedding. If an invertible encoder met the Gaussian goal exactly, the volume change measured by its Jacobian would track data density. JEPA-SCORE exploits this link, using the Jacobian log-volume as a zero-shot density score, e.g. for out-of-distribution (OOD) detection. We show the score can rank inputs backwards even when embeddings look healthy. On FashionMNIST and ...

---

### 15. Bandwidth Overshoot in Quantum Feature Maps Under Distribution Shift

**Authors:** Akshay Bhagwan Sonawane, Sophie Choe, Lakshman Tamil

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41253v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41253v1)

**Summary:** Quantum feature-map bandwidth controls the geometry and sensitivity of quantum representations, yet it is typically selected using validation data from the source distribution. Whether this bandwidth remains suitable under distribution shift is less understood. We investigate this question using periodic ($R_Y$) and Gaussian radial basis function (RBF) fidelity kernels across three medical imaging distribution shifts and four same-source controls. All experiments used noiseless simulations, with...

---

### 16. Text-assisted conformal causal inference for randomized trials with missing outcomes

**Authors:** Liangbo Lyu, Tom Hongyi Liu, Fan Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41200v1)

**Summary:** Unstructured text is increasingly available in randomized trials but is rarely used in standard analyses, largely because it cannot be directly incorporated into conventional regression models. Motivated by the Brighten Study, which collected baseline text on study motivations, we develop a conformal causal inference framework that leverages text covariates to construct prediction intervals for individual treatment effects in randomized trials with missing outcomes. Text information is incorpora...

---

### 17. Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints

**Authors:** Udvas Das, Achraf Azize, Debabrota Basu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41198v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41198v1)

**Summary:** In sequential decision-making tasks, such as adaptive clinical trials, we aim to identify a reward-maximising policy over possible decisions while abiding by safety and resource constraints, which might not be known a priori. We study these problems in terms of identifying a safe and optimal policy with a fixed confidence level in the multi-armed bandit setting, where pulling each arm yields correlated, noisy reward and cost signals. First, we characterise the statistical instability of exactly ...

---

### 18. Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation

**Authors:** Guodong Zheng, Qiyang Zhou, Enneng Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41191v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41191v1)

**Summary:** In continual reinforcement learning (CRL), an agent's ability to learn new tasks can gradually decline as training progresses, a phenomenon known as loss of plasticity. Recent studies have explored orthogonal regularization to mitigate this decline. However, our analysis of several such methods reveals a trade-off between enforcing orthogonality in the weight matrices and adapting to new tasks. We also find that (1) regularization can preserve plasticity even when the target singular values come...

---

### 19. Expanders meet expressivity -- universal approximation and depth separation in sparse ReLU networks

**Authors:** Arindam Biswas, Pabitra Mitra, Biswajit Basu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41170v1)

**Summary:** How sparse can a subnetwork be while preserving universal approximation at the minimum width of a dense ReLU network? Expanders are natural candidates for designing such sparse architectures because they allow every input to reach every output in logarithmic depth, even at constant degree. We repeat a fixed pattern of allowed connections, or mask, across layers and choose weights and biases independently at each layer. An affine readout uses two prescribed neurons in the last hidden layer. For $...

---

### 20. SAT: A SOM-Attention Transformer for Topology-Preserving and Interpretable Student Orientation Prediction

**Authors:** Mohammed Amine El Mrabet, Morad Badrani, Hicham El Mrabet, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41157v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41157v1)

**Summary:** Accurate prediction of student academic orientations is key to effective academic advising and individualized academic counseling. This requires models that are not only highly predictive but also produce interpretable, population-level representations of student profiles. Kohonen Self Organizing Maps (SOMs) do preserve the topology of the data but are not trained end-to-end for the purpose of prediction. We present the SOM-Attention Transformer (SAT) which incorporates a differentiable Kohonen ...

---

### 21. Spatial World Model: Spatially Structured Latent Dynamics and Planning

**Authors:** Chi-Yao Huang, Xiangrui Liu, Sangmin Jung, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41156v1)

**Summary:** Latent world models have emerged as a compelling approach to learning environment dynamics through reward-free representation learning. However, their latent dynamics often remain entangled and geometrically unstructured, limiting their interpretability and utility for downstream planning. In this paper, we introduce Spatial World Model (SWM), a framework for learning spatially structured latent dynamics. SWM structures the latent space through two complementary geometric properties: orthogonali...

---

### 22. Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models

**Authors:** Mengqi Li, Xiao Li

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41143v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41143v1)

**Summary:** A looped Transformer reuses its layers across $R$ passes per token, writing new keys and values (KV) each pass. As each pass reads earlier KV and forwards its hidden state, even a discarded pass reshapes later writes, coupling how well a policy reads a cache with the cache it builds. Separating roles on frozen Ouro and ARLoop shows strong readers can be poor writers: on Ouro-1.4B (1,280 MMLU-Pro items), half-KV policy 1133 leads 1222 by 4.4 points on Ouro's cache yet trails by 8.0 when each buil...

---

### 23. Deslopper

**Authors:** Siva Rajesh Kasa, Santhosh Kumar Kasa, Owais Makroo

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41139v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41139v1)

**Summary:** It has been widely observed that LLM-generated text, even when semantically equivalent to human writing, often exhibits an uncanny divergence from it. Such generated text could lead to a cognitive overload for an unfamiliar cold reader to decipher and appreciate the meaning (if any) in the generated text. Practitioners use the term \textit{\textbf{slop}} to loosely describe this distinct quality of AI-generated prose. While there are several commercial tools claiming to detect AI slop, given the...

---

### 24. How Transformers Learn the Semantic Structure of Language: Compositionality and Invariants of Internal Representations

**Authors:** Hennadii Kutomanov

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41131v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41131v1)

**Summary:** We establish conditions under which a causal transformer, trained to predict the next token, reproduces in its computations the hierarchy of semantic operations of a language. The same semantic unit may enter into various patterns of higher order; in the network, this relation corresponds to the reuse of an intermediate result.   This correspondence is described by two homomorphisms: the first relates the construction of linguistic expressions to the formation of semantic units, and the second r...

---

### 25. Post-hoc Pareto selection of trees for fairness-aware random forests

**Authors:** Guilherme Dean Pelegrina, Edward Abel, Sajid Siraj

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41119v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41119v1)

**Summary:** Random forests support decisions about people, where accuracy must be balanced against fairness between groups. The right fairness measure, and how much accuracy to give up, often become clear only after seeing the options, but most fairness methods fix these choices in advance and give one model for each choice. FairFront treats the trees of a trained forest as candidate models: it scores each tree on accuracy and on a group fairness measure chosen by the decision maker, sorts the trees into Pa...

---

### 26. Cohomology-Aware Randomized Trial Spaces for Structure-Preserving PDE Approximation

**Authors:** Haixin Wang, Fei Wang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41104v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41104v1)

**Summary:** A trial space can satisfy a differential constraint and the prescribed boundary conditions exactly and still fail to approximate some admissible fields. Consider nested finite-dimensional admissible spaces $u_L+L_N$ with a common lift. Suppose the relative exact range $B$ is closed and the harmonic space $H$ is finite-dimensional. We prove that $\bigcup_N(u_L+L_N)$ is dense in the admissible class if and only if $\bigcup_N(L_N\cap B)$ is dense in $B$ and $P_HL_N=H$ for all sufficiently large $N$...

---

### 27. DAIMON: label-free transfer learning for interatomic potentials and electronic couplings across chemical spaces

**Authors:** Neel Misciasci, Lars van Dorf, Andreas Triantafyllopoulos, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41086v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41086v1)

**Summary:** Machine learning has driven much of the recent progress in materials science, from experimental characterization to in silico property prediction. A key limitation, however, is poor extrapolation beyond the training distribution. Most models are trained for a single task on a single dataset, while the few truly general models are highly complex and require vast training datasets. This strategy works for well-established materials but breaks down for novel ones, where data are scarce and behaviou...

---

### 28. Cross-conformal Gaussian process regression with locally adaptive prediction intervals for reliable data-driven electric motor design

**Authors:** Dimitrios Loukrezis

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41079v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41079v1)

**Summary:** Surrogate models replace expensive simulations in electric motor design, making their predictive uncertainty a reliability concern. This work combines Gaussian process (GP) regression with cross-conformal prediction based on the CV+ method, including its jackknife+ specialization, which guarantees distribution-free, finite-sample coverage while using all data for training and calibration. For locally adaptive intervals, nonconformity scores are normalized by either the GP predictive standard dev...

---

### 29. ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents

**Authors:** Bohao Liao, Boyu Deng, Qipeng Song, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41074v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41074v1)

**Summary:** Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions based on fixed action sequences also miss how agents respond to future observations. We introduce ForeGuard, a task-grounded framework for predi...

---

### 30. DiffraCSP: Asynchronous Dual-Stream Flows for Crystal Generation and Diffraction Inversion

**Authors:** Hanyu Gao, Bin Cao, Chenlin Chai, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41067v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41067v1)

**Summary:** De novo crystal generation asks which structures could form, yet materials discovery often demands knowing which structure actually formed. We present DiffraCSP, a continuous-flow framework that unifies de novo generation with diffraction-based structure determination. Its dual-stream Transformer reconstructs 3D crystal structures directly from full 1D powder X-ray diffraction (PXRD) profiles and compositional constraints, without prior indexing or space-group assignment. On PXRD-Bench profiles ...

---

### 31. Geometry-First Pretraining: Distilling Environment-Invariant Skeleton Structure into Lightweight Convolutional WiFi CSI Encoders for Cross-Environment Activity Recognition

**Authors:** Lei Wang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41064v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41064v1)

**Summary:** Cross-environment deployment is a central WiFi CSI bottleneck: on MMFi (27 categories, four environments), within-domain accuracy is 0.9386 while zero-shot leave-one-environment-out (LODO) collapses to 0.2471. A three-modality attribution localizes the failure to the CSI observation layer: action semantics are environment-invariant (skeleton 0.9973 LODO, mmWave 0.5185, CSI 0.2471), and two falsifications close the zero-label route. Our alternative is geometry-first pretraining: regress pelvis-re...

---

### 32. Finding a Population Having the Better Distribution: Theory and Sequential Search

**Authors:** Michael N. Katehakis, Sheldon M. Ross, Tianchi Zhao

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41060v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41060v1)

**Summary:** There are infinitely many populations, each either good with known observation density $f$ or bad with known density $g$. An unsampled population is good with prior probability $α$; sampled populations carry posterior probabilities updated by Bayes' rule. In the first problem, sampling continues until some posterior reaches a target threshold $δ$, minimizing the expected sample count. By introducing a discount factor and utilizing Gittins-index theory we show it is always optimal to sample a pop...

---

### 33. Nesterov Policy Optimization

**Authors:** Yuzhong Zhao, Lingjie Jiang, Yilin Jia, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41057v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41057v1)

**Summary:** Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In this regime, widely used algorithms such as GRPO and Score Centering variants suffe...

---

### 34. PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models

**Authors:** Lngel Kyo

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41052v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41052v1)

**Summary:** GPU-parallel controllers for contact-rich manipulation face three coupled failure modes. Planners exploit deterministic 4-bit quantization staircases to hallucinate reward. QP filters stall under divisions and warp divergence. Meanwhile, fixed-model barrier shields lock up when contact wrenches shift.   We present PhysBarrier-WM, a three-layer control and safety-shield architecture. Stateless subtractive antithetic dithering removes 4-bit bias without mutable RNG state. A division-free Primal-KK...

---

### 35. SDE Matching with Mixture Posteriors

**Authors:** Odysseas Boufalis, Grigory Bartosh, Christian A. Naesseth

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41039v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41039v1)

**Summary:** SDE Matching trains latent stochastic differential equations using samples from the posterior marginals, avoiding expensive simulation of posterior trajectories. A single Gaussian at each time can be restrictive when the observations admit several latent explanations or leave open how the state evolves between sparse measurements. We extend SDE Matching to Gaussian mixtures and retain simulation-free training by averaging the component drifts using their responsibilities at the current state. Ex...

---

### 36. Human vs. AI: Do Automated Audio Aesthetic Scores By Meta Audiobox Overlap with Human Perceived Music Complexity? A Study of Popular Drum Patterns

**Authors:** Jakub F. Juranek

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41032v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41032v1)

**Summary:** Aesthetic judgment of music is increasingly subjected to automated assessment. An important question is whether current models reflect the perceptual dimensions underlying human judgments. We examine the four Music Aesthetic Scores (AES) produced by Meta's Audiobox Aesthetics model using 40 popular-music drum patterns from the Lucerne Drum Patterns (LDP) set, comparing model outputs with complexity judgments collected from 220 participants (Senn et al., 2023). We also investigate which acoustic ...

---

### 37. Information-based Invariance, Equivariance, and Expressivity for Graph Neural Networks

**Authors:** Jasmin Mousavi, Bishwash KC, Kellen Sullivan, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41026v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41026v1)

**Summary:** Graph Neural Networks (GNNs) leverage the topology of graphs to learn informative representations. It is known that the same information is often represented in nonisomorphic forms. In this paper, we postulate that GNNs should be invariant/equivariant and expressive with respect to these variations. We introduce the notions of invariance/equivariance of GNNs with respect to these variations and prove that current GNN architectures are not invariant/equivariant to these variations. We propose a g...

---

### 38. Which Repairs Would Have Failed? Partial Identification of Watermark Effects in Coding Agents

**Authors:** Xiaoyu Li, Penghao Jiang, Bokang Zeng, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41014v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41014v1)

**Summary:** A watermark is a signal embedded in a record to help verify its origin or integrity. A file read inserted to mark a coding agent's log also changes what the agent sees. Which successful repairs would have failed after the read? We show that two ways of pairing runs can preserve both policies and the joint law of test outcomes, yet assign losses to complementary sets of successful histories. Under squared loss, Bayes risk for prediction from both runs is nonincreasing in history length, whereas m...

---

### 39. Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees

**Authors:** Yahav Cohen, Tom Tirer

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41004v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41004v1)

**Summary:** Text-to-image (T2I) diffusion and flow models spend substantial computation completing generations that may subsequently be rejected based on their quality. Early quality prediction can reduce this waste, but prediction accuracy alone provides no statistical guarantees on the quality of the retained outputs. In this paper, we propose an approach for efficient filtering and seed selection with statistical guarantees. We learn to predict a final-image quality metric from an early estimate of the c...

---

### 40. Correcting Stochastic Sampling in Coupled Flow Matching

**Authors:** Yingzhen Zhang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40989v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40989v1)

**Summary:** Coupling noise and data can straighten flow matching paths, yet the same operation changes the drift required for stochastic sampling. For linear interpolation from Gaussian noise, we characterize exactly when the standard velocity-to-score conversion preserves the flow marginals. Any strict reduction in mean squared pairing cost relative to independence violates this criterion. We derive a training-free correction from scale-wise moments of the flow and introduce PAIRADD, which estimates the co...

---

### 41. CPE: Certified Partial Execution for Consensus-Based Program Selection

**Authors:** Pengwei Xing

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40978v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40978v1)

**Summary:** Selecting a program from language-model samples can require thousands of program-test executions after generation has finished. We introduce Certified Partial Execution (CPE), a partition-based evaluator that can determine the same candidate and complete test record as exhaustive evaluation before all execution outcomes are known. CPE accepts a prescribed consensus score that is nondecreasing in passing-test weight and candidate support. Building on partial-feedback certification, it groups unfi...

---

### 42. How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling

**Authors:** Shammo Biswas, Md. Fahmid-Ul-Alam Juboraj, Md. Golam Rabiul Alam, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40961v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40961v1)

**Summary:** Satellite imagery can map local wealth where household surveys are sparse, but predicting wealth change, which program evaluation and monitoring require, is much harder. We show that much of this gap lies in the labels. Each "ground truth" averages the asset index of only about 20 surveyed households, so differencing two rounds compounds their sampling noise while the true signal is far weaker. We introduce SANE (Survey-Anchored Noise Estimation), which estimates the household variance behind th...

---

### 43. CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training

**Authors:** Peng Mi, Zhaoqing Wang, Enneng Yang, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40958v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40958v1)

**Summary:** Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex capabilities poorly understood. To bridge this gap, we introduce \textbf{CoLES}, a continual learning evaluation suite spanning six heterogeneous tasks with 520K curated training examples. Building on CoLES, we investigat...

---

### 44. DFT-level continuum solvation from small molecules to proteins with an equivariant neural network

**Authors:** Yue Yang, Hsuan-Hao Hsu, Shiang-Tai Lin

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40956v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40956v1)

**Summary:** Quantum-chemical solvation models such as COSMO-SAC predict liquid-mixture thermodynamics from molecular structure, but their need for DFT calculations limits the number and size of molecules. We present CosMACE, an equivariant neural network that learns only the electrostatic potential on the solute cavity from frozen MACE-OMol features; an exact solve then gives the screening charges, $σ$-profile and dielectric energy. For a 104-atom peptide, CosMACE is 86 times faster than its $ω$B97M-V/def2-...

---

### 45. CREMA: Stable RL in LLMs without importance ratios or router replay

**Authors:** Laurence Aitchison

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40955v1)

**Summary:** In LLM RL, trainer/generator mismatch and staleness causes a loss of performance and often complete collapse of RL runs. Here, we investigate how to stabilise RL without two common tricks: importance ratios and router replay. We find that if we have three different policies: trainer, a fixed generator, and a fixed reference, and train using score-centering with a token-level KL penalty to a fixed reference, then the trained distribution converges to a fixed, known target distribution, formed by ...

---

### 46. SherryOmni: How Far Can One GPU Take You? Parameter-Efficient Adaptation of Qwen4 for Spoken Dialogue

**Authors:** José Carlos García Ortega, Marta Barea-Sepúlveda

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40932v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40932v1)

**Summary:** Can a model answer spoken reasoning questions yet misunderstand "What is your name?" We adapted 14.95 million speech interface parameters on one RTX PRO 6000 Blackwell GPU, keeping a previously adapted Qwen4-35B-A3B frozen. SherryOmni 1.0 processes continuous speech without an intermediate transcript and voices only the visible answer. The BF16, FP8 and NVFP4 builds share the final acoustic checkpoint, transfer210 at step 1,000. At low reasoning effort the first BF16 run answered 938/1,000 BBH, ...

---

### 47. Higher-Order Confidence Intervals for Large Language Model Evaluation

**Authors:** Hongfu Gao, Yiming Liu, Wang Zhou

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40927v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40927v1)

**Summary:** Large language models (LLMs) are routinely evaluated on fixed benchmarks to understand their capabilities. Since LLM outputs are stochastic, standard errors across repeated runs of the full benchmark are often reported to quantify this variation, but they are costly and their coverage error is not quantified. In this paper, we propose Higher-Order Confidence Intervals (HOCI), a principled framework that quantifies how much the mean performance difference between LLMs varies across evaluation run...

---

### 48. SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference

**Authors:** Yichao Fu, Chao Zhang, Wensong Bai, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40925v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40925v1)

**Summary:** Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary strategies and dynamic style switching. To address this challenge, we propose Style Ada...

---

### 49. Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents

**Authors:** Yannick Limmer

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40924v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40924v1)

**Summary:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking. Yet a correct guess earns as much as a decision based on evidence, and rare denials give the agent few opportunities...

---

### 50. How Many Bits Does Intelligence Need? A Three-Term First-Principles Law Connecting Bit-Plane Arithmetic, Fisher Water-Filling, and Decision Flips

**Authors:** Keyao Zhang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40897v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40897v1)

**Summary:** Low-bit LLM quantization faces two confounded obstacles: non-associative floating-point accumulation drifts across batch sizes, parallel splits, and hardware, while aggregate accuracy masks 5%--15% per-sample decision flips even when |Delta Acc| < 1 pp. We decouple computation drift from representation loss via associative fixed-point integer accumulation (Q32, KL_compute = 0) over columnar, hole-free Radix-16 INT4 bit-planes, deriving a closed-form Three-Term Master Law for the minimum average ...

---

## cs.NE

**50 papers**

### 1. Expanders meet expressivity -- universal approximation and depth separation in sparse ReLU networks

**Authors:** Arindam Biswas, Pabitra Mitra, Biswajit Basu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41170v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41170v1)

**Summary:** How sparse can a subnetwork be while preserving universal approximation at the minimum width of a dense ReLU network? Expanders are natural candidates for designing such sparse architectures because they allow every input to reach every output in logarithmic depth, even at constant degree. We repeat a fixed pattern of allowed connections, or mask, across layers and choose weights and biases independently at each layer. An affine readout uses two prescribed neurons in the last hidden layer. For $...

---

### 2. SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference

**Authors:** Yichao Fu, Chao Zhang, Wensong Bai, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40925v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40925v1)

**Summary:** Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary strategies and dynamic style switching. To address this challenge, we propose Style Ada...

---

### 3. MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory

**Authors:** Amin Nikanjam, Ching-Ting Tsai, Bradley Rose, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40020v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40020v1)

**Summary:** Agents increasingly need to improve their behavior on complex tasks through repeated execution, evaluation, and adaptation. However, improvement attempts are often treated as individual steps, leaving limited persistent knowledge of which modifications were tried, why they were proposed, and what consequences they produced. We propose MEM-GEPA, an experience-driven extension of GEPA that introduces a persistent Mutation Experience Memory (MEM) to record structured parent-child mutation experienc...

---

### 4. Spikes as Needed: Energy-Efficient and Noise-Robust Distributed Neuromorphic Encoding

**Authors:** Yuchen Yuan, Alberta Dadeboe, Ramashish Gaurav, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40014v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40014v1)

**Summary:** Scientific sensing tasks such as seismic inversion stream raw waveforms from distributed sensor arrays at rates that saturate the wireless uplink of a centralized workflow. A recent hardware-physics co-guided distributed design closes this bandwidth wall by deploying a compact convolutional neural network (CNN) encoder per edge node, but shifts the binding constraint from communication to per-node energy. Shrinking the CNN on a general-purpose edge CPU does not recover the energy budget: sparsit...

---

### 5. Co-Evolving Large Language Model with Vehicle Routing Solver: An LLM-Evolved Hybrid Genetic Search

**Authors:** Zihao Guo, Yiding Shi, Xia Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39417v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39417v1)

**Summary:** Vehicle Routing Problems (VRPs) are a fundamental class of combinatorial optimization problems aimed to find high-quality routes for vehicles under operational constraints. Despite decades of study in operations research, VRPs remain computationally challenging due to their NP-hardness, with additional difficulty introduced by the diverse constraint structures that arise across different variants. Hybrid Genetic Search (HGS) has emerged as a state-of-the-art metaheuristic framework for many VRP ...

---

### 6. IFICON: Spike-driven in-context operator learning with graded spike-count neurons

**Authors:** Sanjith Thirunavukkarasu, Eric C. Cyr, George Em Karniadakis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39403v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39403v1)

**Summary:** In-context operator networks (ICON) learn a family of differential-equation solution operators with one transformer that infers each operator from a few input-output examples, without weight updates. This suits spiking hardware, where on-chip training is hard, but existing spiking operator learners learn one operator at a time. We present IFICON, a spike-driven in-context operator network: every backbone synapse receives only integer spike counts from graded integrate-and-fire (IF) neurons, atte...

---

### 7. SERESA: Selective Recurrence Restriction for State Space Duality Acceleration

**Authors:** Byoungchan Ko, Minseok Kang, Keonyoung Lee, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39043v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39043v1)

**Summary:** Mamba-2's State Space Duality (SSD) enables hardware-efficient chunk-wise recurrence, yet its computational efficiency does not translate proportionally into prefill latency. Despite accounting for less than 5% of FLOPs, SSD consumes nearly 20% of prefill latency, motivating us to examine temporal dependencies across SSD heads. While SSD applies full recurrence uniformly, recurrent contributions to the SSD output vary substantially in temporal range across heads. We quantify this heterogeneity b...

---

### 8. EvoFFT: Evolutionary Multi-Objective Design Space Exploration of Mixed-Precision FFT Architectures for RISC-V Systems

**Authors:** Shaivi Nandi, H. Rohan Kamath, Madhav Rao

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38323v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38323v1)

**Summary:** As edge-computing demands increasingly dense on-chip digital signal processing (DSP) acceleration, navigating the trade-offs among precision, power dissipation, silicon area, and latency presents a massive design space intractable for manual optimization. This paper presents EvoFFT, an automated system-level design space exploration (DSE) framework for mixed-precision Fast Fourier Transform (FFT) processors using the NSGA-II algorithm. We have developed a closed-loop pipeline comprising a parame...

---

### 9. How Reliable is Validation Accuracy for Estimating Surrogate Model Generalization in Surrogate-Assisted Evolutionary Algorithms?

**Authors:** Yuki Hanawa, Tomohiro Harada, Yukiya Miura

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38132v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38132v1)

**Summary:** Surrogate-assisted evolutionary algorithms (SAEAs) address expensive optimization problems using surrogate models to approximate computationally expensive evaluation functions. To develop effective SAEAs, evaluating the generalization performance of surrogate models during the search process is crucial. In practice, surrogate accuracy is typically estimated using validation accuracy computed from a holdout subset of the limited training data. This estimate is then used to guide parameter tuning ...

---

### 10. A Mathematical Theory of Self-Transformation: Survival and Renewable Self-Revision in Physical Systems

**Authors:** Hossein Javidnia

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40819v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40819v1)

**Summary:** A system can replace a vital component and keep working, yet exhaust the resources needed to replace it again. How does the requirement to remain ready for another change affect the probability of continued service? We study finite irreducible Markov systems with bounded, ordered transfers and access to fully funded reserves. At a revision rate selected by a finite exponential tilt, we compare service with and without storage constraints. Two tests determine whether the loss in log probability p...

---

### 11. Temporal moments at the SNN-ANN interface: what rate readout loses in event-based vision

**Authors:** Alfaj Uddin Ahmed, Shoaib Ahmed Dipu, Md. Shaown Miah, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37888v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37888v1)

**Summary:** Hybrid spiking-analog (SNN-ANN) event-camera pipelines run a spiking front-end in continuous time and invoke an analog head once per window on accumulated spikes. We formalise this handoff as a finite-dimensional linear sketch of a point process and show that the conventional choice can discard, in the worst case, exactly what event cameras exist to deliver. A leak-free integrate-and-fire front-end is count-determined, so rate readout can be blind to the sign of motion: we construct stimuli whos...

---

### 12. On Unifying Biophysical Neuronal Dynamics, Predictive Coding, and Thousand Brains Theory for Neuromorphic Systems

**Authors:** Rafiad Sadat Shahir, Md. Golam Rabiul Alam

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37822v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37822v1)

**Summary:** Neuromorphic computing seeks to reduce the costs of computation and data transfer in artificial intelligence by leveraging biological principles such as neuronal dynamics, local learning mechanisms, and parallel network architectures. However, many existing learning approaches for neuromorphic neural networks rely on simplified neuronal models, surrogate gradient approximations, or non-local error propagation mechanisms. The study introduces an exploratory brain-inspired neural architecture that...

---

### 13. Exploring Simple Emergent Intelligence through Organic Learning

**Authors:** Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37237v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37237v1)

**Summary:** The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of emergent biological capabilities is what allows an architecture to improve generalization and at what scale can we expect hints of emergence. We built a learner from the parts of a simple nervous system with a focus on th...

---

### 14. A Massive Crossover Approach for Evolutionary Optimization of Generative Models

**Authors:** Yidi Ke, Dmytro Velychko, Jörg Lücke

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.40012v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40012v1)

**Summary:** We study crossover operators for evolutionary variational optimization (EVO). The EVO approach combines variational optimization techniques and evolutionary algorithms in a principled way. EVO has been shown to be very effective and competitive for the, in general, very challenging optimization of generative models with discrete latents. While crossover operators are in general a very important part of evolutionary strategies, EVO could, so far, not profit much from crossover operations. In cont...

---

### 15. Morphogenesis as Attractor Dynamics in a Learned Cellular Medium

**Authors:** Claus Metzner, Achim Schilling, Andreas Maier, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36814v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36814v1)

**Summary:** During morphogenesis, local cellular interactions give rise to reproducible spatial structures. We study induced morphogenesis using a neural cellular automaton in which polarized cells with multidimensional internal states form a pre-existing, dynamically active tissue. A transient perturbation of a single cell acts as a morphogenetic organizer. We train the system to generate and maintain a prescribed binary pattern without specifying the underlying developmental mechanisms. In the selected tr...

---

### 16. Right Feature, Right Place: Residual-Driven Construction of Cauchy-Adaptive Physics-Informed Neural Networks

**Authors:** Xin Li, Yunyang Li, Zhihong Jeff Xia

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.38473v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38473v1)

**Summary:** At finite network size, physics-informed neural networks must represent distinct spatial structures that coexist and evolve. We introduce Cauchy-Adaptive Physics-Informed Neural Networks (CAPINN), which use PDE residuals to jointly select feature families, locations, and scales from a supplied Cauchy, tanh-derived, and Gaussian dictionary. Selected geometry is frozen, coefficients are jointly refitted, and bases are reconstructed across time intervals without interior solution labels. Candidate ...

---

### 17. One Nervous System, Two Bodies: A Controlled Comparison of Inertial and Oscillatory Motion Kernels in Neurodynamics-Inspired Adaptive-Drift Swarm Optimization

**Authors:** Xu He, Xiaolin Meng, Youdong Zhang, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36591v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36591v1)

**Summary:** Nature-inspired metaheuristics are widely criticized as nominal innovations that add new names but limited testable content. Whether neurodynamics can contribute beyond metaphor remains open, and this paper answers in the affirmative at three levels. In approach, the leaky-integrate-and-fire (LIF) and threshold reset mechanism of spike-frequency adaptation (SFA) is turned into stagnation accumulation and threshold escape in optimization. The resulting slow adaptation channel is mounted on the in...

---

### 18. End-to-End Polynomial-Time Deep Neural Network Construction via Cascaded Layer-Wise Extremum Alignment

**Authors:** Shengjian Chen

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36560v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36560v1)

**Summary:** Constructing deep neural networks without gradient-based iterative backpropagation remains a foundational challenge in machine learning. While the Homogeneous Extremum Solver (HES) achieves deterministic polynomial-time weight construction at the output stage by aligning first-order spatial gradients ($\nabla_x h = 0$) within a null-space linear program, extending exact extremum alignment to intermediate hidden layers ($u < n$) previously required non-convex heuristic backtracking due to coupled...

---

### 19. Expanding the Expressive Power of Optical Computing For Universal Function Approximation Through Phase-keyed Temporal Processing

**Authors:** Nicholas Ganino, Parnian Ghapandar Kashani, Ary Portes, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36455v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36455v1)

**Summary:** Diffractive optical processors can approximate nonlinear functions without nonlinear optical materials, but their expressive power is constrained by available computational degrees of freedom. Here, we introduce phase-keyed temporal processing to expand the expressive power of optical processors for universal function approximation. Nonlinear input-output mappings arise from phase encoding at the input, while light propagation remains linear. Input-independent phase keys enable distinct spatiall...

---

### 20. Image Learning with Exponentially Fewer Probabilistic Bits than Pixels

**Authors:** Travis Wanless, Yuriy Bandera, Stephen H. Foulger, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36427v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36427v1)

**Summary:** Networks of probabilistic bits (p-bits), stochastic binary units with a logistic response to their input, sample the Boltzmann distribution set by their biases and couplings. Hardware p-bit networks have learned such distributions from data. Image classifiers built from p-bits, however, have used one p-bit per pixel and have been tested on black-and-white images of handwritten digits. Here we show that p-bits can learn and classify a grayscale image represented as a probability distribution over...

---

### 21. Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment

**Authors:** Si Yong Lee, Hawon Park, Ryangjin Lee, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36394v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36394v1)

**Summary:** Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware. We present Firefly, a spike-driven state-space model that we deploy as a fully multiplier-free integer pipeline, bit-exact on a real neuromorphic system-on-chip (SoC). Every heavy weight layer consumes binary spikes and the inter-block residual is itself a spike stream, so the backbone...

---

### 22. Evolutionary Search for Epistatic Circuits in LLMs

**Authors:** Aviral Chawla, Giorgio Boccarella, Juniper Lovato

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.35760v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35760v1)

**Summary:** We show that simple evolutionary search is an effective tool for discovering sparse, faithful circuits in language models. Attribution-based circuit discovery scores each edge while the model is largely intact, then assembles a circuit from the highest-scoring edges. However, an edge's importance can change substantially once other edges are removed. Such interactions call for evaluating each circuit as a whole, yet the space of candidate subgraphs is too vast to search exhaustively. We find tha...

---

### 23. ClockRace on NeuroBench and Event Cameras: Race Levels with Learned Lag Clocks

**Authors:** Tero Keski-Valkama

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34537v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34537v1)

**Summary:** Can the same family of models learn new words from five examples each, decode movement from neural spikes and recognize actions from event cameras? We test ClockRace on three NeuroBench tasks and two event-camera benchmarks. The models learn which earlier events matter and how far back to look. We train a separate model for each task. On NeuroBench keyword learning, a frozen network adds 100 spoken keywords from ten previously unseen languages with five examples per word. Its session-average acc...

---

### 24. How Expressive Are Spike-Driven Transformers? An Image-Capped Finite-Trace Analysis

**Authors:** Xinzhe Yuan, Xiang Peng, Jianshu Zhang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33955v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33955v1)

**Summary:** We study the expressive power of spike-driven Transformers beyond conventional linear-region counting. Once spiking dynamics map continuous inputs to finite states, downstream Transformer layers need not create new input regions to realize different functions; instead, expressivity depends on how these states can be distinguished and recombined. We formalize this effect through region-combination capacity, which counts the finite interaction traces assignable to fixed LIF-induced input regions a...

---

### 25. When Weak Attention Goes Silent: Repairing Context-Amplified Attention Distortion in Spiking Language Models

**Authors:** Sihang Guo, Chenlin Zhou, Jiaqi Wang, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33343v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33343v1)

**Summary:** Spiking neural networks (SNNs) offer sparse, event-driven inference for large language models (LLMs). Converting pretrained artificial neural networks (ANNs) to SNNs with few timesteps can preserve short-input performance yet impair retrieval as context grows. Component replacements in LLaMA-2-7B converted with distribution-aware multi-granularity phase coding (DMPC) at eight timesteps identify post-Softmax few-spike encoding as a major recoverable bottleneck. Response diagnostics show that the ...

---

### 26. Rethinking World Models: Turning Intermediate Results into Premises

**Authors:** Mohan Liu

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.35533v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35533v1)

**Summary:** We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks b...

---

### 27. From Black-Box Power Laws to Geometric First Principles: Deriving Neural Scaling Laws via Dynamic Extremum Mapping and Null-Space Capacity

**Authors:** Shengjian Chen

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32998v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32998v1)

**Summary:** Empirical scaling laws reveal that deep neural network test loss decays predictably as a power law in parameter count $N$, dataset size $D$, and compute $C \approx 6ND$. However, existing theoretical accounts rely largely on infinite-width limits or linearized kernel spectra, leaving open how finite parameter budgets and response-surface geometry govern scaling transitions. Building upon the Homogeneous Extremum Solver (HES) framework, we derive neural scaling laws from geometric first principle...

---

### 28. LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression

**Authors:** Shang Wang

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32834v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32834v1)

**Summary:** Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped...

---

### 29. Efficient-Coding-Inspired Regularization Improves Domain-Incremental Learning in Small Networks

**Authors:** Romina Aalishah, Arman Hatami, Gaia Tavoni, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.32833v2) | 📄 [PDF](https://arxiv.org/pdf/2612.32833v2)

**Summary:** Humans and animals continually learn new tasks and stimuli, but artificial neural networks often struggle to do so without disrupting prior knowledge. A successful continual learning (CL) approach must preserve what has already been learned while using its representational capacity efficiently enough to support future learning. Inspired by efficient coding in information theory and sensory neuroscience, which proposes that neural systems balance response diversity against metabolic cost, we intr...

---

### 30. Learning Recurrent Dynamics with Training-Time Memory Kernel Attention

**Authors:** Sungwoo Goo, Hwi-yeol Yun, Sangkeun Jung

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32150v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32150v1)

**Summary:** In a delta-rule memory, updating one key can erase information stored under another. We introduce memory kernel attention (MKA) to help recurrent networks learn to protect earlier writes during repeated edits. In the top recurrent layer of a Gated DeltaNet variant, MKA attends separately to past write keys and values. The retrieved vectors make bounded corrections to the current write, changing both what the layer erases and what it stores. We anneal the correction strength to zero and train for...

---

### 31. Memory and Recall of Color Images Using Neural Networks-2 - On the Recall of Learned and Memorized Images with Missing Parts Using a Cue-Ball Model -

**Authors:** Hiroshi Inazawa

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31880v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31880v1)

**Summary:** This paper is a follow up to our previous study on image learning and recall using the Cue Ball-Recall Net system, reported in Memory and Recall of Color Images Using Neural Networks-1. In previous paper, color images of various sizes were used to learn and to memorize to the Cue Ball-Recall Net system, the study then examined whether the system could correctly recall these images when they were presented again. In the study, we reported the recall of images in their complete form, with no missi...

---

### 32. Enhanced-Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) With Self-Adaptive Threshold for MPPT Control System

**Authors:** Floyd L. Mabiala, Atanda Raji, Mohamed T. E. Kahn, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31728v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31728v1)

**Summary:** This paper presents an Enhanced Dynamic Evolving Neuro-Fuzzy Inference System (E-DENFIS) for maximum power point tracking (MPPT) in variable-speed permanent magnet synchronous generator (PMSG)-based wind energy conversion systems under deterministic, gust, and stochastic wind conditions. The proposed framework addresses key limitations of standard DENFIS through three structural enhancements: a self-adaptive thresholding mechanism to regulate fuzzy-rule evolution, a pre-initialized rule base to ...

---

### 33. SAT Solving with Neural Cellular Automata

**Authors:** Linus Eickhoff, Ehsan Pajouheshgar, Thomas Bourgeat, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.35903v1) | 📄 [PDF](https://arxiv.org/pdf/2612.35903v1)

**Summary:** Can a solver learn from failed searches on small Boolean satisfiability (SAT) instances and find solutions on much larger ones? We introduce CAssata, a neural cellular automaton that learns a 30K-parameter local rule for each problem family. At each step, the same rule updates a random subset of literal occurrences in parallel. CAssata generates its own training targets without externally supplied solutions. A single failed search can supply many labeled training examples. When a proposed assign...

---

### 34. Critical Period Order Shapes Representational Learning in Connected Sensory Pathways

**Authors:** Jonathan Kubik, Devon Jarvis, Jie Mei

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.36985v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36985v1)

**Summary:** During development, the primary somatosensory, auditory and visual cortices undergo critical periods of heightened plasticity, during which they are strongly shaped by sensory experience. Strikingly, the order in which different sensory cortices mature is conserved across a wide range of species. Using artificial neural networks with predictive local learning rules, we show that feedforward connections between sensory areas can cause destructive interference, which is mitigated if the area with ...

---

### 35. NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient

**Authors:** Peter Fulle

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.36984v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36984v1)

**Summary:** NeuraTensor is an open-source PyTorch library for sequence models in which a layer of leaky integrate-and-fire neurons feeds a selective state-space layer: the binary spike vector is the only input of that layer and also sets its step size and projections. We describe the block and its implementation and measure a 414,436-parameter instance against an LSTM, a GRU and a Transformer of the same size on two byte-level corpora, with one training recipe and five seeds. As released (version 4.3.0), th...

---

### 36. Life in Higher Dimensions

**Authors:** Adidev Jhunjhunwala, Jiong Lin, Judah Goldfeder, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29177v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29177v1)

**Summary:** Every living thing we know, and every body evolved in a simulated physical world, has existed in three dimensions or fewer. Which number evolution itself favours has never been tested. Here we present a physics simulator in which the number of spatial dimensions is a parameter, and use it to co-evolve the bodies and brains of soft organisms in two to five dimensions. Each added dimension opens new ways to move, such as ralking, a walk and a roll at the same time, but makes a working body harder ...

---

### 37. Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion

**Authors:** Nazanin Ahmadi Daryakenari, George Em Karniadakis

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29153v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29153v1)

**Summary:** Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-prese...

---

### 38. Aligning and Folding: What Networks Do Before They Learn

**Authors:** Jingchuan Xiao, Xinyi Sui, Cihan Ruan

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28867v2) | 📄 [PDF](https://arxiv.org/pdf/2612.28867v2)

**Summary:** What can we determine about a neural network before it learns? We propose a unified framework in which networks are compositions of two fundamental processes: aligning exposes patterns on arbitrary supports in comparable coordinates, and folding combines responses and may discard distinctions. Convolutional networks, transformers, and state-space mixers arise as special cases. Our framework rests on two empirical postulates. Information is pattern: a task is generated by finitely many admissible...

---

### 39. SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning

**Authors:** Zinan Liu, Zhaolin Men, Chengbo Yan, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28804v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28804v1)

**Summary:** World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps. This necessitates repeated image encoding and trajectory optimization, making frequent correction computationally expensive. By contrast, biological sensorimotor control efficiently combines sensory coding with internal prediction for adaptive behavior. Inspired by this, we propose SpikeWAM, a novel spiking world-action model for efficient goal-reaching under ti...

---

### 40. One prediction, many explanations: evolutionary multi-objective evidence search over discourse units for suicide-risk detection

**Authors:** Víctor Ramos-Osuna, Raúl Lara-Cabrera, Alberto Díaz-Álvarez

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28504v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28504v1)

**Summary:** Detectors of suicide risk in social-media posts must justify their output with evidence that reflects what the model uses. Most explanation methods return a single fixed-size explanation and are rarely compared at equal cost with search-based alternatives. We formulate evidence extraction for an ordinal four-level risk detector as tri-objective search over elementary discourse units (EDUs), minimizing insufficiency, incomprehensiveness and size, and solve it with multi-objective evolutionary alg...

---

### 41. Spike-guided Distillation Enables Energy-Efficient Multimodal Reasoning

**Authors:** Zinan Liu, Soumyaratna Debnath, Zhaolin Men, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28168v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28168v1)

**Summary:** Artificial intelligence has achieved remarkable progress in multimodal understanding through large Vision-Language Models (VLMs), which map visual and linguistic concepts into shared, continuous semantic spaces. However, the immense computational cost of the dense, synchronous matrix multiplications underlying these models fundamentally restricts their deployment in real-time, resource-constrained environments. By contrast, biological nervous systems process complex sensory streams with exceptio...

---

### 42. An ANN-like Temporal Spiking Neural Network for Direct Learning With Sparse Firing and Reduced Operator Complexity

**Authors:** Qixuan Li, Lei Zhang

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27665v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27665v1)

**Summary:** Artificial neural networks (ANNs) have achieved strong performance, but their dense multiply-and-accumulate operations, frequent memory access, and high-precision arithmetic limit efficiency on resource-constrained platforms. Spiking neural networks (SNNs) provide an event-driven alternative, and temporal coding can represent information with few spikes. However, direct training of multilayer temporal SNNs remains challenging because complex forward spike-time formulations can also complicate lo...

---

### 43. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 44. Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression

**Authors:** Jiří Kubalík, Erik Derner, Naďa Fučelová, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26359v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26359v1)

**Summary:** Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To th...

---

### 45. $h$-Adaptive Robust Variational Physics Informed Neural Networks

**Authors:** Maciej Paszyński, Olha Titova, Marcin Łoś

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26094v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26094v1)

**Summary:** Bubnov-Galerkin formulations employ mesh-based discretizations of the trial and test spaces. The quality of the solution can be improved by using the adaptive algorithm that enhances both the trial and test spaces. The Petrov-Galerkin method, on the contrary, uses different trial and test spaces, and the quality of the solution for the fixed trial space can be improved by using an adaptive algorithm on the test space. The Variational Physics-Informed Neural Networks (VPINNs) replace the trial ve...

---

### 46. Pattern Storage and Retrieval in CA3-Inspired Spiking Neural Networks at Reduced Scales

**Authors:** Ribka Tiruneh, Joseph A. Kilgore, Gina C. Adam

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25084v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25084v1)

**Summary:** Understanding which features of biological neural circuits are needed for stable memory storage and pattern completion can guide the design of adaptive and energy-efficient artificial neural networks. The hippocampal CA3 region is believed to support associative memory through recurrent excitation, inhibitory regulation, and synaptic plasticity. Although full-scale CA3 models have demonstrated robust cell-assembly formation and retrieval, whether these functions persist in highly reduced network...

---

### 47. Theta: A Foundation Model of Neural Networks

**Authors:** Boris Knyazev, Urban Lutz, Damian Falk, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25075v1)

**Summary:** Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, dif...

---

### 48. Coupled Weight Decay Inflates Forgetting in Continual Learning

**Authors:** Motaz Sabri

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24452v1)

**Summary:** In PyTorch, Adam(weight_decay=$λ$) adds $λw$ to the gradient before Adam's per-parameter normalisation (coupled decay), whereas AdamW applies the decay after it. We show that in continual learning this one-argument difference changes measured forgetting by more than the gap between many methods. On 20-task Split CIFAR-100 with ResNet-18, coupled decay at $λ= 10^{-4}$ lowers final accuracy relative to AdamW by -4.2 points for experience replay and -15.9 for LwF over ten seeds. The gap survives pe...

---

### 49. Biological Realism in Spiking Neural Networks: Receptive Fields, Reward-Modulated Plasticity, and Prediction Reliability

**Authors:** Andreas Massey, Domantas Sakalys, Torbjørn Vefferstad Ness, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.25274v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25274v1)

**Summary:** Spiking neural networks (SNNs) are often motivated by their biological realism, yet whether a given realistic feature improves predictive performance is usually assumed rather than tested. We test two such features, network connectivity and the learning rule, on four image datasets (MNIST, KMNIST, FMNIST, and notMNIST). For connectivity, we compare elongated, oriented receptive fields (RFs), modeled on neurons in the primary visual cortex, with random connections. In an unsupervised network that...

---

### 50. Stimulus-Evoked Network Dynamics in Human Cortical Organoids: An Invariant Synchronous Response, Frequency-Dependent Bidirectional Plasticity, and the Reproducibility of Organoid Intelligence

**Authors:** Esmaeil S. Nadimi, Anne W. Mikkelsen, Vinay C. Gogineni, et al.

**Published:** 2026-12-15

🔗 [Paper](http://arxiv.org/abs/2612.24080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.24080v1)

**Summary:** Human cortical organoids are increasingly used as computational substrates in organoid intelligence, where patterned electrical stimulation is used to train networks, and their evoked responses are read out to classify inputs or drive behaviour. This premise assumes that stimulus-evoked plasticity is a stable, reliable property of the tissue. We tested this assumption directly by characterizing stimulus-evoked network dynamics in human cortical organoids on high-density microelectrode arrays und...

---

## q-bio.NC

**50 papers**

### 1. Rethinking Multimodal Assessment of Anxiety: A Pilot Study on Binaural Beats Embedded in Classical Music

**Authors:** Sarah S. Jo, Yuxuan Liu, Youngjun Cho

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41333v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41333v1)

**Summary:** Low-cost, non-invasive auditory interventions such as music listening and binaural beat stimulation have been widely explored for their potential to alleviate state anxiety, and a growing number of studies combine the two. Given that the benefit of adding beats to music is likely to be subtle, an important question is how to interpret the findings when subjective, behavioural and physiological measures of the same intervention show different results. Here, we report an exploratory pilot study ($...

---

### 2. Bringing Back State to State-Space Models

**Authors:** Po-Han Chiang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41031v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41031v1)

**Summary:** The state of linear diagonal state-space models (SSMs) is called an illusion because, with parallel training and a fixed depth, they cannot track the state of a non-solvable group. The Parallelized Hierarchical Connectome (PHC) framework gives any diagonal SSM a connectome in a Multi-Transmission Loop. With a synaptic delay, finitely many iterations make parallel training exactly equivalent to serial deployment of the same weights. In seven of eight architectures, PHC models with one layer learn...

---

### 3. The geometry of behavioural invariance in representational alignment and drift

**Authors:** David Miralles

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40896v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40896v1)

**Summary:** Measures of representational alignment quantify how similarly two systems represent the same stimuli. Yet two representations can be perfectly aligned according to one of these measures and still give rise to different responses. To understand what alignment tells us about behaviour, we must consider how each system uses its representations to respond. Here, we establish which geometric relationships between representations allow two systems to produce identical probabilities for every response ...

---

### 4. High-density EEG during imagined and executed vocalization and writing of Chinese strokes and English letters

**Authors:** Jinfeng Huang, Kangqiao Liu, Zhongjie Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40432v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40432v1)

**Summary:** Non-invasive communication brain-computer interfaces require EEG datasets that link internally generated communication with overt symbolic actions. We present a high-density EEG dataset from 30 healthy, right-handed, native Chinese-speaking adults who performed imagined and executed vocalization and writing tasks involving four Chinese strokes and four English letters. EEG was recorded using a 128-channel SynAmps 2 RT system at 1,000 Hz during eight runs per participant. The factorial design cro...

---

### 5. Emergent oscillations as a phase code for sequential memory in recurrent networks

**Authors:** Songhan Zhang, ShiNung Ching

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40120v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40120v1)

**Summary:** Oscillations are a ubiquitous feature of neural activity, present at rest and during cognitive tasks, even those devoid of overt periodic structure. Yet their functional meaning remains unclear. While much is known about the biophysical mechanisms that generate neural oscillations, less is known about why such oscillations manifest and what they contribute to neural computation. From a theoretical perspective, models with oscillatory priors can be trained to perform complex tasks, establishing a...

---

### 6. Bifurcation theory can predict behaviours of large assemblies of neurons

**Authors:** Olivier Faugeras, Romain Veltz

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39891v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39891v1)

**Summary:** Large neuronal networks are notoriously difficult to analyse mathematically. A natural approach is to study their mean-field limit and investigate whether it captures the behaviour of finite-size populations. We address this question for networks of FitzHugh--Nagumo neurons driven by Brownian noise and coupled through electrical synapses. We establish the well-posedness of the associated nonlinear Fokker--Planck equation and study its bifurcation structure. In particular, we prove the existence ...

---

### 7. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

**Authors:** Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39699v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39699v1)

**Summary:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled d...

---

### 8. Assessing consciousness during text processing: Neural correlates of the J-space in large language models

**Authors:** Pierre Orhan, Laurent Bonnasse-Gahot, Lina Jeantin, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38943v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38943v1)

**Summary:** When we attend to a story, which brain operations unfold unconsciously, and which encode the current content of our consciousness? To address this issue, we evaluated the neural correlates of the J-space, a subframe of large language models (LLMs) which contains reportable contents. We tested the hypothesis that the J-space is analogous to the conscious Global Neuronal Workspace (GNW) thought to underlie conscious processing in humans. During fMRI, while participants heard or read naturalistic s...

---

### 9. An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center

**Authors:** Maximilian Kalcher, Mario Tachikawa, Murezi Capaul, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38557v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38557v1)

**Summary:** Electroencephalography (EEG) is central to diagnosing epilepsy and other neurological diseases, yet laborious to read and only moderately reproducible between experts. Foundation models could ease this burden by learning one representation reusable across many clinical tasks. Existing models, however, are limited in pretraining scale, rely on EEG-specific architectures and are often evaluated on data seen in pretraining. We pretrained a generic hierarchical vision transformer (EPI-250K), without...

---

### 10. How minimal is the minimal theory of adaptive perception? Comment on "On the minimal theory of consciousness implicit in active inference" by Whyte et al

**Authors:** Shervin Safavi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37999v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37999v1)

**Summary:** Whyte et al. offer a constructive and, in our view, rather appealing proposal on the adaptive nature of perception. Instead of building a theory around a favored experimental paradigm, they start from a normative framework that casts perception and action as approximate Bayesian inference in a generative model (active inference), and ask what account of conscious processing is already implicit in the models that have been built within it. The resulting synthesis has several features that we find...

---

### 11. Adapting Pretrained ASR Models for Brain-to-Text Decoding

**Authors:** Joseph T. Costello, Prateeksunder C. Pinchi, Matthew S. Willsey

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37829v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37829v1)

**Summary:** Intracortical brain-computer interfaces that transcribe text from neural activity were first introduced by cascading a phoneme decoder with a language model converting phonemes to words. However, in the field of automatic speech recognition (ASR), many decoders transcribe audio using an end-to-end encoder-decoder architecture, in which the encoder produces flexible latent representations that the decoder converts into words. We introduce Whisper-NEURAL, which adapts Whisper, an encoder-decoder A...

---

### 12. Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate

**Authors:** Mathis Immertreu, Achim Schilling, Thomas Kinfe, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37772v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37772v1)

**Summary:** Animals remember where they found water and return when thirsty. Such behaviour requires integrating information about the external world and the body's internal state. Whether model-free reinforcement learning agents spontaneously develop such interacting representations remains largely unexplored. We probed and edited the recurrent state of agents trained to survive in a partially observable multi-agent environment under a homeostatic reward. The state encoded the agent's bodily condition, pos...

---

### 13. From Semblions to Language in the Motivated Emotional Mind Model

**Authors:** Wieslaw L. Galus, Vladimir Veselov

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37634v1)

**Summary:** We extend the Motivated Emotional Mind (MEM) model to describe cognitive and communicative development in embodied agents. Semblions, hierarchical associative memory structures, link sign forms to sensory content, context, needs and possible actions. The model addresses meaning acquisition, representational reconstruction, role binding, partner modelling and the transmission of conventions. We distinguish executive and representational closure and define thresholds for loss of stability, effecti...

---

### 14. A witness of nonclassical information integration in artificial and living systems

**Authors:** Daniele Faccio

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37608v2) | 📄 [PDF](https://arxiv.org/pdf/2612.37608v2)

**Summary:** A defining feature of many complex systems, from biological brains to artificial neural networks, is their ability to combine information distributed across their constituent parts into a coherent whole. Integrated information seeks to quantify this collective property. A fundamental question then is whether quantum mechanics allows physical systems to integrate information in ways that are inaccessible to classical systems with equivalent local resources. Establishing the presence of quantum pr...

---

### 15. Plasticity, dynamical stability, and criticality as distinct coordinates of change

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37466v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37466v1)

**Summary:** Whether a contextual input changes a system depends not only on its direction and magnitude but also on the system's capacity to respond. I argue that this capacity requires three distinct coordinates: plasticity, the inverse of the configurational constraint on reconfiguration, dynamical stability, describing how rapidly perturbations decay or grow, and position relative to criticality, indicating the system's collective organization relative to change. Analytical results on network models of c...

---

### 16. The other side of plasticity: when change turns inside

**Authors:** Igor Branchi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37413v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37413v1)

**Summary:** Plasticity is defined as inverse configurational constraint. When all structural coefficients keep their relative proportions, higher plasticity lowers every positive finite structural barrier that separates the current state of a system from its alternatives. This is only one side of its effect. The same constraint also limits partial alternatives, in which a part of the system changes functional state while the rest retains its own. Here I show that, under the same condition, the barriers towa...

---

### 17. Correlation structures in English through the lens of large language models

**Authors:** Colin Scheibner, Lindsay M. Smith, William Bialek

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37392v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37392v1)

**Summary:** The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For...

---

### 18. Probing the Representational Structure of Food and Social Craving in the Human Brain

**Authors:** Anna Palatkina, Jie Mei

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37204v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37204v1)

**Summary:** Fasting and social isolation can each induce state-specific cravings. Previous studies have investigated if food cues after fasting and social cues after isolation elicit similar neural activations in midbrain. How these states shape the relationships among neural representations of different visual cues across various brain regions remains unclear. We reanalyzed fMRI data from a cohort of 32 participants who viewed food, flowers and social cues following baseline, fasting and social isolation s...

---

### 19. A systems-level perspective on C. elegans sensorium through entropy triangles and concept lattices

**Authors:** Emma Reyner-Fuentes, Carmen Peláez-Moreno, Francisco J. Valverde-Albacete

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36894v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36894v1)

**Summary:** Caenorhabditis elegans encodes diverse chemicals with eleven sensory neuron pairs through graded, distributed responses that vary with stimulus intensity. How this code is organized remains unclear. Analysis requires tracking each stimulus and neuron across response strengths.   We introduce CLasIC (Concept Lattices as Information Channels), a neuro-symbolic framework that treats each K-Formal Concept Analysis lattice as an information channel from odorants to neurons. Varying the threshold of e...

---

### 20. Does deterministic inversion of diffusion models reproduce human brightness illusions?

**Authors:** Naoyuki Awano

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36202v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36202v1)

**Summary:** Many brightness illusions have been explained by difference-of-Gaussians (DoG) models, which predict their direction, size dependence and spatial form. Diffusion models have been reported to change images in the direction of these illusions during deterministic inversion. Stimuli of six illusions were inverted with ten diffusion models (diffusion and flow-matching formulations, in latent and pixel space), and decoded luminance changes were evaluated against five criteria: human direction, magnit...

---

### 21. Inductive Biases in Natural Systems

**Authors:** Michael J. Tarr

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36167v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36167v1)

**Summary:** Contemporary AI has achieved remarkable progress through scale and empirical trial and error, yet this paradigm leaves models to learn computational solutions from scratch for problems that evolution has already solved. Natural intelligence takes a different path, distilling evolutionary adaptations into genetically encoded inductive biases that shape neural architecture and guide experience-dependent learning. Here, I examine four biological forms of inductive bias and their implications for ar...

---

### 22. Active 3D Visuomotor Problem-Solving: Block-Copying Revisited

**Authors:** Markus D. Solbach, Mohit Goyal, Sakar Khattar, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36156v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36156v1)

**Summary:** Although humans and now machines (let alone many animals) can perform interesting and useful visual tasks using single images as the only input, the full breadth of human visual intelligence depends on our dynamic connection with the physical world around us. We both visually probe our 3D world and manipulate its spatial geometry depending on how we seek to achieve our goals. This study, extending the seminal work of the Ballard-Hayhoe lab and collaborators, investigates human visual problem-sol...

---

### 23. Collective Field Theory of Neural Systems.III. Nonequilibrium Collective Dynamics and Phase Organization

**Authors:** Byung Gyu Chae

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36129v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36129v1)

**Summary:** Biological neural systems exhibit collective dynamics, including oscillations, temporal coherence, and dynamical transitions across diverse scales. Building on the theory of collective neural order in Part I and internal structural dynamics in Part II, we extend Cognitive Field Theory to nonequilibrium collective dynamics and phase organization. From microscopic neural dynamics with nonreciprocal interactions, we derive a collective field theory with a matrix-valued memory kernel and frequency-d...

---

### 24. When Good Brain Predictors Make Bad Brain Controllers: A Regression Theory of Prediction-Control Dissociation

**Authors:** Binxu Wang, Jacob S. Prince, Margaret S. Livingstone, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.36122v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36122v1)

**Summary:** Deep neural networks are increasingly used both as encoding models of visual cortex and as controllers that synthesize images to drive neural responses toward desired states. Recent in vivo experiments reveal a striking dissociation: models with nearly identical held-out accuracy can generate qualitatively different stimuli and differ sharply in control; across models, control performance is more closely associated with input-gradient structure than with predictive accuracy. We develop a geometr...

---

### 25. Motivated Emotional Mind: Selective Reactivation of Sensory Maps

**Authors:** Vladimir Veselov, Wieslaw L. Galus

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.36029v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36029v1)

**Summary:** Within the Motivated Emotional Mind (MEM) model, we investigate a circuit inspired by the organisation of the visual cortex. It connects a lower-level sensory map, as in primary visual cortex, to a higher-level population that integrates object features. The feedforward pathway conveys sensory signals, and descending projections can reactivate a pattern corresponding to a learned feature. We derive a two-level feedback model with delay from the MEM equations and identify the threshold at which t...

---

### 26. Why a conscious workspace might benefit from quantum memory

**Authors:** Christoph Simon

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.37411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37411v1)

**Summary:** Quantum entanglement has been proposed as a physical basis for the unity of conscious experience. I suggest that the same entangled state could serve as working memory in a conscious workspace. I propose that the workspace uses this memory to recognize patterns in recent changes that can direct attention and thereby guide action. I illustrate this possibility with a task called distributed Fourier sampling. The memory encodes an earlier observation. When a new observation arrives, the readout re...

---

### 27. A Lumped-Element Middle-Ear and Cochlear Model of Middle-Ear Muscle Reflex Dynamics

**Authors:** Morgan Thienpont, F. Deloche, P. Devolder, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34580v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34580v1)

**Summary:** The middle-ear muscle reflex (MEMR) contributes to auditory processing and protection, yet its mechanics, dynamics, and impairments remain incompletely understood. To close the gap between MEMR observations and its generators, this study presents an integrated computational framework that extends a one-dimensional transmission-line model of the cochlear mechanics and auditory nerve with a lumped-element middle-ear model to simulate and investigate MEMR dynamics. The MEMR-induced change in stapes...

---

### 28. Universal Brain Model: scaling a single architecture across recording devices

**Authors:** Hubert Banville, Stéphane d'Ascoli, Simon Dahan, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34411v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34411v1)

**Summary:** Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), f...

---

### 29. Neuroforecasting Advertising Liking with Predicted Brain Responses

**Authors:** Jigyasa Chand, Peeyoosh Keshava, Shivam Shivam

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34332v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34332v1)

**Summary:** Neuroforecasting uses brain responses measured in small groups to predict population-level outcomes, but it requires scanning people for every stimulus. Brain-encoding foundation models now predict fMRI responses directly from a stimulus, which could remove that requirement. We ask whether such predicted responses forecast audience response out of sample, and what they add beyond the stimulus features from which they are computed. Using TRIBE v2 on 646 Super Bowl advertisements (2016-2026), we f...

---

### 30. A generalisable foundation model of human electrophysiology with a shared cortical representation

**Authors:** Qinfan Xiao, Zheqi Yuan, Jimin Zhuang, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.34320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.34320v1)

**Summary:** Electroencephalography (EEG), magnetoencephalography (MEG) and intracranial electroencephalography (iEEG) provide different projections of the same underlying cortical activity. Limited data and scarce annotations constrain modelling within any single recording system, while aligning recordings across systems traditionally requires biophysical source models built from costly individual anatomy. These obstacles hinder generalisable representation learning across diverse subjects, devices and moda...

---

### 31. Space, time, energy, and data: A multi-resource cost framework for neural computation

**Authors:** Eivinas Butkus, Jascha Achterberg, Vijay Balasubramanian, et al.

**Published:** 2026-12-21

🔗 [Paper](http://arxiv.org/abs/2612.33923v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33923v1)

**Summary:** Intelligence can be defined as the ability to achieve goals with limited and costly resources. There are four broad categories of computational resources: space, time, energy, and data. Understanding how limited resources shape natural intelligence is key to explaining brain computation. Understanding how brains achieve so much with so little would also help us build more efficient AI. Cognitive computational neuroscience has typically optimized neural network models according to task performanc...

---

### 32. Diagnosing mean-field reductions of spiking networks with machine learning: from single-neuron fits to network forecasts

**Authors:** Yannaël Bossard, Axel Even, Hugo M. Martin, et al.

**Published:** 2026-12-20

🔗 [Paper](http://arxiv.org/abs/2612.33347v1) | 📄 [PDF](https://arxiv.org/pdf/2612.33347v1)

**Summary:** A transfer function that predicts single-neuron firing more accurately can give a worse forecast of population activity. We traced this reversal by replacing parts of a first-order mean field with small neural networks and testing four-second forecasts of excitatory and inhibitory firing rates and mean adaptation in a recurrent network of adaptive exponential integrate-and-fire neurons. At matched mean input rates, isolated excitatory neurons fired more slowly when we replayed recorded synaptic ...

---

### 33. A DNA rhapsody on data storage and processing

**Authors:** Peter R. Cook

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.32142v1) | 📄 [PDF](https://arxiv.org/pdf/2612.32142v1)

**Summary:** I compare information processing in DNA and computers. The potential coding capacity of our reference genome is arguably beyond the limit of everyday comprehension as it is just one of many billions of possible sequences. DNA can store thousands of more bytes per gram than silicon using a billionth of the energy, some DNA frozen two million years ago is so stable it still encodes an entire ecosystem, and our germline mutation rate is tiny. Silicon's edges are data-transfer speed and programming ...

---

### 34. Sharp stability constants of the weighted mean equation on an interval

**Authors:** Adam Y. Shavit

**Published:** 2026-12-19

🔗 [Paper](http://arxiv.org/abs/2612.31835v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31835v1)

**Summary:** In a symmetric loudness match, a listener sets one tone, played to both ears, to sound as loud as two tones split between the ears. Suppose the listener's loudness scale averages each match with a fixed ear weight $η$. Then a candidate scale that misses every match by at most $\varepsilon$ lies within $C(η)\,\varepsilon$ of some straight-line function of the listener's scale. The smallest such factor $C(η)$ is the stability constant of the weighted mean equation on a bounded interval, the range ...

---

### 35. edgeofpy: a Python toolbox for measuring the distance to criticality in brain dynamics

**Authors:** Jordan O'Byrne, Karim Jerbi

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.31634v1) | 📄 [PDF](https://arxiv.org/pdf/2612.31634v1)

**Summary:** The hypothesis that the brain operates near a critical point, poised between order and disorder, has motivated many ways of measuring how close neural activity lies to such a transition. These measures come from separate traditions (neuronal avalanches, the edge of chaos, the edge of synchrony, covariance-based stability and maximum-entropy models), and each has its own software, conventions and pitfalls, which makes results hard to compare and easy to misread. Here we present edgeofpy, an open-...

---

### 36. Critical Period Order Shapes Representational Learning in Connected Sensory Pathways

**Authors:** Jonathan Kubik, Devon Jarvis, Jie Mei

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.36985v1) | 📄 [PDF](https://arxiv.org/pdf/2612.36985v1)

**Summary:** During development, the primary somatosensory, auditory and visual cortices undergo critical periods of heightened plasticity, during which they are strongly shaped by sensory experience. Strikingly, the order in which different sensory cortices mature is conserved across a wide range of species. Using artificial neural networks with predictive local learning rules, we show that feedforward connections between sensory areas can cause destructive interference, which is mitigated if the area with ...

---

### 37. Does Claude possess a conscious global workspace? A commentary on "Verbalizable Representations Form a Global Workspace in Language Models" (Gurnee et al., Anthropic)

**Authors:** Stanislas Dehaene, Lionel Naccache

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.30393v1) | 📄 [PDF](https://arxiv.org/pdf/2612.30393v1)

**Summary:** Inspired by the neuroscientific theory of a global neuronal workspace (GNW), Gurnee et al. report the discovery, within a band of intermediate layers of a large language model, of a reportable subframe called "J-space" with several points of close similarity to the human GNW. We describe those parallels, discuss their limits, and propose several additional tests inspired by cognitive neuroscience findings. We close by stressing that, although the machine approximates the functional architecture ...

---

### 38. Data-Enabled Local Reach-Avoid Control Near Saddle Equilibria with a Neuronal Interpretation

**Authors:** Ábel Ságodi, Joshua L. Pughe-Sanford, Xuehao Ding, et al.

**Published:** 2026-12-18

🔗 [Paper](http://arxiv.org/abs/2612.29830v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29830v1)

**Summary:** Control is often most valuable precisely where autonomous dynamics are most fragile, and neighborhoods of saddle equilibria provide a canonical local setting in which small perturbations can redirect trajectories toward qualitatively different futures. We study a local stochastic reach-avoid control problem near a saddle equilibrium with a single unstable mode. The objective is to steer trajectories toward a desired region along the unstable coordinate while avoiding escape to the opposite side ...

---

### 39. Across-Brain Rhythms

**Authors:** Nicolás Hinrichs, Merle Fairhurst, Benjamin Rieger, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29661v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29661v1)

**Summary:** Neural oscillations are usually studied within single brains, yet human behaviour unfolds between them. Hyperscanning shows that partners converge and diverge in language, movement, physiology and neural activity, but its inter-brain synchrony is measured in 27 ways across 215 studies and can arise from shared input or similar behaviour alone. A single synchrony value says little about where partners are coupled or how. We argue that partners can converge at one level, neural, autonomic, behavio...

---

### 40. Which Stimuli to Scan? Small Image-Set Selection for Image-to-fmri Encoder Training

**Authors:** Navve Wasserman, Roman Beliy, Alex Nguyen, et al.

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.29576v1) | 📄 [PDF](https://arxiv.org/pdf/2612.29576v1)

**Summary:** Functional MRI (fMRI) offers a powerful way to study human visual perception. Recently, Image-to-fMRI encoders trained on hundreds of participant-specific image--fMRI pairs were shown to accurately predict the participant's fMRI response to new images. However, collecting such extensive training data is often infeasible due to high scanning costs and the limited availability of participants. Achieving higher accuracy with smaller training sets would substantially broaden the applicability of the...

---

### 41. Intracranial recordings from different subjects as a geometry prior for reading natural sounds from human fMRI

**Authors:** Omer Shalev, Yuval Tamir

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28496v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28496v1)

**Summary:** Intracranial recordings resolve neural populations that functional MRI blurs, but they come from few patients with sparse electrode coverage. Here, we ask whether a description of natural sounds taken from electrocorticography (ECoG) in one group of people helps to read the same sounds from fMRI in another. We used public data: 15 response components from 272 electrodes in 15 patients, and the fMRI responses of 10 volunteers to the same 165 sounds. Every test was scored on sounds left out of fit...

---

### 42. Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share

**Authors:** Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.28320v1) | 📄 [PDF](https://arxiv.org/pdf/2612.28320v1)

**Summary:** Language models can predict neural activity recorded during reading, and this is frequently interpreted as evidence that models and human brains process language in similar ways. However, prediction alone does not explain what is being shared. We therefore ask which model features are responsible for this predictive alignment, testing the question at the word level where semantic effects can be distinguished from sentence-level topic. We evaluate Pythia and Gemma-3 against word-level EEG recorde...

---

### 43. Heterogeneous Delays Bias Bump Stability While Preserving a Continuous Attractor

**Authors:** Noah Parks, Zachary P. Kilpatrick

**Published:** 2026-12-17

🔗 [Paper](http://arxiv.org/abs/2612.27747v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27747v1)

**Summary:** Propagation delays arise in neural circuits from the finite speed of membrane and synaptic signaling. Circuit models typically take delays to be uniform or to depend on the distance between neurons, which preserves translation symmetry. However, the heterogeneous topography of neural architecture may impose more intricate propagation delay relationships. We study a neural field whose coupling delay depends on the positions of both presynaptic and postsynaptic neurons, and we ask how this heterog...

---

### 44. Neuron Order Can Create Apparent Topology Effects in Lempel-Ziv Perturbational Complexity

**Authors:** Farbod Bigdeli, Ishfaq Ahmad

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27438v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27438v1)

**Summary:** Background: The Lempel-Ziv (LZ) complexity of binarized multichannel activity is widely used to compare brain states. It is also the core step of the original Perturbational Complexity Index (PCI). Because LZ parses a one-dimensional sequence, the neuron-by-time matrix must be flattened; consequently, the results may depend on row order. Yet channel and neuron numbers often follow how data were recorded or created. This raises the question of whether row order can create apparent effects of netw...

---

### 45. Are we aligned yet?

**Authors:** Shiyun Dong, Minh Vu Pham, Jie Mei

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.27075v1) | 📄 [PDF](https://arxiv.org/pdf/2612.27075v1)

**Summary:** Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels...

---

### 46. Human brain maps shape psychological response profiles in LLMs

**Authors:** Leo Chi U Seak, Veith Weilnhammer, Raymond J. Dolan

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26929v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26929v1)

**Summary:** Can human brain maps guide how a large language model answers psychological questionnaires? Using a fixed brain encoder, we trained adapters to align predicted brain responses to neutral text with cortical maps derived from functional neuroimaging studies. We supplied no questionnaire items or example answers during training. Maps associated with depression and anxiety each increased symptom endorsement on both questionnaires, with little change on an empathy questionnaire. The depression effect...

---

### 47. Learning to forecast time series independently of the observer

**Authors:** Divyansh Gupta, Robert L. Peach, Adam Gosztolai

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26736v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26736v1)

**Summary:** Complex spatiotemporal patterns in nature often settle onto attractors, leaving an imprint on many system variables. To forecast unseen patterns, current dynamical systems and machine learning models are trained on large, diverse datasets, fine-tuned or given large contexts during inference. Here we introduce observation equivariance, a novel generalisation principle for forecasting models. Observation-equivariant models are symmetric with respect to changes to the observed variables of an under...

---

### 48. When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory

**Authors:** José R. Portillo, Fernando Soler-Toscano

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26452v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26452v1)

**Summary:** Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems...

---

### 49. Spike Train Spotting: a novel method to infer synaptic connectivity in brain organoids

**Authors:** Gregorio Rebecchi, Moses Mugonza, Gilles Scarella, et al.

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.26256v1) | 📄 [PDF](https://arxiv.org/pdf/2612.26256v1)

**Summary:** Background Inferring synaptic connectivity from extracellular spike train recordings is a challenge in neuroscience, with direct implications for understanding how neural circuits learn, adapt, evolve. High-density microelectrode arrays (HD-MEAs) now enable to record hundreds to thousands of neurons simultaneously, yet the problem of reliably reconstructing the underlying connectivity from such data remains open New method We develop a new connectivity inference method based on Hawkes processes ...

---

### 50. ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series

**Authors:** Jun Ye, Yuting Li

**Published:** 2026-12-16

🔗 [Paper](http://arxiv.org/abs/2612.25973v1) | 📄 [PDF](https://arxiv.org/pdf/2612.25973v1)

**Summary:** Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer,...

---

## stat.ML

**50 papers**

### 1. Distance based feature selection for microRNA-cancer classification

**Authors:** Aljosa Marjanovic, Annika Betken, Catharina Gerarda Maria Groothuis-Oudshoorn, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41404v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41404v1)

**Summary:** MicroRNA (miRNA) expression profiles are of interest as potential cancer biomarkers, but the large number of measured miRNAs and the need to consider combinations of features make informative panel selection challenging. We develop a geometry-driven feature selection framework that can be used to find subsets of miRNAs with significant distributional differences between groups in case/control studies. The method maximizes separation in the original feature space by comparing within-class and bet...

---

### 2. Improved Analysis of Stein Variational Gradient Descent

**Authors:** Zijian Liu, Soumyadip Ghosh, Yingdong Lu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41400v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41400v1)

**Summary:** Stein Variational Gradient Descent (SVGD) is a particle-based variational inference method that transports a collection of particles toward a target distribution through deterministic interacting updates. Existing convergence analyses of SVGD can broadly be divided into two regimes: Mean-Field SVGD, which studies the population (infinite-particle) limit of the algorithm, and Finite-Particle SVGD, which directly analyzes the practical algorithm with finitely many interacting particles. Despite su...

---

### 3. Text-assisted conformal causal inference for randomized trials with missing outcomes

**Authors:** Liangbo Lyu, Tom Hongyi Liu, Fan Li, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41200v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41200v1)

**Summary:** Unstructured text is increasingly available in randomized trials but is rarely used in standard analyses, largely because it cannot be directly incorporated into conventional regression models. Motivated by the Brighten Study, which collected baseline text on study motivations, we develop a conformal causal inference framework that leverages text covariates to construct prediction intervals for individual treatment effects in randomized trials with missing outcomes. Text information is incorpora...

---

### 4. Safely Optimal: Pure Exploration in Bandits with Unknown Linear Constraints

**Authors:** Udvas Das, Achraf Azize, Debabrota Basu

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41198v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41198v1)

**Summary:** In sequential decision-making tasks, such as adaptive clinical trials, we aim to identify a reward-maximising policy over possible decisions while abiding by safety and resource constraints, which might not be known a priori. We study these problems in terms of identifying a safe and optimal policy with a fixed confidence level in the multi-armed bandit setting, where pulling each arm yields correlated, noisy reward and cost signals. First, we characterise the statistical instability of exactly ...

---

### 5. Cross-conformal Gaussian process regression with locally adaptive prediction intervals for reliable data-driven electric motor design

**Authors:** Dimitrios Loukrezis

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.41079v1) | 📄 [PDF](https://arxiv.org/pdf/2612.41079v1)

**Summary:** Surrogate models replace expensive simulations in electric motor design, making their predictive uncertainty a reliability concern. This work combines Gaussian process (GP) regression with cross-conformal prediction based on the CV+ method, including its jackknife+ specialization, which guarantees distribution-free, finite-sample coverage while using all data for training and calibration. For locally adaptive intervals, nonconformity scores are normalized by either the GP predictive standard dev...

---

### 6. Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents

**Authors:** Yannick Limmer

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40924v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40924v1)

**Summary:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking. Yet a correct guess earns as much as a decision based on evidence, and rare denials give the agent few opportunities...

---

### 7. Non-crossing prediction intervals with kernel sum-of-squares

**Authors:** Sébastien Da Veiga, Louis Allain

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40814v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40814v1)

**Summary:** Prediction intervals should cover the response at a desired level while remaining as narrow as possible.   Existing approaches either target coverage through a relaxed loss, at the risk of crossing intervals, or through hard constraints, at the cost of full coverage or an extra calibration step.   In this work, we introduce a kernel sum-of-squares framework that guarantees non-crossing intervals by design, covering both centered intervals around a given point prediction and a new non-centered mo...

---

### 8. PC-LeanQR: Partially Collapsed Lean Gibbs Sampling for High-Dimensional Quantile Regression

**Authors:** Jiahao Wu, Shanshan Qin, Archer Gong Zhang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40790v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40790v1)

**Summary:** Bayesian quantile regression provides a rigorous probabilistic framework to model quantile-specific predictor effects and quantify their uncertainty. In this article, we propose PC-LeanQR, a computationally efficient Bayesian method for high-dimensional quantile regression. The method integrates a continuous spike-and-slab prior with a partially collapsed thinned Gibbs sampler to achieve both computational scalability and estimation accuracy. The sampler targets a thinned joint posterior that re...

---

### 9. Score-Only Sampling with Squared-Logarithmic Query Complexity

**Authors:** Qihui Ge, Zhihua Zhang

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40584v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40584v1)

**Summary:** We study sampling using estimates of the scores of Gaussian-smoothed data distributions, with mean-square error measured under the true smoothed distributions. For any target on $\mathbb R^d$ with a known finite second-moment bound $M_2^2$ and any $0<δ<\frac 14$, we construct a sampler with deterministic query complexity $O\!\left(dL+\min\left\{d,D_*+L\right\}L^2\right)$, where $L=\log\frac{ed(1+M_2^2)}δ$ and $D_*\in[1,d]$ bounds the covering parameter at the final noise level. The output has an...

---

### 10. Beyond Exchangeability: A Comprehensive Benchmark of Conformal Prediction Under Covariate Shifts

**Authors:** Yimin Zhao, Rui Wang, Jiuyao Lu, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40461v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40461v1)

**Summary:** Conformal prediction provides distribution-free uncertainty quantification under exchangeability, but adapting to covariate shift introduces additional assumptions and estimation challenges. Existing methods are typically evaluated in isolated, favorable regimes and rely on distinct theoretical guarantees, making it difficult for practitioners to identify appropriate strategies without a systematic comparison. Accordingly, we benchmark several methods for conformal prediction under covariate shi...

---

### 11. Efficient Randomized Sampling for Linear Bandits with Optimal Minimax Regret

**Authors:** Aditya Gopalan

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40460v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40460v1)

**Summary:** We give algorithms inspired by Thompson sampling that achieve $O(d\sqrt{n})$ regret over $n$ rounds for stochastic linear bandits with arbitrary compact action sets in $\mathbb{R}^d$. This matches the minimax lower bound and closes a longstanding gap between the best known frequentist expected regret guarantees for linear Thompson sampling with inflated perturbations, of order $\widetilde{O}(d^{3/2}\sqrt{n})$, and the minimax rate. Our algorithms retain the computational simplicity of Thompson s...

---

### 12. Densely Annealed Importance Sampling: Asymptotic Normality, Adaptive Schedules and Parallel-in-Time Implementation

**Authors:** Arqam Rizwan Patel, Trevor Campbell, Alexandre Bouchard-Côté

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40430v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40430v1)

**Summary:** The exponential efficiency gains of annealing for normalizing constant estimation depend on scaling of the number of annealing steps, T, with problem difficulty. However, practical implementations and convergence guarantees for annealed importance sampling (AIS) focus on the number of particles instead. We introduce densely annealed importance sampling (DAIS), a variant of AIS that systematically scales only T, and rigorously study its convergence. Without assuming perfect transitions, we prove ...

---

### 13. Directed Kernel Regression of Gradient Boosted Decision Tree Margins for Spatiotemporal Forecasting

**Authors:** Ethan K. Waters, Kerrie Mengersen, Mahdi Abolghasemi, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40352v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40352v1)

**Summary:** Gradient Boosted Decision Trees (GBDTs) perform strongly on tabular data but typically assume that observations are independent and any latent structure in the data will be captured by the features. However, this is often inadequate in spatiotemporal contexts since it overlooks predictive information contained in nearby observations in space and time. We propose KERnel Margin Informed Trees (KERMIT-Boost), a spatiotemporal adaptation of Extreme Gradient Boosting (XGBoost). KERMIT-Boost applies k...

---

### 14. Minimax Optimal Regret for Bandits with Multiple Optimal Arms

**Authors:** Kaixuan Ji, Qiwei Di, Qingyue Zhao, et al.

**Published:** 2026-12-24

🔗 [Paper](http://arxiv.org/abs/2612.40129v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40129v1)

**Summary:** We study multi-armed bandits with multiple optimal arms, a setting motivated by practical decision-making applications in which many candidates perform equally well. For $K$-armed bandits with $A$ optimal arms over horizon $T$, the minimax regret is known to be $\widetildeΘ\Big(\frac{K-A}{\sqrt{KA}}\sqrt{T}\Big)$, but the gap between the existing upper and lower bounds can be as large as a $\log^{3/2} T \log^{1/2} K$ factor. In this paper, we close this gap. We first propose two novel algorithms...

---

### 15. Detecting Co-Occurring Causes of Non-Stationarity with Statistical and Topological Features

**Authors:** İsmail Güzel, Ceylan Yozgatlıgil

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39945v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39945v1)

**Summary:** In this study, we examine whether topological features help distinguish trends, structural breaks, changes in volatility, and anomalies when they occur together in a time series. We formulated the problem as a multi-label classification task and trained a binary detector for each of eight mechanisms. Using 36,000 simulated series in 72 classes, we assessed how detection accuracy varied with the number of co-occurring mechanisms. We compared models trained on TSFresh features alone with models th...

---

### 16. Learning with Erasures

**Authors:** Yiwen Kou, Yimeng Wang, Raghu Meka

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39885v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39885v1)

**Summary:** We study learning with erasures, where each training sample reveals its label and a random subset of its input coordinates. Each coordinate is retained independently with probability $q$, and the goal is to predict on fully observed inputs. Which concept classes can be learned from polynomially many such samples, and which admit polynomial-time algorithms? We answer these questions for halfspaces with margin $γ$ on the unit ball in $\mathbb{R}^d$. For fixed $q\in(0,1)$ and constant accuracy and ...

---

### 17. Positive polynomials on the sphere: average-case degree bounds for sum-of-squares representations

**Authors:** Lorenzo Baldi, Khazhgali Kozhasov, Lucas Slot

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39852v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39852v1)

**Summary:** We propose a new probabilistic approach for studying sum-of-squares (SOS) representations of positive polynomials on the unit sphere. We combine techniques from random real algebraic geometry with existing degree bounds for SOS representations in the worst-case and generic regimes to obtain the first asymptotic results on the average-case complexity of SOS representations under a fixed-dimensional Gaussian model. The applied counterpart of our results is an average-case analysis of the convergen...

---

### 18. Kernel conditional factor models

**Authors:** Christophe Beney, Damir Filipovic

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39817v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39817v1)

**Summary:** In a conditional factor model, the loadings of asset returns on the factors are functions of asset characteristics. Instrumented principal component analysis (IPCA) takes linear loadings and a fixed number of factors. We learn the loadings, the factors and their number jointly from a panel of characteristics and returns. The loadings are functions in a reproducing kernel Hilbert space, and the estimator solves a convex problem with a trace norm penalty. A representer theorem reduces this problem...

---

### 19. Which Observations Should AI Label? Optimal Query Strategy for Optimal Statistical Inference

**Authors:** Jiawei Shan, Chi-Shian Dai, Jiwei Zhao

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39758v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39758v1)

**Summary:** Synthetic labels generated by AI models are increasingly used to enhance statistical inference when gold-standard labels are scarce. However, obtaining synthetic labels at scale can be prohibitively expensive or time-consuming, especially when the unlabeled pool is massive and the label generation involves processing unstructured data such as images or texts. How to make the best use of a limited query budget, namely which units to query and how to use the resulting synthetic labels, remains lar...

---

### 20. Calibration Without a Calibration Set: Analytic Leave-One-Out Temperature Scaling for Ridge Classifiers

**Authors:** Farhad Pourkamali-Anaraki, Nisar R. Ahmed

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39656v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39656v1)

**Summary:** Ridge classifiers provide an analytic approach to adapting pretrained models to downstream classification tasks by learning a linear prediction head through regularized least squares on frozen feature representations. However, applying softmax directly to their class scores can produce substantially underconfident predictions, even when classification accuracy is high. To address this problem, we propose an analytic calibration framework that requires no separate calibration set. The framework r...

---

### 21. Trajectory-Adaptive Stopping Rules for Muon and its Variants

**Authors:** Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39558v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39558v1)

**Summary:** We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of ...

---

### 22. Renewable sparse tensor-on-tensor regression with modewise subspace correction

**Authors:** Wenxing Guo, Linglong Kong, Bei Jiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39497v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39497v1)

**Summary:** Low-rank tensor regression reduces coefficient complexity but leaves the quadratic storage cost of historical Gram matrices unresolved. We propose modewise renewable tensor regression with subspace correction (MRT-SC) for sparse tensor-on-tensor regression with streaming data. Combining additive modewise second moments with empirical Gram actions on a fixed multilinear subspace yields a positive semidefinite Gram surrogate that preserves the loss and gradient along retained directions, maintains...

---

### 23. Learning Theory of Mini-Batch SGD for Two-Layer Kolmogorov-Arnold Networks

**Authors:** Puyu Wang, Junyu Zhou, Philipp Liznerski, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39443v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39443v1)

**Summary:** In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases. We establish general reference-point bounds for both optimization and population risk. The analysis combines refined control of stochastic gradient fluctuations, which ensures trajectory localization, with localized on-aver...

---

### 24. Active Estimation and Inference for Logistic Regression with Imbalanced Data

**Authors:** Lehao Fu, Yang Ning

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39416v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39416v1)

**Summary:** We study logistic regression with a vanishing minority class proportion $δ$ when covariates are available for a pool of $N$ observations but only $n$ labels can be acquired in expectation. We propose a two-stage active sampling algorithm that first obtains a pilot estimator from a random sample and then samples observations from an active set near the estimated Bayes decision boundary. Our results reveal that active sampling substantially alleviates the degeneracy of the Fisher information under...

---

### 25. Least Squares for Robust Value Function Learning

**Authors:** Hao Cheng, Lican Kang, Jerry Zhijian Yang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39376v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39376v1)

**Summary:** In this work, we study robust optimal action-value function estimation from offline observations on continuous state and action spaces. The unknown transition kernel prevents direct evaluation of the robust Bellman operator. We propose a framework that separates conditional transition modeling from robust value learning. A conditional diffusion model learns the nominal transition distribution, and samples from the fitted model are used to construct empirical robust Bellman operators for Kullback...

---

### 26. A New Definition of True Negatives in Multiclass Classification

**Authors:** Spencer Angus Thomas

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39271v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39271v1)

**Summary:** In classification tasks, a true negative (TN) is defined as an instance correctly identified as not pertaining to the target class. This conventional definition is sufficient for binary cases, though when extending to multiclass problems is unreliable and inflates TN-based performance scores. We demonstrate with a range of classification models and datasets that non-TN based metrics decrease with increasing number of classes, while TN-based performance metrics remain near constant due to increas...

---

### 27. Bounded-Memory Dirichlet Process Posterior Sampling: Logarithmic Regret Where Parametric Approximations Stall

**Authors:** Sumit Vashishtha, Odalric-Ambrym Maillard

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39248v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39248v1)

**Summary:** Thompson Sampling achieves logarithmic frequentist regret in conjugate exponential families, yet real-world bandit rewards are often multimodal, heavy-tailed, or lack known support bounds. In these settings, parametric Laplace approximations frequently freeze on suboptimal arms, whereas Non-Parametric Thompson Sampling (NPTS) and full-history Dirichlet Process Posterior Sampling (DPPS) require linear $\mathcal{O}(t)$ per-step computation and, for NPTS, a known reward upper bound. We first clarif...

---

### 28. Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?

**Authors:** Nicholas Chen

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39205v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39205v1)

**Summary:** AI agents increasingly propose scientific experiments, and scientists often decide which ones to pursue before outcomes are available. One criterion for delegating this review to a model is whether it agrees with a scientist as often as two independent reviews by that scientist agree with each other. We show that this criterion can certify a worse decision rule while rejecting a perfectly accurate one. We study a reviewer who sometimes correctly identifies whether an experiment would produce a h...

---

### 29. Variance-Reduced Post-Training via Action-Level Behavior Policy Optimization

**Authors:** Jingkai Huang, Berkin Cilingiroglu, Tommaso Dreossi, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40903v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40903v1)

**Summary:** Policy gradient methods may suffer from high variance, which limits their sample efficiency. Existing variance-reduction techniques largely focus on estimator design under a fixed sampling policy. In contrast, we ask whether the action-sampling distribution itself, often left at the on-policy default, can be optimized to reduce policy gradient variance. We show that this default is in fact not variance-optimal even when the state distribution is held on-policy. To exploit this, we introduce Acti...

---

### 30. Probabilistic Robust Multi-Objective Bayesian Optimization via Path-wise Risk Measures of the Realized Front

**Authors:** Alireza Hosseinzadeh, Mauricio A. Álvarez, Richard Allmendinger

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39133v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39133v1)

**Summary:** Real-world optimization often involves multiple conflicting objectives that are highly sensitive to input perturbations and requires risk-averse guarantees. For expensive black-box objectives, Bayesian optimization is widely used, and its probabilistic robust multi-objective form commonly scores a set of designs by the hypervolume of the union of their multivariate value-at-risk (MVaR) sets. This study identifies two limitations of that score. Points within a single MVaR set are thresholds met b...

---

### 31. Binary Imbalanced Classification under Random Classification Noise

**Authors:** Dimitrios I. Diochnos, Keng-Hung Steven Lin, Ting-Hung Yu

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39080v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39080v1)

**Summary:** We study binary classification in Leslie Valiant's Probably Approximately Correct (PAC) model of learning with the additional requirements of establishing high recall and high precision. We do so when the training examples have been corrupted by random classification noise, as in the model of Angluin and Laird, and neither the noise rate $η<1/2$ nor the minority-class prevalence $p$ is known ahead of time. Under the assumption that a hypothesis space $\mathcal{H}$ of finite VC dimension is at le...

---

### 32. When Combining Sources Improves Estimation but Hurts Retrieval

**Authors:** Anuar Aimoldin, Ayana Mussabayeva, Yankai Chen, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39071v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39071v1)

**Summary:** Combining a few relevant examples with an independent source can improve our estimate of what to look for yet leave us with fewer relevant results. We study few-shot retrieval in a high-dimensional Gaussian model. In the large-pool limit, we show when competition from irrelevant records creates two thresholds in the fraction returned. Below the first, the examples alone maximize precision, while the weight best for estimation helps only above the second. In between, that weight hurts retrieval, ...

---

### 33. Distance to Drift for Financial Boundary Monitoring

**Authors:** Abdullah Karasan, Gerhard-Wilhelm Weber

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.39067v1) | 📄 [PDF](https://arxiv.org/pdf/2612.39067v1)

**Summary:** Effective financial monitoring should not only identify when a boundary is crossed, but also assess how close a series is to that boundary and how likely it is to reach it. To address this problem, we introduce the Distance to Drift, which connects the volatility-scaled distance of a series from its review boundary with crossing probabilities, the time to crossing and monitoring priorities. The approach combines a Brownian benchmark that provides analytical first-passage approximations with an a...

---

### 34. When Independent Noise Outranks Correlated Signal: Max-Selection Bias in Random Forests

**Authors:** Alison Durst, Benedikt Fröhlich, Merle Behr

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38959v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38959v1)

**Summary:** Random forests (RF) grow trees greedily, choosing at every node the candidate split with the largest impurity decrease. We show that this max-selection step is a source of bias when features are correlated, and that the bias carries over to feature-importance (FI) scores. Correlated features induce similar candidate impurity decreases and therefore compete for splits as though they were fewer, whereas independent features keep the advantage of nearly independent draws. Consequently, independent ...

---

### 35. Robust Operator Learning under Realistic Noise

**Authors:** Ramzi Dakhmouche, Lydia Aslanidou, Ivan Lunati, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38722v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38722v1)

**Summary:** Neural operators are transforming scientific computing, promising to compress hours of numerical simulation into milliseconds of inference across fluid dynamics, climate science, and biomedicine. Yet this promise quietly assumes something real instruments rarely deliver: clean, perfectly measured data. Sensor faults, motion artifacts, and environmental interference corrupt real measurements with heavy-tailed, spatially or temporally correlated noise. Here we show that robustness does not have to...

---

### 36. Regret Lower Bounds for Best-of-Both-Worlds Bandits under Self-Bounding Constraints

**Authors:** Masahiro Kato, Kei Nakagawa

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38682v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38682v1)

**Summary:** We study regret lower bounds for best-of-both-worlds bandits under a self-bounding constraint. For $K$ arms and $T$ rounds, the constraint requires regret to be at least the gap parameter $Δ$ times the expected number of selections of arms other than a fixed arm $i^*$ minus the corruption level $C$. When losses may depend on past actions, we prove a minimax lower bound of order $\sqrt{CS\log(TΔ/C)}$ over all policies for an intermediate range of $C$, where $S=(K-1)/Δ$. Our bound matches the lead...

---

### 37. Optimal Spend Perturbation for Campaign Budget Allocation

**Authors:** Eunseok Yang, Gibeom Kwon, Kyung-Min Kim

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38547v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38547v1)

**Summary:** An advertising budget allocator must learn how each campaign's value responds to spend as these responses drift over time. This learning requires exploration, which improves estimates of marginal returns but reduces short-term value. Existing bandit allocators set how much to explore through confidence widths or posterior spreads, which are not tied to what exploration costs or gains. We propose Optimal Spend Perturbation (OSP), which perturbs spend by zero-sum random amounts whose variances bal...

---

### 38. Optimal Sliced Wasserstein via Slicing Measures

**Authors:** Khai Nguyen

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38371v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38371v1)

**Summary:** Existing variants of sliced Wasserstein (SW) distances integrate the one-dimensional projected Wasserstein distance with respect to a slicing distribution over the projection function. As a result, they might form loose lower bounds of Wasserstein distance. We go beyond slicing distributions and consider a slicing measure, which is a nonnegative measure over the projection function that is only required to yield a lower bound of Wasserstein distance. We define Optimal Sliced Wasserstein (OSW) di...

---

### 39. Beyond Uniform Fisher Non-Degeneracy: Exploratory Compatible Regression for Policy Optimization

**Authors:** Ankur Naskar, Naman Saxena, Swetha Ganesh, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38297v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38297v1)

**Summary:** Global convergence analyses of policy gradient methods often rely on uniform Fisher non-degeneracy and strong function approximation assumptions. We show that a widely used combination of these assumptions, when imposed at every parameter, restricts the objective landscape and forces the objective to be constant when approximation error is zero. We relax these requirements by controlling average underestimation rather than mean-squared approximation error, and requiring the update estimation pro...

---

### 40. Threshold Kernels: How Discrete Jumps Govern Dense Low-Bit Training

**Authors:** Arian Eamaz

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38260v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38260v1)

**Summary:** A network with binary weights and activations has identical cross-entropy on two datasets at every weight setting. Yet straight-through training drives loss to zero on one, while loss on the other grows at least linearly in cumulative step size over an interval that lengthens with width. Backpropagation treats rounding as the identity, so an ignored input coordinate affects updates and gradient inner products reverse the ranking. Our threshold kernel predicts deployed loss in dense three-layer n...

---

### 41. Testing High-Dimensional Forecasts against Autoregressive Benchmarks

**Authors:** Hasan Fallahgoul

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38230v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38230v1)

**Summary:** Out-of-sample tests of whether many predictors improve on an autoregressive benchmark credit the larger model with the variance of its estimation noise. When the benchmark regresses on lags of the target, as the HAR does in volatility forecasting, the forecast weights depend on the innovations they multiply and the credit is miscentred. I integrate by parts in the standardised shocks of a GARCH recursion with Student-$t$ shocks and obtain a corrected forecast-encompassing statistic that has cond...

---

### 42. Robust Federated Newton Methods via Convex Hull Search

**Authors:** Yikai Xu, Zhao Chen, Christina Dan Wang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38183v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38183v1)

**Summary:** In modern massive data analysis, federated learning plays a critical role in enhancing scalability, efficiency and privacy protection. Heterogeneity and robustness are key aspects related to the accuracy and reliability of a federated learning algorithm. In this work, we first introduce the convex hull search method. The core technical insight in convex hull search is that we can reformulate the distributed Newton (or least-squares) problem with a convex hull constraint as a weight optimization ...

---

### 43. Stochastic Bandit Convex Optimization with Blocking Constraints

**Authors:** Ping Li, Canzhe Zhao, Yuko Kuroki, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38178v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38178v1)

**Summary:** We study stochastic bandit convex optimization with blocking constraints. After an action is selected, all actions within distance $\varepsilon$ become unavailable for the next $p-1$ rounds, where $p$ is the blocking period. Since repeatedly selecting a minimizer is, in general, infeasible, we measure regret against an offline benchmark defined by the infimum average loss over feasible cycles of $p$ actions. We show that the convexity of the loss function and the action set allows the search for...

---

### 44. Learning Gaussian Mixture Models using PSD Density Fitting

**Authors:** Sitan Chen, Alkis Kalavasis

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38154v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38154v1)

**Summary:** We study the problems of density evaluation and learning to sample from a mixture of $k$ Gaussian components in $d$ dimensions with unknown means and covariances, without any separation assumptions on the underlying mixture components. We give an algorithm that learns a density evaluator from i.i.d. samples drawn from the true Gaussian mixture model (GMM) with minimum weight $λ_{\min}$ within accuracy $\varepsilon$ in total variation distance using \[ d^{\mathrm{poly}(1/λ_{\min})\log(1/\varepsil...

---

### 45. The Price of Noise in Online Imitation Learning

**Authors:** Donghoon Lee, Hyeonwoo Gil, Shinjin Kang

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38141v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38141v1)

**Summary:** An expert can teach by example even if it makes mistakes. In online imitation learning, the learner attempts the task and asks the expert what to do in every situation it reaches. We let each answer come from a known corruption distribution with probability $η$ and ask how many episodes the learner needs to match the trajectories of the clean expert. Known guarantees grow with $H^2$ for the horizon $H$ or with the number $|Π|$ of candidate policies. Does the cost come from frequent mistakes or f...

---

### 46. TASK: Scalable Task-Aware Training Set Selection with Kernels

**Authors:** Youhui Ye, Liang Shi, Lanxin Xiang, et al.

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.38090v1) | 📄 [PDF](https://arxiv.org/pdf/2612.38090v1)

**Summary:** Large-scale datasets often contain many redundant or noisy samples, making training data selection important. We propose Task-aware Selection with Kernels (TASK), a scalable framework that selects training cases using kernel similarities. TASK learns selection weights through a kernel-based objective that balances sample representativeness and diversity across the candidate pool. To improve scalability, TASK builds a low-rank kernel approximation from a small set of landmark cases, yielding line...

---

### 47. A Mathematical Theory of Self-Transformation: Survival and Renewable Self-Revision in Physical Systems

**Authors:** Hossein Javidnia

**Published:** 2026-12-23

🔗 [Paper](http://arxiv.org/abs/2612.40819v1) | 📄 [PDF](https://arxiv.org/pdf/2612.40819v1)

**Summary:** A system can replace a vital component and keep working, yet exhaust the resources needed to replace it again. How does the requirement to remain ready for another change affect the probability of continued service? We study finite irreducible Markov systems with bounded, ordered transfers and access to fully funded reserves. At a revision rate selected by a finite exponential tilt, we compare service with and without storage constraints. Two tests determine whether the loss in log probability p...

---

### 48. Distribution-Free Regularity Bounds for Diffusion Models

**Authors:** Yuan Gao, Yuling Jiao

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37978v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37978v1)

**Summary:** Gaussian smoothing makes the optimal noise predictor in diffusion models infinitely differentiable for any target distribution. Yet small changes in the noisy observation can shift posterior mass between widely separated regions of data space. We study how this competition affects the regularity of the predictor and the local discretization error of diffusion samplers. By analyzing how Gaussian likelihoods cancel under complex perturbations, we characterize the sharp trade-off between the radii ...

---

### 49. Source Alignment or Signal Strength? The Value of Side Information in Direction Estimation

**Authors:** Anuar Aimoldin, Ayana Mussabayeva, Yankai Chen, et al.

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37971v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37971v1)

**Summary:** A learner estimates a mean vector's direction from a noisy observation and a source direction of unknown accuracy. Which helps more, knowing the mean's length or its angle to the source? We score estimates by their expected cosine with the true direction. Our benchmark is the best score a learner given both numbers can guarantee. Minimax regret is the smallest worst-case shortfall from this benchmark. Under isotropic Gaussian noise, a normalized James-Stein rule uses neither number yet matches t...

---

### 50. Quickly approximating a learning algorithm while preserving its statistical rate

**Authors:** Salvador V. Balkus, Nima S. Hejazi

**Published:** 2026-12-22

🔗 [Paper](http://arxiv.org/abs/2612.37967v1) | 📄 [PDF](https://arxiv.org/pdf/2612.37967v1)

**Summary:** In many statistical problems, especially in semi-parametric estimation for missing data and causal inference, estimators of nuisance parameters are required to converge in loss-based dissimilarity to the true underlying function at a "fast" rate. Non-parametric estimators possessing favorable convergence rates may be constructed using a tensor product model or some other form with an extremely large number of parameters. As such, they are often too computationally intensive to fit on modern data...

---

