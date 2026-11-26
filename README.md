# okasha-ahmed-phys.github.io

Source for my academic website: **https://okasha-ahmed-phys.github.io**

A single static page (`index.html`) with no build step. Figure 1 is computed live in the browser from the
Slonczewski–Weiss–McClure model of rhombohedral graphene (see the `<script>` at the end of `index.html`).

## Publishing (one time)

1. On GitHub, create a new **public** repository named exactly `okasha-ahmed-phys.github.io`.
2. Upload `index.html`, `README.md` and the whole `assets/` folder, then click **Commit changes**.
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. After a minute or two the site is live at https://okasha-ahmed-phys.github.io.

## Updating

You can edit everything in the browser: open `index.html` on GitHub, click the pencil icon, change the text, and commit. The site updates within about a minute.

- **New CV:** upload a new file named `assets/Okasha_Ahmed_CV.pdf`. It replaces the old one.
- **News:** add a line at the top of the News list, for example
  `<li><time datetime="2027-01">Jan 2027</time><span>What happened.</span></li>`
- **New project:** copy one `<article class="project">…</article>` block, edit the text and links, and upload its figure (a PNG about 900 px wide) to `assets/img/`.
- **Thesis progress:** in the Research section, change a step's class from `next` to `done` when it's finished.
- **Last updated:** change the date in the footer.

## Credits

Headings and maths are set in Latin Modern (GUST Font License, see `assets/fonts/`). Body text is IBM Plex Sans, loaded from Google Fonts.
