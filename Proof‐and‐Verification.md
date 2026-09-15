EHCOsystem separates repository checks, executable proof, comparative proof, evidence ownership, and optional external corroboration. They answer different questions and should not be treated as interchangeable evidence.

## Start with the canonical verifier

Use [`VERIFY.md`](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/VERIFY.md) for the public verification front door, or run:

`python3 verification/verify_all_public.py`

The verifier itself is at [`verification/verify_all_public.py`](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/verification/verify_all_public.py), with supporting documentation in [verification/README.md](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/verification/README.md).

## Executable public proof

The accepted bounded Public Proof Kernel is identified by `c208cb7cd002d016359f39aba1e3aef3f820befc` and proof family `EHCO-PUBLIC-PROOF-KERNEL-PREINTELLIGENCE-GATE-001`.

It is a public-safe synthetic proof mechanism. It is not proprietary EHCO implementation source and it is not the Tier One Runtime.

Review the proof package at [proof/public-kernel/v1/](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/proof/public-kernel/v1/README.md).

## Comparative proof

The preregistered comparison protocol is `EHCO-C1B-OPA-PUBLIC-PROOF-COMPARISON-001`, bound to pre-result public identity `8a1a05b4865eaefa716e77cbe669e819e7d6e5b3`.

The official one-shot comparison is complete. The machine result SHA-256 is `0010b0f2f0369d9328d34e23d44e7117c038038ce4260a14cb51d0b1ad71e38b`, with the public evidence under [comparison/c1b/v1/results/](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/comparison/c1b/v1/results/README.md).

Use [Comparative Proof](https://github.com/EHCOnomics-Systems/EHCOsystem/wiki/Comparative%E2%80%90Proof) for the protocol, fairness rules, official result, and interpretation limits.

## Optional external corroboration

[`reproduction/INDEPENDENT-REPRODUCTION.md`](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/reproduction/INDEPENDENT-REPRODUCTION.md) publishes a clean public reproduction procedure for a technically competent independent reviewer using only public material.

Public Launch Baseline v1 is already accepted on its published verifier, executable proof, preregistered comparative proof, integrity controls, and exact provider checkpoint. Baseline v1 does not include a third-party reproduction receipt, so EHCOnomics makes no claim of third-party certification or external corroboration. A qualifying later reproduction would add a distinct supplemental evidence class; it is not an unresolved technical-validation, launch-acceptance, Runtime, standing, or promotion requirement.

## Evidence reading guide

Read every public proposition through four questions:

1. **What exact claim is being made?** Use the [public claim registry](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/assurance/PUBLIC-CLAIM-REGISTRY.json).
2. **Which evidence domain owns it?** Use the [claim-to-evidence matrix](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/assurance/ECOSYSTEM-CLAIM-EVIDENCE-MATRIX.md).
3. **What can the public verifier actually establish?** Repository validation establishes coherence of the public repository and intentionally public proof objects.
4. **What does the evidence not establish?** Public proof does not by itself create Runtime authority, Runtime state, deployment, standing changes, proprietary same-code identity, or third-party certification.

The Public Proof Kernel and comparative protocol establish only their bounded published propositions. None of these artifacts reissues or replaces the evidence that owns Runtime or component state.

[Source projection: EHCOnomics-Systems/EHCOsystem PR #71 candidate a34a18dbc75ad8d4efe90dc40ce24e3002404de7](https://github.com/EHCOnomics-Systems/EHCOsystem/blob/a34a18dbc75ad8d4efe90dc40ce24e3002404de7/reference/Proof-and-Verification.md)