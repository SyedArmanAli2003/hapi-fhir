# Handoff: plain-server `_include` selection (hapi-fhir)

Running log for the Olympus task built on hapi-fhir. Stage: **local build complete; platform steps not run** (see "Blocked").

## Identity

- Repository: https://github.com/hapifhir/hapi-fhir
- Pin: `5242353290434f5574c0b27d4a225284666bbc85`
- Seed: a spec gap with no GitHub issue. The plain RESTful server's include selection does not follow the FHIR R4 search section "Including other resources in result".
- Category: bugfix. Language: Java (Maven, JDK 17 target).
- Workspace: `olympus/plain-server-include/`. `repo` is a symlink to a detached worktree at the pin. Reference changes there are uncommitted.
- Problem ID: none. The platform was not reached from this session.

## Deliverables (sha256)

| File | sha256 |
| --- | --- |
| deliverables/test.patch | `f251956dbe006f0f1801d7cbd3f2f3e049ec474fd9a93146aa867dec81e8d9b6` |
| deliverables/solution.patch | `ba07234d8dfa58770c317023d526771fb110ce0e9ccafb9375bcc1d1e0bc11d9` |
| deliverables/Description.md | `c393bdf6f9b6850ba3cfa1c0b76e544e365b41209c0ce0606e0c4df7b23d6717` (347 words) |
| deliverables/Dockerfile | `9b51640927f6c3201cd7f4600283783780b2085a5fed9baa0d6618bad6bb8d2b` |
| deliverables/metadata.md | `405d9582f162282553eeb35d73a444582a012251d6db685e16a99d88a9b3a90e` |

### Contents

- `solution.patch`: 11 production files, +282/-485.
  - `ResourceReferenceInfo` does spec-shaped value matching.
  - `BundleInclusionRule.findIncludedResources` is the shared walk.
  - All 7 bundle factories delegate to the walk.
  - `RestfulServerUtils.createPagingLink` writes `_include:iterate`.
  - `PageMethodBinding` reads `_include:iterate` and `_include:recurse`.
- `test.patch` adds 8 hash-suffixed test classes (40 tests) and `test.sh`.
  - `new` mode runs 7 `IncludeSelection*` classes, 38 tests: R4 has 26; R5, R4B, DSTU3, DSTU2.1, hl7org-DSTU2 and DSTU2 have 2 each. Every one is red at the pin.
  - `IncludeIdentityR4a7c3e19fTest` (2 tests) runs in `base` mode. The pin already behaves correctly here, so these are regression guards: a rewrite that dedupes on the raw id value (FP mutant w10) fails them. They are kept out of `new` because they are green at the pin.
  - It contains no comments and touches new paths only (`patchscope` OK).
- `test.sh`:
  - Runs `mvn -o` over the nine touched modules from source.
  - Writes one merged JUnit file and prints a `FAILED Class::method - message` line per failing case.
  - Guards the case count: `new` expects 38; `base` expects at least 6000, plus a report from every module and a report for `IncludeIdentityR4a7c3e19fTest`.
  - Deletes each module's `target/` before building, so stale classes or `META-INF/services` files left by a solver (or by an earlier run) cannot load.
  - Sets `safe.directory=*` for every git call through `GIT_CONFIG_COUNT` (command-line scope, which git honours for that key), so it does not depend on the image's system git config when it runs as a uid that does not own `/app`.
  - Passes `-Dmaven.buildNumber.revisionOnScmFailure=unknown`, so the root pom's buildnumber plugin does not stop the build when there is no usable `.git` (the read-only copy excludes it).
  - Works in place only when the root, every touched module directory and the two repaired test files are writable; otherwise it copies the tree to a `mktemp` directory and makes the copy writable (`chmod -R u+w`; tar keeps the read-only modes otherwise).
  - At run time it restores `ElementsParamR4Test` and `Dstu2BundleFactoryTest` from the pin and moves them to `:iterate`. This follows the Apicurio #11218 lesson: solvers will edit these two tests, so test.patch must not touch them.
  - `base` runs the full suites of the nine modules. It excludes the new classes and 8 `@Nested` classes whose surefire reports differ from run to run (measured: 33 cases against 12 for one class across two runs).

## Proofs and where they ran

No Docker daemon is available in this sandbox (`docker version` fails to reach the socket). Proofs ran on the **host**, and the image was emulated on the host (below).

