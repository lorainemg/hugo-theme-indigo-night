---
title: Orbit Tracker
description: "A dashboard that plots satellite passes over your location, with live map and alerts."
category: web
skills: [Python, FastAPI, TypeScript, PostgreSQL]
github: https://github.com/example/orbit-tracker
links:
  - name: Live demo
    url: https://example.org/orbit-tracker
  - name: Design notes
    url: https://example.org/orbit-tracker/notes
featured: true
weight: 1
---

Orbit Tracker ingests public TLE data, propagates orbits, and renders
upcoming passes on a live map. Built to show the full stack: ingestion
pipeline, API, and interface.

## How it works

A scheduled job pulls fresh two-line element sets, an `SGP4` propagator
turns them into ground tracks, and the API serves the next pass window
for whatever coordinates you ask about. **Everything is cached** so the
map stays responsive on a phone.

## What it demonstrates

This page exists to exercise the theme's long-form styles: Markdown
headings, body copy, inline `code`, [links](https://example.org/), and
the facts / stack / links cards below.
