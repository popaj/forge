# Reproducible, independent verification

## The contract

Any party — a human reviewer, a second agent with **no context** from the
authoring session, or CI on another machine — can verify the governance
claims of this repository from a clean clone using only:

- `bash`
- `python3` >= 3.9 (standard library only — no pip installs, no network)
- `git`

## Clean-room recipe

```bash
git clone <repo-url> && cd <repo>
python3 --version
bash scripts/validate.sh
python3 scripts/classify_diff.py --base <merge-base-of-change> --head <change-commit> \
  --manifest manifests/<id>.md
python3 -m unittest discover -s tests
```

## Why it is reproducible

PR verification uses `--select-manifest required`. It compares manifest
IDs and Git blobs across both commits: an unchanged move is not a new
manifest, and a changed draft is eligible only if its ID was not already
audited at the base. Zero or multiple candidates fail the PR check.
The selected manifest is read from the head commit. It declares every
changed path except itself and the audit log; both remain in the risk scan.
Removed paths remain in scope and can be verified from Git history.

- **No third-party code.** `policy_check.py`, `classify_diff.py`, and
  `secret_scan.py` are all stdlib-only. There is no supply chain below git
  and the OS Python, and no lockfile to pin.
- **No network, no environment-dependent inputs.** Every check is a pure
  function of repository content at specific revisions.
- **The rule cannot mark its own homework.** `classify_diff.py` reads
  `policy/rules.json` from the base commit via `git show` (under
  `agent-governance/` for Forge's original layout), never from the
  working tree of the diff being judged — this is the specific property
  that closes the "diff edits its own rules" bypass found in an earlier
  design.
- **Deterministic order.** Files are walked in sorted order.
- **CI is data.** `.github/workflows/ci.yml` is a plain file anyone can
  read.

## What full G8 verification requires that a clean clone alone cannot give

Locally, `validate.sh` can confirm a manifest is internally well-formed and
even run `classify_diff.py` against the last commit's parent — but it
cannot resolve whether a claimed `approval_ref` corresponds to a real
review, because that requires reading an external system (your PR host,
your ticket tracker) with credentials a local clone or an agent's sandbox
does not have. This is intentional, not a gap to close locally: if a local
run *could* fully verify approval, an agent running locally could forge it.
Locally, the classifier step only considers `HEAD~1..HEAD` and skips when
it finds no newly added manifest in that range. It does not check pending
edits. On PRs, CI uses the event’s base and head commits instead.

The external approval resolver is a stub and its workflow step is inactive.
A green run does not prove human approval. See the
[setup guide](governance-setup.md) for the integration required.

## When a merged revision fails locally

First identify which revision and check failed. For example, on Forge at
`48ea054`, the following commands distinguish a failing change from a
failing unit test:

```bash
git show -s --format='%H %P' 48ea054
python3 scripts/classify_diff.py --base 123dbaf --head 48ea054 --select-manifest required
```

The first command identifies `123dbaf` as the parent. The second rejects the
README change: declared T0, derived T3, no approval reference. At `48ea054`,
`bash scripts/validate.sh` also reports six policy-check failures across
three manifests despite all 24 unit tests passing.

For a hosted merge, compare the PR's actual base and head with the
revision tested by the `verify` job. Check its conclusion and the branch
rule in effect at merge time, including any recorded bypass. A push job on
`main` runs after the commit lands. Its result alone cannot explain whether
a pre-merge check ran or was required. Record the run and rule evidence
before attributing a cause.

## Test-first fixes

For a reproducible bug, start with the smallest test that fails for the
reported reason. Fix the behavior, rerun that test, then run the suite.
The regression test belongs with the fix; a separate failing commit or
methodology checklist adds no evidence about the final behavior.

For the README case, the open decision is whether this specific prose
should require human approval. If the policy owner chooses different
behavior, use the actual diff as the regression case and retain the
Git-backed tests for sensitive changes, including relocated code. A
decision about one example does not settle the treatment of all Markdown.

## Pinning the pipeline (optional, stronger)

Version tags (`actions/checkout@v4`) can move. Resolve the tag to a commit
and pin the SHA. Do this as a T3 guardrail change with an external
approver.

## Verification of the verifier

`tests/` contains unit tests for the restricted-YAML parser, the manifest
checks, the audit hash chain, and the diff classifier (including its
rename-evasion content check). A fix to any of these is itself a guardrail
change (T3).
