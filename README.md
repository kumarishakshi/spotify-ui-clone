# Weblist Player — Spotify-Inspired Music Player UI

A dark-mode, Spotify-inspired music streaming frontend built with HTML5 and CSS3. It combines a sidebar library panel, a curated card grid, a top navigation bar, and a 3-column bottom music player bar with album metadata, playback controls, and volume/extra controls .

## Preview & UI Sections
- **Top Bar:** Back/forward navigation buttons, **Explore Premium**, **Install App**, and profile controls.
- **Left Sidebar:** **Home**, **Search**, **Your Library**, plus empty-state prompt cards (**Create your first playlist** and **Browser podcasts**).
- **Main Content Area:** **Trending Now near you** section featuring playlist cards (such as **Top-50 Global** covers and charts) in a responsive layout.
- **Bottom Music Player (3-Column Flexbox):**
  - **Left:** Cover art, **Weblist lounge** title, **late Night Picks** subtitle, and heart/like icon.
  - **Center:** Shuffle, previous, play, next, queue/repeat controls, and timeline bar (`00:00` – `03:00`).
  - **Right:** Utility icons and volume slider.

## Features
- **3-Column Music Player Layout:** Dedicated sections for track info (left), playback controls & progress bar (center), and volume/queue controls (right).
- **Track Metadata Styling:** High-contrast song title (`Weblist Pulse`) with muted artist/subtitle (`Trending Now`), underlined styling, and a heart/like icon.
- **Interactive Hover States:** Smooth muted-to-bright hover transitions on control icons and action buttons.
- **Clean Asset Structure:** Organized local assets for cards, playback icons, and SVGs.

## Tech Stack
- **HTML5**
- **CSS3** (Flexbox, custom styling & hover transitions)

## Project Structure
```text
├── index.html
├── style.css
├── assets/
│   ├── cardsimg.jpeg
│   ├── heart.svg
│   └── player_icon*.png
└── README.md