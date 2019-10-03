If you have write access to this repository, this is how you can create a new release:

# Decide Which Channel to Release

Take a moment to think about the where you want to create a release:

- **Canary channel:** This is the channel on which **every commit and PR** should land first. No matter how urgent it is to ship the commit to our users, it has to land here. It is used for testing and making sure everything is working as expected before shipping it to the stable channel.

- **Stable channel:** This is the golden master. On this channel, only commits that have been tested on the canary channel for some time can be released. All users will receive releases created on this channel.

## Canary Release

Shipping canary is only one step.

```sh
yarn publish-canary
```

This will commit to the canary branch and GitHub Actions will publish the release to npm and create git tags.

## Stable Release

Performing a stable release requires a few steps.

### Cherry-pick Commits

Before you can release the **stable channel**, you'll need to select which commits should be released.

First, generate a diff between canary and master branches with the following script:

```sh
yarn diff
```

While viewing the diff, cherry pick each [canary](https://github.com/zeit/now/commits/canary) commit hash (from oldest to newest) to the [master](https://github.com/zeit/now/commits/master) branch. Do not cherry pick commits that begin with the message "Publish" (the script above should have filtered those out).

```sh
git checkout master
git cherry-pick <CANARY_HASH_20190105>
git cherry-pick <CANARY_HASH_20190106>
# ... etc ...
```

Verify that the only changes between master and canary are the package.json version field.

```sh
git diff canary
```

### Generate Release Notes

After all the commits are on the master branch, run the following script to generate a change log.

```sh
yarn changelog
```

Save changelog output for the last step below.

### Publish the Release

Ship it with the following script:
 
```sh
yarn publish-stable
```

You will be asked to select a semantic version (major/minor/patch) for each package that has changed since the previous release.

After selecting the versions, a Publish commit will be seen on the master branch as well as tags.

Then GitHub Actions will build and publish the release to npm.

### GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `now@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".