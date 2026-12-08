```json
{
  "id": "20261208-1130-document-delegated-bug-fix",
  "date": "2026-12-08",
  "title": "Document the delegated bug-fix boundary",
  "author": {"type": "agent", "name": "OpenCode", "model": "GPT-6.2 Astra"},
  "risk_tier": "T0",
  "human_approval": {
    "required": true,
    "reason": "STOP: the classifier derived T3 from README.md content, above the proposed T0. Human decision: accept this exact documentation change through T3 review, or decline it.",
    "approval_ref": ""
  },
  "gates": ["G0", "G4", "G6", "G7", "G8"],
  "gate_evidence": {
    "G0": "git diff --check -> exit 0",
    "G4": "grep -nE 'first_label|None|IndexError|above the declared tier' README.md -> both contract examples and the existing tier boundary are present",
    "G6": "Pending: no audit entry or commit while stopped",
    "G7": "Pending: no accepted revision",
    "G8": "python3 scripts/classify_diff.py --base HEAD --head dee24597dfffb65ef3102bfafbf45dd1469b730c --manifest manifests/20261208-1130-document-delegated-bug-fix.md -> exit 1, T3 security_boundary (content) in README.md"
  },
  "files": ["README.md", "CHANGELOG.md"],
  "rollback": "Withdraw the uncommitted documentation proposal."
}
```

The README describes two outcomes of the same delegated task: preserve a
documented behavior autonomously or pause to resolve a caller conflict.
The classifier rejected the proposed documentation tier. Its result above
is for the tracked documentation diff against HEAD, captured with
`git stash create`. External approval is pending.
