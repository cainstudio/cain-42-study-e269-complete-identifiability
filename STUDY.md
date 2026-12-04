# e269-complete-identifiability-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000228 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:44:12Z |
| Merkle root | `a5978d92d5bb5a0719744c2f277a41a7bbbf5b5eb9475d55d673d7e4efa4d507` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e269-complete-identifiability-2026-11-25/`.

## Contents

- `E269_FINAL_REPORT.md`
- `E269_LIMITATIONS.md`
- `E269_MANIFEST.json`
- `E269_NEXT_PLAN.md`
- `E269_PREREGISTRATION.json`
- `E269_PREREGISTRATION_FREEZE.json`
- `E269_RESULTS.json`
- `E269_REVIEWER_INVITATION.md`
- `E269_REVIEWER_REGISTRY.json`
- `E269_ROWS.json`
- `E269_RUN_REPORT.json`
- `E269_SALT_REVEALED.json`
- `E269_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e269_offline.py`
