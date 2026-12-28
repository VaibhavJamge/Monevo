# Monevo

Voice-first mobile personal finance tracker redesigned in the clean purple/white card UI, with **100% of features** from your original `monevo.html` preserved:

- **Home**: Purple gradient balance hero, weekly delta pill, Income & Expenses cards, clickable Insight banner (Monevo AI), voice/text smart entry (`en-IN`, `hi-IN`, `mr-IN`, Hinglish/Marathi word-numbers & Devanagari digits), monthly budget tracker, evening nudge, money-lasts estimate, pin/history/period transaction filters, interactive week bar chart, money trivia.
- **Activity**: Search, period/category/payment filters, date-grouped history, edit/delete with Undo.
- **Report**: `Expenses` / `Income` toggle, interactive **Donut / Bar chart** toggle, category breakdown cards with `% vs last period`, **Monevo Signature**, plain-life story cards, interactive **month in squares** heatmap calendar, payment-method breakdown.
- **My Plan**: Balance & role-based tip, **Goals** with striped progress track & alert pill, **Budgets** with circular progress rings, regular commitments, **Can I afford this?**, **Udhaar** with WhatsApp reminders & bill splitter, **Recurring** auto-added payments, A–D **Report card**, CSV download.
- **Settings & Profile**: Monevo AI banner, identity card, General Currency (`INR`, `USD`, `EUR`, `GBP`), category budgets, reminder toggle, voice language, light/dark theme, JSON backup/restore, 7-step onboarding wizard, privacy & data deletion, Supabase Google OAuth sync & owner console.
- **PWA**: Installable on Android & iOS via `manifest.webmanifest`, `icon.svg`, and `sw.js`.

## Deploy on GitHub Pages (Free)

1. Create a new **Public** repository on GitHub named `monevo`.
2. Push or upload all files in this folder (including `.github/workflows/deploy.yml`).
   ```powershell
   git init
   git add .
   git commit -m "Deploy Monevo"
   git branch -M main
   git remote add origin https://github.com/<your-username>/monevo.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages → Build and deployment → Source** and pick **GitHub Actions**.
4. Wait ~30 seconds, then open `https://<your-username>.github.io/monevo/`.
5. **Important for Google Sign-In:** In your Supabase Dashboard → **Authentication → URL Configuration**, add `https://<your-username>.github.io/monevo/` to **Redirect URLs** (and Site URL if you want it as default) so Google OAuth returns cleanly to your deployed app.
6. On your phone, open the URL and tap **Add to Home Screen** to install Monevo as an app.
