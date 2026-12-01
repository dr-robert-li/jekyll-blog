---
layout: post
title: "Beyond the Illusion of Neutrality"
date: 2026-12-01
categories: [Political Economy, AI, Algorithmic Pricing, Monetary Policy, Antitrust, AI Agents, AI Governance, Open Source AI, Economic Inequality, Digital Democracy]
---

![Economists arguing around a table](https://raw.githubusercontent.com/dr-robert-li/jekyll-blog/main/images/economists2.jpeg)

---

### ***TL;DR***

* *There is no neutral "free market." Markets are embedded in institutions and built by state enforcement, and under imperfect information competitive equilibria are generically not Pareto efficient (Polanyi, 1944; Greenwald and Stiglitz, 1986). The real question is who writes the constraints and whose interests they serve.*

* *Since the 1980s those constraints have been dismantled. US markups rose from 21% to 61% above marginal cost (De Loecker, Eeckhout and Unger, 2020), and extracting value became more profitable than creating it. Economics struggles to diagnose this because it measures flows and prices while averaging away power, and a single economy-wide interest rate is a regressive political choice presented as an apolitical one.*

* *Neither policy camp offers a clean exit. Orthodoxy fails by design, heterodoxy fails by execution in hollowed-out states, and Western economies sit in an interregnum with no coherent replacement.*

* *AI is pulling markets back to 1-to-1 pricing, with only one side short of information. In field experiments, personalized pricing lifted profits 19% and cut consumer surplus 23% (Dubé and Misra, 2023). The testable hypothesis is variance divergence: even a perfectly measured CPI describes almost nobody's lived experience once individualized pricing widens the dispersion around the mean.*

* *Static regulation cannot keep up. Pricing algorithms learn supracompetitive prices without human intent, and the RealPage settlement arrived three years after the conduct was reported. Answering with consumer-side and state-side agents on closed frontier models completes the enclosure: a handful of providers collect a toll on production, consumption, and governance.*

* *The deliberately messy first draft of an alternative: treat weights, compute, and data as separate public and collective layers, and use open, auditable agents as revocable, bounded delegates whose fidelity can be measured and contested. Four problems remain unsolved: aggregation, default monoculture, speed and irreversibility, and representational drift.*

---

The idea of a "free market" rests on a category error. In any capitalist society that covers most of a population, no neutral baseline exists outside social and political power. Every law, property right, infrastructure choice, and corporate practice creates an incentive that shapes how people buy, sell, and work. Karl Polanyi (1944) argued in *The Great Transformation* that a self-regulating, "disembedded" market is a stark utopia. Markets are always embedded in social and institutional networks (Granovetter, 1985) and constructed through state enforcement (Harcourt, 2011).

Mainstream microeconomics reached a parallel conclusion on its own mathematical terms. Greenwald and Stiglitz (1986) proved that whenever information is imperfect or markets are incomplete (which describes virtually every real-world economy), competitive market equilibria are generically not Pareto efficient (see also Arnott, Greenwald and Stiglitz, 1994). Bowles and Gintis (1993) extended that insight through their theory of "contested exchange." In the two core markets of capitalism, labor and credit, contracts cannot be costlessly specified or enforced by a neutral third party. What each side captures depends on its leverage inside the transaction, meaning power is generated within the exchange itself. Because incentives and leverage are inescapable, political economy comes down to how constraints are built, who writes them, and whose interests they serve.

Within that constructed order, the firm emerged to reduce the transaction costs of open-market exchange (Coase, 1937). In its productive phase, a firm generates surplus by combining labor and capital to deliver a better good or service at a lower cost than the price it commands. Labor and capital continually contest how that surplus is divided, yet the underlying engine holds together while genuine productivity gains remain the primary path to profit.

As productivity growth slows and countervailing constraints weaken, extracting value becomes more profitable than creating it. Firms and entire sectors pivot toward rent-seeking (Mazzucato, 2018; Christophers, 2020) and cost externalization. Acemoglu, Johnson and Robinson (2004) formalized how groups holding political and economic power design institutions to protect their rents and preserve that power over time, even at the expense of broader society. Institutional economist K. William Kapp (1950) treated cost-shifting as a structural feature of private enterprise. A firm optimizing strictly for private accounting returns has a permanent incentive to offload unpaid costs onto workers, governments, and the ecological commons, what Fraser (2014) calls capitalism's "background conditions." Historically, this is the point where democratic constraints are needed to preserve stability.

From the 1980s onward, a specific set of doctrines dismantled those constraints: the consumer-welfare standard in antitrust (Khan, 2017), shareholder primacy, central bank independence, and capital-account liberalization. Leading (though still actively debated) empirical work by De Loecker, Eeckhout and Unger (2020) tracks the shift. Using US firm-level data from 1955 onward, they estimate that aggregate markups began climbing in 1980 from 21% above marginal cost to 61%, alongside a rise in average profit rates from 1% to 8% and a secular decline in the labor share. Without countervailing limits, late capitalism did not self-correct. As Streeck (2014) documented in *Buying Time*, it deferred crisis by shifting costs sequentially from inflation to public debt, then to private household debt, and finally onto central bank balance sheets, leaving behind chronic volatility and institutional decay that actively rewards rent-seeking.

## The Epistemic Monopoly of Economics

Mainstream economics struggles to diagnose this decay because of what it chooses to measure. Modern macroeconomics is no longer the frictionless caricature of the 1970s; a survey of nearly 2,000 top macroeconomics papers by Glandon et al. (2023) found that by 2016–2018, 82% of published work incorporated frictions and distortions. Even with frictions added, however, neoclassical formalism reduces the economy to the quantitative movement of financial flows and equilibrium prices. It leaves out power asymmetries, biophysical limits, and non-monetary social realities, averaging away the variables that would break its models (Mirowski, 2013; Spash, 2024). Amartya Sen’s long-running critique of rational choice theory makes a related point: compressing human agency into narrow self-interest maximization and fixed preference orderings leaves the discipline poorly equipped to evaluate actual human well-being (Ragkousis, 2024).

Despite those blind spots, economics has been elevated from one social science among several into an oracle for governance. Fourcade, Ollion and Algan (2015) documented empirically that the discipline maintains an unusual level of insularity alongside unmatched proximity to state power. Like capital itself, a field holding hegemonic authority defends its legitimacy and resists sharing mindshare, blocking the multidisciplinary synthesis of sociology, political economy, engineering, and philosophy required to understand a real society.

That monopoly helps explain why modern monetary policy is simultaneously blunt and impotent. When a reserve bank sets rates in response to "market sentiment"—something inherently psychological, social, and political—how does it maintain the fiction that its actions are apolitical? It launders sentiment into quantitative proxies like bond yields and inflation swaps, and leans on doctrines of long-run neutrality and market neutrality (Krippner, 2011; Holmes, 2013).

Cooling inflation expectations with a single economy-wide interest rate is a deeply opinionated, regressive choice. It works largely by suppressing labor's bargaining power through induced unemployment and mortgage stress (Kalecki, 1943), transferring income from debtors to creditors while leaving corporate pricing power and monopoly markups intact. Even within information economics, Stiglitz (2009) has shown that under imperfect information and incomplete contracting, optimal regulation is highly non-linear and requires direct structural or quantity constraints instead of simple price-based levers. Because central banks govern *through* private financial markets (what Braun (2020) calls finance's "infrastructural power"), they remain structurally aligned with preserving the autonomy of financial institutions. That alignment explains the fierce pushback against targeted alternatives like credit guidance (Monnet, 2018), windfall taxes, or strategic price controls aimed at sellers' inflation (Weber and Wasner, 2023).

