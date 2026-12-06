# Agent and contributor rules

These rules apply to every human or AI-assisted change in this repository.

## Coordination
- A single coordinator owns the task, architecture decisions, integration, and final report.
- Work may be split into independent parallel roles: architecture/code audit, implementation, native/JNI debugging, performance review, and QA.
- Do not claim that independent agents ran unless separate agent execution actually occurred. Record which work was parallel analysis versus direct implementation.
- Before editing, inspect the current branch, working tree, relevant source, tests, and recent commits.
- Assign non-overlapping files or directories to parallel contributors. If overlap is unavoidable, serialize edits and re-read the latest file before each write.
- Implement on a task branch; do not push unreviewed changes directly to main. Integrate through a pull request.

## NGR technical boundaries
- Runtime target: Android ARM64 / arm64-v8a, Kotlin UI + JNI + C++20.
- Keep Nintendo Switch and Xbox 360 runtime/CPU/OS-service/graphics boundaries separate.
- Do not describe planned/catalogued components as integrated or playable.
- Preserve package validation, path traversal protections, hash checks, atomic install/rollback, and recovery behavior.
- Treat game payloads as untrusted data. Do not execute imported payloads during validation.
- Check licensing/provenance before copying or adapting third-party code.

## Required verification
- Run the narrowest relevant native/JVM tests first, then the complete CI-equivalent checks.
- For Android changes, run `:app:testDebugUnitTest` and `:app:assembleDebug` with the repository-pinned JDK/Gradle/NDK/CMake versions.
- For native changes, compile with the repository's warning policy and run affected C++ tests.
- Inspect APK outputs and retain CI artifacts only after a successful build.
- Never report a test, device run, or APK build as successful unless its command/CI run completed successfully. Clearly distinguish CI validation from physical-device validation.
- Update affected documentation, development log, next actions, and continuation notes when architecture, status, or build behavior changes.

## Change handoff
Every contributor handoff must include:
1. Files changed and purpose.
2. Design decisions and assumptions.
3. Commands actually run and their exit status.
4. Tests not run and why.
5. Risks, regressions to watch, and follow-up work.
6. Commit/PR reference when available.

## Final review checklist
- [ ] Scope matches the task; no unrelated refactors.
- [ ] No overlapping or lost edits.
- [ ] Error paths, lifecycle, JNI ownership, threading, and resource cleanup reviewed where relevant.
- [ ] Security and package-boundary checks preserved.
- [ ] Tests and build evidence recorded accurately.
- [ ] Documentation and continuation records updated.
