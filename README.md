# React SPA with GSAP Torch Light Hover Effect

A modern single-page React application featuring smooth GSAP animations and an interactive "torch light reveal" hover effect where the background is revealed as if a light source is moving across it.

---

## 🚀 Features

### ⚡ Smooth GSAP Animations
- Page transitions powered by GSAP
- Scroll-based animations (ScrollTrigger optional)
- Micro-interactions for UI elements
- High-performance animation handling

---

### 🔦 Torch Light Hover Effect (Unique Feature)
- Custom hover interaction that simulates a flashlight/torch effect
- Background remains hidden/dim until hovered
- Mouse movement acts as a light source
- Only the hovered area is revealed in real-time
- Smooth radial gradient mask animation
- Fully interactive and immersive UI experience

---

### 🎨 UI/UX Enhancements
- Modern responsive design
- Dark-themed aesthetic (ideal for torch effect)
- Smooth transitions between sections
- Interactive hover states for cards and elements

---

## ⚙️ How It Works

1. The background is initially masked using a radial gradient overlay
2. Mouse movement is tracked across the screen
3. GSAP updates the gradient position smoothly
4. The "light spot" follows the cursor like a torch
5. Areas outside the torch remain dimmed or hidden
6. On hover, content is dynamically revealed under the light

---

## 🛠️ Tech Stack

- React.js
- GSAP (GreenSock Animation Platform)
- CSS / SCSS (for masking & effects)
- JavaScript (mouse tracking logic)