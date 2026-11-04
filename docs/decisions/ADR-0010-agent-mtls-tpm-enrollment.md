# ADR-0010 — H3 Agent enrollment with mTLS and TPM-backed client keys

**Status:** Accepted architectural direction; Windows proof of concept required before implementation choices are finalized  
**Date:** 4 November 2026

## Context

H3 introduces a real Windows Agent and the first machine enrollment/identity lifecycle. ADR-0008 already distinguishes the server-assigned logical MachineId from mutable host metadata.

Merely submitting MachineId in an API request does not authenticate the caller. A full disk clone may copy Agent state, client certificate metadata and software-managed key material. Hostname, MAC address, Windows SID, disk serial number or SMBIOS UUID are observations, not trustworthy authentication proofs.

The desired property is that copying the Agent files or cloning its system disk onto another physical computer should not, by itself, let that computer authenticate as the original registered Agent.

## Agreed direction

Use **mutual TLS (mTLS) with a per-installation client certificate and a non-exportable private key protected by the Windows TPM**, when the platform supports the required behavior.

Use Windows CNG / Microsoft Platform Crypto Provider as the initial Windows POC candidate. This is an implementation hypothesis to verify on an actual Windows test machine, not a claim that it has already been validated.

Maintain distinct concepts:

- **MachineId:** stable server-authoritative logical machine identity (UUID v7 as in ADR-0008).
- **Installation credential:** public key/client certificate associated with an authorized Agent installation; private key stays on that installation and ideally in its TPM.
- **Enrollment request ID:** durable idempotency/correlation key for the initial authorization workflow; not a secret and not proof of identity.
- **Authorization:** server policy determining which operations the authenticated MachineId may perform.

An authorized rebind after reinstall or hardware replacement may preserve MachineId while replacing/revoking its installation credential.

## Enrollment trust and lifecycle

1. On a fresh Agent, create a candidate TPM-backed key pair and durable pending-enrollment state **before** sending an enrollment request. Persist the enrollment request ID and the key reference so retries refer to the same operation.
2. Send the public key/certificate signing request and enrollment request ID to the server over authenticated, confidential transport. The very first enrollment cannot rely on already having an authorized mTLS client certificate: use a separate, explicitly restricted bootstrap channel/mechanism.
3. Keep enrollment **pending** until a trusted administrator explicitly approves it. A pending Agent must not gain game-save synchronization privileges.
4. The server creates and persists MachineId, binds its authorized public key/certificate and records the enrollment decision atomically/idempotently under the request ID and verified key association.
5. Established Agents authenticate through mTLS. The server must validate certificate chain/trust policy, validity, revocation and the **current server-side binding** from credential to MachineId. The claimed MachineId in the payload alone conveys no authority.
6. On timeout or lost response, a retry with the same durable request ID and corresponding key proof must resolve to the **same** enrollment/identity; it must never create M2 when M1 already committed.
7. On lost installation key or TPM replacement, require an explicit authorized rebind to the existing MachineId, with old credential revoked. Do not match machine names, hardware IDs or local paths to reclaim an identity.

Do not implement an unauthenticated public endpoint that can mint active identities. The exact approval transport, bootstrap method, certificate issuing/trust strategy, revocation persistence and key lifecycle are still H3 design details to choose after the POC.

## TPM security claims and limits

- A TPM-protected **non-exportable** private key is designed to resist ordinary file or disk cloning: copying certificate files does not copy the original TPM's private-key capability.
- **mTLS proves current possession/use of the corresponding private key**, not automatically that a key is TPM-backed.
- **TPM key attestation** is a separate mechanism for a remote verifier to establish hardware-backed origin/properties. Full attestation is **not approved as an H3 implementation requirement yet**; evaluate its cost and value explicitly rather than pretending mTLS alone supplies it.
- Software compromise on the original authorized machine can still invoke the legitimate key under the right permissions. TPM does not make the host invulnerable.
- A virtual TPM has hypervisor-dependent cloning/migration guarantees. Do not claim physical-machine anti-cloning for virtual environments without targeted validation.
- Windows installation/profile changes, TPM replacement/clear, certificate lifecycle and OS reinstall may break credential usability. Such failures must be diagnosable and must never silently assign a new MachineId.
- If TPM is unavailable or nonfunctional, fail with a clear status; **do not silently downgrade** to an exportable software key. Any explicit fallback policy requires a separate approved decision.
- MAC address, disk serial, Windows SID and SMBIOS UUID may be useful as optional diagnostic metadata, but never as an identity proof or an automatic rebind trigger.

## H3 Windows POC — required before implementing enrollment

Purpose: experimentally verify the key storage/signing/cloning assumptions, with no production enrollment or deployment.

Perform on an isolated, authorized Windows test environment:

1. Inspect Windows TPM availability/readiness and the available CNG providers **without modifying TPM, BitLocker or existing user/system certificates**.
2. Generate a disposable test key using the Microsoft Platform Crypto Provider, request non-exportability and verify the actual provider/key properties.
3. Demonstrate a challenge/signature round-trip with the public key; establish whether a client certificate and a local mTLS test handshake can use that key.
4. Attempt a legitimate export of the private key and confirm it is blocked as expected; distinguish public-key/certificate export from private-key export.
5. If safe and a second isolated Windows machine or VM is available, assess what survives copying the Agent's test state/key metadata to another Windows installation **without the original TPM**. Do not assume a VM proves the physical-device threat model.
6. Observe key persistence across an ordinary restart and handling when key/container metadata is missing. Exercise a server-failure/retry thought experiment or isolated test for durable enrollment request IDs.
7. Record environment, TPM/provider type, each actual action, observed results, limitations, cleanup and PASS/FAIL/NOT VERIFIED; do not describe simulated tests as physical clone proof.

POC must be non-destructive and use newly created disposable keys/certificates only. Do not clear, reset, reprovision or transfer real TPM ownership, BitLocker protectors or production credentials.

### POC decision gate

After the POC, explicitly decide:

- viable local Windows TPM/CNG key strategy and supported host requirements;
- certificate issuance/trust and enrollment bootstrap/approval workflow;
- whether remote TPM attestation is needed for the actual threat model;
- testable rebind, revocation and recovery semantics;
- what to do on Windows without a usable TPM.

Do not mistake successful local key use for a server-verified hardware attestation.

## Planned H3 acceptance tests

- first enrollment approved => one MachineId and trusted credential;
- restart => same MachineId and usable credential;
- server commits M1 but response is lost => idempotent retry resolves to M1, no duplicate;
- duplicate/colliding request ID with a different key => explicit refusal or safe conflict, never identity takeover;
- unknown/unapproved Agent => no authorized API access;
- forged MachineId without matching authorized credential => refusal;
- revoked credential => refusal;
- host/server network outage => retained local state and recoverable status;
- lost TPM/key, reinstall or motherboard change => explicit admin-authorized rebind, old credential revoked;
- test disk/file-copy misuse according to what hardware is genuinely available, recording unverified cases.

Tests should combine unit/integration checks with safe, controlled live failure validation as described in NexusPrincipia's failure-mode-validation convention.

## Scope

This ADR changes H3 design direction and POC acceptance criteria. It does **not** implement the POC, change runtime code, turn on production certificate enforcement or authorize promotion beyond develop.

Related: ADR-0008 (logical machine identity), H3 tranche plan, CURRENT_HANDOFF.
