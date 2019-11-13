If you have write access to this repository, this is how you can create a new release:

- [Canary Channel](#canary-channel)
- [Stable Channel](#stable-channel)

# Canary Channel

When committing a new feature, make sure it's available under a feature flag so that it won't block stable releases.

```sh
yarn publish-canary
```

This will create a canary release that can be installed with `npm i -g now@canary`.

# Stable Channel

Remember that both Stable and Canary are released from the master branch.

## Generate Release Notes

First, run the following script to generate a change log.

```sh
yarn changelog
```

Save changelog output for the last step below.

## Create the Release

Make sure you are only releasing things that are either well tested or available behind a feature flag.

Typically, you only need to run the following:

```sh
yarn publish-stable
```

### Skipping Changes

If you don't want to release certain packages, that's not a problem. Just skip them:

```sh
yarn publish-stable --ignore-changes="**/test/**"
```

### Forcing Changes

Sometimes you'll see "No changed packages to version". You can force all packages to be published with the [--force-publish](https://github.com/lerna/lerna/blob/master/commands/version/README.md#--force-publish) flag.

```sh
yarn publish-stable --force-publish
```

## Create GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `now@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".

## Finally

After shipping a stable release, the versions get bumped as expected. Some tests rely on the canary versions so its best to ship canary shortly after shipping stable.

```
yarn publish-canary --force-publish
```