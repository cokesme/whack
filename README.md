# Whack-a-Fool

A tiny, self-contained browser game. Whack 12 Michaels in 40 seconds and the game certifies that **Michael is a fool**. If the clock runs out, Michael is still a fool — just a faster one.

No build step, no dependencies — just one static HTML file with inline CSS and JavaScript.

## Play locally

Open `index.html` in a browser, or serve this folder:

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## Push to GitHub Pages

1. Create an empty repository on GitHub (for example `whack-a-fool`); don't create a README there.
2. In this local repo, add the remote and push:

   ```sh
   git remote add origin https://github.com/<you>/whack-a-fool.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then choose **Branch: `main` / `(root)`** and press **Save**.
4. Your game will be served at `https://<you>.github.io/whack-a-fool/`.

`index.html` at the repository root is the entry point GitHub Pages serves. `.nojekyll` tells Pages to publish the files as-is. Don't add a README when creating the repository on GitHub: this repo already has one.
