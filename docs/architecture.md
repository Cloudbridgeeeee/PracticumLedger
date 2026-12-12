# PracticumLedger — proposed AWS architecture

PracticumLedger is designed on AWS as a submission and review service: activity logs and supervisor feedback come in through secure endpoints, are organised against each programme's competency rubric, and stay traceable to the original entry. Bedrock suggests evidence mappings with citations, Lambda runs completion checks, and coordinators and assessors keep responsibility for final outcomes.

## Request flow

1. Learner / supervisor forms
2. API Gateway
3. Amazon S3
4. Amazon Bedrock
5. AWS Lambda
6. DynamoDB
7. Assessor review
8. Assessment export

## Services

### Amazon Bedrock

**Role:** Suggest rubric mappings

Reads supervisor observations and task logs, proposes which competencies they evidence using the programme's rubric, and returns the exact source sentence for each suggestion so an assessor can check it.

### Amazon API Gateway

**Role:** Submission endpoints

Exposes the endpoints used by learner and supervisor forms, with authentication, request validation and throttling so submissions arrive cleanly from any device.

### Amazon S3

**Role:** Store submissions and attachments

Holds submitted logs, signed timesheets and photo evidence, encrypted at rest with object versioning so original entries are never overwritten.

### AWS Lambda

**Role:** Run completeness checks

Checks every placement against programme requirements — hours logged, records per competency, outstanding signatures — and updates flags whenever a new entry arrives.

### Amazon DynamoDB

**Role:** Keep placement records and decisions

Stores placement records, suggested mappings, completeness flags and every assessor decision with fast reads for the cohort dashboard and audit trail.

### Amazon Cognito

**Role:** Sign-in for learners and supervisors

Manages separate sign-in for learners, workplace supervisors, coordinators and assessors, so each person only sees the placements they are responsible for.

## Principles

- **Cited, not invented** — Every suggested mapping points to the original observation it came from.
- **Assessors decide** — AI organises evidence; it never awards a grade or outcome.
- **Originals preserved** — Submitted entries are versioned and never edited after sign-off.

## Safeguards

- **Assessors decide outcomes** — PracticumLedger suggests where evidence fits. Qualified assessors verify every mapping and own the result.
- **Source on every suggestion** — Each mapping highlights the sentence it relied on, so reviewers can check it in seconds.
- **No grading by AI** — The system never marks learners as competent or not yet competent. It shows evidence and gaps.
- **Learner data protected** — Role-based access, encryption and a full log of who viewed, accepted or rejected what.

## MVP scope

We start with a single programme and its competency rubric. Learners and supervisors submit logs and observations, PracticumLedger suggests mappings and flags gaps, and assessors verify each item before the first assessment export.

- Learner and supervisor submission forms
- Hours, tasks and observation logs
- Rubric mapping suggestions with citations
- Completeness dashboard for the cohort
- Source-linked assessment export
