# Kai Li's Personal Website

[![Check website](https://github.com/Garylikai/Garylikai.github.io/actions/workflows/check-site.yml/badge.svg)](https://github.com/Garylikai/Garylikai.github.io/actions/workflows/check-site.yml)

Source code and content for [garylikai.github.io](https://garylikai.github.io), the personal academic website of Kai Li.

The site presents my research, publications, teaching and mentoring, academic history, reading notes, and selected personal material. It also provides current PDF copies of my curriculum vitae and industry résumé.

## Technology

- [Jekyll](https://jekyllrb.com/)
- [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) 4.28.1, loaded as a remote theme
- [GitHub Pages](https://pages.github.com/) for hosting and deployment
- [Lunr](https://lunrjs.com/) for on-site search
- [MathJax](https://www.mathjax.org/) on pages that contain mathematical notation

## Site structure

| Path | Purpose |
| --- | --- |
| `index.md` | Homepage. |
| `_pages/` | About, Research, Teaching & Mentoring, Reading & Resources, personal material, and academic records. |
| `_pages/grad/` | Graduate coursework, independent-study records, and selected course syllabi. |
| `_pages/undergrad/` | Undergraduate coursework and academic-credit records. |
| `_data/navigation.yml` | Primary navigation. |
| `_data/ui-text.yml` | Theme interface text. |
| `_config.yml` | Site metadata, remote-theme settings, search, analytics, and author information. |
| `_includes/head/custom.html` | Favicon and web manifest links, browser theme color, and conditional MathJax loading. |
| `assets/css/main.scss` | Site-specific visual adjustments layered over Minimal Mistakes. |
| `assets/favicon/` | PNG and SVG icons for browser tabs, Apple touch icons, and Android devices. |
| `images/` | Portrait, photographs, and social-sharing image assets. |
| `favicon.ico` | Icon at the site root for browsers that request the conventional favicon URL. |
| `site.webmanifest` | Website identity, display preferences, theme colors, and icon references. |
| `cv.pdf`, `resume.pdf` | Downloadable career documents. |
| `google05cc6331b7649e10.html`, `baidu_verify_code-zJSaFfyfVI.html` | Search engine ownership verification files. |
| `Gemfile` | Ruby dependencies for building and checking the site. |
| `.github/workflows/check-site.yml` | Automated Jekyll build and internal-link checks. |

## Local preview

Ruby and Bundler are required for a local build. The automated checks use Ruby 3.3.

```bash
bundle install
bundle exec jekyll serve
```

The local site is then available at `http://localhost:4000`. Restart the Jekyll server after changing `_config.yml`.

## Validation and deployment

Changes pushed to the `master` branch trigger two GitHub workflows:

1. GitHub Pages builds and deploys the website.
2. The repository's `Check website` workflow builds the site and uses HTMLProofer to validate internal links.

To run the same checks locally:

```bash
bundle exec jekyll build --trace
bundle exec htmlproofer ./_site --disable-external
```

## Routine maintenance

- Replace `cv.pdf` and `resume.pdf` without changing their filenames so existing links remain valid.
- Keep page permalinks stable. Give every Markdown page a title, permalink, description, layout, and `author_profile` setting in its YAML front matter.
- Use `math: true` only on pages that require mathematical typesetting.
- Keep photographs and social-sharing assets in `images/`. Use web-friendly formats and meaningful alternative text where appropriate.
- Store PNG and SVG favicon variants in `assets/favicon/`. If an icon is renamed or relocated, update its references in `_includes/head/custom.html` and `site.webmanifest` as appropriate.
- Keep `favicon.ico`, `site.webmanifest`, and the search engine verification files at their existing root URLs.
- Review the live site and the automated checks after significant content or dependency changes.

## Attribution and rights

Minimal Mistakes is created by Michael Rose and distributed under the MIT License. See [`LICENSE`](LICENSE) for the retained theme license and attribution.

Unless otherwise stated, the website's original text, photographs, curriculum vitae, résumé, and other personal materials are copyright Kai Li and are not licensed for reuse under the theme's MIT License.
