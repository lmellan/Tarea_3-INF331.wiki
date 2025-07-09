
# Plan de Pruebas para TDD del Sistema de Fidelidad

## 1. Gestión de Clientes

| ID     | Nombre del Caso                           | Objetivo                                                                     | Precondiciones                              | Entradas                                                                         | Pasos                                                                                | Resultado Esperado                                    | Postcondiciones                              |
| ------ | ----------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------- | -------------------------------------------- |
| TC-1.1 | Agregar cliente válido                    | Verificar que un cliente válido se agrega con valores por defecto            | No existe cliente con mismo ID              | id="1", nombre="Ana", correo="[ana@gmail.com](mailto:ana@gmail.com)"             | 1. Seleccionar "Agregar cliente"<br>2. Ingresar datos<br>3. Confirmar                | Cliente agregado con puntos=0, nivel=Bronce, streak=0 | Cliente registrado y accesible por ID        |
| TC-1.2 | Agregar cliente con correo inválido       | Rechazar creación si el correo no contiene “@”                               | Sistema activo                              | id="2", nombre="Pepe", correo="pepegmail.com"                                    | 1. Seleccionar "Agregar cliente"<br>2. Ingresar datos<br>3. Confirmar                | Se lanza excepción o mensaje de error                 | Cliente no se agrega                         |
| TC-1.3 | Actualizar cliente existente              | Validar que los cambios se apliquen correctamente                            | Cliente con ID "1" registrado               | id="1", nombre="Ana María", correo="[ana123@gmail.com](mailto:ana123@gmail.com)" | 1. Seleccionar "Actualizar cliente"<br>2. Ingresar ID y nuevos datos<br>3. Confirmar | Cliente actualizado al consultarlo por ID             | Cliente actualizado                          |
| TC-1.4 | Eliminar cliente existente                | Eliminar cliente y validar que no esté en el sistema                         | Cliente con ID "1" registrado               | id="1"                                                                           | 1. Seleccionar "Eliminar cliente"<br>2. Ingresar ID<br>3. Confirmar                  | Cliente ya no aparece al listar                       | Cliente eliminado                            |
| TC-1.5 | Listar clientes                           | Verificar listado completo y correcto de clientes registrados                | Existen varios clientes registrados         | —                                                                                | 1. Ejecutar comando "Listar clientes"                                                | Lista completa con todos los clientes y sus atributos | El sistema no se ve modificado               |
| TC-1.6 | Eliminar cliente y sus compras en cascada | Verificar que al eliminar un cliente se eliminan sus compras asociadas       | Cliente con historial de compras registrado | id="3"                                                                           | 1. Eliminar cliente con compras asociadas                                            | Cliente y todas sus compras han sido eliminadas       | Sistema sin rastro del cliente o sus compras |
| TC-1.7 | Eliminar compra con cliente eliminado     | Verificar que se puede eliminar una compra incluso si el cliente fue borrado | Compra registrada y cliente eliminado       | idCompra="123"                                                                   | 1. Eliminar cliente<br>2. Intentar eliminar la compra                                | Compra se elimina sin excepción                       | Compra eliminada correctamente               |

## 2. Registro de Compras

