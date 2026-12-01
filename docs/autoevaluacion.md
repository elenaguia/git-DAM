# Autoevaluación

Intenta responder antes de desplegar cada solución.

??? question "1. ¿Guardar un archivo crea un commit?"
    No. Debes preparar los cambios con `git add` y confirmarlos con `git commit`.

??? question "2. ¿Cómo saco un fichero del staging sin perder cambios?"
    `git restore --staged menu.txt`.

??? question "3. ¿Cómo visito una versión antigua sin mover main?"
    `git switch --detach HASH`, con un hash real y el repositorio limpio.

??? question "4. ¿Cómo creo una rama y me sitúo en ella?"
    `git switch -c pruebas`.

??? question "5. ¿Cómo integro pruebas en main?"
    Primero `git switch main`, después `git merge pruebas`.

??? question "6. ¿Cómo deshago el último commit conservando el historial?"
    `git revert HEAD`.

??? question "7. ¿Qué significa un conflicto?"
    Git no puede combinar automáticamente ciertos cambios y necesita que decidas el resultado.
