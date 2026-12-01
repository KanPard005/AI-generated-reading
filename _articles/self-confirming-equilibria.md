---
title: "Self-Confirming Equilibria"
subtitle: "When players optimize against beliefs that their own experience never contradicts—and why learning does not always lead to Nash equilibrium."
topic: finance
tags: [game-theory, self-confirming-equilibrium, learning-in-games, beliefs, macroeconomics]
reading_time: 18
date: 2026-12-01
level: advanced
summary: "Introduces self-confirming equilibrium (SCE), where players best-respond to beliefs accurate along the path of play but potentially wrong off-path. Covers Fudenberg and Levine's equivalence theorem and three-player counterexample, learning foundations and the cost of experimentation, partial feedback, and modern extensions to monetary policy, ambiguity aversion, and Berk–Nash equilibrium."
brief: "A 15–20 minute primer on self-confirming equilibria with citations to foundational and modern papers."
references:
  - title: "Fudenberg & Levine (1993). Self-Confirming Equilibrium. Econometrica 61(3), 523–545."
    note: "Foundational paper: defines unitary and heterogeneous SCE in extensive-form games, proves equivalence to Nash outcomes in two-player games, and gives the three-player counterexample."
  - title: "Fudenberg & Levine (1993). Steady State Learning and Nash Equilibrium. Econometrica 61(3), 547–573."
    note: "Companion paper showing that steady states of population learning are SCE, and characterizing when patient experimentation pushes them toward Nash equilibrium."
  - title: "Fudenberg & Kreps (1995). Learning in Extensive-Form Games, I: Self-Confirming Equilibria. Games and Economic Behavior 8(1), 20–55."
    note: "Establishes SCE as the natural limit point of adaptive learning in extensive-form games."
  - title: "Kalai & Lehrer (1993). Subjective Equilibrium in Repeated Games. Econometrica 61(5), 1231–1240."
    note: "Introduces subjective equilibrium (the repeated-game counterpart of SCE) and links it to Bayesian learning under a grain-of-truth condition."
  - title: "Battigalli & Guaitoli (1997). Conjectural Equilibria and Rationalizability in a Game with Incomplete Information. In Decisions, Games and Markets, Kluwer (working paper 1988)."
    note: "Early formulation of conjectural equilibrium with partial feedback and incomplete information, without a common prior."
  - title: "Fudenberg & Levine (1998). The Theory of Learning in Games. MIT Press."
    note: "Standard monograph covering fictitious play, steady-state learning, and self-confirming equilibrium."
  - title: "Dekel, Fudenberg & Levine (1999). Payoff Information and Self-Confirming Equilibrium. Journal of Economic Theory 89(2), 165–185."
    note: "Shows how SCE expands when players observe only realized payoffs rather than full terminal histories."
  - title: "Sargent (1999). The Conquest of American Inflation. Princeton University Press."
    note: "Landmark macroeconomic application: a central bank learning the Phillips curve settles into a high-inflation SCE."
  - title: "Cho, Williams & Sargent (2002). Escaping Nash Inflation. Review of Economic Studies 69(1), 1–40."
    note: "Formalizes the SCE of monetary policy and shows how rare shock sequences trigger 'escape dynamics' to low inflation."
  - title: "Esponda (2008). Behavioral Equilibrium in Economies with Adverse Selection. American Economic Review 98(4), 1269–1291."
    note: "Applies self-confirming reasoning to naive agents who neglect selection bias (such as the winner's curse)."
  - title: "Fudenberg & Levine (2009). Self-Confirming Equilibrium and the Lucas Critique. Journal of Economic Theory 144(6), 2354–2371."
    note: "Connects SCE to econometric policy evaluation: models confirmed under the status quo can fail sharply after a policy shift."
  - title: "Battigalli, Cerreia-Vioglio, Maccheroni & Marinacci (2015). Self-Confirming Equilibrium and Model Uncertainty. American Economic Review 105(2), 646–677."
    note: "Extends SCE to ambiguity-averse players and proves that greater ambiguity aversion enlarges the set of self-confirming equilibria."
  - title: "Esponda & Pouzo (2016). Berk–Nash Equilibrium: A Framework for Modeling Agents with Misspecified Models. Econometrica 84(3), 1093–1130."
    note: "Generalizes SCE to misspecified subjective models via KL-divergence minimization; reduces to SCE when models are correctly specified."
