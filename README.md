# Linda Service — Hugo Static Website

A multilingual static website for **Linda Service**, a Ukrainian company specialising in commercial refrigeration and equipment repair. Built with [Hugo](https://gohugo.io) and the Ananke theme.

**Target domain:** [linda-service.ua](https://linda-service.ua)

---

## What is inside

```
linda/
└── hugo-site/
    ├── config.toml              ← site config: languages, menus, theme settings
    ├── content/
    │   ├── en/                  ← English content
    │   ├── uk/                  ← Ukrainian content (default language)
    │   └── pl/                  ← Polish content
    │       ├── _index.md        ← homepage text
    │       ├── about.md         ← About page
    │       ├── contact.md       ← Contact page
    │       ├── services/        ← 5 service pages
    │       └── clients/         ← 6 client pages
    ├── layouts/                 ← custom HTML templates (overrides theme)
    │   ├── clients/
    │   ├── services/
    │   └── partials/
    ├── assets/ananke/css/
    │   └── custom.css           ← colour and typography overrides
    ├── static/images/           ← site images (hero, client logos, etc.)
    ├── i18n/                    ← translation strings (en/uk/pl)
    └── themes/ananke/           ← Hugo Ananke theme (submodule)
```

### Site sections

| Section | Pages | Languages |
|---|---|---|
| Homepage | 1 | EN / UK / PL |
| Services | 5 (refrigeration, display cases, blast freezers, ice machines, kitchen equipment) | EN / UK / PL |
| Clients | 6 (McDonald's, Metro, Silpo, ATB, KFC, Novus) | EN / UK / PL |
| About | 1 | EN / UK / PL |
| Contact | 1 | EN / UK / PL |

---

## How to run it locally

### Prerequisites

Install Hugo (extended version):

```bash
# macOS
brew install hugo

# Ubuntu / Debian
sudo apt install hugo

# Windows (Winget)
winget install Hugo.Hugo.Extended
```

Verify:

```bash
hugo version
# should show: hugo v0.12x.x extended ...
```

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/anastasiialozinska888a-design/linda-service-website.git
cd linda-service-website

# 2. Enter the Hugo site folder
cd hugo-site

# 3. Start the local dev server
hugo server

# 4. Open in your browser
open http://localhost:1313
```

The site will hot-reload on any file change. Language switcher is in the top navigation — switch between Ukrainian, English, and Polish.

### Build static files (optional)

```bash
cd hugo-site
hugo --minify
```

Output goes to `hugo-site/public/`. This is the folder that gets deployed to S3.

---

## Planned AWS deployment (Terraform)

The production infrastructure will be provisioned with Terraform targeting AWS.

```
Browser
   │
   ▼
┌──────────────────────────────────────────┐
│  CloudFront (CDN)                        │
│  - TLS termination (ACM certificate)     │
│  - Edge caching of static assets         │
│  - WAF v2 (OWASP, IP reputation rules)  │
└─────────────────┬────────────────────────┘
                  │ OAC (private, signed requests only)
┌─────────────────▼────────────────────────┐
│  S3 Bucket (site content)                │
│  - Stores hugo-site/public/ output       │
│  - Private — no public access            │
│  - Versioning enabled                    │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│  Route 53                                │
│  - linda-service.ua hosted zone          │
│  - A record alias → CloudFront           │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│  CodePipeline (CI/CD)                    │
│  - Source: GitHub (main branch)          │
│  - Build: CodeBuild runs hugo --minify   │
│  - Deploy: sync public/ to S3            │
│  - CloudFront invalidation on deploy     │
└──────────────────────────────────────────┘
```

### AWS services

| Service | Purpose |
|---|---|
| S3 | Stores built static files; private, accessed only via CloudFront OAC |
| CloudFront | Global CDN, TLS, caching, DDoS edge protection |
| ACM | Free TLS certificate, auto-renewed, DNS validated |
| Route 53 | DNS — A alias record pointing to CloudFront distribution |
| WAF v2 | OWASP Core Rule Set, IP reputation list, rate limiting |
| CodePipeline | Full CI/CD: push to main → build → deploy → invalidate cache |
| CodeBuild | Runs `hugo --minify`, outputs to S3 |
| CloudWatch | Alarms on 5xx error rate and WAF blocks, SNS email alerts |

### Estimated monthly cost

| Resource | Cost |
|---|---|
| S3 (static files, < 1 GB) | ~$0.02 |
| CloudFront (1 TB transfer) | ~$85 |
| Route 53 hosted zone | $0.50 |
| ACM certificate | Free |
| WAF (1 WebACL + 3 rules) | ~$6 |
| CodePipeline | ~$1 |
| **Total** | **~$93/mo** |

> For a low-traffic site, CloudFront costs drop significantly. A site with 10 GB/mo transfer costs under $10/mo total.

---

## Tech stack

| Tool | Version | Role |
|---|---|---|
| Hugo | 0.12x extended | Static site generator |
| Ananke | latest | Hugo theme |
| Terraform | >= 1.5 | AWS infrastructure provisioning |
| AWS S3 | — | Static file hosting |
| AWS CloudFront | — | CDN + TLS |
| AWS CodePipeline | — | CI/CD automation |
