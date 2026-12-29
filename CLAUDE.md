# CLAUDE.md

## Project Overview

This is the **Training Repository** — an open-source, community-driven collection of Docker, Kubernetes, Cloud, and DevOps tutorials and hands-on labs. The content is hosted as a Jekyll static site at [training.new-bridge.dev](https://training.new-bridge.dev).

**License:** Apache 2.0

## Repository Structure

```
├── Docker/                   # Docker tutorials (primary content area)
│   ├── kickstart/            # Main Docker course with progressive chapters
│   │   ├── chapters/         # Course chapters (setup → alpine → images & volumes → webapps → networking → devops → compose (voting app) → swarm (voting app) → secrets)
│   │   ├── flask-app/        # Python Flask example application
│   │   ├── static-site/      # Static website example
│   │   └── REVIEW.md         # Detailed content quality review/feedback
│   ├── security/             # Security deep-dives (AppArmor, seccomp, capabilities, etc.)
│   ├── networking/           # Docker networking tutorials
│   ├── 12factor/             # 12-factor app methodology
│   ├── swarm-mode/           # Docker Swarm tutorials
│   ├── Docker-Orchestration/ # Orchestration tutorials
│   ├── registry/             # Docker registry tutorials
│   └── additional-ressources/ # Supplementary Docker resources
├── Kubernetes/               # Kubernetes tutorials (kickstart, Helm, Minikube)
├── DockerCon/                # Logging & Monitoring workshops
├── DevOpsDays/               # Docker training materials
├── istio-workshop/           # Istio service mesh workshop (WIP)
├── Presentations/            # PDF presentations
├── img/                      # Repository images
├── _config.yml               # Jekyll site configuration
├── CNAME                     # DNS: training.new-bridge.dev
├── CONTRIBUTE.md             # Contribution guidelines
├── README.md                 # Main tutorials index & site overview
└── LICENSE                   # Apache 2.0
```

## Content Type

This is a **documentation and tutorial repository**, not a software application. At the repository level there is:

- **A Jekyll build:** `bundle install`, then `bundle exec jekyll build`. Gem versions are locked in `Gemfile.lock`, so commit it when you change the `Gemfile`
- **CI on GitHub Actions:** `preview.yml` builds every pull request (`build`) and previews it on Cloudflare Pages through the shared workflow `pages-preview.yml` in elft3r/elft3r ([training-preview.new-bridge.dev](https://training-preview.new-bridge.dev) shows the pull request deployed last), `pages.yml` publishes `main` to GitHub Pages
- **No automated test suite**
- **No linter/formatter configuration**

Individual sample applications (e.g., Node.js debugging, Java debugging) may contain their own `package.json` or `pom.xml`, but these are tutorial examples, not part of a repository-wide build.

Quality is managed through manual review and community feedback. `Docker/kickstart/REVIEW.md` contains detailed content quality feedback.

## Key Technologies Covered

- **Markdown** — all tutorial content (168+ files)
- **Dockerfile** — example Dockerfiles throughout (Python, Node.js, .NET)
- **docker-compose.yml** — multi-container examples
- **YAML** — Kubernetes manifests, Istio configs
- **Python** — Flask example app in `Docker/kickstart/flask-app/`
- **Shell** — cleanup scripts, command examples

## Working with Content

### Adding or Editing Tutorials

- All tutorials are written in Markdown
- Follow the existing chapter structure in `Docker/kickstart/chapters/` as a reference
- Prefer fenced code blocks with language hints for code examples; indented blocks are acceptable for simple command/output transcripts where consistent with existing chapters
- Prefix shell commands with `$` prompt to distinguish commands from output
- Use modern Docker CLI syntax (`docker container run`, `docker image ls`) over legacy (`docker run`, `docker ps`)
- Keep base images up to date (avoid EOL versions like `ubuntu:12.04`, `alpine:3.5`)

### Jekyll Site

The site uses the **Minimal Mistakes** Jekyll theme (gem). Configuration in `_config.yml` excludes non-content directories from the build and assigns a sidebar to each section. The sidebars themselves are in `_data/navigation.yml`.

## Contribution Guidelines

- All contributions are licensed under Apache 2.0
- Follow the lightweight Docker contribution policies referenced in `CONTRIBUTE.md`
- Submit issues and pull requests for new tutorials or fixes to existing ones
- Use native Docker and Kubernetes tooling whenever possible

## Known Content Issues

See `Docker/kickstart/REVIEW.md` for a detailed list including:
- Some broken navigation links between chapters
- Outdated base images in Dockerfile examples
- Inconsistent Docker command syntax (legacy vs modern CLI)
- Missing multi-stage build coverage in the kickstart course

## Git Conventions

- Branch naming: `<author>/<description>`
- Use descriptive commit messages summarizing the change
- Primary branches: `main`, `master`
