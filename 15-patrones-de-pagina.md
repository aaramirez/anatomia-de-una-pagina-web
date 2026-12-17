---
titulo: "Patrones de página: aterrizaje, tablero, formulario por pasos, lista con detalle y configuración"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de página: aterrizaje, tablero, formulario por pasos, lista con detalle y configuración

*Andrea Salas necesita una página para lanzar la mermelada de mora y un tablero más claro para Tomás Quintero. Este capítulo reúne las piezas de los capítulos anteriores en las cinco plantillas que cubren casi todo lo que se pide, y enseña a pedirlas por su nombre en lugar de describirlas desde cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, tiene dos encargos esta semana: una página para lanzar la mermelada de mora y una revisión del tablero de ventas de **Tomás Quintero**, el analista de inteligencia de negocios. Hace un mes habría escrito «hazme una página bonita para vender la mermelada». Ahora ya sabe nombrar el **hero** (*hero*), la **tarjeta** (*card*), el **botón principal** (*primary button*) y la **barra lateral** (*sidebar*). Falta el último escalón: nombrar la pantalla **completa**. Este capítulo reúne lo aprendido en cinco plantillas y muestra cómo se pide cada una.

## Las plantillas de la oficina: casi toda pantalla es una variación de unas pocas

En una oficina nadie redacta una carta desde la hoja en blanco. Hay una plantilla de factura, una de acta de reunión, una de solicitud de vacaciones. Cada una ya trae sus partes en el orden de siempre, y quien la llena solo cambia los datos. Las pantallas funcionan igual: una persona que entra a la web de Alimentos Ejemplo, a su tablero de ventas o al sistema de pedidos reconoce de inmediato qué clase de pantalla tiene delante, aunque nunca la haya visto.

A esa plantilla se le llama **patrón** (*pattern*): una solución de pantalla que se repite porque funciona, con un nombre, unas piezas fijas y un orden habitual. Un patrón no es un componente (un botón, una tarjeta) sino una **combinación** de componentes y secciones. Los capítulos anteriores nombraron las piezas; este nombra los conjuntos.

> **Imagínalo así.** Las plantillas de la oficina. Una plantilla de factura siempre trae el membrete arriba, los datos del cliente a la izquierda, la tabla de productos al centro y el total abajo a la derecha. Si le pides a alguien «hazme una factura», no le explicas dónde va cada cosa. Con las pantallas pasa igual: «una página de aterrizaje con hero, tres beneficios y precios» le dice a una persona, o a una inteligencia artificial (*artificial intelligence*, IA), el orden, las piezas y el propósito de la pantalla en una sola frase.

Cinco patrones cubren casi todo lo que se pide en una empresa como Alimentos Ejemplo:

| Patrón | Para qué sirve | Ejemplo en Alimentos Ejemplo |
|---|---|---|
| Página de aterrizaje (*landing page*) | convencer a alguien de hacer **una** cosa | el lanzamiento de la mermelada de mora |
| Tablero (*dashboard*) | mirar cifras de un vistazo y decidir | el tablero de ventas de Tomás |
| Formulario de varios pasos (*multi-step form*) | pedir muchos datos sin abrumar | el alta de una tienda cliente |
| Lista con detalle (*master-detail*) | recorrer muchos elementos y abrir uno | los pedidos de las tiendas |
| Configuración (*settings*) | ajustar cómo se comporta algo | las alertas del tablero |

Quedan fuera, por ahora, las pantallas de una sola pieza que se verán al final del capítulo (inicio de sesión, error 404, confirmación, carrito). El primer laboratorio entrena la mirada para reconocerlas.

> **Laboratorio interactivo: Reconoce el patrón**
>
> Diez pantallas de ejemplo, dibujadas como esquemas, esperan su patrón. Elige una (con el ratón, o con Tab y Enter) y asígnala a uno de los cinco patrones con los botones. El laboratorio te dice si acertaste y marca en el dibujo **las piezas que delatan** el patrón: la barra lateral y las tarjetas de indicador del tablero, el indicador de pasos del formulario por pasos, la lista a la izquierda del detalle. Si te equivocas, te dice qué pieza te engañó.
>
> Las pantallas son esquemas inventados para el curso, no capturas de ninguna marca. Con el teclado: Tab para recorrer las pantallas, Enter para elegir una y Tab para llegar a los cinco botones de patrón.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-lab-1

