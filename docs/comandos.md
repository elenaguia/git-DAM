# Primeros comandos

Abre Git Bash dentro de una carpeta nueva.

```bash
git --version
git init
git branch -M main
git config user.name "Tu nombre"
git config user.email "alumno@example.com"
git config --list
```

La configuración sin `--global` afecta solo al repositorio actual; con `--global` se aplica al usuario del ordenador.

Crea `hola.txt` con un editor y guarda una línea de texto.

```bash
git status
git add hola.txt
git diff --staged
git commit -m "Crear saludo inicial"
git status
```

Modifica el archivo y consulta `git diff` antes de preparar los cambios. Después crea un segundo commit.

```bash
git diff
git add hola.txt
git commit -m "Mejorar saludo"
git log --oneline
```

`git diff` muestra cambios no preparados; `git diff --staged`, los preparados. `git log --oneline` muestra los commits en formato resumido. Si `git log` abre un visor, pulsa `q` para salir.

!!! question "Piensa"
    ¿Aparece una nueva versión en el historial solamente por guardar el archivo?
