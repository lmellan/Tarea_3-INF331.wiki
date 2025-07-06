Los siguientes requerimientos funcionales definen el comportamiento esperado del sistema de fidelización desde la perspectiva del usuario final. Cada requerimiento describe una acción que el sistema debe ser capaz de realizar correctamente a través de su interfaz por consola, alineándose con las reglas inidcadas en las instrucciones y los objetivos planteados para la gamificación del programa de fidelidad.

# • Requerimiento 1

**ID:** RF-01 

**Nombre:** Registro de clientes 

**Prioridad:** Alta → Permite comenzar a utilizar el sistema. Es el punto de entrada.

**Descripción:**
El sistema debe permitir registrar nuevos clientes mediante la consola. Cada cliente se crea con ID, nombre, correo electrónico, puntos iniciales en 0, nivel "Bronce" y contador de racha en 0.

**Criterios de aceptación:**

1. El sistema permite agregar un cliente si todos los datos son válidos.
2. El cliente se guarda con valores por defecto para puntos, nivel y streak.
3. No se debe permitir duplicar IDs de cliente.

**Restricciones y validaciones:**

1. El correo debe contener el carácter "@".
2. El ID debe ser único dentro del sistema.


# • Requerimiento 2

**ID:** RF-02

**Nombre:** Registro de compras

**Prioridad:** Alta → Es la funcionalidad principal del sistema de fidelidad.

**Descripción:**
El sistema debe permitir registrar compras realizadas por los clientes, asociando cada compra con un monto, una fecha y un ID de cliente.

**Criterios de aceptación:**

1. Se puede registrar una compra válida si el cliente existe.
2. El sistema calcula correctamente los puntos base y los bonifica según el nivel.
3. Se actualiza automáticamente el total de puntos del cliente.

**Restricciones y validaciones:**

1. El ID del cliente debe existir.
2. El monto debe ser mayor a 0.
3. La fecha debe tener formato válido `YYYY-MM-DD`.


# • Requerimiento 3

**ID:** RF-03

**Nombre:** Gestión de niveles de fidelidad

**Prioridad:** Alta → Impacta directamente en el cálculo de puntos.

**Descripción:**
El sistema debe actualizar automáticamente el nivel de cada cliente cuando alcanza nuevos umbrales de puntos acumulados.

**Criterios de aceptación:**

1. El sistema cambia el nivel inmediatamente después de una compra.
2. El nuevo nivel se refleja al consultar al cliente.

**Restricciones y validaciones:**

1. Umbrales: Plata (≥500), Oro (≥1500), Platino (≥3000).
2. El cálculo de nivel se hace antes de aplicar el multiplicador en la compra actual.


# • Requerimiento 4

**ID:** RF-04

**Nombre:** Multiplicador de puntos por nivel

**Prioridad:** Alta → Fundamental para la lógica de recompensas.

**Descripción:**
Cada nivel de fidelidad modifica la cantidad de puntos obtenidos por compra:
Bronce ×1, Plata ×1.2, Oro ×1.5, Platino ×2.

**Criterios de aceptación:**

1. El multiplicador se aplica correctamente después de calcular los puntos base.
2. La bonificación varía automáticamente según el nivel actualizado.

**Restricciones y validaciones:**

1. El nivel debe reflejar correctamente la cantidad de puntos acumulados antes de aplicar el multiplicador.
2. El cálculo debe usar división entera (`monto / 100`).


# • Requerimiento 5

**ID:** RF-05

**Nombre:** Bonificación por racha de compras

**Prioridad:** Alta → Parte clave de la gamificación del sistema.

**Descripción:**
Si un cliente realiza 3 compras válidas en la misma fecha, se le otorgará un bono de 10 puntos adicionales.

**Criterios de aceptación:**

1. El bono se otorga en la tercera compra del mismo día.
2. El contador se reinicia si cambia la fecha.

**Restricciones y validaciones:**

1. Las compras deben tener el mismo `idCliente` y la misma fecha para contar como racha.
2. El bono solo se aplica una vez por día.


# • Requerimiento 6

**ID:** RF-06

**Nombre:** Listado de clientes

**Prioridad:** Media → Permite revisar el estado del sistema y los usuarios existentes.

**Descripción:**
El sistema debe listar todos los clientes registrados, mostrando sus datos esenciales (ID, nombre, correo, puntos, nivel, streak).

**Criterios de aceptación:**

1. El listado incluye a todos los clientes existentes.
2. Se muestran correctamente todos los atributos esperados.

**Restricciones y validaciones:**

1. Si no hay clientes, se debe mostrar un mensaje indicándolo.


# • Requerimiento 7

**ID:** RF-07

**Nombre:** Actualización de cliente

**Prioridad:** Media → Permite mantener datos actualizados y corregir errores.

**Descripción:**
El sistema debe permitir modificar los datos de un cliente existente, identificándolo por su ID.

**Criterios de aceptación:**

1. Los cambios se aplican correctamente si el ID existe.
2. El cliente actualizado se puede consultar posteriormente.

