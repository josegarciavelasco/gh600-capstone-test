# Governance review

## Cadence
| Frequency | What to review | Where |
| --- | --- | --- |
| Weekly | failed runs and policy violations | Actions, filter by failure; `gh run list --status failure` |
| Monthly | workflow permissions and secret scope | each workflow's `permissions:`; Settings > Secrets and variables |
| Quarterly | rulesets, CODEOWNERS, environment reviewers, retention | Settings > Rules; .github/CODEOWNERS; Settings > Environments; Settings > Actions > General |

## Drift checklist
- [ ] Required check names in the ruleset still match job names
- [ ] No review requirement was relaxed
- [ ] CODEOWNERS owners exist and the first rule is `*`
- [ ] No workflow gained broader permissions
- [ ] Secrets are scoped to environments, not to the whole repository
- [ ] The rulesets have no bypass actors

## Anti-patterns watchlist
| Anti-pattern | Mitigation in this repository |
| --- | --- |
| Unbounded autonomy | environments with required reviewers, rulesets |
| Excess permissions | least privilege, scoping by environment and job |
| Missing audit trail | upload artifacts, evidence-first workflows |
| Bypass paths | rulesets, restricted push |
| Rubber-stamping | better evidence, CODEOWNERS, small PRs |

## Agent lifecycle
deploy -> monitor -> update -> retire. Owner: josegarciavelasco. Runbook: docs/runbook.md.
