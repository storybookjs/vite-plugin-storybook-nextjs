---
"vite-plugin-storybook-nextjs": patch
---

Fix `server.watch.ignored` glob pattern from `"/.next/"` to `"**/.next/**"` so Vite actually ignores `.next` build directories.
