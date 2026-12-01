# 3. Pull Request y revisión de código

Una Pull Request (PR) es una propuesta para integrar cambios de una rama en otra. No es lo mismo que git pull: la PR permite conversar, revisar diferencias y decidir si se integran.

```mermaid
flowchart LR
    A[Issue] --> B[Rama]
    B --> C[Commit y push]
    C --> D[Pull Request]
    D --> E[Revision]
    E --> F[Merge]
```

## Flujo de trabajo
Una Issue describe una tarea y sus criterios de aceptación. Crea una rama desde main actualizada, desarrolla y publica la rama. En GitHub abre Pull requests → New pull request. Selecciona base: main y compare: tu rama. Escribe qué has cambiado, cómo lo has comprobado y, si procede, `Closes #NUMERO` para cerrar la issue al integrar en la rama predeterminada.

El revisor entra en Files changed y comprueba legibilidad, requisitos y errores. Puede comentar, aprobar o solicitar cambios. El autor corrige en la misma rama y hace push: la PR se actualiza automáticamente.

## Integración
Cuando esté aprobada y las comprobaciones sean correctas, una persona autorizada realiza Merge pull request. Después, cada integrante actualiza su main local con `git switch main` y `git pull --ff-only`.

!!! tip "Norma de equipo"
    No integrar tu propia PR sin revisión. La protección de ramas puede imponer esta regla según el plan y visibilidad del repositorio; si no está disponible, aplicadla como acuerdo de clase.

??? question "¿Hace falta abrir otra PR al corregir?"
    No, basta con enviar nuevos commits a la misma rama de origen.

[Ir a la práctica 3](practica-3.md)
