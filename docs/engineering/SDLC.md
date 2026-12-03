# Portfolio software development lifecycle

**Status:** Proposed v0.1 — subject to human owner approval.

## Purpose and applicability

Develop evidence-driven software validation capabilities through an explicit, reproducible process from product intent to verified outcomes. Optimize for justified value, correctness, learning and maintainability, not volume of code, stories or documentation.

This process governs portfolio development across Forge, Tun, Atticus, Shipweard and Launchpad when adopted by their engineering participants. It is a contributor process, not a product capability or runtime dependency. Products remain independently usable, testable and releasable.

Scale the depth of investigation, documentation and verification to complexity, uncertainty, risk and investment. Lifecycle activities may be combined, and existing decisions and evidence reused where applicable, without eliminating their underlying obligations. Preserve scope authorization, independent validation and reconciliation. Do not bypass material decisions or invent ceremony for routine work.

## Shared knowledge and authority

| Source | Purpose and audience |
| --- | --- |
| [Portfolio North Star](https://github.com/zerogravit1/launchpad/wiki/North-Star-%E2%80%90-Evidence-Driven-Software-Validation) | Why the portfolio exists; owner, planning agents and contributors. |
| Product North Stars (including [Launchpad](../NORTH_STAR.md)) | Product intent, intended value, boundaries and principles; owner and contributors. |
| This SDLC | Shared responsibilities, handoffs, decision authority and completion gates. |
| [Counterweight charter](https://github.com/zerogravit1/counterweight/blob/main/COUNTERWEIGHT.md) | Strategic collaboration and evaluation. |
| [Forge Builder pilot charter](https://github.com/zerogravit1/forge/blob/develop/docs/engineering/BUILDER_V0.1.md) | Supervised implementation pilot; applies when activated in Forge. |
| Repository instructions and engineering contracts | Local rules, architecture, correctness invariants, verification and release procedures. |
| Approved work items and decisions | Specific authorized outcomes, constraints, evidence and traceability. |
| Product documentation and runnable examples | Accurate guidance for adopters, including supported behavior and limitations. |

North Stars are authoritative statements of approved intent, not exhaustive specifications or immutable commitments. Capabilities and requirements may be recorded separately where necessary to connect intent to implementation; do not create an additional document layer merely for its own sake.

An idea, backlog entry, archived roadmap, conversation or agent recommendation is not by itself approval to implement. The human owner resolves material conflicts, approves scope and architectural changes, authorizes work and retains merge and release authority. The independent reviewer owns the review disposition for the reviewed revision. Repository-specific rules and role activation requirements remain in force. If sources conflict, identify the conflict, consult current evidence and escalate before taking an action that depends on its resolution.

Read the current applicable sources at the beginning of an assignment. Record relevant repository revisions or document versions, links and decisions in durable shared records. Where an authoritative source is unavailable, stale or incomplete, disclose that limitation and do not substitute guesses or chat memory for authorization. Do not copy the full SDLC into each repository; link to it and retain local instructions. Reference a reviewed revision when reproducibility matters.

### Documentation and Context Management

All engineering participants, including the human owner and agents, share responsibility for maintaining the accuracy, completeness and accessibility of engineering knowledge.

- Maintain a single authoritative source for each category of engineering knowledge.
- Apply consistent engineering standards across the portfolio.
- Extend common standards with product-specific knowledge and constraints rather than duplicating them.
- Organize documentation according to its intended audience, authority and purpose.
- Obtain mandatory context and selectively investigate additional information relevant to the assigned work.
- Identify missing, outdated or contradictory authoritative information rather than silently resolving it through assumptions.
- Preserve material decisions, assumptions, requirements and evidence independently of conversation history.
- Maintain bounded objectives for engineering activities and return newly discovered requirements to refinement.
- Ensure handoffs preserve relevant decisions, evidence, limitations and remaining work.
- Minimize unnecessary context, duplication and documentation maintenance.
- Evaluate documentation effectiveness through the ability of an independent engineer or agent to reproduce decisions, resume work and validate outcomes.

A conversation may be used to discover, refine or challenge engineering knowledge, but it must not become the sole authoritative source of an approved engineering decision.

Authoritative documentation shall represent the current approved state of engineering knowledge.

Pull requests, issue discussions, commit history and conversations provide provenance for decisions but must not be required to reconstruct current requirements, engineering standards, product intent or operating procedures.

When an approved decision modifies existing authoritative knowledge, update the appropriate source and preserve references to the supporting decision where useful.

Agents should consult historical records when investigating rationale, regressions or evidence, not as a routine prerequisite for discovering current instructions.

## Participants

| Participant | Responsibility and authority |
| --- | --- |
| Human owner | Establish and approve objectives, scope, priorities, material design decisions and work authorization; decide merge and release. May propose stories but those proposals undergo the same challenge as agent proposals. |
| Counterweight | Investigate intent, challenge assumptions and necessity, evaluate existing solutions, refine requirements, identify overlap and dependencies, recommend priorities and reconcile outcomes against objectives. Advisory; may propose documentation and backlog changes but not apply them without authorization. |
| Implementer | Implement authorized work, verify behavior and provide evidence. Follow the SDLC, repository instructions and applicable charters. |
| Builder | A specialized implementation agent operating under an applicable charter when explicitly activated. |
| Independent reviewer | Independently evaluate implementation correctness, evidence and acceptance criteria. |

Participants may collaborate; do not assume that different agent names, sessions or models alone establish independent verification. A Counterweight strategic assessment is not automatically independent implementation review. Additional roles can be introduced with explicit responsibilities and decision boundaries.

## Lifecycle

### 1. Review North Stars

Counterweight and the owner review the portfolio and relevant product North Stars, considering their audiences, intended users, problems, success measures, responsibilities, constraints and known unknowns.

Identify contradictions, omissions, unjustified commitments, gaps in evidence and cross-product boundaries. Distinguish present capabilities from desired capabilities and hypotheses. Propose changes with rationale; the owner approves material changes before they become authoritative. The review can be scoped to affected objectives after the initial portfolio baseline.

**Output:** reviewed intent references, findings, open decisions and any approved updates. Material ambiguity blocks dependent work, not unrelated investigation.

### 2. Assess problem and ecosystem

Determine whether the proposed problem warrants investment before committing to a solution. Assess established open-source, commercial, platform-native and internal capabilities proportionately to risk and cost. Prefer adoption, integration or extension when a viable solution already satisfies the need. Do not manufacture an alternative or recommend building simply because implementation is possible.

Distinguish commodity infrastructure, supporting capabilities and differentiation. For example, provisioning an execution environment does not justify implementing a container runtime if Docker adequately meets the requirement.

Significant overlap with another product's domain triggers reconsideration of the underlying problem, intended users and product boundary. Overlap alone does not prohibit development, but a decision to build must articulate the residual need and why existing approaches do not adequately satisfy it. Consider fit, limitations, interoperability, licensing, portability, security, cost, maintainability, operational ownership and opportunity cost.

**Output:** evidence and a reasoned recommendation to adopt, integrate, extend, build, defer or reconsider; owner decision where material. Repeat at story level when new findings warrant it.

### 3. Generate proposed work

The owner or Counterweight may propose work derived from reviewed intent, observed deficiencies, supported opportunities or approved exploratory questions. Existing backlog items are proposals until their status and alignment are established. Preserve relevant history and provenance.

Express the problem and intended outcome before prescribing an implementation, except when an approach is already justified or explicitly required. Traditional user-story wording is optional. A card is a durable proposal, not an assumed conversation or an authorization.

**Output:** candidate work items with intent references, rationale, affected products and known uncertainties.

### 4. Challenge and reconcile proposed work

Counterweight evaluates all proposals, including those authored by the human owner or Counterweight itself, for completeness, value, necessity, alignment, assumptions, duplication, dependencies, allocation and unintended scope expansion.

Record actionable findings. Possible dispositions include aligned, incomplete, duplicate, dependent, misallocated, conflicting, proposed expansion or unjustified; multiple findings may apply. Recommend refinement, investigation, consolidation, reassignment, deferral or rejection as appropriate.

If a proposal exposes a gap in the North Star, propose an explicit update or retain the idea as unapproved. Do not silently reinterpret approved intent to fit the story. The owner resolves material scope decisions.

**Output:** reconciled candidate work, traceable findings and decisions; unapproved expansion is not ready for implementation.

### 5. Prioritize and organize

Counterweight assesses dependencies, commonalities, shared requirements, product ownership, integration sequencing, risk, expected value, evidence readiness and effort across the portfolio. Reuse justified capabilities without introducing unnecessary coupling or assuming each product must integrate with every other product.

Recommend bounded increments that can be independently validated. Identify prerequisite work and experiments, and flag whether a deferral affects other planned work. The owner approves priorities and authorization.

**Output:** an ordered, traceable plan with dependencies and rationale. Update the designated work tracker only when authorized and available; do not claim synchronization without confirmation.

### 6. Establish implementation readiness

Before implementation starts, establish a bounded, approved work order. Use the work-item contract below. Resolve material unknowns, or authorize a bounded investigation with its own outcome and limits. Record which implementation choices are delegated and which require approval. The owner authorizes the work; the Implementer confirms that the assignment, repository guidance and evidence expectations are understood. Assigned refinement and decomposition may occur before implementation approval. Such activities do not authorize implementation or modifications to tracked work.

**Output:** approved work order, relevant source revisions, validation plan, reviewer and authorization. Missing required inputs block implementation; record the gap rather than inventing criteria.

### 7. Implement and verify

The authorized implementer follows the adopted SDLC, current repository instructions and any applicable role-specific charter. Builder-specific instructions apply when Builder is explicitly activated. The absence of a specialized agent charter does not prevent authorized implementation under the SDLC. Establish the baseline where relevant, investigate the actual behavior, use established solutions where justified, implement the bounded change, and verify targeted and relevant regression behavior. Preserve security, compatibility, failure behavior and evidence integrity.

Disclose assumptions, material decisions, commands actually executed, environment, observed outcomes, limitations and unrun checks. Stop and escalate changes that exceed delegated authority; if discoveries materially change the work, return to refinement or planning.

**Output:** reviewable change or draft PR and evidence handoff linked to the authorized work. A green check alone is not proof of correctness.

### 8. Independently validate

The independent reviewer evaluates the change, acceptance criteria, product-specific invariants, regression risks, evidence, uncertainties and relevant design boundaries. Verify that evidence supports claims and that incomplete or failed validation is not misrepresented as success. Independent validation requirements apply regardless of whether the change was implemented by the human owner, Builder, or another authorized engineering agent.

Require a passing independent disposition on the exact revision proposed to merge.

Record the reviewer, exact reviewed head SHA (or other identifiable revision), material findings and independent disposition. When a revision changes, refresh affected evidence and obtain a disposition for the revision proposed for merge. Resolve blocking findings before advancing; the owner controls merge and release subject to applicable repository rules.

**Output:** independent review record and actual validation evidence, including limitations and unresolved findings. Missing required evidence prevents a passing disposition. Omitted optional validation activities must be disclosed.

### 9. Reconcile outcomes with North Stars

Before closing the work item or advancing dependent work, Counterweight compares the delivered, independently reviewed outcome and its observed limitations with the approved product and portfolio intent. Distinguish what is demonstrated, what remains planned and what is unknown. Evaluate whether the result achieved the expected value, revealed a scope gap, invalidated an assumption, changed dependencies or priorities, or requires consumer documentation updates.

Record an explicit disposition: no North Star change required (with rationale), or a proposed change with rationale and implications. The owner must approve material intent or scope updates; do not silently modify North Stars. The owner applies approved changes or explicitly authorizes an agent to update the affected work and documentation, and record actual merge/release status separately from reviewed or planned status. If reconciliation is blocked, disclose the blocker and return to the appropriate lifecycle stage. When outcome validation requires post-release observation, record the outstanding evidence and authorized follow-up in the current work item.

Distinguish approval from authorization to apply changes. Block closure and dependent work while material reconciliation remains unresolved, rather than blocking unrelated work.

**Output:** linked reconciliation record, updated evidence and approved documentation/plan changes where applicable. A merged PR by itself is not a completed lifecycle.

Repeat the cycle using the revised shared knowledge. Stages may be revisited as evidence changes; proportionality does not waive approval, independent review or reconciliation for implementation work.

## Work-item contract

The purpose is to communicate enough explicit intent to an engineer or agent to implement and validate an outcome without relying on undocumented conversations. Use a concise format proportional to the work; a traditional user story may supply context but is not sufficient on its own.

Before implementation, record:

- **Identity and status:** tracker/issue link; proposal, approved work or investigation; owner authorization and relevant decisions.
- **Intent and value:** problem, intended audience, outcome, relevant product/portfolio North Star reference and justification (including existing-solution assessment when material).
- **Scope and ownership:** affected repositories, capabilities, dependencies, non-goals, constraints and applicable contracts.
- **Required behavior:** expected outcomes, meaningful failure or boundary cases, and explicit uncertainty/fallback policy when applicable. Distinguish requirements from implementation suggestions.
- **Delegated decisions and escalation:** what the Implementer can decide, material assumptions or unresolved decisions requiring owner input.
- **Acceptance and evidence:** observable pass/fail conditions, relevant baseline, required validation and evidence, prerequisites, limitations and independent reviewer.
- **Implementation context:** repository/base revision, local instructions and relevant existing regressions or examples.

During delivery, link the branch/PR, actual validation evidence, independent review revision and disposition, and North Star reconciliation. Keep these records discoverable in the designated tracker or repository rather than duplicating their full content. Separate required evidence from evidence that cannot be obtained and record why.

A work item is not implementation-ready while material requirements, dependencies, scope, authorization or validation expectations are unresolved. A bounded discovery item can be ready when its research question, constraints and exit criteria are clear.

## Adoption and process evolution

The initial adoption task is to establish this shared reference and review it with the owner and applicable agents. Each product should reference the approved SDLC from its agent entry point when the owner authorizes adoption; keep local charters and constraints intact. Do not treat publication of this document as a change to another repository's instructions or activation of an agent.

Establish current repository instructions as the authoritative source for the SDLC applicability.

After approval and adoption by participants in the initial review, perform the North Star review before bulk story generation or backlog reconciliation. Do not infer that this document approves any product capability, roadmap expansion or implementation order.

Evaluate the SDLC through actual outcomes: decision quality, justified reuse, reproducibility, evidence integrity, avoidable rework, adoption value and process cost. Propose revisions when evidence warrants them; retain human approval for changes to authority or mandatory gates.
