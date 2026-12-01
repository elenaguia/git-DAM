# Chuleta de Git

| Acción | Comando recomendado | Alternativa tradicional |
|---|---|---|
| Inicializar | `git init` | — |
| Estado | `git status` | — |
| Preparar | `git add archivo` | — |
| Confirmar | `git commit -m "Mensaje"` | — |
| Historial | `git log --oneline` | — |
| Ver cambios | `git diff` | — |
| Ver staging | `git diff --staged` | — |
| Retirar del staging | `git restore --staged archivo` | `git reset archivo` |
| Descartar cambios no preparados | `git restore archivo` | `git checkout -- archivo` |
| Visitar commit | `git switch --detach HASH` | `git checkout HASH` |
| Listar ramas | `git branch` | — |
| Crear rama | `git branch nombre` | — |
| Cambiar rama | `git switch nombre` | `git checkout nombre` |
| Crear y cambiar | `git switch -c nombre` | `git checkout -b nombre` |
| Fusionar | `git merge nombre` | — |
| Deshacer commit | `git revert HEAD` | — |
| Historial gráfico | `git log --oneline --graph --all` | — |

Sustituye los nombres de ejemplo por los reales. `switch` y `restore` requieren Git 2.23 o posterior.

## Recursos

- [Documentación de Git en español](https://git-scm.com/book/es/v2)
- [Learn Git Branching](https://learngitbranching.js.org/?locale=es_ES)
