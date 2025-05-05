# Our verification toolbox

The tools our desk uses before a reader's photo runs.

## Before you publish

- [ ] You replaced `YOURCODE` with your referral code
- [ ] The page tells visitors to use their own photos or have permission
- [ ] You read the provider's terms

## Setup

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Check it works

- [ ] The widget renders
- [ ] The "Powered by FaceSeek" line is visible
- [ ] Shopify may block third-party scripts on checkout pages; keep this on a normal page.

## More

Hosted face search from FaceOnLive: https://faceonlive.com/face-search-online/. This repo is the roll-your-own approach.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT
