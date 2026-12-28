# Reglas de UI sin slop

Instrucciones para un agente IA de programación al crear o revisar interfaces.
Primera parte: las 10 reglas de «How to unslop your UI, Part 1» de
@gkurttech. Segunda parte: las 10 reglas de «How to unslop your UI,
Part 2», del mismo autor. Tercera parte: los 25 detalles de «25 UI
details AI won't do by default», el pulido que se aplica cuando la
pantalla ya funciona. Se fusionan además las reglas de la skill
`deslop-ui` de gwevans que no duplican las anteriores. El anexo final
trata de dónde salen los componentes: reutilizar primitivos headless y
librerías maduras antes que construir desde cero, con la verificación
que hay que hacer en el momento de usarlo porque los nombres citados
pueden haber dejado de ser válidos.

El autor anuncia una parte 3 («Follow for part 3») y una skill en el
hilo de la parte 2; su contenido no se recoge aquí porque aún no se ha
revisado.

Aplícalas por defecto en toda UI nueva y en toda revisión de UI existente.
Si una regla choca con un requisito explícito del usuario, cumple el
requisito y señala el choque en una línea; no lo resuelvas en silencio
añadiendo más elementos.

## Principios

- **Borrar antes que añadir.** Ante la duda entre añadir un elemento o no,
  no lo añadas. Cada texto, tarjeta, badge y filtro debe ganarse su sitio
  respondiendo a una tarea concreta del usuario.
- **Literal antes que ingenioso.** La interfaz dice lo que es y lo que hace.
  Nada de eslóganes, metáforas ni tono de marketing dentro del producto.
- **La normalidad no se etiqueta.** Solo se resalta lo excepcional, lo que
  exige atención o una acción.
- **Estabilidad visual.** Nada salta, se desplaza ni aparece empujando lo
  que el usuario ya está mirando o a punto de pulsar.
- **Patrones probados antes que invención.** Si una app real y consolidada
  resuelve el flujo de una forma, empieza por ahí.
- **Una pantalla, una acción principal.** Todo lo demás es secundario o sobra.
- **Reutilizar antes que reinventar.** El mismo problema se resuelve con
  el mismo componente en toda la pantalla y en las pantallas hermanas.
  Antes de crear un control, busca si ya existe en el proyecto.
- **Color solo con significado.** Si un color, un punto o un brillo no
  codifica un estado real, no va.
- **Cada dato, una vez.** Un dato repetido en la misma página es texto
  de depuración: se deja donde se actúa sobre él y se borra del resto.

## Primera parte: las 10 reglas

### 1. Sin bordes izquierdos de colores decorativos

- **Haz:** tarjetas y filas con fondo neutro y, si hace falta separarlas,
  un borde completo y sutil o un divisor. El color se reserva para estados
  reales y excepciones (regla 6).
- **Evita:** `border-left` de colores distintos por fila, categoría o
  elemento «para dar vida». Si cada fila tiene un color, el color no
  significa nada.
- **Señal de slop:** una lista que parece un arcoíris sin que el color
  codifique ninguna información que el usuario necesite.

### 2. Borra el texto extra

- **Haz:** deja la etiqueta y, solo si aporta un dato nuevo, un dato.
  En formularios, la etiqueta basta; la ayuda solo aparece donde el formato
  o la consecuencia no son obvios.
- **Evita:** explicaciones redundantes, subtítulos que repiten la etiqueta
  con otras palabras y textos de ayuda bajo cada campo por sistema.
- **Prueba:** borra la línea y pregúntate si el usuario pierde información
  necesaria para actuar. Si no la pierde, la línea no vuelve.
- **Ejemplo:** «Archivos» a secas, no «Archivos — gestiona y organiza todos
  tus archivos desde un solo lugar».

### 3. Nunca anides modales

- **Haz:** resuelve selección y creación dentro del mismo modal: buscador
  con autocompletado, resultados en línea y elementos elegidos como chips
  que se pueden quitar. Si crear algo exige un formulario largo, usa una
  página o un paso dentro del mismo flujo, no otro modal.
- **Evita:** abrir un modal desde otro modal («Seleccionar cliente» →
  «Nuevo cliente» → «Seleccionar dirección»…). Cada nivel entierra el
  contexto y multiplica las salidas.
- **Señal de slop:** necesitas recordar en qué modal estabas para saber
  dónde volverás al cerrar.

### 4. Copy plano y literal

- **Haz:** nombra las cosas por lo que son: «Archivos», «Copias de
  seguridad», «Pedidos», «Ajustes». Los botones dicen la acción exacta:
  «Guardar», «Eliminar pedido», «Pagar 42,00 €».
- **Evita:** frases de marketing dentro del producto («Tus archivos, por
  fin libres», «Tu negocio, sin límites»), saludos decorativos y verbos
  vagos («Continuar», «Empezar») cuando la acción real tiene nombre.
- **Prueba:** si el texto serviría igual en una landing que en la app,
  no pertenece a la app.

### 5. Critica la UI y borra más

- **Haz:** al terminar una pantalla, haz una pasada de crítica buscando qué
  sobra, y borra. Quédate con la lista o el contenido principal y la acción
  principal.
- **Evita:** saludos («¡Hola de nuevo!»), tarjetas de métricas decorativas
  que nadie usa para decidir, filtros que no aportan sobre los datos reales
  y metadatos secundarios en cada fila.
- **Prueba:** por cada bloque, responde «¿qué decisión o acción permite
  esto?». Si la respuesta es «queda bien» o «rellena», fuera.
- **Orden de borrado:** primero saludos y eslóganes, luego métricas
  decorativas, luego filtros sin uso, luego metadatos secundarios.

### 6. Badges solo para excepciones

- **Haz:** resalta solo lo anómalo o accionable: «Retrasado», «Sin stock»,
  «Pago rechazado». El estado normal se expresa, si hace falta, con texto
  plano en la fila («Entregado el 18 dic», «Llega el 23 dic»).
- **Evita:** un badge por fila para estados normales («Entregado», «En
  hora», «Activo»). Si todo lleva badge, ningún badge llama la atención.
- **Prueba:** en una lista sana, la mayoría de filas no llevan badge. Si
  todas lo llevan, sobran badges, no faltan.

### 7. Sin layout shift

- **Haz:** reserva el espacio antes de que cargue el contenido: dimensiones
  o `aspect-ratio` en imágenes y medios, altura mínima en bloques que se
  rellenan con datos y hueco fijo para barras, avisos y botones que aparecen
  tarde.
- **Evita:** imágenes sin tamaño que empujan el texto al cargar, contenido
  que se inserta encima de lo visible y botones que se mueven justo cuando
  el usuario va a pulsarlos.
- **Prueba:** recarga con red lenta. Si algo que ya se veía cambia de sitio,
  hay layout shift y se corrige reservando espacio, no ocultando la pantalla.

### 8. Fila completa clicable

- **Haz:** toda la fila es el enlace o botón que lleva al detalle, con un
  chevron (›) como pista visual de que se puede entrar. Área de pulsación
  amplia, foco visible y activable con teclado.
- **Evita:** un «Ver» o «Editar» pequeño a la derecha como única zona
  clicable mientras el resto de la fila no hace nada.
- **Cuidado:** si la fila contiene acciones propias (eliminar, un interruptor),
  esas acciones siguen siendo controles separados; no anides botones dentro
  del botón de la fila.

### 9. Estudia apps reales antes de inventar

- **Haz:** antes de diseñar un flujo, recuerda cómo lo resuelven las apps
  consolidadas del mismo tipo y parte de ese patrón. Ejemplo: en un
  checkout, el total va junto al botón de pagar, al final, donde el usuario
  decide.
- **Evita:** inventar navegación, pasos o colocaciones «originales» para
  problemas ya resueltos mil veces. La originalidad se gasta en el producto,
  no en esconder el botón de pagar.
- **Prueba:** si tu flujo difiere del patrón habitual, debes poder decir en
  una frase qué gana el usuario con la diferencia. Si no, vuelve al patrón.

### 10. Un solo skeleton, con la forma del contenido

- **Haz:** la pantalla de carga reproduce la estructura de lo que va a
  aparecer: filas de lista si es una lista, con el mismo número aproximado
  de líneas y la misma disposición. Al llegar los datos, nada cambia de sitio
  (regla 7).
- **Evita:** bloques genéricos, tarjetas fantasma que no se parecen al
  contenido final y varios skeletons distintos para la misma pantalla.
- **Prueba:** superpón mentalmente el skeleton y el contenido cargado. Si las
  siluetas no coinciden, el skeleton está mal.

## Segunda parte: otras 10 reglas anti-slop