---

Suppose you never walk down a quiet side street because you believe it is dangerous. Because you never take it, you never gather evidence that it is safe. Your belief justifies your avoidance, and your avoidance preserves your belief.

Standard game theory rules out this kind of sustained mistake by assumption. In a **Nash equilibrium**, every player knows not only what opponents actually do, but also what they *would* do at contingencies that never arise. If an entrant stays out of a market, Nash equilibrium requires the entrant to know the incumbent's true reaction to entry—even though entry never occurs and that reaction is never observed.

**Self-confirming equilibrium (SCE)** drops that requirement. Formalized by Fudenberg and Levine (1993)—and developed independently as *conjectural equilibrium* (Battigalli & Guaitoli, 1988/1997) and *subjective equilibrium* (Kalai & Lehrer, 1993)—SCE asks only that each player optimize given beliefs that are never contradicted by what she observes during play. Off the equilibrium path, where experience is silent, beliefs can be wrong, and different players can even hold mutually incompatible beliefs about the same unobserved contingency.

> **Notation.** Consider a finite extensive-form game with perfect recall, player set $$I = \{1, \dots, N\}$$, information sets $$H = \bigcup_{i \in I} H_i$$, and terminal histories $$Z$$. A behavioral strategy $$\sigma_i \in \Sigma_i$$ maps each $$h \in H_i$$ to a distribution over available actions. A profile $$\sigma = (\sigma_1, \dots, \sigma_N)$$ induces a distribution $$\rho(\sigma) \in \Delta(Z)$$ over terminal histories and a set of reached information sets $$\bar{H}(\sigma) = \{h \in H : \Pr_\sigma(h) > 0\}$$. Expected utility against beliefs $$\mu_i \in \Delta(\Sigma_{-i})$$ is $$u_i(\sigma_i, \mu_i)$$.
{: .aside}

## 1. From Nash to self-confirming equilibrium

A Nash equilibrium embeds two distinct demands:

1. **Correct on-path expectations:** players predict the true distribution of play at every information set reached with positive probability.
2. **Correct off-path counterfactuals:** players also know how opponents *would* play at information sets that are never reached.

If equilibrium is the long-run outcome of learning from experience, the first demand is natural—persistent errors about realized play are exposed by data—while the second is not. Players only observe what happens along the path of play.

<div class="flow">
<div class="flow-box flow-box--ghost"><b>Subjective beliefs \(\mu_i\)</b>Conjecture about opponents' strategies \(\sigma_{-i}\), both on-path and off-path.</div>
<div class="flow-arrow">best response</div>
<div class="flow-box"><b>Optimal strategy \(\sigma_i\)</b>Maximizes \(u_i(\sigma_i, \mu_i)\); determines which branches are visited.</div>
<div class="flow-arrow">generates data</div>
<div class="flow-box"><b>Observed feedback</b>Realized terminal histories \(z \sim \rho(\sigma)\) (or coarser signals \(y_i\)).</div>
<div class="flow-arrow">confirms</div>
<div class="flow-box flow-box--accent"><b>Self-confirming equilibrium</b>Observed data match \(\mu_i\)'s prediction; off-path beliefs remain untested.</div>
<p class="chart-caption">The self-confirming loop: actions shape observations, allowing false beliefs about unvisited branches to persist.</p>
</div>

