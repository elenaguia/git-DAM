# Conflictos

Un conflicto puede ocurrir cuando dos ramas cambian de manera incompatible la misma parte de un archivo.

```text
<<<<<<< HEAD
BIBLIOTECA 1 DAM
=======
BIBLIOTECA DIGITAL
>>>>>>> titulo
```

Git necesita que decidas el contenido final. Edita el archivo, elimina las marcas y conserva el contenido correcto.

```bash
git status
git add menu.txt
git commit -m "Resolver conflicto"
git status
```

Si necesitas cancelar una fusión en curso, puedes usar `git merge --abort`. Empieza siempre con el directorio limpio.

Practica con la ampliación opcional de la [práctica 0](practica-0.md).
