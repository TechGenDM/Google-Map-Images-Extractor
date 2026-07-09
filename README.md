# 📸 Google Maps Photo Downloader (Personal Use Script)

A browser console script to bulk-download all photos from a Google Maps listing (shop, restaurant, place, etc.) at the highest resolution available, zipped into one file.

> ⚠️ **Personal use only.** This works by reading images already loaded in your browser — it's not an API integration and isn't meant for redistribution or public tools. Google's ToS doesn't cover this kind of manual, one-off use the same way it restricts automated scraping at scale.

---

## How it works

Google Maps renders listing photos as CSS `background-image` on `<div>` elements (not as normal `<img>` tags), using URLs like:

```
https://lh3.googleusercontent.com/gps-cs-s/AP...=w203-h152-k-no
```

The `=w203-h152...` part is a size parameter. Swapping it for `=s0` asks Google's CDN for the largest version it has — usually very close to the original upload.

The script:
1. Scans the page for every element with a `googleusercontent.com` background image
2. Extracts and de-duplicates the URLs
3. Rewrites each URL to request max resolution
4. Downloads each image and packages them into a `maps-photos.zip`
5. If downloads get blocked (CORS), it falls back to opening each image in a new tab so you can save manually

---

## Step-by-step instructions

### 1. Open the listing
Go to the Google Maps link for the shop/place → click into the **Photos** tab (the full grid view, not just the preview thumbnails on the main listing).

### 2. Scroll to load photos
Scroll down through the photo grid until **all** the photos you want are visible. The script can only grab what's already loaded on the page — nothing below what you've scrolled to.

### 3. Open DevTools
Press `F12` (or `Cmd+Option+I` on Mac) → go to the **Console** tab.

### 4. Paste and run the script
Copy the full script below, paste it into the console, and press `Enter`.

```js
(async function() {
  // Load JSZip
  await new Promise((resolve) => {
    const s = document.createElement('script');
    s.src = 'https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js';
    s.onload = resolve;
    document.head.appendChild(s);
  });

  // Grab background-image URLs from divs
  const bgUrls = Array.from(document.querySelectorAll('*'))
    .map(el => getComputedStyle(el).backgroundImage)
    .filter(bg => bg && bg.includes('googleusercontent.com'))
    .map(bg => bg.match(/url\(["']?(.*?)["']?\)/)[1]);

  const seen = new Set();
  const urls = [];
  bgUrls.forEach(src => {
    const base = src.split('=')[0]; // strip size params like =w203-h152-k-no
    if (!seen.has(base)) {
      seen.add(base);
      urls.push(base + '=s0'); // request max resolution
    }
  });

  console.log(`Found ${urls.length} unique photos`);
  console.log(urls);

  const zip = new JSZip();
  let successCount = 0;
  for (let i = 0; i < urls.length; i++) {
    try {
      const res = await fetch(urls[i]);
      const blob = await res.blob();
      zip.file(`photo-${i + 1}.jpg`, blob);
      successCount++;
      console.log(`✓ ${i + 1}/${urls.length}`);
    } catch (e) {
      console.warn(`✗ failed on photo ${i + 1}:`, e);
    }
  }

  console.log(`Zipped ${successCount}/${urls.length} photos`);

  if (successCount > 0) {
    const content = await zip.generateAsync({ type: 'blob' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(content);
    a.download = 'maps-photos.zip';
    a.click();
  } else {
    console.warn('All fetches failed — likely CORS. Opening URLs in new tabs instead.');
    urls.forEach(u => window.open(u, '_blank'));
  }
})();
```

### 5. Check the console output
It'll log `Found X unique photos` — eyeball this number. Google Maps sometimes counts a few non-photo UI elements (icons, avatars) in the scan, so the real photo count might be slightly lower.

### 6. Get your files
- If it worked: a `maps-photos.zip` download will trigger automatically.
- If all fetches failed (CORS): it opens every photo in a new tab instead — right-click each → **Save Image As** to download manually (this works because your browser is fetching it directly, not the page's JavaScript).

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Found: 0` photos | Wrong scan target, or you're not on the Photos tab | Make sure you're on the full Photos grid, not the main listing page |
| Zip downloads but is empty | `fetch()` blocked by CORS | Script auto-falls back to opening tabs — just save manually |
| Fewer photos than expected | You didn't scroll far enough before running the script | Scroll to the bottom of the photo grid first, then re-run |
| Duplicate-looking photos | Same image loaded at multiple sizes on the page | Script already dedupes by base URL — if you still see dupes, they may genuinely be near-identical photos from different uploaders |

---

## Notes

- **"Original quality" caveat**: `=s0` gets you the largest version Google's CDN serves, which is usually the same file the uploader submitted — but Google may re-encode/compress on upload regardless of the URL parameter, so byte-for-byte originals aren't guaranteed.
- This script only reads what's already rendered in your browser — it doesn't hit any private/authenticated Google endpoints.
- Re-run from scratch (fresh page load) each time you want a different listing's photos.
