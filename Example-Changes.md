This page contains example changes to the codebase for a number of tasks.

To see how to set up your development environment, get live previews of changes, or push to the repository, see [this wiki page](https://github.com/LAAC-LSCP/exelang-site/wiki/Local-Development) instead.

## Changing an Image
As explained in [changing text](https://github.com/LAAC-LSCP/exelang-site/wiki/Changing-Text), most of the content is stored in markdown files.

Suppose we wish to change the image for the team member "Alex Eguiluz" on the team page. A quick search of the name in the codebase brings up the markdown file `meet-the-team.md`. At present the relevant section looks like this:

```toml
...
[[team_members]]
name = "Alex Eguiluz"
subteam = "ELSI Team"
description = 'ELSI team member supporting research and technical implementation.'
image = "images/office.jpeg"

    [[team_members.icon_links]]
    url = "mailto:alex.eguiluz@example.com"
    icon = "mail"

    [[team_members.icon_links]]
    url = "https://google.com"
    icon = "world"
...
```

The referenced image _office.jpeg_ can be searched for, or it can be found knowing that all images are located under _/static/images_.

You can change the name to point to another image, or add an image to this folder, say `alex_eguiluz.png` and set `image = "images/alex_eguiluz.png"`.

## Adding an Archive
Also explained in [changing text](https://github.com/LAAC-LSCP/exelang-site/wiki/Changing-Text), markdown files in Hugo come with some TOML-based preamble. The details do not matter significantly. Let us add an archive. Do a quick search for "language archive", for example, and you'll stumble upon `resources.md`. The archives are in a list parameter "archives".

```toml
[[archives]]
title = "HomeBank"
link = "https://talkbank.org/homebank/"
description = "Repository for daylong audio recordings of children's language environments"
icon = "database"

[[archives]]
title = "Databrary"
link = "https://nyu.databrary.org/"
description = "Library for sharing and preserving research data, especially video"
icon = "database"

[[archives]]
title = "Language Archive"
link = "https://archive.mpi.nl/tla/"
description = "Network of digital language archives from around the world"
icon = "database"
```

To add another archive, just add the following code:
```
[[archives]]
title = "My Archive"
link = "https://my_archive.com/"
description = "Another archive"
icon = "database"
```

You will encounter this kind of `[[...]]` syntax in other places—it denotes an element of a list. In general, if there is a list of things—a list of team members, of archives, etc.—you just add another element and it's done.

## Changing an Icon
Similar to images, icons are in their own folder and referenced by name in markdown files. You will find them under `/themes/elsi-theme/layouts/_partials/icons`. Icons are SVG elements. If the icon library is too small, you can find more of them in svg libraries such as [this one](https://www.svgrepo.com/).

In _meet-the-team.md_ we find icons referenced by name.

```toml
...
[[team_members]]
...
    [[team_members.icon_links]]
    url = "https://google.com"
    icon = "world"
...
```
This references `world.html`. You can reference another icon simply by changing the name.

## Changing Colors
Changing colors requires (1) identifying the HTML element whose color you want to change and (2) finding the scss file. There are standard colors available in `_variables.scss`, such as `$elsi-light-blue`.

For example, to change the banner color, we first need to identify the HTML element. Press `CMD⇧C` on Chrome, or go to developer tools and "select an element". The element selected is found to be the `<div>` with class `secondary-banner`. Now you can search for `secondary-banner` in the code, and find it in the `_banner.scss` file. This has `background-color: $elsi-dark-blue`. You can choose from the colors in `_variables.scss`, or use a new color. Here the `$` syntax references a SCSS variable (a feature SCSS has that CSS does not).

Typical SCSS properties for colors are `background-color` and `color` (font color).

Note that if you want to use `rgba` values (rgb with transparency), you need to disable stylelint around them due to Hugo not being able to parse the latest SCSS syntax.

```scss
/* stylelint-disable */
$card-box-shadow-dark:
  rgba(0, 0, 0, 0.05) 0px 4px 6px -1px,
  rgba(0, 0, 0, 0.05) 0px 2px 4px -2px;
/* stylelint-enable */
```