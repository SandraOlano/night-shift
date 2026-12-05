## 1. Objective, scope and assumptions

**Objective.** Receive vibration-reading batches from maintenance teams at the
end of each shift, apply rule v1 (`>= 8.0 mm/s` is `alert`, lower is `normal`)
and publish exactly one final report per `(team_id, batch_id)`.

**Scope.** In: submitting, validating, reporting, acknowledging and auditing
batches. Out: collecting readings from sensors and correcting bad readings.

**Assumptions.** Reviewer starts at 08:00; ten teams submit independently;
batches arrive at the end of the shift, with enough time left to process them before 08:00.

**Who needs the report.**
- Reviewer: reads the alert list in the morning and acknowledges the report.
- Night operator: submits and retries batches, checks the report before handover.
- Auditor: traces what happened to a disputed batch.

**Deadline.** Every report must be published before the morning handover.

**Workload.** 10 teams x 10 batches x 1,000 readings per shift = 100 batches and
100,000 readings in total. Peak: 10 batches at once, one per team

**Valid batch.** All of the following, checked on the whole batch before any
result is published:
- `team_id` and `batch_id` are non-empty text; the batch is identified by the
  pair, so two teams may reuse the same batch ID.
- `readings` is a non-empty list.
- Each `reading_id` is unique within its batch.
- Each `vibration_mm_s` is a finite number `>= 0`.
One invalid row rejects the whole batch with a diagnostic and no report.

**Complete result.** A report that names the team, batch, rule version and
runnable artifact version, with the `normal` and `alert` counts and the IDs of
the alert readings. Counts add up to the number of readings, and the report
becomes visible only when it is complete.

**How long results are kept.** An annual audit cycle exists, so 12 months covers it.
- Original batch evidence: 12 months, so an auditor can always compare an
  event with its source.
- Reports and acknowledgements: 12 months, the same period as the evidence.
- Audit events: 12 months, the same period as the evidence, so no event is
  ever left without its source. They hold no raw readings, tokens or
  credentials.

**What runs where.**
- Local: an Ubuntu (Linux) environment with Docker Engine and Docker Compose.
  The API, worker and store run as containers, and the acceptance cases are
  run here. Ubuntu matches the Linux containers and Bash commands that the
  platform tools expect.
- AWS: one operation is compared on AWS (for example publishing and reading a
  report). Managed sign-in (Cognito) is considered for user accounts.

**Who operates what.**
- Night operator: submits and retries their own team's batches.
- Reviewer: reads and acknowledges reports.
- Auditor: read-only access to events.
- Platform owner (me): runs the Ubuntu environment, worker, store and
  configuration.
- AWS: operates the managed services under the shared-responsibility model.


## 2. Actions, roles and communication

### 2.1 Role-action matrix

| Action | Night operator | Reviewer | Auditor | System (API + worker) |
|---|---|---|---|---|
| Submit a batch | Allowed (own team) | Denied | Denied | Denied |
| Retry a batch | Allowed (own team) | Denied | Denied | Denied |
| Check batch status | Allowed (own team) | Denied | Allowed (all teams) | Denied |
| Read a report | Allowed (own team) | Allowed (all teams) | Allowed (all teams) | Denied |
| Acknowledge a report | Denied | Allowed (all teams) | Denied | Denied |
| Read audit events | Denied | Denied | Allowed (all teams) | Denied |
| Read original evidence | Denied | Denied | Allowed (all teams) | Denied |
| Publish a report | Denied | Denied | Denied | Allowed |
| Write audit events | Denied | Denied | Denied | Allowed |

### 2.2 What each permission covers
- Night operator: only batches whose `team_id` matches their own team.
- Reviewer: reports of all teams. Reads the alerts and signs off. An
  acknowledgement applies to one report, `(team_id, batch_id)`, and a repeated
  sign-off leaves one acknowledgement.
- Auditor: read-only, all teams. Nobody can edit or delete original evidence.
- System: acts on any batch, but only through the worker and API. Applies the
  alert rule before publishing the report.

### 2.3 Justified denial
The night operator cannot acknowledge a report. The person who submits the
data should not also sign it off. Otherwise a disputed sign-off could be
self-approved, and the auditor could not trust it.

### 2.4 Interfaces

