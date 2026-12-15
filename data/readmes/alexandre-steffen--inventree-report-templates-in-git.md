# inventree-report-templates-in-git

Template repo for keeping [InvenTree](https://inventree.org) report and label templates in git, with a one-key render preview from [Zed](https://zed.dev).

- **Version your templates**: history, diffs and review for every change.
- **Preview in Zed**: one task uploads the open template to your InvenTree server, renders it there, and opens the PDF.

## Why this repo

I wanted my InvenTree report and label templates under git instead of living only in the web UI. In my setup, pushing to this repo updates the templates on my production server. That deploy action/workflow is **not included** here, since it depends on my own infrastructure.

What I'm sharing for anyone interested:

- the **folder structure** (one folder per model type, for reports and labels), and
- the **Zed PDF preview** (`.zed/preview.py` plus a task), so I can see the rendered PDF while editing without leaving the editor.

## Personal setup

My setup runs on [Omarchy](https://omarchy.org). Not tested on other distros or other OS.

## Layout

```
reports/<model_type>/*.html   report templates
labels/<model_type>/*.html    label templates
snippets/*.html               report snippets
```

## Setup

1. Create a `.env` in the repo root (gitignored):
   ```
   INVENTREE_URL=https://inventree.example.com
   INVENTREE_TOKEN=inv-...
   ```
2. Needs Python 3 with `requests`.

## Preview

Open a template in Zed and run the `InvenTree preview` task (`task: spawn`). It uploads the file, renders it on the first item of its model, and opens the PDF.

- Overwrites the live template on the server, so use a test instance.
- Snippets: `python3 .zed/preview.py snippets/x.html reports/part/y.html` renders the report with that snippet.
- `--item PK` picks the item to render.

## Template settings

Set InvenTree options in a comment at the top of the template. See `template-header.example.html` for all keys.

```html
{# inventree: name = Delivery Note #}
{# inventree: landscape = true #}
```

Notes:

- Copy the lines you need to the top of a template, above `{% extends %}`.
- Anything you leave out keeps whatever is currently set in InvenTree.
- An unknown key fails the sync run, so typos never pass silently.
- `name` defaults to the filename, `description` defaults to the name.
- `model_type` comes from the directory: `reports/<model_type>/<name>.html`.
- `revision` is managed by InvenTree and bumps on every upload.
