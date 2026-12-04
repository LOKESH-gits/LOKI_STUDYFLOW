# LOKI STUDYFLOW
*Plan Better. Focus Deeper. Achieve More.* — Created by LOKESH B  <LB/>

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Netlify-00C7B7?logo=netlify&logoColor=white)](https://loki-studyflow.netlify.app)
[![Netlify Status](https://api.netlify.com/api/v1/badges/289c99e8-5431-4994-a682-adf66752fca8/deploy-status)](https://app.netlify.com/projects/loki-studyflow/deploys)

🌐 **Live Website:** https://loki-studyflow.netlify.app

A student productivity dashboard in a single self-contained file (HTML + CSS + vanilla JS, no backend, no external libraries).

## Screenshots

Explore the real LOKI STUDYFLOW interface. These screenshots show the live application's dashboard, task workflow, calendar, and focus tools.

### Overview Dashboard
![LOKI STUDYFLOW — Overview Dashboard](assets/screenshots/overview.jpg)

### Task Management
![LOKI STUDYFLOW — Task Management](assets/screenshots/tasks.jpg)

### Calendar & Deadlines
![LOKI STUDYFLOW — Calendar](assets/screenshots/calendar.jpg)

### Focus Lab
![LOKI STUDYFLOW — Focus Lab](assets/screenshots/focus-lab.jpg)

## Run
- Open `index.html` in any modern browser, or
- `python -m http.server 8080` in this folder, then visit http://localhost:8080

## Features
- Overview: greeting, live clock, stats, progress rings, weekly chart, next-task recommendation
- Tasks: add / edit / delete (with confirmation) / complete / reopen, search, filters (status, priority, category, scope), sort by deadline or priority, countdowns
- Notes: create / edit / autosave, pin, archive, tags, search (plain text only — no HTML is executed)
- Calendar: month / week / day views, add / edit / delete events, task deadlines shown automatically
- Daily goals: targets, step buttons, per-day history (never reset retroactively)
- Analytics: SVG charts computed from real data, with empty states
- Focus Lab: timestamp-based Pomodoro (keeps running across sections), session history, rule-based priority assistant, streaks, achievements
- Ctrl/Cmd + K command palette, dark/light theme, mobile bottom navigation, floating add button
- Data: LocalStorage keys `loki-studyflow:v1:*`; export / import (copy-paste JSON, validated); clear all with confirmation; optional sample data

## Testing note
Written and reviewed carefully, but not run through an automated browser test suite. Please walk through the checklist in the project brief and report anything that misbehaves.
