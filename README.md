# LinkedIn Post Approval Workflow (n8n)

An n8n workflow in which one AI agent drafts a LinkedIn post, a second agent reviews and improves it, and a human approves it by email before anything is recorded. It is a small, working example of putting a human approval step into an AI content process.

## At a glance

| | |
|---|---|
| **Problem** | AI-written posts need an editor and an explicit sign-off before anyone relies on them. |
| **Approach** | Writer agent, reviewer agent, then an email approval gate. Only approved posts are logged. |
| **Stack** | n8n, OpenAI chat models, Gmail ("send and wait for response"), Google Sheets |
| **Status** | Tested end to end in n8n |

## How it works

```mermaid
flowchart LR
    A[Form: enter a topic] --> B[Writer agent<br/>first draft]
    B --> C[Reviewer agent<br/>clarity, tone, call to action]
    C --> D[Gmail: send and wait<br/>Approve / Decline]
    D --> E{Approved?}
    E -->|Yes| F[Google Sheets<br/>append row]
    E -->|No| G[Stop - nothing recorded]
```

1. **Form trigger:** a user submits a topic.
2. **Writer agent:** produces an initial post draft.
3. **Reviewer agent:** rewrites the draft for clarity, engagement, tone and a clear call to action, and returns one final post.
4. **Gmail send-and-wait:** emails the post with Approve and Decline options and pauses the workflow.
5. **IF node:** checks the response.
6. **Google Sheets append:** on approval, records Date, Topic, Final Post and Status.

## Guardrails built into the design

- **Human in the loop:** nothing is recorded without an explicit approval.
- **No auto-publishing:** the workflow logs approved posts in a sheet. It does not post to LinkedIn.
- **No secrets in the repository:** credentials are stored in n8n. The exported workflow file contains only references to them (credential names and IDs), not keys or tokens.

## Run it yourself

1. In n8n, import `LinkedIn Post Generator.json` (Workflows > Import from file).
2. Create credentials for OpenAI, Gmail and Google Sheets, and select them on the matching nodes.
3. Point the Google Sheets node at your own sheet with the columns Date, Topic, Final Post and Status.
4. Set the Gmail node's recipient to the person who should approve.
5. Activate the workflow, open the form URL, submit a topic, then approve or decline from the email.

## Repository contents

| File | Purpose |
|---|---|
| `LinkedIn Post Generator.json` | Exported n8n workflow |
| `Workflow_Explanation.md` | Plain-language walkthrough and testing notes |
| `LinkedIn_Post_Approval_Evidence.webp` | Screenshot evidence of a successful run |
| `LinkedIn_Post_Approval_Assignment.docx` | Course assignment write-up |

## Testing

The workflow was run in n8n: the approval email arrived, and an approved execution reached the Google Sheets append step.

## Design notes and known limits

- **Decline path is not logged.** Declined drafts are dropped. Logging them with a "Declined" status would give a fuller audit trail.
- **No revision loop.** A decline ends the run; it does not send feedback back to the writer agent.
- **No quality scoring.** Draft quality is judged by the human reviewer only.

## Roadmap

1. Log declined posts with status and reviewer comment.
2. Add a feedback loop so a decline triggers one revision round.
3. Track approval rate and edit effort per post.
