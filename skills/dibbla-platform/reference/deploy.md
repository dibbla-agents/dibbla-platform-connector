<!-- DIBBLA-GENERATED
This file is generated from the Dibbla connector skill source. Do not edit it by
hand: edit the source and regenerate, or your change is gone at the next release.
source: app-hosting-service/mcp-server/skillset/dibbla-platform
source-version: 1.3.21
source-digest: sha256:3d61b10b84ee0522952ef6ef8beb47ae60e73313145261578ffac1bfd89383a0
generator: app-hosting-service/mcp-server/connectorpkg
-->

# Publishing and changing an application

## What every deploy needs, in the order you need it

Check all of these before `platform_deployment_start`. Each one, missing, is a
refusal or a failed build you would otherwise read about afterwards.

1. **A root the platform can build** — a Dockerfile or a `dibbla.yaml`, below.
2. **`REVIEW.md` at the root** — the review gate, below.
3. **A user handbook with a real `subtitle:`** — the review gate, below.
4. **The right mode** — `replace` to create, `patch` with `base_sha` to change,
   `replace` with `update: true` to send a running app's whole tree again.
5. **`platform_app_card` with the `operation_id`** the moment the call answers.

Write 2 and 3 together with the code, in the same tree, wherever that tree
lives before it is deployed. An agent that writes them only after the first
refusal has deployed twice and made the person wait for it.

## A root the platform can build

Whatever you send must be buildable by the platform. That means one of:

- a **`Dockerfile` at the root** of what you send, or
- a **`dibbla.yaml`** at the root naming services that each have one.

Nothing is auto-detected. A tree without either fails **at build**, not at
validation — you will see it in the operation's logs, not in the answer to the
call that started it. If you are writing an application from scratch, write the
Dockerfile too; it is part of the source, not part of the platform.

**The port.** The container must listen on the port the platform routes to:
`port` on the call, or omitted, the Dockerfile's `EXPOSE` (else `ENV PORT`,
else 80). An existing application keeps its port unless you send one. Read
`PORT` from the environment in the code and `EXPOSE` the same number.

**The smallest valid `dibbla.yaml`.** Only needed for more than one service
(an app plus its Connector, a database container); a single Dockerfile needs
none. `version: 1` and `services:` are required; `name:`, `icon:` and
`login:` (the app's name, icon and sign-in page, below) are the only other
app-level keys you will need:

```yaml
version: 1
services:
  web:
    build: .
    port: 3000
    public: true
```

Run `platform_deployment_preflight` on it before you deploy (below).

**The app's name and icon in `dibbla.yaml`.** Top-level `name:` (up to 80
characters) and `icon:` (a path in the source to a PNG, JPEG or WebP picture,
at most 1 MB and at least 64 × 64 pixels; never SVG) set the app's App name
and App icon when the deploy has rolled out. They belong to the app, not to a
service. While a key is in `dibbla.yaml` the field is locked everywhere else —
the Dibbla web interface and the API refuse a change and say it is set in
`dibbla.yaml` — so change it there and deploy. Remove the key and deploy, and
the field can be changed elsewhere again; it keeps its last value. A deploy
waiting for approval changes neither until it is approved and rolled out.

**The app's sign-in page in `dibbla.yaml`.** Top-level `login:` sets the Sign-in
appearance — the page a visitor who is not signed in meets on a login-protected
app — with the fields `title`, `welcome_text`, `primary_color`,
`background_color`, `text_color` (each colour `"#RRGGBB"`, quoted),
`button_style` (`rounded`, `square` or `pill`), `terms_url` and `privacy_url`
(`https://`), and `language` (`en` or `sv`: the language of the sign-in pages
and the account mails). Every field is optional. The same lock rule as `name:` holds per
field: a field in `login:` cannot be changed elsewhere; remove it and deploy to
unlock it, keeping its value. Text against the background must reach 4.5:1
contrast, judged on the page the deploy would produce — `login:`'s colours over
the ones the app already has, the dark default page for a new app — so give
`background_color` and `text_color` together when you change either; a
`primary_color` must reach 3:1 against the background. An unknown
key (`welcome:` instead of `welcome_text:`), a wrong colour or address, or too
little contrast refuses the deploy before the build, naming the key.

```yaml
login:
  title: Welcome to Customer portal
  primary_color: "#1A73E8"
  background_color: "#FFFFFF"
  text_color: "#1F1F1F"
```