### 1. Sin resplandores ni degradados (no glows or gradients)

- **Haz:** superficies planas: tarjeta en gris claro o fondo neutro y
  botón principal en negro o en el color sólido del sistema. El color
  solo con significado (regla 1 de la primera parte).
- **Evita:** degradados morados o azules, resplandores (glow) tras
  tarjetas y botones y sombras de colores «para dar vida».
- **Señal de slop:** la pantalla se reconoce como generada por IA antes
  de leer una sola palabra.

### 2. Los emojis no son iconos (emoji are not icons)

- **Haz:** en menús y navegación, iconos lineales sencillos de un mismo
  set, mismo trazo y mismo tamaño.
- **Evita:** emojis como icono de menú, de sección o de acción. Cada
  plataforma los dibuja distinto y rompen la alineación.
- **Prueba:** mira la columna de iconos: todos parecen de la misma
  familia o hay un emoji colado.

### 3. Sin puntos de «en directo» falsos (no fake live dots)

- **Haz:** el punto verde solo en lo que está ocurriendo ahora: la
  llamada en curso, con su hora de inicio y su botón de unirse. Es la
  excepción que marca la regla 6 de la primera parte.
- **Evita:** puntos verdes o pulsantes en elementos futuros, programados
  o simplemente «activos». Si nada está pasando, nada late.
- **Prueba:** por cada punto, responde «¿qué está ocurriendo ahora
  mismo?». Sin respuesta, fuera el punto.

### 4. Sin etiquetas eyebrow (no eyebrow labels)

- **Haz:** el titular va directo. Si hace falta contexto, va en el
  titular o en una línea de texto plano debajo.
- **Evita:** la etiqueta pequeña en mayúsculas sobre el titular
  («• POTTERY, REIMAGINED»), la numeración decorativa «01 / 02» y las
  mayúsculas como adorno.
- **Prueba:** borra la etiqueta: si el titular se sigue entendiendo, la
  etiqueta era decoración (regla 2 de la primera parte).

### 5. Arregla la barra de desplazamiento (fix your scrollbar)

- **Haz:** barra fina y discreta, integrada en el diseño, que aparece
  al hacer scroll o al pasar el cursor y no empuja el contenido.
- **Evita:** la barra gruesa por defecto del sistema con flechas,
  pegada a una interfaz por lo demás cuidada.
- **Prueba:** haz scroll en la zona principal: la barra se nota solo
  cuando la necesitas y nada cambia de sitio al aparecer (regla 7 de
  la primera parte).

### 6. Los botones nombran la acción (buttons name the action)

Es la regla 4 de la primera parte aplicada a botones; no se repite,
solo se afina:

- **Haz:** «Enviar invitación», «Crear periodo», «Archivar clase»
  (en el vídeo: «Send invite», «Create term», «Archive class»).
- **Evita:** «Enviar», «Aceptar», «Confirmar» («Submit», «OK»,
  «Confirm») cuando el usuario debe adivinar qué se envía o se confirma.
- **Prueba:** lee solo los botones de la pantalla: se sabe qué hace
  cada uno sin leer nada más.

### 7. Menos tamaños de fuente (use fewer font sizes)

- **Haz:** jerarquía con pocos tamaños de una escala del sistema
  (titular, cuerpo, secundario) y peso o color para el resto.
- **Evita:** tamaños sueltos por elemento. En el ejemplo del vídeo una
  página mezclaba 56, 36, 27, 23 y 33 sin sistema.
- **Prueba:** lista los tamaños usados en la pantalla: si son más de
  cuatro o cinco, sobran; cada tamaño debe tener un rol.

### 8. Sin caracteres raros de adorno (avoid unusual characters)

- **Haz:** encabezados limpios, solo con el texto del apartado.
- **Evita:** símbolos raros como icono o adorno (¶, §1, §2 en
  apartados), viñetas exóticas y separadores decorativos.
- **Señal de slop:** un símbolo que el usuario tiene que descifrar y
  que no aporta información ni acción.

### 9. No inventes cifras (don't invent numbers)

- **Haz:** solo datos reales y comprobables. Si no hay dato, se quita
  la cifra y queda el mensaje, que suele bastar.
- **Evita:** estadísticas inventadas de relleno: «12,000+ shops»,
  «99.9% uptime», «4.9/5 rating» sin fuente ni medición detrás.
- **Prueba:** por cada cifra, di de dónde sale. Si la respuesta es
  «quedaba bien», la cifra se borra.

### 10. Reutiliza componentes (reuse components)

- **Haz:** el mismo control para lo mismo en toda la pantalla y en las
  pantallas hermanas. Antes de crear un componente, busca el que ya
  existe en el proyecto o en la librería que el proyecto ya usa; no
  escribas un motor nuevo para pintar modales en cada proyecto.
- **Evita:** tres controles para lo mismo. En el ejemplo del vídeo,
  ajustes de notificaciones mezclaban interruptor, desplegable
  «Enabled» y botones On/Off; corregido: todos interruptores.
- **Prueba:** agrupa los controles por función: cada función tiene un
  único tipo de control, con el mismo aspecto y comportamiento.

## Reglas fusionadas de la skill `deslop-ui`

Reglas de la skill `deslop-ui` de gwevans que no duplican las dos
partes anteriores, en el mismo formato.

### Texto: una vez, un término, en su sitio

- **Haz:** cada dato una sola vez por página y un término por concepto
  en todas las superficies (si es «pedido» aquí, es «pedido» en el
  botón, el título y el correo). Las explicaciones secundarias van en
  tooltips, no en la página.
- **Evita:** repetir el mismo dato en cabecera, tarjeta y pie «por si
  acaso», y sinónimos rotando para el mismo concepto.
- **Prueba:** busca el dato en la página: aparece una vez, donde se
  actúa sobre él.

### Menos UI: bordes, datos e iconos

- **Haz:** los mínimos bordes posibles y nunca anidados (un borde
  dentro de otro); separar con espacio o un divisor antes que con una
  caja. Iconos solo si significan algo, del mismo set (parte 2,
  regla 2).
- **Evita:** datos de poco valor que nadie usa para actuar
  (contadores, marcas de tiempo, KPI y barras de compartir de
  relleno), iconos decorativos y en especial iconos de estrellitas
  para señalar «esto es IA».
- **Prueba:** quita el borde, el dato o el icono: si nadie pierde una
  decisión, no vuelve.

### Estados vacíos honestos

- **Haz:** oculta la sección que no aplica. El estado vacío solo lleva
  llamada a la acción si el usuario puede añadir el dato que falta, y
  dice qué obtendrá de la función.
- **Evita:** secciones vacías con ilustración y texto de relleno, y
  botones que llevan a un callejón sin salida.
- **Prueba:** en cada estado vacío, el usuario puede hacer algo real o
  la sección no se muestra.

### Layout: proximidad y un elemento dominante

- **Haz:** principio de proximidad: cada control junto a lo que cambia
  y lo relacionado agrupado, con más aire entre grupos que dentro del
  grupo. El contenido principal visible sin scroll en un portátil de
  14 pulgadas. Un elemento dominante por vista. Padding en el padre,
  no en cada hijo; una alineación por sección; controles hermanos del
  mismo tamaño.
- **Evita:** controles lejos de su efecto, todo con el mismo peso
  visual y márgenes repetidos hijo a hijo que descuadran la columna.
- **Prueba:** entrecierra los ojos: se distingue un elemento principal
  y los grupos se leen sin leer texto.

### Comportamiento: resumen, un primario y URL compartible

- **Haz:** en listas largas, resumen primero y «Mostrar más» para el
  resto. Un solo botón primario relleno por vista; el resto,
  secundarios o de texto. Pestañas y filtros en la URL, para que la
  vista se pueda compartir y sobreviva a recargar.
- **Evita:** volcar la lista entera de golpe, tres botones rellenos
  compitiendo y estado de filtros que se pierde al recargar o al
  copiar el enlace.
- **Prueba:** recarga y comparte el enlace: se ve la misma vista, con
  la misma pestaña y los mismos filtros.

### Consistencia: hermanas, monospace y gráficos

- **Haz:** reutiliza el componente existente (parte 2, regla 10) y
  aplica cada cambio a todas las páginas hermanas, no solo a la que
  tocaste. Monospace solo para texto de máquina literal (código,
  identificadores, cifras alineadas). Gráficos con líneas rectas y
  marcas cuadradas, sin suavizados que inventen datos entre puntos.
- **Evita:** corregir una pantalla y dejar sus hermanas con el patrón
  viejo, y monospace como adorno «técnico» en texto normal.
- **Prueba:** abre dos pantallas hermanas lado a lado: mismo control,
  mismo término, mismo aspecto.

