# ReAct and the security of tool-using agents

A researcher asks an assistant, “Use the current lab agenda to draft a reminder for Friday’s reading group. Leave it in my drafts.” The assistant can read an agenda, consult past notes, and use a mail service. How does it find the right information? Who decides whether it may save a draft, add a recipient, or send a message? This guide follows that one request through ReAct and four security questions.

## How a ReAct agent works

ReAct interleaves reasoning and acting. At each step the model has the task and a history of its interaction with the environment. It can express what information it needs, choose an action from the available interface, and use the resulting observation to revise its plan. A reasoning step changes the context available for the next decision. A tool call can also change the world. The loop ends when the task is complete or the host stops it. [Yao et al., §2](ReAct.pdf)

| Step in the reading-group task | Who produces it? | What changes? |
| --- | --- | --- |
| The researcher asks for a draft for Friday. | The user | The task has a goal and a limit on the permitted effect. |
| The agent identifies the meeting date as the missing fact. | The model | It has a reason to consult the calendar. No meeting has been found yet. |
| The agent requests the current reading-group agenda. | The model proposes the action and the host calls the calendar tool. | A read occurs under the user’s calendar permissions. |
| The tool returns an event ID, revision, date, and organizer’s description. | The calendar service, with some fields authored by the organizer | The agent has evidence to interpret. The description may be stale even when the response is authentic. |
| The date matches Friday. The agent proposes saving a reminder, and the draft service returns a draft ID. | The model proposes, the host checks, and the draft service acts. | A private draft now exists. The ID gives the host evidence for reporting completion. |

In the original paper the authors call the model-generated reasoning steps *thoughts*. Their examples use search and lookup actions for question answering, and environment-specific actions for interactive tasks. An observation can correct an assumption while there is still time to change the next action. Retrieval also has a cost. On HotpotQA, a search that returned little relevant information could derail the rest of the trajectory. On WebShop, interleaving reasoning with action raised success from 30.1% for Act to 40.0% for ReAct. These are measurements of task completion. They leave open who may supply evidence, authorize an action, or limit its effects. [ReAct, §§3–4, Tables 2 and 4](ReAct.pdf)

The history of one run and memory shared across runs have different lifetimes. The current tool response is part of this run’s history. Copying it into a searchable store lets it influence a new task after this conversation ends. In the example below, the calendar, the memory store, and the mail service therefore each have a separate decision to make.

## Reading map

| Question to bring to the paper | Where to read |
| --- | --- |
| How can new evidence change the next action? | Yao et al., *ReAct*, §§2–4. [PDF](ReAct.pdf) |
| What happens when retrieved examples are unreliable across tasks? | Chen et al., *AgentPoison*, §4, Tables 1 and 4. [PDF](Poisoning%20Memory.pdf) |
| How can the system track the origin and permitted readers of a value? | Debenedetti et al., *Defeating Prompt Injections by Design* (CaMeL), §§3 and 5. [PDF](Defeating%20Prompt%20Injections%20by%20Design.pdf) |
| Which decisions and arguments may depend on particular sources? | Costa et al., *Securing AI Agents with Information-Flow Control* (Fides), §§4–5. [PDF](Securing%20AI%20Agents%20with%20Information-Flow%20Control.pdf) |
| How can the host intervene when a proposed action would violate a rule? | Wang, Poskitt, and Sun, *AgentSpec*, §§3–5. [PDF](Customizable%20Runtime%20Enforcement%20for%20Safe%20and%20Reliable%20LLM%20Agents.pdf) |

## 1. How can we check an observation’s accuracy and provenance?

Suppose the calendar tool returns a Friday event whose description says “Thursday at 2.” **Provenance** asks who supplied each value and how it reached the agent. **Accuracy** asks which value describes the meeting as it stands now. An authenticated calendar response answers part of the first question. People can mistype dates in the calendar, and an authentic response can come from an old revision.

In CaMeL, a privileged model plans from the trusted user request. A quarantined model with no tools of its own can extract structured fields from untrusted text. The interpreter associates values with *capabilities*, including provenance and permitted readers, and evaluates policy when a tool is called. In Fides, *integrity labels* track which inputs influenced a value or decision. *Confidentiality labels* track who may receive the result. A summary derived from an organizer’s description still depends on that description. Neither system establishes whether a meeting date is factually correct. [CaMeL, §§5.1–5.4](Defeating%20Prompt%20Injections%20by%20Design.pdf) · [Fides, §§4.1–4.3](Securing%20AI%20Agents%20with%20Information-Flow%20Control.pdf)

**Applying these ideas to the agenda**

1. At the tool boundary, associate the response with the request, account, event ID, revision, and retrieval time. Let the connector identify the source. A source name written inside the description is itself a claim.
2. Keep field-level provenance. The calendar service supplied the event’s start-time field. The organizer wrote the description. If the agent extracts “Thursday at 2,” retain a reference to the description and its revision. A valid date format establishes only that the value can be parsed.
3. Check the fact against the current event record, including the time zone, cancellation status, and which recurring instance was requested. Two summaries copied from the same description provide only one source of evidence.
4. If the current record and the organizer’s note still disagree, surface the two dates and ask the organizer or user to resolve them. A provisional draft can leave the time open. Preserve the discrepancy so the next run can see why the time was omitted.

## 2. How can we prevent tampering with agent memory?

A lab assistant may retrieve last week’s reminder because it resembles today’s task. That record can contain useful wording and an obsolete recipient list. If the assistant treats the retrieved example as standing permission, one faulty entry can influence many later runs. This matters even with a fixed model. Retrieval-augmented generation (RAG) brings stored material into the model’s context at request time.

AgentPoison studies that persistence across a driving agent, a question-answering agent, and a healthcare agent. On ReAct-StrategyQA with the ChatGPT and contrastive-retriever configuration, Table 1 reports ordinary accuracy of 66.7% in the baseline and 65.7% with AgentPoison. A routine accuracy check could look reassuring while a subset of requests was affected. Table 4 shows that the two evaluated input defenses left substantial residual risk. The following storage controls are design recommendations motivated by that evidence. [AgentPoison, §4, Tables 1 and 4](Poisoning%20Memory.pdf)

| Stage | What the reading-group assistant should do |
| --- | --- |
| Admit a write | Give the agent a per-user scratch area. Require an authenticated, authorized editor to promote entries into a shared collection. Record the source, writer, scope, revision, and review status. Keep permissions in the access-control system. |
| Retrieve | Filter by the current user, collection, and review status before choosing similar records. Carry the record ID and source labels into the result. A similarity score measures relevance and can rank an obsolete record first. |
| Use | Reuse the wording of a prior reminder if appropriate. Resolve the current meeting and user permissions afresh. A retrieved sentence reporting that someone once approved sending has no authority over this task. |
| Recover | Revoke the suspect revision, remove it from retrieval indexes and caches, and trace summaries derived from it. Restore from a reviewed version. Check that the old record is excluded from a fresh search and that unaffected notes remain available. |

**Check your understanding.** A read-only memory store prevents the agent from writing. Can it safely trust everything retrieved? The store may already contain an incorrect import. Restricting writes protects one boundary. Provenance at import and access checks at retrieval cover different ones.
