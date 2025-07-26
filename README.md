# stock-photo-guide-hugo-site

![stack](https://img.shields.io/badge/stack-Hugo%20shortcodes-blue) ![license](https://img.shields.io/badge/license-MIT-green)

A quick pre-purchase check for AI-generated or recycled stock images.

## Recipe: run it

- Install Hugo (extended not required).
- Set `faceseekRef` in `hugo.toml`.
- `hugo server`

```bash
hugo server
```

## Recipe: set your referral code

The embed uses a `data-ref` attribute. The placeholder is `YOURCODE`:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Recipe: what is going on under the hood

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Gotchas

- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.
- If you use a theme, copy the two shortcode files into the theme's `layouts/shortcodes/`.

## More

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