> **Definition (Self-Confirming Equilibrium; Fudenberg & Levine, 1993).** A strategy profile $$\sigma$$ is a *self-confirming equilibrium* if for each player $$i \in I$$ there exists a belief $$\mu_i \in \Delta(\Sigma_{-i})$$ such that:
>
> 1. **Optimality:** $$\sigma_i \in \arg\max_{\sigma_i' \in \Sigma_i} u_i(\sigma_i', \mu_i)$$.
> 2. **Confirmation:** for every opponent $$j \neq i$$, every reached information set $$h \in H_j \cap \bar{H}(\sigma)$$, and every $$\sigma_{-i}' \in \operatorname{supp}(\mu_i)$$,
>
> $$
> \sigma_j'(h) = \sigma_j(h).
> $$
{: .definition}

When players observe full terminal histories, confirmation is equivalent to $$\rho(\sigma_i, \sigma_{-i}') = \rho(\sigma)$$ for all $$\sigma_{-i}' \in \operatorname{supp}(\mu_i)$$. Every subgame perfect equilibrium (SPE) is Nash, and every Nash equilibrium is an SCE (set $$\mu_i$$ to place probability 1 on the true $$\sigma_{-i}$$). The converse fails even in the simplest dynamic game.

> **Example 1 (Entry deterrence with an empty threat).** An Entrant (Player 1) chooses **Out** or **In**. If **Out**, payoffs are (0, 2). If **In**, an Incumbent (Player 2) chooses **Accommodate** for (1, 1) or **Fight** for (−1, −1).
>
> - **Unique SPE:** (In, Accommodate), since fighting is strictly dominated.
> - **Nash equilibria:** (In, Accommodate) and (Out, Fight), plus mixtures where Player 2 fights with probability at least 1/2. The profile (Out, Accommodate) is *not* Nash.
> - **Self-confirming equilibria:** (Out, Accommodate) *is* an SCE. Player 1 stays Out under the false belief $$\mu_1(\text{Fight}) = 1$$; Player 2's node is never reached, so Accommodate is trivially optimal and Player 1's belief is never disconfirmed.
{: .example}

Notice the subtlety in Example 1: the *strategy profile* (Out, Accommodate) is not Nash, yet the *outcome* (Out) still matches a Nash equilibrium outcome—the one supported by (Out, Fight). Can SCE generate *outcome distributions* $$\rho(\sigma)$$ that no Nash equilibrium can produce?

## 2. When SCE breaks away from Nash

Whether SCE expands the set of equilibrium outcomes hinges on two conditions on off-path beliefs:

- **Unitary beliefs:** all players agree on how any opponent $$j$$ would play at unreached information sets.
- **Independent beliefs:** each player believes opponents randomize independently across players ($$\mu_i$$ is a product distribution over $$\prod_{j \neq i} \Sigma_j$$).

> **Theorem 1 (Unitary SCE and Nash outcomes; Fudenberg & Levine, 1993).** In any finite extensive-form game with perfect recall where players observe terminal histories:
>
> 1. If $$\sigma$$ is an SCE with **unitary, independent beliefs**, there exists a Nash equilibrium $$\hat{\sigma}$$ with the exact same outcome distribution $$\rho(\hat{\sigma}) = \rho(\sigma)$$.
> 2. In every **two-player** game (with observed terminal histories), the sets of SCE and Nash outcome distributions coincide.
{: .theorem}

> **Proof sketch.** Let $$\sigma$$ be a unitary, independent SCE, so every player believes opponent $$j$$ plays the same behavioral strategy $$\hat{\sigma}_j$$, which matches $$\sigma_j$$ on $$\bar{H}(\sigma)$$. Set $$\hat{\sigma} = (\hat{\sigma}_1, \dots, \hat{\sigma}_N)$$. Because $$\hat{\sigma}$$ agrees with $$\sigma$$ at every reached information set, $$\rho(\hat{\sigma}) = \rho(\sigma)$$. Moreover, for each $$i$$, $$u_i(\hat{\sigma}_i, \hat{\sigma}_{-i}) = u_i(\sigma_i, \hat{\sigma}_{-i}) = \max_{\sigma_i'} u_i(\sigma_i', \hat{\sigma}_{-i})$$, so $$\hat{\sigma}$$ is Nash. In a two-player game each player has only one opponent, making unitary and independent beliefs automatic.
{: .proof}

With **three or more players**, Players 1 and 2 can hold *heterogeneous* off-path beliefs about Player 3, breaking Theorem 1 cleanly.

```mermaid
flowchart TD
  P1((Player 1)) -->|D1| P3a((Player 3))
  P1 -->|A1| P2((Player 2))
  P2 -->|A2| Z0["(1, 1, 0)"]
  P2 -->|D2| P3b((Player 3))
  P3a -->|L3| Z1["(0, 0, 1)"]
  P3a -->|R3| Z2["(3, 0, 0)"]
  P3b -->|L3| Z3["(0, 3, 0)"]
  P3b -->|R3| Z4["(0, 0, 1)"]
  P3a -.-|"single info set h₃"| P3b
```

> **Example 2 (A non-Nash SCE outcome; after Fudenberg & Levine, 1993).** Player 1 chooses $$A_1$$ or $$D_1$$. After $$A_1$$, Player 2 chooses $$A_2$$ (ending the game with payoffs (1, 1, 0)) or $$D_2$$. Both $$D_1$$ and $$(A_1, D_2)$$ lead to Player 3's single information set $$h_3$$, where Player 3 chooses $$L_3$$ or $$R_3$$ without knowing who deviated.
>
> Consider the outcome $$(A_1, A_2)$$, where $$h_3$$ is never reached. Let $$p_i = \mu_i(L_3)$$ be player $$i$$'s belief that Player 3 plays $$L_3$$:
>
> - Player 1 prefers $$A_1$$ (payoff 1) to $$D_1$$ (expected payoff $$3(1 - p_1)$$) iff $$p_1 \ge 2/3$$.
> - Player 2 prefers $$A_2$$ (payoff 1) to $$D_2$$ (expected payoff $$3 p_2$$) iff $$p_2 \le 1/3$$.
>
> **No Nash equilibrium supports $$(A_1, A_2)$$.** In any Nash equilibrium, both players must share Player 3's true mixing probability $$p = p_1 = p_2$$, which is impossible since $$[2/3, 1] \cap [0, 1/3] = \emptyset$$.
>
> **Yet $$(A_1, A_2)$$ is an SCE.** Set $$p_1 = 1$$ and $$p_2 = 0$$: Player 1 fears $$L_3$$, Player 2 fears $$R_3$$, and because neither deviates, $$h_3$$ is never visited to expose their disagreement. Moreover, $$L_3$$ is Player 3's unique best response if she believes Player 1 deviated, and $$R_3$$ is her unique best response if she believes Player 2 deviated—making $$(A_1, A_2)$$ a **rationalizable self-confirming equilibrium** (Fudenberg & Levine, 1993).
{: .example}

> **Key takeaway.** Nash equilibrium requires off-path beliefs to be both *correct* and *shared*. Dropping correctness alone alters strategies (Example 1) without changing two-player outcomes; dropping shared beliefs with three or more players yields genuinely non-Nash outcomes (Example 2).
{: .key}

## 3. Learning foundations and the cost of experimentation

The primary motivation for SCE is that learning processes converge to SCE rather than Nash equilibrium.

In **Fudenberg and Kreps (1995)**, myopic players repeatedly play an extensive-form game and update beliefs from observed terminal histories. Any pure-strategy steady state must be an SCE: errors on the path of play are corrected by empirical frequencies, while off-path errors never receive feedback. The same holds for fully rational Bayesian players in infinitely repeated games.

> **Theorem 2 (Rational learning and subjective equilibrium; Kalai & Lehrer, 1993).** In an infinitely repeated discounted game, if each player's prior over opponents' repeated-game strategies satisfies the **grain-of-truth** condition (the true profile is absolutely continuous with respect to each prior), then play converges almost surely to an $$\varepsilon$$-subjective equilibrium (an $$\varepsilon$$-SCE of the repeated game), though not necessarily to a Nash equilibrium.
{: .theorem}

Why doesn't a rational Bayesian learner simply test her off-path beliefs? Because **experimentation is costly**, turning off-path learning into a multi-armed bandit problem.

Consider a patient Entrant (discount factor $$\delta \in (0, 1)$$) repeatedly facing the Incumbent from Example 1, whose permanent type is either *Accommodating* (payoff +1 on entry) or *Fighting* (payoff $$-c < 0$$ on entry). Staying Out pays 0 and reveals nothing. With prior belief $$p_0 = \Pr(\text{Fight})$$, entering once to test the Incumbent yields:
- With probability $$1 - p_0$$, the Incumbent accommodates; the Entrant learns this and enters forever, earning $$1/(1 - \delta)$$.
- With probability $$p_0$$, the Incumbent fights; the Entrant pays $$-c$$ today and stays Out forever, earning 0 thereafter.

The expected present value of experimenting once is

$$
V_{\mathrm{exp}}(p_0, \delta) = \frac{1 - p_0}{1 - \delta} - p_0 c.
$$

Experimentation is optimal ($$V_{\mathrm{exp}} > 0$$) if and only if

$$
p_0 < p^*(\delta, c) \;\equiv\; \frac{1}{1 + c(1 - \delta)}.
$$

Whenever $$p_0 \ge p^*(\delta, c)$$, a rational Bayesian Entrant never enters—even against an accommodating Incumbent—locking in the non-Nash SCE permanently.

<div class="chart">
<script type="application/vnd.vegalite+json">
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "height": 250,
  "data": {"sequence": {"start": 0, "stop": 0.99, "step": 0.01, "as": "delta"}},
  "transform": [
    {"calculate": "1 / (1 + 0.5 * (1 - datum.delta))", "as": "c = 0.5"},
    {"calculate": "1 / (1 + 1.0 * (1 - datum.delta))", "as": "c = 1.0"},
    {"calculate": "1 / (1 + 2.0 * (1 - datum.delta))", "as": "c = 2.0"},
    {"calculate": "1 / (1 + 5.0 * (1 - datum.delta))", "as": "c = 5.0"},
    {"fold": ["c = 0.5", "c = 1.0", "c = 2.0", "c = 5.0"], "as": ["Cost", "threshold"]}
  ],
  "mark": {"type": "line", "strokeWidth": 2.2},
  "encoding": {
    "x": {
      "field": "delta",
      "type": "quantitative",
      "title": "Discount factor δ (patience)",
      "scale": {"domain": [0, 1]}
    },
    "y": {
      "field": "threshold",
      "type": "quantitative",
      "title": "Experimentation threshold p*(δ, c)",
      "scale": {"domain": [0, 1]}
    },
    "color": {
      "field": "Cost",
      "type": "nominal",
      "title": "Fighting cost c"
    }
  }
}
</script>
<p class="chart-caption">Above each curve, prior pessimism \(p_0 \ge p^*(\delta, c)\) traps a rational Entrant in the non-Nash SCE (Out). As patience \(\delta \to 1\), the trap vanishes; higher off-path penalties \(c\) widen it.</p>
</div>

