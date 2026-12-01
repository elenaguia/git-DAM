# Manual Git · 1.º DAM

## Vista previa local

Instala Python 3 y ejecuta desde esta carpeta:

```bash
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Abre http://127.0.0.1:8000. Para publicar, crea un repositorio GitHub, sube todos los archivos (incluida .github), usa la rama main y selecciona Settings > Pages > Source > GitHub Actions. Ejecuta el workflow Publicar manual desde Actions si no se inicia automáticamente.

Edita los Markdown de docs/ y el menú de mkdocs.yml. No subas site/.
