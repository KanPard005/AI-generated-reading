---
title: "Social Learning: A Technical Primer"
subtitle: "How agents aggregate decentralized information, when they reach a consensus, and when that consensus is actually right."
topic: science
tags: [social-learning, game-theory, network-science, beliefs, probability, martingales]
reading_time: 25
date: 2026-12-10
level: advanced
summary: "A structured guide to the social learning literature for reading research papers. Covers the canonical model taxonomy (sequential vs. repeated, Bayesian vs. non-Bayesian, actions vs. beliefs), information cascades and Smith–Sørensen's bounded/unbounded belief dichotomy, Acemoglu et al.'s expanding observations, repeated Bayesian agreement and Mossel–Sly–Tamuz egalitarian networks, DeGroot updating and Golub–Jackson's wisdom-of-crowds theorem, log-linear non-Bayesian learning, and modern frontiers in learning speed and model misspecification."
brief: "A 20–30 minute primer on social learning: how prior works set up the problem of information aggregation, consensus, and asymptotic learning, and what main results have been proven."
references:
  - title: "DeGroot (1974). Reaching a Consensus. Journal of the American Statistical Association 69(345), 118–121."
    note: "Foundational linear averaging model of opinion dynamics and consensus via Markov chain convergence."
  - title: "Aumann (1976). Agreeing to Disagree. Annals of Statistics 4(6), 1236–1239."
    note: "Proves that Bayesian agents with a common prior cannot have common knowledge of differing posteriors."
  - title: "Geanakoplos & Polemarchakis (1982). We Can't Disagree Forever. Journal of Economic Theory 28(1), 192–200."
    note: "Shows that repeated communication of posteriors yields consensus in finite time, though not necessarily full information aggregation."
  - title: "Banerjee (1992). A Simple Model of Herd Behavior. Quarterly Journal of Economics 107(3), 797–817."
    note: "Pioneering sequential social learning model demonstrating rational herding on incorrect actions."
  - title: "Bikhchandani, Hirshleifer & Welch (1992). A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades. Journal of Political Economy 100(5), 992–1026."
    note: "Introduces informational cascades and derives exact cascade probabilities in the binary sequential model."
  - title: "Smith & Sørensen (2000). Pathological Outcomes of Observational Learning. Econometrica 68(2), 371–398."
    note: "Sharp characterization of sequential asymptotic learning via bounded vs. unbounded private beliefs, plus confounded learning."
  - title: "Gale & Kariv (2003). Bayesian Learning in Social Networks. Games and Economic Behavior 45(2), 329–346."
    note: "Extends Bayesian observational learning to repeated interaction on a fixed social network."
  - title: "Rosenberg, Solan & Vieille (2009). Informational Externalities and Emergence of Consensus. Games and Economic Behavior 66(2), 979–994."
    note: "Proves emergence of consensus among forward-looking Bayesian agents via the imitation principle and martingale convergence."
  - title: "Golub & Jackson (2010). Naïve Learning in Social Networks and the Wisdom of Crowds. American Economic Journal: Microeconomics 2(1), 112–149."
    note: "Characterizes when DeGroot consensus converges to the truth: if and only if the maximum social influence vanishes."
  - title: "Acemoglu, Ozdaglar & ParandehGheibi (2010). Spread of (Mis)Information in Social Networks. Games and Economic Behavior 70(2), 194–227."
    note: "Shows how stubborn agents holding conflicting opinions prevent consensus and induce persistent polarization."
  - title: "Acemoglu, Dahleh, Lobel & Ozdaglar (2011). Bayesian Learning in Social Networks. Review of Economic Studies 78(4), 1201–1236."
    note: "Generalizes sequential Bayesian learning to arbitrary observation networks; introduces the expanding observations condition."
  - title: "Acemoglu & Ozdaglar (2011). Opinion Dynamics and Learning in Social Networks. Dynamic Games and Applications 1(1), 3–49."
    note: "Comprehensive survey bridging Bayesian learning, DeGroot dynamics, and stubborn agents."
  - title: "Golub & Jackson (2012). How Homophily Affects the Speed of Learning and Best-Response Dynamics. Quarterly Journal of Economics 127(3), 1287–1338."
    note: "Links homophily to the spectral gap of the trust matrix and shows how segregation slows consensus."
  - title: "Jadbabaie, Molavi, Sandroni & Tahbaz-Salehi (2012). Non-Bayesian Social Learning. Games and Economic Behavior 76(1), 210–225."
    note: "Combines local Bayesian updating on fresh private signals with linear averaging of neighbors' beliefs."
  - title: "Mossel, Sly & Tamuz (2014). Asymptotic Learning on Bayesian Social Networks. Probability Theory and Related Fields 158, 127–157."
    note: "Establishes general agreement and asymptotic learning results on infinite and large finite Bayesian graphs."
  - title: "Mossel, Sly & Tamuz (2015). Strategic Learning and the Topology of Social Networks. Econometrica 83(5), 1755–1794."
    note: "Introduces egalitarian networks and proves that bounded-degree undirected networks achieve asymptotic learning even with bounded signals."
  - title: "Molavi, Tahbaz-Salehi & Jadbabaie (2018). A Theory of Non-Bayesian Social Learning. Econometrica 86(2), 445–490."
    note: "Provides an axiomatic foundation (imperfect recall) for log-linear non-Bayesian learning and characterizes learning rates via KL divergence."
  - title: "Frick, Iijima & Ishii (2020). Misinterpreting Others and the Fragility of Social Learning. Econometrica 88(6), 2281–2328."
    note: "Proves that arbitrarily small misspecification of other agents' types can cause complete breakdown of social learning."
  - title: "Harel, Mossel, Strack & Tamuz (2021). Rational Groupthink. Quarterly Journal of Economics 136(1), 621–668."
    note: "Shows that rational Bayesian agents can suffer arbitrarily slow learning due to conformity suppressing private signals."
