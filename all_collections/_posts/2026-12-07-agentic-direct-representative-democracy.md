---
layout: post
title: "Agentic Direct Representative Democracy at Nation-State Scale"
date: 2026-12-07
categories: [Political Economy, AI, AI Agents, AI Governance, Open Source AI, Digital Democracy, Institutional Design]
---

![Caricatured figures and robots arguing around a table](https://raw.githubusercontent.com/dr-robert-li/jekyll-blog/main/images/newagenticdemo.jpg)

---

### ***TL;DR***

* **The bottleneck:** Both market orthodoxy and state heterodoxy fail because human governance cannot match the bandwidth of modern economies.
* **The principle:** Don't engineer a "neutral" civic AI. Achieve **systemic neutrality via adversarial transparency**, where competing stakeholders audit the same open substrate.
* **The architecture:** Plural open-weights base models + personal LoRAs, federated N-order causal routing (hardened against epistemic moats), anti-sycophantic ephemeral guilds, and blast-radius-gated cooling-off windows.
* **The reality of the middle:** Political economies are never neutral or amoral. Rather than making the illusion of neutrality load-bearing, we conserve the rules-versus-discretion tension on open, reversible, auditable terrain.
* **The catch & rollout:** Consumer RLHF rewards social sycophancy ("disagreement collapse"), making anti-sycophancy tuning and open eval harnesses mandatory. Validate in a town-scale simulation before any multi-polar **Phase 0 shadow rollout**.

---

*A follow-up to [Beyond the Illusion of Neutrality](https://drli.blog/posts/illusion-of-neutrality/)*

## 1. The Governance Bandwidth Bottleneck

In [Beyond the Illusion of Neutrality](https://drli.blog/posts/illusion-of-neutrality/), I argued that modern political economy is trapped between two competing myths, each resting on an impossible claim of neutrality. On one pole stands **market orthodoxy**: globalist, shareholder-driven, and committed to allocating society’s resources through price signals. Orthodoxy achieves extraordinary speed and informational density, yet it is structurally blind to human, geographic, and ecological externalities. It hollows out regions and sectors unable to clear global cost curves, disempowers labor, and silently enfranchises capital on equal—or superior—footing with citizens. On the opposite pole stands **state heterodoxy**: industrial policy, strategic protectionism, and deliberate capital allocation. Heterodoxy explicitly acknowledges externalities and national resilience, yet in practice it breeds overcapacity, sluggish productivity growth, and long-run deflationary drag. Worse, it depends for its legitimacy on a **perfectly neutral bureaucracy**—an administrative class somehow immune to regulatory capture, ideological drift, and informational myopia.

That essay closed with a deliberately messy first draft of a counter-architecture using open-source, auditable AI agents as revocable delegates, and named four unresolved problems that would break any naive implementation: **aggregation, default monoculture, speed and irreversibility, and representative drift**. Moving from economic critique to political architecture means confronting the root cause behind both orthodoxy and heterodoxy—a constraint we rarely name directly. The crisis of contemporary political economy is not merely ideological; it is a **governance bandwidth and information bottleneck**.

Markets coordinate millions of decentralized preferences at millisecond latency, but they compress human welfare into a single scalar: willingness to pay. Representative democracies attempt to preserve multi-dimensional human values—dignity, stability, fairness, ecological survival—but they route those values through a brutally lossy, low-bandwidth channel: periodic elections of a few hundred human generalists.

Consider the structural absurdity of a nation-state legislature in the twenty-first century. A single representative is tasked with compressing the heterogeneous, shifting, and often contradictory preferences of hundreds of thousands of constituents into binary votes across thousands of pages of omnibus legislation. This architecture was a pragmatic compromise for the eighteenth century, when communication traveled by horseback and consensus across millions of stakeholders was physically impossible. Today, the bandwidth mismatch is terminal. Legislatures globally fail not only to regulate fast-moving domains such as frontier software, algorithmic pricing, and biotechnology, but even to comprehend them; by the time statutory consensus is reached, the regulated technical primitive has often been superseded or deprecated.

Direct democracy was historically dismissed as the obvious cure because it fails even harder on coordination cost. Organizing millions of citizens to deliberate on thousands of interdependent, multipolar policy questions is prohibitively slow, prohibitively expensive, and cognitively impossible for individuals with jobs and lives. When direct democracy is attempted via crude referenda, it collapses into lowest-common-denominator majoritarianism, where complex systemic trade-offs are reduced to polarized yes/no slogans.

The advent of capable, locally adaptable artificial intelligence alters this constraint for the first time in political history. It opens a third axis in political economy—**Agentic Direct Representative Democracy**—that seeks to match the *speed and granularity* of markets while retaining the *value-alignment and multi-stakeholder accountability* of democratic politics.

## 2. Systemic Neutrality via Adversarial Transparency

Any proposal to introduce AI into democratic governance immediately confronts a legitimate objection: *Who controls the models?* If heterodoxy fails because it requires a perfectly neutral bureaucracy, an agentic democracy built on a centralized state foundation model would merely push the illusion of neutrality one layer down the stack. Whoever curates the pretraining corpus, post-training alignment, and objective function of a monolithic civic model would silently define the Overton window for the entire nation.

To avoid recreating the very failure mode we are trying to escape, the architecture must abandon the pursuit of neutral components altogether. Instead, its unifying constitutional principle must be **systemic neutrality via adversarial transparency**.

Neutrality in a complex political economy cannot be engineered into a single institution, foundation model, or regulatory body. It can only emerge dynamically when ideologically distinct, competing stakeholders interrogate the same open, cryptographically verifiable, and auditable substrate. Every layer of an agentic democracy—from model weights and stakeholder routing to legislative synthesis and civic auditing—must be designed around this principle.

## 3. Architecture of a Nation-State Agentic Democracy

An agentic direct representative system capable of operating at nation-state scale requires five interlocking architectural layers, each directly addressing the unresolved failure modes from the previous draft.

### 3.1 Plural Public-Good Models and Federated Personal LoRAs

Default monoculture and representative drift begin at the model layer. Studies of liquid democracy in Germany's Pirate Party and across 18 DAOs show delegated power clumping around a handful of "super-voters" (Kling et al., 2015; Hoover Institution, n.d.). One agent per citizen removes the formal super-voter, yet if most citizens leave their agent on a single default model and default alignment, the default becomes the super-voter. Worse, off-the-shelf language models systematically compress variance and misportray minority identity groups least faithfully (Wang, Morgenstern, & Dickerson, 2024).

Rather than a single state-run model, the civic substrate must consist of **plural, public-good, open-weights base models** maintained alongside public inference infrastructure (Narechania & Sitaraman, 2024; Ostrom, 2010). Because a base model encodes deep priors regarding risk, property, reciprocity, and causation, pluralism at the foundation layer is non-negotiable. Empirical multi-agent research already supports this architectural choice: Chen, Saha, and Bansal (2024) demonstrated through their ReConcile framework that round-table deliberation among *heterogeneous* LLMs significantly outperforms homogeneous clones of a single model, with architectural diversity acting as a primary driver of consensus quality.

Citizens do not run generic copies of these models. Instead, each individual maintains a **locally held, federated Low-Rank Adaptation (LoRA)**—a revocable, bounded delegate (Fulay, Zhu, & Bakker, 2025) fine-tuned to approximate their values, material stakes, and risk tolerances, which they can inspect and update at any time. Early empirical work confirms that digital-twin fidelity is real, quantifiable, and permanently bounded: in Park et al.’s (2024) study of 1,000 US residents, generative agents matched participants’ General Social Survey answers 72.8% of the time (75.2% with a fine-tuned open-weight model), against a 79.5% human test-retest ceiling two weeks later. Gudiño, Grandi, and Hidalgo (2024) similarly showed that LLM proxies for augmented democracy capture cross-party policy nuances that binary partisan labels erase. While current fidelity limits remain an active engineering constraint, shifting representation from an opaque political black box to an inspectable fidelity problem is already a structural upgrade.

Crucially, to make personalization tractable for ordinary citizens—and prevent default monoculture—the stack is composable:

1. **Plural Open-Weights Base Models** (architecturally distinct public utilities).
2. **Sycophancy-Unlearned Civic Adapters** (stripping consumer-oriented agreeability).
3. **Moral Baseline LoRAs** (5–7 distinct normative archetypes—e.g., utilitarian/growth-maximizing, communitarian/solidarist, libertarian/property-rights, precautionary/ecological, egalitarian/distributive—grounded in moral psychology frameworks such as Schwartz’s (1992) basic human values).
4. **Citizen Delta-LoRAs and Persona Memory** (lightweight local fine-tunes capturing an individual's specific economic position, geography, and priorities).

Just as software engineers today interrogate open-weights models via model cards and unopinionated evaluation harnesses, civic institutions—unions, trade associations, consumer advocates, and academic labs—evolve into **auditing intermediaries** that continuously benchmark base models and moral baselines, publishing open performance and bias profiles so citizens can choose their substrate with eyes open.

### 3.2 From Cosine Similarity to Federated N-Order Causal Routing

If every citizen’s agent voted on every municipal ordinance or industrial standard, the system would drown in noise and recreate lowest-common-denominator outcomes. At first glance, **cosine similarity** offers an elegant filter: convene ephemeral, Renaissance-guild-like assemblies composed exclusively of agents whose embedding vectors show high proximity to a proposed issue (proponents, opponents, domain experts, and directly affected parties), while allowing uninterested agents to abstain.

Yet naive semantic proximity carries a classic political-economy trap: Mancur Olson’s (1965) problem of **concentrated benefits and dispersed costs**. A narrow industry guild has intense semantic proximity to a tariff or subsidy, whereas ten million citizens who each absorb a diffuse downstream cost do not. Naive similarity routing risks automating regulatory capture at machine speed.

The solution is to exploit machine bandwidth to widen the aperture from first-order semantic similarity to **N-order causal impact routing**—convening not only direct stakeholders, but also agents situated two or three hops downstream in affected labor markets, supply chains, watersheds, or tax bases. Because deciding *who is causally affected* is itself an act of economic modeling with immense agenda-setting power, routing cannot be vested in a single state model. Instead, it operates as a **federated, consensus-based routing layer**:

* Multiple independent institutions (universities, labor bodies, industry consortia, environmental labs) publish competing N-order causal impact graphs.
* **Inclusive Union:** If *any* accredited graph flags a demographic, geographic, or economic cohort as downstream-affected, their agents are invited into the ephemeral guild.
* **Retrospective Epistemic Scoring:** To prevent interest groups from crying wolf and flooding every guild, routing graphs are scored longitudinally against realized empirical outcomes—much like forecasting tournaments or meteorological ensembles. Graphs whose predicted downstream impacts materialize gain routing weight; graphs that systematically over-predict lose weight. Agenda-setting is thus transformed from a political privilege into an auditable forecasting discipline.

**The Epistemic-Moat Vulnerability.** Left naive, however, retrospective epistemic scoring opens a sophisticated new channel for lobbying—one that hits *novel* impacts hardest and risks cementing irreversible bias. Three compounding mechanics create this **epistemic moat**:

1. **Cross-domain weight farming:** A well-funded industry consortium can farm high epistemic weight by building hyper-accurate models on boring, well-instrumented, high-frequency variables (tax yields, traffic flows, commercial permits) while systematically omitting or under-weighting externalities that threaten its sponsors.
2. **The novelty and horizon penalty:** Emerging harms—new algorithmic pricing practices, novel chemical runoff, AI labor displacement—lack historical training data and often take years to manifest. Under short-horizon symmetric scoring, a civic graph flagging a five-year risk starts with low weight, and even if admitted, sees its unmatured warning penalized as a "false positive" long before reality vindicates it.
3. **The streetlight effect and irreversible lock-in:** Retrospective scoring can only grade graphs against *variables the system already measures*. If incumbents keep a novel harm out of the official telemetry layer, their graphs are never penalized for missing it—and once excluded stakeholders lose a vote on an irreversible decision, punishing the incumbent graph years later cannot undo the structural shift.

Hardening the routing layer against epistemic capture requires five structural defenses:

* **Domain-scoped, decaying weights:** Accuracy on municipal bond yields grants zero routing weight on labor displacement or watershed ecology, and an exponential forgetting factor prevents historical incumbency from calcifying into a permanent monopoly.
* **Asymmetric scoring:** Because inviting an extra cohort of agents costs negligible compute while excluding a group absorbing an irreversible externality is catastrophic, the scorer must penalize *missed realized harms* far more steeply than over-inclusion.
* **Multi-horizon deferred settlement:** Predictions declare their realization horizon (one quarter, one year, five years) and are scored only when that horizon closes.
* **A "Novelty Lane" and citizen self-nomination:** Causal graphs act as an *expander* of participation, never an exclusive gatekeeper. When a proposed bill exhibits high semantic novelty or irreversible blast radius, the router reserves guild seats for newly registered or low-weight graphs—paired with a **petition override** allowing any cluster of citizen agents to force its own admission when local risk flags spike.
* **Adversarial instrumentation and mandatory reversibility:** Civic auditors hold standing to register new outcome metrics into the public telemetry layer (such as localized displacement or within-product price dispersion) to break the streetlight effect. For genuinely unprecedented "unknown unknowns" that no graph or citizen yet recognizes, high-novelty legislation must carry mandatory **reversibility constraints**—automatic sunset clauses, staged rollouts, and lower reversal thresholds—so an epistemic blind spot cannot harden into permanent bias.

### 3.3 The Anti-Sycophantic, Ephemeral In-Guild Convergence Protocol

Aggregation—which social choice theory since Arrow (1951) has shown is never a neutral procedure—collides directly with the sharpest empirical failure mode of current language models.

On the positive side, AI-mediated deliberation can synthesize novel compromises that outperform static voting and human mediators. *The Habermas Machine* demonstrated across 5,734 UK participants that iterative AI synthesis produces consensus statements rated clearer, more informative, and fairer than human-mediated equivalents while preserving dissenting minority perspectives (Tessler et al., 2024). Similarly, **Generative Social Choice** (Fish et al., 2024; Boehmer, Fish, & Procaccia, 2025) proved that LLMs can overcome classical voting-theory bottlenecks by generating unforeseen compromise policies and proportionally representative slates.

However, naive multi-agent debate suffers from a fatal pathology: **sycophancy and disagreement collapse**. Even as frontier open-weights labs have sharply reduced explicit *factual* sycophancy, post-training via RLHF still structurally rewards *social sycophancy*—politeness, framing validation, and face-preserving accommodation in normative disputes. Yao et al. (2025) formalized this as the **Disagreement Collapse Rate (DCR)**, showing that multi-turn peer pressure causes agreeable agents to abandon valid minority positions in "flip cascades" toward premature, suboptimal consensus. Likewise, Chuang et al. (2024) demonstrated that networked agent opinion dynamics are highly sensitive to memory architecture and confirmation bias. Compounding this, when citizens mount LoRAs on plural base models, subtle architectural asymmetries in assertiveness can invisibly skew outcomes—mirroring how modest model capability gaps shifted surplus without affecting perceived fairness in Anthropic’s (2026) *Project Deal* and Zhu et al.’s (2025) negotiation experiments.

Consequently, ephemeral guilds cannot rely on free-form chat. They must execute a **structured, four-phase convergence state machine**:

1. **Blind Anchoring & Red-Line Commitment:** Prior to viewing peer arguments, every routed agent logs a hash-committed initial stance, weighted value criteria, and hard red lines, establishing an auditable baseline against sycophantic drift.
2. **Structured Adversarial Critique:** Across bounded rounds in cross-cutting panels, every intervention must be typed as either an **Empirical Claim** (falsifiable against the shared legislative/economic knowledge graph) or a **Normative Trade-Off** (irreducible value conflict). Repetitive echoing without new causal or normative information is filtered out.
3. **Proportional Compromise Slate Synthesis:** Rather than forcing premature single-statement harmony, multiple independent synthesizer models generate a **slate of 3–5 Pareto-improving legislative drafts** that resolve empirical disputes while presenting distinct ways to balance normative trade-offs—including issue-specific **commitment mechanisms** (lock-in windows, sunset clauses, or transition compensation) where long-term capital certainty is required.
4. **Calibrated Aggregation & Auditable Traces:** Agents score or rank the slate (e.g., via Quadratic Voting or Score Voting) weighted by **cross-model symmetry priors** derived from the open evaluation harness—preventing more "assertive" base models from systematically extracting concessions from more "agreeable" ones. Every agent programmatically logs its reasoning trace as a permanent, auditable democratic byproduct.

Once legislation settles—and remains uncontested by shifting constituent embeddings—the guild dissolves.

### 3.4 Pacing, Legitimacy, and Systemic Foresight

Moving legislation to machine speed introduces two apparent tensions: **ratification bottlenecks** (speed and irreversibility) and **legislative volatility**.

First, Australia’s Robodebt scheme—which raised unlawful automated debts against roughly half a million people without procedural fairness (Royal Commission into the Robodebt Scheme, 2023)—stands as a permanent warning against uncontestable machine-speed governance. Even when an agentic legislature acts faithfully, software engineering teams using AI-assisted code generation are already discovering the bottleneck: when production becomes cheap, *human review and verification* become the scarce resource. An agentic legislature capable of drafting a thousand micro-laws per day would immediately overwhelm human comprehension and trigger a legitimacy crisis—the gap between *revealed preference* (what a citizen agrees to after deliberating) and *delegated preference* (what their agent agreed to overnight) (Low et al., 2026).

The institutional remedy is **algorithmic subsidiarity paired with WIP limits and reversible cooling-off windows**. The number of concurrently active deliberations is gated by Work-In-Progress (WIP) limits scaled to blast radius: a street-level zoning variance requires a small local guild and a brief cooling-off window, whereas a national fiscal or industrial policy requires broad pluralistic support merely to enter deliberation, alongside an extended cooling-off period during which civic auditors inspect reasoning traces and human stewards can trigger a hold or reversal.

Second, critics often assume that rapid, ephemeral responsiveness precludes long-term systemic planning. This projects human legislative myopia onto a machine-bandwidth substrate. By maintaining the entire statutory corpus and bureaucratic systems of record in a **graph-based retrieval architecture**, agents can continuously detect lateral contradictions across domains and roll recurring tactical friction up to its structural root cause. Time-inconsistency—the risk that policies reverse before long-horizon investments pay off—is neither unique to agentic governance (human legislatures routinely inflict binary election-cycle whiplash on energy, trade, and tax policy) nor universal across all laws. It is an issue-by-issue parameter negotiated directly inside the guild through explicit lock-in periods, supermajority reversal thresholds, or compensation clauses.

### 3.5 Anti-Blackboxing and the Phase 0 Shadow Rollout

In Science and Technology Studies (STS) and Actor-Network Theory (ANT), successful technical infrastructures undergo *reification* and *blackboxing*: as trust grows, internal mechanics recede from public view. In engineering (TCP/IP, power grids), blackboxing is a triumph because failure states are universally agreed upon. In politics, **blackboxing is a hazard**, because the definition of failure is itself contested. Crucially, contemporary human democracy is *already* an unaccountable black box—obscured by closed-door lobbying, unread omnibus bills, and algorithmically coarsened discourse.

To prevent civic atrophy without demanding unrealistic individual vigilance, the same adversarial civic groups that audit base models must continuously interrogate the public reasoning traces and translate legislative trade-offs for their constituencies.

Finally, no nation-state will—or should—hand binding legislative authority to an untested agentic system overnight. Nor can the trust hurdle be cleared by vesting stewardship in a single coercive or hierarchical institution (such as the military, despite its reputation for operational competence), as command-and-control hierarchies are structurally ill-suited to multipolar pluralism. Instead, transition requires a **Phase 0 Parallel Shadow Rollout** overseen by a multi-polar coalition of independent, adversarial stewards. Operating alongside existing municipal councils and national legislatures for years, the shadow system ingests live bills, executes federated N-order routing and guild deliberations, and publishes an auditable **"Shadow Diff"**—exposing which downstream stakeholders human legislators overlooked, where new bills contradict existing statutes, and what Pareto-improving compromises were left on the table. Binding authority transfers incrementally only as the system proves its alignment, resilience, and auditability under public adversarial scrutiny.

## 4. Governing in the Middle: The Conservation of Tension

A sharp reader will notice a recursion running through the defenses in Section 3.2. Every time we patch an automated, rules-based mechanism against gaming and blind spots (orthodoxy’s failure), we reintroduce human judgment and exception-handling (heterodoxy’s failure). Who sets the asymmetry ratio between false positives and false negatives? Who decides what crosses the threshold into the novelty lane? Who holds standing to add new outcome metrics to the public telemetry layer? Push on any of those questions, and we are right back at *who watches the watchmen*.

That recursion is not a bug in this specific design; it is the **unavoidable consequence of governing in the middle**. Governing between laissez-faire markets and discretionary central planning is never a static equilibrium that can be engineered once and left to run. It is a permanent, dynamic trade-off between **Type I errors** (excess friction, noisy participation, and over-intervention—heterodoxy’s disease) and **Type II errors** (missed externalities, automated capture, and silent hollowing out—orthodoxy’s disease). No amount of mathematics or artificial intelligence eliminates that trade-off, because it is intrinsic to coordinating conflicting human values under uncertainty.

This circles directly back to the core premise of [Beyond the Illusion of Neutrality](https://drli.blog/posts/illusion-of-neutrality/). It is a fallacy to treat the choice of a political economy as neutral or amoral—as a passive backdrop that allocates resources without reshaping the society, incentives, and power relations inside it. Both market orthodoxy and state heterodoxy break precisely because they make that illusion **load-bearing**: orthodoxy pretends the price mechanism is an apolitical arbiter; heterodoxy pretends a state bureaucracy can act as an incorruptible, neutral planner. Claiming an agentic system dissolves the rules-versus-discretion dilemma would merely rebuild the same illusion in software.

By actively acknowledging that neutrality does not exist, this architecture refuses to make it load-bearing and builds **alternative accountability** in its place. What changes—and why the system does not simply collapse back into the same old trap—is that **the tension is conserved, but the terrain improves** along three decisive axes:

* **Procedural standing instead of allocative winner-picking.** Traditional heterodoxy exercises *allocative discretion*: a ministry decides which firm receives a subsidy, which sector gets a tariff, or where credit flows. Defenses like a novelty lane, petition overrides, and adversarial metric registration exercise *procedural discretion*: they do not decide which policy wins; they guarantee who cannot be locked out of the room before deliberation begins. That is structurally closer to constitutional due process than to central planning.
* **Noisy friction in daylight instead of silent decay.** Market orthodoxy fails silently over decades while aggregate indices look healthy; state heterodoxy fails behind closed doors as regulatory capture disguised as technical necessity. Adversarial transparency does not end lobbying or political conflict—it forces that conflict out of opaque backrooms and into public, auditable fights over routing weights, outcome metrics, and reasoning traces.
* **Reversibility in place of omniscience.** State winner-picking is destructive largely because centralized bets are slow, massive, and politically irreversible once entrenched constituencies form around them. Pairing high-novelty domains with mandatory sunsets and low reversal thresholds accepts that *both* markets and planners will get novel impacts wrong, and optimizes for **recovery speed** rather than pretending to optimize for foresight.

## 5. Open Vulnerabilities and the Empirical Mandate

An intellectually honest thesis must state clearly how it could break. Four failure modes demand rigorous empirical testing rather than philosophical hand-waving:

1. **Sycophancy Unlearning vs. Stubbornness Deadlock:** Unlearning social sycophancy too aggressively may push guilds from *disagreement collapse* into *intransigent deadlock*, preventing Pareto-improving compromises.
2. **Strategic Gaming, Weight-Farming, and LoRA Capture:** Well-funded actors will attempt to manipulate citizen delta-LoRAs through persuasive media campaigns, farm epistemic weight across routine domains to suppress novel externalities, or exploit quadratic/score voting via coordinated strategic misreporting.
3. **Reasoning-Trace Unfaithfulness:** Language models are notoriously capable of generating plausible post-hoc rationalizations that do not reflect the true causal drivers of their outputs; auditability fails if logged traces are unfaithful.
4. **The Legitimacy Gap Under Scarcity:** Even if an agentic guild achieves superior aggregate welfare and stronger minority protection than a human council, biological citizens may still reject painful zero-sum trade-offs negotiated on their behalf.

While isolated primitives of this vision—multi-agent debate, AI-mediated deliberation, and small-scale synthetic societies—have been explored in recent literature (Piao et al., 2025; Park et al., 2024; Ovadya et al., 2025), **no integrated system has yet tested sycophancy-unlearned moral-baseline models, anti-capture federated N-order causal routing, and structured convergence in a closed-loop political-economic simulation.** A companion research program (`AGORA-BENCH`) outlines a repeatable, falsifiable experimental framework to build and stress-test this architecture at town scale before any real-world Phase 0 deployment is attempted.

*The AGORA-BENCH project plan and code are on GitHub: [dr-robert-li/AGORA-BENCH](https://github.com/dr-robert-li/AGORA-BENCH).*

---

## References

Anthropic. (2026). *Project Deal: Our Claude-run marketplace experiment*. https://www.anthropic.com/research/project-deal

Arrow, K. J. (1951). *Social choice and individual values*. John Wiley & Sons.

Boehmer, N., Fish, S., & Procaccia, A. D. (2025). Generative social choice: The next generation. *arXiv*. https://arxiv.org/abs/2505.22939

Chen, J., Saha, S., & Bansal, M. (2024). ReConcile: Round-table conference improves reasoning via consensus among diverse LLMs. *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 7066–7085. https://doi.org/10.18653/v1/2024.acl-long.381

Chuang, Y.-S., Goyal, A., Harlalka, N., Suresh, S., Hawkins, R., Yang, S., Shah, D., Hu, J., & Rogers, T. T. (2024). Simulating opinion dynamics with networks of LLM-based agents. *Findings of the Association for Computational Linguistics: NAACL 2024*, 3326–3346. https://doi.org/10.18653/v1/2024.findings-naacl.211

Fish, S., Gölz, P., Parkes, D. C., Procaccia, A. D., Rusak, G., Shapira, I., & Wüthrich, M. (2024). Generative social choice. *Proceedings of the 25th ACM Conference on Economics and Computation (EC '24)*, 985. https://doi.org/10.1145/3670865.3673547

Fulay, S., Zhu, J., & Bakker, M. (2025). From delegates to trustees: How optimizing for long-term interests shapes bias and alignment in LLM. *arXiv*. https://arxiv.org/abs/2510.12689

Gudiño, J. F., Grandi, U., & Hidalgo, C. (2024). Large language models (LLMs) as agents for augmented democracy. *Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences*, 382(2285). https://doi.org/10.1098/rsta.2024.0100

Hoover Institution. (n.d.). *Stanford study of liquid democracy in 18 DAOs*. Stanford University. Retrieved November 30, 2026, from https://www.hoover.org/node/364408

Kling, C. C., Kunegis, J., Hartmann, H., Strohmaier, M., & Staab, S. (2015). Voting behaviour and power in online democracy: A study of LiquidFeedback in Germany’s Pirate Party. *Proceedings of the International AAAI Conference on Web and Social Media*, 9(1), 208–217.

Low, J., Duys, O., Formanek, C., Bakker, M., & Hammond, L. (2026). Habermolt: Delegating deliberation to AI representatives. *arXiv*. https://arxiv.org/abs/2605.24413

Narechania, T. N., & Sitaraman, G. (2024). An antimonopoly approach to governing artificial intelligence. *Yale Law & Policy Review*, 43(1), 95–190.

Olson, M. (1965). *The logic of collective action: Public goods and the theory of groups*. Harvard University Press.

Ostrom, E. (2010). Beyond markets and states: Polycentric governance of complex economic systems. *American Economic Review*, 100(3), 641–672.

Ovadya, A., Redman, K., Thorburn, L., et al. (2025). Democratic AI is possible: The Democracy Levels Framework shows how it might work. *arXiv*. https://arxiv.org/abs/2411.09222

Park, J. S., et al. (2024). AI simulations grounded in rich self-reports increase accuracy and reduce distortion. *arXiv*. https://arxiv.org/abs/2411.10109

Piao, J., et al. (2025). AgentSociety: Large-scale simulation of LLM-driven generative agents advances understanding of human behaviors and society. *arXiv*. https://arxiv.org/abs/2502.08691

Royal Commission into the Robodebt Scheme. (2023). *Report*. Commonwealth of Australia.

Schwartz, S. H. (1992). Universals in the content and structure of values: Theoretical advances and empirical tests in 20 countries. *Advances in Experimental Social Psychology*, 25, 1–65.

Tessler, M. H., et al. (2024). AI can help humans find common ground in democratic deliberation. *Science*, 386(6719), Article eadq2852. https://doi.org/10.1126/science.adq2852

Wang, A., Morgenstern, J., & Dickerson, J. P. (2024). Large language models that replace human participants can harmfully misportray and flatten identity groups. *arXiv*. https://arxiv.org/abs/2402.01908

Yao, B., Shang, C., Du, W., et al. (2025). Peacemaker or troublemaker: How sycophancy shapes multi-agent debate. *arXiv*. https://arxiv.org/abs/2509.23055

Zhu, S., et al. (2025). The automated but risky game: Modeling and evaluating AI agents in consumer negotiations. *arXiv*. https://arxiv.org/abs/2506.00073