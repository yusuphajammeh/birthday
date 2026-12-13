# Yusupha’s birthday world

One link, four interactive chapters. Plain HTML, no build step.

## What’s here

| Path | What it is |
|---|---|
| `index.html` | The full journey (share this one) |
| `run/` | Run the Python and find the day |
| `party/` | Debug the cake |
| `summon/` | Summon the signature |
| `garden/` | Grow a wish flower |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

`index.html` carries its own copy of all four chapters, so editing a folder does not change the journey.

## Option A: upload in the browser

1. Unzip the download.
2. On github.com, choose **New repository**, name it `birthday`, set it to **Public** and create it.
3. Choose **uploading an existing file**, then drag in everything *inside* the unzipped folder. `index.html` must be at the top level.
4. Commit the changes.

Hidden files such as `.nojekyll` may not be picked up when dragging. The site works without it.

## Option B: use Git

Run these inside the unzipped folder. Replace `YOUR-USERNAME`, and create the empty repository on GitHub first.

```bash
git init
git add .
git commit -m "Add my birthday world"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/birthday.git
git push -u origin main
```

## Turn on GitHub Pages

1. Open the repository’s **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then **Save**.
4. Wait a few minutes. Your site will be at `https://YOUR-USERNAME.github.io/birthday/`.

## Test before you post

- [ ] All four chapters open on your phone, and **Next** works.
- [ ] The candle blows out in chapter two.
- [ ] All five lines can be found in chapter three, with sound.
- [ ] **Plant it** and **Save your flower** work in chapter four.

## If something goes wrong

- **404 page:** check that `index.html` is at the top level and give Pages a few more minutes.
- **Old version showing:** refresh, or open the link in a private window.
- **Fonts look different:** fonts load from Google Fonts, so check your connection.

## Good to know

- A public repository and its site can be seen by anyone.
- Wishes are not collected. Ask visitors to post their flower in your comments.
- The page text says 13 December 2026.

## Caption

> It’s my birthday, so I built a little world. One link, four ways to celebrate. Leave me a flower at the end. 🎉
