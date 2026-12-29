# Reglas de UI sin slop

Instrucciones para un agente de programación al crear o revisar
interfaces de usuario. El documento se organiza en principios
generales, seis bloques de reglas, un método de revisión, un
procedimiento de auditoría de interfaces existentes, una sección
sobre sistemas de diseño y tokens,
un orden de aplicación, una lista de verificación y un anexo sobre
reutilización de componentes. Las referencias de origen de cada
bloque se recogen en la sección final, «Fuentes».

Aplíquense por defecto en toda interfaz nueva y en toda revisión de
una interfaz existente. Si una regla entra en conflicto con un
requisito explícito del usuario, debe cumplirse el requisito y
señalarse el conflicto en una línea; no debe resolverse en silencio
añadiendo más elementos.

## Principios

- **Borrar antes que añadir.** Ante la duda entre añadir un elemento o no,
  no lo añadas. Cada texto, tarjeta, distintivo y filtro debe justificar su presencia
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
  codifica un estado real, no debe incluirse.
- **Cada dato, una vez.** Un dato repetido en la misma página es texto
  de depuración: se deja donde se actúa sobre él y se borra del resto.

## Primera parte: diez reglas fundamentales

### 1. Sin bordes izquierdos de colores decorativos

- **Haz:** tarjetas y filas con fondo neutro y, si hace falta separarlas,
  un borde completo y sutil o un divisor. El color se reserva para estados
  reales y excepciones (regla 6).
- **Evita:** `border-left` de colores distintos por fila, categoría o
  elemento con fines decorativos. Si cada fila tiene un color, el color no
  significa nada.
- **Indicador:** una lista multicolor sin que el color
  codifique ninguna información que el usuario necesite.
- **Excepción:** el color es el dato o una clave real de identificación
  —por ejemplo, el color propio de cada calendario— y se aplica con ese
  significado en toda la interfaz.

### 2. Eliminación del texto superfluo

- **Haz:** deja la etiqueta y, solo si aporta un dato nuevo, un dato.
  En formularios, la etiqueta basta; la ayuda solo aparece donde el formato
  o la consecuencia no son obvios.
- **Evita:** explicaciones redundantes, subtítulos que repiten la etiqueta
  con otras palabras y textos de ayuda bajo cada campo por sistema.
- **Prueba:** borra la línea y pregúntate si el usuario pierde información
  necesaria para actuar. Si no la pierde, la línea no vuelve.
- **Ejemplo:** «Archivos» a secas, no «Archivos — gestiona y organiza todos
  tus archivos desde un solo lugar».
- **Excepción:** la ayuda responde a un error frecuente y comprobado de
  ese campo; en ese caso se mantiene, breve y junto al campo.

### 3. Nunca anides modales

- **Haz:** resuelve selección y creación dentro del mismo modal: buscador
  con autocompletado, resultados en línea y elementos elegidos como chips
  que se pueden quitar. Si crear algo exige un formulario largo, usa una
  página o un paso dentro del mismo flujo, no otro modal.
- **Evita:** abrir un modal desde otro modal («Seleccionar cliente» →
  «Nuevo cliente» → «Seleccionar dirección»…). Cada nivel oculta el
  contexto y multiplica las salidas.
- **Indicador:** necesitas recordar en qué modal estabas para saber
  dónde volverás al cerrar.
- **Acciones arriesgadas:** dentro del mismo diálogo se resuelven con
  deshacer o con mantener pulsado (tercera parte, detalle 2), no con un
  segundo diálogo de confirmación («¿Seguro?»).

### 4. Texto plano y literal

- **Haz:** nombra las cosas por lo que son: «Archivos», «Copias de
  seguridad», «Pedidos», «Ajustes». Los botones dicen la acción exacta:
  «Guardar», «Eliminar pedido», «Pagar 42,00 €».
- **Evita:** frases de marketing dentro del producto («Tus archivos, por
  fin libres», «Tu negocio, sin límites»), saludos decorativos y verbos
  vagos («Continuar», «Empezar») cuando la acción real tiene nombre.
- **Prueba:** si el texto serviría igual en una landing que en la app,
  no pertenece a la app.

### 5. Revisión crítica y eliminación

- **Haz:** al terminar una pantalla, haz una pasada de crítica buscando qué
  sobra, y elimínalo. Debe conservarse la lista o el contenido principal y la acción
  principal.
- **Evita:** saludos («¡Hola de nuevo!»), tarjetas de métricas decorativas
  que nadie utiliza para decidir, filtros que no aportan sobre los datos reales
  y metadatos secundarios en cada fila.
- **Prueba:** por cada bloque, responde «¿qué decisión o acción permite
  esto?». Si la respuesta es «queda bien» o «rellena», debe eliminarse.
- **Orden de borrado:** primero saludos y eslóganes, luego métricas
  decorativas, luego filtros sin uso, luego metadatos secundarios.

### 6. Distintivos solo para excepciones

- **Haz:** resalta solo lo anómalo o accionable: «Retrasado», «Sin stock»,
  «Pago rechazado». El estado normal se expresa, si hace falta, con texto
  plano en la fila («Entregado el 18 dic», «Llega el 23 dic»).
- **Evita:** un distintivo por fila para estados normales («Entregado», «En
  hora», «Activo»). Si todos los elementos llevan distintivo, ninguno destaca.
- **Prueba:** en una lista correcta, la mayoría de las filas no llevan distintivo.
  Si todas lo llevan, sobran distintivos.
- **Excepción:** el estado es precisamente lo que se escanea a diario en
  esa lista y el distintivo acelera esa lectura; aun así, solo ese estado,
  no todos.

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
- **Reserva condicionada:** se reserva el tamaño final solo de lo que
  seguro va a llegar. De lo que puede no llegar —un aviso condicionado,
  un elemento opcional— no se reserva espacio: un hueco permanente por
  algo ausente es otro defecto.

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
  problemas ya resueltos en numerosas ocasiones. La originalidad debe
  reservarse al producto, no a ocultar el botón de pagar.
- **Prueba:** si tu flujo difiere del patrón habitual, debes poder decir en
  una frase qué gana el usuario con la diferencia. Si no, vuelve al patrón.

### 10. Un solo skeleton, con la forma del contenido

- **Haz:** la pantalla de carga reproduce la estructura de lo que va a
  aparecer: filas de lista si es una lista, con el mismo número aproximado
  de líneas y la misma disposición. Al llegar los datos, nada cambia de sitio
  (regla 7).
- **Evita:** bloques genéricos, tarjetas provisionales que no se parecen al
  contenido final y varios skeletons distintos para la misma pantalla.
- **Prueba:** compárense el skeleton y el contenido cargado. Si las
  siluetas no coinciden, el skeleton es incorrecto.
- **Un solo placeholder:** una única representación de carga con la forma
  del contenido real, sin encadenar spinner, bloques y barras. El estado
  vacío se muestra solo cuando la carga ha terminado y confirma que no
  hay datos; nunca antes.

## Segunda parte: diez reglas adicionales

### 1. Sin resplandores ni degradados

- **Haz:** superficies planas: tarjeta en gris claro o fondo neutro y
  botón principal en negro o en el color sólido del sistema. El color
  solo con significado (regla 1 de la primera parte).
- **Evita:** degradados morados o azules, resplandores (glow) tras
  tarjetas y botones y sombras de colores con fines decorativos.
- **Indicador:** la pantalla se reconoce como generada automáticamente antes de
  leer una sola palabra.
- **Excepción:** el degradado funciona como máscara que indica que el
  contenido continúa y puede desplazarse; es una señal, no decoración.

### 2. Los emojis no son iconos

- **Haz:** en menús y navegación, iconos lineales sencillos de un mismo
  set, mismo trazo y mismo tamaño.
- **Evita:** emojis como icono de menú, de sección o de acción. Cada
  plataforma los dibuja distinto y rompen la alineación.
- **Prueba:** mira la columna de iconos: todos parecen de la misma
  familia o hay un emoji entre ellos.
- **Excepción:** el emoji lo ha escrito la persona —en su mensaje, su
  nombre o su contenido—; el contenido del usuario no se reescribe.

### 3. Sin puntos de «en directo» falsos

- **Haz:** el punto verde solo en lo que está ocurriendo ahora: la
  llamada en curso, con su hora de inicio y su botón de unirse. Es la
  excepción que marca la regla 6 de la primera parte.
- **Evita:** puntos verdes o pulsantes en elementos futuros, programados
  o simplemente «activos». Si nada está ocurriendo, ningún punto debe pulsar.
- **Prueba:** por cada punto, responde «¿qué está ocurriendo ahora
  mismo?». Sin respuesta, el punto debe eliminarse.

### 4. Sin etiquetas eyebrow