This illustrates the central result of **Fudenberg and Levine's (1993) companion paper**, *"Steady State Learning and Nash Equilibrium"* (see also Fudenberg & Levine, 1998): in overlapping-generations population learning, steady states are always SCE, and as players become infinitely patient ($$\delta \to 1$$) with long lifetimes, the value of information outweighs any finite one-shot experimentation cost, pushing steady-state outcomes toward Nash equilibrium. When players are impatient or off-path mistakes are costly, non-Nash SCE traps endure.

## 4. Partial feedback and payoff information

In auctions, markets, and organizations, players rarely observe full terminal histories; they often see only their own realized payoff or a coarse signal. Following **Battigalli and Guaitoli (1997)** and **Dekel, Fudenberg, and Levine (1999)**, represent observation by a feedback function $$f_i : S \times \Omega \to Y_i$$, where $$\Omega$$ is a state of nature and $$Y_i$$ is player $$i$$'s signal space. A profile $$s$$ is a **self-confirming equilibrium with feedback $$f$$** if each player optimizes against a belief $$\mu_i \in \Delta(S_{-i} \times \Omega)$$ that matches the true feedback distribution:

$$
\Pr_{(s_i, \mu_i)}\!\big(f_i(s_i, s_{-i}, \omega) = y\big) = \Pr_{(s, \omega^*)}\!\big(f_i(s, \omega) = y\big) \qquad \forall y \in Y_i.
$$

