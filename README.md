# SK OHS — Field Interpreter (Starter Kit)

**Goal:** The simplest possible setup using only **GitHub** (free) + **CodeSandbox** (you already have).  
No servers. No databases. You just edit one JSON file and the app updates.

## What’s inside
- `index.html` — the app. It fetches data from `data/sk_ohs_data.json`.
- `data/sk_ohs_data.json` — your content (topics, plain-language, clauses, docs).
- `.nojekyll` — lets GitHub Pages serve the `/data` folder.

## 3 steps to publish
1) **Create a GitHub account** and make a new repo (e.g., `sk-ohs-field-interpreter`).  
   - Click **Add file → Upload files** and drop in everything from this folder.

2) **Turn on GitHub Pages**  
   - Repo → **Settings → Pages** → Source: **Deploy from a branch**  
   - Branch: **main** (or `master`) → Folder: **/** → Save.  
   - Pages gives you a public URL like: `https://yourname.github.io/sk-ohs-field-interpreter/`

3) **Open your app**  
   - Go to that URL → you should see the search UI.  
   - It loads data from: `https://yourname.github.io/sk-ohs-field-interpreter/data/sk_ohs_data.json`

## How to update content (no coding)
- On GitHub, open `data/sk_ohs_data.json` → **Edit** → paste new records → **Commit**.  
- Refresh the app page. Done.

### Record template
Each object in the JSON array looks like:
```json
{
  "id":"unique-id",
  "topic":"Scaffolds — Erection & Use",
  "categoryTags":["scaffold","work at heights"],
  "synonyms":["scaffold setup","tube & clamp"],
  "jargon":["tag green","ledger","brace","deck","davit"],
  "plain":"<two-three sentences in jobsite language>",
  "minimum":[ "<must-have 1>", "<must-have 2>" ],
  "above":[ "<nice-to-have 1>" ],
  "legalRefs":[
    {"source":"OHS Regs 2020","section":"Part 18 — Scaffolds (list key clauses)","note":"why it matters"}
  ],
  "docs":[
    {"name":"Daily Scaffold Inspection","url":"link://forms/scaffold_daily_check.pdf"}
  ]
}
```

## Edit in CodeSandbox (optional)
- In CodeSandbox: **Import from GitHub** → select your repo.  
- It will serve the app for preview and you can commit changes back to GitHub right from CodeSandbox.

## Tips
- Keep the JSON **valid** (commas, quotes). Use CodeSandbox or GitHub’s JSON preview to spot mistakes.
- Start with a few records (Fall plan, Confined space, Scaffolds, MEWP, Rigging, Trenching).

## Offline later (optional)
- Later, we can make this a **PWA** so it works without service and “installs” on phones.