- **Haz:** el titular va directo. Si hace falta contexto, va en el
  titular o en una línea de texto plano debajo.
- **Evita:** la etiqueta pequeña en mayúsculas sobre el titular
  («• POTTERY, REIMAGINED»), la numeración decorativa «01 / 02» y las
  mayúsculas como adorno.
- **Prueba:** borra la etiqueta: si el titular se sigue entendiendo, la
  etiqueta era decorativa (regla 2 de la primera parte).

### 5. Barra de desplazamiento discreta

- **Haz:** barra fina y discreta, integrada en el diseño, que aparece
  al hacer scroll o al pasar el cursor y no empuja el contenido.
- **Evita:** la barra gruesa por defecto del sistema con flechas,
  pegada a una interfaz por lo demás cuidada.
- **Prueba:** haz scroll en la zona principal: la barra se percibe solo cuando se necesita y nada cambia de sitio
  al aparecer (regla 7 de la primera parte).

### 6. Los botones nombran la acción

Es la regla 4 de la primera parte aplicada a botones; no se repite,
solo se afina:

- **Haz:** «Enviar invitación», «Crear periodo», «Archivar clase».
- **Evita:** «Enviar», «Aceptar», «Confirmar» cuando el usuario debe
  adivinar qué se envía o se confirma.
- **Prueba:** lee solo los botones de la pantalla: se sabe qué hace
  cada uno sin leer nada más.
- **Excepción:** «Cancelar» y «Cerrar» ya nombran su acción; no necesitan
  objeto.

### 7. Menos tamaños de fuente

- **Haz:** jerarquía con pocos tamaños de una escala del sistema
  (titular, cuerpo, secundario) y peso o color para el resto.
- **Evita:** tamaños sueltos por elemento; por ejemplo, una página que
  mezcle 56, 36, 27, 23 y 33 sin sistema.
- **Prueba:** lista los tamaños usados en la pantalla: si son más de
  cuatro o cinco, sobran; cada tamaño debe tener una función definida.
- **Excepción:** los campos de texto en móvil se mantienen en 16 px o
  más cuando un tamaño menor provocaría zoom automático al enfocarlos.

### 8. Sin caracteres raros de adorno

- **Haz:** encabezados limpios, solo con el texto del apartado.
- **Evita:** símbolos raros como icono o adorno (¶, §1, §2 en
  apartados), viñetas exóticas y separadores decorativos.
- **Indicador:** un símbolo que el usuario debe descifrar y que no aporta
  información ni acción.
- **Excepción:** el signo forma parte del dato —un rango («34–36»), un
  signo menos, una fracción—; se conserva como puntuación, no como adorno.

### 9. Sin cifras inventadas

- **Haz:** solo datos reales y comprobables. Si no hay dato, se quita
  la cifra y queda el mensaje, que suele bastar.
- **Evita:** estadísticas inventadas de relleno: «12.000+ tiendas»,
  «99,9 % de disponibilidad», «4,9/5 de valoración» sin fuente ni
  medición que las respalde.
- **Prueba:** por cada cifra, di de dónde sale. Si la respuesta es «quedaba bien», la cifra debe eliminarse.

### 10. Reutilización de componentes

- **Haz:** el mismo control para lo mismo en toda la pantalla y en las
  pantallas hermanas. Antes de crear un componente, busca el que ya
  existe en el proyecto o en la librería que el proyecto ya usa; no debe escribirse un motor nuevo para representar modales en cada
  proyecto.
- **Evita:** tres controles para lo mismo; por ejemplo, ajustes de
  notificaciones que mezclen interruptor, desplegable «Activado» y
  botones Sí/No, en lugar de usar interruptores en todos los casos.
- **Prueba:** agrupa los controles por función: cada función tiene un
  único tipo de control, con el mismo aspecto y comportamiento.
- **Excepción:** controles distintos cuando las opciones difieren de
  verdad —elegir una entre varias no es activar o desactivar—; la
  uniformidad es por función, no forzada entre funciones distintas.

## Reglas complementarias

Reglas adicionales que complementan las dos partes anteriores sin
duplicarlas.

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
- **Evita:** datos de escaso valor que nadie utiliza para actuar
  (contadores, marcas de tiempo, KPI y barras de compartir de
  relleno), iconos decorativos y en especial iconos de estrellitas
  para señalar «esto es IA».
- **Prueba:** quita el borde, el dato o el icono: si nadie pierde una
  decisión, no vuelve.
- **Excepción:** una tabla densa puede necesitar sus líneas para leerse;
  se conservan las que separan filas o columnas, sin cajas anidadas.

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
- **Excepción:** un filtro se mantiene visible cuando es la forma de
  encontrar las cosas en esa lista; se oculta el que nadie usa, no el que
  resuelve la búsqueda. Nunca debe incluirse texto privado en la URL.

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

### Proceso: eliminar el código huérfano

- **Haz:** al quitar UI, borra también el código que queda detrás:
  componentes sin uso, estilos huérfanos, textos y traducciones que ya
  no se muestran.
- **Evita:** dejar el componente «por si acaso» sin renderizar: es
  slop en el código y un agente posterior puede reactivarlo.
- **Prueba:** busca referencias a lo borrado: no queda ninguna viva.

## Tercera parte: detalles de pulido

Estos detalles son pulido, no estructura. Se aplican **después** de que la
pantalla ya funciona y ya pasó las reglas anti-slop: sin texto de depuración, sin
elementos de relleno y con una acción principal clara. Ningún detalle
justifica añadir texto, distintivos ni tarjetas que las reglas anteriores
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

### 1. Triángulo seguro en submenús

- **Haz:** al abrir un submenú, define un triángulo invisible entre el
  cursor, la esquina superior y la esquina inferior del submenú. Mientras
  el cursor se mueve dentro de ese triángulo hacia el submenú, los demás
  ítems del menú ignoran el hover y el submenú no se cierra.
- **Evita:** que el submenú se cierre o cambie al mover el cursor en
  diagonal cruzando ítems vecinos, obligando a moverse en «L».
- **Prueba:** mueve el cursor en diagonal desde el ítem hasta el submenú,
  cruzando otros ítems: el submenú sigue abierto y llegas sin desvíos.

### 2. Mantener pulsado para borrar

- **Haz:** en acciones destructivas irreversibles, exige mantener pulsado:
  la barra de progreso se llena en unos 2 s y, si se suelta antes, se vacía
  en unos 0,2 s sin hacer nada. Solo al completarse se ejecuta el borrado.
- **Evita:** el popup de confirmación para todo, y el borrado instantáneo
  de un solo clic en algo irreversible. Si la acción tiene deshacer
  (undo), un clic y undo es mejor que mantener pulsado.
- **Prueba:** suelta a mitad: no pasa nada y la barra retrocede rápido.
  Mantén hasta el final: se borra una sola vez, sin popup.

### 3. Esquinas concéntricas

- **Haz:** cuando un elemento redondeado va dentro de otro con padding,
  radio exterior = radio interior + padding. Así el hueco entre ambos es
  igual en la esquina que en el lado recto.
- **Evita:** usar el mismo radio dentro y fuera: en la esquina el hueco se
  estrecha y se percibe como imprecisa.
- **Prueba:** mide el hueco en el lado y en la diagonal de la esquina:
  debe ser el mismo.

### 4. Números tabulares

- **Haz:** en cifras que cambian (contadores, temporizadores, precios,
  tablas), aplica `font-variant-numeric: tabular-nums` para que todos los
  dígitos ocupen el mismo ancho.
- **Evita:** cifras proporcionales en valores que se actualizan: cada
  cambio de dígito desplaza el texto y el número oscila visualmente.
- **Prueba:** deja un contador corriendo: ningún carácter vecino se mueve
  al cambiar los dígitos.

### 5. Menús que nacen del botón

- **Haz:** el menú o popover crece desde el botón que lo abre:
  `transform-origin` en el punto del botón y escala/opacidad desde ahí.
  El usuario ve de dónde sale y a dónde vuelve al cerrarse.
- **Evita:** que aparezca escalando desde su propio centro o con un fundido
  sin origen, flotando sin relación con lo que se pulsó.
- **Prueba:** al abrir y cerrar, el movimiento apunta al botón; si tapas
  el botón, el origen se sigue adivinando.

### 6. Pulso de confirmación

- **Haz:** cuando una acción cambia algo fuera de la vista inmediata
  (añadir al carrito, guardar en favoritos), da un pequeño pulso al
  elemento que cambió, p. ej. el contador del carrito: escala breve y
  vuelta a su sitio.
- **Evita:** que el clic no produzca ninguna señal visible, y también
  confirmar con un toast o un texto lo que un pulso ya dice.
