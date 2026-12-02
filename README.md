# Minecraft Skin Gallery — GitHub Pages

## Files
- `index.html` — public gallery and `/admin/` management interface
- `admin/index.html` — makes the `/admin/` route open the admin panel
- `data.json` — public collection data
- `images/` — uploaded preview images

## Publish to GitHub Pages
1. Upload all files/folders to the root of your GitHub repository.
2. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`.
3. Wait for the first deployment.
4. Public gallery: `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`
5. Admin: `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/admin/`

## Admin password
The starter password is `AdminRaja123`. Change `ADMIN_PASSWORD` near the top of the script in `index.html` before publishing if you want a different UI password.

**Important security note:** A password checked by JavaScript in a public static website is not real security; visitors can inspect the source and discover it. The actual permission to publish is the GitHub token. Never put a token into `index.html`, `data.json`, or any public file.

## GitHub token setup
Create a **fine-grained personal access token** in GitHub:
1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens.
2. Restrict it to **Only select repositories** and select this website repository.
3. Set **Repository permissions → Contents: Read and write**. Metadata read is normally included.
4. Set an expiry and generate the token.
5. Open `/admin/`, enter the admin password, then enter GitHub owner, repository, branch (`main`) and token.
6. The token is kept only in the current browser tab's JavaScript memory. It is not saved to localStorage or committed to the repository. Log out or close the tab to clear it.

The admin panel publishes images and `data.json` directly through the GitHub Contents API. No database or separate server is used. GitHub Pages needs a short time to rebuild after a commit, so updates are not guaranteed to appear instantly.

## Tutorial video
In Admin → Download tutorial video:
- Paste a normal YouTube URL, a `youtu.be` URL, a YouTube embed URL, or an iframe embed snippet from your video provider.
- YouTube links are converted to a privacy-enhanced YouTube embed.
- For other providers, only the HTTPS `src` from the iframe is used; pasted script tags and other HTML are never executed. The iframe is sandboxed, but use only a video provider you trust.

## Notes
- Use a download URL that points to the actual downloadable skin file or a trusted download page.
- Preview images are uploaded into `images/`.
- Keep preview images at or below 1.5 MB.
- Changes are staged in the admin tab until **Publish all changes** is clicked.
