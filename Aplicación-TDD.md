# Ciclo TDD: Red → Green → Refactor

En esta sección se muestra el enfoque **Test-Driven Development (TDD)** aplicado al desarrollo del sistema de fidelización para **algunas pruebas** con el fin de evidenciar dicha metodologiía aplicada. El proceso sigue tres fases:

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



## 2. Registro de Compras 

### Caso de Prueba TC-2.1 – Registrar compra válida (Bronce)  

Objetivo: Verificar que un cliente con nivel Bronce reciba correctamente los puntos correspondientes al registrar una compra, aplicando el multiplicador base (×1.0).

### Estado: Red

* **Implementación del test `testRegistrarCompraClienteBronce`**: Se escribe un test para validar que un cliente Bronce reciba 8 puntos al registrar una compra de $850. El test utiliza un cliente creado manualmente y ejecuta la lógica de registro de compras a través de la clase `RegistroCompraService`.

<img src="https://github.com/user-attachments/assets/4075195f-3699-4c15-b521-b9eaf13ec71f" alt="Prueba etapa RED" width="600" />


* **Resultado de la compilación con errores**: Esta imagen evidencia el fallo de compilación al ejecutar el test anterior. El error se debe a la inexistencia de las clases Compra y RegistroCompraService en el sistema, que aún no han sido implementadas.

<img src="https://github.com/user-attachments/assets/4efd4de6-b533-42c3-b2bb-27eab4f9cd65" alt="Prueba etapa RED" width="600" />


### Estado: Green

* **Clase `Compra`**: Esta imagen muestra la implementación de la clase `Compra`, que contiene los atributos necesarios para registrar una compra: `idCompra`, `idCliente`, `monto` y `fecha`. Incluye un constructor para inicializar estos valores y métodos get para acceder a ellos. Esto permite usar la clase en los tests sin lanzar errores de compilación ni lógica.

<img src="https://github.com/user-attachments/assets/ddb9bbe5-90e2-4da4-a10d-f8b9efccb419" alt="Error etapa RED" width="600" />


* **Clase `CompraRepository`**: Se muestra el repositorio `CompraRepository`. En esta etapa, la implementación aún no almacena datos de manera real, simplemente se guarda la compra en un HashMap usando un ID fijo (`“C1”`) para cumplir con lo mínimo necesario del test.

<img src="https://github.com/user-attachments/assets/2489a751-5143-4662-b93d-1d8155c44093" alt="Error etapa RED" width="600" />

* **Clase `CompraServices`**: Se muestra la clase `CompraServices`, que contiene la lógica mínima para que el test funcione. Se asignan directamente 8 puntos al cliente y se registra la compra en el repositorio. No se calcula el puntaje de forma general todavía, ya que el foco de esta etapa es simplemente que el test se ejecute con éxito.

<img src="https://github.com/user-attachments/assets/c51493e7-17c5-46b6-bdcc-4081fcbd92d4" alt="Error etapa RED" width="600" />

* **Resultado de la compilación  sin errores**: Esta imagen evidencia el resultado exitoso de compilación al ejecutar el test anterior. 

<img src="https://github.com/user-attachments/assets/304cb359-4f69-48e2-b1cf-d47483abd774" alt="Error etapa RED" width="600" />



### Estado: Blue
* **Refactor en `CompraRepository`**: El método `registrarCompra` ahora sí almacena la compra usando su idCompra real en lugar de un valor fijo ("C1"), lo que permite manejar múltiples compras distintas.

<img src="https://github.com/user-attachments/assets/c8541c91-3006-4597-a2cc-33e9f1b370b0" alt="Error etapa RED" width="600" />

* **Refactor en `CompraServices`**: En el servicio `registrarCompra` se reemplaza la asignación fija de puntos por un cálculo dinámico, usando la fórmula real de conversión. Esto prepara la lógica para adaptarse a futuros niveles como Plata u Oro sin modificar este bloque nuevamente.

