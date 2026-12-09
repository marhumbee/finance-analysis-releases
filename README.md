# Finance Analysis – Releases

This public repository contains downloadable application installers and release notes.

- Stable releases: regular releases tagged `vX.Y.Z`
- Beta releases: prereleases tagged `beta-vX.Y.Z`

The application source code remains in the private repository.

## Downloads

Open [Releases](https://github.com/marhumbee/finance-analysis-releases/releases) and choose the appropriate Stable or Beta release. Beta releases are marked as prereleases.

## Publishing

The private source repository builds the Windows installer and publishes it here through GitHub Actions. The source repository must have an Actions secret named `RELEASES_TOKEN` with permission to write contents to this repository.

A release version may be published only once. Increase `version.txt` before publishing another build in the same channel.
