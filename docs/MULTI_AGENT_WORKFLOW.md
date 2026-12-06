# Coordinated parallel development

## Operating model

A coordinator owns the issue from initial inspection through merge and verification. The coordinator may divide analysis and implementation into independent workstreams; this does not imply that separate autonomous model instances are available in every ChatGPT session.

| Workstream | Responsibility | Typical output |
|---|---|---|
| Architecture auditor | Map affected modules, API contracts, dependencies, and platform boundaries | Findings with file/line references |
| Implementation | Make the smallest scoped code change | Patch plus handoff |
| Native/JNI debugger | Inspect C++20, JNI, Android lifecycle, ABI and Vulkan interactions | Reproduction and root-cause evidence |
| Performance reviewer | Review CPU/GPU/memory/IO overhead and synchronization | Measurements or reasoned risk analysis |
| QA/release reviewer | Run tests, Gradle/CMake builds, inspect APK and CI | Reproducible pass/fail report |

## Parallelization rules

1. Start with read-only audits in parallel.
2. Convert findings into a task plan with acceptance criteria.
3. Give each implementation stream disjoint files/directories and a named owner.
4. Keep integration changes serialized; rebase/re-read before applying overlapping patches.
5. Require a separate review of the final diff.
6. Merge only after required CI checks pass. A green build does not prove a title works on a physical device.

## NGR verification gates

- Kotlin/JVM regression tests.
- C++20 ABI, registry, lifecycle, and package-related tests affected by the change.
- Android arm64 debug APK build.
- Package/archive safety regression checks for import/install changes.
- Physical-device launch/gameplay validation recorded separately from CI.

## Status reporting

Each task report uses: **Goal / Findings / Changes / Tests run / Tests not run / Risks / Next action**.

Never claim a component is integrated, a game is playable, or a build passed based only on source inspection. Link the exact Actions run, commit, artifact, or device log that supports the claim.