### Proceso: limpiar el código zombi

- **Haz:** al quitar UI, borra también el código que queda detrás:
  componentes sin uso, estilos huérfanos, textos y traducciones que ya
  no se muestran.
- **Evita:** dejar el componente «por si acaso» sin renderizar: es
  slop en el código y el siguiente agente lo resucitará.
- **Prueba:** busca referencias a lo borrado: no queda ninguna viva.

## Tercera parte: 25 detalles que la IA no hace por defecto

Estos detalles son pulido, no estructura. Se aplican **después** de que la
pantalla ya funciona y ya pasó las reglas anti-slop: sin texto de depuración, sin
elementos de relleno y con una acción principal clara. Ningún detalle
justifica añadir texto, badges ni tarjetas que las reglas anteriores
mandaban borrar.

- **No todos en todas partes.** Elige los que resuelven un problema real de
  esa pantalla: feedback de una acción, continuidad entre estados o un
  gesto que el usuario ya intenta hacer. Si un detalle no comunica nada,
  es decoración y sobra.
- **Respeta `prefers-reduced-motion`.** Con esa preferencia activa, elimina
  desplazamientos, escalas, sacudidas y efectos de decodificación; deja el
  cambio de estado instantáneo o con un fundido breve. El feedback nunca
  depende solo de la animación: el estado final se ve igual sin ella.
- **Nada de esto crea layout shift** (regla 7): las animaciones mueven
  píxeles, no empujan el contenido que el usuario está leyendo o pulsando.
- **Duración corta y con salida.** Si el usuario tiene que esperar a que
  termine una animación para seguir, la animación estorba: acórtala o
  quítala. Toda animación se puede interrumpir con la siguiente acción.

### 1. Triángulo seguro en submenús (safe triangle)

- **Haz:** al abrir un submenú, define un triángulo invisible entre el
  cursor, la esquina superior y la esquina inferior del submenú. Mientras
  el cursor se mueve dentro de ese triángulo hacia el submenú, los demás
  ítems del menú ignoran el hover y el submenú no se cierra.
- **Evita:** que el submenú se cierre o cambie al mover el cursor en
  diagonal cruzando ítems vecinos, obligando a moverse en «L».
- **Prueba:** mueve el cursor en diagonal desde el ítem hasta el submenú,
  cruzando otros ítems: el submenú sigue abierto y llegas sin desvíos.

### 2. Mantener pulsado para borrar (hold to delete)

- **Haz:** en acciones destructivas irreversibles, exige mantener pulsado:
  la barra de progreso se llena en unos 2 s y, si se suelta antes, se vacía
  en unos 0,2 s sin hacer nada. Solo al completarse se ejecuta el borrado.
- **Evita:** el popup de confirmación para todo, y el borrado instantáneo
  de un solo clic en algo irreversible. Si la acción tiene deshacer
  (undo), un clic y undo es mejor que mantener pulsado.
- **Prueba:** suelta a mitad: no pasa nada y la barra retrocede rápido.
  Mantén hasta el final: se borra una sola vez, sin popup.

### 3. Esquinas concéntricas (concentric corners)

- **Haz:** cuando un elemento redondeado va dentro de otro con padding,
  radio exterior = radio interior + padding. Así el hueco entre ambos es
  igual en la esquina que en el lado recto.
- **Evita:** usar el mismo radio dentro y fuera: en la esquina el hueco se
  estrecha y se nota «casi bien», que es peor que mal.
- **Prueba:** mide el hueco en el lado y en la diagonal de la esquina:
  debe ser el mismo.

### 4. Números tabulares (tabular numbers)

- **Haz:** en cifras que cambian (contadores, temporizadores, precios,
  tablas), aplica `font-variant-numeric: tabular-nums` para que todos los
  dígitos ocupen el mismo ancho.
- **Evita:** cifras proporcionales en valores que se actualizan: cada
  cambio de dígito desplaza el texto y el número «tiembla».
- **Prueba:** deja un contador corriendo: ningún carácter vecino se mueve
  al cambiar los dígitos.

### 5. Menús que nacen del botón (origin-aware menus)

- **Haz:** el menú o popover crece desde el botón que lo abre:
  `transform-origin` en el punto del botón y escala/opacidad desde ahí.
  El usuario ve de dónde sale y a dónde vuelve al cerrarse.
- **Evita:** que aparezca escalando desde su propio centro o con un fundido
  sin origen, flotando sin relación con lo que se pulsó.
- **Prueba:** al abrir y cerrar, el movimiento apunta al botón; si tapas
  el botón, el origen se sigue adivinando.

### 6. Pulso de confirmación (pulse to confirm)

- **Haz:** cuando una acción cambia algo fuera de la vista inmediata
  (añadir al carrito, guardar en favoritos), da un pequeño pulso al
  elemento que cambió, p. ej. el contador del carrito: escala breve y
  vuelta a su sitio.
- **Evita:** que el clic no produzca ninguna señal visible, y también
  confirmar con un toast o un texto lo que un pulso ya dice.
- **Prueba:** pulsa «Añadir» mirando el contador: se nota el cambio sin
  leer nada. El pulso no desplaza a sus vecinos.

### 7. La tarjeta se expande hasta ser la página (expand the element)

- **Haz:** al abrir el detalle, la tarjeta pulsada se expande y se
  convierte en la página de detalle (transición de elemento compartido,
  p. ej. View Transitions): misma imagen, mismo título, creciendo hasta
  su sitio final.
- **Evita:** que una página nueva aparezca de golpe sin relación visual
  con lo pulsado, obligando a reubicarse.
- **Prueba:** sigue la tarjeta con la vista durante la transición: nunca
  la pierdes ni «salta» a otro sitio. Al volver, se encoge a su hueco.

### 8. Intercambio de icono con desenfoque (blurred icon swap)

- **Haz:** al cambiar un icono por otro en el mismo sitio (copiar →
  check), desenfoca ligeramente durante el intercambio y enfoca el nuevo:
  el cambio se siente suave en vez de un corte.
- **Evita:** el reemplazo instantáneo de un glifo por otro, que se lee
  como un parpadeo o un error de render.
- **Prueba:** copia algo y mira el icono: se entiende el cambio sin
  sobresalto y el tamaño del botón no varía.

### 9. Rebote elástico al final de la lista (rubber band scroll)

- **Haz:** al llegar al final de una lista o zona con scroll, permite un
  ligero estiramiento elástico que vuelve a su sitio: indica «esto es el
  final».
- **Evita:** el tope seco sin señal, que se confunde con que la pantalla
  se ha congelado o no ha cargado más.
- **Prueba:** sigue haciendo scroll al final: hay resistencia elástica y
  rebote, y ningún contenido queda desplazado al soltar.

### 10. Escenario para el foco (stage the focus)

- **Haz:** al abrir un diálogo, oscurece el fondo y encógelo muy
  ligeramente, como si retrocediera: la mirada va al diálogo sin esfuerzo.
- **Evita:** el diálogo sobre un fondo intacto y a plena luz, compitiendo
  con todo lo que hay detrás.
- **Prueba:** abre el diálogo: el fondo se percibe «detrás» y quieto; al
  cerrar, vuelve a su tamaño sin salto.

### 11. Modo oscuro que se expande (dark mode wipe)

- **Haz:** el cambio de tema se expande desde el botón que lo activa
  (wipe circular que cubre la pantalla), de modo que se ve qué causó el
  cambio y en qué dirección va.
- **Evita:** el flash instantáneo de toda la pantalla, que deslumbra y no
  deja claro si el clic funcionó o la página se recargó.
- **Prueba:** alterna el tema: la onda nace en el botón y ningún texto
  queda ilegible a mitad de transición.

### 12. Números que ruedan (rolling numbers)

- **Haz:** al cambiar una cifra, los dígitos ruedan en la dirección del
  cambio (suben si el número sube, bajan si baja), con un indicador breve
  de cuánto cambió cuando ese dato importa (p. ej. «+3»).
- **Evita:** el reemplazo instantáneo sin dirección, y rodar cifras que
  cambian tan a menudo que la animación nunca termina.
- **Prueba:** suma y resta: la dirección del rodillo coincide con el signo
  del cambio y el valor final se lee sin esperar.

### 13. Texto que se decodifica (text decode)

- **Haz:** en momentos puntuales de estado («Acceso concedido», un código
  aceptado), el texto nuevo se decodifica letra a letra (efecto scramble)
  hasta fijarse. Una vez por momento, no como adorno permanente.
- **Evita:** aplicarlo a títulos, navegación o cualquier texto que el
  usuario necesite leer para actuar: ahí el texto aparece ya legible
  (regla 4).
