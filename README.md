# PDF Link Starter (Vercel + GitHub)

This repo serves static PDFs from clean, branded URLs like:
- `/ecosystem_storybook_pindora.pdf` (direct file)
- `/ecosystem_storybook_pindora` (clean path via rewrite)

## How to use

1) Put your PDF(s) at the repository root. Example:
   - `ecosystem_storybook_pindora.pdf`

2) (Optional) Add a clean path without `.pdf` by editing `vercel.json` rewrites.

3) Deploy with Vercel:
   - On Vercel: **New Project** → **Import Git Repository** → pick this repo → **Deploy**.
   - You'll get `https://<project>.vercel.app/<file>.pdf` (or the clean path).

4) Add more PDFs anytime — Vercel redeploys automatically on push.

## Clean paths
The included `vercel.json` maps `/ecosystem_storybook_pindora` → `/ecosystem_storybook_pindora.pdf`.
Duplicate that line to add more clean paths for more PDFs.
