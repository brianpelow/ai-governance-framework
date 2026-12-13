# AI Governance in Regulated Industries: The Replay Imperative

**Brian Pelow &middot; Version 2.0 &middot; December 2026**

*Version 1.0 (May 2026) is preserved unchanged at [versions/AI-GOVERNANCE-v1.0.md](./versions/AI-GOVERNANCE-v1.0.md). The changes in this version are listed at the end. Companion documents: [FIELD-NOTES.md](./FIELD-NOTES.md) and [UNSOLVED.md](./UNSOLVED.md).*

---

## Two Questions Decide Whether AI Can Be Defended

When an AI system in a regulated institution makes a consequential wrong decision, such as a discriminatory credit denial, a missed fraud signal or a compliance check that passed when it should have failed, every examiner, plaintiff's attorney, board member and acquirer's diligence team will ask the same thing.

*Show me exactly what happened.*

The answer has to be specific to that decision at that moment: what the system knew, what it was asked, which model decided, under what parameters, and what it produced. A summary or a reconstruction from logs gathered afterward will not satisfy any of them.

Since agents began acting on their own, a second question has joined the first.

*Show me who allowed it to happen.*

When an agent changes a configuration, moves money or deploys a model, the record must show under whose authority it acted, and that authority must be something the institution can verify. An identity the agent asserted about itself does not count.

An institution that can answer both questions can defend its AI. One that cannot is exposed whether or not the underlying decision was wrong. That is the replay imperative, and it is the foundational requirement for running AI in a regulated institution at all.

---

## Replay Decides Whether an Institution Can Operate AI

An institution that deploys consequential AI without replay is accumulating a liability that will come due at a moment chosen by a regulator, a plaintiff, a board or an acquirer.

Institutions that understand this build replay before they deploy, and in an examination they demonstrate a control environment their peers cannot. That gap becomes a supervisory finding, then a competitive difference, then a difference in what each institution is allowed to do. Institutions that do not build it run systems whose decisions cannot be examined or defended, an exposure that surfaces at the worst possible time.

---

## Replay Means Reconstruction

"Explainability" has been used so loosely that it has lost precision. Feature importance, SHAP values and attention maps describe how a model behaves in general. Replay reconstructs what a specific system did for a specific input at a specific moment.

**Replay means reconstruction.** For most production configurations, bit-identical reproduction is impossible. Sampling at any temperature above zero is stochastic, and even at zero, floating-point order varies with batch composition and hardware. Replay therefore means a complete, verifiable record of what the system was given, how it was configured and what it returned. I was imprecise about this in version 1.0, and an institution should state the definition before an examination, never during one.

A decision is reconstructable when the record holds four components:

**The input state.** Everything the model received at inference: the prompt, the context, the retrieved documents, the user history and any real-time signals, preserved in full.

**The model identity.** The exact model version, checkpoint, fine-tuning run and quantization. When requests are routed across several models, this is the model that actually answered, as reported by the provider, not the one requested. Providers update and retire models on their own schedule, and a model name is not an identity.

**The inference parameters.** Temperature, sampling settings, system prompt, retrieval configuration and tool definitions. These are part of the decision.

**The output record.** The complete raw output before any filtering or transformation, plus the chain of processing applied to it afterward.

**For agents, the trajectory is the unit of record.** An agent that takes thirty steps and calls six tools has made one decision in thirty parts. The record holds every prompt, tool call, tool response and intermediate output in sequence, with timestamps.

**For consequential actions, the record also binds the authority.** The record names the agent that acted, the human under whose authority it acted, and the grant that authorized it, in a form the institution verified at the time and did not take from the agent. The mechanism for binding delegated authority is still open work. The requirement that the record answer the second question is settled.

---

## Four Actors Will Ask, and the Regulatory Retreat Changes Only One

**The regulator.** In April 2026 the Federal Reserve, OCC and FDIC replaced SR 11-7 with SR 26-2 (OCC Bulletin 2026-13). The revised guidance narrows the definition of a model and states that generative and agentic AI models are outside its scope, and the agencies have said a request for information on AI will follow. Conventional AI models, including credit and fraud models, remain in scope. For generative and agentic systems, the absence of specific guidance does not mean the absence of scrutiny. Examiners still assess safety and soundness, third-party risk and operational risk, and institutions are expected to govern these systems under their own risk management. An institution that cannot reconstruct an agent's consequential action will have to defend that gap under general supervisory expectations, without a specific rule to point to.

**The plaintiff's attorney.** An adverse decision made with AI, such as a credit denial, a rejected claim or a frozen account, is increasingly litigated. Discovery will seek the complete record of that decision. If it does not exist, or cannot be produced complete and unaltered, the court may instruct the jury to infer that the missing evidence would have hurt the institution. In a class action that inference can be decisive. The plaintiff does not need to prove the AI was wrong, only that the institution cannot show it was right. Nothing in the regulatory retreat changes this.

