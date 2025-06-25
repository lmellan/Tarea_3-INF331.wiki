
# Plan de Pruebas para TDD del Sistema de Fidelidad

## 1. Gestión de Clientes


| ID     | Nombre del Caso                    | Objetivo                                                                 | Precondiciones                            | Entradas                                                                  | Pasos                                                                                               | Resultado Esperado                                                          | Postcondiciones                                           |
|--------|------------------------------------|--------------------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------|
| TC-1.1 | Agregar cliente válido             | Verificar que un cliente válido se agrega con valores por defecto        | No existe cliente con mismo ID            | id="1", nombre="Ana", correo="ana@gmail.com"                              | 1. Seleccionar "Agregar cliente" <br> 2. Ingresar datos <br> 3. Confirmar  | Cliente agregado con puntos=0, nivel=Bronce, streak=0                     | Cliente registrado y accesible por ID                     |
| TC-1.2 | Agregar cliente con correo inválido| Rechazar creación si el correo no contiene “@”                           | Sistema activo                             | id="2", nombre="Pepe", correo="pepegmail.com"                             | 1. Seleccionar "Agregar cliente" <br> 2. Ingresar datos <br> 3. Confirmar  | Se lanza excepción o mensaje de error                                       | Cliente no se agrega                                     |
| TC-1.3 | Actualizar cliente existente       | Validar que los cambios se apliquen correctamente                        | Cliente con ID "1" registrado              | id="1", nombre="Ana María", correo="ana123@gmail.com"                     | 1. Seleccionar "Actualizar cliente" <br> 2. Ingresar ID y nuevos datos <br> 3. Confirmar              | Cliente actualizado al consultarlo por ID                                 | Cliente actualizado                                        |
| TC-1.4 | Eliminar cliente existente         | Eliminar cliente y validar que no esté en el sistema                     | Cliente con ID "1" registrado              | id="1"                                                                     | 1. Seleccionar "Eliminar cliente" <br> 2. Ingresar ID <br> 3. Confirmar     | Cliente ya no aparece al listar                                             | Cliente eliminado                                          |
| TC-1.5 | Listar clientes                    | Verificar listado completo y correcto de clientes registrados            | Existen varios clientes registrados        | —                                                                         | 1. Ejecutar comando "Listar clientes"                                       | Lista completa con todos los clientes y sus atributos                      | El sistema no se ve modificado                              |


## 2. Registro de Compras

| ID     | Nombre del Caso                        | Objetivo                                                                   | Precondiciones                                   | Entradas                                                         | Pasos                                                                                                   | Resultado Esperado                                         | Postcondiciones                        |
|--------|----------------------------------------|----------------------------------------------------------------------------|--------------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------|----------------------------------------|
| TC-2.1 | Registrar compra válida (Bronce)       | Verificar puntos otorgados a cliente Bronce por monto de compra            | Cliente nivel Bronce registrado con ID="1"       | idCompra="C1", idCliente="1", monto=850, fecha="2025-06-25"     | 1. Ejecutar registro de compra con datos dados                                                  | Cliente gana 8 puntos (850/100 × 1)                      | Cliente con puntos actualizados        |
| TC-2.2 | Registrar compra válida (Plata)        | Verificar puntos con multiplicador Plata (+20%)                            | Cliente con 600 pts (nivel Plata) registrado     | idCompra="C2", idCliente="2", monto=1000                         | 1. Ejecutar registro de compra                                                                 | Cliente gana 12 puntos (1000/100 × 1.2)                  | Cliente con puntos actualizados        |
| TC-2.3 | Registrar compra válida (Oro)          | Verificar puntos con multiplicador Oro (+50%)                              | Cliente con 1600 pts (nivel Oro) registrado      | idCompra="C3", idCliente="3", monto=1000                         | 1. Ejecutar registro de compra                                                                 | Cliente gana 15 puntos (1000/100 × 1.5)                  | Cliente con puntos actualizados        |
| TC-2.4 | Registrar compra válida (Platino)      | Verificar puntos con multiplicador Platino (+100%)                         | Cliente con 3000 pts (nivel Platino) registrado  | idCompra="C4", idCliente="4", monto=1000                         | 1. Ejecutar registro de compra                                                                 | Cliente gana 20 puntos (1000/100 × 2)                    | Cliente con puntos actualizados        |
| TC-2.5 | Compra con bonificación por streak     | Verificar bonificación de +10 puntos por 3 compras en el mismo día         | Cliente registrado con 2 compras previas el día actual | 3ra compra del día                                         | 1. Registrar 3 compras seguidas el mismo día                                                  | Se suman 10 puntos adicionales                           | Cliente con bonus aplicado             |
| TC-2.6 | Registrar compra (cliente inexistente) | Validar manejo de error si el cliente no existe                            | No existe cliente con ID ingresado              | idCompra="C5", idCliente="999", monto=500                        | 1. Intentar registrar compra con cliente inexistente                                          | Se lanza excepción o retorna error                       | No se modifica el sistema              |
| TC-2.7 | Listar compras registradas             | Verificar que el listado muestra todas las compras correctamente           | Múltiples compras registradas                   | —                                                                | 1. Ejecutar comando de listado de compras                                                     | Lista completa con todos los datos de compras            | Sin cambios en el sistema              |

