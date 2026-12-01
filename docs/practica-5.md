# Práctica 5. GitHub Actions

**Individual · 2 sesiones · 10 puntos**

## 1. Preparar Java (2 puntos)
Crea un repositorio nuevo ci-java-dam con main y clónalo. En la raíz crea estos dos archivos (JDK 21 si quieres probar localmente):

`Calculadora.java`

```java
public class Calculadora {
    public static int suma(int a, int b) {
        return a + b;
    }
}
```

`PruebaCalculadora.java`

```java
public class PruebaCalculadora {
    public static void main(String[] args) {
        if (Calculadora.suma(2, 3) != 5) {
            throw new AssertionError("La suma falla");
        }
        System.out.println("Prueba correcta");
    }
}
```

Crea `.gitignore` con `*.class`. Haz commit y push de los tres archivos.

## 2. Automatizar (3 puntos)
Crea `.github/workflows/ci.yml` con el YAML completo de [la teoría](actions.md). Haz commit y push. En Actions abre CI Java y comprueba los pasos Compilar y Probar. Si Actions está deshabilitado, consulta al profesor o al administrador del repositorio. Captura el resultado verde.

## 3. Provocar un fallo (2 puntos)
Crea `feature/prueba-error` desde main. Cambia `return a + b;` por `return a - b;`. Haz commit y push de la rama y abre una PR hacia main. Localiza la ejecución de la PR en Actions y el mensaje de AssertionError. No integres la PR.

## 4. Corregir (2 puntos)
En la misma rama recupera la suma correcta, haz commit y push. Comprueba que la nueva ejecución pasa. Integra la PR solo después de comprobar el resultado. Observa también la ejecución en main.

## 5. Reto autónomo (1 punto)
Añade una función resta y una comprobación para ella en una rama nueva. Abre PR y verifica que CI pasa. Explica qué son evento, runner, job y step, y qué diferencia hay entre CI y publicar una web.

**Entrega:** URL del repositorio y PR, capturas de ejecución correcta, fallo con log y corrección. No se requiere Maven ni JUnit.
