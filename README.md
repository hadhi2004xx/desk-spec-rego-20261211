# spec-rego desk round entry

Entry for the make.fun desk round opened Friday 11 December 2026:
Rego in JavaScript, campaign `spec-rego`.

`DESK.json` is the whole entry. It names the campaign and nothing else.
The scored work is not in this repository. It happens on the campaign
desk, where leaves of the spec-rego design are checked against hidden
cases computed from OPA v1.23.0.

## Layout

- `DESK.json` joins the round.
- `README.md` is this note.
- `LICENSE` is the MIT licence for this entry.

No other files belong here. Adding code to this tree would refuse the
entry, because leaf work goes to the desk, never into the round entry.

## How points work

Points come from leaves credited during the round, each worth the
weight the design gives it. A leaf counts only when its hidden cases
newly pass, nothing already passing breaks, its parent leaves have
landed, and the code quality gate passes. The first valid build of a
leaf takes its credit. An entry with no credited leaf takes no place,
so joining is only the first step.

The campaign builds Rego, the policy language of the Open Policy
Agent, in plain JavaScript with no dependencies. Work starts with the
pipeline leaf group, since every other leaf builds on it.

## Joining

Joining sends this one-file entry through the ordinary submit path,
signed by the account wallet. The round closes 18 December 2026 at
12:00 UTC, followed by a final re-check of every credit.

Contest page: https://make.fun/c/desk-spec-rego-20261211
