# Birthday gift

A little digital birthday scrapbook: an envelope opens, then notes, polaroids and a final message appear.

## 1. Add your photos
Create a folder called `photos` and put 4 pictures in it, named exactly:

- `1.jpg` – goes on the "my favourite human" note
- `2.jpg` and `3.jpg` – the two polaroids
- `4.jpg` – the stamp card

Tip: keep each photo under ~500 KB so it loads fast on her phone. If a photo is missing, that spot just shows a blank frame.

## 2. Change the words
Open `index.html` and edit the block marked `EDIT THESE` near the top: her name, your name, and all the messages.

## 3. Music (optional)
Put an mp3 named `song.mp3` next to `index.html`. A music button appears only if the file exists.

## 4. Put it online with GitHub Pages
1. On github.com, click **New repository**, name it (e.g. `happy-birthday`), keep it **Public**, and create it.
2. Click **Add file → Upload files**, drag in `index.html`, `README.md`, the `photos` folder (and `song.mp3` if you have it), then **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. Wait 1–2 minutes. Your link will be `https://YOUR-USERNAME.github.io/happy-birthday/`.
5. Open the link on your phone to test it, then send it to her.

Note: a public repo means anyone with the link can see the photos. Don't put anything in it you wouldn't want others to see.
