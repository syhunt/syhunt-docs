# Ajuste de Rendimiento

## Cómo manejar escaneos DAST largos

Escanear un sitio web que genera una gran cantidad de contenido dinámico puede llevar mucho tiempo con Syhunt Dynamic. No se trata de un error ni de una limitación, sino de la consecuencia de una decisión de diseño: Syhunt Dynamic **no** limita la profundidad con la que mapea la estructura y los puntos de entrada de un sitio, porque el objetivo es siempre probar el destino por completo. Sin embargo, algunos sitios son extremadamente grandes o generan un número prácticamente infinito de enlaces, lo que se convierte en un problema cuando un escaneo debe terminar dentro de un plazo determinado.

Consideramos que un escaneo DAST contra un sitio con contenido muy dinámico no debería durar más de **tres horas**. Para lograrlo, Syhunt Dynamic ofrece:

- **Escaneo incremental**, que acorta los escaneos repetidos del mismo destino.
- **Un conjunto amplio y creciente de reglas integradas** que aceleran el escaneo de este tipo de sitios. Cada semana se publican nuevas reglas con las actualizaciones de Syhunt.

### Optimización DAST

Cuando las reglas integradas no son suficientes para un sitio web concreto, un experto de Syhunt puede analizarlo a petición y agregar reglas personalizadas. Llamamos a este proceso *optimización DAST*; normalmente solo lleva unas horas.

Las nuevas reglas aceleran el mapeo y guían al escáner hacia las áreas y los puntos de entrada relevantes del sitio, omitiendo el contenido dinámico redundante. Durante la optimización no se lanza ningún ataque contra el sitio web, por lo que no hay riesgo para su integridad ni su disponibilidad. Una vez terminado el trabajo, se publica una nueva versión de Syhunt que contiene las nuevas reglas.

**Para solicitarla, [abra un ticket de soporte](../support/reporting-bugs.md#supportticketcreation) indicando las URL de destino que necesitan optimización DAST.**

## Complementar el DAST con SAST

Para sitios web con contenido muy dinámico, Syhunt recomienda escanear también el código fuente con [Syhunt Code](../scanning/code-scanning.md). El análisis estático cubre rutas de código difíciles de alcanzar mediante el rastreo.

## Acelerar los escaneos de código

La protección antivirus en tiempo real puede ralentizar considerablemente los escaneos de código fuente. Consulte [Cómo evitar la interferencia del antivirus en los pipelines](../scanning/code-scanning.md#advanced_pipeline).