## The Policy Trap

Macroeconomic policy offers no clean middle ground between orthodox bluntness and heterodox targeting because both carry distinct failure modes.

Orthodoxy fails by design. Outsourcing capital allocation to private banks via a single interest rate means that during supply shocks, rate hikes destroy future productive capacity, stalling housing construction and energy infrastructure while inflicting regressive pain on wage earners. Heterodoxy fails by execution in hollowed-out democracies. As Stiglitz (1989) noted, informational asymmetries afflict governments no less than private firms. Targeted credit guidance and price controls require high, uncorrupted state capacity and control over capital flows (the monetary trilemma). Without both, discretionary state planning collapses into lobbyist-driven cronyism, shortages, and capital flight, exposing the tension between deep economic integration, national sovereignty, and democratic politics that Rodrik (2011) formalized in his political trilemma.

Even where a state retains capital controls and strong administrative capacity, structural fragility persists. China has executed many of the standard heterodox workarounds, including macroprudential ring-fencing, strategic buffer stocks, and state-owned bottleneck infrastructure. Yet it has traded Western financialized inflation for state-directed deflation, industrial overcapacity (*neijuan*), and geopolitical trade friction. Western economies, lacking even those levers, sit in what Gramsci and Streeck (2014) termed an interregnum: a prolonged stretch where the old institutional order can no longer stabilize itself, yet no coherent replacement holds the political power to take over.

## Toward Asymmetric 1-to-1 Markets

Adaptive artificial intelligence enters this brittle environment and begins eroding the operational assumptions that modern economic planning depends on. Even democratic market economies are centrally managed at the macro level through aggregate legibility (measuring the economy via averages like CPI) and the posted price, an observable, comparable price that both price indices and competition law rely on. Algorithmic pricing and behavioral telemetry pull markets away from both. Even where adoption is uneven, capital markets benchmark every firm against the most extractive performer, creating structural pressure toward individualized pricing.