| ID     | Nombre del Caso                        | Objetivo                                                                   | Precondiciones                                         | Entradas                                                    | Pasos                                                                    | Resultado Esperado                             | Postcondiciones                     |
| ------ | -------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------- | ----------------------------------- |
| TC-2.1 | Registrar compra válida (Bronce)       | Verificar puntos otorgados a cliente Bronce por monto de compra            | Cliente nivel Bronce registrado con ID="1"             | idCompra="C1", idCliente="1", monto=850, fecha="2025-06-25" | 1. Ejecutar registro de compra con datos dados                           | Cliente gana 8 puntos (850/100 × 1)            | Cliente con puntos actualizados     |
| TC-2.2 | Registrar compra válida (Plata)        | Verificar puntos con multiplicador Plata (+20%)                            | Cliente con 600 pts (nivel Plata) registrado           | idCompra="C2", idCliente="2", monto=1000                    | 1. Ejecutar registro de compra                                           | Cliente gana 12 puntos (1000/100 × 1.2)        | Cliente con puntos actualizados     |
| TC-2.3 | Registrar compra válida (Oro)          | Verificar puntos con multiplicador Oro (+50%)                              | Cliente con 1600 pts (nivel Oro) registrado            | idCompra="C3", idCliente="3", monto=1000                    | 1. Ejecutar registro de compra                                           | Cliente gana 15 puntos (1000/100 × 1.5)        | Cliente con puntos actualizados     |
| TC-2.4 | Registrar compra válida (Platino)      | Verificar puntos con multiplicador Platino (+100%)                         | Cliente con 3000 pts (nivel Platino) registrado        | idCompra="C4", idCliente="4", monto=1000                    | 1. Ejecutar registro de compra                                           | Cliente gana 20 puntos (1000/100 × 2)          | Cliente con puntos actualizados     |
| TC-2.5 | Compra con bonificación por streak     | Verificar bonificación de +10 puntos por 3 compras en el mismo día         | Cliente registrado con 2 compras previas el día actual | 3ra compra del día                                          | 1. Registrar 3 compras seguidas el mismo día                             | Se suman 10 puntos adicionales                 | Cliente con bonus aplicado          |
| TC-2.6 | Registrar compra (cliente inexistente) | Validar manejo de error si el cliente no existe                            | No existe cliente con ID ingresado                     | idCompra="C5", idCliente="999", monto=500                   | 1. Intentar registrar compra con cliente inexistente                     | Se lanza excepción o retorna error             | No se modifica el sistema           |
| TC-2.7 | Listar compras registradas             | Verificar que el listado muestra todas las compras correctamente           | Múltiples compras registradas                          | —                                                           | 1. Ejecutar comando de listado de compras                                | Lista completa con todos los datos de compras  | Sin cambios en el sistema           |
| TC-2.8 | Eliminar compra existente              | Verificar que se elimina una compra y se remueve del historial del cliente | Cliente con compra registrada                          | idCompra="C6"                                               | 1. Ejecutar eliminación de compra<br>2. Verificar en cliente e historial | Compra eliminada del repositorio y del cliente | Historial actualizado sin la compra |
| TC-2.9 | Eliminar compra inexistente            | Verificar que no ocurre error si se intenta eliminar una compra inválida   | No existe la compra                                    | idCompra="999"                                              | 1. Ejecutar eliminación con ID inválido                                  | No se lanza error ni excepción                 | Sistema permanece sin cambios       |


## 3. Gestión de Niveles

| ID     | Nombre del Caso               | Objetivo                                                   | Precondiciones          | Entradas                   | Pasos                                                             | Resultado Esperado          | Postcondiciones                          |
|--------|-------------------------------|------------------------------------------------------------|--------------------------|----------------------------|-------------------------------------------------------------------|-----------------------------|-------------------------------------------|
| TC-3.1 | Ascenso a nivel Plata         | Verificar ascenso automático a Plata en el límite exacto   | Cliente con 499 puntos   | Compra que otorga ≥1 punto | Registrar compra que suba puntos a ≥500                           | Nivel actualizado a Plata   | Cliente en nivel Plata                    |
| TC-3.2 | Ascenso a nivel Oro           | Verificar ascenso automático a Oro en el límite exacto     | Cliente con 1499 puntos  | Compra que otorga ≥1 punto | Registrar compra que suba puntos a ≥1500                          | Nivel actualizado a Oro     | Cliente en nivel Oro                      |
| TC-3.3 | Ascenso a nivel Platino       | Verificar ascenso automático a Platino en el límite exacto | Cliente con 2999 puntos  | Compra que otorga ≥1 punto | Registrar compra que suba puntos a ≥3000                          | Nivel actualizado a Platino | Cliente en nivel Platino                  |





