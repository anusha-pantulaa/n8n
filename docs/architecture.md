# Workflow architecture

## Data flow

```text
Manual Trigger
  -> Himalayas HTTP Request
  -> Split Out (jobs)
       |-> Merge input 1 (original job records)
       |-> Loop Over Items
             -> Basic LLM Chain (Gemini Chat Model)
             -> Wait (6 seconds)
             -> Loop Over Items
       Loop completed
         -> Parse Gemini JSON
         -> Merge input 2 (AI evaluation)
  -> Normalize & Validate
  -> Google Sheets: Append row
```

## Source request
The HTTP Request node calls the Himalayas jobs search endpoint with an automation query, India country filter, Full Time employment filter, and recent-first sort order.

## AI evaluation
The Basic LLM Chain evaluates each job against a candidate profile with 5+ years of automation / DevOps / SRE experience, based in India (IST, UTC+5:30).

The prompt distinguishes remote arrangement from India eligibility; does not treat Full Time as Permanent; requires explicit evidence for India eligibility; and leaves timezone compatibility Unclear when only vague references such as US business hours or UK hours are provided.

Gemini model: models/gemini-3.1-flash-lite. A six-second Wait node sits between evaluations to reduce the likelihood of rate limiting.

## Parsing and merge
The model output is parsed as JSON. A parse failure is retained with a failed status, error message, and raw response. The parsed evaluation is merged by position with the original job item.

## Normalization
The final Code node normalizes classifications, clamps match scores to 0–100, converts skill arrays to comma-separated strings, flattens evidence fields, and canonicalizes URLs for within-run duplicate checks. Unclear jobs are retained for manual review.

Important: the current duplicate check uses an in-memory Set. It only prevents duplicates within the current execution and does not provide persistent deduplication across runs.

## Google Sheets output
The workflow appends normalized records to a user-selected worksheet. The public export omits the original spreadsheet ID and OAuth credential references; configure these in your own n8n instance after import.

The Source column is mapped to the normalized source field (Himalayas). The AI explanation is retained in the reason field.