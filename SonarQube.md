

# Resultados del análisis con SonarQube

Este documento presenta un resumen de los resultados obtenidos tras el análisis del proyecto con **SonarQube Cloud**, en su rama principal (`main`). Se consideran los principales indicadores de calidad, tales como seguridad, mantenibilidad, cobertura y fiabilidad.


## Resumen general del proyecto
![image](https://github.com/user-attachments/assets/a392f048-d7db-421e-98f5-c7070a16c294)

## Métricas destacadas por categoría

### Seguridad

* No se detectaron *security hotspots* ni vulnerabilidades.
* Se siguen prácticas seguras en el manejo de datos y excepciones.

### Fiabilidad

* El análisis no reporta errores de ejecución potenciales.
* Se testean casos normales y excepcionales, como validaciones de correo y montos inválidos.

### Mantenibilidad

* No se identificaron *code smells*.
* La base de código está bien estructurada y es fácil de mantener.

### Cobertura

* El sistema alcanzó un **92,4% de cobertura total** de líneas de código.

A continuación se adjuntan imágenes del detalle de la cobertura:


![image](https://github.com/user-attachments/assets/5b4172ad-6114-4a2a-8ab6-dfe3fbcf361b)

![image](https://github.com/user-attachments/assets/b1b84726-f48f-4353-9c3c-25e68d12c3dc)

![image](https://github.com/user-attachments/assets/38e76e9f-f187-45e0-8327-e142974f4a88)

![image](https://github.com/user-attachments/assets/a902cc5f-95f0-4d46-92a7-0d074d68a62b)

![image](https://github.com/user-attachments/assets/46c0d3dc-c5df-4c01-ad1c-b2e8dccc3b5e)





## Observaciones del proceso de pruebas

Durante el desarrollo del sistema se aplicó la metodología **TDD (Test Driven Development)**, lo que permitió alcanzar un **alto porcentaje de cobertura de pruebas desde etapas tempranas**. Esta estrategia ayudó a validar tanto el comportamiento funcional del sistema como los errores esperados.

Sin embargo, durante la fase de **Refactor (etapa azul de TDD)** se realizaron algunos ajustes estructurales que introdujeron condiciones no contempladas inicialmente en los tests. Esto provocó que, en un análisis intermedio realizado con SonarQube, se detectaran líneas críticas no cubiertas, obteniendo una cobertura parcial del **92,4%**.

A pesar de no estar aplicando la metodología TDD, se decidió incorporar nuevas pruebas específicas para abordar dichos puntos críticos y **lograr una cobertura total del sistema**. Las pruebas adicionales implementadas fueron:

```java
@Test
void testCorreoNuloLanzaExcepcion() {
    Cliente cliente = new Cliente("Carlos", "carlos@example.com");
    Exception ex = assertThrows(IllegalArgumentException.class, () -> {
        cliente.setCorreo(null);
    });
    assertEquals("Correo inválido", ex.getMessage());
}

@Test
void testActualizarClienteInexistente() {
    ClienteRepository repo = new ClienteRepository();
    assertDoesNotThrow(() -> {
        repo.actualizarDatosCliente(999, "Nombre", "correo@example.com");
    });
}

@Test
void testMontoNegativoLanzaExcepcion() {
    IllegalArgumentException exception = assertThrows(
        IllegalArgumentException.class,
        () -> new Compra(1, -100, "2024-01-01")
    );
    assertEquals("El monto debe ser positivo.", exception.getMessage());
}

@Test
void testFechaNulaLanzaExcepcion() {
    IllegalArgumentException exception = assertThrows(
        IllegalArgumentException.class,
        () -> new Compra(1, 100, null)
    );
    assertEquals("La fecha no puede ser nula ni vacía.", exception.getMessage());
}

@Test
void testFechaVaciaLanzaExcepcion() {
    IllegalArgumentException exception = assertThrows(
        IllegalArgumentException.class,
        () -> new Compra(1, 100, "  ")
    );
    assertEquals("La fecha no puede ser nula ni vacía.", exception.getMessage());
}

@Test
void testGetIdClienteConClienteCreado() {
    Cliente cliente = new Cliente("Juan Pérez", "juan@example.com");
    Compra compra = new Compra(cliente.getId(), 5000, "2025-07-01");
    assertEquals(cliente.getId(), compra.getIdCliente());
}
````


## Nuevos resultados de SonarQube

Tras la inclusión de las pruebas faltantes, el informe actualizado de SonarQube arrojó los siguientes resultados:

![Captura de pantalla 2025-07-06 015817](https://github.com/user-attachments/assets/36faa577-9b60-481d-84d3-87440c1cb8ba)
![image](https://github.com/user-attachments/assets/ec5aa46e-5c13-46f8-a9df-468912e90b04)

* **Cobertura de código:** `100%` (90 líneas cubiertas)
* **Duplicación de código:** `0.0%`
* **Confiabilidad:** `A` (0 issues)
* **Mantenibilidad:** `A` (0 issues)
* **Seguridad:** `0 issues`




## Conclusión

La aplicación de la metodología **TDD** permitió asegurar una cobertura de pruebas elevada desde las primeras iteraciones del desarrollo. Por su parte, el uso de **SonarQube** fue clave para detectar de manera precisa los segmentos del código que no estaban siendo validados, lo cual facilitó el diseño de pruebas específicas para completar la cobertura.

En conjunto, estas herramientas y enfoques metodológicos **contribuyen significativamente a garantizar la calidad técnica del sistema**, permitiendo alcanzar y mantener un porcentaje de cobertura adecuado para proyectos sostenibles en el tiempo.