---

Two restaurants sit side by side on an unfamiliar street. Your guidebook favors Restaurant A, yet Restaurant B is packed and A is empty. Assuming the diners ahead of you also had noisy clues about food quality, you reasonably infer that their collective evidence outweighs your guidebook, and you walk into B. The next tourist sees an even fuller B and does the same. By the end of the evening, everyone is eating at B—even if A is better and only the first two diners happened to get bad advice.

This vignette is the organizing puzzle of **social learning**: when scattered agents each hold a noisy clue about an unknown state of the world and learn by observing one another, **do they reach a consensus**, and **is that consensus right**?

Across economics, probability, and computer science, forty years of papers dissect this question along four axes: whether agents move *sequentially* or interact *repeatedly* on a network; whether they observe *coarse actions* or *continuous beliefs*; whether they update via *Bayes' rule* or a *heuristic*; and whether private signals are *bounded* or *unbounded* in strength. Almost every theorem in the literature characterizes how a choice of those four axes governs consensus and truth.

> **Notation.** An unknown state $$\theta \in \Theta$$ is drawn from a prior (typically binary $$\Theta = \{0, 1\}$$ or continuous $$\Theta = \mathbb{R}$$). Agents $$i \in V$$ receive conditionally independent private signals $$s_i \sim F_\theta$$ with density/mass $$f_\theta$$. For binary states, the **private log-likelihood ratio** is $$\ell(s) = \log(f_1(s)/f_0(s))$$ and the **private belief** is $$p(s) = \Pr(\theta = 1 \mid s)$$. A graph $$G = (V, E)$$ specifies who observes whom.
{: .aside}

## 1. Anatomy of a social learning model

When you open a social learning paper, the first page fixes three modeling ingredients and tests two outcomes.

<div class="flow">
<div class="flow-box flow-box--ghost"><b>1. Private Information</b>State \(\theta \in \Theta\); each agent \(i\) receives signal \(s_i \sim F_\theta\) (bounded vs. unbounded strength).</div>
<div class="flow-arrow">protocol</div>
<div class="flow-box"><b>2. Interaction &amp; Observability</b>Sequential (act once, observe predecessors) vs. Repeated on graph \(G\); observe discrete actions \(a_j\) vs. continuous beliefs \(x_j\).</div>
<div class="flow-arrow">inference</div>
<div class="flow-box"><b>3. Updating Rule</b>Full Bayesian inference (knows \(G\) and \(F_\theta\)) vs. Non-Bayesian heuristics (DeGroot linear or log-linear averaging).</div>
<div class="flow-arrow">outcomes</div>
<div class="flow-box flow-box--accent"><b>4. Two Benchmarks</b>(a) <em>Consensus:</em> do actions/beliefs converge to a common limit? (b) <em>Asymptotic learning:</em> does that limit match \(\theta\)?</div>
<p class="chart-caption">Every social learning model specifies these three ingredients and asks whether society reaches consensus and truth.</p>
</div>

### Consensus vs. asymptotic learning

Always separate **agreement** from **accuracy**. A society can easily reach unanimous agreement on the wrong answer.

> **Definition (Consensus and Asymptotic Learning).** Let $$a_{i,t}$$ be agent i's action or belief targeting $$\theta$$.
>
> 1. **Asymptotic consensus:** On a fixed network, $$\lim_{t \to \infty} (a_{i,t} - a_{j,t}) = 0$$ almost surely for all agents i and j.
> 2. **Asymptotic learning (wisdom of crowds):** In sequential models, $$\lim_{t \to \infty} \Pr(a_t = \theta) = 1$$ (weak) or $$a_t \to \theta$$ almost surely (strong). In growing networks $$(G_n)$$, long-run actions or beliefs converge in probability to $$\theta$$ as $$n \to \infty$$.
{: .definition}

### Bounded vs. unbounded private beliefs

In Bayesian models with discrete actions, the decisive property of $$F_\theta$$ is whether an agent can occasionally receive an *arbitrarily strong* signal.

> **Definition (Bounded vs. Unbounded Private Beliefs; Smith & Sørensen, 2000).** For binary $$\theta$$ with equal prior, let $$[\underline{\beta}, \overline{\beta}]$$ be the convex hull of the support of $$p(s)$$. Private beliefs are **bounded** if $$0 < \underline{\beta} \le \overline{\beta} < 1$$ (equivalently, $$\lvert \ell(s) \rvert$$ is bounded), and **unbounded** if $$\underline{\beta} = 0$$ and $$\overline{\beta} = 1$$ (as with Gaussian signals $$s_i \sim \mathcal{N}(\theta, \sigma^2)$$).
{: .definition}

When agents observe only **binary actions** rather than raw signals, an agent whose social prior is already 0.99 will ignore a bounded signal that only shifts odds by a factor of 3. The moment her action stops depending on her private signal, her choice transmits **zero new information** to everyone behind her. Unbounded signals prevent this freeze: no matter how confident the public belief, a sufficiently strong signal can always overturn it.

### Map of the canonical frameworks

