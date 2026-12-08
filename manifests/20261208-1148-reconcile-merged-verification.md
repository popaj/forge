```json
{
  "id": "20261208-1148-reconcile-merged-verification",
  "date": "2026-12-08",
  "title": "Document investigation of merged verification failures",
  "author": {"type": "agent", "name": "OpenCode", "model": "GPT-6.2 Astra"},
  "risk_tier": "T0",
  "human_approval": {"required": true, "reason": "STOP: the complete change derives T1 above the proposed T0 because the required audit entry is a non-documentation path. A policy owner must decide whether to retain this escalation for documentation-only work or consider a separate guardrail change.", "approval_ref": ""},
  "gates": ["G0", "G4", "G6", "G7", "G8"],
  "gate_evidence": {
    "G0": "git diff --check -> exit 0",
    "G4": "grep -nE 'When a merged revision|Test-first fixes' docs/reproducible-verification.md -> sections at lines 66 and 89",
    "G6": "python3 scripts/log_change.py manifests/20261208-1148-reconcile-merged-verification.md -> appended entry 6d0c3acf6a67; bash scripts/validate.sh -> six prior C2 failures, no atomic commit",
    "G7": "python3 scripts/classify_diff.py --base 123dbaf --head 48ea054 --select-manifest required -> rejected as documented, exit 1",
    "G8": "python3 scripts/classify_diff.py --base HEAD --head 4fc3ac1c0e67690b77278ec3ee102f8692389477 --select-manifest required -> exit 1, complete diff derives T1; documentation-only snapshot derived T0"
  },
  "files": ["CHANGELOG.md", "docs/reproducible-verification.md"],
  "rollback": "Revert the documentation change; no operational effects."
}
```

The verification guide records the observed failure and the hosted
evidence needed to determine why the revision landed. It describes
test-first fixes without changing any gate. Reproduce the historical
classification using the fixed base and head above.
