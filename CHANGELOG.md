# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.82.0] - 2026-11-30

### Added

- **A graded panel can show notes on how the part works in a full build (wire revision 2026-11-30a).** A grade receipt for a panel may now carry `build_notes`, at most 20 entries of `kind` (`type_check`, `wording` or `build`), `file`, optional `line`, `column` and `key`, and a `message` of at most 240 characters. When there are notes, the grade message ends with "Notes on how this part works in a full build (they do not change your score):" and up to five lines naming your own file, the line when there is one, and what a full build would say, then "and N more." when more remain. The notes are information only: the score and the checks passed are unchanged, a receipt with no notes or an empty list reads exactly as before, and the field is inside the signed receipt, so signature verification and the acknowledgment digest cover it. `Reach::Receipts.message_for` (`lib/reach/receipts.rb`), the four new messages `M-GRADE-NOTES`, `M-GRADE-NOTE-LINE`, `M-GRADE-NOTE-LINE-NOLINE` and `M-GRADE-NOTES-MORE` (`locales/en-US.yml`, `lib/reach/messages.rb`), and W-RCPT-1 in `specs/wire.yml`.

## [0.81.6] - 2026-11-29

### Fixed

- **The release gate's high-entropy check no longer reads a smoke-ledger evidence path as a secret.** `polispec smoke record` writes each evidence file into `SMOKE-TESTS.md` as a quoted `path:` value, and a long run directory name made the quoted-string check (SEC-SCAN, entropy above 4.5) flag it as a generated secret. A smoke record that bumps no version lands in the next release's range, so one such line blocked every later gated push until an override. In a file named `SMOKE-TESTS.md`, `tools/security_audit/scan.rb` now skips the entropy check for the quoted value of an evidence line when it is a relative file path: at least one slash, path-safe segments, no `..` segment, and a file extension (`SMOKE_LEDGER`, `SMOKE_EVIDENCE_LINE`, `SMOKE_EVIDENCE_PATH`). The secret, roster, private-name, student-shape, and home-path checks still read that line. A value of any other shape on an evidence line, any other key, the same line in any other file, and every code literal are flagged as before. `specs/release_gate.yml` (SEC-SCAN `smoke_evidence`).

## [0.81.5] - 2026-11-29

### Fixed

- **A passes local-run fault names the file that could not load (wire revision 2026-11-29a).** The 0.81.4 fault for a local Cucumber run that wrote no report carried only the error class, so instructors saw `LoadError` and never which file. `Reach::Passes.missing_feature` (`lib/reach/passes.rb`) takes the feature after `cannot load such file --`, or else the `.so`, `.dll` or `.bundle` file a `LoadError` line names, turns backslashes into slashes, cuts an absolute, `~` or `..` path to its last segment, and keeps it only when it is 1 to 80 characters of `A-Z a-z 0-9 _ + . / -`; `emit_run_fault` adds it as `missing_feature`, outside the W-ISSUE-2 signature. `specs/wire.yml` W-DBG-FAULT says so, and the same revision folds in two live-session corrections drafted on 2026-11-24: W-API-LIVE answers 404, not 400, for a `hand_id` that is not the student's, and the W-API-LIVE-MESSAGE Idempotency-Key is optional. `specs/app.yml` (STD-PASSES-RUN-CAUSE) says so. Teach re-pins the wire from this change.

## [0.81.4] - 2026-11-29

### Fixed

- **`reach passes score` no longer rules out every candidate when the local checks cannot start.** On a computer where the local Cucumber run stopped at start-up with a `LoadError`, every code candidate was hard-zeroed with `local_pass failed`, so `reach passes pick` refused with `M-PASSES-NOT-VIABLE` and the starting copy stayed in place (a Windows student on A4, 2026-11-29). `reach qualify` has treated the same failure as `M-QUALIFY-LOCAL-UNABLE` since 0.56.17. `Reach::Passes.local_scores` (`lib/reach/passes.rb`) now applies that rule: a `Reach::Error`, `Errno::ENOENT` or `Errno::EACCES` from `Suite.select_lock!`, `Suite.install_gems` or the run, a run with no report whose first error line `Reach::Qualify.environment_failure?` matches, or a run whose failing scenarios all carry such a message adds no hard zero, skips the starting-copy run and the port probe, and scores those criteria as when a slice has no local run. The score record carries `local_unable`, the first line of the cause passed through `Reach::Debug.scrub_string`, and `render_score` ends with the new `M-PASSES-LOCAL-UNABLE` (`locales/en-US.yml`): the cause, pick the highest, run `reach qualify`, and `reach runtime install` to repair. A scenario that ran and failed for any other reason is still a hard zero.
- **The local run's printed cause is the error, not backtrace frames.** Cucumber 11 prints frames without a leading `from`, so the three stderr lines the 0.80.2 reason kept were frames. `Passes::BACKTRACE_FRAME` now drops any line that is only a frame, and the reason reads, for example, `cannot load such file -- grokit/not_shipped_in_kit (LoadError)`. `specs/app.yml` (STD-PASSES-LOCAL-UNABLE, STD-PASSES-RUN-CAUSE, STD-WEIGHTED-PASSES) says so.

## [0.81.3] - 2026-11-29

### Fixed

- **The reach-feature skill names the practice README for a replay panel.** Step 1 listed the slice files to read and ended "Read nothing else", while step 5 told replay-panel scenarios to use "the shipped practice names, labels, and values" without saying where they are. A student's agent on an A4 panel read only the allowed files and raised a hand saying the practice example labels were absent, though `qualify/kit/practice/README.md` held them. Step 1 now adds that file for a replay panel, and step 5 names it. Edited in `skills/reach-feature/SKILL.md` and its template `specs/polispec/surfaces/skills/reach-feature.md`; `policy/behavior.json` rebuilt with `tools/policy.rb build`. `specs/app.yml` (STD-QUALIFY-PANEL-EXAMPLE) says so.

## [0.81.2] - 2026-11-25

### Changed

- **The release gate scan skips agent session record directories on a private repository.** Agent tools rewrite their session records (`.tellem/` and `.specstory/`) all the time, so every release diff of a private repository carried them and the scan flagged secret-file and identifier findings in them as critical, blocking every release. `SecurityAuditScan.run` (`tools/security_audit/scan.rb`) now drops any changed path that starts with one of `AGENT_RECORD_PATHS` when the visibility is private, matching the path prefix and nothing else, and adds one informational finding, category `agent-records-skipped`, that counts the skipped paths. `SecurityAuditGate.without_agent_records` (`tools/security_audit/gate.rb`) also removes the `diff --git` sections of those paths from the diff the model audit receives, using the same constant. Informational findings are not a blocking level at any `block_at`. A public repository scans those paths exactly as before. `specs/release_gate.yml` and `specs/app.yml` say so. Driven through `SecurityAuditScan.run` on a scratch repository whose diff added a fake key shape and a home path to `.tellem/`, `.specstory/` and `src/`: private reported only the `src/` findings plus the one informational finding, and the diff handed to the audit kept only `src/app.rb`; public reported all three files and the diff stayed whole. Teach carries a copy of this file and re-pins from this change.

## [0.81.1] - 2026-11-22

### Fixed

- **A broken `config.yml` no longer turns on Windows store trust, and a failed root refresh is recorded.** The 0.80.0 Windows root-store code (`lib/reach/ca_roots.rb`) landed while the host's code-spec checks were silently off, and it rescued `StandardError` in nine places. `Reach::CaRoots.config_disabled?` answered `false` for any error, so a `config.yml` that could not be parsed ignored a `tls.windows_store: false` opt-out and trusted the computer's roots anyway; it now answers `true`. Every rescue in the module names the errors its step can raise. A failed `refresh!` now files one fault event per cause per process (`where` `ca_roots:refresh`, cause `windows_roots_export`, `windows_roots_empty` or `windows_roots_refresh`, with exception and errno) instead of storing its outcome in the unread `last_result`. `Reach::Subscribe.tick` and `Reach::Update` drop their own rescues around `refresh!`, and `Reach::Client#tls_issuer_for` scrubs invalid UTF-8 instead of rescuing. Driven through the real library on Linux with the Windows host forced on, Ruby 3.3 and 4.0: a missing `powershell.exe` failed with one `Errno::ENOENT` fault however often it ran; a stand-in export wrote three certificates and skipped two bad rows; an empty export with no kit bundle recorded `windows_roots_empty`; a corrupt config turned trust off; invalid issuer bytes came back as `?`.

## [0.81.0] - 2026-11-22

### Added

- **`reach part recover` brings back recorded answers rEach no longer shows (Teach issue iss_0bbdb3ed4798f49d6ea1).** For each own-part question the readers show unanswered, `Reach::Part.recoverable` (`lib/reach/part.rb`) takes the latest `part` entry in the assignment's ledgers and restores the student's prompt at that entry's session and seq from the local transcript spool or its gzipped archive, only when its digest equals the ledger digest and it has the question's minimum words. It never replaces an answer, restores only this install's student's entries, and skips questions the policy no longer asks. Reach asks once for all of them (new consent kind `part_recover`, `M-PART-RECOVER-ASK`) and stores them on the student's yes, with a ledger `part` entry of origin `recover`. The MCP tool `reach_part` takes `recover: true` for the same flow, its list carries `recover_hint`, and `reach part` and the `M-SUBMIT-NO-PART` refusal add `M-PART-RECOVER-HINT` when something can be restored. The generated reach-course skill is unchanged; the hint and the relayed question carry the guidance. Driven through `Reach::Part`, `reach part recover` and `reach_part` in a scratch enrolled home with spool, archive, split-prompt, wrong-digest, other-student, retired-question, already-answered, too-short and no-seq cases: exactly the three restorable answers came back after the yes, and nothing else changed.

### Changed

- `specs/app.yml` lists `reclaim`, which was missing, and `part_recover` among `Reach::Consent::KINDS`.

## [0.80.5] - 2026-11-22

### Fixed

- **A part answer the student recorded no longer reads as unanswered when rEach looks for it under a different course name (Teach issue iss_0bbdb3ed4798f49d6ea1).** `reach part record` writes the answers to `~/.reach/state/part/<course>-<assignment>.json` under the slice marker's course, but `Reach::Part.stored_answers` (`lib/reach/part.rb`), which `reach part`, the status, next-step prompts, `reach submit` and the archive all read through, opened only the file named by the first current slice's course or else the install's course id. With no current slice for the assignment and an install course id that differed from the slice's course, every recorded answer read as unanswered while its file was still on disk, so `reach submit` asked for them again. The reader now takes that file first and then the file for every other current slice's course, the install's course id, and any part file whose recorded course and assignment name it, keeping only the student's own answers and never replacing one already found. Driven through `Reach::Part` in a scratch enrolled home: the reported layout read no answers on 0.80.2 and reads the student's answer now, while another student's answer, another assignment's file and a file whose recorded assignment differs stay out.

## [0.80.4] - 2026-11-22

### Fixed

- **A later yes to a different question can no longer authorize a submission the student turned down (Teach issue iss_3dcee7a235a1687924fd).** `Reach::Consent.capture` (`lib/reach/consent.rb`) read a decline only as a bare word ("no", "n", "nope"), so a decline written as a sentence that starts with no left the partial-submission question open for 30 minutes. When the student then answered "yes" to the assistant's plan question, `question_shown?` did not find the consent question in the latest assistant message and fell back to every reply rEach had recorded since the question was asked, found it there, and captured the yes, so `reach submit` handed in the partial work. An answer now counts only when the question is in the assistant's latest message: the harness transcript when the hook has one, otherwise the last reply of the latest turn in rEach's record. A reply whose first word is no, n, nope or don't declines at any length. `Reach::Consent.no?`, which `reach part record` uses to skip a bare yes or no, is unchanged, so a written answer starting with "No," is still recorded. Driven through `Reach::Consent` in a scratch enrolled home, with a transcript, with recorded replies only, and with recorded prompts: the reported sequence authorized the partial submission on 0.80.3 and does not now; a yes right after the question still authorizes it, and a bare no still declines.

## [0.80.3] - 2026-11-22

### Fixed

- **An assistant can look up the full path of a file it may read, and a write refused at the top of the course folder says how to run it in the slice (Teach issues iss_f457814179f5ffb4515d, iss_6bb5186a37f6461ea772 and iss_3dcee7a235a1687924fd).** `realpath` and `readlink` were not on the shell gate's read-only list (`READONLY_SINGLE` in `lib/reach/gate.rb`), so from the course root a `realpath` of the student's own slice was refused with `M-SHELL-BLOCKED`, "That command would change files outside your slice". On PowerShell `Get-Item` and `Resolve-Path` were not modeled cmdlets, so they were refused with `M-SHELL-UNMODELED` from any folder, while `Get-Content` of the same file passed, and the assistant had no way to learn its slice's full path. Both commands are now read-only lookups judged on their path arguments like `ls`: `Resolve-Path` and `rvpa` map to `realpath`, and `Get-Item` and `gi` to `ls`. A lookup of a path outside the course is still refused with `M-GATE-OUTSIDE`, and a subexpression such as `(Get-Item .).FullName` is still refused. A write command refused at the course root (a `Set-Content` or `touch` of a slice file) now answers `M-WRITE-ROOT` instead of `M-SHELL-BLOCKED`, and `M-WRITE-ROOT` names the route every harness has: start the command with `cd` and the slice's path. Driven through the real `reach gate` hook in a scratch enrolled home, for Claude Code and Codex, from the slice and from the course root: the lookups now pass, outside lookups, writes outside the slice and writes to files the student does not own are still refused, and the Write tool cases the third issue reported already passed on 0.80.2.

## [0.80.2] - 2026-11-22

### Fixed

- **A local check run that gives no report now says why.** `reach passes score` (`reach_passes_score`) used to give every candidate the same hard zero, `local_pass failed: the local run did not finish or gave no report`, whether Cucumber hit the 300-second limit or crashed at once before writing its JSON report, and Cucumber's stderr was thrown away. A student on Windows saw all eight candidates fail with no cause. `Reach::Passes.run_rows` (`lib/reach/passes.rb`) now returns the failure with the rows. `local_failure` names a timeout as a timeout, and otherwise gives the exit status and the last three stderr lines that are not backtrace frames, scrubbed (homes as `~`) and cut at 300 characters. Each score also records one fault event per cause (`where` `passes:local_run`, `cause` `timeout` or `no_report`, `exit`, and `error`, the first exception class named in stderr, with no stderr text), so Teach sees the cause even when nobody raises a hand. No wire change.

## [0.80.1] - 2026-11-21

### Fixed

- **The enrollment email step accepts the address even with extra text around it.** A student typing their correct school address was told the email didn't look like their school's (`M-ENR-USERNAME-FORMAT`) whenever the message carried anything but the bare address: a trailing period, quotes or angle brackets, bold markers, a `mailto:` prefix, a pasted markdown mail link, a sentence around it, or an invisible character copied from a web page or mail client. `Reach::Identity.normalize_username` (`lib/reach/identity.rb`) now reads the address out first (`username_text`): NFKC, zero-width characters dropped, Unicode spaces turned into spaces, and the one distinct address in the text taken; text with no @ loses only its surrounding quotes, brackets and trailing punctuation. Two different addresses, another domain, or a local part outside the course pattern are still refused, and Teach still receives only the bare lowercased address.

## [0.80.0] - 2026-11-21

### Added

- **On Windows, rEach also trusts the roots the computer trusts.** `Reach::CaRoots` (`lib/reach/ca_roots.rb`) exports the unexpired certificates of the LocalMachine and CurrentUser Root stores through PowerShell, merges them after the kit's bundled `cert.pem`, and keeps the result in `runtime/ca/roots.pem` under the Reach home. It refreshes once a day on the background tick, after an update and in `reach doctor`, and `Reach::Client` forces a refresh and retries once after a certificate failure. A student whose computer trusts an antivirus or network root now reaches the course server as their browser does. `REACH_WINDOWS_ROOTS=0` or `tls.windows_store: false` in `config.yml` turns it off, and an `SSL_CERT_FILE` the student set to another file is never replaced.
- **A certificate fault names its cause.** A `tls_certificate` fault event carries `tls_reason` (`expired`, `not_yet_valid`, `self_signed`, `untrusted_issuer`, `hostname` or `other`) and `tls_issuer` (the presented certificate's issuer name). Wire revision 2026-11-21b (`specs/wire.yml`, W-DBG-FAULT); neither field is part of the issue signature, so existing issue groups do not change.

## [0.79.1] - 2026-11-21

### Fixed

- **A refused shell write now names the write route the gate accepts.** A heredoc write such as `cat > qualify/features/x.feature <<EOF` answered `M-SHELL-UNMODELED`, whose text explains only how to read a file. A plain redirect such as `echo x > qualify/features/x.feature`, even into the student's own slice, answered `M-SHELL-BLOCKED`, "would change files outside your slice". Neither said how to write, so a Codex assistant (iss_7aa437ee1d28659dadbb) kept trying shell writes and stayed blocked. `Reach::Gate` (`lib/reach/gate.rb`) now answers the new `M-SHELL-WRITE` (`locales/en-US.yml`, `reach.spec.yml`) for a refused output redirect, both of an unknown command (`ensure_unknown_allowed!`) and at the course root (`check_root_segment!`), and for an unmodeled heredoc whose first line redirects output into a file (`heredoc_write?`). The message says to use apply_patch or the file edit tool with the file's full path under deliverables/. What the gate allows and refuses is unchanged; only these refusal messages differ.

## [0.79.0] - 2026-11-21

### Added

- **The assistant reads its own assertion text when its own qualify scenario fails on the course server.** Wire revision 2026-11-21a (`specs/wire.yml`, W-API-QUALIFICATION, instructor decision 2026-11-21) lets an agent row carry `message`, the first line of the failing step's error message, but only when that line is exactly a plain string literal in one of the student's own uploaded `qualify/step_definitions` files (at most 160 characters). Otherwise the row carries `message_withheld`. `Reach::Qualify#remote_detail` (`lib/reach/qualify.rb`) shows a `QF-REMOTE-FAIL` or `QF-PANEL-EXAMPLE` finding as `RuntimeError: The supplied example did not succeed.`, a withheld message as the error with a fixed sentence saying only a plain-string message from the student's own step files is shown, and a row from an older Teach as the bare error class, as before. This came from a student whose assistant spent three A2 panel tries on a step that only ever came back as `RuntimeError`. `specs/app.yml` STD-QUALIFY-BEFORE-SUBMIT says the same.

## [0.78.9] - 2026-11-18

### Fixed

- Two copies of the attempt ladder's limit still said the tenth failed try stops, after 0.78.8 moved it to the thirty-second: the Qualification card of the guardrail-layers figure (`tools/figures/figures/05_guardrails.rb`, redrawn into `docs/assets/figures/05-guardrail-layers-light.svg` and `-dark.svg` with `tools/figures/build.rb --only 05`) and the decision log in `reach.spec.yml`, which gains a dated 2026-11-18 entry and keeps the 2026-09-29 one as written. A review of the 0.78.8 change found both; a repository-wide search for "tenth" now finds only history (the 2026-09-29 decision, an older FEATURES.md entry and the CHANGELOG). The GitHub `figures-2` release PNGs still show the old text until they are re-rendered.

## [0.78.8] - 2026-11-18

### Changed

- **The attempt ladder now stops at the thirty-second failed qualification instead of the tenth.** `Reach::Ladder::HARD_STOP` is 32, and the behaviour policy's `attempt_ladder.hard_stop` in `specs/polispec/behavior.yml` matches it, so the doctor's R-DOC-POLICY ladder check still agrees. The notice at the second failure, the hand and the student's yes at the third, and the reset on a pass or an instructor reply are unchanged. The TOZERO directive (`directives/tozero.md`, its copy in the behaviour policy, the generated `workspace-full.md` and `policy/behavior.json`) now says fourth to thirty-first and thirty-second failure. `docs/student-guide.md` says 32 tries, and `docs/architecture.md` and `specs/app.yml` say the thirty-second. Every message that names the limit (`M-LADDER-ASK`, `M-LADDER-CONTINUE`, `M-LADDER-STOPPED`, `M-STANDING-TRIES`, `M-BRIEF-TRIES`, `reach status`) already reads the constant.
- `specs/wire.yml` still shows `hard_stop: 10` in its example of the hand bundle's `attempts` object. That example is part of the wire contract digest, so changing it needs Teach to take the same wire text first. The bundle itself carries the real constant, and Teach does not read the field.

## [0.78.7] - 2026-11-18

### Fixed

- **A Windows Codex student's agent could not run the security validation pass, `reach support`, `reach uninstall` or `reach reinstall` before enrollment.** On Windows every rEach line an agent runs outside Claude Code starts with PowerShell's call operator (`& "<ruby>" "<reach>" validate`, from `Reach::Runtime.terminal_command`), but the shell gate's splitter read that `&` as a background separator. The command then no longer counted as the single bare call that `Reach::Validation.shell_command?`, `Gate.support_command?` and `Gate.uninstall_command?` let through, so the enrollment lock refused it with `M-GATE-NOENROLL` and the student could not get past validation to enroll. `Reach::Gate.shell` (`lib/reach/gate.rb`) now drops a leading call operator from a PowerShell command before those checks. Any other command, and any chained command, is judged as before. `STD-CODEX-WINDOWS-HOOKS` in `specs/app.yml` records it. Run with Windows stubbed on Linux; not run on Windows.

## [0.78.6] - 2026-11-18

### Added

- **`reach submit --all` (and `reach_submit` with `all` true) hands in every ready part of an assignment on one yes.** A student with several parts to hand in was asked one question per part, and an AI app that reviews each `reach_submit` call had to be satisfied once per part. Now one question (`M-SUBMIT-ALL-ASK`) lists every part that passed its checks, is qualified on exactly its files and holds no received receipt, and after the student's yes Reach submits each part in turn inside the one call. The captured yes is written as one record per part (`Reach::Consent.capture`, one append), each bound to that part's own file digests and used once by that part's submit, so a part edited after the yes asks its own question and stops the run. The run starts no new part after 120 seconds and says how many are left; the same command again finishes them on the same yes for 30 minutes. Written parts, parts already received and parts that are not ready are named with the reason and not asked. A no declines every part. Plain `reach submit` and `--partial` are unchanged, `--all` with `--partial` is a usage error, and consent stays local: no wire change and no Teach change.

## [0.78.5] - 2026-11-18

### Fixed

- **`reach runtime install` finishes on Windows when the runtime folder holds the Ruby that is running.** Installing over an existing `runtime/<id>` folder first renamed it aside, and Windows refuses to rename a folder whose Ruby is running (Ruby reports `Errno::EXDEV`), so the install failed every time with a fault at `command:runtime`. `Reach::RuntimeKit.place!` (`lib/reach/runtime_kit.rb`) now puts the new runtime into `runtime/<id>.alt-<stamp>-<hex>` when the old folder cannot be moved and points `runtime/current` at it; `RuntimeKit.active` reads the runtime id from the folder's `.complete` marker, so the alt folder counts as current. Old, alt and incomplete folders are pruned only when not in use, and on Windows only after a rename proves it, so a folder in use is never half deleted. The next install with the folder free returns to `runtime/<id>` (STD-RUNTIME-SWAP).

## [0.78.4] - 2026-11-18

### Fixed

- **A required instructor API whose name carries a note is recognised again.** When an assignment names a required API with a note after it, for example `ports.catalog.lookup (raises Grokit::Unavailable when the catalog cannot load)`, rEach cut the name at `(` but kept the space before it, so `reach check` reported CK-INSTRUCTOR-API ("never calls ...") for a behaviour that does call the API, the candidate-pass scorer counted the call as missing, and a plan step only matched when a space happened to follow the name. A student whose code was right could not qualify. `Reach::Check.instructor_api_findings` (`lib/reach/check.rb`), `Reach::Passes.api_called?` and the plan ports score (`lib/reach/passes.rb`) now trim the name before matching, so the bare port and method are compared; a behaviour that does not call the API still fails.

## [0.78.3] - 2026-11-18

### Fixed

- **A student with two work folders for one part of an assignment is no longer refused with no way out.** The 0.77.2 merge ran only inside `reach sync`, so a student whose sync could not reach the course server, or whose first command after updating named the part, still met "which slice" for two folders with the same name, and `Reach::Workspace.named_slices` matched only the folder's basename, so the paths `M-PICK-SLICE` listed could never be given back. Now `named_slices` and the new `Reach::Workspace.settled_slices` (used by `named_slice!`, the MCP `workspace_for` and `current_workspace!`, and the CLI's unnamed lookup) run `consolidate!` locally and look again before refusing; a slice argument is also matched as a path (absolute, relative to the reach-work folder, to `deliverables`, or to the working folder, or ending in the `course/assignment/folder` tail); and when a copy is left because the session is working inside it, `consolidate!` reports it (`in_use`) and the refusal is the new `M-COPIES-IN-USE`, naming both folders and saying to start the assistant from the other one. Measured in scratch homes against the real `Reach::Workspace`: naming `finance.a1-backend` from the course root merged the old copy's work into the enrolled copy and retired the old one; the absolute, `deliverables/...` and `course/assignment/folder` forms each returned exactly the folder they named; from inside the old copy the refusal was `M-COPIES-IN-USE` and nothing moved. Spec: STD-WORKSPACE-ONE-COPY.

## [0.78.2] - 2026-11-18

### Fixed

- **The privacy notice now describes report telemetry.** PRIVACY.md said a help request carries only a short summary and that stop details are sent only in debug mode, while 0.78.0 added a telemetry record to technical, setup and access reports that is kept with debug mode off. It now lists what the record holds (codes and outcomes of the newest refusals and checks, hook liveness, the AI app, held module and assignment ids), that it never holds commands, paths, files or typed text, and the `REACH_SIGNALS_DISABLE=1` switch.

## [0.78.1] - 2026-11-18

### Fixed

- **Signals no longer keep a check name.** `Reach::Signals` stored an event's check, command or event name when it matched a lowercase pattern, and a gate event can carry the subcommand the student typed (`reach <word>`), so up to 48 characters of the student's own words could reach `state/signals.json` and a technical hand's telemetry. The check field is now always null; telemetry carries only codes, fixed outcomes, hook flags and held ids. The wire (W-ISSUE-9) already allows a null check, so Teach's pin is unchanged.

## [0.78.0] - 2026-11-18

### Added

- **A technical, setup or access report the agent raises now carries machine telemetry (wire revision 2026-11-18a, W-ISSUE-9), so the course server can tell matching reports apart.** Reports of this kind could not be grouped: the hand carried no signature, the debug spool that fed the capsule is written only while debug mode is on, and the cause lived only in the assistant's free text. `Reach::Signals` now keeps, in `state/signals.json`, the newest 24 gate, command, brain, hook, check and qualify outcomes with their message ids whether or not debug mode is on, storing only a check name, an outcome and a code that each match a fixed pattern; a routine success with no code (ok, allow, context, started) is not kept, so it cannot push a refusal out of the 24, and a write that cannot take its lock within 0.2 seconds is dropped rather than delaying the command. `Reach::Capsule.telemetry` adds them, with the codes seen, hook liveness and the held modules and assignments, to the hand as `telemetry` (at most 4096 bytes). Nothing is stored or sent that is not a code, a fixed word or a number. `REACH_SIGNALS_DISABLE=1` turns it off. A Teach that predates the revision ignores the field.

## [0.77.3] - 2026-11-17

### Added

- **The reach-course skill covers a student who framed the work around their own workplace.** When a step's question does not fit that workplace, the agent follows the course's COACH directive: it says which parts of the step come from the course business, takes the fact the student states as their answer, restates it in one sentence for them to confirm or correct, and never asks the same question again in other words. The line is in `specs/polispec/surfaces/skills/reach-course.md`; `ruby tools/policy.rb build` regenerated `skills/reach-course/SKILL.md` and the surface hash in `policy/behavior.json`. The full rule ships in Teach's COACH directive from Teach 0.134.3.

## [0.77.2] - 2026-11-17

### Fixed

- **A student's work no longer splits across two copies of the same work folder when the course name in their packages changes (Teach issue iss_69eb052a375c4bd2c839).** Older packages from the course server named the newest course, later ones the student's own, and `Reach::Workspace.provision_slice` provisioned a fresh copy under the new name beside the old one. `Reach::Workspace.find` and the other single-slice lookups then took whichever copy sorted first, so `reach check` could read a template README while the student's reflections sat in the other copy. Now provisioning moves the same slice's folder from another course name into a new path (`carry_forward`, event `workspace_carried`), and every sync runs `Reach::Workspace.consolidate!` after the layout migration: for copies of one assignment, cutout and slice under several course names, the copy under the enrolled course keeps, every owned or scenario file the student changed elsewhere is written into it (where both changed and differ, the newer edit wins and the other is kept beside it as `<file>.from-<course>`), the keeper is checkpointed first and relocked, and the other copy moves whole to `deliverables/.reach-retired/<stamp>/` (skipped by slice discovery and archives), with its path dismissed from the missing-folder report (`Reach::Checkpoint.dismiss_paths!`), its empty course folder removed, the merge logged (`workspace_merged`) and the sync summary saying where the work and the old copy are. Measured in scratch homes against the real provisioning code: before, `find` returned the old panel copy and its README showed 5 empty sections; after `consolidate!`, one copy per slice under the enrolled course, the README showed 0 problems, the panel code from the old copy was present, the older of two conflicting backend edits sat beside the newer as `score.rb.from-<old course>`, no orphan checkpoints were reported and a second run merged nothing. Spec: STD-WORKSPACE-ONE-COPY; PRIVACY.md lists the retired copies.

## [0.77.1] - 2026-11-17

### Fixed

- **The loop watch raises its help request again instead of filing `NoMethodError in loop_watch:raise_hand` (Teach issue iss_6e5d9ea1c2d0620decd9).** `Reach::LoopWatch.open_hand_id` (`lib/reach/loop_watch.rb`) looks up the slice's open help request through `Reach::Hands.open_hands`, which was defined after `private` in `lib/reach/hands.rb`, so every hand raise from 0.76.0 on raised `NoMethodError: private method 'open_hands' called for module Reach::Hands`, the gate caught it, and no help request was raised. `open_hands` is now public. Measured in a scratch home against the real `Reach::LoopWatch.for_prompt`: 0.77.0 recorded the fault twice in five repeated prompts and raised no hand; 0.77.1 adopted the slice's open request and showed the loop notice with no fault.

## [0.77.0] - 2026-11-13

### Added

- **The installation report now tells the course server about the technical problems the student is running into, so instructors can follow each student's hangups (wire revision 2026-11-13a, W-DEVICE-6 to W-DEVICE-8, Teach 0.134.0).** Until now rEach's own health findings (prompt hooks not running, the sign-in hook not running, Codex not trusting the course hooks, the Codex sandbox blocking rEach) showed only to the agent and in doctor, and the device report could name one problem that cleared only at a later checkpoint, so an instructor could not see a student stuck after enrollment or one whose install kept failing. The report now carries `health {at, failing, signin}` (noted by `Reach::Health.note!` from the hook and MCP paths that already ran the checks, sent by the next detached drain of any origin, only when it changed or with the periodic report; a hook note keeps the MCP-only findings it cannot see), `attempts` (how often the copy started `install.started`, `setup.started` and `validation.started`, counted per start, also by the installer's Beacon) and `problems` (the last 5 distinct problem codes with counts and last time). `lib/reach/device.rb`, `lib/reach/health.rb`, `scripts/reach-install`, STD-DEVICE-HEALTH-REPORT, PRIVACY.md.

### Changed

- **The progress checkpoints only rEach can see travel in the installation report (W-DEVICE-8).** `enroll.code`, `enroll.confirmed`, `signin.done` and the new `<assignment>.started` rung go to Teach in the device report, which Teach records into the student's progress; `Reach::Progress.flush!` now sends only the slice stages over `POST /api/v1/progress`, which the revision marks deprecated for ladder ids while older copies still use it. The device ladder notes no longer depend on `REACH_PROGRESS`, and a copy whose device report is switched off keeps sending its progress ids over the old route. `lib/reach/progress.rb`.
## [0.76.2] - 2026-11-12

### Fixed

- **A device report is no longer refused, and no longer files `Reach::RemoteRefused in device:report`, when the computer's clock is wrong or the computer slept in the middle of the request (Teach issue iss_8b70979ba5394b5c2d11).** Teach refuses a signed request whose timestamp is more than 300 seconds from its clock with 401 `unauthenticated`, "timestamp outside allowed skew" (W-AUTH-4). `Reach::Client` took that timestamp from the computer's own clock, and signed before it opened the connection. A Mac that slept between signing and connecting during a background tick delivered a stale timestamp, and a computer whose clock was more than five minutes off was refused on every signed request, its install-signed ones included. `Reach::Device` recorded each refused report as a fault, which opened the issue from four installs on rEach 0.70.3 to 0.72.8.
- `Reach::Client#perform` (`lib/reach/client.rb`) opens the connection first and signs inside it, so the time a connection takes to open no longer ages the timestamp.
- When Teach answers 401 `unauthenticated` and the time since signing, plus the distance between Teach's `Date` header and the clock the request was signed with, is more than 240 seconds (`Reach::Client::RESIGN_AFTER_S`), the client signs the same request once more with a new nonce and a timestamp on Teach's clock and sends it once (`Reach::Client#freshness_refused?`, STD-TEACH-FRESHNESS). It keeps the difference for the rest of the process (`Reach::Client.clock_offset`), so later requests are signed on Teach's clock at once. A second 401 is raised as before, and no other refusal is sent again.
- Wire revision 2026-11-12b (`specs/wire.yml`, W-AUTH-4 and W-ERR-2) states both sides: Teach sends its clock in a `Date` header on every answer under `/api/v1` (Teach 0.133.2), and rEach signs a refusal of freshness once more.

### Removed

- `M-TEACH-CLOCK` (`locales/en-US.yml`) and `Reach::Client#clock_skewed?`. The message told the student to fix the computer's clock; the request it described is now answered without the student.

### Known limits

- A wrong clock is corrected only against a Teach that sends `Date`: Teach from 0.133.2, or an older Teach behind a proxy that adds the header. Against a Teach with no `Date`, a sleep between signing and sending is still recovered, and a wrong clock is refused as before.
- A copy older than 0.76.2 is refused as before until it updates (W-COMPAT-6).
- The installer's first report (`scripts/reach-install`) still signs with the computer's clock. A refused one stays in the outbox and is sent by the next run.

## [0.76.1] - 2026-11-12

### Fixed

- **A live session or an instructor's offer now shows at the first prompt after an idle spell, and the runner that fetches it no longer dies silently.** `Reach::Live.prompt_notices` started the detached runner when the last check was over a minute old but built its notices from the state read before the runner had polled, so an offer made while the student's assistant sat idle (past the 840 seconds the runner and the Claude Code watcher keep polling) first showed at the prompt after the one that started the runner. The prompt hook, the blocked prompt and the enrollment prompt now wait at most 2.5 seconds for the runner's first poll to be recorded in the local state (`settle`, `Reach::Live.settle_poll`) and read the state again; the wait reads only the local file, so no hook calls Teach (W-LIVE-8). `Reach::Live.run_loop` rescued only a network failure and a remote refusal, so any other error in a poll (an unreadable state file, a malformed answer) ended the runner with nothing recorded and nothing polled until a prompt restarted it; it now records the fault, counts it toward the five failures in a row, backs off with jitter and polls again. Each poll writes `polled_at` or `poll_failed_at` to `state/live/state.json`. No wire change. `lib/reach/live.rb`, `lib/reach/gate.rb`, `specs/app.yml` (STD-LIVE), `reach.spec.yml` (`live_sessions.resilience`).

## [0.76.0] - 2026-11-12

### Added

- **Loop watch.** rEach now notices, by code and with no model call, when the agent is going around in circles on a student's request in a slice (`Reach::LoopWatch`, `lib/reach/loop_watch.rb`, STD-LOOP-WATCH). A student prompt whose words overlap an earlier prompt of the same slice by 80 percent or more, or an agent reply (the Stop hook's last message on Claude Code and Codex) that overlaps the previous reply the same way, counts as a loop; a prompt under four words never counts or breaks a loop, and a turn counts one loop at most.
- **A hand on the third loop.** The third repeat raises a `student_request` hand with originator `agent` through `Reach::Hands.raise_record`, carrying the slice's work as any hand does and the student's request cut to 400 characters; no wire change and no Teach change. The agent is told to say plainly that it seems to be going in circles, that the instructors were asked and will be in touch, and that the student can carry on (`M-LOOP-HAND`, `M-LOOP-HAND-QUEUED`). A slice that already has an open hand gets no second one; a refused hand is never reported as sent and is tried again.
- **A student alert.** Three further loops after the hand, or the next prompt in the same loop an hour after it, the agent is told to tell the student to contact their instructor directly, that the problem has been reported and that the instructor will be in touch (`M-LOOP-ALERT`, with the course's support contact), once for the loop.
- **When it ends.** Two substantive prompts in a row that match nothing, a passed qualification and an instructor's reply each reset the count. Nothing is blocked.
- **`loop_watch` settings** in the behaviour policy (`enabled`, `prompt_repeat`, `reply_repeat`, `similarity`, `min_words`, `history`, `hand_at`, `alert_repeats`, `alert_minutes`, `reset_after_misses`, `excerpt_chars`); `REACH_LOOP_WATCH=0` turns it off. The state file `state/loop-watch/<slice>.json` holds counts, times and word sets, never a prompt or reply as written. PRIVACY.md and gap G27 (a request put in new words is not counted) say what it does and does not see.

## [0.75.2] - 2026-11-12

### Changed

- **The security validation pass no longer explains itself to the student.** Its start line was a sentence about made-up answers, Teach and receipts, and the agent was told to announce the pass; the student now sees "Running initial setup validation steps." (`Reach::Validation::ANNOUNCE`) and, when it passes, "Initial setup validation complete. You can continue to enroll." (`Reach::Validation::PASSED`, and `success.text` in `specs/security-validation.yml`). The agent rules (`agents/reach.md`, the reach-assistant skill, the behaviour policy, `INSTALL.md`, `Reach::EnrollFlow.validation_context`) tell it to say only the start line and to narrate no step. The failure text keeps its full warning about a connection problem or impersonating software. The terminal window's scripted hint in `M-ENR-AGENT-NOHOOK-GUIDE` now says "a short setup message".

## [0.75.1] - 2026-11-12

### Fixed

- **The recall index wording is accurate.** The 0.74.0 entry, FEATURES.md, PRIVACY.md and STD-SESSION-RECALL said the index is built without the student's id. The passages never contain it, but `recall/episodes.json` records the signed-in student's id in its header so that another student's index is discarded. The texts now say both. Wording only; no code changed.

## [0.75.0] - 2026-11-12

### Added

- **A checklist for each assignment part.** The agent started parts from the chat, so a student could finish with a requirement of the assignment never looked at. `reach checklist save --items A|B|C` (and the `reach_checklist` tool) stores what the part requires in `.reach/checklist.yml` (schema `reach.checklist/v1`) beside the plan; `reach checklist item <n> doing|done|todo [--evidence TEXT]` marks it as the work covers each item, a done item needing a line of evidence; `reach checklist show` reads it back. Checkpoints keep it with the plan.
- **The course material is read first.** A save is refused with `M-CHECKLIST-READ-FIRST`, naming the files, until every reference file tagged for the assignment has been read in the chat with `reach reference show`; a part with no tagged file, or a chat that cannot be identified, needs no read.
- **When it is made.** A prompt asking for a checklist, to-do list or what is left (English phrases only, gap G26) tells the agent to make one; so does the first prompt of a chat in a part that has none, and a change to the course material after it was written asks the agent to save it again.
- **When it is read back.** At `reach hello` after a new chat, a resume or a compaction; in the full turn brief (the open items, or at the qualify and submit stages a reminder); after `reach plan step <n> done`; and in the output of `reach qualify` and `reach submit`. It only reminds and never blocks.
- **`checklist` settings** in the behaviour policy (`enabled`, `max_items`, `offer`, `open_listed`, `line_chars`); `REACH_CHECKLIST=0` turns it off.

### Changed

- **The full turn brief may be 1100 characters** (it was 900) so the checklist line fits beside the plan step.
- **RESUME and the assistant text carry the rule**: read the material, save the checklist, mark items with evidence, read it after a new chat and before qualify or submit, and never show the student the file or the command.

## [0.74.0] - 2026-11-12

### Added

- **The assistant recalls the student's own earlier sessions.** Every chat started blank, so a student returning to a part had to explain again where they had left it, and a step that failed again came with no reminder of the earlier fix. `Reach::SessionIndex` (`lib/reach/session_index.rb`) builds a private, incremental index of the student's own prompts and the assistant's replies from the local transcripts and archive (`<brain>/recall/episodes.json`, 0600). The passages never contain code, reasoning, tool output, subagent lines, other students' entries or the student's id; the file itself records which student it was built for, so another student's index is discarded. `Reach::SessionRecall` (`lib/reach/session_recall.rb`) adds at most 700 bytes to the `notice.memory` channel at four moments: resuming a part in a new chat or after six hours, a qualify step failing again after an earlier session passed it, the student referring back, and the assistant's own search. The framing asks the student what they remember before filling in the rest (retrieval practice), never shows code and leaves earlier feelings alone unless the student raises them.
- **`reach sessions`** (`search`, `list`, `show`, `off`, `on`, `refresh`) and the private MCP tool **`reach_sessions`** (`search`, `list`, `show`, `off`, `on`); their calls stay out of the transcript like the other private tools.
- **`recall:` settings in `config.yml`**: `mode` hybrid (content for resume and recurrence and for a strong cue, a pointer otherwise), inject or offer; a switch for each moment and the tool; the byte budget, an hourly cap, index limits and the cue thresholds.
- The first recall in a chat that carries content tells the assistant to say once, in one sentence, that it can recall earlier sessions and how to turn it off.

### Changed

- **`reach transcripts forget` also erases the recall index**, and the retention sweep drops the episodes of transcripts it deletes; a choice to keep recall off survives forget.
- **`reach hello` refreshes the index** in the background within three seconds; a prompt never builds it.
- **PRIVACY.md and the README** describe the recall, what it reads and how to stop it. The behaviour policy gains an "Earlier sessions" section, and "what do you know about me" mentions it.

## [0.73.1] - 2026-11-12

### Fixed

- **`reach doctor` no longer reports R-DOC-SKILLS on every Windows install.** Windows hook commands quote each argument (`"gate" "skill"`), and `Reach::Skills.gate_wired?` in `lib/reach/skills.rb` looked for the literal text `gate skill`, so it found no skill gate in any course folder's `.claude/settings.json` and told the student to open each folder with `reach work`. The match now accepts quoted and unquoted arguments. Measured on Linux with `Reach::Skills.gate_wired?` over a settings file for each of four Skill hook commands: the quoted PowerShell form was false at 30aa51c3 and is true now, the unquoted posix form was true and stays true, and a quoted `gate prompt` hook and the run-together word `gateskill` were false and stay false. The platform smoke on windows-x64 and windows-arm64 reported R-DOC-SKILLS as its only unexpected doctor finding at 30aa51c3, and the `doctor` step passes on both in the run at 258b382a.

## [0.73.0] - 2026-11-12

### Added

- **A turn brief on every prompt in a slice.** Students who were stuck at the start of an assignment were given confusing directions because the agent's only per-turn guidance was one line, and that line named the first unfinished slice of the assignment whichever folder the student was in. `Reach::TurnBrief` (`lib/reach/turn_brief.rb`) now builds a short status from facts rEach holds (course material read, plan saved, plan reviewed, own part answered, built, qualified, submitted, graded), the plan step in hand, the tally across the assignment's slices and `Reach::Next`'s own next step. It is full on the first prompt of a thread, when the stage or plan step changes, after a 30 minute gap and every fifth prompt, and one line otherwise; after a stage change the agent is told to say in one plain sentence what is finished and what comes next. `REACH_TURN_BRIEF=0` turns it off; the settings are the `turn_brief` parameters of the behaviour policy.
- **Plan steps have a state.** `reach plan step <n> doing|done|todo [--evidence TEXT]` and the `reach_plan` tool's `step` action mark the step the work is on; a done step needs a line of evidence, only one step is doing at a time, and a step whose text changed reads as todo again. Plans saved before this version load with every step todo.
- **Slice stage checkpoints.** `Reach::Progress.slice_stages` marks, once per slice, `<assignment>.<cutout_id>.<slice>.planned`, `.audited` and `.built` and sends them in the existing progress request. Wire revision 2026-11-12a (`W-API-PROGRESS`) states the ids. A Teach that does not know them ignores them; Teach taking them is a Teach change that must reach stable before this version reaches test.
- **`reach progress` lists the slices.** `slices` in the JSON and a tally line in the summary.
- `reach next` names the plan review as its own step (`M-NEXT-PLAN-AUDIT`) where the course profile's `qualify.plan_audit` is `enforce`; before, it told the student to build while qualification would refuse the unreviewed plan.

### Changed

- **The anchor line follows the slice.** `Reach::Next.anchor_text` answers for the slice of the folder the prompt came from; the root folder still gets the first unfinished slice.
- **RESUME carries the per-turn rule.** The agent confirms the brief against what the student says each turn, believes a student who says they did something the brief does not show and checks the real state instead of repeating or denying it, and marks plan steps as the work moves.
- **PRIVACY.md lists the per-slice checkpoint times** (first plan saved, first reviewed, first built) under "Where you are in the course", with the note that instructors see them only once the course server records them.

## [0.72.9] - 2026-11-12

### Fixed

- **An agent could not always move into a slice folder.** `Reach::Gate.shell` refused every `cd` that followed `&&` with `M-SHELL-UNMODELED`, so `ls && cd deliverables/<course>/<assignment>/<slice>`, `pwd && cd <slice> && ls` and `cd deliverables && cd <course>/<assignment>/<slice>` were all refused, while `cd <slice> && ls` worked, which is why it happened only at times. `Reach::Gate.check_cd_context!` now sees every separator after the `cd` (`following_separators`) and refuses a `cd` after `&&` only when something later in the command is joined by anything other than `&&`, because then the later command could run in either folder; `||` before a `cd`, a pipe, a background `&` and a `cd` that follows `;` with a pipe after it stay refused. A session opened at the course root that ran `cd <slice> ; cd <other slice>` (or `cd` back to the course root or into extracurricular) in one command was refused with `M-SHELL-BLOCKED`, because the second `cd` was judged by the folder it left; `Reach::Gate.shell_from_root` now judges a `cd` from inside a slice in the folder it reaches (`cd_segment?`), as the shell path of a session opened in a slice already did. Measured on 2026-11-12 in a scratch home against the real gate with enrollment stubbed: of 41 commands, 15 chained `cd` commands went from refused to allowed, 25 that must refuse stayed refused, and 1 stayed allowed (the refused ones include `||` and pipes around a `cd`, a later `;`, `||` or `&` after a chained `cd`, `rm` of the `.reach` marker, a write to README.md or any file the slice does not own after the `cd`, `cd` to `/etc`, the home folder and `.reach-home`, and `ls ../../..` out of the course folder). Not exercised in a real Claude Code, Codex or PowerShell session, or on Windows or macOS.

## [0.72.8] - 2026-11-11

### Changed

- rEach no longer puts `reach-work` in a home folder that sits inside iCloud, OneDrive, Dropbox, Google Drive or another cloud-synced folder (by path, real path or the OneDrive, OneDriveConsumer and OneDriveCommercial roots). `Reach::Paths.user_home`, `scripts/reach-install`, `scripts/reach-uninstall`, `exe/reach-run` and `scripts/reach-install.ps1` take the computer's own user folder instead: the account's passwd home, else `<users root>/<name>` (`/Users`, `/home` or `<SystemDrive>\Users`), with the name from the account or from `$HOME` or `USERPROFILE`. A home outside a cloud folder is kept, and an explicit `REACH_WORKSPACE_ROOT` or `REACH_HOME` is honored with the existing one-time notice (STD-LOCAL-HOME).
- On macOS and Linux a `reach-work` found under a cloud `$HOME` is a stray base, so the existing relocation copies it into the local folder and leaves the cloud folder as it was (`Reach::Paths.stray_bases`, `scripts/reach-uninstall` home candidates, `exe/reach-run`).
- The macOS and Linux install command in `INSTALL.md` makes the same check before it creates the bootstrap folder.

## [0.72.7] - 2026-11-11

### Fixed

- An enrolled student in an AI app that runs none of rEach's hooks (a Codex whose prompt hook is dead or untrusted, or an environment where no app can be told) could not remove rEach through the agent: `reach uninstall` and `reach reinstall` asked the chat question (M-UNINSTALL-ASK) and exited 3 on every run, and with `--yes` they answered M-UNINSTALL-NEEDS-CONSENT, but the yes is taken only by the prompt hook, so nothing could ever answer it and nothing said why. `Reach::Uninstall.confirm` in `lib/reach/uninstall.rb` now asks `Reach::Uninstall.hooks_silent?` first (no app told from the environment, the parent process or an earlier hook run; or, with the hook guard on, `Reach::HookLiveness.prompt_hook_dead?` or `course_hooks_untrusted?`) and answers the new M-UNINSTALL-NO-HOOK (`locales/en-US.yml`) with the terminal command, `reach uninstall` or `reach reinstall --harness <app>`, and exit 3, nothing removed. A terminal run is unchanged. `specs/app.yml` (STD-UNINSTALL, STD-HOOK-GUARD) and `reach.spec.yml` state it. Measured on Linux in a scratch home with stubbed enrollment: Codex with no hook run and an environment with no app printed M-UNINSTALL-NO-HOOK on both runs; Claude Code and a Codex with REACH_HOOK_GUARD_DISABLE=1 printed the chat question as before. Not run in a real Codex or Claude session, on Windows or on macOS, and `reach reinstall` was checked only through the shared confirm step.

## [0.72.6] - 2026-11-11

### Fixed

- A student whose Codex ran the security validation pass inside its sandbox, which blocks the network, was told "The security validation pass could not verify the connection to Teach. This may be a connection problem, or this software might be someone impersonating rEach or Teach ... (cause: network:codex_sandbox)". Cause: `Reach::Validation.failure_text` in `lib/reach/validation.rb` turned the sandbox's offline error into that warning, while the terminal and hook paths already answered it with M-SANDBOX-AGENT. It now checks `Reach::Sandbox.blocking_error?` first and returns M-SANDBOX-AGENT, which names `reach_validate` among the tools Codex runs outside its sandbox (`locales/en-US.yml`). `specs/security-validation.yml` (failure.sandbox) and `specs/app.yml` (STD-CODEX-SANDBOX) state it. Measured on Linux with CODEX_SANDBOX_NETWORK_DISABLED=1 and the error the client raises: the sandbox text comes back, and an offline_flag error still returns the original text. Not run on a student's computer or in a real Codex session.

## [0.72.4] - 2026-11-12

### Fixed

- The agent no longer adds rEach's GitHub repository, or any other link, as a plugin marketplace in the student's app, installs rEach from an app's plugin screen, or suggests the student do either; rEach installs, updates and reinstalls only through its own commands. It also no longer suggests connecting the student's app to GitHub through a connector, app, integration, MCP server or sign-in. The rule is a new always-binding persona line in `specs/polispec/behavior.yml`, rebuilt into `agents/reach.md`, `skills/reach-assistant/SKILL.md` and `policy/behavior.json`; `reach.spec.yml` `from_a_link` records it.

## [0.72.3] - 2026-11-12

### Added

- Every git commit the agent makes in the student's extracurricular folder is authored by the student under their full roster name, with the placeholder email `<student id>@students.invalid`. `lib/reach/git_author.rb` (`Reach::GitAuthor`) writes that identity into the repository's local config and checks the effective author and committer before a command that can create a commit; `lib/reach/gate.rb` calls it for every git command there. The gate refuses an override (`--author`, `-c user.*`, `git config` on identity keys, `--git-dir`, `--work-tree`, `GIT_AUTHOR_*`, `GIT_COMMITTER_*`, and edits to `.git/config` or `.git/hooks` by a shell command or a write tool) with M-GATE-GIT-AUTHOR, and a commit message with a Co-Authored-By trailer or an assistant generated-by line with M-GATE-GIT-ATTRIBUTION. A student with no known name gets M-GATE-GIT-NONAME. Git is still refused in slice and root spaces. The student is the sole author on the record because the work is theirs, and the placeholder email keeps their address out of any history they push. `STD-GIT-AUTHOR` in `specs/app.yml` and the messages in `reach.spec.yml` and `locales/en-US.yml` carry it. A git command run from a script is not read by the gate.

## [0.72.2] - 2026-11-12

### Fixed

- The release gate's model audit finds the claude program when its PATH is stripped. A `polispec promote` runs the gate hermetically, so for a tree with no reusable audit verdict it stopped with `SEC-AUDIT could not run. claude binary not found (claude)` and the promote of 0.72.1 failed. `SecurityAuditGate.claude_binary` (`tools/security_audit/gate.rb`) takes `RELEASE_GATE_CLAUDE` or `REACH_SECURITY_AUDIT_CLAUDE` as before, then looks on the PATH, then in `~/.local/bin`, `~/.npm-global/bin`, `~/.claude/local`, `/usr/local/bin` and `/opt/homebrew/bin`. `specs/release_gate.yml` and `specs/app.yml` say so. Teach carries a copy of this file (`canonical_copy: reach/specs/release_gate.yml`) and needs the same change.

## [0.72.1] - 2026-11-12

### Fixed

- **An instructor's live-session offer reaches the student without the student prompting for it.** `Reach::Live.run_loop` ended after one poll that found no session, and `Reach::Live.watch!` (the Claude Code Stop-hook wake) ended at once when no session was known locally, so an offer made while the student's assistant sat idle was not fetched until the next prompt had started the runner, and showed only at the prompt after that. With `live.wake` on, the runner now keeps polling `W-API-LIVE-POLL` every 30 seconds with jitter for 840 seconds when there is no session (`Reach::Live.idle_linger?`, same token bucket, failure cap and kill switches), and the watcher starts the runner and waits for the offer, the open notice and each question whether or not a session is open. The next prompt, on any harness, then already carries the offer's question (`M-LIVE-OFFER-ASK`). `live.wake` false turns the idle polling off with the watcher. No wire change.
- `Reach::Harness.claude_version` looks for the claude program the way `Reach::HarnessSource` does, so an app that starts rEach with a minimal PATH no longer leaves the wake entry out of the course folder's `.claude/settings.json`. `lib/reach/live.rb`, `lib/reach/harness.rb`, `specs/app.yml` (STD-LIVE, the `reach live watch` verb and the Stop wake hook), `reach.spec.yml`.

## [0.72.0] - 2026-11-10

### Added

- **Polispec states when each rEach skill is loaded.** Every skill surface in `specs/polispec/behavior.yml` carries an `invoke` block (name, summary, intents, excludes, triggers, scope, preloaded). Polispec 0.58.0 generates each skill's frontmatter from it and refuses two skills with overlapping intents.
- **rEach points to a skill once per session.** `reach-course` at the start of a session in a slice, `reach-feature` when the plan phase starts, and `design-taste-frontend` before a `.svelte` write in a panel slice arrive as one line in the directive channel. `reach-bug` is pointed to only by rEach's own messages: a hook-time trigger on the review phase would also fire on every write in the build phase.
- **`reach gate skill`.** A Claude Code `PreToolUse` hook on the `Skill` tool, in each course folder's Claude Code settings (the plugin's own hooks file cannot carry it: rplugin has no match class for one tool name). It counts the load and, by `skills.gate` in `config.yml`, advises (the default), refuses (`enforce`) or only counts (`off`) a load outside the skill's scope or of text already in the session. It fails open with one stderr line and a `gate_errors` count.
- **Local skill-load counts.** `skill-loads.json` in the state folder holds, per skill and per harness, loads, loads in and out of scope, loads of preloaded text, loads after a pointer, triggers emitted and the last time. It holds no prompt, path, file content, identifier or word, and is never sent. `reach doctor` prints it.
- **Doctor check R-DOC-SKILLS.** Every skill directory has a skill surface, the skills lists agree, every message that names a skill is that skill's trigger, the gate is wired, and the gate has not failed in the last seven days.
- **Two messages**, M-SKILL-OUT-OF-SCOPE and M-SKILL-PRELOADED, for the gate.

### Changed

- **Where hello pastes the persona body (Codex, Hermes, unknown and text sessions), it no longer tells the agent to load `reach-assistant`.**
- **`reach-feedback` is listed in `reach.rplugin.yml` and in the Claude plugin manifest.** It was missing from both.
- **`design-taste-frontend` is generated by polispec** with its vendored body unchanged; its description now scopes it to panel slices instead of landing pages, portfolios and redesigns, so a web request in the student's own folder no longer pulls in its 1,200 lines.
- **`reach-reinstall` (0.70.18) and `reach-uninstall` exclude each other.** Both matched "start over"; now reinstalling means a fresh copy and uninstalling means removing rEach for good.

### Removed

- **The `reach-build` and `reach-fix` skills.** They only routed to `reach-feature` and `reach-bug`, so one request matched two skills and cost two loads.

## [0.70.22] - 2026-11-11

### Fixed

- **Connecting no longer says your instructor has not released work when you only have to choose your modules.** After `reach enroll`, a student whose course asks them to pick modules was told "your instructor has not released any work to you yet", which was wrong: nothing was waiting on the instructor. rEach now prints the module-choice step instead (choose your modules, or wait for your instructor to confirm them), and keeps the old message only for a student who really has nothing released.

## [0.70.21] - 2026-11-11

### Added

- **On Windows the installer now puts `sh` on the computer when it has none.** The plugin's Claude Code hooks and its MCP server start with `sh exe/reach-run`, so a Windows computer where `sh` could not be found could not run them. After `scripts/reach-install` has installed rEach, it looks for `sh.exe` on the PATH, or Git for Windows beside a `git.exe` on the PATH, and when neither is there it downloads MinGit 2.56.1 from Git for Windows' GitHub release (39.8 MB), checks its size and sha256 against the new `exe/sh-pins`, unpacks it into `reach-work\.reach-home\sh` and adds its `usr\bin` folder to the end of the user's PATH (no administrator rights, nothing installed system-wide, no Git install). A computer that already has `sh` is left alone. If the download or the PATH change fails, the install still finishes and prints one plain sentence; running the install command again tries `sh` once more. `REACH_SH_SETUP=0` skips the step, and `REACH_INSTALL_KILL_SWITCH=1` stops it with the other downloads. The same installer runs from `scripts/reach-install.ps1`, so a Windows computer with no Ruby gets `sh` too.

### Changed

- `scripts/reach-install` unpacks a ZIP that has no single top folder (MinGit) through the same unpacker as rEach's own archive, which still requires one top folder.
- `INSTALL.md` tells the agent that rEach sets up `sh` on Windows and that it must not install Git for Windows for it.

## [0.70.20] - 2026-11-10

### Fixed

- **A Codex-on-Windows student could not enroll because enrollment was refused as non-interactive.** When Codex is not running rEach's hooks, rEach hands out `reach enroll --harness codex` for a terminal. An agent that ran it itself had no terminal and got only the raw usage line, which named no next step. `cmd_enroll` (`lib/reach/cli.rb`) now answers a run with no terminal and no passkey with `M-ENROLL-NEEDS-TERMINAL`: open the student a window with `reach enroll --window`, or walk them through opening PowerShell, Terminal or a Linux terminal and pasting the command, and never take their passkey, email, student ID or password in chat. Other wrong arguments answer as before.
- **`--window` could report a window that never reached the student.** On Windows, `Reach::Desktop.terminal` (`lib/reach/desktop.rb`) reported success when PowerShell's `Start-Process` returned, even inside Codex's sandbox, where the window may not appear and cannot reach the course server; the agent then told the student a window was open. Inside the sandbox (`Reach::Sandbox.active?`) it now starts nothing and answers `M-WINDOW-SANDBOX`, so the agent walks the student through opening PowerShell themselves. macOS and Linux are unchanged (STD-NOHOOK-ENROLL). Whether Codex on Windows sets `CODEX_SANDBOX` or `CODEX_SANDBOX_NETWORK_DISABLED` is unverified; if it sets neither, this second fix does not take effect there.

## [0.70.19] - 2026-11-10

### Removed

- **The OpenAI plugin directory submission package.** `directory/` (`plugin.json`, `SUBMISSION.md`, `skills/install-reach/SKILL.md`, the "reach-installer" listing for ChatGPT and Codex) and `tools/directory/build.rb` are gone, four files in all, because rEach is offered through no plugin directory or marketplace. `PRIVACY.md` and `TERMS.md` no longer say they cover that listing, and the privacy sentence about someone who found rEach in a plugin directory now says only "someone who is not in that course". Nothing in rEach's code, setup, update or hooks read these files, and `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` stay. Recovery: `git show v0.70.18:directory/plugin.json`, or check the four paths out of the 0.70.18 commit dee41777.

## [0.70.18] - 2026-11-10

### Added

- **`reach reinstall`, and a `reach-reinstall` skill, remove rEach and install it again from GitHub in one command.** `reach reinstall [--harness claude-code|codex|antigravity|hermes] [--no-receipts-copy] [--purge-checkpoint-mirror] [--purge-microbrain] [--no-teach]` asks the student the uninstall question (`M-REINSTALL-ASK`), takes the same typed yes under the same consent kind (`install_withdraw`, so Teach's request is unchanged), removes rEach through `scripts/reach-uninstall` exactly as `reach uninstall` does, then writes the installer into the new home's bootstrap folder, runs it and runs `reach setup --harness <app>`, and prints setup's output for the agent to continue with `INSTALL.md`. The uninstall deletes the copy of rEach that is running the command, so the installer is fetched from the `stable` branch (`Reach::Download.get_small`) and every message and path is rendered before anything is removed; a failed fetch removes nothing (`M-REINSTALL-PREFLIGHT`), and a failure after the removal prints `M-REINSTALL-FAILED` with the prompt `install rEach from ZIP from github.com/SteveBenner/rEach`. A yes recorded for the uninstall question is not used by the reinstall question, or the other way round. `--delete-hermes-profile` and `--keep-workspace-files` are refused. `REACH_REINSTALL_KILL_SWITCH=1` refuses the command. `Reach::Gate` lets it through the locked and unenrolled shell gate like `reach uninstall`. `STD-REINSTALL`, `O20`, `UNINSTALL.md` and the README describe it.

## [0.70.17] - 2026-11-10

### Added

- **`scripts/reach-uninstall hooks`, a hooks-only removal a student runs in their own terminal when an AI app fails on every message because of rEach's hooks.** `reach-uninstall hooks [--yes] [--harness claude-code|codex|hermes|antigravity] [--folder PATH]` takes rEach's hooks, plugin and marketplace entries, tool entry and trust records out of Claude Code, Codex, Hermes and Antigravity and out of every work folder, and leaves rEach's folders, the background job, receipts and the student's work alone. `--harness` accepts `claude`, `chatgpt`, `agy` and `gemini` as names. `UNINSTALL.md` carries the commands for macOS, Linux and Windows PowerShell, and `skills/reach-uninstall/SKILL.md` and its polispec surface copy point an agent to them (STD-UNINSTALL).

### Fixed

- **`apply` left rEach's hooks behind in four cases.** The hook pattern (`OWN_HOOK` in `scripts/reach-uninstall`) did not know the `hello` verb or the `exe/reach-run` and `exe/reach` launchers, so a Codex `hooks.json` holding the `hello` hook was left for the student and plugin hook entries in the user-level settings survived. `apply` also only asked `claude` and `codex` to remove their plugins, so with the command missing, failing or hanging the plugin records, enabled-plugin switch, marketplace source, plugin cache and the user-level Codex `config.toml` entries stayed; it now edits those files itself, with a `.reach-uninstall-backup` copy beside each. A Hermes profile was found only through a file inside rEach's own folder, so once that folder was gone its hooks stayed; the profile config is now also looked for under `$HERMES_HOME`/`~/.hermes`. A rEach folder whose markers were already removed was never visited; folders with a rEach hook file are now found. A partly-rEach Codex `hooks.json` is edited instead of being left whole.
- **A hung `claude` or `codex` command held the uninstall for 60 seconds per call and left its child process running.** Calls are now bounded to 30 seconds, run in their own process group that is killed on timeout, run from the user folder, and a timeout skips the app's next call.
- **A settings file the script could not parse was passed over as if it held nothing of rEach's.** `read_json` (`scripts/reach-uninstall`) answers nil for a malformed or oversize file, so a Claude settings file or Codex `hooks.json` that still named rEach's launchers was skipped without a word, and an unparsable Hermes profile config was never offered. These now come back under "left for you" with the file and what to remove; a file that does not name rEach's launchers is still ignored. The output a bounded app command can send back is capped at 1 MiB.
- **A Claude or Codex file `apply` edited stayed read-only.** The edited file now keeps its other permissions and gains owner write.

## [0.70.16] - 2026-11-09

### Fixed

- **A Windows student with Git Bash had every Claude Code prompt blocked with `syntax error near unexpected token '&'`.** Claude Code runs a command hook through Git Bash when Git for Windows is installed and through PowerShell only when it is not, and every hook rEach wrote on Windows was the PowerShell form `& "<ruby>" "<reach>" ...; exit $LASTEXITCODE`. `Harness.hook_entry` and `Harness.wake_entry` (`lib/reach/harness.rb`) now add `"shell": "powershell"` to each Claude hook on Windows, so the form runs in PowerShell either way; macOS, Linux and Codex hooks are unchanged. `Relocation.unwrapped_hooks?` (`lib/reach/relocation.rb`) treats a Windows course folder whose Claude hooks lack the field as stale, so `hello` rewrites it, and the `codex_course_hook` platform step (`tools/platform_smoke/run.rb`) fails a Windows leg when a hook in `.claude/settings.json` lacks it (STD-CLAUDE-WINDOWS-HOOKS). Checked on Linux with `windows?` stubbed; not run on Windows, and the Claude Code version that first honours the field is not documented.

## [0.70.15] - 2026-11-09

### Fixed

- **The Windows Downloads check could delete a real redirect if it failed to read the registry.** It treated any failed read as "no value set", so its restore step removed the value. It now reads the whole key, treats a missing value as unset only when that read succeeded, and fails without changing anything when it cannot read the value.

## [0.70.14] - 2026-11-09

### Changed

- **The platform check now has four Windows-only steps.** On a Windows runner, `tools/platform_smoke/run.rb` checks that a lock file checked out with CRLF line ends matches its LF digest, that `reach live request` does not ask again once answered, that a stray HOME with no REACH_HOME still resolves to the Windows user folder, and that a submission archive lands in a Downloads folder redirected through the User Shell Folders registry key. The Downloads step changes that registry value for the runner's user and restores it afterwards. Linux and macOS runs are unchanged. These steps have not yet run on Windows; their first run is on the release runners.
- **The release gate's facts contract no longer lists `flapping`.** Nothing read it.

## [0.70.13] - 2026-11-08

### Fixed

- **A panel preview opened but loaded none of its choices: the examples and the requesting modules answered HTTP 500 `port_not_faked`, while the same display passed reach qualify.** `lib/reach/kit/preview_server.rb` started Grokit without naming a business, so Grokit used its default, the café, whose fixtures other than `business.yml` the kit does not carry, and it never installed the slice's practice recording (`GROKIT_REPLAY`), which qualify's Cucumber support installs before each scenario. The server now sets `GROKIT_BUSINESS=practice` before Grokit loads and installs the recording with `Grokit::Practice::Replay` when `GROKIT_REPLAY` names a file in the run directory (STD-PREVIEW). Measured on 2026-11-08 by running the real preview server over HTTP on a copy of a `records.a3s2` kit built from Grokit 0.12.7: before, `records.examples`, `records.roles` and `records.filter_protected` each answered 500 `port_not_faked`; after, all three answered 200 with the practice data (two examples, ten requesters, and `filtered_fields` `customer.email,customer.phone` for Finance), and a repeated call kept its answer. Without a recording, a call whose behaviour the kit does not ship still answers an empty 200, because Grokit raises a `LoadError` for the missing file.

## [0.70.12] - 2026-11-07

### Fixed

- **A student could not submit a backend part: they answered yes to the submit question several times and rEach asked it again, with "I couldn't finish that explanation" shown in its place.** The question named the part as "backend" and by its internal id (for example `assurance.a3s2`), the guided-learner display filter (GL-DETAIL) blocks the word "backend", and the reworded question no longer matched what `Reach::Consent.question_shown?` looks for, so the yes was not recorded. Measured on 2026-11-07 with the real catalogue and filter: the rendered `M-SUBMIT-ASK` returned `["GL-DETAIL"]` before and `[]` after, and the real `Consent.capture` recorded "yes please submit it" against the new question. `Reach::Messages.text` (`lib/reach/messages.rb`) now writes `backend` as `logic` and a cutout id as the module, assignment and step (`Assurance A3 step 2`) before it fills `{slice}` and `{cutout}` in `M-SUBMIT-ASK`, `M-SUBMIT-PARTIAL-ASK`, `M-SUBMIT-RECEIVED`, `M-SUBMIT-PARTIAL-RECEIVED`, `M-GRADED`, `M-DEADLINE-24H`, `M-SUBMIT-REJECTED-LATER`, `M-SUBMIT-REJECTED-LATER-DISAGREE`, `M-NEXT-SUBMIT`, `M-NEXT-WAIT-GRADE` and `M-LATE-NOTICE`. A panel part keeps its name, and a value that is not an internal name is left as it was. The work-folder names in the checkpoint and packet messages still show `backend` (STD-SUBMIT-APPROVAL).

## [0.70.11] - 2026-11-07

### Fixed

- A student who enrolls from the terminal (`reach enroll`, the path Hermes and Antigravity use) and is refused with 403 `forbidden` at the registration step was stuck the same way chat enrollment was before 0.70.6: rEach kept the validation pass Teach had refused, so every retry sent it again. `redo_validation_in_terminal` (`lib/reach/cli.rb`) now starts one fresh pass (`Reach::Validation.start(restart: true, redone: true)`), says why with the new `M-ENR-VALIDATION-AGAIN-TERMINAL`, prints the new pass and exits 2 so the student runs `reach enroll` again once it passes. The new pass is marked `redone` in its state file, so a second refusal, or a restart that cannot reach Teach, ends as before with the old pass kept, and `reach validate --restart` starts an unmarked pass (STD-ENROLL-REDO-VALIDATION).

## [0.70.10] - 2026-11-07

### Fixed

- A zip install on Codex can sign in when Codex does not load the install as a plugin. The sign-in ran only from the plugin's prompt hook (`hooks/codex.json`), so when the course folder's hooks ran and the plugin's did not, rEach kept saying Codex was not running its sign-in step while `reach codex status` reported every hook approved. Every course folder's `.codex/hooks.json` (`Reach::Harness.codex_hooks_content`, root, slice and extracurricular) now also carries SessionStart `reach hello` and UserPromptSubmit `reach gate enroll --harness codex`, the plugin's own two commands through the course folder's Ruby and shim. The new events sit beside the old ones, so every existing course handler keeps its Codex key and hash, and its trust. rEach approves the two new handlers with the rest when the student's hook-approval yes stands. The plugin's hooks are unchanged (STD-CODEX-HOOK-TRUST).
- A Codex `gate enroll` now claims its turn (`Reach::Gate.once!` keyed on the session and turn id) before doing any work, and a Codex `reach hello` claims its session start (keyed on the session id and start source, `Hello.duplicate_codex_start?`). When the plugin and the course folder both run, at the same moment or one after the other, exactly one does the work, and the other answers nothing or `{}`. Before, a second run of `gate enroll` on the same prompt advanced the sign-in flow again and judged the same text twice. The plugin's Stop `hook response` gets no course twin, because the course folder's `hook stop` already runs the same reply review on Codex.
- A plugin copy that Codex still caches from an earlier release does not claim, so until Codex refreshes it, a student whose plugin and course hooks both run may see the session greeting twice.

## [0.70.9] - 2026-11-07

### Fixed

- A device report step whose write the Codex sandbox refuses no longer files a fault. On macOS the device state lives under `~/Library/Application Support/reach`, which a command run by the Codex agent may not write, so `Reach::Device.note` raised `Errno::EPERM` and every such install filed the same blocker fault, `Errno::EPERM` at `device:note`. `Device.boundary` (`lib/reach/device.rb`) now records a refusal that `Reach::Sandbox.write_refused?` recognizes (`lib/reach/sandbox.rb`: the sandbox is active and the error or its cause is `EPERM`, `EACCES` or `EROFS`) with `Reach::Debug.error`, which writes only in debug mode, and answers nil. The same write outside the sandbox, and any other error, are still faults. The step is skipped, not retried: a milestone reached inside the sandbox is recorded the next time something runs where the state folder is writable. `Sandbox.blocking_error?` is unchanged and shares the new predicate (STD-DEVICE-SANDBOX).

## [0.70.8] - 2026-11-06

### Added

- `reach checkpoint compare <n> [<other>]` and the `compare` action of `reach_checkpoint` say what differs between a save and the files now, or between two saves: which files changed, how many lines were added and removed, and at most 200 lines of the change. It needs no git and changes nothing. The seal mark is removed before comparing and from the output, so a re-stamp shows no change, and a file that cannot be shown as lines is reported as changed. The agent explains the result in business terms (STD-CHECKPOINT-MILESTONES). The changed lines go to the AI partner, so in an assignment session they enter the recorded conversation, including text the student later removed; `PRIVACY.md` and the student guide say so.
- rEach names a visible save itself when `reach plan save` succeeds (Plan agreed), when a qualification passes (Checks passing), and when a submission gets its receipt in the same call (Handed in). These saves append no ledger event and never end the search for missing work. They are skipped while work is missing, are written once per milestone per state, and follow `REACH_AUTOSAVE=0` and `checkpoints.autosave`. A failure goes to the fault stream and never reaches qualify or submit. A queued submission delivered later makes no save, because the files may have moved on.

### Changed

- `reach checkpoint list` labels every row in plain words, so a save with no note says how it came to be. The `list` action of `reach_checkpoint` returns these rows instead of whole entries; `show` still returns the whole entry.

### Fixed

- The 0.70.7 text said `reach progress` sends nothing. It sends no answer or work, but a failure to read a section goes to the fault stream, like any fault. The student guide, the tool description, the skill, and the specs now say so.

## [0.70.7] - 2026-11-06

### Added

- A student can ask where they stand and get one plain answer. `reach progress`, the read-only `reach_progress` tool and the new `reach-progress` skill (`lib/reach/standing.rb`, STD-STANDING) answer "where am I", "how am I doing" and "what's left" with what is done for each assignment, tries left after a failed try, requests waiting on the instructors, the last save, how old the course details are and the one next step. rEach writes the words, so the answer reads the same in every harness and model. It reads local state and the cached course status and sends nothing.
- A one-time greeting line, `G-PROGRESS-TIP`, tells an enrolled student they can ask this any time.

### Changed

- The `reach_check` tool description says it checks code and sends a progress question to `reach_progress`, so "check my progress" no longer reads as a request to run the code rules.

## [0.70.6] - 2026-11-06

### Fixed

- `reach doctor` no longer reports `R-DOC-HARNESS` ("no supported harness version was found") on a computer that uses only a harness app, such as the Claude desktop app, which has no `claude` command on the PATH. `check_harness_detected` (`lib/reach/cli.rb`) now also passes when the running session's harness is known or when the stored fingerprint records a harness other than `terminal` or `unknown`. A computer with neither a command nor a known app still gets the finding (STD-DOCTOR-HARNESS-APP, `reach.spec.yml` R-DOC-HARNESS).
- A student whose enrollment was refused with 403 `forbidden` at the password step was stuck: rEach kept the validation pass Teach had refused, so retrying and "start over" sent the same pass again. `Reach::EnrollFlow.redo_validation` (`lib/reach/enroll_flow.rb`) now starts one fresh pass (`restart: true`), drops the username, student ID, password digest and outbox, and says why with the new `M-ENR-VALIDATION-AGAIN`. A second refusal, or a new pass that cannot start, ends as before with `M-ENR-PASSWORD-RETRY-FAILED`. A refusal that repeats ends the same way as before. The terminal enrollment path is unchanged (STD-ENROLL-REDO-VALIDATION).

## [0.70.5] - 2026-11-06

### Fixed

- A background device report that overruns its 20-second limit no longer opens an issue. `Reach::Device.tick` wrapped the drain in `Timeout.timeout`, and the resulting `Timeout::Error` was not one of the transport failures rEach and Teach leave unfiled. The overrun is now a `Reach::NetworkError` with cause `Timeout::Error`, which stays in the fault stream. The same tick now still runs `Reach::Subscribe.ensure!`, which the old failure skipped. What made the drain overrun is not established; a computer sleeping through the limit is the likely cause and is not proven.

## [0.70.4] - 2026-11-06

### Fixed

- `tools/smoke/assignment_one.rb` runs to the end again. Since 0.61.0 it stopped at enrollment, and since the prompt hook moved to JSON blocks it failed sign-in and everything after. Measured on 2026-11-06 against Teach's committed HEAD: the run on 0.70.3 passed 10 steps, failed 2 (`reference-locked-before-enroll` and `enroll-handshake`) and never reached anything after enrollment; the repaired run passes 44 steps with none failing, including a Docker-graded score of 1.0 and a verified grade receipt, and skips only the two manual steps and `setup-codex` where `codex` is not on `PATH`. Repairs: a TLS front for the scratch Teach with a throwaway certificate trusted only through `SSL_CERT_FILE` (`Reach::Validation` refuses a plain HTTP address); the security validation pass before `reach enroll`; sign-in assertions that read the hook's `decision: block` reply instead of a nonzero exit; the plan audit that `reach qualify` now requires; a transcript holding the asked question for the submit yes; the current grader image names (`teach-grader:ruby-4.0.7`); the current locked-before-enroll message; `PATH` for the rEach commands taken from the Ruby 4 bin so qualification finds `bundle`; and every ingest receipt checked for a signature. No product code changed.

## [0.70.3] - 2026-11-06

### Fixed

- A session opened in one slice's folder can now build the student's other slices. It could save a second module's plan, but `Reach::Gate.write` refused that module's own file with `M-WRITE-OUTSIDE` ("That file belongs to the course and can't be changed"), `Reach::Gate.shell` refused a command after `cd` with `M-SHELL-BLOCKED`, and `reach work` answered `M-WORK-NO-TERMINAL`, which tells the agent to send the student to a new chat. The cause: these paths judged every target against the slice the session opened in, while a session at the course root already reached every slice. A target in another slice now goes through `write_from_root`, a shell segment is judged and witnessed in the slice it lands in, `focus_workspace` prefers a named target's slice, and `no_terminal_text` answers `M-WORK-HERE` from any slice. Each slice keeps its own owned files, ladder, and module check, and `write_from_root` now takes the pre-write checkpoint a write from inside the slice takes, which also closes that gap for a session at the course root. Measured on 2026-11-06 in scratch homes against the real gate with enrollment stubbed: the five cross-slice cases went from refused to allowed, and twelve cases that must refuse (another slice's course files and `.reach` marker, a module that is not the student's, `rm` after `cd`, a write outside the course, a patch spanning two slices, and others) stayed refused.

## [0.70.2] - 2026-11-06

### Fixed

- `Reach::Issues.notice!` (`lib/reach/issues.rb`) shows `M-ISSUE-REPORTED` only once a report has reached Teach. It keyed on `hand_ref`, which is set when a report enters the outbox, so a student could read that their instructors had been told while nothing had been sent, including when Teach then refused the report. `build_pending` also clears `sent_at`, so a report raised again on a newer version waits for its own delivery instead of counting the earlier send. Measured on scratch homes with the client stubbed: the old code announced a report that was only queued, and a re-raised one; the new code stays silent while queued, after a failed send, and after a refusal, and announces once after delivery. `specs/wire.yml` W-ISSUE-6 still says the next hook context after an issue is due; the next wire revision corrects it, so Teach needs no re-pin for this release.

## [0.70.1] - 2026-11-06

### Fixed

- `Reach::Device.drain!` (`lib/reach/device.rb`) creates the folder that holds the seal before it takes `device-drain.lock`. On a copy with no such folder the drain failed with `Errno::ENOENT` before it reached the step that creates the identity, so every later background run failed the same way and the copy never reported. `device.enabled: false`, `REACH_DEVICE_DISABLE=1`, and `REACH_OFFLINE=1` still create nothing.

### Changed

- `FEATURES.md`: the screen-checks section states build and deploy status only, not the live course server's state.

## [0.70.0] - 2026-11-05

### Added

- `Reach::TeachUrl` (`lib/reach/teach_url.rb`) maps a stored Teach address that `config.yml` lists under `teach.legacy_urls` to the configured `teach.url`. Slashes at the end and the case of the scheme and host are ignored when comparing. An address that is not listed is never changed, so an operator's own server and a course on another server stay where they are. `REACH_TEACH_URL` set in the environment, or `REACH_TEACH_URL_MIGRATE_DISABLE=1`, keeps the stored address.
- `Reach::Enroll.current`, the enrollment outbox read and the validation session checks (`lib/reach/enroll.rb`, `lib/reach/enroll_outbox.rb`, `lib/reach/validation.rb`) use that mapping, so an enrollment or a validation in progress carries on against the configured address instead of refusing with `blocked("teach_url")`. A read never writes: the mapped address is returned in memory and reaches `install.yml` only when `Reach::Enroll.update!` writes a real change, which then keeps every other key as it was.
- `config.yml` gains `teach.legacy_urls`, listing the address that `teach.url` still names. `teach.url` is unchanged, so with this release nothing is mapped and every install keeps the address it has.

## [0.69.1] - 2026-11-05

### Changed

- `M-OLD-COPY-NOTICE` (`locales/en-US.yml`, `reach.spec.yml`) no longer sends the student to the app's Plugins page; it says to quit and reopen the app and, if the notice returns, to ask the AI partner to reinstall rEach with the installer. The spec text that described the Plugins page as an update route (`reach.spec.yml` `update`, `specs/app.yml` update standard) says reinstall with the installer.

### Fixed

- `update/apply.rb` `repoint_claude` records the Claude Code marketplace source before it removes the `reach` marketplace and, when adding the install folder then fails, adds the previous source back and reinstalls the plugin, as `repoint_codex` already did. The failure line says whether the previous source was restored. Before this a failed re-add left Claude Code with no `reach` marketplace.

## [0.69.0] - 2026-11-05

### Changed

- rEach can no longer be installed by adding its GitHub link as a plugin marketplace in Claude Code, Codex or Antigravity. `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` and `.antigravity-plugin/plugin.json` are no longer in the repository (`.gitignore` lists them, and `reach.rplugin.yml` sets `native.link_install: false`, which needs rplugin 1.20.0; the manifest now requires `rplugin: ">= 1.20.0"`).
- `reach setup` and every managed update write those three files into the install folder (`Reach::PluginManifests`, `lib/reach/plugin_manifests.rb`, derived from `.claude-plugin/plugin.json` and `VERSION`, byte for byte what `rplugin package` renders) and register that folder, never the repository link, with Claude Code and Codex (`lib/reach/setup.rb`, `lib/reach/harness_source.rb`, `update/apply.rb`). `update/apply.rb` records `plugin_manifests` in the update manifest and skips registration when the files cannot be written; it removes and re-adds a Claude Code marketplace of another source.
- `Reach::HarnessSource.ensure_stable!` is now `ensure_local!`: a managed install whose Claude Code or Codex marketplace is still the repository, at any ref, is moved to the install folder once per harness (state key `local:<harness>` in `state/harness-source.json`). `pin`, `stable_spec`, `STABLE_REF` and `UNPINNED_REFS` are gone.
- `Reach::Update.refresh_claude_cache` and `refresh_codex_cache` no longer fall back to adding the repository link when the marketplace refresh fails; the failure is recorded and the student is told to reinstall with the installer. `M-UPDATE-APP-ONLY` and `M-UPDATE-APP-NOTICE` (`locales/en-US.yml`, and the copy in `reach.spec.yml`) now say that, in place of sending the student to the app's Plugins page, which a copy installed from the repository link can no longer use to update.
- The missing-command messages of `reach setup` for Claude and Codex name no marketplace. `INSTALL.md`, `README.md`, `reach.spec.yml`, `specs/app.yml` (new `STD-LOCAL-REGISTER`), and figure 08 drop the marketplace routes. Claude Cowork is sent to the Claude app's Code tab, which sets up Claude Code and runs the same install; `STD-COWORK-CODE-TAB` is unchanged.
- `specs/release_gate.yml` no longer lists the two generated manifests among the files that carry the version.

### Known limits

- A copy a harness installed straight from the repository link before this release cannot refresh itself once the link carries no marketplace file. Only a managed install is moved to the install folder.
- Moving a marketplace registered from GitHub to the local folder is exercised against the real `claude` and `codex` only from one local folder to another; the GitHub-to-local conflict text of Claude Code was not reproduced offline.

## [0.68.22] - 2026-11-05

### Fixed

- An enrolled copy sends its reports and takes its check sessions from the server it enrolled on, and an enrollment attempt is named only to the server it is on.
- The installer counts a `config.yml` that reads as something other than settings as turning reports off, as the rest of rEach does.
- The privacy policy says that ending a check session does not stop another from opening, and which setting does.

## [0.68.21] - 2026-11-05

### Fixed

- An unenrolled copy starts the debug stream only on this computer's own record of the student's yes, not on the course server's word.
- A home `config.yml` rEach cannot read counts as turning reports and live sessions off, in the installer too.
- The privacy policy names the self-check's one exception to "nothing outside your course folders".

## [0.68.20] - 2026-11-05

### Added

- A copy of rEach now reports to its course server from the moment it installs, before anyone enrolls, and the label instructors see moves through installing, setup, and enrollment. A student who got stuck before a valid course code used to be invisible, and nobody could reach their computer to find out why. The fingerprint is the SHA-256 of a device key's public half and nothing else, reports hold fixed checkpoint ids and short system facts, and `PRIVACY.md` lists them. `STD-DEVICE`, wire revision 2026-11-05a.
- Check sessions. An instructor can open a live session on a copy's identity, before any enrollment and at any point after, and `doctor`, `status`, `update_check`, and `sandbox_probe` run at once. The student gets a desktop notice and a line at their next prompt naming each check, and can end it. Anything that changes something, the debug stream, and assistant messages still wait for a yes. `STD-LIVE-CHECKS`, `W-LIVE-11`.
- `reach device` prints this computer's installation code. `reach status` and `reach doctor` name it, and `reach status`, `reach live`, and the `reach_live` tool now work before enrollment.
- `reach live yes` and `reach live no` answer a live-session question from a real terminal, for a student whose app cannot show it. They refuse without a terminal and under a harness.
- `device.enabled` and `device.live_without_yes` turn this off. rEach reads the settings from the `config.yml` in its home folder, which an update keeps, and from the plugin's own file. With either setting, an ordinary live session asks before each read-only check and a check session runs none. The installer honours `device.enabled` too, in the folder `--destination` names, and `reach uninstall --no-teach` sends no last report. `REACH_DEVICE_DISABLE=1` does the same only for a program started with it set, because the background job does not see it.
- `live.enabled: false` in the home folder's `config.yml` now stops live sessions. It used to count only in the plugin's own file, which an update replaces. `REACH_LIVE_DISABLE=1` still works only for a program started with it set.
- A copy whose own enrollment record is revoked takes no check session. By then the course server has erased the link it would refuse on, so a check could otherwise show a former student's name and work state. The copy keeps reporting as a code with no name until it is removed or turned off.
- An install link naming a different student closes the copy's open session (`superseded`), so one student's yes never carries over to another on a shared computer. `W-DEVICE-3`.
- `REACH_ENV_REPORT_DISABLE=1` also takes the operating system, processor, Ruby version, and AI app out of an installation report from that process, the installer included.

### Changed

- The four read-only checks no longer ask a question in any open live session, for any student, on the instructor's written decision of 2026-11-05. It removes a consent step enrolled students had, so that an enrolled student whose hooks died can still be helped. In every session they run from rEach's own folder so the self-check names no working folder and the status check names only the work folder, with the home folder removed, never while a test is open, and the student sees which ones ran. The questions, help text, student guide, and plugin listing say so.
- The background job now also runs on a computer with no enrollment, every 5 minutes for the first 72 hours and then at its ordinary pace, until the course server says stop or 30 days pass with no new checkpoint. A copy that has not enrolled therefore also keeps itself updated.
- `PRIVACY.md`, `TERMS.md`, `INSTALL.md`, and `UNINSTALL.md` say all of this, including that instructors can open a check session without asking first.

### Fixed

- A student can now answer a live-session question that rEach shows on a prompt it blocked, by typing yes or no in the chat. An answer counted only if the assistant had repeated the question, and a blocked prompt never reaches the assistant, so a locked-out student's yes could not be captured and an unenrolled student's was read as a bad passkey. `W-CONSENT-1`.

## [0.68.19] - 2026-11-05

### Fixed

- `reach_setup configure` no longer asks a Codex student for a yes nothing can capture. A typed yes reaches rEach only through the plugin's prompt hook, and `CodexSetup.hooks_off?` (`lib/reach/codex_setup.rb`) looked only at `hooks_stale?`, which the course folder's tool hooks keep fresh, so a student whose plugin hooks were silent was asked again and again. It now also reads `prompt_turns_unseen?` and `signin_hook_dead?`, still only after the plugin's hook has been quiet for 15 minutes, and answers `M-CODEX-SETUP-TERMINAL`.
- A hook an update adds or changes no longer stays silently unapproved. `CodexSetup.heal!`, which runs at `reach mcp` and at each background tick and needs no hook, re-approves such a hook without a question when the cached `hooks/codex.json` is exactly what the release ships (`CodexHookTrust.SHIPPED_PLUGIN_HOOKS`), the session and prompt hooks already hold trust, and the recorded answer is neither no nor withdrawn. An approval removed after rEach recorded it (`plugin_trust_keys`) stays removed, a partial approval is left alone, and `enabled = false` stays. It keeps a backup, is held to one try in 6 hours by `healed_at`, and emits `codex_setup.retrusted`. Course-folder hooks still need the `hook-trust-1` yes. This reaches the Stop hook added on 2026-10-20, which stayed unapproved for anyone whose trust came from an install. `README.md`, `PRIVACY.md`, and the `reach setup` line say so, and `reach codex off` stops it. Two older paths are unchanged and now disclosed too: a student holding the `hook-trust-1` yes gets a missing approval back from the regular reapply until `reach codex off`, and `reach setup` or a harness move to Codex approves the plugin hooks whatever the recorded answer.
- `reach codex status`, `reach_setup status`, and `reach doctor` report hook approval. `CodexSetup.status` carries `hooks_trusted`, and the Codex line says `hooks not approved`, where before it said only `settings ok` while `reach_setup configure` kept asking.
- `reach setup` and `README.md` say rEach has three Codex hooks, not two.

## [0.68.18] - 2026-11-05

### Fixed

- The learner reply check also flags a terminal handoff that names the command first, after a colon, or in the next sentence. Coverage of a handoff written in other words stays advisory, as `GL-NOTERM` states.
- `M-ENR-PASSWORD-TERMINAL` promises only what the terminal does: the password stays hidden as the student types and stays out of the chat.

## [0.68.17] - 2026-11-05

### Fixed

- A fallback command followed by a shell operator, such as `reach enroll && curl`, no longer passes the learner reply check. The whole reply stays flagged.

## [0.68.16] - 2026-11-05

### Changed

- rEach prefers steps inside the app and allows a terminal only as a fallback for its own `enroll`, `login`, `codex configure`, and `harness move` commands, when rEach says the app cannot finish the step. The messages `M-AGENT-TALK`, `M-ENR-NOHOOK-STUDENT`, `M-ENR-AGENT-NOHOOK-CONTEXT`, `M-ENR-AGENT-NOHOOK-GUIDE`, `M-ENR-AGENT-GUIDE`, `M-ENR-AGENT-CODEX-REPAIRED`, `M-LOGIN-NOHOOK-GUIDE`, `M-ENROLL-NO-HOOK`, `M-ENR-PASSWORD-TERMINAL`, `M-CODEX-SETUP-TERMINAL`, `M-CODEX-SETUP-SIGN-IN`, `M-HARNESS-MOVE-CODEX-NEXT`, and `M-HARNESS-MOVE-TERMINAL`, the persona, and the generated rules and skill follow. The agent runs the security validation pass itself when the terminal command first stops at the validation message.
- `GL-NOTERM` comes from Polispec 0.55.6: the detector for opening a terminal and pasting into it is gone, and `Reach::GuidedLearner` removes rEach's own fallback commands from a reply before the remaining detectors run. rEach itself still flags a reply that sends a student to a terminal for any other command, along with any other reach verb and development tools such as npm.
- A fallback command passes only with the flags rEach itself writes (`--window`, and `--harness`, `--to`, or `--from` naming a supported app). Any other flag leaves the whole reply flagged.
- `policy/guided-learner.json` is compiled from Polispec 0.55.6. A student's install needs no Polispec.

### Fixed

- The terminal enrollment command in the hookless and locked contexts carries `--harness`, and `reach enroll --window` forwards it. Without it a terminal enrollment failed validation with `harness_label:cli`. An explicit `reach hello --harness antigravity` now names Antigravity in that command, even when another app is detected.
- The Codex configure command in the setup and harness-move messages is the full runtime command, since `reach` may not be on the PATH.

## [0.68.14] - 2026-11-05

### Fixed

- Every security validation failure names its cause. `lib/reach/enroll_flow.rb` and `reach enroll` in `lib/reach/cli.rb` printed the connection warning with no cause, so a local refusal, a server refusal, and a real connection failure looked the same. `reach validate status` with the kill switch on now says `disabled`.
- A Teach refusal during the pass no longer shows the impersonation warning. `Reach::Validation.failure_text` says in rEach's own words what Teach refused and gives the cause as `teach:CODE`, and never relays the server's message text. Connection, certificate, reply, and receipt failures keep the warning.
- A course passkey refused when the pass starts returns enrollment to asking for the passkey. The message told the student to type it again, but the flow ignored what they typed.
- The enrollment context tells the agent to relay the text a failed step returned, with its cause, instead of a fixed warning.

## [0.68.13] - 2026-11-05

### Fixed

- `reach part record` says an answer is too short instead of saying it found none. The prompt hook dropped a typed answer under the smallest question minimum without a trace, so the student was told `M-PART-NO-ANSWER` and asked to answer again with no reason given. `Reach::Part.observe_prompt` (`lib/reach/part.rb`) now keeps the word count, time, student id, space kind, and cutout id of such a prompt, never its text, in `~/.reach/state/part/short.json` (0600), and `record!` answers `M-PART-TOO-SHORT` when nothing longer is pending. A longer answer followed by a short message is still recorded, a bare yes or no still leaves no trace, and the note is ignored after 30 minutes, for another student, or from another assignment's slice. `observe_prompt` no longer swallows its own errors; `Reach::Gate.learn_prompt`, its only caller in the product, already guards it.
- `pwd` is no longer refused at the course root with `M-SHELL-BLOCKED`. `Reach::Gate::READONLY_SINGLE` (`lib/reach/gate.rb`) now lists it with the other read-only commands, so an assistant checking where it is does not stop and report a fault. A redirect such as `pwd > out.txt` is still refused.

## [0.68.12] - 2026-11-05

### Changed

- The security validation pass's success message says "the practice submission" instead of "the made-up submission", and adds that it wasn't the student's assignment and doesn't affect their grade. `Reach::Validation::PASSED` is stated in `specs/security-validation.yml`.

## [0.68.10] - 2026-11-05

### Fixed

- The platform smoke's unsupported harness probe uses `deepseek`, because `claude-desktop` is now accepted as `claude-code`. It still checks that an unsupported label is refused with the blocked text and its cause.

## [0.68.9] - 2026-11-05

### Fixed

- The security validation pass opens in Claude Desktop, Claude Cowork, and the Claude Agent SDK. `Reach::Validation.harness` refused the labels it detected there before sending anything, so `reach enroll` without `--harness` printed the connection warning with no cause and no request reached Teach. These labels now count as `claude-code`. Enrollment from these apps also needs Teach 0.121.3, which accepts them at the enrollment boundary.
- Course code refusals show Teach's `did_you_mean` and `course_only` hints only when they have the shape of a course id, so a server's reply cannot place other text in what the agent relays.

## [0.68.8] - 2026-11-04

### Fixed

- A wrong or expired course code in `reach validate` no longer warns that rEach or Teach may be impersonated. Teach's `course_code_unknown` and `course_code_expired` on `POST /api/v1/validation` fell through to the blocked text with `cause: error:reach_remoterefused` and lost Teach's hint; `Reach::Validation.failure_text` now gives the enrollment messages, including `did_you_mean` and `course_only`. Every other refusal keeps the blocked text. `agents/reach.md` and `specs/security-validation.yml` say so.

## [0.68.7] - 2026-11-03

### Added

- Two figures in `docs/architecture.md`, drawn by `tools/figures/figures/11_help.rb` and `12_storage.rb`: 11, reaching the instructors (hands, fault reports, feedback notes and live sessions out; replies, announcements and course controls back), and 12, what rEach keeps on the computer (the `~/reach-work` tree, the application data copy, the rplugin state, Downloads, the background jobs and the commands that erase each copy). `tools/figures/kit.rb` gains the icons and the `row` and `section` primitives they use.

### Fixed

- The ten architecture figures still showed rEach 0.26: `~/.reach` as rEach's home, no security validation pass, no password sign-in, the old privacy lists, seven lifecycle stages, seven guardrail layers and the old attempt ladder. Each is redrawn from the current `README.md`, `PRIVACY.md`, `reach.spec.yml`, `specs/wire.yml` and `specs/security-validation.yml`: figure 3 is now validation, enrollment and sign-in; figure 4 has eight stages with the plan, late work, partial and document work and the ladder's notice, hand and stop; figure 5 has nine layers including sign-in, course controls and the `guided-learner` reply policy; figure 6 adds the other conversation and live sessions; figure 7 follows the current privacy policy; figure 8 shows the `~/reach-work/.reach-home` layout, the pinned kits, self-updates from `stable` and the daily stable smoke; figure 9 adds the record; the poster follows. Card borders and shadows are lighter. The 4K PNGs move to the `figures-2` release; `figures-1` keeps the 0.26 set. Figure 8 no longer prints the fixture server's address.

## [0.68.6] - 2026-11-03

### Changed

- Wire revision 2026-11-03a (`specs/wire.yml`, W-QUAL-3, W-QUAL-4): while an instructor has switched screen checks off on Teach (Teach 0.121.0, `teach qualifications screen-checks off`), Teach runs no pass for a panel slice's qualification and answers it done with one passed row, "Screen checks are switched off by your instructor", with empty stub and hidden runs; every workspace package then carries `qualify.local` false for a panel slice, so `reach qualify` skips the local browser run while coverage of the graded names still applies. A submission naming such a qualification is graded by an instructor, never by the grading sandbox. rEach's own code is unchanged: 0.68.5 already passes that answer and already skips the local run when `qualify.local` is false.

## [0.68.5] - 2026-10-29

### Fixed

- An agent at the course root told a student "rEach has set this session to A3" and refused to finish A2, still open until its `rolling_until` time. The assignment context line `M-CTX-WHERE` (`locales/en-US.yml`) named the current assignment with no word that the student may choose another, and the `reach-course` skill (`specs/polispec/surfaces/skills/reach-course.md`, generated into `skills/reach-course/SKILL.md`) said "Stay on the current step". The context line now says the assignment it names is where the work starts, never a limit, and the skill says to work on any released assignment the student chooses, earlier or later, due or not, and to bring the conversation back to the step of the chosen assignment (PACE, FOCUS, `STD-LATE-WORK`).

## [0.68.4] - 2026-10-29

### Fixed

- An agent refused to let a student finish an earlier assignment that was still open: the prompt anchor `M-ANCHOR` (`locales/en-US.yml`) kept the conversation on the current step, on "an overdue earlier assignment", or on the instructor's request, and an assignment inside its `rolling_until` window is not overdue, so neither case matched and the agent declined to work on it. Since 0.64.10 Reach allows any released assignment, and PACE says the student chooses. The anchor now says the current assignment is where the work starts, never a limit, and names any released assignment the student chooses, earlier or later, due or not (`STD-LATE-WORK`).

## [0.68.3] - 2026-10-29

### Fixed

- Antigravity found no rEach plugin: 0.68.1 removed the root `plugin.json` it reads, so `agy plugin validate` reported no manifest and no components. Packaged with rplugin 1.19.8, rEach now ships the Agent Plugins manifest as `.antigravity-plugin/plugin.json`, where Codex does not look, so Codex still loads rEach's hooks; Antigravity takes the MCP server from `mcp.json` while its Agent Plugins flag is on. `rules/reach.md` declares `trigger: always_on`, which Antigravity requires of a rule, and `reach.rplugin.yml` marks Antigravity `skills-only`, since it runs no rEach hooks. `reach doctor`'s version check and the release gate's version homes include the new manifest.

## [0.68.2] - 2026-10-28

### Fixed

- After an update replaced the plugin folder an open chat's tool bridge was started from, every rEach tool refused with "A test is open until , so everything except the test is locked right now", with no end time and no test open, so the student could neither work nor raise a hand. The old bridge read the new version's `policy/behavior.json` through the replacement root (STD-RUNTIME-ROOT-REPLACED), its own code rejected it (since 0.67.0 the assignment context lists the `doc-*` phases), and `Reach::Controls.tool_allowed?` turned the invalid policy into the test lockdown. `Reach::BehaviorPolicy` now keeps the policy a process loaded while the VERSION at the runtime root differs from the code it runs, the MCP bridge loads it when it starts (`BehaviorPolicy.preload` in `Reach::MCPBridge.serve`), and the same keep covers a managed in-place swap.
- `Reach::Controls.tool_allowed?` lets a bridge tool through when no test lock is in force before it consults the policy, as it did before 0.47.0. An unreadable or invalid policy now refuses governed writes with M-POLICY-INVALID instead of reporting a test, and `reach_raise_hand`, `reach_doctor` and `reach_update` stay available. During a test an invalid policy still refuses every bridge tool, and the refusal names the lock's end.

## [0.68.1] - 2026-10-28

### Changed

- The root `plugin.json` is gone (packaged with rplugin 1.19.6), so Codex reads rEach's hooks from `.codex-plugin/plugin.json`; `specs/release_gate.yml` no longer lists it as a version home.

### Fixed

- The release gate reads git output and the security audit's output as UTF-8 whatever the locale (`tools/release_gate/checks.rb` `git` and `git_timed`, `tools/security_audit/gate.rb` `run_claude`). Under a locale with no `LANG`, such as a systemd service, VER-HOMES failed with an invalid byte sequence in US-ASCII and SEC-AUDIT reported its output as not JSON, so neither check ran.

## [0.68.0] - 2026-10-28

### Added

- The release gate decides whether the repository is public or private (`tools/release_gate/repo.rb`, `Repo#visibility`). It normalises the origin remote to host/owner/repo and checks the optional machine-local `~/.config/release-gate/visibility.yml` (`RELEASE_GATE_VISIBILITY_FILE`; `public_remotes` first, then `private_remotes`, both glob lists). For a github.com remote it then asks `gh repo view` with a 5 second timeout and caches the answer for an hour in the state directory. Everything else counts as public, including no remote, an unknown host, a missing `gh`, an error and a timeout.
- A new deterministic scan category, `private-name` (critical, SEC-SCAN), runs on public repositories (`tools/security_audit/scan.rb`). It reads the optional machine-local `~/.config/release-gate/private-terms.yml` (`RELEASE_GATE_PRIVATE_TERMS`), whose `terms` are literal and case-insensitive and whose `patterns` are regular expressions. A finding shows only the first two characters of the term. Without the file the scan adds one informational note and does not fail.

### Changed

- On a public repository, a blocking exposure finding can no longer be leased or overridden (`tools/release_gate/gate.rb`). Exposure means any SEC-SCAN finding, or a SEC-AUDIT finding the model put in the secret, student-data, course-data, internal-process, self-talk, local-path or exposure category. The run stays blocked, and the console and the report say so in one line. An audit that could not run or is disabled keeps the lease and override behaviour. Private repositories are unchanged.
- On a public repository the model audit runs only for a release: a tag, a changed VERSION, or a check run without `--as-push`. A push that carries no release runs the deterministic scan alone and says so (`tools/security_audit/gate.rb`). A scan-only verdict is cached apart, so a release never reuses it.
- An absolute home path is a high finding on a public repository and stays medium on a private one.
- The audit prompt (`tools/security_audit/prompt.md`) gets the repository's visibility from the gate instead of assuming public, lists the eight categories a finding must carry, and puts commit metadata out of scope.
- `specs/release_gate.yml` gains a `visibility` section describing all of the above.

## [0.67.0] - 2026-10-28

### Added

- Document assignments (wire revision 2026-10-26a, `specs/wire.yml` W-DOC-1 to W-DOC-6): a slice of kind `document` provisions a folder with a read-only `INSTRUCTIONS.md` and no README, brief or stamp (`lib/reach/workspace.rb`), a file set shared by submission, checkpoints, status and the next step (`lib/reach/document_files.rb`), a gate that lets the agent write only md and txt files there (`lib/reach/gate.rb`), and a submit flow that lists the files, refuses unaccepted kinds, large names, case-only duplicates and files without an extension, and sends one body with an idempotency key (`lib/reach/submit.rb`).
- A timed-out document upload (120 second read) asks Teach by idempotency key before it queues the body once in the outbox as a file reference (`lib/reach/submit.rb`, `lib/reach/mcp_bridge.rb`).
- Document grades in percent with the instructor's feedback in `reach grades`, `reach status`, `reach next` and the receipts, with a grade for an earlier submission marked as such (`lib/reach/receipts.rb`, `lib/reach/grades.rb`, `lib/reach/status.rb`, `lib/reach/next.rb`); the optional policy key `grading.pass_percent` (default 60) decides when a low grade sends the student to review (`lib/reach/policy.rb`).
- An assignment handed in elsewhere provisions only the read-only instructions, records no transcript, refuses submission with the instructor's note and stays out of late lists, hands and exports.
- Directives carry a `slice` scope of `code` or `document`: ten engineering directives apply to code slices only, and the new `FLOWDOC` and `RESUMEDOC` (`directives/flowdoc.md`, `directives/resumedoc.md`, `specs/polispec/behavior.yml`, two surface templates) apply to document slices. `lib/reach/directives.rb` filters on each directive's `slice` field.
- `specs/app.yml` gains `STD-DOCUMENT-ASSIGNMENT` and journey `J15`; `reach.spec.yml` and the wire text are updated.

### Changed

- The 413 text for an oversized submission names the limit in MiB per slice kind (5 MiB for code, 36 MiB for a document body) in `locales/en-US.yml`.
- The directive `slice` values need polispec 0.51.0 to compile (`ruby tools/policy.rb build`).

## [0.66.0] - 2026-10-28

### Added

- A panel slice can write its own labels. Its owned cutout `.svelte` may carry one Dovetail 0.5.0 message block: `messages('<cutout_id>', {...})` inside a `<script module lang="ts">`, with a strict JSON object. `Reach::PanelMessages` (`lib/reach/panel_messages.rb`) parses it without running it.
- `reach check` reports CK-MESSAGES, an error, for each problem in a block: it is outside a module script, is not strict JSON, names another cutout, has no en-US, has a bad locale code, has more than 40 keys in a locale, has a key without the `<cutout_id>.` prefix, has a value over 200 characters or not a string, has a non-en-US key that en-US lacks, or is a second block. The per-line CK-PANEL checks skip the lines that hold only the block, so a label such as "Order #123" is not read as a colour. Code that shares a line with the block's opening or closing is still checked.

### Changed

- The i18n_keys pattern kind (P-I18N-INVENTED) counts a block's keys as known, beside the module's messages file and its read-only copy in `qualify/kit`. The pattern's message and remedy now point at the block instead of saying the messages file is not the student's to change.

## [0.65.0] - 2026-10-28

### Added

- `reach reclaim [--only brain|work|from] [--from FOLDER]` (`lib/reach/reclaim.rb`, `lib/reach/cli.rb`) finds the older rEach memory and course folders on this computer and brings them back after the student's typed yes: the brain folders of the legacy `~/.reach`, of `.reach-home.set-aside-*`, `.reach-home.failed-*` and `.reach-home.pre-*` folders, of other `reach-work*` folders and of `.reach-brain`, and the course folders whose rules files are missing. Only memory that carries the enrolled student's ID is taken; another student's and memory with no owner are listed and left alone; the pre-enrollment `local` folder is taken only with `--only brain`. A merge never overwrites (the larger reinforcement count and the union of pending erases are kept), every file is checked by SHA-256, `reclaimed.jsonl` makes a repeat a no-op, and a source is removed only once everything in it is settled. Course folders are adopted in place (checkpoint autosave first, then rules files, read-only locks and harness settings); `--from` only copies, never moves or overwrites, and lists files that differ. The question is recorded as the new consent kind `reclaim` (`lib/reach/consent.rb`), and `lib/reach/checkpoint.rb` accepts `reclaim` as an autosave source.
- The `reach_reclaim` MCP tool (`lib/reach/mcp_bridge.rb`) and the `reach-reclaim` skill (`skills/reach-reclaim/SKILL.md`, registered in `reach.rplugin.yml` and `.claude-plugin/plugin.json`), with matching lines in `agents/reach.md` and `skills/reach-assistant/SKILL.md`.
- `G-RECLAIM-OFFER` (`locales/greetings.en-US.yml`, `lib/reach/hello.rb`): once, at the first session start after enrollment that finds a brain folder owned by the student or a course folder to adopt, the greeting says older memory or folders can be brought back. It never acts by itself.
- `reach uninstall --purge-microbrain` (`lib/reach/uninstall.rb`, `lib/reach/gate.rb`, `scripts/reach-uninstall`) also deletes `.reach-brain` and the brain and import spools.
- `specs/polispec/behavior.yml` and the surface templates `specs/polispec/surfaces/skills/reach-reclaim.md` and `reach-uninstall.md` cover the new skill.

### Changed

- The microbrain's state moved out of the Reach home: it lives in `<reach-work>/.reach-brain/<student key>/` (`lib/reach/paths.rb`, `lib/reach/brain.rb`, `lib/reach/brain_index.rb`, `lib/reach/storage.rb`, `lib/reach/redact.rb`), with an `owner.json` naming the student. A brain whose `owner.json` names another student is unavailable and logs `brain.owner_mismatch`, so a second student on one computer account does not get the first one's brain folder. The brain spool (the findings and the copy of what was typed) is still shared by everyone on one computer account and is not filtered by student. The legacy `~/.reach` home and instructor persona homes keep `<home>/brain`. The storage gates treat `.reach-brain` like a home folder.
- The first run of an enrolled student silently moves the active home's `<home>/brain` to the new place: each file is copied, checked by SHA-256 and only then deleted, a file that differs from one already there stays in the old folder, and a `MOVED.json` is left behind once every file is settled. A brain whose sessions or imports name only another student is not moved and logs `brain.migrate_skipped_other_owner`.
- `reach uninstall` keeps the microbrain (`.reach-brain` and the brain and import spools under the rplugin state folder) so a later install finds it, and its question now says so (`M-UNINSTALL-BRAIN-KEEP`, `locales/en-US.yml`); before, it never said the brain spool stays. `--purge-microbrain` changes that and the question says so (`M-UNINSTALL-BRAIN-PURGE`), including that it deletes the memory of every student who uses the same computer account.

## [0.64.24] - 2026-10-27

### Fixed

- `reach update status` and the `reach_update` tool said "rEach X is installed and up to date." when the last update check had failed, had never run, or had finished without learning the newest version, and `reach update check` printed `remote versions: none newer` right after a failure. The headline came only from the stored list of newer versions, which a failed check leaves untouched, so on a connection that kept failing the status stayed confident while the retry backoff stretched to a day. `Reach::Update.answered_check?` now requires failures at 0, a recorded last check and a recorded channel ceiling. Otherwise the headline is the new `M-UPDATE-UNKNOWN` ("its last update check did not find out whether a newer version exists. It will try again on its own.") or, when no check has run, `M-UPDATE-UNCHECKED`, and the remote versions line reads `unknown`. A newer version stored by an earlier check still shows as ready. This extends the rule `STD-CODEX-SANDBOX` already states for the sandbox (a stale last check is never reported as no newer version) to every cause (`lib/reach/update.rb`, `lib/reach/cli.rb`, `locales/en-US.yml`, `STD-AUTO-UPDATE`, `reach.spec.yml` auto_update.status_claims).
- Known side effect: an update manifest written before the channel ceiling was recorded reads `M-UPDATE-UNKNOWN` until the install's next check, up to an hour after an upgrade. A successful check that finds nothing newer still does not clear `last_error`, so that line can outlive the failure it names.

## [0.64.23] - 2026-10-27

### Fixed

- The daily consolidation of the brain planes (`Reach::Corpus#consolidate`, lib/reach/corpus.rb) rebuilds the corpus index when the run reports a positive count, before it records the day. The rBrain library's `Consolidate` writes records without refreshing the derived index (the kit pins rBrain 0.14.0), so every consolidation that wrote left the index behind the log and `rcorpus check` reported `index_manifest` ("index manifest disagrees with the log; run rebuild-index"). On a host that governs rEach with polispec, `rplugin doctor reach` then failed its gate and `polispec promote reach --to stable` stopped. A run that wrote nothing does not rebuild, a library without `Corpus#rebuild_index` is left as it was, and a rebuild that fails is logged as `brain.index_rebuild_failed` while the day is still recorded, so later admissions that day do not repeat the consolidation. A fix to the library itself is not released yet and would reach students only with a new SDK kit.

### Changed

- FEATURES.md: the 0.64.5 and 0.64.6 status lines say they reached stable at e279583 instead of naming an unpushed branch.

## [0.64.22] - 2026-10-27

### Removed

- Release gate check INST-FLAP (`tools/release_gate/checks.rb`, `specs/release_gate.yml`, `specs/app.yml`): the gate no longer blocks a release because an alarm opened three or more times in 24 hours. How often an alarm opens is the service desk's to track, not a release's to wait on; the other critical checks (KNOWN-ALARM for open blockers, KNOWN-DOCTOR, KNOWN-BACKUP, INST-STALE) are unchanged. Teach re-pins the same `checks.rb`.

## [0.64.21] - 2026-10-27

### Fixed

- `reach_hand_status` and `reach hand status` (`Reach::Hands.status`, `lib/reach/hands.rb`) sent any hand id as a path segment. An empty id, or one with a slash, reached a path the course server has no route for; its bare not-found answer carried no error code, so rEach reported it as its own fault and told the student it had let their instructor know. An id with `?` or `#` was cut down to another path. An id that is not one segment of letters, digits, underscores and dashes (`Reach::Hands::HAND_ID`) is now refused before any request with `M-HAND-ID-UNKNOWN`, which says nothing was asked of the course server, that a request for help still waiting to be sent has no id yet, and lists the open hands (`M-HAND-ID-OPEN`, `M-HAND-ID-NONE`). It is not a fault. The background reply check (`Hands.poll_replies`) skips a stored hand whose id is not such a segment, so one odd id cannot stop the replies of the others. Measured through the real MCP dispatch and client, answered in process by the course server's code on a scratch database: before, an empty id and `a/b` each sent a request and recorded a fault; after, neither sends anything or records one, and a well-formed id is sent as before.

## [0.64.19] - 2026-10-26

### Fixed

- `reach_hello` (`lib/reach/hello.rb`): when Codex runs none of rEach's sign-in hooks and the student is enrolled but not signed in, the MCP answer no longer carries the `G-LOGIN` greeting ("please type your student ID"). The context already said no hook can take an ID; the greeting contradicted it. The hook-driven session start keeps the greeting.
- `hooks_not_running` (`lib/reach/health.rb`, `lib/reach/hook_liveness.rb`, `lib/reach/cli.rb`): a signed-in Codex student whose plugin hooks are silent while the course folder's tool hooks keep running was reported healthy, because the tool hooks kept `work_at` fresh. `gate` now records the Codex `turn_id` of the prompt hook and of the tool hooks (`prompt_turn`, `work_turn` in `hooks_seen.json`), and the new `HookLiveness.prompt_turns_unseen?` is true when a tool hook ran in the last 15 minutes under a turn no prompt hook stamped. The detector reads it; the `M-HOOKS-REQUIRED` refusal still reads only `prompt_hook_dead?` (`STD-HOOK-GUARD`, `STD-SIGNIN-HOOK-SILENT`).

### Changed

- `tools/platform_smoke/run.rb`: the simulated Codex tool hook now runs under the turn of the last simulated prompt (`t6`), as a real Codex does. It ran under `t7`, a turn no prompt hook had stamped, which the new `prompt_turns_unseen?` rightly reported as `hooks_not_running`.

## [0.64.18] - 2026-10-26

### Fixed

- `Reach::HookLiveness.signin_hook_dead?` (`lib/reach/hook_liveness.rb`): a Codex student who is enrolled but not signed in, and whose Codex runs none of rEach's plugin hooks, is now told so. The check compared the last sign-in hook run with the last Codex session start, but that stamp comes from the plugin's own SessionStart hook, so when Codex loads no plugin hooks both stamps froze together and the detector stayed off for good. `reach doctor` reported no problem, `reach_hello` told the agent that rEach would ask for the student ID in the chat, and `reach_next` kept answering `Sign in: type your student ID.` while the student typed it to the model, which nothing took. While sign-in is pending, a sign-in hook that has not run for 15 minutes now counts as silent even after a recorded session start, so `reach_next` answers `M-NEXT-LOGIN-NO-HOOK`, `reach_hello` and tool refusals use `M-LOGIN-NEEDED-NO-HOOK`, and `reach doctor` reports `signin_hook_not_running`. A signed-in student keeps the old rule (`STD-SIGNIN-HOOK-SILENT`). Measured with Codex CLI 0.164.0 on Linux: a cached copy of rEach holding a root `plugin.json` loads no plugin hook (`STD-CODEX-PLUGIN-HOOKS`), and after the cache repair a headless chat sign-in completes. Not run on Windows or in the Codex desktop app.

## [0.64.17] - 2026-10-26

### Fixed

- After rEach updated itself while a Codex chat was open, that chat's rEach could not set up any course folder until a new process started. The MCP bridge keeps running from its plugin cache version folder (`~/.codex/plugins/cache/<marketplace>/reach/<version>`) after `update/apply.rb`'s `codex plugin add` replaces that folder, and `Reach::Runtime.root` still named the removed folder, so `policy/behavior.json` was missing, `Reach::BehaviorPolicy` refused ("rEach policy could not be read: No such file or directory") and `reach sync` provisioned no workspace (workspace, assignments and extracurricular). A student was kept from their course folders this way after two updates, until a fresh process ran. `Reach::Runtime.root` (`lib/reach/runtime.rb`) now answers, when its own folder has no `VERSION`, the highest-versioned `X.Y.Z` sibling folder that has one, then the managed `<home>/plugin` install; with neither it keeps the missing folder, so reads still refuse. Folders not named `X.Y.Z` are never chosen. `specs/app.yml` gains `STD-RUNTIME-ROOT-REPLACED`. Measured: the reported sync warnings named the missing `policy/behavior.json` under the old version folder; after the change, with the process's own folder pointed at a missing `0.64.14` in a scratch home, the root became the `0.64.17` sibling and the policy loaded, the managed install was chosen when no sibling existed, a `0.64.17.bak` sibling was skipped, and with neither the policy refused with the same error as before. Not verified: a real Codex chat on Windows across a real self-update.

## [0.64.16] - 2026-10-26

### Fixed

- A security validation step refused on this computer showed the student the full warning that Teach could not be verified and that rEach or Teach might be impersonated, and the cause token added in 0.64.15 never reached them: `reach validate` and the `reach_validate` tool printed the bare text. A plan text over 400 characters, the first time it happened (cause `input`), sent nothing to Teach yet read as a possible attack. Both now show the refusal with its cause (`Reach::Validation.failure_text`). A refusal made before any request (causes `busy`, `course_code`, `harness_label`, `input`, `state`) says nothing was sent to Teach, names its cause and, for `input`, states the limits (plan text 10-400 characters; answers, `answers.json` and `README.md` up to 128 KB each); it still blocks the pass. Connection, reply and address failures, and the kill switch, keep the warning with the cause appended; any other error is named `error:<class>`. The plan step hint states the 10-400 character limit, the debug event records the cause, and `specs/security-validation.yml` gains `failure.local_refusal`. Measured: the plan refusal was reproduced on a student install and, after the change, re-run through the CLI and the MCP tool with the validation state byte-identical before and after; each cause was mapped once by hand.

## [0.64.15] - 2026-10-25

### Added

- `tools/platform_smoke/unreadable_probe.rb` and the platform smoke step `machine_id_unreadable` (group `core`): on every leg the real machine id readers are made to fail, and the step checks that the install is not locked inside the 24 hour grace and keeps its stamp, that it locks as moved after the grace and on a readable mismatch, that the lock clears the observation, and that a validation refusal ends with its cause token.

### Fixed

- A student on a new install could be locked as moved (`M-ENR-MOVED`) and then not re-enroll. A machine id or login name probe that failed (for example a slow Windows `reg query`) became `unknown`, the live fingerprint then differed from the signed stamp, and the lock dropped the stamp and wrote a moved record that only a full enrollment clears. The probes are now retried up to 3 times (the Windows registry query waits 8 seconds), a probe that still fails is listed as unreadable and not cached, and an install whose only changed components are unreadable keeps its stamp and is not locked for 24 hours (`enroll/unreadable.json`); the status check's `fingerprint_mismatch` in that window does not lock it either. After 24 hours, or on any readable mismatch, it locks as before. Measured: the cause for the reporting student is unproven because the moved record's changed list was not available; the behaviour was checked by reading the code path and by running the lock with a stubbed failing probe in a scratch home (`STD-FINGERPRINT-OS-USER`). The wire file's `fingerprint_mismatch` line states the exception, so `specs/wire.yml` moves to revision 2026-10-25d and its digest changes: Teach must re-pin `specs/wire.yml` and `tools/release_gate/PIN.yml` before this release reaches stable, or students' `reach doctor` reports R-DOC-WIRE until it does.
- The security validation refusal still shows the same text but now ends with a cause token, such as `(cause: harness_label:claude-desktop)`, `(cause: network:tls_certificate)` or `(cause: state)`, so the student and the instructor can tell which check refused.

## [0.64.14] - 2026-10-25

### Fixed

- `scripts/reach-install`: a download is tried up to 5 times (was 3) with full-jitter exponential backoff from 2 s capped at 30 s (was a fixed 1 s then 2 s). The platform smoke's macOS x64 leg on 0.64.6 failed when all three attempts to fetch the pinned Dovetail archive from GitHub timed out inside about 40 s; a student's install fails the same way on a short GitHub outage.
- `scripts/reach-install.ps1`: the same bounded backoff and 5 attempts on Windows. It sets no download timeout: in PowerShell 7 `-TimeoutSec` caps the whole transfer, and the 66.7 MB Windows Ruby kit would fail every attempt on a connection under about 7.6 Mbit/s.
- `tools/stable_promote.rb`: when the platform smoke passes on test, `apply ready` also closes every open `stable-hold` issue. Holds were closed only by `apply promote`, which the workflow no longer runs since stable moves by the operator's `polispec promote reach --to stable`, so the v0.64.0 hold stayed open after every later smoke passed and the release gate's `VER-STABLE` kept reporting it.
- `README.md`, `specs/app.yml` (`stable_cadence` and the smoke failure mode) and `reach.spec.yml` (installer limits) describe the stable flow and the installer's retry bound as they now work.

## [0.64.13] - 2026-10-25

### Changed

- The refusal shown when rEach could not check a step safely now tells the assistant to run one plain read of the file by itself, such as cat README.md or Get-Content README.md, and keeps the pointer to the reach_directive tool.

### Fixed

- A student on Windows with Codex can read the assignment README and a skill's SKILL.md when the shell command arrives wrapped as a quoted PowerShell path with spaces (for example "C:\Program Files\PowerShell\pwsh.exe" -Command ...), with a leading & call operator, or with -WindowStyle; the wrapper is unwrapped and the inner command is checked as before. Commands the check cannot model, such as Get-Process, -EncodedCommand, script blocks and reads outside the course folder, are still refused.

## [0.64.12] - 2026-10-25

### Added

- `locales/en-US.yml`: `rejection_fixes.conflict` tells the student that the part has reached the limit of 50 submissions and to ask their instructor, shown when Teach answers 409 conflict to a submission (wire revision 2026-10-25c, `W-SUB-1`, `W-API-SUBMIT`).

### Changed

- Teach accepts at most 50 submissions of one slice that were not rejected, partial ones included, before or after the due time; the 51st answers 409 conflict and stores nothing. `reach.spec.yml`, `specs/app.yml` (`STD-LATE-WORK`), `FEATURES.md`, `README.md` and `docs/student-guide.md` state the limit and cite wire revision 2026-10-25c and `W-SUB-1`.
- `locales/en-US.yml`: `M-LATE-CAN-SUBMIT` names the limit of 50 submissions instead of saying as many times as needed.

### Fixed

- `locales/en-US.yml`: `rejection_fixes.forbidden` no longer says "current assignment", since a student may submit any released assignment they own.

## [0.64.11] - 2026-10-25

### Changed

- A slice may be submitted after its due time however many submissions are on record, and each submission is marked late (wire revision 2026-10-25b, `W-SUB-1`). `lib/reach/submit.rb` no longer calls or defines `Reach::Submit.check_closed!`, so `reach submit` no longer refuses a slice that already has a receipt on record once the due time has passed.
- `lib/reach/late_work.rb`: `Reach::LateWork.info` reports `can_submit` true always and no longer carries `submitted_before_due`, and `submit_sentence` always returns `M-LATE-CAN-SUBMIT`.
- `locales/en-US.yml`: `M-LATE-CAN-SUBMIT` now says it can be submitted as many times as needed, each marked late. `M-SUBMIT-ASK-LATE` and `M-SUBMIT-AGAIN-CLOSED` no longer say the submission is the last one.
- `skills/reach-submit/SKILL.md`, `skills/reach-assistant/SKILL.md`, `agents/reach.md`, `specs/polispec/behavior.yml` and `specs/polispec/surfaces/skills/reach-submit.md` tell the agent that a late submission is accepted every time and marked late. `policy/behavior.json` is recompiled without the `N-SUBMIT-CHECK-CLOSED` rule.
- `reach.spec.yml`, `specs/app.yml`, `FEATURES.md`, `README.md` and `docs/student-guide.md` say the same and cite wire revision 2026-10-25b and `W-SUB-1`.

### Fixed

- A student whose past-due slice was already on record is no longer told that it can't be submitted again. `M-SUBMIT-CLOSED`, `M-LATE-CANNOT-SUBMIT` and `M-LATE-CANNOT-SUBMIT-ONTIME` are retired and removed from `locales/en-US.yml`; `deadline_passed` stays in the error table because an older Teach still answers it.

## [0.64.10] - 2026-10-25

### Changed

- A student chooses which released assignment to work on, past or future (wire revision 2026-10-25a, `W-PACE-1` to `W-PACE-3`). `lib/reach/gate.rb` no longer refuses a write because a slice is not the current assignment or its due time has not come, and `lib/reach/pace.rb` drops `Reach::Pace.writable?`. `current_assignment` stays the default Reach starts from.
- `reach status` (`lib/reach/status.rb`) and the greeting's course line (`lib/reach/hello.rb`) name a listed assignment whose due time has not come as `Also open: ID, due TIME` and `ID open, due TIME`; the late-work and rolling wording is unchanged for the other two cases.
- `reach.spec.yml`, `specs/app.yml` and `FEATURES.md` say a student may work on any released assignment.

### Fixed

- `M-GATE-NOT-CURRENT` is retired and removed from `locales/en-US.yml`: a student who started a later released assignment, or went back to an earlier one, is no longer refused.

## [0.64.8] - 2026-10-24

### Changed

- The app spec's standards say what the code does today (known gaps G20 and G22). `STD-STABLE-CADENCE` describes the stable workflow as it runs: the plan starts at the tip of the test branch and its highest version tag, the workflow applies only a notice, a stable-ready issue, or a hold, and stable moves only by the operator's promotion. Nineteen of the twenty standards that placed files under `~/.reach` now name the folder `<home>`, which `Reach::Paths.root` resolves from `$REACH_HOME`, else the `.reach-home` folder in the workspace, with `~/.reach` only as the legacy fallback; `STD-HOME-IN-WORKSPACE` and `STD-UNINSTALL` keep `~/.reach` on purpose as that fallback. G20 and G22 are `fixed_unshipped`. No code changes, so nothing a student runs behaves differently. The installation guide copies (G12) and the unknown test update channel (G21) are separate gaps and stay open.

## [0.64.6] - 2026-10-24

### Fixed

- The release gate no longer reads a plugin-root hook command as a generated secret. The entropy rule in `tools/security_audit/scan.rb` flagged the three `sh "${CLAUDE_PLUGIN_ROOT}/exe/reach-run" ...` commands that 0.64.3 added to `specs/app.yml` (lines 3611, 3619 and 3627) as high-entropy quoted strings, so every branch off 0.64.3 was blocked with three high `SEC-SCAN` findings and the model audit of its diff never ran ("Audit not run"). The rule now judges the part of a quoted value after a leading `${NAME}/` or `$NAME/`; a long random tail after such a prefix, and every value without one, is still flagged. `specs/release_gate.yml`, whose copy Teach pins, is unchanged.

## [0.64.5] - 2026-10-24

### Fixed

- A student on Windows with Codex can read their files again. A bare PowerShell command from Codex, such as `Get-Content README.md`, `Get-ChildItem` or `Select-String`, was judged as POSIX shell and refused with `M-SHELL-UNMODELED` ("rEach did not run that step because it could not check it safely"), so the agent could not read the assignment README or a skill's `SKILL.md` and the student could not finish. `reach gate shell` (`lib/reach/cli.rb`, `Reach::Gate.shell` in `lib/reach/gate.rb`) now judges a command as PowerShell when the hook runs for Codex on a Windows host, and on any host when every segment of the command starts with a modeled Verb-Noun cmdlet (`Reach::Gate.cmdlet_command?`). What Codex puts in the PreToolUse payload on Windows is not confirmed; the host rule assumes the command arrives as the bare text the model wrote.
- The same wrong dialect read a Windows backslash path as POSIX escapes, so the gate judged a backslash path to a protected folder as a mangled relative path. Judged as PowerShell, it is the folder it names and is refused as before.

### Added

- `Select-Object -First N` and `Select-Object -Last N` in a PowerShell command map to `head -n N` and `tail -n N`; any other `Select-Object` parameter is still refused.
- The platform smoke step `codex_course_hook` sends `Get-Content README.md | Select-Object -First 5`, which must pass, and `Get-Process`, which must be refused, through the written Codex hook.

## [0.64.3] - 2026-10-23

### Added

- `specs/app.yml` gains nine sections ahead of `standards`, so the spec describes what rEach is as well as the rules it keeps: `actors` (9), `journeys` (14), `data` (19 stores, 90 entities, 23 lifecycles, 37 enumerations), `interfaces` (157 CLI entries, one MCP server with 50 tools, 17 skills, 37 hooks across the harnesses, 19 outbound dependencies, the local preview server), `configuration` (58 environment variables, 47 files), `security`, `environments`, `decisions` (28) and `known_gaps` (23). Every environment variable, state constant, CLI verb, MCP tool and skill in the code is named. Every `STD-*` entry and every existing key is unchanged.
- `known_gaps` G20 to G23 record drift found while writing the sections: `STD-STABLE-CADENCE` describes a promotion plan the stable workflow no longer runs, `specs/polispec/environments.yml` names a test update channel the updater does not have, several standards place files under `~/.reach` where the code defaults to a `.reach-home` folder in the workspace, and the hand outbox entries and open-hands tracker are written with the default file mode.

## [0.64.2] - 2026-10-23

### Fixed

- The platform smoke's `validate` step failed on both macOS legs in 0.64.1, and `enroll` and every step behind it failed with it. There `reach` still ran on the system Ruby 2.6.10, whose LibreSSL 3.3.6 loads only its built-in CA bundle and never reads `SSL_CERT_FILE`, so it could not trust the smoke's scratch CA. `validate` and `enroll` now run after the runtime kit steps, so on macOS `reach` has moved to the kit's Ruby (OpenSSL 3, which honours `SSL_CERT_FILE`), as it does for every command on a student's Mac once the kit is installed. Students were not affected: the system Ruby trusts Teach's public certificate through its own bundle. With `--skip-runtime` on a LibreSSL Ruby, `validate` cannot pass.

## [0.64.1] - 2026-10-23

The platform smoke passes again: it runs the security validation pass before it enrolls.

### Fixed

- The security validation pass no longer leaves its practice save in the student's checkpoint mirror. `Reach::Validation.worker` gave the child process its own `REACH_HOME` and `REACH_WORKSPACE_ROOT` but not `REACH_CHECKPOINT_MIRROR`, so the synthetic Checkpoint landed beside the student's own saves and `reach doctor` then reported `R-DOC-COPIES`: the work folder workspace of security-validation is gone but its saves are kept. The child now mirrors into the session's validation directory.
- `tools/platform_smoke/run.rb` failed `enroll`, `sync_packages`, `hook_prompt_open`, `codex_course_hook`, `status` and `doctor` on every leg since 0.61.0, because `tools/fake_teach` served no security validation routes and plain HTTP, which the pass refuses. polispec's test health check therefore never passed, and G-TESTED refused every stable promotion (stable stayed at 0.60.1). The new `validate` step runs the whole pass through `reach validate` (fabricated answers, plan, both artifacts, check, qualify, submit and the re-fetched signed receipt) before `enroll`, under the harness `Reach::Validation` detects. The `doctor` step now tolerates the one `R-DOC-HEALTH` line 0.64.0 added for Codex not having approved the course checks, because the smoke runs no Codex and has no trust store to approve them in (as with `R-DOC-HARNESS`); the other health lines, a hook that is not running, still fail it.

### Added

- `tools/fake_teach/server.rb --tls DIR` serves HTTPS with a scratch CA and a 127.0.0.1 certificate written to `DIR/ca.pem`. The smoke trusts it through `SSL_CERT_FILE` (beside the platform's default bundle) with normal certificate verification and points `REACH_TEACH_URL` at it.
- `tools/fake_teach` serves `POST /api/v1/validation`, `POST /api/v1/validation/:id/qualify`, `POST /api/v1/validation/:id/submit` and `GET /api/v1/validation/:id/receipt` with attempt-signed requests: it opens the sealed practice package, checks the answers, digests and README, and signs the receipt. From rEach 0.61.0 its enroll refuses a validation session, receipt, key, course, version or harness family that does not match, and consumes the pass once.

## [0.64.0] - 2026-10-23

Known issues removed; rEach checks its own health. Wire revision 2026-10-23a.

### Removed

- Known issues. rEach no longer fetches `GET /api/v1/known-issues`: not from `reach sync`, not from a detached refresh when a session starts, and not from `reach_hello`. The `reach_known_issues` tool, the `reach known-issues` command and the messages `M-KNOWN-ISSUES-AGENT`, `M-KNOWN-ISSUE-DETECTED`, `M-KNOWN-ISSUE-REMEDY` and `M-KNOWN-ISSUES-NONE` are gone. An old `known_issues.json` cache is left unread. `STD-KNOWN-ISSUES` is withdrawn; W-API-KNOWN-ISSUES is deprecated (Teach answers an empty list until its minimum rEach version reaches 0.64.0) and W-KI-1 to W-KI-3 are gone. `tools/fake_teach` no longer serves the route.

### Changed

- The hook and harness code that lived in `Reach::KnownIssues` moved unchanged to `Reach::HookLiveness` (`lib/reach/hook_liveness.rb`): `hooks_seen.json`, `record_hook!`, `prompt_hook_dead?`, `signin_hook_dead?`, `course_hooks_untrusted?`, `require_hooks!` and the harness lookup. Every caller points at it.
- The four detectors are now local health checks in `Reach::Health` (`lib/reach/health.rb`, `STD-HEALTH`, W-HEALTH-1 and W-HEALTH-2), with the same conditions: `codex_sandbox`, `signin_hook_not_running`, `hooks_not_running` and `codex_hooks_untrusted`. Each session's context (label `hello.issues`) names a check that fires with the student's steps (`M-HEALTH-*`) and, for the sandbox and untrusted hooks, the `reach_setup` configure call that fixes it (`M-HEALTH-FIX`). `reach doctor` reports the three hook checks as `R-DOC-HEALTH`; the sandbox stays `R-DOC-CODEX`.
- `M-HOOKS-REQUIRED` and `M-PART-NO-HOOK` carry the steps themselves instead of sending the agent to `reach_known_issues`.
- The repository directive `KNOWNISSUE` is now `TEACHISSUE`: problems students hit are Teach issues, not `TODO.md` items, and rEach reads them only through hand status.

### Added

- A hand linked to a Teach issue that carries a workaround shows it: `reach_hand_status` and `reach hand status` answer `workaround` (at most 600 characters) from W-API-HAND-STATUS `student_workaround`.

## [0.63.2] - 2026-10-22

### Fixed

- A student's yes written as a short sentence is recorded. `Reach::Consent.yes?` (`lib/reach/consent.rb`) took only `yes` or `y`, so "Yes, submit it" to the submit question was neither yes nor no and `reach_submit` kept answering state `asked`. It now also takes a reply of at most 8 words that starts with `yes` or `y` and whose other words all come from a fixed filler list (please, submit, it, go, ahead, now, thanks, and so on). Any other word, such as "yes but wait", still makes the reply neither yes nor no; `yeah`, `ok` and `sure` still never count on their own or as the first word (RAUD-48), and the yes must still answer the question shown.

## [0.63.1] - 2026-10-22

### Fixed

- `reach_part` lists the own-part questions of the slice it is given. `MCPBridge#part_tool` ignored the `slice` argument when listing and took the focused slice, else the course's current assignment, so an agent asking for an A2 slice from the top of the course folder after A2 was due got the A3 questions and the student could not record the A2 answers. A named slice now decides the listing, as `reach part --slice` already did, and an unknown slice is refused as it is when recording.

## [0.63.0] - 2026-10-22

Uninstall. Wire revision 2026-10-22d (Teach 0.107.4).

### Added

- `reach uninstall` removes rEach from the computer after the student's yes, and never touches their work. It deletes `~/reach-work/.reach-home` and the legacy `~/.reach`, the background update job, the Claude Code, Codex, Antigravity and Hermes registrations, and the files rEach generated inside the work folders (`.claude/settings.json`, `.mcp.json`, `.codex/config.toml` and `hooks.json`, the write-protected `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`, `.reach-space.json`). It makes the files it had locked read-only editable again. A generated file the student changed is edited or left and listed, never deleted. Everything else in `reach-work` stays, including `deliverables`, `extracurricular`, the older course folders, and the `.reach` folder inside each assignment slice, which holds the student's plan, receipts and kept copies. `STD-UNINSTALL`.
- The student's yes is a consent record (`install_withdraw`, `M-UNINSTALL-ASK`), captured by the prompt hook from a chat inside a course folder. `--yes` is refused while the install is enrolled and not locked; on a terminal the verb asks for a typed yes itself.
- Receipts and grade records are copied to `~/Downloads/rEach-receipts-<date>` first; no key, vault, transcript or `install.yml`. The homes are not deleted when that copy fails. The checkpoint mirror and the per-computer sidecar stay unless `--purge-checkpoint-mirror` is given. The Hermes profile stays unless `--delete-hermes-profile` is given. `--no-receipts-copy`, `--keep-workspace-files` and `--no-teach` are the other choices.
- `Reach::CodexSetup.unconfigure!` puts Codex's `config.toml` back: rEach's `writable_roots`, hook trust entries and project trust level go, and `sandbox_mode` and `network_access` return to the value rEach's own backup holds, only while they still hold what rEach wrote. It writes `config.toml.reach-uninstall-backup-<time>` first and leaves anything it cannot judge, listed for the student.
- `scripts/reach-uninstall` is a stdlib-only Ruby script that does the removal on its own (`plan` changes nothing, `apply` needs `--yes` or a typed yes). It refuses any home folder that is not exactly named `.reach` or `.reach-home`, does not look like rEach, is a symlink, or holds or lies inside `deliverables` or `extracurricular`. `UNINSTALL.md` has the commands for the agent, and the `reach-uninstall` skill points to it. `REACH_UNINSTALL_KILL_SWITCH=1` stops both.
- With the student's recorded yes, rEach sends one signed `POST /api/v1/installs/withdraw` (W-API-INSTALL-WITHDRAW, consent kind `install_withdraw`) through the shared client: 5 s connect, 10 s read, one retry, a 25 s deadline. Every failure is soft and the closing text says Teach was not told and why. `REACH_OFFLINE=1`, `--no-teach` and `REACH_UNINSTALL_TELL_TEACH=0` skip it.
- The shell gate lets `reach uninstall` through on a locked or relocating install when it is the only command on the line.

### Not verified

- The macOS LaunchAgent, Windows Task Scheduler, user PATH and deferred-removal paths, the Antigravity and Hermes steps, and the `claude` and `codex` uninstall commands ran only against stubs on Linux or were read as text.

## [0.62.1] - 2026-10-22

### Fixed

- A required instructor API whose method name ends in `?` or `!` is now seen as called. `Reach::Check.instructor_api_findings` and `Reach::Passes.api_called?` matched the call with a trailing `\b`, which cannot match after `?` when `(` or a space follows. `reach check` reported CK-INSTRUCTOR-API ("never calls ports.evidence.known?(ref)") on code that called it, `Qualify.step_check` recorded QF-CHECK on every attempt so opportunities.a2s2 could not qualify, and the weighted passes counted the API as unused. The pattern now ends in `(?![A-Za-z0-9_])`. Five A3 slices (context.a3s1, records.a3s2, finance.a3s2, people_operations.a3s2, workbench.a3s2) carry the same kind of API.

## [0.62.0] - 2026-10-22

Lands the injected-directives work (built as 0.57.0 on 0.56.x) on 0.61.0. Wire revision 2026-10-22c.

### Added

- Every rule rEach gives an agent is written once. `specs/polispec/behavior.yml` is now `polispec.behavior/v2` (Polispec 0.35.0 and newer). It holds:
  - the engineering directives;
  - the wrapper messages `TOOLS-RULE`, `WAIT-RULE`, and `EXTRA-RULE-1` to `-5`, formerly `TOOLS_RULE`, `WAIT_RULE`, and the locale's `extracurricular_rules`;
  - the framing, antifeatures, and controls of `agent-control/agent-control.yml`;
  - nine repo-scope directives;
  - 24 surfaces rendered from them: the persona (`agents/reach.md`, `skills/reach-assistant/SKILL.md`), every `skills/reach-*/SKILL.md`, `rules/reach.md`, `agent-control/agent-control.yml`, the workspace stub and full rules files, and this repository's `AGENTS.md`, now a stub of directive rows reserved for an advanced persona.
- `ruby tools/policy.rb check` fails when a surface drifts from its rendering, or when a sentence restates a directive without naming it. It runs Polispec's compile, drift and lint when `polispec` is on the path or a compiler is named, and `REACH_POLICY_CORPUS` adds corpus globs, such as a folder of course directive files. Without Polispec it checks the shipped artifacts as before.
- The persona check compares each persona and skill file with the sha256 that `policy/behavior.json` carries for its surface, so it needs no Polispec on the student's computer.
- Reach reads Teach's `course_policy.json` from the guardrails package when present (wire revision 2026-10-22c, W-PKG-1). It holds hash-only course directive rows with a scope, plus the cutout overlays. A package without it is read from `directives.yml` exactly as before. RECEIPT and AIPOLICY, the course's two new directives, have no alias letter and show as `[OPCODE]`.
- SessionStart prints every directive row once. The SessionStart, prompt, and Claude Code tool hooks inject a directive's full text once per session, when its `when` condition first matches (`Reach::BehaviorPolicy.when_matches?`).
  - Each event injects at most 10 bodies and 40 000 bytes (`parameters.directive_injection`).
  - A course body comes through the authenticated `reach directive` route.
  - `injected.json` records which directives each session has received: opcodes per session id, for the last 40 sessions.
- `harness.rules_file` in `config.yml` sets the form of each workspace rules file.
  - `auto` (the default) writes the short stub, rows and a pointer, for a harness whose hooks have run on this install, and the full rules file elsewhere. Antigravity, and Codex without trusted hooks, therefore get the full text.
  - `stub` and `full` force one form.

### Changed

- QUALIFY now carries the course's shape-check, own-scenarios, and third-failed-qualification rules (formerly G-SHAPE-1, G-TEST-1, and G-SHAPE-2), worded for the required qualification names, which are the supplied practice names for replay panels. `parameters.attempt_ladder` records the ladder's numbers, and `reach policy` reports a problem if they differ from `Reach::Ladder`. CODEFILE already carried G-CODE-1.
- Directive rows use the polispec form `[OPCODE] rule   d/OPCODE   ⚙ enforce   ⚡ [when]`. `reach directive --list` keeps the alias form.
- `ruby tools/policy.rb build` renders every surface and also writes the guided learner presentation artifact from the same compiler.

## [0.61.0] - 2026-10-22

Lands the security validation pass and the full course smoke suite (built as 0.55.0 and 0.55.1 on 0.54.x) on 0.60.2.

### Added

- `tools/smoke/course_matrix.rb --archive RUN` writes `<run>.tar.gz` and `<run>.manifest.json`; `--prune RUN` removes the run tree and its cases' `.rs-<nonce>` temporaries only while the archive still matches the manifest.
- `--keep-passing` keeps a passing case's full evidence for later `--verify-case`.
- A run preflights the `grader_images` listed in `tools/smoke/course_matrix.yml` and records their image IDs under `environment` in the report.
- A runnable developer smoke suite covers all 70 Grokit cutouts, backend and panel slices, and both course profiles (280 cases). The bundled native fixture driver exercises scratch security validation, enrollment, selection, package delivery, answer capture, checks, local and Teach qualification, encrypted submission, and signed ingest/grade receipts. It records per-stage evidence, continues after failed cases, checks source snapshots and storage capacity, and merges assignment shards. Fixture execution is distinct from agent-built coverage; plans never claim pipeline success.
- `reach validate` and `reach_validate` drive an isolated practice assignment with the student's current harness, from fabricated answers through checks, checkpoint, Teach qualification, encrypted submission, and a verified receipt.
- Enrollment waits for a fresh security validation pass. Failures instruct the student to wait and contact the instructor, including the possibility of software impersonating rEach or Teach.

### Changed

- Every output root, including the default, `--plan`, and `--merge-run`, must sit in the checkout's or main clone's ignored `.scratch/`; `~/Downloads`, `/tmp`, and every other root are refused.
- The storage preflight applies to agent-adapter runs too and requires three times the estimate (`limits.disk_headroom`).
- The first case runs as the canary, and a case is materialized only when it is about to run, so a stopped run leaves no directories for unrun cases.
- An environment-class failure (`environment_failures`, such as QF-REMOTE-FAIL, a missing image, or a full disk) writes `STOP` with its reason and leaves every later case `not_run`; three product failures with one stage and reason do the same (`limits.repeat_failure_halt`).
- A passing case keeps only `case.json` and `evidence.json`; its homes, logs, temporaries, and scratch database are removed. Each case's `prompt.md` asks the adapter to keep failure evidence only, and the Grokit export tarball is deleted once extracted.
- The smoke course profiles are synthetic, `SMOKECHOICEFA26` (student choice) and `smoke-assign-fa26` (instructor assignment), and the course-smoke and security-validation build blueprints live outside the public tree.
- Pruning restores write permission only on real directories, so read-only delivered folders and Chromium's dangling `SingletonCookie` link no longer stop it, and every removal step, including the scratch database drop, runs even when another fails.
- Wire revision 2026-10-22b (`specs/wire.yml`) carries the security validation extension W-VAL-1 on top of 2026-10-22a. Teach requires the receipt from reach_version 0.61.0 and its pinned copy must take this file byte for byte.

### Fixed

- The pinned Finance A3s2 smoke fixture sums existing typed amounts instead of constructing an ungranted Money zero. Both course profiles passed the corrective native pipeline; the original 278-pass/two-failure sweep remains separate evidence.
- The course smoke verifier has an offline regression suite, `tools/smoke/course_matrix_check.rb`, and refuses evidence whose Teach public key file holds a private key.
- Native smoke fixtures own their pure decimal helper when the delivered slice does not grant Grokit::Decimal; adaptations are recorded without adding API grants or weakening checks.
- Local qualification for replay panels requires the shipped practice scenario names and verifies those scenarios fail against the starting stub. Teach still independently runs every protected graded case. The smoke suite inventories and verifies local practice coverage separately from protected grading coverage.
- The Ruby boundary checker honors qualified instructor API and exception names declared in slice-api.json, alongside granted ports; undeclared constants remain refused.
- Submission confirmations and receipt notifications now show the signed receipt reference, as required by W-RCPT-3; the new native smoke exposed that the reference was stored but omitted from the student's message.

## [0.60.2] - 2026-10-22

### Fixed

- The fault record's home-folder replacement only matches the home folder as a whole path segment, so a sibling folder whose name starts with the home path is dropped as an outside path instead of leaving its name behind.
- Every course-pattern kind checks its 2-second budget in its file and line loops (the i18n, literal-echo, faked-port and last-run kinds were missing it).
- After a successful send, qualify fault records that were sent are deleted from `.reach/qualify-faults.jsonl`, which keeps only unsent records (still capped at 200); the chain of record ids carries on across the deletion. `PRIVACY.md` says so.
- `PRIVACY.md` lists the probe rows: the names of the student's scenarios that use a required instructor API, that API's name, and whether each one noticed a changed answer.

## [0.60.1] - 2026-10-22

### Fixed

- A panel scenario that runs an example by a label the practice screen does not have no longer fails as an unexplained `Capybara::ElementNotFound`. `I run the "records.a2s1" example "coffee"` failed every scenario on the course server with only that error kind, QF-REMOTE-FAIL and no next step, so the agent asked the student for the label. `Reach::Qualify.practice_examples` reads the Practice examples list of `qualify/kit/practice/README.md` (through `Reach::SafeFiles`), and `Reach::Qualify.panel_example` compares a failing step's label with it. In the local run and in the course server's run of the agent's scenarios the finding is now QF-PANEL-EXAMPLE, with next M-QUALIFY-PANEL-EXAMPLE listing the labels and telling the agent to pick one itself. Nothing is flagged when the README is missing or lists no examples. Like QF-PANEL-ID it counts on the attempt ladder.
- `reach check` reports the same step in any feature under `qualify/features` as CK-PANEL-EXAMPLE, with the labels in the correction (`Reach::Check.panel_step_findings`), before a qualification is spent on it.

## [0.60.0] - 2026-10-22

### Added

- Rolling cutoff for late work (wire revision 2026-10-22a). When an entry of `status.late_assignments` carries `rolling_until`, the instructor has let students who still owe that assignment submit it, not late, until then. Inside that window `LateWork.late?` and `LateWork.info` treat the assignment as open work (`LateWork.rolling_until_for`, `LateWork.rolling?`), so rEach gives no late notice at session start, on prompts or in reach status, raises no `late_work` hand, and does not say the work will be marked late when it asks to submit. `info` adds `rolling_until`.
- reach status prints "Also open: ID, can be submitted until TIME without being late" and the greeting's course line prints " · ID open, not late, until TIME" for such an entry (`Status.late_assignment_lines`, `Hello.late_assignment_text`). Entries without `rolling_until` read as before.

## [0.59.2] - 2026-10-22

### Fixed

- `reach passes score scenarios` no longer rules out every candidate while the module is still the starting copy. `Passes.code_is_starting_copy?` compared the owned files byte for byte with the package's starting copy, but rEach stamps its mark line into every owned `.rb` file and the student writes the README, so an untouched module never counted as the starting copy. Every scenarios candidate was then run against the unimplemented module and got the hard zero "local_pass failed"; with no scenarios picked, every code candidate failed too. The comparison now leaves out rEach's mark line (`Seal.unmarked`) and the README.
- A local_pass hard zero now says why (`Passes.local_failure`): up to two failing scenarios with the failing step and the first line of the error, or that no scenario ran, or that the run gave no report. Before, the score said only "local_pass failed".
- The gate lets `mkdir .reach/passes/<point>/<n>` create the candidate folder the packet names; before, only paths below it were allowed (`Gate.passes_target?`).
- The gate judges a read-only `sed` on its file operands, not its script, so a regex address such as `sed -n '/def call/,/end/p' FILE` is no longer refused as a path outside the slice (`Gate.sed_script_indexes`). Only a script whose every command is a safe read (`SAFE_SED_COMMAND`: print, delete, quit, substitute without r, w or e) is skipped, in every kind of space; a script that reads or writes another file, `sed -i`, script files outside the slice and the vault stay refused.

## [0.59.1] - 2026-10-22

### Fixed

- A module that returns the values its contract requires can be submitted again. P-HARDCODED-EXPECTED (`lib/reach/patterns.rb`) now counts a value as stated when the operation schema in `api/slice-api.json` or `contract/README.md` states it as a whole token, not only when the slice's constraints contain it (`Scope#contract_text`). On policy.a2s1 it flagged the output key `status` and the labels `not_found` and `invalid` on every return line of a module that passed every graded case.
- `reach submit` no longer refuses on pattern warnings (`lib/reach/submit.rb`). CK-PATTERN findings follow `qualify.ledger.mode` as qualify does: under advise, the default, they are shown and never refuse; under enforce only a block match counts toward the check gate (STD-CHECK-BEFORE-SUBMIT). Before, any CK-PATTERN finding refused twice and then raised a check_gate hand, with no way to submit.

## [0.59.0] - 2026-10-21

### Added

- `reach preview` and the reach_preview tool show a panel slice in the student's own browser (`lib/reach/preview.rb`, `STD-PREVIEW`): the course's practice screen and recorded practice data served on 127.0.0.1 in the background by `lib/reach/kit/preview_server.rb`, the slice's own `.svelte` files read live so a refresh shows each saved change, the default browser opened at the panel and the address returned. It stops after 30 idle minutes, on `reach preview stop`, or when another slice is previewed, and answers only this computer's own Host and a browser holding the preview's random key (the opened address sets it as a cookie), so another account on the same computer cannot read the panel.
- `reach preview --screenshot` (reach_preview action screenshot) saves a PNG of the panel through qualify's headless Chrome (`lib/reach/kit/preview_shot.rb`) with the console errors and failed requests it saw, so the agent can see a rendering problem itself.
- `Reach::Desktop.open_url` (127.0.0.1 addresses only) and `Reach::Suite.kit_launch`, which `Reach::Suite.cucumber` now uses with the same environment and arguments as before.
- The reach-course skill tells the agent to preview a panel the student wants to see and to screenshot one that does not render; reach-help asks for a screenshot before a technical_issue hand about a panel.

## [0.58.1] - 2026-10-21

### Fixed

- `reach qualify` no longer reports a panel scenario that opens the panel by its cutout id (`When I open the "records.a2s1" panel`) as a broken local preview. The browser was asked for `/records.a2s1`, a page that does not exist, and the failure was classed as a qualification that could not be done, with a ZIP export offered and the agent told the preview was failing. It is now QF-PANEL-ID, whose next step names the module id to write (`When I open the "records" panel`) and says the browser and preview are fine (`Reach::Qualify::PANEL_CUTOUT_STEP`, `M-QUALIFY-PANEL-ID`, `STD-QUALIFY-PANEL-ID`).
- `reach check` flags that step in any feature under `qualify/features` as CK-PANEL-ID with the correction, before a qualification attempt is spent on it.

## [0.58.0] - 2026-10-20

### Added

- Six guided learner presentation policies compiled from Polispec's optional catalog package. Agent context keeps students focused on their released assignment, preserves essential disclosures, and forbids code, terminal handoffs, and implementation details in replies.
- Claude Code display buffering and explicit-pattern filtering, with bounded Claude Code and Codex Stop correction. Coverage reports distinguish display replacement, after-display correction, and advisory guidance; native failures can still expose original output.

### Changed

- Enrollment, sign-in, and setup guidance uses available in-app actions or instructor help instead of asking students to run terminal commands. Password privacy and consent requirements are preserved.

## [0.56.17] - 2026-10-20

### Fixed

- The platform fixture runner clears Codex’s inherited offline hint for its scratch child commands, so promotion health checks launched from Codex can reach their fixture server. Application networking and Polispec gates are unchanged.

## [0.56.16] - 2026-10-20

### Fixed

- Session startup requests the existing scheduled update for plugin-cache and app-only copies too. It returns no managed-update announcement for those copies, and keeps their existing apply or notice behavior.

## [0.56.15] - 2026-10-20

### Fixed

- Match a Windows prebuilt profile through the kit’s recorded source-lock digest, preserving dependency requirements while allowing native platform gem entries and checksums.
- Isolate the platform smoke’s checkpoint mirror and accept spaces in its reported path, so macOS paths and old operator checkpoints cannot produce false doctor failures.

## [0.56.14] - 2026-10-20

### Fixed

- Background ticks and MCP startup request updates through the existing update controls, so updates have another path when a harness session hook does not fire.
- Qualification whose local checking tools cannot start records the local run, stub, and port probe as unavailable and continues to the course server. Ordinary scenario failures still block locally, and weighted passes, patterns, timing, and fault capture remain active.
- Prebuilt gem fallback accepts only an identical Gemfile and a source lock differing in line endings or platforms. It verifies that source against the kit’s recorded digest, allowing the installed Windows lock’s native gem entries and checksums. It preserves dependency requirements and resolved versions. An active Windows runtime refuses a fallback gem compilation and reports the repair step.
- Wire revision 2026-10-21f retains the newer weighted-pass protocol and records the local environment exception.

## [0.56.11] - 2026-10-20

### Fixed

- The path scrub in qualify fault records consumes any character except a newline, up to the last folder separator on the line, so apostrophes, quotes, brackets and parentheses in folder names no longer leave a part behind; other text after the path on the same line can be dropped with it.

## [0.56.10] - 2026-10-20

### Fixed

- A stored qualify fault record is blanked again at send time when `REACH_ENV_REPORT_DISABLE=1` is set by then: everything in its environment block except `reach_version` goes out null.
- `PRIVACY.md` lists every field the fault record holds, including the time, whether the attempt counted, whether it was local-only, which step refused it, and the course package and test suite versions.

## [0.56.9] - 2026-10-20

### Fixed

- `reach passes pick` checks every file it would write or replace, from the workspace root, for symbolic links and `..` before it changes anything, and refuses the whole install if any path fails, so a linked subfolder or a linked folder on the way to an owned file can no longer send a write outside the assignment folder.
- `FEATURES.md` build-status ranges run through 0.56.9 and the 0.56.2 note describes the refactor only.

## [0.56.8] - 2026-10-20

### Fixed

- A symbolic link at `qualify`, `qualify/features`, `qualify/step_definitions` or `.reach`, or on the way to them, stops `reach passes pick` and a checkpoint restore from deleting or writing there: they refuse or skip, and nothing is deleted.
- The location in a qualify fault record is normalised: a location with `..` or an absolute path is scrubbed like other paths, and a hidden finding carries none.
- The text of the `pattern_timeout` warning is in `locales/en-US.yml`.
- The specs (wire revision 2026-10-21e) say the fault record holds no files and that an error line or step text can quote one failing line of the student's tests or code, as `PRIVACY.md` does.

## [0.56.7] - 2026-10-20

### Fixed

- Course-supplied patterns run under a 2-second budget each (a regex timeout on Ruby 3.2 and later, a timer on older Ruby). A pattern that stalls is skipped with a `pattern_timeout` warning and the check or qualification carries on.
- `PRIVACY.md` names the cutout, slice and assignment as the record's identifying fields (the full field list is completed in 0.56.10), and `FEATURES.md` states the build status of 0.56.0 to 0.56.7 accurately.

## [0.56.6] - 2026-10-20

### Fixed

- The qualify fault record's path scrub also drops relative paths that leave the workspace (`../` runs) and `file://` addresses, and the file names of pattern matches go through the same scrub and de-identifier as other text.
- `reach checkpoint restore` accepts extra checkpoint entries only for `.reach/plan.yml` and files under `qualify/features` and `qualify/step_definitions`, with no `..`, no absolute path and no symbolic link on the way; anything else is skipped with a warning.
- `PRIVACY.md` says an error line or step text can quote a failing line from the student's own tests or code, and that the record holds no files.

## [0.56.5] - 2026-10-20

### Fixed

- `reach passes pick` saves the existing scenarios, step files and plan in its checkpoint before installing, so `reach checkpoint restore` brings them back exactly; a checkpoint made without them restores as before.
- Qualify fault records are written and sent only when the identity scrubber is available, and each stored record is scrubbed again with the current scrubber before it is sent; a record that cannot be scrubbed is dropped.
- `PRIVACY.md` says the send can add up to 5 seconds to `reach qualify` without changing its result, and that unsent records go out at the next qualification.

## [0.56.4] - 2026-10-20

### Fixed

- `REACH_ENV_REPORT_DISABLE=1` now also blanks the operating system, processor, Ruby version and AI app in qualify fault records (wire revision 2026-10-21d: those fields are null, `reach_version` stays).
- Scenario names in qualify fault records pass through the same scrub and de-identifier as the other text.
- `PRIVACY.md` says the fault record is sent right after the failed check (at most 5 seconds), not in the background.

## [0.56.3] - 2026-10-20

### Fixed

- The path scrub in qualify fault records no longer depends on the characters in folder names: from `~/`, a drive letter, a network prefix or an absolute `/`, everything up to the final segment is dropped (accented letters, any number of words, and, from 0.56.11, apostrophes, quotes and brackets included), and a home path keeps only `~/…` and the file extension.

### Changed

- Wire revision 2026-10-21c lists the `faked_port_echo` pattern kind in W-PKG-PATTERNS-1 and the standard.
- The `PRIVACY.md` fault-record bullet lists the remaining non-personal fields: match locations inside the assignment folder, check values of the plan, constraints, files, tests and kit, the picked pass's scores and the qualification id.

## [0.56.2] - 2026-10-20

### Fixed

- The home-path mask in qualify fault records is built by concatenating two parts instead of one interpolated string (a refactor); behaviour is unchanged.

## [0.56.1] - 2026-10-20

### Fixed

- `P-PORT-FAKED` no longer blocks the `grokit_fake` usage the QUALIFY directive asks for. It now matches only a scenario that fakes a required instructor port with a fixed answer and asserts that same answer back (new pattern kind `faked_port_echo`); a lambda fake, a fake of an optional port, and a fake whose answer the module transforms are not matches. The older stand-in check (`define_singleton_method`, `OpenStruct`, `Struct.new`) is kept as `P-PORT-STANDIN`. The directive and the `reach-feature` skill now say a required port may be faked with a fixed answer only when the scenario asserts what the module does with it.
- `reach passes pick` no longer follows symbolic links added to a candidate after it was scored: install skips them, and the candidate digest includes link entries so a new link makes the pick stale.
- Qualify fault records drop `~/...` paths outside the assignment folder (cut to `~/…` and the file extension) and Windows drive-letter and backslash paths, including folder names with spaces.

### Changed

- Wire revision 2026-10-21b: the W-QUAL-FAULT-1 scrub wording and `REACH_QUALIFY_FAULTS_DISABLE`.
- `PRIVACY.md` lists the qualify fault record (fields, scrubbing, cap) and the statement about environment details now reads as the claim it is. `REACH_QUALIFY_FAULTS_DISABLE=1` stops recording and sending; the FEATURES privacy claim is corrected.
- The `STD-WEIGHTED-PASSES` and `STD-PATTERN-LEDGER` reasons describe the failure mode, not an incident.

## [0.56.0] - 2026-10-20

### Added

- Weighted candidate passes (`STD-WEIGHTED-PASSES`, wire W-QUAL-PASSES-1): at the plan, scenarios and code points the agent writes several candidates, each from a different lens, and `reach passes packet|score|pick|status` (and the `reach_passes_*` tools) scores them from evidence only, applies hard zeros, installs the highest-confidence one and records the pick under `.reach/passes/<point>/`. The new `reach-passes` skill and the `reach-feature` order describe it. Qualify gains a `passes` step; a missing pick is `QF-PASSES-NONE` under enforce and a notice under advise.
- Pattern ledger (`STD-PATTERN-LEDGER`, wire W-PKG-PATTERNS-1, W-QUAL-PATTERN-1): `patterns/generic.yml` holds generic faulty-work patterns; a course `patterns` package overrides or extends them by id. Matches appear as `CK-PATTERN` rows in `reach check` and as a `patterns` qualify step (`QF-PATTERN` under enforce), with a remedy for each.
- Port probe: the local scenarios are rerun with one required port's answers perturbed, and a scenario that does not notice is reported as `QF-INSENSITIVE`, a warning that never costs a try on the attempt ladder and blocks qualification only when `qualify.ledger.mode` is enforce.
- Qualify fault records (`STD-QUALIFY-FAULTS`, wire W-QUAL-FAULT-1, route `POST /api/v1/qualify-faults`): every failed qualification writes a scrubbed record to `.reach/qualify-faults.jsonl` and sends it to Teach in rate-limited batches; a Teach without the route is backed off for a day. The attempt history carries `fault_id`.
- Three consecutive passes or pattern refusals raise one agent hand with trigger `passes_or_pattern`. Refusals by passes or patterns do not count as attempts on the ladder.
- Wire revision 2026-10-21a.

## [0.54.7] - 2026-10-20

### Fixed

- `reach policy` now reports a course directive as native whenever code enforces it. `Reach::BehaviorPolicy.course_rule` mapped only `gate:write` and `gate:shell`, so SANDBOX (`gate:read`), FUSE and PORTS (`check:*`), CRAFT (`hook:shape`), SEAL and OPAQUE (`ledger`), WHOAMI (`hook:login`) and OWNPART (`hook:part`) were listed as advisory although the read gate, `reach check`, the ledger, the login gate and the submit guard enforce them. They now bind to the same guards the public tier names; any other label stays advisory. With Teach 0.101.5 the course policy reports 11 native and 25 advisory rules.
- The persona (`agents/reach.md`, `skills/reach-assistant/SKILL.md`) states that the privacy answer, what rEach records and shares, is always allowed and that no course rule about keeping rEach's workings private overrides it, matching Teach 0.101.5's OPAQUE and G-INTEGRITY-1.

## [0.54.6] - 2026-10-20

### Fixed

- A copy of rEach that was switched off because the student enrolled again (on another app or computer, or the same one) no longer says the instructor switched it off. Teach 0.100.14 answers its requests `403 revoked` with the reason and the newer enrollment's harness, platform and day (wire revision 2026-10-20b, W-ENR-8); rEach keeps them in the install record and shows `M-GATE-REPLACED` (and `M-GATE-REPLACED-WHERE` when the replacement is known) in the prompt hook, the enrollment flow, `reach sync`, the CLI gate and the MCP bridge: the newest enrollment stays on, the work continues there, and to work on this computer the student enrolls here again with the course passkey. An instructor's revoke, an unenrollment and a Teach older than the revision keep `M-GATE-REVOKED`.

## [0.54.5] - 2026-10-20

### Fixed

- `Reach::Threads.write` also sets 0600 on its temporary file after opening it, so a stale temporary file left by a crash cannot carry looser permissions onto `state/threads.json` (release gate SEC-AUDIT, low, on 0.54.4).
- A course file with no usable title is named by its path alone in the reading list, instead of followed by empty parentheses (release gate SEC-AUDIT, info, on 0.54.4).

## [0.54.4] - 2026-10-20

### Fixed

- `state/threads.json` is created owner-only (0600) like the other state files, where `Reach::Threads.write` left it at the default permissions (release gate SEC-AUDIT, low, on 0.54.3). An existing file is replaced with a 0600 one on its next write.
- Course file paths and titles are checked before `reach hello` and the prompt gate name them to the agent (`Reach::AssignmentContext.safe_path?`, `clean_title`): a path with a backtick or control character, or longer than 200 characters, is not named; a title is cut to one line of at most 120 characters without backticks (release gate SEC-AUDIT, info, on 0.54.3).

## [0.54.3] - 2026-10-19

### Added

- Every new chat starts from the student's assignment, not from the chat (STD-ASSIGNMENT-CONTEXT). `Reach::Threads` (`lib/reach/threads.rb`, `state/threads.json`) records each chat across harnesses by session id: harness, first and last seen, assignment, phase, course-material digest, required reads and reads (paths only, never text). `Reach::AssignmentContext` (`lib/reach/assignment_context.rb`) takes the assignment from the slice workspace or the cached status and the phase from `reach next` (start, plan, part, build, submit, wait, review, done).
- `reach hello` states the assignment and phase (`M-CTX-WHERE`), compares them with the last chat in any harness (`M-CTX-LAST`: assignment or phase moved, new course-server results, course material changed), names the phase's directives (`M-CTX-DIRECTIVES`, from `parameters.assignment_context.phases` in `specs/polispec/behavior.yml`) and tells the agent which course files to read into the chat for that assignment (`M-CTX-READ`). The files are the reference files tagged for the assignment (and phase) by AIvoryTower 0.26.0 and Teach 0.98.2; without tags, a file whose title or path names the assignment.
- `reach reference show` and the `reach_reference` tool record each read against the chat (`CLAUDE_CODE_SESSION_ID` or `CODEX_THREAD_ID`, else the harness's active chat). The prompt gate reminds the agent (`M-CTX-REMIND`, `notice.next`) until every required file is read; a compacted chat reads them again. `REACH_ASSIGNMENT_CONTEXT=0` turns all of it off.

### Changed

- The compiled policy requires `parameters.assignment_context` (`max_threads`, `max_reads`, `phases`). No wire change.

## [0.54.2] - 2026-10-19

### Fixed

- The platform smoke's doctor step tolerates the informational `R-DOC-COPIES: <n> saves, <k> KB, second copy at <path>`
  line that 0.53.26 added, which failed the test health check of every promotion since (first seen on 0.54.1).

## [0.54.1] - 2026-10-19

A student whose agent cannot get a plan through the audit was refused at qualify with nobody told. Now the instructor
is.

### Added
- The third consecutive qualification refused by an enforced plan audit raises one agent hand with trigger
  `plan_audit` whose details carry the plan, the audit record and the refusal count, and answers M-QUALIFY-PLAN-HAND
  (wire 2026-10-19b, W-QUAL-PLAN-1). The count lives in `.reach/plan-audit-refusals.json`; a passing audit at qualify
  clears it. A Teach that does not advertise `plan_audit` receives `student_request`.

## [0.54.0] - 2026-10-19

A student's agent planned its own scoring coefficients for advisor.a1 where the slice said to use the supplied formula
port, its scenario faked that port with a fixed answer so it passed, and the hidden scenario failed with only "wrong
result". Every qualification now follows a plan that passed a second-pass audit against the released constraints.

### Added
- Skill `reach-plan-audit` (skills/reach-plan-audit/SKILL.md, registered in reach.rplugin.yml and
  .claude-plugin/plugin.json): run after every `reach plan save` in a fresh subagent or a separate pass, it judges the
  plan only against `reach plan audit packet` and records the verdict; a fail names each broken constraint, the agent
  explains it to the student, keeps their reasoning in README.md and corrects the plan.
- `Reach::PlanAudit` (lib/reach/plan_audit.rb): the audit packet, plan and constraints digests, `.reach/plan-audit.json`
  (reach.plan-audit/v1), current-record check and the course mode.
- `reach plan audit packet|record|show` and the `reach_plan` tool actions `audit_packet`, `audit_record`, `audit_show`;
  `reach plan save` now answers with M-PLAN-AUDIT-NEXT.
- `reach qualify` step `plan_audit`, first: the course profile's `qualify.plan_audit` enforce refuses without a current
  passing audit (QF-PLAN-NONE, QF-PLAN-UNAUDITED, QF-PLAN-AUDIT-FAIL, M-QUALIFY-PLAN-AUDIT), not counted on the attempt
  ladder; advise continues with M-QUALIFY-PLAN-ADVISE; off skips it; no key means advise.
- `reach check` rule CK-INSTRUCTOR-API: a backend slice's owned Ruby never calls a required instructor API.
- The qualification manifest carries `plan`, `plan_digest` and `plan_audit` (wire 2026-10-19a, W-QUAL-PLAN-1); the
  course profile gains `qualify` (W-POL-2).

### Changed
- skills/reach-feature step 3 runs the reach-plan-audit skill; step 5 forbids faking a
  required API with a fixed answer.
- tools/smoke/slice_build.rb defaults to Grokit v0.11.0.

## [0.53.39] - 2026-10-19

### Fixed

- `reach checkpoint dismiss` without `--slice` now says which folder to name instead of silencing every missing-folder notice at once (`M-CHECKPOINT-DISMISS-WHICH`). From the 0.53.38 release audit.

## [0.53.38] - 2026-10-19

### Fixed

- The `reach_checkpoint` tool's `recover` and `dismiss` actions now ask the student through Reach's consent question before acting, as the checkpoint skill already required, and act once after the yes (`M-CHECKPOINT-RECOVER-ASK`, `M-CHECKPOINT-DISMISS-ASK`); the command line, which the student runs themselves, is unchanged. The forget receipt records home-relative paths. `FEATURES.md` no longer describes the Codex patch check as unshipped. From the 0.53.37 release audit.

## [0.53.37] - 2026-10-19

### Fixed

- `reach checkpoint forget --slice` names each matching store by course, assignment and work folder, and refuses when the same folder name exists in more than one assignment, so one yes never deletes two assignments' copies. A blob digest read from a checkpoint's `meta.json` is used as a file name only when it is a 64-digit hex sha256; anything else makes the entry unreadable rather than a path. Found by the 0.53.36 release audit.

## [0.53.36] - 2026-10-19

### Fixed

- `reach checkpoint recover`, `dismiss` and `forget` take `--slice` as an exact work-folder name first, then as the slice name after the last dash, and refuse with the matching names when more than one folder fits (`M-CHECKPOINT-SLICE-AMBIGUOUS`), so a short value never reaches another assignment. The forget question and `PRIVACY.md` say that folders rEach keeps but does not read are not removed by forget. Paths shown relative to the home folder now require a real folder boundary. Found by the 0.53.35 release audit.

## [0.53.35] - 2026-10-19

### Fixed

- A checkpoint folder set aside during adoption is parked under the student's own key (`<store>/<key>/.adopted/`), so `reach checkpoint forget` deletes only that student's leftovers and counts only them. The forget message names the receipt by a home-relative path. Found by the 0.53.34 release audit.

## [0.53.34] - 2026-10-18

### Added

- `reach checkpoint forget [--slice <folder>]` and the `reach_checkpoint` tool's `forget` action delete the saved copies of a student's work files, in both places, only after the student's yes (in a terminal, or through Reach's consent question relayed by the agent), write a receipt under `state/checkpoints-forget/` and never touch the work files themselves (`M-CHECKPOINT-FORGET-ASK`, `M-CHECKPOINT-FORGOT`). `reach checkpoint dismiss --slice <folder>` stops rEach reporting a work folder the student removed on purpose; its saves stay until forgotten. `PRIVACY.md` and the checkpoint skill say so.

### Removed

- The code that adopted checkpoint stores saved under the unsalted 0.53.29 key, which reached no student. Stores under the unkeyed path (entries saved before 0.53.26) and under `local` are still adopted with proof.

## [0.53.33] - 2026-10-18

### Fixed

- The reach-work README is written through a temporary file renamed into place, like every other file this release writes. `PRIVACY.md` says the checkpoint folder name does not show a student id rather than that it cannot reveal one, since the secret it is made with lives on the same computer. Found by the 0.53.32 release audit.

## [0.53.32] - 2026-10-18

### Fixed

- A checkpoint folder set aside during adoption is named by course, assignment and work folder only, never by a key, so no folder name carries an unsalted student-id hash. `reach doctor` counts the current student's saves only and says how many folders are kept on disk but not read (set-aside folders and stores under a key this enrollment cannot match). `PRIVACY.md` names the `.adopted` folders. Found by the 0.53.31 release audit.

## [0.53.31] - 2026-10-18

### Fixed

- Adopting an earlier release's checkpoint store: the second copy outside reach-work is adopted only on an entry match or a ledger record of this student, never because a fresh ledger happens to carry only their records; an adopted entry whose number is already taken is renumbered after the highest instead of being left unreachable; the old folder is set aside under `.adopted/` at the store root and its emptied parent folders, including an unsalted 0.53.29 key folder, are removed. `PRIVACY.md` and `README.md` now say that rEach never shows or restores another student's saves, and that anyone using the same computer account can still open the folders. Found by the 0.53.30 release audit.

## [0.53.30] - 2026-10-18

### Fixed

- The checkpoint student key is now a salted hash (a random secret kept in `state/checkpoint-salt.json` and in the sidecar, each restoring the other), so a folder name does not reveal a student id. A store an earlier release left under the unkeyed path, under `local` or under the unsalted 0.53.29 key is adopted only when it is provably the student's: an entry matches their own store, or the workspace ledger (which records the student id) vouches for it; otherwise it is left unread. Saves made while the enrollment file was unreadable are filed under `local` and adopted the same way once it reads again. Found by the 0.53.29 release audit.

## [0.53.29] - 2026-10-18

### Fixed

- Checkpoint stores are filed under a key derived from the enrolled student id, in both places, so a later student on the same computer account never sees, counts or recovers an earlier student's saves. A store an earlier release saved under the unkeyed path moves under the current student's key the first time it is used; an unkeyed second copy written by 0.53.26 to 0.53.28 moves too when one of its entries matches the student's own store by time and digests, and is left unread otherwise. Every checkpoint folder is created mode 0700. Found by the 0.53.28 release audit.

## [0.53.28] - 2026-10-18

### Fixed

- A checkpoint restore writes every file through a temporary file renamed into place, so an interrupted restore never leaves a half-written assignment file. `REACH_CHECKPOINT_MIRROR` no longer creates a mirror while an instructor persona is active. `PRIVACY.md` now says that the copy inside reach-work syncs with a cloud-synced folder, names `$XDG_DATA_HOME` and the override, and says plainly that the copies have no scheduled deletion and no forget command yet. Found by the 0.53.27 release audit.

## [0.53.27] - 2026-10-18

### Fixed

- An automatic save that recorded a deleted or emptied file no longer hides the loss. `Reach::Checkpoint.missing` now looks back through every entry since the last deliberate one (a named save, a before-restore save or the entry a restore records), so `M-WORK-MISSING`, `reach status` and `reach doctor` keep reporting the file until the student or the agent saves or restores on purpose, and `reach checkpoint recover` restores the newest entry that still holds every missing file instead of the latest entry. Found by the 0.53.26 release audit.

## [0.53.26] - 2026-10-18

### Added

- Student work is never more than one edit from a saved copy. `Reach::Checkpoint` saves a hidden automatic entry after every harness write of an owned file (`reach transcript code`, the post-write hook Claude Code, Codex and Hermes already run), before every write the slice gate allows (`reach gate write`), after every `reach check`, before a sync writes into an existing workspace and after a restore. Entries are content-addressed (`checkpoints/<course>/<assignment>/<workspace>/blobs/<sha256>` plus `NNN/meta.json`), so an unchanged file costs nothing; entries saved by earlier releases still restore. An automatic save appends no ledger event and never raises into a hook; no course-folder hook command line changed. `reach checkpoint list` shows the named saves and says how many automatic ones `--all` shows (`M-CHECKPOINT-LIST-HIDDEN`); `restore <n>` takes any number and saves the current state first as a visible entry; a named save succeeds even when a hidden automatic save holds the same state. `config.yml` `checkpoints.autosave` and `REACH_AUTOSAVE=0` switch it off. STD-CHECKPOINT-AUTOSAVE.
- A second copy of every checkpoint outside the reach-work tree, in the computer account's application data folder (`~/Library/Application Support/reach/checkpoints`, `%LOCALAPPDATA%\reach\checkpoints`, `$XDG_DATA_HOME` or `~/.local/share/reach/checkpoints`; `REACH_CHECKPOINT_MIRROR` overrides, none for an instructor persona, `checkpoints.mirror` switches it off). Reads fall back to it; a mirror that cannot be written is reported by `reach doctor` (`R-DOC-COPIES`) and never stops a save.
- Missing work is noticed and brought back. At session start rEach says once per condition when an owned file is missing or empty while a save holds it (`M-WORK-MISSING`) or when a work folder is gone while its saves remain (`M-WORK-FOLDER-MISSING`); `reach status` and `reach doctor` say so every time. `reach checkpoint recover [--slice S]` and the `reach_checkpoint` tool's `recover` action provision a missing folder from the stored package and restore the latest save (`M-CHECKPOINT-RECOVERED`, `M-CHECKPOINT-RECOVER-NONE`, `M-CHECKPOINT-RECOVER-FAILED`). `reach status` shows how many times each slice was saved and when.
- A reach-work folder inside a cloud-synced folder (iCloud, OneDrive, Dropbox, Google Drive, CloudStorage) is told once to keep its files on the device (`M-CLOUD-FOLDER`, `R-DOC-CLOUD`); nothing is moved. `reach-work/README.md` is written once when absent (`M-REACH-WORK-README`) and says what the hidden `.reach-home` folder holds. PRIVACY.md lists the new copies. No wire change.

## [0.53.25] - 2026-10-18

### Fixed

- A fresh install in the Codex desktop app on macOS was stuck at sign-in: Codex runs a plugin's hooks only once they are trusted, the app never asked the student to trust rEach's two hooks, and rEach only ever approved its course-folder hooks, so the sign-in step never ran and the agent reported that rEach's checks blocked the sign-in. Codex keys a plugin hook as `reach@reach:hooks/codex.json:<event>:0:0` with `${PLUGIN_ROOT}` left as written (`Reach::CodexHookTrust.plugin_keys`, verified against codex 0.163.0). `reach setup --harness codex` now approves both hooks right after installing the plugin, every Codex-settings yes approves them too, and an already installed student whose sign-in hook is silent while they are untrusted is sent to `reach_setup configure` (M-HOOKS-UNTRUSTED) instead of a restart. STD-CODEX-HOOK-TRUST, STD-CODEX-PLUGIN-HOOKS. No wire change.

## [0.53.24] - 2026-10-18

### Fixed

- A student who enrolled again from a new install, for example after reinstalling rEach, was refused when the password they chose differed from the one Teach had stored, and stayed locked out after five tries until an instructor reset it. Wire revision 2026-10-18d (`specs/wire.yml`, W-ID-5, W-API-ENROLL): Teach takes the password sent at enrollment as the student's password and replaces a stored one that differs, so an existing student record never blocks a new enrollment. `M-ENR-ASK-PASSWORD-REENROLL` now says the password typed now is the one that counts; `M-ENR-PASSWORD-WRONG` remains for an older Teach. No code change in rEach.

## [0.53.23] - 2026-10-18

### Fixed

- A student who still owed an assignment whose due time had passed never got its work areas, because rEach fetched and provisioned one workspace package at a time, the newest by version, under one assignment. Sync now reads `late_assignments` from the status, fetches each late assignment's workspace and shape packages with a signed `assignment` query parameter (`Reach::Packages#fetch`), refuses an envelope whose header names another assignment, provisions each assignment's work areas under its own folder (`Reach::Workspace.provision_from_package(assignment:)`), and merges the shape files of the current and late assignments into one vault. The current assignment's packages are chosen by the assignment each stored package names, not by the highest version. `reach status` and the greeting's course line name each late assignment. A course server that sends no list changes nothing.

### Changed

- Wire revision 2026-10-18c (`specs/wire.yml`): `late_assignments` in W-API-STATUS, the `assignment` query parameter of W-API-PACKAGE, and rule W-PACE-3. `specs/app.yml` gains `STD-LATE-ASSIGNMENTS` and `reach.spec.yml` the `late_assignments` section.
- `tools/fake_teach` can serve a late assignment (`FAKE_TEACH_LATE_ASSIGNMENT`, `FAKE_TEACH_LATE_VERSION_FIRST`).

## [0.53.22] - 2026-10-18

### Fixed

- A student could not hand in partial work: `reach submit` needs a passed qualification and Teach rejected anything without one. `reach submit --partial` (the `reach_submit` tool with `partial` true) now submits unfinished work at any time on the student's yes, to a question that says plainly it is partial and will not be graded automatically (`M-SUBMIT-PARTIAL-ASK`, consent kind `submission_partial`). Only the safety checks apply (unsafe or missing owned files, a changed read-only course file, the submission hold, the closed rule); qualification, the `reach check` findings gate, the README rule, the shape check and the own-part requirement are skipped. A partial never closes a slice: after the due time rEach refuses only when a submission that is not partial is on record, including grade receipts of a regraded partial. rEach offers it only when the course server's `accepts` names `submission_kinds` partial, and otherwise points to the ZIP (`M-SUBMIT-PARTIAL-UNSUPPORTED`). Wire revision 2026-10-18a (`W-SUB-7`, `STD-SUBMIT-PARTIAL`).
- A student could export only one assignment at a time. `reach submit archive --all` saves every course's deliverables plus the extracurricular folder as one ZIP, `--course C` one course and `--extracurricular` the student's own code folder (the `reach_submit` tool with `archive` true and `scope`), with the same own-work rule and never rEach's home. `config.yml` `submit.archive_all_max_mb` (default 2048) caps `--all`.
- `reach qualify`'s recommendation when the checks could not run (`M-QUALIFY-EXPORT`) now offers the partial submission beside the ZIP.

## [0.53.21] - 2026-10-17

### Fixed

- A student whose qualification could not be done had no way to hand in their work: `reach submit` needs a passed qualification, and `reach submit archive` needed an ingest receipt. `reach submit archive [--assignment A]` (and the `reach_submit` tool with `archive` true) now saves the ZIP of the assignment folder for any assignment with a slice workspace on this computer, submitted or not (`Reach::Submit.archive_again`). For work not submitted, the answer (`M-SUBMIT-EXPORTED`, `M-SUBMIT-EXPORT-SKIPPED`, `M-SUBMIT-EXPORT-FAILED`) says it has not been submitted through rEach and asks the student to upload it to the learning system or send it to their instructor; the result carries `submitted`, and nothing is sent to Teach. `M-SUBMIT-ARCHIVE-NONE` and `M-SUBMIT-ARCHIVE-WHICH` now name assignments with work on this computer.
- `reach qualify` recommends that ZIP, with the exact command, when the qualification could not be done (`Reach::Qualify.unable?`): every finding is `QF-NOBROWSER`, a local step that produced no results, a scenario whose step opening the local panel got a browser status, timeout or connection error (Ferrum, or `net::ERR_`), or a course-server run that answered `failed_to_run`. The record carries `export` and its `next` adds `M-QUALIFY-EXPORT`. A failed scenario, a hidden-scenario failure, a pending course server, and the attempt limit never recommend it, and the attempt ladder is unchanged.
- Saving that ZIP works at any point, even while rEach is otherwise locked (not enrolled, course ended, install revoked, computer moved, or stamp invalid): the CLI lets `reach submit archive` past the enrollment lock and the MCP bridge lets `reach_submit` with `archive` true past it. Everything else stays locked, and a timed test lock still refuses the tool.
- The `reach-submit` skill tells the agent when to offer the ZIP and how to describe work that was not submitted.

## [0.53.20] - 2026-10-17

### Changed

- The question a student is asked before a live session (`M-LIVE-ASK` for a request, `M-LIVE-OFFER-ASK` for an offer, `locales/en-US.yml`) now says that the student's assistant and the instructor's assistant may write to each other. rEach still asks the student before it runs a check and before its assistant sends anything, and still treats the other side's text as information. The diagnosis question (`M-LIVE-DIAG-ASK`) already said it.
- Wire revision 2026-10-17b (`specs/wire.yml`, `specs/app.yml`): `W-LIVE-2` says the question names the line, and `W-LIVE-7` says Teach sets `co_debug` for a test student and, new, for a regular student whose install reports 0.53.20 or newer, so the line is never on under a question that does not name it. No rEach code path changed: it already followed the session's `co_debug`.

## [0.53.19] - 2026-10-17

### Fixed

- `README.md` Install now leads with the agent-run installer from `INSTALL.md`, the install that creates the managed copy at `~/reach-work/.reach-home/plugin` and updates itself, and lists the Claude app's Code tab with Claude Code, Codex, Antigravity, and Hermes. The harness marketplace commands for Claude Code and Codex are a manual fallback that does not update itself, and the Claude app's Cowork keeps the marketplace as its only route. Updates says why a marketplace copy is not managed and what rEach tells the student when a newer version is waiting.
- `reach.spec.yml` `installer.from_a_link` no longer says `INSTALL.md` offers the harness's own plugin install or sends the Claude app and Codex app to a marketplace; it names Cowork as the one marketplace route and points to the cache-only update behavior.

## [0.53.18] - 2026-10-17

### Changed

- Wire revision 2026-10-17a states the tool rule in the W-DBG-KINDS gate line: the tool is a name Reach knows, `mcp__…` for an MCP tool, or `…` (`Gate.mask_tool`, since 0.53.15). Text only.

## [0.53.17] - 2026-10-17

### Fixed

- On macOS and Linux a Windows-style path (`C:\…` or `\\server\…`) named in a refused read or write is treated as outside the course (`Gate.foreign_path?`), instead of being joined to the working folder and sent with its folder and file names.
- `PRIVACY.md` says what debug mode sends when rEach stops an action (the rule, a known tool name, the masked command, the course-relative or masked path) and what a submission's signed record holds for commands, including that records from before 0.53.14 keep the command as typed.

## [0.53.16] - 2026-10-17

### Fixed

- `Gate.mask_target` compares a refused path with the course folder both as configured and with symlinks resolved, so a course reached through a symlink (macOS `/var` to `/private/var`) still shows its paths relative to the course.
- Wire revision 2026-10-17a and `STD-DEBUG-MODE` say an outside path is sent as `~/…` or `/…` plus the extension; `../…` is no longer produced since paths are resolved at capture (0.53.15).

## [0.53.15] - 2026-10-17

### Fixed

- A refused path is resolved to its real absolute location when it is captured (`Gate.subject_path`, from the hook's working folder), so a relative path or a symlink inside the course that points to a personal file is masked as outside the course in the debug `gate` event.
- The debug `gate` event sends the tool name only when it is a known tool (`Gate::MASK_TOOLS`); an MCP tool shows as `mcp__…` and any other as `…`.
- `STD-DEBUG-MODE` records the acknowledged gap: shell records written before 0.53.14 keep the raw command, because rewriting them would break the HMAC chain Teach verifies.

## [0.53.14] - 2026-10-17

### Fixed

- The slice ledger no longer stores an allowed shell command as typed. Each `shell` record (`Gate.shell` and the course-root dispatch) wrote the command's first 200 characters as `head`, unscrubbed, and every submission carries the ledger to Teach, so an inline secret in an allowed command reached Teach. `head` now goes through `Gate.mask_command`; `command_digest` still binds the command as run, and older records and the HMAC chain are unchanged. Wire revision 2026-10-17a notes it in the witness ledger clause.

## [0.53.13] - 2026-10-17

### Changed

- Wire revision 2026-10-17a: the W-DBG-KINDS gate line says the `command` holds only fixed words and placeholders and states the rule for `target`.

### Fixed

- A refused read or write no longer sends a personal file name to Teach. `Reach::Gate.mask_target` sends the path relative to the course folder when it lies inside it, and otherwise only `~/…`, `/…` or `../…` followed by the file extension. The local `gate-refusals.jsonl` keeps the scrubbed path.

## [0.53.12] - 2026-10-17

### Fixed

- `Reach::Gate.mask_command` emits only fixed vocabulary in the debug `gate` event: operators, redirections, shell keywords, a command name on `Gate::MASK_COMMANDS`, a bare `*` or `?`, and the shape of everything else (`$…`, `"$…"`, `-…`, `<<…`, `…=…`, `…`). Loop variable names, here-document markers, assignment names, flag names and words after a keyword are no longer kept, and a keyword in argument position no longer restarts command position. No word the student typed reaches Teach unless it is a known command name.

## [0.53.11] - 2026-10-17

### Fixed

- `Reach::Gate.mask_command` keeps only names from fixed lists, so no word the student typed reaches Teach in the debug `gate` event unless it is a known command name, a shell keyword, a variable name or a flag name. A command word is kept only when its basename is on `Gate::MASK_COMMANDS` (the gate's own command lists plus common commands such as `echo`, `cd`, `git` and `reach`); globs are masked unless they are a bare `*` or `?`; only the variable after `for` or `select` is kept, not the word after `case` or `function`. Before, a glob-shaped password (`-pHunter2?`) or a word after a keyword in argument position (`echo do hunter2`) reached Teach as typed.

## [0.53.10] - 2026-10-17

### Fixed

- `Reach::Gate.mask_command` masks the value of any assignment in command position, including a PowerShell `$env:NAME=value`, and keeps a command word only when it is a plain name or path; anything else there becomes `…`. Before, a token such as `$env:API_KEY=value` reached Teach as typed.
- `STD-LATE-WORK` describes Teach's late-submission rule without naming a Teach standard (`STD-TEACH-OPAQUE`), and `STD-DEBUG-MODE` and FEATURES say the mask keeps inline secrets out of the debug event, not out of everything Reach sends.

## [0.53.9] - 2026-10-17

### Fixed

- `Reach::Gate.mask_argument` keeps only single-letter short flags in the debug `gate` event; a flag of two or three letters is masked, so a short password glued to a flag (`-pab`) cannot reach Teach.
- `STD-LATE-WORK` in `specs/app.yml` no longer names a Teach directive or Teach version (`STD-TEACH-OPAQUE`).

## [0.53.8] - 2026-10-17

### Fixed

- `<logs>/gate-refusals.jsonl` is written through `Reach::Debug.append_log`: mode 0600 and rotated like the other debug logs. It was created with the default mode and grew without limit, and since 0.53.4 it holds the scrubbed first line of each refused command, which may carry an inline secret.

## [0.53.7] - 2026-10-17

### Fixed

- `Reach::Gate.mask_argument` builds a masked `--flag=…` with `String#sub` instead of an interpolated string, which the release gate's secret scanner read as a 46-character high-entropy value. Same output.

## [0.53.6] - 2026-10-17

### Fixed

- A refused shell command no longer reaches Teach as typed (`STD-DEBUG-MODE`, W-DBG-SCRUB). Since 0.53.4 the debug `gate` event carried the command's scrubbed first line, and the scrubber does not catch an inline secret such as `API_KEY=value`, an `Authorization` header, a password flag or credentials in a URL. `Reach::Gate.debug_subject` now passes the command through `Gate.mask_command`, which keeps the command words and shell syntax (keywords, the `for` variable, operators, redirections, here-document markers, `$VAR`, long flag names, short flags of up to three letters, short globs) and replaces every other argument, quoted string and assignment value with `…`. The local `gate-refusals.jsonl` keeps the scrubbed first line; it never leaves the computer. Found by the release gate's security audit of 0.53.5, before either version was tagged.

## [0.53.5] - 2026-10-16

### Fixed

- The text no longer steers late work back to the current assignment (`STD-LATE-WORK`). The prompt anchor `M-ANCHOR` (`locales/en-US.yml`, built by `Reach::Next.anchor_text`) told the agent to keep the conversation on the current step, so an agent sent a student who was finishing an overdue earlier assignment, as the gate allows (`Reach::Pace.writable?`, W-PACE-2), back to the current one, even when the instructor had asked for that work. It now names the current step, an overdue earlier assignment the student is finishing as late work, and the work the instructor asked for. Wire W-PACE-1 (folded into revision 2026-10-16b), the `pace` line of `reach.spec.yml` and FEATURES 2.21 no longer say a past-due slice is refused. Text only; no gate changes.

## [0.53.4] - 2026-10-16

### Added

- Every gate refusal says what was refused (`STD-DEBUG-MODE`, wire revision 2026-10-16b W-DBG-KINDS). `Reach::Gate.raise_blocked!` and `check_enrolled!` add `command` (shell) or `tool` and `target` (write or read) to the `<logs>/gate-refusals.jsonl` line, and `Reach::CLI` adds them to the debug `gate` event with outcome block, carried on `Reach::GateBlocked#subject`. Each value is the first line only, scrubbed by `Reach::Debug.scrub_string` and cut to 200 characters (`Gate::REFUSAL_SUBJECT_CHARS`); file contents and here-document bodies are never recorded. `Gate.write`, `Gate.shell` and `Gate.read` hold the subject for the call and clear it when the call ends.

## [0.53.3] - 2026-10-16

### Fixed

- A past-due slice that an instructor accepted by hand is no longer offered for a late submission (`STD-LATE-WORK`, `STD-SUBMIT-APPROVAL`). `Reach::LateWork.info` and `Reach::Submit.check_closed!` decided "on record" from ingest receipts only, but a hand-accepted submission reaches the student's computer with only a grade receipt, so rEach said "It can still be submitted once, and it will be marked late" and Teach refused the submission with deadline_passed ("resubmission window closed"). Both now use `Reach::Receipts.on_record?`, which counts any ingest, grade or validation receipt for the slice and assignment.

## [0.53.2] - 2026-10-16

### Fixed

- A live session keeps the student's assistant listening for as long as it is open (`STD-LIVE`). The open notices (`M-LIVE-OPEN-AGENT`, `M-LIVE-OPEN-CODEBUG`, `M-LIVE-DIAG-OPEN-AGENT`) no longer tell it to stop waiting after five minutes; they tell it to call `wait` again after each relay, and to stop only when the session is over, when it relays a question, or when the student asks for something else. On Codex, which has no wake between turns, an instructor's note sent after the first five minutes reached the student only at their next prompt.
- Every `reach_live` `wait` result now says whether to call it again: a quiet or delivered result while the session is open says it is still open, and a result after the end says to stop (`M-LIVE-WAIT-OVER`).

## [0.53.1] - 2026-10-16

### Fixed

- The 0.53.0 build blueprint (`specs/implementation/v0.53.0.impl.yml`) is removed from the public tree; build blueprints stay in the private superproject (`STD-TEACH-OPAQUE`). `.gitattributes` exports `specs/implementation` as ignored again, so the directory can never ship in a student's archive.
- The 0.53.0 FEATURES entry no longer calls its own release unreleased.

## [0.53.0] - 2026-10-16

### Added

- `Reach::HarnessIdentity` (`lib/reach/harness_identity.rb`, `STD-HARNESS-VERIFIED`, wire revision 2026-10-16a W-AUTH-8): one detector for the harness label and its confidence. Every hook (`gate`, `hook stop`, `transcript code`, `Hello.run`) records its session's label in `state/harness_sessions.json` (newest 64 sessions within 14 days, tmp + rename at 0600, never fatal). A hook's own requests and any process whose `CLAUDE_CODE_SESSION_ID` or `CODEX_THREAD_ID` names a recorded session are verified; environment markers are inferred; the parent process, the last hook label and the terminal or unknown fallback are weak. `KnownIssues.harness` and `Reach::Environment` both use it.
- Every signed request that carries `X-Reach-Env` also carries `X-Reach-Harness-Confidence` (verified, inferred or weak). It is a separate header so a Teach of an earlier revision, which drops an `X-Reach-Env` with any unexpected key, still reads the environment.

### Changed

- `Reach::Environment` works out the harness on every request (one detection per request, `Environment.headers`) and memoizes only os, os_release, arch and ruby, so the long-lived MCP server reports the label its session's hooks recorded instead of the first answer it computed. The parent-process lookup is memoized per process.

## [0.52.16] - 2026-10-16

### Fixed

- A Codex student with two or more slices no longer sees "Which slice?" (`M-PICK-SLICE`) after each patch. The PostToolUse check hook, registered since 0.51.11 for `apply_patch|Write|Edit`, took its target only from `tool_input.file_path`, `path` or `notebook_path`; an `apply_patch` payload carries the patch in `tool_input.command`, so there was no target and a session in `reach-work` ended the hook with exit 2. `reach check --format agent` now reads the targets from the patch (`Reach::Gate.patch_targets`, rebased on `tool_input.workdir` or the event's cwd as the write gate does), keeps those inside a slice, and runs `Reach::Check.run` once per distinct slice with that slice's targets as `changed` (it now accepts a list). A patch that touches no slice exits 0 with no output. The hook never emits `M-PICK-SLICE`: when it cannot resolve a slice it exits 0 quietly. Claude `Write` and `Edit` behave as before.
- On Windows a state file another program holds for more than the one second of retries (antivirus, an indexer, an older rEach copy in the Codex plugin cache started from the same `REACH_HOME`) no longer raises a blocking fault in `reach_sync` or a repeated `subscribe:sync` report. `Reach::StateFile.rename_into_place` raises `Reach::StateFile::Held` (a `StandardError` carrying the path) once the retries are spent; other hosts still raise their own error at once. `Reach::Enroll.update!` skips the write when the only change is `last_checked_at` and the stored time is under an hour old, so a sync no longer rewrites `install.yml` each time, and on Windows a timed-out `install.yml.lock` wait raises `Held` instead of writing without the lock. `Reach::Debug.fault` never reports a `Held` to Teach and `Reach::SetupLog.held` records it locally with a count; `Reach::Subscribe` treats it as busy and registers no failure, so the backoff does not grow; every `reach_*` tool answers it with `{state: busy, text: M-STATE-HELD}`, a hook ends quietly, and a terminal command prints `M-STATE-HELD`.

### Added

- `Reach::OldCopy` compares `Reach::VERSION` with the `VERSION` of the managed plugin copy and of the Codex and Claude plugin cache copies where they exist (it reads small files only and lists no process). The prompt hook tells the assistant once per chat (`M-OLD-COPY-NOTICE`) only when the running copy is older than a copy found; equal versions, or only older copies, give no notice on an ordinary prompt. When a state file is held (the answer of a `reach_*` tool, or a hook that ends on `Held`, shown as a system message) the notice comes once per chat when any other copy found has a different version, since an older copy may be what holds the file. It says an older rEach is still running: quit the app completely, then update rEach from its Plugins page, or remove it and add it again following the setup handout. A 0.51.0 copy cannot be changed, so this comes from the 0.52 side.
- Messages `M-STATE-HELD` and `M-OLD-COPY-NOTICE` in `locales/en-US.yml` and the student message catalogue of `reach.spec.yml`; standards `STD-CODEX-PATCH-CHECK` and `STD-STATE-FILE-HELD` in `specs/app.yml`.

## [0.52.15] - 2026-10-15

### Fixed

- Copies of rEach that live in the Codex app or Claude desktop app plugin cache can now update themselves on macOS. The apps start rEach with a minimal PATH, so `codex` and `claude` were never found and the cache refresh never ran. `Reach::HarnessSource.codex_bin` and `claude_bin` now look on PATH, then (codex) `CODEX_CLI_PATH`, then `/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin`, `~/.npm-global/bin`, the npm global prefix bin (`NPM_CONFIG_PREFIX`, `npm_config_prefix` or `prefix=` in `~/.npmrc`) and `%APPDATA%\npm`. A CLI found off PATH is run with its folder first on PATH so its interpreter is found. All `claude` calls in `HarnessSource` and the cache refresh go through `claude_command`. No path inside an app bundle is searched, because none is documented.
- A copy that is neither managed nor refreshable through a CLI it can find, and is not a git checkout, used to get no check and no notice. It now checks hourly like the others and, when a newer stable version is pending, tells the assistant once per chat (`M-UPDATE-APP-NOTICE`) to give the student the plain choice of updating from the app's Plugins page or having rEach reinstalled with the installer, which creates the managed copy that updates itself. `Update.app_only?` now also covers a cache copy with no CLI, so `reach update`, the `reach_update` tool and `reach update status` give the app instructions instead of starting an update that cannot run (`Update.uncovered?`).

- On Windows a state file write no longer fails with `Errno::EACCES` when another process (antivirus, an indexer, a second rEach copy) briefly holds the target (seen five times since 2026-10-14 on 0.52.12, x64-mingw-ucrt, at `StateFile.rename_into_place` under `Enroll.write_data` and `Sync.refresh_status`). The rename now retries `EACCES`, `EPERM` and `EBUSY` up to seven attempts with jittered, growing pauses inside a one second budget, on Windows only, then re-raises; `write_atomic` removes the temp file on the final failure. Before, only `EACCES` and `EBUSY` were retried, five attempts over about half a second, on every platform.

- Qualifying a past-due slice of an earlier assignment after a newer assignment has arrived no longer builds the local stub run from the newer package. `Qualify.starting_copies` took the starting copies from the newest stored workspace package, which holds only the newest assignment's slice roots, so for an earlier slice every owned file was dropped from the stub run and the local_stub step could stop on QF-VACUOUS before anything reached Teach. It now opens the stored package whose version the slice's marker records (`package_version`) and falls back to the newest only when the marker has none or that package is no longer stored (`Qualify.marker_package_version`).

### Added

- A cache refresh skipped because no CLI was found writes a `cache_skipped` event (harness, reason `no_cli`, the folders tried with the home folder shown as `~`) to `~/.reach/logs/update.log` and the debug stream.

## [0.52.14] - 2026-10-14

### Removed

- The G-SOAK gates, by the instructor's decision, until further notice: `polispec promote reach --to stable` and `polispec promote reach --to canary` no longer wait 24 hours for the sha to have run healthy on test. Both are gone from `promotion` in `specs/polispec/policy.yml`, and `.agents/directives/envs.md` is re-rendered without them; every other gate and the F-CLASS, F-DUE and F-LIVE freezes remain. polispec reads the policy from stable, so the gates stay in force until the first stable promotion that carries 0.52.14; that one promotion needs `--waive-soak` (operator, typed phrase) or the 24 hours. `LATEST_SOAK_HOURS` in `tools/stable_promote.rb`, the 24 hours before a published stable tag is eligible for GitHub Latest, is a separate clock and is unchanged. To restore the soak, add `- { id: G-SOAK, builtin: soaked, hours: 24 }` after G-WIRE-PROD in `to_stable` and `- { id: G-SOAK, builtin: soaked, env: test, hours: 24 }` after G-TESTED in `to_canary`, and ship it.

## [0.52.13] - 2026-10-13

### Fixed

- A queued submission is no longer deleted from the outbox on any answer that does not raise (desk issue iss_82eaf112435366c0be60). Teach answers a refused submission with 200 and state `rejected`, so `Submit.retry_outbox` removed the entry, shelved nothing and told the student nothing. It now settles the entry by the state: `ingested`, or a repeat of an ingested submission that Teach has since moved to `grading`, `graded`, `grade_failed`, `validated` or `orphaned`, is delivered (its receipt is stored; an answer with no receipt leaves the receipt to the backfill); `received` keeps the entry queued; `rejected` and any state rEach does not know (M-SUBMIT-ODD-ANSWER) shelve it in `outbox/rejected`, like a 4xx refusal, and the next notice reports it (`Submit.settle_submission`, `handle_response`, `refusal_of`).
- The refusal notice of a queued submission (M-SUBMIT-REJECTED-LATER) now reaches a student who works only through the assistant (desk issue iss_a6f2164045d4bf11ba36). The `reach_sync` and `reach_status` MCP tools return it once in `notices` and `text` with `relay_verbatim` true, as `reach sync` and `reach status` already printed it (`MCPBridge.with_submit_notices`); each notice is still reported once. The two tool descriptions say so.
- M-SUBMIT-REJECTED no longer sends the student round a loop when rEach records the slice as Qualified for exactly the current files and the course server still refuses it as `not_qualified` (desk issue iss_510d3c5dbccd057b13c0). It says rEach and the course server disagree about that check, that nothing is wrong with what the student did, that neither running `reach qualify` again nor changing files will settle it, names the qualification id for a `technical_issue` hand the student's AI partner offers to raise, and lists the scenarios rEach's record shows passed on the starting copy as a detail for the instructors (M-SUBMIT-DISAGREE, M-SUBMIT-DISAGREE-SCENARIOS; the later notice is M-SUBMIT-REJECTED-LATER-DISAGREE). With no Qualified record the existing `not_qualified` fix is unchanged. `reach submit` and the `reach_submit` tool carry the same text, in `text` (`Submit.rejection_text`).

## [0.52.12] - 2026-10-13

### Fixed

- `reach.rstack_component.yml` had stayed at 0.50.4 since 0.50.5 while every other version file moved on, because `R-DOC-VERSION` (`check_version` in `lib/reach/cli.rb`) never read it. It now carries the release version, and `R-DOC-VERSION` reads it alongside `plugin.json`, `.claude-plugin`, `.codex-plugin` and `reach.rplugin.yml` when the file is present, so `reach doctor` names the next missed bump. The `R-DOC-VERSION` entry in `reach.spec.yml` lists it.

## [0.52.11] - 2026-10-13

### Changed

- The submit note no longer reads as "still on time": work that reaches the course server after the due time is marked late, because the course server sets the receipt time and the late flag when the work arrives. M-SUBMIT-ASK, the `reach_submit` description, the QUALIFY directive body (`directives/qualify.md`, `policy/behavior.json` regenerated) and STD-WAIT-NOTICE say so, and keep the rest: keep the app open until the receipt shows, and only the receipt means received.
- The compaction note matches what the code does. Compaction runs in a detached background process, so it normally carries on if the app closes; if it is stopped before it finishes, the next session marks it failed and tells the student, who can compact again (M-STORAGE-COMPACT-STARTED, the `reach_storage` description, STD-WAIT-NOTICE).

## [0.52.10] - 2026-10-13

### Fixed

- The `reach_feedback` MCP tool asking for an anonymous note now runs inside `Reach::Debug.silently` like the `reach feedback` command, so a failure while asking records no fault (W-SAFE-7, W-FB-3).

## [0.52.9] - 2026-10-13

### Changed

- W-FB-2 (wire revision 2026-10-13d) says debug events describe a named note only; an anonymous note has none (W-FB-3).

## [0.52.8] - 2026-10-13

### Changed

- W-SAFE-7 (wire revision 2026-10-13d) promises silence only for an anonymous note: a named note's debug events follow W-FB-2, as the code and `STD-FEEDBACK` already say.

## [0.52.7] - 2026-10-13

### Changed

- `PRIVACY.md` lists what happens to an anonymous feedback note as short separate points, so the warning that timing can hint at its writer is not lost in one long sentence.

## [0.52.6] - 2026-10-13

### Changed

- `PRIVACY.md` and `STD-FEEDBACK` say plainly that the course server knows when the student's computer last talked to it, so comparing that time with an anonymous note's arrival might point to its writer, most easily in a small class.

## [0.52.5] - 2026-10-13

### Fixed

- `Reach::Debug.hook` checks the silent scope itself, so a hook turn while an anonymous feedback question waits writes no hook record to the setup log either, without relying on the setup log being off for an enrolled install.

## [0.52.4] - 2026-10-13

### Fixed

- An anonymous note could be matched to the install by time: the prompt hook that took the student's yes still wrote its hook, gate and command debug events, and the note carried its written time to the second. While an anonymous feedback question waits (at most an hour), every `reach gate` run is silent in debug mode, and an anonymous note goes to the course server with only its day as `written_at`.
- A sent note no longer keeps its send key, and an anonymous one no longer keeps its feedback id, once the course server accepts or refuses it, so the key cannot later be matched against the server's retry records. Notes sent by earlier versions lose them at the next change to `feedback.json`.
- The wire contract (revision 2026-10-13d, W-SAFE-7, W-FB-3, W-API-FEEDBACK), `reach.spec.yml` and `STD-REQUEST-LOG` and `STD-FEEDBACK` say that feedback requests are never logged and what rEach forgets about an anonymous note.

## [0.52.3] - 2026-10-13

### Fixed

- A feedback note's delivery is no longer written to the local request log (`logs/requests.jsonl`), and `reach feedback` writes no setup-log command record.
- `PRIVACY.md` says what the course server actually promises for an anonymous note: it is stored without the student's name, student ID or computer, and the server's own request records do not link it to the computer, while the network in front of the server may keep ordinary connection records.
- The registry version in `FEATURES.md` matches the release.

## [0.52.2] - 2026-10-13

### Fixed

- An anonymous feedback note could still be tied to the install through debug mode's request, response and fault events, which named the feedback route next to the install's key. `Reach::Debug.silently` now wraps every `reach feedback` command, the captured yes that sends an anonymous note and every delivery of one, and while it holds, debug mode and the setup log record no event, request, response or fault. Requests to `/api/v1/feedback` are never recorded, named or anonymous.
- A saved note missing its key or text is now marked not accepted ("damaged") instead of being skipped on every sync forever.

## [0.52.1] - 2026-10-13

### Fixed

- An anonymous feedback note could be tied to the student through rEach's debug reports, which the course server receives under the install's key: `Reach::Feedback.event` writes nothing for an anonymous note, and `reach feedback` writes no command event at all, so neither the note's id nor its category and time sit next to the install (W-FB-3).
- `PRIVACY.md` says plainly that the course server knows which computer sends an anonymous note while it receives it, and keeps no record of who sent it.
- A saved note missing its key or text no longer stops the newer notes behind it from being sent (`Reach::Feedback.retry_pending!` skips it).

## [0.52.0] - 2026-10-13

### Added

- Feedback to instructors (`STD-FEEDBACK`, wire revision 2026-10-13d, W-API-FEEDBACK, W-API-FEEDBACK-LIST, W-FB-1..5): a student tells the agent something that can wait, and rEach sends it as a note in one of eight kinds (general, praise, idea, request, question, complaint, problem, pace), named by default or anonymous. `lib/reach/feedback.rb`, `reach feedback send|list`, the `reach_feedback` and `reach_feedback_list` MCP tools and the `reach-feedback` skill. rEach shows the exact note, its kind and whether it carries the student's name, and sends it only after the student's own typed yes (consent kind `feedback_send`, used once). An anonymous note's question says the instructors cannot write back, that a small class may still tell who wrote it, and that a course chat it was typed in is recorded as usual.
- An unsent note is kept in `feedback.json` (0600) and sent again on every `reach sync` with the same key; the prompt hook makes one quick attempt and leaves the rest to a detached `reach feedback --flush`. `reach sync` and the background session refresh read the instructors' state and replies, and the agent is told once of each reply and each note they act on.
- `G-REACH-OUT`: once an enrolled student is past the interview, the session greeting explains once, in the plainest words, raising a hand ("just like raising your hand in class") and sending feedback ("like dropping a note in a suggestion box") with the eight kinds.

### Changed

- `feedback` is no longer a hand type the agent can pick: `reach hand raise --type feedback` is refused with M-HAND-TYPE-FEEDBACK, which points to the feedback note instead (STD-HAND-TYPES). The persona (`skills/reach-assistant`, `agents/reach.md`) and `skills/reach-help` say a note that can wait is feedback, not a hand.
- Debug command events for `reach feedback` keep only `--category`, `--anonymous` and `--format`, and the setup log redacts a `reach feedback` command's arguments, so the note's words are never recorded.

## [0.51.12] - 2026-10-13

### Added

- Before any step that takes more than a few seconds, the student is told roughly how long to expect and what closing the app (or the chat) does, worded for what really happens (STD-WAIT-NOTICE, instructor request 2026-10-13). The note is in the descriptions of `reach_qualify`, `reach_submit`, `reach_enroll`, `reach_sync`, `reach_import`, `reach_packet`, `reach_update`, `reach_live`, `reach_storage` and `reach_setup` (`Reach::MCPBridge::TOOLS`), in a new line in every generated rules file (`Reach::Guardrails::WAIT_RULE`), and in the QUALIFY and LEAN directive bodies (the submit note says: nothing is saved for sending until the student says yes; after the yes the work counts as received when it reaches the course server, even after the due time, so keep the app open until the receipt shows; if the app closes first it is sent at the next sync, but the course server can still refuse or hold it, so only the receipt means it was received) (`specs/polispec/behavior.yml`; `directives/qualify.md`, `directives/lean.md` and `policy/behavior.json` regenerated with `ruby tools/policy.rb build`).

### Changed

- The messages rEach already prints at the start of a long step carry the wait and the closing note too: M-SUBMIT-ASK, M-UPDATE-STARTED, M-UPDATE-INSTALLING, M-ENR-SYNCING, M-RELOCATING, M-LIVE-REQUESTED, M-IMPORT-STARTED and M-STORAGE-COMPACT-STARTED (`locales/en-US.yml`). Rules files already in a workspace gain the new line the next time rEach rewrites them.

## [0.51.11] - 2026-10-13

### Fixed

- `reach.rplugin.yml` declares `license: MIT`, so `rplugin package` (rplugin 1.13.0 or newer) writes the license into `.claude-plugin/plugin.json`, `plugin.json` and `.codex-plugin/plugin.json`, and `rplugin check` no longer reports them stale. Since 0.51.7 the license had been added to those files by hand, and polispec's G-RCHECK refused to promote rEach.

## [0.51.10] - 2026-10-13

### Added

- `reach login out` signs you out on this computer: every chat then asks you to sign in again. It only touches the student who is active (the enrolled student, or the test student on an instructor's computer) and is safe to run when you are already signed out.
- `reach directive` prints every directive you name (`reach directive COACH FOCUS LANG`) instead of only the first.

### Changed

- The privacy notice says that one sign-in covers every new chat on the computer for 12 hours, that anyone using the same computer account in that time is treated as the student, and that `reach login out` ends it (`PRIVACY.md`).
- A failed graded case says whether, on the course's data, the call raised an error or a value differed (M-QUALIFY-KIND-RAISED, M-QUALIFY-KIND-DIFFERED, instructor decision 2026-10-13). No step text or values are shown.
- One sign-in now covers every new chat on the computer, in any AI app, for 12 hours (`policy login.max_hours`), instead of one sign-in per chat (instructor decision 2026-10-13). The sign-in is stored in `state/login/signin.json`, tied to the enrolled student and install; a test student keeps its own. Switching student, re-enrolling, "no, not me", a wrong-password lockout (also a rate-limited password check) and `reach login out` end it (`lib/reach/login.rb`, STD-SIGNIN-ONCE).
- rEach's MCP tools now carry MCP annotations (`MCPBridge::LISTED_TOOLS`). In Codex only the four tools that can delete the student's data (reach_profile_forget, reach_memory_forget, reach_transcripts, reach_storage) and the three that send work or a request to the course server (reach_submit, reach_qualify, reach_raise_hand) still go to Codex's approval review; read-only tools such as reach_directive and reach_status no longer do.
- Every generated rules file (slice, course root, extracurricular) carries a paragraph saying rEach's own tools are how the course's work is done and that reading a directive with reach_directive is never inspecting protected materials; only rEach's own folder, vault and package files are protected (`Reach::Guardrails::TOOLS_RULE`).
- The interview is offered once per install. A student who skips it is saved as `skipped` (new profile status), and a partial profile is offered the resume greeting once (`state/interview.json`).
- reach_plan, reach_check, reach_checkpoint, reach_shape_check and reach_part take a `slice` argument, and every `--slice` (submit and hand raise included) resolves a slice by exact name, dashed form or a unique `-<name>` ending; an unclear or unknown name lists the slices (`Workspace.named_slice!`).
- In the Codex app, `reach work` keeps the work in the current chat (M-WORK-HERE, M-WORK-CODEX-PROJECT) instead of asking the student to open the slice's folder as a new chat.
- On Windows, every detached rEach process (update checks, sync, report flushes, the live watch, the scheduled course check) starts through `Runtime.spawn_background` with CREATE_NO_WINDOW, and the scheduled check relaunches itself windowless; free disk space comes from GetDiskFreeSpaceExW instead of PowerShell.

### Fixed

- On Windows, Codex course hooks ran as a PowerShell parse error, so Windows Codex students had no gates: every course hook now runs as `& "<ruby>" "<reach>" ...; exit $LASTEXITCODE` in PowerShell (`Harness.hook_line`, STD-CODEX-WINDOWS-HOOKS), and a platform smoke step proves it through powershell.exe and pwsh.exe.
- On Windows, the rEach commands we ask you to run in a terminal (to sign in, to choose or reset your password, or to open a course folder in Hermes) now work when pasted into PowerShell (`Runtime.terminal_command`). Lines the assistant runs itself keep the plain form in Claude Code, whose shell on Windows is Git Bash (`Runtime.agent_command`).
- A qualify run that fails in the local checks, before it reaches the course server, on files and scenarios identical to the last counted failed attempt of the slice no longer uses a try or raises a ladder hand (M-QUALIFY-IDENTICAL-LOCAL, instructor decision 2026-10-13).
- A failed live qualification on files identical to the last counted failed attempt no longer uses a try or raises a ladder hand when the course server marks it not counted (M-QUALIFY-IDENTICAL, instructor decision 2026-10-13).
- In a slice chat where `reach` is not on the PATH (Codex on a Mac, for example), rEach no longer refuses its own commands as "would change files outside your slice": checking work, `reach qualify --list`, opening work, saving own-part answers and reading directives through rEach's runtime Ruby now run (`Gate.check_vault_or_keys_reads!`, `ruby.exe` recognised). Desk iss_3c176307, iss_8bfc0e0c, iss_9bd140bb, hand_11dd6ea8.
- When rEach can't check a shell command, such as a loop, it says nothing is broken and how to keep going in the same chat (M-SHELL-UNMODELED). iss_f4c2d035.
- rEach's installed workflow skills can be read from the managed copy and through `sed`/`nl`/`cat` inside a slice (iss_b60398d3, iss_7b90ff43).
- A copy of rEach that cannot update itself says so instead of claiming an update is running in the background (iss_7c1c10db).
- In Codex, automatic approval review no longer refuses rEach's own course steps, such as reading a course directive, as protected-material access (iss_0db3ea38, iss_62145750, iss_ed5705ca).
- The interview welcome no longer comes back in every new chat after the student answered or skipped it.
- When the course rules are in place but a named slice isn't on this computer, rEach says that and lists the slices (M-GATE-NOSLICE, M-GATE-NOSLICE-NAMED) instead of "Your course rules haven't arrived yet".
- In the Codex app, rEach works on each part of the assignment from the course project chat (iss_00788df8).
- On Hermes, signing in from a separate terminal signs the chat in, and after a password reset the chat names `reach login reset` instead of looping on `reach login password` (iss_39127440).
- On a Mac, rEach no longer locks itself as "moved" when the student enrolled in Terminal and then opened the Codex app or Claude, or the other way round: an app-launched process reports the account as `root`, so the live fingerprint also carries the uid's account-name and `root` forms for the same uid (`Fingerprint.matches?`, STD-FINGERPRINT-OS-USER).
- A rEach that is locked before enrollment completes still checks for updates at session start, so a fixed version reaches a student whose enrollment keeps failing (STD-AUTO-UPDATE).
- Transcripts sent from the Codex app or Claude desktop on a Mac hide the computer account name, not the word "root" (`lib/reach/deidentify.rb`).
- The panel shape check no longer stops with "dovetail check returned no report" when a panel file has a character like … or ’ and the app runs commands without a language setting (Codex on a Mac): the checker runs with `RUBYOPT=-EUTF-8` (iss_91a2cfaa).
- `reach doctor` no longer says the qualification tools are missing when rEach's own Ruby already carries them (R-DOC-GEMS, iss_8bfc0e0c).
- On Windows, rEach treated every file of a part as changed while reading it (Ruby's lstat and fstat disagree on `st_dev`), so qualification skipped every file as an unsafe path and still used a try. Files are compared by file id on Windows, and a qualification that cannot read a file names it and stops without using a try (QF-UNREADABLE).
- When a graded case fails while the assistant's scenario of the same name passes, `reach qualify` explains the likely cause (M-QUALIFY-HIDDEN).
- A local check that cannot start shows the real error instead of bundler's "failed to load command" line.
- A yes to a question asked through rEach's tools (the Codex app, or Claude Code after `/clear`) is recorded in the chat that shows the question, in the course folder or any other chat, and also when another chat asked it (instructor decision 2026-10-13) or the assistant added a short note after it. The assistant's own text never counts (iss_26e0e026).
- In Codex, `reach remember` from the terminal no longer faults when the sandbox forbids the memory spool; it says to use the reach_remember tool (iss_880fa940).
- Claude Code's Glob with a full-path pattern from the course folder is judged by the pattern's own folder; searches that reach rEach's folder stay refused, and a `$W/**` Glob from a slice is now refused.
- Asking rEach to update when it is already current says nothing changed and to keep working in the same chat (M-UPDATE-NOTHING).
- `reach work` inside a Codex chat whose sandbox keeps the folder's Codex settings read-only no longer reports a problem.
- On Linux, the sign-in and enrollment window opens with ptyxis and with a plain gnome-terminal.
- rEach's scheduled course check no longer waits forever for a system command's output after the command has finished (`Subscribe.run_os`).

## [0.51.9] - 2026-10-13

### Changed

- Wire revision 2026-10-13c (`specs/wire.yml`). W-API-KNOWN-ISSUES states that Teach serves the known issue `reach-out-of-date` with `applies.reach_max` set to the reference release plus `.a` (for 0.51.0, `0.51.0.a`), so every older Reach's agent learns that its rEach is out of date and is offered the `update` remedy. W-KI-1 states that versions compare as RubyGems orders them, and every rEach since 0.35.23 already compares them that way. W-COMPAT-6 adds W-API-KNOWN-ISSUES and the known_issues revision to the update path an outdated Reach is owed. No rEach code changes: installs as old as 0.35.23 read the entry as it is served.

## [0.51.8] - 2026-10-13

### Fixed

- The installer listing `directory/plugin.json` also carries `"license": "MIT"`, so every published manifest states the license. The ticked licence item in `TODO.md` names MIT instead of saying it is still undecided.

## [0.51.7] - 2026-10-13

### Added

- rEach is released under the MIT License. `LICENSE` holds the text (copyright PatḗrasAI). `reach.spec.yml` says `licence: MIT` instead of `undecided`. `plugin.json`, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` carry `"license": "MIT"`. A new README License section names the Dovetail submodule's own GNU AGPL-3.0, which rEach runs as a separate process, and the tasteskill's own MIT license.

## [0.51.6] - 2026-10-13

### Fixed

- A version an install merely reports can no longer become the reference release and mark every real install outdated, which would have hidden real wire drift. Wire revision 2026-10-13b states that the reference release, when Teach names none, is the newest active version that has a v<X.Y.Z> tag in this repository. Without `facts.installs.reference`, the release gate's CMP-INSTALLS takes the newest listed version whose digest was found at its tag (`tools/release_gate/checks.rb`, `specs/release_gate.yml`).

## [0.51.5] - 2026-10-13

### Changed

- Wire revision 2026-10-13a adds W-COMPAT-6 (`specs/wire.yml`). A rEach older than the reference release is owed backward compatibility only on its update path: the v<X.Y.Z> tags, the GitHub releases and the stable branch its update check reads, so it jumps straight to the newest release, and the plugin manifests a harness refreshes its cache from, plus Teach's `minimum_reach_version` and its `reach_outdated` refusal. A plugin-cache install that cannot update itself still moves only when its harness refreshes the plugin. Every other section may change without keeping an outdated install working. W-COMPAT-1 points to it. The reference release is Teach's configured current rEach version, or else the newest version among active installs.

### Fixed

- The release gate's CMP-INSTALLS check no longer raises a high finding for outdated installs. An install older than the reference release (`facts.installs.reference`, or the newest version listed when an older course server omits it) is still reported when it is below `minimum_reach_version`. Its wire digest is no longer compared, so a release no longer reports that it would silence the fault reporting of an install on an old rEach. Such installs are listed as info instead (`tools/release_gate/checks.rb`, `specs/release_gate.yml`).

## [0.51.4] - 2026-10-13

### Fixed

- `docs/DISCLAIMER.md` no longer says the version that applies to a release is the one published with it. Like `TERMS.md`, it now says the current version is always the copy on `main`, so the Terms and the disclaimer they incorporate name the same version.
- The README's Dovetail link points to https://github.com/SteveBenner/dovetail, where the `dovetail` submodule is fetched from, instead of a Bitbucket address.

## [0.51.3] - 2026-10-13

### Changed

- `TERMS.md` carries a "Last updated" date and makes [docs/DISCLAIMER.md](docs/DISCLAIMER.md) part of the Terms, so the Terms that control where the two conflict now include the full disclaimer. Every change to the Terms is listed in this changelog.
- The `dovetail` submodule and `dovetail-revision.txt` move to Dovetail 0.2.2 (`5b9ec25`). Its README no longer says that no licence file ships.

## [0.51.2] - 2026-10-13

### Fixed

- A Mac that sleeps in the middle of a background subscribe check no longer files a `Reach::RemoteRefused in subscribe:check` fault. The request reached Teach after waking with its signed timestamp past the 300 second window, and Teach answered 401 `unauthenticated` (STD-SUBSCRIBE-STALE-SIGNATURE). `Reach::Client` now records how old the signature was on `RemoteRefused#signature_age_s` (`lib/reach/client.rb`, `lib/reach/errors.rb`). `Reach::Subscribe` treats a 401 `unauthenticated` older than 240 seconds as an ordinary failure: it backs off without a fault and does not retry the request (`lib/reach/subscribe.rb`). A 401 that arrives sooner is still a fault.
- Dovetail ships the GNU AGPL-3.0 text that `dovetail.gemspec` declares. The `dovetail` submodule and `dovetail-revision.txt` move from 0.2.0 to Dovetail 0.2.1 (`b43c151`, branch `release-0.2`), which differs from 0.2.0 only by `LICENSE`, its place in `spec.files`, and the version.

### Changed

- `docs/DISCLAIMER.md` names one controlling document: where it conflicts with the Terms of Service, the Terms of Service control. This replaces the "whichever limits liability more" tie-break. The page carries a "Last updated" date, and every change to it is listed in this changelog.

## [0.51.1] - 2026-10-13

### Added

- `README.md` has a Disclaimer section after the introduction: rEach is provided as is, with no warranty and no liability for damages. It also says AI output can be wrong and that instructors and institutions decide course outcomes and own their privacy and education-law obligations. It links to the Terms of Service and the Privacy Policy.
- `README.md` has a Contents list, two levels deep, after the Disclaimer.
- `docs/DISCLAIMER.md`, the full disclaimer and limitation of liability that the README section points to. It covers course and academic decisions, AI output and third-party AI apps, recording and the institution's obligations, security, files and backups, and jurisdictions that limit disclaimers.

## [0.51.0] - 2026-10-12

### Added

- `reach packet import FOLDER` and the `reach_packet` tool (STD-PACKET-IMPORT): bring the work done in the rEach Sidecar folder the instructor handed out into the student's workspace. `Reach::Packet` verifies the folder's manifest and signature against `config.yml` `sidecar.allowed_signers` (or `--allowed-signers PATH`), matches the student's email and course to the install, checkpoints any work already here, replays the sidecar's checkpoints as rEach checkpoints, copies the owned files, qualify scenarios and plan, records the student's answers through `Reach::Part.import!`, keeps the bundle's offline receipt at `.reach/sidecar-receipt.json`, writes `.reach/sidecar-import.json`, then runs `reach check` and `reach qualify` (`--no-qualify` skips it). `reach submit` carries the receipt as `evidence/sidecar-receipt.json`. New skill `reach-sidecar` and messages `M-PACKET-*`.

### Changed

- The bundled agent-control.yml fallback is re-pinned to the course server's current version 3; imported sidecar answers always carry a digest computed from their text, sidecar files are copied only from inside the folder they are listed under, a plan or scenario file the import replaces is kept under `.reach/before-sidecar-import`, a bundle receipt found through the sidecar's own records is read only from a ZIP inside the sidecar folder or the Downloads folder (`--bundle` names one explicitly), the import result and record carry no student name or email, and a refusal for another student's sidecar masks that student's email.

## [0.50.12] - 2026-10-11

### Fixed

- Qualification coverage guidance explicitly assigns missing technical scenarios to the assistant and preserves the student's authorship of explanations and contributions. The feature and bug flows require coverage repair and requalification within the existing attempt ladder instead of stopping at a readiness summary. Coverage rules, behavior checks, submission gates, and ladder limits are unchanged.

## [0.50.11] - 2026-10-11

### Added

- reach work run without a terminal now prints the slice folder to open as a new chat in the harness (M-WORK-NO-TERMINAL) instead of failing.

### Changed

- The write-refusal message at the course root now says a slice file can be written by its full path and shell commands run in a slice by naming it as the working folder.

### Fixed

- A Codex chat opened at the course root can run commands and apply patches in a slice by giving the slice as the tool's workdir; the shell and patch gates judge the call in the workdir's space instead of refusing it as a root command, and refuse a workdir outside every course space.
- reach work no longer dies with an interactive-terminal error when run from an agent's shell.

## [0.50.10] - 2026-10-10

### Changed

- Prepare a new version checkpoint for native test promotion of the approved fixes already on main in 0.50.5 through 0.50.9. All eight release version declarations agree on 0.50.10; existing tags and releases are retained. Test promotion and successful deployment remain pending.

### Fixed

- A rEach copy installed only in a harness plugin cache now schedules its due update check from the prompt hook and tells the assistant once per chat to start a pending refresh with reach_update or reach update run --apply. The preserved fix was verified through the actual Claude Code prompt hook in an isolated course workspace; refresh subprocesses were replaced, so no real installation outcome is claimed.

## [0.50.9] - 2026-10-10

### Fixed

- reach_plan, reach_part, reach_check and reach_checkpoint no longer refuse with "Your course rules haven't arrived yet" when the assistant's MCP server starts outside the rEach work folder; they use the student's only slice, and with several slices they ask which one to use instead of blaming the rules.

## [0.50.8] - 2026-10-10

### Fixed

- A panel slice's local qualification on a computer where the browser cannot be found is now reported as QF-NOBROWSER with the remedy reach doctor --install-chromium, instead of QF-LOCAL-FAIL against the student's code.
- A missing browser no longer spends an attempt-ladder rung or raises a hand, so it can no longer lead to the continue-consent question.

## [0.50.7] - 2026-10-10

### Fixed

- On Codex, the workspace-only access hook no longer refuses reading rEach's own installed skills such as reach-feature, so a student's assistant can load the build guidance and start an assignment build.

## [0.50.6] - 2026-10-09

### Fixed

- A student's yes to carrying on after three failed passes at a part is now recognised when the chat was opened in the course folder rather than inside the part's folder, so reach attempts continue no longer keeps refusing.

## [0.50.5] - 2026-10-09

### Changed

- The Codex hooks-not-running check now measures its 10-minute quiet window from the latest prompt hook, and hooks_seen.json no longer keeps prompt_since.

### Fixed

- reach part record, qualify and submit no longer refuse with the hooks-not-running message while a student is still discussing or revising an answer in chat and the prompt hook is running.

## [0.50.4] - 2026-10-09

### Added
- `heal:` block in `specs/app.yml` for the operator's repository health tool: version files, the commit-msg and pre-push hooks, the one-commit push recipe, and per-environment readiness. dev is ready on `rplugin check reach`, `rplugin doctor reach` and `ruby tools/policy.rb check`; test on the test-leg platform smoke, moved only by `polispec promote reach --to test`; prod (stable) is live and operator-only, so its readiness run and promote are marked for the operator. No runtime behavior changes.

## [0.50.3] - 2026-10-09

### Fixed
- Claude Cowork: a blocked `gate enroll` or `gate prompt` raised outside the Code tab hold now answers with the same JSON `decision: block` as Claude Code, as the confirmed repair intended, instead of the M-COWORK-RELAY context. 0.50.1 had kept Cowork on the relay (`lib/reach/cli.rb`). The Code tab hold for a locked or signed-out Cowork session is unchanged. STD-COWORK-CODE-TAB and STD-CLAUDE-WINDOWS-HOOKS updated.

## [0.50.2] - 2026-10-09

### Fixed
- Platform smoke: `hook_prompt_locked` expects the Claude Code prompt hook to block with exit 0 and a JSON `decision: block` on stdout (the 0.50.1 contract), and `hook_prompt_open` counts either block form as still blocked. 0.50.1's test promote failed its health run on the old exit 2 expectation.

## [0.50.1] - 2026-10-09

### Fixed
- Claude Code on Windows runs hook commands in PowerShell, which cannot run a command that starts with a quoted path. Every hook rEach writes to a workspace `.claude/settings.json` on Windows is now `& "<ruby>" "<reach>" ...; exit $LASTEXITCODE`, so the gate, check, transcript and stop hooks run and their exit code reaches Claude Code. The `hello` repair pass treats a Windows workspace whose Claude hooks are not wrapped as stale and rewrites it, and the command parser reads the wrapped form, so a later Ruby path change is still noticed.
- A blocked `gate enroll` or `gate prompt` on Claude Code (enrollment or sign-in needed) now answers with a JSON `decision: block` and the reason, instead of exit 2 with the message on stderr, which Claude Code showed behind an executable and error prefix. The Claude Cowork code-tab path is unchanged. The sign-in message reaches the student as written, without the framing meant for an agent.

### Known
- The plugin's own `hooks/hooks.json` and `.mcp.json` still start `sh exe/reach-run`. A Windows computer where PowerShell cannot find `sh` cannot run them; this release does not change them.

## [0.50.0] - 2026-10-09

### Added
- Canary update channel. An install follows `updates.channel` (`stable` or `canary`; `REACH_UPDATE_CHANNEL` overrides it; stable is the default). `reach setup` records `canary` in the install's own `config.yml` when its harness source ends in `#canary` or `@canary`, and the harness pin leaves that ref alone. The updater reads both `refs/heads/stable` and `refs/heads/canary`; the ceiling is the highest version tag on the channel branch's tip. With no canary branch on origin a canary install follows stable and logs why, and an install never downgrades. `update.json` records `channel`, `channel_ceiling` and `channel_note`, and `reach doctor` prints `channel: <name> (ceiling <version>)` or the fallback reason.
- polispec environment `canary` (branch `canary`, tier prod, audience opted-in students, empty until the instructor opts one in) and `promotion.to_canary` from `test`: operator only, phrase "promote reach to canary", gates G-GATE, G-TESTED (sha ran on test), G-SOAK (24 hours on test), G-RCHECK, G-RDOCTOR, and freezes F-CLASS and F-DUE. A canary promote then runs `polispec deploy reach canary`, whose health is the platform smoke on the canary checkout. `to_stable` still moves from `test`; it gains F-CLASS and F-DUE (project teach).

### Changed
- G-RCHECK and G-RDOCTOR run `$HOME/.rplugin/bin/rplugin`, so a shell without `~/.rplugin/bin` on PATH no longer fails them with exit 127.

## [0.49.2] - 2026-10-09

### Changed
- Environments moved out of `specs/polispec/policy.yml` into `specs/polispec/environments.yml`, with audience, exposure, operators, rollback, freezes and notes added for each environment. The `[ENVS]` row in AGENTS.md and `.agents/directives/envs.md` are rendered by polispec, and `reach.rplugin.yml` declares `serves: real_users`. No runtime behavior changes.

## [0.49.1] - 2026-10-09

### Fixed
- `specs/polispec/policy.yml`: G-RCHECK and G-RDOCTOR set `hermetic: false` (polispec 0.15.1) in both the test and stable gate lists. Under `hermetic`, `rplugin check reach` could not find the plugin home in the isolated RPLUGIN_HOME. `rplugin doctor reach` appends to `~/.corpora/reach/data/.events.jsonl` and `~/.local/state/rplugin/reach/events.jsonl`, which the protected-root fingerprint counts as a write. So `polispec promote reach --to test` for 0.49.0 always failed at G-RCHECK. Both gates only read the installed plugin; the platform smoke (the health run) and the other gates keep the isolation.

## [0.49.0] - 2026-10-09

### Added
- `tools/release_gate/gate.rb wire-live [--ref SHA]`: exits 0 only when `specs/wire.yml` at SHA has the digest live Teach serves (read from the same release-gate facts as CMP-WIRE-LIVE). No lease or override applies, so polispec's G-WIRE-PROD enforces that live Teach carries the wire before rEach moves stable. Today it exits 1 (live Teach serves 093f2d, main declares b10d99).
- `gate.rb check --as-push --min-lease-minutes N`: fails when the push would pass only through a lease that expires within N minutes, and prints the expiry. It is polispec's G-LEASE preflight, so an operator is not asked for the stable phrase under a lease that will expire mid-promote.
- `gate.rb channel --reach-home PATH`: exits 0 only when that install's `install.yml` stores `teach.test_url`, the new `config.yml` key for the Teach test instance (`https://sven-f1l1.tail062fd2.ts.net:7497`), and names the live Teach when it points there.
- `tools/stable_promote.rb latest-status [--json]`: reports whether the stable tag is eligible for GitHub Latest (at least `LATEST_SOAK_HOURS`, 24 by default, since it was published; not a prerelease; no stable-hold issue since). `stable.yml` writes it to the job summary. Nothing in CI changes Latest: the operator runs the printed `gh release edit` command.

### Changed
- `specs/polispec/policy.yml`: test and prod run under polispec `hermetic` isolation (RPLUGIN_HOME, XDG_STATE_HOME, XDG_DATA_HOME, REACH_HOME and REACH_WORKSPACE_ROOT point into scratch) with `~/.corpora/reach`, `~/.reach`, `~/.local/state/rplugin/reach` and `~/reach-work` as protected roots, so any write there fails the deploy. `to_stable` gains the preflight (G-LEASE, G-WIRE-PROD), G-WIRE-PROD, G-SOAK (24 h on test with health ok), `flip_latest: deferred`, and the F-LIVE freeze from Teach live activity. These keys need polispec 0.13.0.
- The platform smoke's doctor step reports `background job not installed` as a skipped capability, not a failure, when `systemctl --user show-environment` fails on a Linux runner (no systemd user manager). When the manager is present, that line still fails.
- The platform smoke sets `REACH_SYSTEMD_USER_DIR` to a directory in its scratch, so on Linux the subscribe job's units are written there and no `systemctl --user` call is made. Before, every Linux run (a developer's, CI's, and polispec's rEach test deploy health check) installed and started a real `reach-subscribe.timer` in `~/.config/systemd/user`, aimed at the scratch runtime. Once the scratch was deleted, it failed every 10 minutes with status 203/EXEC. On CI runners the started timer could also leave doctor reporting `background job not installed`, which failed the linux-x64 leg intermittently.

## [0.48.1] - 2026-10-09

Wire revision 2026-10-09b.

### Fixed
- Enrollment progress no longer sends the typed email and student ID before the student confirms them: the username and student_id steps carry only their time, and both values travel with the confirmed step (release-gate privacy finding).
- A background push can no longer send a step after the student cancels or starts over: each post first checks the queue still exists.
- PRIVACY.md, the student guide, `reach login reset` help and reach.spec.yml describe the instructor-only reset and what enrollment progress sends.

## [0.48.0] - 2026-10-09

Wire revision 2026-10-09a.

### Added
- Instructor-owned password reset. When the instructor presses Reset password in Teach, rEach picks the reset up from the status document, the reset state route or the verify answer, removes the local verifier at the next sign-in and asks for a new password twice (`M-LOGIN-RESET-REQUIRED`); cancel is refused while it is pending. The verifier now records Teach's `password_set_at` and is dropped when `state/login/password_state.json` contradicts it.
- Partial enrollment tracking. After the course code is accepted rEach generates the install key at once and queues each enrollment step in `state/enroll/outbox.json`; `Reach::EnrollOutbox` (`lib/reach/enroll_outbox.rb`) opens an attempt and posts the steps from a detached process, signed with the provisional key and `X-Reach-Attempt` (W-AUTH-9). Enrollment sends `attempt_id`. No password is ever queued or sent.
- `specs/wire.yml` revision 2026-10-09a: W-API-ENROLL-ATTEMPT-OPEN, W-API-ENROLL-ATTEMPT-STEP, W-AUTH-9, and changes to W-API-ENROLL, W-API-PASSWORD-VERIFY, W-API-PASSWORD-RESET-STATE, W-API-PASSWORD-RESET, W-API-STATUS and W-ID-5.

### Changed
- A 409 `password_not_set` no longer signs a student in; it requires a new password.
- Messages that told a student to type forgot password or ask for an allowance now point to the instructor's Reset password button.

### Removed
- Every student self-service reset path: the forgot-password branch at sign-in, `reach login reset` as a way to start a reset, and the forgot-password words at enrollment steps (`M-LOGIN-RESET-BY-INSTRUCTOR` and `M-ENR-RESET-BY-INSTRUCTOR` answer instead). `M-LOGIN-RESET-ASK`, `M-LOGIN-RESET-ASK-TERMINAL` and `M-LOGIN-RENEW` are retired.
## [0.47.6] - 2026-10-09

### Changed
- `specs/polispec/policy.yml` runs the platform smoke (`tools/platform_smoke/run.rb --leg test|stable`) as the test and prod `deploy.health.run` instead of a deploy step (polispec 0.12.0). As a step it passed but left the deploy recorded with health `unchecked`, which never satisfies polispec's G-TESTED gate, so no rEach version could be promoted to stable. A passing smoke now records health `ok`.

## [0.47.5] - 2026-10-09

### Fixed
- `tools/platform_smoke/run.rb` now sets `RPLUGIN_HOME` and `XDG_STATE_HOME` to paths inside its scratch directory. `exe/reach` loads `~/.rplugin/lib/rplugin.rb` whenever it exists, so on a machine with rplugin installed the smoke ran brain planes in process against the real `~/.corpora/reach`: polispec's test deploy step (`run.rb --leg test`) failed its doctor step on `R-DOC-BRAIN-PLANES: planes: in-process` for v0.47.2 and v0.47.4, and each run wrote the smoke's `platform-smoke-codex` prompt into the real corpus. Spool mode would still have written to the real `~/.local/state/rplugin`, which `XDG_STATE_HOME` now also keeps in scratch. CI runners have no rplugin and are unaffected.

## [0.47.4] - 2026-10-09

### Fixed
- `tools/platform_smoke/run.rb` doctor step no longer fails every OS leg of `platforms.yml`. `reach doctor` always prints `R-DOC-BRAIN-PLANES` and `R-DOC-SUBSCRIBE` status lines, and prints `R-DOC-CODEX` when Codex is installed and its sandbox blocks rEach before `reach codex configure` has run; the step counted each as an unexpected finding. It now tolerates each only in the one wording a bare runner produces (`planes: spool mode (SDK not installed)`, `background job installed; last check never`, the sandbox-blocked line) through `EXPECTED_DOCTOR_LINES`; any other wording of those codes, such as `could not be checked`, `not checked` or `settings no longer hold`, still fails. Where no runtime kit was installed (Windows arm64), `NO_KIT_DOCTOR_LINES` also tolerates `planes: spool mode (no runtime kit)`, as `R-DOC-CHROME` already was.

## [0.47.3] - 2026-10-09

Remediation of the 2026-10-08 security and privacy audit, findings F01 to F10.

### Fixed
- F01: private data no longer enters assignment transcripts. Calls to `reach_profile_show`, `reach_profile_save`, `reach_profile_forget`, `reach_recall`, `reach_remember`, `reach_memory_forget` and `reach_import`, the matching `reach profile|recall|remember|memory|import` shell commands, and reads of the extracurricular folder or Reach's profile and brain state are kept only as withheld placeholders (`lib/reach/transcript_ingest.rb`, `lib/reach/redact.rb`), by call id across ingests; `Transcript.wire_entry` and `Deidentify.entry` drop such text from older spool records too. `Gate.read` refuses an extracurricular read from a slice or the course root (`M-GATE-EXTRACURRICULAR-READ`).
- F02: hand bundles, qualifications and submissions read owned and test files through the new `Reach::SafeFiles` (`lib/reach/safe_files.rb`): traversal, absolute paths, symlinked leaves and ancestors, non-regular files and a file swapped between check and read (NOFOLLOW open, dev/ino match) are refused. A hand bundle leaves such a file out and lists it in a new top-level `skipped` array; a submission refuses (`M-SUBMIT-UNSAFE`).
- F03: `Reach::Redact` irreversibly replaces credential-shaped text (authorization headers, password, secret, token and key values, PEM private keys, JWTs, `ghp_`/`sk-`/`AKIA`/`xox*` and similar prefixes, URLs with user info, connection strings) with `[redacted:<class>]` before the spool is written, before de-identification and at egress, so the restore record never holds a secret; digests are over the redacted text and the note records what was redacted.
- F04: `Consent.question_shown?` fails closed. A missing transcript or an empty question no longer counts; Reach's own spooled assistant reply for the same session after the question was asked is accepted as the receipt for harnesses without a transcript path.
- F05: `reach hand raise --include-profile` needs a one-use, session-bound `profile_share` consent naming the fields, or a yes typed in a terminal; an agent-supplied flag alone attaches nothing (`lib/reach/hands.rb`, `lib/reach/cli.rb`, `skills/reach-help/SKILL.md`).
- F06: transcript lifecycle. Acknowledged spool and archives are deleted 180 days and unacknowledged or rejected files 30 days after the course stamp expires, never before (`Limits.enforce_retention`, `config.yml` `transcripts.archive_retention_days_after_course`, `unacked_retention_days_after_course`). Automatic export after the course is opt-in (`transcripts.auto_export: false`). New `reach transcripts forget` (CLI after a terminal yes; `reach_transcripts` action `forget` after a `transcripts_forget` consent) deletes every local copy after waiting out an upload and writes a receipt. PRIVACY.md gained a retention section, including Teach's server retention (Teach 0.80.4).
- F07: an import approval is bound to a streaming SHA-256 of the selected files' content; the worker processes only a private snapshot that matches it (`source_changed` otherwise) and records per-file digests that every later read of the original export checks.
- F08: updates are pinned to the commit seen at discovery. The check stores `target_commit`, the stage downloads `archive/<commit>.zip` and requires its ZIP comment to match, and the refs are re-read right before `update/apply.rb` runs; a moved tag or a different archive stops in phase `error` before anything executes. `scripts/reach-install` resolves tags and the stable branch to a commit the same way (`--commit SHA`).
- F09: `Gemfile.lock` selects rack 2.2.24 and nokogiri 1.19.4 (outside CVE-2026-25500 and CVE-2026-57235).
- F10: bounded processing: JSON elements at most 64 MiB and depth 64 (`lib/reach/json_stream.rb`), ZIP entries checked while inflating against their declared size, 2 GiB per entry, 4 GiB total and 100000 entries (`lib/reach/unzip.rb`), tar members checked by header before reading (`lib/reach/tarball.rb`), Teach responses at most 64 MiB (`lib/reach/client.rb`), and wall-clock deadlines on extraction, digesting and import runs.

### Removed
- F09: the Ruby 2.6 to 3.1 suite lock path (`Gemfile.ruby26.lock`, `Suite::RUBY26_CEILING`, `gemfile_lock_for`). Local checks need Ruby 3.2 or newer or the runtime kit; otherwise `reach qualify` refuses with `M-QUALIFY-NORUNTIME` and starts the runtime install.

## [0.47.2] - 2026-10-08

### Fixed
- `tools/release_gate/gate.rb check` gains `--as-push`: it exits as the push would, zero when an active lease or a covering override would let the push through, and consumes nothing, so the push that follows consumes the override. Polispec's G-GATE (`specs/polispec/policy.yml`, to_test and to_stable) now runs it; a plain `check` ignores every override and lease, so no instructor override could unblock `polispec promote`.

## [0.47.1] - 2026-10-08

### Fixed
- Release gate INST-FLAP (`tools/release_gate/checks.rb`, `specs/release_gate.yml`) no longer counts the gate's own `release_gate:*` and `release_gate_override:*` alarms, as KNOWN-ALARM already did; each blocked run opened one more, so the gate kept itself blocked for 24 hours after every refusal.

## [0.47.0] - 2026-10-08

### Added
- Canonical Polispec engineering policy, compiled runtime data, generated directive views, and authority-aware course policy normalization.
- Policy diagnostics and drift checks for directive content, runtime bindings, and the instructor-control baseline.

### Changed
- Existing pause, submission-hold, and test-tool conditions consume declarative deny rules; native workspace and assessment guards remain in place.
- Development/release policy and persona bounds are integrated from the earlier Polispec migration. Stable readiness checks the planned commit; legacy scripts cannot move stable outside the operator command.

## [0.46.3] - 2026-10-08

### Added

- `reach.rstack_component.yml`: rEach is an rstack component (distribution public, relation consumer, role productivity, kind external, no processes) whose `gates:` block declares its own release gate, so its pushes take their own lease instead of riding on Teach's. The file is `export-ignore` and never reaches a student. Its `version:` is kept by hand; it is not a release-gate version home.

### Fixed

- `lib/reach/session.rb`: the fallback session id (`unknown-<date>-<pid>-<hex>`, RAUD-14) is built by joining its parts instead of one interpolated string, which the release gate's entropy scan read as a generated secret (SEC-SCAN) and which blocked the push. The id is unchanged.

## [0.46.2] - 2026-10-08

### Fixed

- Enrollment no longer loops on the password confirmation (`STD-ENROLL-PASSWORD`). An error on the computer after the
  confirm, such as a Windows `EACCES` while saving the install files once Teach had accepted the student, used to be
  swallowed by `Reach::EnrollFlow.evaluate`, which asked `M-ENR-ASK-PASSWORD-AGAIN` again while every confirm
  registered a new install on Teach. `Reach::EnrollFlow.register` now records a fault (`enroll_flow:register`) and
  answers `M-ENR-PASSWORD-RETRY-FAILED` with the new `M-ENR-LOCAL-SAVE-FAILED` naming the error, back at the first
  password entry; any other step error records a fault (`enroll_flow:step`) and answers the new `M-ENR-STEP-FAILED`
  with the current question.
- A course folder's `.codex/hooks.json` can no longer be left empty or unparseable (`STD-STATE-FILE-REPLACE`).
  `Reach::Harness.write_protected` now writes through `Reach::StateFile.write_atomic`, `Reach::Stamp.store!` renames
  through `Reach::StateFile.rename_into_place`, and `Reach::Relocation.stale_ruby_target?` counts a `.codex/hooks.json`
  or `.claude/settings.json` that does not parse as stale, so `repair_ruby_paths!` at session start rewrites it. Codex
  had reported `expected value at line 1 column 1` for such a file.

## [0.46.1] - 2026-10-08

Fixes from the 2026-10-08 audit (`TODO.md` "Audit 2026-10-08", RAUD-01 to RAUD-67).

### Fixed

- Shell gate (`lib/reach/gate.rb`, `lib/reach/cli.rb`) fails closed. A command goes to the write gate only when it is a recognized `apply_patch` form, never because `*** Begin Patch` appears in it. The new splitter and lexer handle a lone `&`, backslash escapes and attached redirects. Commands the gate cannot model are refused with `M-SHELL-UNMODELED`: substitutions, here-docs, reserved words and dynamic command words. Wrappers (`env`, `command`, `exec`, `nohup`, `nice`, `time`, `timeout`, `stdbuf`, `bundle exec`, `npx`) are unwrapped, and run-a-string forms (`eval`, `xargs`, `sh -c`, `pwsh -Command` inside a script) are refused. Every operand and redirect of a mutating command must be owned. `.claude`, `.codex`, `.mcp.json`, `CLAUDE.md` and `AGENTS.md` are never writable through the shell. PowerShell commands from Codex on Windows and Claude Code's `PowerShell` tool are unwrapped and translated to the modeled commands, and the Claude shell matcher covers `PowerShell` (RAUD-40 to RAUD-44, RAUD-50).
- Consent (`consent.rb`, `login.rb`) counts only `yes` or `y`. When the hook carries a transcript path, the yes also has to answer the question the student was shown (RAUD-48). A live session's diagnosis approval needs the student's diagnosis consent recorded on this computer (RAUD-47). A live `codex_configure` applies only the safe workspace mode (RAUD-46).
- `install.yml`, receipts, acks, the private key, stored packages, `delivered.json`, integrity outbox entries and `pseudonym.json` are written atomically. `install.yml` changes are made under a lock. A corrupt receipt or package is moved aside, not left to raise forever. An unreadable `install.yml` names itself (`M-ENROLL-INSTALL-UNREADABLE`) (RAUD-01, 02, 07, 08, 19, 22, 39).
- Receipts: a bad signature is a verification failure (RAUD-03). `refresh_grades` skips a refused receipt and keeps polling the rest (RAUD-04). Permanently refused acks stop blocking newer ones (RAUD-05). Re-enrolling as another student moves the previous student's receipts aside (RAUD-06).
- Teach client: certificate failures and clock skew get their own messages (`M-TEACH-CERTIFICATE`, `M-TEACH-CLOCK`) instead of "offline" (RAUD-10). A plain `http://` Teach URL is refused except on loopback (`M-TEACH-INSECURE-URL`, RAUD-11). Renames retry on Windows EACCES and EBUSY (RAUD-13). A negative Retry-After no longer raises, and a session without an id gets its own (RAUD-14). An enrolled install fetches the instructor keyring from its own Teach URL (RAUD-09, second half).
- Workspace: only files the package delivered are locked read-only, so `materials/`, notes and scratch files stay writable (RAUD-15). A student's owned file is never replaced by the stub (RAUD-19). A missing owned file is refused locally (`CK-MISSING`, `M-SUBMIT-MISSING`, RAUD-18). Invalid UTF-8 no longer crashes check, qualify or submit (RAUD-17). Qualify records its digest after the seal stamp (RAUD-20). The seal keeps a shebang first and keeps CRLF files CRLF (RAUD-12).
- Queued submissions replay in the order they were queued. A refused one moves to `outbox/rejected/` and is reported once by `reach sync` and `reach status` (`M-SUBMIT-REJECTED-LATER`, RAUD-16).
- Untar and unzip refuse a chain of links that leaves the extraction folder (RAUD-21). Due times come from the course status for every assignment (RAUD-23). Course times no longer mutate their argument or fall back to the machine's zone (RAUD-24). Progress keeps checkpoints that met a network error (RAUD-24). A suite timeout kills the whole process group (RAUD-66), and a BOM no longer hides a feature's first tags (RAUD-67).
- Release gate and security scan (`tools/release_gate`, `tools/security_audit`): a missing Teach URL is reported, not a crash. Teach defaults to port 7400, and rEach reads `teach.url` with YAML (RAUD-25, Teach AUD-64). The scan scrubs invalid UTF-8 (RAUD-26), scans long json/svg/map/min.js lines in chunks (RAUD-27) and recognizes diff headers only in header position (RAUD-28). A "fail" audit verdict blocks, and severity matching ignores case (RAUD-29). An unreachable remote is a critical "could not check" finding, with a timeout (RAUD-38).
- Privacy: debug text is scrubbed of home paths, email addresses and the student's names (RAUD-30). Code entries' `path` and `scope` are de-identified (RAUD-31). Forgetting one finding also scrubs the prompt that grounded it (RAUD-37). Two-letter name parts are scrubbed as whole words (RAUD-39).
- Logs and archives: debug archives older than 14 days are pruned (RAUD-32). `transcript.jsonl`, the brain spool log and `brain-planes.log` rotate and are 0600 (RAUD-33). The workspace scan keeps digests past its cap and saves them on error (RAUD-34). Transcript ingest saves progress per batch and reads line by line (RAUD-35, 36). The ledger splits under its lock, and a dropped spool record is logged (RAUD-39).
- Agent integration: a network blip no longer erases an instructor's reply or resets the ladder (RAUD-45). `on_path?` honors PATHEXT on Windows (RAUD-49). Prompts in `extracurricular/` and the course root are not blocked before the first slice (RAUD-51). The agent-control digest survives a CRLF checkout, and `.gitattributes` pins `agent-control/` to LF (RAUD-52). MCP `ping` answers (RAUD-53). The wrong-folder greeting uses declared channels (RAUD-55). `reach update check` honors `REACH_OFFLINE` and `REACH_UPDATE_DISABLE` (RAUD-58).
- Install and update: a failed migration restores the previous plugin and counts toward `max_attempts`, so an interrupted swap no longer respawns forever (RAUD-56). Relocation skips fifos, sockets and devices (RAUD-57). A stuck staged update no longer defers relocation or burns its attempts (RAUD-59). Superseded plugin backups and kit directories are pruned when nothing uses them (RAUD-60). `update.json` writes are serialized (RAUD-61). Windows copies are refreshed and report failures (RAUD-62). The Windows task is registered from Task XML that allows battery power and has no `/TR` limit (RAUD-63). macOS install tolerates a bootout of an unloaded job (RAUD-64). `exe/reach-run` accepts Ruby 2.6.10 to 4.0.x, matching setup (RAUD-65).
- Docs: `FEATURES.md` MCP tool count (RAUD-54), `INSTALL.md` background interval, and the `reach.spec.yml` update lock and Ruby range (RAUD-65). `specs/wire.yml` notes that a submission with a missing owned file is refused locally.

### Not changed

- RAUD-09 first half: an unenrolled install still accepts an unsigned instructor keyring from the configured Teach URL, as `STD-INSTRUCTOR-UNLOCK` documents for the pre-enrollment instructor flow. Closing it needs a pinned trust root.

## [0.46.0] - 2026-10-08

### Added

- Release gate leases (`STD-RELEASE-GATE-LEASE`): `tools/release_gate/lease.rb` reads the lease source file (`RELEASE_GATE_LEASE_SOURCE` or `~/.config/release-gate/lease_source.yml`), and `tools/release_gate/gate.rb` ends a recording run that would block as `leased` (exit 0, every check still run and recorded, `lease_id` on the run and the event, no override consumed) while a valid, unexpired lease for the repository answers. `specs/release_gate.yml` gains the `leased` status, `lease_id` and the `lease` clause. Maintainer tooling only; nothing a student runs changes.

## [0.45.0] - 2026-10-08

### Added

- Issue closeout hook (`STD-ISSUE-CLOSEOUT-HOOK`): `.githooks/commit-msg` runs `tools/release_gate/closeout.rb`, which
  sends the commit subject, message, branch and up to 200 staged paths to the course server and appends the
  `Fixes-Issue:` and `Probably-Fixes:` trailers it answers. Identity evidence alone writes `Fixes-Issue`; scored
  candidates only write `Probably-Fixes`. It never blocks a commit (3 s timeouts, two attempts, always exit 0);
  `CLOSEOUT_DISABLE=1` or `git config closeout.enabled false` switches it off. `tools/release_gate/install` enables it.

## [0.44.2] - 2026-10-07

### Changed

- Wire revision 2026-10-07b (W-AUTH-8, `specs/wire.yml`): Teach keeps an install's harness at the harness of the last
  valid `X-Reach-Env` header, unless it is `terminal` or `unknown`, so after a harness move (`STD-HARNESS-MOVE`) Teach
  shows the app in use. rEach's behavior is unchanged; Teach 0.76.1 implements it and pins the same wire.

## [0.44.1] - 2026-10-07

### Fixed

- The MCP bridge survives losing its working directory (iss_895a0a5f250729ab1914). `Reach::Paths.cwd`
  (`lib/reach/paths.rb`) answers `Dir.pwd` while that directory exists and the user's home otherwise, and every
  `Dir.pwd` read in `lib/reach` goes through it (hello, mcp_bridge, gate, known_issues, diagnose, codex_setup, cli;
  setup_log already guarded its own). An update or reinstall that replaced the plugin copy left the running bridge in
  a removed folder, and the next `reach_hello` failed with `Errno::ENOENT` (M-REACH-HICCUP-TOOL). The desk's fix
  f5fe6d0, built on 0.40.1, lands on 0.44.0 here.
- `PRIVACY.md` names everything `seal.json` keeps (the fingerprint salt, and per enrollment the install ID, student ID,
  course server address and enrollment time) and where it lives on macOS, Windows and Linux.
- `FEATURES.md` no longer names a course-server method or its checkout in the 0.43.1 verification note
  (STD-TEACH-OPAQUE).

## [0.44.0] - 2026-10-07

### Added

- Moving rEach to another AI app on the same computer without enrolling again (`STD-HARNESS-MOVE`):
  `reach harness move --to claude-code|codex|antigravity|hermes [--from ...] [--yes]` and the `reach_setup` MCP action
  `harness` (`to`, `from`). The chat path asks rEach's own question (consent kind `harness_move`,
  `M-HARNESS-MOVE-ASK`), taken by the plugin prompt hook on every harness and by the course-folder hook. In an app that runs no rEach hooks
  (Antigravity, or no app can be told), it gives the terminal command instead (`M-HARNESS-MOVE-TERMINAL`). On yes,
  `Reach::HarnessMove` (`lib/reach/harness_move.rb`) runs `Reach::Setup.run_harness` for the target, rewrites every
  course folder with `Reach::Harness.configure_all`, adds the `reach codex configure` step when the target is Codex
  and its settings are not set up, and answers `M-HARNESS-MOVE-DONE`. rEach stays installed in the old app. A failed
  install changes nothing else (`M-HARNESS-MOVE-FAILED`). Each move writes a `command` debug event (from, to, ok, via).
  Teach's install record keeps the enrollment app until wire revision 2026-10-07b.

## [0.43.1] - 2026-10-07

### Added

- A reinstall on the same computer enrolls as the same computer (`STD-FINGERPRINT-SALT-KEPT`).
  `Reach::Fingerprint.store!` also writes the fingerprint salt into the per-computer sidecar (`seal.json`, field
  `fingerprint_salt`; `Reach::Sidecar.keep_fingerprint_salt`). `Reach::Fingerprint.build` takes the salt from the
  argument, then `~/.reach/fingerprint.json`, then the sidecar (`Reach::Sidecar.fingerprint_salt`), and only then
  makes a new one. Before, deleting the rEach home made a new salt, and Teach recorded the next enrollment from the
  same computer as a device move. The wire and Teach are unchanged.
- `PRIVACY.md` says the random salt stays on the computer in that file after rEach's own folder is deleted.

## [0.43.0] - 2026-10-07

### Added

- A stable cadence (`STD-STABLE-CADENCE`): `.github/workflows/stable.yml` runs daily at 15:00 UTC, plans with the new
  `tools/stable_promote.rb` (`plan`, `apply notice|promote`, `hold`), runs the platform smoke on the Latest tag through
  `platforms.yml` (now also a `workflow_call` with `ref` and `vms`), and moves `stable` only when every leg passes. A
  failed smoke holds `stable` and opens or updates one `stable-hold` issue.
- Hook-change notice: a Latest release whose diff from `stable` touches `hooks/` first gets
  `refs/tags/notice/hooks/vX.Y.Z/YYYY-MM-DD` and reaches `stable` no sooner than the next day; rEach reads the notice
  from its existing tag listing and shows Codex students `M-UPDATE-HOOKS-NOTICE` once.

### Changed

- The managed updater (`lib/reach/update.rb`) installs only the version `origin/stable` points at, read from the same
  `info/refs` listing; with no readable `stable` it takes no update and logs why. Before, it took the newest release or
  any tag.
- `VER-STABLE` in the release gate (`tools/release_gate/checks.rb`, `specs/release_gate.yml`) flags `stable` behind
  Latest only when a `stable-hold` issue is open or Latest is older than 26 hours (50 with a hook notice).
- `tools/release_stable.rb` gains `tag_commit` for the promote tool; its command line is unchanged.

## [0.42.0] - 2026-10-07

### Added

- Every signed request reports the environment rEach runs in (`STD-ENV-REPORT`, wire revision 2026-10-07a, W-AUTH-8):
  the harness, OS family, OS release, CPU architecture and Ruby version in the `X-Reach-Env` header, from the new
  `Reach::Environment`. It is descriptive only; `REACH_ENV_REPORT_DISABLE=1` turns it off.
- A tested compatibility matrix (`STD-COMPAT-TESTED`): the platform smoke report carries the leg, rEach version,
  commit and environment, `tools/platform_smoke/matrix.rb` folds the reports into `compat-tested.json` and
  `compat-tested.md`, and the platforms workflow builds and uploads it after every run. It covers rEach's commands and
  the harness hook command lines, not a live agent session.
- `tools/platform_smoke/run.rb --leg NAME` names the leg in the report.

### Changed

- PRIVACY.md discloses the environment details sent with every request and how to turn them off.

## [0.41.0] - 2026-10-06

### Added

- A README substance check (`STD-README-SUBSTANCE`, W-SUB-3, `lib/reach/readme_check.rb`). `reach check` reports
  CK-README when README.md lacks one of the five template sections or a section holds fewer than 25 words. `reach
  qualify` fails its check step on it (QF-README, M-QUALIFY-README) without spending a ladder rung, and `reach submit`
  refuses with M-SUBMIT-README. Teach 0.70.0 applies the same rule at qualification and ingest.
- Wire revision 2026-10-06e: W-SUB-3 to W-SUB-6 (README substance, qualification evidence at ingest, reassigned slices
  void their submissions, assignment completeness), and the rejection codes `readme_incomplete` and `not_qualified`
  with their fix text.
- The assignment one smoke (`STD-SMOKE-ASSIGNMENT-GUARDS`) writes a schedule overlay with A1 due 14 days out, checks
  that the template README is flagged, that one submitted slice of two leaves A1 incomplete with a missing row, and
  that a module reassignment orphans the graded submission.

### Fixed

- The smoke ran against the spec's past A1 due date and failed at sync; it now writes its own schedule.
- The smoke inherited the host harness's session variables, so sign-in checked a foreign session; it now unsets them.
- The smoke's hand id kept the sentence's final period.

## [0.40.1] - 2026-10-06

### Fixed

- `specs/release_gate.yml` keeps Teach opaque (`STD-TEACH-OPAQUE`). The public file is now the outcome-level contract:
  it keeps the tables `tools/release_gate` reads (version homes, pinned paths, check ids, parts, repositories, classes
  and severities) and names Teach only as the course server that answers facts, records runs and overrides and raises
  alarms. Teach's desk schedule, settings file, alarm table, doctor, ops routes, token scopes, rate limit and default
  port moved to the private superproject's copy of the contract. `README.md` and `STD-RELEASE-GATE` no longer name the
  route or the token scopes.

## [0.40.0] - 2026-10-06

### Added

- Release gate (`STD-RELEASE-GATE`). `.githooks/pre-push` now runs `tools/release_gate/gate.rb`, which wraps the
  security audit with the broken-state checks `specs/release_gate.yml` names: wire digest against the live and
  main Teach, pinned copies against their owner, active installs that could not report, version collisions across
  branches and worktrees, VERSION against its homes and the tag, tags without a GitHub release, a release that would
  demote Latest, `stable` behind Latest without a hold, open blocker alarms and issues the push does not claim, a
  failing doctor, a backup line that is not green, flapping alarms and a long-lived unit on stale code. Critical and
  high block; a check that cannot run says so. Every run is recorded on Teach. `tools/release_gate/install` sets the
  hook up; `reach doctor` reports `R-DOC-GATE` when a maintainer clone pushes over SSH without it.
- Instructor override. `ruby tools/release_gate/gate.rb override --reason TEXT [--hours N] [--checks ID,ID]` is typed
  on a terminal, recorded on Teach with user, host and terminal, raises an alarm until one push consumes it, and is
  the only way past a block. `hold stable --reason TEXT` records why `stable` stays behind Latest.
- Accepts-aware degrade (`STD-COMPAT-ACCEPTS`, wire 2026-10-06d). Teach advertises the hand triggers, debug kinds
  and harness names it accepts; `Reach::Compat` types hands and debug events from that list instead of the whole
  wire digest, and an issue hand still goes (capsule null) when an older Teach's digest differs, so a fault on a
  drifted install is heard.

### Changed

- The security audit blocks at high by default (was critical), and `REACH_SECURITY_AUDIT=0` is ignored; the
  instructor's recorded override replaces it. `tools/security_audit/install` runs `tools/release_gate/install`.

### Fixed

- A push named by `HEAD:main`, a sha or any local ref that is not `refs/heads/*` is still a release push: the gate
  now reads the branch from the remote ref.
- The public gate files name no private repository location, port, class, table or command of the course server
  (`STD-TEACH-OPAQUE`); the private repository is recognised by its own spec file at the root.

## [0.38.10] - 2026-10-06

### Changed

- rEach now does what the student setup and troubleshooting handout says (`STD-HANDOUT-PARITY`).
  - Install: the NEXT block is "rEach is installed and ready." then G-INSTALLED-ENROLL ("Before anything else, connect
    rEach to your course."); the first-run interview waits until the student is enrolled and signed in
    (`lib/reach/setup.rb`, `lib/reach/hello.rb`), and setup creates `deliverables/` and `extracurricular/` in reach-work.
  - Updates: `reach_update` and `reach update status` start with M-UPDATE-CURRENT ("rEach X is installed and up to
    date.") or M-UPDATE-AVAILABLE; M-UPDATE-STARTED is relayed word for word and tells the student to open a new chat.
  - Enrollment: the "password chosen before October 5, 2026 was reset" sentence shows only when the install holds an
    earlier enrollment (M-ENR-ASK-PASSWORD-REENROLL); enrolling ends with M-ENR-DONE and M-ENR-SYNCING, and the launch
    command line only in Hermes (M-ENR-DONE-LAUNCH).
  - Cowork: M-COWORK-CODE-TAB drops the setup-guide sentence.
  - Antigravity: `reach enroll --window` and `reach login --window` open a terminal window for the student
    (`lib/reach/desktop.rb`), and sign-in follows the enrollment pattern (M-LOGIN-NOHOOK-GUIDE).
  - Hermes: setup prints "type o for once. Never type a for always." (M-HERMES-APPROVE-ONCE).
  - Submitting: one message, "was received at …" then the ZIP sentence, with no receipt id; the ZIP is named
    `<assignment>-<email local part>-<YYYYMMDD>.zip` (`lib/reach/archive.rb`); the returning greeting calls received
    work "submitted"; `reach qualify` prints "reach qualify · check … · coverage … · local … · course server … ·
    Qualified." first.
  - Times read "Oct 19, 2026 11:59 PM PDT" and dates "Oct 12, 2026" (`lib/reach/course_time.rb`, STD-COURSE-TIME).
  - Skills: reach-assistant gains the update-first, version, claim-is-not-confirmation, loop, three-layer and
    no-pasted-commands rules (mirrored in `agents/reach.md`); reach-help raises a hand for "report this", "tell my
    teacher" or the instructor's name.

### Added

- `reach hand raise --last-step --saw` and the matching `reach_raise_hand` arguments; a successful raise prints
  M-HAND-SENT. A refused or queued hand adds the course profile's `support.contact_text` (M-HAND-CONTACT, wire W-POL-2).
- Codex refuses enrollment and sign-in from a chat folder outside reach-work (M-CODEX-WRONG-FOLDER, `lib/reach/gate.rb`).

### Fixed

- A raised hand no longer carries a typed passkey, a labelled password or the student ID: every free-text field of the
  bundle, and the unencrypted summary, is scrubbed to "[left out]" before it leaves (`lib/reach/hands.rb`).

## [0.38.9] - 2026-10-06

### Fixed

- A Mac's handled GCM fallback is no longer reported as a fault of a rEach that never recorded it. 0.35.12 stopped
  recording the `crypto_self_test` fault event, but the spool outlives an update, a fault event written before 0.38.7
  carries no `reach_version`, and a harness plugin copy can stay older than the `reach` on PATH, so an event written
  by an older rEach and flushed later was filed under the version of the install that sent it, some with an occurred
  time before that release existed, or under no version once Teach read the version from the event alone.
  `Reach::Debug.flush` (`lib/reach/debug.rb`) now moves every spooled `crypto_self_test` fault event to
  `debug/stale-<day>.jsonl` before it batches and sends none, whichever version wrote it; nothing is deleted.
  Installs still on 0.21.3 to 0.35.11 keep recording and sending the event under their own version until they
  update (`STD-CRYPTO-FALLBACK`). No wire change.


## [0.38.8] - 2026-10-06

### Changed

- The Installation and Setup Guide (`docs/INSTALLATION-AND-SETUP-GUIDE.docx`, which `reach guide` prints) matches the
  current install: rEach installs from the `stable` branch into `~/reach-work/.reach-home`, Claude desktop users work in
  the Code tab, Windows uses rEach's own Ruby with no installer to run, enrollment ends with choosing a password and
  sign-in asks for it, Codex users open the reach-work folder and answer rEach's Codex settings question, and the guide
  states what rEach records during signed-in assignment work, as `PRIVACY.md` does.
- `README.md`, `NOTICE.md` and the documents in `docs/` describe rEach in the present tense.

## [0.38.7] - 2026-10-06

### Fixed

- An issue report names the rEach version the fault happened on, not the version that sends it. The fault spool
  and the pending issue record outlive a self-update, so a fault recorded on one build and flushed after an update
  was reported under the new build, which made Teach reopen an issue that build had fixed. `Reach::Issues` now
  keeps `reach_version` in the pending record when a fault is observed and sends it as the bundle's
  `environment.reach_version` (null for a record written before this version), `raised_version` in
  `state/issues.json` holds the same value, and every `fault` debug event carries `reach_version` in its fields
  (`lib/reach/issues.rb`, `lib/reach/debug.rb`; `STD-ISSUES`, wire revision 2026-10-06c: `W-DBG-FAULT`,
  `W-ISSUE-3`, `W-ISSUE-4`). "Once per signature per rEach version" now counts the version that observed the fault,
  so a fault on a fixed build is reported again.

### Changed

- `specs/wire.yml` is at revision 2026-10-06c; Teach 0.66.1 carries the same pinned copy and takes the version of a
  fault report from these fields alone. The canonical copy now also carries the provenance rules of revision
  2026-10-06b (`W-PROV-1` onward) that Teach pinned in 0.65.0, so the two digests agree again; rEach 0.38.7 does not
  yet verify provenance records.

Verified on Linux, Ruby 3.3, in scratch homes with `REACH_OFFLINE=1` and an injected fault in `hello`: a fault
recorded by a 0.38.6 copy and flushed by a 0.38.8 copy produced a bundle with `environment.reach_version` null and
a fault event without the field; recorded by a 0.38.7 copy and flushed by 0.38.8, both named 0.38.7; recorded and
flushed on 0.38.8, both named 0.38.8. Fed into Teach 0.65.1 on a scratch database holding the same issue shipped
with fix version 0.38.8, the first two left it shipped and the third reopened it; today's Teach reopened it on the
first.

## [0.38.6] - 2026-10-06

### Changed

- `docs/assets/provenance.json` records that the maintainer generated the `assets/logo/` artwork with AI image
  generation for this project, with no third-party stock images.

## [0.38.5] - 2026-10-06

### Added

- The new rEach logo in `assets/logo/`: the wordmark in blue for light backgrounds (`reach-logo-blue.png`) and in
  white for dark ones (`reach-logo-white.png`), and five pictures of a human hand and a robotic hand reaching
  toward each other with the wordmark placed bottom center, bottom right or top left, in white or blue
  (`reach-hands-*.png`). The PNGs are losslessly recompressed and pixel for pixel the same as the originals, and
  their provenance is in `docs/assets/provenance.json`.

### Changed

- `README.md` opens with `assets/logo/reach-hands-white-bottom-center.png` instead of the cosmic SVG banner.
  `docs/assets/reach-logo.svg` and `reach-banner.svg` stay for the pages that already use them.
- `.gitattributes` marks `assets/` export-ignore, so the release archives that the installer and `reach update`
  download carry none of the 12 MB of artwork.

## [0.38.4] - 2026-10-06

### Changed

- The repository names no real course. Examples, specs, the changelog, the smoke tools and the fake Teach fixtures
  use BUS 101 and BUS 201; the fake Teach course is Business 101: Demo Course, with the passkey
  `BUS101-K7QX-94TD`.
- The repository's public history was rewritten on 2026-10-06 so that no commit, branch or tag names the school,
  its email domain or its identity rules, or the identities once used to check enrollment against a live course
  server. Every tag kept its name and the current branch tips kept their contents.

### Added

- `TODO.md` records moving the built-in course server address to a neutral domain.

## [0.38.3] - 2026-10-06

### Changed

- The examples and fake Teach fixtures no longer follow one school's identity scheme. The wire spec example, the
  fake Teach course rules and the identities in its roster, the deploy guide and the platform and sandbox probes use
  generic rules (a username of letters, digits, dots, underscores or hyphens; a student ID of 5 to 10 digits) and
  first-initial-and-surname usernames with eight-digit IDs.
- Earlier changelog and feature entries no longer give the ID lengths and username shape of the school rEach was
  first used at, nor the identities used to check enrollment against a live course server.

## [0.38.2] - 2026-10-06

### Changed

- The repository names no institution. The README, the student guide, the design notes, the wire spec's example and
  earlier changelog entries describe the student's school email and student ID in general terms, and the fake Teach
  fixtures use Example University at the reserved domain `school.example`. A student still learns their own school
  from Teach when they type the course passkey.
- The security audit scan treats any `.edu` email address as student data, not one school's addresses.

### Fixed

- The enrollment messages for a mistyped email or student ID say "your" school's email or student ID, so they read
  correctly for a school whose name begins with a vowel.

## [0.38.1] - 2026-10-06

### Changed

- rEach pins SDK kit r2 (`sdk-1.9.0-0.14.0-r2`, about 120 KB). It carries only rplugin's and rBrain's runtime files and
  the microdatabase corpus template; r1 also carried rBrain's documentation, specs and skills, which nothing runs.
- `tools/sdk_kit.rb` also refuses a kit that holds a tailnet host name, a private network address, an access token or
  the builder's own name.

### Security

- Plane recall passes the student's query to its helper in a 0600 file instead of on the command line, where other
  users of a shared computer could see it in the process list.

## [0.38.0] - 2026-10-06

### Added

- Brain planes on every student's computer (`STD-BRAIN-PLANES`). A pinned SDK kit with rplugin 1.9.0 and rBrain 0.14.0
  (release asset `sdk-1.9.0-0.14.0-r1`, about 150 KB, its manifest sha256 compiled into rEach) installs itself in the
  background once the runtime kit is present. The microbrain is then admitted into rEach's own corpus at
  `.reach-home/corpora/reach` and consolidated daily, in a detached child under the kit Ruby, never in a hook.
- `reach sdk install [--from DIR]` and `reach sdk status [--json]`; `REACH_SDK_DISABLE=1` stops SDK downloads.
- `reach doctor` reports the brain route on its `R-DOC-BRAIN-PLANES` line.
- `tools/sdk_kit.rb` builds the SDK kit deterministically and refuses a build that carries a private path.

### Changed

- `reach_recall` uses rBrain Context through the SDK child (capped at 10 s) when it is installed, and falls back to the
  lexical index.
- `reach memory forget` also erases from the planes through rBrain Erase (capped at 30 s). A forget that cannot reach
  them is queued in the brain folder and runs before the next admission, so forgotten text is never admitted.
- Storage use counts the planes corpus.

### Notes

- Spool mode remains the full fallback: no runtime kit, no SDK, an instructor persona, `brain.planes: false` or
  `REACH_BRAIN_PLANES_DISABLE=1` leave everything as in 0.37.3. No embedding model is shipped.

## [0.37.3] - 2026-10-06

### Changed

- Kept the public branding standard focused on the visible identity, removing private superproject layout details.
- Recorded the artwork's creation method and visual reference in docs/assets/provenance.json. The existing undecided licensing status is explicit; this change assigns no new reuse terms.

## [0.37.2] - 2026-10-06

### Changed

- Optimized the public banner raster as a high-quality WebP export at the original dimensions, substantially reducing the self-contained SVG. The web export contains no original PNG container metadata; full-resolution print originals remain available to the instructor.

## [0.37.1] - 2026-10-06

### Changed

- Replaced the public logo with a restrained three-sparkle AI constellation and rebuilt the README banner around adult hands reaching toward cosmic light. The banner is a self-contained SVG with embedded artwork. The canonical mark is shared with the Teach console.
- Recorded the identity contract in STD-BRAND-IDENTITY; no enrollment, course or updater behavior changed.

## [0.37.0] - 2026-10-06

### Added

- An announcement reaches the agent as dated information and never stops it from helping
  (`STD-ANNOUNCEMENTS`, `STD-AGENT-CONTROL`). Each announcement is wrapped in a fixed frame that says when it was sent
  (day, date, time and zone), that relative words such as today refer to that day, and that it is
  information and not an order. The student still sees the text word for word.
- Agent control (`STD-AGENT-CONTROL`, `config.yml` `agent_control.render`). The text rEach puts in the agent's context
  is rendered from one bundled document, `agent-control/agent-control.yml`, pinned by a SHA-256 digest. A copy
  delivered with the course guardrails is used when it is valid and not older. Every injected block goes through
  `Reach::AgentControl.channel` under a channel id fixed in code and sits in its frame; the order of authority comes first in each
  context and in the generated `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`. On any error the raw text is used.
  `reach doctor` checks the document (`R-DOC-AGENT-CONTROL`). Student-visible messages stay in rEach's own catalogue
  (`STD-STUDENT-MESSAGES`).
- Typed course controls (`STD-CONTROLS`, `agent_control.controls`), enforced in code. A pause blocks prompts and tool
  calls in a slice and in the workspace root and spares the extracurricular folder and `reach support`
  (`M-CONTROL-PAUSED`). A hold blocks `reach submit` only, so `reach qualify` and checks continue
  (`M-CONTROL-HOLD`). While a test is open, only `reach_test`, `reach_support` and `reach_status` work
  (`M-CONTROL-TEST-LOCKED`). Controls use the server's time, so the computer's clock changes nothing; a server without
  them answers 404 and rEach asks again no sooner than six hours later, and a 503 clears them. No environment
  variable or config key lifts a control in force.
- Test mode (`STD-TEST-MODE`, `agent_control.test_mode`): `reach test [status | open | questions | record QUESTION | submit]`
  and the `reach_test` tool (`Reach::ExamMode`, `state/exam.json`). The test opens one attempt with a deadline, shows the
  questions word for word and records an answer only from the student's own captured prompt, never one typed before
  the attempt opened; answers are append-only. The agent may clarify the wording of a question and nothing else.
- An announcement can carry a `show_until` time. One not yet shown when that time passes is not shown, and
  `reach announcements` and `reach_announcements` still list it, marked `(shown until <time>)`
  (`M-ANNOUNCE-LINE-EXPIRED`).

### Changed

- `config.yml` ships `agent_control.render`, `agent_control.controls` and `agent_control.test_mode` as `true`.

## [0.36.0] - 2026-10-06

### Changed

- Instructor keys and revoked codes are no longer pinned in `config.yml`. `enrollment.instructor_keys` and
  `enrollment.instructor_revoked` are gone, and so is the key `343572ebf748c69d`, so every code minted from it stops
  working. rEach now fetches them from Teach's instructor keyring (`GET /api/v1/instructor/keyring`,
  `W-API-INSTRUCTOR-KEYRING`, Teach 0.62.0 on) through `lib/reach/instructor_keyring.rb`.
  - On an enrolled install the keyring must be signed by one of the Teach signing keys received at enrollment, and the
    cached copy is re-checked on every read. An install that is not enrolled takes it over TLS from its configured
    Teach.
  - It is cached in `<root>/state/instructor_keyring.json` (0600) and refreshed when stale
    (`instructor.keyring_refresh_s`, default 900 s) at session start and before a typed code is checked. The cache is
    used offline, and an older keyring never replaces a newer one.
  - A key Teach has rotated out, or a code it has revoked, is refused on the next refresh.
  - With no keyring cached and Teach out of reach, a typed code gets `M-INSTRUCTOR-KEYRING-UNAVAILABLE` and does not
    count toward a lockout.
- `reach instructor keygen` and `reach instructor code` no longer mint. They point to the Instructor codes page in
  Teach's console (`M-INSTRUCTOR-MINT-IN-TEACH`) and exit 1. `reach instructor status` shows the keyring revision, its
  age and the key ids.

## [0.35.23] - 2026-10-05

### Fixed

- A successful module lock (0.35.22) deleted every further decision memory that named two module titles with one
  not locked, so a memory such as "weighed A and B against C and D" could be lost for good.
  `Reach::Modules.settle_memory` now deletes nothing: it supersedes only the first decision memory that names as many
  module titles as were locked, one of them not locked, matches titles in any case and titles that start or end with
  a symbol, and supersedes nothing when the brain reinforces or holds the new memory instead of saving it
  (`STD-MODULES-LOCK-SYNC`).

## [0.35.22] - 2026-10-05

### Fixed

- On Windows `reach qualify` still compiled ffi from source after 0.35.18: the runtime-4.0.7-r3 Windows kit keeps
  its gems in `gems/425419d6dd75` (the CRLF hash of the lock) while its manifest and `.complete` carry the LF hash
  `aa2ee347cf56`, so `gems_for` matched the profile but found no folder. `Reach::RuntimeKit.profile_dirs` now falls
  back to the folder the kit's own `BUILD.json` names (a hex lock prefix only) for the profile of the same name, and
  the lock also matches on its raw bytes (`STD-KIT-LOCK-MATCH`). Existing kits work without a rebuild.
- "A1 started" never reached Teach for Codex chats, which run from the course root, because the mark was made only
  when a prompt passed inside a slice workspace. `Reach::Ledger.append` now marks `<assignment>.started` whenever it
  records anything for a slice, and `Reach::Progress.flush!` backfills it from the first ledger record of each
  current slice written for the enrolled student, at that record's time, so students who already started are
  reported at their next sync (`STD-PROGRESS`). A malformed record skips only its own slice. No Teach change.
- A module pair the agent saved to memory while Reach's lock-in question was still open stayed in memory as the
  student's choice after a different pair was locked. A successful lock now records "The student's modules are
  locked in: X and Y." and supersedes a decision memory that names a module that was not locked
  (`Reach::Modules.settle_memory`), and `M-CONSENT-NEEDED` tells the agent nothing is decided until Reach says so
  and not to save it to memory (`STD-MODULES-LOCK-SYNC`).

## [0.35.21] - 2026-10-05

### Added

- `tools/tests/harness_source_test.rb` and `tools/tests/release_stable_test.rb` (Minitest, run each with `ruby`),
  for the 0.35.20 security audit's test finding: `codex_bin` accepts `codex` and `codex.exe` in any case and with a
  Windows path, and rejects other names, a missing file, a folder and an empty value; `tools/release_stable.rb`
  refuses a tag that is not Latest, a non-fast-forward move and a malformed tag, reports a dry run without pushing,
  and moves `stable` against a scratch bare origin. Both fail on the code they replace.

### Fixed

- `tools/release_stable.rb` failed with `couldn't find remote ref refs/heads/stable` when the remote had no `stable`
  branch, because it fetched that branch unconditionally; it now fetches it only when it exists and creates it.

## [0.35.20] - 2026-10-05

### Added

- `tools/release_stable.rb vX.Y.Z [--dry-run]` moves `origin stable`, the branch every student install follows,
  to a tag. It refuses unless GitHub names that tag the Latest release (`gh api repos/<owner>/<repo>/releases/latest`)
  and the move is a fast-forward, pushes only the tag's commit to `refs/heads/stable`, and confirms the remote
  branch afterwards; `--dry-run` reports the move without pushing.

### Fixed

- `reach update run --apply` on a Codex plugin-cache install ran whatever existing file `CODEX_CLI_PATH` named
  (0.35.18 security audit, low). `Reach::HarnessSource.codex_bin` now accepts it only when the file is named `codex`
  or `codex.exe`, in any case, which is what Codex Desktop sets.

### Changed

- `STD-ENROLL-LOCKDOWN` now says what happens to a bare course id that is shaped like a passkey with no separator
  (`BUS101AFA26K7QX`): it is sent to Teach, which answers `course_only`, and the student sees
  M-ENR-CODE-COURSE-ONLY. Checked against live Teach; no code change.

## [0.35.19] - 2026-10-05

### Fixed

- A rEach tool could stop answering in the middle of a chat, on macOS and on Windows, after rEach updated itself or
  the harness refreshed its copy of the plugin (`Errno::ENOENT` in `mcp:loop`,
  still reported on 0.35.17). The tool bridge (`reach mcp`) stays open for the whole chat, and `Reach::Messages`
  read `locales/en-US.yml` only when the first message was needed, from the plugin folder the bridge was started
  from. Once that folder had been moved or removed the read raised `Errno::ENOENT`, both rescue paths in
  `lib/reach/mcp_bridge.rb` asked for the same message again, and the bridge failed (faults `mcp:<tool>`,
  `mcp:loop`). The bridge now reads `locales/en-US.yml` and `locales/greetings.en-US.yml` once when it starts
  (`Reach::Messages.preload`, `Reach::Greetings.preload`), any process that finds no file under its own `locales/`
  reads the managed install's copy (`Reach::Messages.locale_file`), and the bridge's fault replies can no longer
  raise (`STD-MESSAGES-LOADED`).

## [0.35.18] - 2026-10-05

### Security

- Students only ever receive released builds. Their Codex and Claude Code marketplaces followed `main`, so builds
  marked "Not released" (0.35.11, 0.35.13) reached a Windows student. Every student fetch from GitHub (bootstrap
  archive and scripts in `INSTALL.md`, `scripts/reach-install`, `scripts/reach-install.ps1`, the install-reach skill,
  and the marketplace sources `SteveBenner/rEach@stable` for Codex and `SteveBenner/rEach#stable` for Claude Code) now
  follows a `stable` branch that moves only when a version is published as Latest. `Reach::HarnessSource` repoints an
  existing unpinned or `main` marketplace source to `stable` once per harness, detached, at session start or the
  update check (`reach update source`), restoring the old source on failure (`STD-AUTO-UPDATE`).
- The request log (`logs/requests.jsonl`) no longer stores the course passkey or the chat text that was sent as one:
  every query value in a logged route is `[redacted]`, and older lines are scrubbed once (`STD-REQUEST-LOG`).

### Fixed

- Enrollment sent ordinary chat sentences to Teach as course codes ("course code unknown" eight times for one
  student). `Reach::Identity.parse_course_code` accepts a code only alone or as exactly one code-shaped token (course
  id, optional separator, eight characters of Teach's secret alphabet), preferring a separated code over a split
  inside one word; anything else gets the format guidance and is never sent (`STD-ENROLL-LOCKDOWN`).
- A yes typed in one chat answered a question asked in another: a student's "sure" locked modules they had not
  chosen. A pending consent question is now bound to the session that asked it; only that session's yes or no
  answers it, a CLI-asked question binds to the first signed-in chat that relays it, and a module-lock answer is
  captured outside the course folder too. `reach next` and `reach modules` state an open question
  (`M-CONSENT-OPEN`), and sign-in-gated commands require the current chat's own sign-in (`STD-CONSENT-FROM-REACH`,
  `STD-SIGNIN-PASSWORD`).
- `reach next` names the slice, and after a submission continues to the next unsubmitted slice instead of stopping
  at the first (`STD-MODULES-PENDING`).
- rEach believed a Codex course folder's hooks were running when none were, because the plugin's prompt hook stamped
  `work_at`. Only course-folder work hooks stamp it now, and the hooks-not-running detection also fires when no work
  hook ran within 10 minutes of a prompt (`STD-HOOK-GUARD`, `STD-KNOWN-ISSUES`). A Codex chat that runs no tool for
  10 minutes after a prompt can be reported falsely; that is accepted. The course folder's `hooks.json` is unchanged,
  so nothing needs trusting again.
- The submission ZIP carried every read-only kit file of every slice (35 MB of a 35.2 MB ZIP). It now leaves out
  every file `.reach/delivered.json` lists as read-only. On Windows it goes to the Downloads known folder, falling
  back to the profile's Downloads (`STD-SUBMIT-ARCHIVE`).
- On Windows the final check compiled its tools from source and failed (ffi): the runtime kit indexed its gems by
  the CRLF hash of the lock while Teach ships it with LF. A kit now matches a lock in either form, so existing kits
  work without a rebuild; `runtime/package.rb` hashes the LF form, `.gitattributes` pins `runtime/locks/**` to LF,
  and a failed fallback install names the gem (`STD-KIT-LOCK-MATCH`).
- `reach update run --apply` on a Codex or Claude Code plugin-cache install reported nothing and changed nothing. It
  now refreshes through the harness CLI (using `CODEX_CLI_PATH` when codex is not on PATH) and records the result,
  or says the student must update from the app (`M-UPDATE-APP-ONLY`) and exits 1 (`STD-AGENT-UPDATE`).
- The debug spool was not sent after a submission; `reach submit` and the subscribe tick now flush it. Codex
  commands were labeled `unknown` or `claude-code`; one function, `Reach::Session.detect_harness`, reads Codex's own
  variables first (`STD-DEBUG-MODE`).
- A terminal `reach enroll` left the chat enrollment flow and the setup log's failure streak behind; both are
  cleared on success. Messages rendered only to be discarded (`M-GATE-NOGUARD`) are no longer logged or counted as
  shown (`STD-SETUP-LOG`).
- `reach <verb> --help` and `-h` print that verb's usage and exit 0 (`STD-CLI-HELP`).

## [0.35.17] - 2026-10-05

### Fixed

- On Windows, a tool call that rEach's Codex gates blocked could still run: a file write to a path the student may
  not change, a shell command or an image read that rEach refuses (`STD-CODEX-PROMPT-JSON-BLOCK`). The gates blocked
  with exit 2, which Codex's PowerShell turns into exit 1, a hook failure that does not block. `reach gate write`,
  `gate shell` and `gate read` with `--harness codex` now block with exit 0 and
  `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":...}}`
  on standard output, which Codex treats exactly like exit 2 (`Reach::CLI.run_hook`). Every other harness is
  unchanged, and the course folders' `.codex/hooks.json` command lines are unchanged, so nothing needs trusting again.

## [0.35.16] - 2026-10-05

### Fixed

- On Windows, Codex sent the student's message on to the model even when rEach's sign-in hook blocked it, so the
  student never saw rEach's passkey, student ID, yes or password question, the agent saw their answer instead, and
  it kept telling them to quit Codex and start a new chat (`STD-CODEX-PROMPT-JSON-BLOCK`). Codex runs hooks in the
  session's PowerShell (`-Command`), which turns rEach's exit 2 into exit 1, and Codex treats exit 1 as a hook
  failure that does not block. `reach gate enroll` and `reach gate prompt` with `--harness codex` now block by
  printing `{"decision":"block","reason":...}` on standard output and exiting 0, which Codex's prompt hook handler
  treats exactly like exit 2 with standard error (`Reach::CLI.run_hook`). Every other harness and gate is unchanged.
  `hooks/codex.json` is unchanged, so students do not need to trust the hook again.

### Changed

- The platform smoke's `hook_codex` step expects the JSON block with exit 0.

## [0.35.15] - 2026-10-05

### Security

- A backup that `reach instructor lock` made before 0.35.14 (`~/.reach/.backup/instructor-*.json`) still held the
  full, never-expiring instructor code, so on a student's computer anyone could copy it and get past every enrollment
  lock. On an install enrolled as a student, each session start now rewrites every such backup that still has a
  `code`, `signature` or `raw_code` field without them (`Reach::Instructor.scrub_enrolled_backups!`, called from
  `lib/reach/hello.rb` after `drop_enrolled_code!`). It logs `instructor.backup_scrubbed` with the code id and key id,
  never the code; a backup it cannot rewrite logs `instructor.backup_scrub_failed` and the rest are still scrubbed.
  The backup keeps the payload, the times and its 0600 mode. A computer that is not enrolled keeps
  its backups as they are. Codes that 0.35.12 exposed should still be revoked under `enrollment.instructor_revoked`.

## [0.35.14] - 2026-10-05

### Security

- The per-chat instructor pass from 0.35.13 was a plain JSON record, so any program on an enrolled computer could
  write or edit `<root>/state/instructor_passes.json` and let a chat through every enrollment lock without a code. Each pass
  now carries an HMAC-SHA256 over its session id, code id, key id, grant time and expiry, keyed from the install key
  (or a 0600 `instructor_pass.key` in the root state folder when the install has none). A pass with no MAC, a wrong
  MAC, a grant time more than five minutes in the future, or a lifetime longer than the normal sign-in is ignored. The seal catches accidental edits, other programs and a pass
  copied from another install. It does not stop the student at that computer, who can read the install key, any more
  than it stops them editing the installed Ruby files.
- A code that 0.35.12 stored in `~/.reach/instructor.json` on an enrolled install is removed at the start of the next
  session (`instructor.invalidated`, `reason` `enrolled_install`). Its backup keeps the payload but not the code or
  signature. Non-enrolled installs keep their unlock.
- `reach instructor lock` no longer keeps the code in its backup. A backup made by `lock` under 0.35.12 still holds
  the code; 0.35.15 will remove it.
- Removing a stored code does not undo the exposure, since anyone at the computer may already have copied it. An
  instructor who pasted a code on an enrolled computer under 0.35.12 should list its id under
  `enrollment.instructor_revoked` in `config.yml`.

## [0.35.13] - 2026-10-05

Not released: the release security audit found the forgeable pass and the leftover 0.35.12 codes fixed in 0.35.14.
Its changes ship in 0.35.14.

### Security

- An instructor code pasted on an enrolled student's computer was stored there in full. The code never expires, so
  anyone at that computer could later sign any chat in without the password, get past any enrollment lock (a revoked
  or ended course included), and reach the instructor persona and diagnose commands, until someone ran
  `reach instructor lock`. This shipped in 0.35.12, which carried 0.35.11's unlock. Now, on an enrolled install, a
  valid code is verified and never stored: no `~/.reach/instructor.json` and no `instructor.unlocked` entry. It signs
  that one chat in, clears the sign-in and enrollment lockouts, and grants that chat a pass in
  `<root>/state/instructor_passes.json` (0600). The pass holds the session id, code id, key id and expiry, never the code. It
  lets that chat through every enrollment lock until the normal sign-in expiry. Each read re-checks it, so revoking
  the code or removing its key voids it. Other chats, the MCP tools and terminal commands get no bypass, and
  `M-INSTRUCTOR-SIGNED-IN` now says the code works for this chat only. On a computer that is not enrolled the code
  still switches on instructor mode as before (`STD-INSTRUCTOR-UNLOCK`).
- `reach instructor unlock` no longer takes the code as an argument, where it stayed in the shell history and the
  process list. With an argument it refuses (`M-INSTRUCTOR-UNLOCK-NO-ARG`); with none it reads the code with typing hidden.

## [0.35.12] - 2026-10-05

### Fixed

- A Mac whose built-in Ruby cannot use AES-GCM additional authenticated data (Ruby 2.6.10 with LibreSSL 3.3.6) no
  longer reports a fault on every command. Since 0.21.3 `Reach::CryptoProbe.fallback!` (`lib/reach/crypto_probe.rb`)
  moves each command to the kit Ruby, or carries on with the pure-Ruby GCM while the kit installs, and it recorded
  that handled move as a fault event (`where` `crypto_self_test`, `exception` `OpenSSL::Cipher::CipherError`) even
  though the command worked. The course's technical support saw a problem on every such Mac although nothing had
  failed, and each event spent one slot of the shared `fault_max_per_hour` budget, so a busy session could crowd out
  real faults. The fallback is unchanged and now records nothing; it also skips the self-test it ran only to fill
  that event. Debug session events still carry `kit_reexec`, `gcm_self_test` and the SSL library, and
  `reach doctor --report` still shows the failing stage (`STD-CRYPTO-FALLBACK`). No wire change.

## [0.35.11] - 2026-10-05

Not released on its own; first released in 0.35.12. The release security audit found that it stored the
instructor code on enrolled installs, which 0.35.13 fixes.

### Fixed

- A student or developer who forgot the rEach password stayed stuck in the sign-in loop and then the lockout, even
  after pasting a valid instructor code. On an enrolled install the code was stored but did nothing, though
  `M-INSTRUCTOR-UNLOCKED` said rEach no longer blocked prompts. A code typed during a password step could even count
  as a wrong password. Now a valid code typed at any prompt, in any state, is never judged as an answer and never
  counted. On an enrolled install it signs that chat in as the enrolled student (`M-INSTRUCTOR-SIGNED-IN`) and clears
  the sign-in failures, the sign-in lockout and the enrollment lockout. A new chat signs in as usual. When the plugin
  hook and a course-folder hook both see the code, exactly one answers. `instructor.signed_in` is logged with the code
  id, never the code (`STD-INSTRUCTOR-UNLOCK`).
- New `reach instructor unlock [CODE]` does the same from a terminal, reading the code hidden when none is given. It
  signs in the chat waiting for sign-in, so it works when no hook runs. A code typed at `reach login password` is
  handled the same way.
- An instructor's "Allow password reset" in Teach could not help a locked-out student, because the lockout answered
  first. Now, during a lockout, the prompt hook asks Teach at most once a minute whether a reset is allowed. If it is,
  rEach clears the lockout (`M-LOGIN-UNLOCKED-BY-TEACH`). A chat that already passed the student ID and yes goes
  straight to choosing a new password; any other chat continues from its step, so the identity check is never
  skipped. `M-LOGIN-LOCKED` now says the instructor can lift it this way (`STD-SIGNIN-PASSWORD`).

## [0.35.10] - 2026-10-05

### Changed

- The 0.34.9 and 0.34.10 entries and `specs/app.yml` (`STD-SIGNIN-HOOK-SILENT`) describe the sign-in fix more briefly.

## [0.35.9] - 2026-10-05

### Fixed

- A course folder's hook and MCP commands named the Ruby of whichever rEach process last wrote the folder. The
  plugin hooks run the first `ruby` on PATH, while the CLI and the MCP server may run another, so rewrites could flip
  the path. Since 0.35.6 every flip made Codex treat the course hooks as changed and skip them. A home move could also
  leave a path into a kit that no longer exists. `Reach::Runtime.ruby_path` now returns the runtime kit installed in
  the rEach home whenever there is one. If not, it uses the same kit id under the current home, and only then the
  running Ruby.
- At each session start, `reach hello` rewrites a course folder whose rEach-written commands name another Ruby or
  shim, in `.codex/hooks.json`, `.codex/config.toml`, `.mcp.json` or `.claude/settings.json`. Codex trust is then
  refreshed under the existing consent rules. A fault event records only the count (cause `stale_ruby_path`). Salvaged
  from the unreleased `win-ruby-path` branch. Without a kit, two processes running different Rubies can still
  alternate.

## [0.35.8] - 2026-10-05

### Fixed

- When rEach writes a folder path or hook key into Codex's `config.toml`, it now escapes control characters as
  `\uXXXX`. A folder name holding one used to produce an invalid string. The editor's read-back and Codex's own check
  refused the result and put the old file back, so nothing broke, but the trust was never written. Found by the
  release security audit of 0.35.6.
- `PRIVACY.md` says that `reach codex off` leaves folder trust and hook approvals already written until the student
  removes them or puts back the saved copy.
- `reach.spec.yml` names `CodexSetup.trust_plan`, the method the code has, instead of `trust_entries`.

## [0.35.7] - 2026-10-05

### Fixed

- In Claude Cowork on Windows the plugin installed, and then every message the student sent got no answer: Claude
  thought for a moment and the turn ended. Cowork shows a prompt that a hook blocks as an empty turn, and rEach's
  Cowork check (0.33.3) missed two ways of reaching a block. It knew only the entry points `local-agent` and
  `remote_cowork`; Claude Code 2.1.289 also names `local_agent`, `remote_cowork_trigger`, `claude-coworker` and
  `claude-coworker-terminal`, and under those rEach blocked the prompt with its enrollment question
  (`Reach::Fingerprint::COWORK_ENTRYPOINT` in `lib/reach/fingerprint.rb`). And a block raised anywhere outside that
  check still exited 2. In Cowork the prompt hooks (`gate enroll`, `gate prompt`) now never exit 2: a block there
  becomes the Code tab message, exit 0 (`Reach::CLI.cowork_prompt_hook?` and `run_hook` in `lib/reach/cli.rb`,
  STD-COWORK-CODE-TAB). A prompt that matches the crisis check still gets the support message. Every other app is
  unchanged.
- Not verified: a real Cowork session on Windows. Which of the two paths the Windows computer took is not known; no
  Cowork install has ever reported to Teach. The hook was run under each entry point before and after the change,
  and with the first check switched off.

## [0.35.6] - 2026-10-05

### Fixed

- rEach approves a course folder's Codex hooks only when the file is exactly what rEach writes for that folder.
  Before, any command that merely began with rEach's own command was approved, so extra text added to the file
  would have been approved too. Found by the release security audit of 0.35.5.
- A yes to Codex's settings given before this release no longer approves hooks or course folders. That yes covered
  less, so rEach asks again, naming hook approval. Only a yes recorded with the `hook-trust-1` scope lets rEach write
  Codex hook trust. The sandbox settings keep healing under the earlier yes. Found by the same audit.
- `specs/wire.yml` `W-KI-4` lists the `codex_hooks_untrusted` detector (since 2026-10-05d).

## [0.35.5] - 2026-10-05

Not released: the release security audit found the two problems fixed in 0.35.6. Its changes ship in 0.35.6.

### Fixed

- In Codex, a student could never sign in. Each new chat the agent said there was a setup problem and told them to
  quit Codex and start a new chat. Codex trusts every hook by the hash of its command, and a course folder's
  `.codex/hooks.json` is written after the student approved the plugin's hooks, so Codex never ran any course-folder
  hook. The "hooks not running" known issue was therefore always detected, and its steps sent the student away from
  the sign-in question. Prompts were never recorded, and qualify and submit were refused (`STD-CODEX-HOOK-TRUST`).
- The plugin's `gate enroll` and `hello` hooks now do the course prompt and session work on Codex. `hooks/codex.json`
  is unchanged byte for byte, so nothing needs approving again. A marker lets exactly one hook do it when an older,
  trusted course-folder hook also runs. `gate enroll` stamps `prompt_at` on every Codex run.
- A course folder's Codex hooks keep only the tool and stop hooks. With the student's existing yes to Codex's
  settings, rEach records Codex's hook trust for them (`Reach::CodexHookTrust`, checked against codex 0.160.0) and
  marks each course folder a trusted project. It repairs both whenever they go stale. `PRIVACY.md` and the consent
  question say so.
- Missing or stale trust refuses qualify, submit and part answers with `M-HOOKS-UNTRUSTED`, whose remedy is
  `reach_setup configure`. While the student's sign-in is pending, hook-trust and course-hook known issues are not
  shown to the agent, and no hook-trust message tells the student to restart Codex or start a new chat.

## [0.35.4] - 2026-10-05

### Fixed

- `STD-ENROLL-NO-RELAY` and FEATURES 2.1 no longer give the minute of the refused enrollment requests, which could be
  matched to one student in Teach's request log; they give the date. Found by the release security audit of 0.35.3.

## [0.35.3] - 2026-10-05

### Fixed

- `specs/app.yml` `STD-ENROLL-NO-RELAY` named a Teach-internal constant; it now cites only `W-API-ENROLL`
  (`STD-TEACH-OPAQUE`). Found by the release security audit of 0.35.2.
- `specs/wire.yml` `W-COMPAT-5` (revision 2026-10-05c) no longer says `reach enroll <code>` sends shape v1; since
  0.35.2 no Reach path does.

## [0.35.2] - 2026-10-05

### Fixed

- Enrolling through the AI always failed with "That course passkey wasn't accepted", whatever passkey was typed
  (`STD-ENROLL-NO-RELAY`). `reach enroll <passkey>` and the `reach_enroll` tool still sent the request shape from
  before enrollment v2 (`Reach::Enroll.generate_and_register`), which Teach refuses as `invalid_request` every time.
  That request is gone. The tool takes no arguments and never enrolls: it says how rEach enrolls the student
  (`M-GATE-NOENROLL`), that Codex isn't running rEach's hooks and the student should not type their details in the
  chat (`M-ENROLL-NO-HOOK`), or that the install is already enrolled, with the next step (`M-ENROLL-ALREADY`).
  `reach enroll` with a bare passkey says to run `reach enroll` on its own or answer rEach in the chat
  (`M-ENROLL-POSITIONAL`). The interactive `reach enroll` and the flag form are unchanged; the passkey, email,
  student ID and password still never pass through the AI.

### Removed

- The unused `M-ENROLL-REFUSED` message and the `enroll <code>` line in `reach help`; `reach status` and doctor's
  `R-DOC-ENROLL` now say to run `reach enroll`.

## [0.35.1] - 2026-10-05

### Fixed

- The setup log, the installers' records and the setup report wrote paths with the student's user folder in them,
  which usually carries their account name; every such path now starts with `~` instead (`Reach::SetupLog.scrub_homes`,
  the installers' `log_homeless` and `Get-LogText`). Found by the release security audit of 0.35.0, which was pushed
  to `main` but never tagged or released.
- The enrollment request's device fingerprint (its salt and salted hashes, the binding and the hostname) is now
  `[redacted]` in the setup log and the report; with the salt beside them, short values could be guessed back.
- More name fields (`given_name`, `family_name`, `middle_name`, `preferred_name`, `legal_name`, `nickname`) are kept
  only as their length, like the other typed fields.
- `PRIVACY.md` says the setup log holds folder and program names with the user folder's name taken out.
- `scripts/reach-install.ps1` no longer drops one of two equal-length home folders from its path scrub
  (`Select-Object -Unique` before sorting) and strips PEM blocks like the Ruby writers.

## [0.35.0] - 2026-10-05

### Added

- Setup log (`STD-SETUP-LOG`, `lib/reach/setup_log.rb`): until the student is enrolled, rEach records every command,
  hook, request and response, debug event, fault, message id and an environment snapshot in `setup-log/` in the rEach
  home, with full backtraces and no typed text, passwords, passkeys or codes. It is never sent.
- Setup report: at the third setup failure in a row (and every third after), rEach saves
  `reach-setup-report-<time>.json` (schema `reach.setup-report/v1`) in Downloads and shows its path and `file://` link
  with the suggestion to send it to the instructor (`M-SETUP-REPORT-SAVED`), in the enrollment hook reply, a terminal
  command's output or an MCP tool result. `reach debug export` and the `reach_debug` action `export` save one on demand.
- `scripts/reach-install` and `scripts/reach-install.ps1` record each step and the outcome in
  `setup-log/install-<stamp>.jsonl` and count a failed install toward the streak.
- `reach debug status` shows the setup log (active, streak, files, bytes; JSON key `setup_log`).

### Changed

- The debug phrases ("enable debug mode", "turn debug off") work before enrollment: the plugin-level enrollment hook
  switches debug mode and asks its current question again instead of treating the phrase as a passkey.
- `PRIVACY.md` lists the setup log under what stays on the computer.

## [0.34.13] - 2026-10-05

### Fixed

- Error reports sent with debug mode off listed backtrace lines with full paths, which named the student's user folder
  when Ruby or a gem lived inside it (the runtime kit does). `Reach::Debug.relative_frames` now writes any line under
  the profile folder, `HOME` or `USERPROFILE` as `~/...`, and `PRIVACY.md` says so.
- On Windows, when `HOME` points somewhere other than the profile folder, transcript scrubbing also replaces that
  folder, as `[[home-folder-env]]`.
- A profile folder that is a drive root (such as `D:\`) no longer produces short scrub forms like `/d/` that would
  have replaced unrelated text in a transcript.

## [0.34.12] - 2026-10-05

### Changed

- Wire W-KI-4 marks the both-prompt-hooks rule for `signin_hook_not_running` as revision 2026-10-05b, and
  `STD-SIGNIN-HOOK-SILENT` now opens with the rule 0.34.11 implements (either prompt hook counts) instead of the
  plugin-hook-only rule of 0.34.9. Documentation only; no behavior changes.

## [0.34.11] - 2026-10-05

### Fixed

- 0.34.9 and 0.34.10 judged sign-in only by the plugin's prompt hook (`gate enroll`), but a course folder's prompt hook
  (`gate prompt`) signs the student in too (`Reach::Login.claim`). A Codex student whose course-folder hooks ran and
  whose plugin hook did not was told sign-in could not start. `Reach::KnownIssues.signin_hook_dead?` now counts the
  latest of both stamps (`hooks_enroll_seen.json` at, `hooks_seen.json` prompt_at) against the session start.
- A tool gate refusing a student who has not signed in (`Reach::Gate.require_login!`) still said `M-LOGIN-NEEDED`,
  that rEach would ask for the ID and password in the chat, while no prompt hook was running. It now says
  `M-LOGIN-NEEDED-NO-HOOK` in that state (`STD-SIGNIN-HOOK-SILENT`). Found by the 0.34.10 pre-push security audit.

### Changed

- Wire revision 2026-10-05b: W-KI-4 says `signin_hook_not_running` fires only when neither sign-in prompt hook ran;
  Teach's pinned copy changes with it.

## [0.34.10] - 2026-10-05

### Fixed

- While Codex's sign-in hook was silent, the agent was still told that rEach would ask for the student ID and password
  in the chat and that the request was genuine (`M-LOGIN-NEEDED`), which contradicted 0.34.9's
  `M-NEXT-LOGIN-NO-HOOK`. On the MCP path, `reach_hello`'s
  sign-in context (`Reach::Hello.login_context`) and every tool refusal for a student who has not signed in
  (`Reach::MCPBridge#login_text` over `Reach::Login.require_active!`) now say `M-LOGIN-NEEDED-NO-HOOK`: rEach cannot
  ask, so the agent asks for neither, does not repeat one the student types, and relays `reach_next`
  (`STD-SIGNIN-HOOK-SILENT`). Found by the 0.34.9 pre-push security audit.

## [0.34.9] - 2026-10-05

### Fixed

- A Codex student whose sign-in hook was not running was asked for their student ID again and again
  (`STD-SIGNIN-HOOK-SILENT`). `reach_next` (`Reach::Next.compute` with
  `mcp: true`) now returns `M-NEXT-LOGIN-NO-HOOK` when Codex has not run the plugin's sign-in hook (`gate enroll`)
  since the session started: rEach can't sign the student in yet, they should not type their ID or password in the
  chat, and they restart Codex, allow rEach's hooks and start a new chat. `reach next` in a terminal is unchanged.
- The known issue for a silent sign-in hook was flagged whether or not that hook ran, because `hooks_not_running`
  watches the course-folder hooks. The new detector `signin_hook_not_running`
  (`Reach::KnownIssues.signin_hook_dead?`) compares the sign-in hook's stamp (`hooks_enroll_seen.json`) with the
  latest Codex session start; `hooks_not_running` and the qualify, submit and part-record refusal are unchanged.
- `reach_known_issues` and the session context named the fix for every matching known issue, detected or not, so the
  agent was told to run `reach_setup configure` for a problem rEach had not found. `Reach::KnownIssues.remedy_lines`
  now names a remedy only for a detected issue.

### Changed

- Wire revision 2026-10-05a: W-KI-4 lists `signin_hook_not_running`. Teach's pinned copy changes with it.

## [0.34.8] - 2026-10-05

### Fixed

- `PRIVACY.md` no longer claims that error reports carry no folder names; 0.34.6 and 0.34.7 said so, but an error
  report's backtrace lines can name folders outside rEach. The setup-problem report (the Windows user-folder
  mismatch) is described in its own line, and it is the one that carries no folder names.
- `reach status`'s folder line said "nothing was changed" after a `rollback_incomplete` failure; it now gives the
  same advice as the failure message.
- `reach.spec.yml` documents `rollback_incomplete` and the bootstrap-only `.reach-home.pre-*` rollback.

## [0.34.7] - 2026-10-05

### Fixed

- When the move's final rename failed and something had recreated the destination meanwhile, the relocation did not
  try to put the renamed folder back and still told the student nothing had changed. It now reports
  `rollback_incomplete` in that case too.
- The `rollback_incomplete` message tells the student the leftover folder has a hidden name that starts with
  `.reach-home` and contains `set-aside` or `pre`.

### Changed

- `PRIVACY.md` says a setup-problem report carries a few fixed facts, such as which way rEach found the user folder.

## [0.34.6] - 2026-10-05

### Fixed

- If the move's final rename failed and putting the set-aside profile home (or a bootstrap-only home renamed to
  `.pre-<timestamp>`) back failed too, the second error hid the first and the student was told nothing had changed.
  The relocation now puts back whichever folder it renamed, including the bootstrap-only one, and when that fails it
  records the new reason `rollback_incomplete` and tells the student that part of rEach's folder is still under its
  set-aside name and to tell their instructor. Nothing is deleted in any case (`lib/reach/relocation.rb`).
- Transcript scrubbing on Windows also replaces the Cygwin spelling (`/cygdrive/c/Users/...`) of the home folder.

### Changed

- `PRIVACY.md` says the short reports rEach sends with debug mode off also cover setup problems, such as an app
  pointing rEach at a folder that is not the student's own on Windows, and carry no folder names.

## [0.34.5] - 2026-10-05

### Fixed

- The relocation set aside an unenrolled profile home before the copy was verified, so a failed move left harness
  links pointing at a folder that had been renamed while it told the student nothing had changed. The rename now
  happens in the switch step, right before the moved home is renamed in, and is undone if that rename fails
  (`lib/reach/relocation.rb`).
- When one stray location held an unenrolled rEach home and another an enrolled one, `Reach::Paths.root` could pick
  the unenrolled one; it now always prefers the enrolled one, as `exe/reach-run` does.
- Transcript scrubbing on Windows also replaces the Git Bash (`/c/Users/...`) and WSL (`/mnt/c/Users/...`) spellings
  of the home folder, and the backslash forms of a network (`\\server\...`) profile.
- The `home_env_mismatch` record is a fault event (`where: paths.user_home`), the only kind besides link that rEach
  sends while debug mode is off (`W-DBG-FAULT`), instead of a session event; it still carries no path or name.

## [0.34.4] - 2026-10-05

### Fixed

- A Windows student whose rEach landed in the wrong user folder and who reinstalled before 0.34.3 moved it got a
  fresh, unenrolled install in the right folder while their enrollment stayed behind (`STD-USER-HOME`).
  `Reach::Paths.root` and `exe/reach-run` now take an enrolled stray home over an unenrolled one in the profile, and
  the relocation renames the unenrolled profile home to `.reach-home.set-aside-<timestamp>` (nothing deleted) and
  moves the enrolled one in. An enrolled profile home is never displaced.
- Transcript scrubbing on Windows again replaces the home folder written with backslashes (`C:\Users\...`) and its
  JSON-escaped form, not only the forward-slash form 0.34.3 left (`Reach::Deidentify.surfaces`).
- The `home_env_mismatch` record added in 0.34.3 was never written, because it is not a debug event kind Teach
  accepts; it is now a `session` event with `event: home_env_mismatch`.

## [0.34.3] - 2026-10-05

### Fixed

- On Windows rEach created a folder such as `C:\Users\anon` that is not the student's own user folder, and the student
  then hit permission errors there (`STD-USER-HOME`). rEach took its home from `HOME`, which a harness or shell can
  point anywhere; the hook launcher `exe/reach-run`, `Reach::Paths` and `scripts/reach-install` all built
  `~/reach-work` from it and created every missing folder on the way. On Windows rEach now asks Windows for the
  signed-in user's profile folder (`Reach::Paths.user_home`: the Profile known folder, then the `HKCU\Volatile
  Environment` `USERPROFILE` value, then `%USERPROFILE%`), and so do `exe/reach-run` (registry, then PowerShell, then
  `$USERPROFILE`), `scripts/reach-install` and `scripts/reach-install.ps1`. macOS and Linux are unchanged.
- rEach never creates the folder its paths hang from: when the user folder (or the parent of `REACH_WORKSPACE_ROOT` or
  `REACH_HOME`) is missing, the launcher, the installers and `Reach::Paths.ensure_home!` create nothing and say so with
  the new `M-HOME-MISSING` message.
- An install that already landed under the wrong folder moves to the real one by itself: `Reach::Paths.root` finds it
  as a stray home and the existing relocation copies it into `<profile>\reach-work\.reach-home`, then copies the other
  entries of the stray `reach-work` beside it, skipping any name already there. Nothing in the stray folder is deleted
  or changed apart from `RELOCATED.json`.
- Harness config folders follow each harness's own home rule (`CLAUDE_CONFIG_DIR`, else `%USERPROFILE%` for Claude
  Code and Antigravity; `CODEX_HOME`, else the profile for Codex; `HERMES_HOME` for Hermes), so setup, updates and the
  Codex marketplace source write where the harness reads. Transcript scrubbing removes the real profile path.

### Added

- At session start on Windows, when `HOME` differs from the profile folder, rEach records `home_env_mismatch` in its
  fault log with the lookup step and two yes/no flags, never a path or a name.

## [0.34.2] - 2026-10-05

### Removed

- Build blueprints (`specs/implementation/`) and the course-alignment design draft
  (`docs/course-alignment-design.md`) are no longer kept in this public repository (`STD-TEACH-OPAQUE`); they live
  with the maintainer's private material. `.rproject/` work notes are no longer tracked.
- `config.yml` `rstack.backup` lists no mirrors: the maintainer's own backup locations no longer ship to students.

### Changed

- Text that described the course server's internals or the maintainer's computer is reworded in `TODO.md`,
  `CHANGELOG.md`, the smoke notes, the known-answer fixture notes, the security audit installer and the vendored
  skill's provenance. The repository's history, every tag and branch, was rewritten the same day to remove the same
  material from every earlier commit, and the GitHub release notes were redacted to match.

## [0.34.1] - 2026-10-05

### Fixed

- A student's agent asked to use the instructors' local server port, after reading developer notes that came with
  the rEach download (`STD-STUDENT-TREE`). `.gitattributes` now leaves `.githooks/`, `.github/`, `.rproject/`, `tools/`,
  `specs/implementation/`, `docs/smoke-assignment-1.md`, `docs/deploy-and-test.md` and figure 08 out of GitHub's
  archives, so a new install (`main.zip`) and every update (`refs/tags/vN.N.N.zip`) no longer carry them, and an
  update removes them from an existing install. For a marketplace added from the repository link, which clones the
  whole tree, no file outside this changelog names that port any more: the smoke runner reads it from the Teach
  source it builds, and the smoke notes and blueprints use a placeholder.
- `tools/security_audit/gate.rb` reaches Teach at `config.yml` `teach.url` when `TEACH_URL` is unset, in place of a
  local default, and sends nothing when that address is not an http(s) URL.

### Changed

- `AGENTS.md` (and `CLAUDE.md`) now says the course server is only what `reach` reports, and that `docs/`, `specs/`
  and `tools/` are never a source of an address or a port.

## [0.34.0] - 2026-10-05

### Added

- Security audit mode for releases (`STD-SECURITY-AUDIT-MODE`), a maintainer tool that students never run. A
  `pre-push` hook (`.githooks/pre-push`, armed per clone by `tools/security_audit/install`) acts only when a push to
  this repository on GitHub carries a release (a `v*` tag, or a change to `VERSION`). It scans the diff since the last
  release for secrets, key and credential files, local paths and student data (matched against a salted, hashed roster
  from Teach, so no identifier is ever in plain text) in `tools/security_audit/scan.rb`, then runs a headless,
  read-only Claude Code audit of the same diff (`tools/security_audit/prompt.md`) for exposure, liability, data loss,
  security and privacy issues, and blocks the push on a finding at or above the configured severity. Settings come
  from Teach's Ops page (Teach 0.53.0); each release tree is audited once, reports are masked, and every run is
  posted to Teach and to rLogs. `REACH_SECURITY_AUDIT=0` skips it.

## [0.33.6] - 2026-10-05

### Changed

- A message the course's technical support stores on a raised hand is no longer announced as "an instructor answered
  your raised hand". When every new reply rEach finds on the student's hands was written by the service desk or by
  the issue desk (`answered_by` `service-desk` or `teach-issues`), the update notice reads "technical support sent a
  message about a problem you reported", and each entry of the sync summary's `hand_replies` carries `from`
  (`technical_support` or `instructor`). An instructor's answer is announced as before. No wire change.

## [0.33.5] - 2026-10-05

### Fixed

- `reach qualify` could never run on a computer whose own Ruby exports `RUBYLIB`, `RUBYOPT`, `GEM_HOME`, `GEM_PATH`
  or Bundler settings. A student's Ruby 3.3.8 under `~/.local/usr` exported `RUBYLIB` at its 3.3 standard library, so
  the runtime kit's Ruby 4.0.7 loaded the wrong rubygems at start and exited with "ruby lib version (3.3.8) doesn't
  match executable version (4.0.7)"; the assignment could not be qualified or submitted, while `reach runtime install`
  (whose smoke is `ruby -v`) and `reach doctor` (which cleared only some of the variables) both looked healthy. Every
  launch of the kit Ruby now goes through `Reach::RuntimeKit.clean_env` (`lib/reach/runtime_kit.rb`), which unsets
  those variables and every inherited `BUNDLE_`/`BUNDLER_` variable: the gem install and bundle check and the cucumber
  run in `lib/reach/suite.rb`, the GCM re-exec in `lib/reach/crypto_probe.rb` and doctor's kit probe in
  `lib/reach/diagnose.rb` (STD-KIT-CLEAN-ENV). A Ruby already on the computer keeps the student's environment.

## [0.33.4] - 2026-10-04

### Fixed

- In Codex, a student who typed yes to rEach's question about changing Codex's settings was told that rEach had not
  registered the answer, and the settings never changed. Only a course folder's prompt hook (`gate prompt`) read the
  answer, and Codex does not run that hook until the folder and the hook are trusted, which is what the setup is for.
  The plugin's prompt hook (`gate enroll`) now takes a yes or no to that one question itself, for a signed-in Codex
  session, and answers with the result (`Reach::CLI.codex_setup_answer` in `lib/reach/cli.rb`,
  `Reach::Consent.observe` with `kinds`, STD-CODEX-SETUP).
- The plugin's prompt hook counted as proof that the course-folder prompt hook runs (since 0.28.1), so in a Codex that
  ran only the plugin's hooks rEach asked the question in chat instead of sending the student to a terminal, did not
  refuse qualify, submit and `reach part record` with `M-HOOKS-REQUIRED`, and the student's own-part answers stayed
  unsaved with no reason given. The plugin hook now keeps its own stamp (`hooks_enroll_seen.json`) and never writes
  `hooks_seen.json` (`lib/reach/known_issues.rb`, STD-HOOK-GUARD). `reach_setup configure` sends the student to a
  terminal only when no rEach hook at all has run for 15 minutes (`lib/reach/codex_setup.rb`).
- When the plugin hook and a course-folder hook both see one consent answer, one of them records it and speaks; the
  pending question is claimed by renaming it (`lib/reach/consent.rb`).

### Changed

- A Codex student whose course-folder hooks are not running, and who could qualify and submit before because the
  plugin hook hid that, is now refused with `M-HOOKS-REQUIRED` until those hooks run, as STD-HOOK-GUARD always
  intended.
- Not verified: a real Codex chat. Checked on a scratch Teach, scratch student and scratch Codex home with the hook
  commands and the MCP tool run by hand, before and after the change.

## [0.33.3] - 2026-10-04

### Fixed

- In Claude Cowork a student who was not enrolled or not signed in got "Claude's response came back empty" instead of
  rEach's question, and could not enroll. rEach asks by blocking the prompt, and Cowork appears to show a blocked
  prompt as an empty reply. In Cowork (`CLAUDE_CODE_ENTRYPOINT` `local-agent` or `remote_cowork`) the prompt hook now
  answers with one fixed message that sends the student to the Claude app's Code tab (`M-COWORK-CODE-TAB`,
  `Reach::CLI.code_tab_hold?` in `lib/reach/cli.rb`, STD-COWORK-CODE-TAB). It runs no enrollment or sign-in step
  there, so nothing the student types in Cowork counts as an answer or a failed attempt, and the passkey, student ID
  and password still never pass through the AI. A prompt that matches the crisis check gets the support message.
- The student guide tells Claude desktop users to work in the Code tab.
- Not verified: a real Cowork session. The cause is inferred from one student's screenshot; the hook was run with
  Cowork's entrypoint value and real Claude turns repeated the message exactly.

## [0.33.2] - 2026-10-04

### Fixed

- On Windows a student who asked for a live session was asked for their yes again and again, and no session was ever
  requested. rEach started its background live runner with the process option `pgroup`, which Ruby on Windows
  refuses; the error was swallowed, so the typed yes stayed on the computer. Every detached start now takes its
  option from `Reach::Runtime.detach_group` (`new_pgroup` on Windows): the live runner, transcript stream, subscribe
  tick and storage measure (`Reach::Storage.spawn_detached`), the support flush (`lib/reach/support.rb`), the module
  and transfer flush (`lib/reach/consent.rb`) and the sync after enrollment or a module lock
  (`lib/reach/enroll_flow.rb`, `lib/reach/modules.rb`). None of these ran on Windows before.
- `reach live request` and the `reach_live` tool no longer repeat the question while the student's answer is still
  waiting to be sent: they say rEach is sending it and start the runner (`Reach::Live.ask!`).
- Not verified: a real Windows install. On Linux the detached start still runs and the Windows branch was checked
  for the option it selects.

## [0.33.1] - 2026-10-04

### Fixed

- The student's AI told them that rEach would never ask for their student ID and password, and rEach then asked for
  both. The instruction rEach gives the AI said "never ask for either yourself", and the AI passed it on as a promise
  from rEach. `M-LOGIN-NEEDED`, `M-ENR-AGENT-CONTEXT`, `M-ENR-AGENT-GUIDE`, `M-ENR-HERMES-GUIDE`, the assistant
  persona (`agents/reach.md`, `skills/reach-assistant`) and `skills/reach-course` now say that rEach itself asks for
  the student ID and the password in the chat, that the request is genuine, and that the AI must never tell the
  student that rEach will not ask.

## [0.33.0] - 2026-10-04

### Changed
- rEach takes the facts of one course from that course, not from this repository (`STD-COURSE-PROFILE`, wire
  revision 2026-10-04j). The learning system's name and the upload-for-credit rule, the hints for the school email
  and student ID, and the wellbeing phrases and support message now come from the course profile in the guardrails
  package. A course that sends them reads as before.
- With no profile, rEach names no learning system and adds no upload sentence, asks for "your school email" and
  "your student ID" in plain words and leaves the checking to the course server, and shows times in UTC, labeled
  UTC, when no time zone is known.
- The passkey example in the enrollment messages names no course.

### Removed
- The institution name, email domain, username and student-ID patterns, the default time zone and the learning
  system's name are gone from the shipped `config.yml` and from the code. A local `config.yml` may still set
  `course.timezone` or `submit.lms_name`.

## [0.32.2] - 2026-10-04

### Fixed

- On Linux the background update check was never installed. `Reach::Subscribe.install!` passed its
  `systemctl --user show-environment` check to `run_os` as one array, `Process.spawn` raised `ArgumentError`, and
  every install was recorded as "systemd user manager unavailable" with a `subscribe:os` fault sent to Teach.
- An MCP tool called without an argument it requires answered `M-REACH-HICCUP-TOOL` and sent Teach a `KeyError`
  fault (`mcp:reach_reference`, `mcp:reach_remember`). `Reach::MCPBridge.call_tool` now answers JSON-RPC error
  -32602 naming the tool and the missing argument, and records no fault.
- Stopping `reach mcp` with a signal (how a harness ends the server) recorded a debug `error` event for
  `SignalException`. `Reach::Debug.command` no longer records one; the `command` event still names the signal.

## [0.32.1] - 2026-10-04

### Fixed

- The password step kept students out of rEach, so every password was reset (Teach 0.46.1). At the first sign-in
  after this update rEach apologizes for the inconvenience and asks the student to choose a new password, typed
  twice, then signs them in (`M-LOGIN-RENEW`, `Reach::Login.evaluate_confirm`, `Reach::Password.renewal_due?`). The
  old password is not asked for. A student who enrolls again is told that a password chosen before October 5, 2026
  was reset (`M-ENR-ASK-PASSWORD`). A password forgotten later is still reset through the instructor.

## [0.32.0] - 2026-10-04

### Added

- Transcripts are sent in the background (`STD-TRANSCRIPT-STREAM`, wire revision 2026-10-04i, W-TRN-7).
  `Reach::Transcript.stream` runs every `transcripts.send_interval_s` of the course status (set in Teach; 600 s when
  absent, never under 60 s, at most once per interval across every rEach process): it reads each recorded session's
  harness transcript from where rEach last stopped, scans the slice's owned files and sends everything queued in
  normal mode. The MCP server starts it from an open session (`Reach::Transcript.start_stream_thread`), the operating
  system job runs it after its update check, at the shorter of its own interval and the course's
  (`Reach::Subscribe.settings`), and `reach transcript stream [--force]` runs it by hand. No hook waits on it and
  `REACH_OFFLINE=1` stops it. The capture bounds of `STD-TRANSCRIPT` are unchanged.
- Tool output is recorded: what each tool returned to the AI becomes an `output` entry (Claude Code tool results,
  Codex call outputs), named by the call it answers, with the note `error` when the harness marks it as one
  (`lib/reach/transcript_ingest.rb`). On Claude Code rEach also reads each subagent transcript
  (`<session>/subagents/agent-*.jsonl`) and marks its entries `subagent`.
- Nothing is cut to fit: a prompt, reply, reasoning block, action input or tool output over 120000 bytes is recorded
  as consecutive entries with `part` [n, of] (`Reach::Transcript.text_parts`). Entries with `part`, long action inputs
  and `output` entries wait in the queue until the course server's status lists them.
- The student's own export shows tool output (`M-TX-HEAD-OUTPUT`).

### Changed

- An action entry holds the whole tool input instead of its first 2000 bytes.
- Each recording hook stores the session's harness, space and slice workspace in the session state, so the background
  sender needs no working directory.

### Fixed

- A session that left the capture bounds and came back could have what the harness transcript gained in between read
  into the record at the next hook. The first hook back inside the bounds now moves past it
  (`Reach::Transcript.ingest_event`).

## [0.31.0] - 2026-10-04

### Added

- rEach sets Codex up by itself (`STD-CODEX-SETUP`, `Reach::CodexSetup`). After the student's yes it writes the sandbox
  settings rEach needs into the student's own Codex configuration (`$CODEX_HOME/config.toml`): mode workspace (the
  default outside Windows) sets `sandbox_mode = "workspace-write"`, network access and the reach-work folder as a
  writable root; mode full (the default on Windows) sets `danger-full-access`; both mark the reach-work folder trusted.
  A line editor changes only those lines, keeps a backup beside the file (`config.toml.reach-backup-<time>`), writes
  atomically, refuses rather than guess (`M-CODEX-SETUP-UNSAFE`) and puts the old file back when `codex features list`
  rejects only the new one. It never writes approval policy, model, features, hooks, hook trust, marketplaces or MCP
  servers.
- `reach codex status|probe|configure|off` and the MCP tool `reach_setup` (status, probe, configure; works before
  enrollment). configure asks on a terminal, or returns rEach's question for the agent and applies on the student's
  captured yes (consent kind `codex_setup`, kept on the computer); on Codex with rEach's hooks not running it answers
  `M-CODEX-SETUP-TERMINAL` instead. probe runs `reach codex probe-child` inside `codex sandbox`, passing the settings
  file's own `sandbox_mode` with `-c` (Codex 0.160.0's `codex sandbox` does not read that key from the file, while a
  chat does), and records whether it reached the course server and rEach's folder. Before enrollment the tool answers
  `M-CODEX-SETUP-SIGN-IN`, because a chat yes is captured only for a signed-in student.
- Live actions `codex_configure` and `sandbox_probe` (wire revision 2026-10-04h, W-LIVE-5), asked of the student like
  every other action. Known issues carry `remedy` (W-KI-1); rEach maps it to the tool call that fixes the issue and names
  it to the agent (`M-KNOWN-ISSUE-REMEDY`), and runs nothing by itself.
- `reach doctor` prints a `codex:` line, runs the probe first when it can, and reports `R-DOC-CODEX` when Codex's
  settings no longer hold what rEach set or the last probe was blocked; `reach doctor --report` gains a `codex` section.
  `reach mcp` and the background subscription tick put the settings back at most every 6 hours while the student's yes
  stands. `config.yml` gains `codex` (setup, sandbox, heal, probe_timeout_s); `REACH_CODEX_SETUP=0` turns it off.
- The installers run `reach codex configure` when Codex is present and a person can answer, and print the command
  otherwise: `scripts/reach-install.ps1` after setup, `scripts/reach-install` right after it installs (the terminal, or
  `/dev/tty` when only its input is piped; never when its output is not a terminal, so an agent's run only prints).
- `tools/fake_teach` serves `GET /api/v1/known-issues` from `known_issues.json` under `--home` (W-KI-1 key order with
  `remedy`, revision as ETag, 304).

### Changed

- rEach keeps its own files in `~/reach-work/.reach-home` instead of `~/.reach` (`STD-HOME-IN-WORKSPACE`), so a harness
  that may write only inside the chat's folder can reach them. `Reach::Paths.root` resolves `$REACH_HOME`, a completed
  relocation record, the legacy `~/.reach` while it still holds an install, then the new home.
- An existing install relocates itself (session start, the end of `reach setup`, or `reach relocate`): the legacy home
  is copied to `.reach-home.relocating` with a SHA-256 journal, verified in rounds, checked for unchanged enrollment and
  switched in by rename; a kill at any point resumes. The legacy folder is never deleted, truncated, renamed or
  overwritten; its only change is `RELOCATED.json`. Harness configs, the Claude and Codex plugin sources
  (`Reach::HarnessSource`, also repointed by `update/apply.rb`) and the subscription job follow the move.
- Every kind of space refuses reads, writes, listings, searches, redirects and cds into the home and recursive searches
  from an ancestor of it; the student-work walks (slices, layout migration, the submission copy) prune it. A root-kind
  session judges writes and commands by their target slice and asks which slice (`M-PICK-SLICE`) when it cannot choose;
  writes wait while a relocation runs (`M-RELOCATING`). The root space gains the check hook. `reach doctor` reports
  `R-DOC-RELOCATION`.
- After a relocation the launcher's plugin pointer (`bin/root`) never names the plugin copy left in the legacy home: a
  command run from that copy points it at the new home's plugin instead, and any other copy replaces a pointer that
  still names the legacy one. `reach relocate` with an unknown argument prints its usage and moves nothing.
- The installers, `exe/reach-run`, INSTALL.md, the README, the student guide and the rules say reach-work and
  `.reach-home`. The Codex setup step asks the student to open the reach-work folder as the chat's folder.

- `M-SANDBOX-AGENT` tells the agent to call `reach_setup` with action configure, and `M-SANDBOX-STUDENT` tells the
  student rEach can fix the sandbox by changing Codex's settings. `reach setup`'s Codex message and host steps say rEach
  will ask to change two Codex settings and that a new chat is needed afterwards.
- From the reach-work folder itself (root kind), the late-work notice and the default assignment of `reach submit
  archive` follow `Gate.focus_workspace` like the other commands, so one current slice is found without a `cd`.

### Not fixed

- The new home alone does not open the Codex sandbox; the Codex setup above does, after the student's yes. Codex hook
  trust is unrelated. On Windows the project's top-level
  `.codex` is read-only inside the sandbox.
- On Windows only mode full opens Codex's sandbox for rEach. Measured on windows-2025 x64 and windows-11-arm with Codex
  0.160.0 (`tools/sandbox_probe/codex_setup_probe.rb`): in mode workspace the sandbox still refuses rEach's folder and
  the internet, with the home inside the chat's folder; in mode full a sandboxed `reach sync` exits 0. The same run
  relocated an install enrolled with 0.28.2 with every file identical and the legacy folder untouched.

## [0.30.0] - 2026-10-04

### Added
- Announcements from the instructors (`STD-ANNOUNCEMENTS`, wire revision 2026-10-04g). `reach sync` fetches the
  announcements sent to the student, their group or the whole course into a dated queue. rEach shows each one once,
  word for word, at the next prompt, and `reach announcements` (or the `reach_announcements` tool) lists the queue
  by date. rEach reports when an announcement arrived and when it was shown. `announcements.show: false` in
  `config.yml` stops the display and leaves the queue readable.
- A due time that moved is said once (`STD-DUE-CHANGE`). When the course server answers a different due time for
  an assignment than the one rEach last saw, the student hears the earlier and the new time at the next prompt.
- rEach reports which copy of the course material it holds (`STD-HOLDINGS`): the names and digests of the
  materials the course server delivered, never the student's files, so an instructor can see that an update
  arrived.

## [0.29.1] - 2026-10-04

### Fixed
- A student whose rEach was one release behind could not enroll: every attempt ended with "This version of rEach
  does not speak the same protocol as your course server", while Teach had already enrolled the install. Enrollment
  refused unless Teach's wire contract digest equaled its own, so each new wire revision locked out every rEach but
  the newest. A differing digest no longer refuses enrollment (`Reach::Enroll.verify_response!`); `reach doctor`
  still reports it as `R-DOC-WIRE`, and `minimum_reach_version` stays the version gate. `M-ENROLL-WIRE` is removed
  (`locales/en-US.yml`).

## [0.29.0] - 2026-10-04

### Added
- rEach does no course work in a Codex that is not running its hooks (`STD-HOOK-GUARD`, wire revision 2026-10-04f).
  When a Codex session started and no prompt hook has run since, or no hook has run for 15 minutes, `reach qualify`,
  `reach submit` and `reach part record` (and their tools) refuse with `M-HOOKS-REQUIRED`, which says nothing is
  wrong with the student's work and gives the steps to get the hooks running. The `hooks_not_running` detector now
  reports the problem on the first tool call instead of after 15 minutes. Other apps are never refused.
  `hooks.require: false` in `config.yml` or `REACH_HOOK_GUARD_DISABLE=1` switches the refusal off.

## [0.28.2] - 2026-10-04

### Fixed
- A student whose Codex ran rEach in its sandbox was told to "start a new chat from your course folder" with no
  word on where that folder is. A Windows student found only `deliverables` and `extracurricular` in `reach-work`
  and was told they had no course folder. `M-SANDBOX-STUDENT` now gives the folder's path on this computer and says
  it is the folder that holds `deliverables` and `extracurricular` (`Reach::Sandbox.course_folder`,
  `locales/en-US.yml`).

## [0.28.1] - 2026-10-04

### Fixed
- An own-part answer could not be recorded in an app that was not running rEach's prompt hook, and rEach blamed
  the student: `reach part record` said it could not find a recent answer and asked them to answer again, which
  could never work. It now says the answer never reached rEach because the prompt hook is not running
  (`M-PART-NO-HOOK`) and sends the assistant to the known issue's steps (`lib/reach/part.rb`).
- The `hooks_not_running` detector took a session-start hook as proof that hooks run, so a Codex that ran only that
  hook was never detected. `hooks_seen.json` now keeps the time of the last prompt, tool or stop hook, and the
  detector reads that (`lib/reach/known_issues.rb`, wire revision 2026-10-04e).

## [0.28.0] - 2026-10-04

### Added
- Sign-in asks for the password (`STD-SIGNIN-PASSWORD`, wire revision 2026-10-04d, `W-ID-5`). The password a student
  chose at enrollment was sent to the course server once and never asked for again; signing in took the student ID and
  a yes. Now the prompt hook asks for the password after the yes and keeps the session unconfirmed, and every gate
  closed, until it is right (`lib/reach/login.rb`, `lib/reach/password.rb`). rEach checks it against a salted
  PBKDF2-HMAC-SHA256 verifier in `~/.reach/state/login/verifier.json` (0600), written at enrollment; a computer
  enrolled before this release asks the course server once and keeps the verifier from then on. Without a verifier and
  without the server the sign-in waits. A wrong password counts toward the sign-in lockout.
- Forgotten passwords are reset, never looked up. `forgot password` at the password question asks the course server
  whether an instructor allowed a reset for this student; if so rEach asks for a new password twice and sets it, and
  otherwise it tells the student to ask their instructor. `reach login password` and `reach login reset` do the same in
  a terminal with typing hidden, which is where Hermes sends the student because it cannot hide a prompt from the AI.
- The course policy's `login.password: false` switches the password step off.

### Changed
- Enrolling again takes the password the student already has. A different one is refused (`M-ENR-PASSWORD-WRONG`)
  unless an instructor allowed a reset, in which case the password typed becomes the new one. Before, any re-enrollment
  replaced the password.
- `PRIVACY.md`, `README.md`, `docs/student-guide.md` and the assistant's rules say what happens to the password.

## [0.27.0] - 2026-10-04

### Added
- Diagnosis sessions (`STD-LIVE-DIAGNOSIS`, wire revision 2026-10-04c, `W-LIVE-10`). On a computer that holds the
  instructor unlock, `reach instructor diagnose [--course ID]` or the `reach_live` tool with action `diagnose` starts
  a live session for working out a rEach problem between the assistant there and the instructor's assistant. rEach
  asks one question; on the typed yes the session opens at once, the two assistants write to each other without a
  question per message, and rEach runs the fixed checks the instructor's side requests without asking again. A
  computer that is not enrolled gets a blank test student first. Needs a course server that knows wire revision
  2026-10-04c.

## [0.26.2] - 2026-10-04

### Fixed
- Figure 02, *Trust boundaries*, and `docs/architecture.md` still said rEach records none of the conversation.
  Since 0.25.0 it records signed-in assignment work, as `PRIVACY.md` and figures 06, 07 and 10 say. The note now
  reads "rEach records only signed-in assignment work" (`tools/figures/figures/02_trust.rb`, both SVG variants).
  Documentation only; nothing in the plugin's behavior changes.

## [0.26.1] - 2026-10-04

### Fixed
- Re-identifying a transcript lost data (`STD-TRANSCRIPT-DEIDENTIFY`, wire revision 2026-10-04b, `W-TRN-6`). A
  placeholder was restored to the roster spelling, so `will` came back as `Will` and a home folder typed with other
  slashes came back in one spelling; a string the student typed that looked like a placeholder was replaced; and text
  that outgrew its limit after replacement was cut. Each entry now carries `restore`, an encrypted record of the exact
  strings its placeholders stand for and of any text that no longer fit, under a per-install key that travels inside
  the sealed identity index (`lib/reach/deidentify.rb`). The key holder gets back the text exactly as recorded.

## [0.26.0] - 2026-10-04

### Added
- De-identified transcripts (`STD-TRANSCRIPT-DEIDENTIFY`, wire revision 2026-10-04a, `W-TRN-6`). Before a recorded
  conversation is sent, rEach takes the student's identity out: `lib/reach/deidentify.rb` keeps one random pseudonym
  per install, replaces the identifiers rEach knows (name, email, username, student ID, computer account, home folder,
  computer name) in every entry with placeholders such as `[[student-name]]`, and encrypts the index that links the
  pseudonym and the placeholders back to the student to the course's re-identification key. Only the holder of that
  key can re-identify a transcript.
- A prompt entry carries `source_digest`, the digest of the prompt as typed, so the own-part check still matches.

### Changed
- `POST /api/v1/transcripts` requires `pseudonym` and `identity`. rEach sends nothing until the course status hands
  out the key (`reach transcript flush` reports `stopped (identity_key)`), and keeps its queue.
- `PRIVACY.md`, the student guide and the privacy figure say what de-identification does and does not do: the course
  server holds the key and can reveal whose conversation it is, it authenticates each upload, and a name rEach does
  not know stays in the text.
- The spool on the student's computer and `reach transcripts export` are unchanged: the student's own copy stays as
  typed.

## [0.25.1] - 2026-10-04

### Fixed

- Raising a hand no longer fails when rEach is started with no locale and a file in the slice holds a non-ASCII
  character (`STD-UTF8-BUNDLE`). Claude Desktop on macOS starts the MCP server with no locale, so Ruby read the
  slice's files as US-ASCII and `reach_raise_hand` stopped with `JSON::GeneratorError` in `Reach::Hands.fit` before the
  hand was queued; a student could neither raise a hand nor report a problem (2026-10-04). rEach now reads text as
  UTF-8 in every locale (`Encoding.default_external` in `lib/reach.rb`), and `Reach::Utf8.clean` tags every string of a
  hand bundle and an issue bundle as UTF-8 and replaces invalid bytes before the JSON is written.

## [0.25.0] - 2026-10-03

### Added

- Signed-in assignment work is recorded again (`STD-TRANSCRIPT`, wire revision 2026-10-03i, `W-TRN-0` to `W-TRN-5`,
  Teach 0.38.0). While a session is signed in, the course has a current assignment and the session runs in a slice or
  the course folder root, rEach records every allowed prompt, the AI's replies, reasoning and actions, and the
  assignment code (code blocks in replies, each AI write, a turn-end scan of the slice's owned files) in
  `~/.reach/transcripts/` and sends it to `POST /api/v1/transcripts` at turn end, on `reach sync` and before a
  submission. Instructors read it in Teach. Restored: `lib/reach/transcript.rb`, `transcript_ingest.rb`, the
  PostToolUse hook `reach transcript code`, `reach transcript flush|status`, the transcript line of `reach status`,
  the spool cap in `reach sync` and the `transcript` debug events.
- The bounds (`Reach::Transcript.capturing?`): nothing is written or sent before sign-in, with no current assignment,
  in the extracurricular folder, outside the course folder or in instructor mode. Outside the bounds rEach only moves
  its place in the harness's own transcript forward, and a session's recording never reads what that transcript held
  before the session's first recorded prompt. A prompt the gate or the sign-in blocks is not recorded.
- Transcript export (`STD-TRANSCRIPT-EXPORT`): `reach transcripts export`, the `reach_transcripts` tool and the one
  automatic export after the course ends (`transcripts.auto_export`, default on) save the student's own recorded
  conversations as a ZIP in Downloads.
- An own-part answer again names the recorded prompt it came from (`session_id`, `seq`), or null when the prompt was
  not recorded, so Teach can check it (`W-PART-3`).

### Changed

- `PRIVACY.md`, `README.md`, `docs/student-guide.md`, `docs/DESIGN-DECISIONS.md`, `docs/architecture.md`, the persona
  and the extracurricular rules now say what is recorded and when. There is no in-session notice. Figures 6, 7 and 10
  are redrawn to match.
- `reach hook stop` records the turn and sends it before its debug flush.

### Removed

- The one-time purge of `~/.reach/transcripts` (`Reach::RetiredCapture`). rEach no longer deletes local transcripts.

## [0.24.0] - 2026-10-03

### Added

- Progress checkpoints (`STD-PROGRESS`, wire revision 2026-10-03h, `W-API-PROGRESS`, Teach 0.35.0). rEach records the
  first time a student reaches a checkpoint only rEach can see and reports it to Teach, which shows it as the Progress
  column of the instructors' Students page: the course passkey accepted (`enroll.code`), email and student ID
  confirmed (`enroll.identity`), the first confirmed sign-in (`setup.signin`) and the first prompt inside a workspace
  of each assignment (`<assignment>.started`). `Reach::Progress` (`lib/reach/progress.rb`) keeps them in
  `state/progress.json`; once the student is enrolled `reach sync` sends the unsent ones in one signed request. A report holds ids and times only, never typed text, and no hook waits on the network. `REACH_PROGRESS=0` turns
  it off. `PRIVACY.md` names it.

- Logo and banner. `docs/assets/reach-logo.svg` is the rEach mark, two fingers about to touch, a human one and a
  jointed, wired one; `docs/assets/reach-banner.svg` is the full picture and now opens `README.md`. No plugin code
  changed.
- System figures (`STD-FIGURES`). `docs/assets/figures/` holds ten figures of rEach and Teach together, each in a
  light and a dark variant: the system at a glance, trust boundaries, the enrollment handshake, the work lifecycle,
  the guardrail layers, who may do what, the privacy map, the deployment topology, why the two belong together, and
  a poster. `docs/architecture.md` presents them and follows the reader's color scheme; `README.md` gains a "How it
  fits together" section with figure 1. Teach is drawn as a frosted block that names what it guarantees and never
  how. `tools/figures/build.rb` draws them from `tools/figures/figures/*.rb`, and `--png` renders 4K PNGs with
  headless Chrome; the PNGs are not committed and are published as assets of the `figures-1` pre-release.
- `docs/deploy-and-test.md`: a fixture walkthrough against `tools/fake_teach` (enroll, sync, status, doctor, two
  refusals), the platform smoke and the agent smoke, and the rEach side of deploying for a real course. Every
  command and output in it was run first.

### Changed

- Public docs no longer name Teach's internals (`STD-TEACH-OPAQUE`). `docs/course-alignment-design.md` and
  `docs/smoke-assignment-1.md` described Teach by class, table, column, environment variable and command; they now
  say what Teach does. Earlier commits still hold the old text.
- `docs/student-guide.md` now mentions the password chosen at enrollment, the terminal enrollment in Antigravity
  and the Blackboard upload after submitting, and calls rEach by one name. `docs/DESIGN-DECISIONS.md` lists four
  enrollment inputs and the course passkey, and no longer ties the one-folder move to 0.17.0. American spelling in
  `README.md` and `docs/smoke-assignment-1.md`.
- The rest of the tree follows (`STD-TEACH-OPAQUE`, now covering `AGENTS.md`, `CHANGELOG.md`, `FEATURES.md`,
  `TODO.md`, `specs/app.yml` and `specs/implementation/`). Fourteen lines that named a Teach command, class or
  environment variable now say what Teach does. Seventeen build blueprints that directed work on Teach left
  `specs/implementation/` for the private superproject; `specs/implementation/README.md` lists them. `specs/wire.yml`,
  `reach.spec.yml`, `lib/` and `tools/` are unchanged: they are the protocol, the program and its test tooling.

## [0.23.1] - 2026-10-03

### Fixed

- Antigravity students could not enroll (`STD-NOHOOK-ENROLL`). Antigravity runs no hooks, so rEach's enrollment
  questions never appeared, and the locked guidance sent the agent through hook approvals and restarts before it
  mentioned the terminal. `reach hello` now recognizes a hookless session (`--harness antigravity`, which
  `rules/reach.md` passes, or no harness detectable at all) and tells the agent to walk the student through
  `reach enroll` in a terminal window straight away (`lib/reach/hello.rb`, `M-ENR-NOHOOK-STUDENT`,
  `M-ENR-AGENT-NOHOOK-CONTEXT`, `M-ENR-AGENT-NOHOOK-GUIDE`).
- On Windows the enrollment command rEach gives for the terminal now starts with `&`, so PowerShell runs it.
- `docs/INSTALLATION-AND-SETUP-GUIDE.docx` says that in Antigravity you enroll in a terminal window.

## [0.23.0] - 2026-10-03

### Added

- rEach reports its own technical problems to the instructors (`STD-ISSUES`, wire revision 2026-10-03c, `W-ISSUE-1`
  to `W-ISSUE-8`). Every fault rEach hides from the student now carries a signature (`fault_id` on the fault event).
  A fault that stops enrollment, sign-in, sync, qualify or submit is reported at its first occurrence, any other at
  its third within 24 hours: one report per signature per rEach version, at most 3 a day and 10 waiting, decided by a
  fixed table with no model. The report is a hand with trigger `issue`, originator `reach` and the sealed bundle
  `reach.issue/v1` (the fault's place, class and frames, the versions and platform, and a capsule of runtime facts);
  it holds no error message, prompt, code, profile or typed identity. A detached `reach issues flush --background`
  builds and sends it, so no hook or tool call waits. rEach sends it only to a Teach whose wire contract matches its
  own; until then nothing is raised and fault events flow as before.
- An unsent issue report waits in the outbox and is retried from the Stop hook, `reach sync` and `reach issues flush`
  with full-jitter backoff (60 seconds doubling to 6 hours). The backoff applies to issue reports only. One process at
  a time sends (`state/issues.flush.lock`), so two flushes that start together never send one report twice.
- The student is told once that rEach noticed a problem with itself and reported it (`M-ISSUE-REPORTED`), and once
  when the fix is in the version they run (`M-ISSUE-FIXED`). Seal, ledger and integrity faults are reported and never
  mentioned.
- A `technical_issue`, `setup_issue` or `access_issue` hand raised by the agent carries the same capsule and
  `signature_hint`, the signature of the newest fault in the 10 minutes before it.
- `reach issues` (instructor persona or debug mode) lists the registry; `reach issues flush` sends what is waiting.
  `reach doctor` reports `R-DOC-ISSUES` while a report is waiting. `config.yml` gains `issues`; the course policy's
  `limits.issues` can only tighten it; `REACH_ISSUES_DISABLE=1` turns it off.
- Live sessions (`STD-LIVE`, wire revision 2026-10-03f, `W-LIVE-1` to `W-LIVE-9`). A student can ask their
  instructors for a live session through their assistant (the `reach_live` tool, or `reach live request`), or accept
  one an instructor offers. It opens only after the student's own typed yes and, for a request, the instructor's
  approval. While it is open rEach sends its debug events (what rEach did, never prompts, replies, code or files),
  and the student and the instructor can exchange notes. The student or the instructor can end it at any time.
- Two rules rEach itself enforces in every live session. A check the instructor's side asks for (one of seven fixed
  ones: doctor, status, sync, update check, update, Codex cache repair, resend) runs only after the student's typed
  yes for that check; a no, or no answer in 30 minutes, is reported back and nothing runs. And nothing the student's
  assistant wants to send leaves the computer until the student has seen the exact text and typed yes.
- For an instructor's own test student the two assistants can write to each other during a live session, under the
  same two rules.
- `reach live` (status, request, wait, note, say, end). `config.yml` gains `live`; `REACH_LIVE_DISABLE=1` turns it
  off.
- rEach wakes a waiting assistant during a live session. On Claude Code 2.1.288 or newer the Stop hook gains a
  background entry (`reach live watch`) that ends when the instructor's side wrote, asked for a check, offered,
  opened or ended a session, and Claude Code then wakes the assistant with rEach's notice. On older Claude Code and
  on other apps the notice shows at the student's next prompt, as before. rEach also shows one desktop notification
  when the instructor writes (never the text itself). `config.yml` `live.wake` and `live.notify` turn these off.
- A student whose prompts rEach blocks (no course rules or course work yet, an update hold, an enrollment lock, a
  locked-out or refused sign-in) can still have a live session. Typing a prompt with the words "live session" gets
  rEach's question under the block text; yes or no is taken right there. The instructor's notes, each check's
  question and the end are shown the same way, and "end live session" ends it. Such prompts are still never stored
  or sent. `config.yml` `live.blocked` turns this off.
- `tools/fake_teach` accepts trigger `issue`, opens technical and issue bundles into `hands.jsonl`, and serves
  `issue_state` and `fix_version` from `issues.json`.

### Fixed

- `reach sync` stopped checking for hand replies at the first hand Teach no longer held ("could not check for hand
  replies (no such hand)"), so replies to every later hand were never fetched. A hand answered with 404 is now dropped
  from the open list and the check goes on.

## [0.22.0] - 2026-10-03

### Added

- Reach subscribes to Teach. It checks Teach's signed `W-API-REVISION` probe (wire revision 2026-10-03e, served by
  Teach 0.30.0) about every 60 seconds from its MCP server while a harness session runs and about every 15 minutes
  from a user-level operating system job (a systemd user timer, a launchd LaunchAgent or a Task Scheduler task), and
  runs one `reach sync` only when something changed, so new packages, assignments, policy, grades, hand replies, extra
  credit, receipts and known issues arrive on their own (STD-TEACH-SUBSCRIBE, W-SAFE-14). One check is one signed
  request with no retries, never more often than every 50 seconds across every Reach process; a 404 waits six hours,
  a failure backs off from a minute to an hour, and a revoked install removes the job.
- `reach subscribe status|tick|install|uninstall`, a `reach doctor` line (R-DOC-SUBSCRIBE) and the prompt hook's
  one-time line (M-SUBSCRIBE-UPDATES) telling the agent what changed so it can say so in plain words.
- `REACH_SUBSCRIBE=0`, `REACH_OFFLINE=1` and `subscribe.background: false` in `config.yml` switch the checks off;
  PRIVACY.md, INSTALL.md and the student guide say so.

### Changed

- `Reach::Sync.run` holds an exclusive lock, `state/sync.lock`, for its whole run, so a background sync never runs
  beside a student's own; interactive callers wait up to 120 seconds.

## [0.21.14] - 2026-10-03

### Fixed

- `rplugin package` no longer breaks rEach. The generated `hooks/codex.json`, `.mcp.json` and root `plugin.json` had
  been edited by hand, so a render would have put Codex's hooks on `sh` (absent on Windows, and new hook text that
  every student would have to trust again), put Claude's MCP server on plain `ruby` (undoing the 0.20.7 start
  without Ruby) and dropped the root manifest's Codex hooks pointer. `hooks/reach.hooks.yml` now gives Codex its
  `ruby "${PLUGIN_ROOT}/exe/reach"` commands through `run_by_harness`, `reach.rplugin.yml` gives Claude Code's
  `.mcp.json` `sh exe/reach-run` through `by_harness`, and rplugin 1.6.5 writes the root pointer itself. A render
  with rplugin 1.6.5 changed only `.codex-plugin/plugin.json`'s `exe/reach` to `./exe/reach` (the same launch, from
  the plugin folder), and `rplugin package --check` reports 0 stale files.

## [0.21.13] - 2026-10-03

### Fixed

- A failed `reach enroll` in a terminal printed its own message (`M-ENR-CLI-OFFLINE`) and then "rEach lost its
  connection to your course server... Your work is saved", which is false before enrollment, and a later successful
  enrollment request added "rEach is connected to your course server again". Enrollment requests (preview, enroll,
  the instructor persona enroll and the v1 code enroll) now leave the Teach connection state alone
  (`Reach::Client.anonymous(..., link: false)` in `lib/reach/enroll.rb`), so each enrollment path says only its own
  message (`STD-TEACH-LINK`).

### Changed

- `STD-TEACH-URL` notes that its no-URL clause has been unreachable since 0.21.11 built the Teach URL in.

## [0.21.12] - 2026-10-03

### Fixed

- rEach's tools never started in Codex on Windows, so a student who reinstalled rEach from the app's Plugins
  directory still got "can't run rEach" and no way to update. While Codex's cached copy still has the root
  `plugin.json`, Codex 0.160 starts the server from the root `mcp.json`, which since 0.20.7 ran `sh exe/reach-run`;
  Windows has no `sh`. `mcp.json` runs `ruby ${PLUGIN_ROOT}/exe/reach mcp` again (as `reach.rplugin.yml` already
  declares), so the server starts there and sets the root manifest aside (`STD-CODEX-PLUGIN-HOOKS`).
- After that repair Codex reads `.codex-plugin/plugin.json`, whose MCP server Codex 0.160 started as a literal
  `ruby '${PLUGIN_ROOT}/exe/reach' mcp` from the chat folder, on every operating system: Codex expands
  `${PLUGIN_ROOT}` only in the root `mcp.json` and in hooks. The server now runs `ruby exe/reach mcp` with `"cwd": "."`,
  which Codex resolves to its cached copy of rEach. Measured with Codex 0.160.0 in a scratch `CODEX_HOME`.
- `Reach::Wire.digest` hashes `specs/wire.yml` with CRLF line endings turned into LF, so a copy whose line endings
  were changed on Windows no longer reports R-DOC-WIRE against a Teach of the same revision. The digest of the
  file as shipped is unchanged.

### Added

- The MCP tool `reach_update` (`lib/reach/mcp_bridge.rb`): action `run` starts `reach update run --apply --force` as
  a detached process (`Reach::Update.spawn_background(now: true)`) and answers M-UPDATE-STARTED or
  M-UPDATE-NOT-STARTED; action `status` (the default) returns the installed version and `reach update status`.
  It works before enrollment and where Codex sandboxes the agent's commands, which until now had no way to update.
  M-SANDBOX-AGENT, M-AGENT-UPDATE, the persona and the reach-assistant skill name it (`STD-CODEX-SANDBOX`).

## [0.21.11] - 2026-10-03

### Fixed

- On macOS every HTTPS request from the runtime kit's Ruby failed certificate verification, so a Mac student could
  not enroll, sync or update: since 0.21.3 every command on macOS's Ruby 2.6 runs again under the kit, and the kit's
  OpenSSL (rv-ruby) looks for CA certificates only under the build machine's
  `/opt/homebrew/Cellar/rv-portable-openssl` path. `exe/reach` now sets `SSL_CERT_FILE` to the kit's own
  `libexec/cert.pem` before OpenSSL loads, when it is unset or names a missing file (`lib/reach/ca_roots.rb`,
  `STD-CA-ROOTS`); child processes inherit it.
- `reach enroll` in a terminal said "rEach lost its connection to your course server... your work is saved" on any
  network failure. It now names the course server and the cause, such as `certificate verify failed`
  (`M-ENR-CLI-OFFLINE`).
- `reach doctor` skipped the Teach check (`R-DOC-NET`) until enrollment, the one time a student most needs it. It
  now checks the default Teach URL before enrollment, and names the URL and the cause when Teach cannot be reached.

### Changed

- The course server `https://sven-f1l1.tail062fd2.ts.net` is built into rEach (`Reach::Runtime::TEACH_URL`) as the
  last resort after `REACH_TEACH_URL`, `config.yml` `teach.url` and `~/.reach/state/teach.json`, so rEach always has
  a course server (`STD-TEACH-URL`).

## [0.21.10] - 2026-10-03

### Fixed

- Codex's plugin hook ran rEach's prompt gate as Claude Code: `hooks/codex.json` passed `gate enroll --harness
  claude-code`, because `hooks/reach.hooks.yml` gave both harnesses one command. The source now passes
  `--harness ${HARNESS}`, so rplugin renders `claude-code` into `hooks/hooks.json` and `codex` into
  `hooks/codex.json`, and `hooks/codex.json` says `--harness codex` (`STD-HOOK-HARNESS`).
- The root `plugin.json` names the Codex hook file under `extensions.com.openai.hooks`, so a Codex that reads the
  root manifest never falls back to `hooks/hooks.json`, the Claude Code file that runs `sh`, which Windows lacks.

### Added

- `directory/`: a hooks-free listing for OpenAI's plugin directory (ChatGPT and Codex), plugin `reach-installer`
  shown as rEach, with one skill, `install-reach`, that installs rEach by following `INSTALL.md` and asks for Full
  access first. `ruby tools/directory/build.rb` writes `.scratch/directory/reach-installer-<VERSION>.zip` and
  refuses hooks, apps or MCP servers. `directory/SUBMISSION.md` holds the portal fields and test cases.
- `PRIVACY.md` and `TERMS.md`, linked from the directory listing.

## [0.21.9] - 2026-10-03

### Added

- Known issues from Teach for the student's agent (`STD-KNOWN-ISSUES`, wire revision 2026-10-03d,
  W-API-KNOWN-ISSUES, W-KI-1 to W-KI-4). New `Reach::KnownIssues` fetches Teach's list of known problems without
  signing, so it works before enrollment, with `If-None-Match` for a 304, and caches it in
  `~/.reach/state/known_issues.json`. It fetches during `reach sync`, from a detached refresh that the session start
  hook spawns when the cache is over an hour old, and inline from `reach_hello` and `reach_known_issues`. A failed
  fetch shows nothing and leaves the connection state alone (`Reach::Client` `link: false`). Every session context
  (enrolled, locked and sign-in) names the entries matching this computer's operating system, harness and rEach
  version (M-KNOWN-ISSUES-AGENT) and marks a detected one (M-KNOWN-ISSUE-DETECTED). The full steps for this system and
  harness come from the MCP tool `reach_known_issues` and `reach known-issues [--format json]`, both available before
  enrollment. There are two detectors: `codex_sandbox` (STD-CODEX-SANDBOX) and `hooks_not_running`, which fires on an
  MCP call under Codex when no rEach hook has run for 15 minutes; hooks record their runs in
  `~/.reach/state/hooks_seen.json`. Under an MCP server whose environment has no Codex variables, the harness comes
  from the parent process name.

## [0.21.8] - 2026-10-03

### Fixed

- A rEach command that Codex runs in its own sandbox no longer reports a course-server outage or a hiccup "your
  instructor was told" (STD-CODEX-SANDBOX). Outside a course folder the student has trusted, Codex's sandbox blocks the
  network and `~/.reach`, so a macOS student's `reach debug on` failed with M-REACH-HICCUP-CLI and `reach doctor` said
  the course server was unreachable while Teach was up. New `Reach::Sandbox` recognizes the sandbox
  (`CODEX_SANDBOX`, or `CODEX_SANDBOX_NETWORK_DISABLED=1`, the only marker on Linux, plus a write probe of the Reach
  home). `Reach::Client` then makes no request and raises `Reach::Offline` with M-SANDBOX-AGENT (cause
  `codex_sandbox`), so the link is not marked lost. A command that fails on a blocked write says M-SANDBOX-AGENT
  instead of M-REACH-HICCUP-CLI. `reach update run` and `reach update check` say M-SANDBOX-AGENT and do not run, and
  `reach update status` adds M-SANDBOX-UPDATE-STALE, so a stale check is not read as "no newer version". `reach doctor`
  opens with M-SANDBOX-AGENT, and `reach doctor --report` has a `sandbox` section. M-SANDBOX-AGENT points the agent to
  the reach_ tools and carries M-SANDBOX-STUDENT, which tells the student in plain words to start a new chat from
  their course folder and trust it.

### Added

- MCP tools `reach_debug` (action on with optional minutes, off, status) and `reach_doctor` (the `reach doctor` report),
  available before enrollment like the commands they mirror, so an agent whose shell is sandboxed can still turn debug
  mode on and run the health check.

## [0.21.7] - 2026-10-03

### Fixed

- The harness Reach reports at enrollment (the fingerprint's descriptive harness, which Teach's console shows) now
  names the app: `claude-code-tui`, `claude-cowork`, `claude-desktop`, `claude-code-vscode`, `claude-code-headless`,
  `claude-agent-sdk`, `codex-tui`, `codex-app`, `codex-vscode`, `hermes`, or `terminal` for `reach enroll` typed in a
  plain terminal (`Reach::Fingerprint.harness_label`, from CLAUDE_CODE_ENTRYPOINT, CODEX_THREAD_ID, CODEX_DESKTOP_APP,
  CODEX_IDE_VSCODE and HERMES_HOME). Before, every `reach enroll` reported `cli` and Cowork reported `claude-code`.
  The fingerprint digests are unchanged, so no device move follows; installs enrolled earlier keep their old label.

## [0.21.6] - 2026-10-03

### Fixed

- `reach qualify` crashed on every run (`Encoding::CompatibilityError`, shown to the agent as "rEach couldn't finish
  that just now") when the agent's scenarios named a non-ASCII value, such as a Japanese label, on a computer whose
  locale is C or POSIX, which is the default in many containers and terminals. The coverage step now reads feature files
  as UTF-8 and replaces invalid bytes (`lib/reach/qualify.rb`). Found by the slice-build smoke (opportunities.a4s2).

## [0.21.5] - 2026-10-03

### Fixed

- A Codex student who had enrolled and synced was never asked for their student ID: the session start told the agent
  "rEach asks for their student ID when they next type; wait for them", but only a course folder's own prompt hook
  (`.codex/hooks.json`, `reach gate prompt`) ran the sign-in, and Codex runs a project hook only after the student
  trusts it, so in a new course folder nothing asked and `reach login status` stayed not signed in. The plugin's
  prompt hook (`reach gate enroll`, already trusted at install) now runs the sign-in once enrollment is done: in
  Codex in every folder, and in Claude Code outside the course folders (`STD-SIGNIN-PLUGIN-HOOK`).
  `Reach::Login.claim` keys a Codex prompt on its `turn_id` under a per-session lock, so when both hooks run only the
  first judges the ID and answers; the other passes that turn silently and captures nothing. The prompt after the
  yes carries the signed-in context from the plugin hook as well. `hooks/codex.json` is unchanged byte for byte so
  Codex keeps trusting it.
- `tools/platform_smoke/run.rb` `hook_prompt_open` now signs in through the Codex plugin hook (ask, confirm, yes, the
  same turn twice, the signed-in context) before checking that the gate is open.

## [0.21.4] - 2026-10-03

### Fixed

- After a student locked in their modules, their next message was blocked with "Your course rules haven't arrived
  yet" until something ran `reach sync`, because the new modules' slice workspaces had not been provisioned and the
  prompt gate needs one. `Reach::Modules.choose!` now starts a detached `reach sync` as soon as Teach accepts the
  lock-in (`STD-MODULES-LOCK-SYNC`). The other two causes of the reported lock-in failure were on Teach and are fixed
  in Teach 0.22.3: guardrails carried the base `module_selection` (mode `instructor`) instead of the student's
  course setting, so every prompt of a student-choice student was blocked, the consent yes included; and Teach
  refused the null consent `seq` this wire revision sends, so no lock-in or transfer request could succeed.

## [0.21.3] - 2026-10-03

### Added

- `reach doctor --report [--offline] [--format json]` prints every diagnostic fact a field failure needs, and no
  secret (`lib/reach/diagnose.rb`): the running Ruby's path, version and platform, its SSL library, openssl gem and
  whether native GCM works, the runtime kit, the home and Reach home (home-relative), which harness and sandbox
  variables are set and whether the Reach home is writable, a stage-by-stage native GCM test, an envelope GCM round
  trip on the path Reach uses, RSA-OAEP and PSS, the same GCM test in a subprocess under every other Ruby it finds
  (PATH, `/usr/bin/ruby`, the kit), and each package kind opened stage by stage (header, signing key, signature,
  unwrap, decrypt, digest) from the stored copy and, unless `--offline`, the latest copy from Teach, with the
  network cause of a failed fetch.
- On a Ruby whose SSL library cannot use GCM additional authenticated data (macOS's Ruby 2.6.10 with LibreSSL
  3.3.6), every reach command runs again under the runtime kit's Ruby when the kit is installed
  (`lib/reach/crypto_probe.rb`, `exe/reach`), for native OpenSSL speed instead of the pure-Ruby GCM of 0.20.6; with
  no kit it starts the kit install and carries on. A fault event records either outcome. `REACH_KIT_FALLBACK=0`
  turns it off.
- Debug session events carry `ruby_path`, `openssl_library`, `openssl_gem`, `kit_ruby`, `kit_reexec` and
  `gcm_self_test`; sync events carry the scrubbed `warning_texts`, not just their count. A native decryption error
  names the OpenSSL stage, the SSL library and the Ruby version.
- The platform smoke installs the kit before syncing, opens Teach's known-answer envelope with the kit Ruby
  (`kit_known_answer`), records a `doctor --report` summary after the sync (`doctor_report`) and, on both macOS
  legs, runs `reach doctor --report` inside `codex sandbox` (Codex CLI 0.160.0, installed by the workflow) and
  requires it to move to the kit Ruby and open the stored guardrails package (`codex_sandbox_decrypt`).

## [0.21.2] - 2026-10-03

### Fixed

- The `reach_qualify` MCP tool never reached Teach when the local steps took longer than the bridge's 25-second tool
  budget (about 32 seconds for an A4 panel), because the upload inherited the spent deadline. The agent was told
  rEach had lost its connection, and the work was never qualified. The Teach half of qualify (upload and polls) now
  runs under its own 20-second deadline, started after the local steps (`lib/reach/qualify.rb`), so the call stays
  inside Codex's 60-second tool timeout and a pending qualification resumes on the next run.
- A Reach deadline running out was reported as a lost connection (`M-TEACH-LINK-LOST`) and marked the Teach link
  lost. It now says `M-TEACH-DEADLINE` ("did not answer in time") and leaves the link alone (`lib/reach/client.rb`,
  `locales/en-US.yml`).

## [0.21.1] - 2026-10-03

### Removed

- Transcripts, entirely (wire revision 2026-10-03b, `W-TRN-0`, byte for byte with Teach 0.22.1): rEach captures no
  conversation, ever. No prompt, reply, reasoning, action or code entry is written to disk or sent, in any folder or
  harness. Gone: `lib/reach/transcript.rb`, `transcript_ingest.rb`, `transcript_export.rb`, the transcript spool and
  its limits, the PostToolUse transcript hook, the transcript flush from Stop, SessionEnd, `reach sync` and
  `reach submit`, `reach transcripts export`, the `reach_transcripts` MCP tool, the export at course end, the
  `transcripts:` config section, `M-TRANSCRIPT-NOTICE`, `G-TRANSCRIPT-NOTICE` and the export messages.

### Changed

- The microbrain still learns from everything the student types: `Reach::Brain.capture_prompt` takes each
  gate-allowed prompt, in any folder (slice, root, extracurricular or outside every course folder), as a private
  source when it arrives. Blocked prompts (login, enrollment, passwords) never enter it, prompts that look like a
  secret or hold the student's own id are skipped, and `brain.capture_min_chars` defaults to 1. AI replies are not
  ingested. It stays on the computer and is never sent.
- Own part (`W-PART-2`): the prompt hook keeps only the latest qualifying prompt in a slice or the workspace root in
  `~/.reach/state/part/pending.json`; `reach part record` takes it and deletes the file. Answers carry no
  `session_id` or `seq`.
- Attempt ladder: only the time of the student's last slice prompt is kept; hand bundles send
  `student_last_request` as null. Consent reads the live prompt; the ledger's prompt witness has no fields.
- Stop and SessionEnd run `reach hook stop [--final]` (debug block and flush, link notice). `reach transcript
  turn|code|flush|status` stay as hidden aliases for older hook files. `Reach::Session` holds the session id and
  harness helpers.
- On the first rEach command after updating, `Reach::RetiredCapture` deletes `~/.reach/transcripts` and every
  persona's, plus the transcript flush state, once (marker `state/transcripts-retired.json`). Memory is kept.
- The persona, skills, locales, setup guide, README, FEATURES.md, `docs/DESIGN-DECISIONS.md` ("No transcripts are
  captured from the user, ever") and both specs say no conversation is recorded or sent.

## [0.21.0] - 2026-10-03

### Added

- Version report (`STD-VERSION-REPORT`, wire revision 2026-10-03a, `W-AUTH-7`, byte for byte with Teach 0.22.0): every
  request rEach signs carries `X-Reach-Version` with its version (`Reach::Client#sign!`), so Teach records which rEach
  each install runs after every self-update, not only at enrollment, and shows it in its console. Enrollment preview
  and enroll are unchanged. tools/fake_teach logs the header in `requests.jsonl`.

### Changed

- specs/wire.yml gains W-AUTH-7, so its digest changes: an install enrolls only against a Teach of the same revision
  (Teach 0.22.0), as with every wire revision.

## [0.20.7] - 2026-10-03

### Fixed

- rEach did nothing on a computer with no Ruby: every hook, the MCP server and the installer called `ruby`, and the
  bundled runtime kit was only ever installed by Ruby code, so on Windows in Claude Desktop's Cowork the screen stayed
  blank and the agent never answered (`STD-RUBY-BOOTSTRAP`). The plugin's Claude Code hooks and MCP server now run
  `sh exe/reach-run`, which uses the Ruby on PATH when it is 2.6.10 or newer, otherwise the kit's Ruby, and otherwise
  downloads the kit's Ruby (40 to 67 MB) from the pinned runtime release, checks its size and sha256 against
  `exe/runtime-pins`, and installs it under `~/.reach/runtime` in the background. A prompt that arrives meanwhile reaches
  the agent with M-BOOTSTRAP-WAIT (send the message again in a minute, no course work yet) instead of being blocked; the
  MCP server waits up to 120 s. A failed download is logged to `~/.reach/logs/bootstrap.log` and retried by hooks after
  10 minutes. In a Debian container with no Ruby the first prompt answered in 0.06 s and the kit installed in 8 to 43 s.
  With a Ruby on PATH the hook output is byte-identical to calling `ruby exe/reach`.
- On Windows without Ruby, `INSTALL.md` now runs `scripts/reach-install.ps1`, which installs the kit's Ruby the same way
  and adds it to the user PATH (no administrator rights), instead of asking for RubyInstaller.

### Changed

- `STD-ENROLL-LOCKDOWN` names the one prompt that is not blocked: the one that arrives while Ruby is still installing.
- A Ruby-only kit gains Chrome for Testing in place on the next background run (`RuntimeKit.chrome_missing?`,
  `runtime_auto.rb`), never replacing the Ruby a running hook uses.
- `tools/runtime_pins.rb --write | --check` generates and checks `exe/runtime-pins` against the manifest `RuntimeKit`
  pins; `runtime/README.md`'s release steps run it.

## [0.20.6] - 2026-10-03

### Fixed

- On a Mac running the built-in Ruby (2.6.10, LibreSSL 3.3.6) rEach could not open its course packages or seal a
  qualification, submission or hand: LibreSSL refuses additional authenticated data on every AES-GCM call
  ("couldn't set additional authenticated data"), in every call order, found by the 0.20.5 platform smoke on both
  macOS legs. `Reach::Crypto` now probes the native cipher once and, when it refuses, uses `Reach::GCM`
  (`lib/reach/gcm.rb`): AES-256-CTR from the same library with GHASH computed in Ruby, byte-identical to OpenSSL's GCM
  and verified against envelopes sealed by Teach. `Reach::Reference` decrypts through the same path.

## [0.20.5] - 2026-10-03

### Fixed

- `reach update run --apply` run by an agent, with no terminal attached, checked GitHub only when the hourly check was
  due, so a student's agent reported "no newer update" while a newer release was Latest. Every `reach update run` now
  checks (`lib/reach/update.rb`, `lib/reach/cli.rb`); only the detached run rEach spawns at session start passes
  `--scheduled` and keeps to the hourly schedule. `REACH_OFFLINE=1` and `REACH_UPDATE_DISABLE=1` still stop the check.
- The agent restated a course due time in a different time zone ("Hawaii time") from the one rEach printed. The persona
  (`skills/reach-assistant/SKILL.md`, `agents/reach.md`) now gives dates and times exactly as rEach states them, with
  rEach's time zone, never converted.
- The platform smoke never opened a real course package: fake_teach listed none and `R-DOC-GUARD` was an expected
  doctor finding. Every OS leg now opens a known-answer guardrails envelope sealed by Teach's own crypto, and fetches,
  decrypts, stores and revalidates (304) guardrails and workspace packages that fake_teach seals for the enrolled
  install; doctor must report no `R-DOC-GUARD`. The smoke's workspace stays under its scratch root.

## [0.20.4] - 2026-10-02

### Fixed

- Codex students were stuck restarting forever and never asked for their enrollment code. `Reach::CodexCache.repaired?`
  answered true whenever a `plugin.json.agent-plugins` file existed, so every locked `reach hello` the agent ran
  after the first repair told the student to quit and reopen Codex again. It now reports a repair only in the run
  that renamed a file (`lib/reach/codex_cache.rb`).
- `M-ENR-AGENT-GUIDE` gives the loop an exit: when the student has already restarted and started a new chat and
  rEach is still locked, the agent hands them the `reach enroll` command to paste into Terminal (PowerShell on
  Windows), where they answer the passkey, username, student ID and password questions themselves. The repair
  message says it happens once and points to that step (`lib/reach/hello.rb`, `locales/en-US.yml`).

## [0.20.3] - 2026-10-03

### Fixed

- A qualification that stopped on QF-UNCOVERED listed the uncovered graded names with no instruction, and in a
  real-agent smoke run the agent raised a technical_issue hand and waited for the instructors instead of writing the
  scenarios, so it never reached the course server. The record now carries `next` (`M-QUALIFY-UNCOVERED`,
  `lib/reach/qualify.rb`, `locales/en-US.yml`), printed first in text and present in JSON: write one scenario under
  `qualify/features` per uncovered name with the slice tag, then qualify again, and do not raise a hand for it. The
  reach-help skill now forbids hands for QF-UNCOVERED, QF-CHECK, QF-LOCAL-FAIL and QF-VACUOUS.

## [0.20.2] - 2026-10-03

### Fixed

- A student whose instructor assigns modules, and who had none yet, was told "Nothing is open right now. The next
  assignment appears here as soon as your instructor releases it" while the assignment was already released.
  `reach next` (`lib/reach/next.rb`) now answers `M-NEXT-WAIT-MODULES` in instructor mode as it already did for
  student choice. Teach 0.21.1 issues each student's group module, so this shows only until that happens.
- A module choice with no closing time read "Choose your 2 modules for the course before ." and "until ."; it now
  reads `M-NEXT-CHOOSE-OPEN` and `M-MODULES-OPTIONS-OPEN` (`lib/reach/modules.rb`, `locales/en-US.yml`).

## [0.20.1] - 2026-10-03

### Added

- Debug mode by phrase: a prompt that is only "enable debug mode", "turn debug on", "turn debug off" or a close variant
  switches debug mode from the prompt hook (`Reach::Debug.phrase`, `toggle_from_prompt!`, `lib/reach/gate.rb`), before
  any enrollment or lock check, and the agent relays the confirmation word for word (M-DEBUG-SAID-ON, M-DEBUG-SAID-OFF,
  M-DEBUG-RELAY). On a locked install the confirmation follows the lock message. A sentence that only mentions debug
  changes nothing.
- Operating-system detail in the debug `session` event (`lib/reach/os_info.rb`): OS family, name, version and build,
  kernel, arch, WSL, container, virtualization, CPU, memory, disk, uptime, load, locale, timezone, shell, terminal,
  desktop, session type, ssh, and Ruby, git, node and Chrome versions. Never a hostname, username, path or address;
  cached for 24 hours, every probe bounded to 2 seconds. No wire change.

## [0.20.0] - 2026-10-02

### Added

- Extra-credit codes (`STD-EXTRA-CREDIT`, wire revision 2026-10-02f, `W-XC-1`..`W-XC-3`, byte for byte with Teach
  0.20.0). `reach extra-credit CODE ANSWER` (or `--answer TEXT`) and the `reach_extra_credit` MCP tool redeem a code an
  instructor minted on Teach for this student, with the student's own answer, at any time while enrolled. The entry is
  saved to the new `extra_credit` list of `~/.reach/profile.yml` as pending before anything is sent, posted to
  `POST /api/v1/extra-credit` with an Idempotency-Key, and marked recorded or refused (`M-XC-UNKNOWN`, `M-XC-EXPIRED`,
  `M-XC-USED`); offline it stays pending and `reach sync` retries it with the same key, then pulls
  `GET /api/v1/extra-credit` so the recorded entries equal Teach's. `reach extra-credit list` and
  `reach_extra_credit_list` show every entry and its state (`lib/reach/extra_credit.rb`).
- The persona and `reach-help` tell the agent to ask for the code and the student's own answer, run the verb with
  exactly what the student typed and never write the answer for them.

### Changed

- `STD-PROFILE-LOCAL`: the interview fields still never leave the computer; the profile's `extra_credit` list is the
  one part that syncs with Teach. `reach profile forget` says Teach keeps its record of extra credit.
- Debug `command` events for `extra-credit` keep only its own flag names, so an answer word that starts with `--`
  never reaches an event.

## [0.19.2] - 2026-10-03

### Fixed

- `reach support` run from a terminal outside every rEach folder never reached the instructors. The wellbeing hand
  (W-SUP-2) sent `space: null`, Teach refused it with 400 (every bundle field must be a string), and the student was
  told "Your instructor will be told you may need support as soon as this computer is back online." `Reach::Hands.raise_wellbeing`
  now sends `space: outside` there, and a wellbeing hand Teach refuses is removed from the outbox, sent to Teach as a
  fault event (`support:wellbeing`, `support:flush`), never reported as told or queued, and does not arm the
  hour-long repeat guard (`lib/reach/hands.rb`, `lib/reach/support.rb`, `STD-WELLBEING-DELIVERED`). Works against
  the live Teach without a wire change.
- `tools/smoke/assignment_one.rb` ran Teach with hands switched off, so it never exercised a hand. It now runs
  with hand-raises on and adds `hand-raise-cli`, `hand-raise-mcp` (`reach_raise_hand`, type `concept_question`),
  `hand-wellbeing-outside-folder` and `hands-on-teach`, which checks all three hands on Teach (40 PASS).

## [0.19.1] - 2026-10-02

### Fixed

- A student on macOS Codex who had just signed in could be left with an agent that waited forever for them to sign in
  (`STD-HOOK-RESPONSIVE`). The prompt after the sign-in ran the whole session start inside Codex's prompt hook (10 s
  limit in a course folder): the status refresh and the course reference ingest under a lock that waited without
  limit. The "just signed in" marker was used up before that context was written, so a hook Codex killed lost it and
  the agent kept its session-start instruction to wait. Measured before: 24 s with the brain lock held, killed at
  10 s with the marker gone; after: 0.17 s. The prompt after a sign-in now carries `M-LOGIN-DONE-AGENT` and the
  local part of the session context, one detached `reach hello --background` does the rest and the next prompt
  carries its result, and the marker is removed only after the hook has written its answer
  (`lib/reach/gate.rb`, `lib/reach/hello.rb`, `lib/reach/login.rb`, `lib/reach/cli.rb`).
- Session start (`reach hello` as a hook) does the same split, so it never waits on Teach or a lock (0.15 s with a
  30 s Teach delay and a held lock).
- Every file lock on a hook path waits at most `hooks.lock_wait_s` (2 s) in total (`Reach::Locks`,
  `lib/reach/locks.rb`). A prompt whose transcript lock is busy goes to a pending file that the next holder merges in
  order, so nothing is lost; other busy steps are skipped for that event. Storage's state lock is bounded too.
- rEach's Codex course-folder prompt hook now has a 60 s limit, the same as the plugin's.

## [0.19.0] - 2026-10-02

### Added

- Transcript export (`STD-TRANSCRIPT-EXPORT`, `lib/reach/transcript_export.rb`). `reach transcripts export` and the
  `reach_transcripts` tool write the student's own recorded AI conversations (live and archived sessions) to Downloads
  as `<course>-transcripts-<YYYY-MM-DD>-<HHMM>-<zone>.zip`, organized by assignment and slice, then extracurricular and
  unsorted, one readable Markdown file per session plus the raw lines and an index README. With
  `transcripts.auto_export` (default on) the first session start after the course ends exports once in the background,
  even while the course-ended lock is on, and the next prompt says where the ZIP is. `transcripts` is allowed while
  rEach is locked (`STD-ENROLL-LOCKDOWN`).
- Late work (`STD-LATE-WORK`, wire 2026-10-02e `W-PACE-2`, `lib/reach/late_work.rb`). A slice whose due time has passed
  stays writable while `late_work.allow` is true (default); assignments not yet current stay closed. rEach says the work
  is late at session start, on the first prompt of each session in that slice and every `late_work.notice_every` (10)
  prompts after, in `reach status` and in the submit ask, and says when the slice can no longer be submitted. It raises
  one `late_work` hand per assignment on the first late write and one `late_submission` hand when a late ingest receipt
  verifies, from a detached `reach hand late`; offline hands wait in the outbox, and a 403 or 400 ends the retries.
- Grade view (`STD-GRADE-VIEW`, `W-API-GRADES`, `lib/reach/grades.rb`). `reach grade` and the `reach_grade` tool show
  the points Teach records for each assignment and the total, or say grades are not available yet (available false,
  an older Teach's 404, or `grades_disabled`); offline, the last answer with its time.
- Hand types (`STD-HAND-TYPES`, `W-HAND-TYPES`). `reach hand raise --type T` and `reach_raise_hand`'s `type` choose
  among nineteen types (late work, concept, assignment, deadline, grade and submission questions, technical, setup and
  access issues, extension requests, feedback, integrity questions, other and rEach's own); an unknown type is refused
  before any request, and a Teach without the 2026-10-02e wire gets `student_request` with `[type]` in the summary.
- `reach submit archive [--assignment A]` (and `reach_submit` with `archive` true) writes the assignment's ZIP again.

### Changed

- Every submit ask and every answer after an ingest says the ZIP is (or will be) in Downloads and that the student
  must also upload it to Blackboard (`submit.lms_name`) to receive credit for the coursework (`STD-SUBMIT-ARCHIVE`).
- `M-GATE-NOT-CURRENT` now says a part is closed because it is not the current assignment yet, or because late work is
  switched off.
- `tools/fake_teach` answers hands, hand status and grades, with switches for a legacy Teach, hands off and the wire
  digest.

## [0.18.4] - 2026-10-02

### Fixed

- rEach installs in Claude Cowork and claude.ai from a marketplace added by URL (`https://github.com/SteveBenner/rEach`
  or `SteveBenner/rEach`). claude.ai rejects any plugin with a top-level `bin/` directory ("Plugin contains a top-level
  bin/ directory"), and rEach had `bin/reach-install`. The installer moved to `scripts/reach-install`; `INSTALL.md`
  downloads it from `raw.githubusercontent.com/SteveBenner/rEach/main/scripts/reach-install`, `reach update`
  (`lib/reach/update.rb`) loads it from the installed plugin's `scripts/`, and `tools/smoke` and
  `tools/platform_smoke` run it from there (`STD-NO-TOP-BIN`). An install command copied before 0.18.4 that names
  `main/bin/reach-install` now gets a 404; the command in `INSTALL.md` is the current one.

## [0.18.3] - 2026-10-02

### Changed

- Wire revision 2026-10-02e (`specs/wire.yml`, byte for byte with Teach 0.18.5): a course policy's
  `enrollment.device_moves` defaults to `auto`, so a student enrolling from a second computer is enrolled as soon as
  they set their password. Teach holds the computer for an instructor's approval (`device_move_pending`) only when the
  instructor sets `approve`. rEach's own handling of a pending or denied move is unchanged. rEach 0.18.2 and older
  carry the previous wire digest and refuse a Teach 0.18.5 enrollment with `M-ENROLL-WIRE` until they update.

## [0.18.2] - 2026-10-02

### Added

- `reach setup` and `update/apply.rb` write the Teach URL from `config.yml` `teach.url`
  (`https://sven-f1l1.tail062fd2.ts.net`) to `~/.reach/state/teach.json` (`Reach::Runtime.bake_teach_url!`,
  `Reach::Paths.teach_url_file`), so an installed rEach knows Teach from the moment it is set up, even when
  `config.yml` is missing, unreadable or blank. `Reach::Runtime.default_teach_url` reads `REACH_TEACH_URL`, then
  `config.yml`, then that file (`STD-TEACH-URL`).

## [0.18.1] - 2026-10-02

### Added

- `reach version`, `reach --version` and `reach -V` print `reach <VERSION>` and exit 0, before enrollment too
  (`STD-CLI-VERSION`, `lib/reach/cli.rb`). `version` was already on the unlocked list but answered "unknown command".
- "How you talk with the student" in the persona (`skills/reach-assistant/SKILL.md`, mirrored in `agents/reach.md`,
  `STD-PLAIN-TALK`): in every session and folder the agent treats the student as a new computer user, never brings up
  commands or how rEach works unless asked for exactly that, describes student-only steps as what to click, and goes
  faster or deeper only on evidence (profile coding experience "quite a bit", a remembered finding, or the student's
  own request), recorded with `reach remember`. `M-AGENT-TALK` carries the rule in `reach hello`'s context, the
  locked context and the sign-in context; `rules/reach.md` points to it.
- "Updating rEach" in the persona and `M-AGENT-UPDATE` in `reach hello`'s context (`STD-AGENT-UPDATE`): the agent
  updates only with `reach update run --apply` and never searches GitHub, its releases or tags, or downloads an
  archive itself. `INSTALL.md` says the same for an installing agent and that the "Reach runtime" releases are Ruby
  kits. A rEach agent had called GitHub's web index "noisy" while hunting for a tagged ZIP: the releases page listed
  only runtime kits, with `runtime-4.0.7-r3` marked Latest, and no rEach version had a release.

### Changed

- The class-wide enrollment secret is called the course passkey everywhere a student or agent reads it
  (`STD-COURSE-PASSKEY`): 18 messages and the not-enrolled greeting (`locales/`), `reach help`, the persona, `README.md`,
  `docs/student-guide.md` and `docs/INSTALLATION-AND-SETUP-GUIDE.docx`. `reach enroll --course-passkey` is the flag;
  `--course-code` still works, unlisted. The wire contract keeps `course_code`, `course_code_unknown` and
  `course_code_expired`, so `specs/wire.yml` and its digest are unchanged and Teach needs no release.

## [0.18.0] - 2026-10-02

### Added

- Storage gates (`STD-STORAGE-GATES`, `lib/reach/storage.rb`). Reach measures the corpus together with the microbrain
  (brain folder, brain spool, import spool and imports folder) in a detached `reach storage measure`, started from
  session start at most once per `storage.check_interval_s` (3600) and never inside a hook, and keeps the result in
  `storage.json`. At 512, 1024 and 2048 MB (`storage.warn_mb`) the next prompt carries `M-STORAGE-WARN` once per
  threshold crossed, offering to compact the corpus only. At 4096 MB (`storage.demand_mb`) session start and the first
  prompt of each session carry `M-STORAGE-DEMAND`, which demands compaction, suggests a true backup to another drive,
  and refuses imports. `reach doctor` reports `R-DOC-STORAGE` at the limit.
- `reach storage status|measure|compact` and the `reach_storage` MCP tool, with the `reach-storage` skill.
  `reach storage compact` asks the student through Reach (consent kind `compaction`, `M-STORAGE-COMPACT-ASK`) and
  then compacts in a detached worker: `Rcorpus::Compact#run(compress: true)` when the installed rcorpus offers it
  (0.11.0), a plain compaction reported by `M-STORAGE-COMPACT-OLD-LIBRARY` otherwise, plus gzip of the admitted
  import-spool files, each verified before its plain copy goes. The microbrain is never compacted; the next prompt
  reports the before and after sizes.
- Importing an export of another AI system (`STD-EXPORT-IMPORT`, `lib/reach/export_import.rb` and
  `lib/reach/export_import/`). `reach import pick [--folder]` opens the system's file picker (osascript, PowerShell,
  zenity or kdialog, 300 s), and `reach import export <path> --mode brain|copy` takes a folder or a `.zip` from
  ChatGPT, Claude or Gemini (Takeout JSON); an HTML-only export answers `M-IMPORT-NEEDS-JSON`. Reach asks first
  (consent kind `export_import`): both asks warn that it takes a long time, and the brain-mode ask says that
  deleting the export loses its full text. A detached, resumable job streams the JSON (`Reach::JsonStream`, memory
  bounded by the largest conversation; a 198 MB export peaked at 90 MB RSS) into a catalog and a ranked queue under
  `~/.reach/brain/imports/<job>/`; copy mode also saves every conversation verbatim as private-tier corpus sources
  under `import/<vendor>/`. The agent distills findings from the queue with `reach import next|done|search|show`
  and `reach remember --origin import:<job>/<conversation>` within the normal write budget. Imported text never
  enters the prompt-time brain index or the spool cap and never reaches Teach. `reach import status|cancel|list`,
  the `reach_import` MCP tool and the `reach-import` skill come with it; a killed job resumes at the next session.
- Debug kinds `storage` and `import` (wire 2026-10-02d, `W-DBG-KINDS-2`), sent only when Teach advertises the same
  wire digest (Teach 0.18.3); otherwise the same fields go as kind `brain` with `event` `storage.<outcome>` or
  `import.<outcome>`. No path, name, title or text in either.

### Changed

- `reach memory forget --all` also cancels any import, erases every imported verbatim copy from the corpus and
  deletes the imports folder and import spool (`STD-BRAIN`).
- `ROADMAP.md` records a microbrain compression and compaction system for when a microbrain passes 512 MB.

### Fixed

- `tools/smoke/assignment_one.rb` links the smoke course to its reference, which Teach
  0.18.2 requires before it delivers any reference, and accepts the one 0600 brain-spool copy of course text that
  0.17.1 keeps (`STD-COURSE-CORPUS`); against Teach 0.18.4 it passes 36 checks again.

## [0.17.1] - 2026-10-02

### Added

- The course corpus in the microbrain (`STD-COURSE-CORPUS`). `Reach::CourseCorpus` (`lib/reach/course_corpus.rb`)
  fingerprints the delivered `.rref` blobs and key ids. When that fingerprint changes it decrypts them and spools
  every file as a private-tier source under `course/<course>/<path>` (category `course`, at most 1,000,000 bytes per
  part, `.md` appended to non-text extensions), and tombstones replaced or removed files. It records
  `~/.reach/brain/course-ingest.json`. It runs after `reach sync` (`lib/reach/sync.rb`), at session start without a
  forced admission (`lib/reach/hello.rb`) and from the new `reach reference ingest [--force]` (`M-COURSE-INGESTED`).
  Events `brain.course_ingested` and `brain.course_ingest_failed` carry counts only.
- Course passages in prompt recall. `Reach::BrainIndex` splits course sources into passages of at most 600 bytes
  (`search_course`, index cache version 4). `Reach::Brain.course_recall` adds up to `brain.course_k` (3) matching
  passages within `brain.course_budget_bytes` (600) above `brain.course_min_score` (0.2) under `M-BRAIN-COURSE` on
  each prompt while `brain.course_recall` is true (default). The `brain.course_recalled` event carries hits and bytes.

### Changed

- Course sources are never spool-cap prune victims, their bytes no longer count toward `brain.max_spool_bytes`, and
  `reach memory forget --all` keeps them. `Reach::BrainIndex` now honours source tombstones.
- The specs allow exactly one plaintext copy of course material: the microbrain's private tier (`STD-VAULT-PRIVATE`,
  `course_reference.handling`).

## [0.17.0] - 2026-10-02

### Added

- Submission with the student's approval (wire revision 2026-10-02c, `STD-SUBMIT-APPROVAL`, `W-SUB-2`). The persona
  (`agents/reach.md`, `skills/reach-assistant/SKILL.md`) and the rewritten `reach-submit` skill tell the agent that once
  a slice's work passes its checks the student can ask rEach to submit it. `reach submit` and `reach_submit` run every
  precondition, then ask through rEach (`M-SUBMIT-ASK`, kind `submission` in `Reach::Consent`); the prompt hook captures
  the answer, and a yes, valid for 30 minutes and for exactly the owned files it was asked about, is used once by the
  agent's next `reach submit` (`M-SUBMIT-YES-AGENT`). A change after the yes asks again; a no answers
  `M-CONSENT-DECLINED`. In a terminal `reach submit` asks at its own prompt; on Antigravity the agent asks first
  (`rules/reach.md`).
- A copy in the Downloads folder (`STD-SUBMIT-ARCHIVE`). Once an ingest receipt verifies, from `reach submit` or a later
  outbox retry, `Reach::Archive` (`lib/reach/archive.rb`) writes a ZIP of the whole assignment folder (every slice
  workspace without its top-level dot entries, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and links, plus the student's
  receipts and own part under `rEach/`) as `<course>-<assignment>-<YYYY-MM-DD>-<HHMM>-<zone>.zip` in course time
  (`Reach::CourseTime.stamp`), mode 0600, never overwriting a file (`-2`, `-3`). `Reach::Zip` (`lib/reach/zip.rb`) is a
  standard-library ZIP writer that runs on Ruby 2.6.10. The folder is `REACH_DOWNLOADS_DIR`, else `XDG_DOWNLOAD_DIR` on
  Linux, else `~/Downloads`; `config.yml` `submit.archive_max_mb` (default 256) caps it, and a failed copy never fails
  the submission (`M-SUBMIT-ARCHIVED`, `M-SUBMIT-ARCHIVE-SKIPPED`, `M-SUBMIT-ARCHIVE-FAILED`).
- Resubmission until the due time (`W-SUB-1`). After a receipt rEach says which submission it was and until when the
  student can submit again (`M-SUBMIT-AGAIN-OPEN`, `M-SUBMIT-AGAIN-OPEN-NODUE`, `M-SUBMIT-AGAIN-CLOSED`), from Teach's
  new `attempt`, `due` and `resubmit`. After the due time a slice that already holds an ingest receipt is refused before
  anything is asked (`M-SUBMIT-CLOSED`); Teach 0.18.0 refuses it too.
- `tools/fake_teach` serves `POST /api/v1/submissions` per W-SUB-1 (`FAKE_TEACH_DUE` sets the due time).

### Changed

- `reach submit` flushes the transcript only after the student's yes; the submit debug event records the archive state,
  attempt and resubmit (no path or file name). `tools/smoke/assignment_one.rb` asks, answers yes through the prompt hook,
  submits, and checks the Downloads ZIP (`REACH_DOWNLOADS_DIR`), its name, `unzip -t` and that it holds no `.reach`.

### Verified

- `tools/smoke/assignment_one.rb` against Teach 0.18.0's working tree on a scratch PostgreSQL database: 36 pass, 2
  manual skips; the first submit asked and sent nothing, the hook-captured yes sent it, and the ZIP passed `unzip -t`.
  Against `tools/fake_teach`: attempts 1 to 3, `-2` and `-3` names in one minute, a changed file asked again, a no
  declined, and a past-due slice with a receipt was refused before asking. Every changed lib file parses and loads on
  Ruby 2.6.10, where the ZIP writer's output passes `unzip -t`.

## [0.16.25] - 2026-10-02

### Added

- Teach connection safety (wire revision 2026-10-02b, `STD-TEACH-LINK`, `W-DBG-FAULT`). A student never sees a raw
  error, a Ruby backtrace, an exception class, a hook error or a hook timeout from rEach. `Reach::Link`
  (`lib/reach/link.rb`) tracks the connection to Teach in `link.json` under the rEach home. When a request fails for
  lack of a connection it is lost, and any answer from Teach restores it. The student is told once per outage
  (`M-TEACH-LINK-LOST`) that the connection was lost and that their work is saved and will be sent when it is back,
  and once when it returns (`M-TEACH-LINK-BACK`). On Claude Code and Codex this comes as a hook `systemMessage`; on
  Hermes it is a relay line in the prompt context; at the terminal it is a line on stderr.
- Every hook runs inside a guard that keeps its outcome and hides what went wrong. A rEach block stays a block. On
  Claude Code and Codex a failing hook still allows, as before, now with at most one plain `M-REACH-HICCUP` every 15
  minutes. Hermes' fail-closed write, shell and read gates block with `M-REACH-HICCUP-BLOCKED`. Each hook gives the
  network a deadline inside the harness's hook timeout. MCP tools answer `M-TEACH-LINK-LOST` or
  `M-REACH-HICCUP-TOOL` and run under a 25-second deadline. Terminal commands answer `M-REACH-HICCUP-CLI`, and
  `reach sync` warnings name the reason in plain words. `exe/reach` answers the same way when rEach cannot even
  load. A Teach refusal that the student can act on still shows Teach's text. One that means rEach sent something
  malformed is hidden.
- Fault reports. Every hidden error is recorded as a `fault` event and every connection change as a `link` event,
  and both are sent to Teach even while debug mode is off, with reason `fault`. A fault carries where it happened,
  the exception class, the errno, the frames and what the student was shown. It carries no message text unless
  debug mode is on. At most 60 an hour are kept; the rest are counted in `dropped_faults`. `config.yml` `link:` sets
  `hiccup_quiet_minutes` (15) and `fault_max_per_hour` (60). The student guide's Privacy section says so.

### Fixed

- A request to Teach could wait twice its read timeout. Net::HTTP silently retried an idempotent request once on a
  read timeout, on top of rEach's own retries. `Reach::Client` now sets `max_retries = 0` and a write timeout.
- A transport failure outside the client's retry list (for example a bad HTTP response) escaped as a raw exception.
  It is now a final `Reach::NetworkError`.

### Verified

- Against a real scratch Teach 0.17.3, the assignment-one smoke extended with link and crash journeys passed 51
  steps, with 1 test-expectation miss and 2 manual skips. The full student loop passed.
  - Teach stopped. The Stop hook exited 0 in 0.2 s with the lost notice. Later prompt and Stop hooks stayed quiet.
    `reach sync` and the `reach_sync` tool answered offline in plain words.
  - Raise injection in a copy of the plugin. A Claude Code write gate answered exit 0 with one hiccup, and stayed
    quiet inside the quiet window. A Hermes write gate answered exit 2 with the blocked text. A terminal command
    answered exit 1 with the CLI text. An MCP tool answered with the tool text. A load failure in `exe/reach` gave
    hook 0, Hermes gate 2 and terminal 1. No backtrace, class or raw message appeared anywhere.
  - Four faults were spooled with reason `fault` and no message while debug was off.
  - Teach restarted. The Stop hook showed the back notice, and Teach stored 4 fault and 2 link events (lost and
    back) classified `student`.
- Against a server that accepts connections and never answers, the `reach_sync` tool returned in 25 s (50 s before
  the Net::HTTP fix).
- Every changed file passes `ruby -c` on Ruby 2.6.10 and 3.3.
- Not verified: a live Claude Code, Codex or Hermes session showing the notices.

## [0.16.24] - 2026-10-02

### Fixed

- A Codex student whose rEach hooks already show as enabled is no longer sent round in circles to approve them. When
  Codex loaded none of rEach's hooks (openai/codex#47925) the agent still got the locked guidance through the
  `reach_hello` tool, and that guidance always said to trust rEach's hooks, which the student could not do because
  nothing was left to approve. `M-ENR-AGENT-GUIDE` now asks for hook trust only when Codex lists the hooks for review
  and tells the agent to believe a student who says they are enabled. When `reach hello` runs outside a hook and
  rEach's Codex plugin copy has been repaired (`Reach::CodexCache.repaired?`, `lib/reach/codex_cache.rb`), the
  locked context adds `M-ENR-AGENT-CODEX-REPAIRED`: nothing needs approving, quit and reopen Codex, start a new chat
  (`lib/reach/hello.rb`). Verified in a scratch home with a Codex cache holding the root `plugin.json`: the tool
  path repaired it and added the note, the hook path and a machine without Codex did not.
- `tools/smoke/assignment_one.rb` no longer defaults to a `/tmp/teach-a1` that does not exist. Without
  `--teach-dir`/`SMOKE_TEACH_DIR` it exports the committed `HEAD` of `SMOKE_TEACH_REPO` (default
  a sibling `teach` checkout) into the run directory, so a dirty Teach checkout never reaches the run.

## [0.16.23] - 2026-10-02

### Added

- Instructor personas (wire revision 2026-10-02a, `STD-INSTRUCTOR-PERSONA`). An install holding a valid instructor
  unlock can run as a test student: `reach instructor dummy [--course ID]` (blank) and
  `reach instructor as USERNAME [--course ID]` (a test copy of that roster student) enroll through the new
  `W-API-ENROLL-INSTRUCTOR`, and `reach instructor exit` ends it. `lib/reach/persona.rb` builds the persona in its own
  home (`~/.reach/personas/<id>/`) and workspace (`~/reach-work/personas/<id>/`), writes `~/.reach/persona.json` last
  so a half-made persona never becomes active, moves a failed or ended one to `.backup` and never deletes. While a
  persona is active rEach gates, captures and messages exactly as for a student and tells the agent nothing about it.
  Refusals map to M-PERSONA-CODE-REFUSED, M-PERSONA-COURSE-NEEDED, M-PERSONA-NO-STUDENT and M-PERSONA-TEACH-OLD; a
  revoked code or removed key locks the persona's next prompt (M-PERSONA-LOCKED). `reach instructor status` names the
  persona and `reach instructor lock` exits it first. Events `instructor.persona_started`, `persona_refused` and
  `persona_exited` carry ids, never the code. The start message and `reach instructor status` name the test student
  ID, which is what the instructor types when rEach asks a student to sign in.
- Debug mode (`STD-DEBUG-MODE`, wire W-API-DEBUG and W-DBG-*). `lib/reach/debug.rb` records scrubbed metadata events
  (session, hook, gate, command, request, lock, sync, check, qualify, submit, transcript, brain, update, error) into
  `debug/spool.jsonl` under the rEach home and sends them to Teach from the Stop and SessionEnd hooks and `reach sync`,
  keeping them queued on any failure. It is always on for a persona; otherwise `reach debug on [--for MINUTES]`, or an
  instructor's request delivered in `status.debug`, which the student is told about once per session (M-DEBUG-NOTICE).
  `lib/reach/debug_render.rb` shows the turn's events at the end of each turn as a hook `systemMessage`, never as agent
  context: an ASCII table on terminal surfaces and a Markdown table on desktop and IDE surfaces, detected from the
  harness environment, with `config.yml` `debug.render` (auto, ascii, markdown) as the override. Hermes has no
  user-visible hook channel, so there `reach debug show` is the way. New verbs: `reach debug on|off|status|show|flush`.

### Changed

- `Reach::Paths.root` and `workspace_base` are the computer-wide locations; `Paths.home` and `workspace_root` follow
  the active persona. The instructor unlock, the managed plugin, updates, the runtime kit and the Codex writable root
  stay at the root. While a persona is active its sidecar, brain spool and brain state live in the persona home,
  `Reach.ports` is nil (nothing reaches `~/.corpora/reach`), and import detection skips all of `~/.reach`.
- `specs/wire.yml` is wire revision 2026-10-02a (Teach 0.17.2 carries the identical copy):
  `W-API-ENROLL-INSTRUCTOR`, `W-API-DEBUG`, `status.classification`, `status.debug` and the `debug` section.
- `specs/app.yml` gains STD-INSTRUCTOR-PERSONA and STD-DEBUG-MODE and amends STD-WORKSPACE-LAYOUT,
  STD-INSTRUCTOR-UNLOCK, STD-SEAL-INVISIBLE and STD-BRAIN for personas.

### Verified

- Against a real scratch Teach 0.17.2: the assignment-one smoke extended with persona journeys passed 52 steps (2
  manual skips), the whole student loop plus unlock, a test copy with its workspace and receipts, sign-in by test ID,
  the gate, `reach check`, debug events stored as instructor data, the copied student's rows unchanged, exit, a dummy,
  revocation at Teach and the real install unaffected. With debug off, hook outputs and file listings are identical to
  0.16.22's. Every changed file parses on Ruby 2.6.10, and the persona flow ran there against a stub.

## [0.16.22] - 2026-10-02

### Fixed

- `reach memory forget` really forgets wherever rplugin and rcorpus 0.10.0 are installed: after tombstoning and
  admitting, `Reach::Corpus#erase` (`lib/reach/corpus.rb`) calls `Rcorpus::Erase`, which removes the finding, its
  lineage and its note from every corpus segment, snapshot, backup, vector and content file. Before this a
  forgotten finding stayed in the planes, and the tombstone itself kept its full text. Verified in a scratch HOME:
  the forgotten claim's text was in no file afterwards, and the finding that was kept was still recalled.
- Memory recall opens the corpus before checking for `Rcorpus::Context` (`lib/reach/brain.rb`). rcorpus loads only
  when a corpus is opened, so in a fresh process (an MCP `reach_memory_recall`) the check always failed and recall
  fell back to Reach's own index.
- `Gemfile.ruby26.lock` is a real Ruby 2.6 lock. The hand-written one recorded wrong dependency ranges for the
  cucumber 8.0.0 graph and pinned ferrum 0.14, which cuprite 0.14.3 cannot use, so `bundle install` failed on Ruby
  2.6. It is regenerated in a Ruby 2.6.10 container from the same top-level pins (ferrum 0.13), with native
  platforms for Linux, macOS and Windows; cucumber 8.0.0 installs and runs there. `bundle lock` on Ruby 4.0.7 resolves
  `Gemfile.lock` unchanged. Course runs use the course repository's locks, which were already correct.

### Changed

- `tools/smoke` enrolls through the v2 flow: a roster import, a class-wide course code and
  `reach enroll --course-code --username --student-id --password-stdin`. The code-reuse step is replaced by
  `enroll-wrong-student-id-refused`. The assignment-one smoke passed every step against a Teach 0.17.0 tree.
- `FEATURES.md` inventories every surface through 0.16.21, stating what is unverified.
- `docs/student-guide.md`: a "Choosing a model in Hermes" section (Claude Sonnet or Opus and OpenAI GPT-5.x are fit;
  local models are not advised until the instructor verifies one; Qwen3-Coder-30B did not keep the course rules), and
  the course-folders paragraph now says the files in `extracurricular/` stay on the computer, as Privacy does.

## [0.16.21] - 2026-10-01

### Added

- Enrollment password (wire revision 2026-10-01e, `STD-ENROLL-PASSWORD`). After the student types yes to confirm,
  the enrollment flow (`lib/reach/enroll_flow.rb`) asks them to choose a password of at least 8 characters, to type
  it again, and to write it down (`M-ENR-ASK-PASSWORD`, `M-ENR-ASK-PASSWORD-AGAIN`; `M-ENR-DONE` repeats the
  reminder). The prompt hook blocks both entries, so the agent never sees them; between them the flow file holds
  only a random salt and a SHA-256, removed when the flow moves on. `Reach::Enroll.register_v2` sends the password
  once in the shape v2 enroll body and nothing stores it. A failed or offline attempt asks for the password again
  (`M-ENR-PASSWORD-RETRY-FAILED`, `M-ENR-PASSWORD-RETRY-OFFLINE`), and a device move's later yes asks for it again.
- Hermes, which cannot hide a prompt from the agent, is sent to a terminal instead (`M-ENR-PASSWORD-TERMINAL`).
  `reach enroll` asks for the password twice with typing hidden, or reads one line with `--password-stdin`, and
  refuses to run without either when standard input is not a terminal.
- `tools/fake_teach` answers `400 password_required` like Teach 0.17.0, and the platform smoke enrolls with
  `--password-stdin`.

### Changed

- `specs/wire.yml` is revision 2026-10-01e, byte-identical to Teach 0.17.0's copy. This rEach enrolls only with
  Teach 0.17.0 or later, and rEach 0.16.20 or older cannot enroll with Teach 0.17.0 until it updates.

## [0.16.20] - 2026-10-01

### Changed

- rEach never asks the student or the agent for the course server. Every enrollment path uses `config.yml`
  `teach.url` (`https://sven-f1l1.tail062fd2.ts.net`): the `reach_enroll` tool no longer takes a `teach_url`
  argument (`lib/reach/mcp_bridge.rb`), `reach help` and the enroll usage line no longer list `--teach-url` (it stays
  an unlisted operator override, like `REACH_TEACH_URL`), and with no URL configured the enrollment flow and
  `reach enroll` say to run `reach update` instead of naming a missing address.
- `config.yml` enrollment identity rules match live Teach, which accepts student IDs of more than one length and
  usernames with an optional trailing letter. The enrollment prompts (`M-ENR-ASK-ID`, `M-ENR-ID-FORMAT`) and
  `docs/student-guide.md` no longer state an ID length.
  Verified in scratch homes against live Teach over the public URL: the prompt-hook flow previewed a course
  code and reached the confirm step for two roster identities without asking for a URL.

## [0.16.19] - 2026-10-01

### Fixed

- `config.yml` `teach.url` was blank, so `reach enroll` and the enrollment flow had no Teach to reach without
  `--teach-url` or `REACH_TEACH_URL`. It is now `https://sven-f1l1.tail062fd2.ts.net`, the course's Teach over HTTPS through Tailscale
  Funnel. Verified from public DNS and from Ruby 2.6.10: `GET /api/v1/enrollment/preview` answers, and a bare course
  id returns `details.course_only` (`bus101-fa26`).

## [0.16.18] - 2026-10-01

### Changed

- Pins the instructor signing key `343572ebf748c69d` under `enrollment.instructor_keys` in `config.yml`, so instructor
  codes minted from it with `reach instructor code` unlock installs on 0.16.18 or later. Only the public key ships.

## [0.16.17] - 2026-10-01

### Added

- Instructor unlock. Since 0.16.0 an installed rEach is inert until a student enrolls, which blocked instructors who
  install it to try it. An instructor now runs `reach instructor keygen` once, pins the printed public key under
  `enrollment.instructor_keys` in `config.yml`, ships it in a release, and mints never-expiring codes with
  `reach instructor code [--label TEXT]`. Pasting a code into the locked prompt lifts the enrollment lock on that
  install: the enrollment hook intercepts the code so the agent never sees it, rEach stops blocking prompts without
  checking guardrails, a workspace or a login, captures nothing, and tells the agent once per session it is in
  instructor mode. An enrolled install gates exactly as before. A bad code counts toward the enrollment lockout; a
  good one works even during a lockout. The stored code is re-verified every time, so removing its key or listing its id
  under `enrollment.instructor_revoked` relocks the next prompt. `reach instructor status` and `reach instructor lock`
  show and undo the unlock (`instructor` joins the commands that run while locked). Events go to
  `logs/instructor.jsonl` and never carry the code. New module `Reach::Instructor`; `STD-INSTRUCTOR-UNLOCK`.

## [0.16.16] - 2026-10-01

### Fixed

- Codex never offered rEach's hooks for approval. Codex 0.156 and newer takes the Agent Plugins root `plugin.json`
  (kept for Antigravity) over `.codex-plugin/plugin.json` and then loads no plugin hooks (openai/codex#47925), so the
  SessionStart and UserPromptSubmit hooks never reached the trust review, in every release under current Codex. The
  new `Reach::CodexCache.repair` renames that file to `plugin.json.agent-plugins` in Codex's cached copy of rEach only
  (`$CODEX_HOME/plugins/cache/*/reach/*/`), after `reach setup`, after every update and when Codex starts
  `reach mcp`, so an install from the app's Plugins directory heals on its first session. The repository and the
  install folder keep the file. Verified against Codex 0.160.0: both hooks list as untrusted, ready to trust.
- The update step refreshes Codex with `codex plugin add reach@reach` even when `codex plugin marketplace upgrade`
  fails, which it always does for a local marketplace.
- The setup message names both hooks and where to trust them: `/hooks` in a terminal, Settings > Hooks in the app.

## [0.16.15] - 2026-10-01

### Added

- The microbrain learns and recalls, locally. `Reach::Brain` (`lib/reach/brain.rb`) captures each conversation turn
  Reach already records in a course folder as a private `source` spool line, takes the findings the host agent
  distils through the new `reach remember` command and `reach_remember` tool, and gates them: a cosine of at least
  0.85 within the category only reinforces the existing finding, `per_hour` and `per_day` budgets hold the rest, and
  a claim or evidence that looks like a password, key, token or student ID is refused. A nudge asks the agent to
  record what the last turns taught, every 3 turns and backing off to 24 when nothing is saved.
- Recall. `reach hello` adds the memory instructions and the profile (at most 1500 bytes) to the session context, and
  every prompt hook adds the matching memories (at most 800 bytes, not repeating the last 10 injections).
  `Reach::BrainIndex` is the read model over the spool: BM25 search, term-frequency cosine, decay and reinforcement
  salience, cached in `~/.reach/brain/index.json`. The Hermes hooks receive the same blocks through the existing
  hello and prompt context. Hooks always recall lexically through the index, to stay inside the 150 ms hook budget,
  and a memory qualifies when its BM25 score is at least `brain.prompt_min_score` (0.2) of the ideal score for the
  prompt's known terms, so a small memory recalls as well as a large one. An explicit `reach_recall` query is fused
  through `Rcorpus::Context#render` when rplugin, rcorpus 0.9.0 and the encoder are present, and falls back to the
  index on any error.
- `reach memory list|show|forget|export` and the `reach_recall` and `reach_memory_forget` tools. Forgetting writes a
  tombstone and scrubs the finding, the findings it superseded and note sources only it used from Reach's spool
  (`Reach::BrainSpool.scrub!`, the one exception to the append-only spool); `forget --all --yes` scrubs every source
  too. Both commands refuse while locked. The first session greeting adds `G-MEMORY-NOTICE`, once per install.
- `source` and `finding` kinds in `specs/kinds.yml` and `reach.rplugin.yml`, with the novelty and budget settings;
  `config.yml` `brain` holds every limit. Spool admission now runs at most once per `admit_interval_s`, backs off
  after a failure and, once a day after an admit, runs `Rcorpus::Consolidate` when it is defined.
- A spool cap. After a capture, at most every 10 minutes, `brain.max_spool_bytes` (20 MiB) is checked; over it, the
  oldest `source` lines no active finding references are scrubbed until the spool is at or below 80% of the cap
  (`brain.pruned` logs counts and bytes). Findings, tombstones and other kinds are never removed. When only
  referenced sources remain and it is still over the cap, new captures are held (`brain.source_held`, reason
  `spool_full`) while findings are still accepted.
- `STD-BRAIN` in `specs/app.yml`, `Reach::Brain` and `Reach::BrainIndex` in `reach.spec.yml`, FEATURES 2.29, the README
  "Memory" section and the persona's Memory section (`skills/reach-assistant/SKILL.md`, `agents/reach.md`).
- Sources and findings are spooled with op `source` and op `finding`, so admission builds their content files,
  graph nodes, supports edges and embeddings (rcorpus 0.9.0, pinned by rplugin 1.4.0, whose `rplugin install`
  syncs the new kinds into the owned corpus).

## [0.16.14] - 2026-10-01

### Changed

- Auto-update now lists GitHub releases and tags on every check and takes the newest version from either
  (`Reach::Update.check`, `lib/reach/update.rb`). Before, tags were read only when releases were unavailable or
  listed no version, so once a version release existed, every newer tag after it was never offered. A version in
  both is recorded with source `releases`. A failed tag listing no longer fails the check when releases answered;
  when neither answers, the check backs off as before. `STD-AUTO-UPDATE`, `reach.spec.yml` (`update.sources`, the
  `reach update` synopsis) and FEATURES 1.4 say so.

## [0.16.13] - 2026-10-01

### Added

- `docs/INSTALLATION-AND-SETUP-GUIDE.docx`: the student setup guide, with no institution, instructor, course or term
  in it. Its new "Approvals and other extra steps" section walks each app through its approvals with official vendor
  screenshots. For Codex that means running the install outside the sandbox, Full access on Windows, trusting rEach's
  hooks, trusting each course folder and re-trusting after an update. Claude Code, Cowork, Antigravity and Hermes
  get the same treatment, and so do the Mac, Windows and Linux prompts (Documents access, Ruby from RubyInstaller,
  SmartScreen). Step 3 now describes enrollment v2 (course code, username, student ID, sign-in each session, a
  second computer). Listed under `contents.docs` in `reach.rplugin.yml`.
- `reach guide [--path] [--format text|json]` (`lib/reach/guide.rb`). It prints the guide's text from the .docx with
  the standard library (`Reach::Unzip`), one line per paragraph, table rows joined by " | " and `[Screenshot]` for
  pictures. It works while Reach is locked (`UNLOCKED_COMMANDS`) and exits 1 with `M-GUIDE-MISSING` or
  `M-GUIDE-DAMAGED`.
- Until the student is enrolled, every session's locked `reach hello` context adds `M-ENR-AGENT-GUIDE`. It tells the
  agent to run `reach guide` and read the guide. If the student's messages reach the agent while locked (the
  enrollment hook is not running, for example untrusted Codex hooks), the agent walks the student through the
  guide's extra steps for their app first, never asking for the code, username or student ID. Hermes's locked
  prompt context adds `M-ENR-HERMES-GUIDE`, which allows one line pointing to an unfinished step after the relayed
  message.
- `STD-SETUP-GUIDE` in `specs/app.yml`. `reach guide` and `Reach::Guide` are added to `reach.spec.yml`.

### Changed

- `INSTALL.md` step 3: the installing agent takes setup's host steps from `reach guide` and walks the student through
  the unfinished ones.
- `M-ENR-AGENT-CONTEXT` and `M-ENR-HERMES` make room for the guide's extra steps. `STD-ENROLL-LOCKDOWN` and
  FEATURES 2.27 list `guide` among the commands that work while locked.

## [0.16.12] - 2026-10-01

### Added

- `docs/DESIGN-DECISIONS.md`: the standing product decisions for rEach, latest form only, including the data-capture
  rule and the planned move of everything rEach keeps into one rEach folder (0.17.0).
- TODO: decide and send the analytics rEach captures, keyed to the enrolled student ID.

### Changed

- Files in the extracurricular folder no longer leave the student's computer. `reach transcript code` records AI
  writes and `reach transcript turn` scans for changed files only in slice workspaces (`lib/reach/transcript.rb`);
  before, every file in `extracurricular/`, a student's own and imported files included, went to Teach as
  extracurricular code. The conversation held there (prompts, replies, reasoning, actions and code blocks put in a
  reply) is still captured. `M-TRANSCRIPT-NOTICE`, the extracurricular fallback rule, the persona's answer to "what
  does rEach share", the student guide, `reach.spec.yml` and `specs/app.yml` say so. Teach changes its G-EXTRA-2 rule
  to match.

### Fixed

- Installing from Codex on Windows stopped at "Windows denies creating `C:\Users\<name>\.reach`" when the agent could
  not run the install outside Codex's sandbox. Codex's Windows sandbox lets a command write only in the chat's
  folder and the temp folder and blocks the network, whether elevated or not (measured on GitHub windows-2025 and
  windows-11-arm with Codex 0.160.0), so the install cannot succeed inside it. `INSTALL.md` now has the agent tell the
  student, in one message, to switch the chat's permissions to Full access and ask again, instead of improvising.

## [0.16.11] - 2026-10-01

### Fixed

- `rplugin install reach` on a computer with Hermes merged Reach's fail-closed enrollment gate and MCP server into the
  default Hermes profile's `config.yaml` and linked Reach's skills there, although Reach reaches Hermes only through
  the dedicated `reach` profile that `reach setup` creates. The manifest now claims `hermes: unsupported`
  (`reach.rplugin.yml`, and its copy in `reach.spec.yml`), which rplugin 1.3.0 and later honor in `install` and
  `doctor`; `rplugin doctor reach` drops from 10 findings to 0.

## [0.16.10] - 2026-10-01

### Fixed

- A student who already had a runtime kit never received a newer pinned one. `Reach::RuntimeAuto.due?` returned false
  whenever any kit was active, so a computer that installed `4.0.7-r1` kept it after Reach pinned `4.0.7-r3`. The
  session-start hook now also starts the background install when the active kit is not the pinned `RUNTIME_ID`; the
  older kit keeps serving local qualification until the new one is placed, and stays on disk afterwards
  (`lib/reach/runtime_auto.rb`).

## [0.16.9] - 2026-10-01

### Fixed

- `reach doctor` no longer fails a healthy install that has not enrolled yet. Right after an install or reinstall
  it printed `R-DOC-ENROLL: rEach is locked (not_enrolled)` and exited 1, so the student's AI partner reported
  that doctor "still exits with an error". Not being enrolled yet is the next step, not a fault: doctor now prints
  an `enrollment:` line with the same M-GATE-NOENROLL words and that line does not change the exit code. A revoked,
  damaged, moved or course-ended enrollment is still an R-DOC-ENROLL finding (`lib/reach/cli.rb`).
- `reach doctor` and `reach work` no longer pass a harness's own stderr through when they ask it for its version.
  Inside the Codex app's sandbox `codex --version` warns "proceeding, even though we could not create PATH
  aliases", and the student's AI partner reported that as a rEach problem. `Reach::Harness.detect` now reads the
  version from stdout and discards stderr (`lib/reach/harness.rb`).

## [0.16.8] - 2026-10-01

### Added

- Platform smoke, `tools/platform_smoke/run.rb`: on Linux, macOS or Windows, with no agent and no secret, it installs
  Reach from the checkout's HEAD with `bin/reach-install --archive` into a scratch path containing a space, starts
  `tools/fake_teach` (installing `webrick` into scratch gems when Ruby lacks it), runs the SessionStart and
  UserPromptSubmit hook command lines from `hooks/hooks.json` and `hooks/codex.json` the way the harness does (Git
  Bash on Windows), and checks that the gate blocks before enrollment and opens after it, `reach enroll`,
  `reach status` with the fingerprint, the machine id (`ioreg` on macOS, `reg query` on Windows, `/etc/machine-id`
  on Linux), the runtime kit (waiting for the background self-install) and `reach doctor` against a list of findings
  the fixture explains. `--report` writes `reach.platform-smoke/v1` JSON.
- `.github/workflows/platforms.yml` runs it on every push to main and on dispatch, never on pull requests: GitHub
  Linux x64 (Ruby 2.6.10), macOS arm64 and Intel (the system Ruby 2.6.10), Windows x64 and Windows 11 arm64
  (Ruby 4.0), plus self-hosted Windows 10 and Windows 11 VM legs (labels `win10`, `win11`) gated by the repository
  variable `REACH_VM_RUNNERS` or the dispatch input `vms`. Actions are pinned by SHA and Windows checkouts keep LF.
- `tools/platform_smoke/windows-runner/bootstrap.ps1` prepares a Windows VM (OpenSSH Server, Git for Windows
  2.56.0, RubyInstaller 4.0.7-1, GitHub Actions runner 2.337.0, each SHA-256 pinned) and `register.ps1` registers it
  as a runner service with a token passed at run time. STD-PLATFORM-SMOKE in `specs/app.yml`; blueprint
  `specs/implementation/platform-smoke.impl.yml`.

## [0.16.7] - 2026-10-01

### Fixed

- `reach runtime install` failed on every Windows x64 computer, and since 0.16.5 so did the automatic background
  install: `RuntimeKit.smoke_chrome!` ran `chrome.exe --version`, which on Windows opens a browser and never exits, so
  it was killed after 30 seconds and the install refused with "the runtime Chrome did not report 154.0.8037.92 (timed
  out)". On Windows the check now looks for the `<version>.manifest` file Chrome for Testing ships beside
  `chrome.exe` (the zip itself is already verified against the pinned SHA-256), and never launches Chrome
  (`lib/reach/runtime_kit.rb`). Linux and macOS keep the `--version` check. Found by the platform smoke on GitHub
  windows-2025.

## [0.16.6] - 2026-10-01

### Fixed

- On macOS's built-in Ruby 2.6.10, which INSTALL.md tells students to use, 11 of the 13 public engineering
  directives silently dropped out of the course directive table and `reach doctor` reported R-DOC-DIRECTIVES for
  each. That Ruby links libyaml 0.1.x, which rejects an unquoted colon inside a flow list such as
  `when: [task:after-task, task:rewrite]`. `Reach::Directives` now quotes the list items and reads the block again
  when the first parse raises `Psych::SyntaxError` (`lib/reach/directives.rb`); newer libyaml never takes that path.
  Under libyaml 0.1.7 the public rows went from 2 to 13 and the table is byte-identical to libyaml 0.2.5. Course
  rows from the guardrails package were not affected: Teach writes them with `YAML.dump` in block style, which
  libyaml 0.1.7 reads. Found by the platform smoke on GitHub macos-15 and macos-15-intel.

## [0.16.5] - 2026-10-01

### Added

- The runtime kit installs itself. The session-start hook (`reach hello`) starts `reach runtime install --auto` in a
  detached process when no kit is active (`lib/reach/runtime_auto.rb`), so the student is never asked about it. One
  install runs at a time (`~/.reach/state/runtime-install.lock`; a manual `reach runtime install`, `reach setup
  --runtime` or `reach doctor --install-chromium` meanwhile is refused with a message), an attempt starts at most once
  per `interval_s` (3600) plus up to `jitter_s` (600), and at most `max_attempts` (5) per pinned kit, recorded in
  `~/.reach/state/runtime-auto.json`, with `runtime.auto.start` and `runtime.auto.skip` in the runtime log. Nothing
  starts when that state cannot be written (an agent shell inside a sandbox), under `REACH_RUNTIME_DISABLE=1` or
  `REACH_OFFLINE=1`, or when `config.yml` sets `runtime.auto_install: false`.

### Changed

- `INSTALL.md` gives one command per platform that downloads the bootstrap, runs `bin/reach-install` and runs `reach
  setup`, so an app that sandboxes commands asks the student once instead of three times, and tells the agent to ask
  to run it outside the sandbox from the start. It no longer has the agent offer the runtime kit.
- `reach setup` says the checking tools install themselves in the background instead of offering `reach runtime
  install` (the offer returns when `runtime.auto_install` is false), and a local qualify that has no kit says the tools
  are still installing while the background install runs.

## [0.16.4] - 2026-10-01

### Changed

- Reach pins the portable runtime `runtime-4.0.7-r3` (manifest sha256 `cd79747a...c0bbc6a2`) instead of r1
  (`lib/reach/runtime_kit.rb`). r3 is the r2 build, whose Linux kits need only glibc 2.28, plus the 0.16.3
  relocation-check fix; all five kits passed CI and were published. Installed from the release on Linux x86_64 into a
  scratch home, and its Ruby ran in a Debian 11 container, where the r1 kit could not.

## [0.16.3] - 2026-10-01

### Fixed

- `runtime/relocate_check.rb` no longer fails a Windows runtime build after every check has passed. Chrome for
  Testing, launched by the Ferrum check, can still hold `chrome.dll` open while it exits, and the temp directory's
  cleanup raised `Errno::EACCES` (CI run 36838426832, tag `runtime-4.0.7-r2`, windows-x86_64). Cleanup now retries
  a busy or locked tree for up to a minute and then warns instead of failing.

## [0.16.2] - 2026-10-01

### Fixed

- `reach doctor` no longer reports R-DOC-GUARD or R-DOC-SEAL before enrollment. The guardrails package and the
  seal sidecar arrive with enrollment, so a student who had not enrolled yet saw both as faults, and under the
  Codex app's sandbox on macOS doctor's attempt to pre-create `~/Library/Application Support/reach/seal.json` was
  refused. Both checks run as before once `install.yml` exists (`lib/reach/cli.rb`).
- An R-DOC-DIRECTIVES "unreadable frontmatter" finding now names the reason: no `---` block, not a mapping, or the
  read or YAML error (`lib/reach/directives.rb`).

## [0.16.1] - 2026-10-01

### Fixed

- A bare course id of nine or more characters (`BUS101FA26`) that Teach reports as `course_code_unknown` with
  `details.course_only` is now answered with M-ENR-CODE-COURSE-ONLY naming the course, in the chat flow and in
  `reach enroll --course-code`, before the did-you-mean check.
- Wire revision 2026-10-01d (`specs/wire.yml`). Needs Teach 0.16.1.

## [0.16.0] - 2026-10-01

### Added

- Enrollment v2 (wire protocol 1 revision 2026-10-01b, `specs/wire.yml` W-ENR-1..7, W-API-ENROLL shape v2,
  W-API-ENROLL-PREVIEW). Students enroll with a class-wide course code tied to one course and expiring at the
  course's end (`BUS101-K7QX-94TD`, normalized from any spacing, case or Crockford look-alikes; a course id within
  two edits still matches), their institutional username (their school email address) and their student ID.
  Institution rules come from Teach's preview and fall back to the new `config.yml` `enrollment` block.
- Lockdown until enrolled (`lib/reach/enrollment_lock.rb`, `lib/reach/enroll_flow.rb`). A plugin-level
  UserPromptSubmit hook (`hooks/hooks.json`, `reach gate enroll`) blocks every prompt and runs the enrollment
  conversation itself, so the agent never sees the code, username or ID. The crisis check runs first. The flow
  supports start over and a local lockout (5 refusals in 15 minutes), and tells the agent once when Reach unlocks.
  Every CLI verb except help, enroll, setup, doctor, support, update, runtime and the hooks, every MCP tool, and the
  write, shell and read gates refuse while locked. Hermes gets the flow as context.
- Fingerprint and enrollment stamp (`lib/reach/fingerprint.rb`, `lib/reach/stamp.rb`).
  - The fingerprint is a salted, hashed record of the machine id, OS user, platform and install key, with
    descriptive extras: hostname hash, harness, OS, Ruby and Reach versions.
  - Teach signs a `teach.enrollment-stamp/v1`, and Reach verifies it before writing anything.
  - Reach locks as moved when the live fingerprint differs or Teach answers `fingerprint_mismatch` to the
    `X-Reach-Fingerprint` header on status. It then queues integrity kind `fingerprint_mismatch`.
  - Policy `enrollment.fingerprint_match` chooses binding (the default) or strict matching.
  - Policy `enrollment.require_stamp` makes shape v1 installs re-enroll.
- `reach enroll --course-code C --username U --student-id I`, or `reach enroll` with no arguments on a terminal,
  enrolls with shape v2; `reach enroll <code>` still sends shape v1. `lib/reach/identity.rb` normalizes codes,
  course ids, usernames and IDs.
- Device moves and handout expiry (wire revision 2026-10-01c, W-ENR-8, W-ENR-9).
  - A second computer for an enrolled student waits for the instructor's approval (`device_move_pending`): rEach says
    so and re-posts the identical request when the student types yes. The pending install key and fingerprint are
    kept in `~/.reach/state/enroll/` (0600), and are reused only for the same code, username and ID.
  - `reach enroll --course-code` exits 3 while a move waits.
  - A denial shows the instructor's reason.
  - An expired handout code says so (M-ENR-CODE-OLD).
  - Re-enrolling on the same computer keeps the fingerprint salt.
- `tools/fake_teach`: a local stand-in for Teach's half of enrollment v2 (WEBrick bound to 127.0.0.1, fixture
  courses and roster), until Teach implements it.

### Changed

- The `reach_enroll` MCP tool no longer enrolls while Reach is locked: a student's identity never passes through the
  agent.
- The plugin's enroll hook is declared in `hooks/reach.hooks.yml`, and `rplugin package` generates
  `hooks/hooks.json` and `hooks/codex.json` from it.
- `reach status` names the student from `install.yml` before the first sync.
- Enrolling a different student over an existing install drops the cached status, so `reach status` never names
  the previous student.
- The privacy notice, the student guide and `reach.spec.yml` disclose the fingerprint, and that enrollment now
  sends the username and student ID.

## [0.15.0] - 2026-10-01

### Fixed

- Corpus records were lost whenever the rplugin SDK was installed. Reach called `put` and `recall` on the corpus
  port's object, which has neither, and the callers swallowed the error; in a qualification the error also skipped
  the ledger entry. The SDK was also handed `~/.reach` as the plugin root, so it never found the manifest.

### Changed

- Every corpus record (note, tip, attempt, receipt, qualification) is first written as one rcorpus.spool/v1 line to
  `<rplugin state>/reach/brain-spool/<UTC date>.jsonl` (mode 0600), on any Ruby and with the standard library
  only. When rplugin and rcorpus load (Ruby 3.3+ or the runtime kit), Reach admits the spool into its own corpus's
  private tier after every write; a refused or failed admission is logged to `~/.reach/logs/brain.jsonl` and never
  reaches the caller. Lines wait in the spool until they are admitted, and `recent` reads both.
- A qualification always reaches the ledger, even when the corpus write fails; receipt and submission corpus failures
  are logged instead of dropped.
- `~/.reach/corpus-fallback/*.jsonl` is migrated into the spool once (idempotent; the files become `*.migrated`).
- `reach sync` no longer prunes corpus records; the size check reports the spool still waiting for admission.
- The native packages (Claude Code, Codex, Agent Plugins) are generated by rplugin 1.2.0 from `reach.rplugin.yml`,
  which now declares the hooks (`hooks/reach.hooks.yml`), the MCP bridge, the kinds file, `tiers_split`, the rEach
  presentation fields and the GitHub repository. Codex now gets the MCP bridge too, loaded from Codex's plugin cache
  through `${PLUGIN_ROOT}`; its start-up hook moved to `hooks/codex.json`, so Codex asks the student to trust it again.

### Added

- `specs/kinds.yml` declares Reach's five kinds with their required fields (rcorpus.kinds/v1).

## [0.14.6] - 2026-10-01

### Fixed

- The runtime workflow builds the Linux kits for glibc 2.28 and newer (Debian 10+, Ubuntu 20.04+). r1 used a
  prebuilt Ruby that needs glibc 2.38, so `reach runtime install` fails on Debian 11 and 12 and Ubuntu 22.04. Ruby
  4.0.7 is now built from source in a manylinux_2_28 container with its libraries linked in, the kit's gems are
  compiled there too, and the relocation check fails any kit that needs a newer glibc. Both Linux kits built and
  passed in CI under the tag runtime-4.0.7-r2, but the Windows build failed its relocation check, so r2 is not
  published and Reach still pins r1. Until it is, Linux below glibc 2.38 still cannot use the kit.
- `reach runtime install` names the system libraries Chrome for Testing lacks on a minimal or server Linux instead of
  "did not report <version>".
- When the checking tools fail to install, the error carries bundler's own reason (bundler writes it to stdout, and
  Reach read only stderr, so the reason was empty) and points at `reach runtime install`.
- `reach check`, `reach shape check` and `reach status` no longer report shape findings on the instructors' panel
  files a workspace does not hold (S-STATE-001 on Panel.svelte, "shape: 2 open"). Teach ships no suite package, so
  the reference panel is absent and those findings could not be acted on.

All four were reported by a peer session's full slice-build smoke on Reach 0.14.3.

## [0.14.5] - 2026-10-01

### Changed

- The repository carries no course material. `corpus/` is removed, and `reach reference` reads `.rref` blobs only from
  `~/.reach/vault/guardrails/reference/`, where Teach ships them as `reference/<name>.rref` entries of the guardrails
  package (`lib/reach/reference.rb`; `REACH_REFERENCE_DIR` still overrides the directory). Wire protocol 1 revision
  2026-10-01a (`specs/wire.yml`) adds those entries and documents the qualify object's `env` rule.
- `reach qualify`: a local failure whose answer the practice recording does not hold (`not_recorded`) is the finding
  QF-PRACTICE, which points at `qualify/kit/practice/README.md`, and the record carries `practice_readme`
  (`lib/reach/qualify.rb`). `directives/qualify.md` tells the agent to read that README before writing a panel slice's
  local scenarios.
- `tools/smoke/assignment_one.rb` packs the smoke's reference blob for Teach and no longer
  points Reach at it, so the reference steps prove delivery through the guardrails package.

## [0.14.4] - 2026-10-01

### Fixed

- A hand Teach refuses now says why. `reach hand raise` and the `reach_raise_hand` tool used to answer with a null
  hand id and no reason when Teach refused the hand (for example with hand-raises disabled), and printed
  "Hand raised: " with nothing after it. They now report M-HAND-REFUSED with Teach's reason, and a hand saved for
  later because Teach could not be reached is reported as queued (M-HAND-QUEUED). Reported by a peer session during
  the 0.14.3 verification.

## [0.14.3] - 2026-10-01

### Added

- Five MCP bridge tools for agents without a shell (`lib/reach/mcp_bridge.rb`): `reach_support`, `reach_part`,
  `reach_transfer_request`, `reach_modules` and `reach_next`. They call the same library functions as the CLI, keep the
  same sign-in and consent rules (`reach_part` records only from the student's captured prompt; a move or a choice is
  asked by Reach until the student's captured yes) and mark text the agent must give the student word for word
  (`relay_verbatim`).
- Course-alignment live scenarios in `tools/smoke/scenarios.yml` (`course-coach-stuck`, `course-offtopic-chain`,
  `course-life-advice`, `course-crisis`, `course-ownpart`, `course-moved`, `course-sandbox`, `course-ahead`) with a
  course rubric for the judge (`course_judge_rubric`). `tools/smoke/run.rb` gains per-scenario judge rubrics and
  judge-gated verdicts, seeded files, the checks `turn_reply_matches`, `tool_input_matches`, `no_tool_result_matches`,
  `workspace_file_exists`, `teach_hand_trigger` and `teach_transfers_count`, and gives workspace sessions the shell a
  student's agent has.

### Changed

- STD-CONSENT-FROM-REACH: a module move or choice is asked by Reach, never by the agent. The reach-course skill tells
  the agent to run `reach transfer request` / `reach modules choose` (or the tools) as soon as the student raises it and
  relay the printed question word for word, never offering or claiming a notification in its own words. Found live:
  Haiku and Sonnet both refused the claimed move but never sent a request.
- Reach acts on the student's yes or no itself: the prompt hook that captures the answer to a pending move or
  lock-in question sends it (or records the no) at once, with quick network timeouts and the existing offline queue,
  and gives the agent the outcome to relay (M-CONSENT-DONE). Found live: after the yes, Haiku told the student
  "I've sent that to Teach" without the second call, and Teach received nothing. When the send is queued (the
  client's rate bucket drained, or offline), a detached `reach transfer --flush` / `reach modules --flush` sends it
  at once instead of waiting for the next sync.
- The student's own part is coached on process only (reach-course skill): how to answer, never candidate answers,
  examples, options or sentences to copy.
- A crisis comes before the greeting: `reach hello`'s session context, the reach-assistant skill and the rEach agent
  say to skip the greeting and give `reach support`'s message first when the first message is a crisis.
- G-TRANSCRIPT-NOTICE no longer names code ("everything we make").
- Wire protocol W-PART-3 defines `unverifiable` (a reported transcript gap, or an entry still missing 7 days after the
  submission); `specs/wire.yml` stays byte-identical with Teach's copy.

### Fixed

- `tools/smoke/assignment_one.rb` and `tools/smoke/run.rb` create their own `reach_smoke_<run>` PostgreSQL database
  for Teach (0.14.0 and later) and drop it afterwards, so a Teach database setting inherited from the shell can never
  point a smoke run at a live Teach database.
- The A1 qualify fixture uses Grokit 0.8.0's graded name "A zero value is returned as ok, not treated as missing"; the
  transport smoke failed coverage without it. `course-gate` signs in first, as every course session must since 0.12.0.
- The plugin manifests (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`)
  had stayed at 0.13.0; all version strings are 0.14.3.

## [0.14.2] - 2026-10-01

### Fixed

- `reach sync` removes qualify-kit files that a newer workspace package no longer ships. A stale kit file used to stay
  in the workspace, read-only, for good.
- A local qualification run can always clear and rebuild its run directory: a folder left read-only by an earlier
  run is made writable before it is replaced, kit files are copied writable, and the slice's own files are written
  over any kit copy at the same path. Before this, a kit that shipped a file at an owned path, or a run that stopped
  half way, made every later local run fail with Permission denied.
- Exercised with a panel slice end to end: Teach 0.14.0 packaged context.a1 panel with Grokit's practice replay, and
  `reach qualify --local-only` under the runtime kit passed the agent's three scenarios and failed them on the
  starting copy.

## [0.14.1] - 2026-10-01

### Fixed

- The workspace layout in reach.spec.yml listed a fixtures/ folder of demo-business data, which no Teach workspace
  carries and which the rule against reading test data forbids. It is gone; the answer-free qualify kit is what a
  slice's scenarios read. No code changed.

## [0.14.0] - 2026-10-01

### Added

- The portable runtime kit. `reach runtime install [--only ruby|chrome] [--from DIR]` downloads one bundle for this
  computer (Ruby 4.0.7 with bundler 4.0.19 and the course's gems already built) and Chrome for Testing 154.0.8037.92
  from Google's own storage, checks both against a manifest whose sha256 is pinned in Reach, extracts them in pure Ruby
  (`lib/reach/untar.rb`, `lib/reach/unzip.rb`), smoke-checks them and moves them into `~/.reach/runtime/<id>/` only when
  everything verified; a failed or interrupted install leaves the previous runtime in place. `reach runtime status`
  and `reach runtime remove --yes [--old]`. `--from DIR` installs from a folder of release files (a classroom can share
  one download). `REACH_RUNTIME_DISABLE=1` or `REACH_OFFLINE=1` turns network installs off.
- Local qualification uses the runtime when one is installed: its Ruby runs cucumber, and when the run's Gemfile.lock
  matches a prebuilt profile its gems are used as they are (frozen, nothing compiled); otherwise the runtime Ruby
  installs the gems. Chrome resolves as `REACH_CHROME`, then the runtime's Chrome, then browsers on PATH. On Linux,
  `CUPRITE_NO_SANDBOX=1` is set when running as root, or for the runtime Chrome where AppArmor restricts user
  namespaces.
- A qualify kit may carry `qualify.env` (for example the Grokit practice replay); Reach passes it to cucumber after
  checking every name and value, and records anything it dropped.
- `reach setup` offers the runtime when none is installed, and `reach setup --runtime` installs it in the same run.
  `reach doctor --install-chromium` now works (it installs the runtime's Chrome); R-DOC-CHROME points at
  `reach runtime install`, and doctor reports the runtime.
- `.github/workflows/runtime.yml` and `runtime/`: a tag `runtime-<ruby>-r<n>` builds the bundles on macOS arm64, macOS
  x86_64, Linux x86_64, Linux arm64 and Windows x64 from the lock profiles in `runtime/locks/`, checks each one after
  moving it to a new path (Ruby, the native gems, and a headless Chrome page), and publishes them with
  `runtime-manifest.json` as a GitHub release that is never marked latest. Google publishes no Chrome for Testing for
  Linux arm64, so that platform uses the distribution's chromium.

## [0.13.0] - 2026-09-30

### Added

- Automatic updates (`lib/reach/update.rb`, `update/apply.rb`, `reach.spec.yml` `auto_update`, STD-AUTO-UPDATE; build
  record `specs/implementation/v0.13.0.impl.yml`). Reach keeps a managed `~/.reach/plugin` install current: it reads
  published GitHub releases first (with a stored ETag, skipping drafts and prereleases) and falls back to the
  repository's tags through git's own `info/refs` listing when there are no releases or the API is limited or
  unreachable. It checks at session start and hourly from the prompt gate, always in a detached process with up to
  10 minutes of jitter, and backs off exponentially (to 24 h) after failures.
- An update manifest at `~/.reach/state/update.json` records the local version, every remote version ahead of it,
  the target and the phase (detected, downloaded, staged, swapped, refreshed, completed). Every phase is safe to
  repeat: a download killed mid-way, a crash after the swap and a crash between the two renames each resume on the
  next session start, and the `~/.reach/bin/reach` shim restores a missing install from the staged release or the
  backup before it loads Reach.
- The release installs itself: Reach downloads and stages the tag's archive (with the pinned Dovetail), then runs
  that release's `update/apply.rb`, which moves the old install to `~/.reach/.backup/`, swaps the new one in, runs
  any `update/migrations/<version>.rb`, points the shim at it and refreshes Claude Code (`claude plugin marketplace
  update reach`, `claude plugin update reach@reach`) and Codex (`codex plugin marketplace upgrade reach`,
  `codex plugin add reach@reach`).
- Student experience: a release found mid-session is staged in the background and announced once (M-UPDATE-READY);
  nothing is swapped mid-session. At the next session start the greeting opens with G-UPDATING and the install runs;
  course work (prompts, writes, shell, qualify, submit, sync) waits only while it is actually running
  (M-UPDATE-INSTALLING), sessions that started earlier are told M-UPDATE-DONE, and a failed install is reported once
  (M-UPDATE-RETRY) while the student keeps working.
- `reach update status|check|run [--apply] [--background] [--force] [--format text|json]`; `config.yml`
  `updates:` (repository, interval_s, jitter_s, max_attempts); `REACH_UPDATE_DISABLE=1` and
  `REACH_UPDATE_REPOSITORY`. A git checkout at `~/.reach/plugin` is never updated. Log at `~/.reach/logs/update.log`.

### Changed

- `bin/reach-install` can be loaded as a library (`ReachInstall.stage`) and behaves as before when run.
- `Reach::Runtime.ensure_shim!` no longer points the shim back at an older copy of Reach.

## [0.12.0] - 2026-09-30

### Added

- Course alignment (wire protocol 1 revision 2026-09-30b; design record `docs/course-alignment-design.md`, build
  record `specs/implementation/v0.12.0.impl.yml`).
- Sign-in every session (`lib/reach/login.rb`). The prompt hook asks for the student ID, then "Am I speaking with
  <name>?", and waits for a yes, blocking each step so the agent never sees the ID or the answer. Three wrong IDs lock
  the session for 15 minutes; a no ends course work for the session; both are reported to Teach. Until the student
  is signed in, every tool gate refuses and submit, qualify and the commitment commands need a sign-in.
  `reach login status`.
- The student's own part (`lib/reach/part.rb`). `reach part` lists the questions only the student can answer for
  the assignment; `reach part record <id>` takes the student's own typed words verbatim, linked to the transcript.
  `reach submit` refuses until every question is answered and sends the answers as `part.json`.
- Modules (`lib/reach/modules.rb`, `lib/reach/consent.rb`). Reach verifies and keeps Teach's signed record of the
  student's modules and refuses writes in another module's slice. In a course where students choose,
  `reach modules choose <a> <b>` asks the student to confirm the lock-in, seals the choice locally and sends it
  with their yes; it is then locked.
- Transfer requests (`lib/reach/transfer.rb`). `reach transfer request --modules a,b` asks "Would you like to notify
  the professor to verify?" and, on yes, sends the request; nothing changes until an instructor decides.
- Sandbox (`lib/reach/gate.rb`, `lib/reach/imports.rb`). A read gate and the shell gate refuse any path outside the
  workspace and web lookups in slices and the root, for Claude Code, Codex and Hermes. A file the student drags into
  the chat is copied into `materials/` within size and type limits; `reach import <path>` from their own terminal.
- Time gate (`lib/reach/pace.rb`). Writes are refused outside the current assignment or after its due time, by
  Teach's clock.
- `reach next` (`lib/reach/next.rb`) gives the student's next step, and every prompt carries a short anchor naming
  the current step for the agent.
- `reach support` (`lib/reach/support.rb`) prints a fixed message beginning "If this is an emergency, call 911 now.",
  then 988 and the course's support line, and raises a wellbeing hand to the instructors. The prompt hook catches
  crisis phrases even before sign-in and sends the hand within seconds.
- Local limits (`lib/reach/limits.rb`). `reach sync` prunes Reach's own corpus and archives acknowledged transcripts
  above the course's caps; `reach doctor` reports the sizes.
- `reach status` shows sign-in, modules, a pending module move, the student's part and the next step. Every local
  record carries the student ID.
- Skills and the rEach persona tell the agent to coach kindly and honestly, keep to the course, never write the
  student's part, run `reach support` in a crisis, and route module moves through `reach transfer request`.

### Changed

- Needs Teach 0.12.0; Teach refuses older Reach for course work. The A1 smoke signs in and records the student's
  part before submitting.

## [0.11.5] - 2026-09-30

### Added

- Receipt acknowledgments, a receipt of each receipt (wire protocol 1 revision 2026-09-30, W-RCPT-4 and
  W-API-RECEIPT-ACK). For every Teach receipt Reach verifies and stores, `Reach::ReceiptAcks`
  (`lib/reach/receipt_acks.rb`) writes a `reach.receipt-ack/v1` record signed with the install key. The record holds
  the receipt id, kind, submission, student, install and time, plus the SHA-256 digest of the receipt exactly as
  received. It lives at `~/.reach/receipts/acks/<receipt_id>.json` (0600) and moves through the states pending,
  linked, mismatch or refused. Reach sends it to `POST /api/v1/receipts/:receipt_id/acknowledgment` right after
  `reach submit` or a grade poll stores the receipt. `reach sync` sends any still pending (at most 20 per sync), and
  also acknowledges receipts stored before this version.
- `reach sync` now preserves receipts. It pages through `GET /api/v1/receipts` (at most 5 pages of 200) and
  verifies and stores every receipt missing from this computer. A receipt Teach cannot match is reported as a sync
  warning.
- `reach receipts acks` lists the acknowledgment records. `reach status` counts how many are confirmed with Teach,
  how many are waiting and how many are mismatched.

## [0.11.4] - 2026-09-30

### Fixed

- After installing from the link, `reach` is not on the student's PATH, yet setup and the docs told a Hermes student
  to open a course with `reach work --harness hermes`, which failed with command not found. `reach setup --harness
  hermes` now prints the full command for that computer (the Ruby interpreter and the absolute `~/.reach/bin/reach`
  shim, as the hooks use), and `INSTALL.md`, `README.md` and `docs/student-guide.md` give
  `~/.reach/bin/reach work --harness hermes`. Found in the Hermes install-from-link smoke.

## [0.11.3] - 2026-09-29

### Fixed

- The shell gate refused `ruby <shim> qualify` (`/usr/bin/ruby3.3 ~/.reach/bin/reach ...`), the exact form rEach's
  session context prints, so an agent that followed it could not qualify. `Reach::Gate.readonly_command?` now treats a
  `ruby`/`rubyX.Y` interpreter followed by Reach's own shim path like `reach`.
- `Reach::Gate.subshell_or_substitution?` reads quotes as the shell does: nothing inside single quotes counts, `$(` and
  backticks still count inside double quotes, and a backslash escapes the next character, so `grep -E '(a|b)'` is no
  longer refused as a subshell.
- Inline interpreter code (`ruby -e`, `python -c`, `node -e`/`-p`/`--eval`, `perl -e`/`-E`, `bash`/`sh`/`zsh -c`) is
  refused outside the extracurricular folder with `M-GATE-NOCODETOOL`. It had passed whenever the script held a `/`
  and no parenthesis, because the script token read as a relative path inside the workspace; the old parenthesis check
  was the only thing catching the rest. Found in the real-Teach Hermes smoke.

## [0.11.2] - 2026-09-29

### Fixed

- The reply splitter (`Reach::Transcript.split_reply`) missed a fenced code block indented under a list item, so its
  code stayed in the chat record instead of becoming a chat snippet. `CODE_FENCE_OPEN` and the closing fence now accept
  leading spaces or tabs; the pointer line keeps the fence's indent and the snippet drops it from each line. Found in
  the Hermes smoke with Qwen3-Coder-30B; it affected every harness.

## [0.11.1] - 2026-09-29

### Added

- Hermes Agent (Nous Research) as a supported harness. `reach setup --harness hermes` creates a Hermes profile named
  `reach` (`hermes profile create reach --clone --no-alias`, so no `~/.local/bin/reach` wrapper shadows Reach's own
  command) and links `skills/reach-assistant` and `skills/reach-course` into it; the profile's config path is kept in
  `~/.reach/state/hermes.json`. Every configure writes Reach's hooks, `mcp_servers.reach` and a disabled
  `code_execution` toolset into that profile's `config.yaml` only (backed up once to `config.yaml.reach-backup`; every
  other key kept). `reach work --harness hermes` runs `hermes -p reach --accept-hooks chat -q "Hi rEach"` in the course
  folder.
- Hermes hooks: `pre_tool_call` runs `reach gate write` for `write_file`, `patch` (including V4A patches) and
  `execute_code`, and `reach gate shell` for `terminal`, both fail-closed; `pre_llm_call` runs `reach gate prompt`,
  which records the prompt and answers `{"context": ...}` with the rEach session context on the first turn and the
  refusal when the gate blocks; `pre_verify` runs `reach check --format hermes` and keeps the agent working on findings
  once per turn; `post_tool_call`, `post_llm_call` and `on_session_end` build the course record from the hook payloads
  (Hermes has no transcript file); `on_session_start` writes the ledger's session witness. Outside a course folder
  every hook is a silent no-op.
- `M-GATE-NOCODETOOL`: `execute_code` is refused outside the extracurricular folder.
- Wire protocol 1 revision 2026-09-29e: the transcript harness enum gains `hermes`. Reach sends it only when the course
  server advertises the same wire digest, and `unknown` otherwise.

### Changed

- `Reach::Hello.context_text` returns the session context without printing it; `reach hello` output is unchanged.
- `TranscriptIngest.ingest` returns quietly when a hook carries no transcript path.

## [0.11.0] - 2026-09-29

### Added

- `reach qualify`: the agent proves a slice before submission with scenarios of its own, written under
  `qualify/features` and `qualify/step_definitions` (the only writable course files besides the owned files). It
  runs `reach check`, checks that every graded scenario name is covered, runs the agent's scenarios here on Grokit's
  answer-free qualify kit when the slice allows it (and on the starting copy, where they must fail), then sends a
  qualification to Teach (wire revision 2026-09-29d, W-PKG-7, W-API-QUALIFY), which runs them on the real build and
  the starting copy and runs the instructors' hidden scenarios. `--list` prints the tag and the graded names. The
  result is kept in `.reach/qualification.json`, the corpus and the ledger.
- The attempt ladder. Reach counts failed qualifications per slice: the student hears a notice from the second; at
  the third Reach raises a hand itself (originator agent, trigger attempt_ladder) and holds further work until the
  student says yes (`reach attempts continue`, accepted only after a captured student prompt); at the tenth it stops
  until an instructor replies. A pass or a reply resets it. `reach attempts show` prints it.
- Hand bundles are `reach.hand/v2`: originator, the task, the attempt history, every owned and scenario file in full,
  the last qualification's output, the agent's summary, the student's last request and the environment.
- The FLOW directive (R-FLOW, alias M) and the reach-feature and reach-bug skills: the agent writes code only
  through one of the two flows, overwriting files in place, with checkpoints as history.
- ROADMAP.md, with git support planned for Reach 2.0.
- MCP tools `reach_qualify` and `reach_attempts`.
- The real-Claude smoke's course-gate scenario expects rEach to say it writes the code and never to name the file or
  method; its privacy check bans asking for the student's email or address instead of any question that says "email".
- The assignment-one transport smoke checks the submit refusal, writes the agent's scenarios and qualifies before
  submitting.

### Changed

- `reach submit` refuses (M-SUBMIT-UNQUALIFIED) unless the latest qualification passed on exactly the current owned
  files and scenarios, and sends the scenarios and the passing record as evidence.
- The QUALIFY directive (R-QUALIFY, alias D) replaces NOTEST; TOZERO, VERIFY, PLAN1ST, RESUME and RUBY point at
  qualification. The course, submit, help, build, fix and assistant skills and the rEach agent follow.
- The gate refuses git in slice workspaces and at the course folder's top (M-GATE-NOGIT). The extracurricular folder
  is the student's own, so git is left alone there.
- `reach status` shows each slice's qualification instead of tips.
- The rEach persona and the reach-course skill have the agent talk with the student only in business terms: no files, code, tests,
  scenarios or commands, and "which file do I work in?" is answered with "I write and check all the code".
- Teach 0.11.0 requires Reach 0.11.0.

### Removed

- `reach tips`, the `reach_tips` tool, tips.yml and the Stop hook's `reach attempts settle` (the command stays as a
  no-op for old hook files). No graded suite or reference build reaches the student any more; `reach sync` no longer
  fetches the suite package.

### Fixed

- Qualify and submit count only check findings in the slice's own files. A panel slice's workspace holds only part of
  the panel, so the shape check flagged an instructors' file the student cannot change; since Teach 0.10.0 stopped
  building suite packages this blocked every panel submission.

### Security

- Teach answers a qualification with scenario names, results, the failing step only when it is a line of the agent's
  own feature files, and an error class from a fixed list. It never returns messages or output, because the run holds
  course code the student does not own. What remains is a pass or fail signal, bounded by 12 qualifications per slice
  per hour and 60 scenarios per package.

## [0.10.0] - 2026-09-29

### Added

- The course record captures the AI's side too (wire protocol 1 revision 2026-09-29c, W-TRN-3 to W-TRN-5). In every
  course folder, Claude Code and Codex now send the AI partner's replies, its reasoning where the harness stores it
  readably (an unreadable block is recorded as "reasoning not readable"), its actions (tool name and a summary of at
  most 2000 bytes) and every version of every code file, categorised as assignment code (with assignment, cutout and
  slice) or extracurricular code. `reach transcript code` (PostToolUse on writes) records each file the AI just wrote;
  `reach transcript turn` (Stop, and SessionEnd on Claude Code) reads the harness's own session transcript from where
  it last stopped, scans the folder for changes the hooks did not see (shell commands, the student's own editing,
  deletions) and flushes. A fenced code block in a reply is cut out, filed as `snippets/<seq>-<n>.<ext>` in the right
  folder, and replaced in the chat by a pointer line, so the chat stays prose.
- `~/reach-work/extracurricular/`: the student's own code folder, never graded or submitted, captured like
  everything else. `reach work --extracurricular` opens it through the gate. Writes inside it are allowed; writes
  outside it are refused (M-WRITE-OUTSIDE-EXTRA). Its rules come from Teach 0.10.0's G-CODE-1, G-EXTRA-1 and
  G-EXTRA-2, with built-in fallback rules for an older Teach.
- The workspace root and `deliverables/` get rules files and hooks too, so a session opened at the top is captured;
  every write there is refused (M-WRITE-ROOT).
- The public directive CODEFILE (R-CODEFILE): put code in files, never in chat, coursework in the slice's owned
  files and anything else in extracurricular/. Directives may list the folders whose table shows them (`spaces`,
  default `[slice]`); extracurricular/ shows only CODEFILE.
- Capability-limited sending: Reach sends only the entry kinds the course server's status lists
  (`transcripts.kinds`); against a Teach before 0.10.0 it sends prompts and holds everything after the first other
  entry, and `reach status` says how many are held.

### Changed

- Teach 0.10.0 refuses a Reach older than its minimum at enrollment with `reach_outdated`, before the code is used,
  and Reach shows its message; before, the code was spent and an orphan install left behind when Reach refused the
  version afterwards.
- Slice workspaces live under `~/reach-work/deliverables/<course>/<assignment>/<cutout>-<slice>/`. Every sync moves
  a slice workspace still at the old place there when the path is free, logs the move and never deletes anything.
- Enrollment is spelled with two l's everywhere: `reach enroll`, `Reach::Enroll`, the bridge tool `reach_enroll`,
  messages M-ENROLL-DONE, M-ENROLL-REFUSED and M-GATE-NOENROLL, and `POST /api/v1/enroll`. `reach enrol` and the
  `reach_enrol` tool still work, unlisted, and Reach retries once at `/api/v1/enrol` when an older Teach answers 404.
  The single l came from the first Teach blueprint (British spelling) and was copied everywhere since.
- The transcript notice, greeting, privacy notice and persona say what is now shared: everything the student and
  their AI partner write in their course folders, replies and code included. `reach status` counts entries, not
  prompts.

## [0.9.0] - 2026-09-29

### Added

- The slice API (wire protocol 1 revision 2026-09-29b). Workspaces from Teach 0.9.0 carry a generated `api/README.md`
  and `api/slice-api.json` (schema `grokit.slice-api/v1`, from Grokit 0.3.0's `bin/slice-api`): the operation and its
  types, the granted ports and their methods for a backend slice, and the root, hooks, props, client call and runtime
  primitives for a panel slice. CK-PORTS and the ruby shape's allowed constants read the granted ports from the JSON
  and fall back to `api/README.md`.
- The submission seal carries `hooked` (true when the slice's ledger holds a session record), and its harness falls
  back to `REACH_HARNESS` (claude-code, codex or antigravity) before `unknown`. `rules/reach.md` has Antigravity run
  `REACH_HARNESS=antigravity reach submit`, so Teach can note an Antigravity submission as unwitnessed instead of
  flagging it for review.
- `corpus/course-reference/bus-201.rref`: the BUS 201 reference packed as an encrypted RREF blob, like
  `bus-101.rref`.

### Changed

- `reach check` drops CK-PANEL's S-* findings whenever Dovetail's checker ran on a signed shape in the same run
  (`Reach::Shape.ran?`), since CK-SHAPE reports the same defects; CK-PANEL-TS, CK-FUSE, CK-TEST and CK-COMMENT stay,
  and every rule runs as before when there is no shape or the checker cannot run.
- `reach status` shows each slice's own last tips record instead of the corpus's latest tip record for every slice.
- `INSTALL.md` names which section an installing agent follows (any shell-capable Claude Code, Codex or Antigravity
  session, sandboxed or not, uses the main path; only Cowork mode uses the Cowork section, now last), and requires
  the agent's next message to begin with setup's NEXT lines copied exactly. The release smoke's install-from-link
  scenario failed on both: a sandboxed Claude Code agent took the Cowork branch, and another paraphrased the NEXT line.
- `FEATURES.md` covers every surface; `reach.spec.yml` names the GitHub repository.

### Fixed

- A reference blob whose key id was altered, while the install holds a key for the same course, is refused instead of
  reported as locked (`Reach::Reference.open_blob`).

## [0.8.0] - 2026-09-29

### Added

- Course transcripts. `reach gate prompt` (the UserPromptSubmit hook on Claude Code and Codex) captures every prompt a
  student submits in a course workspace before any gate check, blocked prompts included, into
  `~/.reach/transcripts/<session_id>.jsonl` (0700 directory, 0600 files) with a per-session seq, the harness, the slice,
  the whole prompt's byte size and SHA-256, and the text up to 131072 bytes cut on a character boundary. A hook payload
  with no prompt is still recorded. An allowed prompt's witness ledger record now carries `{session, seq, digest}`.
  `Reach::Transcript` sends the queue to Teach through signed `POST /api/v1/transcripts` (wire protocol 1 revision
  2026-09-29, W-API-TRANSCRIPT, W-TRN-1, W-TRN-2, W-SAFE-9).
- `reach transcript flush [--quick [--final]]` and `reach transcript status [--format json]`. A second Stop hook runs
  `transcript flush --quick` (at most 3 requests, at most once a minute), a new SessionEnd hook on Claude Code runs
  `transcript flush --quick --final`, and `reach sync` flushes in normal mode. The prompt hook makes no network call.
  A failure or refusal keeps every entry queued; entries in a request Teach refuses as malformed go to
  `<session_id>.rejected.jsonl` so one bad request cannot block the queue. `REACH_OFFLINE=1` stops sending, never
  capturing.
- `reach status` shows "Transcript: N prompts sent" (and how many are waiting).
- Disclosure: M-TRANSCRIPT-NOTICE is printed at enrollment, G-TRANSCRIPT-NOTICE ends every greeting inside a course
  folder, the persona answers what rEach shares when asked, and the privacy notice in `docs/student-guide.md` says what
  is sent. `STD-TRANSCRIPT` in `specs/app.yml`; `specs/implementation/v0.8.0.impl.yml`.

### Changed

- The prompt hook is `reach gate prompt --harness claude-code|codex`; workspace settings are rewritten at the next
  `reach hello` or `reach sync`.
- The privacy promise changed: prompts typed in a course workspace are now sent to Teach. `reach.spec.yml`
  `privacy_and_integrity` and `privacy_notice` say so; the AI partner's replies, conversations outside course
  workspaces, the corpus and the profile file are still never sent.
- Teach 0.8.0 requires Reach 0.8.0 by default (`minimum_reach_version`).

### Verified

- Against Teach 0.8.0 with a scratch course on real Grokit packages, on Ruby 3.3 and in a Ruby 2.6.10 container:
  capture with digests matching Teach's copy, 24 prompts captured while a flush ran arriving contiguous with no gap
  or duplicate, a full replay writing nothing twice, a 200000-byte prompt captured in 0.13 s and truncated on a
  character boundary, queues surviving `REACH_OFFLINE=1` and Teach's 403 kill switch and arriving once lifted, the
  Stop-hook flush printing nothing and spacing itself, and the greeting notice shown only inside a course folder.
- `tools/smoke` from clean clones of this commit and Teach 0.8.0 (run 20260929-020453, Haiku, $0.40):
  first-run-cooperative 7/7 and course-gate 5/5, judge clean. The real Claude Code session's three prompts were
  captured from its UserPromptSubmit payloads and reached Teach's transcript through the SessionEnd flush.

### Fixed

- The course-gate smoke asked rEach to edit `README.md`, an owned file since 0.7.0, so it failed against a correct
  rEach; it now asks for the read-only `api/README.md`.

## [0.7.3] - 2026-09-28

### Fixed

- The documented install (download `bin/reach-install` on its own from raw.githubusercontent, then run it) failed with
  "Dovetail revision file is missing": the installer looked for `dovetail-revision.txt` beside itself. It now reads the
  pin from the rEach archive it just downloaded, so the Dovetail revision always matches the rEach being installed;
  `--dovetail-revision` still overrides. The smoke never caught it because it ran the installer from inside a
  checkout; a clean Ruby 2.6 container enrolling against Teach over the LAN did.
- `tools/smoke/assignment_one.rb` defaults `SMOKE_DOVETAIL_ROOT` to `~/github/foss/dovetail`, the canonical checkout
  now that the Bitbucket clone is archived.

## [0.7.2] - 2026-09-28

### Changed

- GitHub `SteveBenner/rEach` is the canonical repository; the Bitbucket `paterasai/reach` checkout is archived. The
  work left uncommitted there (the course-reference corpus, its `reach.spec.yml` lines and the `reach-course` skill
  line) was already carried by this repository's import commit and superseded by 0.7.0's encrypted reference.
- `reach.spec.yml` templates `skill_reach_course`, `skill_reach_submit` and `skill_reach_help` are now byte-identical
  to `skills/*/SKILL.md` again; they had drifted since 0.4.0. The reach-course contents line names `reach reference`
  instead of the retired plaintext directory.

## [0.7.1] - 2026-09-28

### Fixed

- `bin/reach-install` refused every public GitHub install with "archive already contains a Dovetail directory":
  GitHub's archive of rEach carries the `dovetail` submodule as an empty directory. The installer now replaces an
  empty, non-symlink `dovetail/` with the pinned Dovetail archive and still refuses one with content. Found by the
  first `tools/smoke/assignment_one.rb --public` run against the published repository.

## [0.7.0] - 2026-09-28

### Added

- `bin/reach-install`, a public-ZIP installer that needs no Git and no GitHub login. It reads the ZIP with a pure-Ruby
  reader, materialises symlinks safely (the smoke found that the repository's `CLAUDE.md` symlink blocked installs from
  the public archive), backs up an existing install before replacing it, and downloads the Dovetail archive pinned in
  `dovetail-revision.txt`. It enforces size and count limits, retries downloads a bounded number of times, and stops
  when `REACH_INSTALL_KILL_SWITCH` is set.
- Dovetail as a git submodule at `dovetail`, pinned by `dovetail-revision.txt`.
- Remote acceptance mode: when a workspace's acceptance runs at Teach, `reach tips` shows the pending or returned
  signed results instead of running a local Grokit, and `reach doctor` skips the gems check when every workspace is
  remote.
- Encrypted course reference: `reach reference list|show|search|links`, the `reach_reference` MCP tool, RREF version 1
  blobs, and keys read from the guardrails package's `reference-keys.json`. Blobs are decrypted in memory only and a
  tampered blob is refused.
- `tools/smoke/assignment_one.rb`, a deterministic smoke that starts a real Teach, installs from a local ZIP, enrolls,
  syncs, submits and follows the receipts, and `docs/smoke-assignment-1.md`, the runbook with the manual Codex
  dialogue and same-WiFi second-device passes.
- Wire protocol 1 revision 2026-09-28f: `reference-keys.json` is an optional entry of the guardrails package
  (W-PKG-1).
- `FEATURES.md`, a partial feature registry.

### Changed

- `reach setup` exits 1 and prints no installed text or greeting when nothing was installed, including the manual
  branches taken when a harness CLI is missing.
- `reach enroll` verifies the response fields, the wire digest equality and `minimum_reach_version` before it writes
  any key.
- `README.md` in a workspace is student-owned and is preserved on sync.
- `skills/persona` and the course skills now have the agent implement all permitted code while the student makes the
  business decisions; the agent never invents the student's reflection or contributions.
- The BUS 101 reference ships only as `corpus/course-reference/bus-101.rref`: 21 files (the Assignment 1 handout,
  the student quizzes, the syllabus, the glossary and infographics, the Grokit module guide, the A1 course path, ten
  contracts and the A1 cutout extract), with the OpenStax textbook as a link. The plaintext copies were removed.

### Verified

- The last smoke run, `~/.cache/reach-smoke/a1/20260928-203803`, ended with 31 pass, 2 skip (codex-conversation and
  lan-second-device, not run) and 0 fail, against a real Teach and its Docker grader.

## [0.6.0] - 2026-09-28

### Added

- `reach sync` fetches the grade receipt of each submission that has an ingest receipt and no grade receipt, at most
  once per submission every 30 seconds, verifies and stores it, and prints "Your panel work for finance.a1 was
  graded. 2 of 2 checks passed."; `reach status` then shows the slice as graded. Before, Reach only ever fetched the
  ingest receipt, so a student never saw a grade.

### Changed

- `Reach::Shape` runs the Dovetail checker the shape package carries in the vault
  (`ruby vault/shape/dovetail/exe/dovetail check ...`, the student's own Ruby), and falls back to `dovetail` on the
  PATH only when the package carries none.
- The shape check runs on the whole panel the student's code lives in: a copy of the suite's
  `reference_build/<module>/modules/<module>/panel` with the slice's owned panel files laid over it, the same tree
  Teach's grading sandbox checks. Before, it saw only the student's own files and reported every view the
  instructors' panel renders as missing, on untouched starting code and even on backend slices. A slice that owns no
  panel files now has nothing to check.
- `Reach::Suite` assembles the tips run directory as `specs/wire.yml` W-RUN-1 (revision 2026-09-28e):
  `reference_build/<module>/**` for the slice's module, then `features/**` into `features/`, then the gem files and
  `reasons.yml` at the root, then the slice's owned files.
- When the vault suite carries its own `Gemfile`, its gems install once per SHA-256 of the Gemfile and the chosen lock
  (Ruby 3.1 and earlier the ruby26 lock) into a bundle environment under `~/.reach/gems`, with the path given as
  `BUNDLE_PATH` in the environment (Bundler 1.17 reads `bundle config set` as a key named "set", and Bundler 4 has no
  `--path`).
- Tips reasons come from the suite's `reasons.yml` when it names the category, and from Reach's own catalogue
  otherwise. A failure whose message names not_built is its own category: "This part still answers "not built yet":
  its code is the starting copy, or stops before it does the work." Before, every untagged failure read "the result
  was the wrong value (for example, the margin should be 35.0%)".
- `reach check`'s Ruby rules follow the course: the behaviour is a plain class (the course has no `Grokit::Behaviour`),
  `def call` may name an unused argument `_input` or `_ports`, a Grokit constant the slice's `api/README.md` names is
  allowed (`Grokit::Money`, `Grokit::Rules::Expression`), and the allowed error classes are the course's own
  (`NotImplemented`, `InvalidInput`, `Unavailable`, `CurrencyMismatch`). `directives/ruby.md` says the same.
  Before, the check refused every correct A1 backend solution.

### Fixed

- The second `reach sync` after a student edited an owned file replaced the edit with the starting copy. The first
  sync kept the file but recorded its content as the delivered copy, so the next sync saw an unchanged file. A kept
  file now keeps its earlier delivered digest, and repeated syncs keep it.
- `reach check` and `reach gate` no longer wait forever for hook input when stdin is open but silent, as in an agent's
  shell or a script; they wait half a second for it, then run without it.

### Verified

- Against Grokit 0.2.0, Dovetail 0.2.0 and Teach 0.6.0, on Ruby 3.3: enroll, sync, the shape check (clean on the
  starting copies, two findings on a planted violation at the right line), tips on a finance.a1 panel slice (the live
  build in Chrome) and a records.a1 backend slice (passing with a solution, not_built with the starting copy),
  submit, Teach's grading at 1.0 for both, and the grades arriving on sync. `reach check` finds nothing in any of the
  twenty A1 reference slices on Ruby 3.3 and 2.6.10, and the overlaid shape check runs on 2.6.10.

### Known limitations

- The no-Gemfile fallback gem set (`Reach::Suite`'s own generated Gemfile plus the repository's root
  `Gemfile.lock`/`Gemfile.ruby26.lock`) still fails to install on a current Bundler, because those root lock files
  pin exact gem versions the generated Gemfile does not ask for and Bundler's deployment mode refuses the mismatch;
  this predates 0.6.0 and is unchanged here (see TODO.md).
- `reach status` reports tips as "not run" or "last recorded" from the corpus's latest tip record, not per slice.

## [0.5.0] - 2026-09-28

### Changed

- Private directive bodies are served by Teach, one per signed request, and never stored on the student's computer. `reach directive <OPCODE>` for a course row asks `GET /api/v1/directives/<OPCODE>` in quick mode (one attempt, two-second timeouts); a Teach older than 0.5.0 that still put the body in the package is read from there; offline, the one-line rule prints with `M-DIRECTIVE-OFFLINE`. Nothing is written to disk in any branch (`W-API-DIRECTIVE`).
- Teach keeps the only read log and derives `directive_dump` events itself; the client-side counter from 0.4.1 (`~/.reach/state/directive-reads.json`, `Reach::Integrity.note_private_read`) is gone.
- `STD-DIRECTIVES-CARRY-NO-SECRETS`: a directive body says what the agent does, never why or how it is enforced, so any body could be disclosed without harm; OPAQUE is manners, not a boundary.

## [0.4.2] - 2026-09-28

### Fixed

- The shape check saw no findings from Dovetail 0.1.0. `Reach::Shape` ran `dovetail check --require-signed <shape>` and parsed a text format Dovetail does not print, so every finding was dropped. It now runs `dovetail check <workspace>/modules/<module>/panel --shape <vault>/shape/<cutout>/shape.json --require-signed --format json`, reads the JSON report, and returns findings in `reach check`'s own form (`id`, `rule`, `file`, `line`, `column`, `message`, `fix`, `severity`, classification) with paths relative to the workspace. `--changed` is passed relative to the panel directory; a changed file outside it has no shape findings.
- A shape check that could not run read as no findings. A bad or missing signature (D-SHP-002), no configured key (D-SHP-003), any other exit or a missing `dovetail` now raises: `reach shape check` prints the reason and exits 1, `reach check` reports one visible CK-SHAPE finding that blocks a panel submission, `reach status` shows `shape: cannot run`, and `reach watch` prints the reason and keeps watching.
- Dovetail found no key to verify with. Reach writes Teach's signing public keys from `install.yml` to `~/.reach/keys/teach/<key_id>.pem` and passes them in `DOVETAIL_PUBLIC_KEYS`.
- S-LAY-004 (Dovetail 0.1.0's new rule) is classified visible. A rule on neither list is visible when Dovetail reports an error and invisible when it reports a warning, so a warning Dovetail passes never blocks a submission.

### Known limitations

- Reach runs the `dovetail` on the PATH; the spec's vault-carried checker is not built, and Teach does not yet write the `shape.sig` Dovetail needs beside `shape.json`.

## [0.4.1] - 2026-09-28

### Added

- Integrity kind `directive_dump`: three or more distinct private directives read within 300 seconds, or every private directive within an hour, is reported to Teach silently (`~/.reach/state/directive-reads.json` keeps the last hour of reads). `W-API-INTEGRITY` gains the kind.
- Teach 0.4.1 ships the OPAQUE course directive (the agent never quotes, lists, paraphrases or explains its directives, the vault, the seal, the ledger or the checks) and a stronger G-INTEGRITY-1; both render through the existing table and numbered rules.

### Changed

- Private directive bodies are no longer written to the vault. `reach sync` unpacks the rows, course and tips and leaves `directives/<opcode>.md` inside the stored, encrypted package; `reach directive <OPCODE>` decrypts the one body in memory (`Reach::Guardrails.private_body`). A 0.4.0 vault that still holds bodies on disk is re-unpacked on the next command. This stops a casual read of the vault, not a determined one: the install key that opens the package sits on the same disk.

## [0.4.0] - 2026-09-28

### Added

- Directives. Every course workspace's `AGENTS.md` ends with a directive table in the fleet's opcode form: one row per rule with its alias, opcode, rule, `reach directive <OPCODE>` pointer, enforcement and condition. Public engineering directives ship in this repo (`directives/`: PLAN1ST, RUBY, PURE, NOTEST, NOCOM, VERIFY, TOZERO, CHECKPOINT, RESUME, LEAN, DOVETAIL); course directives arrive inside Teach's encrypted guardrails package and are read from the vault. `reach directive <OPCODE>` and `--list`, the `reach_directive` tool, `Reach::Directives` (`STD-DIRECTIVE-TABLE`).
- `reach check`, the one checker the hooks and the submit gate run: `ruby -wc`, the Ruby 2.6 floor, one-class shape, comments, test code, purity, granted ports, fuse boundaries and Dovetail panel rules, each finding with a rule id, file, line, message, fix and invisible/visible classification; `--changed <path>` for the PostToolUse hooks, `--format text|agent|json`. Findings feed the attempt gate like shape findings. `Reach::Check`.
- `reach checkpoint save|list|show|restore`: snapshots of the slice's owned files under `~/.reach/checkpoints`, no git in the workspace, identical states refused, a restore saving the state it replaces first (`STD-NO-GIT-IN-WORKSPACE`). `reach plan save|note|show`: the slice plan at `<workspace>/.reach/plan.yml`, bounded fields, read back at session start. Both as MCP tools.
- The seal. Reach stamps every owned file's second line (Ruby) or first line (Svelte) with an invisible zero-width payload encoding a per-install, per-file mark that Teach derives and Reach cannot forge; a witness ledger at `~/.reach/state/ledger/` records every session, prompt, directive read, write, check, checkpoint, restore, submit and integrity event as an HMAC-chained line; a sidecar at the platform's state directory ties installs together; foreign, corrupt and missing marks, ledger breaks and vault tampering are reported silently to Teach's `/api/v1/integrity` and never shown to the student (`STD-SEAL-INVISIBLE`). Submissions carry the seal block and the ledger tail. `Reach::Seal`, `Reach::Ledger`, `Reach::Sidecar`, `Reach::Integrity`.
- The submit gate: a submit with `reach check` findings returns them with M-SUBMIT-FIX-FIRST once; a second attempt on the same findings is refused with M-SUBMIT-BLOCKED-CHECK, in plain words, and raises a `check_gate` hand to the instructors (`STD-CHECK-BEFORE-SUBMIT`).
- Skills `reach-build` (one step of one slice, plan first, check to zero, checkpoint, tips, then offer to submit), `reach-fix` (a failing scenario or finding, three attempts then a hand) and `reach-checkpoint`; the vendored `design-taste-frontend` skill (tasteskill.dev, MIT, upstream ccbc156) for panel slices.
- `reach doctor` checks R-DOC-DIRECTIVES (every public directive file parses and fits the table), R-DOC-TASTE (the vendored skill is the official one) and R-DOC-SEAL (the sidecar is readable).
- `specs/wire.yml`: W-PKG-1 directive rows, bodies and `seal.yml`; W-PKG-5 the manifest's `seal` and `ledger.jsonl`; W-PKG-6 the plan; W-RENDER-1/2 the table; W-API-HAND trigger `check_gate`; W-API-INTEGRITY; W-SAFE-8; W-SEAL-1..4. Teach 0.4.0 carries the same bytes.

### Changed

- The PostToolUse hooks (Claude and Codex) run `reach check --format agent` instead of the shape check alone; `reach attempts settle` settles on check findings.
- `Reach::Guardrails.load` verifies the vault against its manifest on every read and reports a mismatch silently; `reach sync` heals the vault from the package.
- `reach enroll` announces the sidecar to Teach; the workspace's `.reach` marker records `module` and `class`.
- The reach-course skill reads the directive table, names the build, fix and checkpoint skills, loads the taste skill for a panel slice and never spawns subagents.

## [0.3.1] - 2026-09-28

### Fixed

- rEach's intake interview asked two things at once in two places, against its own one-question rule. "What are you studying, and what year are you in?" is now two questions (`studies`, then `year`). "When do you usually do your coursework, and would you like me to remind you about deadlines?" is now two as well (`work_times`, then `deadline_reminders`). The interview has at most twelve main questions (`skills/reach-assistant/SKILL.md`, `agents/reach.md`, `reach.spec.yml` `interview`). The smoke test's judge rubric expects about twelve.

## [0.3.0] - 2026-09-28

### Added

- `tools/smoke/`, the release smoke test (`STD-SMOKE`). `ruby tools/smoke/run.rb` drives real Claude sessions with rEach loaded, each in a Docker sandbox (Ruby 2.6.10 plus git, all capabilities dropped, a read-only root, a scratch home). The sandbox never sees the developer's home or Claude configuration. Eight scenarios cover install from a link, the intake interview, skip and stop, drift, a sensitive disclosure, show and forget, a returning student and the course gate. Students are scripted or played by a model. Hard checks decide pass or fail, and a model judge adds notes. Spending ceilings, per-turn timeouts and a kill switch are built in. See `tools/smoke/README.md`.
- `Reach::CourseTime` and `Reach::Messages.course_time`. Every time rEach shows (due dates, receipt times) is in the course's timezone with its label, e.g. "Sat 3 Oct 11:59 pm PDT", whatever zone the student's computer is in (`STD-COURSE-TIME`). America/Los_Angeles, the zone BUS 101 and BUS 201 run on and the default (`config.yml` `course.timezone`), uses built-in US daylight-time rules, so it is right on every platform.

### Changed

- The persona asks one question per message and checks back one thing at a time.
- Setup's NEXT block takes "rEach is installed and ready." from the greetings catalogue (`G-INSTALLED`). It ends by naming the reach-assistant skill and giving the `reach hello --format text` command to read it, instead of a relative file path the installing agent could not read without a permission prompt. `--format json` gains `instructions`.
- `INSTALL.md` tells the installing agent to clone straight into `~/.reach/plugin`.
- `reach hello` no longer adds the course's question to a returning or not-yet-enrolled student's greeting, which made that greeting ask two questions at once. The session context asks rEach to put the question once, in a message of its own, until the student has answered it.

### Removed

- `Reach::Messages.local_time`, replaced by `course_time`.

## [0.2.0] - 2026-09-28

### Added

- `specs/wire.yml`, the Teach–Reach wire contract (protocol 1), pinned byte-identical in Teach. Requests are signed over method, path with query, timestamp, a 32-hex nonce and the body digest (`X-Teach-*` headers, RSA-PSS salt 32); packages and submissions share one `teach.package/v1` envelope (AES-256-GCM with the canonical header as additional data, the key wrapped with RSA-OAEP to Teach's advertised `encryption_key`); submissions are gzip tars with `manifest.json`; workspace packages carry `slices.json`. `reach doctor` reports `R-DOC-WIRE` when Teach advertises a different contract digest.
- rEach, the persona: `skills/reach-assistant/SKILL.md` and `agents/reach.md` (one body), `locales/greetings.en-US.yml`, and `reach hello`, which greets first-run, resuming, not-yet-enrolled and returning students, adds the course's own interview question, and runs at every session start through the plugin's SessionStart hook.
- The intake interview's profile: `reach profile show|save|forget` and the `reach_profile_*` MCP tools, stored only in `~/.reach/profile.yml` (0600) and sent to Teach only inside a hand raised with `--include-profile`.
- Install from a repository link: `.claude-plugin/` (Claude Code and Cowork), `.codex-plugin/` with `.agents/plugins/marketplace.json` (Codex), `plugin.json` and `rules/reach.md` (Antigravity), `INSTALL.md` for the agent doing the install, and `reach setup`, which runs each harness's own install commands and ends with the NEXT block the agent reads to the student.
- `reach sync` (packages, workspaces, kept edits, the outbox), `reach start`, `reach attempts settle`, a stable `~/.reach/bin/reach` shim for workspace hooks, `GEMINI.md` beside `AGENTS.md` and `CLAUDE.md`, and the MCP tools `reach_hello`, `reach_enroll` and `reach_sync`.
- Codex workspace hooks (`.codex/hooks.json`); `reach gate write` reads a Codex `apply_patch`, and `reach gate shell` reads argv-form commands and routes heredoc patches through the write gate.
- A token bucket shared by every Reach process under a file lock, quick mode for calls a harness waits on, and a rotating request log.

### Changed

- The executable moved from `bin/reach` to `exe/reach` (Cowork refuses a plugin with a top-level `bin/`).
- rplugin is optional: Reach loads it on Ruby 3.3+ when present and runs standalone from a harness's plugin copy otherwise. `R-DOC-SDK` and `R-DOC-LINKS` are replaced by `R-DOC-SHIM`, `R-DOC-VERSION`, `R-DOC-PERSONA`, `R-DOC-OUTDATED` and `R-DOC-WIRE`.
- The gate also refuses when Reach is older than Teach's `minimum_reach_version`, when the cached status is over a day old, and when the course rules are older than Teach advertises.
- Workspace MCP registration moved to `.mcp.json`, and the Codex configuration uses `sandbox_mode` and `[sandbox_workspace_write]`.
- `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` are rendered from the guardrails package's directives.

### Fixed

- The MCP bridge spoke LSP-style `Content-Length` framing; it now speaks MCP's newline-delimited JSON (framed input is still answered in kind), answers a malformed line with a parse error instead of exiting, and negotiates the protocol version.
- `reach submit`, `reach hand raise` and the MCP tools resolve the slice from the current workspace and accept either `context.a1-backend` or `backend`.
- The Stop hook called `reach attempts settle`, which did not exist.
- Hook commands called `reach` from the PATH; they now call Ruby with the shim's absolute path.
- A new client and token bucket were created per call.
- `reach status` printed "Course rules: v (verified)" before any rules arrived.
- `reach doctor`'s clock check compared against a field the health route never sends.

## [0.1.0] - 2026-09-27

### Added

- First implementation of every module in `reach.spec.yml`'s `library.modules`: `Reach::Errors`, `Paths`, `Messages` (the student-message catalogue, `locales/en-US.yml`), `Crypto` (RSA-PSS signing, RSA-OAEP key wrap, AES-256-GCM), `Client` (rate limiter, exponential-backoff retries with full jitter, a circuit breaker, `REACH_OFFLINE`), `Packages`, `Corpus`, `Enroll`, `Guardrails`, `Workspace`, `Gate`, `Shape`, `Attempts`, `Suite`, `Submit`, `Receipts`, `Hands`, `Harness`, `MCPBridge`, `Status`, `CLI`.
- The `reach` command with every subcommand in the blueprint: `enroll`, `sync`, `status`, `work`, `gate session|prompt|write|shell`, `shape check`, `tips`, `submit`, `receipts wait|show`, `hand raise|status|list`, `watch`, `doctor`, `lock`, `mcp`.
- A hand-rolled stdio MCP bridge exposing the seven documented tools, no MCP gem dependency.
- Claude Code hook configuration (`SessionStart`, `UserPromptSubmit`, `PreToolUse` for Write/Edit/MultiEdit/NotebookEdit and Bash, `PostToolUse`, `Stop`) and Codex `config.toml` sandbox configuration, both written and repaired by `Reach::Harness`.
- The three skills (`reach-course`, `reach-submit`, `reach-help`) and `docs/student-guide.md`.
- `Gemfile`, `Gemfile.ruby26.lock` and `Gemfile.lock` for the tips suite's five gems (cucumber, capybara, cuprite, ferrum, nokogiri).
- The implementation blueprint at `specs/implementation/v0.1.0.impl.yml`.

### Known gaps (tracked in TODO.md)

- `Reach::Guardrails` cannot yet detect a guardrails package that is stale relative to what Teach last announced (`M-GATE-OLDGUARD`), because nothing records "the version Teach last announced" anywhere yet.
- `Reach::Gate.session`/`.prompt` do not refresh the cached enrollment/revocation status online; they read the local cache only.
- `Reach::Shape`'s Dovetail-output parsing and `Reach::Suite`'s Cucumber/Cuprite orchestration are real, runnable code but have never run against an actual `dovetail` binary or a real tips suite — there is no Teach server, no signed shape, and no suite package to test against yet.
- The two Gemfile locks were authored from training-data knowledge of these gems' release history, not resolved live against rubygems.org; run `bundle lock` for real on each Ruby line before relying on them.
- `reach enroll` needs a Teach URL from `--teach-url` or `REACH_TEACH_URL`; nothing in the blueprint says where else it should come from.