**The app's own mail texts** sit under `login.email`: for `verify` (confirm
the address), `existing` (someone tried to sign up with an address that has an
account) and `reset` (forgot password), a `subject` (one line, ≤ 120
characters, `{app_name}` only) and a `body` (plain text, ≤ 2000 characters, a
blank line between paragraphs, never HTML). The body must contain `{link}`; on
a line of its own it becomes the mail's button. Other placeholders:
`{app_name}`, `{expires_at}` (verify, reset), `{sign_in_methods}` (existing).
Left out, a part keeps the mail's standard words. The same lock rule holds per
text.

```yaml
login:
  email:
    verify:
      subject: Welcome to {app_name}
      body: |
        Confirm your address to start using {app_name}.

        {link}
```

```yaml
version: 1
name: Customer portal
icon: ./assets/icon.png
services:
  web:
    build: .
    port: 3000
    public: true
```

`platform_catalog kind=templates` lists the project templates the platform
scaffolds from. They all ship a working Dockerfile, so they are the fastest
answer to "what should this look like".

Exclude build output and dependencies from what you send — `node_modules`, a
`dist` or `target` directory, `.git`. They are rebuilt inside the image, they
count against the bounds below, and sending them is the most common reason a
first publish is refused for size.

**Volumes are part of Business.** On Hobby, a new app with `volumes:` or
`stateful: true` is refused (`PLAN_FEATURE_UNAVAILABLE`, feature `volumes`);
an app that already has volumes keeps them and keeps redeploying.
On Hobby, keep the app's data in a database
(`platform_database_provision`) or a storage bucket
(`platform_storage_bucket_write`) — both are backed up every night, a volume is
not — and do not write `volumes:` or `stateful: true`. `platform_whoami` shows
the plan.

## What the platform requires before it builds: the review gate

Every deploy — from this connector, from the Dibbla CLI, from a `git push` to
an application's `main` — is gated on two files at the root of the source, and
a tree without them is refused with `REVIEW_INCOMPLETE` before anything is
built. The refusal names what is missing; it is in the operation's
`failure_summary` and in `platform_operation view=output`. Fix every item it
lists, then deploy again with a new `idempotency_key`. Paths it mentions under
`.claude/skills/` and the CLI's `--skip-review` belong to the Dibbla CLI, not
to this surface.

- **`REVIEW.md`** — the pre-deploy guardrails report: the result of walking the
  security and privacy checklist over the code you are about to publish
  (secrets in the tree, injection, access control, personal data, and the
  rest), with a status and one-sentence summary in its header. Do the review
  over the source you are about to send, present the findings to the person,
  and write the report; do not write a report that says nothing was checked.
