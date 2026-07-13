# Agentic Governance & Trust Stack (AGTS)

## A Trust Infrastructure for Autonomous Economic Agents

| | |
|---|---|
| **Status** | Independent Technical Report — Community Review Draft v0.2.1 |
| **Author** | Hernán Alfredo Capucci |
| **Affiliation** | Independent Research |
| **Version** | 0.2.1 (editorial revision of the v0.2 hardened draft) |
| **Date** | July 2026 |
| **DOI** | [10.5281/zenodo.21347423](https://doi.org/10.5281/zenodo.21347423) |
| **License** | CC BY 4.0 |

---

## Editorial Note, Separation of Concerns, and Disclosure

This document introduces the Agentic Governance & Trust Stack (AGTS), a
five-layer architectural framework for trust and governance infrastructure
around autonomous economic agents.

Three things must be kept distinct, and this document commits to keeping them
distinct:

1. **Agent Manifest** is an open, independent, vendor-neutral declarative
   specification. It defines how an agent declares its identity, purpose, and
   boundaries before execution. It is, by design, a *declaration layer only*:
   it does not enforce anything, and its governance, versioning, and evolution
   are independent of this document.

2. **AGTS** — the subject of this report — is a broader architectural
   framework. It describes the full set of trust functions an institution
   needs before granting economic authority to an autonomous agent. AGTS
   *may consume* Agent Manifest as one possible declarative primitive at its
   first layer. It does not replace, extend, govern, or absorb Agent
   Manifest, and nothing in this document should be read as speaking on
   behalf of that specification.

3. **Commercial control planes** are potential future market implementations
   of the upper AGTS layers — enforcement gateways, identity federation
   services, decision-forensics platforms, and similar products. They are
   discussed here at the architectural level only. This document describes
   no product, announces no product, and is not affiliated with any vendor.

This separation is not a formality. Declarative standards earn adoption by
being neutral; architectural frameworks earn credibility by being honest about
what exists and what does not; and commercial implementations earn trust by
competing on execution rather than by capturing the standard underneath them.
Collapsing these roles into one another is how young infrastructure fields
lose the neutrality they depend on.

**Disclosure.** The author of this report is also the author and current
steward of the Agent Manifest specification. That overlap is disclosed here
so that the separation of concerns above can be evaluated with full
information — it is the reason the separation is stated as an explicit
commitment rather than left implicit. At the time of writing, the author has
no commercial product, vendor affiliation, or financial interest in any
control-plane implementation of the kind described in Section 11; should
that change, this disclosure will be updated in a subsequent revision. One
residual interest is inherent in the dual role and is stated here rather
than left to inference: broader circulation or adoption of the framing
proposed in this report could increase the technical and academic visibility
of the Agent Manifest specification, and thereby of the author's work on it.

---

## License and Disclaimer

This document is licensed under the [Creative Commons Attribution 4.0
International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may share and adapt it for any purpose, provided attribution is given.

This is an independent technical report. It represents the analysis and
architectural position of its author. It is not a formal standard, not the
output of a standards body or working group, and not legal, financial,
actuarial, or investment advice. The architectural components described in
Sections 6–11 are conceptual unless explicitly stated otherwise; where a
component exists today, the document says so, and where it does not, the
document says that too.

**Terminology.** Terms such as *principal*, *mandate*, *delegation*,
*authority*, *accountable contact*, and *liability* are used throughout this
document in an architectural sense. The allocation of legal responsibility is
determined by applicable law and by contract. Declarations, identity
bindings, delegation chains, and forensic records as described here are
evidentiary artifacts: they do not by themselves create, transfer, or
establish legal liability, designate a legally responsible party, or
constitute a relationship of agency in the legal sense.

**Forward-looking statements.** Sections of this report — in particular
Sections 8 and 14 — contain projections about technology adoption, market
structure, and supervisory behavior. They are the author's architectural
forecasts, are inherently uncertain, may not materialize in the form or on
the timeline described, and should not be relied upon for business,
investment, or compliance decisions. This document is provided as is, without
warranties of any kind, and no reader should rely on it as a substitute for
professional advice.

---

## Abstract

Autonomous agents are becoming economic actors before the software industry
has built the trust infrastructure required to govern them. Agents can now
initiate purchases, move funds, negotiate with other agents, and operate
tools with real-world consequences — and they are beginning to be deployed to
do so — yet the infrastructure that surrounds them was designed for two older
populations: human users and static workloads. Neither identity model, nor
the safety techniques applied inside models, answers the institutional
question that precedes economic delegation: *what is this agent, who stands
behind it, what is it authorized to do, and how will we know what it did?*

This report proposes the Agentic Governance & Trust Stack (AGTS), a
five-layer architectural framework organized around five questions —
**Declaration, Authenticity, Authority, Enforcement, Accountability** — and
their corresponding layers: a Declaration Layer, Agent Identity, a Policy
Engine, a Runtime Enforcement Gateway, and Decision Forensics. The framework
takes a position: trust is not an intrinsic property of a model; it is
external infrastructure. Models decide; institutions authorize. The report
states its threat model and assumptions, examines financial agents as the
first high-risk domain where this stack becomes unavoidable, sketches a
non-normative reference architecture, addresses the data-protection
obligations of forensic record-keeping, situates the framework in existing
work, states its limitations, defends the separation between open standards
and commercial control planes, and proposes a sober roadmap for 2026–2032
across three eras: containment, federation, and institutionalization.

---

## 1. Introduction & Opening Thesis

The software industry has crossed a threshold quietly. Systems that were
recently assistants — drafting text, summarizing documents, suggesting code —
are now *actors*: they hold credentials, invoke tools, call APIs, place
orders, and are beginning to transact. An autonomous agent that can browse,
authenticate, and pay is not a chatbot with extra features. It is an economic
participant.

The thesis of this report is simple:

> **Autonomous agents are becoming economic actors before the software
> industry has built the trust infrastructure required to govern them.**

Most durable classes of economic actor eventually acquired — or were forced
to acquire — an institutional envelope. Humans transact inside a scaffolding
of identity documents, signatures, credit systems, contracts, and courts.
Corporations transact through registration, licensing, audited accounts, and
liability regimes — institutions that co-evolved with the joint-stock company
itself. Even machine-to-machine workloads, the quiet plumbing of the last two
decades, acquired service accounts, certificate authorities, and scoped
credentials. The pattern is a strong tendency rather than a law: capability
arrives first, and institutions respond by building the infrastructure that
makes that capability *governable*.

One disanalogy is worth stating up front, because it is a design input
rather than a flaw in the argument. Corporations became governable partly by
becoming legal persons — entities that can hold obligations and be sued.
Agents are unlikely to acquire legal personhood, and this framework does not
assume they will. AGTS therefore routes accountability *through* a principal
rather than *to* the agent: the agent is never the responsible party; an
identifiable person or institution always is. Layer 2 of the stack exists
precisely to make that binding attributable.

Autonomous agents are at the beginning of that curve, and the gap is wide.
The models themselves have grown remarkably capable; the institutional
envelope around them has barely begun. The prevailing response to agent risk
today happens *inside* the model — better training, better alignment, better
prompts. Those efforts matter, but they answer a different question. Training
shapes what an agent is inclined to do. It does not establish what an agent
is *entitled* to do, in whose name, under whose responsibility, and with what
recourse when something goes wrong.

That distinction is the axiom this framework is built on:

> **Models decide. Institutions authorize.**

A model's decision-making can be excellent and still unauthorized. A model's
decision-making can be flawed and still cause no harm — if the authority
granted to it was scoped, enforced, and accountable. Trust, in this framing,
is not an intrinsic property of a model; it is external infrastructure. It is
built the way trust has always been built between economic actors: through
declaration, identity, authorization, enforcement, and accountability.

This report names that infrastructure, decomposes it into five layers,
and proposes an order in which it will plausibly be built.

---

## 2. The Problem: Autonomous Agents Without Declared Authority

Consider what a deployed agent looks like from the outside today.

A counterparty — a merchant, an API provider, another agent — observes
incoming requests bearing valid credentials. Beyond that, almost everything
is opaque. There is generally no standard, machine-readable answer to:

- **What is this agent?** Its stated purpose, its operator, its version.
- **What may it do?** Its intended scope, its forbidden actions, its autonomy
  level, its spending or action limits.
- **Who stands behind it?** The accountable human or institution, reachable
  through a declared channel.
- **What did it actually do?** A reconstructable record of actions attributable
  to this agent rather than to a shared credential.

The consequences of this opacity are structural, not anecdotal:

**Authority is implicit.** Agents deployed today commonly operate on
borrowed credentials — a user's session, an API key, an OAuth token scoped
for a human application.
The effective authority of the agent is whatever those credentials happen to
permit, which is often far more than the agent's task requires. Scope creep
is not a malfunction; it is the default.

**Delegation is invisible.** When an agent spawns sub-agents or hands work to
other services, the delegation chain exists nowhere except in application
logs, if there. A counterparty cannot distinguish an agent acting within a
mandate from an agent acting far outside it, because the mandate was never
expressed in any inspectable form.

**Failure is unattributable.** When an agentic system misbehaves — a wrong
purchase, a destructive operation, an escalating loop between two agents —
reconstruction depends on whatever logging the operator happened to
implement. There is no expectation, let alone requirement, of an audit
surface. Post-incident analysis becomes archaeology.

**Counterparties cannot price risk.** Without declaration, identity, or
records, a counterparty facing an agent has two options: refuse agents
entirely, or accept them blindly. The first suppresses legitimate automation;
the second accumulates unpriced risk. Neither is a stable equilibrium.

None of these problems is caused by insufficient model intelligence, and none
is solved by more of it. They are institutional gaps: the absence of declared,
verifiable, enforceable, reconstructable authority. A more capable agent with
undeclared authority is not a safer agent; it is a more consequential one.

---

## 3. From Human Identity to Workload Identity to Agentic Identity

Identity infrastructure has been rebuilt twice already. Both precedents are
instructive, and both are insufficient.

**The human era.** Enterprise identity was built for people: directories,
passwords, single sign-on, multi-factor authentication, and authorization
frameworks (OAuth, SAML, OIDC) designed around a human who logs in, holds a
session, and consents. Its core assumptions — one identity per person,
long-lived accounts, interactive consent, human-scale action rates — are
reasonable for employees and customers.

**The workload era.** Cloud computing broke those assumptions and forced a
second identity stack: service accounts, machine certificates, mutual TLS,
workload identity frameworks in the SPIFFE mold, and secrets management.
Workload identity answers *what software is calling*, at machine speed,
without interactive consent. Its own core assumptions are worth noticing:
workloads are *static in purpose* (a billing service does billing),
*predefined in scope* (their permissions are configured before deployment),
and *non-goal-directed* (they execute code paths, they do not pursue
objectives).

**The agentic era breaks both.** Autonomous agents violate the assumptions of
each prior stack simultaneously:

- They are **goal-directed**: given an objective, they choose actions at
  runtime that no one enumerated in advance. Static permission lists fit them
  poorly — the space of actions they *might* take is open-ended.
- They are **delegated**: they act *on behalf of* a principal — a person, a
  team, an institution — and the binding between agent and principal is the
  economically meaningful fact.
- They **sub-delegate**: agents spawn agents. Authority must be traceable
  through a chain, and should generally *attenuate* along it — a sub-agent
  should not silently inherit the full authority of its parent.
- They are **ephemeral and plural**: an agent may exist for minutes, and a
  principal may operate thousands of them concurrently. Account-per-identity
  lifecycle management does not survive this cardinality.
- They are **behaviorally non-deterministic**: two runs with the same inputs
  may act differently. Identity alone therefore proves *who* is acting, but
  says nothing about whether *this particular action* was within bounds.

The primitives for parts of this problem already exist, and this framework
builds on them rather than reinventing them. Delegation with cryptographic
attenuation is the design center of capability-token systems (macaroons,
Biscuit, UCAN); acting-on-behalf-of semantics are standardized in OAuth 2.0
Token Exchange (RFC 8693); GNAP (RFC 9635) was designed for non-interactive,
delegated authorization; and verifiable credentials (W3C VC) provide the
issuer–holder–verifier model for signed claims. What none of these supplies
by itself is the *governance object* the agentic era requires: a verifiable
binding between an agent instance, the principal it acts for, the
**declaration** under which it operates, and the delegation chain that
produced it — with the declaration, not just the credential, as the unit the
rest of the stack evaluates against. That composite binding, and the
governance semantics around it, are what Layer 2 of this framework adds on
top of the existing substrate (see Sections 6 and 12).

---

## 4. Why Prompt Safety Is Not Enough

The dominant safety investments of the current era live inside the model:
alignment training, refusal behavior, system prompts, guardrail classifiers.
This work is valuable, and nothing in this report argues against it. But it
occupies a specific place in the architecture, and it cannot occupy the
others.

> **Training improves judgment. Governance constrains authority.**

Four structural limits define why in-model safety cannot substitute for
external governance:

**1. Dispositions are not boundaries.** Training and prompting shape what a
model is *inclined* to do. An institution granting economic authority needs
guarantees about what an agent *cannot* do. Those are different categories.
No amount of improved inclination constitutes a limit, in the same way that
an employee's good character, however genuine, does not replace their
signing authority, their spending limit, or the audit of their expense
reports.

**2. Instructions and inputs share a channel.** Agents consume untrusted
content — web pages, documents, messages from other agents. Prompt injection,
including indirect injection through retrieved content, is the persistent
demonstration that instructions and data are not reliably separable inside
the model. A constraint that can be argued with by anything the agent reads
is not a constraint an institution can underwrite.

**3. Probabilistic behavior cannot carry deterministic requirements.**
"The model almost always declines to do X" is a meaningful safety property
and a meaningless authorization property. Authorization is binary: this
transfer, at this moment, under this mandate, is either permitted or it is
not. Deterministic requirements must be evaluated and enforced by
deterministic systems that sit outside the model's inference path.

**4. The model cannot audit itself.** Accountability requires records that
are independent of the actor being held accountable. An agent's own account
of what it did — however articulate — is testimony, not evidence. The
record-keeping function must live outside the agent, at the boundaries where
its actions become observable. (Section 7 applies the same principle to the
enforcement components themselves: no element of the stack is asked to be
the sole witness of its own conduct.)

The conclusion is not that model-level safety is wasted effort; it is that
model-level safety is *one layer's worth* of a multi-layer problem. Interior
judgment and exterior authority are complements. The rest of this report is
about the exterior.

---

## 5. Agent Manifest as a Declaration-Layer Primitive

Every function described in the remainder of this document consumes one
common input: a machine-readable statement of what an agent claims to be.
Identity binds to it. Policy evaluates against it. Enforcement compares
runtime behavior with it. Forensics anchors records to it. Without
declaration, the upper layers have nothing to verify, authorize, enforce, or
reconstruct against.

AGTS does not define a declaration format of its own; it defines the
requirements such a format must meet (machine-readable, schema-validated,
hashable — see below). One existing specification consistent with those
requirements is **Agent Manifest**: an open, vendor-neutral specification
(v1.0, 2026, per its published documentation) in which an agent declares —
before execution — a defined set
of facts about itself in a single JSON document validated against a public
schema: its identity and version, its owner, its purpose, its forbidden
actions, its autonomy level, its risk profile, its data-handling posture,
who can stop it and how, its audit surface, and an accountable contact. It
is a young specification stewarded independently of this report (see
Disclosure), and it is deliberately minimal and deliberately modest about
its own reach: it is declaration only. It does not verify, enforce, or
score. Its own documentation states plainly that a manifest is a claim, not
a guarantee — and, per the terminology note in this document's disclaimer,
declaring an accountable contact is an evidentiary statement, not a legal
designation.

That modesty is precisely what makes it suitable as a declaration-layer
primitive. A declaration specification that tried to bundle enforcement
would be neither
neutral nor a credible enforcer. The division of labor is the architecture:

- The **declaration layer** states claimed authority.
- The layers above it — identity, policy, enforcement, forensics — make that
  statement verifiable, decidable, operative, and reconstructable.

Two clarifications, consistent with the editorial note at the head of this
document. First, AGTS treats Agent Manifest as *one possible* declarative
primitive, not a required dependency; the framework's requirement is that a
declaration layer exist, be machine-readable, be schema-validated, and be
hashable for reference by upper layers. Second, the relationship is
consumption, not governance: Agent Manifest remains an independent
specification with its own stewardship, and its evolution is not
subordinated to this framework or to any implementation of it.

---

## 6. The Agentic Governance & Trust Stack

AGTS organizes trust infrastructure around five questions. Each question
defines a layer; each layer has a distinct function, distinct primitives, and
a distinct failure mode when absent.

| # | Question | Layer |
|---|---|---|
| 1 | **Declaration** — What does the agent state about itself? | Declaration Layer |
| 2 | **Authenticity** — Is it truly who it claims to be? | Agent Identity |
| 3 | **Authority** — Is this specific action authorized? | Policy Engine |
| 4 | **Enforcement** — How is a violating action stopped at the point of action? | Runtime Enforcement Gateway |
| 5 | **Accountability** — How do we reconstruct and attribute what occurred? | Decision Forensics |

One structural note before the layers: Authority (3) and Enforcement (4) are
the decision and actuation halves of a single authorization mechanism — the
classic policy-decision / policy-enforcement decomposition (Section 12). They
are presented as separate layers because they are separable in adoption and
in failure analysis, not because they are independent inventions.

### Layer 1 — Declaration Layer

The declaration layer is the agent's standing, pre-execution statement of
identity, purpose, and boundaries, expressed in a machine-readable,
schema-validated document (Section 5). Its function is to convert claimed
authority from something implicit in credentials into something explicit,
inspectable, and referenceable — a manifest hash that every upper layer can
anchor to.

*Absent this layer:* nothing above it has a ground truth to check against.
Identity authenticates a nameless thing; policy authorizes against
assumptions; forensics records events with no mandate to compare them to.

### Layer 2 — Agent Identity

Agent identity makes declarations *attributable and verifiable*. Its function
is to bind, cryptographically, four facts: this running agent instance; the
declaration it operates under; the principal on whose behalf it acts; and the
delegation chain that produced it, with authority attenuating along that
chain. Its primitives are deliberately not novel: workload attestation in the
SPIFFE mold, capability tokens with cryptographic attenuation
(macaroons/Biscuit/UCAN), token-exchange delegation (RFC 8693), and
verifiable-credential issuance. What Layer 2 adds is the composite binding —
instance ⇄ manifest hash ⇄ principal ⇄ delegation chain — as a first-class,
verifiable governance object (Section 3).

One boundary must be stated plainly: the binding is to the *declaration
document*, not to *conformant behavior*. Identity proves that this instance
operates under manifest M and principal P; it does not prove that the running
code honors M. Behavioral conformance is enforced only to the extent that
policy and enforcement (Layers 3–4) can mediate it, and reconstructed only to
the extent that forensics (Layer 5) records it.

*Absent this layer:* declarations are unauthenticated claims. Any process can
present any manifest, impersonation is trivial, and delegation chains are
unverifiable hearsay.

### Layer 3 — Policy Engine

The policy engine answers the authorization question for *specific actions at
runtime*: may this agent, under this declaration, acting for this principal,
perform this action, on this resource, at this moment? Its function is to
evaluate each consequential action against the declared boundaries and the
institution's own rules — limits, allowlists, escalation requirements,
contextual conditions — and return a decision. Deny by default is the
appropriate posture for economically consequential actions.

A precision the first draft of this report owed its readers: the policy
engine is deterministic *over the closed, structured subset of policy* —
amounts against limits, resources against scopes, instruments against
allowlists, actions against enumerated forbidden classes, autonomy level
against action class. Semantic questions — "is this payment within the
agent's *declared purpose*?" — are not decidable by a rule engine over
natural-language declarations. A deployment has three honest options for the
semantic residue: reduce it to closed form (map declared purpose to an
enumerated action/resource scope at onboarding); escalate it (route
actions that closed rules cannot classify to human approval); or evaluate it
with a classifier, in which case the classifier's verdict is one *input* to
the deterministic decision and is recorded as such — it is not the decision
itself, and the deterministic guarantee then applies to the rule that
consumes it, not to the classifier. What a deployment may not honestly do is
claim deterministic enforcement of open-ended semantic intent. Every policy
decision is logged with the policy version and the context inputs that
produced it, so the decision is reproducible after the fact.

*Absent this layer:* the declaration is decorative. An agent may declare
narrow boundaries and act broadly, and nothing in the request path ever
compares the two.

### Layer 4 — Runtime Enforcement Gateway

The enforcement gateway makes policy decisions *operative*. It is the
mediation point through which an agent's consequential actions must pass —
tool invocations, API calls, transactions. Its functions are mediation,
allow/deny execution, rate and limit application, halt authority (the
declared "stop" made operational), and emission of the event stream that
Layer 5 consumes.

The gateway's guarantee is conditional, and the condition must be engineered
rather than assumed: **enforcement holds only under complete mediation** —
every consequential effect traverses the gateway, and the agent holds no
out-of-band capability. Two design consequences follow. First, the credential
model: the agent should hold no directly usable credential for protected
resources; the gateway holds the real credentials, and the agent presents
only short-lived, sender-constrained, audience-bound tokens that resources
honor exclusively via the gateway. (This also makes revocation and halt
authority immediate and local: the gateway simply stops honoring the agent's
tokens.) Second, the channel inventory: side channels available to the agent
— code execution, file systems, DNS, outbound mail, message queues — must be
eliminated or independently mediated, or they are unenforced egress.
Establishing complete mediation for a goal-directed agent with tool access is
itself a hard engineering problem, and Section 13 treats its residue —
content-level exfiltration through authorized actions — as an explicit
limitation.

*Absent this layer:* policy is advisory. The institution has opinions about
what the agent may do, and no mechanism by which those opinions become
outcomes.

### Layer 5 — Decision Forensics

Decision forensics makes agent behavior *reconstructable and attributable*
after the fact. Its function is to produce a durable, tamper-evident record
sufficient to answer: what happened, in what order, under whose authority,
within or outside what declared bounds.

A deliberate scoping decision defines this layer: **forensics records
externally observable events, not model internals.** The audit record
consists of:

- inputs presented to the agent
- retrieved context
- policy evaluations and their results, with the policy version and the
  context inputs to each decision
- tool invocations
- outputs
- external effects
- timestamps
- the manifest hash in force
- the identity reference of the acting agent
- the decision result

Chain-of-thought transcripts, token-level weights, and other proprietary
internal reasoning artifacts are *not* part of the forensic record — they are
not required, not requested, and not relied upon. This is both principled and
practical: internal narrations are unverifiable testimony (Section 4), they
are unstable across model versions and providers, and a governance regime
that depended on them would exclude every closed model and invite gaming on
every open one. Accountability built on observable events is portable across
all of them.

Two integrity clarifications. *Tamper-evident* is the claim, not
tamper-proof: the mechanism is hash-chained, append-only records whose roots
are periodically anchored outside the operator's control (independent
witnesses or a published transparency log), so that tampering is detectable
*by parties other than the log operator — including against the operator
itself*. And because the gateway both enforces and reports, the architecture
must not make it the sole witness of its own conduct: Section 9 pairs signed
policy decisions with independent verification, applying Section 4's
"cannot audit itself" principle to the stack's own components. The
data-protection obligations of holding this record are treated in
Section 10.

*Absent this layer:* incidents are unattributable, disputes are
unresolvable, counterparties cannot distinguish a well-governed agent from a
lucky one — and the evidentiary record that later eras require (Section 14)
never accumulates.

### Layered composition

The layers compose but do not collapse. Structurally, each consumes the ones
below it and none requires the ones above it — a declaration is inspectable
without identity, declaration plus identity is authenticated disclosure
without policy. This structural gradualism is what makes the stack adoptable
incrementally rather than as a single leap. Functionally, however, the value
of some layers is realized only above: Layer 3 without Layer 4 is, by this
report's own definition, advisory — useful for dry-run evaluation, audit-mode
scoring, and policy development, but not for prevention. The two claims are
different in kind: composition is structural; sufficiency is normative. The
trust ceiling rises only as layers are added, and an institution granting
real economic authority to agents will, sooner or later, need all five
answers.

---

## 7. Threat Model and Assumptions

A trust architecture is only evaluable against stated adversaries. This
section makes the threat model explicit — including threats to the stack's
own components — and states the assumptions under which the guarantees of
Section 6 hold.

### Assets

The assets under protection are: the principal's resources and funds; the
integrity of counterparties interacting with the agent; the authority
boundaries declared in the manifest; and the integrity and completeness of
the forensic record.

### Adversaries

- **A1 — Compromised or misbehaving agent.** An agent that attempts actions
  beyond its mandate, whether through malfunction, goal misgeneralization, or
  hostile takeover of the agent process. *Mitigated by* Layers 3–4 (policy
  and mediation) and the gateway-held credential model; *not mitigated* for
  effects that never traverse a mediation point (see Limitations).
- **A2 — Prompt-injecting third party.** An external party that steers an
  honest agent through content it consumes. AGTS does not prevent the
  steering; it bounds the blast radius: injected requests are still evaluated
  against declaration and policy, and denied when out of scope. *Residual
  risk:* injected actions that are in scope — adversarially induced but
  policy-compliant requests pass. The gateway checks authority, not intent.
- **A3 — Malicious principal.** A principal that issues a well-formed mandate
  for abusive activity. AGTS makes such activity *attributable* (the binding
  to the principal is the point), but declaration-plus-enforcement cannot
  make a lawful-looking mandate harmless. This adversary is addressed by
  counterparty policy (refusing interactions with unacceptable declared
  postures) and by the accountability layer, not by Layers 1–4 alone.
- **A4 — Compromised control-plane component (gateway, policy engine, log
  operator).** The most consequential adversary, because these components
  concentrate enforcement and evidence. Mitigations are architectural:
  policy decisions issued as *signed* artifacts that resources can verify
  independently of the gateway; forensic records hash-chained and anchored
  outside the operator (Section 6, Layer 5); separation of duties between
  the party that enforces and the party that holds evidence; and, in
  multi-party deployments, witness cosigning. A control plane that cannot
  forge a permit undetected and cannot silently rewrite the record is the
  design target; a control plane that must merely be trusted is not.
- **A5 — Malicious or compromised counterparty.** A counterparty that abuses
  interactions with the agent. Symmetric application of the stack —
  counterparties presenting their own declarations and identities — is the
  Federation-era answer (Section 14); within a single deployment, the
  gateway's per-counterparty policy is the control.

### Assumptions

The guarantees of Sections 6 and 9 hold under the following stated
assumptions, each of which is an engineering obligation rather than a given:

1. **Complete mediation** of consequential effects (Section 6, Layer 4) —
   the agent holds no out-of-band capability and no directly usable
   credential.
2. **Sender-constrained, short-lived agent tokens**, honored by resources
   only via the gateway; revocation is enacted by the gateway ceasing to
   honor them, with propagation bounded by token lifetime.
3. **Externally anchored log integrity** — tamper-evidence holds against the
   log operator, not only against outsiders.
4. **Independent verifiability of policy decisions** — a permit is a signed,
   checkable artifact, not a gateway's say-so.
5. **Correct identity issuance** — the identity issuer verifies
   manifest-hash and principal bindings before issuing credentials; a
   compromised issuer defeats Layer 2 and must itself be governed
   (out of scope for this report beyond the observation).

Where an assumption cannot be met, the corresponding guarantee degrades, and
a deployment should say so rather than claim the full stack's properties.

---

## 8. Financial Agents as the First High-Risk Use Case

Every infrastructure wave has a domain that forces the issue. For agentic
governance, the forcing domain is plausibly finance — not because financial
agents are the most common, but because finance is where the gap between
capability and governance becomes intolerable first.

**Losses are quantified and immediate.** A misbehaving research agent wastes
time; a misbehaving payment agent moves money. Finance denominates agent
error in currency, which is exactly the property that forces infrastructure
investment.

**The governance pattern already exists — for humans and for models.**
Finance has spent decades building functions analogous to the five layers of
Section 6, for people and firms: declared identity and purpose (KYC and
account opening), authenticated actors (strong authentication, signatures),
per-action authorization (transaction limits, approval chains, sanctions
screening), enforcement at the point of action (payment rails that reject
and freeze — reversal, where it exists, is a downstream settlement
capability, not an authorization-gateway one), and reconstruction
(statements, audit trails, dispute processes). The analogy is structural,
not one-to-one: regimes such as AML/KYC carry substantive obligations that
no declaration layer captures. Adjacent supervisory frameworks already speak
to parts of this problem — model risk management guidance (SR 11-7) demands
exactly the independent validation and effective challenge that Section 4
argues models cannot provide for themselves; third-party risk and
operational-resilience regimes (e.g., DORA, Regulation (EU) 2022/2554)
govern the operated control planes of Section 11; and the EU AI Act
(Regulation (EU) 2024/1689) imposes logging, traceability, and human-
oversight obligations on high-risk AI systems that Layer 5's event record is
well shaped to serve. AGTS does not implement or replace any of these
regimes; it is an architectural substrate that an institution subject to
them could use as one input to compliance.

**Supervisory expectations are likely to converge on these questions.** The
timing and form of any regulatory attention are uncertain, but the questions
supervisors ask of any consequential automation are stable: who authorized
this actor, within what limits, and show the records. An institution whose
answer is "the model is well trained" is answering a different question than
the one asked.

**The mapping is direct.** A financial deployment of AGTS reads naturally:
the declaration states the agent's purpose, spending limits, forbidden
instruments, and stop authority; identity binds it to a declared responsible
party; policy evaluates each payment or order against limits and mandates;
the gateway sits on the payment or trading API and denies what policy
denies; forensics produces an audit trail designed to support evidentiary
and supervisory use, in a form finance already knows how to consume. The
availability cost of that chokepoint in latency-sensitive flows is real and
is treated in Section 13.

Treasury operations, procurement, algorithmic commerce, and inter-agent
settlement are plausible early sites. The report makes no prediction about
which arrives first; the structural claim is narrower — where money moves,
the tolerance for undeclared, unenforced, unreconstructable agent authority
goes to zero fastest, so finance is where the stack's absence is felt first
and its adoption is likely to begin.

---

## 9. Reference Architecture

This section sketches a non-normative reference architecture: one coherent
way the five layers compose in a deployment. It is conceptual; none of the
components below is asserted to exist as a product, and alternative
topologies are compatible with the framework.

### Components

- **Manifest Registry** — stores published declarations; serves them for
  inspection; anchors each by content hash. (Layer 1)
- **Identity Issuer / Verifier** — issues agent credentials bound to
  {manifest hash, principal, delegation chain}; verifies presented
  credentials. (Layer 2)
- **Policy Decision Point (PDP)** — evaluates action requests against the
  declaration plus institutional policy; returns permit/deny with reasons,
  as a *signed decision* the resource can verify independently. (Layer 3)
- **Enforcement Gateway (PEP)** — the mediation point on the tool/API/
  transaction path; holds the real resource credentials (the agent holds
  only gateway-bound tokens); consults the PDP; executes decisions; applies
  limits and halt authority; emits events. (Layer 4)
- **Forensic Log** — append-only store of the event schema defined in
  Section 6, Layer 5, hash-chained with externally anchored roots.

The PDP/PEP decomposition is the classic policy architecture of XACML and
NIST SP 800-207 (Section 12), applied to a new class of principal.

### A worked flow

A payments agent, operating for a corporate principal, attempts a supplier
payment:

```
[Agent]
   | 1. action request: pay(supplier X, amount Y)
   v
[Enforcement Gateway]
   | 2. verify credential  ──────────────>  [Identity Verifier]
   |     (binds agent ⇄ manifest hash ⇄ principal ⇄ delegation chain)
   | 3. authorization query ─────────────>  [Policy Decision Point]
   |     evaluates: declared scope, forbidden actions,
   |     autonomy level, amount vs. limits, institutional rules
   |<── 4. signed decision: PERMIT (or DENY, with reasons)
   | 5. execute via payment API (only if PERMIT; the API can
   |    independently verify the signed decision)
   v
[External effect]

   6. throughout: gateway emits to [Forensic Log]:
      inputs, retrieved context, policy evaluations (with policy
      version and decision inputs), tool invocation, output,
      external effect, timestamps, manifest hash,
      identity reference, decision result
```

Deny is the interesting path: a request outside declared scope or above
declared limits is refused *at the gateway*, regardless of how the model
reasoned its way to the request — and the refusal itself is recorded with the
same fidelity as a success.

### Properties worth noting

- **The model is not in the authorization-decision path.** No step of the
  decision consults the agent's internal reasoning; governance operates on
  declarations, credentials, requests, and effects — all externally
  observable. The model does, of course, originate the requests: an
  adversarially induced but in-scope request will pass (Section 7, A2). The
  gateway bounds damage to declared limits; it does not eliminate misuse
  within them.
- **Degradation trades availability for integrity — explicitly.** If the PDP
  is unreachable, the gateway fails closed *for economically consequential
  actions*; if the log is unavailable, consequential actions can be
  suspended rather than performed unrecorded. This is a deliberate
  integrity-over-availability choice, and it has a real cost: in the
  financial domain of Section 8, fail-closed during an outage is itself a
  business incident. Deployments mitigate with high-availability PDPs,
  bounded local caches of signed policy with short TTLs, and break-glass
  procedures with heightened logging — they do not get to pretend the
  trade-off away, and neither does this report (Section 13).
- **No component is the sole witness of its own conduct.** Signed decisions
  make permits independently verifiable; anchored logs make suppression
  detectable (Section 7, A4).
- **Each component is replaceable.** The interfaces between layers — a
  schema, a credential format, a decision protocol, an event schema — are
  the natural sites for open standardization, which is the subject of
  Section 11.

---

## 10. Forensics and Data Protection

The forensic record of Section 6 is not exempt from the norms the rest of
this framework champions — least of all the data-handling discipline that
Layer 1 asks agents to declare. Two of its fields, *inputs presented to the
agent* and *retrieved context*, will in practice routinely contain personal
data: customer records, payment details, correspondence, potentially special
categories of data. A governance layer that hoards such material
indefinitely in the name of accountability would fail its own test.

Three tensions must be named:

1. **Retention versus storage limitation and minimization.** Forensic value
   argues for long retention; data-protection law (e.g., GDPR Articles
   5(1)(c) and 5(1)(e)) requires that personal data be adequate, relevant,
   limited to what is necessary, and kept no longer than needed.
2. **Immutability versus erasure and rectification.** An append-only,
   tamper-evident log is in prima facie tension with the rights to erasure
   and rectification (GDPR Articles 16–17, and analogous rights under
   regimes such as CCPA/CPRA).
3. **Evidentiary aspiration versus jurisdictional reality.** A record
   *designed to support evidentiary use* is not thereby admissible or
   dispositive; evidentiary weight varies by jurisdiction and forum.

Architectural mitigations exist and should be defaults, not afterthoughts:
record **references and hashes rather than payloads** wherever
reconstruction permits (the log proves *what* was presented without storing
a copy); pseudonymize identifiers; encrypt personal-data fields at the
record level with per-subject or per-record keys so that **crypto-shredding**
(destroying the key) can contribute to honoring erasure requests while
preserving the hash chain's integrity for the remaining record — a mechanism
that supports, but does not by itself discharge, the full obligations of
erasure rights such as GDPR Article 17; and tier retention, keeping full
payloads briefly and minimized, integrity-preserving skeletons long-term.

Honesty requires stating the residue: the full reconciliation of
append-only forensic integrity with erasure rights is an open design
problem, not a solved one, and any deployment of Layer 5 processing personal
data requires a lawful basis, defined retention, and data-protection review
in its jurisdiction. This report scopes the *architecture* of that
reconciliation; it does not discharge it.

---

## 11. Open Standard, Commercial Control Plane

Infrastructure fields that endure tend to converge on the same division of
labor: the *interfaces* are open and neutral, and the *operations* are
competitive and commercial. Internet protocols were open; network equipment
and operations were products. The web's standards were open; browsers,
servers, and hosting were products.

The certificate ecosystem is the instructive case, because it is the
imperfect one. Certificate formats were open and certificate authorities
were businesses — and that division alone proved insufficient: systemic CA
failures (DigiNotar's total compromise in 2011; the mis-issuance record that
led browsers to distrust a major CA) showed that open formats plus
commercial operators still lacked an accountability substrate. What made the
system trustworthy was the addition of **Certificate Transparency**:
append-only, publicly verifiable logs that made mis-issuance *evident*. The
lesson for AGTS is direct, and it is the strongest argument this report
knows for Layer 5: an open-interface, commercially-operated trust
infrastructure becomes safe *when its conduct is independently observable* —
forensics is not an optional layer of the stack, it is the layer that keeps
the other four honest.

AGTS anticipates — and argues for — the same division, with that lesson
built in:

**What should be open and neutral:** the declaration format (Layer 1 — a
role that at least one independent open specification already fills, per
Section 5);
credential and delegation-chain formats (Layer 2); the policy
query/decision protocol (Layer 3); and the forensic event schema (Layer 5).
These are the coordination points where fragmentation would harm every
participant, including vendors. They belong to no one, or they work for no
one.

**What will plausibly be commercial:** the operated implementations —
enforcement gateways run as managed infrastructure, identity federation
services, policy management planes, forensic platforms with retention and
analysis. This is the *commercial control plane*: real products, competing on
reliability, latency, integration breadth, and operational excellence, all
speaking the open interfaces.

Two disciplines keep this division honest:

1. **No capture.** A control-plane vendor that extends the open layers with
   proprietary "enhancements" required for practical use has captured the
   standard. The declaration layer in particular must remain consumable by
   any implementation — including none — and its stewardship must remain
   independent of any control-plane vendor. This document's own separation
   of concerns and disclosure (see Editorial Note) are instances of that
   discipline.

2. **No conflation.** This report describes the control plane as an
   architectural role, not as a product plan. Whether, when, and by whom
   control planes get built is a market question outside the scope of a
   technical report.

---

## 12. Related Work

AGTS is a synthesis and an extension, not an invention from first
principles. Its vocabulary and primitives have long lineages, acknowledged
here so the framework's actual delta is visible. (This community draft
name-checks its sources inline with stable identifiers; a formal
bibliography is planned for the next revision.)