With coarser feedback, false beliefs can survive even about opponents' **on-path** actions—breaking Theorem 1 in two-player simultaneous-move games.

> **Example 3 (Payoff-only feedback; after Dekel, Fudenberg & Levine, 1999).** Player 1 chooses **Safe** or **Risky**, and Player 2 chooses **Left** or **Right**, observing *only their own realized payoffs*:
>
> | | Left | Right |
> |---|---|---|
> | **Safe** | (1, 2) | (1, 0) |
> | **Risky** | (2, 0) | (0, 2) |
>
> - The unique Nash equilibrium has both players mixing 50/50.
> - Yet **(Safe, Left)** is a payoff-confirmed SCE. Left is Player 2's unique best response to Safe (payoff 2). Because Safe pays 1 regardless of Player 2's action, observing a payoff of 1 reveals nothing about Player 2's column. Player 1 can therefore believe $$\mu_1(\text{Right}) = 1$$, making Safe strictly optimal (1 > 0).
{: .example}

Varying what players observe—and whether their models can represent reality—produces a nested hierarchy of equilibrium concepts:

| Solution concept | On-path beliefs | Off-path beliefs | Feedback assumed | Key reference |
|---|---|---|---|---|
| **Subgame Perfect (SPE)** | Correct | Correct & sequentially rational | Complete | Selten (1965) |
| **Nash Equilibrium (NE)** | Correct | Correct & shared | Complete | Nash (1950) |
| **Unitary SCE** | Correct | May be wrong, but shared | Terminal histories | Fudenberg & Levine (1993) |
| **Heterogeneous SCE** | Correct | May be wrong & disagree | Terminal histories | Fudenberg & Levine (1993) |
| **Partial-feedback SCE** | Match signal $$Y_i$$ | Unrestricted | General $$f_i(s, \omega)$$ | Dekel, Fudenberg & Levine (1999) |
| **Berk–Nash Equilibrium** | Closest in KL divergence | Unrestricted | General $$f_i(s, \omega)$$ | Esponda & Pouzo (2016) |

