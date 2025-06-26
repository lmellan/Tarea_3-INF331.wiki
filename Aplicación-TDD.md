# Ciclo TDD: Red → Green → Refactor

En esta sección se muestra el enfoque **Test-Driven Development (TDD)** aplicado al desarrollo del sistema de fidelización. El proceso sigue tres fases:

1. **Red**: Escribimos una prueba que falla porque la funcionalidad aún no existe.
2. **Green**: Implementamos el código mínimo necesario para que la prueba pase.
3. **Blue/Refactor**: Mejoramos el diseño del código manteniendo el test en verde.


## 1. Gestión de Clientes

### Caso de Prueba TC-1.1 – Agregar Cliente Válido

Objetivo: Verificar que el sistema permita agregar un cliente con ID, nombre y correo válidos, y que este quede almacenado con valores por defecto: puntos = 0, nivel = "Bronce" y streak = 0.

### Estado: Red

* **Implementación del test `testAgregarClienteValido`**: Se escribe un test para validar el comportamiento esperado de la funcionalidad "Agregar Cliente". El test verifica que los atributos del cliente (nombre, correo, puntos, nivel y streak) sean correctamente asignados al momento de registrar un nuevo cliente en el repositorio.

<img src="https://github.com/user-attachments/assets/5520d3d8-937a-44ae-9b07-f14e94702399" alt="Prueba etapa RED" width="600" />

* **Resultado de la compilación con errores**: Esta imagen evidencia el fallo de compilación al ejecutar el test anterior. El error se debe a que la clase Cliente no esta implementada correctamente aún y tampoco sus servicios asociados. Este fallo es esperado en esta etapa del TDD, ya que aún no se han implementado las funcionalidades requeridas.

<img src="https://github.com/user-attachments/assets/d85c00ab-3961-47c8-934a-ec6c93f7f73e" alt="Error etapa RED" width="600" />

* **Interfaz por consola del sistema**

<img src="https://github.com/user-attachments/assets/15c56b33-7ca3-4a2a-ac12-7fbe7b5f6a4c" alt="Error etapa RED" width="600" />


### Estado: Green

* **Clase `Cliente`**: Esta imagen muestra la implementación de la clase `Cliente`, que representa la entidad base del sistema de fidelización. Se han definido atributos básicos como `id`, `nombre`, `correo`, `puntos`, `nivel` y `streak`, junto con sus respectivos getters.
Esto permite que el test `MainTest` pueda verificar que un cliente agregado tenga valores por defecto correctamente inicializados (`puntos=0`, `nivel=Bronce`, `streak=0`).

<img src="https://github.com/user-attachments/assets/c07676cb-9018-4b5f-96f2-d14c817d0346" alt="Error etapa RED" width="600" />

* **Clase `ClienteRepository`**: Se muestra el repositorio `ClienteRepository`. En esta etapa, la implementación aún no almacena datos de manera real:

> * El método `agregarCliente` está definido pero no realiza ninguna acción.
> * El método `obtenerCliente` retorna un cliente de prueba **solo si el ID es igual a "1"**, lo que es suficiente para que la prueba pase.

<img src="https://github.com/user-attachments/assets/b50c4c69-36d2-49aa-ad58-1311fdd55ce6" alt="Error etapa RED" width="600" />

* **Resultado de la compilación  sin errores**: Esta imagen evidencia el resultado exitoso de compilación al ejecutar el test anterior. 

<img src="https://github.com/user-attachments/assets/4a28d7a7-23d4-4193-a5b4-3ac516760b88" alt="Error etapa RED" width="600" />

### Estado: Blue

* **Refactor en `ClienteRepository`**: El método `agregarCliente` ahora sí almacena realmente al cliente utilizando un HashMap y el método `obtenerCliente` retorna el cliente directamente desde el mapa, usando su ID como clave.
> Esta implementación ya no depende de un caso específico como "1", sino que admite múltiples entradas y es funcional para futuros casos de prueba similares.
<img src="https://github.com/user-attachments/assets/45555977-e597-4de4-948e-bd12fad83f43" alt="Error etapa RED" width="600" />

* **Resultado de la Ejecución de Tests**: La salida del build muestra que el test `testAgregarClienteValido` se ejecuta exitosamente. No hay errores ni fallos, y la compilación finaliza correctamente. Esto confirma que el código refactorizado preserva el comportamiento validado en la etapa Green.

<img src="https://github.com/user-attachments/assets/3669a228-8c4f-4cbb-a9e6-dc4f10fb8e0e" alt="Error etapa RED" width="600" />

### Caso de Prueba TC-1.2 – Agregar cliente con correo inválido

Objetivo: Verificar que el sistema rechace la creación de un cliente cuando se proporciona un correo electrónico inválido (es decir, que no contiene el carácter “@”), lanzando una excepción con el mensaje correspondiente.

### Estado: Red

* **Implementación del test `testCrearClienteCorreoInvalido`**: Se escribe un test para validar el comportamiento esperado de la funcionalidad "Agregar Cliente" con un correo inválido. El test verifica que, al intentar crear un nuevo cliente cuyo correo no contiene el carácter `"@"`, el sistema lance una excepción de tipo `IllegalArgumentException` con el mensaje `"Correo inválido"`.

<img src="https://github.com/user-attachments/assets/0f7aaa12-2ae2-4fc7-984a-90007f57db98" alt="Error etapa RED" width="600" />

* **Resultado de la compilación con errores**: Esta imagen evidencia el fallo de compilación al ejecutar el test anterior.

<img src="https://github.com/user-attachments/assets/c6fc7424-dfdd-4d0a-be57-a6af458032f1" alt="Error etapa RED" width="600" />


### Estado: Green

* **Implementación mínima de validación**: Implementación mínima del constructor en la clase Cliente para validar el correo electrónico (condición correo.contains("@")) y hacer que la prueba unitaria testCrearClienteCorreoInvalido pase correctamente.

<img src="https://github.com/user-attachments/assets/496ba390-5f9c-4830-907f-a2985db2bdf2" alt="Error etapa RED" width="600" />

* **Resultado de la compilación  sin errores**: Esta imagen evidencia el resultado exitoso de compilación al ejecutar el test anterior. 

<img src="https://github.com/user-attachments/assets/f48c3ab8-88e5-428a-bfa2-9bcb5066a0a4" alt="Error etapa RED" width="600" />


## Blue
* **Refactor en la clase `Cliente`**: Se extrae la lógica de validación del correo a un método privado `validarCorreo`, mejorando la legibilidad y separando responsabilidades sin alterar el comportamiento del sistema.
<img src="https://github.com/user-attachments/assets/a26f12b8-b8f6-469d-a462-8a5f347b09fb" alt="Error etapa RED" width="600" />

* **Resultado de la compilación  sin errores**: Esta imagen evidencia el resultado exitoso de compilación al ejecutar el test anterior.
<img src="https://github.com/user-attachments/assets/5913cef4-bb5b-45d7-bb89-2e411395a21a" alt="Error etapa RED" width="600" /> 

