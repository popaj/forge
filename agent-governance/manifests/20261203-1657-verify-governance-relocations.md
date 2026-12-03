```json
{
  "id": "20261203-1657-verify-governance-relocations",
  "date": "2026-12-03",
  "title": "Verify governance changes across repository relocations",
  "author": {
    "type": "agent",
    "name": "OpenCode",
    "model": null
  },
  "risk_tier": "T3",
  "human_approval": {
    "required": true,
    "reason": "Changes to CI and the independent verifiers are T3 guardrail changes. External review of this revision is pending.",
    "approval_ref": ""
  },
  "gates": [
    "G0",
    "G1",
    "G2",
    "G3",
    "G4",
    "G5",
    "G6",
    "G7",
    "G8"
  ],
  "gate_evidence": {
    "G0": "git diff --check -> no whitespace errors",
    "G1": "python3 -m unittest discover -s tests -t . (in agent-governance/) -> 24 tests passed",
    "G2": "python3 agent-governance/scripts/secret_scan.py agent-governance -> secret_scan: clean",
    "G3": "bash -n agent-governance/scripts/validate.sh -> exit 0; local and CI checks use the same manifest selector",
    "G4": "git diff --name-only -> includes CHANGELOG.md and docs/reproducible-verification.md under agent-governance",
    "G5": "python3 -m unittest discover -s tests -t . -> relocation regression builds a fresh Git repository without external dependencies",
    "G6": "External review pending; append audit entry on finalization.",
    "G7": "Independent T3 review pending.",
    "G8": "python3 agent-governance/scripts/classify_diff.py --base 55bbfea --head 430e0ea --select-manifest required -> installation classified T3, exact file scope matched, rejected solely for missing approval_ref"
  },
  "files": [
    ".github/workflows/ci.yml",
    "CHANGELOG.md",
    "docs/reproducible-verification.md",
    "scripts/classify_diff.py",
    "scripts/policy_check.py",
    "scripts/validate.sh",
    "tests/test_classify_diff.py"
  ],
  "rollback": "Revert the verifier change in a reviewed PR, preserving the audit log."
}
```

# Verify governance changes across repository relocations

This verifier change is separate from the installation in PR #2. Re-run the unit suite from `agent-governance/` and the G8 command above from the repository root. The installation must continue to fail without genuine approval.

## Decision needed

Review the verifier changes separately from the installation. Finalize the evidence and append the audit record after external approval.
