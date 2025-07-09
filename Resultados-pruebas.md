

<h1>Ejecución de Pruebas Automatizadas</h1>
<p>El sistema de fidelización fue validado exitosamente mediante pruebas unitarias desarrolladas con <strong>JUnit 5</strong>, organizadas por tipo de funcionalidad:</p>

Clase de prueba | Descripción
-- | --
GestionClientesTest | Casos para agregar, editar, listar y eliminar clientes
GestionComprasTest | Casos para registrar, listar y eliminar compras, incluyendo bonificaciones
GestionNivelesTest | Casos para validación automática de cambio de nivel según puntos acumulados


<h2>Resultado de las pruebas</h2>
<p>Se ejecutaron correctamente <strong>26 pruebas</strong>, todas sin errores ni fallos:</p>
<pre><code class="language-bash">Tests run: 26, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
</code></pre>
<p>Captura del resultado:</p>

![image](https://github.com/user-attachments/assets/0797274f-ca2c-4302-9da0-4ea2bcb223e2)


Los resultados de las pruebas son bastantes buenos dado que indican que el sistema está funcionando como se espera. Se validaron todos los escenarios importantes, desde registrar clientes y calcular puntos, hasta manejar casos límite como eliminar compras o tratar con IDs inválidos.

Este proceso no solo ayudó a encontrar errores a tiempo, sino que también  obligó a pensar mejor cómo estructurar el código y las reglas del negocio. Implementar TDD fue importante para lograrlo: permitió  mantener el sistema claro y ordenado.



<h2>Cómo ejecutar las pruebas</h2>
<p>Desde la raíz del proyecto, puedes correr todas las pruebas con:</p>
<pre><code class="language-bash">mvn test
</code></pre>
<p>También puedes ejecutar el proyecto completo (incluyendo <code inline="">Main</code>) con:</p>
<pre><code class="language-bash">mvn exec:java "-Dexec.mainClass=com.tiendafiel.fidelidad.Main"
</code></pre>