# Justificación de las Pruebas Seleccionadas

## 1. Gestión de Clientes (TC-1.1 a TC-1.5)

Estas pruebas cubren completamente el **CRUD requerido** para la gestión de clientes y la validación de correos:

* **TC-1.1**: Asegura que un cliente válido se registre correctamente, con valores iniciales coherentes.
* **TC-1.2**: Verifica que el sistema rechace correos inválidos, cumpliendo la restricción del enunciado.
* **TC-1.3**: Confirma que es posible actualizar la información de un cliente existente.
* **TC-1.4**: Garantiza que un cliente pueda eliminarse sin quedar accesible.
* **TC-1.5**: Valida que el listado de clientes sea correcto, útil para confirmar integridad del sistema.
* **TC-1.6**: Verifica que al eliminar un cliente se eliminen también todas sus compras asociadas (eliminación en cascada).
* **TC-1.7**: Asegura que la eliminación de una compra funcione incluso si el cliente al que pertenecía ya no existe.

Estas pruebas son fundamentales para garantizar la **integridad de los datos** y una base sólida del sistema.


## 2. Registro de Compras (TC-2.1 a TC-2.7)

Estas pruebas aseguran que el sistema otorgue puntos correctamente según reglas del negocio, maneje excepciones, y registre el historial:

* **TC-2.1 a TC-2.4**: Verifican el cálculo correcto de puntos con distintos multiplicadores según nivel (Bronce a Platino).
* **TC-2.5**: Prueba el bono por racha de 3 compras el mismo día, cumpliendo con la bonificación especial.
* **TC-2.6**: Asegura que no se puedan registrar compras con IDs de clientes inexistentes.
* **TC-2.7**: Confirma que el listado de compras funcione correctamente, requisito del historial.
* **TC-2.8**: Valida que una compra se elimine correctamente del repositorio y del historial del cliente.
* **TC-2.9**: Garantiza que el sistema maneje adecuadamente el intento de eliminar una compra inexistente sin lanzar errores.

Estas pruebas permiten validar la **lógica de acumulación, reglas especiales** y **robustez del sistema** ante entradas inválidas.


## 3. Gestión de Niveles (TC-3.1 a TC-3.3 + TC-3.4)

Estas pruebas se enfocan en los **umbrales críticos** de cambio de nivel y su impacto en el sistema:

* **TC-3.1 a TC-3.3**: Verifican el ascenso automático exacto a Plata, Oro y Platino justo al alcanzar el umbral de puntos.

Son importantes para validar la **transición entre niveles** y que el sistema aplique correctamente los beneficios sin errores.


# Supuestos 

1. **Identificadores únicos y consistentes**:

   * Se asume que tanto `idCliente` como `idCompra` deben ser únicos y consistentes durante toda la ejecución del sistema.

2. **Estado inicial del sistema**:

   * El sistema comienza sin clientes ni compras.

3. **Validaciones mínimas implementadas**:

   * El sistema valida que los correos tengan al menos un carácter `@`.

4. **Redondeo de puntos**:

   * Los puntos se calculan con división entera hacia abajo (`floor(monto/100)`) antes de aplicar el multiplicador.

5. **Multiplicadores por nivel**:

   * Bronce: ×1
   * Plata: ×1.2
   * Oro: ×1.5
   * Platino: ×2.0
   * Se supone que el multiplicador se aplica después del redondeo por monto.

6. **Cambio de nivel automático**:

   * Los niveles se actualizan automáticamente después de cada compra, en función del total de puntos acumulados.

7. **Streak de compras**:

   * Se considera una racha (streak) de 3 compras en un mismo día, con el mismo `idCliente`, para aplicar un bono de +10 puntos.
   * El contador de streak se reinicia cada nuevo día, es decir, cuando se agregan 3 compras nuevas en una misma fecha diferente.

8. **Fechas válidas**:

    * Las fechas ingresadas para compras se consideran válidas y bien formateadas (`YYYY-MM-DD`).


