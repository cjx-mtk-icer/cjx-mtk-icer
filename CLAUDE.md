# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file desktop pomodoro timer. Open `pomodoro.html` in a browser — no build step, no dependencies.

## Usage

Open `pomodoro.html` directly in a browser (double-click or `start pomodoro.html` on Windows).

## Architecture

All CSS and JS are embedded inline in the single HTML file. No external resources.

### Phase state machine

```
idle → working → shortBreak → working → … → longBreak (every 4th) → working
```

`state` transitions are handled in `advancePhase()`. The `PHASES` object defines labels, durations, and CSS class toggles per phase.

### Design tokens

Theme derived from `clock.png` reference design. CSS custom properties on `:root`:

| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#F4EDE6` | Page background (warm cream) |
| `--card` | `#FDFBF8` | Card surface |
| `--work` | `#C75B49` | Primary accent — coral/terracotta (work phase) |
| `--work-glow` | `rgba(199,91,73,0.15)` | Background gradient during work |
| `--break` | `#6B9072` | Accent — muted sage green (break phase) |
| `--break-glow` | `rgba(107,144,114,0.15)` | Background gradient during break |
| `--text` | `#5C534D` | Primary text (warm brown-grey) |
| `--muted` | `#A09890` | Secondary text / muted elements |
| `--ring-bg` | `#EAE1D9` | SVG progress ring background track |

Phase switching toggles `body.is-break` class, which overrides the progress ring stroke, phase label color, and main button background via CSS.

### Key DOM-driven patterns

- **Color themes**: The `body.is-break` class switches to break colors entirely through CSS overrides. JS only toggles the class, never sets colors inline (except the main button `style.background`, which maps to the CSS variable for transition support).
- **Progress ring**: An SVG circle with `stroke-dasharray` set to the circumference (754). `stroke-dashoffset` decreases from 754 toward 0 as time elapses, driven by `updateDisplay()` on each `tick()`.
- **Chime**: Web Audio API (`AudioContext`, `OscillatorNode`) generates ascending tones (work done) or descending tones (break done) in `playChime()` — no audio files.
- **Title bar**: `document.title` is updated each second with remaining time, so the countdown is visible when the tab is in the background.
