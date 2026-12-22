# ava-releases: notes for Claude

This public repo holds AVA for Windows installers and their update manifests, as GitHub releases. The app's code lives in the private repo metic-state-digital/audioforvoiceacting, whose CLAUDE.md has the rules for building and releasing.

- Each release holds the files from one build of that repo's "Windows app" workflow: the installer `AVA_X.Y.Z_x64-setup.exe` and `latest.json`, whose signature is that installer's. From 1.0.1 on, a release also holds the same installer as `AVA-for-Windows-setup.exe`, which the homepage's download points at through `releases/latest/download/`.
- From version 2 a release also holds the "Mac app" workflow's files for the same version: the disk image `AVA_X.Y.Z_universal.dmg`, the same as `AVA-for-Mac.dmg`, and `AVA.app.tar.gz` with `latest-mac.json`, whose signature is that archive's. Mac copies read `latest-mac.json`, Windows copies `latest.json`, so neither platform's build touches the other's files.
- Releases tagged `vX.Y.Z` are what installed copies update to, through `releases/latest/download/latest.json`. Publish one only when Rob says release, from the build of a `windows-vX.Y.Z` tag.
- The pre-release tagged `test` is the test channel. Each platform's test build replaces its own files there and leaves the other's; only test copies, such as Rob's Dell, follow it.
- Nothing else goes here: no source, no keys, no recordings, nothing private.
