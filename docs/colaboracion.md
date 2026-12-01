# 2. Trabajo colaborativo y ramas remotas

Un repositorio compartido permite que varias personas trabajen en paralelo. El propietario invita a colaboradores desde Settings → Collaborators; cada persona acepta la invitación y clona el repositorio.

## Ramas locales y remotas
`main` es una rama local; `origin/main` representa el último estado conocido de main en el remoto. `git fetch origin` actualiza esa referencia. No cambia tus archivos.

```bash
git switch main
git pull --ff-only
git switch -c feature/prestamos
# Edita y guarda tus archivos
git add prestamos.txt
git commit -m "Añadir prestamos"
git push -u origin feature/prestamos
```

| Comando | Función |
|---|---|
| `git branch -a` | Ver ramas locales y referencias remotas |
| `git fetch origin` | Actualizar referencias remotas |
| `git switch --track origin/feature/prestamos` | Crear rama local que sigue la remota (si no existe) |
| `git merge feature/prestamos` | Integrar una rama local en la actual |

## Integración y conflictos
Antes de integrar, comprueba `git status`. Coordina quién integra en main. Si dos personas cambian la misma línea de forma incompatible, Git puede pedir una resolución manual. Edita el archivo, elimina los marcadores, conserva el contenido acordado y ejecuta `git add archivo` y `git commit -m "Resolver conflicto"`. Si necesitas cancelar una fusión en curso, usa `git merge --abort` (comienza siempre con el directorio limpio).

!!! warning "Push rechazado"
    No uses push --force para resolverlo. Ejecuta fetch, inspecciona el historial con git log --oneline --graph --all y coordina la integración con tu equipo. Si pull --ff-only falla, hay divergencia que requiere una decisión.

[Ir a la práctica 2](practica-2.md)