- **A user handbook** — `docs/index.md` or `APP.md` (when both exist,
  `docs/index.md` is the one read). It must open with YAML frontmatter holding
  `subtitle:`: one real sentence for the app's end users, at most 140 bytes.
  It is what the person's users see about the app; it is not developer
  documentation. The `subtitle:` is also the line shown under the app's name
  in the app list, so write what the app does for its users, in plain words
  and no markdown, short enough for two lines on a card ("Book meeting rooms
  for the Stockholm office.", not "A React app" or the app's name again).

  ```markdown
  ---
  subtitle: Keep track of the tasks your team has left to do.
  ---

  # Tasks
  ```

  **Only the `subtitle:` line is checked for leftover scaffolding**: `TODO`
  as a word in capitals, `TBD` or `FIXME` as a word in any case, and
  `placeholder`, `{{` or `<one short` anywhere. Ordinary words pass ("A
  simple list of todos"). The refusal names the placeholder it found; change
  that one line and nothing else — the rest of the handbook, `REVIEW.md` and
  the code are not checked, so never rename an endpoint or rewrite a file to
  satisfy it.

`mode=patch` keeps the files the application already has, so a patch of one
source file passes the gate on the strength of the `REVIEW.md` already
deployed — re-review when the change is more than a small fix. There is no
way past the gate on this surface: the review is the product, not a formality.

## The four sources, and which one you have

`platform_deployment_start` takes exactly one of `files`, `archive`, `source` or
`release`.

**`files` — the tree in the call itself.** `[{file, data, encoding}]`. This is
the path that works with no shell, no filesystem and no git: you wrote the code
in your head, and it goes straight into the call. Bounded at **200 files and
2 MB of decoded content**. Above that the answer tells you to use `archive` or
the Dibbla CLI — that is a real bound, not a suggestion to try again in pieces.

**`archive` — a gzipped tar the person has as a file.** You give its exact byte
size and sha256; the answer links to a signed-in Dibbla page where the person
picks the file, the page checks it against that size and sha256, and uploads
it. The deploy starts by itself when the upload completes. Give the person the
link, then follow the deploy with `platform_operation`. Bytes never pass
through the conversation.

**`source` — a ref in the repository the application is linked to.** A branch,
tag or commit that you have already pushed. The platform fetches it with its own
credential; nothing is uploaded, and the answer names the exact `commit_sha`
being deployed. This is the normal answer in a cloud sandbox that can reach
GitHub but cannot reach an upload URL. "Linked" is the application's GitHub
mirror: `platform_apps alias=…` shows it on the `Code:` line, and
`platform_app_github_mirror_update github_mirror={action: link, repo: owner/name}`
creates it (owners and admins).

**Where the code lives.** Every deploy — whichever way it came — is a commit in
the application's own Git history at Dibbla (Dibbla Git), and that is the
source of truth. A GitHub mirror copies each new commit one way, Dibbla →
GitHub. Pushing to the mirrored branch on GitHub deploys nothing, and a commit
made there blocks the next copy (the overview then says the copy failed). To
work from GitHub, push a branch there and deploy it with `source`; to get the
mirror going again after a direct GitHub commit, the person moves that branch
back in GitHub, then `github_mirror={action: retry}`.

**When GitHub is the code source.** An owner or admin can make the linked
GitHub branch the application's code source instead:
`platform_app_code_source_set code_source=github` (and `code_source=dibbla` to
switch back; both are recorded in the Audit log). Then each push to that branch
deploys exactly that commit, through the organization's deployment governance,
and the deploy history shows the GitHub commit and its author. The `Code:` line
on `platform_apps alias=…` says so. In this mode `platform_deployment_start`
with `files`, `archive` or another branch is refused with a CONFLICT that names
the repository and branch: nothing is deployed. Do not work around it — change
the code in GitHub (commit and push to that branch, or open a pull request
there) and the push deploys it. Restarts, rollbacks and settings still work as
usual.

Never put an archive's bytes or base64 into `files`. An archive moves on the
byte plane; `files` carries source text. They are different things and mixing
them fails in a confusing way.

## `mode=replace` versus `mode=patch`, and creating versus updating

`mode=replace` means *this is the application now* — the tree you send is the
whole source. Use it for a first publish, or when you genuinely rewrote
everything.

- **Creating:** `mode=replace` without `update` creates the application. There
  is no `create` argument; an argument the tool does not list is refused
  before anything starts. Before the first deploy has applied, the alias
  answers `NOT_FOUND` everywhere (`platform_apps`, `platform_app_card` without
  an `operation_id`) — that means it is free, not that something broke.
- **Replacing a running application's whole tree:** `mode=replace` with
  `update: true`. Without it an existing alias is refused. With it, an alias
  that does not exist yet is refused too — and a first publish that was
  refused or failed created nothing, so its retry is a create again.
  `force` deletes the existing application and its volumes first; prefer
  `update`.

`mode=patch` means *change these files, leave the rest alone*. Send only the
files that change, **each as its whole new content**, plus `delete` for paths to
remove. Everything you do not mention stays exactly as it is, and the deploy
lands as one commit on top of the app's current revision. It needs a running
application.

Two rules that matter more than they look:

- **Never send a diff, a patch hunk, or line numbers.** The field is the file's
  new content. A unified diff sent as content deploys a file containing a
  unified diff.
- **Pass `base_sha`.** Set it to the revision `platform_files_read` reported when you
  read the code. If a deploy landed while you were working, the platform refuses
  your patch instead of quietly overwriting that person's change. Omitting it
  applies your patch to whatever is current, which is the behaviour you want
  roughly never.

To change an app you did not create, you do not need its source in your hands.
`platform_files_read` reads the deployed revision, and `mode=patch` writes back to
it.

## Dry-running a manifest

`platform_deployment_preflight` resolves a `dibbla.yaml` exactly as a deploy
would — parsing, env-aware resolution, profiles, public routing, resource shapes
and the organization's quota limits — and applies nothing. `depth=validate` (the
default) answers with findings: a stable code, the path in the manifest, and a
sentence. `depth=preview` additionally lists what a deploy would apply: the
active services with their image, port, replicas and resources, the services
skipped for this env and profile combination and why, the public service, and
any warnings. Preflight checks `name:`, `icon:` and `login:` too (`depth=preview`
lists what `login:` sets); send the icon picture
in `files` (the same entries as `platform_deployment_start`) to have the
picture itself checked before the deploy.

**Preview says when the deploy would change who may open the app.**
dibbla.yaml's `auth` wins at deploy, so an app someone switched to "Everyone in
the organization" in the console goes back to what dibbla.yaml says.
`depth=preview` compares App users with the running application and, when they
differ, answers `access_changes` and a warning such as "App users: Everyone in
the organization (live) → Invited people and teams only (dibbla.yaml)" — the
words the deploy itself reports. Tell the person and ask before you deploy;
to keep what the app has, change `auth` in dibbla.yaml. A new app, a
dibbla.yaml without `auth` and one that already agrees report nothing.

**A manifest that fails preflight fails at deploy.** For anything with a
`dibbla.yaml`, running preflight first is cheaper than reading a build log.

**A credential never goes into `environment:`.** An entry whose name or value
looks like a secret makes your deploy fail, and so does an entry named like
one of the application's secrets — it would replace the secret at runtime.
Preflight lists both as warnings ending "the deploy will be refused". The fix
is to delete the entry, not to rename it: every secret already reaches each
service as an environment variable of its own name, so the code reads it
without the manifest mentioning it. A value the application still needs is
entered by the person, the way rule 6 in `SKILL.md` describes. When you read a value like
that in the source, do not repeat it — name the file and line, take it out,
and tell the person that value was exposed because it was committed, so the
application needs a new one.

## Following the deploy

`platform_deployment_start` never waits. It returns an `operation_id`.

- `platform_operation view=status` — the phase, until it is terminal
- `platform_operation view=logs` — the build output while it runs
- `platform_operation view=output` — **the deployed application's URL lives
  here**, and nowhere else

Repeating the call with the same `idempotency_key` returns the same operation,
so an interrupted upload resumes and a retried deploy is still one deploy.

Report the outcome. Not the upload link, not the operation id on its own.

## When an earlier deploy is still running

An app deploys one version at a time. A second deploy of the same app while
one runs is not refused when you start it: it is queued, and then fails with
`failure_code` `DEPLOY_IN_PROGRESS` because the earlier deploy still holds the
app. Two deploys of one app at once mean nothing — the newest version is the
one the person wants live — so replace the earlier one:

1. Cancel it: `platform_operation_cancel` with the earlier deploy's
   `operation_id` (the one its `platform_deployment_start` answered with). A
   deploy can be cancelled while it builds and while it rolls out; it stops
   within seconds. Nothing is rolled back: if it had already reached the
   cluster, what it applied stays until your deploy replaces it. A conflict
   means it already finished — nothing to cancel.
2. Wait until `platform_operation view=status` shows it `cancelled` (or
   `succeeded` / `failed`). A cancelled deploy still holds the app until it has
   stopped, so a deploy started before that fails the same way.
3. Start yours again, with a **fresh** `idempotency_key` (the failed one is
   final), and show its card.

Tell the person in one sentence that the earlier deploy was cancelled so the
newer one could go live. Cancelling needs its own scope,
`platform:operations:cancel` (off by default, never implied by a write
scope), and a role that may deploy. Without it the tool is not in your list
or answers `INSUFFICIENT_SCOPE` / `FORBIDDEN`: say so, and either wait for the
earlier deploy to finish (`platform_operation`) and deploy then, or ask the
person to allow cancelling in their connection. You can only cancel a deploy
you can see as an operation; one started some other way is followed with
`platform_apps` until it is done.

## When the new version does not come up

A deploy succeeds only once the new version's pods are ready. When the build
and the apply worked but the pods did not come up, the operation fails with a
code that names the cause, and its `failure_summary` says it in Kubernetes'
own words:

- `ADMISSION_DENIED` — the cluster's admission policy (Gatekeeper, Kyverno,
  Pod Security) refused the pods; the summary quotes the rule. Change what it
  names (a read-only root filesystem, a non-root user, …) and deploy again.