## 5. Macroeconomics, ambiguity, and misspecified models

Three modern literatures turned SCE into a workhorse across economics.

### 1. Monetary policy and the Lucas critique

In *The Conquest of American Inflation* (1999) and **Cho, Williams, and Sargent (2002)**, SCE explains why a rational central bank can remain stuck in high inflation—and how it occasionally escapes. Suppose the true economy obeys an expectations-augmented Phillips curve,

$$
u_t = u^* - \theta (\pi_t - \pi_t^e) + \varepsilon_t,
$$

where $$u_t$$ is unemployment, $$u^*$$ is the natural rate, $$\pi_t$$ is inflation, and $$\pi_t^e$$ is expected inflation. Once expectations adjust ($$\pi_t^e = \pi_t$$), systematically higher inflation cannot lower unemployment.

A central bank that does not know this structural equation instead estimates a reduced-form Phillips curve $$u_t = \hat{\gamma}_0 + \hat{\gamma}_1 \pi_t + \eta_t$$ from historical data and sets inflation optimally given $$\hat{\gamma}_1$$. At the high-inflation Nash (Kydland–Prescott) outcome, the bank's regression fits the observed moments of $$(u_t, \pi_t)$$ *at the equilibrium inflation rate* while misestimating the off-equilibrium slope. Because the bank holds inflation near that rate, data never refute its perceived trade-off: **Nash inflation is a self-confirming equilibrium**. Under constant-gain learning, rare shock sequences can temporarily push $$\hat{\gamma}_1$$ toward zero, triggering an **escape dynamic** to low Ramsey inflation before noise slowly pulls beliefs back.

