# Patrón Observer

Es un patrón de diseño que se utiliza para establecer una relación de dependencia uno a muchos entre objetos. En este patrón, un objeto principal, llamado sujeto, mantiene una lista de sus dependientes, llamados observadores. Cuando el estado del sujeto cambia, notifica automáticamente a todos sus observadores para que puedan actualizar su estado o realizar alguna acción específica.

El objetivo es desacoplar el sujeto de sus observadores, de modo que los cambios en el sujeto no afecten directamente a los observadores. Esto permite una mayor flexibilidad y extensibilidad en el diseño de software, ya que se pueden agregar nuevos observadores sin modificar el sujeto.
