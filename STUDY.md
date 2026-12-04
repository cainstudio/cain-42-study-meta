# meta-meta-recursive-improvement-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A research process selected from the lineage's own measurements, a hand-written control, and the plateau.

| | |
|---|---|
| OMEGA seal | OMEGA-000000937 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-29T14:42:20Z |
| Merkle root | `c23b435ccac56b1ac282be51d694000f65415054c6681e8525e85e9b49299626` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **META_RECURSIVE_IMPROVEMENT_PARTIAL** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/meta-meta-recursive-improvement-2026-11-29/`.

## Contents

- `L0_entries.json`
- `L1_entries.json`
- `L2_entries.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `META_DEVIATIONS.json`
- `META_ENGINE_FREEZE.json`
- `META_EXTERNAL_REVIEW_STATUS.json`
- `META_FINAL_REPORT.md`
- `META_LIMITATIONS.md`
- `META_PREREGISTRATION.json`
- `META_PUBKEY.pem`
- `META_PUBLIC_SUMMARY.md`
- `META_RUN_REPORT.json`
- `META_TAMPER_RESULTS.json`
- `META_VERIFICATION_RESULTS.json`
- `PUBLICATION.json`
- `SALTS.revealed.json`
- `keys/meta_pub.hex`
- `verify_meta_offline.py`
