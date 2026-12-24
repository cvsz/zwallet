# GitHub reviewer credential boundary

## Security contract

- Candidate PR source is untrusted input. It is checked out only in the read-only audit job.
- The audit job has `contents: read`, does not receive `POLIEDBC_PAT`, and executes trusted validation tooling from the protected `main` branch against the candidate working tree.
- The credential-bearing comment job runs on a separate GitHub-hosted runner. It checks out only the trusted helper from `main`; it never checks out or executes candidate PR files.
- The workflow can run only when dispatched from `refs/heads/main`.
- The reviewer PAT is scoped to the comment operation. The helper posts comments only; it does not approve or merge pull requests.
- The scheduled hygiene workflow is read-only and requires no PAT or GPG secrets.

## Operational requirements

1. Keep `POLIEDBC_PAT` unavailable to PR-triggered workflows and candidate code.
2. Keep the helper on the protected default branch and review changes to it as security-sensitive.
3. Keep workflow permissions minimal and pin third-party actions to immutable commit SHAs.
4. Do not treat an automated audit comment as an independent security approval.
5. Rotate the PAT if logs, runner artifacts, or prior workflow execution indicate exposure. No credential exposure is asserted by this change.

## Rollback

If either workflow fails, disable the affected workflow through the repository's approved administration process. Do not restore a workflow that checks out PR-controlled code in the same job or runner that receives the reviewer PAT.