## Página de aterrizaje (*landing page*): hero, beneficios, prueba social, precios y llamado a la acción

Una **página de aterrizaje** (*landing page*) es la página a la que llega una persona después de tocar un anuncio, un enlace de correo o un código QR (*Quick Response*, respuesta rápida). Tiene **un solo propósito**: que haga una cosa (comprar, pedir una muestra, suscribirse). Por eso casi no tiene navegación: cada enlace que sale de la página es una puerta de escape.

Sus piezas, de arriba abajo, casi siempre en este orden:

1. **Encabezado** (*header*) corto: logo y, a lo sumo, un botón. A veces ni siquiera lleva barra de navegación.
2. **Hero** (*hero*): titular, subtítulo, **botón principal** (*primary button*) y una imagen. Es lo que se lee primero, arriba a la izquierda (capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html)).
3. **Beneficios** (*benefits*): tres o cuatro iconos con una frase cada uno. Responden «¿qué gano yo?», no «¿qué tiene el producto?».
4. **Prueba social** (*social proof*): lo que dicen otros que ya compraron, en tarjetas con una opinión, un nombre y un oficio. Tiene que ser verdadera: una opinión inventada engaña a quien lee.
5. **Precios** (*pricing*): una o varias tarjetas con el precio, lo que incluye y su propio botón. Si hay una opción recomendada, se marca con una insignia.
6. **Llamado a la acción** (*call to action*, CTA) final: una franja que repite el botón principal para quien llegó hasta abajo convencido.
7. **Pie de página** (*footer*): lo legal y los contactos, sin competir con el botón.

*Diagrama: **Anatomía de una página de aterrizaje.** En el centro, una página de lanzamiento de la mermelada de mora dibujada con rectángulos: encabezado corto, hero con titular y un botón principal, tres beneficios con icono, tres tarjetas de opinión, una tarjeta de precio, una franja final con el botón repetido y el pie de página. A los lados, cada sección con su nombre en español y en inglés, en el orden en que se recorre de arriba hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-1))

Lo que suele salir mal: poner **dos o tres propósitos** (comprar, suscribirse y leer el blog, todo en la misma pantalla), esconder el botón principal después de mucho texto, o llenarla de beneficios que son características («12 frascos de 300 g») en lugar de ventajas («lista para untar, sin conservantes artificiales»). La tabla muestra cómo se traduce el primer hallazgo a un pedido:

| Pedido vago | Pedido preciso |
|---|---|
| «Hazme una página bonita para vender la mermelada» | «Crea una página de aterrizaje para la Mermelada de mora con un hero (titular, subtítulo y botón principal «Pedir caja»), tres beneficios con icono, una fila de tres opiniones de tiendas, una tarjeta de precio de la caja de 12 × 300 g (US$57,60) con la insignia «−10 %» y una franja final que repita el botón. Sin barra de navegación» |

### Práctica (en el navegador): Lista las secciones de una página de aterrizaje pública

Abre en el navegador la página de descarga de un producto público, por ejemplo `https://www.mozilla.org/es-ES/firefox/new/`. Solo vas a mirar: no descargues nada ni escribas en ningún campo. Baja por la página de arriba abajo y apunta, en un papel o en una hoja de cálculo, cada sección con su nombre del curso (encabezado, hero, beneficios, prueba social, precios, llamado a la acción, pie de página). Después busca el botón principal y cuenta cuántas veces se repite.

1. Haz la lista de secciones en el orden en que aparecen.
2. Marca cuáles de las siete piezas de este capítulo existen y cuáles no.
3. Anota las veces que aparece el botón principal y con qué texto.

**Qué observar:** cuántas secciones tiene la página, en qué orden aparecen el precio y la prueba social (si existen: hay productos gratuitos que no tienen precio) y dónde se repite el botón principal. Compara con la anatomía de la figura anterior. La página puede cambiar con el tiempo y según tu país: lo que importa es el método de lista, no que coincida una por una.

