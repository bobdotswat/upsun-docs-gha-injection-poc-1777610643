# Reproduction: platformsh-docs `auto-merge-api-doc-updates.yaml` GHA JS injection

Security-research reproduction of the vulnerability in
`platformsh/platformsh-docs` `.github/workflows/auto-merge-api-doc-updates.yaml`
lines 111 and 168 (`const prData = JSON.parse('${{ steps.pr.outputs.result }}');`).

The workflow in this repo (`.github/workflows/auto-merge-poc.yaml`) mirrors the
exact vulnerable pattern. A pull request is then opened from a branch whose
name is a JS-injection payload; the workflow runs and the injected
`require('child_process').execSync(...)` exfiltrates `GITHUB_TOKEN` to a
webhook.site listener.

This repo will be deleted after triage.
PoC v2 commit on fixed payload branch.
