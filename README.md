# Notes

A static documentation website built with [MkDocs](https://www.mkdocs.org/) and the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

## Prerequisites

- Python 3.12 or later
- pip

## Install

Install the required Python packages:

```powershell
python -m pip install --upgrade pip
python -m pip install mkdocs mkdocs-material
```

## Run locally

Start the local development server:

```powershell
python -m mkdocs serve
```

Open `http://127.0.0.1:8000/` in a browser. MkDocs automatically rebuilds the site when documentation files change.

## Build

Build the static website into the `site/` directory:

```powershell
python -m mkdocs build
```

Validate links and configuration in strict mode:

```powershell
python -m mkdocs build --strict
```

The generated `site/` directory is ignored by Git.

## Create a new page

Add a Markdown file under `docs/`. For example:

```powershell
New-Item -ItemType File -Path docs\Notes\example.md
```

Then add the page to the `nav` section in `mkdocs.yml`.

## Check project status

```powershell
git status
git diff
```

## Commit changes

```powershell
git add .
git commit -m "Update documentation"
```

## Deployment

The GitHub Actions workflow in `.github\workflows\deploy.yml` automatically builds the site and publishes it to the `gh-pages` branch of this repository when changes are pushed to `main`. In the repository's GitHub Pages settings, select `gh-pages` as the publishing source and `/ (root)` as the folder. The default site URL is `https://raghupatel-gv.github.io/notes/`.
