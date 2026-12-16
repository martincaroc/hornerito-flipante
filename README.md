# Hornerito Flipante

Clon de *Flappy Bird* desarrollado en **Godot 4** como primer proyecto del [20 Games Challenge](https://20gameschallenge.org/). El objetivo del proyecto es practicar arquitectura básica en Godot, control de versiones con Git y documentación técnica modular.

## Cómo jugar

- **Objetivo:** Mantener al hornerito en vuelo esquivando los obstáculos el mayor tiempo posible para sumar puntos.
- **Controles:**
  - `Espacio` / `Clic izquierdo`: Aletear (impulso vertical).
  - `R`: Reiniciar partida *(tras Game Over)*.

## Stack técnico

- **Motor:** Godot 4.x
- **Lenguaje:** GDScript
- **Estado:** En desarrollo

## Estructura del proyecto

```text
hornerito-flipante/
├── docs/               # Documentación de diseño y especificaciones técnicas
│   ├── design.md       # Ficha de diseño (pilares, core loop y reglas)
│   └── tech_brief.md   # Decisiones técnicas, arquitectura de escenas y límites
├── scenes/             # Escenas del juego (.tscn)
├── scripts/            # Lógica en GDScript (.gd)
├── assets/             # Sprites, fuentes y audio
├── project.godot
└── README.md
