# Hornerito Flipante - Tech Brief

## 1. Stack and Target Platform
- **Engine:** Godot 4.8.stable.mono (2D)
- **Language:** GDScript (following the official *GDScript Style Guide*)
- **Target Platform:** PC (vertical arcade base resolution, e.g., `480x854` or `540x960` with `canvas_items` stretch mode)
- **Performance Target:** Stable 60 FPS

## 2. Scene Architecture and Responsibilities
- **`Main` (`main.tscn`):** Orchestrator for game state (`PLAYING`, `GAME_OVER`), score tracking, HUD updates, and obstacle management.
- **`Player` (`player.tscn`):** `CharacterBody2D` (or `RigidBody2D`) responsible solely for vertical physics and flap input. Emits a `died` signal on collision.
- **`ObstaclePair` (`obstacle_pair.tscn`):** A pair of obstacles (`Area2D` or `StaticBody2D`) plus an invisible center `Area2D` to detect when the player passes through and emit a `scored` signal.
- **`HUD` (`hud.tscn`):** `CanvasLayer` displaying the current score (and the *Game Over* screen as a stretch goal).

## 3. Patterns and Technical Decisions
- **Fixed Physics Step (`_physics_process(delta)`):** All gravity, movement, and impulse logic runs on Godot's fixed timestep so physics behave identically on 60Hz and 144Hz monitors.
- **Decoupling with Signals (*Observer Pattern*):** `Player` and `ObstaclePair` do not modify the score or reload the scene directly; they emit signals (`died`, `scored`) that `Main` listens to.
- **Obstacle Recycling (*Simplified Object Pool*):** Instead of infinitely instantiating and freeing obstacle pairs, we keep a fixed pool (e.g., 3 or 4 pairs) that reposition back to the right edge with a new random gap height once they exit on the left.

## 4. Technical Budgets and Risks
- **Active Object Budget:** Maximum of 4 obstacle pairs in memory simultaneously.
- **Primary Risk — Impossible Gaps:** If the random gap height jumps from one extreme to the other between consecutive obstacles, the player won't have enough time to ascend or fall. *Mitigation:* Clamp the maximum *Y* delta relative to the previous obstacle.
- **Secondary Risk — Unfair Hitbox:** Use collision shapes slightly smaller than the hornero's visual sprite (*forgiving hitbox*) to avoid player frustration.
