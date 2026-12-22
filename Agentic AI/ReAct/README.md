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
