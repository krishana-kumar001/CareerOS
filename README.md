# CareerOS

Learn. Build. Earn. Grow.

## Project overview
CareerOS ek personal career website hai: roadmap, planner, notes, English practice, skills, projects, portfolio, income aur analytics. Sab kuch ek file me hai: `index.html`.

## Installation
Kuch install nahi karna.
1. `index.html` download karo.
2. File pe double click karo. Chrome me khul jayegi.

## Required dependencies
Koi nahi. Sirf ek browser (Chrome recommended). Internet sirf bahar ke links (YouTube, W3Schools) kholne ke liye chahiye.

## Development commands
Koi nahi. Kuch badalna ho to `index.html` ko code editor me kholo, save karo, browser refresh karo.

## Production build commands
Koi build nahi hai. `index.html` hi final file hai.

## Local database
- Data tumhare browser ke IndexedDB me save hota hai, aur ek copy localStorage me.
- Data isi browser aur isi device pe hai. Dusre browser ya phone me apne aap nahi aayega.
- Browser data clear kiya to CareerOS ka data bhi ja sakta hai.

## Backup and restore
**Backup:** Settings > Export All Data (JSON Backup). Har hafte ek baar lo, aur file Google Drive me rakh do.

**Restore:** Settings > Import JSON Backup > apni backup file chuno. Import se pehle current data ki copy download hoti hai.

**Naye device pe:** purane pe Export karo, naye pe `index.html` kholo aur Import karo.

## Current limitations
- Reminder tabhi aata hai jab CareerOS browser me khula ho.
- Login, cloud sync aur mobile-laptop sync nahi hai.
- Prompt me Next.js, React, TypeScript, Tailwind, shadcn/ui, Dexie, Tiptap, Recharts likha tha. Ye version plain HTML, CSS aur JavaScript me hai.
- Time zone device se aata hai. App ki language English hai (Hindi help text on kar sakte ho).
- Date format main lists pe lagta hai, har jagah nahi.
- Planner me sirf sabse naya saved routine template apply hota hai.
- English Lab grammar ya pronunciation check nahi karta.

## Future backend integration plan
1. Supabase project banana (PostgreSQL + Auth + Storage).
2. Email aur Google login.
3. Har table pe Row Level Security, taaki sirf tum apna data dekh sako.
4. `loadState` aur `persistState` functions (yahi data padhte aur save karte hain) ko Supabase se jodna.
5. Purana data JSON backup se cloud me import karna.
6. Cloud reminders aur devices ke beech sync.

Service-role key ya koi secret kabhi `index.html` me mat daalna.

## Install on your phone

The app needs to be opened from an `https://` link to be installable (for example, deploy this repo free on Vercel, no build settings needed).

- **Android (Chrome):** open the link → ⋮ menu → Install app / Add to Home screen
- **iPhone (Safari):** open the link → Share → Add to Home Screen

Data is stored separately on each device. Use Settings → export / import a backup to move it.

## Claude version

`claude/careeros-claude.html` is the version published as a private Claude Artifact. It saves data to your Claude account instead of the browser, so it only works when opened as an Artifact on claude.ai (capabilities: `db`, `user`, `downloads`). For normal use, a website or a phone install, use `index.html`.

## Save to GitHub (optional)

In Settings → **Save to GitHub**, connect a separate **private** repo (for example `CareerOS-data`) with a fine-grained token (only that repo, Contents: Read and write). Changes are copied there automatically and other devices can load them. The token stays in that browser only and is not part of backups.