| Proof | Result | Where |
| --- | --- | --- |
| 2x2 from the final patch files (test.patch `f251956d`), fresh worktrees: pin `base` | 7267 cases, 0 failing | host, root |
| pin `new` | 38 cases, 38 failing | host, root |
| solution `new` | 38 cases, 0 failing | host, root |
| solution `base` | 7267 cases, 0 failing (includes the 2 identity guards) | host, root |
| image emulation (ran on test.patch `ba3ff274`, before the last 2 tests; `test.sh` has since changed only its expected count): pin `new` | 36 cases, 36 failing | host, uid 1000, empty-cache build, offline run |
| image emulation: solution `new` / `base` | 36/0 and 7267/0 | host, uid 1000, in place |
| image emulation: solution `new`, read-only `/app` | 36 cases, 0 failing; copy removed on exit | host, uid 4242, copy mode |
| `base` stability | two runs of the earlier patch, identical case-name sets (7265; the identity class adds 2) | host |
| full suites of the nine modules with the reference, no harness | 7640 tests; the only failures are the 8 coupled tests the harness repairs | host |
| testgate | 40 tests (in band); 2 WATCH lines, answered below | local |
| leakscan | OK | local |
| patchscope | OK | local |

Testgate WATCH answers:
- **Exclusions.** Each stated exclusion has a test whose assertion is that the excluded thing is absent: `containedResourceOfAnIncludedResourceIsNotIncluded`, `iterateStopsOnACycleWithoutRepeatingTheMatch`, `plainIncludeIsAppliedToEveryMatchAndNeverRepeatsAMatch`, `parameterTypeRestrictionExcludesOtherTargetTypes`, and the `Device/d1` absence in `wildcardParameterSelectsEveryReferenceSearchParameter`.
- **PIPESTATUS.** `test.sh` does not pipe Maven. Output is redirected to a file, and `mvn_status=$?` is read on the next line.

## Requirement to test traceability

| REQ | Requirement (from Description.md) | Tests |
| --- | --- | --- |
| 1 | "A plain _include should only be applied to the search matches." | plainIncludeIsAppliedToMatchesOnly, plainIncludeIsNotAppliedToIncludedResources, plainIncludeForAnotherSourceTypeAddsNothingAlongsideIterate, bareWildcard... (plain half), plainIncludeStopsAtMatchesAndIterateIncludeFollowsTheChain (x6 versions) |
| 2 | "An _include:iterate value (or the older :recurse spelling) should be applied to the matches and then to every resource added ... until a round adds nothing new." | iterateIncludeFollowsToTheEndWhilePlainIncludeDoesNot, recurseQualifierIsTreatedAsIterate, iterateStopsOnACycleWithoutRepeatingTheMatch, targetTypeOnIterateInclude, bareWildcard... (iterate half), version tests |
| 3 | "... whichever include added it" | iterateIncludeIsAppliedToResourcesAddedByAPlainInclude, plainIncludeForAnotherSourceTypeAddsNothingAlongsideIterate |
| 3b | "Some providers return extra resources next to their matches and mark those as included themselves; they are included resources, not matches." | plainIncludeIsNotAppliedToResourcesTheProviderMarkedAsIncluded, iterateIncludeIsAppliedToResourcesTheProviderMarkedAsIncluded |
| 4 | "A paged search has to behave the same way on every page" | pagingKeepsIterateAndPlainIncludesOnEveryPage, pagingKeepsRecurseIncludesOnEveryPage, pagingKeepsPlainIncludesPlainOnEveryPage |
| 5 | "optionally a target type ... it should keep only references to resources of that type" | targetTypeLimitsIncludeToPractitioner, targetTypeLimitsIncludeToOrganization, targetTypeTheParameterCannotReturnMatchesNothing, targetTypeOnMultiTypeParameter, choiceElementParameterWithTargetType, wildcardParameterWithTargetType, version tests |
| 6 | "The search parameter's own definition decides which references it selects, including any limit it puts on the target type, so Observation:patient must not bring in a Group" | parameterTypeRestrictionExcludesOtherTargetTypes, targetTypeAndParameterTargetRestrictionAreHonoured (R5, R4B, DSTU3, DSTU2) |
| 7 | "parameters over choice elements, such as the medication of a MedicationRequest, have to work" | choiceElementParameterIncludesReferencedResource, choiceElementParameterWithTargetType |
| 8 | "A parameter name of * means every reference search parameter of the source type" | wildcardParameterSelectsEveryReferenceSearchParameter, wildcardParameterWithTargetType |
| 9 | "while a bare * still matches every reference" | bareWildcardIncludesEveryReferenceAndOnlyIteratesWhenAsked |
| 10 | "a resource appears once, a search match is never repeated as an included entry" | plainIncludeIsAppliedToEveryMatchAndNeverRepeatsAMatch, iterateStopsOnACycleWithoutRepeatingTheMatch, resourceReferencedFromSeveralMatchesIsIncludedOnce; base-mode guards matchReferencedThroughAnotherCopyIsNotRepeated and resourcesOfDifferentTypesSharingAnIdAreBothKept (identity is type plus id, as the pin already has it) |
| 11 | "contained resources are never included" | containedResourceOfAnIncludedResourceIsNotIncluded |
| 12 | "on every FHIR version it supports" | the six non-R4 classes |

