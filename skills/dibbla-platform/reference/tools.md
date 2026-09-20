<!-- DIBBLA-GENERATED
This file is generated from the Dibbla connector skill source. Do not edit it by
hand: edit the source and regenerate, or your change is gone at the next release.
source: app-hosting-service/mcp-server/skillset/dibbla-platform
source-version: 1.0.0
source-digest: sha256:03efd86a0d7196ddb42bc8c866c48ab94dfd4fc8ff0fd2a599114177df4b7355
generator: app-hosting-service/mcp-server/connectorpkg
-->

# The organization's own tools: list, call, govern

An organization's tool servers register **functions** — the building blocks a
workflow calls by `server` and `name`. An administrator can additionally
**expose** a function, which makes it callable directly, outside any workflow,
by every member whose role is at or above the exposure's minimum role. Over the
connector that surface is one tool, `platform_tools`, and the `action` is the
step.

This is deliberately not one MCP tool per function. The list is the
organization's policy at this moment — it can change between calls, it is
different for each role, and it can hold up to a hundred entries. One tool
keeps your tool list fixed and puts the organization's surface behind it as
data you read when you need it.

## Call a function

1. **`action=list`.** Each entry is a function you may call right now, with
   its `input_schema` in the structured content and its required inputs in the
   text. Read the schema; it is what `inputs` must satisfy.
2. **`action=invoke`** with `server`, `name` and `inputs` (a JSON object,
   at most 64 KiB). The call is synchronous and answers the function's result,
   the `invocation_id` and the duration. A result over 16 KiB is cut in both
   the text and the structured content, and both say so; narrow the call to
   get less back.
3. **Say what happened**, and if the person may want the trail, name the
   invocation id.

Every invoke is recorded as a **tool invocation** — who called what, when,
from which source, and how it ended. It is a sibling of a workflow run, never
a run: it does not appear in the workflow history, and `action=invocations`
is where it lives. Treat each call as an action someone can see, not a lookup.

## Read a refusal

| Answer | What it means | What to do |
|---|---|---|
| `NOT_FOUND` on invoke | The function was unexposed or disabled since you listed it, its tool server went away, or it never existed. The engine answers all of these the same way on purpose. | List again and say what changed; do not retry the same call. |
| `FORBIDDEN` on invoke | The function is exposed, but its minimum role is above the person's role in this organization. | Tell them which role the exposure requires. |
| `INSUFFICIENT_SCOPE` naming `platform:workflows:read` | The grant does not hold the scope that lists and calls. | Ask for a connection that includes it; it is on by default, so this is rare. |
| `VALIDATION_FAILED` | Inputs over the bound, not an object, or half a coordinate. | Fix the call; the sentence says which. |
| `UPSTREAM_FAILED` on invoke | The function itself reported an error, or answered nothing usable. It is recorded. | `action=invocations` with the function's name shows the failure summary; fix the inputs before calling again. |
| `TIMEOUT` | The function did not answer within the engine's window. | The invocation row records the timeout; say so. |

## Govern the policy: owners and admins only

`action=expose` with `server`, `name`, and optionally `min_role` (`viewer`,
the default, means any member; then `developer`, `admin`, `owner`) and
`enabled` (`false` records the policy without offering the function). Exposing
again updates the policy; it is an upsert and takes no idempotency key.
`action=unexpose` withdraws it. Recorded invocations are kept either way.

Two gates hold, and both must: the grant carries `platform:tools:manage`, a
write scope that is never on by default, **and** the person behind the grant
is an owner or admin of the organization. The workflow engine enforces the
role on every call whatever the grant says; the connector hides the two
actions from anyone else and answers `FORBIDDEN` naming the role on a blind
call. A person who holds the scope and is not an admin cannot be talked past
that — do not ask them to reconnect, the scope is not what is missing.

For a caller who may govern, `action=list` also carries the policy: every
exposure with its `min_role`, `enabled` and `registered`, including the ones
not callable right now (disabled, or whose tool server is not connected).
`platform_catalog kind=workflow_functions` lists the registered functions to
choose from; engine-internal functions (prefixed `_`) and data-source
functions can never be exposed, and the hundred-and-first enabled exposure is
refused as a `CONFLICT`.

Exposure governs *direct* calls only. Inside a workflow, a function runs under
the workflow's author, who needed the developer role to write it, and under the
workflow's own `platform:workflows:execute` scope when it runs. So do not expose
a function just because a workflow uses it: that would make it callable by
every member at the minimum role, outside any workflow, which is a wider grant
than the workflow ever gave.

## Read the ledger

`action=invocations` lists calls newest first, filtered by `server`, `name`,
`source` (`mcp`, `api` or `cli`), `user`, `since` and `limit`. With
`invocation_id` it answers one call: caller, source, status, duration, the
sizes and digests of what went in and out, and a preview of the result. The
lines the function logged during the call are not on this surface; the Dibbla
CLI streams them.