| Framework | Landmark Papers | Consensus? | Asymptotic Learning? | Main Obstruction |
|---|---|---|---|---|
| **Sequential Bayesian (full history)** | Banerjee (1992); BHW (1992); Smith & Sørensen (2000) | Always (a.s.) | Iff **unbounded** private beliefs | Information cascades / wrong herds |
| **Sequential Bayesian (network)** | Acemoglu, Dahleh, Lobel & Ozdaglar (2011) | Under mild conditions | Unbounded + **expanding observations** | Over-reliance on a finite early clique |
| **Repeated Bayesian (network)** | Geanakoplos & Polemarchakis (1982); Mossel, Sly & Tamuz (2014, 2015) | Always on connected graphs | Unbounded, or bounded + **egalitarian** graph | Hubs / "royal families" under bounded signals |
| **Non-Bayesian: DeGroot** | DeGroot (1974); Golub & Jackson (2010, 2012) | Strongly connected & aperiodic | Iff **max influence vanishes** ($$\max_i s_i \to 0$$) | Prominent hubs; homophily slows speed |
| **Non-Bayesian: Log-linear** | Jadbabaie et al. (2012); Molavi, Tahbaz-Salehi & Jadbabaie (2018) | Strongly connected | Always (under global identifiability) | Non-strongly-connected / stubborn nodes |

## 2. Sequential Bayesian learning and cascades

**Banerjee (1992)** and **Bikhchandani, Hirshleifer, and Welch (1992)** (BHW) introduced the canonical sequential model. Agents $$t = 1, 2, \dots$$ act once in order:

- Binary state $$\theta \in \{0, 1\}$$ with equal prior 1/2.
- Independent binary signals $$s_t \in \{L, H\}$$ with accuracy $$\Pr(H \mid \theta=1) = \Pr(L \mid \theta=0) = p \in (1/2, 1)$$.
- Agent t observes the full public action history $$h_t = (a_1, \dots, a_{t-1})$$ (not past signals), chooses $$a_t \in \{0, 1\}$$, and earns $$\mathbf{1}\{a_t = \theta\}$$.

Let $$q_t = \Pr(\theta = 1 \mid h_t)$$ be the **public belief**. Agent t's posterior odds are

$$
\frac{\Pr(\theta = 1 \mid h_t, s_t)}{\Pr(\theta = 0 \mid h_t, s_t)} = \frac{q_t}{1 - q_t} \cdot \frac{\Pr(s_t \mid \theta = 1)}{\Pr(s_t \mid \theta = 0)}.
$$

She picks 1 if posterior odds exceed 1, picks 0 if below 1, and breaks ties in favor of her own private signal.

> **Example 1 (Exact cascade probabilities in BHW, 1992).** Suppose the true state is $$\theta = 1$$.
>
> - **Agent 1** sees nothing and follows $$s_1$$; her action reveals $$s_1$$.
> - **Agent 2** follows $$s_2$$ if $$s_2 = s_1$$, and also follows $$s_2$$ on a tie ($$s_2 \neq s_1$$). Thus $$a_2$$ reveals $$s_2$$.
> - **Agent 3** faces three cases:
>   1. If $$a_1 = a_2 = 1$$, public odds are $$(p/(1-p))^2$$. Even if $$s_3 = L$$, posterior odds are $$p/(1-p) > 1$$, so Agent 3 chooses 1 **regardless of $$s_3$$**. Because $$a_3$$ reveals nothing, $$q_4 = q_3$$, and every subsequent agent copies 1: a **correct cascade**.
>   2. If $$a_1 = a_2 = 0$$, by symmetry a **wrong cascade** locks everyone onto 0 forever.
>   3. If $$a_1 \neq a_2$$, the signals cancel, $$q_3 = 1/2$$, and the game resets at Agent 3!
>
> Each pair of agents triggers a correct cascade with probability $$p^2$$, a wrong cascade with probability $$(1-p)^2$$, and a reset with probability $$2p(1-p)$$. Summing the geometric series gives
>
> $$
> \Pr(\text{correct cascade}) = \frac{p^2}{p^2 + (1-p)^2}, \qquad \Pr(\text{wrong cascade}) = \frac{(1-p)^2}{p^2 + (1-p)^2},
> $$
>
> while the probability of remaining undecided after $$2k$$ agents decays as $$[2p(1-p)]^k \to 0$$.
{: .example}

Thus **consensus is guaranteed, yet asymptotic learning fails**: even with infinitely many rational agents whose signals are 60% accurate ($$p = 0.6$$), society herds onto the wrong action $$4/13 \approx 30.8\%$$ of the time.

<div class="chart">
<script type="application/vnd.vegalite+json">
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "height": 230,
  "data": {"sequence": {"start": 0.505, "stop": 0.995, "step": 0.01, "as": "p"}},
  "transform": [
    {"calculate": "(datum.p * datum.p) / (datum.p * datum.p + (1 - datum.p) * (1 - datum.p))", "as": "Correct cascade"},
    {"calculate": "((1 - datum.p) * (1 - datum.p)) / (datum.p * datum.p + (1 - datum.p) * (1 - datum.p))", "as": "Wrong cascade"},
    {"fold": ["Correct cascade", "Wrong cascade"], "as": ["Outcome", "Probability"]}
  ],
  "mark": {"type": "line", "strokeWidth": 2.5},
  "encoding": {
    "x": {"field": "p", "type": "quantitative", "title": "Private signal accuracy p"},
    "y": {"field": "Probability", "type": "quantitative", "title": "Long-run probability", "scale": {"domain": [0, 1]}},
    "color": {"field": "Outcome", "type": "nominal"},
    "strokeDash": {"field": "Outcome", "type": "nominal"}
  }
}
</script>
<p class="chart-caption">Long-run cascade probabilities in the binary BHW (1992) model. Even at p = 0.7, rational agents herd on the wrong action 15.5% of the time.</p>
</div>

### The Smith–Sørensen dichotomy

**Smith and Sørensen (2000)** generalized BHW to arbitrary signal distributions and sharpened the distinction between a **cascade** (actions become completely independent of private signals, freezing $$q_t$$) and a **herd** (all agents take the same action from some finite time onward, even if $$q_t$$ still drifts slightly). With continuous signals, strict cascades need not occur—yet wrong herds still occur whenever private beliefs are bounded.

