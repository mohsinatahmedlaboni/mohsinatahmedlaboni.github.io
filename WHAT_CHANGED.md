# Site redesign — what changed

**To publish:** copy everything in this zip into your repository folder, replacing the files with the same names, then commit and push.
GitHub Pages will update within a minute or two.

- All pages now share one stylesheet: `assets/css/site.css`. Change colours or fonts once at the top of that file.
- The navigation is identical on every page (the broken "Publications" link is gone, and CV opens your PDF from every page).
- Phones get a menu button instead of a squeezed row of links.
- Fonts (Fraunces for headings, Inter for text) are stored in `assets/fonts/`, so they load without Google Fonts.
- Images are compressed into `assets/media/`. The animated GIFs became small looping videos
  (skarion.gif 21 MB → 1.8 MB; pm2.5gif.gif 3.8 MB → 0.05 MB).
- Your wording is unchanged.

**Safe to delete afterwards** (no page uses them any more): `style.css`, `skarion.gif`, `pm2.5gif.gif`, `wqigif.gif`,
`carbobon_github.png`, `mpjournal.png`, `mproad.png`, `prantor.png`, `github_cr_picture.jpeg`, plus the unused
`pm2.5.jpeg`, `pm2.5.png`, `wqi.png`, `skarionproject.png`, `github_picture.jpeg`.
`trial_projects.html` was left as it was (it isn't linked from anywhere).
