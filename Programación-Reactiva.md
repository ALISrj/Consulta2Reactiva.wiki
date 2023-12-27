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
