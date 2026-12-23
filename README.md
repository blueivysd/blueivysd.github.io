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

## Adding to the gallery (no code editing)

The gallery builds itself from folders. **Each folder inside `images/gallery/` is one year.**

```
images/gallery/
  2026/
    07-27-hogd.jpg      <- photos: just upload them
    videos.txt          <- YouTube / Instagram links
    captions.txt        <- optional captions for photos
  2027/
    ...
```

Newest year shows first. A year filter (All / 2027 / 2026 ...) appears once there are 2+ years.

### Add photos
1. Open `images/gallery/` in the repo, then the year folder (e.g. `2026`).
2. **Add file -> Upload files**, drag photos in, **Commit changes**.
3. Done. They appear on the site in 1-3 minutes.

Tips: use names without spaces (`suit-drive-1.jpg`), and shrink large photos to under ~1 MB
(squoosh.app works well).

### Start a new year
On your computer, make a folder named for the year (e.g. `2027`) with photos inside.
Open `images/gallery/` in the repo, **Add file -> Upload files**, and drag the whole folder in.

### Add a video
Open the year's `videos.txt`, click the pencil, add one line, commit:

```
https://www.youtube.com/watch?v=VIDEO_ID | Title | Credit
```

Credit is optional. YouTube covers load automatically.
For an **Instagram** post, upload a cover photo to the same folder and add its name at the end:

```
https://www.instagram.com/reel/ABC123/ | Suit drive recap | Filmed by Lori Li | suit-drive-cover.jpg
```

(The cover photo is used only for that video and won't also show up as a separate photo.)

### Add a caption to a photo (optional)
Open the year's `captions.txt` (create it with **Add file -> Create new file** if missing) and add:

```
file-name.jpg | Caption | Credit
```

Photos without a caption still show; they just have no text on them.

### Remove something
Delete the photo file, or delete its line in `videos.txt`.

---

## Other notes
- Changing the domain later: find-and-replace `https://blueivysd.github.io/` with the new address
  in `index.html`, `toolkit.html`, `robots.txt` and `sitemap.xml`.
- Contact form: submissions go to blueivy.sd@gmail.com via FormSubmit.
- Update `<lastmod>` in `sitemap.xml` after big content changes.
