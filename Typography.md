# Typography System - ROOT Community

Official typography guidelines and assets for the ROOT Design System.

## Font Family
The core font of the ROOT brand is **Gotham Bold**. It brings clarity, a modern aesthetic, and strong visual impact to all user interfaces.

* **Primary Font:** Gotham Bold
* **Fallback Fonts:** sans-serif, system-ui

## Font Assets
You can download the official font file here:

* **WOFF Format:** [Gotham-Bold.woff](https://github.com/dji-sdk/Windows-SDK-Doc/blob/master/themes/dji-doc/source/fonts/Gotham/Bold/Gotham-Bold.woff)

## Type Scale

### Headline 1
Used for main hero sections, landing page titles, and prominent headers.

* **Class:** `.h-big` / `h1`
* **Size:** `48px`
* **Line Height:** `1.2`
* **Font Weight:** Bold

```css
font-size: 48px;
font-weight: bold;
line-height: 1.2;
font-family: 'Gotham Bold', sans-serif;
```

---

### Section Title & Headings
Used for main section headers (e.g., Logo Pack, Icon Library, Buttons Pack).

* **Class:** `.h-medium` / `h2`
* **Size:** `24px`
* **Line Height:** `1.4`
* **Font Weight:** Bold

```css
font-size: 24px;
font-weight: bold;
line-height: 1.4;
font-family: 'Gotham Bold', sans-serif;
```

---

### Body Text & Paragraphs
Used for all readable body copy, descriptions, and labels. Gotham Bold ensures every word stands out with confidence and legibility, even at smaller sizes.

* **Class:** `.body-text` / `p`
* **Size:** `16px`
* **Line Height:** `1.6`
* **Font Weight:** Bold

```css
font-size: 16px;
font-weight: bold;
line-height: 1.6;
font-family: 'Gotham Bold', sans-serif;
```

---

## Web Integration Example

### 1. Import font in CSS
To load the font locally or via web source, add the following to your globals/styles CSS:

```css
@font-face {
  font-family: 'Gotham Bold';
  src: url('/fonts/Gotham-Bold.woff') format('woff');
  font-weight: bold;
  font-style: normal;
  font-display: swap;
}
```

### 2. Set as base style
```css
body {
  font-family: 'Gotham Bold', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```
