# 🎨 Neon Rotating Border Effect


## ✨ Features

- 🌀 **Animated rotating border** using `conic-gradient`
- 🎭 **CSS variable animation** with `@property`
- 💫 **Neon glow effects** with `box-shadow` + `text-shadow`
- 🎯 **Hover-activated** animations
- 🚀 **Pure CSS** — zero JavaScript dependencies
- ⚡ **Lightweight** and performant

---

## 📦 What's Included

```
├── Rotating neon border effect
├── Smooth glowing background version
├── Core CSS concepts with live examples
└── Ready-to-use HTML + CSS snippets
```

---

## 🚀 Quick Start

### Installation

Simply copy the code below into your project — **no build tools or dependencies required**.

### Basic Usage

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <style>
    @keyframes spin { 
      to { --angle: 360deg; } 
    }

    @property --angle {
      syntax: '<angle>';
      initial-value: 0deg;
      inherits: false;
    }

    .box {
      width: 260px;
      padding: 20px;
      border-radius: 14px;
      border: 4px solid transparent;
      
      background:
        linear-gradient(#111) padding-box,
        conic-gradient(from var(--angle), #000, hotpink) border-box;
      
      animation: spin 5s linear infinite paused;
    }

    .box:hover {
      animation-play-state: running;
      box-shadow: 0 0 20px hotpink;
      text-shadow: 0 0 10px hotpink;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>Glowing Card</h2>
    <p>Pure CSS rotation</p>
  </div>
</body>
</html>
```

---

## 🎨 Core CSS Concepts

### 1️⃣ Box Shadow (Glow Effect)

Creates a glowing halo around elements.

```css
box-shadow: 0 0 20px hotpink;
```

---

### 2️⃣ Text Shadow (Neon Text)

Adds a neon glow to text.

```css
text-shadow: 0 0 10px hotpink;
```

---

### 3️⃣ Conic Gradient (Rotating Border)

Creates a circular gradient perfect for animated borders.

```css
background:
  linear-gradient(#111) padding-box,
  conic-gradient(from var(--angle), #000, hotpink) border-box;
border: 4px solid transparent;
```

---

### 4️⃣ CSS Custom Properties with `@property`

Registers a CSS variable as animatable.

```css
@property --angle {
  syntax: '<angle>';
  initial-value: 0deg;
  inherits: false;
}
```

---

### 5️⃣ Keyframe Animation

Smoothly rotates the gradient from 0° to 360°.

```css
@keyframes spin {
  to { --angle: 360deg; }
}
```

---

## 💡 How It Works

| Component | Purpose |
|-----------|---------|
| `conic-gradient` | Creates circular color sweep around border |
| `--angle` variable | Controls gradient rotation position |
| `@property` | Enables smooth animation of custom CSS variables |
| `animation-play-state: paused` | Activates rotation only on hover |
| `box-shadow` | Adds outer glow effect |
| `text-shadow` | Creates neon text glow |

---

## ⚠️ CSS Property Animation Guide

### ❌ Non-Animatable (Discrete Properties)

These properties **jump instantly** without smooth transitions:

- `display`
- `visibility`
- `position` (keywords)
- `float`
- `z-index`
- `overflow`
- `white-space`

### ✅ Animatable (Interpolable Properties)

These properties **smoothly transition** between values:

- `opacity`
- `transform`
- `color`
- `background-color`
- `box-shadow`
- `filter`
- **CSS variables registered with `@property`** (like `--angle`, `--bgColor`)

---

## 🎯 Customization

### Change Colors

```css
/* Replace hotpink with your brand color */
conic-gradient(from var(--angle), #000, #00ff88)
box-shadow: 0 0 20px #00ff88;
text-shadow: 0 0 10px #00ff88;
```

### Adjust Animation Speed

```css
/* Slower rotation */
animation: spin 8s linear infinite paused;

/* Faster rotation */
animation: spin 2s linear infinite paused;
```

### Always Rotating (No Hover Required)

```css
.box {
  animation: spin 5s linear infinite; /* Remove 'paused' */
}
```

---

## 🌐 Browser Support

- ✅ Chrome/Edge 85+
- ✅ Firefox 77+
- ✅ Safari 15.4+
- ✅ Opera 71+

> **Note:** The `@property` rule requires modern browsers. Fallback styles recommended for older browsers.


## 💬 Support

If you found this helpful, please ⭐ **star this repository**!

For questions or suggestions, open an [issue](../../issues).

---

**Made with 💖 and CSS**