# Práctica 1. Mi primer repositorio en GitHub



##  1. Crea una cuenta en GitHub
Si todavía no tienes una cuenta, accede a https://github.com/ y pulsa Sign up.

**!!! Importante: elige un nombre de usuario adecuado para tu futuro perfil profesional. Podrás utilizar esta cuenta durante todo el ciclo formativo y posteriormente en tu vida laboral.**

![alt text](image-5.png)

##  2. Crea el primer repositorio

Una vez iniciada la sesión, pulsa el símbolo + de la parte superior derecha y selecciona New repository.
También puedes acceder directamente desde https://github.com/new.

¡Muy importante! El nombre del repositorio debe coincidir con tu nombre de usuario seguido de .github.io. Este nombre especial permite crear una web personal en GitHub Pages.

![alt text](image-8.png)

![alt text](image-6.png)

| Campo           | Valor                        |
|-----------------|------------------------------|
| Owner           | Tu usuario de GitHub         |
| Repository name | `tuusuario.github.io`        |
| Description     | Mi primera página web de 1.º DAM |
| Visibility      | Public                       |
| Add README      | Activado                     |
| .gitignore      | Ninguno                      |
| License         | Ninguna                      |

![alt text](image-7.png)


## 3. Crea un nuevo fichero llamado index.html

![alt text](image-9.png)


## 4. Realiza un commit desde github

![alt text](image-10.png)

![alt text](image-11.png)

## 5. Consulta la página web

Consulta la página web: https://tuusuario.github.io

## 6. Investiga: Opciones de github

| Pestaña       | ¿Para qué sirve?                     |
|---------------|--------------------------------------|
| Code          | Consultar los archivos del proyecto  |
| Issues        | Registrar tareas, errores y mejoras  |
| Pull requests | Proponer cambios en el proyecto      |
| Actions       | Automatizar tareas                   |
| Projects      | Organizar el trabajo                 |
| Settings      | Configurar el repositorio            |



## Volvemos al repositorio local creado en la práctica 0 y lo vamos a publicar
Publica el proyecto de biblioteca de la práctica 0 y comprueba que puedes sincronizarlo desde dos copias locales.

## 1. Publicar proyecto p0
Abre Git Bash en el proyecto anterior. Comprueba `git status`, `git branch` y `git log --oneline`. Sitúate en main y confirma cualquier cambio que quieras conservar. Crea en GitHub un repositorio vacío llamado biblioteca-dam, preferiblemente privado si solo lo va a revisar el profesor. Invítale si necesita acceso.

```bash
git remote add origin https://github.com/TU_USUARIO/biblioteca-dam.git
git push -u origin main
```

Si ya tienes origin, comprueba su URL con `git remote -v` antes de continuar. Evidencia: historial en GitHub y remoto configurado.

## 2. Cambio local 
Crea README.md con el título Biblioteca DAM y una descripción. Ejecuta add, commit y push. Comprueba el archivo en GitHub. Captura el resultado.

## 3. Cambio remoto 
Edita README.md desde GitHub y añade una sección de objetivos. Confirma directamente en main para este ejercicio. En local ejecuta:

```bash
git fetch origin
git status
git pull --ff-only
cat README.md
```

Explica qué ha cambiado después de fetch y después de pull.

## 4. Reto autónomo 
Desde una carpeta distinta, clona el repositorio. Añade un archivo normas.txt, confirma y publica. Regresa a la primera copia y sincronízala. Comprueba que ambas tienen el mismo último commit.

## 5. Reflexión 
¿Qué diferencia hay entre commit y push? ¿Qué configura clone automáticamente? ¿Por qué no debes publicar contraseñas?

**Entrega:** URL accesible al profesor (dos repositorios: tuusuario.github.io y biblioteca-dam)y documento con capturas, comandos y respuestas. No incluyas credenciales.
