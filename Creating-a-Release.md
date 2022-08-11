# WIP: This page is out of date. We're working on an updated versions. Ask the team in Slack if you have questions.

---


If you have write access to this repository, this is how you can create a new release:

- [Canary Channel](#canary-channel)
- [Stable Channel](#stable-channel)

# Canary Channel

When committing a new feature, make sure it's available under a feature flag so that it won't block stable releases.

```sh
yarn publish-canary
```

This will create a canary release that can be installed with `npm i -g vercel@canary`.

> :star: If you need to manually update the version (for example, a major version update) then please create a separate PR with the package.json file changes.

For example, let's say we want to manually update the major version for `@vercel/build-utils` to 10.0.0 and publish a canary version of that.

1. update the `version` field in `packages/build-utils/package.json`
2. find and update all references to the new version of `@vercel/build-utils` in each package
3. push changes and create a PR
4. once PR is merged, pull down the latest code from `main`
5. open up a shell and execute `yarn publish-canary`

The new version should publish to NPM successfully

# Stable Channel

Remember that both Stable and Canary are released from the `main` branch.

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

### Manual Publishing

This is not recommended and should only be used for emergency fixes. Proceed with caution.

Take a look at [d3148df](https://github.com/vercel/vercel/commit/d3148dffaae7db80ef23e48ebb95ac7fac70dc58) and note the commit comment shows only one package but two packages were modified.

The idea is that the CLI package should be bumped but we don't want to release it, so we instead manually do the following:

```sh
git add .                      # should only be two package.json files changed
git commit                     # use the normal commit message for the package to publish
git tag @vercel/next@2.6.8     # use the version from package.json
git push origin main --tags    # push both main commit and the new tag
```

The GitHub Action will recognize the tag and publish the package to npm.

## 3. Create GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `vercel@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".
