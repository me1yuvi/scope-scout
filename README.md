# Scope Scout website

This is a static, single-page site. It has no server or database. Scope entries and the optional Gemini API key are stored in the browser you use, so set them up separately on each device.

## Publish free with GitHub Pages

GitHub Pages can host static files from a public repository on GitHub Free. The site itself will be public, so do not upload API keys, bounty notes, screenshots, or other private data.

1. Sign in to GitHub and create a **new public repository** (for example, `scope-scout`).
2. Add this folder's `index.html` at the top level of that repository. You can do this from GitHub in a mobile browser using **Add file → Upload files**.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/(root)`, then save.
6. Wait for GitHub Pages to publish, then open the URL shown in the Pages settings. It will usually look like `https://YOUR-USERNAME.github.io/scope-scout/`.

See GitHub's [Pages quickstart](https://docs.github.com/en/pages/quickstart) and [publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for current instructions.

## Use on another device

Open the published URL. Save the authorized hostname list again on that device. If you use Gemini, add your own API key in that browser and accept the data notice. The key is kept in that browser's local storage and is not part of this repository. AI notes are sent to Google when you ask for suggestions; do not submit cookies, tokens, personal data, or confidential bounty material.

The page only makes its one limited passive request when you tap **Scan this URL**. Technology results are signals, not proof of the site's stack or a vulnerability. Follow the program's scope and rules.