**The board.** After a significant AI-related loss, the board will investigate. Without the decision record it cannot establish what went wrong, who is accountable or what to fix, and the technology leader who did not maintain the record is accountable for that failure.

**The acquirer.** Diligence in regulated financial services and manufacturing now routinely reviews AI systems, including the decision record architecture, replay capability and samples of historical records. Every decision made without a complete record is an unquantifiable liability to an acquirer, and unquantifiable liabilities become price reductions or conditions at the institution's most important transaction.

---

## Most Institutions Are Not Ready, for Four Reasons

**Logging is not replay.** Production logs typically capture the final output, a user identifier, a timestamp and perhaps a request ID. They rarely capture the complete input, the exact model, the parameters or the raw output.

**Model versioning is not practiced.** Providers update models without changing their names, fine-tuned models are retrained on development timelines, and routing layers send requests to whichever model is available. Without an explicit record of which model answered each request, the model identity of any historical decision cannot be established.

**The context window is ephemeral.** Retrieval-augmented systems build context at inference time from stores that change constantly. Unless the retrieved material is captured at the moment of inference, the input state cannot be reconstructed later.

**Agents act under borrowed identities.** Most enterprise agents run on a developer's credentials, a shared service token or a long-lived pilot key. Their actions are logged under that identity, and the question of who authorized them has no reliable answer.

---

## The Architecture Has Five Layers

Replay is an architectural decision made before deployment. Retrofitting it into a production system costs far more than building it in. The architecture has five layers.

**The decision record layer.** Every inference, or every agent trajectory, produces a structured record holding all the components above. It is written to an append-only store at the time of the decision, before downstream processing, with a hash of the full record stored alongside it so that later alteration is detectable. The inference infrastructure produces it as a first-class output, not the application layer and not a log pipeline.

**The model registry.** Every model version deployed to production is registered at deployment with its full provenance: base model, fine-tuning data, training configuration, evaluation results and deployment authorization. Every decision record references the registry entry for the model that answered. No model reaches production without an entry.

**The context capture layer.** For retrieval-augmented systems, the retrieval query, configuration and every retrieved document version are captured with the decision record, at the retrieval layer, where completeness can be guaranteed.

**The identity and authority layer.** Every agent acts under a platform-issued identity scoped to what it may do. Every consequential action is checked against a grant the platform can verify before it runs, and the agent, the authorizing human and the grant are written into the decision record. This layer is new in version 2.0.

**The verification and durability layer.** A replay capability that is never exercised decays without anyone noticing. A sample of historical records is reconstructed on a fixed cadence, monthly at minimum for the most consequential systems, against a defined acceptance test: a reviewer with no prior knowledge of the decision must be able to reconstruct the input, identify the model, confirm the parameters and the authority, and follow the output chain using only the preserved record and the registry. If any component cannot be reconstructed, the drill fails, and the result feeds model risk reporting. The same layer runs restore drills on archived model artifacts and checks every cited regulation against current guidance.

---

## Six Properties Keep a Control Working After Launch

Version 1.0 described what to build. It said little about what keeps a control working eighteen months after launch, which is where most governance programs actually fail. Building the tools in this portfolio exposed six properties that decide durability, and none of them appear on an architecture diagram.

**False positives are tolerated deliberately.** A gating control that fires on noise teaches engineers to bypass it. A missed finding is a gap in coverage. A false positive erodes the control's authority, which is worse. Gating should be conservative, and opt-in where evidence is thin.

**Scope comes before obligation.** A control that applies every requirement to every system will be ignored by teams it clearly does not apply to, and they will carry that conclusion into the next assessment. A governance function that can say "this does not apply to you" keeps the credibility it needs for the findings that do apply.

**Urgency belongs to the obligation.** If every gap is immediate, nothing is. Sequencing that a team can execute without burning out in the first month is part of the control.

**Failure is loud.** A fallback says it is a fallback, an empty source is named, and a degraded run reports itself. This portfolio's regulatory tracker published confident digests for seven months while its model was unavailable every night, its keyword filter matched ordinary words and one of its fallback sentences cited rescinded guidance. Every component reported success.

**No single dependency is load-bearing.** Models, feeds and providers disappear without notice. Every free model named in this portfolio's code ended up with no provider serving it. Route across alternatives, record what answered and alert when the route fails.

**Controls measure properties, not artifacts.** A check that a license file exists passed forty-four repositories that contained no license. A check that a digest was published says nothing about whether its content is current. For every control, ask what it would accept that it should reject.

The field notes behind each property are in [FIELD-NOTES.md](./FIELD-NOTES.md), and each correction is documented as an architecture decision record in the relevant tool.

---

## Ownership Is Split Deliberately

The governance function owns the decision record standard: retention, access control, integrity requirements and the production standard for examination. Engineering builds the infrastructure that meets it. Neither can do this alone. Governance without engineering produces a standard nobody can implement, and engineering without governance produces logs that do not meet it.

