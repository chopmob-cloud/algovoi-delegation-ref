# algovoi-delegation-ref

[![PyPI](https://img.shields.io/pypi/v/algovoi-delegation-ref)](https://pypi.org/project/algovoi-delegation-ref/) [![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)

**Content-addressed delegation references** for the AlgoVoi substrate. An agent
delegates authority to another agent for a scope and a validity window; the
`delegation_ref` is the content hash of that delegation envelope, so any tamper
(widening the scope, extending the expiry, swapping the delegate) changes the ref
and is detectable offline. Delegations chain (A→B→C) via `prev_delegation_ref`,
giving a tamper-evident delegation chain.

This is the inverse of an **opaque** delegation token (an arbitrary label that does
not change when the delegation's content is altered). Additive over the frozen
substrate (Apache-2.0); no new cryptography:

```
delegation_ref = "sha256:" + SHA-256(JCS(RFC 8785)({
    delegate_id, delegator_id, not_after_ms, not_before_ms,
    prev_delegation_ref, scope }))
```

with **integer-millisecond** validity bounds.

## Install

```bash
pip install algovoi-delegation-ref
```

## Use

```python
from algovoi_delegation_ref import delegation_ref, tamper_detected, verify_chain

root = {
    "delegator_id": "did:web:org.example",
    "delegate_id":  "did:web:agent-1.example",
    "scope":        "payments:usdc:<=100",
    "not_before_ms": 1716494400000,
    "not_after_ms":  1716498000000,
    "prev_delegation_ref": "",
}
ref = delegation_ref(root)
tamper_detected(ref, root)                              # False (matches)
tamper_detected(ref, {**root, "scope": "payments:usdc:*"})   # True (scope widened)

# chain a sub-delegation and verify integrity end to end
sub = {**root, "delegator_id": "did:web:agent-1.example",
       "delegate_id": "did:web:agent-2.example",
       "scope": "payments:usdc:<=50", "prev_delegation_ref": ref}
verify_chain([root, sub])    # -> [root_ref, sub_ref]; raises on a broken link
```

Envelope key order does not matter (JCS absorbs it). A non-integer validity bound
(e.g. an RFC-3339 string) is rejected, not hashed.

## Conformance

`conformance/delegation_ref_v1/`: 3 positives (root, reordered-key, chain link),
5 negatives (scope / expiry / delegate / chain-link tamper, plus a rejected
malformed bound), and two invariants (key-order, chain integrity). The verifier
imports only the standard library plus `rfc8785` (no `algovoi` import):

```bash
pip install rfc8785
python conformance/delegation_ref_v1/verify.py
```

## Adopters

Build on `algovoi-delegation-ref`, pin `==0.1.0`, anchor a canonical vector hash,
and keep the `NOTICE`, and you qualify for a free **v0 licence key** for
`algovoi-mandate-auditor`. The gate is `scripts/check_v0_adoption.py`
(dependency + canonical hash anchor + NOTICE + version pin → ISSUE_V0_KEY).
Apply: email [chopmob@gmail.com](mailto:chopmob@gmail.com).

## License

Apache-2.0. Copyright 2026 AlgoVoi. Preserve the `NOTICE` in any distribution.

## Related

<!-- related:begin -->
Part of the AlgoVoi **identity** category — [browse the identity category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Aidentity).

- [`algovoi-keystone`](https://github.com/chopmob-cloud/algovoi-keystone): the Keystone L2 SDK for building, governing and verifying agent actions
- [`algovoi-journey-ref`](https://github.com/chopmob-cloud/algovoi-journey-ref): journey references, which chain these delegations into a whole task
- [`algovoi-revocation-ref`](https://github.com/chopmob-cloud/algovoi-revocation-ref): content-addressed revocation envelopes for Keystone
- `algovoi-execution-ref`: decision-bound execution evidence bound to the keystone
- [`algovoi-jcs-conformance-vectors`](https://github.com/chopmob-cloud/algovoi-jcs-conformance-vectors): Conformance vector sets for JCS RFC 8785 canonicalisation across x402, AP2, A2A, MPP receipt anchor sets
- [`algovoi-key-credential-binding`](https://github.com/chopmob-cloud/algovoi-key-credential-binding): RFC 9421 key-to-credential binding: reference verifier and conformance vectors (Python + TypeScript)
- [`algovoi-keystone-alias`](https://github.com/chopmob-cloud/algovoi-keystone-alias): Keystone L2 alias layering over the RFC 8785 JCS substrate: resolve @aliases to concrete refs, then canonicalize
- [`algovoi-multi-chain-wallet-auth`](https://github.com/chopmob-cloud/algovoi-multi-chain-wallet-auth): Multi-chain wallet authentication primitives (EVM/Algorand/VOI/Solana/Stellar/Hedera/Tempo/ARC)

_Private repos, not publicly linkable: `algovoi-execution-ref`._
<!-- related:end -->