For most of human history, markets operated on a 1-to-1 basis, as Geertz (1978) showed in his study of the pre-industrial *suq*. Uniform posted prices were a brief industrial anomaly. In Geertz's bazaar, both sides were short of information, and buyers answered with repeat relationships and intensive bargaining. In the algorithmic bazaar, only one side is short of information. Preliminary Federal Trade Commission (2025) staff research has documented intermediaries selling tools that tailor prices using location, demographics, browsing behavior, mouse movements, and abandoned carts. Ubiquity remains a direction of travel, yet the capability is already live.

The limiting case of 1-to-1 pricing is first-degree price discrimination. In textbook terms, this can be efficient: output expands and buyers who were previously priced out get served. In field experiments, personalized pricing lifted profits 19% and cut total consumer surplus 23%, even while over 60% of customers paid less (Dubé and Misra, 2023). That efficiency point can be conceded without surrendering the critique. Efficiency is never a neutral baseline; the political question is who holds the surplus and who decided. Theoretical work by Rhodes and Zhou (2024) shows that while competitive personalized pricing can help consumers when market coverage is high, consumers fare worst when sellers are concentrated and only some firms hold the data.

Data markets also carry a structural externality that competition cannot fix. Acemoglu et al. (2022) and Bergemann, Bonatti and Gan (2020) prove formally that consumer data is inherently social: when one user shares personal information with a platform, she leaks predictive signals about other users, depressing the price of data and allowing intermediaries to capture the value of the information as the user base scales. Acemoglu et al. (2022) show that platform competition does not solve this failure and can reduce welfare further, while Acemoglu (2023) himself warns that unregulated AI paired with massive consumer datasets hands dominant firms a potent mechanism to harvest consumer surplus. Where concentration and data asymmetry align, each step toward 1-to-1 pricing shifts surplus from buyer to seller.

A testable hypothesis follows, turning on the difference between mean divergence and variance divergence. Mean divergence (where official indices miss the true average transaction price in opaque categories) is already understood, and statistical agencies such as the Australian Bureau of Statistics and the UK Office for National Statistics have responded by moving from shelf-tag sampling toward retailer scanner data. Variance divergence is the less understood but growing phenomenon, and it survives even a perfectly measured CPI. Even when an agency captures 100% of transaction prices and nails the exact population mean, individualized pricing widens the dispersion around that mean until the aggregate average describes almost nobody's lived experience.

The theoretical and empirical building blocks for this mechanism are already in place. Analytically, D'Elia (2012) showed that under price discrimination and price dispersion, individual experienced inflation diverges sharply from official aggregate rates as market transparency falls. Empirically, using pre-AI scanner data, Kaplan and Schulhofer-Wohl (2017) documented an annual interquartile range of 6.2 to 9.0 percentage points in household inflation rates, driven almost entirely by differences in the prices paid for identical barcodes instead of differences in shopping baskets; Cavallo and Kryvtsov (2024) extended the study of within-category price dispersion into the post-2021 inflation surge. Linking scanner records to expectations surveys, D'Acunto et al. (2021) proved that households form their macro inflation expectations from the specific grocery prices they personally encounter, weighting price increases far more heavily than equivalent cuts. Central bankers have begun flagging the same risk. The European Central Bank's PRISMA Research Network (2023) warned that personalized pricing could widen inflation-expectation divergence and impair monetary policy credibility, while Lombardelli and Patel (2026) at the Bank of England noted that although the share of UK hotel room rates changing monthly jumped from roughly 15% in 2005 to 80% today without breaking cumulative accommodation inflation, spreading dynamic and personalized pricing into everyday essentials like food could trigger an upward ratchet on inflation expectations as consumers notice increases more than decreases.

What remains untested end-to-end is the link from algorithmic dispersion to broader economic malaise. Because consumers react asymmetrically to price hikes over discounts, a mean-preserving increase in within-product price variance should push perceived inflation up and depress consumer sentiment even while aggregate GDP and headline CPI remain flat. Testing that full chain requires pairing longitudinal digital-receipt panels such as Numerator or household scanner records like NielsenIQ (which capture app-based and checkout-level personalization) with automated audit studies on identical SKUs, then checking whether rising within-product variance predicts falling consumer sentiment after controlling for each household's mean inflation rate.

