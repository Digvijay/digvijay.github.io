# 🌌 digvijay.dev

[![GitHub Pages Deployment](https://github.com/Digvijay/digvijay.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/Digvijay/digvijay.github.io/actions/workflows/deploy.yml)
[![Node.js](https://img.shields.io/badge/Node.js-v22-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Jekyll](https://img.shields.io/badge/Jekyll-v4.3-CC0000?logo=jekyll&logoColor=white)](https://jekyllrb.com/)
[![Cloudflare CDN](https://img.shields.io/badge/Cloudflare-CDN_%26_Workers-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)
[![Decap CMS](https://img.shields.io/badge/Decap_CMS-WYSIWYG-FF6000?logo=decapcms&logoColor=white)](https://decapcms.org/)

Source code for [digvijay.dev](https://digvijay.dev) - static blog and profile site built with Jekyll, Decap CMS, Cloudflare Workers, and GitHub Pages.

---

## 🛠️ Systems & Deployment Architecture

```mermaid
graph TD
    A[✍️ Decap CMS / Markdown] -->|Git Commit & Push| B[🐙 GitHub main branch]
    B -->|Every push| C[⚙️ GitHub Actions Workflow]
    C -->|Node 22: npm ci & copy-cms| D[🚀 Jekyll Build]
    D -->|Deploy HTML| E[🌐 Cloudflare CDN digvijay.dev]
    E -->|Serve Blog @ / & Profile @ /about/| F[📱 Mobile / Desktop Readers]
```

- **Site Structure**: Main Blog articles hosted at root (`/`), professional profile & career details at `/about/`.
- **Static Engine**: [Jekyll v4.3](https://jekyllrb.com/) with Liquid templates and fluid clamp typography.
- **Content Management**: [Decap CMS](https://decapcms.org/) visual editor at `/admin/` with live preview (`cms-preview.css`). Posts, talks, projects and the Speaker page (`_data/speaker.yml`, under **Pages**) are editable there.
- **Drafts**: every post lives in `_posts/`. A draft has `published: false`; in the editor, switch **Published** on and press Publish to put it on the site.
- **Talks and Projects**: each entry in `_talks/` or `_projects/` gets its own page. The Talks and Projects menu items appear once something is published.
- **Authentication**: Standalone Cloudflare Worker (`cloudflare-oauth-worker`) providing secure GitHub 2FA OAuth authentication.
- **Zero-Trust CI Pipeline**: Built using 100% native GitHub Actions (zero 3rd-party action dependencies). Every deploy regenerates the uncommitted CMS bundle (`admin/decap-cms.js`), including content-only commits.
- **Runtime Environment**: Node.js **v22** pinned locally via [`mise`](https://mise.jdx.dev/) (`mise.toml`).

---

## 📂 Repository Structure

```text
├── .github/workflows/deploy.yml # GitHub Actions Jekyll build & deploy workflow
├── _data/speaker.yml            # Speaker page content (editable in Decap)
├── _includes/sidebar.html       # Author card, links, recent posts and topics
├── _layouts/
│   ├── default.html             # Main site shell: header, menu, theme toggle
│   ├── page.html                # Plain Markdown pages
│   └── post.html                # Article layout
├── _posts/                      # Blog articles in Markdown
├── _projects/, _talks/          # One Markdown file per project or talk (created by Decap)
├── about/index.html             # Profile & career page (/about/)
├── admin/                       # Decap CMS visual editor & preview styles
├── assets/site.css              # Shared site styles
├── cloudflare-oauth-worker/     # OAuth worker for GitHub 2FA authentication
├── index.html                   # Main site homepage (Blog listing)
├── mise.toml                    # Environment runtime pin (Node 22)
├── speaker/index.html           # Speaker bio page (/speaker/)
└── CNAME                        # Custom domain binding (digvijay.dev)
```

---

## 🚀 Local Development Setup

This project uses [`mise`](https://mise.jdx.dev/) for automatic tool version management.

```bash
# Clone the repository
git clone https://github.com/Digvijay/digvijay.github.io.git
cd digvijay.github.io

# mise automatically switches to Node 22
node -v

# Install dependencies
npm install

# Bundle Decap CMS styles & scripts
npm run copy-cms
```

To run a local Decap CMS proxy for offline editing:
```bash
npx decap-server
```

---

## 📝 License

Code and site configuration released under the [MIT License](LICENSE).
