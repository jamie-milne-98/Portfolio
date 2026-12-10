# Portfolio website

Source for my portfolio site, built with [Quarto](https://quarto.org) and served by Cloudflare Workers as static assets. Each project's code lives in its own repository; this repo holds only the site.

## Edit and publish

```bash
quarto preview        # live preview while editing
quarto render         # writes the site to _site/
git add -A && git commit -m "Update site" && git push
```

Always run `quarto render` before pushing. Cloudflare deploys the committed `_site/` folder and does not build anything itself.

## Add a project

1. Copy `projects/fitness-analytics/` to `projects/<project-name>/`.
2. Edit `index.qmd`: title, `description` (the question and headline result, which becomes the card text), date, categories, the GitHub link, and the write-up sections.
3. Put the chart PNG in the folder and set `image: chart.png`.
4. Set `draft: false`, render, commit and push.

Link back to the project page from the project repo's README.
