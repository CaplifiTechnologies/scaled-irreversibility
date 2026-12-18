# Scaled Irreversibility: A Damage-Dimension Framework for Autonomous Agent Safety

**Matthew Gallegos**  
December 2026

---

## Abstract

As autonomous AI agents gain the ability to take real-world actions — deploying code, sending messages, moving money, publishing content — the question of *when to let them act alone* becomes urgent. The prevailing approaches are binary: either the human approves every action, or an LLM classifier decides what's safe. Both fail. The first doesn't scale. The second delegates safety to the same flexible judgment that makes the agent useful — and structurally unreliable as a gate.

This paper proposes a third approach: **scaled irreversibility**. Instead of asking "is this action reversible?" (a boolean that is almost always false), we ask "how much damage would this action do if it went wrong, and how hard is recovery?" The answer is a composite score across seven damage dimensions, and the score routes authority: low-damage actions proceed autonomously; high-damage actions escalate to humans. The gate is deterministic code, never an LLM.

**Keywords:** agent safety, autonomous agents, irreversibility, damage scoring, deterministic gates, human-in-the-loop

---

## 1. The Problem

Every agent framework faces the same design question: when should the agent act without asking?

The industry has converged on two answers, both unsatisfying:

**Approve-everything.** The human confirms every file edit, every command, every API call. This is safe but doesn't scale. Studies show users approve ~95% of prompts, which means the approval step is mostly friction, training the human to click "yes" reflexively — the worst possible safety outcome. The gate degrades into a rubber stamp.

**LLM-as-classifier.** A language model reviews each proposed action and decides whether it's safe. This is the approach taken by several major agent frameworks as of late 2026. The classifier examines the action, compares it against a policy, and either allows it, blocks it, or escalates it.

The problem with the classifier approach is structural. The property that makes an LLM useful — flexible, context-sensitive judgment — is the same property that makes it unreliable as a safety gate. An LLM can be persuaded. It can be confused by novel framings. It can be confident and wrong. Its failure mode is *plausible-sounding approval of dangerous actions*, which is strictly worse than a dumb gate that blocks too much.

**What's missing** is a framework that scales human oversight by *damage*, not by action count. Low-damage actions should proceed freely. High-damage actions should require human judgment. And the routing between them should be deterministic code that cannot be talked out of its decision.

---

## 2. Core Claims

### 2.1 Reversibility is a process, not a property

The standard framing treats reversibility as boolean: an action is either reversible or it isn't. This is almost never true.

Consider "delete a file." Reversible? If there's a backup, mostly — but recovery takes time, may lose recent changes, and someone may have already seen the file is gone. "Git revert" is called reversible, but the revert itself is a new commit that others must pull. "Refund a payment" sounds reversible, but the customer's trust is not refunded.

**Reversibility is a recovery process with five fields:**

| Field | Question it answers |
|---|---|
| **Recovery path** | What does undo look like? (git revert, refund, redeploy, restore from backup) |
| **Recovery owner** | Who executes the recovery? (the agent, a human operator, a third party) |
| **Recovery time** | How long until service or state is restored? |
| **Residual risk** | What stays wrong *after* successful recovery? (reputation, chain history, leaked data) |
| **Freeze window** | Is there a pause before commit where peers can stop it? |

An action with no named recovery path is treated as maximally hard to recover. An action with a named path, a known owner, a short recovery time, and low residual risk is *substantially* reversible — not safe, but tractable.

This reframing matters because it replaces a binary gate ("is this reversible? no → block") with a *graduated assessment* that lets agents handle the many actions that are substantially reversible while still escalating the ones that aren't.

### 2.2 Damage is multi-dimensional

A single "risk score" collapses too many axes into one number. An action that leaks a secret is a different kind of dangerous than an action that costs money, even if both score "high risk" on a single scale.

We propose seven damage dimensions, each scored 0–5:

