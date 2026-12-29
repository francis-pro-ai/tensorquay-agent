# Helper waits and workspaces: Part A review

[Issue #344](https://github.com/TensorQuay/tensorquay-agent/issues/344) · [Review scope](https://github.com/TensorQuay/tensorquay-agent/issues/344#issuecomment-8150679469)

With four slots and two Desktops, the lead and another task can occupy both Desktops. Two helpers then wait without spending any tokens. The team panel said “Waiting for a slot” and the lead could be told they had started. The lead alone could reach the helpers’ budget cutoff.

Part A reports the scheduler’s wait reason and labels the workspace independently: **Own copy** or **On the lead’s files**. If the budget stops a helper before its first turn, the report includes its last published wait when available. This does not change scheduling, permissions, charging or the lead’s reserve.

## Screenshots

Invented tasks only, from the review fixes tested with 18.6.5. The researcher is working while the writer waits for a free Desktop. Both use their own copies. The queued brief is a separate change.

| View | 390 px | 1280 px |
| --- | --- | --- |
| All helpers | [Panel, 390 px](panel-390.png) | [Panel, 1280 px](panel-1280.png) |
| Helper page | [Helper, 390 px](helper-390.png) | [Helper, 1280 px](helper-1280.png) |

The results and compatibility notes below describe the **original** submission at `5e90fc6c`, before the review fixes shown above. See [PR #346](https://github.com/TensorQuay/tensorquay-agent/pull/346) for the review discussion.

## Before the fix

Upstream `main`: `2cc1ac506e2c138c74721d08910bbb616de7e01c`. Failure excerpts below are from tests added without production changes. All eight reserved IDs have rows in `docs/TEST-PLAN.md` on the fix branch.

| Test | Result before the fix |
| --- | --- |
| GW-I-670 | Two queued helpers: `left: Null` / `right: "desktop_sessions"` |
| GW-I-671 | After one Desktop was released, the remaining helper: `left: Null` / `right: "desktop_sessions"` |
| GW-I-672 | The non-Desktop profile could start, but the helper summary lacked its workspace: `left: Null` / `right: "own_copy"` |
| GW-I-673 | `editor hadn't started its work (the team reached its helpers' share of the budget). It changed nothing.` The report did not say it had waited for a Desktop. |
| GW-U-340 | `left: Null` / `right: "desktop_sessions"` on the serialized helper. The final test imports the new `Wait` type, absent on `main` (`E0432`). Rather than count a build error, a test-only baseline probe used `main`’s `slot_place` and `Helper` serializer with the same reason and position assertions. |
| TOOL-U-190 | `Started helper editor (own copy); its brief is message 3. It reports to you.` No Desktop wait was reported. The compatibility case already passed. |
| WEB-U-840 | Expected `/waiting for a free desktop/i`; received `editorWaiting for a slotOpen` or `editorWaiting for its turn on the lead's filesOpen`. Sandbox and personal-limit cases also incorrectly said slot. |
| WEB-U-841 | Panel: expected `/own copy/i`, received `ResearcherWorking…North: 4.1 M, from q3-north.pdf page 2Open`. Page: `Unable to find an element with the text: /own copy/i` and `/on the lead's files/i`. The absent-mode case already passed. |

`cargo test --locked --offline -p tqa-gateway --test desktop_admission gw_i_67 -- --ignored --test-threads=2` exited 101 (4 failed). `cargo test --locked --offline -p tqa-gateway --lib gw_u_340` exited 101 on the baseline probe (1 failed). `team_watched` had 1 failure. Vitest on `AllHelpers`, `team-page` and `team-turn` had 7 failures and 53 passes.

## After the fix

Head: `5e90fc6c362e9cc9e0c03fcf1f3ccf955fccec59`. The clean merge with `2cc1ac50` produces tree `863523b4`, identical to the locally tested integration tree. The following checks exited 0:

| Check | Result |
| --- | --- |
| `cargo test --offline --locked -p tqa-gateway --test desktop_admission --test conversation_team --test agent_teams_start -- --ignored --test-threads=2` | 24 passed, including GW-I-670–673. PostgreSQL and gateway fixture with simulated runtimes. |
| `cargo nextest run --locked --offline -p tqa-gateway --lib --retries 0 -j 3 --no-fail-fast` | 835 passed including GW-U-199 and GW-U-340; 55 skipped. An earlier single-process run saw a disk-full marker in GW-U-306. The process-isolated run passed without retries. |
| `cargo test --offline --locked -p tqa-gateway --test openapi` | 1 passed |
| `cargo test --offline --locked -p tqa-tools --test team_tools --test team_watched` | 21 passed, including both TOOL-U-190 cases |
| `vitest run src/teams src/transcript/slot-cancel.test.tsx src/conversations/ConversationControls.test.tsx` | 266 passed, including WEB-U-840/841 |
| Playwright `e2e/teams.spec.ts` on the integration tree, test front and local Chromium | 14 passed, including the 390 px and 1280 px checks |

TypeScript, generated protocol and catalogue checks, API parity, changed-file formatting, guard audit and secret scan passed. Earlier focused PostgreSQL runs also passed GW-I-196, GW-I-224, GW-I-303, GW-I-304 and GW-I-305.

## API compatibility

Team helpers gain an optional `reason` alongside `position`. The helper transcript also exposes optional `position` and `reason`. A Desktop wait has `reason: "desktop_sessions"` and `position: null`. The helper’s conversation summary can include `team.workspace` (`own_copy` or `my_files`) for its owner. The team schema now tolerates an absent workspace; current servers still supply it.

An older page ignores additive response fields. With an older server or an unknown reason, the new page and tools keep the previous wording and numbering. An absent workspace gets no label. The OpenAPI document, generated web schema, types and validators are in the same commit as the API change.

## Outstanding checks and follow-up

- G-05: `cargo deny check` exited 1 here and on clean `2cc1ac50` for `zbus` 6.0.0, [RUSTSEC-2026-0724](https://rustsec.org/advisories/RUSTSEC-2026-0724). No changes to `Cargo.toml`, `Cargo.lock` or `deny.toml`. Refresh from `main` and rerun when the separate dependency update lands.
- Docker real-stack `agents` and `desktop` suites **not run locally**. The maintainers will run both before merge. Full workspace coverage and the full web suite were not verified locally.
- Risk tier: high under REVIEW.md §2 because the workspace query updates `.sqlx` metadata. No migration.
- Part B will cover Desktop occupancy, whether the lead holds a Desktop, permitted alternative profiles (TOOL-U-190) and the readable queued brief (WEB-U-840).