**Access control and policy architecture.** The decision/enforcement
decomposition used in Sections 6 and 9 — PDP and PEP — is the architecture
of OASIS XACML and of the IETF policy framework lineage, realized today in
engines such as Open Policy Agent and AWS Cedar. "Deny by default" descends
from Saltzer and Schroeder's fail-safe defaults, and the complete-mediation
precondition of Layer 4 is their complete-mediation principle applied to
agent egress (Saltzer & Schroeder, *The Protection of Information in
Computer Systems*, 1975). NIST SP 800-207 (Zero Trust Architecture) uses the
same PDP/PEP language for per-request authorization; AGTS Layers 3–4 can be
read as zero-trust per-request evaluation extended to declared, delegated,
non-deterministic principals.

**Identity and delegation.** Layer 2 builds on workload identity and
attestation in the SPIFFE/SPIRE mold; attenuated capability tokens
(macaroons — Birgisson et al., 2014; Biscuit; UCAN); OAuth 2.0 Token
Exchange (RFC 8693) for acting-on-behalf-of semantics; GNAP (RFC 9635); and
the W3C Verifiable Credentials issuer–holder–verifier model. AGTS's
contribution is not new cryptography but a composite governance binding —
instance ⇄ declaration hash ⇄ principal ⇄ attenuating delegation chain — and
the requirement that the *declaration*, not merely the credential, be the
object policy evaluates against.

