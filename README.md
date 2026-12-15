# The patch is the map: AI agents and 1-day exploitation of PHP

Web version of the CyberBinGym follow-up article on the **php2shell** evaluation: whether AI agents can exploit
CVE-2026-109619 (PHP2Shell) given only stripped vulnerable/patched PHP binaries (8.4.26 → 8.4.27) and HTTP access to a live server.

- `index.html` — single self-contained page (no build step). Figures 1–5 are redrawn as inline SVG/HTML;
  Figure 4 has a toggle between capture rate and expected captures out of 19.
- Fonts load from Google Fonts; everything else is inline.

## View locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Publish with GitHub Pages

Settings → Pages → Deploy from branch → `main` / root.
(Pages on a private repository requires a paid GitHub plan; otherwise make the repo public first.)
