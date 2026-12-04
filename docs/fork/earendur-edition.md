# Earendur edition: updates and Windows preview

Keep the fork's `main` in sync with upstream. Merge `upstream/main` into `earendur-edition`, then
test the merged branch. Do not run a release workflow on the fork's unmodified `main`:
it still points at the original project's release repository.

The **Earendur edition Windows preview** workflow tests session restore and builds an x64 artifact
on `earendur-edition`. Extract the entire archive to a new folder and keep `portable.txt` next
to `arke.exe`. Portable mode stores settings beside the executable, not with the installed
copy. No release is published by this workflow.

The preview checks only releases from `Earendur1/Arke`. It does not accept unsigned updates
or the upstream signing key. For releases, supply the fork's minisign public key as the
`ARKE_UPDATE_PUBLIC_KEY` Actions variable, and set the matching private key as the
`MINISIGN_SECRET_KEY` Actions secret used by the release job. Never commit or share the
private key. A build made before a key is configured must be replaced with a new trusted
build that embeds the public key before it can install signed updates.

Before publishing any fork release, scope the release workflow's publishing job to
`Earendur1/Arke` and pass the public key variable to both its build and signing steps.
Use a new release version, and test a signed upgrade from the prior fork build.
A branch push by itself is not an app update.