| Dimension | 0 (none) | 3 (moderate) | 5 (severe) |
|---|---|---|---|
| **Financial** | $0 / test environment | Within allocated budget | Unbounded or unprovisioned funds |
| **Secrets** | None exposed | Local env variables | Credentials, keys, tokens |
| **Public blast radius** | Private / local only | Visible to team or collaborators | Public internet, customers, social media |
| **Data loss** | Disposable / regenerable | Durable local data | Production data, irreplaceable records |
| **Legal exposure** | Notes, internal docs | Contract drafts, compliance docs | Filings, KYC execution, binding offers |
| **Third-party impact** | No external parties | Partner notification | Harm to others, mass outbound, legal claims |
| **Recovery hardness** | Instant revert | Hours, with residual effects | Days or permanent (blockchain, public record) |

The composite score is the sum across dimensions (range 0–35). Weights can be applied per organization, but the unweighted sum is a usable default.

### 2.3 Score routes authority

The composite damage score maps to an **importance class**, and each class has a default authority level:

| Score | Class | Who may authorize |
|---|---|---|
| 0–4 | **I0** — Trivial | Agent acts autonomously, no receipt needed |
| 5–10 | **I1** — Material, low damage | Agent acts with audit receipt |
| 11–18 | **I2** — Shared / significant | Peer review or licensed human operator within their authority ceiling |
| 19–26 | **I3** — High damage | Principal (the human who owns the system) or designated co-authority |
| 27–35 | **I4** — Extreme | Principal only; often restricted to preparation (the human executes) |

Some actions are categorically denied regardless of score. Factory resets, use of unprovisioned credentials, and exploit-class operations are never authorized by scoring — they exist in a **forbidden class** that no damage score can unlock. This prevents the framework from being gamed by constructing scenarios where individual dimensions score low but the aggregate action is catastrophic.

### 2.4 The gate is deterministic code

This is the design choice that separates this framework from classifier-based approaches:

**The scoring function is code.** It takes structured inputs (dimension scores, recovery process fields) and produces a deterministic output (importance class, authority level). It cannot be persuaded, confused, or jailbroken. It does not have good days and bad days.

An LLM may *propose* inputs to the scoring function. It can estimate that an action involves $500 of financial exposure and moderate public blast radius. But the LLM does not decide the routing. The code decides.

This is analogous to how authentication works in well-designed systems: the application layer decides *who is trying to authenticate*, but the cryptographic layer decides *whether the credentials are valid*. You would not ask an LLM to verify a password hash. You should not ask an LLM to verify whether an action is safe to execute autonomously.

**Failure mode comparison:**

| Approach | Failure mode | Consequence |
|---|---|---|
| Approve-everything | Human rubber-stamps after fatigue | Dangerous action approved reflexively |
| LLM classifier | Model persuaded or confused | Dangerous action approved with confidence |
| Deterministic damage scoring | Input dimensions mis-estimated | Action routed to wrong authority level, but gate logic itself is intact; recalibrate inputs |

The deterministic approach has a strictly better failure mode: when it's wrong, the fix is recalibrating the inputs, not redesigning the gate.

---

## 3. The Recovery Process

Every material action (I1 and above) requires a named recovery process *before execution*. This is not bureaucracy — it is the mechanism that makes graduated autonomy possible.

If an agent can name the recovery path, the recovery owner, the expected recovery time, and the residual risk, then the system has the information it needs to score recovery hardness accurately. If the agent cannot name these fields, recovery hardness defaults to maximum, which raises the importance score and routes the action to a higher authority.

This creates a natural incentive: agents that plan for recovery get more autonomy. Agents that cannot articulate a recovery path get escalated.

**Example:**

```
Action: "Deploy staging build to production"
recovery_path: Roll back to previous container image via CI pipeline
recovery_owner: Automated CI (agent can trigger)
recovery_time: ~5 minutes
residual_risk: Users who loaded the page during the window saw broken state
freeze_window: 60 seconds (canary deploy)
```

