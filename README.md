# Brick Breaker

A minimal Brick Breaker game that runs in the browser. Built with plain HTML, CSS and JavaScript (Canvas), with no libraries or build step.

**Play it:** https://devadutt05.github.io/Brick-Breaker/

<!-- Drag your gameplay recording into this README while editing it on GitHub, and it will appear here. -->

## Features

- Mouse, touch and keyboard controls
- Levels with faster ball speed and three brick layouts
- Two-hit bricks that appear in later levels
- Power-ups: wider paddle, slower ball, extra life
- Score, lives and a saved best score (stored in the browser)
- Sound effects with a mute toggle
- Light and dark themes that follow your device
- Responsive layout that works on desktop and mobile

## Controls

| Action | Input |
| --- | --- |
| Move paddle | Mouse, touch, or ← → / A D |
| Launch ball | Space or tap |
| Pause | P or Esc |
| Sound on/off | M |

## Run it locally

1. Download `index.html`.
2. Open it in any modern browser.

## How it works

- **Game loop:** `requestAnimationFrame` with a capped time step, so speed stays consistent on any screen.
- **Collisions:** the ball moves in small sub-steps each frame, and circle-versus-rectangle checks decide whether it bounces off a wall, the paddle or a brick.
- **Paddle bounce:** where the ball hits the paddle sets its angle, which gives the player control.
- **Levels:** brick layouts and ball speed are generated from the level number.

## About

Made by DEV DUTT BHARDWAJ. Feedback is welcome.
