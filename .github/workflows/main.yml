
name: Deploy MAD.JURA MUSIC DEV

on:
  push:
    branches:
      - main
    paths:
      - 'MAD-JURA-MUSIC-v120-DEV.zip'
      - '.github/workflows/deploy.yml'
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: github-pages
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure GitHub Pages
        uses: actions/configure-pages@v5

      - name: Extract and verify DEV archive
        shell: bash
        run: |
          set -euo pipefail

          ARCHIVE="MAD-JURA-MUSIC-v120-DEV.zip"

          if [[ ! -f "$ARCHIVE" ]]; then
            echo "::error::DEV archive not found: $ARCHIVE"
            exit 1
          fi

          rm -rf _site
          mkdir -p _site
          unzip -q "$ARCHIVE" -d _site

          test -s _site/index.html
          test -s _site/app.js

          grep -Fq 'var BACKSTAGE_DEV=true;' _site/app.js || {
            echo "::error::Not a DEV build"
            exit 1
          }

          grep -Fq 'v120-awards-dev' _site/VERSION.txt || {
            echo "::error::Wrong application version"
            exit 1
          }

          touch _site/.nojekyll

          echo "DEV archive successfully verified."

      - name: Upload GitHub Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: _site

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
