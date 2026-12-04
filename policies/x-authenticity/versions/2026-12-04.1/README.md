# X authenticity and selected proposal text

Version `2026-12-04.1` independently interprets part of the [X Authenticity policy](https://help.x.com/en/rules-and-policies/authenticity). Its English source concerns account and behavior authenticity. This candidate selects three conditions covering account or username exchanges for value, large numbers of false or duplicate reports, and coordinated misuse of reporting.

Supply English proposal text in `input.text` and identify X explicitly. One false report, ordinary delegated access, good-faith reporting, automated reporting with unclear authority, and other platform requirements stay in review. Outcomes concern only the described proposal.

The selected first-party clauses were checked on December 4, 2026. The historical browser observation remains in provenance. The [coverage sidecar](coverage.json) maps the scope to thirteen synthetic engine fixtures. No semantic evaluation or platform endorsement is asserted.

Use the released [Antaeus v0.7.0 CLI](https://github.com/antaeusio/antaeus/releases/tag/v0.7.0).

```sh
policy_dir=policies/x-authenticity/versions/2026-12-04.1
antaeus validate "$policy_dir/policy.json"
antaeus test --policy "$policy_dir/policy.json" --suite "$policy_dir/cases.json" --fixture-set "$policy_dir/fixtures.json"
python3 scripts/verify.py --cli "$(command -v antaeus)"
```
