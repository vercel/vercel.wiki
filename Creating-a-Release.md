If you have write access to this repository, this is how you can create a new release:


## Generate Release Notes

First, run the following script to generate a change log.

```sh
yarn changelog
```

Save changelog output for the last step below.

## Create the Release

In order to create a new release, run one of the following commands:

- `yarn publish-canary`: Creates a canary release, `now@canary`. When committing a new feature, make sure it's available under a feature flag so that it won't block stable releases.
- `yarn publish-stable`: Creates a stable release, `now@latest`. Make sure you are only releasing things that are either well tested or available behind a feature flag.

## Skipping Changes

If you don't want to release certain packages, that's not a problem. Just skip them:

```sh
yarn publish-stable --ignore-changes="**/test/**"
```

## Forcing Changes

Sometimes you'll see "No changed packages to version". You can force all packages to be published with the [--force-publish](https://github.com/lerna/lerna/blob/master/commands/version/README.md#--force-publish) flag.

```sh
yarn publish-stable --force-publish
```

## Create GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `now@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".