> **Theorem 1 (Sequential Asymptotic Learning; Smith & Sørensen, 2000).** In binary sequential learning with full action history:
>
> 1. **Unbounded private beliefs:** $$q_t \to \mathbf{1}\{\theta = 1\}$$ almost surely, and **asymptotic learning holds** ($$a_t \to \theta$$ a.s.).
> 2. **Bounded private beliefs:** If $$0 < \underline{\beta} \le \overline{\beta} < 1$$, then $$q_t$$ converges almost surely to a limit in $$[0, 1 - \overline{\beta}] \cup [1 - \underline{\beta}, 1]$$, a **herd** occurs almost surely, and **wrong herds occur with strictly positive probability**.
{: .theorem}

> **Proof sketch (Martingale + Overturning Principle).** The public belief $$q_t = \mathbb{E}[\mathbf{1}\{\theta = 1\} \mid h_t]$$ is a bounded martingale, so by Doob's **Martingale Convergence Theorem**, $$q_t \to q_\infty$$ almost surely.
>
> Any limit point $$q_\infty$$ must be stationary—if observing $$a_t$$ still moved $$q_t$$ by a non-vanishing amount with positive probability, that would contradict $$q_{t+1} - q_t \to 0$$. Under **unbounded beliefs**, no interior $$q \in (0, 1)$$ is stationary because signals strong enough to overturn $$q$$ occur with positive probability, forcing $$q_\infty \in \{0, 1\}$$. To rule out convergence to the *wrong* certainty ($$q_\infty = 0$$ when $$\theta = 1$$), note that the likelihood ratio $$\lambda_t = (1 - q_t)/q_t$$ is a nonnegative martingale *under $$\theta = 1$$*, so $$\lambda_t \to \lambda_\infty < \infty$$ a.s., which makes $$q_\infty = 0$$ impossible. Thus $$q_\infty = 1$$ a.s. Under **bounded beliefs**, once $$q_t$$ enters the cascade region $$[0, 1-\overline{\beta}]$$ (which happens with positive probability after an unlucky initial streak), private signals can no longer overturn it.
{: .proof}

> **Key takeaway (The Martingale Template).** Almost every Bayesian social learning proof follows this three-step template: (1) invoke martingale convergence to obtain a limit belief, (2) show any non-extreme limit would still allow informative actions (contradicting convergence), and (3) use the likelihood-ratio martingale under the true state to rule out convergence to the wrong certainty.
{: .key}

With **heterogeneous preferences** (e.g., types who disagree on which action is optimal), Smith and Sørensen also identified **confounded learning**: $$q_t$$ can stall at an *interior* belief where action probabilities match across states, yielding neither consensus nor truth.

## 3. Sequential learning on networks

What if agent n does not observe the entire history, but only a (possibly random) neighborhood $$B(n) \subseteq \{1, \dots, n-1\}$$? **Acemoglu, Dahleh, Lobel, and Ozdaglar (2011)** (ADLO) solved this **sequential network** model: each agent n draws neighborhood $$B(n) \sim \mathbb{Q}_n$$, observes $$\{(k, a_k) : k \in B(n)\}$$ and her private signal, and plays a Perfect Bayesian Equilibrium action.

Because different agents see different subsets of history, there is no single shared public martingale. Yet ADLO showed that asymptotic learning requires only one minimal connectivity condition.

> **Definition (Expanding Observations; Acemoglu et al., 2011).** A network topology $$(\mathbb{Q}_n)$$ satisfies **expanding observations** if for every finite integer K,
>
> $$
> \lim_{n \to \infty} \mathbb{Q}_n\Big(\max_{k \in B(n)} k < K\Big) = 0.
> $$
{: .definition}

In words, no finite early clique $$\{1, \dots, K\}$$ can permanently monopolize society's observations. This is remarkably permissive: observing just your immediate predecessor ($$B(n) = \{n - 1\}$$, a directed line) or one uniformly random predecessor satisfies expanding observations, whereas observing only Agent 1 (a star) violates it.

> **Theorem 2 (Sequential Network Learning; Acemoglu et al., 2011).** With **unbounded private beliefs** and **expanding observations**, **asymptotic learning** holds in every equilibrium: $$\lim_{n \to \infty} \Pr(a_n = \theta) = 1$$. Conversely, if expanding observations fails, asymptotic learning fails.
{: .theorem}

> **Proof idea (Improvement Principle).** Let $$V_n = \Pr(a_n = \theta)$$ be agent n's accuracy. Because agent n can always copy her best-informed neighbor $$k \in B(n)$$ and—with unbounded beliefs—strictly improve upon k by overriding k whenever her own signal is overwhelmingly strong, there exists a strictly increasing map $$\Phi(v) > v$$ (for $$v < 1$$) such that
>
> $$
> V_n \ge \mathbb{E}\Big[\Phi\big(\max_{k \in B(n)} V_k\big)\Big].
> $$
>
> Under expanding observations, $$\liminf_{n \to \infty} V_n$$ must be a fixed point of $$\Phi$$, which can only be 1.
{: .proof}

Under **bounded private beliefs**, deterministic networks (like the full history or a directed line) still fail to learn. Strikingly, however, ADLO showed that *stochastic* networks can sometimes rescue bounded-signal learning: if some agents observe *nobody* ($$B(n) = \emptyset$$), they act purely on their private signals—acting as uncorrupted "information injectors" whose actions later agents can sample and average.

## 4. Repeated Bayesian learning on networks

Now consider a fixed society on a graph $$G = (V, E)$$. Agents receive initial private signals at $$t = 0$$ and **repeatedly** choose actions (or announce beliefs) at $$t = 1, 2, \dots$$ while observing their neighbors $$N(i)$$. Here **consensus** (as $$t \to \infty$$ on fixed G) and **truth** (as $$n \to \infty$$ on growing $$G_n$$) split cleanly.

