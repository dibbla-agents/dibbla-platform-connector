<!-- DIBBLA-GENERATED
This file is generated from the Dibbla connector skill source. Do not edit it by
hand: edit the source and regenerate, or your change is gone at the next release.
source: app-hosting-service/mcp-server/skillset/dibbla-platform
source-version: 1.3.18
source-digest: sha256:77115a88c7703eefe995e1fed8e0eccf93ca3e39eaaafa7bb228304361183010
generator: app-hosting-service/mcp-server/connectorpkg
-->

# Workflows

A Dibbla workflow is a graph of nodes defined in **slim YAML**, stored in the
organization.
Reading, validating and saving a workflow are on this connection; running a
workflow is not available through this connector.

## Reading what exists

- `platform_workflows` with no `name` lists them: name, label, node count, and
  whether the workflow has an api node.
- `platform_workflows` with a `name` reads one: its nodes, edges, which nodes
  are api nodes, and the slim definition itself.
- `view=revisions` lists the immutable revisions saved for it, newest first.
  Pass one back as `revision` to read that exact version.

`platform_catalog` is the other half of "what can I build with":

- `kind=workflow_functions` — the functions registered by the tool servers
  connected to this organization's workflow engine **right now**, which a
  definition references by `server` and `name`. Registrations are live: a tool
  server that is not connected lists nothing, so an empty answer is a
  disconnected worker, not a missing feature.
- `kind=workflow_function` — one function in full, by `server` and `name`: its
  inputs, outputs and description. Read this before you wire a node to it rather
  than guessing at the input names.
- `kind=workflow_function_providers` — the capability providers connected
  workers have registered, which an agent node binds to a seat by name.

## Writing one

`platform_workflow_apply` takes the **whole workflow** in `definition`. The
stored workflow becomes exactly that — steps the definition does not contain are
removed. This is a replace, not a merge, so read the current definition first
with `platform_workflows` unless you are creating a new one.

Nothing is saved unless the whole graph validates. A cycle, an edge to a step
that is not there, a missing input or an unknown step type refuses the call and
points at the place in the definition. Check a draft without saving it with
`platform_workflow_validate`, which runs exactly the same validation.

Every input of a step has an **input mode**: **Required** (`required:`, the
step waits for its value — but only for a value that can come) or
**Optional** (`optional:`, never waits). Without either, an input follows its
function. Optional follows the source: a field the caller may leave out is
`optional:` on the `api` step only — the steps it feeds need no flag of their
own; when the call leaves the field out, a step the answer depends on runs
without it. An edge into a template variable declares it; no `inputs:` line is
needed. A valid answer from `platform_workflow_validate` lists under *Inputs*
which inputs wait and why, and what a call without each optional field does;

Reference credentials and data sources **by name**. A definition that carries a
credential value is refused. A credential a step needs that Dibbla does not hold
yet is set by the person themselves, signed in to Dibbla — never in the chat
(rule 6 in `SKILL.md`, `reference/data.md`).

Every apply leaves a revision behind, holding the workflow as it was *before*
that apply. To roll back, call `platform_workflow_apply` with `revision` instead
of `definition`. A rollback leaves a revision too, so it can itself be undone.

Deleting a workflow, or purging its run history, is irreversible; see
`destructive.md`.

## Work on a schedule

"Every night", "every hour", "on Mondays at 06:00": the platform runs work on
a schedule in two ways. Neither is a loop that sleeps inside the application,
and neither is something you invent.

- **A Workflow in the Scheduler.** The Scheduler runs a Workflow on a cron
  schedule, as its owner. This surface builds the Workflow (`platform_workflow_apply`,
  validated first).
  There is **no tool that sets the schedule**. Say so plainly, and ask the
  person to add it in the Scheduler (the tab in the Pipelines app) with the
  time they want. Use this when the work is calls the organization already
  has as functions, or a call to the application's own URL.
- **A `jobs:` entry in the application's `dibbla.yaml`.** Each job becomes a
  scheduled container built from the app's source, next to its services:

  ```yaml
  jobs:
    cleanup:
      schedule: "0 3 * * *"   # cron, UTC
      build: .                # or image: …
      command: ["node", "cleanup.js"]
      environment:
        KEEP_DAYS: "30"
  ```

  A job gets **only the values written under its own `environment:`**: not
  the app's secrets, and no `${…}` substitution. Use it for work that needs
  nothing secret. Work that needs the app's database or keys belongs in a
  route of the app, which the schedule then calls. An app deployed with only a
  Dockerfile needs a `dibbla.yaml` naming its service before it can have a
  job. Check the manifest with `platform_deployment_preflight` before you
  deploy it (`reference/deploy.md`).