The model registry is jointly owned. Governance defines what must be registered and what counts as deployment authorization. Engineering runs the registry and enforces that nothing reaches production without an entry. Disputes about what counts as a material change requiring a new entry, such as a fine-tuning run, a prompt change or a new route in the model router, go to the Chief Risk Officer.

The identity and authority layer is owned by the platform team, with policy set by security and risk. Governance defines which actions are consequential and what grant each requires. Engineering issues identities and enforces grants.

The replay drill is owned by governance and run with engineering support. Governance selects the sample, attempts the reconstruction and documents the result, and owns the finding if it fails, which gives governance a direct interest in the architecture being right before the drill.

---

## The Formal Rules Are Lighter and Later, and the Practical Demand Is Unchanged

The regulatory direction has changed since May, and the case for replay has strengthened.

**US banking supervision.** SR 26-2 / OCC Bulletin 2026-13 replaced SR 11-7 in April. It narrows the definition of a model, takes a principles-based and risk-based approach, and places generative and agentic AI models outside its scope pending a request for information. For those systems, the supervisory expectation is now that institutions govern them under their own risk management until guidance arrives. The institution's own standard is what will be examined.

**Consumer credit.** The CFPB withdrew its circulars on adverse action for complex algorithms in May 2025. The requirement itself did not change: ECOA and Regulation B still require creditors to give specific principal reasons for an adverse action, which requires a record of what the system considered. That is a limited replay requirement, and it is enforceable today.

**The European Union.** The Digital Omnibus on AI, in force since July 2026, moved high-risk obligations to December 2, 2027 for stand-alone systems, including credit decisioning, and to August 2, 2028 for systems embedded in regulated products. The obligations themselves, including automatic logging sufficient for post-market monitoring and incident investigation, remain.

**US states.** Colorado replaced its 2024 AI Act with a narrower law on automated decision-making technology, effective January 1, 2027, and other states continue to revise their approaches.

**The structure for an institution's own standard.** Where specific guidance is silent, the NIST AI Risk Management Framework and its generative AI profile (NIST AI 600-1) give the most widely used structure for governing these systems, and an institution that maps its decision record, registry and identity controls to them will have a defensible answer to the question of what standard it applied. Concentration risk belongs in that standard too: when a provider retires a model, every decision that model made still has to be defensible, so contracts should address version retention and exit, as [UNSOLVED.md](./UNSOLVED.md) describes.

Read together, the formal requirements for agentic AI are lighter and later than they looked in May. The practical requirements are unchanged, because litigation, board oversight and acquisition diligence never depended on the guidance. Institutions will be asked to show what their systems did and who allowed it, under standards they set themselves. The ones with complete, verified records will have something to show, and they will be well placed to shape the guidance that follows the request for information.

---

## Five Steps Make Replay Real Before the First Examination

**Triage by consequence.** Any system whose output could reach an examiner, a court, a board investigation or an acquirer needs the full architecture. Purely advisory systems can start with enhanced logging, on a defined timeline to full coverage. Systems that look advisory today often inform a consequential decision tomorrow.

**Start with the model registry.** It is the cheapest high-impact control available: typically two to four weeks of focused engineering for a basic version. Register every production model now with the best available provenance, require an entry for every future deployment, and record the answering model on every routed request.

**Give agents identities.** Before an agent takes a consequential action in production, it needs its own platform-issued identity, a named owner and a verified grant for that action. Retire shared tokens used by automation.

**Build the decision record layer for the highest-consequence systems.** Typically four to eight weeks of engineering per system, with storage costs in the tens of thousands of dollars a year for a high-volume system. Present it to the board as insurance with a known premium against a liability with an unknown and potentially very large cost.

**Run a replay drill before the first examination, and then on a schedule.** Select ten historical decisions from the most consequential system, attempt full reconstruction from the preserved record alone, and treat every gap as a remediation item. Repeat monthly. The worst time to discover that replay is incomplete is during an examination.

---

## Changes in Version 2.0

- Added the second question, who allowed it to happen, and the requirement that consequential agent actions bind verifiable authority in the decision record.
- Defined replay as reconstruction, not bit-identical reproduction, and named the agent trajectory as the unit of record.
- Required the decision record to capture the model that actually answered when requests are routed.
- Added the identity and authority layer, and expanded replay verification into a verification and durability layer.
- Added the Control Durability section, drawn from the field notes and from failures found and fixed in this portfolio.
- Rewrote the regulator's role and the regulatory section for SR 26-2 / OCC Bulletin 2026-13, the withdrawal of CFPB adverse action guidance, ECOA and Regulation B, the EU Digital Omnibus dates and Colorado's replacement law.
- Removed the claim that SR 11-7 already required decision record retention for AI systems.
- Named the NIST AI Risk Management Framework and NIST AI 600-1 as the reference structure for an institution's own standard, and added provider concentration risk with version retention and exit terms.

---

*Brian Pelow is an engineering leader specializing in platform engineering, agentic systems and regulated industry transformation. This framework reflects his personal views developed through work in financial services and manufacturing. It is not legal advice. All referenced portfolio work is available at github.com/brianpelow.*
