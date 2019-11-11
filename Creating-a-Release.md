If you have write access to this repository, this is how you can create a new release:

## Create the Release

In order to create a new release, run one of the following commands:

- `yarn publish-canary`: Creates a canary release. When committing a new feature, make sure it's available under a feature flag, otherwise it will cause problems when `canary` is merged into `master`.
- `yarn publish-stable`: Creates a stable release. Make sure you are only releasing things that are either well tested or available behind a feature flag.

## Generate Release Notes

After all the commits are on the master branch, run the following script to generate a change log.

```sh
yarn changelog
```

Save changelog output for the last step below.

### GitHub Release

Visit the [GitHub Tags](https://github.com/zeit/now/tags) page and find the tag that was just created. It should begin with `now@`. Click the three dots on the right side of the tag and select "Create Release". Leave the title blank and then copy/paste the release notes from the previous step. Then click "Publish Release".