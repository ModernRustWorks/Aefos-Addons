# Aefos Addons

The catalogue of **addons for Aefos AI inside
[CrawRAD](https://github.com/ModernRustWorks/crawrad)** — the visual RAD IDE for
Rust. An addon teaches the assistant a new skill, wires an MCP server, or ships
a tool.

This repository is the **source of truth**. Each addon lives as a folder under
`addons/<type>/`, so the tree stays legible at a glance:

```
addons/
├── command/   — command/skill specialists (a framework, a crate, a workflow)
├── mcp/       — MCP servers (their tools self-describe)
└── tool/      — runnable tools
```

`registry.json` indexes every published version, and its `type` field matches
the folder. **Anyone is welcome to publish an addon here via Pull Request** —
this README is the contract.

---

## One contract, two catalogues

This catalogue carries **the same name as its Delphi twin**,
[ModernDelphiWorks/Aefos-Addons](https://github.com/ModernDelphiWorks/Aefos-Addons)
— same repository name, different organization, because Aefos AI is one brand
across both worlds. The format is **deliberately identical** too: same bundle
layout, same `registry.json` shape, same
[OKF](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
knowledge tree, same `sha256`-as-identity, same trust tiers.

They are **separate catalogues on purpose**, one per world, each in its own
organization. Nothing in a bundle has to declare which language or IDE it
targets, because **the catalogue it lives in is that declaration** — no
`target` field to set, and no way to get it wrong. The shared format is what
keeps a skill portable between them, and what lets both hosts implement one
reader instead of two.

## What an addon is

A small bundle whose entry point is usually a **slash command**. Typing it in
the CrawRAD chat tells the model to read the bundled **skill** and its **OKF**
knowledge, turning the assistant into a specialist for that subject. An addon
can also ship an **MCP server** or a **tool**.

Three types, and no others:

| Type | Needs OKF? | Ships | What it does |
|------|-----------|-------|--------------|
| `command` | **yes** | `command/` + `skill/okf/` | a domain specialist (a crate, a framework, a workflow) |
| `mcp` | no | an `mcpServers` fragment | a Model Context Protocol server |
| `tool` | no | a runnable tool | a callable capability |

A `command` addon may also carry templates, but **templates are not a type**:
they ride inside a bundle, scoped to its slug.

## Bundle layout

```
addons/command/<slug>/
├── addon.json          — the bundle manifest
├── command/
│   └── COMMAND.md      — frontmatter: name, description, version, tags, skill
└── skill/
    ├── SKILL.md        — frontmatter: name, description, when_to_use
    └── okf/
        ├── index.md    — start here
        └── *.md        — the structured knowledge
```

`SKILL.md` carries the operating rules and points at `okf/index.md`; the bulk of
the knowledge lives in OKF files the agent reads on demand. A skill's `name`
must match its directory.

## Registry entry

```json
{
  "slug": "example",
  "name": "Example",
  "description": "One line, shown in the catalogue.",
  "type": "command",
  "trust": "official",
  "version": "1.0.0",
  "url": "https://github.com/ModernRustWorks/Aefos-Addons/releases/download/v1.0.0/example-1.0.0.zip",
  "sha256": "…",
  "requirements": { "crawrad_version": ">=0.1.0" }
}
```

| field | meaning |
|---|---|
| `slug` | unique across **every** type |
| `type` | `command` \| `mcp` \| `tool` — matches the folder |
| `trust` | `official` \| `community`; third-party code needs consent on install |
| `url` | the release asset, never a path in this tree |
| `sha256` | **the addon's identity.** The installer verifies it, and a bundle whose bytes changed is a different addon |
| `requirements` | host gating. Here it is `crawrad_version`; the Delphi catalogue uses `aefos_version`. A reader ignores a key it does not know |

There is no user-facing version pinning: the catalogue publishes the current
version of each addon, and `sha256` is what identifies it.

## Distribution

There is **no server to run**. The catalogue is `registry.json` read straight
from this repository, and the artifacts are **GitHub Release assets**. Packing
an addon, computing its `sha256` and pointing its registry entry at the new
asset is what `scripts/pack-addon.ps1` does;
`scripts/validate-catalogue.ps1` is the gate a Pull Request has to pass.

## Status

The catalogue is **open and empty**: the format is settled, nothing is published
yet.

Installing from here lands with
[crawrad#119](https://github.com/ModernRustWorks/crawrad/issues/119). Today
CrawRAD's extension host installs from a **local path** only — there is no
remote download, no verification and no ledger yet, so a `url` in this registry
has no consumer until that issue ships. The two pieces it builds on are already
in: the skills catalogue with per-file digests, origin and trust
([#117](https://github.com/ModernRustWorks/crawrad/issues/117)), and
user-defined `/` commands discovered from disk
([#118](https://github.com/ModernRustWorks/crawrad/issues/118)).