- `IMAGE_PULL_FAILED`, `CONTAINER_CONFIG_ERROR`, `CRASH_LOOP` (with the exit
  code), `UNSCHEDULABLE`, `POD_CREATE_FAILED`, `ROLLOUT_STALLED` — the image
  cannot be pulled, the container cannot be created, it keeps exiting, no node
  can take it.
- `ROLLOUT_TIMEOUT` — not a failure: the new version was applied and is still
  coming up after the platform stopped waiting. Check with `platform_apps`
  before deploying again.

The new version stays applied either way — nothing is rolled back — and a
refused update leaves the previous version serving; `platform_apps` says
which, and why, for as long as it is so.

## When the organization requires review

Some organizations require a deploy to be reviewed. There, the operation does
not go live — it records a **pending** deploy that a different authorized person
approves in the Dibbla console. Nothing is running until they do, and you can
never approve your own. When you see this, say so plainly: the change is
staged and waiting for a named human, not deployed.

Three tools work that queue, and propose a deploy from a branch you pushed to
the application's Dibbla git remote:

- `platform_deployment_proposal_create` pins the branch's head as the source
  revision and the platform builds and checks it. It carries **no environment
  variables and no secret values** — secrets stay referenced by name in the
  app's manifest.
- `platform_deployment_proposals_read` `action=events` is what you poll to
  follow a proposal you created: created, checks passed or failed, approved or
  denied, deployed.
