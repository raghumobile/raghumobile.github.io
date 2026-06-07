# Deploying Raghu's portfolio

The site is a single self-contained `index.html` plus the `images/` folder and `og-image.png`.
Nothing to build — it's static.

## Step 1 — Raghu creates a GitHub account
1. Go to https://github.com/signup
2. Pick a username. **`raghu-ios`** is recommended (it matches his LinkedIn vanity URL and the
   links already baked into the site). If he picks a different name, update two things in `index.html`:
   - the GitHub button: `href="https://github.com/raghu-ios"`
   - the `og:url` / `og:image` meta tags (`https://raghu-ios.github.io/...`)
3. Verify the email GitHub sends.

## Step 2 — Create the site repo
A GitHub **user site** must live in a repo named exactly `<username>.github.io`.
- New repo → name: `raghu-ios.github.io` → **Public** → Create.

## Step 3 — Push these files
Once signed in as that account (replace `raghu-ios` if the username differs):

```bash
cd /Users/Rakesh/Claude/snap/Raghu
gh auth switch --user raghu-ios          # or: gh auth login  (as raghu-ios)
gh repo create raghu-ios/raghu-ios.github.io --public --source . --remote origin --push
```

Or with plain git (no gh):

```bash
cd /Users/Rakesh/Claude/snap/Raghu
git init -b main
git add .
git commit -m "Raghu V — portfolio"
git remote add origin https://github.com/raghu-ios/raghu-ios.github.io.git
git push -u origin main
```

## Step 4 — Done
User sites serve from `main` automatically. The site is live in ~1 minute at:
**https://raghu-ios.github.io**

(If it 404s at first, wait a minute and hard-refresh — the first Pages build takes a moment.)

## Notes
- No email is shown on the site (none was available). To add one, drop a button in the
  `.socials` block in `index.html` pointing at `mailto:`.
- Profile photo: the design is intentionally typographic and needs no photo. If Raghu wants
  one, add a high-res square headshot to `images/` and I can wire it into the hero.
