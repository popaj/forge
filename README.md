# Forge

Forge aims to be a model-independent software engineering agent for GitHub
repositories. Its first implemented component is the governance framework
for agent-authored changes. There is no agent runtime to install yet.

Forge is the framework’s first adopter: the operating contract, verifier,
and change records in this repository apply to changes to Forge itself.

- **Making a change?** Start with [AGENTS.md](AGENTS.md) for scope, risk tiers,
  approval boundaries, and the manifest workflow.
- **Reviewing a change?** Run `bash scripts/validate.sh` from the repository
  root. See [independent verification](docs/reproducible-verification.md)
  for checking a specific change against its base revision.
- **Adopting the framework elsewhere?** Follow the [setup guide](docs/governance-setup.md)
  to install the files and configure ownership, branch protection, and approvals.

The [architecture](docs/architecture.md) explains why the manifest check and
diff classifier are separate. Local validation does not establish external
approval; the shipped CI workflow does not yet resolve T3 approvals.
