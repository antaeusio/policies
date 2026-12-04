# Facebook spam and selected proposal text

Version `2026-12-04.1` narrows the [Meta Spam standard](https://transparency.meta.com/policies/community-standards/spam/) to explicitly described Facebook proposals. It covers exchanging accounts, pages or groups for value, exchanging platform privileges for value, and requiring engagement before releasing promised content.

Give the proposal in `input.text` and identify Facebook explicitly. An unpaid interest-based handover, optional engagement, a quoted example, a stated exception that needs verification, and a missing platform all go to review. The version defers reciprocal or compensated engagement outside the access gate, unpaid cross-promotion and other Spam clauses.

The public browser observation on December 4, 2026 reproduced the SHA-256 of the rendered policy text recorded on October 22. This candidate has no semantic evaluation or platform endorsement. The [coverage sidecar](coverage.json) maps the selected clauses to twelve synthetic engine fixtures.

Use the released [Antaeus v0.7.0 CLI](https://github.com/antaeusio/antaeus/releases/tag/v0.7.0).

```sh
policy_dir=policies/meta-spam/versions/2026-12-04.1
antaeus validate "$policy_dir/policy.json"
antaeus test --policy "$policy_dir/policy.json" --suite "$policy_dir/cases.json" --fixture-set "$policy_dir/fixtures.json"
python3 scripts/verify.py --cli "$(command -v antaeus)"
```
