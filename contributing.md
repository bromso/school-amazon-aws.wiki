# Contributing

## Table of Content

- [Submitting changes](#submitting-changes)
- [Issues and labels](#issues-and-labels)
- [Commit with Terminal commands](commit-with-terminal-commands)
- [Commit with Commitizen](#commit-with-commitizen)

## Submitting changes

If this is the first time you are contributing to an Open-Source project we would really appreciate if you would read the [Open-Source.guide](https://opensource.guide/) before committing.

## Issues and labels

| Type             | Git Label                                                                                                                     | Explanation                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| bug              | ![bug label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/labels/label-bug.svg)                    | A bug fix                                                      |
| feature          | ![feature label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-feature.svg)                   | A new feature                                                  |
| documentation    | ![documentation label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-documentation.svg)       | Documentation improvements                                     |
| style            | ![style label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-style.svg)                       | Changes made white-space, formatting, missing semi-colons, etc |
| refactor         | ![refactor label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-refactor.svg)                 | A code change that neither fixes a bug nor adds a feature      |
| performance      | ![performance label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-performance.svg)           | Performance improvements                                       |
| test             | ![test label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-test.svg)                         | Add missing tests                                              |
| chore            | ![chore label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-chore.svg)                       | Changes the build process                                      |
| released         | ![released label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-released.svg)                 | Used by Semantic-Release-Bot                                   |
| duplicate        | ![duplicate label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-duplicate.svg)               | This issue or pull request already exists                      |
| wontfix          | ![won't fix label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-wontfix.svg)                 | This will not be worked on                                     |
| helpwanted       | ![help wanted label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-help-wanted.svg)           | Extra attention is needed                                      |
| question         | ![question label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-question.svg)                 | Further information is requested                               |
| good first issue | ![good first issue label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-good-first-issue.svg) | Good for newcomers                                             |

## Commit with Terminal commands

Our bug tracker utilizes several labels to help organize and identify issues. Here's what they represent and how we use them:

Always write a clear log message for your commits. One-line messages are fine for small changes, but bigger changes should look like this:

```sh
$ git commit -m "feat: A brief summary of the commit"
```

| Type                | Explanation                                                    | Semver (eg. 1.5.2) | Git Message Example                                    |
| ------------------- | -------------------------------------------------------------- | ------------------ | ------------------------------------------------------ |
| **fix**             | A bug fix                                                      | x.x.**1**          | **fix:** _update package.json_                         |
| **feat**            | A new feature                                                  | x.**1**.x          | **feat:** _add new eslint to package.json_             |
| **BREAKING CHANGE** | A major change                                                 | **1**.x.x          | **BREAKING CHANGE:** _upgrade to strapi 3 & gatsby 3_  |
| **docs**            | Documentation improvements                                     |                    | **docs:** _update README.md_                           |
| **style**           | Changes made white-space, formatting, missing semi-colons, etc |                    | **style:** _add styles in breadcrumb component_        |
| **refactor**        | A code change that neither fixes a bug nor adds a feature      |                    | **refactor:** _fixed better intendation in index.html_ |
| **perf**            | Performance improvements                                       |                    | **perf:** _add tree-shaking to webpack_                |
| **test**            | Add missing tests                                              |                    | **test:** _add test to .travis.yml_                    |
| **chore**           | Changes the build process                                      |                    | **chore:** _update .travis.yml & netlify.toml_         |

## Commit with Commitizen

```sh
$ cz
```

## Git branches

| Name               | Fixed name | Run Test            | Description                                       |
| ------------------ | ---------- | ------------------- | ------------------------------------------------- |
| **Main**           | ❎         | 👍 Semantic Release | Public, Semantic Release bot & publish on Netlify |
| **[Pull request]** |            | 👍 Lighthouse       | Pull request made from Next to Main               |
| **Next**           | ❎         |                     | Beta/Stage                                        |
| **"Develop"**      |            |                     |                                                   |

```text
◎ <-- Main
┃
┠─[Pull request]─╮
┃                ⊙ <-- Next
┃                │
┃                ├┄┄┄┄┄╮
┃                │     ┆
┃                │     ◌ <-- "Develop"
┃                │     ┆
┃                │     ┆
●                ○     ◌
```

## Releases

See the Releases section of our GitHub project for [CHANGELOG](https://github.com/bromso/school-amazon-aws/blob/main/CHANGELOG.md) for each release version of MaterialUI projects.

## Checking coding style

Run `yarn` & `yarn test` before committing to ensure your changes follow our coding standards.