| Action | Caller | Input | Endpoint | Protocol | Response / completion signal | Caller waits? |
|---|---|---|---|---|---|---|
| Submit a batch | Night operator | `team_id`, `batch_id`, readings (JSON) | `POST /teams/{team_id}/batches/{batch_id}` | HTTPS (REST) | `202` once stored (state `received`); `409` if the batch already exists | Only for the `202`, not for processing |
| Retry a batch | Night operator | `team_id`, `batch_id` (no data) | `POST /teams/{team_id}/batches/{batch_id}/retry` | HTTPS (REST) | `202` if queued again; `200` if already published (report returned) or still being processed (ignored); `409` if rejected | Only for the response |
| Check batch status | Night operator, auditor | `team_id`, `batch_id` | `GET /teams/{team_id}/batches/{batch_id}` | HTTPS (REST) | `200` with state and, if rejected, the diagnostic | Yes |
| Read a report | Night operator, reviewer, auditor | `team_id`, `batch_id` | `GET /teams/{team_id}/batches/{batch_id}/report` | HTTPS (REST) | `200` with the report; `404` if not published | Yes |
| Acknowledge a report | Reviewer | `team_id`, `batch_id` | `POST /teams/{team_id}/batches/{batch_id}/ack` | HTTPS (REST) | `201` first time; `200` if already acknowledged; `409` if not published yet | Yes |
| Read audit events | Auditor | filters: `team_id`, `batch_id`, `from`, `to`, `limit` | `GET /audit-events` | HTTPS (REST) | `200` with a page of events | Yes |
| Read original evidence | Auditor | `team_id`, `batch_id` | `GET /teams/{team_id}/batches/{batch_id}/evidence` | HTTPS (REST) | `200` with the original batch, unchanged; `404` if none | Yes |
| Publish a report or reject a batch | Worker (system) | Stored batch | Store (database), internal | SQL over TCP (PostgreSQL) | One transaction committed: report plus state `published`, or diagnostic plus state `rejected` | No one waits |
| Write audit events | API and worker (system) | Event fields (no raw readings) | Store (database), internal | SQL over TCP (PostgreSQL) | Row written in the same transaction as the action | No one waits |

Any call can also return `401` (missing or invalid token) or `403` (role or team
not allowed). Both are recorded as audit events with outcome `denied`.

**Design decisions**
- Submit only stores the batch and returns at once. Workers validate it later,
  so the caller never waits for processing.
- Several workers can run at once. A worker claims a batch with one atomic
  step (`received` to `processing`) and a time-limited lease, so two workers
  cannot process the same batch.
- Retry reprocesses the stored batch and does not resend data. It is ignored
  while the lease is valid; if the worker died and the lease expired, the batch
  can be claimed again.
- Four states: `received`, `processing`, `published`, `rejected`.
- A rejected batch stays rejected with its diagnostic. A corrected batch is
  submitted under a new `batch_id`.
- Publishing is one transaction. A unique key `(team_id, batch_id)` and
  "write only if absent" leave a single report even on retry.
- A report can be acknowledged only after it is published. The acknowledgement
  stores who and when.
- Audit events are written in the same transaction as the action, and denied
  attempts are recorded too.

 ### 2.5 Audit trail

**Who writes.** Only the system (API and worker) writes audit events, in the
same transaction as the action. No user role can create, edit or delete them.
The audit table accepts inserts only.

**What is recorded.**

| Action | Possible outcomes |
|---|---|
| Submit | `stored`, `duplicate` (batch already exists), `denied` |
| Retry | `requeued`, `ignored` (still being processed), `already_published`, `refused` (rejected batch), `denied` |
| Publish | `published` |
| Reject | `rejected` (with a diagnostic code) |
| Acknowledge | `created`, `repeated` (already acknowledged), `refused` (not published yet), `denied` |
| Any other call (status, report, audit events, evidence) | `denied` |

**Fields of each event.**

| Field | Meaning |
|---|---|
| `event_id` | Unique ID of the event |
| `occurred_at` | Time of the event (UTC) |
| `team_id` | Team of the batch concerned |
| `actor` | User ID of the caller, or `system:worker` |
| `action` | One of the actions above |
| `batch_id` | Batch concerned (its report has the same `team_id` and `batch_id`) |
| `outcome` | One of the outcomes above |
| `evidence_sha256` | Hash of the original batch, to prove it was not altered |

**What is never stored.** Passwords, tokens, secrets and raw readings
(`vibration_mm_s` values). A rejection stores only a diagnostic code and the
`reading_id` involved, never the values. The actor is the user ID taken from
the validated token, not the token itself.

**Retention.** 12 months, the same period as the original 
evidence, so no event is left without its source.

**What the auditor can see.** All events of all teams, filtered by team, batch
and dates, and the original batch through the evidence endpoint. The auditor
cannot change anything. Example of a disputed sign-off: a denied attempt by a
night operator, then the reviewer's sign-off (`created`), then a repeated click
(`repeated`) are three separate events, so the history shows every attempt. 

