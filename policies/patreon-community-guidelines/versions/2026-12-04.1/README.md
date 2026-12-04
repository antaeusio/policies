# Patreon username targeting candidate

Version `2026-12-04.1` independently interprets part of the Usernames subsection of the [Patreon Community Guidelines](https://www.patreon.com/policy/guidelines). The English public page was observed on December 4, 2026. The date names this candidate version.

Supply an English description in `input.text` that identifies a proposed or used Patreon username. Two checks cover ridicule or degradation of another person in a username and profanity directed at a person or group. Untargeted or self-directed profanity, self-reference, and unclear context go to review. The rest of the Community Guidelines, surrounding post content, identity and enforcement are beyond this scope.

The [coverage sidecar](coverage.json) maps the clauses to ten synthetic cases. The fixture cases supply rule evidence for the engine. This candidate has no semantic evaluation or platform endorsement.

## Offline verification

Use the released [Antaeus v0.7.0 CLI](https://github.com/antaeusio/antaeus/releases/tag/v0.7.0).

```sh
policy_dir=policies/patreon-community-guidelines/versions/2026-12-04.1
antaeus validate "$policy_dir/policy.json"
antaeus test --policy "$policy_dir/policy.json" --suite "$policy_dir/cases.json" --fixture-set "$policy_dir/fixtures.json"
python3 scripts/verify.py --cli "$(command -v antaeus)"
```
