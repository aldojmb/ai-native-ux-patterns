# AI-Native UX Patterns

**A product design framework for AI experiences — built from production, not from theory.**

> *Most AI products are designed like software with a chatbot bolted on. AI-native design starts from different assumptions entirely.*

---

## The Premise

Traditional UX design was built for deterministic software. The user clicks a button. The system executes a function. The output is predictable. The designer's job is to make that sequence clear, efficient, and pleasant.

AI products break every one of those assumptions.

The output is probabilistic. The interface is often conversational. The system infers intent rather than executing commands. The same input from two different users — or the same user on two different days — can produce meaningfully different outputs. And failure is not an exceptional state. It is a regular, expected part of how the system operates.

Designing for that reality requires a different set of patterns. Not modifications to traditional UX. A different foundation.

This repository documents three core patterns for AI-native product design, developed from direct experience building and shipping consumer-facing AI products at scale — including a transactional banking assistant serving 20M+ users. Each pattern includes a case study from production, a design principle, and the specific mandates that follow from it.

---

## What Makes UX "AI-Native"

The distinction is not about aesthetics or interaction modality. It is about the assumptions that underlie design decisions.

| | Traditional UX | AI-Native UX |
|---|---|---|
| **Output** | Deterministic | Probabilistic |
| **Interface** | State-driven (screens, buttons) | Context-driven (conversation, inference) |
| **User input** | Commands | Intentions |
| **Error** | Exceptional state | Expected, designable state |
| **Personalization** | Rule-based | Model-driven |
| **Mental model** | User learns the system | System learns the user |

AI-native UX design starts from the right column. It does not adapt traditional patterns to fit — it builds from the assumptions that AI products actually operate under.

---

