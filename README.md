# Juego de Naves en Consola — Actividad 8 (POO en C++)

**Materia:** Laboratorio de Programación (LPR) — 5° año  
**Institución:** E.E.S.T. N° 999 "Österreichische Schule der Nationalökonomie" — Vicente López  
**Estudiante:** Dante Iglesias  
**Versión:** v1.0.0

Simulador de combate espacial en consola written en C++ usando clases, objetos,constructores y encapsulamiento. La clase `Nave` concentra sus datos (posición, vidas y puntos) como atributos privados y expone métodos públicos como "puertas controladas" (`mover`, `pintar`, `reducirVida`, `sumarPuntos`).

## Controles

| Tecla | Acción |
| :---- | :---- |
| `W` / `A` / `S` / `D` | Mover la nave (arriba / izquierda / abajo / derecha) |
| `ESPACIO` | Disparar |

Al iniciar se pide **Nombre y Apellido**, que se muestra en el HUD junto con vidas, puntaje y récord.

## Funcionalidad extra implementada

**Sistema de puntaje y récord persistente.** Cada asteroide destruido suma 10 puntos. El HUD muestra `PUNTAJE` y `RECORD` en tiempo real; el récord se guarda en `record_puntaje.txt` (excluido del repositorio por `.gitignore`) y se recupera automáticamente en la siguiente partida.

## Estructura del repositorio

```text
juegodenaves/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── CHANGELOG.md
├── .github/workflows/sync-gitlab.yml   # Espejo automático GitHub → GitLab
├── src/
│   └── main.cpp
├── capturas/
│   └── combate_consola.png
└── docs/
    └── manuales/
```

La documentación formal está incluida en `docs/`:

- `docs/InformeEEST1_LPR2026_ACT08_G03_v1.0.0.pdf` — informe APA v7 (Introducción, Desarrollo, Conclusión y Referencias), con el cuestionario técnico y la aclaración de que la actividad se realizó de forma individual.
- `docs/manuales/manual_programador_v1.0.0.pdf` — arquitectura, compilación, clases y solución de problemas.
- `docs/manuales/manual_usuario_v1.0.0.pdf` — controles, HUD, puntaje y uso del juego.

## Compilación y ejecución

Con MinGW-w64 (g++):

```powershell
g++ -std=c++17 -Wall -Wextra -O2 -static -static-libgcc -static-libstdc++ src/main.cpp -o juegodenaves.exe
.\juegodenaves.exe
```

Los flags `-static` son importantes: hacen que el `.exe` incluya `libstdc++` y no dependa de los DLL de MinGW en el PATH (si no, Windows muestra *"No se puede continuar con la ejecución del código porque no se encontró libstdc++-6.dll"*).

El código usa `windows.h` y `conio.h`, por lo que requiere Windows.

## Sincronización con GitLab

La sincronización se hace manualmente, sin workflow:

```powershell
git remote add gitlab https://gitlab.com/TU-USUARIO/juegodenaves.git
git push gitlab main
```

El push a GitHub se hace con tus credenciales; el push a GitLab se ejecuta con tu token/cuenta de GitLab.

## Enlaces

- GitHub: *pendiente de URL*
- GitLab: *pendiente de URL*
