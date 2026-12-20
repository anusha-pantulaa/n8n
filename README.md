# AI Job Discovery Agent

An n8n workflow that retrieves recent automation-related job listings from Himalayas, evaluates each role with Google Gemini against a candidate profile, normalizes the evaluation, and appends results to Google Sheets.

## Current version
- Source: Himalayas
- Trigger: Manual execution
- AI evaluation: Gemini 3.1 Flash Lite through n8n LangChain
- Output: Google Sheets
- Status: Initial Himalayas-only workflow

This repository contains the first version only. Remotive and persistent cross-run duplicate detection are planned as later iterations.

## Workflow
1. Manually trigger the workflow.
2. Request recent automation jobs from the Himalayas jobs API.
3. Split the returned jobs array into individual items.
4. Evaluate each job with Gemini in a loop.
5. Wait six seconds between evaluations to reduce rate-limit pressure.
6. Parse the model JSON and merge it with the original job data.
7. Normalize classifications, validate the match score, and remove duplicates within the current execution.
8. Append the normalized result to Google Sheets.

See docs/architecture.md for the data flow and workflows/himalayas-job-discovery.json for the n8n export.

## Evaluation
The workflow evaluates remote arrangement, India eligibility, employment type, IST timezone compatibility, role relevance, match score, matching and missing skills, and an Apply / Review / Reject recommendation.

It is designed to preserve uncertainty: Full Time does not prove permanent employment, and remote status does not prove that an employer accepts applicants based in India.

## Setup
1. Import workflows/himalayas-job-discovery.json into n8n.
2. Configure your own Google Gemini API credential and select it in the Gemini Chat Model node.
3. Configure Google Sheets OAuth2 and select it in the Append row in sheet node.
4. Select your own spreadsheet and worksheet; the public export intentionally omits the original spreadsheet identifier.
5. Review the candidate profile and evaluation prompt before running.

## Security
Credential references, workflow and instance identifiers, and the original spreadsheet identifier have been removed. Never commit API keys, OAuth tokens, private candidate information, or application-tracking data.

## Known limitations
- Duplicate detection is limited to one execution; it does not check rows from earlier Google Sheets runs.
- Employment-type validation uses keyword matching and may need review for ambiguous descriptions.
- The six-second wait reduces request frequency but cannot guarantee immunity from provider throttling.