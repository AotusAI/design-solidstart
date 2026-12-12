---
name: SolidStart and Solid design rules
description: SolidStart and Solid design edit rules. Use when editing SolidStart and Solid source from Design Mode or for design changes in that stack.
trigger: manual
---
# SolidStart and Solid: Design Mode edit rules

Solid. Click to source uses the solid-devtools locator (add @solid-devtools/vite with locator enabled to the Vite config in dev).
Components run once: keep signals (createSignal) and their getter calls (count()) intact; use class= (or classList) for styles, not className.
SolidStart routes are files in src/routes/.
