```json
{
  "id": "20261203-1608-adopt-root-governance",
  "date": "2026-12-03",
  "title": "Adopt repository-root governance in Forge",
  "author": { "type": "agent", "name": "OpenCode", "model": null },
  "risk_tier": "T3",
  "human_approval": { "required": true, "reason": "Moving policy, verifier scripts, CI, and ownership rules activates repository-wide guardrails. The base commit has no root policy/rules.json.", "approval_ref": "" },
  "gates": ["G0","G1","G2","G3","G4","G5","G6","G7","G8"],
  "gate_evidence": {
  "G0": "TODO: exact command -> observed result",
  "G1": "TODO: exact command -> observed result",
  "G2": "TODO: exact command -> observed result",
  "G3": "TODO: exact command -> observed result",
  "G4": "TODO: exact command -> observed result",
  "G5": "TODO: exact command -> observed result",
  "G6": "TODO: exact command -> observed result",
  "G7": "TODO: exact command -> observed result",
  "G8": "TODO: exact command -> observed result"
  },
  "files": [],
  "rollback": "TODO: how to undo, including any side effects"
}
```

# TODO: title

## Summary
What changes, in two or three sentences.

## TODO before finalize
- Set title, files (every file this change touches, except this manifest
  and audit/log.jsonl), and gate_evidence (exact commands + observed
  results — not the placeholder text above) in the meta block.
- Run: python3 scripts/classify_diff.py --base <merge-base> --head HEAD
  --manifest manifests/20261203-1608-adopt-root-governance.md
  and confirm it reports "passed" before finalizing.
- For T3: fill human_approval and get the actual external approval_ref
  first.

## Why
Motivation and alternatives considered.

## Verification
Exact commands run, with observed exit codes:

```bash
bash scripts/validate.sh
python3 scripts/classify_diff.py --base <merge-base> --head HEAD --manifest manifests/20261203-1608-adopt-root-governance.md
# TODO: project-specific commands
```

## Independent verification
A reviewer with zero context can verify by:
1. `git checkout` of this change
2. `bash scripts/validate.sh` → must exit 0
3. `python3 scripts/classify_diff.py --base <merge-base> --head <this commit> --manifest manifests/20261203-1608-adopt-root-governance.md` → must report "passed"
4. re-running every command in "Verification" above
5. matching each `gate_evidence` entry against the observed output

## Human approval (REQUIRED for T3)
- Boundary hit: guardrail paths and changes to check scope (policy/HUMAN_BOUNDARIES.md, section B).
- Decision needed: confirm the human owner for the root guardrails and provide the external review record for the bootstrap.
- Approval reference (PR/ticket URL resolved externally in CI — NOT a
  self-written name): pending review.

## Rollback
How to undo this change, including side effects (data, external systems).
