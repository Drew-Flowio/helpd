# helpd

**The System That Solved Suffering**  
A novel by Andrew C. Isemov

A dystopian literary novel about a world where AI eliminates suffering — and what disappears along with the pain.

## Deployment

This is a static site. Deploy directly to Vercel:

```bash
vercel --prod
```

Or connect this repo to Vercel for automatic deployments on push.

## Structure

- `index.html` — Main page (hero, reader, audio player)
- `book_data.js` — Full manuscript structured by chapter
- `cover.png` — Cover art
- `rsrc2*.jpg` — Interior art (act transition images)
- `vercel.json` — Vercel deployment config

## Audio

The audiobook player accepts local MP3 files via the browser's file picker. The audio file is never uploaded — it plays directly from the visitor's device using `URL.createObjectURL`.
