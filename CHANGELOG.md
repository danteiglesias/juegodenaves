# Changelog

Todas las versiones destacadas de este proyecto se documentan en este archivo.

## [v1.0.0] - 2026-11-26

### Agregado

- Estructura obligatoria del repositorio: `.gitattributes`, `.gitignore`, `LICENSE`, `README.md`, `CHANGELOG.md`, `src/` y `capturas/`.
- `src/main.cpp` con el motor base de la Actividad 8: clases `Nave`, `Asteroide` y `Bala`, controles WASD, disparo con ESPACIO, colisiones y HUD con el nombre del piloto.
- Funcionalidad extra: sistema de puntaje (+10 por asteroide destruido) y récord persistente en `record_puntaje.txt`.
- Build estático (`-static -static-libgcc -static-libstdc++`) para que el ejecutable no dependa de `libstdc++-6.dll` ni de otros DLL de MinGW.
- Captura de evidencia `capturas/combate_consola.png`.
- Copia de respaldo del workflow de sincronización guardada fuera del repositorio; GitLab se sincroniza manualmente.
- Documentación formal: informe APA v7 con los cuatro títulos exigidos, cuestionario técnico, referencias y registro de que la actividad fue individual; manual del programador y manual del usuario.

### Cambiado

- Encapsulamiento reforzado: el constructor de `Nave` rechaza vidas negativas y `reducirVida()` nunca baja de cero.
- Se liberan los asteroides reemplazados para evitar fugas de memoria.
- Estructura ajustada exactamente a la consigna: `docs/` con los tres archivos PDF (placeholders vacíos, sin contenido de documentación) y sin `.gitkeep` ni `.github/`.
- El `.md` de la actividad se movió fuera del repositorio por no figurar en la estructura obligatoria.
