<div align="center">

# GTA VI Fan Hub

**Workspace that groups every repository of an academic, unofficial GTA VI fan site**

![Repositories](https://img.shields.io/badge/repositories-2-blue)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

</div>

---

## Overview

GTA VI Fan Hub is a non-commercial academic project: a fan site with the official trailer (embedded from YouTube), an overview of the game's world, original wallpapers to download and links to the official stores. This repository doesn't hold any code of its own: it pins each project as a Git submodule, so the whole platform can be cloned, browsed and kept in sync from a single place.

> **Unofficial fan project.** Not affiliated with, endorsed or sponsored by Rockstar Games or Take-Two Interactive. Grand Theft Auto and related marks belong to their owners. No game files, videos, logos or official artwork are hosted by these projects.

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [`b-gta-vi`](https://github.com/ggkooo/b-gta-vi) | JSON-only API: lists the downloads and serves them with resumable transfers and checksums | Laravel 13, PHP 8.5, SQLite |
| [`f-gta-vi`](https://github.com/ggkooo/f-gta-vi) | The fan site: trailer, world overview, downloads and official links | React 19, TypeScript, Vite, Tailwind CSS 4 |

Both repositories are private. The prefix tells the role of each one: `b-` backend, `f-` frontend.

## Project structure

```
gta-vi/
├── b-gta-vi/   # API
└── f-gta-vi/   # Website
```

## Getting started

Requires Git with SSH access to the repositories above.

```bash
git clone --recurse-submodules git@github.com:ggkooo/gta-vi.git
cd gta-vi
```

Already cloned without the submodules:

```bash
git submodule update --init
```

Each repository has its own README with its setup, environment variables and scripts.

## Updating the pinned versions

Each submodule is pinned to a specific commit. To move them all to the latest commit of their branch and record it here:

```bash
git submodule update --remote
git add b-gta-vi f-gta-vi
git commit -m "chore: update the repositories"
```