- **Prueba:** pulsa «Añadir» mirando el contador: se nota el cambio sin
  leer nada. El pulso no desplaza a sus vecinos.

### 7. La tarjeta se expande hasta ser la página

- **Haz:** al abrir el detalle, la tarjeta pulsada se expande y se
  convierte en la página de detalle (transición de elemento compartido,
  p. ej. View Transitions): misma imagen, mismo título, creciendo hasta
  su sitio final.
- **Evita:** que una página nueva aparezca de golpe sin relación visual
  con lo pulsado, obligando a reubicarse.
- **Prueba:** sigue la tarjeta con la vista durante la transición: nunca
  la pierdes ni «salta» a otro sitio. Al volver, se encoge a su hueco.

### 8. Intercambio de icono con desenfoque

- **Haz:** al cambiar un icono por otro en el mismo sitio (copiar →
  check), desenfoca ligeramente durante el intercambio y enfoca el nuevo:
  el cambio se siente suave en vez de un corte.
- **Evita:** el reemplazo instantáneo de un glifo por otro, que se lee
  como un parpadeo o un error de render.
- **Prueba:** copia algo y mira el icono: se entiende el cambio sin
  discontinuidad perceptible y el tamaño del botón no varía.

### 9. Rebote elástico al final de la lista

- **Haz:** al llegar al final de una lista o zona con scroll, permite un
  ligero estiramiento elástico que vuelve a su sitio: indica «esto es el
  final».
- **Evita:** el tope seco sin señal, que se confunde con que la pantalla
  no responde o no ha cargado más contenido.
- **Prueba:** sigue haciendo scroll al final: hay resistencia elástica y
  rebote, y ningún contenido queda desplazado al soltar.

### 10. Escenario para el foco

- **Haz:** al abrir un diálogo, oscurece el fondo y encógelo muy
  ligeramente, como si retrocediera: la atención se dirige al diálogo.
- **Evita:** el diálogo sobre un fondo intacto y a plena luz, compitiendo
  con todo lo que hay detrás.
- **Prueba:** abre el diálogo: el fondo se percibe «detrás» y quieto; al
  cerrar, vuelve a su tamaño sin salto.

### 11. Modo oscuro que se expande

- **Haz:** el cambio de tema se expande desde el botón que lo activa
  (wipe circular que cubre la pantalla), de modo que se ve qué causó el
  cambio y en qué dirección va.
- **Evita:** el flash instantáneo de toda la pantalla, que resulta agresivo visualmente y no deja claro si el clic funcionó o la página se recargó.
- **Prueba:** alterna el tema: la onda nace en el botón y ningún texto
  queda ilegible a mitad de transición.

### 12. Números que ruedan

- **Haz:** al cambiar una cifra, los dígitos ruedan en la dirección del
  cambio (suben si el número sube, bajan si baja), con un indicador breve
  de cuánto cambió cuando ese dato importa (p. ej. «+3»).
- **Evita:** el reemplazo instantáneo sin dirección, y rodar cifras que
  cambian tan a menudo que la animación nunca termina.
- **Prueba:** suma y resta: la dirección del rodillo coincide con el signo
  del cambio y el valor final se lee sin esperar.

### 13. Texto que se decodifica

- **Haz:** en momentos puntuales de estado («Acceso concedido», un código
  aceptado), el texto nuevo se decodifica letra a letra (efecto scramble)
  hasta fijarse. Una vez por momento, no como adorno permanente.
- **Evita:** aplicarlo a títulos, navegación o cualquier texto que el
  usuario necesite leer para actuar: ahí el texto aparece ya legible
  (regla 4).
- **Prueba:** el efecto dura menos de un segundo, el texto final es el
  literal y con `prefers-reduced-motion` aparece directamente.

### 14. Elevar al arrastrar

- **Haz:** al empezar a arrastrar una fila o tarjeta, elévala (sombra y
  escala ligera) y anima al resto haciendo sitio en tiempo real, con el
  hueco visible donde caerá al soltar.
- **Evita:** arrastrar un elemento plano sin sombra mientras la lista solo
  se reordena al soltar, sin referencia visual.
- **Prueba:** arrastra despacio por la lista: siempre sabes qué llevas y
  dónde va a caer; al soltar, nada salta.

### 15. Avatares que se despliegan

- **Haz:** los avatares solapados de un grupo se despliegan al pasar el
  cursor (o al tocar), separándose y mostrando quién es quién.
- **Evita:** la pila de avatares muda, donde no se sabe quiénes son ni
  cuántos hay sin entrar a otra pantalla.
- **Prueba:** pasa el cursor por la pila: se abre sin empujar el contenido
  vecino y cada avatar se identifica.

### 16. Notificaciones en pila

- **Haz:** los toasts se apilan en una pila compacta (se ve el primero y
  el borde de los demás) y se expanden al pasar el cursor para leerlos o
  descartarlos.
- **Evita:** la columna de notificaciones que tapa media pantalla, y
  generar un toast por cada microacción que un pulso (detalle 6) ya
  confirma.
- **Prueba:** dispara tres avisos seguidos: ocupan el sitio de uno, se
  expanden al hover y ninguno tapa la acción principal.

### 17. Acciones tras swipe

- **Haz:** en listas táctiles, las acciones de fila (archivar, borrar)
  viven tras deslizar la fila, con el color y el icono revelándose al
  deslizar. La fila en reposo queda limpia.
- **Evita:** un botón por acción en cada fila (ruido permanente, regla 5)
  y acciones solo tras swipe sin ninguna pista ni alternativa accesible:
  debe existir otro camino (detalle, menú) para quien no desliza.
- **Prueba:** desliza media fila: se ve qué acción viene y puedes volver
  atrás sin ejecutarla. Con teclado o lector de pantalla, la acción
  también existe.

### 18. Check que se dibuja

- **Haz:** tras el spinner de una operación (pago, envío), el check de
  éxito se dibuja con el trazo animado: el «hecho» confirma la finalización y cierra el flujo.
- **Evita:** que el spinner desaparezca y aparezca un check estático sin
  transición, o añadir celebraciones y texto redundantes con lo que el check ya
  comunica.
- **Prueba:** completa un pago de prueba: spinner → trazo → estado final
  legible, sin texto adicional de felicitación.

### 19. Profundidad en carruseles

- **Haz:** en un carrusel, el tamaño y la opacidad muestran qué tarjeta
  está activa: la central plena, las vecinas algo menores y atenuadas,
  asomando para invitar a deslizar.
- **Evita:** tarjetas idénticas cortadas por el borde sin jerarquía, donde
  no se sabe cuál es la actual ni si hay más.
- **Prueba:** de un vistazo se sabe la tarjeta activa y que hay más a los
  lados; al deslizar, la jerarquía se transfiere sin salto.

### 20. Borrado que se cierra

- **Haz:** al borrar una fila, primero se desvanece (fade out) y después
  el hueco se cierra animando la altura: la lista se reacomoda suave.
- **Evita:** que la fila desaparezca de golpe y todo lo de abajo salte
  hacia arriba (layout shift, regla 7), perdiendo el punto de lectura.
- **Prueba:** borra una fila del medio: las de abajo suben animadas y tu
  vista no pierde el sitio. Si hay deshacer, la fila vuelve igual.

### 21. Pestañas que se deslizan

- **Haz:** el resaltado de la pestaña activa se desliza hasta la siguiente
  al cambiar, siguiendo el dedo o el clic: se ve de dónde viene y a dónde
  va.
- **Evita:** que el resaltado parpadee de una pestaña a otra sin recorrido,
  como si fueran dos estados sin relación.
- **Prueba:** cambia de pestaña varias veces: el indicador viaja siempre,
  nunca aparece ya puesto en destino.

### 22. Entrada escalonada

- **Haz:** al aparecer una pantalla o lista, el contenido entra pieza a
  pieza con retardos pequeños y escalonados (decenas de ms entre
  elementos), guiando la mirada en orden de lectura.
- **Evita:** todo el bloque apareciendo de golpe, y el escalonado lento
  que hace esperar para leer o pulsar lo último. Nada interactivo espera
  a su animación para funcionar.
- **Prueba:** recarga la vista: la entrada se percibe ordenada y en menos
  de medio segundo todo está usable.

### 23. Like optimista

- **Haz:** muestra el resultado al instante (like puesto, contador +1) y
  sincroniza con el servidor después. Si la petición falla, revierte el
  estado y avisa de forma breve.
- **Evita:** esperar a la respuesta del servidor para pintar el like: el
  retraso se lee como que el clic no hizo nada y provoca doble clic.
- **Prueba:** con red lenta simulada, el like responde al momento; con la
  petición forzada a fallar, vuelve atrás y se entiende por qué.

### 24. Sacudida de error

