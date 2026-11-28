# Workflow Explanation

## Purpose
The LinkedIn Post Approval workflow automates drafting and review of LinkedIn content while keeping a human approval step before an approved post is logged.

## How it works
- A form submission provides the topic.
- The first AI Agent produces a draft.
- The Reviewer Agent improves the draft and returns a single final post.
- Gmail sends the final post to the reviewer with approval and decline controls.
- The workflow checks the response using an IF condition.
- The approved branch appends the date, topic, final post, and status to Google Sheets.

## Human-in-the-loop
The email approval controls allow the recipient to decide whether the generated post should proceed. The workflow is designed to record the approved outcome rather than automatically publish the content to LinkedIn.

## Testing
The workflow was tested in n8n. The Gmail approval email was received, and an approved execution successfully reached the Google Sheets append-row step.

## Important
This workflow logs approved content in Google Sheets; it does not automatically publish a post to LinkedIn.
