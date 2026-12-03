# Blue Ivy Speech & Debate website

Static site served by GitHub Pages. No build step.

| File | Purpose |
|---|---|
| `index.html` | The whole site (HTML, CSS and JS in one file) |
| `robots.txt` | Tells search engines they may crawl everything and where the sitemap is |
| `sitemap.xml` | List of pages for Google |
| `404.html` | "Page not found" page |
| `favicon.ico`, `images/` | Icons, logo, social preview image, compressed team photos |

## Domain
All SEO URLs point to `https://blueivysd.github.io/`. When you buy blueivysd.com,
find-and-replace `https://blueivysd.github.io/` with `https://blueivysd.com/` in
`index.html`, `robots.txt` and `sitemap.xml`.

## Contact form
Submissions go to blueivy.sd@gmail.com through FormSubmit (formsubmit.co).
The first submission sends an activation email to that inbox: click **Activate Form** once.

## Updating
- Change `<lastmod>` in `sitemap.xml` whenever you make a big content update.
- Suit count: replace the "Free" stat in the Impact section with a real number when you have one.

## Adding photos
Search `index.html` for `IMAGE SLOTS`. Each empty block has a commented-out `<img>` line.
Upload the photo to `images/gallery/` or `images/programs/`, remove the `<!--` and `-->`
around that line, and change the filename and alt text.
