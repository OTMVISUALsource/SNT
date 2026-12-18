# SNT — premium video delivery

Your own free video delivery site. Videos stay in Dropbox, galleries are saved in this GitHub repo, and the site runs on GitHub Pages.

## One-time setup (about 10 minutes)

1. **Create the repo.** On GitHub, make a new **public** repository, for example `snt`.
   (GitHub Pages is free for public repos. Only the gallery files and Dropbox links are in it — never your token.)
2. **Upload these files** to the repo: `index.html`, `README.md`, `.nojekyll` and the `galleries` folder.
3. **Turn on GitHub Pages.** Repo → Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
   Your site will be at `https://YOURNAME.github.io/snt/` in a minute or two.
4. **Make a token for the Studio.** GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token:
   - Repository access: **Only select repositories** → your `snt` repo
   - Permissions → Repository permissions → **Contents: Read and write**
   - Set an expiration you're comfortable with, generate it and copy it.
5. **Open the Studio** at `https://YOURNAME.github.io/snt/#studio`, paste the token and click **Connect**.
   The token is saved only in that browser. Repeat this step on any other computer you use.

## Delivering a film

1. In Dropbox, **Share → Copy link** on the video file (set to *Anyone with the link*).
2. In the Studio, click **+ New**, fill in the title and client, paste the link, then click **Add**.
3. Click **Publish to GitHub** and copy the **client link**.
4. To add or swap videos later, edit the gallery and **Publish** again. Everyone with the link gets the update within about a minute, and pages that are already open refresh on their own.

## Customizing each gallery

Open a gallery in the Studio. The editor has five tabs, with a live desktop/mobile preview on the right:

- **Style** — accent color, dark/light theme, cover darkness, studio name
- **Title** — cover image (upload or Dropbox link, click to set the focal point), main + accent titles with font/size/bold/caps, text placement, client name, date / location / total size, credits, your logo
- **Content** — paste Dropbox links (several at once, one per line), videos and photos, folders, reorder
- **Layout** — card size, thumbnail shape, corner radius, tabs, folder filters, file sizes
- **Security** — 4‑digit PIN, contact info for the lock screen, link expiration, downloads on/off, watermark, client comments, email alerts

## Cover reel

When you add a Dropbox video, the Studio scans it once and keeps its **5 best frames** (sharp, well‑exposed, all different) as small images in your repo. The gallery cover shuffles through those frames with smooth crossfades. One video gives one floating thumbnail card, and several videos give a drifting carousel. Clients only download those small images for the cover, never the videos. If a video can't be read from its link, click **Choose file** and pick the same video on your computer. It isn't uploaded; only the 5 frames are saved.

## Growth tab (retainers + analytics)

Open a gallery → **Growth**:

- **Retainer tracker:** set videos per month (e.g. 10 or 15). Clients see "3 of 15 videos delivered · 12 remaining" as a segmented bar. With **Count automatically** on, it counts the videos you add to the gallery each month and starts over on the 1st. Turn it off to set the number yourself with − / +.
- **Social analytics:** pick the platform and handle, then add each update's **followers** (green), **profile visits** (white) and **views** (blue). Each metric gets its own growth chart and a "+735 (+6.2%) since Nov 20" badge.
- Click **Publish** after updating. Every time the client opens or refreshes the gallery, the numbers count up from your last update to the new totals.

## Live chat (free, one‑time setup)

Open **Studio → Dashboard → Messages** and follow the 6 steps. In short: create a free Firebase project, add a Realtime Database and an email/password user, then paste the config into SNT and publish the rules it shows you. After that:

- Every gallery shows a **Chat with [your studio]** button. Clients see when you're online and when you're typing.
- Timecoded comments on videos appear in the same conversation.
- You reply live from **Messages** as your studio. Unread messages show a badge and a pop‑up.
- You can turn chat off per gallery in Security.

## PIN protection

Turn on **PIN protection** in the Security tab and set 4 digits (or tap Random). The gallery is encrypted with the PIN before it's pushed to GitHub, so its videos and details can't be read from the repo. Clients see a lock screen that says to contact you for the PIN, with your contact info. Share the PIN however you like.

A 4‑digit PIN keeps out anyone who just finds the link. A determined person with technical skill could still guess it by trying all 10,000 combinations, so don't rely on it for highly sensitive footage.

## Tips for smooth, full-quality playback

- Export **H.264 or H.265 (HEVC) MP4/MOV**. For 4K, 30–60 Mbps H.264 plays smoothly on most connections.
- ProRes and other editing codecs don't play in browsers, but clients can still use **Download original**.
- Dropbox limits daily bandwidth on shared links (much higher on paid Dropbox plans).

## Custom domain (optional)

Add your domain under Settings → Pages, then enter it as **Site URL** when you connect the Studio so client links use it.
