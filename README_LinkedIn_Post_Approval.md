# LinkedIn Post Approval Workflow

## Overview
This n8n workflow generates a LinkedIn post from a submitted topic, reviews and improves the draft using a second AI Agent, sends the final draft by Gmail for human approval, and records approved posts in Google Sheets.

## Workflow
1. **Form Trigger** — collects a topic from the user.
2. **AI Agent (Writer)** — creates an initial LinkedIn post draft.
3. **Reviewer Agent** — reviews and rewrites the draft for clarity, engagement, tone, and a clear call to action.
4. **Gmail: Send message and wait for response** — sends the post with Approve and Decline options.
5. **IF** — checks the approval response.
6. **Google Sheets: Append row** — records approved posts.

## Google Sheets fields
- Date
- Topic
- Final Post
- Status

## Tools
- n8n
- AI Agents / OpenAI Chat Model
- Gmail
- Google Sheets

## Notes
- Human approval is required before the approved branch records the post.
- Credentials are configured in n8n and are not included in this repository.
- Export the workflow from n8n as JSON and add the exported file to this repository.
- Do not commit API keys, credential files, or secrets.

## Assignment evidence
See the consolidated screenshot evidence file and the assignment write-up, if included in the repository.