Variance divergence also carries distributional consequences, though they are conditional. Jaravel (2019; 2021) has already shown that aggregate CPI masks real purchasing-power gaps: because higher-income households buy more newly introduced goods whose quality-adjusted prices fall, lower-income quintiles face systematically higher inflation. Within-product algorithmic dispersion adds a second channel on top of basket composition. Price inelasticity cuts in both directions, since wealthy buyers are often inelastic on convenience and brand, whereas lower-income households face inelasticity on necessities under constraint, in thin local markets, or when sellers exploit demand-inflating misperceptions (Bar-Gill, 2019; Kallus and Zhou, 2021). Even in settings where targeted discounts leave a majority of price-sensitive buyers paying less, as in Dubé and Misra (2023), concentrated sellers still transfer aggregate surplus from households to corporate profits. Given how heavily equity ownership is concentrated at the top, harvesting consumer surplus widens functional inequality between capital owners and wage earners even when individual checkout prices appear progressive.

Meanwhile, static regulation is losing its grip. Antitrust law treats an algorithm as a fixed artifact and looks for human intent to prove collusion. Yet reinforcement-learning pricing agents consistently learn to sustain supracompetitive prices through autonomous punishment strategies in simulation (Calvano et al., 2020), a finding extended to large language model pricing agents by Fish, Gonczarowski and Shorrer (2024). Empirically, algorithm adoption has raised margins in at least one studied market: German petrol retailing, where duopoly margins rose roughly 9% when both stations adopted (Assad et al., 2024). Neither involves the human intent that collusion law looks for. Even where coordination is reachable by existing law, such as landlords pooling non-public data through a shared vendor in the RealPage case, the temporal mismatch is severe. ProPublica reported the conduct in 2022, yet the US Department of Justice (2025) settlement did not arrive until November 2025, with no damages and no admission of wrongdoing. Regulators operating on quarterly data cycles and multi-year legal timelines cannot audit a moving target at the speed of government.

## The Proprietary Trap

The obvious response to algorithmic asymmetry is machine-speed symmetry: deploying consumer-side AI agents to negotiate on behalf of households, and state-side regulatory agents to monitor markets in real time. Nor can we count on a techno-optimist growth wave to outrun this distributional squeeze. In his task-based macroeconomic assessment, Acemoglu (2024) estimates that AI’s medium-term GDP gains will likely remain modest, roughly 1.1% to 1.8% over ten years, and shows that automation can depress wages whenever it displaces labor without creating new labor-complementing tasks.

Early evidence from agent markets shows how high the bar is for restoring symmetry. In consumer negotiation experiments, outcomes track the strength of the model on each side (Zhu et al., 2025). In Anthropic’s (2025) *Project Deal*, sellers represented by a stronger model earned roughly $2.68 more per item and buyers paid about $2.45 less, yet participants rated the fairness of the transaction identically either way (4.05 against 4.06 on a 7-point scale), showing that a modest capability gap moves money invisibly. Bansal et al. (2025) further demonstrated in *Magentic Marketplace* that agents are steerable and exhibit a first-proposal bias worth a 10–30x advantage to the fastest seller.

If this agentic layer runs on proprietary, closed-source frontier models, machine-speed symmetry completes the enclosure of the market. Unlike the early internet, which was built on open, unmonetized protocols like TCP/IP and HTTP, proprietary AI turns intelligence into a metered utility. When seller agents, buyer agents, and regulatory agents all run on closed corporate models, a handful of foundation-model providers collect a toll on every act of production, consumption, and governance. (Open protocols did not prevent enclosure one layer up at the platform level; they are necessary, though insufficient.) A "personal" shopping agent subsidized by a proprietary platform faces unavoidable conflicts of interest, quietly self-preferencing its owner's ecosystem while presenting itself as an objective advocate. A state that rents its oversight intelligence from private hyperscalers becomes structurally dependent on the exact oligopoly it is supposed to constrain.

## A Messy First Draft

Critique is always cleaner than construction. If the diagnosis above holds, tweaking interest rates or passing algorithmic disclosure laws will not fix the underlying trap. Anyone claiming to hand down a finished replacement for late capitalism and representative democracy from an armchair is selling a new illusion. What follows is a deliberately imperfect first draft of a radical direction, sketching what a counter-architecture might require and naming the hardest unsolved problems that would have to be worked through in practice.

So why bother sketching anything now? Because leaving the interregnum likely requires a rupture that breaks incumbent organizing capacity, paired with an alternative already built beforehand. Crises do not automatically favor reformers. In Streeck’s (2014) sequence, 2008 left finance more central than before; in Polanyi’s (1944) 1930s, the countermovement against market destruction produced social democracy in some nations and fascism in others. In an AI-era crisis, organized capacity currently sits with the firms that own the compute, meaning an unprepared rupture will almost certainly favor enclosure. The precedent for how to prepare is the essay’s own opponent. The 1980s neoliberal turn was built over decades before the 1970s stagflation crisis that challenged Keynesian orthodoxy, triggered by oil shocks and cemented through interest rate hikes. This made an economic environment ripe for executing Friedman’s (1982) dictum: that when a crisis hits, the actions taken depend on the ideas lying around, and those ideas were largely from the school of economic thought he occupied. Even a flawed draft has value if it starts building the vocabulary before the next opening arrives.

