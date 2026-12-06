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
- Amazon Cognito is the token issuer in both environments, so the local
  API needs Internet access to reach it.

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
| Publish a report or reject a batch | Worker (system) | Stored batch | Store (database), internal | SQL over TCP (MySQL) | One transaction committed: report plus state `published`, or diagnostic plus state `rejected` | No one waits |
| Write audit events | API and worker (system) | Event fields (no raw readings) | Store (database), internal | SQL over TCP (MySQL) | Row written in the same transaction as the action | No one waits |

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
| `actor` | User ID of the caller, `system:worker`, or `anonymous` when there is no valid token |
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

## 3. Architecture design and diagrams

### 3.1 Data flow and database design

**Reading journey**
Example: reading `r2 = 8.0` in batch `shift-01` of `team-1`.

| Step | Who | What happens | State of the batch |
|---|---|---|---|
| 1. Submit | API | Stores the batch exactly as received, with its SHA-256 hash, and writes an audit event. Answers `202`. | `received` |
| 2. Claim | Worker | Atomically changes the state from `received` to `processing` and gets a time-limited lease. | `processing` |
| 3. Validate | Worker | Checks the whole batch from the original data. | `processing` |
| 4a. Valid | Worker | Applies rule v1. If it still owns the valid lease, it saves the readings and report, changes the state and writes an audit event in one transaction. | `published` |
| 4b. Invalid | Worker | If it still owns the valid lease, saves a diagnostic, changes the state and writes an audit event in one transaction. No readings or report are created. | `rejected` |

Result of the acceptance example:

| Reading | Value | Label |
|---|---:|---|
| r1 | 7.9 | normal |
| r2 | 8.0 | alert |
| r3 | 8.1 | alert |

Data flow diagram:

```
Operator --(POST batch)--> API --(store original + hash)--> DATABASE [received]
                                                                |
Worker --(claim batch + lease)---------------------------------+--> [processing]
   |
   +-- validate the whole batch
         |
         +-- valid:   ONE TRANSACTION -> readings + report + [published] + audit event
         |
         +-- invalid: ONE TRANSACTION -> diagnostic + [rejected] + audit event
```

**Worker restart and what survives**

