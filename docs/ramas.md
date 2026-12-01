# Ramas y fusiones

Una rama es una referencia móvil a un commit. Permite desarrollar funcionalidades sin modificar la referencia de la rama estable.

## Crear y cambiar de rama

```bash
git branch desarrollo
git switch desarrollo
```

O bien (no ejecutes ambas opciones para el mismo nombre):

```bash
git switch -c desarrollo
```

`git branch` lista las ramas; el asterisco identifica la activa. `git checkout -b desarrollo` es la alternativa tradicional al atajo moderno.

Edita `hola.txt`, guarda y confirma los cambios en desarrollo:

```bash
git add hola.txt
git commit -m "Nueva funcionalidad"
git switch main
```

Comprueba que main conserva su versión. Integra la mejora:

```bash
git merge desarrollo
git log --oneline --graph --all
```

Si main no avanzó desde que creaste la rama, Git puede realizar una fusión fast-forward. Si ambas ramas avanzaron, puede necesitar un commit de fusión.

```mermaid
flowchart LR
 A((C1)) --> B((C2))
 B --> C((C3 main))
 B --> D((C4 desarrollo))
 C --> E((Fusión))
 D --> E
```

La figura representa una fusión de ramas divergentes. `git branch -d desarrollo` permite eliminar la rama ya fusionada cuando no estés situado en ella.
