# Programación Reactiva
La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona. Esto significa que, en lugar de seguir una secuencia lineal de instrucciones, las aplicaciones reactivas están diseñadas para responder de manera inmediata a los eventos que ocurren en tiempo real. Esto permite a las aplicaciones mantener tiempos de respuesta rápidos y responder eficientemente. Existe un "Manifiesto Reactivo" que establece la bases de los sistemas reactivos.


## Manifiesto Reactivo

El "Manifiesto Reactivo" es un documento donde constan los principios fundamentales de la programación reactiva. El manifiesto establece una serie de características que tiene que tener una aplicación para asegurar su calidad. Los sistemas construidos como sistemas reactivos son más flexibles, de acoplamiento flexible y escalables. Los sistemas reactivos cumplen las siguientes características:

* **Sensibles/Receptivos**: Se enfocan en proporcionar tiempos de respuesta rápidos y consistentes, estosimplifica la gestión de errores, genera confianza en el usuario final y fomenta una mayor interacción.

* **Resistentes**: El sistema se mantiene receptivo ante fallos, las fallas están contenidas en componentes que son aislados y por lo tanto no pueden comprometer el sistema entero.

* **Elástico**: El sistema se mantiene receptivo bajo una carga de trabajo variable. Los sistemas reaccionan a los cambios en la tasa de entradas, aumentando o disminuyendo los recursos para satisfacer la demanda de entradas.

* **Impulsado por mensajes**: Los sistemas reactivos se basan en el paso asíncrono de mensajes para establecer un límite entre los componentes que garantizan un acoplamiento flexible, aislamiento y transparencia de ubicación.

## Patrón Observer

En el amplio mundo del desarrollo de software se requiere un enfoque estructurado y eficiente para lograr resultados óptimos. Gracias a que las prácticas de desarrollo han evolucionado se han creado patrones de diseño, que son soluciones probadas para problemas comunes, estos patrones agilizan el desarrollo y reducen los costos, ya que nos dan un camino a seguir. Uno de estos patrones es el patrón Observer.

La idea fundamental del patrón Observer parte de un objeto observable mantiene una lista de observadores o suscriptores que desean ser informados sobre cualquier cambio en su estado, es decir cuando el observable cambia, notifica a todos los observadores registrados y les brinda la información necesaria para que estos puedan realizar una acción en función del cambio. Este patrón genera una dependencia de muchos a uno.

## Ventajas y Desventajas

Todo paradigma de programación trae consigo algunas ventajas y desventajas, a continuación las ventajas y desventajas de la programación reactiva.

* Ventajas

  *  **Mejora la capacidad de respuesta.** Esto significa que los usuarios experimentarán tiempos de carga más rápidos y una interacción más fluida con la aplicación.
  *  **Escalabilidad.** La programación reactiva se adapta bien a entornos con demandas cambiantes, ya sea agregando más recursos o distribuyendo la carga entre varios servidores.
  *  **Modularidad y reutlización.** Al basarse en componentes independientes y desacoplados, facilita la reutilización de código y la implementación de cambios en partes específicas sin afectar el resto.
  *  **Menos consumo de recursos.** Por la gestión eficiente de los datos, se minimiza el consumo de recursos. Esto se traduce en una menor carga para el servidor y una mejor eficiencia energética, lo que puede resultar en ahorro de costos y una menor huella de carbono.

* Desventajas

  *  **Curva de aprendizaje.** Se requeire un proceso de aprendizaje más largo y complejo en comparación con otros paradigmas ya que los desarroladores deben familiarizarse con nuevos conceptos y dominar nuevas herramientas y librerias.
  *  **Complejidad de Código.** La naturaleza asincrónica de la programación reactiva puede resultar en un código más complejo y difícil de entender. 
  *  **Herramientas y librerias específicas.** La programación reactiva a menudo requiere el uso de herramientas y librerías específicas para implementar correctamente los flujos de datos y la comunicación asincrónica.
  *  **Complejidad de depuración.** Debido a la naturaleza asincrónica de la programación reactiva, la depuración de errores puede ser más compleja. El seguimiento de flujos de datos y eventos puede resultar difícil y requerir herramientas y técnicas especiales para facilitar la identificación y resolución de problemas.

## Frameworks

Los frameworks son una especie de esquema que cuenta con diversas funcionalidades que puede ser utilizada en proyectos. Ellos cuentan con herramientas, sistemas, componentes y guías que agilizan el proceso de creación de soluciones. Para cada lenguaje de programación existen varios frameworks que ayudan a implmentar la programación reactiva, por ejemplo en JavaScript:

* RxJS
* React
* Vue.js

También existe ReactiveRX que es un proyecto "Open source" que se encarga de llevar el paradigma reactivo a diversos lenguajes.
* Java - RXJava
* C# - RX.net
* Scala - EXScala
* Dart - RxDart

## Operadores

Los operadores en programación reactiva son elementos clave que permiten a los programadores manipular y transformar secuencias de eventos. Estos operadores pueden ser utilizados para filtrar, mapear, combinar y manipular flujos de datos, lo que resulta fundamental en el desarrollo de aplicaciones reactivas. Se clasifican en operadores de creación, combinación, trasnformación, filtración, condicionales-booleanos, matemáticos y de agregación. Ejemplos:

* Creación
  * Range - Crea un observable que emite una secuencia de números en un rango específico.
* Combinación
  * merge - Combina múltiples observables en uno solo, emitiendo los valores de cada observable a medida que llegan.
  * concat - Concatena múltiples observables, emitiendo los valores de uno antes de pasar al siguiente.
* Transformación
  * Map - Concatena múltiples observables, emitiendo los valores de uno antes de pasar al siguiente.
  * Scan - Aplica una función acumulativa a los elementos emitidos por un observable, acumulando y emitiendo los resultados en cada paso.
* Filtración
  * Filter - Filtra los elementos emitidos por un observable basándose en un predicado o condición.
  * TakeWhile - Emite elementos del observable mientras se cumpla una condición específica.
* Matemáticos y agregación
  * Count - Cuenta la cantidad de elementos emitidos por un observable y emite el resultado.
  * Reduce - Acumula los elementos emitidos por un observable utilizando una función acumulativa y emite el resultado final.