**Transparency and audit.** Layer 5's externally anchored, append-only,
tamper-evident record follows the Certificate Transparency model (RFC 9162)
of making operator misconduct publicly evident, applied to authorization
decisions and agent effects rather than certificate issuance.

**AI risk and governance frameworks.** The NIST AI Risk Management
Framework, ISO/IEC 42001, and the EU AI Act (Regulation (EU) 2024/1689)
define organizational and, in the EU's case, legal obligations — logging,
traceability, human oversight, risk management — that AGTS's layers are
shaped to serve but do not implement or discharge. In finance specifically,
model risk management guidance (Federal Reserve SR 11-7) and operational
resilience regimes (DORA, Regulation (EU) 2022/2554) govern the models and
the operated infrastructure respectively (Section 8).

**Prompt injection and agent security.** Section 4's shared-channel argument
rests on the documented prompt-injection class, including indirect injection
via retrieved content (Greshake et al., 2023; OWASP Top 10 for LLM
Applications). The gateway-bounded, intent-agnostic posture of Section 7
(A2) is a response to that literature's central finding: input filtering is
not a boundary.

**Delta.** Against this substrate, AGTS claims three things as its
contribution: (1) the five-question decomposition as an adoption-ordered
stack for *agentic* principals specifically; (2) the declaration-anchored
governance object of Layer 2; and (3) the scoping of agent forensics to
externally observable events, excluding model internals, as the portable
basis for accountability.

