# Blue Ivy Speech & Debate website

Static site served by GitHub Pages at https://blueivysd.github.io/ (no build step).

| File | Purpose |
|---|---|
| `index.html` | Homepage |
| `toolkit.html` | Student Toolkit (case builder, flow, timer, quiz) |
| `robots.txt`, `sitemap.xml` | Help Google find the pages |
| `404.html` | "Page not found" page |
| `images/` | Logo, icons, team photos, gallery |

---

## Adding to the gallery

All photos live in **`images/gallery/`** (no subfolders). The gallery on the homepage has one
sideways-scrolling row per year (2026 back to 2022), written directly in `index.html`.

### Add a photo
1. Upload the photo to `images/gallery/` (**Add file -> Upload files -> Commit**).
2. Open `index.html`, click the pencil, and search for the year (e.g. `===== 2025`).
3. Replace one `<figure class="g-item g-empty">...</figure>` placeholder with:
   ```html
   <figure class="g-item"><img src="images/gallery/your-photo.jpg" alt="Describe the photo" loading="lazy"><figcaption class="g-cap">Caption<small>Credit</small></figcaption></figure>
   ```
4. File names must match exactly. A space is written as `%20`
   (`07-27 HOGD.jpg` becomes `images/gallery/07-27%20HOGD.jpg`). Names without spaces are easiest.

### Add a YouTube video
Copy one of the video blocks in the 2026 row (`<a class="g-item" ...>...</a>`), paste it into
the right year, and change the video ID in both places plus the title and credit.

### More slots
Copy a placeholder `<figure>` and paste it next to the others. Delete placeholders you don't need.

## Other notes
- Changing the domain later: find-and-replace `https://blueivysd.github.io/` with the new address
  in `index.html`, `toolkit.html`, `robots.txt` and `sitemap.xml`.
- Contact form: submissions go to blueivy.sd@gmail.com via FormSubmit.
- Update `<lastmod>` in `sitemap.xml` after big content changes.
