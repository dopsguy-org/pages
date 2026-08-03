# Pages

Documentation site source, built with [MkDocs](https://www.mkdocs.org/) and the Material theme, published to GitHub Pages.

## Local development

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open http://127.0.0.1:8000/.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.
