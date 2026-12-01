# 4. Fork y contribuciones

Un fork es un repositorio vinculado al original que puedes modificar con tus propios permisos. Clone descarga un repositorio al ordenador; branch crea una línea de desarrollo dentro de un repositorio.

```mermaid
flowchart TD
    A[Repositorio original] -->|Fork| B[Mi fork en GitHub]
    B -->|Clone| C[Mi ordenador]
    C -->|Push| B
    B -->|Pull Request| A
```

## Configurar los dos remotos
Tras hacer Fork en GitHub, clona tu copia y entra en su carpeta:

```bash
git clone https://github.com/TU_USUARIO/catalogo-dam.git
cd catalogo-dam
git remote add upstream https://github.com/PROFESOR/catalogo-dam.git
git remote -v
```

origin apunta a tu fork; upstream al original. Sustituye ambos usuarios por los reales.

## Mantener el fork actualizado
Con main local limpia y sin commits propios exclusivos:

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main
```

Crea una rama de trabajo, realiza commits y haz push a origin. En GitHub abre una PR entre tu rama del fork y main del repositorio original. Comprueba cuidadosamente el repositorio base y el repositorio de origen.

!!! note "Permisos"
    No necesitas permiso de escritura en el original para proponer cambios en un repositorio público que admite forks. El mantenedor decide si acepta la contribución. Los repositorios privados pueden tener restricciones.

[Ir a la práctica 4](practica-4.md)
