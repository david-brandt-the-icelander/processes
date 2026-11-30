# Agent instructions

This repository holds conventions, templates and tools for software development processes that are not tied to any one system. Start with [README.md](README.md); each directory has its own `README.md` saying what is in it and how to use it. Other repositories copy or link to what is here, so a file that moves or is renamed breaks links elsewhere: read the area's `contracts` document in the zspace (for the deployable documentation, `.zazzcat-com/parts/project-management/deployable-documentation/contracts.json`) before moving anything.

## The zspace: this repository's description of itself

Each folder documents itself in this repository's zspace, `.zazzcat-com/zspace.json`, in the directory form: one document per file, at `.zazzcat-com/parts/<area>/<id>.json` (the root area's files are directly in `parts/`). The areas are the root (`.`), `project-management` and `project-management/deployable-documentation`. The format is [the zspace metadata standard](https://github.com/david-brandt-the-icelander/cyberspace-explorer/blob/main/docs/standard/zspace-metadata-standard.md); its schemas and checker are copied in `Meta/Agents/Zspace/`. Read an area's documents before changing it. `populate-dev` in `Meta/Agents/Skills/` decides what a folder needs.

The folders here hold Markdown documents and templates, not code, so the only diagram is the root's `component`. Give another folder one only when it becomes a cohesive capability, adapter, boundary or subsystem; use the class, state or deployment diagram if a folder comes to declare more than one class, implement a state machine or hold something deployed on its own. No area has a behavior view (`use-case`, `user-journey`, `capability`, `feature`, `operation`), because no code is behind them; do not turn the documents' prose into diagrams or views. What the areas get is knowledge documents, written with `describe-knowledge`:

- the root: `area`, `vision`, `references` and `decisions`, beside its `component`;
- `project-management`: `area`;
- `project-management/deployable-documentation`: `area`, `glossary`, `contracts`, `references`, `decisions` and `backlog`.

Wanted work is a `backlog` record in the area that will own it, and a question only the owner can answer is a `decisions` record with `status: open`. Actors are records of the root's `actor` view, which other documents refer to (`.#actor/<name>`); none exists today, so there is no `actor` document. References are `<area>#<document>[/<record>]`; a path to this repository's own files is a locator. Your own fields are `x-<id>-<name>`; nothing else outside the standard's names is allowed. Update the zspace in the same commit as the documents it describes, and delete a document that stops applying. Before finishing, run the checker from the repository root, with the `jsonschema` package installed:

```bash
python3 Meta/Agents/Zspace/check.py .zazzcat-com/zspace.json
```

The skills, the catalogue, the fictional example and the checker in `Meta/Agents/` come from <https://github.com/david-brandt-the-icelander/human-assisted-software-development> (`Agents/Skills`, `Agents/Knowledge`, `Agents/Examples`, `Agents/Zspace`). Change them there and copy them here, so there is one version.