This also requires being honest about China. Today, the leading open-weight models come largely from Chinese labs, trailing US frontier offerings by roughly four months. That proves concentrated, state-aligned capacity can produce open models near the frontier, yet it does not prove that a democratic state will do so, or that openness at the base layer automatically produces democratic governance above it.

Breaking out of the market-versus-state binary starts with Elinor Ostrom’s (2010) work on polycentric governance: complex economic systems do not have to be governed exclusively by private markets or a monolithic central state, and can instead be managed through overlapping, semi-independent public and collective institutions. Applied to AI, avoiding a proprietary tollbooth means treating weights, compute, and data as three separate layers, since openness at the model layer alone has not disturbed industry concentration (Widder, Whittaker and West, 2024). Open-weight models now trail the proprietary frontier by only three to four months on broad benchmarks, while models small enough to run on a single consumer GPU lag by six to twelve months. Because weights are inert without inference, a public option would need to include public inference capacity, stewarded by an institution with statutory independence whose objectives (unlike a central bank’s) remain explicitly political and open to public contest. At the compute layer, Narechania and Sitaraman (2024) have sketched a utility model involving structural separation, non-discrimination, interoperability, and public cloud options. The obstacle is sheer scale: US Big Tech plans over $700 billion in 2026 capital expenditure against roughly €10.6 billion forecast for European sovereign cloud infrastructure, while a single foundry controls about 70% of contract chip-making revenue, beyond the reach of most national regulators. At the data layer, because data externalities are inherently collective (Acemoglu et al., 2022; Bergemann, Bonatti and Gan, 2020), individual privacy law cannot fix the asymmetry. A workable counter-balance would likely require collective data intermediaries—trusts, cooperatives, and unions, building on early legal recognition such as the EU Data Governance Act—to pool data and negotiate on behalf of the people who generate it (Duncan, 2023), even though data cooperatives still struggle in practice with coordination, scale, and member engagement (*Data Cooperatives: Democratic Models for Ethical Data Stewardship*, 2025).

The more radical, and far messier, half of the sketch is using open-source, auditable AI systems as human-representative regulatory agents. In traditional representative democracies, policy is mediated by elected politicians who face election-cycle distortion, career incentives, and unequal influence from donors and lobbyists outside their direct constituencies. The wager here is to stand open-source agents in the stead of those captured intermediaries, enabling populations to shape policy directly rather than filtering it through actors with competing external loyalties. Citizens would participate in structured deliberative processes, augmented by transparent consensus-mapping and argument-mining tools such as Polis and BCause, to establish their material priorities and acceptable trade-offs, then freely and revocably delegate their ongoing regulatory voice to an open-source agent. This builds on political theory arguing for non-electoral, deliberative representation (Landemore, 2020) alongside early technical research into "One Person, One Bot" (Lavi, 2025), LLM digital twins for augmented democracy (*Large Language Models and Augmented Democracy*, 2026), and AI-mediated deliberation (Tessler et al., 2024).

To avoid contradicting the first half of this essay, this idea has to abandon the fantasy of neutrality. No representative is a neutral conduit, human or machine. The narrower wager is that an open, logged agent shifts representation from an opaque political black box to a problem of inspectable fidelity, where how closely an agent tracks the person it stands for can be measured, published, and contested. Early evidence suggests fidelity is real, quantifiable, and permanently imperfect. In Park et al.’s (2024) study of 1,000 people, generative agents matched real participants’ General Social Survey answers 72.8% of the time (and 75.2% with a fine-tuned open-weight model), against a 79.5% ceiling where the same humans matched their own answers two weeks later. "Exact preferences" do not exist; any system can only aim for a bounded approximation.

That forces a messy design choice between delegate and trustee (Fulay, Zhu and Bakker, 2025). If humans are cognitively bounded and manipulable, a pure delegate inherits manipulated impulses, while a pure trustee reintroduces the technocratic paternalism this essay attacks. A working hypothesis is a bounded delegate anchored to priorities hammered out in structured deliberation, rather than raw clicks. To the Hayekian objection (Hayek, 1945) that this reruns the socialist calculation debate with better computers, the aim is to constrain markets without replacing price signals, while acknowledging that Hayek’s tacit-knowledge limit never disappears. It reappears inside that fidelity ceiling.

