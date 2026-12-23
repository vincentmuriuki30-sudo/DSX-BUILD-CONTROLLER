# DSX Build Controller

This repository contains only public build instructions. Application source remains in
`vincentmuriuki30-sudo/DSX-DEV-STUDIO` (private).

## One-time private-source permission

Create a **fine-grained personal access token** in GitHub with:
- Resource owner: `vincentmuriuki30-sudo`
- Repository access: **Only select repositories** → `DSX-DEV-STUDIO`
- Repository permissions: **Contents: Read-only**
- No other permissions

Add it to this public controller repository as an Actions secret:
- Secret name: `DSX_SOURCE_READ_TOKEN`
- Secret value: the token just created

Do not put the token in a file, workflow, issue, or chat. Do not enable workflows for pull requests.
The workflow in this repository is manual-only (`workflow_dispatch`), and checks out the private
source using `persist-credentials: false`. It uploads only the resulting APK, then removes the
private checkout and temporary signing key before artifact upload.

## Run a build

Open **Actions** → **DSX Private Source Android Builder** → **Run workflow**.
Choose `sharyvo` or `stickman-redcrest`.

The build artifact is downloadable from that workflow run. Since this controller repository is
public, treat uploaded APK artifacts and run logs as public. Never upload source archives,
keystores, tokens, or intermediate build directories.

## Important security notes

- Keep `DSX-DEV-STUDIO` private.
- Do not add app source code or secrets to this repository.
- Only repository administrators/people with write access should be allowed to trigger builds.
- Review workflow changes before running them: anyone who can modify this public workflow may
  attempt to misuse the private-source token.
- The Stickman workflow currently uses the existing private development/debug keystore from the
  source repository. It is not a production release-signing key.