---

## 13. Limitations

Stated plainly, so that review can target them:

1. **Output-content harm is out of scope.** AGTS governs authority and
   effects at action boundaries. An agent that harms without crossing an
   enforcement point — dangerous advice, defamatory or manipulative output,
   data disclosed in response text — is not caught by declaration, identity,
   policy, or enforcement, and is only *recorded* by forensics. That harm
   class remains the province of model-level safety (Section 4). AGTS is
   complementary to content safety, not a substitute for it — and the
   converse is equally true.
2. **The semantic residue of policy.** Layer 3 is deterministic only over
   closed, structured policy. Declared *purpose* and open-ended intent are
   not machine-decidable; deployments must reduce, escalate, or
   classifier-assist them (Section 6), and the classifier path reintroduces
   a probabilistic component whose verdicts are inputs, not guarantees.
3. **Complete mediation is an obligation, not a given.** The enforcement
   guarantee is conditional on an engineered property that is genuinely hard
   for tool-rich agents (Section 6, Layer 4; Section 7). Content-level
   exfiltration *through authorized actions* — data hidden in a permitted
   payment's memo field — is invisible to an action-level gateway.
4. **Availability is the price of fail-closed.** The gateway/PDP/log chain
   is a serialized dependency in the critical path; deny-by-default converts
   their unavailability into halted operations, which in finance is itself a
   loss event (Section 9). The stack chooses integrity over availability and
   deployments must budget for that choice.
