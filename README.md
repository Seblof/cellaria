# Cellaria – klickbar prototyp

Konceptprototyp för en app som märker upp vin i kylen med e-ink-displayer.
Färgkodad dryckesstatus (grön/orange/röd), QR för djupinfo, marknadsplats och portföljvärde.
Två personas: Anna (nybörjare) och Hannes (samlare).

Prototypen är en enda statisk fil (`index.html`) — ingen byggprocess behövs.

## Publicera på Vercel (eget projekt, skilt från CampaignFlow)

### Alternativ A – Vercel CLI (snabbast)
1. Installera CLI en gång: `npm i -g vercel`
2. Gå till mappen: `cd cellaria-app`
3. Kör: `vercel`
   - Logga in om du blir ombedd.
   - **Set up and deploy?** → Yes
   - **Link to existing project?** → No (skapa nytt → håller det skilt från CampaignFlow)
   - **Project name?** → t.ex. `cellaria`
   - **Directory?** → `./`
   - Framework → **Other** (statisk sajt)
4. Du får en förhandslänk. Kör `vercel --prod` för den slutliga delningslänken (`cellaria-xxxx.vercel.app`).

### Alternativ B – GitHub + Vercel (om du vill ha versionshantering)
1. Skapa ett nytt, tomt GitHub-repo (t.ex. `cellaria`).
2. I mappen: `git init && git add . && git commit -m "Cellaria prototyp" && git branch -M main`
3. `git remote add origin <repo-url> && git push -u origin main`
4. På vercel.com → **Add New → Project → Import** repot → Deploy. Framework: Other.

### Alternativ C – inget Git/CLI
Dra in mappen på https://vercel.com/new (eller Netlify Drop: https://app.netlify.com/drop) → få en länk direkt.

## Dela
Skicka bara den länk du får. Mottagaren klickar och kör appen i webbläsaren — inget konto eller installation behövs.
