# Happy New Year, Arushi 💛

A scrolling love letter built as a single static page.

**Live:** published as a Claude artifact (see below) — no longer on Vercel.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole site — markup, styles and scripts in one file |
| `photos/` | Web-sized images the page actually loads (~900px) |
| `photos-full/` | The original full-resolution photos |

## Running it

It's plain static HTML. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploying

Pushes to `main` deploy automatically to Vercel. No build step, no dependencies.
