# 🐝 The FilmBee Organization

> The central digital hub for the FilmBee Entertainment Network.
> **Live Demo:** [https://filmbee.pages.dev](https://filmbee.pages.dev)

<div style="text-align: center;">
  <img src="media/logo.png" width="120" alt="FilmBee Logo">
</div>

## 📖 About
FilmBee is a massive entertainment ecosystem serving over **1 Million users** on Telegram. This repository contains the source code for the main landing page, which acts as a central directory for our bots, premium services, and developer tools.

The design philosophy is **"Cinematic & Dark"**—utilizing deep blacks, neon accents, and glassmorphism to create a premium, app-like experience.

## 🛠 Tech Stack
We utilize a **Serverless & Static** architecture for maximum speed and zero maintenance.

* **Core:** HTML5 (Semantic)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) (via CDN for instant prototyping)
* **Interactivity:** [Alpine.js](https://alpinejs.dev/) (Lightweight JS framework)
* **Routing:** Cloudflare Workers (Handling `link.filmbee.workers.dev` redirects)
* **Hosting:** Cloudflare Pages

## 📂 Project Structure
```text
filmbee-website/
├── index.html          # The Single Page Application (SPA) entry point
├── README.md           # Documentation
└── media/              # Static Assets
    ├── logo.png        # Brand Identity
    └── favicon/        # Manifest and Icons
        ├── site.webmanifest
        ├── favicon.ico
        └── android-chrome-*.png

```

## ✨ Key Features

* **Bento Grid Layout:** Modular design to showcase different services (Bot, VIP, Tools).
* **Interactive Hero:** "Typewriter" effect and parallax background animations.
* **Performance:** 100/100 Lighthouse score (Pure static assets).
* **Dark Mode Native:** Designed specifically for low-light viewing comfort.

## 🚀 Local Development

Since this project uses CDN links, you do not need `npm` or `node_modules` to run it locally.

1. Clone the repository:
```bash
git clone [https://github.com/FilmBee/website.git](https://github.com/FilmBee/website.git)

```


2. Open `index.html` in any browser.
* *Tip: Use "Live Server" extension in VS Code for real-time updates.*



## 🤝 Contributing

* **Architect & Lead Dev:** [EithonX](https://github.com/EithonX)
* **Organization:** [FilmBee](https://github.com/FilmBee)

---

*© 2025 FilmBee Ecosystem. All systems operational.*