## The Three Patterns

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI-NATIVE UX PATTERNS                         │
├─────────────────────────────────────────────────────────────────┤
│  Pattern 1 — Intent-First Design                                 │
│  Design for what users mean, not what they say                   │
├─────────────────────────────────────────────────────────────────┤
│  Pattern 2 — Stateful Conversation Design                        │
│  The state lives in the context, not the screen                  │
├─────────────────────────────────────────────────────────────────┤
│  Pattern 3 — Failure-as-Feature Design                           │
│  Model failure is a designable state, not an exception           │
└─────────────────────────────────────────────────────────────────┘
```

![AI-Native UX Patterns](ai-native-ux-patterns.png)

---

## Pattern 1 — Intent-First Design

### The Traditional UX Assumption

In software design, the user's goal is expressed through actions: clicks, form submissions, navigation choices. The designer's job is to make those actions clear and efficient. The system executes exactly what the user did — no more, no less.

Intent is implicit. Action is what the system responds to.

### Why AI Changes This

An AI product does not respond to actions. It responds to language — and language is inherently ambiguous. "Send money to my brother" is not a command. It is an intent expressed in natural language, and the system must infer what the user actually needs: which brother, how much, from which account, through which channel.

The gap between what users say and what they mean is not a UX problem to be solved by better copy or clearer buttons. It is the central design challenge of AI products.

### The Design Principle

**Design for the intent behind the utterance, not the utterance itself. Build the resolution of ambiguity into the experience — as a feature, not a fallback.**

When a user's intent is ambiguous, the worst response is to fail silently or return an error. The best response is to surface the ambiguity and resolve it through dialogue — in a way that feels like the system is trying to understand, not interrogating.

### Case Study — Maya, Banorte's Banking Assistant

Maya processes millions of conversational interactions monthly across a 20M+ user base. The most frequent source of friction in early production was not technical failure — it was intent mismatch: the system understood the words but not the goal.

**The problem we observed:**

Users asking "¿cuánto tengo?" ("how much do I have?") were receiving their checking account balance — the technically correct answer to a literal reading of the question. But behavioral data showed that 60%+ of users who asked this question then immediately asked follow-up questions about savings, investments, or credit limits. The literal intent ("what is my checking balance") was masking the actual intent ("give me a picture of where I stand financially").

**What we changed:**

We redesigned the intent resolution layer around three questions the system asks before formulating a response:
1. What did the user literally ask?
2. What are the most likely actual goals behind this utterance, given context?
3. What is the minimum additional information needed to serve the most likely goal?

For "¿cuánto tengo?", the system now returns a consolidated financial summary with the checking balance prominently featured — and offers drill-down by account type in a single follow-up action. No interrogation. No clarifying questions. The system resolves toward the most probable intent and makes it easy to correct.

**The result:** 43% reduction in multi-turn clarification sequences for balance-related intents. Users got what they actually needed, faster.

### Design Mandates

**Map intent space before designing the interface.** For every major use case, document the range of utterances that express similar intents, the most common actual goals behind those utterances, and the contextual signals that help distinguish between them. This is the foundation of intent-first design.

**Make ambiguity resolution feel like understanding, not interrogation.** When the system needs more information to resolve intent, the interaction should feel like a helpful assistant narrowing in on what you need — not a form requiring you to fill in missing fields.

**Measure intent match, not just task completion.** Task completion tells you whether the system executed correctly. Intent match tells you whether it served what the user actually needed. These are different metrics, and both matter.

---

## Pattern 2 — Stateful Conversation Design

### The Traditional UX Assumption

In software design, state is visible. The user can see which page they are on, which options are selected, which step of a process they have completed. The interface is the state. Navigation resets or advances it explicitly.

Designing for state means designing screens and transitions.

### Why AI Changes This

In a conversational AI product, state lives in the context — in the history of the conversation, in what the user has said and what the system has understood. There is no visual representation of state. The user cannot see it. The system must manage it, and the design must account for what happens when it degrades.

Context has limits. Long conversations drift. Users return after days and expect continuity that the system may not have. The design challenge is not how to represent state visually — it is how to manage context gracefully across time, sessions, and degradation.

### The Design Principle

**Design for context as the primary interface layer. Explicitly account for context accumulation, context limits, and context loss — in every major flow.**

### Case Study — Maya, Banorte's Banking Assistant

Banking conversations are inherently stateful. A user who starts a session asking about their credit card limit, then asks about a recent charge, then asks about dispute options, is building a context that should inform every response. Designing without accounting for that context produces responses that feel impersonal and force users to repeat themselves — which in banking, where trust is paramount, reads as incompetence.

**The problem we observed:**

Users who completed multi-step processes — setting up a recurring transfer, for example — and returned in a new session expected the system to have continuity. "Is my transfer set up?" should not require the user to re-explain what transfer they mean. The system either has the context from the prior session or it does not — and if it does not, the interaction that follows is fundamentally broken.

**What we changed:**

We designed explicit **context anchoring** into Maya's session architecture:

- **Within-session continuity:** The system maintains and references a session summary that it updates as the conversation progresses. Long sessions trigger a proactive check-in: "Just to make sure I have this right — you're asking about your [product] ending in [last 4]. Is that correct?"
- **Cross-session continuity:** For completed transactions and active products, the system retrieves state from the core banking system — not from conversation history. This separates what needs to be remembered (account state) from what can be regenerated (conversation context).
- **Context expiration:** For in-progress flows (a transfer that was started but not completed), the system explicitly acknowledges the gap: "Last time we were setting up a transfer to [name]. Would you like to continue that, or start something new?" — rather than pretending the prior session did not exist or forcing the user to start over without acknowledgment.

**The result:** 28% reduction in session abandonment during multi-step flows. Significant reduction in "as I said before" type user inputs — a behavioral signal that the system was forcing users to repeat context they had already established.

### Design Mandates

**Design the context model before the conversation flows.** Define what information lives in the context, what has a time limit, what persists across sessions, and what degrades. Without this model, context management is improvised — and users pay the cost.

**Make context transitions explicit, not invisible.** When the system's context resets or is uncertain, acknowledge it. Users would rather be told "I want to make sure I understand your situation" than receive a response that ignores context they believed was established.

**Design proactive context verification for high-stakes flows.** In any flow where acting on incorrect context has significant consequences — financial transactions, personal data changes — build in explicit confirmation of the system's understanding before taking action.

---

## Pattern 3 — Failure-as-Feature Design

### The Traditional UX Assumption

In software design, failure is exceptional. Error states are designed as edge cases — important to handle well, but not central to the experience. A well-designed product minimizes errors through validation, constraints, and clear affordances.

Error design is about graceful handling of exceptional situations.

### Why AI Changes This

AI models fail regularly, predictably, and in ways that are often invisible to users. They hallucinate. They lose context. They misunderstand intent. They produce outputs that are coherent but wrong. These are not exceptional states — they are built into how the technology operates.

Treating AI failure as an exceptional UX state means most AI products have no real failure design. The model fails and the interface looks exactly the same as when it succeeds. The user cannot tell the difference. They make decisions based on wrong information and later discover the error — if they discover it at all.

AI-native design treats failure as a regular, expected, designable state. Not a problem to minimize through better engineering. A UX surface to design deliberately.

### The Design Principle

**Map your product's failure modes before designing the success path. Every failure mode has a corresponding UX state. Ship them as deliberately as the optimal experience.**

### Case Study — Maya, Banorte's Banking Assistant

Banking is a domain where model failure carries real consequences. A user who receives incorrect information about their account balance, a transaction limit, or a regulatory requirement can make decisions that affect their finances, their credit, or their legal standing. Failure design is not a UX nicety in this context — it is a product responsibility.

**The failure modes we designed for:**

**Confidence degradation:** Maya operates with an explicit confidence tier system. When the model's confidence in a response drops below a threshold — because the query is outside well-covered training territory, because the question is ambiguous, or because the required data is unavailable — the response changes in three ways simultaneously:
1. The language shifts from assertion to hedging: "Based on what I can see in your account..." rather than "Your limit is..."
2. A verification affordance appears: a single-tap option to speak with a human specialist
3. The system logs the low-confidence interaction for review — not for the user, but for the product team

**Scope violation:** Maya has hard scope limits — questions outside those limits do not receive attempted answers. They receive routing: "That's something our [specialist team] handles directly. Here's how to reach them." The routing message includes the specific reason the question is outside scope and the specific resource that can help — not a generic "I can't help with that."

**Factual uncertainty on time-sensitive information:** Regulatory information, fee structures, and product terms change. When Maya is asked about information that may be outdated, it flags the temporal limitation and provides the authoritative source — the Banorte website, the specific document, the customer service line — rather than presenting potentially stale information as current.

**Recovery after error:** When a user points out that Maya got something wrong, the response follows a specific structure: direct acknowledgment ("You're right, that was incorrect"), the corrected information, and a brief explanation of why the error occurred when possible. No hedging. No "I apologize for any confusion." Direct acknowledgment and immediate correction.

**The result:** User trust scores — measured through post-session surveys — showed that sessions with visible failure design (confidence indicators, scope routing, error acknowledgment) scored higher on trust than sessions where everything went smoothly but no failure signals appeared. Users trusted the system more when it was honest about its limits than when it projected false confidence.

### Design Mandates

**Build a failure mode inventory before launch.** For every major use case, document: what are the ways this can go wrong? What does wrong look like from the user's perspective? What should the system say and do in each case? This inventory is as important as the happy path specification.

**Design failure states that maintain agency.** When the system cannot help, the user must have a clear next step — a human to contact, a resource to check, a way to complete their goal outside the AI system. Failure states that leave users without a path forward are not UX failures — they are product failures.

**Measure failure quality, not just failure rate.** Reducing failures is an engineering goal. Designing failures well is a product goal. Track how users respond to failure states — do they abandon, do they use the offered alternatives, do they return? That behavioral data tells you whether your failure design is working.

---

## How These Patterns Relate

The three patterns are not independent — they reinforce each other.

Intent-first design reduces the frequency of failures by catching ambiguity before the system acts on incorrect assumptions. Stateful conversation design reduces failures caused by context loss. Failure-as-feature design makes the failures that remain survivable — and in some cases, trust-building.

Together, they describe a product where the AI's probabilistic nature is not hidden from users but designed into the experience at every level. The product is honest about what it knows, what it is inferring, and what it does not know. That honesty, consistently applied, is what earns durable trust.

---

## Relationship to Other Frameworks

This framework sits alongside two related repos in a connected body of work:

- [**Designing for Model Uncertainty**](https://github.com/aldojmb/designing-for-model-uncertainty) — five patterns for communicating uncertainty to users. Where that framework focuses on how to signal what the model does not know, this one focuses on the underlying UX architecture that makes AI products honest by design.
- [**The Delegation Ladder**](https://github.com/aldojmb/delegation-ladder) — a framework for designing AI agents that earn trust progressively. AI-native UX patterns are the design foundation that makes climbing the Delegation Ladder possible.

---

## Origin

These patterns were developed from direct experience designing and shipping Maya — Banorte's multichannel AI banking assistant, serving **20M+ active users** and processing **28K+ secure transactions monthly** — in a regulated environment where UX decisions carry compliance, trust, and financial consequence.

They are not theoretical. They were discovered through production, refined through behavioral data, and validated through user trust metrics over years of operation.

---

## Author

**Aldo J. Macías** — Principal AI Product Leader

- LinkedIn: [linkedin.com/in/aldojmacias](https://linkedin.com/in/aldojmacias)
- Portfolio: [aldojm.com](https://aldojm.com)
- GitHub: [github.com/aldojmb](https://github.com/aldojmb)

---

## Citation

```
Macías, Aldo J. (2025). AI-Native UX Patterns: A product design framework
for AI experiences — built from production, not from theory.
https://github.com/aldojmb/ai-native-ux-patterns
```

---

## License

[MIT](LICENSE) — use freely, attribution appreciated.
