# 💌 WishCraft — Animated Compliment Web App

A viral-style animated compliment/wish generator with shareable links.

---

## 📁 File Structure

```
compliment-app/
├── index.html      → Generator page (create a wish)
├── wish.html       → Animated experience page (receiver opens this)
└── README.md       → This file
```

---

## ✨ Features

- **Generator Page (`index.html`)**
  - Sender & Receiver name inputs
  - Occasion selector: Birthday, Anniversary, Compliment, Impress, Flirty, Friendship, Custom
  - 5 Message Styles: Cute, Funny, Romantic, Savage, Emotional
  - Generates a unique shareable link
  - Data stored in `localStorage` (no backend needed)
  - Dark neon glassmorphism design

- **Experience Page (`wish.html`)**
  - **Step 1**: Typewriter animation → `"Hey [Name]…"`
  - **Step 2**: Envelope reveal with glow pulse
  - **Step 3**: Sender reveal with glowing text + floating particles
  - **Step 4**: Celebration — emoji rain + canvas confetti
  - **Step 5**: Full personalized message + star burst
  - Progress dots at bottom
  - Replay button

---

## 🚀 Deployment

### Option A: Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com) → New site → Drag & Drop
2. Drag the `compliment-app/` folder into the drop zone
3. Your site is live instantly!

### Option B: Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run inside the folder: `vercel`
3. Follow prompts — it's live in seconds

### Option C: GitHub Pages
1. Push to a GitHub repo
2. Go to Settings → Pages → Deploy from `main` branch
3. Done!

---

## ⚠️ Important: Link Sharing Across Devices

**Currently uses `localStorage`** — links only work in the **same browser** they were created in.

To make links work across all devices, replace `localStorage` with one of:

### Firebase Realtime Database (Free Tier)
```javascript
// In index.html — save data:
await fetch(`https://your-app.firebaseio.com/wishes/${id}.json`, {
  method: 'PUT',
  body: JSON.stringify(data)
});

// In wish.html — load data:
const res = await fetch(`https://your-app.firebaseio.com/wishes/${id}.json`);
const data = await res.json();
```

### Supabase (Postgres — Free Tier)
Create a `wishes` table with columns: `id TEXT, data JSONB`
```javascript
const { data } = await supabase.from('wishes').select('*').eq('id', id).single();
```

---

## 🎨 Customization

- **Colors**: Edit `:root` CSS variables in both files
- **New occasions**: Add to the `occasionEmojis` and `styleMessages` maps in `wish.html`
- **Fonts**: Swap `Syne` / `Inter` in the Google Fonts import
- **Animations**: Tune GSAP durations/eases in `wish.html`

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Vanilla HTML/CSS/JS |
| Animations | GSAP 3 (TextPlugin, fromTo, tweens) |
| Fonts | Google Fonts (Syne + Inter) |
| Storage | localStorage (swap for Firebase/Supabase) |
| Deploy | Netlify / Vercel / GitHub Pages |

No build tools needed. Zero dependencies to install. Just open and go!

---

Made with 💜 by WishCraft
