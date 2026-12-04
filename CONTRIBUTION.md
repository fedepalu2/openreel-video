# Fork-specific engineering contribution

This repository is a fork of [Augani/OpenReel Video](https://github.com/Augani/openreel-video), an existing open-source video editor. The original editor and its upstream code are credited to their respective authors. This note identifies the contribution submitted by `fedepalu2`; it is not a claim of authorship of the entire editor.

## Local Codex AI provider

The contribution introduces a local AI provider option, a typed TypeScript client, a Node.js development bridge for text enhancement, loopback endpoint validation, documentation and tests. The client also defines an image-editing bridge contract; the included development bridge implements text enhancement, not a complete image-generation service.

- [Upstream pull request #54](https://github.com/Augani/openreel-video/pull/54)
- [Contribution commit](https://github.com/fedepalu2/openreel-video/commit/afcff02d7cd434ccfebd0d6468285f464af794bc)
- [Integration documentation](https://github.com/fedepalu2/openreel-video/blob/feat/codex-local-provider/CODEX_LOCAL_PROVIDER.md)
- [Unit test source](https://github.com/fedepalu2/openreel-video/blob/feat/codex-local-provider/apps/web/src/services/codex-local.test.ts)

## Status

Submitted upstream on 10 May 2026. As of 4 December 2026, the pull request remains open and unmerged, and the branch needs reconciliation with the current upstream base. The PR documents local build and test commands; this note does not claim a fresh successful CI run or upstream acceptance.

The upstream README, licence and contributor attribution remain unchanged.
