# Smoke tests

`polispec smoke record` writes this file; edit nothing by hand.

| Subject | Verdict | Recorded | ID | Summary |
| --- | --- | --- | --- | --- |
| enroll-email-extract | pass | 2026-11-22T07:52:00Z | smk_400e637b824a | On test (rEach 0.80.1, ac356e25) Reach::Identity.normalize_username from the test checkout took the one address out o... |
| local-run-cause | pass | 2026-11-22T10:07:46Z | smk_923c6ee7ef23 | On test (rEach 0.80.2, 2655d9b1, run from a git archive of the promoted tag) a local Cucumber run with no report name... |
| gate-path-lookups | pass | 2026-11-22T11:01:26Z | smk_1f8495cdbc84 | rEach 0.80.3 (f1992045, on test) through the real reach gate hook in a scratch enrolled home: realpath and PowerShell... |
| consent-latest-question | pass | 2026-11-22T11:49:58Z | smk_a8252f76c7ee | rEach 0.80.4 (b8464db9, on test) through Reach::Consent in a scratch enrolled home: a later plain yes to an unrelated... |
| part-answers-any-course | pass | 2026-11-22T12:00:26Z | smk_46119bd778ff | rEach 0.80.5 (88d48482, on test) through Reach::Part in a scratch enrolled home: with no current slice for the assign... |
| part-recover | pass | 2026-11-22T12:20:11Z | smk_04a5d4646d4a | rEach 0.81.0 (05853cda, on test) in a scratch enrolled home with a stubbed in-memory policy: reach part recover, the ... |
| windows-roots-fail-closed | pass | 2026-11-22T14:57:45Z | smk_7e199b3e22a4 | rEach 0.81.1 from a git archive of v0.81.1 on Linux, Ruby 3.3, Windows host forced on: a corrupt config.yml turns sto... |
| release-gate-agent-records | pass | 2026-11-25T20:37:26Z | smk_17021332f248 | SecurityAuditScan.run and the model-audit diff filter driven on a scratch repo: private skips .tellem/ and .specstory... |
| reach-feature-practice-readme | pass | 2026-11-29T22:30:56Z | smk_28bd7b66d9a8 | rEach 0.81.3 on test: the shipped and Codex-installed reach-feature skill names qualify/kit/practice/README.md in ste... |
| passes-local-unable | pass | 2026-11-30T01:41:59Z | smk_ea4a7f93c642 | rEach 0.81.4 a3b06dda: reach passes scoring keeps a candidate pickable and names the cause when the local Cucumber ru... |
| passes-missing-feature | pass | 2026-11-30T02:31:52Z | smk_1dbdefd16d71 | rEach 0.81.5 0e6a8fa5: a passes local run that cannot start files a passes:local_run fault naming the missing file (m... |
| scan-smoke-evidence-paths | pass | 2026-11-30T02:53:44Z | smk_c690c9e5139a | SEC-SCAN's entropy check clears a relative evidence path on a SMOKE-TESTS.md path line and still flags secret-shaped ... |
| grade-build-notes | pass | 2026-11-30T13:48:58Z | smk_d5f91196090d | rEach 0.82.0 8618def3: build_notes on a panel grade receipt render as at most five note lines under the graded line w... |

## Ledger

```yaml
schema: polispec.smoke/v1
entries:
- id: smk_400e637b824a
  recorded_at: '2026-11-22T07:52:00Z'
  proves:
    feature: enroll-email-extract
  verdict: pass
  summary: On test (rEach 0.80.1, ac356e25) Reach::Identity.normalize_username from
    the test checkout took the one address out of 12 decorated inputs (trailing period,
    sentence, quotes, angle brackets, NBSP, zero-width space, markdown mail link,
    bold, mailto:, full-width @) and refused 5 (other domain, subdomain, two addresses,
    local part outside the pattern, 300 characters). Not run through a live enrollment
    against Teach.
  steps: []
  evidence:
  - path: ".scratch/smoke/enroll-email-extract/run.txt"
    sha256: 5efabec0ba0ded951d53b8c3f32edc4480ae61a3b253e8cbf907bbbd6566a865
    bytes: 1026
    kind: log
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.330
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.1
      edition: standard
      commit: d33cbc1f4d71ecc0bef13c925eb361febbb9a38a
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: ac356e256ed2760309aca47f0b1175405779e01c
    branch: main
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev:
  digest: 6e2c5e970113eaaf360b1f3935aea2142f8c1b425d123b5e442adbf4734d55fc
- id: smk_923c6ee7ef23
  recorded_at: '2026-11-22T10:07:46Z'
  proves:
    feature: local-run-cause
  verdict: pass
  summary: 'On test (rEach 0.80.2, 2655d9b1, run from a git archive of the promoted
    tag) a local Cucumber run with no report names its cause: exit status plus a scrubbed
    stderr tail for a crash, a timeout as a timeout; one fault event per cause (passes:local_run).
    Unproven: a real Windows kit run.'
  steps:
  - run: 'ruby3.3 drive.rb from a git archive of v0.80.2 (= origin/test 2655d9b1),
      fake HOME and REACH_HOME: Passes.run_rows on a Gemfile naming a missing gem'
    exit: 0
    expect: hard zero names the exit status and the bundler error; one no_report fault
      with the exception class
    observed: 'exit status 1 and the bundler ''failed to load command: cucumber ...
      Could not find gem'' lines; fault passes:local_run cause no_report error Bundler::GemNotFound
      reach_version 0.80.2'
  - run: same, a cucumber on PATH that prints a LoadError under the home and exits
      1
    exit: 0
    expect: stderr tail shown with the home as ~; no second fault for the same cause
    observed: "'~/reach-work/vault/x.rb:3:in require: cannot load such file -- grokit/advisor
      (LoadError)'; no extra fault event"
  - run: same, a cucumber that sleeps 30 s with RUN_TIMEOUT_S set to 3
    exit: 0
    expect: named as a timeout; one timeout fault
    observed: "'the local run took longer than 3 seconds and was stopped'; fault cause
      timeout"
  evidence:
  - path: out-test.txt
    sha256: 139c1c9c96bfacd8adc1f077f26ef036f57957048fb95dbe79f3c1cda3efb323
    bytes: 810
    kind: file
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.330
    model:
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.1
      edition: standard
      commit: d33cbc1f4d71ecc0bef13c925eb361febbb9a38a
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: 2655d9b102cf511c581f6d40c91791a75f48dca5
    branch: main
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: 6e2c5e970113eaaf360b1f3935aea2142f8c1b425d123b5e442adbf4734d55fc
  digest: 2cb6e7c88a8e818ee99d9dbdf153de8e48fe0bf902813dd8419ed5217a270c35
- id: smk_1f8495cdbc84
  recorded_at: '2026-11-22T11:01:26Z'
  proves:
    feature: gate-path-lookups
  verdict: pass
  summary: 'rEach 0.80.3 (f1992045, on test) through the real reach gate hook in a
    scratch enrolled home: realpath and PowerShell Get-Item and Resolve-Path of the
    student''s own files now pass from the slice and the course root under Claude
    Code and Codex, a root write answers M-WRITE-ROOT with the cd route, and every
    outside lookup, outside read and outside or non-owned write stays refused. Unproven:
    a Windows or macOS host, and real students'' sessions.'
  steps:
  - run: ruby exe/reach gate shell --harness claude-code with Bash realpath <slice>
      from the slice and from the course root, in a scratch enrolled REACH_HOME (f1992045)
    exit: 0
    expect: the lookup of the student's own slice is allowed in both folders
    observed: allow in both; before the fix the course-root run was M-SHELL-BLOCKED
      at gate.rb:1208
  - run: reach gate shell for PowerShell Get-Item and Resolve-Path of the slice README,
      claude-code PowerShell tool and codex (tool and powershell.exe -Command wrapper),
      from slice and root
    exit: 0
    expect: allowed; (Get-Item .).FullName still refused
    observed: all Get-Item and Resolve-Path rows allow; (Get-Item .).FullName M-SHELL-UNMODELED
      in every row
  - run: reach gate shell Set-Content <slice file> x and touch of a slice file from
      the course root
    exit: 2
    expect: still refused, now with M-WRITE-ROOT naming the cd route
    observed: M-WRITE-ROOT for both; from the slice Set-Content of the owned file
      is allowed
  - run: 'controls: realpath, readlink -f, Resolve-Path, Get-Item and gi of paths
      outside the course; Write, Read, cat, Get-Content and Set-Content outside the
      slice or course; Write to a non-owned slice file'
    exit: 2
    expect: every control refused
    observed: M-GATE-OUTSIDE for every outside lookup and read, M-WRITE-OUTSIDE or
      M-WRITE-ROOT for the writes
  evidence:
  - path: ".scratch/smoke/0.80.3/after-case2.out"
    sha256: 70f5f103271b7e5f3bffc27b4391cf0f6180a6a7e305f3747468e97be56c3170
    bytes: 8934
    kind: file
  - path: ".scratch/smoke/0.80.3/after-case3.out"
    sha256: ddbb53242399ae5e5b984d64e2197b47f1991bb8601f82f99df16df41be3756a
    bytes: 8996
    kind: file
  - path: ".scratch/smoke/0.80.3/after-case5.out"
    sha256: '01752558cc0797ee94ec2abc0e8e13d969832984c9ba64a836e96b4b4d572f15'
    bytes: 9225
    kind: file
  - path: ".scratch/smoke/0.80.3/after-case6.out"
    sha256: 7974466f0c82fe10ecb3d5f81694e10885158833584687975d04128725a58c4d
    bytes: 5858
    kind: file
  - path: ".scratch/smoke/0.80.3/drive.rb"
    sha256: ae329fbc240c31560926fbb0b2ac7b697ae1c6f5d933d62b6a36b2cd8375ae6c
    bytes: 1588
    kind: file
  runner:
    kind: agent
    harness: claude
    harness_version:
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.1
      edition: standard
      commit: d33cbc1f4d71ecc0bef13c925eb361febbb9a38a
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: f19920450b6e57df378f5cc17d788c1eda9f38fb
    branch: fix/slice-path-lookup
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: 2cb6e7c88a8e818ee99d9dbdf153de8e48fe0bf902813dd8419ed5217a270c35
  digest: b9b3e8ecdbb5e17c187008336930553d9d365b65b679afd5fe66bb98965709c9
- id: smk_a8252f76c7ee
  recorded_at: '2026-11-22T11:49:58Z'
  proves:
    feature: consent-latest-question
  verdict: pass
  summary: 'rEach 0.80.4 (b8464db9, on test) through Reach::Consent in a scratch enrolled
    home: a later plain yes to an unrelated question no longer authorizes a partial
    submission the student declined in a sentence, with a transcript, recorded replies
    only, or recorded prompts, while a yes right after the question still authorizes
    and a bare no still declines; on 0.80.2 the same sequence authorized it. Unproven:
    a live harness session through the prompt hook.'
  steps:
  - run: Reach::Consent.ask! for submission_partial, then capture of a decline written
      as a sentence starting with no, then capture of a plain yes after an unrelated
      plan question, then take!; at 7e6c3311 (0.80.2 main checkout) and at b8464db9
      (0.80.4), with a transcript, recorded replies only, and recorded prompts
    exit: 0
    expect: 'before: the later yes authorizes the partial submission; after: the sentence
      declines and nothing authorizes it'
    observed: 0.80.2 authorized=true in all three modes; 0.80.4 the sentence is captured
      as no and authorized=false in all three modes
  - run: the same with no first answer, then a plain yes after an unrelated plan question
    exit: 0
    expect: not authorized
    observed: 0.80.2 authorized=true; 0.80.4 authorized=false in all three modes
  - run: 'controls: yes right after the question, and a bare no then a later yes'
    exit: 0
    expect: yes right after the question authorizes; bare no declines
    observed: authorized=true and authorized=false respectively, in all three modes,
      before and after
  - run: Reach::Consent.no? and decline? on a written answer that starts with No,
      a bare no, Yes and a sentence starting with don't
    exit: 0
    expect: no? unchanged for the part recorder; decline? true for the sentences
    observed: no? true only for the bare no; decline? true for all three no-led texts;
      yes? true only for Yes
  evidence:
  - path: ".scratch/smoke/0.80.4/consent-after.out"
    sha256: 5daf3bff51c38387fa406d68409b0d58e8abd64499be58b06d1fb42ed1ce9411
    bytes: 1539
    kind: file
  - path: ".scratch/smoke/0.80.4/consent_drive2.rb"
    sha256: ab3dc534e013ffb0e7518425f90706fbc8ce0807134a9746e432a82a7151aef0
    bytes: 2955
    kind: file
  runner:
    kind: agent
    harness: claude
    harness_version:
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.1
      edition: standard
      commit: d33cbc1f4d71ecc0bef13c925eb361febbb9a38a
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: b8464db9278e1c7e1739161ff85ba308369373fc
    branch: fix/slice-path-lookup
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: b9b3e8ecdbb5e17c187008336930553d9d365b65b679afd5fe66bb98965709c9
  digest: 3a216bcfb1915c38e5feb957caa841e361b593b33196e1bee3ae0f4cafa92b22
- id: smk_46119bd778ff
  recorded_at: '2026-11-22T12:00:26Z'
  proves:
    feature: part-answers-any-course
  verdict: pass
  summary: 'rEach 0.80.5 (88d48482, on test) through Reach::Part in a scratch enrolled
    home: with no current slice for the assignment and an install course id that differs
    from the course the answer was recorded under, the student''s recorded answer
    now reads as answered (0.80.2 read none), while another student''s answer, another
    assignment''s file and a file whose recorded assignment differs stay out. Unproven:
    a student''s real state, and reach submit end to end.'
  steps:
  - run: Reach::Part.stored_answers(A9) in a scratch enrolled home whose install course
      id is CRS101 and which has no current slice for A9, with the student's answer
      q1 in SLICECOURSE-A9.json, another student's answer q2 in the same file, an
      A99 file and a file named for A9 whose recorded assignment is B9; at 7e6c3311
      (0.80.2) and 88d48482 (0.80.5)
    exit: 0
    expect: 'before: no answers; after: only the student''s own q1'
    observed: 0.80.2 keys []; 0.80.5 keys ["q1"]
  evidence:
  - path: ".scratch/smoke/0.80.5/part-after.out"
    sha256: d5563985dd4e75e0881cc0fdf5a26bcd94be0ea8542e299f62477787bc3b5738
    bytes: 189
    kind: file
  - path: ".scratch/smoke/0.80.5/part_drive.rb"
    sha256: a77f8c9b9b9490e2af7bae56a7054f9b3898a9d54709e0ab739cf6194bc211af
    bytes: 1371
    kind: file
  runner:
    kind: agent
    harness: claude
    harness_version:
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.1
      edition: standard
      commit: d33cbc1f4d71ecc0bef13c925eb361febbb9a38a
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: 88d48482944b527efc528b5a584998baf38dd783
    branch: fix/slice-path-lookup
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: 3a216bcfb1915c38e5feb957caa841e361b593b33196e1bee3ae0f4cafa92b22
  digest: d6179da3b2b0c16cf9e4dc2527151fcf09348deb96597ebea15f14ef4d1f0874
- id: smk_04a5d4646d4a
  recorded_at: '2026-11-22T12:20:11Z'
  proves:
    feature: part-recover
  verdict: pass
  summary: 'rEach 0.81.0 (05853cda, on test) in a scratch enrolled home with a stubbed
    in-memory policy: reach part recover, the reach_part MCP tool with recover true
    and Reach::Part restore exactly the answers whose ledger digest matches a local
    spool, archive or split prompt, only after the student''s captured yes, and leave
    wrong-digest, other-student, retired, too-short, no-seq and already-answered questions
    alone; the hint shows in reach part and the submit refusal only while something
    can be restored. Unproven: a student''s real state and a live harness session.'
  steps:
  - run: Reach::Part.recoverable, recover_via_consent!, Consent.capture of a yes,
      recover_via_consent! again, status, recover_hint, Submit require_part! and reach
      part text list, in a scratch enrolled home (assignment A4, course CRS101, stubbed
      in-memory policy of eight questions) on the 0.81.0 tree
    exit: 0
    expect: q_ok (spool), q_arch (archive) and q_two (two-piece prompt) found; wrong
      digest, other student, retired question, too short and no seq skipped; already
      answered untouched; restored after the yes; hint present before and absent after
    observed: found q_ok 15, q_arch 14, q_two 28 words; skipped q_wrong no_transcript,
      q_other other_student, q_gone no_longer_asked, q_short too_short, q_nosess no_seq;
      status after true for exactly q_ok, q_arch, q_two and q_answered; hint in reach
      part and M-SUBMIT-NO-PART before, gone after; third call says nothing to restore
  - run: the same through the MCP reach_part tool with recover true for the question,
      and the CLI reach part recover --slice A4-backend for the stored yes
    exit: 0
    expect: MCP returns needs_confirmation with the question naming the three answers;
      CLI exits 0 and prints the restored questions; three ledger part entries with
      origin recover
    observed: 'needs_confirmation with the three questions, their first words and
      word counts; CLI rc 0, Restored your answers to: Why this design?; What went
      wrong?; Long reflection; ledger n 95-97 origin recover, seq and session null'
  evidence:
  - path: ".scratch/smoke/0.81.0/recover-after.out"
    sha256: 0e50d2e1ad5355301f1b9bd87aab78362ef0b9cf16249c5fb4f930ec2daa5dd4
    bytes: 5888
    kind: file
  - path: ".scratch/smoke/0.81.0/recover-surfaces.out"
    sha256: d226f250507105241289a2bdb50124046160a7321c96f79e93854bbeafd7e5bb
    bytes: 5854
    kind: file
  - path: ".scratch/smoke/0.81.0/recover_drive.rb"
    sha256: a9f43804a107f546c74cf800e8f206052e823fdb50baed55719fa1e28ab00ee7
    bytes: 7912
    kind: file
  - path: ".scratch/smoke/0.81.0/recover_surfaces.rb"
    sha256: efe126c71732d04e42bf44d06e0fc61303b38f3048832525b68723ea7acd21cc
    bytes: 8172
    kind: file
  - path: ".scratch/smoke/0.81.0/run_recover.rb"
    sha256: b547e1f7ba1d502ac124eca49a2e5cd2352e019feeebbadf791cd608f2797005
    bytes: 524
    kind: file
  runner:
    kind: agent
    harness: claude
    harness_version:
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.1
      edition: standard
      commit: d33cbc1f4d71ecc0bef13c925eb361febbb9a38a
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: '05853cda5b2980c18f4ecd8bcd9bcea1b2ced61f'
    branch: fix/slice-path-lookup
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: d6179da3b2b0c16cf9e4dc2527151fcf09348deb96597ebea15f14ef4d1f0874
  digest: 232712fc39d131b066b5c1638cec312ff9fe7d0728f3776113b8bededf946a1e
- id: smk_7e199b3e22a4
  recorded_at: '2026-11-22T14:57:45Z'
  proves:
    feature: windows-roots-fail-closed
  verdict: pass
  summary: 'rEach 0.81.1 from a git archive of v0.81.1 on Linux, Ruby 3.3, Windows
    host forced on: a corrupt config.yml turns store trust off, failed refreshes record
    one fault per cause (windows_roots_export ENOENT, windows_roots_empty), a stand-in
    export writes and dedupes the bundle, tls_issuer_for scrubs invalid bytes. Not
    run on a real Windows machine.'
  steps:
  - run: 'Reach::CaRoots.refresh!(force: true) twice, Windows host forced on, no powershell.exe
      on PATH'
    exit: 0
    expect: failed, one windows_roots_export fault with errno ENOENT
    observed: ":failed twice, one fault (spool and log), exception Errno::ENOENT"
  - run: refresh! with a stand-in powershell.exe printing three certificates and two
      bad rows, then again forced, then unforced
    exit: 0
    expect: written 3, then unchanged, then fresh; apply! points SSL_CERT_FILE at
      the merged bundle
    observed: "[:written, 3], :unchanged, :fresh; roots.pem holds 3 certificates;
      apply! returned the merged file"
  - run: 'enabled? with config.yml ''tls: [unclosed'', then windows_store true, then
      false'
    exit: 0
    expect: a corrupt config turns store trust off
    observed: false (refresh! :disabled), true, false
  - run: refresh! with an empty export and no kit bundle
    exit: 0
    expect: failed with one windows_roots_empty fault
    observed: ":failed, cause windows_roots_empty, 4 fault lines in total (2 causes
      x spool and log)"
  - run: Reach::Client#tls_issuer_for with invalid CN bytes, a normal name, a String
      and nil
    exit: 0
    expect: scrubbed text, the CN, nil, nil, no exception
    observed: Bad??Name, Example Root CA, nil, nil
  evidence:
  - path: report.json
    sha256: 1a61f8d0572957138dae0212f63c100a34cde728bfc99b7368fe52f025d7eab9
    bytes: 1772
    kind: file
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.330
    model:
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-42-generic
    arch: x86_64
    platform: x86_64-linux
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 4.0.6
      platform: x86_64-linux
    polispec:
      version: 0.59.2
      edition: standard
      commit: 25aea6fd344f87e0598533e8293776af685b8b32
      dirty: false
      install: pinned
    rplugin: 1.20.1
    enforce: enforce
  target:
    commit: 43f986e6f2d9f1744c01487c5843dfac335934fd
    branch: main
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: 232712fc39d131b066b5c1638cec312ff9fe7d0728f3776113b8bededf946a1e
  digest: 44b3ab14c0fa8a78d11e64295e48b4469908f34dab832d3b3644f0bae2594e4c
- id: smk_17021332f248
  recorded_at: '2026-11-25T20:37:26Z'
  proves:
    feature: release-gate-agent-records
  verdict: pass
  summary: 'SecurityAuditScan.run and the model-audit diff filter driven on a scratch
    repo: private skips .tellem/ and .specstory/ (one info finding, src/app.rb only,
    audit diff holds only src/app.rb); public scans all three files and the audit
    diff is whole.'
  steps: []
  evidence:
  - path: scan-output.txt
    sha256: c020bf58903d88aa88268bf93dd1adf54f58528925edab8e633027ab78e58799
    bytes: 961
    kind: file
  - path: filter-output.txt
    sha256: d336694fb4d50b5cb2f37a4bc94d0df4c5395a8fc8fc2722218610e3b1ff4ccf
    bytes: 257
    kind: file
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.332
    model:
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-43-generic
    arch: x86_64
    platform: x86_64-linux-gnu
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 3.3.8
      platform: x86_64-linux-gnu
    polispec:
      version: 0.61.0
      edition: standard
      commit: 3563127e60f88a59461f6e9c53ed4fc4e9ef52da
      dirty: false
      install: pinned
    rplugin: 1.20.6
    enforce: enforce
  target:
    commit: 9ea301f86a55263a4fe341123862bf900d9186f9
    branch: main
    dirty: true
    project: reach
    env: dev
    policy_digest: sha256:90f7b8ae98bbe4c1edd2466ebdde5b0f511b746e10d4263c5c5d02403be846e8
  prev: 44b3ab14c0fa8a78d11e64295e48b4469908f34dab832d3b3644f0bae2594e4c
  digest: 71cefc3753a1c56e6bd0e549622b9469619f1397ba6e87e1a66c5a4899d4d87d
- id: smk_28bd7b66d9a8
  recorded_at: '2026-11-29T22:30:56Z'
  proves:
    feature: reach-feature-practice-readme
  verdict: pass
  summary: 'rEach 0.81.3 on test: the shipped and Codex-installed reach-feature skill
    names qualify/kit/practice/README.md in step 1 for a replay panel and in step
    5; the A4 opportunities practice README holds the two labels. Not run: a real
    student agent reading the new step.'
  steps:
  - run: git show origin/test:skills/reach-feature/SKILL.md at 6240c930 (v0.81.3,
      promoted prm_b499fb5eeb58fe0102c2)
    exit: 0
    expect: step 1 names qualify/kit/practice/README.md for a replay panel before
      "Read nothing else"; step 5 names the same file for the practice labels
    observed: line 7 and line 11 carry both sentences
  - run: grep the Codex plugin cache after rplugin install
    exit: 0
    expect: the installed 0.81.3 reach-feature SKILL.md carries the new step 1 line
    observed: "~/.codex/plugins/cache/reach/reach/0.81.3/skills/reach-feature/SKILL.md
      matches"
  - run: read the Practice examples section of Grokit practice/readme/opportunities.a4s1.md,
      the README the kit ships at that path for the A4 opportunities panel
    exit: 0
    expect: the labels the student's agent reported absent are listed
    observed: Saturday Chain Clinic reply with no version, and Saturday Chain Clinic
      reply from version 3
  evidence:
  - path: ".scratch/smoke/0.81.3-practice-readme/output.txt"
    sha256: d5e1e8a07ee3b1814c00271e25783a7e31bc40822f06215ac833691e7de23ec3
    bytes: 1798
    kind: file
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.332
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-44-generic
    arch: x86_64
    platform: x86_64-linux-gnu
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 3.3.8
      platform: x86_64-linux-gnu
    polispec:
      version: 0.61.3
      edition: standard
      commit: 5e76ddd73b786e01482d3a1cbec8e127d2835f12
      dirty: false
      install: pinned
    rplugin: 1.20.6
    enforce: enforce
  target:
    commit: 6240c930edf6982abd2c0ca249354788f675936f
    branch: main
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:ee0111991d01f4410280942cec1e2c99d8f0ff6c95f0f9bf08fc4bc7dc273df6
  prev: 71cefc3753a1c56e6bd0e549622b9469619f1397ba6e87e1a66c5a4899d4d87d
  digest: b210397fa314d80b2b10935621b2b8c7dfb757302537febb0fa64bc9df680538
- id: smk_ea4a7f93c642
  recorded_at: '2026-11-30T01:41:59Z'
  proves:
    feature: passes-local-unable
  verdict: pass
  summary: 'rEach 0.81.4 a3b06dda: reach passes scoring keeps a candidate pickable
    and names the cause when the local Cucumber run cannot start (LoadError), as qualify
    does; a run whose scenarios fail is still hard-zeroed. Real Cucumber and runtime
    kit on Linux; Windows not exercised.'
  steps:
  - run: REACH_HOME=$SCRATCH/smoke/home ruby passes_env.rb <0.81.3 lib> $SCRATCH old  (A4
      workbench.a4s1 kit, real Cucumber 11.1.1 on runtime 4.0.7-r3, Linux)
    exit: 0
    expect: 'baseline: case A (step file requires a feature the kit does not ship)
      crashes at start and is hard-zeroed'
    observed: 'A: local_pass failed hard zero, consistency 0.0, reason ends in three
      rubygems backtrace frames, no cause; B (starting copy, scenarios fail): hard
      zero naming two failing scenarios'
  - run: REACH_HOME=$SCRATCH/smoke/home ruby passes_env.rb <0.81.4 lib> $SCRATCH new
    exit: 0
    expect: case A is not hard-zeroed, scores starting_copy and consistency 1.0, and
      the score names the missing file; case B is still hard-zeroed
    observed: 'A: hard_zero [], unable true, render_score ends with M-PASSES-LOCAL-UNABLE
      naming ''cannot load such file -- grokit/not_shipped_in_kit (LoadError)''; B:
      same hard zero as 0.81.3, ''No candidate can be installed.'''
  evidence:
  - path: ".scratch/smoke/passes-env-failure/old-0.81.3.json"
    sha256: c5a28eb05aa828c22efa631e435cc2dd197d436fceecd3c7bbc3d3ae6e73b616
    bytes: 2118
    kind: log
  - path: ".scratch/smoke/passes-env-failure/new-0.81.4.json"
    sha256: c0d2f5343f967eb94bf4e79755e3be2ece60704015911b4f59f14364d74304c8
    bytes: 2147
    kind: log
  - path: ".scratch/smoke/passes-env-failure/passes_env.rb"
    sha256: 7e612a509eb8f898f47feab26e222cb2b604589217181f2e0f110e5f7f66ac8a
    bytes: 2699
    kind: script
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.332
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-44-generic
    arch: x86_64
    platform: x86_64-linux-gnu
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 3.3.8
      platform: x86_64-linux-gnu
    polispec:
      version: 0.61.3
      edition: standard
      commit: 5e76ddd73b786e01482d3a1cbec8e127d2835f12
      dirty: false
      install: pinned
    rplugin: 1.20.6
    enforce: enforce
  target:
    commit: a3b06ddae75594f3aece4714b58b0b346ed938d5
    branch: fix/passes-env-failure
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:ee0111991d01f4410280942cec1e2c99d8f0ff6c95f0f9bf08fc4bc7dc273df6
  prev: b210397fa314d80b2b10935621b2b8c7dfb757302537febb0fa64bc9df680538
  digest: 0e4fb8adde65b95d715cd4625d46462c874ec099fb682806e39d8da2b50204f6
- id: smk_1dbdefd16d71
  recorded_at: '2026-11-30T02:31:52Z'
  proves:
    feature: passes-missing-feature
  verdict: pass
  summary: 'rEach 0.81.5 0e6a8fa5: a passes local run that cannot start files a passes:local_run
    fault naming the missing file (missing_feature, wire 2026-11-29a) with an unchanged
    fault_id, and Teach 0.139.2 accepts it. Real Cucumber and runtime kit on Linux;
    Windows and delivery to a running Teach not exercised.'
  steps:
  - run: REACH_HOME=$SCRATCH/smoke/home5 ruby passes_env.rb <0.81.5 lib> $SCRATCH
      v815  (A4 workbench.a4s1 kit, real Cucumber 11.1.1 on runtime 4.0.7-r3, Linux)
    exit: 0
    expect: the LoadError run keeps the candidate pickable and the spooled passes:local_run
      fault carries missing_feature with an unchanged fault_id
    observed: 'A: hard_zero [], local_unable names ''cannot load such file -- grokit/not_shipped_in_kit
      (LoadError)''; B still hard-zeroed; spooled fault fields where passes:local_run,
      cause no_report, exit 2, error LoadError, missing_feature grokit/not_shipped_in_kit,
      fault_id dc24f749e2710fec, reach_version 0.81.5'
  - run: Reach::Passes.missing_feature on six stderr lines
    exit: 0
    expect: a course feature kept whole, an absolute or .. path cut to its last segment,
      a native library named by file, unsafe or absent text dropped
    observed: grokit/workbench/behaviours/disable_unauthorized; foo; openssl.so; passwd;
      nil for grokit/$(rm); nil for a line with no load error
  - run: Teach 0.139.2 (82bb5c25) DebugEvents.validate_batch! on the spooled event
    exit: 0
    expect: Teach accepts the new field under the re-pinned wire
    observed: accepted; Teach::Wire.digest eb2060d9 equals this release's specs/wire.yml
      (Teach smoke smk_20e3c411b8b3)
  evidence:
  - path: ".scratch/smoke/passes-missing-feature/fault-event.jsonl"
    sha256: 6712eed80591e20454798f47318ecf6d9ffe0b49a8aee882e697c3940746b753
    bytes: 458
    kind: log
  - path: ".scratch/smoke/passes-missing-feature/score-0.81.5.json"
    sha256: c0d2f5343f967eb94bf4e79755e3be2ece60704015911b4f59f14364d74304c8
    bytes: 2147
    kind: log
  - path: ".scratch/smoke/passes-missing-feature/passes_env.rb"
    sha256: 7e612a509eb8f898f47feab26e222cb2b604589217181f2e0f110e5f7f66ac8a
    bytes: 2699
    kind: script
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.332
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-44-generic
    arch: x86_64
    platform: x86_64-linux-gnu
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 3.3.8
      platform: x86_64-linux-gnu
    polispec:
      version: 0.61.3
      edition: standard
      commit: 5e76ddd73b786e01482d3a1cbec8e127d2835f12
      dirty: false
      install: pinned
    rplugin: 1.20.6
    enforce: enforce
  target:
    commit: 0e6a8fa5ece5af2f90a6fc9fa0aa40e4b795d488
    branch: fix/passes-missing-feature
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:ee0111991d01f4410280942cec1e2c99d8f0ff6c95f0f9bf08fc4bc7dc273df6
  prev: 0e4fb8adde65b95d715cd4625d46462c874ec099fb682806e39d8da2b50204f6
  digest: 4ef2acbdd6278df37475c9a764b83bd254608f241ce4ee408ff0ad12d6f24120
- id: smk_c690c9e5139a
  recorded_at: '2026-11-30T02:53:44Z'
  proves:
    feature: scan-smoke-evidence-paths
  verdict: pass
  summary: 'SEC-SCAN''s entropy check clears a relative evidence path on a SMOKE-TESTS.md
    path line and still flags secret-shaped values on that line, other keys, other
    files and code; on Teach v0.139.2 to 05ef1204 the old scan reproduces the gate''s
    SMOKE-TESTS.md:692 finding and the new one reports none. Unproven: a gated push
    end to end.'
  steps:
  - run: 'ruby drive.rb tools/security_audit/scan.rb <scratch repo> on 553d8c1d: one
      commit adding ledger evidence lines, secret-shaped values on and off evidence
      lines, the same evidence line in docs/, and a code constant; SecurityAuditScan.run,
      private'
    exit: 0
    expect: only the relative evidence path on a SMOKE-TESTS.md path line clears;
      every secret-shaped value stays flagged
    observed: 'evidence path clear; 44-character token, slashed base64, .. path, observed:
      value, docs/ copy and code constant FLAGGED (6 entropy findings)'
  - run: the same drive.rb with the 0.81.5 scan.rb from origin/main
    exit: 0
    expect: the old scan also flags the evidence path
    observed: evidence path FLAGGED; 7 entropy findings
  - run: SecurityAuditScan.run over the Teach range v0.139.2 to 05ef1204 with the
      new and the old scan
    exit: 0
    expect: old reproduces the gate's high finding; new reports none
    observed: 'old: high entropy SMOKE-TESTS.md 692; new: count 0'
  - run: SecurityAuditScan.run over rEach v0.81.5 to 553d8c1d, public
    exit: 0
    expect: this release's own diff is clean
    observed: count 0
  evidence:
  - path: ".scratch/smoke/scan-evidence/cases.txt"
    sha256: cc24766268de7b98b1301a54dec3f26d169edb23dd900f5389e39d7c8f624511
    bytes: 1342
    kind: log
  - path: ".scratch/smoke/scan-evidence/teach-range.txt"
    sha256: 25184b6ead2e4f154ddc38b03cb1f7067b7997fca03266e4341b9bd06c190277
    bytes: 91
    kind: log
  - path: ".scratch/smoke/scan-evidence/drive.rb"
    sha256: c1f2704ff707617c76226c618341042e1ca24025774c0e8c7001598910cfde5b
    bytes: 1951
    kind: script
  runner:
    kind: agent
    harness: claude
    harness_version:
    model: claude-opus-5-5
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-44-generic
    arch: x86_64
    platform: x86_64-linux-gnu
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 3.3.8
      platform: x86_64-linux-gnu
    polispec:
      version: 0.61.3
      edition: standard
      commit: 5e76ddd73b786e01482d3a1cbec8e127d2835f12
      dirty: false
      install: pinned
    rplugin: 1.20.6
    enforce: enforce
  target:
    commit: 553d8c1daf4ca799a2a85596146e74582d921821
    branch: fix/scan-smoke-evidence-paths
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:ee0111991d01f4410280942cec1e2c99d8f0ff6c95f0f9bf08fc4bc7dc273df6
  prev: 4ef2acbdd6278df37475c9a764b83bd254608f241ce4ee408ff0ad12d6f24120
  digest: 752610df2b9c1a5f91303ab94a1bbdfcba48c85c2faaaa71596cc695f7c0b5de
- id: smk_d5f91196090d
  recorded_at: '2026-11-30T13:48:58Z'
  proves:
    feature: grade-build-notes
  verdict: pass
  summary: 'rEach 0.82.0 8618def3: build_notes on a panel grade receipt render as
    at most five note lines under the graded line with an unchanged first line, verify
    and acknowledge with the field signed, and rEach 0.81.6 ignores them (real Reach::Receipts
    code, throwaway key)'
  steps:
  - run: ruby -I lib verify.rb on rEach 0.82.0 (8618def3), receipts signed with a
      throwaway RSA key through Reach::Crypto.sign_pss over canonical JSON, calling
      Reach::Receipts.message_for, Receipts.verify!, Receipts.store and ReceiptAcks.record
    exit: 0
    expect: absent, empty, nil and non-list build_notes read as before; notes show
      at most five lines with a count of the rest; the signature and the acknowledgment
      digest cover the field
    observed: absent, [], nil and non-list give the graded line only; seven notes
      give the header, five lines and 'and 2 more.'; five notes no count line; a note
      with no line shows file and message; verify! accepts, a tampered copy is refused,
      the ack digest equals the canonical JSON digest and includes build_notes
  - run: the same script with -I pointing at a git archive of rEach 0.81.6
    exit: 0
    expect: an older rEach ignores build_notes
    observed: every case shows the same graded first line and no notes
  evidence:
  - path: ".scratch/smoke/0.82.0-build-notes/verify-primary.log"
    sha256: 19ed1af876de17e5ac6d7ee7a6ccd694c85a1d6e2d0c60e26db39eb328fa4fd9
    bytes: 1594
    kind: file
  - path: ".scratch/smoke/0.82.0-build-notes/verify-old.log"
    sha256: 07fb9f4aae2abe10a5be9614050064f7544a0f40acc26916e6fbec542ec4d605
    bytes: 976
    kind: file
  runner:
    kind: agent
    harness: claude-code
    harness_version: 2.1.332
    model:
    effort:
  runtime:
    os:
      id: ubuntu
      name: Ubuntu
      version: '26.04'
    kernel: 7.0.0-44-generic
    arch: x86_64
    platform: x86_64-linux-gnu
    container: false
    wsl: false
    tz: PST
    locale: en_US.UTF-8
    ruby:
      engine: ruby
      version: 3.3.8
      platform: x86_64-linux-gnu
    polispec:
      version: 0.61.3
      edition: standard
      commit: 5e76ddd73b786e01482d3a1cbec8e127d2835f12
      dirty: false
      install: pinned
    rplugin: 1.20.6
    enforce: enforce
  target:
    commit: 8618def35edea103a4310944801d2e077cebd08a
    branch: feat/grade-build-notes
    dirty: false
    project: reach
    env: dev
    policy_digest: sha256:ee0111991d01f4410280942cec1e2c99d8f0ff6c95f0f9bf08fc4bc7dc273df6
  prev: 752610df2b9c1a5f91303ab94a1bbdfcba48c85c2faaaa71596cc695f7c0b5de
  digest: 243e80fdbade85e412c7dd61a665aa2cda06e4124945b92bbf377d473daaa2bc
```
