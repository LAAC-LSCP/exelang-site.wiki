Hugo has this feature of [shortcodes](https://gohugo.io/content-management/shortcodes/). This is a way to transpile markdown to custom reusable web components. I have chosen to use this feature for the documentation pages, since they're more prone to change.

Take for instance the BabyHubert documentation page. It has a list of buttons with links to them, a kind of button list that you also see in other places in the documentation. The way it is coded is as follows:

```markdown
{{< link-buttons >}}
    {{< link-button
        title="BabyHubert Overview"
        left_icon="book"
        right_icon="download"
        href="https://www.google.com/"
        type="download"
    >}}
    {{< link-button
        title="ELSI User Manual (PDF)"
        left_icon="paper-with-dog-ear"
        right_icon="download"
        href="https://www.google.com/"
        type="download"
    >}}
    {{< link-button
        title="View on GitHub"
        left_icon="github"
        href="https://www.google.com/"
    >}}
{{< /link-buttons >}}
```

The link-buttons and link-button elements are specified under /themes/elsi/layouts/shortcodes/link-buttons.html /themes/elsi/layouts/shortcodes/link-button.html respectively. When Hugo builds your site, it transpiles this markdown to HTML according to the shortcode code I have defined there.

You will find similar shortcodes in other places, such as
- Shortcodes to add different sorts of grids of items
- Shortcodes to add notes
- Shortcodes to add media

Since the docs pages are prone to change, I will add that to create a new documentation page, you can either

(1) Run `hugo new content documentation/bundle/my_file.md` and start adding stuff

(2) Copy one of the doc files in the bundle and just do it manually

If you're developing with Hugo, I should note that Hugo's watch feature is a bit buggy with shortcode html files, and that often you have to manually restart `hugo server`.

There are also shortcodes for embedding a page. Embedding a page is not always possible for security reasons, but many websites do it (e.g., GitHub pages, readthedocs), or create dedicated links for embedding purposes (e.g., YouTube).

To embed a webpage is easy. Here's an example from the VTC2 documentation
```markdown
{{< iframe
    src="https://arxaqapi.github.io/LAAC-LSCP-documentation/"
    title="VTC2 Docs"
    height="480"
>}}
```

Here the height is in pixels.