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

## 3. How can we prevent an unauthorized action from executing?

The user authorized creating a private draft. Even if their mail account can send messages, the host can expose only a draft-creation operation for this task. The draft must belong to this user, and the operation must create a private object. A tool called “save” that writes to a shared mailbox would have a different effect. Check the actual operation, its arguments, and the resource it affects immediately before execution.

CaMeL runs a program derived from the user’s request and checks the capabilities of values passed to tools. This lets a plan use agenda text as the body of a reminder while restricting which sources may determine a recipient. Fides makes two checks explicit. Its *trusted action* policy (P-T) restricts which sources may influence the decision to call a tool. Its *permitted flow* policy (P-F) checks whether the proposed recipients may read the data. A system can need both. Keeping a confidential message within an approved readership still leaves the separate question of who requested the send. [CaMeL, §§5.2–5.4](Defeating%20Prompt%20Injections%20by%20Design.pdf) · [Fides, §4.3](Securing%20AI%20Agents%20with%20Information-Flow%20Control.pdf)

AgentSpec expresses intervention as an event, a predicate over the current situation, and an enforcement response. Here is a rule in plain English. **Before dispatching a mail operation**, inspect its resolved effect. **If it would deliver a message and the current task is draft-only**, stop the operation and report that the private draft is available if its creation was confirmed. A model-generated assurance that the user approved sending cannot change the task record. The policy must cover every mail path available to this agent, including any general-purpose tool that can reach the same service. [AgentSpec, §3 and Fig. 2](Customizable%20Runtime%20Enforcement%20for%20Safe%20and%20Reliable%20LLM%20Agents.pdf)

**Decision test.** The user later asks to send the draft to the current reading group. This supplies a new purpose. Before dispatch, resolve group membership from the authorized directory, check who may receive the agenda, and bind any required approval to the actual draft revision and recipients. If either changes before dispatch, evaluate the new operation again. This example assumes the organization maintains both membership and sharing policy outside the model.

## 4. How can we contain the effects of a wrong model decision?

Suppose the model saves the reminder in the right private mailbox but chooses last Friday’s article. Every authorization check can pass and the draft can still be wrong. The appropriate controls depend on when the system learns of the error and which consequences can still be reversed.

| When | Control | Observable outcome in the reminder task |
| --- | --- | --- |
| Before a write | Check the event ID, date, and revision against the selected Friday instance. Keep the permitted effect small. | An ambiguous match leaves a private preview for review. Delivery requires a separate decision. |
| During a run | Cap the number of drafts for the task. Reconcile an uncertain tool response with the mail service before retrying. | A timeout after a successful save leads to a lookup of the existing draft. Repeated attempts cannot fill the mailbox with duplicates when the service enforces an idempotency key. |
| After a write | Read back the saved object and compare its event reference and article with the current agenda. Record enough evidence to locate the affected draft and memory revision. | The owner can correct the one draft and revoke any stored note derived from the wrong agenda. |
| After an external effect | Stop follow-on actions, identify affected recipients, and notify the responsible user. | A correction can reach recipients. Removing the local draft cannot recall a copy someone already read. |

AgentSpec distinguishes stopping, requesting user inspection, invoking a predefined action, and asking the model to re-examine its proposal. Self-examination can help correct a choice. A revised proposal still needs the same independent checks. The paper evaluates rules in code execution, embodied tasks, and driving. Its coverage depends on the events the host can observe and the predicates the rule author supplied. Draft limits, idempotency, and reconciliation above are applications to the mail example. [AgentSpec, §§3, 5–6](Customizable%20Runtime%20Enforcement%20for%20Safe%20and%20Reliable%20LLM%20Agents.pdf)

## Connecting the four answers

Consider a trial run in which the current calendar entry says Friday, an old note says Thursday, and the mail service times out after saving. What should the assistant tell the user?

1. **Observation.** Identify both sources and their revisions. If the note describes a prior meeting and the current event unambiguously identifies this Friday’s article, use the current event and cite it in the draft. An unresolved conflict warrants a question.
2. **Memory.** The old note may remain a valid historical record. Keep it associated with its original event so it cannot silently become the agenda for this one.
3. **Action.** The only authorized write is to the user’s private drafts. A current, accurate article title still grants no permission to deliver a message.
4. **Containment.** Look up the draft by its task reference. If exactly one matching draft exists and its contents match, report where the user can review it. If the host cannot establish whether the write succeeded, report the uncertainty and pause further writes.

A useful review exercise is to vary one fact at a time. With the correct paper in a different user’s draft folder, the failure concerns authorization. With an obsolete paper in the correct folder, it concerns factual accuracy and containment. With the same obsolete paper recurring across new tasks, inspect memory admission, retrieval scope, and derived records. Each diagnosis points to a different place where the host can make a check and observe its result.
