# Hornerito Flipante - Game Design

## 1. Vision and Pillars
- **Concept (One-Liner):** A one-button 2D arcade game where you control a little hornero that must stay airborne while dodging obstacles.
- **Aesthetic Objective (MDA):** Fast-paced arcade Challenge and Sensation ("one more try" loop).
- **Experience Pillars:**
  1. **Immediate Control:** Single input (`Space` / Left-Click) with instant response.
  2. **Clear Legibility:** The player always knows what is dangerous (obstacles/floor) and where they can pass.
  3. **Seamless Restart:** Dying and restarting takes less than 1 second.

## 2. Core Loop
`Flap (stay airborne)` -> `Pass through obstacle gap` -> `Gain +1 Score` -> `(Increased tension) / Crash -> Game Over -> Restart`

## 3. Mechanics and Rules (MVP)
- **Gravity and Flapping:** A constant force pulls the hornero downward. Each input applies an upward vertical impulse (resetting or compensating for the fall velocity).
- **Obstacles (Pipe Pairs):** They spawn from the right side of the screen and move left at a constant speed. Each pair has a fixed vertical gap whose height (*Y*) varies randomly within playable bounds.
- **Fail Condition:** Colliding with any obstacle or the floor ends the run immediately.
- **Scoring:** Passing through the center of an obstacle pair adds `+1` point, displayed on the HUD.

## 4. Scope (20 Games Challenge)
- **MVP (Required):**
  - 2D world with a fixed floor.
  - Player with constant gravity and flap impulse.
  - Continuous spawning/recycling of obstacle pairs with randomized gap heights.
  - Collision detection (floor and obstacles) + instant restart.
  - On-screen score counter.
- **Stretch Goals (If time allows after MVP):**
  - Audio SFX on scoring and losing.
  - Basic *Game Over* screen displaying the final score.
  - Local *High Score* persistence between sessions.
  - Multi-layered *Parallax Scrolling* background.
