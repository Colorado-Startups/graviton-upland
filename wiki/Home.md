<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v6.1.0/dist/crests/graviton-upland-512.png" alt="Graviton Upland crest" width="96">

# Graviton Upland Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFEDED","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  LOOP["I-70, E-470, I-25, I-225<br/>98 sq mi · 1.03x SV"] --> WEB["Colorado-Startups/website<br/>@cs/region"]
  DATA["data/anchors.json"] --> WEB
  WEB --> LIVE["graviton-upland.coloradostartups.org<br/>+ /mcp"]
  LIVE --> AC["Colorado-Startups/antigravity-craft<br/>Project #67"]
```

[![Map of Graviton Upland](https://coloradostartups.org/maps/graviton-upland.svg)](https://coloradostartups.org/regions/graviton-upland/)

## Live KPIs

| Metric | Value | Source |
| --- | --- | --- |
| Live domain | [`graviton-upland.coloradostartups.org`](https://graviton-upland.coloradostartups.org) (`HTTP/2 200`, `/mcp`) | Cloudflare Worker (`aero-plateau-site`) |
| Footprint | `98 sq mi` (`1.03x` Silicon Valley, 4-highway corridor) | [`coloradostartups.org/regions/graviton-upland/`](https://coloradostartups.org/regions/graviton-upland/) |
| Core cities | Centennial, Lone Tree, Greenwood Village | [`README.md`](https://github.com/Colorado-Startups/graviton-upland#readme) |
| Network | One of `7` Colorado Startups regions | [`coloradostartups.org/regions/graviton-upland/`](https://coloradostartups.org/regions/graviton-upland/) |
| Joint moonshot | [`Colorado-Startups/antigravity-craft`](https://github.com/Colorado-Startups/antigravity-craft) ([Project #67](https://github.com/orgs/Colorado-Startups/projects/67), [Wiki](https://github.com/Colorado-Startups/antigravity-craft/wiki)) | Open-source repo |
| Brand & Hero Agents | [`brand@v6.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v6.1.0) (Decisions 147, 152, and 153); `#001970` Navy floor | [Brand guide](https://colorado-startups.github.io/brand/) |
| Project tracking | [Project #25](https://github.com/orgs/Colorado-Startups/projects/25) · [Issues](https://github.com/Colorado-Startups/graviton-upland/issues) · [Discussions](https://github.com/Colorado-Startups/graviton-upland/discussions) | Live trackers |

## How to edit this wiki

| Step | Detail |
| --- | --- |
| Source | Edit Markdown under [`wiki/`](https://github.com/Colorado-Startups/graviton-upland/tree/main/wiki) via pull request |
| Publish | [`.github/workflows/wiki.yml`](https://github.com/Colorado-Startups/graviton-upland/blob/main/.github/workflows/wiki.yml) mirrors `wiki/` on merge to `main` |
| Direct edits | Restricted to collaborators; PRs keep pages versioned and linted |

## Canonical docs

- [`README.md`](https://github.com/Colorado-Startups/graviton-upland#readme)
- [`CONTRIBUTING.md`](https://github.com/Colorado-Startups/graviton-upland/blob/main/CONTRIBUTING.md)
- [`SUPPORT.md`](https://github.com/Colorado-Startups/graviton-upland/blob/main/SUPPORT.md)
- [`SECURITY.md`](https://github.com/Colorado-Startups/graviton-upland/blob/main/SECURITY.md)
- [`AGENTS.md`](https://github.com/Colorado-Startups/graviton-upland/blob/main/AGENTS.md)