5. **Multi-tenancy is unaddressed.** Section 11 envisions operated, shared
   control planes; tenant isolation, cross-tenant policy leakage, and the
   concentration risk of a multi-tenant PDP/gateway are required future work
   before that vision is deployable in regulated settings.
6. **The empirical premise is a working hypothesis.** The claim that agents
   are becoming economic actors ahead of their governance — and that finance
   forces adoption first — is an architectural judgment argued from
   structure, not a measured finding; this draft cites no deployment data.
7. **AGTS is not a compliance framework.** Mapping its layers onto SR 11-7,
   DORA, the EU AI Act, AML/KYC, or data-protection law (Sections 8 and 10)
   shows compatibility of shape, not satisfaction of obligations.
8. **The erasure/immutability reconciliation is open.** Section 10's
   mitigations narrow, but do not close, the tension between tamper-evident
   forensics and data-subject rights.

---

## 14. Roadmap 2026–2032

The following is an architectural forecast, not a commitment or a schedule,
and the forward-looking caveat of this document's disclaimer applies to it
in full. It proposes the order in which the stack's layers plausibly mature,
based on one heuristic: institutions adopt trust infrastructure in the order
of their fears. First they fear what agents might do (containment), then
they fear missing what agents could do for them across boundaries
(federation), then the surviving practices harden into expectations
(institutionalization). The year bands are indicative.

