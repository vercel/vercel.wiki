If you have write access to this repository, this is how you can create a new release:

### 1. Deciding on Which Channel to Release

Take a moment to think about the where you want to create a release:

- **Canary channel:** This is the channel on which **every commit and PR** should land first. No matter how urgent it is to ship the commit to our users, it has to land here. It is used for testing and making sure everything is working as expected before shipping it to the stable channel.

- **Stable channel:** This is the golden master. On this channel, only commits that have been tested on the canary channel for some time can be released. All users will receive releases created on this channel.

### 2. Switch to the Branch of Your Choice

Depending on the channel you have picked earlier, you now need to switch your local Git repository to one of the following branches:

- [canary](https://github.com/zeit/now-cli/tree/canary) for releases on the **canary channel**
- [master](https://github.com/zeit/now-cli/tree/master) for releases on the **stable channel**

### 3. Deciding Whether to Move Commits

If you are about to do a release on the **stable channel**, make sure to use `git cherry-pick` (not `git merge`, because that will include the release commits) to move over commits from the [canary](https://github.com/zeit/now-cli/tree/canary) to the [master](https://github.com/zeit/now-cli/tree/master) branch.

### 4. Generate the Release

As the next step, you need to run [release](https://github.com/zeit/release). It is used to automatically create a release commit, tag and [GitHub Release](https://help.github.com/articles/creating-releases/) for you. When run, it will only ask you to categorize the chances – that is it.

**IMPORTANT:** Only create draft releases, publishing is done in step 5.

- **Stable release:** Run `release <major|minor|patch>` (depending on the version bump you're planning to do) on the `master` branch.

- **Canary release:** Run `release pre` on the `canary` branch.

### 5. Publishing the Release

After you've run the command, monitor [this page](https://circleci.com/gh/zeit/workflows/now-cli) and wait for Circle CI to upload the binaries to the release. Once that's done and the tests are passing, hit "Publish" on the GitHub release.

**That's all that has to be done.** The npm release will be handled by the CI automatically.