<img src="https://github.com/user-attachments/assets/a0866ed1-78eb-4985-a778-a7f8e77a42df" alt="Error etapa RED" width="600" />



* **Resultado de la Ejecución de Tests**: La salida del build muestra que el test `testRegistrarCompraClienteBronce` se ejecuta exitosamente. No hay errores ni fallos, y la compilación finaliza correctamente. Esto confirma que el código refactorizado preserva el comportamiento validado en la etapa Green.

<img src="https://github.com/user-attachments/assets/304cb359-4f69-48e2-b1cf-d47483abd774" alt="Error etapa RED" width="600" />



### Caso de Prueba TC-2.2 – Registrar compra válida (Plata)

**Objetivo**: Verificar que un cliente con nivel Plata reciba correctamente los puntos correspondientes al registrar una compra, aplicando el multiplicador de nivel Plata (×1.2).


### Estado: Red

* **Implementación del test `testRegistrarCompraClientePlata`**: Se escribe un test para validar que un cliente Plata reciba **12 puntos** al registrar una compra de **\$1000**. El test utiliza un cliente creado manualmente con 600 puntos iniciales (nivel Plata) y ejecuta la lógica de registro de compras a través de la clase `CompraServices`.

<img src="https://github.com/user-attachments/assets/397dfd1a-00bd-4128-a72a-fadb51709150" alt="Prueba etapa RED" width="600" />

* **Resultado de la compilación con errores**: Esta imagen evidencia el fallo de compilación al ejecutar el test anterior. El error se debe a la inexistencia o comportamiento incorrecto en la lógica de multiplicadores para niveles de cliente, que aún no ha sido implementada.

<img src="https://github.com/user-attachments/assets/64af1424-76bd-4763-9fbc-28e5af41b487" alt="Prueba etapa RED" width="600" />

### Estado: Green

* **Clase `CompraServices`**: Se muestra la clase `CompraServices`, que se modificó para incluir una condición mínima que otorga un 20% adicional de puntos si el cliente tiene al menos 500 puntos (nivel Plata). Esto permite que el test `testRegistrarCompraClientePlata` pase exitosamente.

<img src="https://github.com/user-attachments/assets/cff3ed4c-d04b-4462-a45c-d82c58489cfc" alt="Error etapa RED" width="600" />

* **Resultado de la compilación sin errores**: Esta imagen evidencia el resultado exitoso de compilación al ejecutar el test anterior. La lógica cumple con los valores esperados y el test finaliza sin errores.

<img src="https://github.com/user-attachments/assets/6e777e37-2f5d-4b88-aaac-fd0bd1de774a" alt="Error etapa RED" width="600" />


### Estado: Blue

* **Refactor clase `Cliente`**: Se añade el método `getMultiplicadorNivel()` que encapsula la lógica de niveles (Bronce, Plata, Oro). Esto permite que la lógica de cálculo de puntos esté centralizada y pueda escalar fácilmente.

<img src="https://github.com/user-attachments/assets/67d98eec-a4c7-426a-b258-a6fc0d9e7294" alt="Error etapa RED" width="600" />

* **Refactor en `CompraServices`**: En el servicio `registrarCompra` se reemplaza la lógica condicional directa por una llamada al método `cliente.getMultiplicadorNivel()`. Esto mejora la mantenibilidad y separa responsabilidades.

<img src="https://github.com/user-attachments/assets/fe791015-f16a-4d04-8f85-c46b43a63b4b" alt="Error etapa RED" width="600" />

* **Resultado de la Ejecución de Tests**: La salida del build muestra que el test `testRegistrarCompraClientePlata` se ejecuta exitosamente. No hay errores ni fallos, y la compilación finaliza correctamente. Esto confirma que el código refactorizado preserva el comportamiento validado en la etapa Green.

<img src="https://github.com/user-attachments/assets/6e777e37-2f5d-4b88-aaac-fd0bd1de774a" alt="Error etapa RED" width="600" />



### Caso de Prueba TC-2.8 – Eliminar compra existente

