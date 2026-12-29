## Summary

<!-- Describe what this PR changes and why in 1-3 concise bullets. -->

- 

## Related Issue

<!-- Link any related issue or discussion, e.g., Closes #123 -->

## Verification

- [ ] `blood check && blood test` passes locally (offline, `$0` spend)
- [ ] `clot check . --strict && clot secrets .` reports zero findings
- [ ] Added deterministic offline regression test(s) for bug fixes or new behavior
- [ ] Preserved 100% headless Layer 2 boundaries (`hollyblood.core` stays `caps: []`; zero UI/Node/React/AGPL deps; no imports from `spine` or apps)
- [ ] Confirmed zero secrets, vault passphrases, or hardcoded personal paths in diff or fixtures

## Notes for Reviewers

<!-- Optional: CLI/JSON/MCP schema updates, FFmpeg filter notes, or follow-up items. -->
