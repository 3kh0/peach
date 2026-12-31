# peach

yet another website redesign, but this time with a focus formality and tasteful fancy effects. deployed at [3kh0.net](https://3kh0.net) via cloudflare pages.

built with vue and vite. `vite build` prerenders the homepage and 404 page to static html, and the api routes live in `functions/` as cloudflare pages functions.

## development

```bash
bun install
bun run dev             # frontend on :5173
bun run dev:functions   # api on :8788 (dev proxies /api to it)
```

```bash
bun run build     # dist/, ready for pages
bun run preview   # serve dist/ + functions/ locally with wrangler
```

## license

see [LICENSE](LICENSE) for details