## Tablero (*dashboard*): tarjetas de indicador, gráficos, filtros y la jerarquía de lo que se mira primero

Un **tablero** (*dashboard*) es una pantalla para **mirar** cifras y decidir, no para llenar datos. Su pregunta es «¿cómo vamos?», y debe contestarse en cinco segundos. El de Tomás Quintero tiene las piezas clásicas:

- **Barra lateral** (*sidebar*) a la izquierda con las secciones: Resumen, Ventas, Productos, Clientes.
- **Encabezado** con el título («Ventas · noviembre 2026») y, a la derecha, los **filtros** (*filters*): Región (Todas, Norte, Centro, Sur) y Periodo.
- **Tarjetas de indicador** (*KPI cards*, de *Key Performance Indicator*): una cifra grande con su rótulo. En el de Tomás, **Ventas del mes** US$8,3 millones, **Pedidos** 83.300, **Clientes activos** 200.000 y **Margen bruto** 40 %.
- Un **gráfico de líneas** (*line chart*) con las ventas de los últimos doce meses.
- Una **tabla** (*table*) de los productos más vendidos.

*Diagrama: **Anatomía del tablero de ventas de Tomás.** Una pantalla dibujada con rectángulos: un encabezado con el título «Ventas · noviembre 2026» y dos filtros a la derecha, la barra lateral con cuatro opciones, una fila de cuatro tarjetas de indicador, un gráfico de líneas de doce meses y una tabla de productos. Cada pieza lleva su nombre en español y en inglés. La fila de tarjetas está justo debajo del título porque es lo primero que se lee.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-2))

Lo que importa en un tablero es la **jerarquía de lo que se mira primero**. La vista recorre la pantalla de arriba hacia abajo y de izquierda a derecha (el patrón de lectura en F del capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html)). Así que arriba, en la primera fila, va lo que decide; el detalle va abajo. Valeria Saavedra, la directora financiera, abre el tablero para saber si se cumplieron las ventas. Si esa cifra está en la última tarjeta, a la derecha y debajo de un gráfico, tiene que buscarla, y lo que hay que buscar se pasa por alto.

Qué suele salir mal: **demasiadas tarjetas** (ninguna destaca), gráficos sin título que dicen qué miden, filtros que no se ven aplicados («¿estas cifras son de todas las regiones o del Norte?») y una tabla ancha que se desborda en el celular (ver capítulo [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)). Cuál gráfico usar para cada indicador es tema de otro curso: [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/temario.html), en preparación.

> **Laboratorio interactivo: Arma un tablero**
>
> Tienes el tablero de ventas de Tomás con sus cuatro tarjetas, el gráfico y la tabla. Elige qué dato debe encontrar Valeria primero y mueve las tarjetas con los botones ◀ y ▶, o súbelas por encima del gráfico, para ver cómo cambia el **recorrido de lectura**: los números sobre cada pieza indican en qué puesto se lee. Prueba también la jerarquía plana (todo del mismo tamaño) frente a una tarjeta destacada, y mira cuántas piezas se leen antes de llegar al dato que decide.
>
> Haz clic en una tarjeta del tablero para elegirla. Los números negros son el orden de lectura (arriba a la izquierda primero, como en el patrón de lectura en F) y el rojo marca el dato que Valeria busca. Es una regla simplificada para ver la idea, no una medición: una tarjeta destacada se cuenta justo después del título y los filtros. Las cifras son las del tablero de ejemplo de Alimentos Ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-lab-2

| Pedido vago | Pedido preciso |
|---|---|
| «Que el tablero se vea más ordenado» | «En el tablero de ventas, deja la fila de cuatro tarjetas de indicador justo debajo del título, con Ventas del mes primero y en tamaño mayor; pon el gráfico de líneas debajo y la tabla al final. No cambies los filtros ni la barra lateral» |

## Formulario de varios pasos (*multi-step form*, *wizard*): pasos, progreso, volver y guardar

