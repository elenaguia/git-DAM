# Práctica 4. Fork y contribuciones

**Individual · 1–2 sesiones · 10 puntos**

## Preparación del profesor
Crea un repositorio público catalogo-dam con rama main, README y carpeta libros (puede contener ejemplo.md). Incluye instrucciones de contribución y evita datos personales. No concedas permisos de escritura al alumnado. Facilita la URL. Cada estudiante usará un identificador de clase acordado, no datos personales.

## 1. Fork y clone (3 puntos)
Haz Fork desde el repositorio original. Clona tu fork, entra en la carpeta y configura upstream según [la teoría](fork.md). Captura `git remote -v` y explica ambos remotos.

## 2. Contribuir (3 puntos)
Actualiza main desde upstream siguiendo la teoría. Crea `aporte/ID` con tu identificador. Añade `libros/ID.md` con título de un libro, autor y una breve recomendación escrita por ti. Haz commit y push a tu fork.

## 3. Proponer cambios (2 puntos)
Abre una PR hacia main del repositorio del profesor, desde tu rama del fork. Comprueba base y compare. Describe tu aportación. Si recibes comentarios, corrige en la misma rama y haz push. La nota no depende de que el profesor haya integrado ya tu PR.

## 4. Sincronizar (2 puntos)
Cuando el profesor confirme que ha añadido un cambio al original, actualiza tu main desde upstream y publica main en tu fork. Comprueba que el cambio aparece. Explica por qué no basta con hacer pull de origin para traer cambios del original.

**Entrega:** URL del fork, URL de la PR, captura de remotos e historial y explicación de fork, clone y branch.