- **Haz:** ante un código o PIN incorrecto, sacude el campo rápidamente y
  marca el estado de error de forma visible (borde y mensaje literal):
  el fallo se nota sin leer.
- **Evita:** solo un texto gris pequeño bajo el campo como única señal de
  error, fácil de no ver (y de no asociar al campo).
- **Prueba:** mete un código mal: la sacudida y el estado se perciben al
  instante; el mensaje dice qué pasó y qué hacer, en una línea.

### 25. Tooltips instantáneos tras el primero

- **Haz:** el primer tooltip de una barra espera su retardo habitual; una
  vez mostrado uno, los siguientes de la misma barra aparecen al instante
  al moverte entre iconos, hasta que sales de la barra.
- **Evita:** el retardo completo en cada icono cuando el usuario ya está
  explorando la barra, y tooltips instantáneos desde el primer hover, que
  saltan sin querer al pasar el cursor.
- **Prueba:** espera el primer tooltip y recorre la barra: los demás
  siguen al cursor sin espera; al salir y volver, el retardo regresa.

### Detalles adicionales (26 a 33)

### 26. Errores pacientes

- **Haz:** en un formulario, espera a que la persona salga del campo
  (o intente enviar) para mostrar el error. Mientras escribe, el
  campo aún no está mal: está a medias.
- **Evita:** marcar en rojo y mostrar «correo no válido» tras la segunda letra.
  El error prematuro penaliza al usuario mientras cumple la tarea.
- **Prueba:** escribe un email despacio: ningún error hasta salir
  del campo; al volver y corregirlo, el error desaparece en cuanto
  el valor es válido, sin esperar a salir otra vez.

### 27. Aceptación de cualquier formato

- **Haz:** en campos con formato —teléfono, tarjeta, IBAN, código—
  acepta espacios, guiones y paréntesis tal como se teclean o se
  pegan, y limpia el formato al validar y guardar. Muestra los
  números largos agrupados (16 dígitos en grupos de cuatro) para
  poder revisarlos de un vistazo.
- **Evita:** rechazar un número correcto por llevar espacios, u
  obligar a teclearlo en el formato exacto que espera el backend.
  El formato es responsabilidad del sistema, no del usuario.
- **Prueba:** pega el número con espacios y guiones de un correo:
  entra, se valida y se muestra agrupado sin que hayas tocado nada.

### 28. Estado dentro del botón

- **Haz:** al guardar o enviar, el propio botón muestra el estado:
  «Guardando…», luego «Guardado» un instante, y vuelve a su texto.
  El feedback vive donde estaba la mirada y el dedo.
- **Evita:** un toast en la esquina contraria como única confirmación
  de la acción que acabas de hacer, o bloquear la pantalla entera
  por un guardado de medio segundo.
- **Prueba:** guarda con red lenta: el botón cuenta qué pasa sin
  que muevas la vista; si falla, el botón vuelve y el error se
  explica junto a él.

### 29. Alineación óptica

- **Haz:** centra los iconos ópticamente, no solo geométricamente: un triángulo de
  play, una flecha o un icono asimétrico se desplazan uno o dos
  píxeles hasta que *parecen* centrados dentro de su botón o círculo.
- **Evita:** dar por bueno el centrado matemático cuando el ojo ve
  el icono caído a un lado. La geometría rige el código; la percepción rige la pantalla.
- **Prueba:** mira el botón sin medir: si la percepción detecta desalineación, se ajusta el icono.

### 30. Titulares equilibrados

- **Haz:** reparte las líneas de un titular para que ninguna quede
  con una sola palabra huérfana (`text-wrap: balance` donde la
  plataforma lo resuelva). Lo mismo para descripciones cortas
  (`text-wrap: pretty` contra huérfanas al final del párrafo).
- **Evita:** el titular de tres líneas con «ahora.» solo en la
  tercera, que se percibe como un descuido.
- **Prueba:** estrecha la ventana poco a poco: el titular se
  reparte sin dejar palabras sueltas en ninguna anchura.

### 31. Desvanecido al borde

- **Haz:** en listas o carruseles con más contenido fuera de vista,
  desvanece el borde por donde continúa: es la señal de «hay más»
  sin flechas ni texto.
- **Evita:** cortar la lista a ras con un elemento entero, que se
  lee como «esto es todo», o añadir una indicación textual redundante.
- **Prueba:** sin tocar nada se entiende que la lista sigue; al
  llegar al final, el desvanecido desaparece.

### 32. Imagen borrosa que se afina

- **Haz:** mientras una imagen carga, muestra su versión borrosa o
  un fondo de su color dominante en el hueco exacto que ocupará, y
  afínala al llegar. El hueco reservado ya lo pide la regla 7; esto evita además el destello blanco.
- **Evita:** huecos blancos transitorios que después desplazan el texto, o
  indicadores de carga sobre cada foto de una galería.
- **Prueba:** con red lenta, la página se lee entera con las
  imágenes aún borrosas y nada se mueve cuando se afinan.

### 33. Botón que se hunde

- **Haz:** al pulsar, el botón se encoge ligeramente (escala en
  torno a 0,97) mientras está presionado y vuelve al soltar. Es la
  respuesta física que confirma el toque antes que cualquier
  resultado.
- **Evita:** botones que no reaccionan hasta que llega la respuesta,
  que invitan al doble clic, y hundimientos exagerados.
- **Prueba:** mantén pulsado: se nota el hundimiento; suelta fuera
  del botón: vuelve sin disparar la acción. Respeta
  `prefers-reduced-motion` como el resto del pulido.

## Cuarta parte: seis reglas adicionales

Las siguientes reglas complementan los bloques anteriores.

### 1. Fotografías reales, no ilustraciones sustitutivas

- **Haz:** si el hueco es para una foto —producto, alojamiento,
  persona—, pon una foto real o deja el hueco honesto con su
  estado vacío. La ilustración tiene su sitio: donde ilustra, no
  donde finge ser una fotografía.
- **Evita:** degradados, ilustraciones o imágenes generadas
  ocupando el lugar de la foto que el usuario espera ver para
  decidir. Se detecta de inmediato y se percibe como relleno.
- **Prueba:** en un listado, todas las tarjetas muestran foto real
  o ninguna finge tenerla; ninguna mezcla.
- **Sin excepción:** nunca debe inventarse la imagen de algo real.

### 2. Nunca el icono de destellos

- **Haz:** si una función usa IA, dilo con el verbo —«Resumir»,
  «Corregir»— y, si hace falta icono, uno que diga qué hace la
  acción, no que es mágica.
- **Evita:** el icono de destellos (✨) como marca de «esto es IA»:
  es un recurso visual asociado a la generación automática y no
  aporta información.
- **Prueba:** busca destellos en la interfaz: cero. Cada botón de
  IA se entiende por su texto.

### 3. Fechas y números, de una sola manera

- **Haz:** fija un formato único para fechas, horas, moneda y
  cifras —con la localización del usuario— y aplícalo en toda la
  interfaz: tablas, tarjetas, correos y notificaciones. La
  abreviatura («1,4 mil») solo donde el espacio la exija y siempre
  la misma.
- **Evita:** mezclar «4 ene 2027» con «12/01/26» y «1.250,00 €» con
  «980 EUR» y «2310€» en la misma tabla. Cada formato distinto introduce una duda innecesaria para quien lee.
- **Prueba:** recorre tres pantallas con fechas e importes: mismo
  formato en las tres, sin excepción.
- **Excepción:** la cita literal conserva su formato original; las cifras
  que son nombres —un teléfono, un número de pedido— no se alinean ni se
  reformatean como cantidades.

### 4. Eliminación del vocabulario genérico de IA

- **Haz:** escribe el texto de la interfaz y del marketing con
  verbos y datos concretos: qué hace, cuánto tarda, qué cuesta.
- **Evita:** la jerga hueca de generación automática —«sin fisuras»,
  «desbloquea», «sin esfuerzo», «revolucionario», «potencia»,
  «eleva», «de vanguardia» y sus equivalentes en inglés—: se percibe como texto de plantilla y no afirma nada comprobable.
- **Prueba:** lee el texto en voz alta y pregunta de cada adjetivo
  «¿comparado con qué?». Si no hay respuesta, debe eliminarse.

### 5. Resaltado de la fila bajo el cursor

- **Haz:** en listas y tablas clicables, la fila bajo el cursor o
  con foco de teclado se resalta de forma visible, para que se
  sepa qué se va a abrir antes de hacer clic.
- **Evita:** filas que no reaccionan hasta el clic, o el resaltado
  solo en el texto cuando toda la fila es el objetivo.
