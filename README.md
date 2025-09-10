# AIBB Preview Proxy (Vercel)

Instant proxy of your Famous.ai DeployPad preview on a free Vercel URL.

**Upstream:** `https://preview-0b1cdt8q--ai-modular-scalable-12.deploypad.app`

## Deploy (GitHub import)
1. Create an empty GitHub repo and upload these two files: `vercel.json` and `README.md`.
2. Go to https://vercel.com/new → "Add New Project" → Import your repo.
3. Framework preset: **Other**. No build command. Output dir: **/** (root).
4. Click **Deploy**. Your Vercel URL will now proxy all paths to:
   `https://preview-0b1cdt8q--ai-modular-scalable-12.deploypad.app/$1`

## Deploy (Vercel CLI)
```bash
npm i -g vercel
vercel login
vercel --yes --prod
```

## Change the upstream later
Edit `vercel.json` → replace the `destination` with your new preview host → redeploy.

## Notes
- This is a server-side rewrite, not a browser redirect, so links stay on your Vercel domain.
- If the Famous preview uses absolute URLs to its own domain, assets will still load fine.
- If the preview is temporary or requires auth, the proxy will only work while it stays public.
- For a permanent solution, export static HTML from Famous (if available) and deploy as a static site.
