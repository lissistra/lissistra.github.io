# lissistra.github.io

My personal portfolio site, built with Quarto.

## Structure

```
_quarto.yml        site settings, navbar, theme
custom.scss        colours and fonts (forest green / off-white)
index.qmd          About page (home)
projects.qmd       auto-generated grid of everything in projects/
cv.qmd             CV page (+ files/Lissi_Strasser_CV.pdf)
projects/
  _template/       copy this to start a new project
  margherita-index/
  do-hits-travel/
docs/              rendered site (generated — don't edit by hand)
```

## Adding a project

1. Copy `projects/_template/` to `projects/my-new-project/`
2. Fill in the front matter (title, description, date, categories)
3. Optional: add `thumbnail.png` in that folder and uncomment `image:`
4. Delete `draft: true` when it's ready to show
5. `quarto preview` to check, then render + push (below)

The projects page picks it up automatically.

## Day-to-day commands

```bash
quarto preview      # live preview while editing
quarto render       # build the site into docs/
```

In RStudio: open the `.Rproj`, then use the **Build → Render Website** tab.

## Publishing (GitHub Pages)

One-time:
1. Create a public GitHub repo named exactly **lissistra.github.io**
2. Push this folder to it
3. Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `/docs`

Every update after that:
```bash
quarto render
git add . && git commit -m "update site" && git push
```
Live at https://lissistra.github.io within a minute or two.
