# Vikash Kumar — Portfolio

A Bengaluru city-journey themed portfolio site. Recruiters and visitors explore the city — Whitefield → Kundalahalli → Marathahalli → HSR → Sarjapur → Bellandur → Silk Board → Koramangala — discovering Vikash's profile along the way.

## 🛺 Sections / Stops

| Stop | Area | Content |
|------|------|---------|
| 1 | Whitefield | Introduction + key stats |
| 2 | Kundalahalli | Contact details + LinkedIn |
| 3 | Marathahalli | Current role at Deloitte USI |
| 4 | HSR Layout | AppSec Engineer at Cognizant |
| 5 | Sarjapur | AI & LLM Security specialisation |
| 6 | Bellandur | ThreatLens AI project |
| 7 | Silk Board | Certifications |
| 8 | Koramangala | Education (VIT) |

A floating **"No time? View résumé →"** button opens a quick-resume drawer at any point.

---

## 🚀 Deploy to GitHub Pages

### Step 1 — Create a GitHub repository

1. Go to [github.com](https://github.com) → **New repository**
2. Name it exactly: `YOUR-USERNAME.github.io` (replace with your actual GitHub username)
   - e.g. if your username is `vikashkumar30`, name it `vikashkumar30.github.io`
3. Set it to **Public**
4. Do **not** initialise with README (you already have files)
5. Click **Create repository**

### Step 2 — Push this folder

```bash
cd my-portfolio

git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo on GitHub → **Settings** → **Pages**
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main` / folder: `/ (root)`
4. Click **Save**

Your portfolio will be live at:
**`https://YOUR-USERNAME.github.io`** within 1–2 minutes.

---

## ✏️ Things to Update Before Publishing

Open `index.html` and find these placeholders:

| Placeholder | Replace with |
|-------------|-------------|
| `YOUR-HANDLE` (LinkedIn URL, appears 3×) | Your actual LinkedIn profile URL slug |
| `[Your LinkedIn followers]` | e.g. `1,200` |
| `[Your connections]` | e.g. `500+` |
| `[Cert 1]` through `[Cert 4]` | Your actual certifications |
| Certifications in the resume drawer | Your actual certs |

---

## 🎨 Customisation Tips

- **Add a real photo**: Replace the `V` avatar in the LinkedIn card with an `<img>` tag
- **Add more stops**: Copy any `.stop` block and change the area name + content
- **Update ThreatLens**: Add a GitHub/demo link to the Bellandur card
- **Analytics**: Drop a Google Analytics or Plausible script tag before `</head>`