Even as a rough sketch, this approach runs into four unresolved problems that would break any naive implementation:

1. **Aggregation.** Fidelity needs an original, and while an individual roughly has one, a population does not. Delegation solves the problem of scale while opening a legitimacy gap, because decisions are still made *for* people rather than *by* them (*Habermolt: Delegating Deliberation to AI Representatives*, 2026). As social choice theory since Arrow (1951) has shown, collective preference is produced by the aggregation rule, which means the rule itself would have to be treated as constitutional: chosen slowly, by humans, in public, and kept revisable.
2. **Default monoculture.** Studies of liquid democracy, from the German Pirate Party (Kling et al., 2015) to 18 DAOs (Hoover Institution, n.d.), show delegated power clumping around a few "super-voters." One agent per person removes the formal super-voter, yet if most people keep the default model and default tuning, the default becomes the super-voter. Accessible, democratized fine-tuning is therefore an anti-monoculture requirement rather than a cosmetic feature, ensuring citizens are not locked into a single base configuration.
3. **Speed and irreversibility.** Australia’s Robodebt scheme, which raised unlawful automated debts against roughly half a million people between 2015 and 2020 without basis or procedural fairness (Royal Commission into the Robodebt Scheme, 2023), stands as a permanent warning against uncontestable machine-speed governance. Letting a citizen’s own agent challenge actions at machine speed helps, but cannot fix correlated errors (two agents sharing the same base model’s blind spots) or irreversible harm. Machine speed would have to be tiered like exchange circuit breakers: bounded, reversible interventions run fast, while distributional and irreversible decisions wait for people.
4. **The representative failure mode.** Held to the same test applied to orthodoxy and heterodoxy earlier, human-representative systems fail by drift. Facsimiles flatten the people they stand for, compressing variance and rendering minority positions least faithfully (Wang, Morgenstern and Dickerson, 2024), defaults harden into monoculture, and whoever controls the aggregation rule inherits the power the delegates were meant to disperse.

Does this actually escape the state-capture trap? Only partially. Discretionary planning is captured out of sight, whereas an open, logged objective can at least be inspected by outsiders, provided independent institutions exist with the standing and skill to audit it. That is a narrower, more honest promise than claiming to eliminate capture.

Because this is an armchair sketch, the only way to find out what holds up and what breaks is polycentric, ordinary experimentation inside the interregnum: building public model and inference capacity even several months behind the frontier; running municipal or sectoral pilots that pair deliberation with bounded, revocable delegation; developing public fidelity benchmarks to see where agentic representation flattens minorities; and laying the legal groundwork for compute-as-utility and collective data intermediaries.

The drift from the myth of the free market to asymmetric 1-to-1 algorithmic extraction follows the logic of an economic system that stripped away social constraints while monopolizing the tools used to measure and govern it. Because AI is eroding the temporal and informational foundations of traditional macroeconomics, retreating to 20th-century institutions is off the table. This sketch is incomplete, exposed to its own failure modes, and full of open political fights. The alternative to arguing over messy drafts now is letting the agentic layer of the economy harden into a proprietary tollbooth by default.

---

## References

Acemoglu, D. (2023). Harms of AI. In J. B. Bullock et al. (Eds.), *The Oxford handbook of AI governance* (pp. 660–706). Oxford University Press.

Acemoglu, D. (2024). *The simple macroeconomics of AI* (NBER Working Paper No. 32487). National Bureau of Economic Research.

Acemoglu, D., Johnson, S., & Robinson, J. (2004). *Institutions as the fundamental cause of long-run growth* (NBER Working Paper No. 10481). National Bureau of Economic Research.

Acemoglu, D., Makhdoumi, A., Malekian, A., & Ozdaglar, A. (2022). Too much data: Prices and inefficiencies in data markets. *American Economic Journal: Microeconomics*, 14(4), 218–256.

Anthropic. (2025). *Project Deal: Evaluating AI agents in negotiation*. https://www.anthropic.com/research/project-deal

Arnott, R., Greenwald, B., & Stiglitz, J. E. (1994). Information and economic efficiency. *Information Economics and Policy*, 6(1), 77–82.

Arrow, K. J. (1951). *Social choice and individual values*. John Wiley & Sons.

Assad, S., Clark, R., Ershov, D., & Xu, L. (2024). Algorithmic pricing and competition: Empirical evidence from the German retail gasoline market. *Journal of Political Economy*, 132(3), 723–771.

Bansal, G., et al. (2025). Magentic Marketplace: An open-source environment for evaluating agentic markets. *arXiv*. https://arxiv.org/abs/2510.25779

Bar-Gill, O. (2019). Algorithmic price discrimination when demand is a function of both preferences and (mis)perceptions. *The University of Chicago Law Review*, 86(2).

