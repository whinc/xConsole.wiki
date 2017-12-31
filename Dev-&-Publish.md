**Introduction to Branchs**

`master` branch holds stable codebase and deploy github pages to `gh-page` branch

`publish` branch is used to publish package to npm

`gh-page` branch holds github pages(Only updated by `gh-pages` command)

`dev-xx` is feature branchs

**Publish to npm repository**

* checkout `publish` branch
* merge `master` branch into `publish`(solve conflicts if there are)
* keep branch clean
* run `npm run publish:<major|minor|patch>` to publish package to npm repository

**Publish github pages**
* checkout `master` branch
* run `npm run deploy` to publish demo pages under `build` directory to github pages