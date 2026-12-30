# TalknGo for Mac and Windows

Local dictation and text rewriting, based on Handy (MIT; keep the attribution). `AGENTS.md` below is Handy's
guide: use it for architecture and code style. Where it and this file disagree, this file wins; its rules
about pull requests, the feature freeze and Discussions are for contributing to Handy, not for this repo.

## Two versions, one source

There is no separate personal branch: both versions are built from `main`, with the same bundle id
(`com.grizzlytec.talkngo`), so installing one replaces the other.

- **Personal**: built on the owner's Mac and installed in `/Applications`. It can be ahead of the public one.
  Build notes (Xcode, `DEVELOPER_DIR`, `SWIFTC`): `docs/talkngo-mac/plans/2026-11-03-clean-dictation.md` in the private `talkngo` repo.
- **Public**: what other people download from GitHub Releases, Mac (Apple Silicon) and Windows.

Before saying "the current version", check both: `defaults read /Applications/TalknGo.app/Contents/Info
CFBundleShortVersionString` and `gh release list -R Anvilagents/talkngo-mac`.

## This repo is public

The public app ships with nothing connected; each person connects their own Claude key and MCP server. The
owner's setup is never a default, an example or a document here.

- Personal things live in the app's settings and the Keychain, never in the code: voice guide, special words,
  MCP server address, Claude key. No personal names, URLs or server details in code or defaults.
- Plans, specs, mockups and screenshots go in the private `talkngo` repo, under `docs/talkngo-mac/`, never here.

## Releasing the public version

1. Bump the version in `src-tauri/tauri.conf.json`.
2. Run the Release workflow by hand (`gh workflow run release.yml`). It makes a draft; a push never builds.
3. Check the draft was built from the latest `main`. Notes in English and Spanish.
4. The owner publishes the draft. Never publish it for them.

- Builds are not signed with an Apple or Windows certificate, so macOS asks for the permissions again after
  each update. The self-updater is off.

## Checks

- Rust, by module: `cd src-tauri && cargo test --lib settings::`
- Interface: `bunx tsc --noEmit`, `bun run lint`, `bun run check:translations`

@AGENTS.md
