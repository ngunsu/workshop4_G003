# Taller Evaluado 03 - Optimizacion de Imagen Docker

## Resumen
Se optimizo la imagen Docker de la API Flask usando una estrategia multi-stage con `python:3.12-alpine`, instalacion de dependencias con `uv` y mejor orden de capas para aprovechar cache.

## Tamano de imagen (antes vs despues)
- Antes de optimizar: **168 MB** (`taller-evaluado:alpine`)
- Despues de optimizar: **77.7 MB** (`taller-evaluado:optimized`)

Reduccion aproximada: **53.75%**.