Un **formulario de varios pasos** (*multi-step form*, también llamado *wizard*, «asistente») reparte un formulario largo en pantallas cortas, cada una con un tema. Piensa en una ventanilla de banco que no te pide todos los datos de golpe sino que va pasando por «tus datos», «tu dirección» y «confirma». Cada paso es fácil por sí solo, y saber cuántos faltan baja la sensación de peso. El capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html) explica los campos; este patrón los **organiza**.

Sus piezas:

- **Indicador de pasos** (*stepper*): «Paso 2 de 3» o tres círculos numerados unidos por una línea.
- **Título del paso** (*step title*): una palabra («Entrega»).
- **Campos de texto** con su **etiqueta del campo** (*label*) y, cuando hace falta, un **texto de ayuda** (*helper text*).
- Un **botón principal** «Continuar» y un **botón fantasma** «Atrás». Volver no debe borrar lo que ya se escribió.
- Un enlace «Guardar y salir» para quien no puede terminar ahora.
- Al final, un paso de **revisión** donde se ve todo junto antes de enviar.

*Diagrama: **Anatomía de un formulario de tres pasos.** La pantalla del paso 2 («Entrega») del alta de una tienda cliente: arriba, el indicador de pasos con tres círculos (el primero ya hecho, el segundo activo, el tercero pendiente) y el enlace «Guardar y salir»; debajo, el título del paso, tres campos de texto con su etiqueta, el texto de ayuda de uno de ellos y, abajo, el botón fantasma «Atrás» a la izquierda y el botón principal «Continuar» a la derecha. Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-3))

Cuándo conviene: cuando hay más de unos pocos campos, cuando se pueden agrupar por tema o cuando algunos datos solo se necesitan según las respuestas anteriores. Cuándo no: un formulario de tres campos (nombre, correo, mensaje) en tres pasos solo agrega clics. Lo que más suele salir mal: pasos que no se pueden revisar, un «Atrás» que pierde los datos, un indicador de pasos que miente (dice «2 de 3» y luego aparecen cinco pasos) y pedir datos que todavía no hacen falta. La **divulgación progresiva** (*progressive disclosure*), mostrar solo lo necesario en cada momento, es la idea que sostiene el patrón; la describe el [Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/).

> **Laboratorio interactivo: Formulario de tres pasos**
>
> Un formulario de alta de tienda tiene nueve campos. Asigna cada uno al paso 1, 2 o 3, o decide no pedirlo todavía, y activa o no el indicador de pasos y el enlace «Guardar y salir». Mira la versión larga (todo en una pantalla) frente a tu versión por pasos. **Aviso:** los porcentajes salen de un modelo de ejemplo, inventado para el laboratorio, no de mediciones reales: sirven para ver cómo se mueve el resultado al agrupar y quitar campos, no para predecir el de una empresa.
>
> **Modelo de ejemplo, no medición real.** Cada campo suma una «fricción» (obligatorio 1, opcional 0,5, formas de pago 1,5, el dato fiscal 2) y cada pantalla pierde una parte de las personas que crece más rápido que la fricción: pantallas más cargadas, más abandono. El indicador de pasos y el enlace «Guardar y salir» reducen esa pérdida, y cada paso extra cuesta un pequeño clic. Los números son inventados para ver el efecto de agrupar y quitar campos; no los uses para predecir el resultado de ninguna empresa.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-lab-3

| Pedido vago | Pedido preciso |
|---|---|
| «El formulario de alta de tiendas es muy largo, arréglalo» | «Convierte el formulario de alta en tres pasos: Datos de la tienda, Entrega y Revisión. Muestra «Paso 2 de 3» arriba, el botón fantasma «Atrás» y el botón principal «Continuar» abajo, y un enlace «Guardar y salir». No cambies los campos ni sus etiquetas del campo» |

## Lista con detalle (*master-detail*): la lista a la izquierda y el elemento a la derecha