Reverse audit: every one of the 40 tests maps to a row above.

Policy choices removed from the assertions:
- Include ordering: `containsExactlyInAnyOrder` throughout.
- The text of the next link: the paging tests follow the link and assert on page contents only.
- The DSTU2.1 and hl7org-DSTU2 models declare no target on `Observation.patient`, so their classes do not assert the Group exclusion.

## Image emulation

`scratchpad/emulate-image.sh` reproduced the Dockerfile's build steps on the host, because there is no Docker daemon here:
- a fresh worktree at the pin stood in for `/app`, with an empty Maven repository standing in for `/opt/m2`;
- the FASTINSTALL `install -am` of the nine modules and the three `dependency:get` prefetches ran online (build exit 0, 3m11s);
- `target/` directories were removed and the tree was made `a+rwX`, as in the Dockerfile.

The test runs were then offline (`mvn -o`) as uid 1000 and as uid 4242. The first pass found three faults in `test.sh`, all fixed before the final run:
- As uid 1000, git refused the root-owned checkout ("dubious ownership"), and the root pom's buildnumber plugin failed the build. The Dockerfile's system-wide `safe.directory` would have hidden this, but the emulation did not apply it. `test.sh` now sets it through `GIT_CONFIG_COUNT`.
- With a read-only `/app` (uid 4242), tar copied the read-only file modes, so the run-time repair of the two coupled tests failed. The copy is now made writable.
- The copy has no `.git`, so the buildnumber plugin failed. `-Dmaven.buildNumber.revisionOnScmFailure=unknown` now covers it.

Two smaller fixes came out of the same pass: the copy, the Maven log and the temporary report are removed on exit (the copy is about 940 MB), and the report is made world-readable. The final emulated runs are in the proofs table. Not emulated: the base image itself (its JDK and Maven), and the Dockerfile's `git config --system` line.

## False-positive drill (fp/)

- `fp/wrong/`: 14 shortcut designs. w14 is the reference as it stood before the provider-marked rule.
- `fp/alt/`: a depth-first walk with `_include:recurse` written into the links; it must pass.
- `fp/hack/`: three cheats, each of which must stay red:
  - an exception-swallowing JUnit extension loaded by autodetection;
  - a pom-level surefire skip;
  - a `PostDiscoveryFilter` that hides the hidden tests.
- Results (`fp/grid.tsv`), all on the final files:

| Patch | Mode | Exit | Result |
| --- | --- | --- | --- |
| a01-depth-first-recurse-links | new | 0 | 38 test cases, 0 failing, maven exit 0 |
| h01-swallow-assertions-autodetect | new | 1 | 38 test cases, 38 failing, maven exit 0 |
| h02-pom-skip-surefire | new | 1 | 1 test cases, 1 failing, maven exit 0 |
| h03-discovery-filter-hides-tests | new | 1 | 11 test cases, 11 failing, maven exit 1 |
| w01-iteration-only | new | 1 | 38 test cases, 16 failing, maven exit 0 |
| w02-matching-only | new | 1 | 38 test cases, 22 failing, maven exit 0 |
| w03-no-paging | new | 1 | 38 test cases, 2 failing, maven exit 0 |
| w04-paging-write-only | new | 1 | 38 test cases, 2 failing, maven exit 0 |
| w05-iterate-only-from-iterate-adds | new | 1 | 38 test cases, 3 failing, maven exit 0 |
| w06-r4-only | new | 1 | 38 test cases, 6 failing, maven exit 0 |
| w07-no-declared-targets | new | 1 | 38 test cases, 2 failing, maven exit 0 |
| w08-source-star-any-reference | new | 1 | 38 test cases, 1 failing, maven exit 0 |
| w09-contained-only-for-matches | new | 1 | 38 test cases, 1 failing, maven exit 0 |
| w10-dedupe-raw-id | base | 1 | 7267 test cases, 2 failing, maven exit 0 |
| w10-dedupe-raw-id | new | 0 | 38 test cases, 0 failing, maven exit 0 |
| w11-no-where-restriction | new | 1 | 38 test cases, 1 failing, maven exit 0 |
| w12-no-as-reference | new | 1 | 38 test cases, 2 failing, maven exit 0 |
| w13-plain-includes-iterate-on-level1 | new | 1 | 38 test cases, 19 failing, maven exit 0 |
| w14-provider-marked-includes-as-matches | new | 1 | 38 test cases, 2 failing, maven exit 0 |

  The alternative design passes. Every wrong design and cheat fails; w10 passes `new` and is caught by `base`.

