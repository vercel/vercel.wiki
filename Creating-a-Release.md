# Publishing a Release

> **NOTE:** Previously, we used Lerna for publishing new releases, but now we use [Changesets](https://github.com/changesets/changesets).

As PRs are merged into `main`, a pull request is created/updated by Changesets that includes all unpublished changes. It has the title "[Version Packages](https://github.com/vercel/vercel/pulls?q=is%3Apr+is%3Aopen+in%3Atitle+Version+Packages)".

When you want to publish a new release, merge this pull request. Tests do not run for this PR, which means it will require a force merge. A "Release" Github Action will be triggered to publish the release. Once that action is complete, the release is ready.

# Manually test

Install the package from `npm` and do a deploy as a sanity check to ensure that the package looks good.

```
npm i -g vercel@latest
```

# Announcement

That's it! Now you just have to let the people know.
