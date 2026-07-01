The latest build of the development branch can be found [here](https://github.com/dcs-retribution/dcs-retribution/actions/workflows/build.yml?query=branch%3Adev+event%3Apush). That page shows the build for every change that goes into our development branch. Builds at the top of the page are newer. If you click on them and are logged in to GitHub, you can download the release from the "Artifacts" section of the page.

**This is a development branch. Occasionally, there are broken things. But it's still better to use a current build that supports the latest version of DCS than an old build that does not support the current DCS version.**

**Save games almost always work across builds (we strive for compatibility), but you should back up any save games you definitely don't want to lose before loading them with a development build, just in case.**

# Downloading an alpha or beta build
1. Make sure you are signed in to Github. Github does not allow downloading of preview builds without an account.
2. There is no separate "beta" build offered right now — almost all active users are on the alpha (preview) build, and that is what we recommend. (A betas notification channel still exists for `test*` branch builds, but you normally won't need one.)
3. Alpha builds do occasionally contain uncaught bugs. But generally, they are fine for use. If you notice what you think might be a bug in the latest alpha build, report it on the discord and we will investigate.
4. Get the latest alpha build one of two ways: open the [dev-branch builds on GitHub Actions](https://github.com/dcs-retribution/dcs-retribution/actions/workflows/build.yml?query=branch%3Adev+event%3Apush), or click the latest link in the **#alphas** channel on our Discord. Both lead to the same build artifact.
5. The download link is at the bottom of the page after you click on a build. Look for the section titled "Artifacts".
6. If the zip file you have downloaded does not contain an executable, you have likely downloaded the source code instead of the compiled build. This typically happens because you are not logged in on Github.
7. Do not overwrite one build with another. Delete all of the old build's files first.

# Downloading a preview build of a specific Pull Request
Note: You should only follow the instructions below if you are looking to download the preview build from a SPECIFIC pull request that has not been merged into the main dev branch (e.g. if we have suggested on the Discord that you do so for testing purposes), not if you're just looking for the latest alpha or beta build. It is likely that you will encounter problems if you download a random unmerged pull request. For most folks, this is not something you would need to do. See the section above for alpha/beta build instructions.

Click on the Pull Request you are interested in, then click on "Checks"
![image](https://github.com/user-attachments/assets/70fd17bd-cc6a-4a12-9eb7-bc48c8d803db)
![image](https://github.com/user-attachments/assets/dcd03ed5-2ab9-4c42-9ce0-864114ae3ab8)
Scroll down to the bottom of the page to download the artifact with the PR changes incorporated. You need to be logged in to Github to see it.
![image](https://github.com/user-attachments/assets/513d1f1b-4b8d-4820-8891-e87fc951c236)