- **Prueba:** el efecto dura menos de un segundo, el texto final es el
  literal y con `prefers-reduced-motion` aparece directamente.

### 14. Elevar al arrastrar (drag lift)

- **Haz:** al empezar a arrastrar una fila o tarjeta, elévala (sombra y
  escala ligera) y anima al resto haciendo sitio en tiempo real, con el
  hueco visible donde caerá al soltar.
- **Evita:** arrastrar un elemento plano sin sombra mientras la lista solo
  se reordena al soltar, a ciegas.
- **Prueba:** arrastra despacio por la lista: siempre sabes qué llevas y
  dónde va a caer; al soltar, nada salta.

### 15. Avatares que se despliegan (avatar fan-out)

- **Haz:** los avatares solapados de un grupo se despliegan al pasar el
  cursor (o al tocar), separándose y mostrando quién es quién.
- **Evita:** la pila de avatares muda, donde no se sabe quiénes son ni
  cuántos hay sin entrar a otra pantalla.
- **Prueba:** pasa el cursor por la pila: se abre sin empujar el contenido
  vecino y cada avatar se identifica.

### 16. Notificaciones en pila (toast stack)

- **Haz:** los toasts se apilan en una pila compacta (se ve el primero y
  el borde de los demás) y se expanden al pasar el cursor para leerlos o
  descartarlos.
- **Evita:** la columna de notificaciones que tapa media pantalla, y
  generar un toast por cada microacción que un pulso (detalle 6) ya
  confirma.
- **Prueba:** dispara tres avisos seguidos: ocupan el sitio de uno, se
  expanden al hover y ninguno tapa la acción principal.

### 17. Acciones tras swipe (swipe actions)

- **Haz:** en listas táctiles, las acciones de fila (archivar, borrar)
  viven tras deslizar la fila, con el color y el icono revelándose al
  deslizar. La fila en reposo queda limpia.
- **Evita:** un botón por acción en cada fila (ruido permanente, regla 5)
  y acciones solo tras swipe sin ninguna pista ni alternativa accesible:
  debe existir otro camino (detalle, menú) para quien no desliza.
- **Prueba:** desliza media fila: se ve qué acción viene y puedes volver
  atrás sin ejecutarla. Con teclado o lector de pantalla, la acción
  también existe.

### 18. Check que se dibuja (checkmark draw)

- **Haz:** tras el spinner de una operación (pago, envío), el check de
  éxito se dibuja con el trazo animado: el «hecho» se siente ganado y
  cierra el flujo.
- **Evita:** que el spinner desaparezca y aparezca un check estático sin
  transición, o celebrar con confeti y texto lo que el check ya dice.
- **Prueba:** completa un pago de prueba: spinner → trazo → estado final
  legible, sin texto extra de enhorabuena.

### 19. Profundidad en carruseles (carousel depth)

- **Haz:** en un carrusel, el tamaño y la opacidad muestran qué tarjeta
  está activa: la central plena, las vecinas algo menores y atenuadas,
  asomando para invitar a deslizar.
- **Evita:** tarjetas idénticas cortadas por el borde sin jerarquía, donde
  no se sabe cuál es la actual ni si hay más.
- **Prueba:** de un vistazo se sabe la tarjeta activa y que hay más a los
  lados; al deslizar, la jerarquía se transfiere sin salto.

### 20. Borrado que se cierra (delete collapse)

- **Haz:** al borrar una fila, primero se desvanece (fade out) y después
  el hueco se cierra animando la altura: la lista se reacomoda suave.
- **Evita:** que la fila desaparezca de golpe y todo lo de abajo salte
  hacia arriba (layout shift, regla 7), perdiendo el punto de lectura.
- **Prueba:** borra una fila del medio: las de abajo suben animadas y tu
  vista no pierde el sitio. Si hay deshacer, la fila vuelve igual.

### 21. Pestañas que se deslizan (sliding tabs)

- **Haz:** el resaltado de la pestaña activa se desliza hasta la siguiente
  al cambiar, siguiendo el dedo o el clic: se ve de dónde viene y a dónde
  va.
- **Evita:** que el resaltado parpadee de una pestaña a otra sin recorrido,
  como si fueran dos estados sin relación.
- **Prueba:** cambia de pestaña varias veces: el indicador viaja siempre,
  nunca aparece ya puesto en destino.

### 22. Entrada escalonada (staggered entrance)

- **Haz:** al aparecer una pantalla o lista, el contenido entra pieza a
  pieza con retardos pequeños y escalonados (decenas de ms entre
  elementos), guiando la mirada en orden de lectura.
- **Evita:** todo el bloque apareciendo de golpe, y el escalonado lento
  que hace esperar para leer o pulsar lo último. Nada interactivo espera
  a su animación para funcionar.
- **Prueba:** recarga la vista: la entrada se percibe ordenada y en menos
  de medio segundo todo está usable.

### 23. Like optimista (optimistic like)

- **Haz:** muestra el resultado al instante (like puesto, contador +1) y
  sincroniza con el servidor después. Si la petición falla, revierte el
  estado y avisa de forma breve.
- **Evita:** esperar a la respuesta del servidor para pintar el like: el
  retraso se lee como que el clic no hizo nada y provoca doble clic.
- **Prueba:** con red lenta simulada, el like responde al momento; con la
  petición forzada a fallar, vuelve atrás y se entiende por qué.

### 24. Sacudida de error (error shake)

- **Haz:** ante un código o PIN incorrecto, sacude el campo rápidamente y
  marca el estado de error de forma visible (borde y mensaje literal):
  el fallo se nota sin leer.
- **Evita:** solo un texto gris pequeño bajo el campo como única señal de
  error, fácil de no ver (y de no asociar al campo).
- **Prueba:** mete un código mal: la sacudida y el estado se perciben al
  instante; el mensaje dice qué pasó y qué hacer, en una línea.

### 25. Tooltips instantáneos tras el primero (instant tooltips)

- **Haz:** el primer tooltip de una barra espera su retardo habitual; una
  vez mostrado uno, los siguientes de la misma barra aparecen al instante
  al moverte entre iconos, hasta que sales de la barra.
- **Evita:** el retardo completo en cada icono cuando el usuario ya está
  explorando la barra, y tooltips instantáneos desde el primer hover, que
  saltan sin querer al pasar el cursor.
- **Prueba:** espera el primer tooltip y recorre la barra: los demás
  siguen al cursor sin espera; al salir y volver, el retardo regresa.

### Detalles añadidos después (de «17 more UI details», @the_luckforest)

### 26. Errores pacientes (patient error messages)

- **Haz:** en un formulario, espera a que la persona salga del campo
  (o intente enviar) para mostrar el error. Mientras escribe, el
  campo aún no está mal: está a medias.
- **Evita:** marcar en rojo y gritar «email no válido» en la segunda
  letra. El error prematuro castiga por obedecer.
- **Prueba:** escribe un email despacio: ningún error hasta salir
  del campo; al volver y corregirlo, el error desaparece en cuanto
  el valor es válido, sin esperar a salir otra vez.

### 27. Acepta cualquier formato (accept any format)

- **Haz:** en campos con formato —teléfono, tarjeta, IBAN, código—
  acepta espacios, guiones y paréntesis tal como se teclean o se
  pegan, y limpia el formato al validar y guardar. Muestra los
  números largos agrupados (16 dígitos en grupos de cuatro) para
  poder revisarlos de un vistazo.
- **Evita:** rechazar un número correcto por llevar espacios, u
  obligar a teclearlo en el formato exacto que espera el backend.
  El formato es problema de la máquina, no de la persona.
- **Prueba:** pega el número con espacios y guiones de un correo:
  entra, se valida y se muestra agrupado sin que hayas tocado nada.

### 28. Estado dentro del botón (status in the button)

- **Haz:** al guardar o enviar, el propio botón muestra el estado:
  «Guardando…», luego «Guardado» un instante, y vuelve a su texto.
  El feedback vive donde estaba la mirada y el dedo.
- **Evita:** un toast en la esquina contraria como única confirmación
  de la acción que acabas de hacer, o bloquear la pantalla entera
  por un guardado de medio segundo.
- **Prueba:** guarda con red lenta: el botón cuenta qué pasa sin
  que muevas la vista; si falla, el botón vuelve y el error se
  explica junto a él.

### 29. Alineación óptica (optical alignment)

- **Haz:** centra los iconos a ojo, no solo a regla: un triángulo de
  play, una flecha o un icono asimétrico se desplazan uno o dos
  píxeles hasta que *parecen* centrados dentro de su botón o círculo.
- **Evita:** dar por bueno el centrado matemático cuando el ojo ve
  el icono caído a un lado. La geometría manda en el código; la
  percepción manda en la pantalla.
