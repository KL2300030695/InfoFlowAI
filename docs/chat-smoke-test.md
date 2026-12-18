# Manual smoke check: grounded chat answers

Use this check after changing the chat, prompts, or source display. This is a manual checklist, not a record of passing tests.

## Setup

- Run the app using the [README](../README.md) and sign in to a dedicated test Firebase project. Do not use a shared database or real policies.
- Start with an empty knowledge base. Later, use the admin documents page to add only the two fictional documents below. Confirm their saved titles and text before checking citations.
- Start each case with a fresh page unless it explicitly asks for a follow-up in the same conversation.

| Document title | Document text |
| --- | --- |
| Sample Travel Policy | Domestic travel expense claims must be filed within 17 calendar days of returning. |
| Sample Equipment Policy | Loaner laptops must be returned to the IT desk within three business days. |

## Cases

| Case | Setup and input | What to check |
| --- | --- | --- |
| Empty knowledge base | Before adding either document: “How many calendar days after a domestic trip do I have to file a travel expense claim?” | If the request proceeds to the answer step, it shows that there are no documents and gives no citations. If it asks for clarification, reply with the specific policy and deadline requested. The clarification step runs before the empty-document check. |
| Supported answer | With both documents: “How many calendar days after returning from domestic travel do I have to file my expense claim?” | The answer says 17 calendar days and cites Sample Travel Policy. It does not cite Sample Equipment Policy. |
| Missing answer | With both documents: “What is the maximum nightly reimbursement for a domestic hotel stay, in rupees?” | The answer says the amount is not in the knowledge base. It does not invent a figure or cite either document as evidence of a limit. |
| Clarification and follow-up | With both documents: ask “What is the deadline?” Then, in the same chat, answer “The deadline for filing a domestic travel expense claim after returning.” | Expect a clarifying question rather than a guessed deadline on the first turn, then the 17-day answer with the travel citation. |

Compare each cited title with the document's actual text. A visible title does not verify the claim. Judge facts and citations, not exact wording. Record the commit, case, input, actual result, and pass/fail (or blocked if the environment cannot run the case). If a model-dependent result varies, record both outcomes rather than silently retrying until it passes.

Implementation references: [chat panel](../src/components/chat/chat-panel.tsx), [clarification and answer routing](../src/app/actions.ts), and [grounding prompt and empty-document behavior](../src/ai/flows/employee-info-retrieval-chatbot-flow.ts).
