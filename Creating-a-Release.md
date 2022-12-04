# Publishing a Release

Get the latest code from `main` locally. Then run:

```
yarn changelog
```

> Note: You may need to run `git fetch --all` to pull the latest branches/tags before running `yarn changelog`

This will print out the changelog for the release notes as well as a `lerna` command to run that will publish the appropriate packages. It will look something like:

```
npx lerna version --message "Publish Stable" --exact --force-publish=vercel,@vercel/frameworks
```

Run this command. You will be prompted for package versions updates to be made on each package that needs one. To determine what kind of update (patch, minor, major) needs to be made on each package, look through the [recent commits](/vercel/vercel/commits/main) since the last "Publish Stable" commit.

For each commit, check the related Pull Requests (PR). Each PR will have a semver tag (patch, minor, or major) and one-to-many area tags (like cli, build-utils, go) that correspond to packages.

For each package label, find the highest-valued semver label (major, minor, then patch) that's on the same PR. That's the version increment you need to specify when prompted by the `lerna` command.

Follow all prompts and confirm your choices. This will create a "Publish Stable" commit, push it to `main`, tag it with the latest version number of `vercel`, and kick off a Github Action to publish the new releases to `npm`.

# Wait for Publish to npm

Go to the [Github Actions](https://github.com/vercel/vercel/actions) and find the in progress "Publish Stable" action that has a description of "Publish"--not "Tests" or anything else.

Watch for this action to complete. Once it has, you can create the release notes.

# Release Notes

Find the tag created for the latest `vercel` version (usually the one at the top) in the [tags list](https://github.com/vercel/vercel/tags). Click on it and click "Create release from tag".

Paste the changelog output (except for the `lerna` command`) from the `yarn changelog` command previously exceuted into the release notes. Review the notes for anything that looks strange. If it's all good, and you waited for the Github Action to publish to `npm`, click "Publish release".

# Manually test

Install the package from `npm` and do a deploy as a sanity check to ensure that the package looks good.

# Announcement

That's it! Now you just have to let the people know.
