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