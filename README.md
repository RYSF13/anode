```
 ================================
       _                _
      /_\  _ _  ___  __| |___ 
     / _ \| ' \/ _ \/ _` / -_)
    /_/ \_\_||_\___/\__,_\___|
 ================================
```
**A minimalist, monochrome UI system for retro-terminal and internal tool aesthetics.**

---

## What is Anode?

Anode is a class-based, dependency-free CSS framework. I designed it for developers who want to quickly build dashboards, internal tooling, or personal sites with a distinct retro-computing, terminal vibe. 

It doesn't dictate how you write your markup, and it doesn't require a JavaScript bundler. Just drop the stylesheet into your `<head>` and start building. Despite the retro look, it uses modern CSS features under the hood (like `color-mix`, CSS Grid, and variables) to keep the footprint tiny and easily customizable.

## Features at a glance

- **Zero JavaScript:** Everything from tooltips to toggle switches is handled purely via CSS and native HTML elements.
- **Thematic Presets:** Comes with three distinct flavors: Default Green, Amber, and a clean Light mode.
- **Opt-in CRT Effects:** Easily toggle authentic-looking scanlines and screen vignettes.
- **Monospaced by Default:** Built around `ui-monospace` for that true data-terminal feel.
- **Comprehensive Elements:** Cards, badges, button groups, data tables, description lists, file trees, timelines, loaders, and modal dialogs.
- **Native Web Standards:** Relies on native `<dialog>` for modals and standard HTML5 pickers for dates and colors.

## Installation

You don't need npm for this. Just grab the `anode.min.css` file and link it in your HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>My Dashboard</title>
    <link rel="stylesheet" href="path/to/anode.min.css">
</head>
<body>
    <!-- Your content here -->
</body>
</html>
```

## Usage & Theming

### Changing Themes
By default, Anode uses the **Green Phosphor** theme. You can switch themes by applying a specific class to the `<body>` tag.

```html
<!-- Amber Phosphor Theme -->
<body class="theme-amber">

<!-- Light (E-Ink / Paper) Theme -->
<body class="theme-light">
```

### Enabling the CRT Effect
Want to go full retro? Add the `.crt` class to your `<body>`. This utilizes CSS pseudo-elements (`::before` and `::after`) to overlay a subtle edge vignette and horizontal scanlines across your entire interface. It ignores pointer events, so it won't mess with your clickable elements.

```html
<body class="theme-amber crt">
```

## Component Quick Reference

Anode uses straightforward, semantic class names. Here are a few examples of what you can build:

### Layouts & Cards
Use `.wrap` for the main container, `.grid` for layouts, and `.card` for boxed content.
```html
<div class="wrap">
  <div class="grid grid-2">
    <div class="card interactive">
      <h2>System Status</h2>
      <p>All nodes online.</p>
    </div>
  </div>
</div>
```

### Buttons
Supports standard, primary, ghost, and icon styles, plus button groups.
```html
<button class="btn btn-primary">Execute</button>
<button class="btn btn-ghost">Cancel</button>
<div class="btn-group">
  <button class="btn">1</button>
  <button class="btn active">2</button>
</div>
```

### UI Elements
*   **Badges:** `<span class="badge solid">Critical</span>`
*   **Toggle Switch:** A widened, stylized checkbox `<input type="checkbox" class="toggle">`
*   **Tooltips:** Just add `data-tooltip="Your text"` to any element.
*   **File Tree:** Use nested `<ul>` tags with the `.tree` class.
*   **Loaders:** Spinners (`.spinner`), progress bars (`.progress`), and skeleton loaders (`.skeleton`).

### Modals
Anode styles the native HTML5 `<dialog>` element. No messy z-index hacks or JS backdrops needed.
```html
<button onclick="document.getElementById('myModal').showModal()">Open</button>

<dialog id="myModal" class="modal">
  <h2>Confirm</h2>
  <p>Proceed with operation?</p>
  <button class="btn" onclick="this.closest('dialog').close()">Close</button>
</dialog>
```

## Customization

Since everything is built on CSS Custom Properties (`:root`), tweaking the system to fit your brand is trivial. If you want a "Blue Phosphor" theme, simply override the root variables in your own stylesheet:

```css
:root {
  --bg: #050a14;
  --text: #c2dcfc;
  --brand: #4a94ff;
  --accent: #82b9ff;
  --link: #66a3ff;
}
```

Check the top of `anode.css` to see all available variables, including border radiuses and shadow intensities.

## Special Thanks
This UI system style is inspired by @deepend-tildeclub 's [personal homepage](https://tilde.club/~deepend). 
Thanks to the Tilde.Club community and relevant developers.

## Author & License

Created by **Robert Y. Stanford**. 
Released under the MIT License. Feel free to fork it, hack it apart, and use it in your commercial or personal projects.