**Fudenberg and Levine (2009)** generalize this into a game-theoretic **Lucas critique**: an econometric model that fits historical data is merely self-confirming under the status quo; a policy shift moves play into unvisited regions where those untested beliefs fail.

### 2. Model uncertainty and ambiguity aversion

Classical SCE assumes players hold a single subjective probability distribution even off-path, where they have no data. **Battigalli, Cerreia-Vioglio, Maccheroni, and Marinacci (2015)** introduce smooth ambiguity aversion into SCE. Along the equilibrium path, repeated observations resolve model uncertainty; off-path, ambiguity persists.

> **Theorem 3 (Ambiguity enlarges SCE; Battigalli et al., 2015).** Under smooth ambiguity preferences, making a player strictly more ambiguity averse monotonically *expands* the set of self-confirming equilibria.
{: .theorem}

Deviating off-path exposes a player to unmeasured model uncertainty, whereas equilibrium play offers a known, unambiguous distribution. Ambiguity aversion thus acts as an extra tax on experimentation, stabilizing non-Nash SCE.

### 3. Misspecified models and Berk–Nash equilibrium

Classical SCE assumes each player's subjective model class $$\Theta_i$$ contains the true data-generating process on-path. When agents hold **misspecified models**—omitting confounders or neglecting selection bias (Esponda, 2008)—no parameter in $$\Theta_i$$ matches the observed distribution exactly. **Esponda and Pouzo (2016)** generalize SCE by replacing exact confirmation with **Kullback–Leibler (KL) divergence** minimization, reflecting Berk's (1966) theorem that misspecified Bayesian posteriors concentrate on KL-minimizing models.

> **Definition (Berk–Nash Equilibrium; Esponda & Pouzo, 2016).** Given each player's model class $$\Theta_i$$ (each $$\theta_i$$ predicting feedback distribution $$Q_{\theta_i}(\cdot \mid s_i)$$), a profile $$s$$ is a *Berk–Nash equilibrium* if each player optimizes against a belief $$\mu_i \in \Delta(\Theta_i)$$ whose support minimizes KL divergence from the true equilibrium feedback $$Q(\cdot \mid s)$$:
>
> $$
> \operatorname{supp}(\mu_i) \subseteq \arg\min_{\theta_i \in \Theta_i} \; D_{\mathrm{KL}}\!\big(Q(\cdot \mid s) \,\|\, Q_{\theta_i}(\cdot \mid s_i)\big).
> $$
{: .definition}

When $$\Theta_i$$ is correctly specified, the minimum KL divergence is 0 and Berk–Nash equilibrium reduces *exactly* to Self-Confirming Equilibrium. Under misspecification, players settle into the best-fitting wrong model available, and their optimal play endogenously generates the data that keeps it best-fitting.

## Summary

- **Core idea:** A self-confirming equilibrium (Fudenberg & Levine, 1993) requires players to best-respond to beliefs confirmed *along the observed path of play*, allowing false beliefs at unvisited contingencies.
- **Relation to Nash:** Every Nash equilibrium is an SCE. With observed terminal histories, two-player games have identical SCE and Nash outcome distributions, whereas three-or-more-player games admit genuinely non-Nash outcomes via *heterogeneous* or *correlated* off-path beliefs.
- **Learning and patience:** Adaptive and Bayesian learning converge to SCE rather than Nash (Fudenberg & Kreps, 1995; Kalai & Lehrer, 1993); breaking a non-Nash SCE requires costly experimentation that reliably occurs only as players become sufficiently patient ($$\delta \to 1$$; Fudenberg & Levine, 1993).
- **Partial feedback:** When players observe only payoffs or coarse signals, even two-player simultaneous-move games admit non-Nash SCE (Dekel, Fudenberg & Levine, 1999).
- **Modern reach:** SCE underpins learning models of inflation and the Lucas critique (Sargent, 1999; Cho, Williams & Sargent, 2002; Fudenberg & Levine, 2009), expands under ambiguity aversion (Battigalli et al., 2015), and is the correctly-specified special case of Berk–Nash equilibrium (Esponda & Pouzo, 2016).
