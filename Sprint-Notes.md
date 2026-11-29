# Sprint Notes

A timeline of the project in two-week windows, **reconstructed on 2026-11-28** from the repository's commit, pull-request and issue history. **The team did not run or record formal sprints:** these two-week windows were chosen on 2026-11-28 for this summary, and the notes were not written live. The team's planning record is the board's estimates and planned dates, added on Sep 30 (see [#15](https://github.com/QuinnRana/operation-secure-login/issues/15)). Each item links to the record it comes from. Names are GitHub accounts (`mcgill24` is the Git author name used by matthewgill3035-rgb).

## Sprint 1: Aug 31 – Sep 13
- Repository created (QuinnRana, Aug 31).
- Secure login and an isolated SQL-injection Attack Lab built (commit `d351791`), and the Build–Attack–Defend workflow documented (commit `da12c7c`) (QuinnRana, Sep 1).

## Sprint 2: Sep 14 – Sep 27
- First story created: [#1](https://github.com/QuinnRana/operation-secure-login/issues/1) "Verify the database-backed secure login flow" (Sep 14).
- No commits recorded in this sprint.

## Sprint 3: Sep 28 – Oct 11
- Roadmap [#15](https://github.com/QuinnRana/operation-secure-login/issues/15) and tasks #2–#14 created (Sep 28). Priority, size, story-point estimates and planned dates added to every item (Sep 30).
- Verified local startup guide and second-machine checklist added (QuinnRana, Oct 5).

## Sprint 4: Oct 12 – Oct 25
- Source-backed project wiki and contribution history written (DavidE2525, [PR #17](https://github.com/QuinnRana/operation-secure-login/pull/17), Oct 21).
- Local startup guide merged ([PR #16](https://github.com/QuinnRana/operation-secure-login/pull/16), Oct 21); project documentation moved to this wiki (QuinnRana, Oct 21).
- #3, #4 and #6 closed (Oct 21).

## Sprint 5: Oct 26 – Nov 8
- Project dashboard page added (`public/project-dashboard.html`, matthewgill3035-rgb, Oct 28).
- Project docs moved from the repository to this wiki ([PR #18](https://github.com/QuinnRana/operation-secure-login/pull/18), QuinnRana, Nov 2); capstone commit agent ([PR #19](https://github.com/QuinnRana/operation-secure-login/pull/19)) and lint fixes ([PR #22](https://github.com/QuinnRana/operation-secure-login/pull/22)) (matthewgill3035-rgb, Nov 2–4).
- **Build:** lab database isolated from the secure database (QuinnRana, [#5](https://github.com/QuinnRana/operation-secure-login/issues/5)); input validation, Workers runtime tests and CI ([PR #20](https://github.com/QuinnRana/operation-secure-login/pull/20), [#21](https://github.com/QuinnRana/operation-secure-login/pull/21), Nov 4); lab reset ([PR #25](https://github.com/QuinnRana/operation-secure-login/pull/25), matthewgill3035-rgb); secure login browser evidence ([PR #26](https://github.com/QuinnRana/operation-secure-login/pull/26), matthewgill3035-rgb, Nov 6).
- **Defend:** defended lab with bound parameters and salted hashes ([PR #27](https://github.com/QuinnRana/operation-secure-login/pull/27), matthewgill3035-rgb); its rollback tests and rate limit ([PR #28](https://github.com/QuinnRana/operation-secure-login/pull/28), [#29](https://github.com/QuinnRana/operation-secure-login/pull/29), QuinnRana, Nov 6); secure-login rate limiting and safe logging ([PR #24](https://github.com/QuinnRana/operation-secure-login/pull/24), QuinnRana).
- Rehearsal guide and reproducible rehearsal evidence ([PR #23](https://github.com/QuinnRana/operation-secure-login/pull/23), QuinnRana).

## Sprint 6: Nov 9 – Nov 22
- **Defend:** reduced unknown-account timing difference ([PR #30](https://github.com/QuinnRana/operation-secure-login/pull/30), QuinnRana); server-side sessions, logout and CSRF checks ([PR #33](https://github.com/QuinnRana/operation-secure-login/pull/33), [#34](https://github.com/QuinnRana/operation-secure-login/pull/34), matthewgill3035-rgb, Nov 10); anti-framing security headers ([PR #36](https://github.com/QuinnRana/operation-secure-login/pull/36), matthewgill3035-rgb, Nov 11).
- **Evidence:** before/after test matrix ([PR #31](https://github.com/QuinnRana/operation-secure-login/pull/31), matthewgill3035-rgb, Nov 9); SQL-injection baseline record ([PR #37](https://github.com/QuinnRana/operation-secure-login/pull/37), matthewgill3035-rgb, Nov 11); Windows security-header check script and results (DavidE2525, [PR #38](https://github.com/QuinnRana/operation-secure-login/pull/38), [#39](https://github.com/QuinnRana/operation-secure-login/pull/39)).
- Rehearsal guide updated for the defended lab ([PR #32](https://github.com/QuinnRana/operation-secure-login/pull/32), matthewgill3035-rgb, Nov 9); proposed wiki updates ([PR #35](https://github.com/QuinnRana/operation-secure-login/pull/35), matthewgill3035-rgb, Nov 10), which the Home status update on this wiki builds on.
- `codex/development` integrated into `main` ([PR #40](https://github.com/QuinnRana/operation-secure-login/pull/40), QuinnRana, Nov 15); Attack Lab initialization fix ([PR #41](https://github.com/QuinnRana/operation-secure-login/pull/41), QuinnRana, Nov 18).
- **Report:** contribution table, architecture diagram, Build–Attack–Defend report and rubric-to-evidence map ([PR #42](https://github.com/QuinnRana/operation-secure-login/pull/42), [#43](https://github.com/QuinnRana/operation-secure-login/pull/43), matthewgill3035-rgb, Nov 18).
- Board: #8 moved to Done on Nov 9 and #9 on Nov 11. On Nov 18, #1, #5, #7, #10, #11, #12 and #13 moved to Done, and #2 was closed as not planned and removed from the board.

## Sprint 7: Nov 23 – Dec 6
- Final submission prepared and merged into `main` ([PR #44](https://github.com/QuinnRana/operation-secure-login/pull/44), QuinnRana, Nov 23): the report combined with PR #41's fix, and `main` now requires the GitHub Actions `checks` job.
- Board on Nov 28: 50 of 53 points Done; #14 (final merge and submit) and #15 (roadmap) remain.
- Final presentation: Nov 30 / Dec 2, 10–15 minutes, every member speaks, live demo of the attack and the defense.

## Sprint 8: Dec 7 – Dec 20 (upcoming)
- Submission ([#14](https://github.com/QuinnRana/operation-secure-login/issues/14)). PR #44 notes that the submission destination and required deliverables still need confirmation. The roadmap [#15](https://github.com/QuinnRana/operation-secure-login/issues/15) closes after submission.
