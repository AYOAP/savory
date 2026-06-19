# Deploy Savory Prototype

## Option 1: Netlify (fastest)
1. Go to https://app.netlify.com/drop
2. Drag this folder (or just `index.html`) into the page.
3. Netlify gives you a public URL immediately.

## Option 2: Vercel CLI
1. Install CLI:
   ```bash
   npm i -g vercel
   ```
2. Deploy from this folder:
   ```bash
   cd "/Users/aps/Grocery AI"
   vercel --prod
   ```
3. Use the URL printed by Vercel.

## Option 3: GitHub Pages
1. Create a GitHub repo and push this folder.
2. In GitHub repo settings, open **Pages**.
3. Set source to `main` branch, root (`/`).
4. Your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`
