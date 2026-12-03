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
