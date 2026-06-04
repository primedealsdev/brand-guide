# Fonts — Prime Deals Brand

## Google Fonts

All typefaces are hosted on Google Fonts. Load via this URL:

```
https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=EB+Garamond:ital,wght@0,400;1,400&family=Geist:wght@300;400;500&family=JetBrains+Mono:wght@400;500&display=swap
```

Add to `<head>`:
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=EB+Garamond:ital,wght@0,400;1,400&family=Geist:wght@300;400;500&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

## Typeface Details

| Font | Use | Weights Loaded |
|------|-----|-----------------|
| **Cormorant Garamond** | Display headlines, section headers | 400, 500, 600 (regular & italic) |
| **EB Garamond** | Display fallback | 400 (regular & italic) |
| **Geist** | Body text, labels, captions | 300, 400, 500 |
| **JetBrains Mono** | Code samples, technical content | 400, 500 |

## Type Scale (CSS tokens in `colors_and_type.css`)

- **Display**: 72pt Cormorant Garamond, line-height 1.1
- **Large**: 48pt Cormorant Garamond, line-height 1.1
- **Medium**: 32pt Cormorant Garamond, line-height 1.1
- **Base**: 18pt Geist, line-height 1.5
- **Small**: 14pt Geist, line-height 1.6
- **Extra Small**: 12pt Geist, line-height 1.6

## Self-Hosting (Optional)

To self-host these fonts instead of relying on Google's CDN:

1. Download WOFF2 files from [google-webfonts-helper](https://google-webfonts-helper.herokuapp.com/fonts)
2. Place in your project (e.g., `/fonts/`)
3. Replace Google URL with local `@font-face` declarations in your CSS

Example:
```css
@font-face {
  font-family: 'Cormorant Garamond';
  src: url('/fonts/cormorant-garamond-400.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
}
```

## Fallback Stacks

If a font fails to load:

- **Display**: Georgia, serif
- **Body**: -apple-system, system-ui, sans-serif
- **Mono**: ui-monospace, monospace
