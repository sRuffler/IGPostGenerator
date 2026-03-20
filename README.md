# 📸 Instagram Post Generator

A Vue 3 app for creating beautiful Instagram quote posts with real-time preview and one-click download.

## Features

- **Real-time preview** — see your post update as you type
- **Background image upload** — drag & drop or click to upload
- **Quote text** with customisable font size
- **Highlighted words** in a specified colour
- **Dominant colour** selector with presets for accent elements
- **Black overlay** with adjustable opacity slider
- **Font size slider** for the title/quote text
- **Author name** with decorative accent line
- **Download** the post as a 1080×1080 PNG

## Tech Stack

- Vue 3 (Options API)
- Vite
- Native Canvas API for PNG export
- Google Fonts (Inter + Playfair Display)

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
src/
├── App.vue                    # Main app layout & download logic
├── main.js                    # Vue app entry point
├── style.css                  # Global styles & CSS variables
└── components/
    ├── PostPreview.vue        # Live Instagram post preview
    └── SettingsSidebar.vue    # Settings panel with all controls
```
