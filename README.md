# Badan Warisan Malaysia — Mobile App Prototype

**A concept mobile app that helps people discover Malaysian heritage events, support conservation through donations and membership, and collect stamps in a digital heritage passport.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Figma](https://img.shields.io/badge/designed%20in-Figma-F24E1E?logo=figma&logoColor=white)

> Student design project. Not an official app of, or endorsed by, Badan Warisan Malaysia.

<!-- TODO: add 3–4 phone-frame screenshots here, e.g. docs/screens.png -->

## Screens

| Screen | Purpose |
|---|---|
| **Home** | Upcoming events, quick actions and heritage highlights |
| **Events** | Browse heritage walks and talks, view details and book |
| **Donate** | One-off donations with a donation history |
| **Membership** | Register for membership and view a digital member card |
| **Heritage Passport** | Collect stamps for visiting heritage sites |
| **Heritage Journal & Community Wall** | Share visits and stories with other members |
| **Leaderboard** | Gamified ranking for active members |
| **AI Heritage Assistant** | Chat-style helper for events, sites and volunteering (prototype responses) |
| **Profile & Settings** | Edit profile, preferences and log out |

## Design system

| Token | Colour | Use |
|---|---|---|
| Heritage Green | `#0A402F` | Headers, primary buttons, active tabs |
| Heritage Gold | `#B48F5E` | Accent icons |
| Parchment Cream | `#FFFBEA` | Backgrounds |
| Charcoal | `#333333` | Body text |

Headings use **Lora** for a heritage feel. Layout rules (top-level screens with bottom navigation vs sub-pages with a back header) are documented in [`src/NAVIGATION_GUIDE.md`](src/NAVIGATION_GUIDE.md).

## Tech stack

React 18 · TypeScript · Vite · Radix UI / shadcn components · Lucide icons · exported from Figma Make

## Getting started

```bash
npm install
npm run dev
```

## Author

**Tan Hao Yang** — [@haoyangtan13](https://github.com/haoyangtan13)

Original design: [Figma file](https://www.figma.com/design/pOiAtPaBqTObegBikhC5ju/Badan-Warisan-Malaysia-App)