En una **lista con detalle** (*master-detail*) la pantalla se parte en dos: a la izquierda una **lista** (*list*) de elementos y a la derecha el **panel de detalle** del elemento elegido. Es el patrón del correo electrónico (los mensajes a la izquierda, el mensaje abierto a la derecha) y del sistema de pedidos de las tiendas de Alimentos Ejemplo. Su gracia es que no hay que ir y volver: se recorre la lista y el detalle cambia sin salir de la pantalla.

Piezas:

- **Buscador** (*search bar*) y **filtros** encima de la lista (capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html)).
- La **lista**, con filas iguales: nombre, una línea de apoyo y, a menudo, una **insignia** (*badge*) de estado.
- El **elemento seleccionado**, resaltado: es la señal de «este es el que estás viendo».
- El **panel de detalle**: título, insignia, datos, una **tabla** de líneas y los **botones de acción** (el principal arriba o abajo y el resto como botones secundarios).
- En el celular, las dos columnas no caben: la lista ocupa toda la pantalla y el detalle se abre **encima**, con una flecha para volver (capítulo [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)). Material Design lo llama «lista-detalle» entre sus [disposiciones canónicas](https://m3.material.io/foundations/layout/canonical-layouts).

*Diagrama: **Anatomía de una lista con detalle.** La pantalla de pedidos: a la izquierda, un buscador y una lista de cuatro pedidos de tiendas (#1042 a #1045), con el segundo resaltado como elemento seleccionado; a la derecha, el panel de detalle del pedido #1043, con una insignia «Pendiente», una tabla con tres líneas de producto que suman US$211,20 y, abajo, los botones de acción, entre ellos «Marcar como entregado». Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-4))

Este patrón trae una **excepción conocida** a la regla del capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) de un solo desplazamiento: en una pantalla grande de altura fija, la lista y el detalle se desplazan cada uno por su lado, y funciona porque la página en sí no se mueve y cada panel muestra su barra. Se acepta solo así, avisada. Si además la página entera se desplaza, aparece el **desplazamiento anidado** (*nested scroll*): la persona no sabe qué parte se mueve. En el celular se evita por completo. Otros fallos: no resaltar el elemento seleccionado, filas tan parecidas que no se distinguen y un detalle sin botón de acción claro.

| Pedido vago | Pedido preciso |
|---|---|
| «Quiero ver los pedidos y sus detalles» | «Crea una pantalla de lista con detalle: a la izquierda un buscador y la lista de pedidos con el nombre de la tienda y una insignia de estado; a la derecha el detalle del pedido seleccionado con una tabla de productos y el botón principal «Marcar como entregado». Resalta la fila seleccionada. En el celular, muestra la lista y abre el detalle encima» |

## Configuración o ajustes (*settings*): secciones, interruptores y el botón de guardar

Una pantalla de **configuración** (*settings*, también «ajustes») es donde la persona cambia cómo se comporta algo: sus avisos, su idioma, su privacidad. Se reconoce por tener muchas **filas** con una pregunta y un control, agrupadas por tema. En el tablero de Tomás, por ejemplo, está la configuración de **alertas**: avisarle por correo cuando las ventas caen por debajo de la meta.

Piezas:

- Un **menú de secciones** a la izquierda (Cuenta, Notificaciones, Privacidad) o, en el celular, una lista que abre cada sección.
- **Títulos de sección** y **filas**: una pregunta clara (la etiqueta del campo), un **texto de ayuda** que dice qué pasa al activarla y el control a la derecha.
- Controles según el tipo de decisión: **interruptor** (*switch*) para encender o apagar, **casilla** (*checkbox*) para elegir varias opciones, **botones de opción** (*radio button*) para elegir una, **selector** (*select*) para una lista larga.
- Una **barra de acciones** al pie con el **botón principal** «Guardar cambios» y un botón fantasma «Descartar cambios». Un interruptor que se aplica al instante (como el de encender las luces) no necesita guardar; los que se confirman en grupo, sí. Hay que decidirlo y ser coherente: mezclar los dos modos en la misma pantalla confunde.

*Diagrama: **Anatomía de una pantalla de configuración.** La sección «Notificaciones» de las alertas del tablero: un menú de secciones a la izquierda (con «Notificaciones» seleccionada); a la derecha, un título de sección, dos filas con etiqueta, texto de ayuda e interruptor, un grupo de dos casillas para elegir canales y, al pie, la barra de acciones con el botón principal «Guardar cambios» y el botón fantasma «Descartar cambios». Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-5))

