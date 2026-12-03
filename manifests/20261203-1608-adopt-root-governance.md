```json
{
  "id": "20261203-1608-adopt-root-governance",
  "date": "2026-12-03",
  "title": "Adopt repository-root governance in Forge",
  "author": {
    "type": "agent",
    "name": "OpenCode",
    "model": null
  },
  "risk_tier": "T3",
  "human_approval": {
    "required": true,
    "reason": "Moving policy, verifier scripts, CI, and ownership rules activates repository-wide guardrails. The base commit has no root policy/rules.json.",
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
    "G0": "git diff --check origin/main -> no whitespace errors",
    "G1": "bash scripts/validate.sh -> 24 validator tests passed",
    "G2": "bash scripts/validate.sh -> secret_scan: clean",
    "G3": "git diff --quiet 3afc78d:agent-governance/scripts HEAD:scripts -> exit 0; verifier scripts moved without modification",
    "G4": "git diff --name-only origin/main -> README.md, CHANGELOG.md and docs/reproducible-verification.md included",
    "G5": "bash scripts/validate.sh (fresh local clone of 7676556) -> 24 tests passed; full validation failed on pending governance records",
    "G6": "bash scripts/validate.sh -> no matching audit entry; append only when manifest is finalized",
    "G7": "bash scripts/validate.sh -> exited 1: missing approval reference and audit entry",
    "G8": "python3 scripts/classify_diff.py --base 3afc78d --head HEAD --select-manifest required -> T3; external approval pending"
  },
  "files": [
    ".gitattributes",
    ".github/CODEOWNERS",
    ".github/ISSUE_TEMPLATE/bug_report.md",
    ".github/ISSUE_TEMPLATE/feature_request.md",
    ".github/PULL_REQUEST_TEMPLATE.md",
    ".github/workflows/ci.yml",
    ".gitignore",
    "AGENTS.md",
    "CHANGELOG.md",
    "CONTRIBUTING.md",
    "POLICY.md",
    "README.md",
    "SECURITY.md",
    "agent-governance/.gitignore",
    "agent-governance/README.md",
    "audit/README.md",
    "docs/architecture.md",
    "docs/governance-setup.md",
    "docs/incident-response.md",
    "docs/reproducible-verification.md",
    "manifests/20260929-0000-bootstrap.md",
    "manifests/20261203-1657-verify-governance-relocations.md",
    "manifests/README.md",
    "manifests/TEMPLATE.md",
    "policy/HUMAN_BOUNDARIES.md",
    "policy/VERIFICATION_GATES.md",
    "policy/policy.yaml",
    "policy/rules.json",
    "scripts/classify_diff.py",
    "scripts/log_change.py",
    "scripts/new_change.sh",
    "scripts/policy_check.py",
    "scripts/secret_scan.py",
    "scripts/validate.sh",
    "scripts/verify_approval_external.py",
    "tests/__init__.py",
    "tests/test_classify_diff.py",
    "tests/test_policy_check.py",
    "tests/test_secret_scan.py"
  ],
  "rollback": "Revert the installation through a reviewed PR; preserve audit history."
}
```

# Adopt governance at the Forge repository root

[PR #1](https://github.com/popaj/forge/pull/1) merged the proposal. [PR #3](https://github.com/popaj/forge/pull/3) merged the verifier fix. This installation uses the verifier from base `3afc78d`, which reads the base rules from their original location.

## Pending human review

Confirm the guardrail CODEOWNER and review the installation revision. Record the external approval after review, finalize the audit entry, and verify the first ordinary PR against the installed base rules.
