If you have write access to this repository, this is how you can create a new release:

- [Canary Channel](#canary-channel)
- [Stable Channel](#stable-channel)

# Canary Channel

When committing a new feature, make sure it's available under a feature flag so that it won't block stable releases.

```sh
yarn publish-canary
```

This will create a canary release that can be installed with `npm i -g vercel@canary`.

# Stable Channel

Remember that both Stable and Canary are released from the master branch.

## 1. Generate Release Notes

First, run the following script to generate a change log.

```sh
yarn changelog
```

Save the Change Log output for the last step below.

## 2. Create the Release

Make sure you are only releasing things that are either well tested or available behind a feature flag.

After generating the Change Log, you should see a command at the bottom to publish all modified packages.

### Selective Publishing

This is not recommended and should only be used for emergency fixes. Proceed with caution.

You can publish a specific package with the flag `--force-publish=@vercel/next`. Alternatively, you can skip packages or files that may have changed with the flag `--ignore-changes="**/test/**"`.

However, this will make the next stable release confusing because it tracks changes between stable releases. So please avoid doing this unless you let the team know.

You can force all packages to be published with the [--force-publish](https://github.com/lerna/lerna/blob/master/commands/version/README.md#--force-publish) flag by itself.

## 3. Create GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `vercel@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".
