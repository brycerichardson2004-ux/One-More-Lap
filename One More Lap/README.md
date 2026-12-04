# ONE MORE LAP
### A Track & Field Journey

**Website Wireframe** | Interactive / Personal / Visual Storytelling

> A story of growth, discipline, and what's next. Scroll, explore, and run through the journey with me.

*Same Passion. New Miles.*

---

## Overview

**One More Lap** is a personal, interactive website that tells the story of a track and field journey through photos, short text, and quotes. Each stage of the journey is a "lap" that visitors can scroll through or click to explore.

**Navigation:** Home | Journey | Gallery | About

---

## Wireframe Screens

### 1. Track Is Life (Hero)
- Full-bleed action photo with large "ONE MORE LAP" title
- Subtitle: *A Track & Field Journey*, tagline: *Same Passion. New Miles.*
- Call to action: **Start the Race →**
- Scroll indicator

### 2. Journey Overview
- Heading: **The Journey**, with the intro "From my first race to where I am now, track and field has been a constant in my life. Explore the different laps of the journey."
- Pull quote: *"A little progress each day adds up to big results."*
- Interactive timeline where each lap is clickable:
  - **Lap 01 – The Beginning:** Young, excited, and discovering a love for the sport.
  - **Lap 02 – Learning to Compete:** More experience, bigger meets, new challenges.
  - **Lap 03 – Becoming an Athlete:** High school, growth, and new goals.
  - **Lap 04 – College & Beyond:** A new chapter. Still running.
- Prompt: *Scroll or click a lap to explore*

### 3. Lap 01 – The Beginning
- Large lap number (01), title, and short description: "Where it all started. Young, excited, and discovering a love for running."
- Photo gallery with a main image, left/right arrows, and thumbnail strip
- Quote: *"First meets. First medals. A big dream."*
- Navigation: **Next Lap →**

### 4. Photo Modal (Interaction)
- Clicking a gallery photo opens a modal with a larger image
- Personal caption (e.g., *Track Meet – 2015*) with a short story
- Previous / next arrows and a counter (e.g., 4 / 8)
- Close (×) button

### 5. Lap 02 – Learning to Compete
- Description: "More races. More experience. Learning how to work, compete, and push myself."
- Photo gallery (team and medal photos, track shots)
- Quote: *"Hard work beats talent when talent doesn't work hard."*
- Navigation: **← Prev Lap** | **Next Lap →**

### 6. Lap 03 – Becoming an Athlete
- Description: "High school brought new opportunities, bigger meets, and stronger competition. I started to see what I could really become."
- Photo gallery (team, podium, and race photos)
- Quote: *"Discipline today builds tomorrow."*
- Navigation: **← Prev Lap** | **Next Lap →**

### 7. Lap 04 – College & Beyond
- Description: "A new chapter. New teammates. Same passion. Still running, still growing."
- Photo gallery (race action and event photos)
- Quote: *"Still running. Still learning. Still more to come."*
- Navigation: **← Prev Lap** | **Finish →**

### 8. Final / CTA
- Full-screen black-and-white image with the headline **STILL RUNNING.**
- Closing line: *The finish line isn't the end of the story.*
- Sign-off: *"Same passion. Different miles. Brighter tomorrow."*

---

## Interaction Notes

| Feature | Behavior |
|---|---|
| Timeline | Each lap is clickable and jumps to that section |
| Scroll | Vertical scroll moves through the laps |
| Gallery | Arrows and thumbnails switch photos |
| Photo modal | Opens a larger image with a caption and prev/next controls |
| Lap navigation | Prev / Next buttons move between laps; the last lap ends with **Finish** |
| Progress dots | Vertical dots on each lap page show the current lap |

---

## Design Direction

- **Palette:** Black, white, and light gray, with high-contrast photography
- **Typography:** Bold condensed uppercase headlines paired with a clean sans-serif for body text
- **Layout:** Large lap numerals, generous whitespace, photo-forward sections
- **Tone:** Personal, motivational, and story-driven

---

## Suggested Tech Stack

- HTML, CSS, and JavaScript (or React / Next.js)
- Scroll-based animations (e.g., GSAP or Intersection Observer)
- Accessible modal and carousel components
- Responsive, mobile-first layout

---

## Getting Started

```bash
# Clone the repository
git clone <your-repo-url>
cd one-more-lap

# Install dependencies and start the dev server
npm install
npm run dev
```

---

## Project Status

Wireframe stage. Next steps: high-fidelity design, build out the lap pages, wire up the gallery and modal, and add final photos and captions.