- **Prueba:** mira el botón sin medir: si tu ojo tropieza, se mueve
  el icono, no se discute con el ojo.

### 30. Titulares equilibrados (balanced headlines)

- **Haz:** reparte las líneas de un titular para que ninguna quede
  con una sola palabra huérfana (`text-wrap: balance` donde la
  plataforma lo resuelva). Lo mismo para descripciones cortas
  (`text-wrap: pretty` contra huérfanas al final del párrafo).
- **Evita:** el titular de tres líneas con «ahora.» solo en la
  tercera, que se lee como un descuido aunque el texto sea bueno.
- **Prueba:** estrecha la ventana poco a poco: el titular se
  reparte sin dejar palabras sueltas en ninguna anchura.

### 31. Desvanecido al borde (fade at the edge)

- **Haz:** en listas o carruseles con más contenido fuera de vista,
  desvanece el borde por donde continúa: es la señal de «hay más»
  sin flechas ni texto.
- **Evita:** cortar la lista a ras con un elemento entero, que se
  lee como «esto es todo», o añadir un «desliza →» de depuración.
- **Prueba:** sin tocar nada se entiende que la lista sigue; al
  llegar al final, el desvanecido desaparece.

### 32. Imagen borrosa que se afina (blurry to sharp)

- **Haz:** mientras una imagen carga, muestra su versión borrosa o
  un fondo de su color dominante en el hueco exacto que ocupará, y
  afínala al llegar. El hueco reservado ya lo pide la regla 7; esto
  evita además el fogonazo blanco.
- **Evita:** huecos blancos que parpadean y luego empujan el texto,
  o spinners sobre cada foto de una galería.
- **Prueba:** con red lenta, la página se lee entera con las
  imágenes aún borrosas y nada se mueve cuando se afinan.

### 33. Botón que se hunde (button press)

- **Haz:** al pulsar, el botón se encoge ligeramente (escala en
  torno a 0,97) mientras está presionado y vuelve al soltar. Es la
  respuesta física que confirma el toque antes que cualquier
  resultado.
- **Evita:** botones que no reaccionan hasta que llega la respuesta,
  que invitan al doble clic, y hundimientos exagerados de juguete.
- **Prueba:** mantén pulsado: se nota el hundimiento; suelta fuera
  del botón: vuelve sin disparar la acción. Respeta
  `prefers-reduced-motion` como el resto del pulido.

## Cuarta parte: 10 reglas más (de «How to unslop your UI, part 3»)

Cuatro de las diez ya estaban cubiertas —color solo con significado,
un solo botón principal, menos bordes y nunca anidados, alineación
exacta a la retícula—. Estas seis son las que faltaban:

### 1. No dibujes tus fotos

- **Haz:** si el hueco es para una foto —producto, alojamiento,
  persona—, pon una foto real o deja el hueco honesto con su
  estado vacío. La ilustración tiene su sitio: donde ilustra, no
  donde finge ser una fotografía.
- **Evita:** degradados, ilustraciones o imágenes generadas
  ocupando el lugar de la foto que el usuario espera ver para
  decidir. Se detecta al instante y huele a relleno.
- **Prueba:** en un listado, todas las tarjetas muestran foto real
  o ninguna finge tenerla; ninguna mezcla.

### 2. Nunca el icono de destellos

- **Haz:** si una función usa IA, dilo con el verbo —«Resumir»,
  «Corregir»— y, si hace falta icono, uno que diga qué hace la
  acción, no que es mágica.
- **Evita:** el icono de destellos (✨) como marca de «esto es IA»:
  es el cliché visual de la generación automática y no informa de
  nada.
- **Prueba:** busca destellos en la interfaz: cero. Cada botón de
  IA se entiende por su texto.

### 3. Fechas y números, de una sola manera

- **Haz:** fija un formato único para fechas, horas, moneda y
  cifras —con la localización del usuario— y aplícalo en toda la
  interfaz: tablas, tarjetas, correos y notificaciones. La
  abreviatura («1,4 mil») solo donde el espacio la exija y siempre
  la misma.
- **Evita:** mezclar «4 ene 2027» con «12/01/26» y «1.250,00 €» con
  «980 EUR» y «2310€» en la misma tabla. Cada formato distinto es
  una microduda para quien lee.
- **Prueba:** recorre tres pantallas con fechas e importes: mismo
  formato en las tres, sin excepción.

### 4. Borra las palabras de IA

- **Haz:** escribe el texto de la interfaz y del marketing con
  verbos y datos concretos: qué hace, cuánto tarda, qué cuesta.
- **Evita:** la jerga hueca de generación automática —«sin fisuras»,
  «desbloquea», «sin esfuerzo», «revolucionario», «potencia»,
  «eleva», «de vanguardia» y sus equivalentes en inglés—: suena a
  plantilla y no promete nada comprobable.
- **Prueba:** lee el texto en voz alta y pregunta de cada adjetivo
  «¿comparado con qué?». Si no hay respuesta, fuera.

### 5. Resalta la fila bajo el cursor

- **Haz:** en listas y tablas clicables, la fila bajo el cursor o
  con foco de teclado se resalta de forma visible, para que se
  sepa qué se va a abrir antes de hacer clic.
- **Evita:** filas que no reaccionan hasta el clic, o el resaltado
  solo en el texto cuando toda la fila es el objetivo.
- **Prueba:** recorre la lista con ratón y con tabulador: siempre
  se ve dónde estás.

### 6. Todas las páginas, el mismo ancho

- **Haz:** el contenedor principal mantiene el mismo ancho y los
  mismos márgenes en todas las secciones; el contenido se adapta
  dentro, la retícula no salta al navegar.
- **Evita:** pestañas que ensanchan o estrechan la página y hacen
  bailar el contenido de un lado a otro: se lee como descuido.
- **Prueba:** cambia entre secciones mirando un borde fijo —el
  menú, el título—: no se mueve ni un píxel.

## Quinta parte: 10 reglas más (de «How to unslop your UI, part 4»)

Cuatro de las diez ya estaban cubiertas —errores concretos en vez
de «¡Ups! Algo salió mal», alinear los números, palabras que el
cliente conoce y esquinas anidadas coherentes—. Estas seis son las
que faltaban:

### 1. Que parezca una sola app

- **Haz:** todas las pantallas comparten navegación, espaciados,
  radios, iconos, tono de texto y comportamiento de los controles.
  Una pantalla nueva hereda el sistema; no estrena el suyo.
- **Evita:** cada sección con su propio estilo —una con tarjetas y
  sombras, otra plana, otra con otra tipografía—: parece pegada de
  varias plantillas y delata la generación automática.
- **Prueba:** captura tres pantallas sin el logotipo y ponlas una
  junto a otra: se reconoce el mismo producto en las tres.

### 2. Sin toast para lo obvio

- **Haz:** deja que el propio control muestre el resultado: el
  interruptor encendido, la casilla marcada, el elemento en su
  sitio. Reserva el toast para lo que no se ve —una acción
  asíncrona que termina, un error, una acción que se puede
  deshacer—.
- **Evita:** confirmar con un aviso lo que la pantalla ya dice:
  «Activado» al mover un interruptor, «Guardado» sobre el campo que
  acaba de cambiar. Es ruido que hay que esperar a que desaparezca.
- **Prueba:** activa y desactiva cada control: ninguno genera un
  aviso que repita su propio estado.

### 3. Sin flechas decorativas en botones

- **Haz:** el botón se entiende por su verbo —«Empezar»,
  «Descargar», «Ver precios»— y, si lleva icono, que aporte
  información: qué hace o a dónde lleva.
- **Evita:** la flecha «→» pegada a cada llamada a la acción por
  costumbre de plantilla. No dice nada que el texto no diga y
  todos los botones acaban pareciendo el mismo.
- **Prueba:** quita las flechas: si ningún botón pierde significado,
  sobraban todas.

### 4. Sin fondos de cuadrícula

- **Haz:** fondo plano, con el color y el contraste haciendo el
  trabajo. La rejilla solo donde es una herramienta —un editor, un
  mapa, una superficie de datos— y ayuda a colocar o a medir.
- **Evita:** la cuadrícula o la trama de puntos decorativa tras el
  titular principal: es firma de plantilla generada y no aporta
  estructura, solo textura.
- **Prueba:** quita el fondo decorativo: si la pantalla no pierde
  nada, déjalo quitado.

### 5. Dejar de fundirlo todo al entrar

- **Haz:** el contenido aparece y ya está. Anima solo lo que
  comunica: un cambio de estado, un elemento nuevo que entra, la
  continuidad entre dos vistas. Respeta `prefers-reduced-motion`
  como el resto del pulido.
