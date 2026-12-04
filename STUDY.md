# e463-cdm-coverage-dividend-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Four memories buy 152 experiments; one memory buys 240.

| | |
|---|---|
| OMEGA seal | OMEGA-000000785 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T15:19:39Z |
| Merkle root | `0ea8ff1ff0719e417694739ec2417ce2a7bf419a662511531f0471f3688ccd3b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **COVERAGE_DIVIDEND_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e463-cdm-coverage-dividend-2026-11-28/`.

## Contents

- `CDM_ACCEPTANCE_REGISTRY.json`
- `CDM_DEVIATIONS.json`
- `CDM_EXTERNAL_REVIEW_STATUS.json`
- `CDM_FINAL_REPORT.md`
- `CDM_LIMITATIONS.md`
- `CDM_MANIFEST.json`
- `CDM_NEXT_PLAN.md`
- `CDM_OMEGA_SEAL.json`
- `CDM_PILOT.json`
- `CDM_PREREGISTRATION.json`
- `CDM_PREREGISTRATION_FREEZE.json`
- `CDM_PUBKEY.pem`
- `CDM_PUBLIC_SUMMARY.md`
- `CDM_RUN_REPORT.json`
- `CDM_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_cdm_offline.py`