**Objetivo:** Verificar que el sistema elimine correctamente una compra del repositorio general y del historial de compras del cliente correspondiente, utilizando el método `eliminarCompra(int idCompra)`.


### Estado: Red

* **Implementación del test `eliminarCompra_existente_eliminaCorrectamente`**: Se escribe un test para validar que al registrar y luego eliminar una compra, dicha compra desaparezca del repositorio global (`CompraRepository`) y también del historial de compras del cliente (`Cliente.getHistorialCompras()`).

<img src="https://github.com/user-attachments/assets/d1bd13a8-bd94-4a41-8bfc-14a6e46a10fe" alt="Prueba etapa RED" width="600" />

* **Resultado de la compilación con errores**: Esta imagen muestra el fallo de compilación al ejecutar el test. El error indica que el método `eliminarCompra` aún no existe en la clase `CompraServices`, lo que impide compilar el proyecto.

<img src="https://github.com/user-attachments/assets/6f02d929-c61c-4b96-880e-e87c9db6c94d" alt="Error etapa RED" width="600" />


### Estado: Green

* **Clase `CompraServices` (implementación mínima)**: Se implementa la lógica mínima para que el test pase. Se recorre y elimina todo el contenido del repositorio de compras sin verificar el ID. Luego, se eliminan todas las compras de todos los clientes. Esta versión no es correcta, pero permite que el test pase.

<img src="https://github.com/user-attachments/assets/54047009-84ac-4299-ade7-2b3a4c7b30d7" alt="CompraServices etapa GREEN" width="600" />

* **Clase `CompraRepository`**: Se incorpora el método `eliminarCompra(int idCompra)`, que remueve la compra correspondiente del `HashMap` usando su ID. Esto es esencial para que la prueba compile.

<img src="https://github.com/user-attachments/assets/0ca9a699-edc7-4544-8873-0c812421dbdd" alt="CompraRepository etapa GREEN" width="600" />

* **Clase `Cliente`**: Se incorpora el método `getHistorialCompras()` que retorna la lista de compras del cliente. Esto permite borrar su historial desde otras clases sin acceder directamente a atributos privados.

<img src="https://github.com/user-attachments/assets/fd5e2c2b-5efb-44f7-9f9e-5bad6f1971d8" alt="Cliente etapa GREEN" width="600" />

* **Resultado de la compilación sin errores**: El test `eliminarCompra_existente_eliminaCorrectamente` se ejecuta exitosamente tras la implementación mínima. Esto valida que la eliminación masiva es suficiente para que el test pase.

<img src="https://github.com/user-attachments/assets/85dc4579-78ec-40df-957e-0930e5b9b851" alt="Éxito etapa GREEN" width="600" />



### Estado: Blue

* **Refactor en `CompraServices`**: Se mejora la implementación para que solo se elimine la compra específica usando su ID. Luego se busca al cliente correspondiente, y solo se elimina esa compra de su historial personal, manteniendo el resto de los datos intactos.

<img src="https://github.com/user-attachments/assets/256d3a17-4f43-459d-806a-5fa2b02afb1b" alt="CompraServices etapa REFACTOR" width="600" />

* **Refactor en `Cliente`**: Se incorpora el método `eliminarCompra(Compra compra)` en la clase `Cliente`, encapsulando la lógica para eliminar una compra específica del historial, en lugar de vaciarlo completamente como se hacía en GREEN.

<img src="https://github.com/user-attachments/assets/c1a6e1d5-5842-498c-a70a-0f538366d512" alt="Cliente.java refactor" width="600" />

* **Resultado de la ejecución de tests**: El test `eliminarCompra_existente_eliminaCorrectamente` se ejecuta exitosamente tras el refactor. El comportamiento esperado se mantiene, pero ahora la lógica es precisa, reutilizable y respetuosa de la estructura del modelo de datos.

<img src="https://github.com/user-attachments/assets/218549c8-8c97-474c-b70b-770e238d1966" alt="Éxito etapa BLUE" width="600" />