## 3. Gestión de Niveles

| ID     | Nombre del Caso                     | Objetivo                                                   | Precondiciones                        | Entradas                                            | Pasos                                                                 | Resultado Esperado         | Postcondiciones                        |
|--------|-------------------------------------|------------------------------------------------------------|---------------------------------------|-----------------------------------------------------|----------------------------------------------------------------------|-----------------------------|----------------------------------------|
| TC-3.1 | Ascenso a nivel Plata               | Verificar que el nivel del cliente cambia a Plata          | Cliente con 0 puntos                  | Compras sucesivas que sumen 550 puntos              | 1. Registrar compras suficientes para alcanzar ≥ 500 puntos         | Cliente con nivel="Plata"   | Nivel del cliente actualizado a Plata |
| TC-3.2 | Ascenso a nivel Oro                 | Verificar que el cliente asciende a nivel Oro              | Cliente con 600 puntos (nivel Plata) | Compras hasta alcanzar 1600 puntos                   | 1. Registrar compras que eleven puntos a ≥ 1500                     | Cliente con nivel="Oro"     | Nivel del cliente actualizado a Oro   |
| TC-3.3 | Ascenso a nivel Platino            | Verificar que el cliente asciende a nivel Platino          | Cliente con 1600 puntos (nivel Oro)  | Compras hasta alcanzar 3000 puntos                   | 1. Registrar compras hasta alcanzar ≥ 3000 puntos                    | Cliente con nivel="Platino" | Nivel del cliente actualizado a Platino |


# Supuestos 

1. **Identificadores únicos y consistentes**:

   * Se asume que tanto `idCliente` como `idCompra` son únicos y consistentes durante toda la ejecución del sistema.
   * No se permiten duplicados en la creación de clientes ni de compras.

2. **Estado inicial del sistema**:

   * El sistema comienza sin clientes ni compras.
   * Para los casos de prueba que requieren clientes/compras previos, se supone que ya se han creado correctamente en pasos anteriores o por una función de setup.

3. **Validaciones mínimas implementadas**:

   * El sistema valida que los correos tengan al menos un carácter `@`.
   * Se espera que el sistema lance una excepción o entregue un mensaje claro ante entradas inválidas.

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
   * El contador de streak se reinicia cada nuevo día.

8. **Listados no modifican estado**:

   * Las funciones de listar (clientes, compras) no alteran ningún estado del sistema.

9. **Fechas válidas**:

    * Las fechas ingresadas para compras se consideran válidas y bien formateadas (`YYYY-MM-DD`).

10. **Límites de niveles de fidelidad**:

   * Se considera que los umbrales son **inclusivos por abajo y exclusivos por arriba**, es decir:

     * Bronce: `0 ≤ pts < 500`
     * Plata: `500 ≤ pts < 1500`
     * Oro: `1500 ≤ pts < 3000`
     * Platino: `pts ≥ 3000`

