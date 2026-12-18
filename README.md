<!-- DIBBLA-GENERATED
This file is generated from the Dibbla connector skill source. Do not edit it by
hand: edit the source and regenerate, or your change is gone at the next release.
source: app-hosting-service/mcp-server/skillset/dibbla-platform
source-version: 1.3.22
source-digest: sha256:f860ca179fb54f50e826a0431d85c3c357b4ed266333f09064507202ade1b7ae
generator: app-hosting-service/mcp-server/connectorpkg
-->

# Dibbla

Dibbla hosts web applications. This connector lets your AI assistant work with
the applications in your Dibbla organization: read the source of the version
that is running, change it and deploy it, follow the deploy to a live address,
and look after what is around it — logs, scheduled checks, databases, storage
buckets, secrets and workflows.

**What it can reach.** One organization, as you. You sign in to Dibbla and
approve the connection in your browser: *Allow read-only* grants reading only,
*Allow full access* also lets the assistant change and deploy. Deleting an
application, a database, a bucket or a workflow always waits for you to approve
it in Dibbla's console. A secret is never typed into the chat: when you ask,
the assistant links you to that secret's setting in Dibbla, where you set it
yourself, and it is stored encrypted. Anything in another organization is
reported as not found.

**What it does not do.** It runs no code on your computer, sells nothing, and
does not run your organization's own functions or workflows.

Terms: https://dibbla.com/terms · Privacy: https://dibbla.com/privacy ·
Support: https://docs.dibbla.com/support/

## About this repository

This repository is the public distribution package for the Dibbla connector: the
manifests, the skill and the prompts that let Claude Code, Claude Cowork,
claude.ai, Codex, ChatGPT and Cursor connect to https://mcp.dibbla.com/platform/listed.

**Every file here is generated. Do not edit anything by hand.** The source is the
connector skill inside Dibbla's own service repository
(app-hosting-service/mcp-server/skillset/dibbla-platform), and the whole
content of this repository is produced from it by a generator at release. A
hand-edit survives exactly until the next release, and then it is gone without a
trace. To change something, change the source.

## Claude Code

    /plugin install dibbla --marketplace dibbla-agents/dibbla-platform-connector

Use one Dibbla connection. The marketplace provides setup locally and
the connected server provides the platform skill when MCP skills are enabled.
If skills are unavailable, the tools still describe how to use them.

## Cursor

Install Dibbla from the Cursor Marketplace, or add the remote server to your
own `mcp.json`:

    {"mcpServers": {"dibbla": {"type": "http", "url": "https://mcp.dibbla.com/platform/listed"}}}

Cursor signs in through Dibbla's OAuth page the first time a tool is used.

## What is in here

    .claude-plugin/plugin.json   the Claude Code / Cowork plugin manifest
    .codex-plugin/plugin.json    the OpenAI plugin manifest, with starter prompts
    .cursor-plugin/plugin.json   the Cursor plugin manifest
    .cursor-plugin/mcp.json      the remote connector for Cursor
    .mcp.json                    the remote connector definition
    LICENSE                      MIT
    skills/dibbla-platform/      the connector skill: how to work with Dibbla over MCP
    skills/dibbla-setup/         connecting, consent, scopes, self-hosting, revoking
    commands/                    /dibbla:connect and /dibbla:deploy
    SETUP.md                     the same setup document, for people and reviewers
    SOURCE.json                  what this was generated from, and a digest per file

## What is deliberately not in here

No code. No script. No install hook. No token, key, header or credential of any
kind — the endpoint is OAuth-protected and every client performs its own
authorization. No internal hostname and no non-production address. This
repository is manifests, skill text and prompts, and nothing that can run.

## Provenance

Every file names the source, the source version and the source digest it was
generated from: in an HTML comment for markdown, and in the `metadata` object of
the Claude manifests. SOURCE.json lists a digest for every generated file, the
OpenAI and Cursor manifests and the licence included, plus one
digest for the package as a whole. The generator is deterministic — the same
source produces the same bytes — so two releases that claim the same source
version and disagree about a digest are a bug, and a visible one.

## Installing

See [SETUP.md](SETUP.md).

## Support

contact@dibbla.com · https://dibbla.com/terms · https://dibbla.com/privacy

---

Connector contract version 1.3.22.
