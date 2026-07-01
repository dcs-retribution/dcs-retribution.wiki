To release a new version of DCS Retribution:

1. Make sure the version number and changelog are up to date in the release branch. If the changelog needs to be updated, fix it in `dev` first and cherry-pick the updates to the release branch so they stay in sync.
2. Announce a preview build in #:loudspeaker:preview with the link to the GitHub Action for the specifc branch before creating the Release and wait some time. This allows to get some feedback on the build
3. When everything is ready for release tag the corresponding release branch. Format for release tags is `$MAJOR.$MINOR.$PATCH` (the project is on the 1.x scheme — e.g. `1.6.0`). **Do not create a release.** A release will be created and published automatically by the GitHub action from the tag. For example: `git tag 1.6.0 && git push origin 1.6.0` (push the specific tag rather than `--tags`, which would push every local tag).
4. Smoke test the tagged build
5. Update the bug templates in .github to allow reporting bugs against the new release. Old versions should be removed.
6. Verify the release. The GitHub action publishes the release automatically (non-draft) as soon as the tag is pushed, with the description pre-filled from the changelog — there is no manual "promote to release" step. Just confirm it appears correctly in [Releases](https://github.com/dcs-retribution/dcs-retribution/releases).
7. Announce the release in #:loudspeaker:releases in Discord.