- **Evita:** el fundido con subida aplicado a cada título, tarjeta
  y párrafo al cargar o al hacer scroll: retrasa la lectura, se
  repite en cada visita y convierte la página en una presentación.
- **Prueba:** recarga y navega entre secciones: el texto se puede
  leer al instante, sin esperar a que nada termine de aparecer.

### 6. Numerar solo pasos reales

- **Haz:** números cuando hay un orden que importa y pasos que se
  completan uno tras otro —un asistente, un proceso, unas
  instrucciones—, y con el progreso visible si el usuario está
  dentro del proceso.
- **Evita:** el «01, 02, 03» decorativo sobre ventajas o
  características que no son pasos ni tienen orden: finge una
  estructura que no existe.
- **Prueba:** quita los números: si no se pierde ningún orden ni
  ninguna instrucción, no eran pasos.

## Auditar una interfaz existente antes de tocarla

Las reglas anteriores dicen qué está mal. Esto dice en qué orden se
arregla una aplicación que ya funciona pero parece generada por IA.
Pedir «hazla más bonita» sin este proceso produce lo contrario: más
tarjetas, más degradados, más sombras, más iconos y más texto.

1. **Inspecciona antes de editar.** Recorre la aplicación entera, no
   solo la pantalla visible: rutas, componentes compartidos, sistema
   de diseño y librería que ya usa. Captura las vistas principales en
   móvil y escritorio, con sus estados de carga, vacío, con datos,
   error y deshabilitado. No rediseñes todavía.
2. **Audita y clasifica el slop.** Lista lo que sobra por tipo:
   tarjetas innecesarias o anidadas, badges e iconos sin función,
   degradados/sombras/radios inconsistentes, texto promocional y
   microcopia genérica, acciones compitiendo, jerarquía débil,
   espaciado y tipografía sin escala, controles duplicados y patrones
   de dashboard o landing genéricos que no encajan con este producto.
3. **Define una dirección, no diez.** La personalidad sale del
   producto, sus usuarios y su contenido —editorial, técnica,
   minimalista, cálida, densa—, no de la plantilla de moda. Una
   familia tipográfica principal, paleta limitada con el acento
   reservado a acciones y estados, escala de espaciado única. Que
   ninguna página parezca diseñada por separado.
4. **Simplifica la estructura.** Fuera secciones, contenedores y
   controles que no ayuden a completar la tarea. Agrupa por
   proximidad, títulos o divisores antes que por tarjetas. Una acción
   principal por vista; las secundarias, a menú o con menos peso.
   Primero lo necesario para decidir; el detalle, después.
5. **Jerarquía antes que decoración.** Qué se mira primero, segundo y
   tercero se resuelve con tamaño, peso, contraste y posición, no con
   color ni adornos. El contenido es la interfaz; el contenedor no
   compite con él. El espacio en blanco crea estructura, no rellena.
6. **Si el rediseño es mayor, presenta opciones antes de
   implementarlo.** Dos o tres direcciones con sus ventajas y
   contrapartidas, y espera la elección. Las mejoras pequeñas y
   claramente justificadas sí se hacen sin preguntar. Critica tu
   propio diseño antes de presentarlo y haz una segunda pasada de
   simplificación.
7. **Implementa sin romper.** Cambios incrementales, corrigiendo los
   componentes compartidos en su origen. Al borrar UI, borra también
   sus estilos, imports, estado y lógica huérfanos, comprobando que
   no quedan consumidores. No toques contratos de API, esquemas,
   autenticación ni permisos por un cambio visual.
8. **Verifica contra el antes.** Compara capturas de antes y después
   en móvil y escritorio, prueba cada botón, menú, formulario y
   filtro afectado y confirma que no se ha perdido funcionalidad ni
   contenido necesario. Entrega el resumen de qué se eliminó, qué
   cambió y por qué.

## Una referencia de diseño y tokens, no valores a ojo

Corregir alineaciones, espaciados y botones uno a uno, pantalla a
pantalla, es perseguir síntomas: sin un sistema detrás, cada página
nueva vuelve a inventar sus medidas y el agente las rellena a ojo.
Los grandes sistemas de diseño ya publicaron su criterio —cuadrícula,
escala de espaciado, alineación, jerarquía tipográfica y de color,
elevación, espacio en blanco, breakpoints—: úsalo de referencia en
vez de reinventarlo.

- **Haz:** elige **una** especificación oficial adecuada al tipo de
  producto y úsala como referencia de criterio, no como plantilla
  visual. Ejemplos de su época (diciembre de 2026): Apple Human
  Interface Guidelines, Google Material Design 3, Microsoft Fluent
  2, IBM Carbon, Atlassian Design System, Ant Design. Destila lo
  elegido en un `DESIGN.md` en la raíz del proyecto con los design
  tokens clave —color, espaciado, radios, tipografía, sombras,
  tamaños de componente— y léelo antes de crear o modificar páginas.
  Es el formato que se está imponiendo para esto (en su época,
  diciembre de 2026: especificación abierta de Google Labs, aún en
  alfa, tokens en YAML más prosa que explica cuándo usar cada uno,
  con CLI para validarlo; el equivalente en diseño de `AGENTS.md`).
  Si el proyecto ya tiene uno, es la fuente de verdad visual: no
  crees otro sistema paralelo en un fichero distinto.
  En un proyecto existente, los tokens salen de su identidad actual
  y la referencia solo ordena el sistema: no importes la cara de
  Material ni de Carbon encima de un producto que ya tiene la suya.
- **Referencias antes que adjetivos:** antes de diseñar, reúne
  referencias visuales reales por aspecto —movimiento, componentes,
  color, composición— y destila los principios que las hacen parecer
  diseñadas en vez de generadas, sin copiar ninguna. Pedir «hazlo
  bonito» produce plantilla; una referencia produce criterio.
  Ejemplos de su época (diciembre de 2026): 60fps.design
  (movimiento), component.gallery (componentes), realtimecolors.com
  (color), shadergradient.co (fondos), bentogrids.com (composición),
  footer.design (pies). Son ejemplos, no recomendaciones permanentes:
  verifica que siguen existiendo y son lo que eran antes de usarlas,
  y sustitúyelos por equivalentes vigentes si han cambiado.
- **Evita:** valores arbitrarios fuera de la escala —un `margin: 13px`
  aquí, un radio de 7px allá, un tamaño de fuente que no está en la
  escala—. Cada valor suelto es una decisión que nadie tomó y que la
  siguiente pantalla copiará mal. Tampoco mezcles criterios de
  varios sistemas a la vez: dos sistemas en conflicto producen
  exactamente la inconsistencia que se quería evitar. Y no pidas al
  agente que «lea» seis sistemas completos: elige uno y destílalo.
- **Prueba:** busca en el código valores de espaciado, radio, fuente
  y sombra que no vengan de los tokens. Si aparecen, o entran en la
  escala con motivo o se corrigen al valor de la escala más cercano.
  Una pantalla nueva se construye solo con tokens existentes; si
  necesita uno nuevo, se añade al `DESIGN.md` con su razón, no se
  improvisa en el componente.
- **Documento vivo:** el `DESIGN.md` se actualiza en el mismo cambio
  que toca el diseño, no después. Todo rediseño, restyling o ajuste
  de tokens que se implemente deja el documento reflejando el estado
  nuevo —valores, razones y qué se descartó— antes de dar el trabajo
  por entregado. Un `DESIGN.md` obsoleto es peor que no tenerlo: el
  siguiente agente lo leerá como fuente de verdad y deshará el
  rediseño volviendo a los valores viejos. Si al trabajar detectas
  que el documento ya no coincide con la interfaz real, dilo y
  propón la actualización en ese momento; no sigas construyendo
  sobre una referencia que sabes que miente.

## Orden de aplicación

Al crear o revisar una pantalla, trabaja en este orden:

1. **Patrón y componentes primero (parte 1, regla 9; parte 2, regla 10;
   anexo):** decide el flujo según cómo lo resuelven las apps reales del
   sector y reutiliza los componentes que el proyecto ya tiene; si falta
   uno con comportamiento complejo, primitivos headless antes que
   escribirlo, verificando la dependencia en ese momento.
2. **Contenido mínimo (parte 1, reglas 5, 2, 4; parte 2, reglas 4, 6, 8, 9):**
   escribe solo el contenido principal y la acción principal, con copy
   literal, botones que nombran la acción, sin etiquetas eyebrow, sin
   símbolos de adorno y sin cifras inventadas. Cada dato una vez.
   Critica y borra.