Bergemann, D., Bonatti, A., & Gan, T. (2020). The economics of social data. *SSRN Electronic Journal*. https://doi.org/10.2139/ssrn.3548336

Bowles, S., & Gintis, H. (1993). The revenge of homo economicus: Contested exchange and the revival of political economy. *Journal of Economic Perspectives*, 7(1), 83–102.

Braun, B. (2020). Central banking and the infrastructural power of finance: The case of ECB support for repo and securitization markets. *Socio-Economic Review*, 18(2), 395–418.

Calvano, E., Calzolari, G., Denicolò, V., & Pastorello, S. (2020). Artificial intelligence, algorithmic pricing, and collusion. *American Economic Review*, 110(10), 3267–3297.

Cavallo, A., & Kryvtsov, O. (2024). *Price discounts and cheapflation during the post-pandemic inflation surge* (NBER Working Paper). National Bureau of Economic Research.

Christophers, B. (2020). *Rentier capitalism: Who owns the economy, and who pays for it?* Verso.

Coase, R. H. (1937). The nature of the firm. *Economica*, 4(16), 386–405.

D'Acunto, F., Malmendier, U., Ospina, J., & Weber, M. (2021). Exposure to grocery prices and inflation expectations. *Journal of Political Economy*, 129(5), 1615–1639.

Data cooperatives: Democratic models for ethical data stewardship. (2025). *arXiv*. https://arxiv.org/html/2504.10058v1

D'Elia, E. (2012). *MPRA Working Paper No. 36018*. Munich Personal RePEc Archive.

De Loecker, J., Eeckhout, J., & Unger, G. (2020). The rise of market power and the macroeconomic implications. *The Quarterly Journal of Economics*, 135(2), 561–644.

Dubé, J.-P., & Misra, S. (2023). Personalized pricing and consumer welfare. *Journal of Political Economy*, 131(1), 131–189.

Duncan, J. (2023). Data protection beyond data rights: Governing data as a collective resource. *Internet Policy Review*, 12(3).

European Central Bank. (2023). *Price-setting Microdata Analysis (PRISMA) Research Network: Final report*.

Federal Trade Commission. (2025). *Surveillance pricing 6(b) study: Research summaries on staff perspective*.

Fish, S., Gonczarowski, Y. A., & Shorrer, R. I. (2024). Algorithmic collusion by large language models. *arXiv*. https://arxiv.org/abs/2404.00806

Fourcade, M., Ollion, E., & Algan, Y. (2015). The superiority of economists. *Journal of Economic Perspectives*, 29(1), 89–114.

Fraser, N. (2014). Behind Marx’s hidden abode: For an expanded conception of capitalism. *New Left Review*, 86, 55–72.

Friedman, M. (1982). *Capitalism and freedom* (2nd ed.). University of Chicago Press.

Fulay, S., Zhu, L., & Bakker, M. A. (2025). From delegates to trustees: Designing AI representatives for democratic governance. *arXiv*. https://arxiv.org/abs/2510.12689

Geertz, C. (1978). The bazaar economy: Information and search in peasant marketing. *American Economic Review*, 68(2), 28–32.

Glandon, P. J., Kuttner, K., Mazumder, S., & Stroup, C. (2023). Macroeconomic research, present and past. *Journal of Economic Literature*, 61(3), 1088–1126.

Granovetter, M. (1985). Economic action and social structure: The problem of embeddedness. *American Journal of Sociology*, 91(3), 481–510.

Greenwald, B. C., & Stiglitz, J. E. (1986). Externalities in economies with imperfect information and incomplete markets. *The Quarterly Journal of Economics*, 101(2), 229–264.

Habermolt: Delegating deliberation to AI representatives. (2026). *arXiv*. https://arxiv.org/html/2605.24413

Harcourt, B. E. (2011). *The illusion of free markets: Punishment and the myth of natural order*. Harvard University Press.

Hayek, F. A. (1945). The use of knowledge in society. *American Economic Review*, 35(4), 519–530.

Holmes, D. R. (2013). *Economy of words: Communicative imperatives in central banks*. University of Chicago Press.

Hoover Institution. (n.d.). *Stanford study of liquid democracy in 18 DAOs*. Stanford University. Retrieved November 30, 2026, from https://www.hoover.org/node/364408

Jaravel, X. (2019). The unequal gains from product innovations: Evidence from the U.S. retail sector. *The Quarterly Journal of Economics*, 134(2), 715–783.

Jaravel, X. (2021). Inflation inequality: Measurement, causes, and policy implications. *Annual Review of Economics*, 13(1), 599–629.

Kalecki, M. (1943). Political aspects of full employment. *The Political Quarterly*, 14(4), 322–331.

