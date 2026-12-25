# UI sin slop

Reglas de interfaz para agentes IA de programación: qué borrar, qué
escribir, qué reutilizar y cómo verificar la pantalla antes de
entregarla. El documento vivo es
[`reglas-ui-sin-slop.md`](reglas-ui-sin-slop.md); este README solo
explica cómo usarlo.

## Por qué existe

Los agentes IA tienden a meter demasiadas cosas en las interfaces:
texto por doquier que parece depuración, tarjetas para todo, y
componentes construidos desde cero en cada proyecto. El resultado
genera rechazo aunque la aplicación funcione. Este fichero convierte
el criterio de quien lleva años haciendo interfaces en instrucciones
explícitas que un agente puede seguir.

## Cómo usarlo en un proyecto

Añade una línea al fichero de instrucciones de tu agente
(`AGENTS.md`, `CLAUDE.md` o equivalente), sustituyendo `USUARIO` por
tu usuario de GitHub:

```markdown
Antes de crear o revisar cualquier interfaz, lee y aplica:
https://raw.githubusercontent.com/USUARIO/ui-sin-slop/main/reglas-ui-sin-slop.md
```

Así el agente lee siempre la última versión, sin copias que se queden
viejas dentro de cada proyecto. Si prefieres fijar una versión
concreta, usa la URL raw de un commit o de una etiqueta en vez de
`main`.

## Qué contiene

- **Parte 1 y 2:** las reglas básicas de «unslop your UI» de
  @gkurttech, convertidas a instrucciones comprobables.
- **Parte 3:** 25 detalles de pulido que la IA no hace por defecto,
  para aplicar cuando la pantalla ya funciona.
- **Reglas fusionadas** de la skill `deslop-ui` de gwevans que no
  duplican las anteriores.
- **Anexo de reutilización:** primitivos headless primero (en Vue,
  Reka UI), librerías especializadas maduras como segunda opción,
  movimiento y animación también reutilizados, y verificación en
  navegador real antes de entregar.
- **Cláusula atemporal:** los nombres de librerías citados son
  ejemplos de su época. Pueden haber desaparecido, cambiado de
  nombre, quedado abandonados, sido comprometidos o pasado a
  licencia comercial. El documento manda verificar mantenimiento,
  licencia y seguridad en el momento de usar cada uno.

## Mantenerlo

Edita `reglas-ui-sin-slop.md`, haz commit y los proyectos que lo
enlazan recogen el cambio en la siguiente sesión del agente. Una
regla nueva por commit, con el porqué en el mensaje: el historial es
la memoria de por qué cada regla existe.

## Licencia

MIT. Úsalo, cópialo y adáptalo a tu forma de trabajar; si lo mejoras,
un pull request es bienvenido.