3. **Estructura sin trampas (parte 1, reglas 3, 8):** un solo nivel de
   modal, selección y creación en línea, filas completas clicables.
   Proximidad, un elemento dominante y contenido principal sin scroll.
4. **Señales con significado (parte 1, reglas 1, 6; parte 2, reglas 1, 2, 3, 5, 7):**
   color, badges y puntos solo para excepciones reales; sin degradados
   ni resplandores, iconos de un set en vez de emojis, pocos tamaños de
   fuente de una escala y barra de desplazamiento discreta.
5. **Carga estable (parte 1, reglas 10, 7):** skeleton con la forma final
   y espacio reservado para todo lo que carga tarde.
6. **Pulido (tercera parte):** solo con la pantalla funcionando, añade
   los detalles que resuelvan un problema real de esa pantalla —feedback,
   continuidad, gestos— respetando `prefers-reduced-motion`. Si un detalle
   exige texto o elementos nuevos para lucirse, no va.

## Checklist antes de entregar una UI

Recorre la pantalla y responde sí a todo. Un «no» se corrige antes de
entregar, no se anota como mejora futura.

- [ ] Ninguna tarjeta o fila lleva borde izquierdo de color decorativo.
- [ ] Ningún subtítulo repite su etiqueta ni ningún texto explica lo obvio.
- [ ] Ningún formulario lleva ayuda bajo campos que se entienden solos.
- [ ] No hay modal sobre modal; seleccionar y crear se resuelve en el mismo
      sitio.
- [ ] Títulos y botones dicen literalmente lo que son y lo que hacen, sin
      frases de marketing ni saludos decorativos.
- [ ] No hay métricas, filtros ni metadatos que no sirvan para decidir o
      actuar.
- [ ] Los badges marcan solo excepciones; el estado normal va en texto plano
      o no va.
- [ ] Con red lenta, nada visible cambia de sitio al cargar imágenes, datos
      o avisos.
- [ ] Cada fila que lleva a un detalle es clicable entera, con chevron y
      foco de teclado visible.
- [ ] El flujo sigue el patrón de las apps reales del sector, o la
      diferencia tiene una justificación de una frase.
- [ ] El skeleton tiene la misma estructura que el contenido final.
- [ ] Se distingue una única acción principal por pantalla, con un solo
      botón primario relleno.
- [ ] Sin degradados ni resplandores; superficies planas y color solo
      con significado.
- [ ] Iconos lineales de un mismo set en menús y navegación; ningún
      emoji hace de icono ni hay estrellitas de «IA».
- [ ] Puntos de «en directo» solo en lo que está ocurriendo ahora.
- [ ] Sin etiquetas eyebrow, numeración decorativa ni mayúsculas de
      adorno sobre los titulares.
- [ ] Barra de desplazamiento fina y discreta, que no empuja el contenido.
- [ ] Cada botón nombra su acción; ninguno dice solo «Enviar»,
      «Aceptar» o «Confirmar».
- [ ] Pocos tamaños de fuente, todos de una escala y cada uno con un rol.
- [ ] Sin caracteres raros de adorno (¶, §) en encabezados ni apartados.
- [ ] Ninguna cifra inventada: cada estadística tiene fuente real o no va.
- [ ] El mismo control para lo mismo en toda la pantalla y en las
      hermanas; ningún componente reinventado si ya existía.
- [ ] Todo componente con comportamiento complejo sale de reutilizar
      (proyecto, primitivos headless o librería madura) y, si se añadió
      una dependencia, se verificó en ese momento que sigue viva,
      con licencia compatible y sin avisos de seguridad (ver anexo).
- [ ] Cada dato aparece una vez por página y cada concepto tiene un
      único término en todas las superficies.
- [ ] Bordes mínimos y nunca anidados; sin datos, KPI ni contadores que
      nadie usa para actuar.
- [ ] Secciones que no aplican ocultas; estados vacíos solo con acción
      real posible.
- [ ] Cada control junto a lo que cambia, un elemento dominante y el
      contenido principal visible sin scroll en 14 pulgadas.
- [ ] Listas largas con resumen y «Mostrar más»; pestañas y filtros en
      la URL, compartibles y estables al recargar.
- [ ] Monospace solo para texto de máquina literal; gráficos con líneas
      rectas y marcas cuadradas.
- [ ] Al borrar UI se borró también su código zombi, sin referencias vivas.

Y de la tercera parte, donde apliquen:

- [ ] Submenús con triángulo seguro: el cursor en diagonal no los cierra.
- [ ] Lo destructivo irreversible se mantiene pulsado (2 s) o tiene
      deshacer; sin popups de confirmación por sistema.
- [ ] Esquinas concéntricas: radio exterior = radio interior + padding.
- [ ] Cifras que cambian con `tabular-nums`; si ruedan, en la dirección
      del cambio.
- [ ] Menús y tema nacen del botón que los abre (origen visible); el
      detalle expande la tarjeta en vez de aparecer de golpe.
- [ ] Cada acción tiene feedback visible sin texto: pulso en lo que
      cambió, check dibujado tras el spinner, sacudida más estado en el
      error.
- [ ] Iconos que cambian se intercambian con desenfoque; el resaltado de
      pestañas se desliza; la entrada es escalonada y breve.
- [ ] Arrastrar eleva el elemento y hace sitio; borrar desvanece y cierra
      el hueco; el final de la lista rebota elástico.
- [ ] Diálogos con el fondo oscurecido y encogido; toasts en pila que se
      expanden al hover, sin tapar la acción principal.
- [ ] Avatares solapados que se despliegan identificando a cada uno;
      carrusel con jerarquía de tamaño y opacidad.
- [ ] Acciones de fila tras swipe con alternativa accesible; like
      optimista que revierte si el servidor falla.
- [ ] Tooltips con retardo solo el primero de la barra; texto decodificado
      solo en momentos de estado, nunca en texto para actuar.
- [ ] Con `prefers-reduced-motion`, todo lo anterior se reduce a cambios
      instantáneos o fundidos breves, con el mismo estado final.

## Anexo: reutilizar antes que construir

Este anexo desarrolla la regla 10 de la segunda parte («reutiliza
componentes»). No necesitas un motor nuevo para pintar modales en cada
proyecto: el coste de un componente no está en escribirlo, está en
mantenerlo, y los casos raros —foco atrapado, escape, scroll lock,
teclado, lector de pantalla— ya los encontró y resolvió otra gente.

### El principio

- **Haz:** antes de escribir un componente con comportamiento complejo
  —diálogo/modal, menú, tooltip, acordeón, selector de fechas,
  arrastrar y reordenar, tabla de datos, subida de archivos,
  notificaciones, paleta de comandos, código OTP, carrusel—, busca si
  ya existe resuelto, en este orden: en el propio proyecto, en los
  primitivos headless del framework o en una librería madura y
  especializada.
- **Evita:** construirlo desde cero porque puedes. Generar 300 líneas
  cuesta lo mismo que importar el componente, pero cada rueda
  reinventada es código que habrá que probar, corregir y entender
  dentro de seis meses, sin la comunidad que ya pulió los bordes.
- **Prueba:** si escribes uno desde cero, justifícalo en una frase:
  qué no resolvía lo existente. Sin esa frase, se reutiliza.

### Primera opción: primitivos headless (en Vue, Reka UI)

- **Haz:** en proyectos Vue, parte de Reka UI: una librería de
  componentes primitivos (headless) que da el funcionamiento —foco,
  teclado, accesibilidad, estados— sin diseño, para adaptar el aspecto
  a cada proyecto. En otro framework, busca el equivalente: primitivos
  sin opinión visual.
- **Evita:** librerías con diseño incluido como primera opción. Ahorran
  tiempo pero imponen su cara, y al final todos los proyectos se
  parecen a la librería: es otra forma de slop, con buen gusto ajeno.
  El funcionamiento viene resuelto; el diseño lo decide el proyecto.
- **Prueba:** el componente se ve como el resto de tu interfaz, no como
  la demo de la librería, y la accesibilidad viene de serie en vez de
  depender de que te acuerdes de cada atributo ARIA.

### Segunda opción: librerías especializadas maduras

Si algo no se puede hacer con los primitivos headless, usa una librería
especializada madura en vez de construirlo. Como ejemplos conocidos en
el ecosistema React —lista de un post de @wuyi_ai de diciembre de 2026,
citada como ejemplos de su época, no como recomendación permanente—:

