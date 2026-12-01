# My Portfolio

## Put it online (about 5 minutes, no coding)

1. Extract this zip on your computer.
2. On github.com, click **+ → New repository**.
   Name it exactly `yourusername.github.io` (use your real GitHub username) and set it to **Public**.
3. Click **uploading an existing file**, then drag in the CONTENTS of the extracted folder
   (`_config.yml`, `index.md`, `README.md`, and the `assets` folder), not the zip itself.
   Click **Commit changes**.
4. Go to **Settings → Pages**. Under Source choose **Deploy from a branch**,
   pick **main** and **/ (root)**, then **Save**.
5. Wait 1–3 minutes and open `https://yourusername.github.io`.

## How to edit

- **Name, tagline, photo:** open `_config.yml` and click the pencil icon.
- **Everything else (about, projects, contact):** open `index.md` and click the pencil icon.
  Change the text, then click **Commit changes**. The site updates by itself.

## Markdown cheat sheet

- `# Big heading`, `## Section heading`, `### Small heading`
- `**bold**` and `*italic*`
- `[link text](https://example.com)`
- `![description](assets/photo.jpg)` shows an image you uploaded to the assets folder
- `- item` makes a bullet list
- `---` draws a divider line

## Tips

- Use lowercase file names with no spaces for images (`my-photo.jpg`, not `My Photo.jpg`).
- To change the look, replace the `theme:` line in `_config.yml` with another official theme,
  such as `jekyll-theme-cayman`, `jekyll-theme-slate`, or `jekyll-theme-midnight`.