- `platform_deployment_proposal_decide` `action=approve` / `deny` / `retry`
  decides one the person asked you to decide, or rebuilds one whose checks
  failed. Under four-eyes the decider must be somebody other than the author,
  so you can never decide your own, and an agent-authored proposal always needs
  an owner or admin other than its author. A refusal names the reason.

**`release` — an image the application already has.** Nothing is built. The
platform keeps one immutable image per past deploy; `platform_deployments
view=releases` lists them with their `dep_…` ids, which one runs and whether
retention has swept one. `release=previous` rolls back to the newest release
that is not running, `release=<dep_id>` to a named one. The rollout is a
rolling update of about a minute, the answer is the rolled-back release rather
than an operation, and env, resources, port and the login gate stay as the
application has them — send nothing but `alias`, `release` and
`idempotency_key`. This is the way back when a deploy went wrong, and it works
while the build service or the registry's writes are down. If the application's
deployment is missing (a force deploy removed it and the build failed), the
call recreates it from the image with the configuration the platform saved. A
swept release is refused as not found, naming the list; a multi-service or
stateful application is refused — deploy its earlier source instead.

## After it is live

- `platform_deployments` — the history, newest first; each deployment is an
  immutable revision and one is marked current. `view=logs` reads the current
  deployment's logs. `view=releases` lists the images the platform can roll the
  application back to — see `release` above.
- `platform_app_logs` — a bounded window of the running application's logs.
  Each line names its pod. Right after a restart or deploy the window still
  holds the replaced pods' lines; judge the app by the newest pod's.
- `platform_app_checks` and `platform_app_run kind=checks` — the application's
  own checks. A failing check is a **result**, not an error.
- `platform_apps alias=… view=usage` — the CPU and memory each pod uses right
  now next to its request and limit, as a percentage of each. Size `cpu` and
  `memory` on these numbers, not on a guess: a steady pod at a few percent of
  its request reserves capacity it does not use; memory near its limit risks
  out-of-memory kills. A pod marked **start-up phase** (under 5 minutes since
  its container started) still carries its boot cost — read again later before
  you size on it. One reading, no history.
- `platform_apps alias=…` (the overview) — each service's **restarts** in the
  last 24 hours and 7 days and how the last one ended (out of memory,
  `OOMKilled`, or an exit code, with the time). A restart is kept after its
  pod is gone, so an app that was killed once and came back still shows it.
  After an out-of-memory kill the overview gives the memory limit, the highest
  use seen in the last 24 hours and the `platform_app_resources_update` call that
  raises the limit — that is yours to do, within the plan; no one else needs
  to be asked. Each restart is also an event under `view=notifications`.
