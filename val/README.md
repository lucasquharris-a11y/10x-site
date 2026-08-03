# /val — Claude Code field guide

A single-page guide to how Claude Code works and how to get good results from
it, written for a scientist (Val). Framed in scientific-method terms:
hypothesis/test/revise, negative controls, SOPs, parallel replicates, and a
clean bench between runs.

## Where it lives

Live at **https://10xperps.xyz/val/**

The page is served from the `10x-landing` repository, which is the Cloudflare
Pages project behind `10xperps.xyz` (`.github/workflows/deploy.yml`, project
`10xperps`). The canonical copy is `10x-landing:val/index.html`; this directory
mirrors it so the source is recorded alongside the rest of the 10X work.

Edit the copy in `10x-landing` and push to `main` to redeploy.

## Notes

- Standalone HTML, no build step, no external requests. Inline CSS only.
- Reuses the 10X design system: `#050505` background, `#b8ff00` lime accent,
  Inter, sticky nav, radial-gradient wash.
- `noindex` — it's a personal page, not something to surface in search.
