# Codex Project Skill Generalization Audit

## Reviewed capabilities

These procedures describe outcomes, not a required sequence. Select a package only when the task
needs its checks. Existing project instructions and approval boundaries remain in effect.

| Request | Skill | Evidence |
|---|---|---|
| Search local sources | `curating-offline-knowledge-bases` | Traceable inventory and coverage gaps |
| Process authorized media | `transcribing-long-form-media` | Timestamped transcript and sampling checks |
| Design a harness | `architecting-auditable-agent-workflows` | Permissions, recovery test and observed outcome |
| Revise an itinerary | `planning-constraint-aware-itineraries` | Verified schedule and preserved reservations |
| Assess local inference | `validating-cpu-first-ai-products` | Quality, latency, rights and cost comparison |
| Package for Windows | `packaging-windows-desktop-apps` | Clean-path install, launch and rollback |
| Audit a release | `auditing-public-releases` | Reconciled source, package and remote identity |

An early packaging walkthrough inferred a feature, platform floor and sample counts. Keep unknowns explicit:
a synthetic walkthrough can test missing-input handling but cannot establish production readiness.

## Existing skills reused instead of duplicated

- C/C++ review, mobile inference, TFLite conversion, segmentation evaluation, and quantization already had dedicated
  code skills, so the CPU-first skill composes with them rather than restating model-lifecycle mechanics.
- PR decomposition, decision review, solution-document structure, and HTML evaluation rendering already had owners.
- PC-wide discovery/readiness is already owned by `governing-project-fleets`; this audit did not create another fleet
  scanner or register discovered repositories.

## Scope

Only generic procedures belong in this repository. Exclude project inventories, user data and private
acceptance thresholds. Run `selfcheck` and `eval` on the actual checkout. Neither establishes model-trigger accuracy.

## Reuse topology

```mermaid
flowchart LR
  A["curating-offline-knowledge-bases"]
  C["architecting-auditable-agent-workflows"] --> D["planning-constraint-aware-itineraries"]
  E["validating-cpu-first-ai-products"] --> C
  E --> F["packaging-windows-desktop-apps"]
  F --> G["auditing-public-releases"]
  B["transcribing-long-form-media"] --> A
```

`curating-offline-knowledge-bases` owns the durable learning model; media transcription feeds it. The agent workflow
skill owns generic authority/state/provenance rules; itinerary planning is a domain specialization. CPU-first validation
decides whether a product path deserves implementation and packaging. Windows packaging produces the artifact; the
public-release audit independently checks source, archive, CI, tag, and remote output.

## Audit boundary

This was a source-and-workflow generalization audit, not a security scan and not a claim that every historical Codex
turn was semantically reviewed. Chat/project metadata and local paths were used only to locate evidence; no task ID,
account name, credential, local path, or private content was copied into a shared skill body.
