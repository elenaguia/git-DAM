# Fundamentos de Git

Git es un sistema de control de versiones creado por Linus Torvalds. Permite conservar el historial de cambios de un conjunto de archivos y recuperar versiones registradas.

Imagina que tienes `ProgramaFinal.java`, `ProgramaFinal2.java` y `ProgramaFinalBueno.java`. Git permite mantener un único archivo y registrar su evolución mediante commits.

## Git no es GitHub

Git funciona en tu ordenador. GitHub aloja repositorios y facilita la colaboración. En esta unidad no necesitas cuenta ni conexión a GitHub.

## Las tres zonas de trabajo

```mermaid
flowchart LR
 A[Directorio de trabajo] -->|git add| B[Staging area]
 B -->|git commit| C[Repositorio local]
```

| Zona | Función |
|---|---|
| Directorio de trabajo | Archivos que editas |
| Staging area | Cambios preparados para el siguiente commit |
| Repositorio local | Historial de commits |

!!! note "Guardar no es confirmar"
    Guardar en el editor modifica un archivo. `git add` prepara su contenido. `git commit` registra lo preparado en el historial.

Un commit tiene un identificador (hash), autor, fecha y mensaje. HEAD indica la posición actual en el historial, normalmente a través de la rama activa.