- `platform_apps alias=… view=env` — the application's Variables and Secrets,
  the same list the command line and the console show: each name with
  its kind, scope (global — inherited —, app, service), origin, which entry the
  app gets when a name is set in more than one place (with a warning), and
  whether the running app has it or needs a restart. Read it before changing a
  variable, and after: "restart needed" means `platform_app_restart` applies
  it. A variable's value is shown; a secret's never is.
- `platform_app_env_update` — non-secret environment variables by name;
  `platform_app_resources_update` —
  `replicas`, `cpu`, `memory` within the plan. `cpu` and `memory` set the
  limit and a request derived from it (`view=usage` shows both). For independent values use `cpu_request`, `cpu_limit`,
  `memory_request`, and `memory_limit`; do not combine either shorthand with
  its separate fields. Missing halves inherit organization resource defaults,
  then platform defaults, and request must not exceed limit. Select `service`
  for an app with multiple services; one service is selected automatically.
  Memory request below a quarter of limit warns about eviction risk under node
  memory pressure but does not block the change. Above the CPU limit a service
  is throttled; exceeding its memory limit can cause an out-of-memory kill. The app restarts to pick the
  change up. Secret values, ports, login policy and OAuth scopes are not
  changeable here, and a variable whose name or value looks like a credential is
  refused; a credential the person holds is set by them, signed in to Dibbla,
  in the application's settings — never in the chat (rule 6, `reference/data.md`).
- `platform_app_restart` — a rolling restart, everything or one service. Nothing
  is deleted and no configuration changes. The new pods start with the
  application's current secrets, so this is how a secret or database added
  since the last deploy reaches a running app.

## The app's name and icon

"Call it Team todo", "give it this logo": an app has an **app name** — what
people see it as in the app list, on the app card and in its header — and an
**app icon**, both beside its alias. The alias stays the app's address and
identity; use it in every call. Names need not be unique.

- `platform_apps` shows both: each row is "App name (alias)", or the alias when
  the app has none; with `alias` the answer adds the icon's public address and
  says whether dibbla.yaml sets either.
- `platform_app_appearance_update name="Team todo"` sets the name (up to 80
  characters, one line); `name=""` removes it and the alias is shown again.
- `platform_app_appearance_update icon=<base64>` sets the icon. Send the **picture
  file itself, encoded as base64** — never a path or a URL. PNG, JPEG or WebP,
  at most 1 MB and at least 64 × 64 px; a square 256–512 px PNG is ideal, and
  the platform stores the sizes it shows. **SVG is never accepted**: convert it
  to PNG first. `icon_remove=true` removes the icon (the app's own favicon, if
  any, is shown instead). Name and icon may go in one call.
- **dibbla.yaml wins.** When the app's dibbla.yaml has `name:` or `icon:`
  (a path to the picture in the source), that field is locked and the call
  answers `CONFLICT` saying so, changing nothing. Propose the change in
  dibbla.yaml instead — read it with `platform_files_read`, change the line, deploy
  with `mode=patch`. Removing the key unlocks the field and keeps the value.
- Then show the result with `platform_app_card`: it draws the name and the icon.

## The app's sign-in page

