# Práctica 1. Mi primer repositorio en GitHub

**Individual · 55–110 minutos · 10 puntos**

## Misión
Publica el proyecto de biblioteca de la práctica 0 y comprueba que puedes sincronizarlo desde dos copias locales.

## 1. Publicar (3 puntos)
Abre Git Bash en el proyecto anterior. Comprueba `git status`, `git branch` y `git log --oneline`. Sitúate en main y confirma cualquier cambio que quieras conservar. Crea en GitHub un repositorio vacío llamado biblioteca-dam, preferiblemente privado si solo lo va a revisar el profesor. Invítale si necesita acceso.

```bash
git remote add origin https://github.com/TU_USUARIO/biblioteca-dam.git
git push -u origin main
```

Si ya tienes origin, comprueba su URL con `git remote -v` antes de continuar. Evidencia: historial en GitHub y remoto configurado.

## 2. Cambio local (2 puntos)
Crea README.md con el título Biblioteca DAM y una descripción. Ejecuta add, commit y push. Comprueba el archivo en GitHub. Captura el resultado.

## 3. Cambio remoto (2 puntos)
Edita README.md desde GitHub y añade una sección de objetivos. Confirma directamente en main para este ejercicio. En local ejecuta:

```bash
git fetch origin
git status
git pull --ff-only
cat README.md
```

Explica qué ha cambiado después de fetch y después de pull.

## 4. Reto autónomo (2 puntos)
Desde una carpeta distinta, clona el repositorio. Añade un archivo normas.txt, confirma y publica. Regresa a la primera copia y sincronízala. Comprueba que ambas tienen el mismo último commit.

## 5. Reflexión (1 punto)
¿Qué diferencia hay entre commit y push? ¿Qué configura clone automáticamente? ¿Por qué no debes publicar contraseñas?

**Entrega:** URL accesible al profesor y documento con capturas, comandos y respuestas. No incluyas credenciales.
