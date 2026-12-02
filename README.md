# Limitsiz Eğitim Kurumları · YKS Prep School Website

**▶ Live site: https://www.limitsizegitimkurumlari.com.tr**

A redesign of the website for a university entrance exam (YKS) prep school with four branches in İzmir, built around the school's own photography and results. The homepage opens on a photo of students in the branch lobby, followed by an announcements slider for the social media team's posts, the 2026 rankings, the classroom features, programs, a year plan of the exam terms, a gallery, the four branches, the camp day, graduate stories and a countdown to the exam. Each branch has its own page with contact details, a map, a 360° virtual tour and a photo gallery, and an About page tells the school's story in the same design.

> **Showcase only.** This repository contains screenshots and a description, **no source code**. The site is a client project; its source is kept in a private repository.

## The screens

### Homepage
The lobby photo with the school's promise, a video card and the appointment button.

![Homepage hero](screenshots/desktop-hero.webp)

### Classroom features
Four things that make the class. Each one changes the photo beside it.

![Classroom features](screenshots/desktop-classroom.webp)

### Year plan
The whole school year on one timeline, from the autumn marathon to YKS, with the weekly routine underneath.

![Year plan timeline](screenshots/desktop-year-plan.webp)

### Branches
The four branches in one panel with the call centre number; each card opens the branch page.

![Branches panel](screenshots/desktop-branches.webp)

### Countdown
A split flap clock counting down to the TYT beside an animated hourglass.

![Countdown to the exam](screenshots/desktop-countdown.webp)

### Branch page
Contact cards, directions, a map, a virtual tour and the branch gallery.

![Alsancak branch page](screenshots/desktop-branch-page.webp)

### About page

![About page](screenshots/desktop-about.webp)

### Mobile

| Homepage | Year plan |
|---|---|
| ![Mobile homepage](screenshots/mobile-hero.webp) | ![Mobile year plan](screenshots/mobile-year-plan.webp) |

## Design

- **Palette:** the school's magenta for every action, a deep navy for type, and soft magenta, teal, gold and lilac tints taken from the school's own result posters.
- **Type:** Inter at weight 500, with tight tracking on headlines and an offset highlighter on key phrases.
- **Photography:** the school's own photo shoot, served as WebP and lazy loaded.
- **Motion:** scroll reveals, a sticky stack of service cards, a split flap countdown and an hourglass whose sand drains and turns over. Everything respects reduced motion settings.
- **Texture:** a custom line icon pattern (book, pencil, atom, flask, ruler, globe, infinity) behind the footer.

## How it is built

- A custom WordPress block theme made from the approved design, so the school's team edits every page in the WordPress editor.
- Announcements are ordinary posts; the featured image of each post becomes a slide.
- The school's existing appointment, camp and job application forms stay in WordPress, and old addresses redirect to the new pages.
- Fully responsive from 360 px, with page titles, descriptions and share images for every page.
- **Stack:** WordPress (block theme with `theme.json`, block patterns and template parts, no page builder), hand-written CSS and vanilla JavaScript, Google Fonts (Inter), WebP images. The design was first built and approved as a static HTML/CSS/JS site, then turned into the theme.

## Status

Live since December 2026.

Designed and built by **[Softburn.tech](https://softburn.tech)**.