> **The first decade of agentic infrastructure will likely be defined by
> containment, trust, and accountability.**

### 2026–2028 — The Containment Era

The near era is defined by making agents *stoppable and boundable*. The
requirements of the declaration layer are already satisfiable today by at
least one published specification (Section 5); spreading the practice of
declaration is this era's work. Deployments wrap agents in scoped
credentials, deny-by-default mediation, hard limits, and kill paths; early
gateways appear, often homegrown; audit trails are kept because operators
need them, not because anyone requires them. Adoption is driven by internal
risk management. The characteristic question of the era is *"how do we stop
it?"*

### 2028–2030 — The Federation Era

The middle era is defined by trust *across* organizational boundaries.
Agents transact with agents and services operated by strangers; verified
declaration plus verifiable identity becomes the precondition for
cross-boundary interaction; delegation chains and attenuated authority get
real formats; registries interoperate; policy decisions incorporate the
counterparty's declared posture. The coordination-point standards of
Section 11 either exist by now or their absence is the era's chief
bottleneck. The characteristic question is *"why should I trust yours?"*

### 2030–2032 — The Institutional Era

The far era is defined by the surrounding institutions catching up. Years of
forensic records make agent risk progressively more legible to auditors,
certifiers, and underwriters. Well-governed agents become distinguishable
from ungoverned ones by evidence rather than assertion, and the distinction
begins to carry economic weight — in counterparty terms, in what regulated
entities are permitted to deploy, and plausibly in risk transfer, though
whether and how agent risk becomes an underwritten market is a question for
insurers, not for this report. The characteristic question is *"what does it
cost when it fails, and who pays?"*

