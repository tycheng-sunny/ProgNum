# ProgNum supplementary materials: Basic Python Programming for Astronomers

Course website: <https://tycheng-sunny.github.io/ProgNum>

## Editing the site

| To change | Edit |
|---|---|
| Home page | `index.md` |
| A lesson | the matching file in `lessons/` |
| Site title, links at the top | `_config.yml` |
| Images | add them to `assets/images/` |

## Adding a lesson

1. Copy `lessons/_template.md` and rename it, e.g. `lessons/loops.md`. Don't start the name with `_`, or the page won't be published.
2. Change `title`, `description` and `nav_order` at the top. `nav_order` sets the position in the menu.
3. Write the lesson in Markdown.
4. Commit and push. The menu and lesson list update by themselves. Add a link in `index.md` if you want it on the home page.

Built with [Just the Class](https://github.com/kevinlin1/just-the-class) and [Just the Docs](https://github.com/just-the-docs/just-the-docs).