- **Prueba:** recorre la lista con ratón y con tabulador: siempre se identifica la fila actual.
- **Excepción:** el resaltado al pasar el cursor solo en dispositivos que
  tienen hover (`@media (hover: hover)`); en táctil no debe quedar un
  resaltado pegado tras tocar.

### 6. Todas las páginas, el mismo ancho

- **Haz:** el contenedor principal mantiene el mismo ancho y los
  mismos márgenes en todas las secciones; el contenido se adapta
  dentro, la retícula no salta al navegar.
- **Evita:** pestañas que ensanchan o estrechan la página y desplazan el contenido de un lado a otro, lo que se percibe como
  descuido.
- **Prueba:** cambia entre secciones mirando un borde fijo —el
  menú, el título—: no se mueve ni un píxel.

## Quinta parte: seis reglas adicionales

Las siguientes reglas complementan los bloques anteriores.

### 1. Que parezca una sola app

- **Haz:** todas las pantallas comparten navegación, espaciados,
  radios, iconos, tono de texto y comportamiento de los controles.
  Una pantalla nueva hereda el sistema; no estrena el suyo.
- **Evita:** cada sección con su propio estilo —una con tarjetas y
  sombras, otra plana, otra con otra tipografía—: parece compuesta a partir de varias plantillas y evidencia la
  generación automática.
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
  acaba de cambiar. Es ruido visual que obliga a esperar su desaparición.
- **Prueba:** activa y desactiva cada control: ninguno genera un
  aviso que repita su propio estado.

### 3. Sin flechas decorativas en botones

- **Haz:** el botón se entiende por su verbo —«Empezar»,
  «Descargar», «Ver precios»— y, si lleva icono, que aporte
  información: qué hace o a dónde lleva.
- **Evita:** la flecha «→» pegada a cada llamada a la acción por convención de plantilla. No aporta información adicional y
  uniformiza todos los botones.
- **Prueba:** quita las flechas: si ningún botón pierde significado,
  sobraban todas.
- **Excepción:** el chevron de una fila que abre su detalle y el indicador
  de enlace que sale de la aplicación informan del destino; no son
  flechas decorativas.

### 4. Sin fondos de cuadrícula

- **Haz:** fondo plano, con el color y el contraste haciendo el
  trabajo. La rejilla solo donde es una herramienta —un editor, un
  mapa, una superficie de datos— y ayuda a colocar o a medir.
- **Evita:** la cuadrícula o la trama de puntos decorativa tras el
  titular principal: es un rasgo característico de las plantillas generadas y no aporta
  estructura, solo textura.
- **Prueba:** quita el fondo decorativo: si la pantalla no pierde
  nada, déjalo quitado.

### 5. Sin fundido sistemático al entrar

- **Haz:** el contenido aparece directamente. Anima solo lo que
  comunica: un cambio de estado, un elemento nuevo que entra, la
  continuidad entre dos vistas. Respeta `prefers-reduced-motion`
  como el resto del pulido.
- **Evita:** el fundido con subida aplicado a cada título, tarjeta
  y párrafo al cargar o al hacer scroll: retrasa la lectura, se
  repite en cada visita y convierte la página en una secuencia animada.
- **Prueba:** recarga y navega entre secciones: el texto se puede
  leer al instante, sin esperar a que nada termine de aparecer.
- **Excepción:** el movimiento que responde a una acción de la persona
  —abrir, cerrar, reordenar— comunica el cambio; no es fundido de entrada.

### 6. Numerar solo pasos reales

- **Haz:** números cuando hay un orden que importa y pasos que se
  completan uno tras otro —un asistente, un proceso, unas
  instrucciones—, y con el progreso visible si el usuario está
  dentro del proceso.
- **Evita:** el «01, 02, 03» decorativo sobre ventajas o
  características que no son pasos ni tienen orden: simula una estructura inexistente.
- **Prueba:** quita los números: si no se pierde ningún orden ni
  ninguna instrucción, no eran pasos.

## Sexta parte: cinco reglas adicionales

Las siguientes reglas complementan los bloques anteriores.

### 1. Sin fondos beige genéricos

- **Haz:** el fondo sale de la identidad del producto: blanco, un
  gris neutro o el color que el sistema de diseño defina, con el
  contraste haciendo el trabajo. Un tono cálido solo si la identidad
  lo justifica y se aplica con criterio en todo el producto.
- **Evita:** la página beige o crema por defecto, sin relación con la
  marca: es un rasgo característico de las plantillas generadas,
  igual que la cuadrícula de fondo, y no aporta estructura ni
  significado.
- **Prueba:** sustituye el fondo por blanco: si la pantalla no pierde
  identidad ni legibilidad, el beige era decoración de plantilla.
- **Excepción:** el tono beige o crema es el color de marca o forma
  parte de la identidad definida del producto, y se aplica con
  criterio en todo él.

### 2. Sin caracteres separadores decorativos

- **Haz:** los datos se separan con espacio, alineación y estructura:
  columnas, filas y agrupación por proximidad. Cada dato ocupa su
  sitio y se lee sin signos intermedios.
- **Evita:** los caracteres «•», «|» o «—» intercalados entre datos
  como recurso de composición. No separan mejor que el espacio,
  ensucian la lectura y evidencian la generación automática.
- **Prueba:** retira los separadores y ajusta el espaciado: si cada
  dato sigue distinguiéndose, los caracteres sobraban.

### 3. Sin saludo de bienvenida

- **Haz:** la pantalla empieza por su contenido y su acción
  principal. El nombre del usuario solo donde identifica la cuenta o
  confirma una acción, no como encabezado.
- **Evita:** el «¡Hola, usuario!» y las cabeceras de bienvenida que
  ocupan la primera línea sin aportar información: desplazan el
  contenido útil y se repiten en cada visita.
- **Prueba:** elimina el saludo: si la pantalla no pierde ninguna
  información, no debe volver.

### 4. Tipografía e iconografía propias, no las de serie

- **Haz:** la tipografía y el conjunto de iconos se eligen según la
  identidad del producto y se aplican con coherencia en todas las
  pantallas, con los pesos y tamaños de la escala definida.
- **Evita:** la fuente y los iconos que la plantilla o el kit de
  componentes traen por defecto, sin decisión alguna: son la firma
  más reconocible de la generación automática y hacen que productos
  distintos parezcan el mismo.
- **Prueba:** compara la pantalla con la de otro producto construido
  con la misma plantilla: si solo cambia el logotipo, la tipografía
  y la iconografía son las de serie.

### 5. Logotipos sin nombre redundante

- **Haz:** en filas de marcas, integraciones o clientes, el logotipo
  se presenta solo, con tamaño y tratamiento uniformes y texto
  alternativo para quien no lo ve.
- **Evita:** el nombre de la marca escrito junto a su logotipo: repite
  el mismo dato dos veces, desordena la fila con longitudes dispares
  y convierte un elemento de reconocimiento en texto.
- **Prueba:** retira los nombres: si cada marca sigue reconociéndose
  por su logotipo, el texto era redundante.
- **Excepción:** la marca no es ampliamente conocida o su logotipo no
  se reconoce por sí solo; en ese caso el nombre acompaña al
  logotipo.

## Método de revisión

Las reglas dicen qué sobra o qué está mal; este método dice cómo se
comprueba sin aplicarlas a ciegas. Se aplica al revisar una pantalla,
sola o dentro de la auditoría siguiente.

- **Medir, no mirar a ojo.** La alineación se comprueba con números:
  se leen las posiciones de los elementos en la página
  (`getBoundingClientRect`) y se listan bordes izquierdos, bordes
  derechos, huecos entre vecinos y radios de esquina. La desigualdad
  aparece entonces como números que deberían coincidir y no coinciden
  —bordes a 1–8 px unos de otros, huecos sin escala, radios sin
  relación—, y se corrige hasta diferencia cero, medida, no estimada.
  Causas habituales de descuadre que deben buscarse: un contenedor
  vacío que sigue participando en el `gap` de flex o grid, una altura
  mínima conservada para algo oculto, rellenos sumados de dos padres
  y extras ópticos como un desplazamiento de 2 px en el texto bajo
  una imagen.
- **Segunda pasada solo para borrar.** Con las primeras correcciones
  aplicadas, se recorre de nuevo la pantalla con una única pregunta
  por elemento: ¿alguien lo echaría de menos? Lo que nadie echaría de
  menos se elimina. Borrar va antes que alinear: no se alinea lo que
  se va a eliminar, y la segunda pasada caza lo que la primera dejó
  por costumbre. Al borrar texto visible no debe borrarse el nombre
  accesible de un control.
- **Lo que el usuario eligió gana.** Si el usuario pidió un color, una
  fuente, una disposición o una redacción, o los eligió entre
  opciones, se mantienen y el conflicto con estas reglas se señala en
  una línea, sin imponer el criterio por encima de su elección. Nunca
  debe eliminarse información ni funcionalidad solo por limpieza: si
  una corrección lo exige, se propone antes y se espera la decisión.
