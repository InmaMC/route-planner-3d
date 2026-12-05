# Route Planner 3D

A small 3D route planner. You place nodes in a 3D scene, connect them with weighted edges, and the app finds the shortest route and draws it.

## Architecture

```
src/core/     graph, math, commands   → TypeScript logic 
src/engine/   cameras, scene, input   → everything three.js
src/ioc/                              → wiring (dependency injection)
src/ui/                               → React components
```

**Rule:** `core` never imports from `engine` or `ui`. Dependencies point one way only:
ui > engine > core.