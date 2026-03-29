# Max Shred - Mobile Web App Instructions

Hello Jules!

You are tasked with building a mobile-first web application for the "MAX SHRED" fitness program. The goal is to provide a responsive, performant, and reliable web app suitable for smartphone browsers (iOS Safari, Android Chrome).

## Key Resources
1. **`MaxShred_WebApp_PRD.md`**: This is the source of truth for all business and program logic. It details the daily structure, workout engines, alarm systems, timer intervals, data models, and feature scopes.
2. **`stitch_shred_screens/`**: This directory contains static HTML and CSS mockups generated via a visual design tool.
   * **IMPORTANT**: Treat these screens as **directional design inspiration**, not strict pixel-perfect requirements. They represent the client's desired look and feel, but they are missing various dynamic elements, edge cases, and logical states. Your primary objective is making the app functionally complete based on the PRD, using these inputs for the stylistic baseline.

## ⚠️ Tricky Mechanics Warning
The Month 2 & 3 workouts introduce some highly complex state-management quirks that are not represented in the Stitch mockups. Read the PRD carefully for these two specific edge cases:
1. **The "Once Bitten" Penalty Swap:** (PRD Sec 4.3). Failing a 60-second rep target requires the app to permanently substitute that exercise slot with an easier penalty exercise for all subsequent rounds.
2. **"Open Reps +30%" Dual-Timers:** (PRD Sec 6.8). This workout style requires a global elapsed timer AND an asynchronous, user-controllable play/pause 10-minute countdown for conditioning, essentially requiring the user to self-manage two parallel goals.

## Technical Architecture Expectations
* **Framework**: You have the freedom to select an appropriate modern frontend framework (e.g., Next.js, React, SvelteKit, or Vue) that easily supports component reusability and dynamic state.
* **Styling**: Adapt the CSS from the Stitch mocks into a maintainable format for your chosen framework (e.g., Tailwind, CSS Modules) as you piece together the UI.
* **Storage**: There is no backend database. All state must be preserved locally via `localStorage` or `IndexedDB` (e.g., saving user's current day, global alarm level, and workout completion logs).
* **Feedback Mechanism**: As per the PRD, use standard Web Audio API (beeps) and `navigator.vibrate` (where supported) to signal workout transitions.

## Getting Started
1. Review the core data structures outlined in `MaxShred_WebApp_PRD.md` (Section 10).
2. **Build the Entire Program Experience:** Your objective is to build the application from start to finish, constructing all elements of the 90-day structural plan.
3. Build the core EMOM timers, state persistence, all workout engines (Mobilization, Incineration, Inferno), and the specialized Heatwave and Black Widow tracking flows as detailed in the PRD. Ensure all 90 days are supported.

*Good luck building!*
