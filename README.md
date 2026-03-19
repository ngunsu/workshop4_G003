# workshop4_G003

# Taller 3

## antes de optimizar 
```
IMAGE                         ID             DISK USAGE   CONTENT SIZE   EXTRA
taller3-eval:latest           139d25f715b0        324MB         94.9MB
```

## optimizado 
```
IMAGE                         ID             DISK USAGE   CONTENT SIZE   EXTRA
taller3-eval:latest           dc56c1444435        173MB         45.9MB
```
- Se cambió la base a python:3.12-alpine
- Se combinaron pasos de instalación en una sola capa
- Se eliminó caché de pip para reducir tamaño
- Imagen final: 173MB (cumple requisito <200MB)

