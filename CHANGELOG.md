# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.11.0] - 2026-12-01

### 📦 Other
- chore(deps): bump gradle-wrapper from 9.8.2 to 9.9.3 (#123) (163001a)
- chore(deps): bump ksp from 2.3.12 to 2.3.14 (#121) (44bee8a)
- chore(deps): bump com.diffplug.spotless from 8.10.4 to 8.11.0 (#120) (5e46ad2)
- chore(deps): bump com.android.kotlin.multiplatform.library (#119) (05cf268)
- chore(deps): bump io.github.anschnapp.mutflow from 1.7.0 to 1.7.1 (#118) (a5559ff)
- chore(deps): bump com.android.kotlin.multiplatform.library (#117) (a6d8323)
- chore(deps): bump org.jetbrains.kotlinx:kotlinx-serialization-json (#116) (fe97125)
- chore(deps): bump gradle-wrapper from 9.8.1 to 9.8.2 (#115) (c9ed101)
- docs(tracker): resolve ticket 14 and the finished wayfinder maps (#114) (9140012)
- fix(docs): keep the development role under nested headings (#111) (c6c4464)

## [0.10.0] - 2026-10-19

### 📦 Other
- docs: keep version text true across releases (#109) (cb71d83)
- perf(runtime): faster bit reads; triage stale tickets (#108) (0690124)
- chore(deps): bump gradle-wrapper from 9.8.0 to 9.8.1 (#107) (36e5dd8)
- refactor: apply review optimizations and gate on 100% mutation testing (#106) (5294956)

## [0.9.0] - 2026-10-18

### 🐛 Fixes
- fix: prevent physical iOS test launch watchdogs (#103) (529dedd)
- fix: harden validation and optimize repeat indexing (#99) (ed7218c)
- fix: preserve documentation version roles across release cycles (b068bf9)
- fix: correct nested-write bounds and align TestKit versions (442a53a)

### 📦 Other
- perf: optimize aligned fixed-repeat count decoding (#102) (465cb86)
- perf: add generated-holder benchmarks and device validation (#101) (6115b87)
- perf: add generated-holder benchmarks and device evidence (daa069b)
- perf: index fixed repeats by sparse checkpoints (5eb6832)
- perf: establish controlled JVM and Native repeat baselines (0d242ca)
- Merge pull request #98 from trancee/dependabot/gradle/io.github.anschnapp.mutflow-1.7.0 (07a147e)
- Merge branch 'main' into dependabot/gradle/io.github.anschnapp.mutflow-1.7.0 (71190d6)
- Merge pull request #97 from trancee/dependabot/gradle/com.diffplug.spotless-8.10.4 (12a4d32)
- Merge branch 'main' into dependabot/gradle/com.diffplug.spotless-8.10.4 (5555e32)
- Merge pull request #96 from trancee/dependabot/gradle/jvm-2.4.21 (0084cd7)
- Merge branch 'main' into dependabot/gradle/jvm-2.4.21 (c6766b6)
- Merge pull request #95 from trancee/dependabot/gradle/plugin.serialization-2.4.21 (b003192)
- Merge pull request #94 from trancee/dependabot/gradle/kotlin-2.4.21 (c092327)
- chore(deps): bump io.github.anschnapp.mutflow from 1.6.2 to 1.7.0 (2ac51f0)
- chore(deps): bump com.diffplug.spotless from 8.10.3 to 8.10.4 (f248b70)
- chore(deps): bump jvm from 2.4.20 to 2.4.21 (4f81553)
- chore(deps): bump plugin.serialization from 2.4.20 to 2.4.21 (7c28618)
- chore(deps): bump kotlin from 2.4.20 to 2.4.21 (fb7b731)
- Merge pull request #93 from trancee/dependabot/gradle/io.github.anschnapp.mutflow-1.6.2 (6a9973a)
- chore(deps): bump io.github.anschnapp.mutflow from 1.6.1 to 1.6.2 (62e8397)
- Merge pull request #92 from trancee/release/next-snapshot-0.9.0-SNAPSHOT (d153fa8)

## [0.8.0] - 2026-10-07

### ✨ Features
- feat: add release readiness gates (396cbf2)
- feat: add checked caller-owned codec API (3d5e236)

### 🐛 Fixes
- fix: exclude exception assertions from Power-Assert (8ce6fdd)
- fix: avoid Native allocation in unsigned validation (5989ac2)
- fix: avoid Native allocation in unsigned cursor writes (bf0026c)
- fix: log Android device before test setup (3a212bb)
- fix: use trusted commit for release validation (9ede274)
- fix: address codec generator and cursor findings (4f0f403)

### 📦 Other
- Merge pull request #91 from trancee/fix/power-assert-exception-diagnostics (f1202ba)
- Merge pull request #90 from trancee/docs/reconcile-release-readiness-evidence (438e34f)
- docs: update release readiness evidence (20a683e)
- test: verify envelope payload remains borrowed (0bd2a5e)
- ci: add consumer documentation quality gates (9f94134)
- docs: reconcile release readiness audit evidence (a11eaad)
- Merge pull request #89 from trancee/feat/release-readiness-gates (2506dfd)
- docs: record release-optimized Native allocation evidence (472b3b5)
- test: link release-optimized Native test binaries (50768be)
- test: run Native allocation probes on iOS and add device runner (c817695)
- docs: record physical iOS device test evidence (5919dbe)
- docs: record Android Native cursor allocation results (a88b5e4)
- test: isolate Native unsigned validation allocation (ab95a77)
- test: isolate Native ULong cursor allocations (c245943)
- test: cover unsigned cursor writer branches (2e1617d)
- test: isolate Native cursor unsigned write allocation (73c1f01)
- test: probe caller-owned cursor allocations on Native (be87a93)
- docs: record strict Android Native probe repeatability (b163433)
- test: reject Native allocation deltas above baseline (ef97610)
- docs: record Android Native allocation probe results (042a0f6)
- test: measure Native telemetry allocation samples (a948f1a)
- test: isolate Native allocation probes from caller roots (cac4a80)
- test: probe Kotlin Native GC allocation counters (4152f9b)
- docs: clarify Android Native allocation evidence (89a1d5a)
- docs: clarify iOS device signing blocker (598629c)
- docs: record verified Android Native device run (b5848d4)
- ci: record Android Native device test proof (f3bb4ae)
- ci: publish Android Native device test artifact (856284c)
- docs: record release gate verification (0d52215)
- ci: rerun release readiness gates (a356ce3)
- test: complete release readiness gates (55354cc)
- Merge pull request #88 from trancee/feat/macos-ios-simulator-ci (d1713e7)
- chore(gradle): enable parallel sync for Gradle 9.4+ (0baa590)
- ci: run iOS Simulator runtime tests on macOS (5ee400e)
- Merge pull request #86 from trancee/feat/kompact-initial-release-audit (add1801)
- docs: refresh mutation disposition evidence (bd7bc53)
- test: name mutation adapters descriptively (194ec8b)
- test: complete JVM mutation testing audit (d86f2ca)
- refactor: reuse scalar holder validation (9889265)
- docs: finalize initial release roadmap (2d84072)
- docs: chart initial release audit (25d6664)

## [0.7.0] - 2026-10-04

### ✨ Features
- feat(mutation-testing): update Kompact integration to MutFlow 1.6.1 (e1458ac)

### 📦 Other
- Merge pull request #83 from trancee/release/ongoing (72cc28f)
- Merge pull request #84 from trancee/feat/kompact-mutflow-1.6.1 (a1e9cfc)
- docs: align guides with published 0.6.1 release (d199b5b)
- Merge pull request #82 from trancee/feat/kompact-mutflow-1.6.1 (4c05ca4)

## [0.6.1] - 2026-10-04

### 📦 Other
- Merge pull request #80 from trancee/release/ongoing (65ea349)
- Merge pull request #75 from trancee/dependabot/gradle/co.touchlab.skie-0.10.15 (4b98b77)
- Merge branch 'main' into dependabot/gradle/co.touchlab.skie-0.10.15 (9ef120c)
- Merge pull request #74 from trancee/dependabot/gradle/com.diffplug.spotless-8.10.3 (99a541e)
- Merge branch 'main' into dependabot/gradle/com.diffplug.spotless-8.10.3 (21b8647)
- Merge branch 'main' into dependabot/gradle/co.touchlab.skie-0.10.15 (4740288)
- Merge pull request #73 from trancee/dependabot/gradle/org.jetbrains.kotlinx.kover-0.9.11 (36f25c8)
- chore(deps): bump org.jetbrains.kotlinx.kover from 0.9.9 to 0.9.11 (f9b552a)
- chore(deps): bump com.diffplug.spotless from 8.10.2 to 8.10.3 (68381e1)
- chore(deps): bump co.touchlab.skie from 0.10.14 to 0.10.15 (cff4539)
- Merge pull request #72 from trancee/dependabot/gradle/gradle-wrapper-9.8.0 (02fd80f)
- chore(deps): bump gradle-wrapper from 9.7.1 to 9.8.0 (c51ab5f)
- docs: require docs alignment before PRs (#79) (e3b96db)

## [0.6.0] - 2026-10-04

### ✨ Features
- feat(mutation-testing): add JVM-only Kompact evaluation setup (#76) (b10f049)

## [0.5.0] - 2026-10-02

### ✨ Features
- feat: add generated sequential framed views (#70) (545f965)

## [0.4.0] - 2026-09-27

### ⚠️ Breaking
- fix!: harden codecs and preserve full-width results (#67) (9d7d3b6)

## [0.3.0] - 2026-09-25

### ✨ Features
- feat(ksp+kompact): add androidNativeArm64 target + kompact.generate=androidArm64 mode (#63) (6a8009a)

### 📦 Other
- fix(kover): exclude vulnerable freemarker transitive from plugin classpath (#66) (6c6af6f)
- fix(dependabot): ignore unresolved freemarker buildscript transitive (#64) (10015ee)

## [0.2.0] - 2026-09-25

### ✨ Features
- feat(ksp+kompact): ADR-0006 — immutable default views + opt-in Mutable sibling (slices 1-5) (#61) (737d5c0)

### 📦 Other
- refactor(runtime): collapse Byte/Short onto IntResult (≤32-bit-int value shape) (#60) (598948b)
- wayfinder: Kompact v1.0 implementation plan + v1-shape decisions (ADR-0005/0006/0003) (#58) (c6a4280)
- chore(deps): bump com.android.kotlin.multiplatform.library (#59) (8f81095)
- docs(adr): triage external code review into ADRs and spec tickets (#56) (87dfe9a)

## [0.1.7] - 2026-09-17

### 🐛 Fixes
- fix: KSP option handling, release-script idempotency, and docs link/anchor audit (#54) (0494cc1)

## [0.1.6] - 2026-09-17

### 🐛 Fixes
- fix: mark generated value-class companion object as 'actual' (#51) (5639d1a)

### 📦 Other
- fix(ksp): emit model raw backing field as primary-constructor val (defect #3) (#48) (3c24aa3)
- Merge branch 'main' of https://github.com/trancee/kompact (143ee28)
- fix(ci): use packages input for setup-android@v4 in release-publish workflow (ce203a3)
- chore(deps): bump ksp from 2.3.10 to 2.3.12 (#45) (29d963f)
- fix(deps): ignore kotlin-gradle-plugin in Dependabot config (dbaf3fd)
- fix(ci): use packages input for setup-android@v4 on macOS (b398167)
- fix(ksp): restore 100% kover coverage after round-safety refactor (f6ae98e)
- fix(ksp): round-safety + KMP expect/actual split via kompact.generate mode (b11a1b4)
- fix(ksp): compile against KSP 2.3.10 for cross-version compatibility (826578c)
- fix(ksp): correct KSP 2.x service file path for provider discovery (5d34fdd)
- Merge branch 'main' of https://github.com/trancee/kompact (994c5e5)

### ✨ Features
- feat: Kompact v1 — KMP bit-packing serializer, KSP processor, release automation, full docs (2571014)

### 📦 Other
- Release: 0.1.0 (fabda1b)
- ci: re-trigger release-pr.yml after persist-credentials fix (06666fb)
- Merge branch 'main' of https://github.com/trancee/kompact (071e46a)
- fix(release): persist-credentials: false so PAT push isn't overridden by GITHUB_TOKEN credential helper (a08295e)
- Release: 0.1.0 (b3e269e)
- Merge branch 'main' of https://github.com/trancee/kompact (d4dd725)
- fix(release): use git reset --hard origin/main in sync path instead of ff-only merge (b08718a)
- fix(release): use git reset --hard origin/main in sync path instead of ff-only merge (b406053)
- fix(release): generate CHANGELOG.md after checkout to avoid uncommitted-file conflict (3b50b5a)
- ci: trigger release-pr.yml with RELEASE_PAT set (8530021)
- fix(release): fix SIGPIPE in _get_bump_type + set git identity in release-pr.yml (27a836e)
- ci: re-trigger release-pr.yml (tag cleanup confirmed) (d6e820e)
- ci(release): re-trigger release-pr.yml after v0.0.1 tag cleanup (1f10554)
- fix(release): RELEASE_PAT repo-level secret + extract_next_snap fix (7c1f65f)
- Release: 0.1.0 (ae1eb94)
- Create dependabot.yml (05bb6e6)
- Merge pull request #29 from trancee/alert-autofix-1 (1707ea8)
- Potential fix for code scanning alert no. 1: Workflow does not contain permissions (8e13810)
- ci: add regen-goldens manual workflow (macOS apiDump) (ea33833)
- Merge pull request #22 from trancee/decision/descriptor-compatibility (4d02cc4)
- docs: define schema compatibility contract (2b8ea45)
- docs: define schema compatibility contract (2e4a8c4)
- Merge pull request #21 from trancee/decision/gradle-architecture (69a7bb9)
- docs: define Gradle generation architecture (216e8e5)
- Merge pull request #20 from trancee/decision/performance-budgets (82b4c50)
- docs: define performance budgets (bebb5d7)
- Merge pull request #19 from trancee/decision/conformance-contract (0f795f5)
- docs: define conformance and compatibility gates (98344a8)
- Merge pull request #18 from trancee/decision/validation-contract (18eb01d)
- docs: define validation and error contracts (5e7462f)
- Merge pull request #17 from trancee/decision/c99-interface (3e493dd)
- docs: define generated C99 interface (479c6a2)
- Merge pull request #16 from trancee/decision/kotlin-interface (b7c1e39)
- docs: define generated Kotlin interface (cc1dc6d)
- Merge pull request #15 from trancee/spec/kompact-v1-decisions (8d92923)
- docs: record allocation measurement research (d320824)
- docs: pin KSP research sources (f2d10a9)
- docs: record KSP KMP generation research (ba1c0bd)
- docs: define fixed aggregate layouts (8168243)
- docs: define envelope identity semantics (13fbcb3)
- docs: define scalar wire format (4d01a69)
- Merge pull request #12 from trancee/docs/add-project-readme (94bbcdd)
- docs: add project readme (90586e6)
- initial commit (29af49a)


### ✨ Features
- feat: Kompact v1 — KMP bit-packing serializer, KSP processor, release automation, full docs (2571014)

### 📦 Other
- ci: re-trigger release-pr.yml after persist-credentials fix (06666fb)
- Merge branch 'main' of https://github.com/trancee/kompact (071e46a)
- fix(release): persist-credentials: false so PAT push isn't overridden by GITHUB_TOKEN credential helper (a08295e)
- Release: 0.1.0 (b3e269e)
- Merge branch 'main' of https://github.com/trancee/kompact (d4dd725)
- fix(release): use git reset --hard origin/main in sync path instead of ff-only merge (b08718a)
- fix(release): use git reset --hard origin/main in sync path instead of ff-only merge (b406053)
- fix(release): generate CHANGELOG.md after checkout to avoid uncommitted-file conflict (3b50b5a)
- ci: trigger release-pr.yml with RELEASE_PAT set (8530021)
- fix(release): fix SIGPIPE in _get_bump_type + set git identity in release-pr.yml (27a836e)
- ci: re-trigger release-pr.yml (tag cleanup confirmed) (d6e820e)
- ci(release): re-trigger release-pr.yml after v0.0.1 tag cleanup (1f10554)
- fix(release): RELEASE_PAT repo-level secret + extract_next_snap fix (7c1f65f)
- Release: 0.1.0 (ae1eb94)
- Create dependabot.yml (05bb6e6)
- Merge pull request #29 from trancee/alert-autofix-1 (1707ea8)
- Potential fix for code scanning alert no. 1: Workflow does not contain permissions (8e13810)
- ci: add regen-goldens manual workflow (macOS apiDump) (ea33833)
- Merge pull request #22 from trancee/decision/descriptor-compatibility (4d02cc4)
- docs: define schema compatibility contract (2b8ea45)
- docs: define schema compatibility contract (2e4a8c4)
- Merge pull request #21 from trancee/decision/gradle-architecture (69a7bb9)
- docs: define Gradle generation architecture (216e8e5)
- Merge pull request #20 from trancee/decision/performance-budgets (82b4c50)
- docs: define performance budgets (bebb5d7)
- Merge pull request #19 from trancee/decision/conformance-contract (0f795f5)
- docs: define conformance and compatibility gates (98344a8)
- Merge pull request #18 from trancee/decision/validation-contract (18eb01d)
- docs: define validation and error contracts (5e7462f)
- Merge pull request #17 from trancee/decision/c99-interface (3e493dd)
- docs: define generated C99 interface (479c6a2)
- Merge pull request #16 from trancee/decision/kotlin-interface (b7c1e39)
- docs: define generated Kotlin interface (cc1dc6d)
- Merge pull request #15 from trancee/spec/kompact-v1-decisions (8d92923)
- docs: record allocation measurement research (d320824)
- docs: pin KSP research sources (f2d10a9)
- docs: record KSP KMP generation research (ba1c0bd)
- docs: define fixed aggregate layouts (8168243)
- docs: define envelope identity semantics (13fbcb3)
- docs: define scalar wire format (4d01a69)
- Merge pull request #12 from trancee/docs/add-project-readme (94bbcdd)
- docs: add project readme (90586e6)
- initial commit (29af49a)


### ✨ Features
- feat: Kompact v1 — KMP bit-packing serializer, KSP processor, release automation, full docs (2571014)

### 📦 Other
- Merge branch 'main' of https://github.com/trancee/kompact (d4dd725)
- fix(release): use git reset --hard origin/main in sync path instead of ff-only merge (b08718a)
- fix(release): use git reset --hard origin/main in sync path instead of ff-only merge (b406053)
- fix(release): generate CHANGELOG.md after checkout to avoid uncommitted-file conflict (3b50b5a)
- ci: trigger release-pr.yml with RELEASE_PAT set (8530021)
- fix(release): fix SIGPIPE in _get_bump_type + set git identity in release-pr.yml (27a836e)
- ci: re-trigger release-pr.yml (tag cleanup confirmed) (d6e820e)
- ci(release): re-trigger release-pr.yml after v0.0.1 tag cleanup (1f10554)
- fix(release): RELEASE_PAT repo-level secret + extract_next_snap fix (7c1f65f)
- Release: 0.1.0 (ae1eb94)
- Create dependabot.yml (05bb6e6)
- Merge pull request #29 from trancee/alert-autofix-1 (1707ea8)
- Potential fix for code scanning alert no. 1: Workflow does not contain permissions (8e13810)
- ci: add regen-goldens manual workflow (macOS apiDump) (ea33833)
- Merge pull request #22 from trancee/decision/descriptor-compatibility (4d02cc4)
- docs: define schema compatibility contract (2b8ea45)
- docs: define schema compatibility contract (2e4a8c4)
- Merge pull request #21 from trancee/decision/gradle-architecture (69a7bb9)
- docs: define Gradle generation architecture (216e8e5)
- Merge pull request #20 from trancee/decision/performance-budgets (82b4c50)
- docs: define performance budgets (bebb5d7)
- Merge pull request #19 from trancee/decision/conformance-contract (0f795f5)
- docs: define conformance and compatibility gates (98344a8)
- Merge pull request #18 from trancee/decision/validation-contract (18eb01d)
- docs: define validation and error contracts (5e7462f)
- Merge pull request #17 from trancee/decision/c99-interface (3e493dd)
- docs: define generated C99 interface (479c6a2)
- Merge pull request #16 from trancee/decision/kotlin-interface (b7c1e39)
- docs: define generated Kotlin interface (cc1dc6d)
- Merge pull request #15 from trancee/spec/kompact-v1-decisions (8d92923)
- docs: record allocation measurement research (d320824)
- docs: pin KSP research sources (f2d10a9)
- docs: record KSP KMP generation research (ba1c0bd)
- docs: define fixed aggregate layouts (8168243)
- docs: define envelope identity semantics (13fbcb3)
- docs: define scalar wire format (4d01a69)
- Merge pull request #12 from trancee/docs/add-project-readme (94bbcdd)
- docs: add project readme (90586e6)
- initial commit (29af49a)


### ✨ Features
- feat: Kompact v1 — KMP bit-packing serializer, KSP processor, release automation, full docs (2571014)

### 📦 Other
- Create dependabot.yml (05bb6e6)
- Merge pull request #29 from trancee/alert-autofix-1 (1707ea8)
- Potential fix for code scanning alert no. 1: Workflow does not contain permissions (8e13810)
- ci: add regen-goldens manual workflow (macOS apiDump) (ea33833)
- Merge pull request #22 from trancee/decision/descriptor-compatibility (4d02cc4)
- docs: define schema compatibility contract (2b8ea45)
- docs: define schema compatibility contract (2e4a8c4)
- Merge pull request #21 from trancee/decision/gradle-architecture (69a7bb9)
- docs: define Gradle generation architecture (216e8e5)
- Merge pull request #20 from trancee/decision/performance-budgets (82b4c50)
- docs: define performance budgets (bebb5d7)
- Merge pull request #19 from trancee/decision/conformance-contract (0f795f5)
- docs: define conformance and compatibility gates (98344a8)
- Merge pull request #18 from trancee/decision/validation-contract (18eb01d)
- docs: define validation and error contracts (5e7462f)
- Merge pull request #17 from trancee/decision/c99-interface (3e493dd)
- docs: define generated C99 interface (479c6a2)
- Merge pull request #16 from trancee/decision/kotlin-interface (b7c1e39)
- docs: define generated Kotlin interface (cc1dc6d)
- Merge pull request #15 from trancee/spec/kompact-v1-decisions (8d92923)
- docs: record allocation measurement research (d320824)
- docs: pin KSP research sources (f2d10a9)
- docs: record KSP KMP generation research (ba1c0bd)
- docs: define fixed aggregate layouts (8168243)
- docs: define envelope identity semantics (13fbcb3)
- docs: define scalar wire format (4d01a69)
- Merge pull request #12 from trancee/docs/add-project-readme (94bbcdd)
- docs: add project readme (90586e6)
- initial commit (29af49a)