- **Excepciones legítimas.** Varias reglas llevan su excepción
  indicada («Excepción»): el caso en que el elemento cumple una
  función real y debe dejarse. La excepción se aplica cuando se da
  ese caso concreto, no por preferencia estética; si no se da, rige
  la regla.

## Auditoría de una interfaz existente

Las reglas anteriores dicen qué está mal. Esto dice en qué orden se
arregla una aplicación que ya funciona pero parece generada por IA.
Solicitar una mejora estética sin este proceso suele producir el
resultado contrario: más tarjetas, degradados, sombras, iconos y texto.

1. **Inspecciona antes de editar.** Recorre la aplicación entera, no
   solo la pantalla visible: rutas, componentes compartidos, sistema
   de diseño y librería que ya usa. Captura las vistas principales en
   móvil y escritorio, con sus estados de carga, vacío, con datos,
   error y deshabilitado. No rediseñes todavía.
2. **Audita y clasifica el slop.** Lista lo que sobra por tipo:
   tarjetas innecesarias o anidadas, distintivos e iconos sin función,
   degradados/sombras/radios inconsistentes, texto promocional y
   microtexto genérico, acciones compitiendo, jerarquía débil,
   espaciado y tipografía sin escala, controles duplicados y patrones
   de dashboard o landing genéricos que no encajan con este producto.
3. **Define una única dirección.** La personalidad procede del
   producto, sus usuarios y su contenido —editorial, técnica,
   minimalista, cálida, densa—, no de la plantilla predominante en el momento. Una
   familia tipográfica principal, paleta limitada con el acento
   reservado a acciones y estados, escala de espaciado única. Ninguna página debe parecer diseñada por separado.
4. **Simplifica la estructura.** Elimina secciones, contenedores y
   controles que no ayuden a completar la tarea. Agrupa por
   proximidad, títulos o divisores antes que por tarjetas. Una acción
   principal por vista; las secundarias, a menú o con menos peso.
   Primero lo necesario para decidir; el detalle, después.
5. **Jerarquía antes que decoración.** Qué se mira primero, segundo y
   tercero se resuelve con tamaño, peso, contraste y posición, no con
   color ni adornos. El contenido es la interfaz; el contenedor no
   compite con él. El espacio en blanco crea estructura, no rellena.
6. **Si el rediseño es de envergadura, presenta opciones antes de
   implementarlo.** Dos o tres direcciones con sus ventajas y
   contrapartidas, y espera la elección. Las mejoras pequeñas y claramente justificadas pueden aplicarse sin
   consulta previa. Critica tu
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

### Búsquedas rápidas en el código

Puntos de partida para localizar cada vicio en el código durante la
auditoría, no una prueba: cada hallazgo se comprueba en la pantalla
antes de corregirlo, y la ausencia de hallazgos no demuestra que la
pantalla esté limpia.

| Vicio buscado | Patrón |
|---|---|
| Bordes izquierdos de color | `border-left:`, `border-inline-start`, `border-l-` |
| Degradados y resplandores | `linear-gradient`, `radial-gradient`, `bg-gradient`, `background-clip: text`, `blur-3xl` |
| Fondos de cuadrícula | `background-size` junto a un degradado con `1px, transparent 1px` |
| Beige y aspecto por defecto | `#F4F1EA`, `#FAF7F2`, `#D97757`, serif solo en titulares, `Inter`, `lucide` |
| Demasiados tamaños | cada `font-size` distinto, y contarlos |
| Radios sin relación | cada `border-radius` distinto, `rounded-`, comparando padre e hijo |
| Mayúsculas de adorno | `text-transform: uppercase`, `letter-spacing: .1em`, `tracking-wide` |
| Caracteres como iconos | `✓ ✕ × ★ → ✨ •` en el marcado o en las cadenas |
| Separadores decorativos | `·`, `•` o `\|` y `/` con espacios en cadenas, `.join(' · ')` |
| Pasos falsos | `01`, `02`, `padStart(2` junto a un índice |
| Botones vagos | `>Enviar<`, `>Aceptar<`, `>Confirmar<`, `'Enviar'` |
| Errores vagos | `Algo salió mal`, `Ups`, `inténtalo de nuevo más tarde` |
| Saludos | `Buenos días`, `Hola de nuevo`, `Bienvenido` |
| Avisos innecesarios | `toast.success(`, `¡Éxito!`, `correctamente` |
| Fundidos de entrada | `whileInView`, `IntersectionObserver`, `data-aos`, `fade-in-up` |
| Cifras sueltas | importes en tablas sin `tabular-nums` ni alineación a la derecha |
| Diálogos apilados | cada sitio que abre un diálogo, y qué puede estar ya abierto ahí |
| Sin hover | elementos clicables sin regla `:hover` dentro de `@media (hover: hover)` |
| Filtros que se pierden | estado de filtros que nunca llega a `URLSearchParams`, `history.replaceState` ni al router |
| Unidades mezcladas | `yd` y `yardas`, `min` y `minutos`, opciones de `toLocaleDateString` que difieren entre pantallas |


## Referencia de diseño y tokens

Corregir alineaciones, espaciados y botones de forma aislada,
pantalla a pantalla, trata síntomas: sin un sistema subyacente, cada
página nueva define sus medidas sin criterio común. Los principales
sistemas de diseño ya han publicado su criterio —cuadrícula, escala
de espaciado, alineación, jerarquía tipográfica y de color,
elevación, espacio en blanco y puntos de ruptura—; debe utilizarse
como referencia en lugar de reinventarlo.

- **Haz:** elige **una** especificación oficial adecuada al tipo de
  producto y úsala como referencia de criterio, no como plantilla
  visual. Ejemplos de su época (diciembre de 2026): Apple Human
  Interface Guidelines, Google Material Design 3, Microsoft Fluent
  2, IBM Carbon, Atlassian Design System, Ant Design. Destila lo
  elegido en un `DESIGN.md` en la raíz del proyecto con los design
  tokens clave —color, espaciado, radios, tipografía, sombras,
  tamaños de componente— y léelo antes de crear o modificar páginas.
  Es el formato emergente para este fin (en diciembre de 2026:
  especificación abierta de Google Labs, aún en fase alfa, tokens en
  YAML acompañados de prosa que explica cuándo usar cada uno y una
  CLI de validación; el equivalente en diseño de `AGENTS.md`).
  Si el proyecto ya tiene uno, es la fuente de verdad visual: no
  crees otro sistema paralelo en un fichero distinto.
  En un proyecto existente, los tokens salen de su identidad actual
  y la referencia solo ordena el sistema: no debe imponerse el aspecto de Material ni de Carbon sobre un
  producto que ya tiene identidad propia.
- **Referencias antes que adjetivos:** antes de diseñar, reúne
  referencias visuales reales por aspecto —movimiento, componentes,
  color, composición— y destila los principios que las hacen parecer
  diseñadas en vez de generadas, sin copiar ninguna. Una instrucción genérica de mejora estética produce resultados de
  plantilla; una referencia aporta criterio.
  Ejemplos de su época (diciembre de 2026): 60fps.design
  (movimiento), component.gallery (componentes), realtimecolors.com
  (color), shadergradient.co (fondos), bentogrids.com (composición),
  footer.design (pies). Son ejemplos, no recomendaciones permanentes:
  verifica que siguen existiendo y son lo que eran antes de usarlas,
  y sustitúyelos por equivalentes vigentes si han cambiado.
- **Evita:** valores arbitrarios fuera de la escala —un `margin: 13px`
  aquí, un radio de 7px allá, un tamaño de fuente que no está en la
  escala—. Cada valor aislado es una decisión no registrada que la siguiente
  pantalla puede reproducir incorrectamente. Tampoco mezcles criterios de
  varios sistemas a la vez: dos sistemas en conflicto producen la inconsistencia que se
  pretende evitar. Tampoco debe intentarse aplicar varios sistemas
  completos: debe elegirse uno y destilarse.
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
  por entregado. Un `DESIGN.md` obsoleto es peor que su ausencia: un agente posterior
  lo leerá como fuente de verdad y revertirá el rediseño a los
  valores anteriores. Si durante el trabajo se detecta que el
  documento ya no coincide con la interfaz real, debe señalarse y
  proponerse su actualización en ese momento; no debe seguirse
  construyendo sobre una referencia incorrecta.

## Orden de aplicación

Al crear o revisar una pantalla, trabaja en este orden:

