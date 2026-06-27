# ROOT Community UI Assets

Community UI design assets and typography guidelines for the **ROOT** community. This repository contains pre-rendered buttons, system icons, brand logos, and typography specifications ready for direct use in web applications and design tools.

---

## 📂 Repository Structure

The folder structure of the `rootui` repository (located at `F:\rootui`) is organized as follows:

* 📁 **`buttons/`** – Pre-rendered button graphics in PNG formats for multiple languages (English, Slovak, Czech, German, French, Spanish, Russian, etc.) to invite users to your ROOT community.
* 📁 **`fonts/`** – Official typography files of the ROOT brand (including Gotham Bold font formats).
* 📁 **`icons/`** – A clean SVG library containing all 144 system/action icons categorized by functions (actions, navigation, files, messaging, users, etc.).
* 📁 **`logos/`** – ROOT community logo variants (including transparent white, transparent black, dark background white, and white background black).
* 📄 **`icons.zip`** – A compressed archive containing the entire collection of SVG system icons for quick download and bulk import.
* 📄 **`Typography.md`** – Detailed typography guidelines, type scales, and CSS snippets for the ROOT Gotham Bold font.
* 📁 **`.idea/`** – Local IDE workspace configurations (safe to ignore or include in `.gitignore`).

---

## 🎨 Asset Details & Usage

### 1. Logo Pack (`/logos`)
Original ROOT brand logos in transparent vector and raster formats:
* **Transparent White** – For dark layouts.
* **Transparent Black** – For light layouts.
* **Dark Background White** – Logo centered on a dark theme square backdrop.
* **White Background Black** – Logo centered on a white theme square backdrop.

### 2. Button Pack (`/buttons`)
Localization-ready invitation buttons designed to matches the ROOT client interface.
* **Languages:** `en` (English), `sk` (Slovak), `cz` (Czech), `de` (German), `fr` (French), and more.
* **Format:** Transparent `.png` files suitable for sidebars, websites, or emails.

### 3. Icon Library (`/icons` / `icons.zip`)
Over 140+ custom system vector icons (`.svg`) for user interface development.
* All icons are normalized to inherit color dynamically via `fill="currentColor"` or `stroke="currentColor"`.
* Organized in categories including `actions`, `navigation`, `notifications`, `users`, `messaging`, etc.

### 4. Typography System (`/fonts` & `Typography.md`)
The official brand typeface of ROOT is **Gotham Bold**.
* Check out [Typography.md](./Typography.md) for size specifications (Headline: 48px, Section Title: 24px, Body Text: 16px) and web integration rules.

---

## ⚡ Quick Download

To download all SVG system icons at once, extract the [icons.zip](./icons.zip) archive directly into your project's assets directory.

```bash
unzip icons.zip -d your-project-assets/icons
```

---