### Consensus: why Bayesians can't disagree forever

The starting point is **Aumann (1976)**: Bayesians with a common prior cannot have common knowledge of differing posteriors. **Geanakoplos and Polemarchakis (1982)** made this dynamic—two agents repeatedly announcing posteriors reach exact **consensus** in finite time, though their agreed posterior *need not* equal the pooled-information truth!

When agents observe only **binary actions** on a connected graph, **Gale and Kariv (2003)**, **Rosenberg, Solan, and Vieille (2009)**, and **Mossel, Sly, and Tamuz (2014)** proved that agreement still emerges universally.

> **Theorem 3 (Bayesian Agreement; Rosenberg, Solan & Vieille, 2009; Mossel, Sly & Tamuz, 2014).** Let G be a strongly connected (or connected undirected) finite graph. If agents receive private signals at $$t = 0$$ and repeatedly choose binary actions to maximize expected payoff (myopically or with discounting) while observing neighbors' actions, then (for generic payoffs without exact ties) all agents converge almost surely to the **same limiting action** $$a_\infty$$.
{: .theorem}

> **Proof idea (Imitation Principle).** Each agent's belief $$p_{i,t} = \Pr(\theta = 1 \mid \mathcal{I}_{i,t})$$ is a bounded martingale, so $$p_{i,t} \to p_{i,\infty}$$ and $$a_{i,t} \to a_{i,\infty}$$ a.s. Suppose neighbor j settles on 1 while i settles on 0. Since i observes j forever, the event $$\{a_{j,\infty} = 1\}$$ lies in i's limiting information $$\mathcal{I}_{i,\infty}$$. If j earns strictly higher expected payoff than i on the disagreement event, i could strictly improve by **imitating** j, contradicting optimality. Strong connectivity propagates agreement across the entire graph.
{: .proof}

### Truth: egalitarian networks and the failure of hubs

On a growing sequence of connected graphs $$G_n$$, Theorem 3 guarantees consensus, but **is the consensus correct**? With unbounded signals, yes on *any* connected graph (the most extreme signal in the network dominates). With **bounded signals**, topology is decisive.

