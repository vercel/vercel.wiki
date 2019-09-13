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

Before you can release the **stable channel**, make sure to use `git cherry-pick` (not `git merge`, because that will include the release commits) to move over commits from the [canary](https://github.com/zeit/now/tree/canary) to the [master](https://github.com/zeit/now/tree/master) branch, ideally in the same order chronologically. Do not cherry pick commits with the message "Publish".

You can perform a diff between canary and master branches with the following script:

```sh
git checkout canary && git pull
git log --pretty=format:"%s [%an]" | grep -v "^Publish" > /tmp/canary.txt
git checkout master && git pull
git log --pretty=format:"%s [%an]" | grep -v "^Publish" > /tmp/master.txt
diff /tmp/canary.txt /tmp/master.txt
```

Verify that the only changes between master and canary are the package.json version field.

```sh
git diff origin/canary
```

### Generate Release Notes

After all the commits are on the master branch, run the following script to generate a change log.

```sh
git log --pretty=format:"- %s [%an]" `git log --pretty=format:"%s %H" | grep "^Publish" | head -n 1 | awk '{ print $NF }'`...HEAD
```

### Publish the Release

Ship it with the following:
 
```sh
yarn publish-stable
```

This will commit to the master branch and GitHub Actions will publish the release to npm and create git tags.

### GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `now@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".