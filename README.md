# UI sin slop

Reglas de interfaz para agentes de programación: qué eliminar, qué
escribir, qué reutilizar y cómo verificar la pantalla antes de
entregarla. El documento principal es
[`reglas-ui-sin-slop.md`](reglas-ui-sin-slop.md); este README describe
su contenido y su uso.

## Objeto

Los agentes de programación tienden a añadir elementos en exceso a las
interfaces: texto superfluo de aspecto diagnóstico, tarjetas como
contenedor universal y componentes construidos desde cero en cada
proyecto. El resultado puede provocar el rechazo de una aplicación
funcional. Este documento convierte el criterio acumulado en el diseño
de interfaces en instrucciones explícitas y comprobables que un agente
puede aplicar.

## Uso en un proyecto

Debe añadirse una referencia al documento en el fichero de
instrucciones del agente (`AGENTS.md`, `CLAUDE.md` o equivalente):

```markdown
Antes de crear o revisar cualquier interfaz, lee y aplica:
https://raw.githubusercontent.com/miguelpedregosa/ui-sin-slop/main/reglas-ui-sin-slop.md
```

De este modo, el agente consulta siempre la versión vigente, sin
copias locales que queden obsoletas. Para fijar una versión concreta,
debe utilizarse la URL raw de un commit o de una etiqueta en lugar de
`main`.

## Contenido

- **Principios:** criterios generales que rigen el resto del
  documento: eliminar antes que añadir, texto literal, estabilidad
  visual, una acción principal por pantalla y color solo con
  significado, entre otros.
- **Primera y segunda parte:** veinte reglas fundamentales y
  adicionales sobre texto, contenedores, estados, iconos y
  reutilización de componentes.
- **Reglas complementarias:** texto, densidad visual, estados vacíos,
  composición, comportamiento, consistencia y eliminación de código
  huérfano.
- **Tercera parte:** 33 detalles de pulido, aplicables cuando la
  pantalla ya funciona y está libre de elementos superfluos.
- **Cuarta, quinta y sexta parte:** diecisiete reglas adicionales
  sobre fotografía, vocabulario, coherencia entre pantallas, avisos,
  fondos, animación de entrada, numeración de pasos, caracteres
  separadores, saludos de bienvenida, tipografía e iconografía por
  defecto y logotipos sin nombre redundante.
- **Método de revisión:** medición con números en vez de inspección
  a ojo, segunda pasada dedicada solo a borrar, prevalencia de lo que
  el usuario eligió expresamente y excepciones legítimas indicadas en
  cada regla.
- **Auditoría de una interfaz existente:** procedimiento en ocho
  pasos para corregir una aplicación que funciona pero presenta
  aspecto genérico, desde la inspección previa hasta la verificación
  contra el estado anterior, con búsquedas rápidas en el código para
  localizar cada vicio.
- **Referencia de diseño y tokens:** uso de un sistema de diseño
  oficial como referencia de criterio, destilación en un `DESIGN.md`
  mantenido como documento vivo y referencias visuales por aspecto
  antes que descripciones genéricas.
- **Orden de aplicación y lista de verificación:** secuencia de
  trabajo y comprobaciones previas a la entrega de una interfaz.
- **Anexo de reutilización:** primitivos headless como primera opción
  (en Vue, Reka UI), librerías especializadas maduras como segunda
  opción, movimiento y animación también reutilizados, verificación
  en navegador real y contraste con la guía oficial vigente de la
  plataforma antes de implementar.
- **Cláusula de atemporalidad:** los nombres de librerías, herramientas
  y sitios citados son ejemplos de su época. Pueden haber desaparecido,
  cambiado de nombre, quedado abandonados, sido comprometidos o pasado
  a licencia comercial. El documento exige verificar mantenimiento,
  licencia y seguridad en el momento de usar cada uno.
- **Fuentes:** referencias de origen de cada bloque, recogidas al
  final del documento.

## Mantenimiento y contribuciones

Los cambios se proponen mediante rama y pull request, para su revisión
antes de incorporarse a `main`. Solo se incorpora material que aporte
algo notable y no esté ya cubierto por el documento; no se incluyen
componentes premium, únicamente material con licencia de código
abierto. Cada cambio debe explicar en el pull request qué añade y por
qué.

## Licencia

MIT. El documento puede utilizarse, copiarse y adaptarse; las mejoras
pueden proponerse mediante pull request.