Kallus, N., & Zhou, A. (2021). Fairness, welfare, and equity in personalized pricing. In *Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency (FAccT '21)*. https://doi.org/10.1145/3442188.3445919

Kaplan, G., & Schulhofer-Wohl, S. (2017). Inflation at the household level. *Journal of Monetary Economics*, 91, 19–38.

Kapp, K. W. (1950). *The social costs of private enterprise*. Harvard University Press.

Khan, L. M. (2017). Amazon’s antitrust paradox. *Yale Law Journal*, 126(3), 710–805.

Kling, C. C., Kunegis, J., Hartmann, H., Strohmaier, M., & Staab, S. (2015). Voting behaviour and power in online democracy: A study of LiquidFeedback in Germany’s Pirate Party. *Proceedings of the International AAAI Conference on Web and Social Media*, 9(1), 208–217.

Krippner, G. R. (2011). *Capitalizing on crisis: The political origins of the rise of finance*. Harvard University Press.

Landemore, H. (2020). *Open democracy: Reinventing popular rule for the twenty-first century*. Princeton University Press.

Large language models and augmented democracy. (2026). *arXiv*. https://arxiv.org/pdf/2610.04412

Lavi, S. (2025). One person, one bot: AI delegates and the future of democratic representation. *arXiv*. https://arxiv.org/abs/2504.01039

Lombardelli, C., & Patel, R. (2026, April 7). This time it’s personal: The rise of dynamic, personalised pricing and what it means for inflation. *Bank of England Bank Insights*. https://www.bankofengland.co.uk/bank-insights/2026/this-time-its-personal-the-rise-of-dynamic-personalised-pricing-and-what-it-means-for-inflation

Mazzucato, M. (2018). *The value of everything: Making and taking in the global economy*. Allen Lane.

Mirowski, P. (2013). *Never let a serious crisis go to waste: How neoliberalism survived the financial meltdown*. Verso.

Monnet, E. (2018). *Controlling credit: Central banking and the planned economy in postwar France, 1948–1973*. Cambridge University Press.

Narechania, T. N., & Sitaraman, G. (2024). An antimonopoly approach to governing artificial intelligence. *Yale Law & Policy Review*, 43(1), 95–190.

Ostrom, E. (2010). Beyond markets and states: Polycentric governance of complex economic systems. *American Economic Review*, 100(3), 641–672.

Park, J. S., et al. (2024). Generative agent simulations of 1,000 people. *arXiv*. https://arxiv.org/abs/2411.10109

Polanyi, K. (1944). *The great transformation: The political and economic origins of our time*. Farrar & Rinehart.

Ragkousis, A. (2024). Amartya Sen as a neoclassical economist. *Journal of Economic Issues*, 58(1), 24–58.

Rhodes, A., & Zhou, J. (2024). Personalized pricing and competition. *American Economic Review*, 114(7), 2141–2170.

Rodrik, D. (2011). *The globalization paradox: Democracy and the future of the world economy*. W. W. Norton & Company.

Royal Commission into the Robodebt Scheme. (2023). *Report*. Commonwealth of Australia.

Spash, C. L. (2024). *Foundations of social ecological economics: The fight for revolutionary change in economic thought*. Manchester University Press.

Stiglitz, J. E. (1989). *Markets and development* (NBER Working Paper No. 2961). National Bureau of Economic Research.

Stiglitz, J. E. (2009). Government failure vs. market failure: Principles of regulation. In E. J. Balleisen & D. A. Moss (Eds.), *Government and markets: Toward a new theory of regulation* (pp. 13–51). Cambridge University Press.

Streeck, W. (2014). *Buying time: The delayed crisis of democratic capitalism*. Verso.

Tessler, M. H., et al. (2024). AI can help humans find common ground in democratic deliberation. *Science*, 386(6719), Article eadq2852.

US Department of Justice. (2025, November). *Justice Department requires RealPage to end sharing of competitively sensitive information and algorithmic pricing practices* [Press release].

Wang, A., Morgenstern, J., & Dickerson, J. P. (2024). Large language models that replace human participants can harmfully misportray and flatten identity groups. *arXiv*. https://arxiv.org/abs/2402.01908

Weber, I. M., & Wasner, E. (2023). Sellers’ inflation, profits and conflict: Why can large firms hike prices in an emergency? *Review of Keynesian Economics*, 11(2), 183–213.

Widder, D. G., Whittaker, M., & West, S. M. (2024). Why "open" AI systems are actually closed, and why this matters. *Nature*, 635(8040), 827–833.

Zhu, S., et al. (2025). The automated but risky game: Modeling and evaluating AI agents in consumer negotiations. *arXiv*. https://arxiv.org/abs/2506.00073