**Restricciones y validaciones:**

1. El correo modificado debe contener el carácter "@".
2. El ID ingresado debe existir previamente.


# • Requerimiento 8

**ID:** RF-08

**Nombre:** Eliminación de cliente

**Prioridad:** Media → Facilita la gestión de datos obsoletos o erróneos.

**Descripción:**
El sistema debe permitir eliminar un cliente del sistema utilizando su ID.

**Criterios de aceptación:**

1. El cliente se elimina correctamente si el ID existe.
2. Ya no debe aparecer en los listados posteriores.

**Restricciones y validaciones:**

1. Solo se pueden eliminar clientes existentes.
2. El ID debe coincidir exactamente con uno registrado.


Los requerimientos no funcionales detallan las condiciones de calidad, restricciones técnicas y criterios de implementación que el sistema debe cumplir. Aunque no definen funciones específicas, son esenciales para asegurar la usabilidad, mantenibilidad, rendimiento y cumplimiento del entorno de desarrollo solicitado. A continuacioón se mostrarán los requerimientos funcionales de este programa:

# • Requerimiento No Funcional 1

**ID:** RNF-01

**Nombre:** Interfaz por consola

**Prioridad:** Alta → Especificado como requisito obligatorio para toda la interacción.

**Descripción:**
El sistema debe ejecutarse exclusivamente desde una interfaz de línea de comandos (CLI), presentando un menú textual claro y navegable por el usuario.

**Restricciones y validaciones:**

1. No debe utilizar interfaces gráficas (GUI).
2. El menú debe ofrecer navegación intuitiva para todas las funcionalidades requeridas.

# • Requerimiento No Funcional 2

**ID:** RNF-02

**Nombre:** Persistencia en memoria

**Prioridad:** Alta → Define el entorno de ejecución y alcance del proyecto.

**Descripción:**
Toda la información de clientes y compras debe mantenerse en memoria durante la ejecución del programa. No se requiere persistencia entre ejecuciones.

**Restricciones y validaciones:**

1. Los datos se eliminan al cerrar el programa.
2. Las estructuras de datos deben mantenerse consistentes en tiempo de ejecución.


# • Requerimiento No Funcional 3

**ID:** RNF-03

**Nombre:** Pruebas automatizadas con JUnit 5

**Prioridad:** Alta → TDD es una exigencia central del proyecto.

**Descripción:**
El sistema debe incluir una batería de pruebas unitarias escritas con JUnit 5, cubriendo todos los casos principales de uso definidos en los requerimientos funcionales.

**Restricciones y validaciones:**

1. Las pruebas deben ser ejecutables mediante Maven o Gradle.
2. Se debe validar el comportamiento esperado con assertions claras.
3. Cada funcionalidad debe tener al menos una prueba asociada.


# • Requerimiento No Funcional 4

**ID:** RNF-04

**Nombre:** Cobertura de pruebas

**Prioridad:** Alta → Permite evaluar objetivamente la calidad del desarrollo con TDD.

**Descripción:**
El proyecto debe incluir mediciones de cobertura de código, usando herramientas como JaCoCo (EclEmma) o SonarQube.

**Restricciones y validaciones:**

1. Se debe mostrar el porcentaje de cobertura en el reporte.
2. Idealmente, se debe buscar cobertura superior al 80% de líneas y ramas.


# • Requerimiento No Funcional 5

**ID:** RNF-05

**Nombre:** Diseño orientado a objetos

**Prioridad:** Media → Mejora la mantenibilidad y claridad del código.

**Descripción:**
El sistema debe estar organizado bajo principios de diseño orientado a objetos, separando claramente entidades, servicios y controladores.

**Restricciones y validaciones:**

1. Las clases deben seguir el principio de responsabilidad única.
2. Las entidades deben modelar el dominio sin contener lógica de consola.
3. Debe haber separación entre lógica de negocio y presentación.



# • Requerimiento No Funcional 6

**ID:** RNF-06

**Nombre:** Uso de Java 21+

**Prioridad:** Media → Asegura compatibilidad con la versión esperada del lenguaje.

**Descripción:**
El código fuente debe estar escrito utilizando Java versión 21 o superior, aprovechando sus características modernas y compatibilidad con herramientas actuales.

**Restricciones y validaciones:**

1. El proyecto debe compilar y ejecutarse sin errores en Java 21+.
2. Puede aprovechar características como `record`, `switch` mejorado, entre otras.



# • Requerimiento No Funcional 7

**ID:** RNF-07

**Nombre:** Build con Maven o Gradle

**Prioridad:** Media → Establece un flujo estándar de compilación y pruebas.

**Descripción:**
El sistema debe poder compilarse, ejecutarse y probarse utilizando Maven o Gradle. Esto incluye la ejecución de tests y la generación de reportes de cobertura.

**Restricciones y validaciones:**

1. Debe incluir un archivo `pom.xml` o `build.gradle` funcional.
2. El README debe indicar cómo ejecutar las tareas de build y test.