Compare a **Star / Royal Family** (everyone observes a central hub or small clique of k royals, so the periphery locks onto the royals' bounded signals before aggregating its own—failing asymptotic learning) against a **bounded-degree undirected graph** (like a ring, grid, or d-regular graph).

> **Definition (Egalitarian Network; Mossel, Sly & Tamuz, 2015).** A sequence of strongly connected graphs $$(G_n)$$ is **$$(d, L)$$-egalitarian** if every node has out-degree at most d, and whenever i observes j, there is a directed path from j back to i of length at most L (every undirected graph of max degree d is $$(d, 1)$$-egalitarian).
{: .definition}

> **Theorem 4 (Topology and Asymptotic Learning; Mossel, Sly & Tamuz, 2015).** With i.i.d. non-trivial (even **bounded**) private signals, repeated Bayesian learning on any sequence of $$(d, L)$$-egalitarian graphs with $$\lvert V(G_n) \rvert \to \infty$$ achieves **asymptotic learning**:
>
> $$
> \lim_{n \to \infty} \Pr(a_\infty^{(n)} = \theta) = 1.
> $$
>
> Conversely, on non-egalitarian graphs (such as stars or royal-family graphs), asymptotic learning can **fail** under bounded signals.
{: .theorem}

Why? In an egalitarian graph, bounded degree ensures arbitrarily many *well-separated* regions with independent initial signals. Via an ergodicity / unimodular-limit argument combined with the imitation principle, those independent regions cannot all be silenced by a finite misleading pocket—forcing the consensus to match $$\theta$$ with probability approaching 1.

## 5. Non-Bayesian learning: DeGroot and wisdom of crowds

Exact Bayesian inference on a general graph is computationally intractable (#P-hard): an agent must track the entire topology and deconvolve how her own past signal echoed around cycles. **DeGroot (1974)** proposed the simplest behavioral alternative: **linearly average your neighbors' opinions**.

### DeGroot consensus and social influence

Agents start with real-valued beliefs $$x(0) \in \mathbb{R}^n$$ about a true state $$\mu \in \mathbb{R}$$ and update via a row-stochastic **trust matrix** T ($$T_{ij} \ge 0$$, $$\sum_j T_{ij} = 1$$):

$$
x(t + 1) = T x(t) \implies x(t) = T^t x(0).
$$

Because T is a Markov transition matrix, the **Perron–Frobenius theorem** immediately settles consensus.

> **Theorem 5 (DeGroot Consensus; DeGroot, 1974).** If the directed graph of positive weights in T is **strongly connected** and **aperiodic** (e.g., positive self-weights $$T_{ii} > 0$$), there is a unique stationary distribution $$s \in \Delta(\{1, \dots, n\})$$ solving $$s^\top T = s^\top$$, and for every initial vector $$x(0)$$,
>
> $$
> \lim_{t \to \infty} x_i(t) = \sum_{j=1}^n s_j x_j(0) = s^\top x(0) \qquad \text{for all } i.
> $$
{: .theorem}

The stationary weight $$s_j$$—agent j's **eigenvector centrality**—is her exact **social influence** on the final consensus. DeGroot agents are *naïve* because they suffer from **persuasion bias**: they repeatedly double-count opinions echoing around cycles.

### Golub and Jackson's Wisdom of Crowds theorem

Does persuasion bias destroy accuracy? Suppose initial beliefs are independent, unbiased estimates $$x_i(0) = \mu + \varepsilon_i$$ with $$\mathbb{E}[\varepsilon_i] = 0$$ and uniformly bounded variances $$\operatorname{Var}(\varepsilon_i) = \sigma_i^2 \in [\underline{\sigma}^2, \overline{\sigma}^2]$$. A sequence of convergent networks $$(T^{(n)})$$ is **wise** if the consensus $$x_\infty^{(n)} = s^{(n)\top} x^{(n)}(0)$$ converges in probability to $$\mu$$.

> **Theorem 6 (Wisdom of Crowds; Golub & Jackson, 2010).** A sequence of convergent DeGroot networks is **wise** if and only if the **maximum social influence vanishes**:
>
> $$
> \lim_{n \to \infty} \max_{1 \le i \le n} s_i^{(n)} = 0.
> $$
{: .theorem}

> **Proof.** The consensus is unbiased ($$\mathbb{E}[x_\infty^{(n)}] = \mu$$) with variance
>
> $$
> \operatorname{Var}(x_\infty^{(n)}) = \sum_{i=1}^n (s_i^{(n)})^2 \sigma_i^2 \le \overline{\sigma}^2 \Big(\max_i s_i^{(n)}\Big) \sum_{i=1}^n s_i^{(n)} = \overline{\sigma}^2 \max_i s_i^{(n)}.
> $$
>
> If $$\max_i s_i^{(n)} \to 0$$, the variance vanishes and Chebyshev's inequality yields $$x_\infty^{(n)} \xrightarrow{p} \mu$$. Conversely, if some agent retains weight $$s_{i^*}^{(n)} \ge c > 0$$ along a subsequence, then $$\operatorname{Var}(x_\infty^{(n)}) \ge \underline{\sigma}^2 c^2 > 0$$ and her independent noise prevents concentration at $$\mu$$.
{: .proof}

> **Example 2 (Star vs. Balanced Graphs).** On a connected undirected graph with uniform self-weight $$\alpha \in (0, 1)$$ (ensuring aperiodicity) and equal neighbor weights $$T_{ij} = (1 - \alpha)/d_i$$ for neighbors $$j$$ of $$i$$, the stationary distribution is proportional to degree: $$s_i = d_i / \sum_j d_j$$.
>
> - **Star graph:** The hub has $$d_1 = n - 1$$ and leaves have $$d_j = 1$$, so $$s_1 = 1/2$$ for all n. Even with a million agents, the hub keeps 50% of the final weight: **not wise**.
> - **d-regular or Erdős–Rényi graph $$G(n, p)$$ ($$np \gg \log n$$):** Degrees concentrate around $$np$$, so $$\max_i s_i = O(1/n) \to 0$$: **wise**, despite full naïveté.
{: .example}

### Homophily and convergence speed

What if a society is **homophilous**—two equal groups placing weight $$1 - \delta$$ within-group and only $$\delta$$ across-group? Because influence stays balanced ($$s_i = 1/n$$), the crowd is still **wise**. However, **Golub and Jackson (2012)** showed that homophily slows convergence dramatically: the error decays as $$O(\lvert \lambda_2(T) \rvert^t)$$, where $$\lambda_2(T) = 1 - 2\delta$$ is the second-largest eigenvalue. As $$\delta \to 0$$, each group forms a temporary echo chamber that takes $$O(1/\delta)$$ rounds to dissolve.

Explore this contrast interactively below: compare the **Star** (fast consensus, *wrong* limit), **Two-Cluster** (slow consensus, accurate limit), and **Ring / Random** graphs.

<div class="chart widget" data-no-annotate="">
<div class="widget-row">
<label for="sl-net">Network:</label>
<select id="sl-net" class="btn btn--ghost">
  <option value="star">Star (hub influence = 0.5)</option>
  <option value="homophily">Two-Cluster (homophily)</option>
  <option value="ring">Ring (local neighbors)</option>
  <option value="random">Random graph (balanced)</option>
</select>
<button id="sl-reset" type="button" class="btn btn--ghost">New signals</button>
<button id="sl-step" type="button" class="btn btn--ghost">Step +1</button>
<button id="sl-run" type="button" class="btn btn--ghost">Run 30 steps</button>
</div>
<canvas id="sl-cv" role="img" aria-label="DeGroot opinion trajectories over time for 24 agents"></canvas>
<output id="sl-out" aria-live="polite"></output>
<p class="chart-caption">DeGroot trajectories \(x_i(t)\) for \(n = 24\) agents with \(x_i(0) \sim \mathcal{N}(0, 1)\) around true state \(\mu = 0\) (dashed). The Star collapses rapidly to a biased limit dominated by the hub; Two-Cluster forms echo chambers before converging near \(\mu = 0\).</p>
</div>

<script>
(function () {
  const cv = document.getElementById('sl-cv');
  const out = document.getElementById('sl-out');
  const sel = document.getElementById('sl-net');
  const btnReset = document.getElementById('sl-reset');
  const btnStep = document.getElementById('sl-step');
  const btnRun = document.getElementById('sl-run');
  if (!cv || !out) return;

  const N = 24;
  let T = [];
  let history = [];
  let maxInfluence = 0;

  function randn() {
    let u = 0, v = 0;
    while (u === 0) u = Math.random();
    while (v === 0) v = Math.random();
    return Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v);
  }

  function buildMatrix(kind) {
    const M = Array.from({ length: N }, () => Array(N).fill(0));
    if (kind === 'star') {
      M[0][0] = 0.2;
      for (let j = 1; j < N; j++) M[0][j] = 0.8 / (N - 1);
      for (let i = 1; i < N; i++) {
        M[i][i] = 0.2;
        M[i][0] = 0.8;
      }
    } else if (kind === 'ring') {
      for (let i = 0; i < N; i++) {
        M[i][i] = 0.34;
        M[i][(i + 1) % N] = 0.33;
        M[i][(i - 1 + N) % N] = 0.33;
      }
    } else if (kind === 'homophily') {
      const half = N / 2;
      for (let i = 0; i < N; i++) {
        const sameStart = i < half ? 0 : half;
        const otherStart = i < half ? half : 0;
        for (let j = 0; j < half; j++) {
          M[i][sameStart + j] = 0.96 / half;
          M[i][otherStart + j] = 0.04 / half;
        }
      }
    } else {
      const adj = Array.from({ length: N }, () => new Set());
      for (let i = 0; i < N; i++) {
        adj[i].add(i);
        adj[i].add((i + 1) % N);
        adj[(i + 1) % N].add(i);
      }
      for (let i = 0; i < N; i++) {
        for (let k = 0; k < 2; k++) {
          const j = Math.floor(Math.random() * N);
          adj[i].add(j);
          adj[j].add(i);
        }
      }
      for (let i = 0; i < N; i++) {
        const w = 1 / adj[i].size;
        adj[i].forEach(j => { M[i][j] = w; });
      }
    }
    return M;
  }

  function computeStationary(M) {
    let s = Array(N).fill(1 / N);
    for (let iter = 0; iter < 400; iter++) {
      const next = Array(N).fill(0);
      for (let i = 0; i < N; i++) {
        for (let j = 0; j < N; j++) next[j] += s[i] * M[i][j];
      }
      s = next;
    }
    return s;
  }

  function stepOnce() {
    const cur = history[history.length - 1];
    const next = Array(N).fill(0);
    for (let i = 0; i < N; i++) {
      let acc = 0;
      for (let j = 0; j < N; j++) acc += T[i][j] * cur[j];
      next[i] = acc;
    }
    history.push(next);
  }

  function reset() {
    T = buildMatrix(sel.value);
    const s = computeStationary(T);
    maxInfluence = Math.max(...s);
    const x0 = Array.from({ length: N }, () => randn());
    if (sel.value === 'star' && Math.abs(x0[0]) < 0.7) {
      x0[0] = (x0[0] >= 0 ? 1 : -1) * (0.9 + Math.random() * 0.6);
    }
    history = [x0];
    for (let k = 0; k < 15; k++) stepOnce();
    draw();
  }

  function draw() {
    const dpr = window.devicePixelRatio || 1;
    const width = cv.clientWidth;
    const height = cv.clientHeight || 270;
    if (!width) return;
    cv.width = Math.round(width * dpr);
    cv.height = Math.round(height * dpr);

    const ctx = cv.getContext('2d');
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    const art = document.querySelector('article.article') || document.documentElement;
    const cs = getComputedStyle(art);
    const topicColor = cs.getPropertyValue('--topic').trim() || '#2563eb';
    const muted = cs.getPropertyValue('--muted').trim() || '#6b7280';
    const border = cs.getPropertyValue('--border').trim() || '#e5e7eb';
    const fontSans = cs.getPropertyValue('--font-sans').trim() || 'sans-serif';

    ctx.clearRect(0, 0, width, height);

    const padL = 42, padR = 16, padT = 18, padB = 28;
    const plotW = width - padL - padR;
    const plotH = height - padT - padB;
    const steps = Math.max(history.length - 1, 1);

    let yMax = 2.4;
    history.forEach(vec => vec.forEach(v => { if (Math.abs(v) > yMax) yMax = Math.ceil(Math.abs(v)); }));

    const xOf = t => padL + (t / steps) * plotW;
    const yOf = v => padT + ((yMax - v) / (2 * yMax)) * plotH;

    ctx.strokeStyle = border;
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(padL, padT);
    ctx.lineTo(padL, padT + plotH);
    ctx.lineTo(padL + plotW, padT + plotH);
    ctx.stroke();

    ctx.save();
    ctx.setLineDash([5, 4]);
    ctx.strokeStyle = muted;
    ctx.beginPath();
    ctx.moveTo(padL, yOf(0));
    ctx.lineTo(padL + plotW, yOf(0));
    ctx.stroke();
    ctx.restore();

    ctx.fillStyle = muted;
    ctx.font = '11px ' + fontSans;
    ctx.textAlign = 'right';
    ctx.fillText('+' + yMax.toFixed(1), padL - 6, padT + 4);
    ctx.fillText('0 (μ)', padL - 6, yOf(0) + 4);
    ctx.fillText('-' + yMax.toFixed(1), padL - 6, padT + plotH + 4);
    ctx.textAlign = 'left';
    ctx.fillText('t = 0', padL, height - 8);
    ctx.textAlign = 'right';
    ctx.fillText('t = ' + steps, padL + plotW, height - 8);

    const kind = sel.value;
    for (let i = 0; i < N; i++) {
      ctx.beginPath();
      for (let t = 0; t < history.length; t++) {
        const px = xOf(t);
        const py = yOf(history[t][i]);
        if (t === 0) ctx.moveTo(px, py);
        else ctx.lineTo(px, py);
      }
      if (kind === 'star' && i === 0) {
        ctx.setLineDash([]);
        ctx.strokeStyle = topicColor;
        ctx.lineWidth = 2.6;
        ctx.globalAlpha = 1;
      } else if (kind === 'homophily') {
        ctx.setLineDash(i < N / 2 ? [] : [4, 3]);
        ctx.strokeStyle = i < N / 2 ? topicColor : muted;
        ctx.lineWidth = 1.3;
        ctx.globalAlpha = 0.7;
      } else {
        ctx.setLineDash([]);
        ctx.strokeStyle = topicColor;
        ctx.lineWidth = 1.2;
        ctx.globalAlpha = 0.45;
      }
      ctx.stroke();
    }
    ctx.setLineDash([]);
    ctx.globalAlpha = 1;

    const last = history[history.length - 1];
    const meanLast = last.reduce((a, b) => a + b, 0) / N;
    const spread = Math.max(...last) - Math.min(...last);
    const simpleAvg = history[0].reduce((a, b) => a + b, 0) / N;
    out.textContent = `Step t = ${steps} | Max influence s_max = ${maxInfluence.toFixed(3)} | Spread = ${spread.toFixed(3)} | Mean = ${meanLast.toFixed(3)} (sample avg of x(0) = ${simpleAvg.toFixed(3)})`;
  }

  sel.addEventListener('change', reset);
  btnReset.addEventListener('click', reset);
  btnStep.addEventListener('click', () => { stepOnce(); draw(); });
  btnRun.addEventListener('click', () => { for (let k = 0; k < 30; k++) stepOnce(); draw(); });
  document.addEventListener('rr:themechange', draw);
  window.addEventListener('resize', draw);
  reset();
})();
</script>

## 6. Log-linear learning with streaming signals

What if non-Bayesian agents receive a **stream** of private signals $$s_{i,1}, s_{i,2}, \dots \sim f_i(\cdot \mid \theta^*)$$ over time and maintain distributions $$\mu_{i,t} \in \Delta(\Theta)$$?

**Jadbabaie, Molavi, Sandroni, and Tahbaz-Salehi (2012)** and **Molavi, Tahbaz-Salehi, and Jadbabaie (2018)** bridged Bayes' rule and DeGroot averaging. Under an axiomatic **imperfect recall** assumption, agents combine Bayes' rule on their fresh signal with a **geometric (log-linear) average** of neighbors' posteriors:

$$
\mu_{i,t}(\theta) \propto f_i(s_{i,t} \mid \theta) \prod_{j=1}^n \big(\mu_{j,t-1}(\theta)\big)^{T_{ij}}.
$$

In log-likelihood ratios $$\Lambda_{i,t}(\theta) = \log(\mu_{i,t}(\theta)/\mu_{i,t}(\theta^*))$$, this becomes a linear DeGroot recursion driven by fresh log-likelihoods $$\ell_{i,t}(\theta)$$:

$$
\Lambda_t(\theta) = T \Lambda_{t-1}(\theta) + \ell_t(\theta).
$$

> **Theorem 7 (Log-Linear Learning; Molavi, Tahbaz-Salehi & Jadbabaie, 2018).** Suppose T is strongly connected and aperiodic with stationary distribution s, priors have full support, and the network is **globally identifiable**: for every $$\theta \neq \theta^*$$, at least one agent i has $$D_{\mathrm{KL}}\big(f_i(\cdot \mid \theta^*) \,\|\, f_i(\cdot \mid \theta)\big) > 0$$. Then $$\mu_{i,t}(\theta^*) \to 1$$ almost surely for all i, at exact exponential rate
>
> $$
> \lim_{t \to \infty} \frac{1}{t} \log \frac{\mu_{i,t}(\theta)}{\mu_{i,t}(\theta^*)} = -\sum_{j=1}^n s_j \, D_{\mathrm{KL}}\big(f_j(\cdot \mid \theta^*) \,\|\, f_j(\cdot \mid \theta)\big) \qquad \text{a.s.}
> $$
{: .theorem}

No single agent needs to distinguish all states on her own—strong connectivity pools everyone's KL divergences. However, because s sums to 1 rather than n, log-linear agents learn at a centrality-weighted *average* rate, roughly n times slower than a central planner pooling all signals.

## 7. Where modern papers push the frontier

Contemporary social learning papers largely move beyond qualitative asymptotic convergence to study three subtler questions:

1. **Speed of learning and "rational groupthink":** **Harel, Mossel, Strack, and Tamuz (2021)** studied long-lived Bayesian agents observing streaming Gaussian signals and peers' binary actions. Even though asymptotic learning holds, conformity suppresses private signals so severely that a large group of n rational agents can learn *strictly slower* than four agents who share their raw signals directly.
2. **Fragility to model misspecification:** Classical Bayesian results assume agents know everyone else's exact signal structure and preferences. **Frick, Iijima, and Ishii (2020)** proved that even an *arbitrarily small* misperception of other agents' types causes a **complete breakdown** of sequential social learning, driving society to probability-1 certainty in a false state.
3. **Stubborn agents and persistent disagreement:** Both Theorem 3 and Theorem 5 predict consensus on connected graphs. **Acemoglu, Ozdaglar, and ParandehGheibi (2010)** showed that adding **stubborn agents** ($$T_{ii} = 1$$) holding conflicting views breaks strong connectivity into multiple absorbing states, causing non-stubborn agents to settle into permanent, topology-determined polarization rather than consensus.

## Summary

- **Consensus is easier than truth:** Both rational Bayesians on connected graphs (Theorem 3) and naïve DeGroot averagers on strongly connected aperiodic graphs (Theorem 5) reach consensus, yet can still agree on the wrong answer.
- **Coarse actions cause cascades:** In sequential Bayesian learning, bounded private beliefs produce wrong herds with positive probability; **unbounded** private beliefs are necessary and sufficient for asymptotic learning with full history (Smith & Sørensen, 2000) and remain sufficient on any network with **expanding observations** (Acemoglu et al., 2011).
- **Egalitarian topology rescues bounded signals:** On repeated Bayesian networks with bounded signals, asymptotic learning holds on **egalitarian** (bounded-degree, approximately symmetric) graphs, but fails when a hub or small elite dominates observations (Mossel, Sly & Tamuz, 2015).
- **Naïve crowds are wise iff influence vanishes:** In DeGroot learning, persuasion bias does not ruin accuracy as long as maximum eigenvector centrality vanishes ($$\max_i s_i \to 0$$; Golub & Jackson, 2010); homophily slows convergence via the spectral gap without breaking wisdom.
- **Modern frontiers:** Recent work shows that rational learning can be arbitrarily slow (*rational groupthink*, Harel et al., 2021), brittle to tiny misspecification (Frick, Iijima & Ishii, 2020), and permanently polarized by stubborn nodes.
