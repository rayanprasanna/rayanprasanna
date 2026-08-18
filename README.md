# rayanprasanna.github.io

Personal portfolio — live at **https://rayanprasanna.github.io**

Static, single page, no build step. Plain HTML/CSS/JS so GitHub Pages serves it directly.

## Files

| Path | Purpose |
|---|---|
| `index.html` | The whole site — markup, styles and scripts inline |
| `assets/screens/` | Play Store graphics, WebP. `NN.webp` full size, `NN-sm.webp` thumbnails |
| `assets/icon.png` | Favicon, cropped from the app logo mark |
| `assets/og.png` | Social share preview (1200×630) |
| `app-ads.txt` | AdMob publisher declaration. **Do not delete or rename.** Google crawls it at the domain root to verify app inventory. |
| `.nojekyll` | Serve files as-is instead of running Jekyll |

## Editing the feature tour

One array near the bottom of `index.html` drives the hero and the gallery:

```js
var SHOTS = [
  { f: "01", title: "BMI result", note: "Instant score with a health interpretation" },
  ...
];
```

`f` is the filename stem in `assets/screens/`. Add a screenshot by dropping in
`09.webp` + `09-sm.webp` and appending an entry.

To regenerate WebP from full-size PNGs:

```bash
python3 -c "
from PIL import Image; import sys
im = Image.open(sys.argv[1]).convert('RGB')
for suf, w in (('', 1000), ('-sm', 460)):
    im.resize((w, round(im.height*w/im.width)), Image.LANCZOS).save(
        sys.argv[2] + suf + '.webp', 'WEBP', quality=82, method=6)
" source.png assets/screens/09
```

## Adding another app

Copy the `<section class="work">` block and change the title, meta list, copy,
chips and screenshot entries.

## Deploying

Any push to `main` publishes automatically once Pages is enabled:
**Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`.**

```bash
git add -A
git commit -m "Rebuild portfolio"
git push
```

Give it 1–2 minutes, then hard-refresh (Ctrl/Cmd + Shift + R).

## Verify after deploy

- https://rayanprasanna.github.io — site loads
- https://rayanprasanna.github.io/app-ads.txt — still returns the publisher line
