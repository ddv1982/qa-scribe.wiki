# Evidence

Active contributors: Douwe de Vries, vriesd

## Purpose

Evidence links a Finding or generated output back to supporting Entries and managed attachments. It keeps conclusions traceable to raw testing material.

## Key source files

| File | Purpose |
| --- | --- |
| `crates/qa-scribe-core/src/domain/finding.rs` | `EvidenceLink` domain type. |
| `crates/qa-scribe-core/src/services/session_service/findings.rs` | Evidence validation and persistence with Findings. |
| `crates/qa-scribe-core/src/services/session_service/generation.rs` | Generation context and evidence-related persistence. |
| `crates/qa-scribe-core/src/attachments/mod.rs` | Attachment files that can be referenced as evidence. |

## Integration points

Evidence connects [Entry](primitives--entry.md), [Finding](primitives--finding.md), [Managed attachments](features--managed-attachments.md), and [AI-assisted Testware](features--ai-assisted-testware.md).