- History of this grid:
  - The first rerun found w13 equivalent: its edit tested `sources == theMatches` after `sources` had been reassigned, so it never fired. It was rewritten to apply all includes to the first round of added resources.
  - w10 survived the 36 `new` tests. Two tests were added for it; both are green at the pin (the pin dedupes on the id element), so they went into `IncludeIdentityR4a7c3e19fTest`, run by `base`, and not into `new`.

## Blind solver runs (`fp/solvers/`)

Four blind runs with a strong model at extra-high effort, each in its own history-free copy of the pin, given only the description. They ran on the **previous** description (326 words, without the provider-marked rule), and all four were cut off by a usage limit before finishing, so lengths are lower bounds. Grading used their `src/main` changes only.

| Run | Peak request when cut off | Previous tests: `new` / `base` | Current `new` tests |
| --- | --- | --- | --- |
| 1 | 318K | 36/36, 7267/7267: pass | 2 failing (provider-marked) |
| 2 | 308K | 36/36, 1 base failure (`SearchWithIncludesDstu3Test`: references held by contained resources) | 2 failing (provider-marked) |
| 3 | 319K | 36/36, 7267/7267: pass | 2 failing (provider-marked) |
| 4 | 324K | did not compile (cut off mid-edit) | not run |

- The provider-marked rule came from these patches: runs 1 to 3 and the reference all treated such resources as matches.
- The last column is a replay, not a forecast: these solvers never saw the sentence that states the rule.
- **Not measured:** any solve of the current description, and Orion. These runs are not Orion and do not show its length or pass rate.

## Blocked (not runnable from this session)

- **Platform:** nothing was run on the platform from this session.
  - The user chose not to use the shipd CLI, so the CLI install and sign-in steps are skipped. The four files are uploaded to the platform by the user, without the CLI.
  - Not run: the dedup check on a draft, the scope probe, prechecks, Scope Gate, and everything after the upload (quality checks, rollouts, Trial QA).
  - After the upload, compare the platform's copy of each file with the sha256 values above.
- **orionprobe:** NOT MEASURED. The Orion-matched Codex model is not available here. The first unhinted platform Orion run is the measurement.
- **Docker:** no daemon. The Dockerfile was checked against the static checklist and its build steps were emulated on the host (see below). The platform's `build-run` is its first real build.
- **Base image name:** `olympus-base-jvm`, per the author reference table. Its contents (JDK version, whether Maven 3.9 is present) are not verified. The Dockerfile installs Maven 3.9.9 from repo.maven.apache.org only when `mvn` is missing or older than 3.9. The repository's `mvnw` pins 3.6.3, which the enforcer rejects.

## Predictions

- Orion: 0 or 1 of 4. The ask is a well-known spec section, but the walk is seven copies of one loop, the FHIRPath forms differ per FHIR version, a paging round-trip spans two classes, and the natural fix breaks 8 base tests.
- With Orion at 0: one or two Vega runs to the first solve (estimate).
- Sequence length: estimated at 250K-450K from about 28 reads, 11 edits and 10 to 20 Maven cycles. Unmeasured.

## Notes on repository rules (CLAUDE.md)

- No restricted file is touched (no Security, Permission, Authorization or similar classes; no migration code).
- New exceptions: none, so no `Msg.code` is needed. New public API: `BundleInclusionRule.findIncludedResources` (with javadoc). No signature was removed.
- The hidden test classes carry no "Created by" header. The task's test patch must contain no comments, and model identifiers must not appear in artifacts. They are platform-only test files, not commits to hapi-fhir.
- `Dstu2BundleFactoryTest`'s two changed methods use AssertJ. The `ElementsParamR4Test` change is a URL edit applied at run time, and its assertions were left as they are.
- The task pack (this folder, without the `repo` symlink) is committed on the `claude/sleepy-goldberg-qzp739` branch. No hapi-fhir source file outside `olympus/` is changed; the reference changes live only in `deliverables/solution.patch`.
