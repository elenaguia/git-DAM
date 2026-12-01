# Práctica 0. Mis primeros pasos con Git

Modalidad individual  |  Duración orientativa: 2–3 sesiones de 55 minutos

Nombre y apellidos: __________________________________   Fecha: __________

## Tu misión

Vas a desarrollar el menú de una pequeña aplicación de biblioteca. Primero utilizarás un fichero de texto para centrarte en Git, no en la programación. Guardarás versiones, cometerás errores a propósito y probarás mejoras sin alterar la versión estable.

## 1. Preparar el entorno

Crea una carpeta nueva llamada practica0-git y abre Git Bash dentro de ella. Comprueba que Git está instalado e inicializa el repositorio. Usaremos main como nombre de la rama principal.

```bash
git --version
git init
git branch -M main
git config user.name "Tu nombre"
git config user.email "alumno@example.com"
git config --list
git status
```

Sustituye el nombre por el tuyo. La configuración se aplica solo a este repositorio, para no modificar otros proyectos del ordenador. No necesitas una cuenta de GitHub.

## 2. Crear tu primera versión

Con un editor de texto crea menu.txt dentro de la carpeta. Guarda exactamente estas líneas:

```text
BIBLIOTECA DAM
1. Consultar libros
0. Salir
```

Ejecuta los comandos de uno en uno. Observa el estado antes y después de preparar y confirmar los cambios.

```bash
git status
git add menu.txt
git status
git commit -m "V1: crear menu inicial"
git status
```

Evidencia E1. Captura los estados antes y después de git add y tras el commit. Explica qué diferencia hay entre guardar el archivo, prepararlo y confirmar los cambios.

## Bloque 2 · Historial y recuperación

## 3. Crear una segunda versión

Añade la línea «2. Buscar libro» justo antes de «0. Salir». Guarda el archivo y ejecuta:

```bash
git diff
git add menu.txt
git commit -m "V2: anadir busqueda"
git log --oneline
```

Evidencia E2. Captura el diff y el historial. Anota los identificadores de V1 y V2. ¿Qué significan los símbolos + y - en git diff?

## 4. Deshacer un error sin commit

Cambia la cabecera por «ERROR DE PRUEBA» y guarda. Ejecuta git add menu.txt. Imagina que te arrepientes antes de confirmar el cambio.

```bash
git status
git restore --staged menu.txt
git status
git diff
```

Comprueba que el error sigue en el archivo, aunque ya no está preparado. Ahora descarta esa modificación deliberada:

```bash
git restore menu.txt
git status
```

Atención: restore descarta cambios no preparados del archivo. Aquí recupera V2 porque antes hemos retirado el cambio del área de preparación. No lo uses sobre trabajo que quieras conservar.

Evidencia E3. Captura el estado tras restore --staged y tras restore. Explica la diferencia entre ambos comandos.

## 5. Viajar a una versión anterior

Con el repositorio limpio, consulta el historial. Sustituye HASH_V1 por el identificador real de V1 (sin comillas).

```bash
git log --oneline
git switch --detach HASH_V1
cat menu.txt
git switch main
cat menu.txt
```

Al visitar V1, HEAD queda separado de la rama (detached HEAD). Solo vamos a observar: no edites ni hagas commits en ese estado. Al volver a main recuperarás V2.

Evidencia E4. Captura el contenido en V1 y en main. ¿Se ha borrado algún commit?

## Bloque 3 · Ramas y fusión

## 6. Probar una mejora sin alterar main

Desde main, crea una rama llamada prestamos. Comprueba cuál está activa (marcada con *).

```bash
git branch prestamos
git branch
git switch prestamos
git branch
```

En prestamos, añade «3. Prestar libro» antes de «0. Salir». Guarda y confirma el cambio.

```bash
git add menu.txt
git commit -m "V3: incorporar prestamos"
git switch main
cat menu.txt
git switch prestamos
cat menu.txt
```

Evidencia E5. Captura el listado de ramas y el contenido del menú en cada una. ¿Por qué la opción de préstamos no aparece todavía en main?

## 7. Fusionar la mejora

La mejora funciona y queremos incorporarla a la versión estable. Sitúate en la rama que debe recibir los cambios y realiza la fusión.

```bash
git switch main
git merge prestamos
git log --oneline --graph --all
git status
```

Comprueba que main contiene las opciones de consulta, búsqueda y préstamo. Git puede realizar una fusión fast-forward: main avanza hasta el último commit de prestamos sin crear un commit de fusión adicional.

Evidencia E6. Captura el historial y el menú final. Explica por qué era necesario cambiar a main antes de fusionar.

## 8. Reto autónomo: una nueva funcionalidad

Sin copiar una secuencia completa de comandos, crea desde main una rama llamada devoluciones. Añade «4. Devolver libro» al menú, confirma el cambio, verifica que main no lo contiene y fusiona la rama. Conserva las dos ramas creadas.

Evidencia E7. Escribe los comandos que has utilizado y aporta una captura del historial final y del contenido de menu.txt.

## Bloque 4 · Ampliación y entrega

## 9. Ampliación: resolver un conflicto (opcional)

Desde main crea una rama llamada titulo. En ella cambia la primera línea por «BIBLIOTECA DIGITAL» y confirma el cambio. Regresa a main y cambia esa misma línea por «BIBLIOTECA 1 DAM». Confirma también ese cambio. Intenta fusionar titulo en main.

```bash
git switch main
git merge titulo
git status
```

Abre menu.txt. Localiza las marcas <<<<<<<, ======= y >>>>>>>. Decide una cabecera definitiva, elimina las marcas y conserva todas las opciones del menú. Guarda, prepara y confirma la resolución.

```bash
git add menu.txt
git commit -m "Resolver conflicto de titulo"
git status
```

Evidencia E8 (opcional). Captura el conflicto y el resultado. Explica por qué Git necesitó tu intervención.

## 10. Preguntas de reflexión

• ¿Qué diferencia existe entre Git y GitHub?

• ¿Qué es el staging area y para qué sirve?

• ¿Qué diferencia hay entre recuperar un archivo modificado y visitar un commit antiguo?

• ¿Qué ventaja tiene desarrollar una funcionalidad en una rama?

• ¿Qué comando usarías para saber en qué rama estás y si quedan cambios pendientes?

## Entrega y comprobación

Entrega un ZIP de la carpeta practica0-git (incluida la carpeta oculta .git) y un documento con las evidencias E1–E7, los comandos del reto y las respuestas. Si realizas la ampliación, incluye E8. No incluyas contraseñas ni datos privados.

Antes de comprimir, verifica que estás en main, que git status indica un directorio de trabajo limpio y que el menú incluye las cuatro opciones y Salir.

## Criterios de evaluación (10 puntos)

Configuración y commits: 2 · Historial y recuperación: 3 · Ramas y fusión: 3 · Reto autónomo y reflexión: 2.

Material de apoyo: GIT y GITHUB, diapositivas 5, 8–17, 34–37 y 44–46. La visita a un commit por hash y el conflicto son ampliaciones prácticas de esos contenidos.

!!! tip "Atajo moderno"
    En el reto de devoluciones puedes utilizar `git switch -c devoluciones` en lugar de crear la rama y cambiar a ella por separado.

[Descargar práctica original en Word](Practica_0_Git_1DAM.docx) (utiliza comandos tradicionales).
