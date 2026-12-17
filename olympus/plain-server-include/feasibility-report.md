# Feasibility report: plain-server `_include` selection (hapi-fhir)

## Verdict

**PROCEED WITH MODIFICATIONS.** The seed is a spec gap, not a GitHub issue. The plain RESTful server's include selection does not follow the FHIR R4 search specification section "Including other resources in result". The scope that was built is narrower than "make includes spec-compliant everywhere". It covers two rule families on the plain server only: iteration (including paging) and value matching. The JPA server, `_revinclude` and search-mode marking of matches are explicitly out.

| Issue as stated | Scope built | Gate that forced it |
| --- | --- | --- |
| "Includes on the plain server do not follow the search spec" (no issue; spec gap found by reading `R4BundleFactory`, `ResourceReferenceInfo`, `PageMethodBinding`) | Plain `_include` applies to matches only; `:iterate`/`:recurse` reaches a fixed point over every added resource; paging keeps include kinds; values are matched by source type, reference search parameter (its own expression and target restriction, choice elements included), optional target type, and `Source:*`; uniqueness and contained exclusion hold | One-ask rule (three families at most). `_revinclude` is not supported by the plain server at all, so it would be a second feature. Search-mode marking of matches is issue #3229's area and stays out |

## Seed and availability

- Pin: `5242353290434f5574c0b27d4a225284666bbc85` ("Pre-expand NOT_EXPANDED ValueSets on a schedule (#8961)"). Verified as an ancestor of upstream `master`.
- Version 9.1.8-SNAPSHOT, Java 17 target, Maven multi-module.
- Availability checks (issue-finder scripts, git-only route; GitHub search API, gharchive and sourcegraph are not reachable from this sandbox):
  - `check-disallowed`: ok.
  - `dup-check`: CLEAR.
  - `platform-ledger.py check`: CLEAR.
  - `git-claims.sh`: no unmerged PR touching plain-server includes, `BundleInclusionRule`, `ResourceReferenceInfo` or the bundle factories.
  - `gh api search/issues`: #3229 is open and is about the search mode of entries returned by a custom `IBundleProvider`. It does not overlap. Nothing found on iterate or target types.
  - Prior art inside the repository: a 2018 commit "Fix problem with _include=MedicationRequest:medication" handled the choice-element case, and it has regressed since (probe below).
- Maintainer-ruling evidence: there is no issue thread. The spec text was read from `HL7/fhir` branch `r4`, `source/search.html`, through raw.githubusercontent.com (hl7.org is blocked here). Comment count: not applicable (spec-gap seed).

## Spec text the contract rests on (FHIR R4 search, "Including other resources in result")

- A value has three parts: "The name of the source resource from which the join comes", "The name of the search parameter which must be of type reference", "(Optional) A specific of type of target resource (for when the search parameter refers to multiple possible target types)".
- "The inclusion process can be iterative, if (and only if) the modifier :iterate is included."
- "Both _include and _revinclude use the wild card "*" for the search parameter name, indicating that any search parameter of type=reference be included."
- "It is at the server's discretion how deep to iteratively evaluate the inclusions." The description therefore states the fixed point explicitly ("again and again until a round adds nothing new"), so a correct solver is not left to guess the depth.
- "When search results are paged, each page of search results should include the matching includes for the resources in each page".
- "Both _include and _revinclude are based on search parameters, rather than paths in the resource".

## Probe at the pin (measured; `ZzIncludeProbeTest`, removed after the run)

| Request | Pin result | Spec |
| --- | --- | --- |
| `/Organization?_include=Organization:partof` | o2 and o3 included | o2 only |
| `/Patient?_include=Patient:organization&_include=Organization:partof` | o1, o2, o3 | o1 only |
| `Patient:general-practitioner:Practitioner` | nothing | pr1 |
| `Patient:*` | nothing | every reference search parameter |
| `Observation:patient` with a Group subject | Group included | Group excluded |
| `Observation:subject:Patient` | nothing | p9 |
| `MedicationRequest:medication` | nothing | m1 |
| page 2 of `_include:iterate=...` | the flag is dropped from the next link and not read back | kept |

## Per-site table (read from the clone)