"Make the sign-in page blue", "put our terms on the login": a login-protected
app's sign-in page has a **Sign-in appearance** — values only, never HTML or
CSS: `title`, `welcome_text`, `primary_color`, `background_color`, `text_color`
(`#RRGGBB`), `button_style` (`rounded`, `square` or `pill`), `terms_url` and
`privacy_url` (`https://`), and `language` — `en` (the default) or `sv`, for
the sign-in page, the create-account and forgot-password pages and the three
account mails ("make the sign-in Swedish": `login={"language": "sv"}`; the
app's own title, welcome text and mail texts are shown as written). Every
field is optional; an empty one keeps the page's default. Google, Microsoft and email sign-in, the app name and icon and
"Powered by Dibbla" always stay.

- `platform_apps` with `alias` answers it ("Sign-in appearance: …", and
  `login` in the structured answer with `locked_fields`); the app card shows it
  as a line with the colours.
- `platform_app_appearance_update login={"primary_color": "#1A73E8",
  "button_style": "pill"}` changes only the fields given; `""` puts one field
  back to the default. `login_reset=true` puts every field back to the default
  except those dibbla.yaml sets, and says which it kept.
- **Contrast.** Text against the background must reach 4.5:1; the default page
  is dark with white text, so give `background_color` and `text_color` in the
  same call when you change either. The main button's text turns black or
  white by itself.
- **A refusal changes nothing** and answers `VALIDATION_FAILED` with each field
  and its reason in `field_violations` (`login.primary_color`: not a colour;
  `login.text_color`: the contrast it reached; `login.terms_url`: not https).
  Relay the reason and offer a value that passes.
- **dibbla.yaml wins.** A field the app's `login:` sets answers `CONFLICT`
  naming it; propose the change in dibbla.yaml instead (above).

**The app's own mail texts.** "Give the verification mail the subject
'Welcome to Acme' and a short text": the account mails the app's sign-in sends
are part of the same Sign-in appearance, under `login.email` — `verify`
(confirm the address after signing up), `existing` (someone signed up with an
address that already has an account) and `reset` (forgot password), each with
a `subject` and a `body`.

- `platform_app_appearance_update login={"email": {"verify": {"subject":
  "Welcome to {app_name}", "body": "Confirm your address to get started.\n\n{link}"}}}`
  changes only the parts given; `""` puts a part back to the mail's standard
  words. `login_reset=true` puts the mail texts back too.
- **Plain text, never HTML.** The mail is drawn in the app's name, icon and
  colours for you. Subject: one line, at most 120 characters, `{app_name}`
  only. Body: at most 2000 characters, a blank line (`\n\n`) between
  paragraphs, and it **must contain `{link}`** — on a line of its own it
  becomes the mail's button. Other placeholders: `{app_name}`, `{expires_at}`
  (verify, reset) and `{sign_in_methods}` (existing). Write `{link}` on its own
  line unless the person asks otherwise.
- Every wrong part is refused in one answer, each in `field_violations`
  (`login.email.verify.body`: no `{link}`; `login.email.reset.body`: HTML;
  `login.email.verify.subject`: too long). A part `login.email` in dibbla.yaml
  sets answers `CONFLICT` naming its path (`login.email.verify.subject`);
  propose the change there.
- The next mail of that kind uses the words; `platform_apps` with `alias`
  names which mails have their own words.

## Internal or External, and who can open the app

"Make the app external with sign-in for everyone", "only our staff should get
in": every app has an **App type** and **App users**, and one field sets both.

- **External** — a service for the organization's customers, on every plan,
  Hobby included. App users: `anyone` (no sign-in), `anyone_who_signs_in`
  (anyone who signs in or creates an account on the app's sign-in page gets in
  and becomes a customer user), `invited_people_only` (people invited one by
  one by email; no teams). The organization's owners and admins always get in;
  other members only when they are on the app's list.
- **Internal** — the organization's own tool: always sign-in, members of the
  organization only, Business plan. App users: `everyone_in_the_organization`
  or `teams_and_people`.

Set it with `platform_app_access_update alias=… app_users=anyone_who_signs_in`
(with an `idempotency_key`, and no other fields in the same call). The answer
says what now applies — relay that sentence to the person. `app_type` alone
changes only the type. `platform_apps` with an `alias` shows both.

Refusals: `CONFLICT` when the organization has turned off **Allow external
apps** (then only Internal is possible — say an owner can turn it on);
`PLAN_FEATURE_UNAVAILABLE` for Internal on Hobby (explain the limitation);
`VALIDATION_FAILED` for a choice of the other type, such as teams on an
External app; `FORBIDDEN` when the person is not the app's owner or an
organization admin.

In `dibbla.yaml` the same choice is `auth.app_users` (or `auth.app_type`) on
the public service, and `platform_deployment_start` takes `app_users` and
`app_type` too:

```yaml
services:
  web:
    public: true
    auth:
      app_users: anyone_who_signs_in
```

`app_users` replaces the older `require_login` and `access_policy`, which keep
working on their own but are not combined with it. A `dibbla.yaml` that names
`app_users` sets it again at every deploy: when the person changes it in a
call, propose the same change in the file.

## Customer users: the people you let into your apps

"Let people sign up to the booking app", "invite anna@example.com to the shop",
"who are our customers on the app?": an organization on any plan can let
people into its External apps **without making them members**. They are its
**customer users** — its own customers. They sign in on the app's sign-in page
(Google, Microsoft or email) and go straight into the app: no Dibbla
organization of their own, no seat, and only the apps they are given. Access is
per app.

- **Read the list:** `platform_apps view=customer_users` answers every customer
  user with their apps, whether they were invited or **signed up** themselves
  (source `backfill`: they already had access to an app before customer users
  existed), when they last signed in, and the addresses invited but not signed in yet.
  Name an `alias` to narrow it to that app; the answer then also says whether
  **Let people sign up** is on for it. Show the person the list.
- **Let people sign up:** `platform_app_access_update alias=…
  app_users=anyone_who_signs_in` (with an `idempotency_key`). From then on
  anyone who signs in on that app's sign-in page gets the app as a user and
  becomes a customer user — of that app only. `app_users=invited_people_only`
  stops new sign-ups; those who signed up keep access. (`platform_app_sign_up_set`
  `sign_up=true|false` works on an External app already set to its list.)
- **Invite:** `platform_app_customer_user_invite customer_user_invite=anna@example.com` on the app — access at
  once for someone with a Dibbla account, otherwise on their first sign-in. The
  same field gives an existing customer user one more app.
- **Take an app away:** `platform_app_customer_user_revoke customer_user_revoke=anna@example.com` on that app (a
  pending invitation to it is withdrawn). They keep their other apps.
- **Remove a customer user:** `platform_app_customer_user_remove customer_user_remove=anna@example.com` — every
  app and invitation in the organization goes; their Dibbla account is kept and
  they can be invited again. Confirm with the person first.
- One change per call; these fields are made without the other fields.
- **Who may:** the organization's owners and admins (the app's owner may also
  turn sign-up on or off). Anyone else gets `FORBIDDEN`; say who can.
