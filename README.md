# 🌀 Animated Gradient Border Card

A stylish CSS card component featuring an animated conic-gradient border on hover, built with pure HTML & CSS.

---

## 📸 Preview

> A card displaying an anime character image with an animated spinning gradient border that activates on hover.

---

## 🚀 Features

- ✅ Animated conic-gradient border (spins on hover)
- ✅ Smooth transition effects
- ✅ Glowing box-shadow on hover
- ✅ Text shadow effect
- ✅ Clean, minimal dark card design
- ✅ Fully responsive image inside card

---

## 🛠️ Technologies Used

- HTML5
- CSS3
  - `@property` (custom CSS property)
  - `conic-gradient`
  - `animation-play-state`
  - `padding-box / border-box` background trick

---

## 📁 File Structure

```
project/
│
├── index.html       # Main HTML file
└── style.css        # Stylesheet (or embedded in HTML)
```

---

## 💡 How It Works

### Gradient Border Trick
The animated border uses a two-layer `background` technique:

```css
background:
    linear-gradient(white) padding-box,
    conic-gradient(from var(--rotate), yellow, blue, gold) border-box;
border: 6px solid transparent;
```

- `padding-box` — fills the inner area with a solid color
- `border-box` — fills the border area with the gradient
- `transparent` border — lets the gradient show through

### Animation
A custom CSS property `--rotate` is animated from `0deg` to `360deg`, which rotates the `conic-gradient`, creating a spinning effect:

```css
@property --rotate {
    syntax: "<angle>";
    initial-value: 0deg;
    inherits: false;
}

@keyframes borderAnimate {
    from { --rotate: 0deg; }
    to   { --rotate: 360deg; }
}
```

The animation is **paused by default** and only **runs on hover**:

```css
.box { animation-play-state: paused; }
.box:hover { animation-play-state: running; }
```

---

## 🔧 Usage

1. Clone or copy the `index.html` file
2. Open it in any modern browser
3. Hover over the card to see the animated gradient border

---

## 🌐 Browser Support

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Full |
| Edge    | ✅ Full |
| Firefox | ⚠️ Partial (`@property` support limited) |
| Safari  | ⚠️ Partial |

> **Note:** The `@property` rule for animating custom CSS properties works best in **Chromium-based browsers**.

---

## 📄 License

This project is open source and free to use for personal or educational purposes.
