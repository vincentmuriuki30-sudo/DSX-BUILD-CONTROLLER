# DSX Build Controller

This repository contains public build workflows only. Application source remains in
`vincentmuriuki30-sudo/DSX-DEV-STUDIO` (private).

## One-time private-source permission

Create a **fine-grained personal access token** in GitHub with:
- Resource owner: `vincentmuriuki30-sudo`
- Repository access: **Only select repositories** → `DSX-DEV-STUDIO`
- Repository permissions: **Contents: Read-only**

Add it to this public controller repository as an Actions secret:
- Secret name: `DSX_SOURCE_READ_TOKEN`
- Secret value: the token

Do not put the token in a file, workflow, issue, or chat. Do not enable workflows for pull requests.
Private source is checked out with `persist-credentials: false`, removed from the runner after use,
and never included in uploaded artifacts.

## Run a project build

Open **Actions** → **DSX Private Source Android Builder** → **Run workflow**.

Available project choices:
- `sharyvo`
- `image-mender`
- `stickman-redcrest`
- `THE HIDDEN KEY: 3D ESCAPE` (`games/Gravity-Shift-3D` in the private source repository)
- `rent-manager` (`apps/rent-manager` in the private source repository)

ImageMender's controller build produces a **debug validation APK** from the central private source.
A separate ImageMender validation workflow also compiles the production release variant without
signing and builds the debug LevelPlay test variant.

## The Hidden Key: 3D Escape

The dedicated **The Hidden Key Android Builder** workflow checks out only `games/Gravity-Shift-3D` from the private `DSX-DEV-STUDIO` source using `DSX_SOURCE_READ_TOKEN`, imports and validates the Godot 4.3 project, exports an Android debug APK, verifies the package ID, and uploads the APK as a short-lived build artifact. It does not publish or upload the private source tree.

## ImageMender production signing

The signed production release continues to use the existing permanent release key and existing
Actions secrets in the original private `ImageMender` repository. Those signing secrets are not
duplicated in this public controller. The original release workflow verifies the APK signature,
package ID, minimum SDK, and absence of Google Mobile Ads initialization before publishing.

## Security notes

- Keep `DSX-DEV-STUDIO` and `ImageMender` private.
- Do not add app source code, keystores, tokens, or other secrets to this repository.
- Only repository administrators/people with write access should be allowed to trigger builds.
- Since this controller repository is public, treat uploaded APK artifacts and run logs as public.
- Review workflow changes before running them: anyone who can modify a public workflow may attempt
  to misuse the private-source token.
- The Stickman workflow uses the existing private development/debug keystore, not a production
  release-signing key.


## Vincer AI

The dedicated **Vincer AI Android Builder** workflow checks out only `apps/vincer-ai` from the private `DSX-DEV-STUDIO` source using `DSX_SOURCE_READ_TOKEN`, installs Android SDK 36, builds the debug APK with Gradle 8.13, verifies its signature and package ID (`com.dsxdeveloper.vincer`), and uploads the APK as a short-lived build artifact. The app source remains private and is not included in the artifact.

## DSX Lumina

The dedicated **DSX Lumina Android Builder** workflow checks out only `apps/dsx-lumina` from the private `DSX-DEV-STUDIO` repository using `DSX_SOURCE_READ_TOKEN`, builds a debug APK on a GitHub-hosted runner, verifies the APK exists, and uploads it as a build artifact. The source remains private and is not included in the artifact.

<!-- DSX Lumina build workflow registered -->

DSX Lumina source update: camera mode strip, capture timer, aspect-ratio switching, composition grid, volume-key shutter, and settings menu updated.

DSX Lumina visual refinement: improved Android system-bar inset handling, raised bottom controls above gesture navigation, refreshed status/navigation bar styling, and redesigned launcher icon.

Lumina build fix: corrected system-bar setup Kotlin newline syntax; rebuild requested.
