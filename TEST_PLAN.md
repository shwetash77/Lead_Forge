# LeadForge Test Plan

## Scope
In scope: `/health`, `POST /leads`, `GET /leads`, `GET /leads/{lead_id}`, API key authentication, scoring, spam detection, and optional integrations (mocked).
Out of scope: load testing and security penetration testing.

## Environment
Local run with SQLite, then `pytest`. Use test data only.

## Entry and exit criteria
Start when the app runs and `/health` responds. Finish when all cases are run and every failure is fixed or logged as a GitHub issue.

## Test cases

| ID | Type | Steps / input | Expected result | Actual result | Status |
|----|------|---------------|-----------------|---------------|--------|
| TC01 | Smoke | GET /health | 200 response | | |
| TC02 | Positive | POST /leads with a valid lead and API key | Lead saved; id, score, intent and summary returned | | |
| TC03 | Security | POST /leads without X-API-Key | Request rejected (401 or 403), nothing saved | | |
| TC04 | Security | GET /leads with a wrong key | Request rejected, no data returned | | |
| TC05 | Negative | POST /leads with a required field missing | 422 validation error | | |
| TC06 | Negative | POST /leads with an empty body | 422 validation error | | |
| TC07 | Functional | POST an obvious spam message | is_spam is true | | |
| TC08 | Functional | POST a lead with budget and timeline | Score between 0 and 10 | | |
| TC09 | Boundary | GET /leads with min_score=0, then 10 | Only leads at or above the value | | |
| TC10 | Boundary | min_score=-1 and 11 | Request rejected | | |
| TC11 | Boundary | limit=1 and 200 | No more results than the limit | | |
| TC12 | Boundary | limit=0 and 201 | Request rejected | | |
| TC13 | Functional | GET /leads with include_spam=false | No spam leads returned | | |
| TC14 | Positive | GET /leads/{id} for an existing lead | Matching lead returned | | |
| TC15 | Negative | GET /leads/999999 | 404 not found | | |
| TC16 | Fallback | POST a lead with no Anthropic key set | scored_by is "rules" | | |
| TC17 | Integration | POST a lead with no HubSpot token | Lead saved; crm_status is "skipped" | | |

## Defect log

| Bug ID | Test case | Steps to reproduce | Expected | Actual | Severity | Status |
|--------|-----------|--------------------|----------|--------|----------|--------|
| | | | | | | |
