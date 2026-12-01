# NetSuite HR Update

Everything about the "NetSuite HR Update" app (`79e11053-…`), the product app: its objects
(§1.1), its BPMN processes and what they did in this stack (§1 to §10), who can see what
(§11), the cross-entity principal change (§12), and Global HR Update,
the separate web app that sends change requests into it (§13), and the team assignment
requests that staff send from it (§14, GitHub global-hr-update#530). The HR Teams
widget's code is in [hrteams-widget.md](plugins/hrteams-widget.md); its §6 also describes how this
app wires the widget (objects, data collections, settings), so the two pages overlap a
little on purpose. How the engine works in general is in [processes.md](core/processes.md).

Sources: the definitions through the browser factory, runs and forms from
`appbuilder-admin`.`SITE_PROCESS_INSTANCE` and `SITE_PROCESS_FORM` (read-only SQL, §5), and
test runs in this stack. Each part says which version of a definition it describes.

---

## 1. Overview

| Process (label / definition name) | Starts when | Purpose |
|---|---|---|
| Updated Assignments | a **Team Assignment** (NetSuite `customrecord_ccc_team_assignment`) is **updated** | Bookkeeping in `history`, then notify HR. The 41-element version also moves a principal assignment between entities with approval (§2.4) |
| Principal Change Approval (first named "cache-principal-change approval") | a `cache-principal-change` row is **added** (by the HR Teams widget) | The cross-entity principal move, with approval (§12) |
| Team Assignment Request | a `team-assignment` row is **added** (by Global HR Update) | Put a staff member's team assignment request in the inbox of their entity's HR Generalists (§14) |
| New Assignments | a Team Assignment is **added** | Nothing, on purpose: switched off by leaving Start unconnected (§3) |
| New Submission | a local `employee` row is **added** | Mark it pending, send it to the external approval site, clear the flag |
| Updated Submission / `external_approval` | a local `employee` row is **updated** | Same, only when it is **not** already pending |
| Test | | Empty |

Triggers fire for NetSuite objects too: appbuilder's `model-post` / `model-update` register
the trigger with no NetSuite exception (`developer/appbuilder/handlers/model-post.js:248-270`).
So every save the HR Teams chart makes (create, move, end, edit an assignment) starts one of
the assignment processes; team, RC, responsibility and supervisor writes start none
([hrteams-widget.md §7.8](plugins/hrteams-widget.md#78-what-each-feature-writes)). Writes made by process tasks (InsertRecord, queries) do not fire
triggers ([processes.md §4](core/processes.md#4-lifecycle-triggers-from-data-changes)).

### 1.1 Objects

| Kind | Class | Objects | Data lives in |
|---|---|---|---|
| AppBuilder (local) object | `ABObject` | `employee`, `entity`, `history`, `cache-principal-change` (§12.3), `team-assignment` (§14), `site user` | MariaDB, the tenant database |
| NetSuite API object | `ABObjectApiNetsuite` (`isAPI`, `isNetsuite`) | NS Entity, NS Employee Record, Team, Team Assignment, Team Responsibility, Team Strategy, Responsibility Centre, Role Type and the custom lists | NetSuite (REST record API + SuiteQL), primary key `id` |

`entity` vs `NS Entity`: `entity` is the local copy (plus the HR user links, §11); `NS
Entity` is the live NetSuite `subsidiary` record. They are linked one-to-one by the `NS
Entity` connect field. Verified from the definitions on 2026-10-02.

Table names are stored per object: `AB_GlobalHRUpdate_employee` and
`AB_GlobalHRUpdate_entity` (the app's earlier name), `AB_NetSuiteHRUpdate_history`,
`AB_NetSuiteHRUpdate_cacheprincipalchange`, `AB_NetSuiteHRUpdate_teamassignment`. Global HR Update writes `employee` and fills
`entity` and its HR users (§13.2).
What each object means to the HR Teams chart:
[hrteams-widget.md §6.2](plugins/hrteams-widget.md#62-objects).

---

## 2. Updated Assignments

There are two versions, and they need different HR Teams code (§2.4):

| Version | Runs with | Where |
|---|---|---|
| 41 elements, with the cross-entity part and its reason Form (§9) | HR Teams `master` (1.0.25 on staging, 1.0.21 on production, checked 2026-11-04), which waits for that Form (from 1.0.23 for up to 2 minutes) | **In this tenant**, for the GitHub #537 tests; staging and production are assumed to run it too (not checked) |
| 17 elements, without the cross-entity part (below) | HR Teams `guy/enhancements` (§12) | Saved in [backups/definitions/updated-assignments-2026-10-30.json](../backups/definitions/updated-assignments-2026-10-30.json) |

The rest of this section describes the 17-element version.

This version has no cross-entity part: moving a principal between entities is the job of
"Principal Change Approval", which starts from a row the HR Teams widget writes (§12). The
41-element version is saved in
[backups/definitions/updated-assignments-2026-10-03.json](../backups/definitions/updated-assignments-2026-10-03.json),
and §9.4 and §9.5 describe its cross-entity blocks.

Flow, read from the diagram's sequence flows:

1. **Start** (Team Assignment updated).
2. **History bookkeeping:** Update the previous latest history → Insert a new latest
   history (InsertRecord) → Update `last_modified_datetime` in the history → Get
   `last_modified_datetime`.
3. **Collect context:** Employee ID in this entity → employee's email → entity ID → HR
   users in this entity → first name → last name → entity name.
4. Gateway **Is Principal Assignment?**
   - **No** → Approval "Notify of an Edited Assignment" (an inbox notice for this entity's
     HR) → End.
   - **Yes** → gateway **Do Date End have value?**
     - **Yes** (the principal assignment is being ended) → Approval "Notify of an End
       Principal Assignment" → End.
     - **No** → "Notify of an Edited Assignment" → End. In the 41-element version this
       branch is the cross-entity part instead: a hidden reason Form, the other entity's
       approval, and the end-and-copy writes (§9.4, §9.5).

Each of the three paths sends the expected notice (tested in this stack).

### 2.1 What the gateways and tasks really check

Read from the task settings (field ids resolved against the Team Assignment object):

- Both gateways test the **updated Team Assignment row** (the trigger data).
  "Is Principal Assignment?" = `custrecord_team_assign_is_principal` checked.
  "Do Date End have value?" is misnamed: **Yes** means `custrecord_team_assign_date_end`
  is today or earlier (the assignment has ended); **No** means it is empty or in the future.
- "Notify …" tasks are Approval tasks used as inbox notices with a Close button:
  "Notify of an Edited Assignment" and "Notify of an End Principal Assignment" go to this
  entity's HR.
- Issues of the 41-element version that this version does not have:
  PE11 (the hidden reason Form and the runs left waiting on it), PE13 (both Email tasks),
  PE14 and B25 (the recipients of "Ask Other Entity HR to Approve"), PE15 (the heavy
  plucks), PE16 (the wrong entity name on the approval form), PE17 ("Get Job Description"
  on the wrong field), and the dead `undefined.…` and `bbae3677-….EntityHRUsers`
  references.

### 2.2 How the HR Teams widget drives it

Every save the chart makes on an assignment (create, move, end, edit) starts one run. With
HR Teams `guy/enhancements` and the 17-element version, a principal change that needs the
other entity's approval saves **nothing** to NetSuite, so it starts no "Updated Assignments"
run: the widget writes a `cache-principal-change` row instead (§12.2).

With HR Teams `master` and the 41-element version (§2.4), the widget queues the reason
Form, saves principal = `"1"` (run **A**, which asks for the reason and the other HR's
approval) and then principal = `"0"` (run **B**, "Notify of an Edited Assignment"). One
"make principal" click makes two runs. The Form is a popup pushed to the requesting user
(`ab.task.userform`, [frontend.md §4.5](core/frontend.md#45-other-screens)) and makes no
inbox row; when the widget decides no approval is needed it hides that popup (PE11), so
each such save leaves one run waiting at the Form for good.

The widget decides with the HR user's own read rights. The HR scope does not restrict
Team Assignment or NS Employee Record (§11),
so a one-entity HR user still sees the other entity's records and the check works.

### 2.3 In plain words

Every edit of an assignment notifies this entity's HR; ending a principal assignment sends
the end notice instead. Making someone principal here while they are principal in another
entity is handled outside this process: the widget asks for a reason and the other
entity's HR approves or rejects it in "Principal Change Approval".

The Approval tasks named "Notify …" are used as inbox notices, not real approvals.

### 2.4 Switching versions in this tenant

Done on 2026-10-30 (to the 41-element version), with the owner's go-ahead:

1. Back up first. Every row of `appbuilder_definition` went to
   [backups/definitions/admin-tenant-definitions-2026-10-30.json](../backups/definitions/admin-tenant-definitions-2026-10-30.json)
   and the process with its 17 elements to `updated-assignments-2026-10-30.json`, read with
   a `SELECT JSON_OBJECT(...)` in the `db` container. NetSuite credentials in those rows are
   `ENV:` references, not values.
2. `POST /definition/import` (AB Designer's Import) does not work here: api_sails cannot
   write the upload to `/app/.tmp/uploads` (`EACCES`, known issues E13).
3. Write each row through the definition API instead, from a page of the portal's origin
   while logged in as a builder: `POST /definition/create` with `{id, name, type, json}` for
   the 24 rows the target version has and the tenant does not, then `PUT /definition/:id`
   with `{name, type, json}` for the rows that differ (two "Notify" tasks, then the process
   row last). `name` is `json.name`. Each call sends `definition.created` or
   `definition.updated`, and every service reloads the tenant's definitions on its next
   request. The 15 rows that were the same in both versions were not written.
4. Compare the rows with the backup afterwards (all 42 matched, and no other row changed).

The rows the 17-element version does not use stay in the tenant after a switch back unless
they are deleted (`DELETE /definition/:id`); no other definition refers to them.

---

## 3. New Assignments is switched off on purpose

**This is intended. Do not "fix" it.** The requirements changed: a new assignment no
longer leads to any follow-up action (repo owner, 2026-10-02). The process was switched off
by leaving its Start event without an outgoing sequence flow; the old tasks are still in
the diagram, unconnected.

What that looks like, so it is not mistaken for a bug: every Team Assignment create still
starts a run, which logs `StartEvent_1 : Start : Error: Configuration Error: Did not find
any outgoing flows for dID[StartEvent_1]` and is saved as **completed**. All 20 runs
between 2026-09-13 and 2026-09-22 did this.

The unconnected (old) flow, for reference: Is Principal Assignment? → Is Date Start on or
after today? → this entity's ID → its HR users → "Notify Success in App" → Email "Notify
Success" → End.

---

## 4. Submissions and the external approval site

New Submission: Start → Set to pending approval → External "Approve Changes" → Set to NOT
pending approval → End. Updated Submission (definition name `external_approval`) adds a
gateway "Check if pending approval" first: its **Yes** flow is `is_approval_pending`
unchecked (go on and ask for approval), its **No** flow is checked (End). So an update to a
row that is already waiting for approval starts nothing new. The label reads the other
way round; read from the definition on 2026-10-03.

The Global HR Update site is the approval web app behind the External task; see
§13.

The External task sends the user to
`https://localhost:23803/approve/{%= Start.data.netsuite_id %}?subsidiary={%= Start.data.entity_id %}`,
a separate approval web app that is **not in this repo** (port 23803, one above this
stack's `WEB_PORT`). The process waits until that site calls back. New Submission also
holds a second, unconnected External task with an empty URL (the designer warns "should
have another task after this one").

---

## 5. Test data and runs in this stack

**Counting runs and forms.** Run SQL with `npx env-cmd docker compose exec -T db sh -c
'mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < file.sql`. The two tables need an explicit
`COLLATE utf8mb3_general_ci` on the join, or MariaDB stops with "Illegal mix of collations":

```sql
USE `appbuilder-admin`;
SELECT d.name, i.status, COUNT(*) FROM SITE_PROCESS_INSTANCE i
  LEFT JOIN appbuilder_definition d
    ON d.id COLLATE utf8mb3_general_ci = i.processID COLLATE utf8mb3_general_ci
  GROUP BY d.name, i.status;
SELECT name, status, COUNT(*) FROM SITE_PROCESS_FORM GROUP BY name, status;
```

A run waiting at a hidden reason Form (§2.2) shows as `created` with no pending form. A run
whose Email task crashed (PE13) shows as `error` after all its data changes are done, so
`error` does not mean the change failed. Email tasks cannot send at all
([known-issues.md](known-issues.md) B1).

**Dynamic facts: test data left in this stack (checked 2026-12-01)**

- NetSuite Sandbox 3, all ended, so the people are "Unplaced" again:
  - assignment 57005 (employee 1748, AEP 1805, job title "Claude test (ended)");
  - assignments 57105 to 57108, 57405, 57406, 57505, 57605, 57705 to 57711 and 57805
    (employees 3126713 in PXY 2715 and 2286202 in PXR 4925, the cross-entity principal
    tests), all ended on 2026-10-03; 57905, 57906, 58005, 58006, 58007 and 58105 (the
    expiry tests), ended on 2026-10-03 and 2026-10-04;
  - Team Responsibilities 2403 and 2503 on assignment 28305 (employee 15414, Global HR
    Update's team request tests, §14).
- Tenant: HR Generalist test users hr.mock.aep (entity 1805), hr.mock.pxy (2715) and
  hr.mock.pxr (4925), with no password, and their `entity` rows; the finished runs and
  answered forms of those tests; the matching `history` rows.
- Tenant, principal-change tests on Andorra LDHR (41-element version): two approvals
  "Ask Other Entity HR to Approve" still pending for admin (and hr.mock.cni), for
  assignments 58905 and 58906. Approving one ends and creates Team Assignments in NetSuite
  (§9.5). One rejected run waits at "Notify Fails in App" for admin; 7 runs wait at the
  reason Form and 8 at "Notify of an Edited Assignment".
- HR Teams chart tests (as hr.mock.pxr): Team 20704 "Claude Test Team 2" (inactive, under
  Sent Abroad); assignments 57205 to 57211 and 57305 to 57309, all ended on 2026-10-03
  (57211 belongs to a "sent" staff member, the rest to employee 2286202); Team
  Responsibility 1903 (on 57210, ended 2026-10-03). In the tenant: about 15 unanswered
  notices in hr.mock.pxr's inbox and run `de60a886` waiting at the hidden Form.

---

## 6. Designer warnings on these processes

ABDesigner reports, among others: TaskServiceQuery "requires at least one Save operation"
on several query tasks (they only update values), Email "can not resolve the lane
participant for [.from]" on Notify Success and Notify Fails, Email "Notify Fails" "is
missing a message", and "No process Tasks defined" (Test). The query warnings are
expected for update-only tasks (inferred); the Email ones would matter once email works.
In the 37-element version "Updated Assignments" shows 2 issues and "Principal Change
Approval" shows 5, all of the "Save operation" kind (checked 2026-10-03).

---

## 9. "Updated Assignments", block by block

Read from the stored definitions (41 elements) with every id resolved to a name. Blocks are
in flow order. "Start" means the updated Team Assignment row (the trigger data). §9.4 and
§9.5 were removed later the same day and put back in this tenant on 2026-10-30 (§2); the
definitions are in
[backups/definitions/updated-assignments-2026-10-03.json](../backups/definitions/updated-assignments-2026-10-03.json).

### 9.1 Bookkeeping in `history`

| Block | Does |
|---|---|
| Update the previous latest history | `history` rows with `object_id` = Team Assignment, `record_id` = this assignment, `is_latest` on → first → set `is_latest` = 0 |
| Insert a new latest history (InsertRecord) | `object_id`, `record_id` = this assignment, `is_latest` = 1 |
| Update last_modified_datetime in the history | the latest row → `last_modified_datetime` = now |
| Get last_modified_datetime in the history | read it back as `last_modified_datetime` |

So `history` keeps, per assignment, one "latest" row with the time a change was last
processed. Its only reader is the "Submitted Timestamp" field of the "Notify of an Edited
Assignment" and "Notify of an End Principal Assignment" notices: nothing in this repo, the
HR Teams plugin or `../global-hr-update` reads the table (grep, 2026-10-03). The owner's
instruction is to leave it alone for now.

When two runs for the same assignment start in the same second, both insert a "latest"
row and one keeps the column's fixed default, `2026-01-26 21:00:23`: 2 of 21 records have
two "latest" rows (PE18). "Get last_modified_datetime" takes the first, so a notice can
show that stale date. 77 rows on 2026-10-03, all for Team Assignment.

### 9.2 Lookups for this assignment

Get Employee ID in this Entity → Get Employee's email in this Entity → Get Entity ID in
this Assignment → Get HR Users in this Entity (the `entity` row of this entity → its `User`
list, saved as `HRUsers`) → first name → last name → Get Entity Name in this Assignment.

### 9.3 The gateways

| Gateway | Yes | No |
|---|---|---|
| Is Principal Assignment? | `custrecord_team_assign_is_principal` checked | unchecked → "Notify of an Edited Assignment" (to `HRUsers`) → End |
| Do Date End have value? | end date ≤ today → "Notify of an End Principal Assignment" (to `HRUsers`) → End | end date empty or later than today → "Notify of an Edited Assignment" → End (until 2026-10-03: the cross-entity part) |
| Is Approved? (removed 2026-10-03) | the approval's answer is `approve` | `reject` |

### 9.4 The cross-entity part (only in the 41-element version)

| Block | Reads | Saves |
|---|---|---|
| Get Team Assignment IDs in other entities by Employee's email | NS Employee Records with this email, active → their assignments | `OtherAssignmentIDsInOtherEntity` (this entity's too) |
| Get Principal Assignment ID in other Entity | those assignments that are principal and current → first | `OtherEntityPrincipalAssignmentID` (may be one in this entity) |
| Get Entity Name By Principal Assignment ID | that assignment's entity | `PrincipalEntityName` |
| Form "Ask this User to confirm with the reason" | popup to the requesting user | the reason |
| Get Other Entity IDs by this Employee's Email | active employee records with this email, not this one → subsidiaries | `OtherEntityIDs` |
| Get Other Entity IDs by Principal Assignment | **every** current principal assignment except this one (no employee filter, PE14) → entities | `OtherEntityIDs` |
| Get HR Users in other Entities | `entity` rows in both lists, not this entity → `User` | `OtherEntityHRUsers` (empty when the first list has one entry, B25) |
| Approval "Ask Other Entity HR to Approve" | to `OtherEntityHRUsers` (and a dead `bbae3677-….EntityHRUsers`) | `approve` / `reject` |

Seen with the reasons answered:
for Keith Beyar (Andorra, principal at World Headquarters) the email lookup found three
other entities (`1314`, `2135`, `1`), for Ed Graham V fourteen; the principal lookup found
155 both times. The HR users are the local `entity` links among the entities in both
lists: admin (World Headquarters) for Keith, admin and hr.mock.cni (CNI) for Ed. Each
Approval carried its own reason and came 32 to 67 s after the answer. A rejected one goes
on to "Notify Fails in App" for the same users and waits there. The run's context holds
each user's whole row, `password` and `salt` included (S34). The Form writes no line to
the run's log.

### 9.5 After approval (only in the 41-element version)

| Block | Does |
|---|---|
| Get the other Entity ID / Job Title / Job Description / Employee ID / Team ID / Role Type ID in the other Entity | read the other entity's principal assignment. **"Get Job Description" filters on `custrecord_team_assign_job_desc` = the assignment id instead of `id`**, so it finds nothing (PE17) |
| End Principal Assignment in the other Entity | that assignment: end date = today |
| End this Assignments | the updated assignment: end date = today |
| Get this Assignments End Date | saves `EndDate` (today) |
| InsertRecord "Create New Assignment in the other Entity" | new Team Assignment: job title, job description, employee, team and role type from the other principal, entity = the other entity, begin = `EndDate`, `update_in_app` copied from Start; principal not set (false). Five of its values still list a dead `undefined.…` source before the live one |
| InsertRecord "Add this Principal Flag" | new Team Assignment copied from Start (job title, job description, employee, entity, team, role type, principal = Start's flag, `update_in_app`), begin = `EndDate` |
| Approval "Notify Success in App" | to `HRUsers` and `OtherEntityHRUsers`; shows the **old** assignment id (Start) |
| Email "Notify Success" | crashes (PE13) |

On rejection: "Notify Fails in App" (same recipients) → Email "Notify Fails" (crashes) → End.

### 9.6 The other processes, for completeness

- **New Assignments** (switched off, §3): besides the unconnected Start, its "Is Principal
  Assignment?" gateway has Yes and No flows with **no conditions** and a third flow with
  no label. Moot while it is off; it would need fixing before it is switched back on.
- **New Submission** and **Updated Submission**: §4.
- **Test**: empty.

---

## 10. Why a principal change is slow in the 41-element version

Measured on one cross-entity principal change (process_manager log, 2026-10-03), per
request:

| Part | Time | NetSuite queries |
|---|---|---|
| Run A, Save → reason form | 33 s | 38 |
| Run B (the `"0"` save) | 10 s | 20 |
| Run A, reason → approval form | 49 s | 18, plus 22 result pages for "by Principal Assignment" |
| Run A, approve → success notice | 32 s | 35 |

So about two minutes and over 110 NetSuite requests for one change, while the data it
really needs is two employee records, three assignments, two entity names and the local
HR users. Where it goes:

1. **One block carries one value.** A query block is find → first → pluck one field →
   save. Six fields of the same record take six blocks and six reads of the same row
   ("Get … in the other Entity" reads assignment 57105 six times).
2. **Following a connect field reads far more than the link.** `row_pluck`/`set_pluck` on
   a connect field re-reads the rows with that field populated, then reads the linked rows
   with `populate: true`, which loads **every** relation of the linked object; for a
   NetSuite object each relation is another SuiteQL query ([processes.md §7](core/processes.md#7-traps)
   trap 32). "Get Entity ID in this Assignment" read all assignments, teams, employees,
   responsibilities and departments of PXR to return `4925`.
3. **Many hops fetch an id the run already has.** The trigger row already carries the
   employee, entity, team and role type ids, yet "Get Employee ID in this Entity" and "Get
   Entity ID in this Assignment" read them again, each with the fan-out above.
4. **Two runs per change.** The widget saves `"1"` then `"0"` (§2.2); run B repeats the
   `history` bookkeeping and the lookups only to send "Notify of an Edited Assignment".
5. **Everything is sequential, and some reads are slow on their own**: the search by email
   took about 5 s.

The request that starts a run (`process_manager.trigger`) outlives the 5 s service
timeout, so the log shows "preventing duplicate request" every 5 s while it runs; the
resends are dropped and cost little.


### 10.1 With the 37-element version and the widget's dialog

The requester gets the reason dialog in about 3 s, the approval form reaches the other
HR's inbox about 0.5 s after the request is saved, and one run does the approved change
in the background (§12.10). Before approval the requester's browser makes about six
NetSuite reads in all. The approve step still writes two end dates and two new rows, and
the platform reads each written row back with every relation populated (R25), so its time
depends mostly on how fast NetSuite answers. An approve step longer than about 25 s also
shows `Request timed out.` and `EOVERTIME` developer errors in the process_manager log,
because the inbox answer waits for `process_manager.run` only about 25 s (PE22); the run
itself completes.

---

## 11. Who can see what (HR Generalists)

Moved here on 2026-10-04 from the page now called site-administration.md, where the
tenant-wide role and scope list stays
([site-administration.md §3](core/site-administration.md#3-users-roles-and-scopes-here)). How a
scope works is in [server-platform.md](core/server-platform.md) (`includeScopes`): the
rules of every scope of the user's roles are added to each read on the listed objects. Each
rule's `key` is a field id; a rule whose key is not a field of the object being read is
dropped without a warning (tested 2026-10-02,
[site-administration.md §3.1](core/site-administration.md#31-what-a-scope-does-tested-on-2026-10-02)).

The role **HR Generalists** (`39ae03d7`) has one scope, **Netsuite Entity**
(`387dba7d-…`):

| Objects | Rule |
|---|---|
| entity, employee, NS Entity, Team, Team Responsibility | Their entity column must be `in_query_field` of the query "entity and employee" |
| `cache-principal-change` | `entity_id` **or** `other_entity_id` `in_query_field` the same query: an HR user sees the requests where their entity is either side (tested as hr.mock.pxr and hr.mock.pxy, §12.3) |
| Team Assignment, NS Employee Record, Team Strategy, the strategy lists, Role Type, Responsibility List | No rule matches them, so the scope gives **full read access** (S35, D6) |

**This is the HR row-level security.** The query "entity and employee" (base object: the
local `entity` table) keeps the `entity` rows whose `User` field is the current user
(`is_current_user`). So an HR Generalist sees only the NetSuite entities an admin has
linked to them in the local `entity` table, **for the objects that have a rule**. Team
Assignments and NetSuite employee records of every entity stay readable: checked on
2026-10-03 as hr.mock.pxr (linked to PXR only), who could read the PXY employee record and
its principal assignment (S35). The HR Teams chart's cross-entity check depends on that
([hrteams-widget.md §6.5](plugins/hrteams-widget.md#65-what-happens-on-drag-and-drop)).

What the scope does not cover:

- **Process runs** read without scopes ([processes.md §7](core/processes.md#7-traps) trap 35):
  a run started by hr.mock.pxr read the PXY subsidiary's name (D6).
- **Writes** are not scope-checked (S22): the chart deletes request rows by id.
- **`populate`** is not scope-filtered (S37): the chart reads the other entity's team and
  entity names through a Team Assignment it can read (§12.2).

Here the `entity` table had one row, "World Headquarters" (entity 1), linked to admin; test
rows were added for 1805 AEP (hr.mock.aep, 2026-10-02), 2715 PXY (hr.mock.pxy), 4925 PXR
(hr.mock.pxr, both 2026-10-03) and 5451 "CNI - NS Track" (hr.mock.cni, 2026-10-05). Each row
is named with the subsidiary's NetSuite `name`, as the test rows before it. As hr.mock.cni,
NS Entity and `entity` each returned only 5451, and the chart drew CNI's teams. The mock
users have no password and are used through switcheroo
([testing.md §3.1](testing.md#31-acting-as-another-user-switcheroo)).
Production fills the name from the subsidiary's `fullname` instead
(`../global-hr-update/back-end/api/netsuite.js`, `fetchEntities()`). Admin
also holds System Admin → All Access, so admin sees every entity anyway (the rules of all
scopes are ORed, [server-platform.md §9](core/server-platform.md#9-traps) trap 14). Global HR
Update fills `entity` from NetSuite and its HR users from import scripts and Celigo
(§13.2).

Scopes do apply to NetSuite-backed objects (seen for NS Entity on 2026-10-02). Inferred, not
tested: an HR user with no `entity` row sees no teams.

The role **Core Finance** (`e32dbd38`) has the scope **Finance**: entity, NS Entity, Team
Assignment, Team, Responsibility Centre, Role Type, Team Responsibility and Responsibility
List, with the same query on entity and NS Entity only. HR Generalists do not get
Responsibility Centres (D5).

Other local data here (dynamic, checked 2026-10-03): `employee` has 2 rows, both
`is_approval_pending` (2 New Submission runs waiting on the external "Approve Changes");
`history` had 77 rows (§9.1).

---

## 12. The cross-entity principal change

**In short.** A person (one email) has one principal team assignment at a time, across
all entities. When an HR user makes someone principal while that person is principal in
another entity, the other entity's HR must approve. The HR Teams chart now saves the
request as one row of a local object, `cache-principal-change`, and changes nothing in
NetSuite. The process "Principal Change Approval" sends the approval to the other
entity's HR and, on Approve, checks NetSuite again and moves the principal: it ends both
assignments and creates the new pair. The HR users get a notice of the outcome, and an
open chart updates by itself. A request that nobody answers expires after 7 days (§12.9).
The requester waits about 3 s, the approval arrives at once, and an approved change takes
about 10 to 20 s in the background, depending on how fast NetSuite answers (§12.10). The
41-element version's costs are in §10.

Status (dynamic, checked 2026-12-01): built and tested in the local `admin` tenant
database only; the HR Teams code is on branch `guy/enhancements` (`cc217ce`), not on
`master`; what is left before production is in §12.8. The widget side (dialog, data collection, live
updates) is also in
[hrteams-widget.md §3](plugins/hrteams-widget.md#3-the-change-to-principal-flow).

Codes in parentheses, such as PE20, S37, W23 or B25, are entries in
[known-issues.md](known-issues.md). The test cases in §12.7 are numbered A1 to A10 and B1
to B17.

Design decisions (repo owner, 2026-10-03):

- The HR Teams plugin looks up, with NetSuite queries, the data the approval needs at the
  moment the HR user saves, and writes a copy of that joined data into **one local
  AppBuilder object** that works like a temporary cache. The process never dereferences
  NetSuite to build the request.
- New definitions in NetSuite HR Update are named with the prefix `cache-`. Reworking
  "Updated Assignments" is allowed.
- Plugin work goes on the HR Teams branch **`guy/enhancements`**.
- One pending change per person. Check NetSuite again before writing.
- The rule that needs approval uses the **org relation** (`custentity_ccc_org_relation`).
- Request rows are **deleted** once finished, so they take no space.
- Entity sync (`entity` and its HR users) is already handled well in production.
- 2026-10-04: the widget reads and writes the object through a **data collection**, so a
  second read or a reuse does not go back to the server (§12.3), and the process is named
  **"Principal Change Approval"**, because HR users see that name in the inbox (§12.4).
- 2026-10-04: a request **expires after 7 days**. Once it has, the approval window says
  so (a red line, Approve and Reject hidden, only Close), an answer changes nothing, and
  the HR who asked can send a new one (§12.9).

### 12.1 Who needs approval (unchanged)

Only where the work is done changed; the rules in `libs/CustomProcessTasks.js` `run()`
did not:

| Situation | Result |
|---|---|
| The team is External Support, or this person's record here is "Sent" (`custentity_ccc_org_relation` = 2) | Never principal |
| No record of the person (same email) in another entity, or records but no current principal there | Principal at once; a principal already in this entity is ended and copied as non-principal |
| A current principal in another entity, and the person's record **there** is "Sent" | The widget ends that principal at once and copies it there as non-principal; this one becomes principal; no approval |
| A current principal in another entity, and the record there is not "Sent" (Home, Received or empty) | **Needs approval** by the other entity's HR (§12.2) |

The table is for ticking Is Principal on an assignment (`run({ isChanging: true })`). A new
assignment, made by dropping a person onto a team (`run()`), follows the same rules with two
differences: it does not take the principal from another assignment in this entity, and
where the table says "Needs approval" it is saved as non-principal and no request is made.

If the person is principal in more than one other entity (bad data), the request names the
first one, as "Updated Assignments" used to.

### 12.2 The flow

1. The HR user ticks "Is Principal" in the edit form and saves. `run()` decides as in §12.1
   (about 2.7 s until the next step in the test).
2. When approval is needed, the widget (`_requestPrincipalChange()`):
   1. looks for a `pending` row with the same `employee_email` in its data collection
      (§12.3), without asking the server; if there is one that has not expired it says who
      asked, when, and when the request expires, and stops ("Already waiting for
      approval"); expired ones it deletes (§12.9);
   2. opens its own dialog, "Principal change needs approval", which names the other
      entity and asks for a **reason** (required). Other changes made in the same form wait
      with the request;
   3. meanwhile reads the other principal assignment once with
      `populate: [team, entity]` to get the other team's and entity's names, which the HR
      scope otherwise hides (S37);
   4. creates **one row** in `cache-principal-change` through that data collection, with
      status `pending` and `expires_on` 7 days ahead, and says the other entity's HR will
      get it in their inbox and when it expires.
      **NetSuite is not changed.** The old `"1"`-then-`"0"` saves, their two "Updated
      Assignments" runs and the hidden reason Form are gone.
3. The row starts the process **"Principal Change Approval"** (lifecycle trigger,
   "added"). The approval form reached the other HR's inbox **0.2 s** after the row was
   saved.
4. On **approve** of a request that has not expired (the gateway "Has the Request
   Expired?" comes first, §12.9), the process checks NetSuite again: the other assignment
   must still be principal and current, and this assignment must still be current. Then it
   ends both
   today, creates a non-principal copy of the other one there and a principal copy of this
   one here (with the values from the row, so other edits from the form are applied too),
   sets the row to `applied` and sends "Principal Change Applied" to both HR groups. If a
   check fails it sets `failed` and sends "Principal Change Not Applied", changing nothing.
5. On **reject**, it sets `rejected` and sends "Principal Change Rejected" to this entity's
   HR. NetSuite is untouched. Any answer to an **expired** request, Close or Approve, sets
   `expired` and sends "Principal Change Expired" to this entity's HR instead, also
   without touching NetSuite (§12.9).
6. The process engine cannot delete rows (PE20), so **the widget deletes** finished rows
   (`status` not `pending`) and expired ones, in two ways:
   - **live:** the server sends a row's changes to every browser that loaded or created
     it. When the process sets the status while a chart that holds the row is open,
     `_onPrincipalChangeUpdate()` deletes the row at once, shows the requester a short
     message ("Approved: … is now principal in …", "Rejected by the HR of …", or "Not
     applied: …"), and for an applied change that touches the entity on screen reloads
     the assignments and redraws the chart once nothing is open or loading
     (`_refreshWhenIdle()`);
   - **on load:** each refresh deletes the finished rows the data collection holds
     (`_removeFinishedPrincipalChanges()`), for requests that finished while no chart
     had them open. The HR scope shows a row to the HR of either entity, so whichever
     side opens the chart first cleans it up.

### 12.3 The object `cache-principal-change`

`cache-principal-change` (`044cda33-b858-47d0-851b-a106f149a15f`), table
`AB_NetSuiteHRUpdate_cacheprincipalchange`, in NetSuite HR Update. Plain fields only, no
connect fields, so nothing is dereferenced and `SITE_USER` gets no new relation (known
issue B22).
Ids are text. Free-text values are `LongText`, so a long NetSuite value cannot overflow.

| Group | Fields |
|---|---|
| Request | `status` (`pending`, `applied`, `rejected`, `failed`, `expired`), `reason`, `requested_by` (email), `expires_on` (date: the last UTC day the request is valid; since 2026-10-04) |
| This side | `assignment_id`, `employee_id`, `employee_email`, `employee_firstname`, `employee_lastname`, `entity_id`, `entity_name`, `team_id`, `team_name`, `role_type_id`, `job_title`, `job_description` |
| The principal now in the other entity | `other_assignment_id`, `other_employee_id`, `other_entity_id`, `other_entity_name`, `other_team_id`, `other_team_name`, `other_role_type_id`, `other_job_title`, `other_job_description` |

**The widget's data collection.** `DcContainer.init()` makes a runtime data collection
for the object (`createCustomDCByObjID(CACHE_PRINCIPAL_CHANGE_OBJECT_ID, {loadAll:
true})`, `DcContainer.list.principalChange`), like the widget's other data collections; it
is not saved as a definition. It is loaded once when the chart starts and not linked to
the entity, since a request belongs to two entities. The duplicate check, the create and
the cleanup all use it, so after that first load the chart asks the server about requests
only to create or delete one. Two limits, both checked in the code
(`appbuilder/utils/broadcast.js`, api_sails `api/lib/broadcastManager.js`): the server
sends changes to a room per **row** (`{tenant}-{row id}`), so rows that **others** create
after the chart loaded do not reach it; and a duplicate request that slips through that
gap is harmless, because the process re-checks NetSuite before it writes anything: if both
requests are approved, the second finds the principal already moved and ends as "Not
Applied".

The object id is hard-coded (`CACHE_PRINCIPAL_CHANGE_OBJECT_ID` in
`components/constants.js`), like the widget's other ids, so a production import must keep
it. If the object is missing, the chart still works and a change that needs approval says
"The object cache-principal-change is missing in this tenant."

**Scope.** The object is in the HR Generalists scope "Netsuite Entity"
(`387dba7d-…`) with two rules, `entity_id` and `other_entity_id` `in_query_field` the
query "entity and employee" (the entities of the current user), so an HR user sees the
rows where their entity is either side, and nothing else (tested as both mock users, §11).
The scope's own glue is "and", but the server takes only the rules that point at this
object's fields and joins them with "or" (`AppBuilder/platform/ABObject.js:394-399`), which
is why either side is enough.
Writes are not scope-checked (S22). The scope row is data, not a definition: an app import
does not carry it. The scope row before the change is saved in
[backups/definitions/netsuite-entity-scope-2026-10-03.json](../backups/definitions/netsuite-entity-scope-2026-10-03.json).

### 12.4 The process "Principal Change Approval"

`0d8b7f1a-b561-407d-a768-29f955ea387a`, 22 elements (19 until the expiry was added on
2026-10-04), built from the browser console (recipe
in [processes.md §6.1](core/processes.md#61-building-or-changing-a-process-from-the-browser-console)). First named
"cache-principal-change approval"; renamed on 2026-10-04 at the owner's request, because
the inbox shows the process **label** as the heading of its forms
(`platform_web/ui/portal_work_inbox.js:257`). The trigger is tied to the object's id, and
forms already in an inbox show the new name, since the inbox reads the label when it draws
them.

| Element | Does |
|---|---|
| Principal Change Requested | trigger: `cache-principal-change` added |
| Get HR Users in the Other Entity / in this Entity | local `entity` where `entity_id` **equals** the row's id → `User` (single value, so known issue B25 cannot happen) |
| Approve a Principal Team Assignment Change | Approval to the other entity's HR: request, person, "Principal from now on" and "Principal now" from the row; Approve / Reject. Since 2026-10-04 also "Please answer by <date> (UTC)", and once that date has passed a red line and only a Close button (§12.9) |
| Has the Request Expired? | `expires_on` before today (UTC): Yes; empty, today or later: No (§12.9) |
| Is Approved? | on the approval's response: Yes for Approve, No for anything else (Reject, or Close) |
| Check the Other Principal Is Still Current | Team Assignment `id` = `other_assignment_id`, principal, end empty or later than today |
| Check this Assignment Is Still Current | Team Assignment `id` = `assignment_id`, end empty or later than today |
| Are Both Still Current? | both values found (Yes) or not (No) |
| End the Principal Assignment in the Other Entity / End this Assignment | end date = today |
| Create the Non-Principal Copy in the Other Entity | other side's values from the row, begin today, principal 0 |
| Create the Principal Copy in this Entity | this side's values from the row, begin today, principal 1 |
| Mark the Request Applied / Failed / Rejected / Expired | the row's `status` |
| Principal Change Applied / Not Applied / Rejected / Expired | Approval tasks used as inbox notices with a Close button, like the app's other notices. Rejected and Expired go to this entity's HR, the others to both |

What a builder must know before editing it:

- **The two checks save their value under a task parameter named after the Team Assignment
  field id** (`079f04c9-…` for Is Principal, `99c2b2ec-…` for Internal ID). A gateway can
  only read a query task's output when the parameter name ends with the field's id
  (PE21, [processes.md §7](core/processes.md#7-traps) trap 36, proven in
  [processes.md §7.1](core/processes.md#71-seeing-trap-36-pe21)).
  Renaming the parameter to something readable breaks "Are Both Still Current?" without
  any error: it would always answer No, and every approved request would end as "Principal
  Change Not Applied".
- The designer shows 6 issues (5 before the expiry), "requires at least one Save
  operation", on the update-only query tasks. "Updated Assignments" has the same kind; they do no harm.
- Dates come from `ab-current-date`, which the server turns into its own (UTC) date, so
  before 07:00 in Thailand the date is yesterday's (W23, as before).

### 12.7 Full test plan

A manual run of the whole feature. Part A checks the rest of the chart; part B covers the
approval case. "Tested" marks steps already run in this stack.

#### 12.7.1 What the plan covers

1. **The approval case** (a principal in another entity, and the person's record there is
   not "Sent"): the whole of part B.
2. **"Notify of an Edited Assignment" on every save of a principal assignment that is not
   ended**: first principal, same-entity swap, the "Sent" case, editing another field of a
   principal assignment, moving it within its first day (PE11).
3. Everything else the chart writes, in part A: drag, move, Change Supervisor, end, the
   same-entity swap, the "Sent" case, the end notices, the notices for non-principal edits,
   teams, Responsibility Centres, responsibilities and the `history` bookkeeping.
4. Every chart load reads the request table once (one small local query), and charts
   delete finished requests.

#### 12.7.2 Setup

- Stack up; the browser must load the new plugin: hard refresh, or run
  `fetch("/assets/tenant/default/HRTeams.js?v=ecs", {cache: "reload"})` on the site first
  ([hrteams-widget.md §1.1](plugins/hrteams-widget.md#11-the-cache-busting-trap)).
- Two HR users, each linked to one entity in the local `entity` table: here hr.mock.pxy
  (PXY 2715) and hr.mock.pxr (PXR 4925); a third, hr.mock.cni (CNI 5451), for B12. Switch
  between them as admin with switcheroo
  ([testing.md §3.1](testing.md#31-acting-as-another-user-switcheroo)), or log in as real
  HR test users.
- A test person with active employee records in both entities under one email, org
  relation not "Sent" on either side: here 3126713 (PXY) and 2286202 (PXR), "Unplaced" in
  both after the tests.
- Test after 07:00 Thailand time: before that the server's "today" is still yesterday, so
  begin and end dates come out a day early (W23).
- Two browser sessions, one per HR user (§12.7.6), so that switching users cannot undo
  itself (R27).
- Where to look, read-only:

  ```bash
  q() { npx env-cmd docker compose exec -T db sh -c "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -e \"$1\" appbuilder-admin"; }
  q "SELECT uuid, status, assignment_id, other_assignment_id, created_at FROM AB_NetSuiteHRUpdate_cacheprincipalchange"
  q "SELECT uuid, status, created_at FROM SITE_PROCESS_INSTANCE WHERE processID='0d8b7f1a-b561-407d-a768-29f955ea387a' ORDER BY created_at DESC LIMIT 5"
  q "SELECT f.name, f.status, j.USER FROM SITE_PROCESS_FORM f JOIN AB_JOINMN_ProcessForm_USER_users j ON j.ProcessForm=f.uuid WHERE f.status='pending'"
  ```

  A run's steps are in `SITE_PROCESS_INSTANCE.log`; the NetSuite rows can be read from the
  browser console with the Team Assignment model.

#### 12.7.3 Part A: the rest of the chart

| # | Do | Expect |
|---|---|---|
| A1 | Drag the person from the data panel onto a team, as Member | Assignment created; principal if they have none anywhere. "New Assignments" runs and does nothing |
| A2 | Edit a field of a non-principal assignment | Saved; "Notify of an Edited Assignment" to this entity's HR |
| A3 | Edit a field of a principal assignment that is not ended | Saved; "Notify of an Edited Assignment" (**changed**, §12.7.1). Tested |
| A4 | Person principal in team T1 of this entity: tick Is Principal on their T2 assignment | Warning "already has a principal assignment in this entity", then T1 ends and gets a non-principal copy, T2 becomes principal; no approval |
| A5 | Person with no record in another entity: tick Is Principal | Principal at once |
| A6 | Other entity holds the principal and the person's record **there** is "Sent" | No approval: the chart ends that principal itself and makes this one principal. Not tested: needs such a person; changing an employee's org relation is outside what tests may write |
| A7 | The person's record **here** is "Sent", or the team is External Support | Principal is never set |
| A8 | End a principal assignment (the form needs a start date before today, W25) | "Notify of an End Principal Assignment" to this entity's HR. Tested |
| A9 | End a non-principal assignment | "Notify of an Edited Assignment". Tested |
| A10 | Drag a member to another team; Change Supervisor dialog | As before ([hrteams-widget.md §6.5](plugins/hrteams-widget.md#65-what-happens-on-drag-and-drop)) |

#### 12.7.4 Part B: the approval case

Start: the person is principal in PXY and has a non-principal assignment in PXR.

| # | Do (as) | Expect |
|---|---|---|
| B1 | Edit the PXR assignment, tick Is Principal, Save (PXR HR) | "Caution: Creating New Assignment" first if the assignment is over a day old; then "Principal change needs approval", naming PXY within a few seconds. NetSuite unchanged. Tested |
| B2 | Send with no reason | Refused, "Please enter a reason". Tested |
| B3 | Cancel instead | Dialog closes; no request, no NetSuite change, card unchanged |
| B4 | Type a reason, Send | "Sent for approval"; one `pending` row; "Approve a Principal Team Assignment Change" in PXY HR's inbox under "Principal Change Approval"; no "Updated Assignments" run. Tested |
| B5 | Try again for the same person | "Already waiting for approval", with who asked, when, and when it expires; no dialog. Tested |
| B6 | Open the inbox form (PXY HR) | Request (asked by, reason), person, "Principal from now on" (PXR entity, team, job title), "Principal now" (PXY entity, team, job title). Tested |
| B7 | Approve | In about 10 to 20 s (§12.10): the PXY principal and the PXR assignment end today; a non-principal copy in PXY and a principal copy in PXR start today; row `applied`; "Principal Change Applied" to both HR groups. PXR HR's open chart shows "Approved: … is now principal in PXR.", redraws with the new principal and deletes the row. Tested; again on 2026-10-04 after the expiry was added (§12.9) |
| B8 | Reject instead | "Principal Change Rejected" to PXR HR; NetSuite unchanged; row `rejected`, deleted by the next chart that holds it. Tested |
| B9 | While B4's request waits, end the PXY principal (or the PXR assignment); then approve | "Are Both Still Current?" No; row `failed`; "Principal Change Not Applied" to both; nothing written. Only tested with made-up ids |
| B10 | In B1, also change the job title | On approval the new PXR principal has the new title; on rejection nothing changes |
| B11 | Answer while no chart is open | The row keeps its final status until a chart of either entity loads, which deletes it. Tested |
| B12 | Optional: as the HR of a third entity, read the request table | Sees nothing (scope). Not tested; a third HR user exists: hr.mock.cni (CNI 5451) |
| B13 | Optional: a person with records in three entities | Only the HR of the entity that holds the principal is asked (before: known issues B25, PE14). Not tested: needs such a person |
| B14 | An expired request: make one through the model with a past `expires_on` (the widget always sets 7 days ahead; changing the row later does not change the copy the process and the form keep) | The other HR's window shows the red line and only Close. Tested 2026-10-04 |
| B15 | Close it, or answer Approve through `PUT /process/inbox/<id>` | `expired`; "Principal Change Expired" to this entity's HR; NetSuite unchanged. Tested |
| B16 | With an expired request pending for the person, try again | No "Already waiting": the reason dialog opens and the expired row is deleted. Tested |
| B17 | Open a chart of either entity while an expired request is pending | The chart deletes the row. Tested |

#### 12.7.5 Afterwards

End the test assignments with a `"YYYY-MM-DD"` end date (through the model if they started
today, W25), close the notices the runs left, and check that the request table is empty and
no form is pending (§12.7.2 queries).

#### 12.7.6 Doing it by hand

- **Use two separate browser sessions**, for example a normal window for the HR who asks
  (hr.mock.pxr) and a private window for the HR who approves (hr.mock.pxy), each logged
  in as admin and switched to its mock user. Switching one session back and forth while a
  chart is open in another tab can be undone by that tab (R27).
- Put the test person in the teams with the chart itself: "Staff Assignment" → drag the
  person from Unplaced onto a team's Member section; for the PXY principal, double-click
  the card, tick Is Principal and Save (no approval is needed while there is no principal
  in another entity).
- The expiry cases (B14 to B17) need a request whose `expires_on` has passed. Console
  helpers, checked on 2026-10-04 (run them on any page of the site, in the session named):

  ```js
  const CACHE = "044cda33-b858-47d0-851b-a106f149a15f";
  // List the pending requests this user can see (any session).
  const pending = encodeURIComponent(JSON.stringify({ glue: "and",
     rules: [{ key: "status", rule: "equals", value: "pending" }] }));
  (await fetch(`/app_builder/model/${CACHE}?where=${pending}&skipPack=true`).then((r) => r.json()))
     .data.data.map((x) => `${x.uuid} ${x.status} ${x.employee_email} ${String(x.expires_on).slice(0, 10)}`);

  // B14: a request that expired already (asking side, in the portal; no NetSuite step runs for it).
  await AB.objectByID(CACHE).model().create({
     status: "pending", reason: "Manual expiry test", requested_by: "manual.test@example.invalid",
     employee_email: "expiry.manual@example.invalid", employee_firstname: "Expiry",
     employee_lastname: "Manual", entity_id: "4925", entity_name: "PXR",
     other_entity_id: "2715", other_entity_name: "PXY", assignment_id: "0",
     other_assignment_id: "0", expires_on: "2026-09-30",
  });

  // B16: let a real request expire now (asking side; uuid from the list above).
  await fetch(`/app_builder/model/${CACHE}/<uuid>`, { method: "PUT",
     headers: { "Content-Type": "application/json" },
     body: JSON.stringify({ expires_on: "2026-09-30" }) }).then((r) => r.status);

  // B15 through the API: answer Approve without the window (approving side).
  const f = (await fetch("/process/inbox").then((r) => r.json())).data.find((x) =>
     x.name == "Approve a Principal Team Assignment Change" &&
     JSON.stringify(x.data).includes("Manual expiry test"));
  await fetch(`/process/inbox/${f.uuid}`, { method: "PUT",
     headers: { "Content-Type": "application/json" },
     body: JSON.stringify({ response: "approve" }) }).then((r) => r.status);
  ```

  A request expired by hand (B16) keeps its old date in the approval window and in the
  process, which copied the row when it started; reject that window afterwards, or an
  Approve would still apply it.
- Any chart load deletes expired requests (B17), so after B14 the list may already be
  empty; the approval form stays in the other HR's inbox all the same.

### 12.8 Before this reaches production

1. Commit the HR Teams changes on `guy/enhancements` (six files; `components/utils.js` and
   `components/data_panel/rcDataPanel.js` carry `master`'s fix for the stuck "Please wait"
   card) and release the plugin, with the owner's go-ahead.
2. Move the definitions: the object, its 25 fields (`expires_on` included) and the
   process (new, 22 elements), and "Updated
   Assignments" (changed, 24 elements deleted). How definitions reach production is not
   documented here yet (an exported app JSON, as `appbuilder_global_hr_update.json` in
   Global HR Update suggests?). The object id must stay `044cda33-…`.
3. Add the object and its two rules to the "Netsuite Entity" scope in Site Administration
   (§12.3, §11); an import does not do it.
4. Release the plugin and the definitions together: the new plugin does not hide the old
   reason Form, and the old process raises it.
5. Finish or cancel any pending "Ask Other Entity HR to Approve" form first; the new
   version has no such element, so answering it would fail.
6. A row stays `pending` if its run fails half way (for example a NetSuite error during the
   writes), if nobody ever answers, or if nobody receives the approval. The approval goes
   to the HR users linked to the other entity's row in the local `entity` table (one row
   per entity, `entity_id` unique; the users in `AB_JOINMN_entity_USER_User`). With no row
   or no linked user the form is created for nobody, without a warning, and the run waits
   forever (PE23). Here only 5 entities have a row (1, 1805, 2715, 4925, 5451), with one
   HR user each. A pending row blocks new requests for the person for 7 days at most and then expires
   (§12.9, D9). The run
   itself still waits, and the process has no error branch to clean up after itself.

### 12.9 Expiry after 7 days

Asked for by the owner on 2026-10-04: a request that nobody answers (for example because
nobody received it, PE23) must not block the person for good, and an answer that comes too
late must change nothing. Built and tested the same day; the widget part is in `cc217ce`
on HR Teams `guy/enhancements` (C9), the definitions only in the local tenant (C10). The definitions before the change are in
[backups/definitions/principal-change-approval-2026-10-04.json](../backups/definitions/principal-change-approval-2026-10-04.json)
and [backups/definitions/cache-principal-change-2026-10-04.json](../backups/definitions/cache-principal-change-2026-10-04.json).

**How it works**

- **The date.** The widget writes `expires_on` = today + 7 days when it creates a request.
  Days are UTC days, the days the server's gateway counts in: a request sent on 2026-10-04
  at 06:10 in Thailand (still 2026-10-03 in UTC) is valid through 2026-10-10 and expires
  when 2026-10-11 begins in UTC, at 07:00 in Thailand. The 7 is
  `PRINCIPAL_CHANGE_EXPIRY_DAYS` in `ABViewOrgChartTeamsComponent.js`; the form and the
  process only compare `expires_on` with today, so a different period is a change in the
  widget alone.
- **The approval window** reads `expires_on` from its form data. Until the date has passed
  it shows "Please answer by <date> (UTC)" with Approve and Reject. After that it shows a
  red line, "This request expired on <date> (UTC). Approving it now changes nothing. Close
  it; the HR who asked can send a new request.", and only a **Close** button (response
  `close`). This is Form.io logic stored in the form definition (`customConditional` on the
  lines and buttons, `{{ }}` for the date), worked out each time the window is drawn; the
  date itself sits in a hidden textfield, which keeps it in the form data.
- **The process decides**, whatever was answered: right after the approval, the gateway
  "Has the Request Expired?" sends an expired request to "Mark the Request Expired"
  (status `expired`) and "Principal Change Expired" (a notice to this entity's HR), and
  ends; NetSuite is not touched. Only a request that has not expired goes on to "Is
  Approved?", whose No branch now takes anything that is not `approve`. The window alone
  would not be enough: anyone logged in can send an answer through the API
  ([processes.md §7](core/processes.md#7-traps) trap 25).
- **The widget**: the duplicate check skips expired requests and deletes them, so a new one
  can be sent at once; "Already waiting for approval" says when the request expires; every
  chart load deletes expired rows along with the finished ones; a live `expired` status
  shows the requester "Expired: … You can send the request again." A row without
  `expires_on` (none exist) counts from
  `created_at` in the widget, and as not expired in the process.
- **Not changed:** the run of an expired request still waits at its approval until
  someone answers, and a form that nobody received stays in the database (PE23). Nothing
  can withdraw a form from an inbox, and a timer process cannot expire requests (known issues
  B4, B12).

The expiry check is proven in the sandbox in
[processes.md §7.2](core/processes.md#72-expiry-checks-in-an-approval);
in this stack an expired request ends with "Mark the Request Expired" and "Principal Change
Expired" and no NetSuite step, and Approve and Reject before expiry work as in §12.2.

Not tested: the live "Expired:" message (it needs a late answer while the requester's chart
holds the row).

### 12.10 How long an approved change takes

From the approval answer to the row's `applied`, an approved change takes about 10 to 20 s
in the background (11 to 20 s in every measured run, process_manager `response time`). It
ends two assignments and creates two new rows in NetSuite, and the platform reads each
written row back with every relation populated (R25). One run took 55 s, waiting on slow
NetSuite answers. Where the time goes in a slow and a typical run, from the appbuilder and
process_manager logs:

| Step | Slow run (55 s) | Typical run (20 s) |
|---|---|---|
| End the first assignment | 15 s, 14 s of it reading the row back | 7 s, 3 s of it reading the row back |
| End the second assignment | 3 s | 3 s |
| Create the two new rows | about 34 s | about 5 s |
| Everything else (checks, reads before each write) | about 3 s | about 5 s |

The NetSuite steps are the same in every run, so the time depends mostly on how fast
NetSuite answers. That is inference; what the logs show is that in the slow run the
read-back queries of the first end date waited about 13 s for NetSuite's answers. A run
longer than about 25 s also logs `Request timed out.` and `EOVERTIME` developer errors,
although it completes (PE22).

---

## 13. Global HR Update, the sibling web app

Moved here from global-hr-update.md on 2026-10-04. **Global HR Update** ("HR Update", repo
folder `../global-hr-update`, package `cruhr`) is a separate Express + Framework7 web app,
**not** an AppBuilder app. Staff use it to review and update their own HR record in
NetSuite. Changes that need approval go through AppBuilder, where this app's processes and
HR Generalist inbox handle them (§4). This section covers only the meeting points; the
app's own guide is `../global-hr-update/AGENTS.md` (read 2026-10-02, branch
`guy/enhancements`, `f60487e`).

**Do not read `../global-hr-update/back-end/config`** (live credentials) or
`../global-hr-update/back-end/data` (cached personal data) (AGENTS.md §2.0). Its `npm test`
calls live NetSuite, AppBuilder and Okta; `npm run test:unit` and `npm run lint` are the
safe gates.

### 13.1 The two workflows

1. **Staff update.** Staff sign in with Okta; the app finds their NetSuite employee record(s)
   by email and shows a form. On submit, optional fields are written straight to NetSuite;
   approval-required fields are written as an **`employee` row in AppBuilder** (local object
   `AB_GlobalHRUpdate_employee`: `netsuite_id`, `data` JSON with the requested change,
   `entity_id`, `is_approval_pending`).
2. **HR Generalist approval.** Creating or updating that `employee` row starts the AppBuilder
   processes **New Submission** / **Updated Submission** (§4): mark pending,
   then an **External** task whose URL is the HR Update app's `/approve/<netsuite_id>`. The
   HR Generalist opens it from the AppBuilder inbox; the page loads in an iframe, reads the
   pending change from AppBuilder and the current values from NetSuite, and on approve writes
   to NetSuite and calls AppBuilder `POST /process/external` to close the task. There is no
   reject path.

### 13.2 What it shares with AppBuilder

| AppBuilder piece | Used by HR Update for |
|---|---|
| `employee` (local, `AB_GlobalHRUpdate_employee`) | Pending change submissions, through the AppBuilder model REST API (`/app_builder/model/<object id>`) |
| `entity` (local, `AB_GlobalHRUpdate_entity`) | A local copy of some NetSuite **subsidiary** (NS Entity) columns: `entity_id` = NetSuite subsidiary id, `Name`. Filled by `back-end/syncEntities.js` (NetSuite → AppBuilder, direct MySQL) |
| `entity.User` (M:N to `SITE_USER`, table `AB_JOINMN_entity_USER_User`, keyed by **username**) | Which HR Generalists cover which entity. Written by `importHrGeneralists*.js` (direct MySQL) and by `POST /api/hr-generalists` (pushed by Celigo) |
| Role **HR Generalists** (`39ae03d7-…`) | Gate for `/admin/*`; `req.session.adminPermissions` = the entity ids the user covers |
| `POST /process/external` | Closing the External approval task |
| Inbox (`SITE_PROCESS_FORM`) | `back-end/resolveInbox.js` clears stale AppBuilder inbox items (direct MySQL, cron) |

The same `entity` table drives AppBuilder's own row-level security: the scope **Netsuite
Entity** of the HR Generalists role keeps only rows whose entity is in the query "entity
and employee" (entity rows whose `User` is the current user) (§11). So assigning an HR
Generalist to an entity in HR Update also decides what that person sees in the HR Teams
chart.

The local tables keep their `AB_GlobalHRUpdate_*` names, the app's earlier name (§1.1).

### 13.3 Local development notes from its guide

- Port 8000 by default; with `NODE_ENV=development` Okta is skipped and `?email=…` picks the
  user (staff impersonation). The approval External task in this tenant points at
  `https://localhost:23803/approve/...`.
- In other environments the session cookie is `sameSite: none; secure`, so the form can be
  iframed inside AppBuilder; that needs HTTPS.
- Progress is pushed with Server-Sent Events on `/events`; long requests answer 202 and
  stream results.

---

## 14. Team assignment requests from Global HR Update

[CruGlobal/global-hr-update#530](https://github.com/CruGlobal/global-hr-update/issues/530),
"My Team Assignments". Staff see their team assignments in Global HR Update (a new tab),
propose a change (job title, role type, responsibilities from the curated list), or ask
their HR Generalists for help. Each request becomes one row in AppBuilder, and the HR
Generalists of the staff member's entity review it from their AppBuilder inbox. The spec
is Wei's Google Doc "Team Assignments & Correction Requests" (linked from the issue);
decisions from the issue thread: status goes Submitted > Pending > Resolved ("Pending" =
waiting on someone), a request goes to all HR Generalists of the entity, and staff see
their own requests and the HR notes.

**Who builds what** (owner, 2026-11-25). Global HR Update's own session builds everything
in `../global-hr-update`: the tab, the staff requests, the review page for HR Generalists,
and the NetSuite writes. This repo's side is only the AppBuilder definitions below. The
owner approved creating them in NetSuite HR Update on 2026-11-25. The work does not depend
on the cross-entity principal change (§12), which is not merged.

**Why the review page lives in Global HR Update, not in an AppBuilder form.** An inbox
Approval returns only the clicked button to the process, so HR notes typed into it are
lost; an External returns its data as one JSON string no gateway can read; and a process
cannot loop over a list of responsibility changes (SubProcess runs once, processes.md
trap 2). So the process only routes the request, in the same way "New Submission" routes
`employee` rows to `/approve` (§4, §13): [processes.md §5](core/processes.md#5-inbox-and-user-forms).

### 14.1 The object `team-assignment`

`ba45e654-4505-46ed-8749-7b8b5ff49412`, table `AB_NetSuiteHRUpdate_teamassignment`,
primary key `uuid`. One row per request. Built like `employee`: the links in their own
columns, everything else in one JSON field `data`. Field names are lowercase with `_`.

| Field | Type | Meaning |
|---|---|---|
| `data` | JSON | The request (below) |
| `netsuite_id` | text | The NetSuite Team Assignment the request is about; empty for a missing assignment. A plain field, like `employee.netsuite_id` |
| `entity_id` | connect to `entity` (one entity, many rows), keyed on `entity.entity_id` (custom FK, like `employee.entity_id`) | The staff member's subsidiary; also picks the HR Generalists (§14.2). The column holds the entity id (for example `2715`), with a foreign key to `AB_GlobalHRUpdate_entity.entity_id` |
| `is_approval_pending` | checkbox | Checked while the request is Submitted or Pending, cleared on Resolve (Global HR Update sets it) |

The connect field has its reverse on `entity`: `team_assignment` (`ffcc9dcc-…`).

`data` is keyed by NetSuite's own field ids where the value is a NetSuite field, and by
the names Global HR Update sends or sets for the rest:

| Key | From | Value |
|---|---|---|
| `request_type`, `memo` | the staff page's `POST /team/requests` | `propose_change`, `help` or `missing_assignment`; the staff member's message |
| `status`, `hr_notes`, `resolved_by`, `resolved_on` | Global HR Update's review page | `Submitted` > `Pending` > `Resolved`; the HR Generalist's answer, email and day |
| `email` | NetSuite employee `email` (the signed-in login) | the staff member |
| `custrecord_ccc_team_assign_emp_id` | Team Assignment field | `{id, refName}`: the staff member's NetSuite employee record and name |
| `custrecord_ccc_team_assign_team_id` | Team Assignment field | `{id, refName}`: the team |
| `current` | the Team Assignment when the request was sent | `custrecord_team_assign_job_title`, `custrecord_ccc_team_assign_role_type` `{id, refName}`, `custrecord_team_assign_is_principal`, and `customrecord_ccc_team_responsibility`: its current Team Responsibility records, each `{id, custrecord_ccc_team_responsibility {id, refName}, custrecord_ccc_team_data_scope {id, refName}, custrecord_ccc_team_resp_date_begin}`. Null for a missing assignment |
| `proposed` | `propose_change` only | `custrecord_team_assign_job_title`, `custrecord_ccc_team_assign_role_type` (id), `responsibilities_add` (Team Responsibility records to create, keyed by their field ids) and `responsibilities_remove` (Team Responsibility ids to end). Null otherwise |

`{id, refName}` is how NetSuite's REST API returns a reference.

Built from the browser console (frontend.md §11), connect field as in ABDesigner. As
admin through `/app_builder/model/<id>`, create, read with a `where` on a column, update
and delete all work; `data` comes back as an object, and `updated_at` does not change on
an update. A `where` cannot reach inside `data`, so Global HR Update reads a staff
member's requests by `entity_id` and filters them by `custrecord_ccc_team_assign_emp_id`
itself. Global HR Update's own service user can create, read and update rows; locally
that user is `admin`.

**A connect field from this object to a NetSuite object breaks the model API.** Tried
for `netsuite_id` (to Team Assignment) and an `employee_id` (to NS Employee Record): every
update and delete through `/app_builder/model` then failed with `ER_NO_SUCH_TABLE`
(`customrecord_ccc_team_assignment`, `employee`), because appbuilder re-reads the row with
all its connections through Objection, as if the NetSuite objects were tables in the
tenant database. Those fields were removed again. Known issues R30.

**Dynamic: decided by the owner, 2026-12-01.** A connect field `employee_id` to the local
`employee` object can come later; it is left out for now because `employee` holds a row
only for staff who sent an approval-needed change, the foreign key needs that row, and
adding one starts "New Submission". The employee id lives in `data` meanwhile.

### 14.2 The process "Team Assignment Request"

`b20d5912-e065-4ed8-b528-e29facb41855`, 3 elements:

| Element | Does |
|---|---|
| Request Added | trigger: `team-assignment` **added** (updates start nothing) |
| Review a Team Assignment Request | External to role **HR Generalists**, filtered (`scopeQuery`) to users whose query "entity and employee" returns an `entity_id` equal to the row's `entity_id`. URL `http://localhost:23803/team-request/{%= Request_Added.data.uuid %}` (plain http: the local Global HR Update serves no https, so the `https://` that "New Submission"'s `/approve` task uses does not load here), and AppBuilder appends `?task=<form uuid>` |
| End | |

Global HR Update's page keeps the task open for "Pending" (it only updates the row) and
closes it on "Resolve" with `POST /process/external`. The inbox heading is the process
label. The URL's host is hard-coded per tenant, like "New Submission"'s `/approve`, so a
production import needs the production host.

Only the HR Generalists of the row's entity see the form (with switcheroo, hr.mock.pxy
sees a PXY request and admin, HR Generalist of entity 1 only, does not). `entity_id` being
a connect field does not change this: the trigger row still carries the entity id in
`entity_id`.

Limits to know:

- The form records whoever calls `/process/external` as `responder`, which is Global HR
  Update's service user; the HR Generalist is in `resolved_by`.
- An entity with no HR Generalist still gets a form nobody sees (processes.md trap 40);
  Global HR Update plans to warn the staff member on submit.
- An answered form can stay in other HR Generalists' inboxes until they reload (trap 26);
  the review page refuses a second answer to a `Resolved` row.

### 14.3 Backups and open points

- The 10 rows of this feature (object, 4 fields, the reverse field `entity->team_assignment`,
  process, 3 elements) are in
  [team-assignment-2026-12-01.json](../backups/definitions/team-assignment-2026-12-01.json),
  for an import elsewhere. An import must also add the reverse field's id to the `entity`
  object's `fieldIDs`.
- **This file cannot go through AB Designer's Import.** `POST /definition/import` expects
  an export (`{definitions: [{id, name, type, json: {...}}]}`, like
  `../global-hr-update/appbuilder_global_hr_update.json`). The backups are database rows: a
  bare array whose `json` is a string. Given a bare array, the import finds no
  `definitions` and saves nothing; wrapped, `AB.objectNew(o.json)` gets a string. Import
  it row by row as in §2.4 instead, then `POST /definition/migrate/object/<id>` for the
  table, and change the External's URL host for that tenant.
- **Adding the reverse field to `entity` needs a restart** of appbuilder and
  process_manager in that tenant's stack: until then every `entity` read with `populate`
  fails with `unknown relation "team_assignment__relation" in an eager expression`
  (server-platform.md §9 trap 21). Seen on staging on 2026-12-01; taking the id out of
  `fieldIDs` again made those reads work at once.
- **Dynamic: staging (ldhr-test.hrupdate.org), 2026-12-01.** In: the 5 fields, the object
  and its table `AB_NetSuiteHRUpdate_teamassignment` (columns checked), the process and its
  3 elements, with the URL `https://test.hrupdate.org/team-request/{%= Request_Added.data.uuid %}`
  (the host "New Submission" uses there). Left: the reverse field's id in `entity`'s
  `fieldIDs` (the field row itself is in), done together with a restart of appbuilder and
  process_manager. No `team-change-request` existed on staging. `team-assignment-request-2026-11-25.json` holds the earlier object
  `team-change-request` and its process, which this one replaces; they are no longer in
  the tenant. The full tenant dump of 2026-11-25
  (`backups/definitions/admin-tenant-definitions-2026-11-25.json`, 713 rows) stays local
  and is in `.gitignore`.
- Open: the production NetSuite integration role
  Global HR Update uses must be allowed to create and edit Team Assignment and Team
  Responsibility records (today it edits employee records only; not checked); questions
  for Wei and Ed about scope and begin date of an added responsibility, removing by end
  date or delete, and whether staff may change principal or ask for a new assignment.

### 14.4 Signing in locally

- In development Global HR Update skips Okta and takes its identity from the last
  `?email=` set in that browser (`back-end/index.js`), not from the AppBuilder user who
  opens the inbox. A browser that just sent a request as a staff member gets a plain
  "Forbidden" in the inbox iframe, because the `/admin/*` gate finds no HR Generalist.
  Open `http://localhost:23803/listOptions?email=<HR Generalist username or email>`
  first, then the task's URL from `SITE_PROCESS_FORM.data`
  (`/team-request/<uuid>?task=<form uuid>`) in the same browser, or reopen the task from
  the inbox. In production each person signs in through Okta, so this does not apply
  there (inference).
- Global HR Update keeps sessions in memory, so each restart of its server (its
  `node --watch` restarts on every back-end edit) signs everyone out and loses the task id
  the review page keeps. The HR Generalist then gets "Forbidden" until they sign in again
  and reopen the task.
- The HR Teams chart counts only an empty end date as current; Global HR Update also keeps
  rows whose end date is still to come.

### 14.5 Watching a request through AppBuilder

Part: using the app. What AppBuilder does for each kind of request, and how to check it
without the admin pages (loading a portal page as admin re-saves definitions, §2.0 of
AGENTS.md).

| Step | `team-assignment` row (`data.status`, `is_approval_pending`) | `SITE_PROCESS_INSTANCE` | `SITE_PROCESS_FORM` |
|---|---|---|---|
| Staff sends a request (help, missing assignment or proposed change) | `Submitted` | one new run, `created` | one new form, `pending`, `data.url` = `http://localhost:23803/team-request/<row uuid>`; the form uuid is the `?task=` |
| HR Generalist: Mark as Pending | `Pending`, `hr_notes` set | `created` | `pending` (stays in the inbox) |
| HR Generalist: Resolve | `Resolved`, `hr_notes`, `resolved_by` (email), `resolved_on` | `completed` | `processed` (`POST /process/external` from Global HR Update) |

- The process has no reject path. Global HR Update's review page lets the HR Generalist drop
  parts of a proposal ("Do not add this one", "Keep") before Resolve. A Resolve with nothing
  left to change writes nothing to NetSuite, but the run and form still finish as above.
- Updating a row starts no second run, so Pending and Resolve never add runs or forms.
- Global HR Update refuses a second Resolve (409), an HR Generalist of another entity
  (403), and a second open proposal on the same assignment (409); none of these touch
  AppBuilder.

One query shows all three for the test rows (run it with the `q()` helper of §12.7, which
keeps the password inside the container):

```sql
SELECT r.uuid, r.data->>'$.request_type' AS request_type, r.data->>'$.status' AS status,
       r.is_approval_pending, f.uuid AS form, f.status AS form_status,
       i.uuid AS run, i.status AS run_status
FROM AB_NetSuiteHRUpdate_teamassignment r
LEFT JOIN SITE_PROCESS_FORM f
  ON JSON_UNQUOTE(JSON_EXTRACT(f.data, '$.url')) LIKE CONCAT('%', r.uuid, '%')
LEFT JOIN SITE_PROCESS_INSTANCE i ON i.uuid = f.process
WHERE r.data->>'$.memo' LIKE 'TEST #530%';
```

Who gets the task: `AB_JOINMN_entity_USER_User` joined to `AB_GlobalHRUpdate_entity`
(`entity_id`) lists each HR Generalist's entities.

**Cleaning up after a test.** Delete the test rows (`DELETE ... WHERE data->>'$.memo' LIKE
'TEST #530%' AND data->>'$.status' = 'Resolved'`). The finished runs and processed forms stay, because AppBuilder has
no delete for them; a processed form is in nobody's inbox. Undoing the NetSuite side is
described in Global HR Update's `docs/verification.md` ("Team requests end to end on the
local stack").

**Dynamic facts (checked 2026-12-01)**
- HR Generalists in this tenant: `admin` (entity 1), `hr.mock.pxy` (2715 PXY), `hr.mock.pxr` (4925),
  `hr.mock.aep` (1805), `hr.mock.cni` (5451).
- Rows in the table: 3, all Resolved, for employee 15414 (PXY 2715), from the first test
  on 2026-11-25, copied over from the earlier object. "Team Assignment Request" runs: 3
  completed; forms: 3 processed.
- The earlier object's process left 20 completed runs and 1 run `created` for good
  (`26d4282b-…`): its form was closed with `POST /process/external` (`{status:
  "Cancelled"}`) when the owner cancelled that request, after its process definition was
  deleted, so the run cannot move on. Its form is processed and in nobody's inbox.
- Passed with Global HR Update's `guy/team-assignments` on 2026-12-01: a proposed job title
  (Pending, then Resolve, written to NetSuite), its revert, and a help request (Pending,
  then Resolve, then a refused second Resolve). Earlier, with the previous object, a saved
  add and a saved removal of a responsibility passed too. The test rows were deleted
  afterwards; the NetSuite leftovers are listed in §5.