- **Every plan:** customer users and Anyone who signs in work on Hobby too;
  only Internal apps need Business.
- A **member** of the organization is not a customer user; inviting one is
  `CONFLICT`. Members get app access on the app's Users tab.

## The customer's own domain

"Put it on www.example.com", "connect my domain": a custom domain is a property
of the application, so it lives on the apps tools and has no tool of its own.

1. **Connect:** `platform_app_domain_add alias=… domain_add=www.example.com`
   (with an `idempotency_key`). The answer carries the **one DNS record** the
   customer creates at their registrar — Type `CNAME`, Host `www`, Target
   `cname.dibbla.com` — plus the full record line. Relay it verbatim; registrars
   differ in whether they want the label or the full name.
2. **The bare domain.** Recommend `www.<domain>`. Most registrars (One.com,
   Loopia, GoDaddy, Namecheap) cannot put a CNAME on `example.com`; the advice —
   repeated in the answer — is to connect `www` and set up an HTTP redirect from
   the bare domain to www at the registrar. An apex hostname is accepted and
   flagged `is_apex`.
3. **The customer creates the record.** Nothing here talks to a registrar.
4. **Verify:** `platform_apps alias=… view=domains hostname=www.example.com`
   asks the edge for a **fresh check** of the hostname (at most once a minute;
   the platform keeps the limit) and answers with the live status, a one-line
   verdict and a **Next step**: *waiting for DNS* (the CNAME is not visible
   yet — minutes, occasionally up to an hour), *issuing certificate* (DNS is
   right, a minute or two more), *active — serving with a valid certificate*,
   or an error with the provider's reason. The next step names the record
   expected, what the edge reports now and when to verify again. Follow it:
   when the customer's DNS is right, waiting and verifying again is the fix —
   do not re-add the domain, and do not send the customer to Dibbla support to
   "trigger a re-check"; this call is the re-check. Omit `hostname` to list
   every domain of the application (that read does not ask the edge again).
5. **Disconnect:** `domain_remove=www.example.com`. The application stops
   answering on the hostname; the customer's DNS record is untouched. The
   hostname is **parked**, not deleted: as long as the CNAME still points at
   the platform, visitors see Dibbla's "This site isn't connected" page rather
   than an error from the edge, and `view=domains` shows it with status
   `disconnected`. `platform_app_domain_add` of the same hostname (to this or another of
   the organization's applications) connects it again at once, without a new
   certificate. The platform releases a parked hostname when the CNAME no
   longer points here, or 30 days after disconnecting — whichever comes
   first. Tell the customer to remove the CNAME when they are done with it.

The application keeps `https://<alias>.dibbla.com` alongside the custom hostname;
login and sessions work on both. A hostname already connected to an application
anywhere — this organization or another — is `CONFLICT`, and the answer never
says whose. `NOT_CONFIGURED` means the installation has custom domains off.
