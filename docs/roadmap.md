# Roadmap

The validated technical solution defines the progression below.

| Tranche | Purpose | State |
| --- | --- | --- |
| H0 | Bootstrap, boundaries, CI and documentation system | Validated |
| H1 | Generic deterministic domain | Accepted / merged to develop |
| H2 | Minimal central server, including SQLite metadata persistence boundary | Accepted / merged to develop |
| H3 | Minimal Windows agent | Planned — H3 scope and TPM+mTLS direction accepted, Windows POC pending |
| H4 | Replaceable minimal UI | Planned |
| H5 | Reliable transactional transfers | Planned |
| H6 | Generic process/folder monitoring | Planned |
| H7 | Windows lifecycle handling | Planned |
| H8 | Real Custodia storage | Planned |
| H9 | First real profile: Project Zomboid | Planned |
| H10 | Second game as genericity proof | Planned |
| H11 | Measured optimization | Planned |

A tranche must not silently pull work forward from a later tranche simply because the future design is already known.

## Cross-cutting operational requirement

A later infrastructure/admin tranche must provide structured runtime diagnostics:

- live Admin stream for `Information` through `Critical`;
- local `Debug`/`Trace` by default;
- temporary remotely enabled Debug mode with automatic expiry;
- filters by application/component, machine, game profile, severity, event/category, correlation identifier and time;
- persistent local rotating logs as the fallback source when live forwarding is unavailable;
- secret redaction.

This requirement is recorded now but is not part of H1 domain implementation.

## Cross-cutting managed recovery requirement

Optional managed recovery checkpoints are now part of the target architecture for games that need them, especially the first Project Zomboid profile.

They remain parallel to normal synchronization:

- temporary checkpoints are not central versions;
- recovery is opt-in per profile;
- initial retention target is current + previous checkpoint;
- unclean session recovery is user-validated;
- local data is quarantined before checkpoint restoration;
- recovery material is removed only after confirmed usability and successful central promotion acknowledgement.

Implementation is intentionally deferred across the Agent/transfer/monitoring/lifecycle/storage/PZ tranches rather than pulled into H1.

See `docs/architecture/recovery-checkpoints.md`.

## Accepted persistence direction

The central server will use SQLite for GameSaveSync configuration and metadata. The active database lives locally on Succumbrae; Custodia receives safe backups rather than hosting the live SQLite file.

H1 defines persistence-independent domain objects only. H2 completed the central persistence/storage/status foundation: SQLite lifecycle and recovery, durable classification, GameProfile persistence, local artifact storage, explicit administrative DB operations and `GET /api/system/status`.

See `docs/decisions/ADR-0001-server-metadata-sqlite.md`.

## Future storage topology and availability

The real storage topology must be configuration-driven rather than profile-supplied physical paths.

Accepted direction:

- logical StorageCategory is separate from physical StorageTarget;
- GameSaveSync uses the game-save category without prematurely implementing unrelated categories;
- target/category routing is persisted/configurable rather than scattered as hard-coded paths;
- Storage re-validates final root containment even when Application has already validated the logical path;
- StorageTarget may later define optional planned-unavailability windows;
- Custodia currently has an operational example of planned overnight downtime (approximately 00:00–08:00), but no schedule is enabled by default;
- H5 reliable transfers must preserve pending work across temporary storage unavailability;
- H8 materializes the real Custodia target/provider and scheduled-availability behavior.

See `docs/decisions/ADR-0009-storage-targets-categories-availability.md`.

## H3 Agent enrollment trust

The accepted H3 direction (4 November 2026) is per-installation **mTLS client authentication with a Windows TPM-protected non-exportable private key**, an **explicitly approved enrollment**, and **durable idempotent enrollment retries**. The Server remains the authority for logical MachineId values. A key or certificate identifies an authorized installation, not the logical machine by itself.

Before H3.1 implementation, run the approved Windows TPM/CNG + disposable certificate POC and record evidence. Certificate issuance, bootstrap channel, revocation implementation, remote TPM attestation necessity and non-TPM policy still require detailed decisions. Do not silently downgrade to a software key. Scenarios include lost-response retries, credential spoofing/revocation and recovery/rebind after losing the installation key.

See [ADR-0010](decisions/ADR-0010-agent-mtls-tpm-enrollment.md) and [H3 plan](tranches/H3-minimal-windows-agent.md).
