**Branch**

`master` branch holds stable codebase and deploy github pages to `gh-page` branch

`publish` branch is used to publish package to npm

`gh-page` branch holds github pages

`dev-xx` is feature branchs

**Publish workflow**

* checkout `publish` branch
* merge `master` branch into `publish`(solve conflicts if there are)
* keep branch clean
* run `npm run publish:<major|minor|patch>` to publish package to npm repository
* run `npm run deploy` to publish demo page to github pages