# ava-releases: notes for Claude

This public repo holds AVA for Windows installers and their update manifests, as GitHub releases. The app's code lives in the private repo metic-state-digital/audioforvoiceacting, whose CLAUDE.md has the rules for building and releasing.

- Each release holds the files from one build of that repo's "Windows app" workflow: the installer `AVA_X.Y.Z_x64-setup.exe` and `latest.json`, whose signature is that installer's. From 1.0.1 on, a release also holds the same installer as `AVA-for-Windows-setup.exe`, which the homepage's download points at through `releases/latest/download/`.
- Releases tagged `vX.Y.Z` are what installed copies update to, through `releases/latest/download/latest.json`. Publish one only when Rob says release, from the build of a `windows-vX.Y.Z` tag.
- The pre-release tagged `test` is the test channel. Replace its two files with any test build; only test copies, such as Rob's Dell, follow it.
- Nothing else goes here: no source, no keys, no recordings, nothing private.
