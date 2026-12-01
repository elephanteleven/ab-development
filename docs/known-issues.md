# Known issues (backlog)

One list of every problem found while reading and documenting the codebase, from late
September to 2026-10-03. **Nothing here is fixed in git yet:** section 1 lists fixes that
exist only in the working tree, and everything else is still open. The evidence and the
full explanation live in the linked doc sections. This page gives each item a stable
ID and a priority, so we can come back later and work through them.

## How to use this page

- **Before fixing**, read the linked section and re-check the code: line numbers drift,
  and a submodule may have moved on.
- **After fixing**, update the linked doc in place (AGENTS.md §2.0), then tick the box here
  and add the date and commit, for example `(fixed 2026-10-15, api_sails 1a2b3c4)`.
- Keep the IDs. Do not renumber; add new items at the end of their section.
- Labels: **V** = verified by reading the code. **I** = inferred from the code, not run.
  **T** = seen at runtime.
- Priority: **P1** = security, data exposure, or a feature that is broken today.
  **P2** = wrong behavior users or builders can hit. **P3** = environment, tooling, tests.
  **P4** = small bugs and code quality.

---

**Owner decisions:** platform-level problems are listed here and not fixed for now, while
work focuses on the NetSuite HR Update app, its processes and the HR Teams plugin
([AGENTS.md §2.0](../AGENTS.md#20-house-rules)). The reworked cross-entity principal change
(a cache row and a new process,
[netsuite-hr-update.md §12](netsuite-hr-update.md#12-the-cross-entity-principal-change); C9, C10)
takes PE11, PE13, PE14, PE16, PE17, W26 and B25 off that path. PE13 is ignored for now. The
platform causes (B25, PE15, S35/D6, W24 and the rest) stay listed.

## 1. Finish first: fixes made but not committed

Fixes made here that no upstream branch has. Committing needs the owner's go-ahead
(AGENTS.md §2.2).

Every repo under `developer/` runs its clean upstream commit, so C1 to C5 are not applied
(owner's rule, AGENTS.md §2.0). Their patches are in `backups/patches/2026-10-05/`, and
`backups/patches/2026-10-30/state-before-restore.txt` lists each repo's last state with them.
The problems they fix show as each entry says (AGENTS.md §7.1).

- [ ] **C1** Not applied. ab-utils: `utils/defaults.js` stops logging env values
  (it printed `SMTP_PASSWORD`, S39), and `utils/controller.js` closed the MySQL probe with
  `end()`. The edits were made by hand in each service's installed copy. Patch:
  `backups/patches/2026-10-05/ab-utils.patch`; re-apply from the repo root with
  `for s in api_sails appbuilder custom_reports definition_manager file_processor log_manager migration_manager notification_email process_manager tenant_manager user_manager; do git -C developer/$s apply --directory=node_modules/@digiserve/ab-utils --include='*/utils/*' "$PWD/backups/patches/2026-10-05/ab-utils.patch"; done`
  (undo with `git apply -R` and the same arguments). A lasting fix needs
  an ab-utils release that the services declare.
- [ ] **C2** Not applied (api_sails runs upstream).
  api_sails: relay removed (strategy, routes `GET /relay/user-qr` and `GET /mobile/qr/:ID`,
  ping lists, config block, README sections; S38), `app_waitMysql.js` used `end()`, the dead
  `/admin` route was commented out, and `config/local.js` had `datastores` uncommented, which
  `app_waitMysql.js` needs (E14). Patch: `backups/patches/2026-10-05/api_sails.patch`.
- [ ] **C3** Not applied. migration_manager: `app.js` used `end()` and closed ab-utils'
  shared pool. Patch: `migration_manager.patch`.
- [ ] **C4** Not applied. platform_service: `ABFactory.js` knex pool `min: 0` (stops
  `ECONNRESET`) in the nested copy of each AppBuilder service. Patch:
  `platform_service.patch`; to put it into a copy again, run
  `git -C developer/<service>/AppBuilder apply "$PWD/backups/patches/2026-10-05/platform_service.patch"`
  from the repo root.
- [ ] **C5** Not applied. tenant_manager: `package.json` got `"type": "module"`.
  Patch: `tenant_manager.patch`.
- [ ] **C6** root repo (branch `main`): `docker-compose.yml`, `example.env`, `.gitignore`,
  `.gitmodules`, `.gitmodulescp`, `build.sh` and `dev-update.sh`; `AGENTS.md` and every page
  under `docs/`.
- [ ] **C8** Not in git at all: the ACL on `logs/appbuilder` for rootless Docker. It must be
  redone on every new checkout ([AGENTS.md §7](../AGENTS.md#7-traps)).
- [ ] **C9** HRTeams branch **`guy/enhancements`** (`2e39ac6`, on GitHub, no PR, not on
  `master`): `ABViewOrgChartTeamsComponent.js`, `libs/CustomProcessTasks.js`,
  `components/constants.js` and `components/dcContainer.js`. A principal change that needs
  approval writes a `cache-principal-change` row (reason dialog, one pending request per
  person, 7-day expiry with `expires_on`) instead of saving `"1"` then `"0"`, through the
  widget's own data collection; finished and expired rows are deleted when the process's
  status change reaches an open chart (with a message to the requester and a reload of the
  chart) or on the next refresh; the reason-Form hiding code is removed. It also has
  `master`'s fix for the stuck "Please wait" card (`guardDC()` in `components/utils.js`,
  `components/data_panel/rcDataPanel.js`, `refresh()`). Lint: no new errors against
  `master`; the build compiles. Must be released together with C10
  ([netsuite-hr-update.md §12](netsuite-hr-update.md#12-the-cross-entity-principal-change),
  [§12.9](netsuite-hr-update.md#129-expiry-after-7-days)).
- [ ] **C10** Not in git: definitions and data in the local `admin` tenant, 2026-10-03. New
  object `cache-principal-change` and process "Principal Change Approval" (renamed on
  2026-10-04 from "cache-principal-change approval") in NetSuite
  HR Update; "Updated Assignments" without its cross-entity part (24 elements deleted); the
  object and two rules added to the "Netsuite Entity" scope. Backups of what changed are in
  [backups/definitions/](../backups/definitions/). Getting this to production is D8. On
  2026-10-04 also the field `expires_on`, the gateway "Has the Request Expired?", "Mark the
  Request Expired", the notice "Principal Change Expired", the approval form's expiry lines
  and Close button, and "Is Approved?" No = not `approve` (backups of both definitions
  before that change are in the same folder). On 2026-10-30, with the owner's go-ahead,
  "Updated Assignments" was put back to its 2026-10-03 version (41 elements, with the
  reason Form) for the GitHub #537 tests with HR Teams `master`; the object, the new process
  and the scope rules stay. The 17-element version and every definition of the tenant from
  just before are in `updated-assignments-2026-10-30.json` and
  `admin-tenant-definitions-2026-10-30.json` there. Switch back before testing
  `guy/enhancements`, whose widget does not hide the reason Form
  ([netsuite-hr-update.md §2.4](netsuite-hr-update.md#24-switching-versions-in-this-tenant)).
---

## 2. Decisions needed from the owner

- [ ] **D1** Master-built `ab-web` images answer 502 for every API call locally (hardcoded
  AWS resolver). Offered fix on our side: mount an empty file over
  `/etc/nginx/templates/app.conf.template` (tested 2026-09-29). Waiting for a yes.
  [AGENTS.md §7](../AGENTS.md#7-traps)
- [ ] **D2** `dev.sh` starts Claude Code with `--dangerously-skip-permissions`. Keep or
  remove? [orchestration.md §3](orchestration.md#3-npm-scripts-and-shell-scripts)
- [ ] **D3** How much do we trust builders? Several items (S7, S9, S21, S24, S32) are only
  problems if a Builder is not fully trusted. Either role can already run server code
  through plugins. [abdesigner.md §2.4](plugins/abdesigner.md#24-who-can-do-what)
- [ ] **D4** `AB_TESTING` is on in the default dev stack, which exposes the test routes
  (S10). Keep it there, or move it to the test stack only?
  [AGENTS.md §7](../AGENTS.md#7-traps)

- [ ] **D5** Should HR Generalists see Responsibility Centres? The Netsuite Entity scope
  does not list that object, so an HR user's RC section is empty (0 rows; admin sees 14).
- [ ] **D6** How much should HR Generalists read? The Netsuite Entity scope restricts only
  entity, employee, NS Entity, Team and Team Responsibility; every HR user can read all Team
  Assignments and all NetSuite employee records (S35). The HR Teams cross-entity check needs
  to see the other entity's employee and assignment, so a plain fix would break it.
  **Owner, 2026-10-03: keep it this way for now and keep it listed.** The owner's reason:
  the NetSuite HR Update processes (built in ABDesigner's Process Manager) would otherwise
  be held back by the permissions of the HR user who triggered them. Evidence to weigh
  before any change: the process query path does not
  apply scopes at all (only appbuilder's model-get handler calls `includeScopes()`, and the
  NetSuite credentials come from the object, not the user), and run `cb71ef03`, started by
  `hr.mock.pxr`, read NS Entity 2715 ("PXY"), which that user's own reads cannot see. So
  the broad read is needed by the widget's check in the browser
  (`libs/CustomProcessTasks.js`), not by process_manager.
  [netsuite-hr-update.md §11](netsuite-hr-update.md#11-who-can-see-what-hr-generalists)
- [ ] **D7** People are matched across entities by **email**, in the widget and in the
  process. Some emails belong to 14 to 28 employee records in different subsidiaries (seen
  2026-10-03); whether those are one person or a shared placeholder was not checked. If
  placeholders, different people get linked. A stable person id would avoid it.
- [ ] **D8** How do the C10 definitions reach production, and when? They must keep their
  ids, go out with the C9 plugin release, and the scope change has to be made by hand in
  Site Administration. Pending "Ask Other Entity HR to Approve" forms should be finished
  first. [netsuite-hr-update.md §12.8](netsuite-hr-update.md#128-before-this-reaches-production)
- [ ] **D10** When does HR Teams 1.0.25 go to production? Production (web `main`) runs
  1.0.21; 1.0.22 to 1.0.25 are on staging only. They fix the "Please wait" card that could
  hang for good, a principal change that spun with no time limit or dropped a second change
  saved right after it, names with a diacritic mark sorting after "Z", and edits to a
  person whose save still runs
  ([hrteams-widget.md §1](plugins/hrteams-widget.md#1-how-it-is-built-and-served)).
- [ ] **D9** A principal-change request that never finishes stays `pending`, and the widget
  then refuses every new request for that person ("Already waiting for approval"). It
  happens when nobody receives the approval (the other entity has no row in the local
  `entity` table, or no HR user linked to it; PE23), when nobody answers, or when the run
  fails half way. Only an admin deleting the row frees the person. Addressed in the
  working tree on 2026-10-04 (C9, C10): a request expires after 7 days
  ([netsuite-hr-update.md §12.9](netsuite-hr-update.md#129-expiry-after-7-days)).
  The box stays open until that is committed.
  [netsuite-hr-update.md §12.8](netsuite-hr-update.md#128-before-this-reaches-production)

---

## 3. P1: security and data exposure

- [ ] **S1** api_sails (V): `copyTo` broadcasts reach every connected browser of every
  tenant. Fix: use the adapter room lookup the main room already uses.
  [api.md §9](core/api.md#9-security-findings)
- [ ] **S2** api_sails (V): CAS and Okta users are created with the passwords `CAS` /
  `Okta`, and local login is always on, so anyone who knows their email can log in.
  [api.md §9](core/api.md#9-security-findings)
- [ ] **S3** api_sails (V): the caller of `POST /auth/login/reset` chooses the URL the reset
  email links to. [api.md §9](core/api.md#9-security-findings)
- [ ] **S4** api_sails (V, impact I): logout does not clear `switcherooID`, so the session
  can keep acting as the impersonated user. [api.md §9](core/api.md#9-security-findings)
- [ ] **S5** api_sails + platform_service (I): the client `where` reaches a SQL compiler
  that builds strings; `quoteMe` does not escape `\`, and several rules and the sort
  direction go in unescaped. [api.md §9](core/api.md#9-security-findings),
  [server-platform.md §9](core/server-platform.md#9-traps) trap 11
- [ ] **S6** api_sails (V): reflected XSS in `/mobile/preloader/:tenantID/:appID`
  (`appID` printed with `<%-`). [api.md §9](core/api.md#9-security-findings)
- [ ] **S7** definition_manager + api_sails (I): builders can push an app into every tenant
  (`/definition/tenants-update-application`); `applicationUUID` is used in a file path and
  in SQL. [api.md §9](core/api.md#9-security-findings),
  [services.md §2](core/services.md#2-definition_manager)
- [ ] **S8** api_sails (I): `POST /tenant/add` needs only a login.
  [api.md §9](core/api.md#9-security-findings)
- [ ] **S9** platform_service (V): plugin URLs (`SITE_PLUGIN_LINK`) are run as server code
  in every AppBuilder service; builders can add them.
  [server-platform.md §9](core/server-platform.md#9-traps) trap 2,
  [services.md §2](core/services.md#2-definition_manager)
- [ ] **S10** api_sails (V): unauthenticated routes: `POST /test/reset` (tenant taken from a
  param), `/testlog`, `/metrics`, `/config` (tenant list), `/healthcheck` and
  `/versioncheck` (caller-controlled timeout), `/okta-error` (sends the session to
  telemetry). The `AB_TESTING` gate only checks that the variable is defined.
  [api.md §9](core/api.md#9-security-findings), [AGENTS.md §7](../AGENTS.md#7-traps)
- [ ] **S11** api_sails (I): `POST /test/import` reads any JSON under `process.cwd()`;
  `..` escapes it. [api.md §9](core/api.md#9-security-findings)
- [ ] **S12** api_sails (I): `tenant-token` is trusted as sent; on a non-production stack,
  a localhost request without a tenant (or `X-Forwarded-Host: localhost` on port 1337)
  becomes the admin tenant. [api.md §9](core/api.md#9-security-findings),
  [AGENTS.md §7](../AGENTS.md#7-traps)
- [ ] **S13** api_sails (V/I): sessions: hardcoded fallback secret, no new session id on
  login (fixation, I), insecure cookies outside production, no CSRF, no socket origin
  check. [api.md §9](core/api.md#9-security-findings)
- [ ] **S14** user_manager (V, impact I): accounts lock forever after 6 failed logins, and
  nothing resets the counter, so anyone can lock any account they know the email of.
  [services.md §8](core/services.md#8-user_manager)
- [ ] **S15** user_manager + api_sails (V): deactivated users (`isActive` false) can still
  log in locally. [services.md §8](core/services.md#8-user_manager)
- [ ] **S16** user_manager (V): the reset-URL handler reveals whether an email exists, and
  the password compare is not constant time. [services.md §8](core/services.md#8-user_manager)
- [ ] **S17** api_sails (V): fail2ban can be dodged: the logged IP is the first
  `X-Forwarded-For` entry, which the client controls, and CAS/Okta errors do not end in
  `FAILED`. [api.md §9](core/api.md#9-security-findings)
- [ ] **S18** several (V): secrets reach logs and telemetry: NetSuite credentials in GET
  query strings, reset tokens in logs, passwords in Sentry job data, and the SMTP password
  on email failures. [api.md §9](core/api.md#9-security-findings),
  [services.md §6](core/services.md#6-notification_email)
- [ ] **S19** ab-utils + platform_web (V): local stacks send errors to an upstream Sentry
  project unless `TELEMETRY_PROVIDER` or `SENTRY_DSN` is set; the web prod build hardcodes a
  DSN. [service-runtime.md §5](core/service-runtime.md#5-validation-pubsub-notifications-telemetry),
  [frontend.md §8](core/frontend.md#8-build)
- [ ] **S20** platform_service (V, impact I): the `in_query` rewrite (the "Query" policy)
  uses only `ids[0]` for many:one links, and an empty query result becomes `1=1`, which
  matches every row. A filter or scope built on `in_query` can then show everything.
  [server-platform.md §9](core/server-platform.md#9-traps) trap 15
- [ ] **S21** appbuilder + platform_service (I): server-side requests to caller-chosen
  URLs (SSRF): `model-get` fetches a client `cond.url` for unknown objects; NetSuite
  objects accept any `ENV:<name>` and any base URL; `env-verify` tells which env vars
  exist. [services.md §1](core/services.md#1-appbuilder),
  [abdesigner.md §12](plugins/abdesigner.md#12-traps) trap 7
- [ ] **S22** appbuilder (V): scopes are checked on reads only; writes never check them.
  [services.md §1](core/services.md#1-appbuilder)
- [ ] **S23** process_manager (I): inbox answers, form submits, external callbacks and
  resets need only a login; nothing checks that the user is an assignee.
  [processes.md §7](core/processes.md#7-traps) trap 25
- [ ] **S24** process_manager + class_core (I): builder text is run as code on the server:
  InsertRecord formulas (`eval`), Email and External templates (EJS), calculate fields
  (`eval`). [processes.md §7](core/processes.md#7-traps) trap 23,
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) trap 9
- [ ] **S25** file_processor (I): base64 upload and import write to caller-chosen names
  (overwrite, `../`); image commands are built as shell strings; the scan runs after the
  file is in place. [services.md §4](core/services.md#4-file_processor)
- [ ] **S26** several (I): SQL built by string interpolation: `csv-export` labels,
  accounting SQL, `applicationUUID`. [services.md §1](core/services.md#1-appbuilder),
  [processes.md §7](core/processes.md#7-traps) trap 24
- [ ] **S27** api_sails (I): uploaded files are public through nginx `/data/`;
  `/assets/ab_plugins` publishes plugin folders. [api.md §9](core/api.md#9-security-findings)
- [ ] **S28** tenant_manager (V): `tenant-add` writes `new-<key>.sql`, which holds the admin
  hash and salt, and never deletes it.
  [services.md §7](core/services.md#7-tenant_manager-esm-source-no-type-marker)
- [ ] **S29** api_sails (I): `/mobile/definitions` returns the full app export plus system
  objects to any logged-in user of the tenant. [mobile.md §8](core/mobile.md#8-traps)
- [ ] **S30** platform_pwa (I): the mobile timeline template is `eval`ed with record values
  (XSS). [mobile.md §7](core/mobile.md#7-mobile-view-types-class_core-mobile)
- [ ] **S31** compose (V): all 11 Node inspectors are published on the host with
  `--inspect=0.0.0.0`. [AGENTS.md §7](../AGENTS.md#7-traps)
- [ ] **S32** ABDesigner (V, effect I): Builder versus System Builder is enforced only in
  the browser. [abdesigner.md §2.4](plugins/abdesigner.md#24-who-can-do-what)

- [ ] **S33** platform_service (V, T): scopes fail open on a wrong rule. `includeScopes()`
  keeps only top-level rules whose `key` is a field id of the object being read
  (`platform/ABObject.js:352-376`); any other rule (a typo, a deleted field, a nested
  group) is dropped silently, and if none is left the user sees **every** row. Seen
  2026-10-02 with a test scope keyed `"Sandbox Item.Status"`.
  [site-administration.md §3.1](core/site-administration.md#31-what-a-scope-does-tested-on-2026-10-02)
- [ ] **S34** platform_service (V, T): process query tasks store whole `SITE_USER` rows in
  `SITE_PROCESS_INSTANCE.context`, including `password` (hash) and `salt` for users with a
  local password (seen for admin in a 2026-09-14 NetSuite HR Update run). Who can read the
  context through the API was not checked. [processes.md §7](core/processes.md#7-traps) trap 34
- [ ] **S35** NetSuite HR Update (V, T): the HR scope does not restrict Team Assignment, NS
  Employee Record, Role Type, Team Strategy, the strategy lists or Responsibility List (no
  rule matches them, see S33), so any HR Generalist can read every NetSuite employee record
  of every entity; that object includes birth date and mobile phone. Checked 2026-10-03 as
  a one-entity HR user. Read D6 before changing it.
  [netsuite-hr-update.md §11](netsuite-hr-update.md#11-who-can-see-what-hr-generalists)
- [ ] **S36** platform_service (T, minor): process_manager logs every NetSuite SuiteQL
  statement with its values (`"Netsuite SQL:" … email = '…'`), so employee emails end up
  in the service log.
- [ ] **S37** appbuilder + platform_service (V, T): `populate` reads related rows without
  scopes. As hr.mock.pxr, a Team Assignment read with `populate: [team, entity]` returned
  the other entity's Team and NS Entity names, rows the HR scope hides from that user
  (2026-10-03). `includeScopes()` is applied to the main query only. The HR Teams widget
  now relies on this for the other side's names (C9), so a fix must give it another way.
  [netsuite-hr-update.md §12.2](netsuite-hr-update.md#122-the-flow)

- [ ] **S38** api_sails (V): the `relay` passport strategy is live in upstream api_sails
  (`master` and `staging`, both `7c6e655`, checked 2026-10-30). It accepts
  `authorization: relay@@@<token>@@@<SiteUser.uuid>` as any user; compose cannot switch it
  off (it passes `RELAY_ENABLED`, the config reads `RELAY_ENABLE`, default `true`), and the
  token defaults to `"There is no spoon."`. api_sails publishes port 1337 on every host
  interface. The patch that removes it (C2) is not applied. Fix upstream: remove the strategy, or at
  least default it to off with no default token.
  [AGENTS.md §7](../AGENTS.md#7-traps)
- [ ] **S39** ab-utils (V, T): `env()` (`utils/defaults.js`) logs a variable's value when
  it fails to parse it as JSON, so notification_email's boot log prints env values in plain
  text, `SMTP_PASSWORD` included (four such blocks on 2026-10-30). Inferred: the same goes
  for any service and any deployment with such a value. The patch (C1) is not applied; a
  fix needs an ab-utils release. [AGENTS.md §7.1](../AGENTS.md#71-startup-log-triage)
- [ ] **S40** platform_service (V, T, 2026-11-25): **SQL injection through an unknown
  `where` rule** on `GET /app_builder/model/<object id>`. A rule the compiler does not know,
  such as `"="`, gets no operator in `queryConditionsParseCondition()`, so the condition stays
  unparsed, and `queryConditionsJoinConditions()` writes it as `( ${key} ${rule} ${value} )`
  with nothing quoted (`AppBuilder/platform/ABModel.js:1697-1699`). Tested as admin on the
  local `employee` object (2 rows): `{key:"netsuite_id", rule:"=", value:"0 OR 1=1"}` returned
  both rows (`equals` with the same value returned 0); a text value fails with
  `ER_BAD_FIELD_ERROR` or `ER_PARSE_ERROR`, since it is read as SQL (`email = admin@email.com`).
  Any logged-in caller can send such a rule; `key` and `rule` are just as raw. Not probed
  further (no UNION or other-table reads tried). Global HR Update's `getEmployeeData` and
  `getPermissions` send `rule: "="` (reported by its session on 2026-11-25, not read here):
  `getPermissions` quotes the email itself; `getEmployeeData` is reached from
  `GET /admin/approval-data/:id` with the id taken from the URL, so anyone past its HR
  Generalist gate can inject. That fix belongs to Global HR Update, as its own issue. [server-platform.md §9](core/server-platform.md#9-traps) trap 12
---

## 4. P1: broken features

- [ ] **B1** notification_email (V): **email sending is broken**: `src/send.js:7` treats
  the `AB.config()` Promise as the config. Password-reset emails and BPMN Email tasks fail.
  [services.md §6](core/services.md#6-notification_email)
- [ ] **B2** migration_manager (V): patch `20261111.sql` has a year typo, so every new patch
  dated before 2026-11-11 is skipped silently. Until fixed, name new patches to sort after
  it. [database.md §5](core/database.md#5-migrations)
- [ ] **B3** platform_service (V): one failed factory build breaks that tenant in that
  service until a restart (`PendingFactory` kept on failure).
  [server-platform.md §9](core/server-platform.md#9-traps) trap 1
- [ ] **B4** process_manager (V, T, high impact): timer-started instances all get the key
  `"UUID()"`, and the UNIQUE index is on `instanceKey` alone, so after the first one no
  timer run of any process in the tenant can start (seen 2026-10-02; the test row was
  deleted afterwards). Check:
  `SELECT COUNT(*) FROM SITE_PROCESS_INSTANCE WHERE instanceKey='UUID()'`.
  [processes.md §7](core/processes.md#7-traps) trap 5
- [ ] **B5** tenant_manager (V, effect I): the portal's own labels are always English,
  because `config-site` reads `req.user`, which service requests do not have; api_sails then
  caches the result per tenant. [frontend.md §10](core/frontend.md#10-traps) trap 11
- [ ] **B6** platform_web (V): a 2xx socket reply carrying `{status:"error"}` hangs forever
  (`JSON.Stringify` typo). [frontend.md §10](core/frontend.md#10-traps) trap 1
- [ ] **B7** platform_service (I, high confidence): dropping a File field fails, so object
  drops never reach `dropTableIfExists`.
  [server-platform.md §9](core/server-platform.md#9-traps) trap 6
- [ ] **B8** platform_service (I): `migrate-field-update` likely throws for connect, user,
  file, image and tree fields (`req.logError` called with one argument).
  [server-platform.md §9](core/server-platform.md#9-traps) trap 7
- [ ] **B9** class_core (I): calculate field functions likely fail: the designer writes
  `AGE(...)`, the core defines `_AGE`.
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) trap 9
- [ ] **B10** process_manager (I): Monitor "Reset" skips the failed task (element `id` sent,
  `diagramID` expected). [processes.md §7](core/processes.md#7-traps) trap 3
- [ ] **B11** process_manager (I): an Api task stalls the run; a SubProcess runs only one
  wave. [processes.md §7](core/processes.md#7-traps) traps 1-2
- [ ] **B12** process_manager (V, T): timers fire up to 60 times in their minute (seconds
  field is `*`; 59 seen 2026-10-02). [processes.md §7](core/processes.md#7-traps) trap 4
- [ ] **B13** process_manager (T): the seeded "TestSendMail" process errors on every new
  user, in every tenant (seen 2026-10-02 when test users were created). [processes.md §7](core/processes.md#7-traps) trap 30
- [ ] **B14** ABDesigner (V, effect I): the "Import CSV" new-object tab creates the table
  but drops the object from the app, with no columns or rows.
  [abdesigner.md §12](plugins/abdesigner.md#12-traps) trap 1
- [ ] **B15** platform_web + ABDesigner (V): the CSV "Space" separator splits on the letter
  `s`. [widgets.md §8](core/widgets.md#8-traps) trap 16
- [ ] **B16** platform_web (V): form submit rule "Send a custom email" posts to a route that
  does not exist; "Open another website" turns `https://x` into `http://https://x`.
  [widgets.md §8](core/widgets.md#8-traps) traps 12-13
- [ ] **B17** platform_web (V, not tested): grid Excel, PDF and PNG export likely fail; the
  Webix export libraries are not served. [widgets.md §8](core/widgets.md#8-traps) trap 4
- [ ] **B18** ABDesigner (V): the process "Test" tab throws when opened.
  [abdesigner.md §12](plugins/abdesigner.md#12-traps) trap 9
- [ ] **B19** api_sails + platform_pwa (I): `/mobile/version/:ID` calls a deleted handler,
  so the PWA's update dialog never appears. [mobile.md §8](core/mobile.md#8-traps)
- [ ] **B20** platform_service (I): `ABSecretManager._decrypt` slices the buffer wrongly, so
  reading a secret should always throw. [server-platform.md §9](core/server-platform.md#9-traps)
  trap 18
- [ ] **B21** appbuilder (V): the circuit-breaker env vars are ignored, for the same
  `AB.config()` Promise reason as B1 (`app.js:26`). [services.md §1](core/services.md#1-appbuilder)

- [ ] **B22** platform_service (V, T): after a field is added to an object that a service
  has already used, that service keeps the old Objection model until it restarts. Creates
  then report `unknown relation "<field>__relation"` although the row **was** inserted
  (M:N links are not). Workaround: restart the service. It crosses apps: a `user` field
  added in a test app gave `SITE_USER` a new relation and broke NetSuite HR Update's
  "Updated Assignments" in process_manager until it was restarted.
  [server-platform.md §9](core/server-platform.md#9-traps) trap 21
- [ ] **B23** platform_service (V, T): an object stored with an empty `tableName` resolves to
  `AB_<Object>` (no app prefix) after a factory rebuild, because objects are built before
  applications; field migrations then fail with `ER_NO_SUCH_TABLE`.
  [server-platform.md §9](core/server-platform.md#9-traps) trap 22
- [ ] **B24** api_sails (V, T): **the CSV Exporter widget crashes api_sails and takes the
  whole site down.** `api/controllers/appbuilder/csv-export.js:70` calls
  `sails.getDatastore()`, but `config/hooks.js` turns the ORM hook off (`orm: false`, commit
  `5ce8600`, 2025-09-05), so the call throws inside a callback and the process exits.
  api_sails has no `--watch` and compose has no restart policy, so every page answers
  502/504 until someone runs `npm start` again. Seen 2026-10-02 from the Claude Sandbox
  app. [widgets.md §8](core/widgets.md#8-traps)
- [ ] **B25** class_core + NetSuite HR Update (V, T): **a cross-entity principal change
  never reaches the other entity's HR when the person has records in exactly one other
  entity**, in the 41-element "Updated Assignments" (the rework, C10, looks HR users up
  with a single-value `equals` and does not hit it; the engine cause remains).
  "Get HR Users in other Entities" filters with `context_in` on a list that then
  has one entry; `ABProcessCore.processData()` returns it as a bare value and the `in` rule
  compiles to `1=0`. The approval form is created with no recipients, the run waits
  forever, and the person is never made principal. Seen twice on 2026-10-03, in both
  directions. The root cause is general ([processes.md §7](core/processes.md#7-traps) trap 31).
---

## 5. P2: server correctness and reliability

- [ ] **R1** definition_manager (V): `json-import` sets a server-wide MariaDB lock timeout
  to 1 s and never restores it on error. [services.md §2](core/services.md#2-definition_manager)
- [ ] **R2** migration_manager (V): patch list read unsorted; no transactions; the `;` split
  breaks strings; some patches are not safe to re-run (`20231031` wipes `SITE_SECRET`);
  system-definition upserts overwrite tenant changes. [database.md §5](core/database.md#5-migrations)
- [ ] **R3** tenant_manager (V): a new tenant has no `SITE_CONFIG` (and other tables) until
  migration_manager runs; nothing triggers it; no rollback for a half-built tenant; the
  comment regex cuts values containing ` #`.
  [services.md §7](core/services.md#7-tenant_manager-esm-source-no-type-marker),
  [database.md §6](core/database.md#6-creating-a-tenant)
- [ ] **R4** platform_service: combine fields never update their triggers (V); DateTime
  values cannot be cleared (V); connect one:many resolves before its DDL ends (I); some
  ABIndex/Connect promises can hang (I); self M:N and second AutoIndex fail (I).
  [server-platform.md §9](core/server-platform.md#9-traps) traps 5, 8-10
- [ ] **R5** platform_service: `includeScopes` has no `.catch` (a DB error hangs the
  request); `ABModelQuery` deletes from the wrong array; formula SQL unquoted (I); unknown
  rules emitted raw inside groups; `DATE("<id>")` never matches (I).
  [server-platform.md §9](core/server-platform.md#9-traps) traps 12-16
- [ ] **R6** platform_service: NetSuite `findCount` waits forever if `findAll` fails; MySQL
  syntax sent into SuiteQL. [server-platform.md §9](core/server-platform.md#9-traps) trap 17
- [ ] **R7** platform_service (I): a `definition.*` event during a pending build is lost;
  notifications go out through the last-built factory's request (wrong tenant).
  [server-platform.md §9](core/server-platform.md#9-traps) traps 3-4
- [ ] **R8** appbuilder + log_manager: rows with integer or NetSuite ids are never logged
  (T: every NetSuite write logs `"row" must be a valid GUID` and a developer notification); delete broadcasts carry no data (I); deleting a record never deletes its files;
  rowlogs are never pruned. [services.md §1](core/services.md#1-appbuilder),
  [services.md §5](core/services.md#5-log_manager-commonjs)
- [ ] **R9** file_processor (V): there is no delete path for files.
  [services.md §4](core/services.md#4-file_processor)
- [ ] **R10** several (I): handlers that call `cb` twice or never (definition_manager,
  custom_reports unknown `reportKey`, `userform.create`); a handler that throws on import
  silently disappears; async throws never answer, so callers retry for minutes.
  [services.md §2](core/services.md#2-definition_manager),
  [service-runtime.md §10](core/service-runtime.md#10-traps)
- [ ] **R11** ab-utils + api_sails (V): shared-closure helpers misattribute notifications
  under load; `BroadcastManager` keys by username across tenants; possible double responses
  in a few api_sails controllers. [api.md §9](core/api.md#9-security-findings) items 17-19
- [ ] **R12** api_sails (V): caches never expire (`hashLookup`, tenant options), and
  user-specific JS gets a 1-year `Cache-Control`; temp files are never cleaned.
  [api.md §9](core/api.md#9-security-findings) items 20-21
- [ ] **R13** user_manager (unverified): token expiry compares a DATETIME with
  `Date.now()` milliseconds. [services.md §8](core/services.md#8-user_manager)
- [ ] **R14** compose (V): `CUSTOM_REPORTS_ENABLED` is passed, `CUSTOM_REPORTS_ENABLE` is
  read, so the switch does nothing; several other env vars have readers but are never
  passed. [AGENTS.md §7](../AGENTS.md#7-traps),
  [orchestration.md §2](orchestration.md#2-environment-variables-exampleenv)
- [ ] **R15** platform_service (V): one knex pool per tenant per process in six services,
  on top of ab-utils' pools. [server-platform.md §9](core/server-platform.md#9-traps) trap 20
- [ ] **R16** class_core (V/I): missing page references are deleted on save; query problem
  lists are reset (I); an unknown field key breaks the object (I); instances mutate the
  definition cache (I); `AB.steps()` is always empty.
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) traps 1-4, 15
- [ ] **R17** class_core (V): field validation bugs: date `case (1, 2):`, `notBetween`
  never passes, "required" lets `""` through, number format spacing and rounding.
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) traps 5-8, 10-11
- [ ] **R18** class_core (I; the throttle part seen at runtime, see W16): data collection
  races (throttle drops a page, concurrent
  first loads hang, query DCs keep deleted rows, listeners never removed);
  `staleRefreshProcess` has no `.catch`.
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) traps 12-14
- [ ] **R19** class_core (I): a missing translation shows `"[th]Label"`, and saving from
  that language stores the prefixed text.
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) trap 17
- [ ] **R20** class_core (V, T): a view's missing child ids are stored again on every save,
  so `viewIDs` grows without limit. Seen 2026-10-02: the admin tenant's
  "Edit Responsibility.form" (`a990f863-…`) holds 2,680 `viewIDs`, only 15 distinct, and
  the NetSuite HR Update app shows 2,672 copies of 7 warnings.
  [domain-model.md §11](core/domain-model.md#11-known-traps-and-bugs) trap 19

- [ ] **R21** definition_manager (T, cause unknown): one `migrate-field-create` took 41 s
  (the `ALTER TABLE` itself had run), so api_sails timed out after 25 s; the next one took
  100 ms. [abdesigner.md §13](plugins/abdesigner.md#13-walkthrough-building-an-app-from-scratch-observed)
- [ ] **R22** platform_service (T): a transient NetSuite error (here SuiteQL **503 Service
  Unavailable** from Akamai) is not retried and reaches the user as `Rejected by NetSuite.`
  with an empty detail.
- [ ] **R23** platform_service (T): NetSuite `findAll` passes a `limit` above 1000 straight
  to SuiteQL, which rejects it; callers must page themselves.
  [server-platform.md §9](core/server-platform.md#9-traps) trap 23
- [ ] **R24** platform_service (T): for NetSuite Team rows the boolean field `isInactive`
  reads `false` through the model and the app's DCs even when NetSuite has
  `isinactive = "T"` (team 20704, 2026-10-03). The HR Teams widget's own team DC hid the
  inactive team correctly, so the cause is in how values are mapped (not yet traced).
- [ ] **R25** platform_service (V, T): NetSuite `create()` and `update()` read the saved row
  back with `populate: true` (`ABModelApiNetsuite.js`, end of both), so every write costs one
  more query per relation of the object. In the first approved principal change (55 s,
  2026-10-03), ending one Team Assignment took 15 s, 14 s of it in that read. In the runs
  logged since, that read took 1 to 3 s per end date and a whole change 11 to 20 s.
  [netsuite-hr-update.md §10.1](netsuite-hr-update.md#101-with-the-37-element-version-and-the-widgets-dialog)
  and [§12.10](netsuite-hr-update.md#1210-how-long-an-approved-change-takes)
- [ ] **R26** appbuilder + log_manager (V, T): every write to a NetSuite object logs an
  `EINVALIDINPUTS` developer error from `log_manager.rowlog-create`, whose `row` input must
  be a uuid while NetSuite ids are numbers. No row log is kept for NetSuite objects.
- [ ] **R27** api_sails (T, cause I): **a user switch (switcheroo) can be undone by requests
  still running in another tab of the same session.** Seen 2026-10-04: a chart was loading
  as hr.mock.pxy in one tab when `POST /auth/switcheroo/<hr.mock.pxr>` answered 200 in
  another, yet api_sails logged hr.mock.pxy on every request after it, and the first tab's
  chart then reloaded its data as hr.mock.pxy. Inferred cause: each request saves the
  session it loaded, so a request that started before the switch writes the old
  `switcheroo` back after it. [testing.md §3.1](testing.md#31-acting-as-another-user-switcheroo)
- [ ] **R28** api_sails (T, cause not found): **api_sails stopped for 78 s** on 2026-10-16,
  from 07:46:12 to 07:47:30 UTC. It had just logged `Loading HR Teams Plugin` while serving
  `GET /config/preloader`, then logged nothing and answered nothing: `/config/site` timed out
  after 20 s and `/config/user` took 15 s. At 07:46:18 the other services logged
  `service.offline` for api_sails' cote nodes; they kept running. At 07:47:30 api_sails
  logged every peer offline and online again, then served the queued requests. Host IO
  pressure was about 21 % over the minutes around it (`/proc/pressure/io`); api_sails had
  only 5 MB in swap. It happened once since the container started (2026-10-15 05:57 UTC),
  and 30 requests right after it answered in 3 to 13 ms each. A page opened during such a
  stall waits that long for every API call.

- [ ] **R29** appbuilder (T, 2026-11-25): `PUT /app_builder/model/<object id>/undefined`
  answers 400 and leaves an unhandled rejection in the appbuilder log,
  `Error: csvPack: data.data is required`, logged as `unhandledRejection`. A client that sends
  an update with a missing row id gets a 400 but no clear message, and the service logs an
  error with an empty context.

- [ ] **R30** appbuilder (T, 2026-12-01): a connect field from a local object to a NetSuite
  object breaks updates and deletes of the local object through `/app_builder/model`.
  `PUT` and `DELETE` answer 400 with `ER_NO_SUCH_TABLE` (`customrecord_ccc_team_assignment`,
  `employee`): after the write, appbuilder re-reads the row with all its connections
  through Objection's eager loading, as if the NetSuite objects were tables in the tenant
  database. Seen with `team-assignment.netsuite_id` (to Team Assignment) and an
  `employee_id` (to NS Employee Record); both fields were removed again
  ([netsuite-hr-update.md §14.1](netsuite-hr-update.md#141-the-object-team-assignment)).
  `entity."NS Entity"` is the same kind of field; its rows are written straight to MySQL,
  so it has not shown (inference).

---

## 6. P2: process engine

All in [processes.md §7](core/processes.md#7-traps).

- [ ] **PE1** (V, T) Timer time of day drifts by the browser's UTC offset on each save
  (+7 h seen from Thailand); a
  monthly timer set to "last" stops that tenant's other timers. Traps 6-7.
- [ ] **PE2**  (V/I) Exclusive gateway has no default branch; a task with no outgoing flow
  does not mark the instance as error; "Terminate" End does not terminate; several pools
  likely break the engine. Traps 8-12.
- [ ] **PE3**  (V) In-flight instances mix the snapshot with the live definition. Trap 13.
- [ ] **PE4**  (I) Shared element objects across concurrent instances; `InsertRecord.results`
  grows forever. Trap 15.
- [ ] **PE5**  (V) Participant `users()` ignores field-based users; Email reports most errors
  as "server refusing to connect". Traps 16-17.
- [ ] **PE6**  (V/I) Promises that never settle (AccountingFPYearClose, External), an
  Approval without `formBuilder` throws, External URL templates call a missing method.
  Traps 18-21.
- [ ] **PE7**  (I) Form tasks depend on the request user: skipped for timer runs, sent to
  whoever's request is running, and a closed popup leaves the instance waiting. Trap 22.
- [ ] **PE8**  (V) Answered approvals stay in other inboxes until reload; thin error handling
  in `userform.*`. Traps 26-27.
- [ ] **PE9**  (I) Instance columns are TEXT (about 64 KB) while `_prevState` grows; an
  unknown element key breaks the tenant until restart. Traps 28-29.

- [ ] **PE11** (T, cause V) NetSuite HR Update "Updated Assignments": 15 runs wait forever
  at the Form "Ask this User to confirm with the reason" (a popup, no inbox row); 19 more
  wait on unanswered inbox notices. The 15 are left by the HR Teams widget on purpose: it
  hides that popup when it decided no approval is needed, so each such save adds one
  waiting run. [netsuite-hr-update.md §5](netsuite-hr-update.md#5-test-data-and-runs-in-this-stack)
  **Fixed in the working tree on 2026-10-03** (C9, C10): the Form and the hiding code are
  gone, so no new run waits on it. Runs already waiting stay so.
- [ ] **PE12** (T) A run that logs a configuration error is saved as `completed`, not
  `error`, so the Monitor's error filter misses it (inferred). Seen on the intentionally
  switched-off New Assignments process (no flow out of Start on purpose,
  [netsuite-hr-update.md §3](netsuite-hr-update.md#3-new-assignments-is-switched-off-on-purpose)), so a real misconfiguration would look the same. [processes.md §7](core/processes.md#7-traps)
- [ ] **PE13** (V, T) NetSuite HR Update: the Email tasks "Notify Success" and "Notify
  Fails" crash with `Cannot read properties of undefined (reading 'users')` (From is the
  current lane; the process has no lanes), so the run ends as `error` after the data was
  already changed. Code side: `resolveAddresses()` does not check for a missing lane.
  **Owner, 2026-10-03: ignore for now.** Email tasks are not in use yet, and the tasks
  before them work. [processes.md §7](core/processes.md#7-traps) trap 33
  Both tasks went with the cross-entity part on 2026-10-03 (C10); `resolveAddresses()` is
  unchanged.
- [ ] **PE14** (V, T) NetSuite HR Update: "Get Other Entity IDs by Principal Assignment" has
  no employee filter, so it returns every entity with any current principal (155), and
  the HR-users query that uses it asks the HR of every other entity where the person has a
  record. **Owner, 2026-10-03: this is the next step to fix**, together with PE15.
  [netsuite-hr-update.md §9.4](netsuite-hr-update.md#94-the-cross-entity-part-only-in-the-41-element-version)
  **Gone in the working tree on 2026-10-03** (C10): the block was removed; the new process
  asks only the entity that holds the principal.
- [ ] **PE15** (V, T) `set_pluck` on a connect field re-reads the linked rows with every
  relation populated; through a NetSuite object that is one SuiteQL read per relation
  (PE14's pluck read 22 pages of results). [processes.md §7](core/processes.md#7-traps) trap 32
  The new principal process plucks no connect field (C10), but the lookups that remain in
  "Updated Assignments" (§9.2 of netsuite-hr-update.md) still do, on every assignment
  save.
- [ ] **PE16** (V, T) NetSuite HR Update: in "Ask Other Entity HR to Approve", the field
  "Entity of the current Principal Team Assignment" shows the requesting entity (it is bound
  to "Get Entity Name in this Assignment").
  [netsuite-hr-update.md §9.4](netsuite-hr-update.md#94-the-cross-entity-part-only-in-the-41-element-version)
  **Gone in the working tree on 2026-10-03** (C10): the new approval form takes both
  entity names from the request row.
- [ ] **PE17** (V) NetSuite HR Update: "Get Job Description in the other Entity" filters on
  `custrecord_team_assign_job_desc` = the assignment id instead of `id`, so it finds nothing
  and the new assignment in the other entity loses its job description.
  [netsuite-hr-update.md §9.5](netsuite-hr-update.md#95-after-approval-only-in-the-41-element-version)
  **Gone in the working tree on 2026-10-03** (C10): the new process copies the job
  description from the request row.
- [ ] **PE18** (T) NetSuite HR Update: runs for the same assignment that start in the same
  second each insert a "latest" `history` row; one keeps the column default
  `2026-01-26 21:00:23`, which a notice can then show as "Submitted Timestamp" (2 of 21
  records). Owner: leave `history` alone for now; listed only.
  [netsuite-hr-update.md §9.1](netsuite-hr-update.md#91-bookkeeping-in-history)
- [ ] **PE19** (V, P4) NetSuite HR Update: the application definition lists two process ids
  with no definition (`856d977a-…`, `014580b4-…`).
- [ ] **PE20** (V) No process element can delete a record: the query language has find,
  first, pluck, save and update, and there is no delete task. "cache-principal-change
  approval" therefore only sets a status, and the HR Teams widget deletes finished rows.
  [netsuite-hr-update.md §12.2](netsuite-hr-update.md#122-the-flow)
- [ ] **PE21** (V, T) An exclusive gateway cannot test a query task's output unless the
  saved parameter is named after the plucked field's id. `getFieldVal()`
  (`class_core/FilterComplexCore.js:7-45`, the lookup at `:35-36`) looks for a process key
  ending in `.<field id>`; query outputs are keyed `<task id>.<parameter>`
  (`class_core/ql/ABQLSetSaveCore.js:72`). Only trigger data and approval answers work as
  built in the designer. **Proven on 2026-10-04:** two processes that differ
  only in the saved names read the same item; with ordinary names both gateways chose No
  although the run held `Done = 1` and `Name = "Gear"`, with field-id names both chose Yes
  ([processes.md §7.1](core/processes.md#71-seeing-trap-36-pe21)).
  "Principal Change Approval" uses the field-id names on purpose. A Calculate task's value
  probably cannot be tested either (its fake field has no id; read from code, not tested).
  [processes.md §7](core/processes.md#7-traps) trap 36
- [ ] **PE22** (T) A run that takes longer than about 25 s after an inbox answer logs
  `Request timed out.` and `EOVERTIME:[process_manager.run] Handler response after timout`
  developer errors: the answer's call to `process_manager.run` gives up after its resends
  while the run carries on and completes (55 s on 2026-10-03; every run since took 11 to
  20 s and stayed under the limit).
  [netsuite-hr-update.md §10.1](netsuite-hr-update.md#101-with-the-37-element-version-and-the-widgets-dialog)
- [ ] **PE23** (V, T) An Approval whose recipients resolve to nobody is created anyway and
  waits forever. `ABProcessTaskUserApproval._requestNewForm()` passes an empty list on, and
  process_manager `handlers/userform-create.js` creates the form for no user and no role; it
  warns only when names were given and none matched. 19 such forms were pending in this
  tenant on 2026-10-04. In NetSuite HR Update it leaves a principal-change request
  `pending` for good (D9). [processes.md §7](core/processes.md#7-traps) trap 40
- [ ] **PE24** (V, T) Process triggers from appbuilder go through a circuit breaker with a
  3 s timeout (`utils/processTrigger/manager.js`, opossum; the defaults, because
  `appbuilder/app.js` passes the `AB.config()` promise unawaited, AGENTS.md §7). A trigger
  whose run holds `process_manager.trigger` longer, as a run of the 41-element "Updated
  Assignments" does (28 to 54 s before it raises the reason Form), times out and is saved
  in `processTriggerQueue`, which retries every 30 s; once half the calls fail, the breaker
  opens for 30 s and sends every trigger straight to the queue. Seen on 2026-10-30: with two
  principal changes saved together (four saves), the other three triggers reached
  process_manager only from the queue, 64 to 84 s after their saves, so the second change's
  Form came 107 s after its save. No run was started twice.

- [ ] **PE25** (V, T, 2026-11-25) **Saving a new process element does not add it to its
  process.** `new Cls(values, process, AB)` and `await element.save()` write the element's
  definition row with its `processID`, but the process keeps `elementIDs: []` until
  `process.elementAdd(element)` and `await process.save()` (seen building "Team Assignment
  Request" from the console). Inferred from `ABProcessCore` reading only `elementIDs`: such
  a process has no elements at run time; not run that way. [processes.md §6.1](core/processes.md#61-building-or-changing-a-process-from-the-browser-console)

---

## 7. P2: browser portal and widgets

Trap numbers refer to [frontend.md §10](core/frontend.md#10-traps) and
[widgets.md §8](core/widgets.md#8-traps).

- [ ] **W1** (V) `E_REAUTH` leaves the caller's promise unsettled. Frontend trap 2.
- [ ] **W2** (V) `networkType: "relay"` crashes boot (web and PWA), and `Network.init` has
  unreachable reconnect code. Frontend trap 3, [mobile.md §8](core/mobile.md#8-traps).
- [ ] **W3** (I) Under the `rest` network type other widgets never see saves. Frontend
  trap 4.
- [ ] **W4** (V) Boot errors never reach Sentry; the disconnect banner is never installed.
  Frontend traps 6-7.
- [ ] **W5** (V) Plugin labels are never used, so ABDesigner and HRTeams cannot be
  translated. Frontend trap 10.
- [ ] **W6** (V, effect I) The client-side app filter passes every tenant role, so it
  filters nothing. Frontend trap 14.
- [ ] **W7** (V) `ABDataCollection.warningsEval` calls `datacollectionById` and throws on
  linked DCs; `!x ?? y` never skips removed child views. Frontend traps
  16-17.
- [ ] **W8** (V) Grid filters apply to every widget on the same DC; grid sort can reload
  the whole table. Widgets traps 1-2.
- [ ] **W9** (V/I) Form validation rules leak between forms; fast cursor changes can show
  stale data; server save errors can show nothing. Widgets traps 6-7
  and 9.
- [ ] **W10** (V) The custom foreign key filter picks the wrong column when `indexField2` is
  set. Widgets trap 10.
- [ ] **W11** (I) Connect options and the CSV importer load the whole linked table. Widgets
  traps 11 and 17.
- [ ] **W12** (V) DOCX builder crashes when a followed DC has no cursor; the scheduler
  extends the reports backend. Widgets traps 18-19.
- [ ] **W13** (I) Charts count only the loaded rows (a page, not the table). Widgets trap 15.
- [ ] **W14** (V) The `?v=ecs` cache buster never changes, so browsers can keep old
  ABDesigner and HRTeams bundles.
  [hrteams-widget.md §1.1](plugins/hrteams-widget.md#11-the-cache-busting-trap)
- [ ] **W15** (V) Mobile QR menu entries remain for a retired feature; upstream api_sails
  still routes their endpoints (`GET /relay/user-qr`, `GET /mobile/qr/:ID`; S38).
  Frontend trap 23. Site Administration also still has a "Settings / Relay / QR Codes" tab
  ([site-administration.md §2](core/site-administration.md#2-site-administration)).
- [ ] **W16** (V, T) Two `loadData` replies for one DC within 100 ms: the first reply's
  promise never settles, and anything awaiting it waits forever. Seen 2026-10-02: two
  "Employee" DCs of NetSuite HR Update kept pending jobs on 2 of 2 loads. Seen again on
  2026-10-05: 6 DCs of the HR Teams chart with a pending job, 3 of them with a pending
  `reloadPromise`; it hangs the chart's "Refreshing" in HR Teams 1.0.21, which has no
  guard (production). Seen on 2026-10-16 on 1.0.21: every load as hr.mock.cni had 4 or 5 such jobs, which
  the server had answered in 1 to 9 s, and 4 loads of 6 hung on them. Seen on 2026-10-30 on
  `master` (1.0.22, with the guard): after each save of a Team Assignment, "Employee
  Assigned" and "Employee Unassigned" still held a `reloadPromise` and a `reloadTimer`
  145 s and more after their rows were back, twice in two tries. Frontend trap 28.
- [ ] **W17** HRTeams (V, T): the chart finishes "Refreshing" only while its tab is
  visible (it waits on `requestAnimationFrame`), and `refresh()` has no timeout or
  `catch`. Fine for normal users; a trap when testing in a background tab.
  [hrteams-widget.md §5](plugins/hrteams-widget.md#5-testing-notes)

- [ ] **W18** ABDesigner (T): when a migrate call times out, the "Create Field" popup
  stays busy forever; only a page reload frees it. [abdesigner.md §13](plugins/abdesigner.md#13-walkthrough-building-an-app-from-scratch-observed)
- [ ] **W19** platform_web or api_sails (T, cause I): every load of `SITE_SCOPE` rows logs
  `Error parsing JSON data for column: objectIds`. The column holds valid JSON arrays in
  the DB, but the browser receives them comma-joined, so the CSV pack/unpack loses the
  JSON (inferred).
- [ ] **W20** HRTeams (T): the "HR Teams" widget is offered in Add Widget for every app,
  although it is designed only for NetSuite HR Update (AGENTS.md §1). Decide whether to
  hide it.
- [ ] **W21** platform_web (T): a form widget with no data collection yet makes
  `warningsEval` throw (`View[form] didn't define a dataviewID`) instead of listing a
  warning; the error repeats in the console while the designer redraws.
  [abdesigner.md §13](plugins/abdesigner.md#13-walkthrough-building-an-app-from-scratch-observed)
- [ ] **W23** platform_service / platform_web (T): NetSuite date fields. A JS `Date` sent
  through the model is stored as its UTC date, a day early east of UTC (local midnight
  2026-10-03 at UTC+7 was stored as 2026-10-02); a `"YYYY-MM-DD"` string is stored as
  given. A reply like `2026-10-01T17:00:00.000Z` is only local midnight of 2026-10-02, so
  the 2026-10-02 case was fine. Once (2026-10-02) dates read through the model came back as
  `{}`; not seen again. [server-platform.md §9](core/server-platform.md#9-traps) trap 24
- [ ] **W24** HRTeams (V, T): every portal load in a tenant that loads the plugin sends
  four `PUT /definition` (`index.js` `apply()` calls `viewRemove` and `viewInsert` on the
  parent, and each saves it), whichever page is opened: seen on the Claude Sandbox "Tasks"
  page on 2026-10-03. Builders and admins rewrite two NetSuite HR Update definitions (the
  "Teams" page and its widget) just by opening the portal; other users get four
  `Forbidden.` errors and four uncaught rejections.
  [hrteams-widget.md §1.3](plugins/hrteams-widget.md#13-every-page-load-re-saves-two-definitions)
- [ ] **W25** HRTeams (T): the edit form refuses an End Date equal to the Start Date ("The
  End Date must be later than the custrecord_team_assign_date_begin.", a raw column name),
  so an assignment cannot be ended on its first day, though the process does exactly that.
- [ ] **W26** HRTeams (V, I): when a principal change needs approval, the form saves only the
  principal flag (`"1"`, then `"0"`); any other change made in the same form is dropped
  (`ABViewOrgChartTeamsComponent.js:1042-1068`).
  [hrteams-widget.md §3](plugins/hrteams-widget.md#3-the-change-to-principal-flow)
  **Fixed in the working tree on 2026-10-03** (C9): the other changes wait in the request
  and are applied with the approval.
- [ ] **W28** platform_web inbox (T): the forms of one process are grouped under one entry
  named after one of them, and the dialog keeps that title while paging, so "Notify Success
  in App" showed up as page 2 of "Notify of an Edited Assignment".
- [ ] **W29** HRTeams (V; not reproduced, P4): dropping an RC on a team: the "already exists"
  test `team?.id ?? team == teamId` would be true for any linked object. At runtime
  (2026-10-03) the arrays held plain ids, so drops worked; it only bites if objects appear.
  [hrteams-widget.md §7.5](plugins/hrteams-widget.md#75-responsibility-centre-rc)
- [ ] **W30** HRTeams (V; not reproduced, P4): removing an RC filters with
  `relatedTeam.id ?? relatedTeam != rcId`, which would keep every object entry. At runtime
  the column held plain ids and the link was removed in NetSuite. [hrteams-widget.md §7.5](plugins/hrteams-widget.md#75-responsibility-centre-rc)
- [ ] **W31** HRTeams (V, T): dropping a team node on its own parent returns from
  `_fnDropNode()` without `ready()`, so the Filter button stays disabled (seen 2026-10-03;
  the next action that calls `ready()` clears it).
  [hrteams-widget.md §7.7](plugins/hrteams-widget.md#77-other-details)
- [ ] **W32** HRTeams (V): the Responsibilities picker lists only Team Responsibilities whose
  "updated by" email is the current user's (`is_current_email`), so one HR user cannot pick
  another's. Intended or not is unknown. [hrteams-widget.md §7.4](plugins/hrteams-widget.md#74-responsibilities)
- [ ] **W33** HRTeams (T, cause unknown): seen once each on 2026-10-03, not reproduced: after
  a move that also changed the supervisor, the old card stayed in the new team and the new
  record was not drawn; later the panel listed everyone as Unplaced. NetSuite was right; a
  reload fixed it. [hrteams-widget.md §7.8](plugins/hrteams-widget.md#78-what-each-feature-writes)
- [ ] **W34** HRTeams (V, I): paths that send a JS `Date` straight to the model (the edit
  form's "close and create new", `_updateWithNoPrincipal()`) inherit W23: between 00:00 and
  07:00 Thailand time they would write yesterday's date. The drop paths format dates first.
- [ ] **W35** HRTeams (V, P4): the designer's Pan, Zoom, Depth and Export settings do nothing;
  `_refreshOrgChart()` hardcodes `pan: true, zoom: false` and nothing reads the others.
- [ ] **W36** HRTeams (T, cause not traced, P4): when the process ends an assignment that an
  open chart holds, the chart reloads its data collections by itself (GET Team ×2, Team
  Assignment ×2, Responsibility Centre, Team Responsibility, NS Employee Record ×5, seen at
  17:30:16 and 17:34:31 UTC on 2026-10-03). That reload runs before the process has created
  the new rows, so on its own it leaves the chart stale; `_refreshWhenIdle()` reloads again
  after the request finishes (C9). Which code starts the first reload was not traced.
- [ ] **W37** HRTeams (V, T, P2): `_fetchAllData()` loads a DC to its end with
  `while (records.length < totalCount) await dc.loadData(0, CONST.RECORD_LIMIT)`. Each pass
  asks for the same first 1000 rows (the paged call `loadData(records.length)` is commented
  out above it), so a DC with more than 1000 rows never leaves the loop: requests without
  end, and "Refreshing" for good. **Seen on 2026-10-29** on HR Teams `master` (1.0.22), as
  admin: after switching the entity to "Korea, South", the browser read NS Employee Record
  (`527e22a3`) again every 3.5 s (50 reads in 3 minutes) and the card stayed on "Changing
  to a new entity / Refreshing", with 2 teams drawn and no cards, until the page was closed.
  The loop starts again on every refresh. This is GitHub issue #365 ("KCCC Team Data doesn't
  finish loading"). That Korea's DC holds more than 1000 rows is inferred, not counted.
  [hrteams-widget.md §5](plugins/hrteams-widget.md#5-testing-notes)
- [ ] **W38** platform_web (V, T, P2): a load that fails leaves the DC "initializing" for
  good. `loadData()` sets the status before it asks the server, and on a failed request
  (`platformFind().catch()`) it only rejects, so the DC never emits `initializedData` and
  anything waiting for it (`waitForDataCollectionToInitialize()`, `waitReady()`, linked
  DCs) waits forever. Seen 2026-10-05: NetSuite answered one "Team Responsibility" read with
  a 503 ("Service Unavailable"), and the HR Teams chart stayed on "Initializing DCs" (HR Teams 1.0.21; 1.0.22 has a guard).
  Seen again on 2026-10-16 on "NS Entity" at page load (a 503 after 21 s, during a test
  that reloaded every 10 to 20 s), with the same result. And on 2026-10-29, after about ten page loads and
  entity switches in 15 minutes (one of them W37's endless reads): an `appbuilder.model-get`
  timed out after its 5 resends (`Request timed out.`, 14:20:45 UTC), and the chart stayed on
  "Initializing DCs".
  [frontend.md §10](core/frontend.md#10-traps) trap 30
- [ ] **W39** platform_web (V, T, P2): `waitForDataCollectionToInitialize(DC)` calls
  `eventRemove("initializedData", DC)` before it adds its own listener, so when one DC
  starts two loads that both wait on the same DC, the first load's listener is removed and
  that load never sends its request: no pending job, and a `reloadPromise` that never
  settles. Seen 2026-10-05 on "Employee Assigned" and "Employee Unassigned" (both filter on
  "All Assignments"); the HR Teams chart does not wait on those two. Seen again on every
  load checked on 2026-10-16 (6 of 6, as admin and as hr.mock.pxr): both DCs were loaded by
  another call, yet each kept its `reloadTimer`, had no pending job, and held a
  `reloadPromise` that never settled. The Staff Assignment panel still showed its lists.
  [frontend.md §10](core/frontend.md#10-traps) trap 31
- [ ] **W40** HRTeams (V, T, P2): **every chart draw sends one NetSuite read per team, all at
  once.** `_fnCreateNode()` runs `teamCanDelete()` for each team node (an async block at the
  end of the node setup), and for a team that may be inactivated and has no loaded
  assignment it asks the server for one (`Team Assignment` where the team is that team,
  `limit: 1`). They all start together while the card shows "Refreshing": the api_sails log
  of 2026-10-15 has about 40 such reads within 0.2 s at 06:01:34, and again at 06:04:34.
  appbuilder sends at most 35 NetSuite requests at a time and queues the rest
  (`CONCURRENCY_LIMIT_MAX` in `ABModelApiNetsuite.js`). The owner says NetSuite rejects
  reads that come too often. A small entity such as AEP (2 teams) sends almost none.
- [ ] **W41** HRTeams (V, T, P2): **a failed "NS Entity" read at page load still hangs the
  card on "Initializing DCs"**, even with the guard of HR Teams 1.0.22. The entity DC's first load starts
  before `DcContainer.init()` attaches the guard: `init()` starts the team DC first, and the
  team DC's load starts the entity's through `waitForDataCollectionToInitialize()`. That
  load is never tried again, W38 leaves NS Entity "initializing" for good, and Team, Team
  Assignment and NS Employee Record wait on it. Caught on 2026-10-16 on the 34th scripted
  admin reload, after NetSuite answered the read with a 503 after 21 s; the owner points out
  that this 503 came from the test's pace (a reload every 10 to 20 s), as NetSuite rejects
  reads that come too often. A fix in HRTeams: guard the entity DC before the team DC loads,
  or load a DC again when it stays "initializing" with no job pending.
  [hrteams-widget.md §5](plugins/hrteams-widget.md#5-testing-notes)
- [ ] **W42** HRTeams (V, T, P2): **a filter can leave out the cards of the teams it
  finds.** A team that only leads to a match is drawn as a title-only box, with no sections
  (`_fnCreateNode()`, `data.filteredOut`). When such a team has an RC, `_refreshRcView()`
  finds its box but no RC section in it, and `_addRcToGroup()` throws `TypeError: Cannot
  read properties of null (reading 'appendChild')`: it has no null check, unlike
  `_addContentRecordToGroup()`. `refresh()` then skips `_refreshContentView()`, so the
  matching teams show no cards, and the RCs after the failing one are not drawn either. Up
  to 1.0.21 the same error also kept "Refreshing" up for good, with the Filter button
  disabled, because the RC step was a `new Promise(async (next) => …)` that never called
  `next()`; clicking the card hid it. Reported from staging on 2026-10-16, before 1.0.22
  reached it (CNI - NS Track, team name "Test": "5451-National Leadership Team" and "QX" as
  title-only boxes, "Test" with empty sections, the card on "Refreshing", Filter greyed).
  Reproduced locally as hr.mock.cni the same day, each time after a page load that had
  finished cleanly: with 1.0.21 the card stayed up for 46 s, until clicked, and "Test"
  showed 0 of its 2 cards; with 1.0.22 (the guard) the card left after 0.6 s and the
  Filter button came back, but "Test" still showed 0 of 2, with the same error. The box
  that fails is "QX", which has 5 RCs: the team name "QX" draws it in full (5 RCs, 3 cards)
  with no error. Fix: return early in `_addRcToGroup()` when the box has no RC section
  (`if ($groupSection == null) return;`). Tried on 2026-10-16 by patching the method in the
  browser only (testing.md §3.3): "Test" showed its 2 cards, with no error, and the chart
  without a filter was unchanged (14 teams, 37 cards, 8 RCs). Not in the code yet.
  [hrteams-widget.md §7.6](plugins/hrteams-widget.md#76-filter)
- [ ] **W43** HRTeams (V, T, P2): **a card can be left out when the cards of its team are
  sorted.** `_addContentRecordToGroup()` puts a new card in place by comparing NS Employee
  Record rows of the data panel DC. It checks the new card's row for null, but not the row
  of the card it is compared with, which is `undefined` when that row is not in the DC
  (`getData()` searches loaded rows only, AGENTS.md §7). `sortByEmployeeLastname()` then
  reads `.lastname` of `undefined` and throws inside the async block, before the new card
  is inserted. Seen on staging on 2026-10-16: two `TypeError: Cannot read properties of
  undefined (reading 'lastname')` on each page load as the user the owner had switched to;
  none locally as hr.mock.cni. From the code, each one leaves one card out (inferred, not
  counted). A fix in HRTeams: skip the comparison when the other card's row is missing.
- [ ] **W44** HRTeams (T, P2): **every card can be drawn twice after an entity switch.**
  Seen once in three tries on 2026-10-29 on HR Teams `master` (1.0.22), as admin: the page
  loaded on AEP ("No Team"), the entity was then set to "CNI - NS Track", and the chart
  showed 74 cards for 37 assignments, each card twice with the same element id
  (`contentnode_<id>`), on one chart of 14 teams. The two other switches from AEP to CNI
  that day drew 37. Not traced. Inference: two `refresh()` calls overlapped (nothing stops a
  second one while the first runs), and both added the cards to the same chart.
- [ ] **W45** HRTeams (V, T, P2): **extra "Add Team" windows cannot be closed with X**
  (GitHub #361). `_showTeamFormPopup()` builds a new Webix window with the same id each time
  the "+" of a team is pressed, without removing the one already open, and the X handler
  looks the window up by that id (`$$(self.ids.teamFormPopup)`). After the first X, the id
  points to nothing, so every other X throws `Cannot read properties of undefined (reading
  'blockEvent')`. Reproduced on 2026-10-29 on `master` (1.0.22): "+" three times on "QX"
  opened three windows; one closed with X, the two others only with Esc.
- [ ] **W46** HRTeams (V, T, P3): **collapsing and expanding teams can leave teams hidden
  until a reload** (GitHub #200, #424). The chart library (`js/orgchart-webcomponents.js`,
  unchanged since 2025-02-12) hides siblings with the parent, and `showParent()` shows only
  the parent, so siblings and their children stay hidden. Reproduced on 2026-10-29 on
  `master` in CNI - NS Track: collapsing and re-expanding above and below "Beijing City" left
  4 of 14 teams on screen; toggling the side arrows of "5451-National External Support" and
  then the National Leadership Team's own arrow brought back only External Support. Adding or
  moving a team calls `addSiblings()`, which ends with `showSiblings()` and so expands teams
  the user had collapsed (GitHub #376, #415; read in code, not run).
- [ ] **W51** platform_web (V, T, P4): **closing a form while a connect field still loads
  its options logs an unhandled `TypeError`** in the console: "Cannot read properties of
  null (reading 'getElementsByTagName')", from Webix's `getInputNode()` under
  `setValue()`. For a connection to one record, `_onChange()` in
  `viewComponent/FNAbviewformConnectComponent.js` (ab_platform_web `8707f2fe`, lines
  188-249) takes `$$(ids.formItem)`, awaits `field.getAndPopulateOptions()`, then sets the
  value on that item, which may have been destroyed during the wait. Seen on 2026-11-03 in
  the HR Teams edit form (MBE, card 46): on HR Teams `master` 1.0.23 when the form was
  closed with its X 0.3 s after it opened, and on 1.0.25 when Save closed it 0.8 s after it
  opened. Nothing else goes wrong; the form is already gone
  ([widgets.md §8](core/widgets.md#8-traps) trap 23).
- [ ] **W52** HRTeams (V, T, P2): **the supervisor change made while moving a card is sent
  without waiting for it.** A move of a card, to another team or to the other section of
  the same team, first asks "Change Supervisor for …"; after "Assign New Supervisor" and
  "Yes", `_fnContentDrop()` writes the employee's `custentity_ccc_supervisor` with
  `dataPanelDisplayDC.model.update()`, and nothing awaits or catches it. Seen on
  2026-11-03 with HR Teams 1.0.25 and every write held by a test page (testing.md
  §3.3): the end and the create of the assignment were answered as successes while the
  supervisor write stayed held, and Kovács could already be edited again, so the edit lock of
  1.0.25 does not count this write; when it then failed, the user got no message and the console showed
  an unhandled rejection. The silent failure is the same on `master` (read in code). A
  second move of the same person in that time can start a second supervisor write
  ([hrteams-widget.md §6.5](plugins/hrteams-widget.md#65-what-happens-on-drag-and-drop)).
  Still open in 1.0.25 (on staging). Seen again with the 1.0.25
  build on 2026-11-05: with the end and the create answered, Kovács could be edited while
  the supervisor write was still held, and when it failed there was no message.
- [ ] **W53** HRTeams (V, T, P2): **a save that fails tells the user nothing.** The save
  of the edit form (`_fnShowContentForm()`) and a drop (`_fnContentDrop()`) catch the
  error and only log it (`console.error`, under "TODO (Guy): The update data error."), and
  platform_web only rejects the request and emits `error.badRequest` or
  `error.badServer`, which nothing listens to. The edit lock of 1.0.25 ends, so the cards can be
  edited again, but no message or window says that the change was not saved: after a
  failed form save the card keeps its old values, and after a failed move the card stays
  where it was dropped until the page loads again. Seen on 2026-11-05 on 1.0.25, with the
  test page failing held writes with a 409 (testing.md §3.3). 1.0.21 (production) has the
  same catches, and so does `_fnDropNode()`, which moves a team (read in code, not run).
  W52 is the same problem for the supervisor write of a move.

---

## 8. P2: ABDesigner

All in [abdesigner.md §12](plugins/abdesigner.md#12-traps) (trap numbers in brackets).

- [ ] **A1** (V) Label format save reports an error after it succeeded. [3]
- [ ] **A2** (V) System apps are shown to plain Builders and system objects are hidden from
  the query join tree (`isSystemObj` typo). [4]
- [ ] **A3** (V) Object workspace views live only in one browser's storage. [5]
- [ ] **A4** (V) Bulk writes from the browser, one request per row (required field with a
  default, CSV import). [6]
- [ ] **A5** (V) API response field clearing never works. [8]
- [ ] **A6** (I) Deleting a process shape deletes its element at once, while the diagram
  saves only on Save; unconfigured tasks have no visible marker. [10-11]
- [ ] **A7** (V, effect I) Copy page lands at the root and stacks listeners. [12]
- [ ] **A8** (V) Property edits save 3 seconds late; Add Widget has no error path; "Data used
  in…" does nothing; an incomplete DC filter wipes the filter. [13-16]
- [ ] **A9** (V) Sidebar and list settings never restore (`AB.Storage.get()` Promise). [18]
- [ ] **A10** (V) App import reloads the whole page. [20]
- [ ] **A11** (V) The mobile app form still offers `relay` and sets `apptype: "web"`; the web
  app form piles up tutorial-manager views. [21-22]
- [ ] **A12** (V) Small UI bugs: imported-field flags ignored, duplicate-column message
  shows "undefined", warnings HTML not escaped. [23-25]
- [ ] **A13** (V) Chart and gantt panels hide system DCs from System Builders and show them
  to everyone else. [widgets.md §8](core/widgets.md#8-traps) trap 20

---

## 9. P3: mobile PWA

All in [mobile.md §8](core/mobile.md#8-traps).

- [ ] **M1** (I) Bundles are unhashed and loaded without `?v=`, so phones can run an old
  build; labels and meta reuse the definitions timestamp as their cache buster.
- [ ] **M2** (V) `AB.notify` only logs to the console, so PWA errors never leave the device.
- [ ] **M3** (V) "Log out" never calls `/auth/logout`; login goes to the demo `/list` page.
- [ ] **M4** (V) The nested core tracks `importOnly`, not `v2`, so the PWA runs an older
  class_core than the web portal.
- [ ] **M5** (I) `build.sh` never builds platform_pwa; the web image ships whatever
  `assets/mobile` exists. [orchestration.md §3](orchestration.md#3-npm-scripts-and-shell-scripts)

- [ ] **M6** platform_pwa (T): a mobile app with `networkType: "socket"` never boots
  (`io is not defined`; the socket.io client is still a TODO). Only `rest` works, but the
  ABDesigner form offers all three. [mobile.md §8](core/mobile.md#8-traps)
---

## 10. P3: dev environment, scripts and tests

- [ ] **E1** (V) `build.sh` is unguarded and destructive, always pushes, breaks under
  `npm run build` with an `allow-scripts` npmrc entry. [AGENTS.md §2.1](../AGENTS.md#21-destructive-scripts)
- [ ] **E3** (V) No restart policies and no healthchecks; `docker compose ps` is not a
  health signal. [AGENTS.md §7](../AGENTS.md#7-traps)
- [ ] **E4** (V) e2e setup: `reset-user.sql` is missing (becomes a directory),
  `CYPRESS_BASE_URL` points at the wrong port, `test-reset.sh` hardcodes its image and exits
  0 on failure, and the reset always hits the admin database (I).
  [AGENTS.md §7](../AGENTS.md#7-traps), [testing.md §2.4](testing.md#24-imports-and-reset)
- [ ] **E5** (V) `npm run test:e2e:ab-designer` matches 0 specs; spec `0003_import_cars`
  fails because `app_test.json` was never committed; the test stack reuses the dev stack's
  ports (I). [testing.md §2.1](testing.md#21-configs),
  [testing.md §2.2](testing.md#22-specs-teste2ecypresse2e)
- [ ] **E6** (V) `npm run logs -- <service>` tails everything; `npm run swarm:logs` is
  broken. [AGENTS.md §3](../AGENTS.md#3-commands)
- [ ] **E7** (V) api_sails lint fails at HEAD (1401 errors on 2026-09-28), so its
  `npm test` fails too; tenant_manager's `npm test` is lint with `--fix`; several unit test
  stubs import a missing `src/handler.js`. [AGENTS.md §9](../AGENTS.md#9-validation),
  [testing.md §1](testing.md#1-overview)
- [ ] **E8** (V) api_sails `npm run doc` fails on
  `api/controllers/metric_manager/metrics-information.js`. [AGENTS.md §6](../AGENTS.md#6-conventions)
- [ ] **E9** (V) Dead or misleading files: `nginx/default.conf`, root
  `assets/`, `test/setup/test-compose.yml`, the stale `.gitmodulescp`, the `web_assets`
  volume. [AGENTS.md §2.3](../AGENTS.md#23-paths-that-are-not-what-they-look-like)
- [ ] **E10** (V) Dependency hygiene: undeclared imports in platform_web (`lodash`,
  `moment`, `nanoid`) and platform_service (`knex`, `uuid`, `async`, `mysql`); `chai` as a
  runtime dependency; ABDesigner's missing `url-loader` and unused `semver`.
  [frontend.md §10](core/frontend.md#10-traps), [abdesigner.md §12](plugins/abdesigner.md#12-traps),
  [server-platform.md §9](core/server-platform.md#9-traps)
- [ ] **E11** (V) Telemetry: Sentry's 5% sample rate also drops 95% of
  `AB.notify.developer` reports; the slow-network worker pings google.com from every
  browser. [frontend.md §10](core/frontend.md#10-traps) trap 26
- [ ] **E12** (V) MariaDB `--wait-timeout=60` still aborts idle connections from ab-utils'
  shared mysql pool, which has no idle timeout (harmless log noise).
  [AGENTS.md §7.1](../AGENTS.md#71-startup-log-triage)
- [ ] **E13** (T) On rootless Docker, api_sails cannot store an upload: `POST
  /definition/import` (AB Designer's Import) answered `{"status":"error"}` on 2026-10-30,
  and the log said `Error writing file /app/.tmp/uploads/<uuid>.json ... EACCES`. Same cause
  as the `auth.log` problem ([AGENTS.md §7](../AGENTS.md#7-traps), Local environment); not
  fixed. Definitions can still be written one by one
  ([netsuite-hr-update.md §2.4](netsuite-hr-update.md#24-switching-versions-in-this-tenant)).
- [ ] **E14** (T) Upstream api_sails cannot start with its image's command under this
  compose. The image runs `app_waitMysql.js`, which reads `config.datastores.site` from
  `config/local.js`, and upstream has that line commented out (`5ce8600`,
  "try to remove the db required to lift"): `TypeError: Cannot read properties of undefined
  (reading 'site')`, exit 1, and then `web` exits too ("host not found in upstream
  api_sails"). Seen on 2026-10-30 after the restore; a process started before then had kept
  running the old code (C2 had uncommented the line). Since then compose runs
  `command: ["app.js"]`, which lifts without the database and reached every service.
  [AGENTS.md §4.1](../AGENTS.md#41-container-topology)

---

## 11. P4: small bugs and code quality

- [ ] **Q1** platform_web (V): `AB.isString()` is always false; `pluginAPI.platform` is
  undefined in the browser; `ABViewEditorPlugin` reads `view.AB` before its null check;
  `ABPropertiesObjectPlugin.formIsValid()` never returns true. Frontend traps 9, 15,
  18-19.
- [ ] **Q2** platform_web (V): console noise on every socket event, DC load and form
  render. Frontend trap 12.
- [ ] **Q3** platform_web (V/I): login button comes back after "too many attempts"; the
  reset screens ignore errors; `index.ejs` typo `margin:0q`. Frontend traps 21-22
  and 27.
- [ ] **Q4** platform_web (V): grid `ignoreLocal` never set; failed mass update leaves the
  popup stuck; form tree lookup uses the wrong key; `form-url` cannot reach external URLs
  over the socket (I). Widgets traps 3, 5, 8
  and 14.
- [ ] **Q5** platform_web (V): the Lighthouse workflow names `ciLighthouseAuth.js`, the file
  is `.cjs`. Frontend trap 25.
- [ ] **Q6** ABDesigner (V): label panel latent errors (unverified whether they run); dead
  property and editor copies drift from the live ones. Widgets traps 21-22.
- [ ] **Q7** ABDesigner (V): build nits: version string `"0.0.0"`, `.gitignore` uses `//`
  comments. [abdesigner.md §12](plugins/abdesigner.md#12-traps) trap 26
- [ ] **Q8** platform_web (unverified): where the `Selectivity` global comes from.
  Frontend trap 20.

---

## Not listed here

Behavior that is surprising but works as designed (for example `getData()` searching only
loaded rows, or `req.broadcast` finishing before `cb()`) stays in the "Traps" lists of
AGENTS.md and the docs. Add it here only when we decide it is a bug to fix.