> *First we stop agents. Then we trust agents. Finally we insure agents.*

The sequence should be read as dependency, not destiny — and the third step
as a market hypothesis, not an actuarial claim: federation without
containment federates risk; institutions without records have nothing to
certify. Dates will be wrong in detail; the ordering is the claim.

---

## 15. Conclusion

This report has argued one thesis from five angles. Autonomous agents are
entering economic life ahead of the trust infrastructure that most durable
classes of economic actor were eventually required to have. The gap is not a
model-quality gap, and it will not be closed inside the model: training
improves judgment, and governance constrains authority — both are necessary,
and they are not the same work.

The Agentic Governance & Trust Stack names the missing work as five
questions — Declaration, Authenticity, Authority, Enforcement,
Accountability — and five corresponding layers: a Declaration Layer that
makes claimed authority explicit; Agent Identity that makes it attributable;
a Policy Engine that makes its closed, structured core decidable; a Runtime
Enforcement Gateway that makes decisions operative under complete mediation;
and Decision Forensics that makes conduct reconstructable from observable
events, without reliance on any model's internal narration — and with its
own operators subject to the same discipline of independent evidence.

Of these, the first layer's requirements can already be met today by an
existing independent, neutral, open specification, and this framework's
relationship to that specification is consumption, not control. The upper
layers are named and specified here at the architectural level — together with the threat model they must survive, the assumptions
they rest on, and the limitations they do not escape — so that they can be
built deliberately: as open interfaces where coordination matters and as
competing implementations where operation matters, rather than improvised
after the incidents that would otherwise define them.

The report's forecast is deliberately unglamorous: containment before
federation, federation before institutions, evidence before trust. If the
next years are spent making agents declarable, identifiable, authorizable,
stoppable, and accountable, then autonomous agents can take their place as
economic actors the way durable classes of actor have — inside
infrastructure that makes their authority explicit and their conduct
answerable.

---

*Agentic Governance & Trust Stack (AGTS) — Community Review Draft v0.2.1,
July 2026. Licensed CC BY 4.0. Comments and corrections are welcome through
the repository's review process.*
