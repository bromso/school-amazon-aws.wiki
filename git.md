# <img src="https://cdn.svgporn.com/logos/git-icon.svg" alt="Git logo" height="48" width="48" /> Git

## Table of Content

- [Branches](#branches)
- [Issues & Labels](#issues-&-labels)
- [Commit](#commit)
- [Commitizen](#commitizen)

## Branches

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

## Issues & Labels

| Type             | Git Label                                                                                                                     | Explanation                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| bug              | ![bug label](https://github.com/bromso/school-amazon-aws/blob/master/docs/img/labels/label-bug.svg)                           | A bug fix                                                      |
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

## Commit

How to commit with Terminal commands

Our bug tracker utilizes several labels to help organize and identify issues. Here's what they represent and how we use them:

Always write a clear log message for your commits. One-line messages are fine for small changes, but bigger changes should look like this:

```sh
$ git commit -m "feat: A brief summary of the commit"
```

| Type               | Explanation                                                    | Semver (eg. 1.5.2) | Git Message Example                                |
| ------------------ | -------------------------------------------------------------- | ------------------ | -------------------------------------------------- |
| `fix:`             | A bug fix                                                      | x.x.**1**          | `fix: update package.json`                         |
| `feat:`            | A new feature                                                  | x.**1**.x          | `feat: add new eslint to package.json`             |
| `BREAKING CHANGE:` | A major change                                                 | **1**.x.x          | `BREAKING CHANGE: upgrade to strapi 3 & gatsby 3`  |
| `docs:`            | Documentation improvements                                     |                    | `docs: update README.md`                           |
| `style:`           | Changes made white-space, formatting, missing semi-colons, etc |                    | `style: add styles in breadcrumb component`        |
| `refactor:`        | A code change that neither fixes a bug nor adds a feature      |                    | `refactor: fixed better intendation in index.html` |
| `perf:`            | Performance improvements                                       |                    | `perf: add tree-shaking to webpack`                |
| `test:`            | Add missing tests                                              |                    | `test: add test to .travis.yml`                    |
| `chore:`           | Changes the build process                                      |                    | `chore: update .travis.yml & netlify.toml`         |

## Commitizen

Commit with Commitizen

```sh
$ cz
```