1. **Patrón y componentes primero (parte 1, regla 9; parte 2, regla 10;
   anexo):** decide el flujo según cómo lo resuelven las apps reales del
   sector y reutiliza los componentes que el proyecto ya tiene; si falta
   uno con comportamiento complejo, primitivos headless antes que
   escribirlo, verificando la dependencia en ese momento.
2. **Contenido mínimo (parte 1, reglas 5, 2, 4; parte 2, reglas 4, 6, 8, 9):**
   escribe solo el contenido principal y la acción principal, con texto
   literal, botones que nombran la acción, sin etiquetas eyebrow, sin
   símbolos de adorno y sin cifras inventadas. Cada dato una vez.
   Revisa críticamente y elimina lo superfluo.
3. **Estructura sin trampas (parte 1, reglas 3, 8):** un solo nivel de
   modal, selección y creación en línea, filas completas clicables.
   Proximidad, un elemento dominante y contenido principal sin scroll.
4. **Señales con significado (parte 1, reglas 1, 6; parte 2, reglas 1, 2, 3, 5, 7):**
   color, distintivos y puntos solo para excepciones reales; sin degradados
   ni resplandores, iconos de un set en vez de emojis, pocos tamaños de
   fuente de una escala y barra de desplazamiento discreta.
5. **Carga estable (parte 1, reglas 10, 7):** skeleton con la forma final
   y espacio reservado para todo lo que carga tarde.
6. **Pulido (tercera parte):** solo con la pantalla funcionando, añade
   los detalles que resuelvan un problema real de esa pantalla —feedback,
   continuidad, gestos— respetando `prefers-reduced-motion`. Si un detalle
   exige texto o elementos nuevos sin función, no debe aplicarse.

## Lista de verificación antes de entregar una interfaz

Debe recorrerse la pantalla y responderse afirmativamente a cada
punto. Una respuesta negativa se corrige antes de la entrega; no se
registra como mejora futura.

- [ ] Ninguna tarjeta o fila lleva borde izquierdo de color decorativo.
- [ ] Ningún subtítulo repite su etiqueta ni ningún texto explica lo obvio.
- [ ] Ningún formulario lleva ayuda bajo campos que se entienden solos.
- [ ] No hay modal sobre modal; seleccionar y crear se resuelve en el mismo
      sitio.
- [ ] Títulos y botones dicen literalmente lo que son y lo que hacen, sin
      frases de marketing ni saludos decorativos.
- [ ] No hay métricas, filtros ni metadatos que no sirvan para decidir o
      actuar.
- [ ] Los distintivos marcan solo excepciones; el estado normal va en texto plano
      o no debe incluirse.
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
- [ ] Sin fondo beige o crema genérico ajeno a la identidad del
      producto.
- [ ] Iconos lineales de un mismo set en menús y navegación; ningún
      emoji hace de icono ni hay estrellitas de «IA».
- [ ] Tipografía e iconografía elegidas para el producto, no las que
      la plantilla trae por defecto.
- [ ] Puntos de «en directo» solo en lo que está ocurriendo ahora.
- [ ] Sin etiquetas eyebrow, numeración decorativa ni mayúsculas de
      adorno sobre los titulares.
- [ ] Barra de desplazamiento fina y discreta, que no empuja el contenido.
- [ ] Cada botón nombra su acción; ninguno dice solo «Enviar»,
      «Aceptar» o «Confirmar».
- [ ] Pocos tamaños de fuente, todos de una escala y cada uno con un rol.
- [ ] Sin caracteres raros de adorno (¶, §) en encabezados ni apartados.
- [ ] Sin caracteres separadores decorativos («•», «|», «—») entre
      datos; separan el espacio y la estructura.
- [ ] Logotipos de marcas e integraciones sin el nombre repetido al
      lado.
- [ ] Ninguna cifra inventada: cada estadística tiene fuente real o no debe incluirse.
- [ ] El mismo control para lo mismo en toda la pantalla y en las
      hermanas; ningún componente reinventado si ya existía.
- [ ] Todo componente con comportamiento complejo sale de reutilizar
      (proyecto, primitivos headless o librería madura) y, si se añadió
      una dependencia, se verificó en ese momento que sigue viva,
      con licencia compatible y sin avisos de seguridad (ver anexo).
- [ ] Cada dato aparece una vez por página y cada concepto tiene un
      único término en todas las superficies.
- [ ] Bordes mínimos y nunca anidados; sin datos, KPI ni contadores que
      nadie utiliza para actuar.
- [ ] Secciones que no aplican ocultas; estados vacíos solo con acción
      real posible.
- [ ] Cada control junto a lo que cambia, un elemento dominante y el
      contenido principal visible sin scroll en 14 pulgadas.
- [ ] Listas largas con resumen y «Mostrar más»; pestañas y filtros en
      la URL, compartibles y estables al recargar.
- [ ] Monospace solo para texto de máquina literal; gráficos con líneas
      rectas y marcas cuadradas.
- [ ] Al eliminar interfaz se eliminó también su código huérfano, sin
      referencias activas.
- [ ] La alineación se midió con números (bordes, huecos y radios), no
      a ojo, y las diferencias que debían ser cero lo son.
- [ ] Se hizo una segunda pasada solo para borrar, y lo que nadie
      echaría de menos ya no está.
- [ ] Lo que el usuario eligió expresamente se mantiene, con el
      conflicto señalado si lo hay; nada se eliminó solo por limpieza.

De la tercera parte, donde apliquen:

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

Este anexo desarrolla la regla 10 de la segunda parte. No es
necesario desarrollar un motor nuevo para representar modales en cada
proyecto: el coste principal de un componente no es su escritura,
sino su mantenimiento, y los casos límite —foco atrapado, tecla de
escape, bloqueo de desplazamiento, teclado, lector de pantalla— ya
han sido identificados y resueltos por implementaciones existentes.

### El principio

- **Haz:** antes de escribir un componente con comportamiento complejo
  —diálogo/modal, menú, tooltip, acordeón, selector de fechas,
  arrastrar y reordenar, tabla de datos, subida de archivos,
  notificaciones, paleta de comandos, código OTP, carrusel—, busca si
  ya existe resuelto, en este orden: en el propio proyecto, en los
  primitivos headless del framework o en una librería madura y
  especializada.
- **Evita:** construirlo desde cero por mera posibilidad técnica.
  Generar el código puede costar lo mismo que importar el componente,
  pero cada reinvención es código que deberá probarse, corregirse y
  comprenderse meses después, sin la comunidad que ya resolvió los
  casos límite.
- **Prueba:** si escribes uno desde cero, justifícalo en una frase:
  qué no resolvía lo existente. Sin esa frase, se reutiliza.

### Primera opción: primitivos headless (en Vue, Reka UI)

- **Haz:** en proyectos Vue, parte de Reka UI: una librería de
  componentes primitivos (headless) que da el funcionamiento —foco,
  teclado, accesibilidad, estados— sin diseño, para adaptar el aspecto
  a cada proyecto. En otro framework, busca el equivalente: primitivos
  sin diseño visual impuesto.
- **Evita:** librerías con diseño incluido como primera opción.
  Ahorran tiempo, pero imponen su aspecto, y los proyectos acaban
  pareciéndose a la librería. El funcionamiento viene resuelto; el
  diseño debe decidirlo el proyecto.
- **Prueba:** el componente se ve como el resto de tu interfaz, no como
  la demo de la librería, y la accesibilidad viene incorporada, en lugar de depender de
  recordar cada atributo ARIA.

### Segunda opción: librerías especializadas maduras

Si algo no se puede hacer con los primitivos headless, debe usarse
una librería especializada madura en vez de construir el componente.
Ejemplos conocidos en el ecosistema React, citados como ejemplos de
su época (diciembre de 2026) y no como recomendación permanente:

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
que resuelva esa misma necesidad con la misma madurez. Lo que se reutiliza es la decisión de no reescribir lo ya resuelto,
no el paquete concreto.

### Movimiento y animación: también se reutiliza

La tercera parte pide detalles de movimiento (origen de la animación,
números que ruedan, profundidad, toasts). Eso tampoco se escribe
desde cero: un motor de animación propio tiende a producir curvas
de aceleración imprecisas, fotogramas perdidos y omisión de
`prefers-reduced-motion`. Ejemplos de su época (diciembre de 2026),
citados igual que los anteriores: ejemplos, no recomendación
permanente:

