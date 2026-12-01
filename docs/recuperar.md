# Recuperar versiones

## Quitar un cambio del staging

```bash
git restore --staged hola.txt
```

Conserva las modificaciones en el archivo. Alternativa tradicional: `git reset hola.txt`.

## Descartar modificaciones no preparadas

```bash
git restore hola.txt
```

Recupera el contenido del staging (normalmente el último commit si no hay cambios preparados). Alternativa: `git checkout -- hola.txt`.

!!! warning "Atención"
    Este comando descarta modificaciones no preparadas. Úsalo solo cuando no quieras conservarlas.

## Visitar un commit antiguo

Con el repositorio limpio, ejecuta `git log --oneline`, copia un hash real y sustituye HASH:

```bash
git switch --detach HASH
cat hola.txt
git switch main
```

En detached HEAD puedes observar una versión antigua sin mover la rama. No hagas commits durante esta actividad. Alternativa: `git checkout HASH`.

## Recuperar un archivo de una versión antigua

```bash
git restore --source=HASH hola.txt
git add hola.txt
git commit -m "Recuperar contenido anterior"
```

## Deshacer un commit sin borrar el historial

Con el repositorio limpio y un último commit ordinario que quieras deshacer:

```bash
git revert --no-edit HEAD
```

Crea un nuevo commit que invierte los cambios. No confundir con visitar un commit. Dejamos `reset --hard` para más adelante.
