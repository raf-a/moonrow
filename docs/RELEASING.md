# Releasing

The `/release` skill walks through all of this: it checks `main`, writes the notes, tags, waits for the workflow and checks the draft it makes. By hand:

1. Make sure `main` is green in CI. To find code scanning alerts before tagging, scan main by hand first (see [Code scanning](#code-scanning)).
2. Write the release notes in `docs/release-notes/1.2.0.md` (see [Release notes](#release-notes)) and commit them.
3. Tag and push:

   ```bash
   git tag v1.2.0
   git push origin v1.2.0
   ```

   The `Release` workflow scans the tag with CodeQL (see [Code scanning](#code-scanning)), tests, builds a universal (arm64 + x86_64) `Moonrow.app` with version `1.2.0` and build number set to the run number, and drafts a GitHub release with `Moonrow-1.2.0.dmg`, `Moonrow-1.2.0.zip`, `SHA256SUMS` and `appcast.xml`. A tag with a hyphen, like `v1.2.0-rc.1`, drafts a prerelease.
4. Check the draft with `scripts/check-release.sh 1.2.0`. It downloads the draft's files and checks the checksums, the appcast against the zip, the EdDSA signature, the version and build number, the architectures, the Developer ID signature and notarization, and the DMG. Then publish the draft on GitHub (Releases → the draft → Edit → Publish release). Until then nobody can download it, and the update feed still offers the previous release. The release notes and the appcast are dated the day the workflow ran, so publish soon after. Publishing also updates the Homebrew cask (see [Homebrew](#homebrew)).

Running the workflow by hand (Actions → Release → Run workflow) builds and packages without a release; the files are attached to the run as an artifact, with the newest release notes rendered as `release-notes.html`.

## Release notes

Sparkle's update window shows each release's notes, written by hand in `docs/release-notes/<version>.md`. A tag without its notes fails before the build; a prerelease such as `v1.2.0-rc.1` uses `1.2.0.md`. The GitHub release page shows the same notes, above GitHub's generated list of pull requests and new contributors.

[`docs/release-notes/README.md`](release-notes/README.md) says how to write them: the brand style, their shape and the area tags on Fixes and Improvements. The `/release-notes` skill drafts them from the commits since the last tag. Images go in `docs/release-notes/images/` and are loaded from the tagged commit on GitHub.

`scripts/render-release-notes.swift` turns the notes into a page dated today, which `scripts/make-appcast.sh` embeds in `appcast.xml`. To preview them, render them and open the page:

```bash
swift scripts/render-release-notes.swift docs/release-notes/1.2.0.md > build/release-notes.html
open build/release-notes.html
```

To see them in Sparkle's own window, put that page in a test appcast (as in [Testing an update](#testing-an-update)) and launch with `--env MOONROW_UPDATE=check`, which leaves the update window up.

## Code scanning

CodeQL runs only for a release, or by hand (Actions → CodeQL or CodeQL Swift → Run workflow). `codeql.yml` scans the workflows in under a minute; `codeql-swift.yml` scans the Swift code and has to watch a full build, 20 to 30 minutes. Pushes, pull requests and schedules don't start either.

A release scans its own tag: the Release workflow runs both scans alongside the build, and its `publish` job drafts the release only when all three passed and `scripts/check-release-scan.sh <tag ref> <commit>` finds both scans of that commit and no open CodeQL alert that's an error, or a security alert rated high or critical. A release takes at least as long as the Swift scan. If an alert blocks it, fix it on main (or dismiss it on GitHub if it's a false positive), then delete the tag and tag again; nothing was drafted.

`scripts/check-release-scan.sh` on its own checks main's latest scans and alerts. They're only as recent as the last time both workflows ran on main by hand, so run them there first for an early look before tagging.

## Signing and notarization

Without these, the app is signed ad hoc, and macOS blocks it on first launch until the user approves it. To sign with a Developer ID and notarize, add these to the repository (Settings → Secrets and variables → Actions). The secrets go in the `release` environment (Settings → Environments → release), which only `v*` tags and `main` can use; the variables stay on the repository:

| Name | Kind | Value |
|---|---|---|
| `MACOS_CERTIFICATE` | Secret | `base64 -i DeveloperID.p12`: a *Developer ID Application* certificate with its private key |
| `MACOS_CERTIFICATE_PASSWORD` | Secret | The `.p12` password |
| `NOTARY_KEY` | Secret | `base64 -i AuthKey_XXXX.p8`: an App Store Connect API key with the Developer role |
| `NOTARY_KEY_ID` | Variable | The key's ID |
| `NOTARY_ISSUER_ID` | Variable | The issuer ID shown on the API keys page |

With only the certificate, releases are signed but not notarized.

## Updates

The app updates itself with [Sparkle](https://sparkle-project.org). It reads its feed from `https://github.com/raf-a/moonrow/releases/latest/download/appcast.xml`, which GitHub serves from the newest release that isn't a prerelease, so prereleases are never offered. Sparkle compares build numbers (`sparkle:version`, the workflow's run number) and shows the version (`sparkle:shortVersionString`, e.g. `1.2.0`).

Each update is signed with an EdDSA key. The public half is `SUPublicEDKey` in the app's `Info.plist` (set in `scripts/build-app.sh`); the private half is a secret in the `release` environment:

| Name | Kind | Value |
|---|---|---|
| `SPARKLE_PRIVATE_KEY` | Secret | The private key, as `generate_keys -x <file>` from Sparkle's release tarball exports it |

After packaging, the workflow runs `scripts/make-appcast.sh`, which:

1. downloads Sparkle's tools at the version pinned in the script and checks the tarball's SHA-256;
2. signs `Moonrow-1.2.0.zip` with `sign_update`, passing the key on stdin;
3. checks that signature against the `SUPublicEDKey` of the app it just built, so a key that doesn't match fails the release;
4. writes `appcast.xml` with one item: the zip's download URL on the release, its signature and length, the build number and version, `minimumSystemVersion` 14.0, and the rendered release notes.

A tag without the secret fails; a manual run without it skips the appcast. When Sparkle moves to a new version, update the package and the version and checksum in `scripts/make-appcast.sh` together.

The key never changes: apps already installed only accept updates signed with the key they shipped with. Keep the exported file somewhere safe outside the repository.

## Homebrew

`brew install raf-a/tap/moonrow` installs Moonrow from the tap, [raf-a/homebrew-tap](https://github.com/raf-a/homebrew-tap). Publishing a release, but not a prerelease, runs the `Homebrew` workflow: it writes `Casks/moonrow.rb` for the new version with `scripts/make-cask.sh`, which takes the DMG's checksum from the release's `SHA256SUMS`, and pushes it to the tap. The cask says `auto_updates true`, because Sparkle updates the app, so `brew upgrade` leaves Moonrow alone unless it runs with `--greedy`.

The workflow pushes with a deploy key. To set it up, once:

1. Create the public repository `raf-a/homebrew-tap`, with a README so that it has a first commit.
2. Make a key pair: `ssh-keygen -t ed25519 -N '' -C moonrow-homebrew -f homebrew-tap-key`.
3. In the tap, add `homebrew-tap-key.pub` as a deploy key and tick Allow write access (Settings → Deploy keys).
4. Here, add the private half, the contents of `homebrew-tap-key`, as the secret `HOMEBREW_TAP_KEY` in the `release` environment. Then delete both files.
5. Run Actions → Homebrew → Run workflow on `main`, which writes the cask for the latest release.

Without the secret, the workflow only prints the cask. To write it locally:

```bash
gh release download v1.2.0 --pattern SHA256SUMS --dir build --clobber
scripts/make-cask.sh 1.2.0 build/SHA256SUMS
```

Homebrew's own `homebrew/cask` only takes an app whose repository meets its [acceptance policy](https://docs.brew.sh/Acceptable-Casks), which asks for a repository at least 30 days old and more stars, forks or watchers when the owner submits it.

## Xcode version

The workflows run on GitHub's `macos-26` image and pick the newest Xcode on it. To pin one, set the repository variable `XCODE_APP`, e.g. `/Applications/Xcode_27.0.app`.

## Backup tools

The app carries its own pg_dump, pg_restore, psql, mysqldump, mysql, mariadb-dump and mariadb, built from the vendors' source by `scripts/build-tools.sh` into `build/tools` (versions and checksums are at the top of the script). A build from source takes about 40 minutes on GitHub's runners, so it happens once per version of the script, not once per release:

- The `Backup tools` workflow (`.github/workflows/tools.yml`) runs on main whenever `scripts/build-tools.sh` or `scripts/tools-patches/` changes, and by hand (Actions → Backup tools → Run workflow). It builds with `--source`, packs `build/tools` as `backup-tools-<stamp>.tar.gz`, attests its build provenance and uploads it to the `tools` release. The stamp is the script's hash of itself and its patches (`scripts/build-tools.sh --stamp`); a stamp whose archive is already there isn't built again.
- `scripts/build-tools.sh` with no option, in the Release workflow and locally, downloads its stamp's archive, checks it with `gh attestation verify` (it must come from `tools.yml` on main; on CI gh is required, locally the check is skipped with a warning when gh isn't installed or signed in), then checks the stamp inside and that every tool is universal and self-contained. With no archive, no network or a failed check, it says why and builds from source. `--source` builds without looking, and `--clean` starts the build over.

**Before tagging a release whose script or patches changed**, let the `Backup tools` run for that commit on main finish (Actions → Backup tools). Otherwise the release finds no archive and builds from source, which still works but takes 40 minutes longer.

The `tools` release is a prerelease and never marked latest, so the update feed (`releases/latest`) can't land on it, and its `tools` tag doesn't match the `v*` tags that start the Release workflow. Older archives stay there for the commits that use them; delete one only if no commit you might release from has its stamp. A local build from source keeps each part in `build/tools-src` and rebuilds a part only when its archive, its patches or a part it links (OpenSSL, zstd and lz4, CMake) changes; changing only a part's build options needs `--clean`.

A universal or signed `build-app.sh` fails without the tools.

## Locally

```bash
scripts/build-tools.sh                # build/tools, downloaded or built
MOONROW_UNIVERSAL=1 MOONROW_VERSION=1.2.0 scripts/build-app.sh release
scripts/package-release.sh 1.2.0      # build/release/
```

Set `MOONROW_SIGN_IDENTITY` to sign with a Developer ID, and `NOTARY_KEY_PATH`, `NOTARY_KEY_ID` and `NOTARY_ISSUER_ID` to notarize.

To write the appcast too, with the private key in a file:

```bash
swift scripts/render-release-notes.swift docs/release-notes/1.2.0.md \
  https://raw.githubusercontent.com/raf-a/moonrow/v1.2.0/docs/release-notes/ > build/release-notes.html
SPARKLE_PRIVATE_KEY_FILE=path/to/key scripts/make-appcast.sh 1.2.0 42 \
  https://github.com/raf-a/moonrow/releases/download/v1.2.0/Moonrow-1.2.0.zip \
  build/release-notes.html
```

### Testing an update

`MOONROW_SPARKLE_KEY` in `build-app.sh` builds with another public key, and `MOONROW_FEED_URL` points a build at another feed. To try a whole update without a release, build two versions with a test key and the same Developer ID, serve the newer one's zip and appcast from `127.0.0.1`, and run the older one from a copy:

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory <folder with the zip and appcast.xml>
open -n --env MOONROW_FEED_URL=http://127.0.0.1:8765/appcast.xml --env MOONROW_STORE=/tmp/moonrow-update/connections.json build/copy/Moonrow.app
```

With `--env MOONROW_UPDATE=install` as well, the app checks at launch and presses Install Update and Install and Relaunch itself. Sparkle relaunches the app through Launch Services, without these variables, so put them in the copies' `LSEnvironment` (and re-sign) to keep the relaunched app off the real connections.