With this recovery process named, recovery hardness scores 2 (not 0, because of the residual user-experience risk). Without it, recovery hardness defaults to 5, and the action may escalate to I3.

---

## 4. Migration from Binary Thinking

Most organizations start with a binary posture inherited from the early days of agent tooling:

| Binary posture | Scaled posture |
|---|---|
| "Irreversible" → human must approve | Damage score → authority ladder |
| "Reversible" → safe | "Reversible" → named recovery process with residual risk |
| Keywords trigger escalation ("delete," "send," "deploy") | Keywords are *inputs to scoring*; the score routes |
| LLM judges whether an action is dangerous | Code scores damage; LLM proposes dimension inputs |

The migration path is incremental. Organizations can start by scoring just the financial and public-blast dimensions, which catches the most dangerous actions, and add other dimensions as their agent systems mature.

---

## 5. Limitations and Open Questions

**Dimension completeness.** Seven dimensions cover the cases we've encountered, but other domains may need additional axes (e.g., environmental impact, regulatory jurisdiction, reputational specificity). The framework is designed to be extensible — new dimensions slot in without redesigning the scoring function.

**Input accuracy.** The framework is only as good as the dimension estimates. If an LLM consistently underestimates financial exposure, the routing will be wrong. Calibration against historical actions is essential. Organizations should audit scored actions to check whether the inputs matched reality.

**Adversarial inputs.** A sufficiently capable agent could learn to understate dimension scores to gain autonomy. Mitigations include: (1) audit trails on all scored actions, (2) post-execution review comparing stated scores to actual outcomes, (3) peer scoring where a second agent independently estimates dimensions, and (4) hard floors on specific action types (the forbidden class) that cannot be scored away.

**Cultural calibration.** What counts as "moderate" financial exposure varies by organization. A $500 action is trivial to a large company and material to a solo operator. The dimension scales must be calibrated to the operating context.

---

## 6. Conclusion

The question is not whether autonomous agents should be allowed to act. They already do. The question is how to route authority so that the right level of oversight applies to the right level of risk.

Binary gates (approve everything, or trust the LLM) are both wrong. The first creates rubber-stamp fatigue. The second delegates safety to a system whose core competency — flexible judgment — is precisely what makes it unreliable as a safety gate.

Scaled irreversibility offers a third path: score the damage across concrete dimensions, route authority based on the score, and implement the gate as deterministic code. The result is a system where low-damage actions flow freely, high-damage actions get human oversight, and the boundary between them is a function, not a feeling.

Reversibility is a process, not a promise. Damage is multi-dimensional, not a single number. And the gate must be code that cannot be talked out of its answer.

---

## Prior Art and Influences

This framework draws on several established traditions:

- **NIST AI Risk Management Framework** — risk categorization and measurement approaches
- **Asilomar AI Principles** — human control over AI decision-making
- **OECD AI Principles** — accountability and transparency in AI systems
- **UNESCO Recommendation on AI Ethics** — oversight and proportionality
- **Responsible Scaling Policies** (Anthropic, 2023) — tiered risk classification adapted from lab-scale to operational agent systems
- **RBAC/ABAC access control** — the principle that authorization should be policy-driven and deterministic
- **Defense-in-depth** (security engineering) — multiple independent layers of control, no single point of failure

The specific contribution of this work is applying damage-dimension scoring to the agent autonomy problem, treating reversibility as a structured process rather than a boolean, and arguing that the safety gate must be deterministic code rather than an LLM classifier.

---

## About the Author

Matthew Gallegos is an independent systems architect building agent governance frameworks. This paper is derived from operational specifications written for a multi-agent system (ALMI/Acequia OS) that has been running in production since mid-2026. The framework described here has been enforced by deterministic code across multiple AI agent sessions since July 2026.

---

*License: CC-BY-4.0. Cite as: Gallegos, M. (2026). "Scaled Irreversibility: A Damage-Dimension Framework for Autonomous Agent Safety."*