| # | Production file (module) | What changes | Code that demands it |
| --- | --- | --- | --- |
| 1 | `hapi-fhir-base/.../util/ResourceReferenceInfo.java` | three-part value; target type; `Source:*` limited to reference parameters; declared targets; FHIRPath forms `where(resolve() is X)`, `as Reference`, `.as(Reference)`, `.ofType(Reference)`, parentheses | `matchesInclude` reads `substring after first colon` as the parameter name, so a three-part value never matches; it compares raw path strings; `*` returns true |
| 2 | `hapi-fhir-base/.../context/api/BundleInclusionRule.java` | shared include walk: level 0 applies every include to the matches; later rounds apply only iterate includes to new resources; dedupe by type and id part, seeded with matches; contained skipped per owner | the per-factory loop filters every level with the full include set, so non-iterate includes iterate |
| 3-9 | `Dstu2BundleFactory` (structures-dstu2), `Dstu2Hl7OrgBundleFactory`, `Dstu2_1BundleFactory`, `Dstu3BundleFactory`, `R4BundleFactory`, `R4BBundleFactory`, `R5BundleFactory` | delegate to the shared walk (or fix each copy) | the same do/while loop is copied into all seven |
| 10 | `hapi-fhir-server/.../RestfulServerUtils.java` (`createPagingLink`) | write iterate includes as `_include:iterate` | writes every include as `_include=` |
| 11 | `hapi-fhir-server/.../method/PageMethodBinding.java` | read `_include:iterate` and `_include:recurse` | reads only `_include` |

Reference result: 11 production files in 3 modules (9 Maven modules counting each structures module), +279/-485 lines. No security- or migration-restricted file is touched (`CLAUDE.md` rules checked).

Files a solver must read to land it (about 28): `Include`, `IncludeParameter`, `ParameterUtil.isIncludeIterate`, `RuntimeSearchParam` (`getPathsSplitForResourceType`, `getTargets`), `RuntimeResourceDefinition`, `FhirTerser.getAllResourceReferences`, `ResourceReferenceInfo`, `BundleInclusionRule`, `IVersionSpecificBundleFactory`, the seven factories, `ResponseBundleBuilder`, `BaseResourceReturningMethodBinding`, `RestfulServer` (`getBundleInclusionRule`), `RestfulServerUtils`, `PageMethodBinding`, `BundleLinks`, `FifoMemoryPagingProvider`, the model search parameter definitions (`Observation.patient`, `MedicationRequest.medication`, `Patient.link`), and the existing tests `IncludeTest`, `Dstu2BundleFactoryTest` and `ElementsParamR4Test`.

Base-suite collisions: the natural fix breaks `ElementsParamR4Test` (6 tests use `_include=*` and expect a three-level chain) and `Dstu2BundleFactoryTest` (2 tests expect plain includes to chain). Measured with the reference over the full suites of all nine modules: 7,640 tests, and these 8 are the only failures. The harness repairs them at run time (`:iterate`), following the Apicurio #11218 lesson, because solvers will edit them too.

## Rule families (three at most)

1. Iteration: plain versus iterate, the fixed point, iterate applied to resources any include added, paging keeping both kinds.
2. Value matching: source type, the reference parameter's own selection and target restriction (including choice elements), the optional target type, `Source:*` versus bare `*`.
3. Uniqueness: one entry per resource, no match repeated, no contained resource (one sentence).

Non-local rule: the iterate fixed point is state carried across rounds, and paging carries the include kinds across requests through the links.

## Turn estimate (not measured)

About 28 file reads, 11 edits, 10 to 20 Maven verification cycles (each module build takes 10 to 60 s), and the reasoning the fixed point and the FHIRPath forms cost. That puts the estimate at roughly 70 to 100 turns. At the 2.8 to 5.0K tokens per turn measured in October 2026, that is roughly 250K to 450K. This is an estimate only. `orionprobe` (the Orion-matched Codex model) is **NOT MEASURED**: Codex is not available in this session. The first unhinted platform Orion run is the measurement.

## Amplifier audit

- Seven copies of one loop: breadth of sites, not of rules.
- FHIRPath search-parameter expressions differ per version: a plain path in DSTU2 and DSTU3 with declared targets, and `where(resolve() is X)` or `as Reference` in R4, R4B and R5.
- Two layers: the structures and base walk, and the server paging links.
- The base suite the natural fix breaks.

## Risks

- **Fairness.** `Observation:patient` excluding a Group relies on the parameter's target restriction. That is stated in the description, and the DSTU2.1 and hl7org-DSTU2 models declare no target, so their tests do not assert it.
- **Orion may solve it.** The contract is a well-known spec section. The density sits in the FHIRPath normalisation and the fixed point across the seven factories.
- **No local Docker daemon.** The image is emulated on the host with an empty Maven repository (see `handoff.md`).