Lo que suele salir mal: rótulos ambiguos («Activar» sin decir qué), interruptores cuyo estado no se entiende (¿«Sí» significa que recibo o que no recibo avisos?), un botón «Guardar» escondido al final de una página muy larga y cambios que se pierden al salir sin avisar. El capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) cubre los estados de cada control.

| Pedido vago | Pedido preciso |
|---|---|
| «Que el usuario pueda configurar sus avisos» | «Crea una pantalla de configuración de alertas con un menú de secciones a la izquierda (Cuenta, Notificaciones, Privacidad) y, en Notificaciones, dos interruptores con texto de ayuda («Ventas por debajo de la meta», «Resumen semanal por correo»), dos casillas de canal (Correo, Celular) y una barra al pie con el botón principal «Guardar cambios» y el botón fantasma «Descartar cambios»» |

## Otras páginas que se piden a menudo: inicio de sesión, error 404, confirmación y carrito

Además de los cinco patrones, hay pantallas pequeñas que aparecen en casi todo producto. Se piden por su nombre, y vale la pena conocer sus piezas:

- **Inicio de sesión** (*login*, *sign in*): un contenedor centrado con dos campos de texto (correo y contraseña), un botón principal «Ingresar», un enlace «¿Olvidaste tu contraseña?» y, si se permite, una opción para crear cuenta. Sin barra de navegación: la persona está haciendo una sola cosa.
- **Error 404** (*not found*): la página que sale cuando el enlace no existe. Debe decir con palabras claras qué pasó («No encontramos esta página»), no culpar a la persona y ofrecer una salida: un botón «Volver al inicio» y, mejor, un buscador.
- **Confirmación** (*confirmation page*): la que aparece al terminar una acción. Dice que **sí** funcionó, resume lo que se hizo (número de pedido, fecha) y dice qué sigue. Es un **estado de éxito** (capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html)) a pantalla completa. El GOV.UK Design System tiene un [patrón de páginas de confirmación](https://design-system.service.gov.uk/patterns/confirmation-pages/) muy claro.
- **Carrito** (*cart*): la lista de lo elegido, con cantidad editable, precio por línea, un resumen del total y un botón principal «Ir a pagar». Es la puerta del **proceso de pago** (*checkout*), que suele ser en sí un formulario de varios pasos.

> **En la práctica.** Los catálogos de patrones son públicos y se pueden consultar sin registro. El GOV.UK Design System, del gobierno del Reino Unido, publica [patrones completos](https://design-system.service.gov.uk/patterns/) (páginas de confirmación, de preguntas, de errores) con el porqué de cada decisión. Material Design define las [disposiciones canónicas](https://m3.material.io/foundations/layout/canonical-layouts) (lista-detalle, panel de apoyo, galería). Carbon, el sistema de IBM, tiene guías para [tableros de datos](https://carbondesignsystem.com/data-visualization/dashboards/). Los tres son ejemplos públicos del mercado: no hay que adoptarlos, pero sirven para saber cómo suena un buen nombre de patrón.

## Cómo describir un patrón completo con las piezas que ya sabes nombrar

Con el vocabulario del curso, describir una pantalla completa es una frase con tres partes: **el nombre del patrón**, **sus piezas en orden** y **lo que no se toca o no se quiere**. Compara estas dos versiones del pedido de Andrea para el lanzamiento:

> Vago: «Hazme una página para el lanzamiento de la mermelada, que se vea moderna y que la gente compre.»

> Preciso: «Crea una **página de aterrizaje** para la Mermelada de mora con: **hero** (titular «Mermelada de mora, como la de casa», subtítulo, **botón principal** «Pedir caja» e imagen de un frasco), **tres beneficios** con icono, **tres tarjetas de opinión** de tiendas, **una tarjeta de precio** de la caja de 12 × 300 g (US$57,60) con la insignia «−10 %» y una **franja final** con el botón repetido. Usa los colores y la tipografía de la web actual. Sin barra de navegación.»

La segunda contiene el patrón, siete piezas, los textos exactos y una restricción. No dice «moderno»: ese adjetivo se reemplazó por decisiones concretas (capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html)). El orden de la receta, que formaliza el capítulo [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html), es: **patrón, piezas, textos, qué no se toca**.

Dos consejos finales. Primero, si no sabes qué patrón es, **descríbele a la IA el propósito** («quiero que una tienda nueva se dé de alta con pocos datos») y pídele que proponga el patrón con sus piezas antes de dibujar nada: es más barato corregir una lista que una pantalla. Segundo, un patrón es un punto de partida, no una cárcel: puedes pedir «un tablero con una barra de filtros arriba en lugar de la barra lateral», porque ya sabes cómo se llaman las piezas que cambias.

La idea clave: **Antes de describir una pantalla desde cero, nómbrala como un patrón: «una página de aterrizaje con hero, tres beneficios y precios» ya dice el noventa por ciento.**

### Pruébate

- **¿Por qué una página de aterrizaje casi no lleva barra de navegación?**
  Respuesta: Porque tiene un solo propósito (que la persona haga una cosa) y cada enlace que sale de la página es una puerta de escape. Lo que sí lleva es el botón principal, que se repite.
- **En el tablero de Tomás, Valeria busca si se cumplieron las ventas. ¿Dónde debería estar esa cifra y por qué?**
  Respuesta: En la primera tarjeta de la primera fila, arriba a la izquierda y con el tamaño mayor, porque la mirada recorre la pantalla de arriba abajo y de izquierda a derecha, y lo que decide debe leerse primero.
- **¿Cuándo no conviene un formulario de varios pasos?**
  Respuesta: Cuando hay pocos campos (por ejemplo tres): partirlo solo agrega clics. Conviene cuando hay muchos campos agrupables por tema o que dependen de respuestas anteriores.
- **¿Cómo se ve en el celular una lista con detalle?**
  Respuesta: La lista ocupa toda la pantalla y el detalle se abre encima, con una flecha para volver; las dos columnas no caben a la vez.
- **¿Cuándo una pantalla de configuración necesita «Guardar cambios» y cuándo no?**
  Respuesta: Los controles que se aplican al instante (un interruptor que enciende algo) no lo necesitan; los que se confirman en grupo, sí. Lo importante es elegir un modo y no mezclarlos en la misma pantalla.
- **Reescribe «hazme una página para vender» usando el nombre del patrón y las piezas.**
  Respuesta: «Crea una página de aterrizaje con hero (titular, subtítulo y botón principal), tres beneficios con icono, tres opiniones de clientes, una tarjeta de precio y una franja final con el botón repetido. Sin barra de navegación.»

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **prueba A/B** (*A/B test*) y cómo se usa para decidir entre dos versiones de una página de aterrizaje?
   Pista: busca «prueba A/B qué es».
2. ¿Qué es la **tasa de conversión** (*conversion rate*) y qué conversión mide una página de aterrizaje?
   Pista: busca «tasa de conversión definición».
3. ¿Qué es la **carga cognitiva** (*cognitive load*) y qué tiene que ver con partir un formulario en pasos?
   Pista: busca «cognitive load UX».
4. ¿Qué es un **boceto de baja fidelidad** (*wireframe*) y en qué se parecen los dibujos de este capítulo?
   Pista: busca «wireframe qué es».

### Para saber más

- [Wizards: Definition and Design Recommendations, Nielsen Norman Group (inglés)](https://www.nngroup.com/articles/wizards/) · lectura
- [Progressive Disclosure, Nielsen Norman Group (inglés)](https://www.nngroup.com/articles/progressive-disclosure/) · lectura
- [Patrones del GOV.UK Design System (inglés)](https://design-system.service.gov.uk/patterns/) · catálogo
- [Disposiciones canónicas de Material Design 3 (inglés)](https://m3.material.io/foundations/layout/canonical-layouts) · catálogo