| Survives (stored in the database) | Lost (only in the worker's memory) |
|---|---|
| Original batch and its hash | Partial validation |
| State and lease | Partial counts |
| Readings and reports already committed | Any work not yet committed |
| Acknowledgements | |
| All audit events | |

If a worker stops before the final transaction commits, no readings or report from that processing attempt are saved. The original batch, its `processing` state and the lease remain stored in the database. Once the lease expires, the night operator can retry the batch. Another worker then claims it and starts again from step 2 using the original data.

**Database design**
The store is MySQL. Each entity is one table.

| Table | Primary key | Foreign key | Other fields |
|---|---|---|---|
| `teams` | `team_id` | | `name` |
| `batches` | `team_id`, `batch_id` | `team_id` to `teams` | `state`, `raw_payload`, `evidence_sha256`, `received_at`, `claimed_by`, `lease_until`, `diagnostic` |
| `readings` | `team_id`, `batch_id`, `reading_id` | `team_id`, `batch_id` to `batches` | `vibration_mm_s` |
| `reports` | `team_id`, `batch_id` | `team_id`, `batch_id` to `batches` | `rule_version`, `artifact_version`, `normal_count`, `alert_count`, `alert_ids`, `published_at` |
| `acknowledgements` | `team_id`, `batch_id` | `team_id`, `batch_id` to `reports` | `acknowledged_by`, `acknowledged_at` |
| `audit_events` | `event_id` | none | `occurred_at`, `team_id`, `actor`, `action`, `batch_id`, `outcome`, `evidence_sha256` |

Relationships diagram:

```
teams (1) ------ (many) batches
batches (1) ---- (many) readings
batches (1) ---- (0 or 1) reports
reports (1) ---- (0 or 1) acknowledgements
teams / batches - - - -> audit_events (no foreign key)
```

Notes:
- `raw_payload` is the original batch, written once and never updated. It is stored as plain text (`LONGTEXT`), not as the JSON type: the JSON type may reorder keys or discard duplicates, so the stored text could differ from what was received and the hash would no longer match.
- `readings` is filled only for valid batches.
- `audit_events` has no foreign key on purpose: a denied attempt may refer to a batch that does not exist and must still be recorded.
- About 100 `batches` rows and 100,000 `readings` rows are created per shift.

**Finding reports and avoiding duplicates**

| Question | Answer |
|---|---|
| How does a reader find one team's report and its event history? | The report is found in `reports` using `(team_id, batch_id)`. Its history is found in `audit_events` using the same identifiers, ordered by `occurred_at`. |
| How does the system avoid duplicate batches or reports? | `batches` and `reports` use `(team_id, batch_id)` as their primary key, so duplicate records cannot be inserted. Before publishing, the worker also checks that the batch is still `processing` and that it owns the valid lease. This ensures that only one worker can publish the report. |
| What happens if a worker stops and retries the batch? | The original data remains stored. The batch can be processed again, and the state changes from `processing` to `published` only if it is still `processing`, in the same transaction as the report. This prevents incomplete or duplicate results. |

### 3.2 Processing sequence

**Successful processing**
The processing starts when the operator submits a batch to the API.

1. The API stores the original batch in the database with the state `received`, records an audit event and returns `202 Accepted`.
2. A worker atomically claims the batch, changes its state from `received` to `processing` and gets a time-limited lease.
3. The worker validates the complete batch and checks that all readings are valid.
4. If the batch is valid, the worker applies rule v1 and generates the report.
5. In one database transaction, the system saves the readings and report, changes the batch state to `published` and records an audit event.
6. Once the transaction is committed, the report becomes visible and can be retrieved by the reader. Before the commit, asking for the report returns `404`.

**Processing interruption and recovery**
If the worker stops before the final transaction commits, no readings or report from that attempt are saved. The original batch, its `processing` state and the lease remain stored in the database.

Once the lease has expired, the night operator can retry the batch. The API makes it available again by changing its state to `received` and recording an audit event. Another worker then claims it and repeats the processing from the beginning.

If the transaction was already completed before the interruption, the batch is already `published` and the report is available. The API must not process the batch again or create a second report.

**Diagram: successful processing**

| Component | Action |
|---|---|
| Operator → API | Submit batch |
| API → Database | Store batch (`received`) and audit event |
| API → Operator | Return `202 Accepted` |
| Worker → Database | Claim batch (`processing`, lease) |
| Worker → Database | Read original batch |
| Worker | Validate readings |
| Worker | Apply rule v1 and generate report |
| Worker → Database | Save readings, report, state and audit event |
| Database | Commit transaction |
| Reviewer → API | Request report |
| API → Database | Read published report |
| Database → API | Return report |
| API → Reviewer | Report available |

**Diagram: interruption and retry**

| Component | Action |
|---|---|
| Worker 1 → Database | Claim batch (`processing`, lease) |
| Worker 1 | Stops before the final transaction commits; no readings or report are saved |
| Database | Lease expires and batch remains `processing` |
| Night operator → API | Retry batch |
| API → Database | After lease expiration, set state to `received` and record an audit event |
| API → Night operator | Return `202 Accepted` |
| Worker 2 → Database | Claim batch (`processing`, new lease) |
| Worker 2 → Database | Read original batch |
| Worker 2 | Validate readings, apply rule v1 and generate report |
| Worker 2 → Database | Save readings, report, state and audit event |
| Database | Commit transaction |
| Reviewer → API | Request report |
| API → Reviewer | Return the published report |

### 3.3 Network flow and topology

#### 3.3.1 Network flow
The system has two main external operations: submitting a batch and looking up a report. Both enter through the API over HTTPS. In the diagram, each arrow points from the side that opens the connection; the answer returns on the same connection.

**Network flow diagram (local environment)**

```
      Night operator                        Reviewer
          |                                     |
  (1) HTTPS, TCP 8443                   (2) HTTPS, TCP 8443
      POST batch                            GET report
          |                                     |
          v                                     v
 +---------------------------------------------------+
 |                        API                        |-- (5) HTTPS, TCP 443 --> Cognito
 +---------------------------------------------------+      download signing keys
                          |
                          |  (3) MySQL, TCP 3306
                          |      store batch / read report
                          v
 +---------------------------------------------------+
 |                       MySQL                       |
 +---------------------------------------------------+
                          ^
                          |  (4) MySQL, TCP 3306
                          |      claim, read, save result
                          |
 +---------------------------------------------------+
 |                       Worker                      |
 +---------------------------------------------------+
```

| # | From to | Protocol and port | Purpose |
|---|---|---|---|
| 1 | Night operator's client to API | HTTPS, TCP 8443 | Submit a batch (`POST`). The API answers `202` on the same connection. |
| 2 | Reviewer's client to API | HTTPS, TCP 8443 | Request a report (`GET`). The API answers `200`, `401`, `403` or `404`. |
| 3 | API to MySQL | MySQL, TCP 3306 | Store the batch and the audit event; read the report. |
| 4 | Worker to MySQL | MySQL, TCP 3306 | Claim a batch, read it and save the result. |
| 5 | API to Cognito | HTTPS, TCP 443 | Download the public signing keys used to check tokens. The API keeps them; it does not ask on every request. |

The same two operations on AWS:

| From to | Protocol and port | Purpose |
|---|---|---|
| Client to Application Load Balancer | HTTPS, TCP 443 | Submit a batch or request a report. TLS ends at the load balancer. |
| Load balancer to API task | HTTP, TCP 8080 | Forward the request inside the VPC. |
| API task to RDS | MySQL, TCP 3306 | Store the batch, read the report. |
| Worker task to RDS | MySQL, TCP 3306 | Claim a batch, read it and save the result. |
| API task to Cognito, through the NAT gateway | HTTPS, TCP 443 | Download the public signing keys. |

MySQL is never reachable from the Internet. Nobody calls the worker: it only opens connections to MySQL.

#### 3.3.2 Network topology
Three maps follow: the local environment (the one used for the acceptance cases), the AWS environment (used for one comparison) and a sketch of the Kubernetes equivalent. `PUBLIC` marks an entry point reachable from outside; `INTERNAL` marks an endpoint reachable only from inside its network.

**Local environment**

```
+-- UBUNTU HOST (Docker Compose) ----------------------------------------------+
| Client (browser or curl)                                                     |
|      |                                                                       |
|      |  HTTPS, TCP 8443   <- PUBLIC ENTRY POINT (published host port)        |
|      v                                                                       |
| +-- Docker network "edge" --------------------------+                        |
| | [ API ]   (the API is also attached to "backend") |                        |
| +---------------------------------------------------+                        |
|         |                                                                    |
|         v                                                                    |
| +-- Docker network "backend" (internal, no published ports) -----+           |
| | [ API ] ------- MySQL, TCP 3306 ------+                        |           |
| |                                       v                        |           |
| |                               [ MySQL ]   <- INTERNAL endpoint |           |
| |                                       ^                        |           |
| | [ Worker ] ---- MySQL, TCP 3306 ------+                        |           |
| +----------------------------------------------------------------+           |
+------------------------------------------------------------------------------+
      |  outbound HTTPS, TCP 443: the API downloads the Cognito signing keys
      v
   INTERNET (Amazon Cognito)
```

- Docker network `edge`: only the API, with the published port 8443. This is the only public entry point.
- Docker network `backend`: API, worker and MySQL. It is internal and publishes no ports, so MySQL cannot be reached from outside. The worker has no Internet access because it does not need it.
- The local environment is not reachable from the Internet: users are on the same machine. Only the API opens an outbound connection, to Cognito.

**AWS environment**

```
            INTERNET
   (clients and Amazon Cognito)
                |
   HTTPS, TCP 443   <- PUBLIC
                v
+-- AWS VPC -------------------------------------------------------------------+
| +-- Public subnets (2 availability zones) ----------------------------+      |
| | [ Application Load Balancer ]   <- PUBLIC ENTRY POINT               |      |
| | [ NAT gateway ]   outbound only: Cognito signing keys, images, logs |      |
| +---------------------------------------------------------------------+      |
|       |  HTTP, TCP 8080 (load balancer to API task only)                     |
|       v                                                                      |
| +-- Private subnets (2 availability zones) --------------------------+       |
| | [ API task ]                    [ Worker task ]      (ECS Fargate) |       |
| |       |                                |                           |       |
| |       +------ MySQL, TCP 3306 --------+                            |       |
| |                     |                                              |       |
| |                     v                                              |       |
| |           [ RDS for MySQL ]   <- INTERNAL endpoint                 |       |
| +--------------------------------------------------------------------+       |
+------------------------------------------------------------------------------+
```

| Security group | Allows in | From |
|---|---|---|
| Load balancer | HTTPS, TCP 443 | The Internet |
| API tasks | HTTP, TCP 8080 | The load balancer only |
| Worker tasks | Nothing | Nobody |
| RDS | MySQL, TCP 3306 | API and worker tasks only |

The load balancer and the RDS database each use subnets in two availability zones, because both services require it. The NAT gateway lets tasks in the private subnets open outbound connections (Cognito keys, container images, logs) without being reachable from the Internet.

**Kubernetes equivalent (sketch)**

```
            INTERNET
                |
   HTTPS, TCP 443   <- PUBLIC
                v
+-- Kubernetes cluster --------------------------------------------------------+
| [ Ingress ]   <- PUBLIC ENTRY POINT                                          |
|      |  HTTP, TCP 8080                                                       |
|      v                                                                       |
| +-- Pod network -----------------------------------------------------+       |
| | [ API Pods ]  (Service "api")             [ Worker Pods ]          |       |
| |       |                                          |                 |       |
| |       +------ MySQL, TCP 3306 (Service "mysql") -+                 |       |
| |                        |                                           |       |
| |                        v                                           |       |
| |    [ MySQL StatefulSet + PersistentVolume ]   <- INTERNAL endpoint |       |
| +--------------------------------------------------------------------+       |
+------------------------------------------------------------------------------+
```

This is a sketch of an equivalent deployment, not part of the Docker Compose environment.

| Environment | Public entry point | Internal endpoints |
|---|---|---|
| Local (Docker Compose) | API, published port 8443 | MySQL, TCP 3306 on the `backend` network |
| AWS | Application Load Balancer, TCP 443 | API tasks (8080), worker tasks, RDS (3306) |
| Kubernetes | Ingress, TCP 443 | Service `api`, Service `mysql` (3306) |

### 3.4 Execution lifecycle

**Worker lifecycle**
The API, worker and MySQL run as separate containers managed by Docker Compose.

| Stage | What happens |
|---|---|
| 1. Start | Docker Compose starts MySQL first and waits until it is healthy. Then it starts the API and the worker. The worker connects to the database. |
| 2. Look for work | Every few seconds (*assumption:* 5 seconds) the worker looks for a batch in state `received`. |
| 3. Claim | When it finds one, it claims it by changing the state from `received` to `processing`, and gets a time-limited lease (*assumption:* 5 minutes, much longer than validating 1,000 readings). |
| 4. Process | The worker reads the original batch, validates all readings and applies rule v1. |
| 5. Finish | If valid, it saves the readings and report, changes the state to `published` and writes an audit event in one transaction. If invalid, it saves a diagnostic and changes the state to `rejected`. |
| 6. Wait | The worker stays running and goes back to looking for work. |

**Worker failure and replacement**
If the worker crashes or is stopped before the final transaction commits, its work in memory is lost, but the original batch, its state and its lease remain in MySQL. Docker Compose restarts the container with a restart policy, and the replacement worker reconnects to MySQL and looks for work. The interrupted batch stays in `processing` until its lease expires. Then the night operator can retry it, the API sets it back to `received`, and a worker processes it again from the beginning.

If the transaction was already committed before the failure, the report remains published and is not created again.

**Deployment (Docker Compose)**

| Service | Image | Published port | Network | Storage | Restart policy |
|---|---|---|---|---|---|
| `api` | Built from the project, tagged with the artifact version | 8443 | `edge` and `backend` | Certificate files, read-only | `unless-stopped` |
| `worker` | Built from the project, same artifact version | None | `backend` | None | `unless-stopped` |
| `mysql` | Official MySQL image | None | `backend` | Named volume for the data | `unless-stopped` |

The database password is passed to the containers through an environment file that is not committed to Git.

**Kubernetes equivalent**

| Component | Docker Compose (local) | Kubernetes equivalent |
|---|---|---|
| API | `api` container | Deployment with API Pods behind a Service, exposed by an Ingress |
| Worker | `worker` container | Deployment with Worker Pods |
| Database | `mysql` container with a named volume | StatefulSet with a PersistentVolume, behind an internal Service |
| Internal communication | `backend` network | Services and pod networking |
| Restart | Docker restart policy | Kubernetes replaces failed Pods |

The worker's state, the original batches, the reports and the audit events are stored in MySQL, not in the container or the Pod. Replacing a worker therefore never deletes the information needed to recover a batch. On AWS, ECS replaces failed tasks in the same way.

### 3.5 AWS services diagram

**Proposed AWS architecture**
The API and the worker run as containers on ECS Fargate in private subnets. A load balancer in the public subnets is the only public entry point. MySQL runs on Amazon RDS. Amazon Cognito provides user accounts and the hosted sign-in page.

```
Users (night operator, reviewer, auditor)
   |  (1) sign in, HTTPS TCP 443 ------------------> Cognito (inside AWS Cloud)
   |  <------------- (2) ID token + access token ---- Cognito
   |  (3) HTTPS TCP 443: requests + access token
   v
+-- AWS Cloud (one region) --------------------------------------------------------------------+
| Managed services outside the VPC:                                                            |
| [ Cognito ]  [ Certificate Manager ]  [ Secrets Manager ]  [ ECR ]  [ CloudWatch Logs ]      |
|                                                                                              |
| +-- AWS VPC ---------------------------------------------------------------------+           |
| | +-- Public subnets -----------------------------------------------------+      |           |
| | | [ Application Load Balancer ]   <- (3) requests arrive, TLS ends here |      |           |
| | | [ NAT gateway ]   <- (5) outbound to Cognito, also images and logs    |      |           |
| | +-----------------------------------------------------------------------+      |           |
| |       |  (4) HTTP, TCP 8080                                                    |           |
| |       v                                                                        |           |
| | +-- Private subnets --------------------------------------+                    |           |
| | | [ API task ] ------ (6)* MySQL, TCP 3306 ------+        |                    |           |
| | |                                                v        |                    |           |
| | |                                       [ RDS for MySQL ] |                    |           |
| | |                                                ^        |                    |           |
| | | [ Worker task ] --- (7)* MySQL, TCP 3306 ------+        |                    |           |
| | +---------------------------------------------------------+                    |           |
| +--------------------------------------------------------------------------------+           |
+----------------------------------------------------------------------------------------------+

* = operation compared with the local environment: publish a report and read it back
```

| Arrow | From to | Data or API call |
|---|---|---|
| 1 | User to Cognito | Sign in on the hosted page (OpenID Connect, authorization code) |
| 2 | Cognito to user's client | ID token and access token |
| 3 | Client to load balancer | HTTPS requests with `Authorization: Bearer <access token>` |
| 4 | Load balancer to API task | The same request, as HTTP on port 8080 |
| 5 | API task to Cognito | Download the public signing keys (through the NAT gateway) |
| 6 | API task to RDS | `INSERT` the batch and audit event; `SELECT` the report |
| 7 | Worker task to RDS | Claim a batch, read it, one transaction saving readings, report, state and audit event |
| 8 | Tasks to Secrets Manager | Read the MySQL password at start |
| 9 | Fargate to ECR | Pull the container images |
| 10 | Tasks to CloudWatch Logs | Write container logs |

**AWS services and their roles**

| Service | Role and why it was chosen |
|---|---|
| Amazon VPC | Gives the application its own isolated network, split into public and private subnets. |
| Application Load Balancer | Is the single public HTTPS entry point, with a stable name, TLS termination and health checks for the API tasks. |
| AWS Certificate Manager | Provides the public certificate for the load balancer's hostname, so clients trust it without a private CA. |
| Amazon ECS on Fargate | Runs the API and worker containers (the same images as local) without managing servers, and replaces failed tasks. |
| Amazon RDS for MySQL | Runs MySQL as a managed service (backups, patching), so the platform owner does not operate the database; it is the same engine as local. |
| Amazon Cognito | Manages user accounts and groups, offers the hosted sign-in page and issues the tokens the API validates. |
| NAT gateway | Lets the tasks in private subnets reach Cognito, ECR and CloudWatch without being reachable from the Internet. |
| AWS Secrets Manager | Keeps the MySQL password out of Git and out of the images. |
| Amazon ECR | Stores the container images that Fargate pulls. |
| Amazon CloudWatch Logs | Collects the containers' logs for the operators. |

**Operation compared locally and on AWS**
The operation is "publish a report and read it back" (arrows 6 and 7). The same batch is submitted in both environments and must give the same report: 1 normal, 2 alerts, alert IDs `r2` and `r3`.

| | Local | AWS |
|---|---|---|
| API and worker | Containers in Docker Compose | ECS Fargate tasks, same images |
| Database | MySQL container | RDS for MySQL |
| HTTPS | The API ends TLS on port 8443 with a certificate from the private CA | The load balancer ends TLS on port 443 with an ACM certificate; the API receives HTTP on 8080 |
| Token issuer | Cognito | Cognito |

**Where managed user accounts and hosted sign-in fit**
Amazon Cognito is the token issuer in both environments (arrows 1, 2 and 5). Users sign in on its hosted page and receive tokens. The API validates the access token and checks the role and team (see 3.6). The local API reaches Cognito over the Internet to download the signing keys.

### 3.6 Security

**Who is who in one protected call**

| Part of the call | Component |
|---|---|
| Caller | The reviewer's client application (browser or script) |
| HTTPS endpoint | The API: `https://nightshift.local:8443` locally; the public hostname of the load balancer on AWS |
| Trusted CA | NightShift Local CA, created with OpenSSL, for the local endpoint; a public CA (through Certificate Manager) on AWS |
| Token issuer | Amazon Cognito |
| Component that enforces the permission | The API, before it runs the requested action |

One protected call, step by step (a reviewer reads a report)

| Step | From to | What happens |
|---|---|---|
| 1 | Client to Cognito | The user signs in and the client gets an access token (see "User identity and access"). |
| 2 | Client to API | TLS handshake: the API presents its certificate and the **client** verifies it (see "Server identity"). If the check fails, no request is sent. |
| 3 | Client to API | `GET /teams/team-1/batches/shift-01/report` with the header `Authorization: Bearer <access token>`, over the encrypted connection. |
| 4 | API | Validates the token: signature (using Cognito's public keys, which it has downloaded and keeps), issuer, expiry, token type and client. |
| 5 | API | Checks permission: the role must allow the action (matrix 2.1) and, for a night operator, the team in the token must equal `team_id` in the URL. |
| 6 | API to MySQL | Reads the report (TCP 3306, internal) and answers `200`. |

**Server identity**

- Local endpoint: `https://nightshift.local:8443`, mapped to the local machine.
- The private CA is created with OpenSSL: a CA key and a self-signed CA certificate, then a server key and a server certificate signed by that CA. The server certificate lists `nightshift.local` as its name (a Subject Alternative Name).

| What the client checks | How |
|---|---|
| Chain | The server certificate is signed by the NightShift Local CA, whose certificate the client already has in its trust store. The CA is not contacted during the connection. |
| Validity period | Today is between the certificate's "not before" and "not after" dates. Example: 90 days for the server certificate and 1 year for the CA. |
| Hostname | The name the client asked for (`nightshift.local`) is one of the names in the certificate. |

A client that does not trust the CA, or asks for another name, rejects the connection. Private keys never leave their owner and are never committed to Git. On AWS the load balancer uses a certificate from Certificate Manager issued by a public CA that clients already trust.

**User identity and access (OpenID Connect)**
OpenID Connect adds "who the user is" on top of OAuth 2.0, which handles "what the user may call". The sign-in uses the authorization code flow:

| Step | What happens |
|---|---|
| 1 | The client sends the user to Cognito's hosted sign-in page, asking for the `openid` scope. |
| 2 | The user signs in there. The password never reaches the client or the API. |
| 3 | Cognito sends the user back to the client with a one-time authorization code. |
| 4 | The client exchanges the code at Cognito's token endpoint and receives an ID token and an access token. |
| 5 | The client sends the access token to the API in the `Authorization` header. |

Roles and teams come from Cognito groups: `operator-team-1` to `operator-team-10`, `reviewer` and `auditor`. The groups appear in the access token as the claim `cognito:groups` (check this in the Cognito documentation). The API takes the team from the group name of a night operator.

**Permission enforcement**
The API enforces permissions. If the token is missing or invalid it answers `401`; if the user is authenticated but the role or team does not allow the action, it answers `403`. Which role may do what is defined in matrix 2.1. Every denied request is recorded as an audit event; when there is no valid token, the actor is recorded as `anonymous`.

## 4. Infrastructure under different loads

**Assumptions for the estimates.**
The following values are assumptions used to compare different workloads. They are estimates, not measured AWS performance results.

- Time window: 1 hour. Batches arrive during the hour and reports must be published before 08:00. One such window per day.
- Fixed batch size: 1,000 readings, about 46 KB (from `08-multi-100000.json`).
- Processing time: assume one worker takes approximately 0.1 seconds to validate and publish one batch (10 batches per second).
- Storage: each stored reading takes about 100 bytes, including its index. The original batch is also kept in `raw_payload` (about 46 KB per batch). Everything is kept for 12 months.
- All figures are estimates and actual performance would need to be tested.

**Baseline.** 
Application Load Balancer, 2 API tasks and 2 worker tasks on ECS Fargate, and one RDS for MySQL instance. Two tasks provide availability and additional processing capacity.

**Load table.**

| Batches per hour | Rate | Data per hour | Likely bottleneck | Resources needed |
|---|---|---|---|---|
| 1 | 0.0003 per second | 46 KB, 1,000 rows | None. Fixed costs dominate (load balancer, NAT gateway, RDS idle) | Baseline |
| 5 (a few) | 0.0014 per second | 230 KB, 5,000 rows | None | Baseline |
| 50 (tens) | 0.014 per second | 2.3 MB, 50,000 rows | None | Baseline |
| 500 (hundreds) | 0.14 per second | 23 MB, 500,000 rows | None | Baseline |
| 5,000 (thousands) | 1.4 per second | 230 MB of input data per hour; stored: 500 MB of readings plus 230 MB of original payload | No clear bottleneck under the assumed worker capacity; database performance must be benchmarked | Baseline with more RDS storage; about 266 GB stored per year |
| 5,000,000 (millions) | 1,400 per second | 230 GB of input data per hour; stored: 500 GB of readings plus 230 GB of original payload | The single MySQL writer, storage and database write throughput; about 64 MB/s of input data | Not feasible as designed: about 140 workers in total and about 266 TB stored per year |

**Baseline against an alternative.** The alternative is S3 + SQS + DynamoDB.

| Criterion | Baseline: MySQL on RDS | Alternative: S3 + SQS + DynamoDB |
|---|---|---|
| Atomic publication | One transaction saves readings, report, state and audit event | No single transaction covers S3 and DynamoDB. DynamoDB transactions support up to 100 actions and 4 MB, so the 1,000 readings would be stored in S3, while the report and state would be written together in DynamoDB. |
| Lease and retry | `lease_until` column and a guarded `UPDATE` | The SQS visibility timeout temporarily hides the message while it is being processed; if it is not deleted, it becomes visible again. |
| Original evidence | `raw_payload` in MySQL | Original payload stored as an S3 object, with optional Object Lock protection |
| Cost at low load | Fixed monthly cost even when idle (RDS, NAT gateway, load balancer) | S3, SQS and DynamoDB have usage-based costs, but shared infrastructure (Fargate, load balancer and NAT Gateway) still has fixed costs |
| Scale | Bigger instance, one writer | SQS handles queued messages, while DynamoDB on-demand capacity can scale with request traffic |
| Operation | Simple: one database | More services and permissions to configure |

At 100 batches per shift, both options would work. I choose the baseline because it keeps the readings, report, processing state and audit event in one database, making consistency and recovery easier to manage. The alternative could be cheaper at very low usage and scale further, but it introduces more services and a more complex design. I would consider moving to it when the workload grows beyond what a single MySQL instance can handle efficiently.

**When to change the infrastructure, and what it costs.**

| Signal | Threshold | Change | Cost of the change |
|---|---|---|---|
| Time a batch waits in `received` | More than 5 minutes | Add worker tasks | Small, grows linearly with the number of tasks |
| API latency at peak | 95th percentile above 1 s | Add API tasks | Small, linear |
| RDS CPU or disk activity | Above 70% for a long time | Bigger instance class | A step up, roughly proportional to the instance size |
| RDS storage | Above 80% full | Increase storage | Cost per extra GB |
| Availability | The database must survive the loss of a zone | RDS Multi-AZ | Roughly doubles the database cost |
| Volume | Around 20,000 batches per hour (initial testing threshold) | Move to S3 + SQS + DynamoDB, or split the data by team | Engineering time to redesign, then pay-per-use cost |

**Monthly cost** (AWS Pricing Calculator, one region):
- Baseline (Single-AZ): approximately **$123.74/month**.
- Baseline with Multi-AZ: approximately **$151.83/month**.
- Alternative (S3 + SQS + DynamoDB): approximately **$95.75/month**.

The alternative is approximately $27.99/month cheaper than the Single-AZ baseline at the estimated design workload. Configuration used: region **EU (Spain)**; 1 Application Load Balancer; 1 NAT Gateway; 4 Fargate tasks (2 API and 2 workers), each with **0.25 vCPU and 0.5 GB memory**; RDS for MySQL **db.t4g.small** with **20 GB storage**. Cognito, ECR, Secrets Manager and CloudWatch Logs are not included.

## 5. Acceptance plan
Each case gives the input, the action, the expected output and the observation I would use to judge the result.

**Test setup.** One test user per team (`operator-team-1` to `operator-team-10`), one `reviewer` and one `auditor`. The client trusts the private CA (`ca.crt`). For the recovery cases the lease is shortened to about 20 seconds and the worker has a test-only pause before its final transaction, so it can be stopped at that point.

### 5.1 Batch results

| ID | Case | Input | Action | Expected output | Observation used to judge |
|---|---|---|---|---|---|
| A1 | Threshold example | Night operator of `team-1`. Batch `shift-01` with `r1` 7.9, `r2` 8.0, `r3` 8.1 | `POST` the batch, wait until the state is `published`, then `GET` the report | `202`, then a report for `team-1` / `shift-01`, rule `v1`, with the artifact version, 1 normal, 2 alerts, alert IDs `r2` and `r3` | The report JSON below; one row in `reports`; audit events `stored` and `published` |
| A2 | Overlapping submissions | `04-multi-5.json`: batch `multi-5` for five teams, one reading each: `team-1` r1 7.9, `team-2` r2 8.0, `team-3` r3 8.1, `team-4` r4 0.0, `team-5` r5 6.4 | Submit the five at the same time (five parallel requests, each with its own team's token), wait until all are `published`, read each report | Five reports under `multi-5`, one per team. Alerts only for `team-2` (`r2`) and `team-3` (`r3`); the other three have 0 alerts | Five `GET` responses with the counts; the query `SELECT COUNT(*) FROM reports WHERE batch_id = 'multi-5'` returns 5; no report contains another team's reading |
| A3 | Replay of one team's batch | Same `team-2` batch as A2, sent again | `POST` the same batch, then `POST .../retry` | Submit answers `409`; retry answers `200` with the existing report. The report is unchanged and there are still 5 reports | The report before and after is identical (same counts, alert IDs and `published_at`); the count query still returns 5; audit events `duplicate` and `already_published` |
| A4 | Design workload | `08-multi-100000.json`: 100 batches of 1,000 readings across 10 teams | Submit all batches, in groups of 10, one per team | 100 reports, 100,000 readings stored and 8,026 alerts; all published before 08:00 | SQL counts match the expected totals; all reports are published within the deadline |

Expected report for A1:

```
{
  "team_id": "team-1",
  "batch_id": "shift-01",
  "rule_version": "v1",
  "artifact_version": "<version of the runnable artifact>",
  "counts": {"normal": 1, "alert": 2},
  "alert_ids": ["r2", "r3"]
}
```

### 5.2 Recovery

| ID | Case | Input | Action | Expected output | Observation used to judge |
|---|---|---|---|---|---|
| B1 | Interruption before publication, then retry | Batch `shift-01` of `team-1` (as A1) | Submit it. When the state is `processing`, stop the worker at the test pause, before the commit. Retry at once. Wait for the lease to expire. Retry again | After the stop: state `processing`, the report returns `404`, and no rows exist in `readings` or `reports` for the batch. The first retry answers `200` (ignored, lease still valid). The second answers `202`; another worker publishes the batch. In the end there is one correct report: 1 normal, 2 alerts, `r2` and `r3` | The status responses in order; `SELECT COUNT(*) FROM reports WHERE team_id = 'team-1' AND batch_id = 'shift-01'` returns 1 at the end and 0 after the stop; audit events in order: `stored`, `ignored`, `requeued`, `published` |
| B2 | Report retrievable after worker replacement | The published report of B1 | Remove and recreate the worker container. Then restart the MySQL container | The report is still there and identical | `GET` the report before and after: same JSON; the `reports` row is unchanged (the data is on the MySQL volume, not in the worker) |
| B3 | Malformed batch | Three batches for `team-1`: one with `vibration_mm_s` of -1.0, one with `"alto"`, one with a repeated `reading_id` | Submit each one, wait, then `GET` its status, its report and send a retry | Each submit answers `202`. Each ends in state `rejected` with a diagnostic that names the broken rule and the `reading_id`, without readings. The report answers `404`. The retry answers `409` | Status JSON with the diagnostic; no rows in `reports` or `readings` for these batches; audit event `rejected` for each |

### 5.3 Access and audit

**Every role-action pair** (the batch is published, and `team-1` is the operator's own team). Each `403` also writes an audit event with outcome `denied`.

| Action | Night operator, own team | Night operator, other team | Reviewer | Auditor |
|---|---|---|---|---|
| Submit a batch | `202` | `403` (instead of 404) | `403` | `403` |
| Retry a batch | `202` or `200` | `403` | `403` | `403` |
| Check batch status | `200` | `403` | `403` | `200` |
| Read a report | `200` | `403` | `200` | `200` |
| Acknowledge a report | `403` | `403` | `201` the first time | `403` |
| Read audit events | `403` | `403` | `403` | `200` |
| Read original evidence | `403` | `403` | `403` | `200` |

The unattended worker is not an API caller, so it has no HTTP result: its permissions are covered by B1 to B3.

| ID | Case | Input | Action | Expected output | Observation used to judge |
|---|---|---|---|---|---|
| C1 | Role-action pairs | One token per user of the setup | Try every pair of the table above, with `team-1` and `team-2` batches | Exactly the statuses in the table | One status code per attempt compared with the table; one `denied` event per `403` |
| C2 | Trusted TLS | Client with `ca.crt`, valid token | `curl --cacert ca.crt https://nightshift.local:8443/...` | The TLS connection is established and the API answers as in C1 | Response status |
| C3 | Untrusted TLS: unknown CA | Client without `ca.crt` | The same request, without `--cacert` | The client rejects the certificate (chain not trusted). No HTTP response | The client's error message; the API log shows no request; no audit event, because the request never reaches the API |
| C4 | Untrusted TLS: wrong name and expired certificate | Client with `ca.crt` | Ask for `https://127.0.0.1:8443/...`, then start the server with an already expired test certificate and repeat | Both are rejected: name mismatch, then validity period | The client's error messages; no HTTP response |
| C5 | Missing or invalid token | A request without `Authorization`, and one with a tampered token | `GET` a report in each way | `401` for both | Status code; audit events with outcome `denied` and actor `anonymous` |
| C6 | Denied sign-off, then authorised | Published report of `team-1` / `shift-01` | The `team-1` operator sends `POST .../ack`; then the reviewer does the same | `403` for the operator; `201` for the reviewer | After the first call, no row in `acknowledgements`. After the second, one row with the reviewer's ID and time. Audit events in order: `denied`, `created` |
| C7 | Sign-off before publication | A batch still in `received` or `processing` | The reviewer sends `POST .../ack` | `409`; no acknowledgement | No row in `acknowledgements`; audit event `refused` |
| C8 | Repeated sign-off | The report of C6, already acknowledged | The reviewer sends `POST .../ack` again | `200`; still one acknowledgement | `SELECT COUNT(*) FROM acknowledgements WHERE team_id = 'team-1' AND batch_id = 'shift-01'` returns 1; audit event `repeated` |
| C9 | What the auditor can see | Auditor token | `GET /audit-events?team_id=team-1&batch_id=shift-01`, `GET .../evidence`, and an attempt to change or delete an event or the evidence | The events of C6 and C8 in order (`stored`, `published`, `denied`, `created`, `repeated`), each with time, team, actor, action, batch, outcome and `evidence_sha256`. The original batch is returned unchanged. Any attempt to change or delete is refused (`403`, or the method does not exist) | The events contain no tokens, passwords or reading values (a search for them finds nothing). The SHA-256 of the evidence returned equals `evidence_sha256` in the events |

## 6. Checkpoint

**Date:** 6 December 2026

- **Expectation:** the design would be consistent from the role matrix to the acceptance plan, using the supplied data.
- **Observation:** a review found contradictions between sections (the AWS design in 3.3.2 differed from 3.5, and the CA was shown as called by the API in 3.6) and missing details (where roles and teams come from).
- **Evidence:** sections 3.3.2, 3.5 and 3.6 were rewritten to match; the numbers in section 4 were checked against `08-multi-100000.json` (100 batches, 100,000 readings, 8,026 alerts).
- **Decision:** MySQL on RDS behind a load balancer, with Fargate tasks and Cognito as token issuer in both environments.
- **Next step:** do the Phase 2 lab and record real evidence.

## 7. AI use

AIAS Level 3 (AI collaboration).

- **Tool:** Claude (Anthropic), in the claude.ai chat.
- **What it helped with:** explaining the brief, proposing a GitHub structure, suggesting possible decisions, creating the text diagrams, improving the wording and clarity of the document, and reviewing it for contradictions between sections.
- **How I checked the result:** I compared each section with the brief, asked for explanations of the suggestions and checked that they were consistent with the project requirements.
- **What I changed or accepted:** I wrote my own versions of section 1, 2, 4,5 and of 3.1 and 3.2, and my own first versions of 3.3 to 3.6; the final 3.3 to 3.6 were rewritten with Claude to make them consistent, and I reviewed and accepted them. I reviewed the suggestions against the project requirements, checked the calculations and technical decisions, and made the final decisions about what to change or keep. I take responsibility for the final work and have only included content that I have reviewed and understood.
  
