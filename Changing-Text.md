# Changing Content
It is easy to change content. The way to change the content is essentially by changing the code in this repository.

You can open a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), which also runs some automated checks against your code (does it build? Is it formatted nicely?). If you are unfamiliar with pull requests, it is easier instead to "push changes to main". We will keep things simple and show you how to do everything on the main branch.

## Pulling and Pushing Content
We will start with an example. The simplest way to change content is simply by changing some text. Suppose you wanted to change the text describing the ExELang colloquiem.

Find a folder where you want to put your code. Clone the repository
```bash
git clone git@github.com:LAAC-LSCP/exelang-site.git
cd exelang-site
git checkout main
```

Now you can go ahead and change content. Open your IDE and find some text, such as "A collaborative initiative bringing together researchers from around the world to advance our understanding of early language development through large-scale data collection and analysis" (from the consortium component on the home page), in `exelang-site/content/home/consortium.md`. Makes some changes to this text and save.

Run `git status` to see your changes. You will see the "consortium.md" in red. Your stages to this file are as yet unstaged. Stage your changes with `git add .`, run `git status` again and note the text has turned green. This signifies that if you run a commit, like `git commit -m "changed consortium header"`, these changes will be added to the commit.

```bash
git add .
git commit -m "changed consortium header"
# show the git log (click "q" on your keyboard to step out of the log view)
git log
```

At this point you will have successfully created a commit on the main branch. Your changes only exist on your local computer. You want to "push" them to the remote (GitHub) repository. You can push your changes like this

```bash
git push origin main
```

Go to https://github.com/LAAC-LSCP/exelang-site, refresh, and search for "changed consortium header". You will find your commit message in the latest commit.

When you pushed to main, you also started a deployment workflow. Your changes will automatically be deployed online (assuming that your code actually builds). If you wait a minute, then go to the website, you will see your changes have taken effect! Very easy.

NOTE! pushing directly to main won't work unless you're a code owner to this repository. You are a code owner if either (1) you've been manually assigned this role (under the repository settings) or (2) you belong to the LAAC-LSCP GitHub organization. If you are not a code owner, you can always make changes by [creating a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request), but this is a more complex workflow.

ANOTHER NOTE! I have seen in the past people unable to pull/push to GitHub. This likely just means you haven't [configured SSH authentication](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) for GitHub on your machine.

## How Content is Stored
We did our best to keep content in the markdown files. Generally

- .md (markdown) files contain every single 

### More on markdown files
Markdown files follow a [certain syntax](https://markdownguide.offshoot.io/getting-started/). Hugo—the static website generator—knows how to convert different markdown expressions, such as headers, to corresponding HTML.

Hugo also supports some preamble that follows the [TOML](https://toml.io/en/) format. This preamble is demarcated by two `+++` lines.

```markdown
# consortium.md
+++
date = '2026-03-22T00:17:14+01:00'
draft = false
title = 'Consortium'
headless = true

[link]
url = "https://www.wikipedia.org/"
descriptive = "Learn More About EL1000"
+++

## EL10000 Consortium

A collaborative initiative bringing together researchers from around the world to advance our understanding of early language development through large-scale data collection and analysis
```

You can think of the TOML-based preamble as parameters to pass in. In our case, there are standard `date`, `draft`, `title` and `headless` parameters. There is also a `link` struct or object which contains the `url` and `descriptive` parameters. The details of the TOML language, or the manner in which these parameters get passed down into the HTML aren't particularly important. Just know that text also resides here.

One family of structures that are important to recognize are TOML lists. An example is from the partners component on the homepage:

```markdown
...
[[partners]]
name = "ENS Paris"
location = "France"

[[partners]]
name = "University of Tokyo"
location = "Japan"

[[partners]]
name = "Tampere University"
location = "Finland"

[[partners]]
name = "CNRS"
location = "France"
...
```
Here `partners` is a list parameter with four distinct elements. Every element has a `name` and a `location` parameter. In many cases you can safely add additional elements to the list.

For more details on the development process, see the wiki page on local development.