| Necesidad | Ejemplo de su época | Nota |
|---|---|---|
| Animación de interfaz (React/JS) | Motion (motiondivision/motion) | Tercera parte, detalles 5, 16 y 19 |
| Motor de animación JS general | Anime.js (juliangarnier/anime) | Sin framework; sirve en Vue |
| Interpolación suave de números | Ola (franciscop/ola) | Tercera parte, detalle 12 |
| Tweening ligero | Shifty (jeremyckahn/shifty), TweenJS (CreateJS/TweenJS) | TweenJS llevaba años sin actividad ya en 2026: verificar antes |
| Animaciones de After Effects en web | Lottie (airbnb/lottie-web) | Para ilustraciones animadas, no para microinteracciones |
| Canvas interactivo (editores, pizarras) | Konva (konvajs/konva) | Grafos de escena, arrastrar, transformar |
| Dibujo 2D en web | Two.js (jonobr1/two.js) | API de dibujo agnóstica del renderizador |
| 3D en HTML con GPU | Lume (lume/lume) | Solo si el proyecto requiere 3D |
| Componentes para agentes IA | AffectUI (flohoeller/affectui) | Árboles de agente, llamadas a herramientas, aprobaciones |
| Vídeo generado con código | Remotion skills (remotion-dev/skills), Motion Canvas (motion-canvas/motion-canvas), Manim (ManimCommunity/manim, Python) | No son UI: son para producir vídeo, no para animar pantallas |
| Codificar GIF | gifenc (mattdesl/gifenc) | Utilidad de exportación, no de interfaz |

Las listas de repositorios que circulan en redes sociales suelen
mezclar librerías de interfaz con herramientas de vídeo y utilidades
sueltas. Antes de usar un nombre procedente de una de esas listas,
debe verificarse qué es exactamente y si resuelve la necesidad
concreta; su aparición en una lista no lo convierte en dependencia
de interfaz. La regla de la tercera parte prevalece sobre la
librería: el movimiento explica un cambio de estado, no decora; con
`prefers-reduced-motion` debe desactivarse igualmente.

### Verificar en el navegador antes de entregar

El cumplimiento de estas reglas no se verifica leyendo el código,
sino inspeccionando la pantalla. Entregar una interfaz sin abrirla
implica trabajar sin verificación visual, con riesgos habituales:
texto de depuración visible, desbordes, botones sin nombre y estados
limitados al flujo principal.

- **Haz:** antes de entregar, abre la pantalla en un navegador real
  controlado por el agente, haz captura y comprueba contra este
  fichero: ¿sobra texto?, ¿cada botón nombra su acción?, ¿se ve el
  estado vacío, el de carga y el de error?, ¿aguanta el ancho móvil
  sin desbordar?, ¿el foco se ve al navegar con teclado?
- **Ejemplos de su época** (diciembre de 2026, misma cláusula
  atemporal de abajo): Playwright MCP (microsoft/playwright-mcp) para
  navegar, interactuar y capturar la interfaz; Chrome
  DevTools MCP (ChromeDevTools/chrome-devtools-mcp) para inspeccionar
  consola, red y rendimiento. Si el proyecto parte de un diseño en
  Figma, un servidor que le pase ese contexto al agente (en su época,
  GLips/Figma-Context-MCP) evita tener que inferirlo.
- **Evita:** dar por válida una pantalla porque compila, porque las
  pruebas pasan o porque el código parece cumplir la regla. La
  compilación correcta no garantiza una presentación correcta.
- **Prueba:** al entregar, deben indicarse las pantallas inspeccionadas
  y las correcciones realizadas tras la inspección. Si no fue posible
  abrir la interfaz, debe declararse explícitamente en lugar de
  entregar como verificado lo que no se ha visto.

Antes de escribir el código existe el problema simétrico: los
agentes tienden a generar patrones web antiguos, predominantes en
sus datos de entrenamiento, para necesidades que la plataforma ya
resuelve. Debe contrastarse la solución con la guía oficial vigente
de la plataforma y con los objetivos de compatibilidad del proyecto.
En diciembre de 2026, esa referencia es Modern Web Guidance, de
Chrome for Developers: guías revisadas por especialistas, información
de Baseline y reglas de accesibilidad para agentes de programación,
complementaria a DevTools. **Si la skill está disponible en el
entorno, debe utilizarse**, al igual que Playwright MCP para la
verificación. Si no está disponible, debe instalarse o solicitarse su
instalación antes de continuar sin esa referencia; si no es posible,
debe declararse y trabajarse con la documentación oficial vigente en
lugar de con conocimiento recordado. La plataforma ya resuelve, en
muchos casos, diálogos, popovers, acordeones y transiciones de
vista: antes de importar o escribir un componente, debe comprobarse
si el navegador ya ofrece esa capacidad y si su soporte entra en el
objetivo de compatibilidad.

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
  sospechosos; un traspaso reciente a responsables desconocidos es una señal de
  alarma.
- **Nombre y paquete oficiales:** debe prestarse atención al typosquatting y a los paquetes que imitan
  al original; contrasta con la documentación o el
  repositorio oficial.
- **Encaja con la versión del framework** que usa el proyecto, sin obligar a actualizar una parte sustancial del árbol de
  dependencias para un componente.

Si algo no puede verificarse, debe declararse explícitamente y
proponerse la
alternativa equivalente que sí pase la comprobación, o resuélvelo con
los primitivos headless. Nunca debe instalarse de memoria un nombre que anteriormente fuera
la opción recomendada.

### Reglas de uso

- Una dependencia nueva por necesidad, no por precaución genérica:
  se incorpora cuando un componente concreto la exige, no en la
  plantilla del proyecto.
- Debe fijarse la versión instalada; no deben usarse rangos abiertos
  que introduzcan un cambio mayor sin decisión explícita.
- No mezcles dos librerías para lo mismo en el mismo proyecto: un
  problema, una solución (parte 2, regla 10).
- Si el proyecto ya dispone de un componente para esa función, debe
  usarse ese aunque la librería ofrezca una alternativa superior. La
  consistencia interna prevalece sobre la novedad.
- Al entregar, debe indicarse qué se reutilizó y qué se verificó de
  su estado —mantenimiento, licencia y seguridad—, en una línea por
  dependencia nueva.

## Al entregar

- Debe resumirse en dos o tres líneas qué se eliminó o simplificó
  aplicando estas reglas, no solo qué se añadió. Si se aplicaron
  detalles de la tercera parte, deben indicarse cuáles y qué problema
  de esa pantalla resuelve cada uno.
- Si se mantiene algo que incumple una regla por requisito del usuario
  o por una limitación técnica, debe declararse explícitamente y
  explicarse qué sería necesario para cumplirla.

## Fuentes

Origen de cada bloque, a efectos de atribución. La inclusión de una
fuente no implica que su contenido se reproduzca literalmente: las
reglas anteriores son una adaptación y síntesis.

- **Primera parte:** @gkurttech, «How to unslop your UI, Part 1»
  (vídeo, diciembre de 2026).
- **Segunda parte:** @gkurttech, «How to unslop your UI, Part 2»,
  https://x.com/gkurttech/status/2136422260567314558
- **Reglas complementarias:** gwevans, skill `deslop-ui`,
  https://github.com/gwevans/skills
- **Tercera parte, detalles 1 a 25:** «25 UI details AI won't do by
  default» (vídeo, diciembre de 2026).
- **Tercera parte, detalles 26 a 33:** @the_luckforest, «17 more UI
  details», https://x.com/the_luckforest/status/2136854435271692576
- **Cuarta parte:** @gkurttech, «How to unslop your UI, part 3»,
  https://x.com/gkurttech/status/2137095387035128179/video/1
- **Quinta parte:** @gkurttech, «How to unslop your UI, part 4»,
  https://x.com/gkurttech/status/2137453999968153607
- **Sexta parte:** @gkurttech, «How to unslop your UI, part 5»,
  https://x.com/gkurttech/status/2137800281685471526
- **Método de revisión, excepciones y búsquedas rápidas:** @Una,
  skill `unslop-ui`, https://github.com/una/unslop-ui
- **Auditoría de una interfaz existente:** @Sujay__Raj, publicación
  sobre auditoría y rediseño de interfaces con agentes,
  https://x.com/Sujay__Raj/status/2136447337807429837
- **Referencia de diseño y tokens:** @python_xxt, publicación sobre
  sistemas de diseño oficiales y `DESIGN.md`,
  https://x.com/python_xxt/status/2136673769246830930; y
  @dariosolenne, publicación sobre referencias visuales por aspecto,
  https://x.com/dariosolenne/status/2137179611649724521
- **Anexo, librerías especializadas:** @wuyi_ai, publicación con
  repositorios de componentes abiertos,
  https://x.com/wuyi_ai/status/2136383194429640867
- **Anexo, movimiento y animación:** @maxinspo, «Make your UI move»,
  https://x.com/maxinspo/status/2136424710351020410
- **Anexo, verificación y guía de plataforma:** Chrome for
  Developers (@ChromiumDev), anuncio de Modern Web Guidance 1.0,
  https://x.com/ChromiumDev/status/2121339675667309047
