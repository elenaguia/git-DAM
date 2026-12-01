# Práctica 2. Trabajo colaborativo y ramas

**Parejas · 2 sesiones de 55 minutos · 10 puntos**

## 1. Preparar el equipo (2 puntos)
A crea un repositorio nuevo biblioteca-equipo con README y un archivo menu.txt que contiene `BIBLIOTECA DAM`. Invita a B como colaborador. Ambos clonan el repositorio y comprueban main y origin. Anotad quién es A y quién es B.

## 2. Trabajar en paralelo (3 puntos)
A crea `feature/prestamos` y un archivo prestamos.txt con dos normas de préstamo. B crea `feature/devoluciones` y devoluciones.txt con dos normas de devolución. Cada uno utiliza:

```bash
git switch main
git pull --ff-only
git switch -c feature/NOMBRE
# Crear el archivo correspondiente
git add .
git commit -m "Añadir funcionalidad"
git push -u origin feature/NOMBRE
```

Sustituid NOMBRE. Cada persona comprueba que su archivo no está en main y que la rama aparece en GitHub.

## 3. Integrar (2 puntos)
Solo A integra ambas ramas; B no modifica main durante este paso.

```bash
git switch main
git pull --ff-only
git fetch origin
git merge origin/feature/prestamos
git merge origin/feature/devoluciones
git push origin main
```

B actualiza main con pull --ff-only. Ambos comprueban los dos archivos.

## 4. Conflicto controlado (2 puntos)
Desde main actualizada, A crea `conflicto-a` y cambia la única línea de menu.txt por `BIBLIOTECA ESCOLAR`. B crea `conflicto-b` y la cambia por `BIBLIOTECA DIGITAL`. Ambos hacen commit y push de sus ramas. A vuelve a main, ejecuta fetch, fusiona origin/conflicto-a y después origin/conflicto-b. Observa el conflicto con status. Acordad el texto final `BIBLIOTECA DIGITAL ESCOLAR`, eliminad marcadores, preparad menu.txt, haced commit y push. B actualiza main.

## 5. Reflexión (1 punto)
Explicad origin/main, fetch y por qué se produjo el conflicto. Cada integrante entrega sus propios comandos, capturas de ramas, conflicto e historial final (`git log --oneline --graph --all`) y URL compartida.
