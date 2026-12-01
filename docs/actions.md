# 5. GitHub Actions e integración continua

GitHub Actions ejecuta tareas automáticamente cuando ocurre un evento. Por ejemplo, al hacer push o abrir una PR, puede compilar y probar un programa. La integración continua (CI) ayuda a detectar errores pronto; no garantiza que el programa sea perfecto.

| Concepto | Significado |
|---|---|
| Workflow | Automatización definida en YAML dentro de .github/workflows |
| Evento | Disparador: push, pull_request o workflow_dispatch |
| Job | Conjunto de pasos ejecutado en un runner |
| Runner | Máquina que ejecuta el job |
| Step | Paso que ejecuta un comando (run) o una acción reutilizable (uses) |

```mermaid
flowchart LR
    A[Push o PR] --> B[Runner]
    B --> C[Compilar]
    C --> D[Ejecutar pruebas]
    D --> E[Resultado]
```

## Ejemplo de CI con Java sin Maven
Archivo `.github/workflows/ci.yml`:

```yaml
name: CI Java
on: [push, pull_request, workflow_dispatch]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - name: Compilar
        run: javac Calculadora.java PruebaCalculadora.java
      - name: Probar
        run: java PruebaCalculadora
```

YAML usa espacios para indentar, no tabuladores. `checkout` descarga el código en el runner; setup-java instala el JDK. Un comando que termina con código distinto de cero hace fallar el paso.

En Actions puedes consultar cada ejecución, sus jobs y logs. No confundas CI (comprobar) con despliegue (publicar). La web de estos apuntes usa un workflow de despliegue a GitHub Pages; en la práctica crearemos uno de comprobación.

!!! warning "Seguridad y consumo"
    No incluyas secretos en YAML. Usa permisos mínimos y no ejecutes código desconocido con credenciales. Las cuotas dependen del plan y del tipo de repositorio.

[Ir a la práctica 5](practica-5.md)
