# 1. GitHub y repositorios remotos

## De Git local a GitHub
Git registra versiones en tu ordenador. GitHub aloja repositorios y facilita compartirlos. Un commit local no aparece en GitHub hasta que lo envías.

```mermaid
flowchart LR
    A[Archivos] -->|add| B[Staging]
    B -->|commit| C[Git local]
    C -->|push| D[GitHub]
    D -->|pull| C
```

## Crear o descargar un repositorio
Si ya tienes un proyecto local, crea en GitHub un repositorio vacío (sin README ni licencia). Desde el proyecto, con al menos un commit:

```bash
git remote add origin https://github.com/TU_USUARIO/biblioteca-dam.git
git remote -v
git push -u origin main
```

`origin` es un nombre convencional para el remoto; `-u` establece la rama de seguimiento. Sustituye TU_USUARIO por tu cuenta. Si origin ya existe, consulta su URL antes de cambiarla.

Si el proyecto ya existe en GitHub, utiliza `git clone URL` desde la carpeta que contendrá el proyecto. Clone crea una carpeta, descarga el historial y configura origin. No necesitas ejecutar init dentro de ella.

## Sincronización

| Comando | Función |
|---|---|
| `git remote -v` | Consultar remotos |
| `git clone URL` | Descargar un repositorio |
| `git push` | Enviar commits locales |
| `git fetch origin` | Actualizar referencias remotas sin integrar cambios |
| `git pull --ff-only` | Descargar e integrar si no hay divergencia |

!!! warning "Seguridad"
    No subas contraseñas, tokens ni datos personales. Usa repositorios privados cuando corresponda. Para HTTPS, autentícate mediante el gestor de credenciales o el navegador; no uses la contraseña de GitHub como contraseña de Git.

??? question "¿Guardar un archivo lo publica?"
    No. Debes preparar, confirmar y enviar los cambios.

[Ir a la práctica 1](practica-1.md)