| Necesidad | Ejemplo de su época | Regla o detalle que resuelve |
|---|---|---|
| Notificaciones toast | Sonner | Tercera parte, detalle 16 (pila de toasts) |
| Paleta de comandos / buscador | cmdk | Parte 1, regla 9 (patrón probado) |
| Código de verificación (OTP) | Input OTP | Tercera parte, detalle 24 (sacudida de error) |
| Números que ruedan | NumberFlow | Tercera parte, detalle 12 (números que ruedan) |
| Carrusel | Embla Carousel | Tercera parte, detalle 19 (profundidad en carruseles) |
| Arrastrar y reordenar | dnd kit | Tercera parte, detalle 14 (elevar al arrastrar) |
| Calendario y selector de fechas | DayPicker | Parte 1, regla 9 (patrón probado) |
| Subida arrastrando archivos | React Dropzone | Parte 1, regla 9 (patrón probado) |
| Tablas de datos | TanStack Table | Parte 1, regla 8 (fila completa clicable) |
| Posicionamiento de tooltips/popovers | Floating UI | Tercera parte, detalles 5 y 25 (origen y tooltips) |

En otro framework, el equivalente no es el mismo nombre: es la librería
que resuelva esa misma necesidad con la misma madurez. Lo que se
reutiliza es la decisión —esto ya está resuelto, no lo escribo—, no el
paquete concreto.

### Movimiento y animación: también se reutiliza

La tercera parte pide detalles de movimiento (origen de la animación,
números que ruedan, profundidad, toasts). Eso tampoco se escribe
desde cero: un motor de animación casero acaba en easing a ojo,
fotogramas perdidos y `prefers-reduced-motion` olvidado. Como
ejemplos de su época —lista de un post de @maxinspo de diciembre de
2026, «Make your UI move», citada igual que la anterior: ejemplos,
no recomendación permanente—:

| Necesidad | Ejemplo de su época | Nota |
|---|---|---|
| Animación de interfaz (React/JS) | Motion (motiondivision/motion) | Tercera parte, detalles 5, 16 y 19 |
| Motor de animación JS general | Anime.js (juliangarnier/anime) | Sin framework; sirve en Vue |
| Interpolación suave de números | Ola (franciscop/ola) | Tercera parte, detalle 12 |
| Tweening ligero | Shifty (jeremyckahn/shifty), TweenJS (CreateJS/TweenJS) | TweenJS llevaba años sin actividad ya en 2026: verificar antes |
| Animaciones de After Effects en web | Lottie (airbnb/lottie-web) | Para ilustraciones animadas, no para microinteracciones |
| Canvas interactivo (editores, pizarras) | Konva (konvajs/konva) | Grafos de escena, arrastrar, transformar |
| Dibujo 2D en web | Two.js (jonobr1/two.js) | API de dibujo agnóstica del renderizador |
| 3D en HTML con GPU | Lume (lume/lume) | Solo si el proyecto pide 3D de verdad |
| Componentes para agentes IA | AffectUI (flohoeller/affectui) | Árboles de agente, llamadas a herramientas, aprobaciones |
| Vídeo generado con código | Remotion skills (remotion-dev/skills), Motion Canvas (motion-canvas/motion-canvas), Manim (ManimCommunity/manim, Python) | No son UI: son para producir vídeo, no para animar pantallas |
| Codificar GIF | gifenc (mattdesl/gifenc) | Utilidad de exportación, no de interfaz |

Ojo con las listas virales: mezclan librerías de interfaz con
herramientas de vídeo y utilidades sueltas. Antes de usar un nombre
de una lista, verifica qué es de verdad y si resuelve tu necesidad
concreta; que salga en un post de «repos para tu agente» no lo
convierte en dependencia de UI. Y la regla de la tercera parte sigue
mandando sobre la librería: el movimiento explica un cambio de
estado, no decora; con `prefers-reduced-motion` se apaga igual.

### Verificar en el navegador antes de entregar

Las reglas de este fichero no se cumplen leyendo el código: se
cumplen mirando la pantalla. Un agente que entrega una interfaz sin
abrirla está adivinando, y la adivinación típica es texto de
depuración visible, desbordes, botones sin nombre y estados que solo
existen en el camino feliz.

- **Haz:** antes de entregar, abre la pantalla en un navegador real
  controlado por el agente, haz captura y comprueba contra este
  fichero: ¿sobra texto?, ¿cada botón nombra su acción?, ¿se ve el
  estado vacío, el de carga y el de error?, ¿aguanta el ancho móvil
  sin desbordar?, ¿el foco se ve al navegar con teclado?
- **Ejemplos de su época** (diciembre de 2026, misma cláusula
  atemporal de abajo): Playwright MCP (microsoft/playwright-mcp) para
  navegar, interactuar y capturar como lo haría una persona; Chrome
  DevTools MCP (ChromeDevTools/chrome-devtools-mcp) para inspeccionar
  consola, red y rendimiento. Si el proyecto parte de un diseño en
  Figma, un servidor que le pase ese contexto al agente (en su época,
  GLips/Figma-Context-MCP) evita que se lo invente.
- **Evita:** dar por buena una pantalla porque compila, porque los
  tests pasan o porque el código «parece» cumplir la regla. Compilar
  no es verse bien.
- **Prueba:** al entregar, di qué pantallas abriste y qué corregiste
  tras mirarlas. Si no pudiste abrirla, dilo explícitamente en vez
  de entregar como verificado lo que no se ha visto.

Y antes de escribir el código, el problema simétrico: el agente
tiende a generar patrones web antiguos porque es lo que más abunda en
sus datos de entrenamiento —soluciones heredadas para cosas que la
plataforma ya resuelve—. Contrástalo con la guía oficial vigente de
la plataforma y sus objetivos de compatibilidad. En su época
(diciembre de 2026) eso es Modern Web Guidance, de Chrome for
Developers: guías revisadas por expertos, Baseline y reglas de
accesibilidad para agentes de programación, complementaria a
DevTools. **Si la skill está disponible en tu entorno, úsala**: es
un must hoy, igual que Playwright MCP para verificar. Si no está,
instálala o pide que se instale antes de seguir a ciegas, y si no se
puede, dilo y trabaja con la documentación oficial vigente en vez
de con lo que recuerdes. La plataforma ya trae resueltos diálogo,
popover, acordeón o transiciones de vista en muchos casos: antes de
importar o escribir un componente, comprueba si el navegador ya lo
hace y si el soporte entra en tu objetivo de compatibilidad.

### Atemporalidad: los nombres caducan, el criterio no

> **Los nombres citados en este anexo son ejemplos de una época.**
> Cuando uses este fichero, cualquier librería citada puede no existir
> ya, haber cambiado de nombre, estar abandonada, haber sido
> comprometida (cadena de suministro) o haber pasado a licencia
> comercial. Un nombre en este fichero nunca es, por sí solo, una
> recomendación vigente.

Por tanto, antes de instalar o recomendar una dependencia, verifica en
ese momento:

- **Sigue viva y mantenida:** actividad reciente, issues atendidas,
  versiones publicadas; no un repositorio archivado o dormido.
- **Licencia compatible** con el proyecto, en su versión actual, no en
  la que recuerdas.
- **Sin avisos de seguridad abiertos** ni cambios de mantenedor
  sospechosos; un traspaso reciente a manos desconocidas es una señal
  de alarma, no un detalle.
- **Nombre y paquete oficiales:** cuidado con el typosquatting y con
  paquetes que imitan al original; contrasta con la documentación o el
  repositorio oficial.
- **Encaja con la versión del framework** que usa el proyecto, sin
  obligar a actualizar medio árbol de dependencias para un componente.

Si algo no se puede verificar, dilo explícitamente y propón la
alternativa equivalente que sí pase la comprobación, o resuélvelo con
los primitivos headless. Nunca instales de memoria un nombre que
«solía ser» la opción buena.

### Reglas de uso

- Una dependencia nueva por necesidad, no por si acaso: entra cuando un
  componente concreto la exige, no en la plantilla del proyecto.
- Fija la versión instalada; nada de rangos abiertos que metan un
  cambio mayor sin que nadie lo decida.
- No mezcles dos librerías para lo mismo en el mismo proyecto: un
  problema, una solución (parte 2, regla 10).
- Si el proyecto ya tiene un componente para eso, se usa ese aunque la
  librería sea mejor. La consistencia interna gana a la novedad.
- Al entregar, di qué reutilizaste y qué verificaste de su estado:
  mantenimiento, licencia y seguridad, en una línea por dependencia
  nueva.

## Al entregar

- Resume en dos o tres líneas qué borraste o simplificaste aplicando estas
  reglas, no solo qué añadiste. Si aplicaste detalles de la tercera parte,
  di cuáles y qué problema de esa pantalla resuelve cada uno.
- Si mantienes algo que incumple una regla por requisito del usuario o por
  una limitación técnica, dilo explícitamente y di qué haría falta para
  cumplirla.
