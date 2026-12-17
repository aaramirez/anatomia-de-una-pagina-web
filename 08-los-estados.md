---
titulo: "Los estados: cómo cambia cada componente según lo que le pasa"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los estados: cómo cambia cada componente según lo que le pasa

*Andrea Salas le pidió a la inteligencia artificial (IA) «el botón Ver productos» y recibió un botón verde precioso. Al pasar el puntero no pasaba nada, con el teclado no se veía dónde estaba, al pagar con el carrito vacío se podía pulsar igual, y cuando la conexión era lenta la página parecía congelada. Este capítulo nombra las caras de cada componente (reposo, puntero encima, foco, presionado, deshabilitado, cargando, vacío, error, éxito) y enseña a pedirlas todas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html.

**Andrea Salas** abrió en su teléfono la página que le entregó la inteligencia artificial (IA, *artificial intelligence*) y probó el botón «Ver productos». Se veía perfecto: verde, redondeado, con la tipografía de la marca. Pero en la computadora no cambiaba al pasarle el puntero, al recorrer la página con el teclado no se veía cuál botón estaba activo, el botón «Pagar» se podía pulsar con el carrito vacío y, con la conexión lenta, la lista de productos se quedaba en blanco tantos segundos que Andrea pensó que la tienda se había caído. Todo funcionaba. Lo que faltaba eran **los estados**: las caras que un componente muestra según lo que le esté pasando. Este es el capítulo que cierra la parte de componentes, porque casi todos los capítulos anteriores se quedaron en la cara de reposo.

## El semáforo: un mismo objeto con varias caras según el momento

Un semáforo es un solo aparato con tres caras: rojo, ámbar y verde. Nadie dice «hay tres semáforos». Todos entendemos que es **el mismo objeto** diciendo algo distinto según el momento. Un botón es igual: es un solo componente que, según lo que le pase, se ve de una forma u otra. Cada una de esas formas es un **estado** (*state*).

> **Imagínalo así.** Un semáforo apagado, o con una sola luz fija, no sirve para cruzar la calle. Un botón con un solo aspecto, el de reposo, tampoco sirve para usar la página: quien pasa el puntero no sabe si el botón «ve» que está encima, quien usa el teclado no sabe dónde está parado, quien pulsó no sabe si el clic llegó. Cada cara le dice a la persona algo que necesita saber en ese momento. Y una IA que solo recibe «hazme un semáforo» pinta una sola luz.

La idea es sencilla y su consecuencia es grande: **una interfaz** (*user interface*, lo que la persona ve y toca) **no es una imagen, es un conjunto de imágenes que se alternan según lo que ocurre**. Cuando alguien dice «el botón se ve bien», casi siempre habla de una sola de esas imágenes. El Material Design 3 de Google dedica una [sección completa a los estados de interacción](https://m3.material.io/foundations/interaction/states/overview) precisamente porque es donde las interfaces suelen quedar a medias.

*Diagrama: **Las seis caras de un botón.** El **botón principal** (*primary button*, el de la acción más importante de la zona) «Ver productos» del **hero** (*hero*, la primera zona grande de la página) de Alimentos Ejemplo seis veces, en una fila: reposo (*default*), puntero encima (*hover*, un tono más oscuro), foco (*focus*, con un contorno azul alrededor), presionado (*pressed*, aún más oscuro y un poco más pequeño), deshabilitado (*disabled*, gris apagado) y cargando (*loading*, con una rueda de espera y el texto «Cargando…»). Debajo de cada uno, su nombre en español y en inglés, y una frase que dice qué cambia y quién lo provoca: el puntero, el teclado, el clic, el sistema.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-1))

## Reposo (*default*), puntero encima (*hover*), foco (*focus*) y presionado (*pressed*, *active*)

Cuatro estados que cualquier persona provoca sin saberlo:

- El **reposo** (*default*) es la cara normal: nadie está interactuando. Es la que se muestra en las capturas y en los diseños, y la única que se suele pedir.
- El **puntero encima** (*hover*) ocurre al pasar el puntero (el ratón o el panel táctil) sin pulsar. Es una señal de «esto se puede pulsar»: el botón se oscurece un poco, el **enlace** (*link*) se subraya. Solo existe en dispositivos con puntero: **en el celular no hay *hover***, así que nada importante puede depender de él.
- El **foco** (*focus*) marca cuál elemento recibe lo que se teclea. Se llega a él con la tecla Tab y se ve como un **contorno** alrededor del elemento. Su grosor se mide en **píxeles** (*pixel*, px), el punto más pequeño de la pantalla, y su color se escribe con un **código de color** como #1d4ed8, un azul: se usa azul y no el mostaza de la marca porque el mostaza no contrasta lo bastante sobre el fondo crema. Es lo que permite usar la página sin ratón, y por eso las pautas de accesibilidad exigen que sea [visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html). **Nunca se quita el contorno de foco** sin poner otro mejor: es la causa de que muchas personas se pierdan en una página. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) lo explica con detalle.
- El **presionado** (*pressed*, también *active*) dura mientras se mantiene el clic o el toque. Confirma que el gesto llegó: el botón «se hunde», se oscurece más o se achica un poco.

Los tres últimos son respuestas al usuario; el reposo es la ausencia de respuesta. Por eso es importante que **cada uno sea distinguible de los otros**: si el *hover* y el reposo casi no se distinguen, el *hover* no cumple su función.

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón reaccione» | «Cuando se pase el puntero sobre el botón principal "Ver productos" del hero, oscurece su fondo verde un 10 % con una transición de 0,15 segundos, sin cambiar su tamaño ni su texto. No toques los demás botones» |
| «Que se vea dónde estoy con el teclado» | «Cuando cualquier botón, enlace o campo reciba el foco con la tecla Tab, muestra un contorno azul #1d4ed8 de 3 px separado 2 px del elemento; no lo quites nunca. No cambies el estado de reposo» |
| «Que se note el clic» | «Mientras se mantenga presionado el botón principal, oscurécelo otro 10 % y reduce su tamaño un 3 %. Al soltar, que vuelva a su reposo» |

*Diagrama: **Cómo pasa un botón de un estado a otro.** Un diagrama de estados con cajas y flechas. En la fila de arriba, el camino del ratón: reposo, puntero encima (al acercar el puntero), presionado (al mantener el clic), cargando (al soltar, mientras el sistema trabaja) y, al terminar, éxito o error. En la fila de abajo, el camino del teclado: reposo, foco (con la tecla Tab), presionado (con Enter o la barra espaciadora). Una flecha de regreso lleva de cada estado al reposo cuando el puntero se va o el foco sale. Aparte, en gris, deshabilitado: un estado al que no se llega con el usuario, lo decide el sistema.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-2))

> **Laboratorio interactivo: Un botón, todos sus estados**
>
> Elige un estado del botón principal «Ver productos» del hero (reposo, puntero encima, foco, presionado, deshabilitado o cargando) y mira cómo se llama, qué cambia y cómo se pide. Prueba el botón de verdad con el puntero y con la tecla Tab, y marca la casilla que simula una IA que solo entrega el estado de reposo.
>
> El botón de la maqueta es de verdad: pasa el puntero, pulsa Tab hasta llegar a él y mantenlo presionado. Los botones de arriba solo fuerzan el aspecto.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-lab-1

## Deshabilitado (*disabled*): por qué un botón se apaga y cómo avisar la razón

Un componente **deshabilitado** (*disabled*) está presente pero **no responde**: se ve apagado, en gris, y no se puede pulsar ni enfocar con el teclado. Se usa cuando la acción **todavía no es posible**: «Pagar» con el carrito vacío, «Siguiente» con un **campo obligatorio** (*required field*, uno que hay que llenar) sin llenar.

El problema es que un botón gris **no dice por qué**. Quien lo ve se pregunta «¿está roto?». Hay dos maneras de resolverlo:

1. **Explicar la razón al lado**, con un **texto de ayuda** (*helper text*): «Agrega al menos una caja para pagar».
2. **No deshabilitar, y avisar al pulsar**: dejar el botón activo y, si falta algo, mostrar el error junto al campo que falta. Es lo que muchos sistemas de diseño prefieren cuando la razón no es obvia, porque el aviso le llega a quien lo pidió.

Y una regla: lo deshabilitado **debe seguir siendo legible**. Gris claro sobre blanco que no se lee no es «apagado»: es ilegible. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) vuelve sobre el **contraste** (*contrast*).

*Diagrama: **El botón apagado que no dice por qué.** A la izquierda, «así no»: un botón «Pagar» gris sin ninguna explicación, junto a un carrito vacío; la persona no sabe si falló algo. A la derecha, «así sí»: el mismo botón gris con un texto de ayuda debajo, «Agrega al menos una caja para pagar», y un enlace «Ver productos». Debajo, una tercera opción: el botón activo y, al pulsarlo con el carrito vacío, un aviso que dice qué falta.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que no se pueda pulsar si falta algo» | «Deshabilita el botón "Pagar" mientras el carrito esté vacío: fondo gris claro y texto gris oscuro legible, y debajo el texto de ayuda "Agrega al menos una caja para pagar". Que se active apenas haya una caja. No cambies el botón "Seguir comprando"» |

## Cargando (*loading*): rueda de espera (*spinner*) y esqueleto (*skeleton*), y cuándo usar cada uno

Cuando una acción o una página tarda, la persona necesita saber que **algo está pasando**. Eso es el estado **cargando** (*loading*). Jakob Nielsen resumió hace décadas los [tres límites de tiempo](https://www.nngroup.com/articles/response-times-3-important-limits/) que se perciben: hasta **0,1 segundos** se siente instantáneo y no hace falta ningún aviso; hasta **1 segundo** la persona nota la espera pero sigue concentrada; hasta **10 segundos** conserva la atención, y más allá empieza a distraerse.

Con eso se eligen las piezas:

- **Nada**, si tarda menos de 1 segundo: una animación de menos de un segundo distrae más de lo que ayuda.
- La **rueda de espera** (*spinner*), un círculo que gira, para esperas cortas y de una **acción**: pulsar «Pagar» y esperar la respuesta. Nielsen Norman Group la recomienda para [esperas de entre 2 y 10 segundos](https://www.nngroup.com/articles/progress-indicators/).
- El **esqueleto** (*skeleton*), unos rectángulos grises con la forma de lo que va a aparecer, para la carga de una **página o de una sección**: las **tarjetas** (*cards*) de productos aparecen como bloques grises que se llenan. El esqueleto da una idea de la **disposición** (*layout*) y [reduce la espera percibida](https://www.nngroup.com/articles/skeleton-screens/).
- La **barra de progreso** (*progress bar*) con porcentaje, para esperas de **10 segundos o más**, porque dice cuánto falta.

Y dos reglas: **un botón que carga se deshabilita** mientras tanto, para que un doble clic no pague dos veces, y **el esqueleto tiene la misma disposición que el contenido real**, para que al llegar los datos nada salte de sitio. Para quien tiene activada la preferencia de menos movimiento, las animaciones se detienen y queda una versión quieta.

*Diagrama: **Nada, rueda de espera y esqueleto.** Tres miniaturas de la sección «Productos destacados» mientras cargan. A la izquierda, «nada»: un recuadro en blanco, y debajo la duda de la persona: «¿se colgó?». En el centro, la rueda de espera: un círculo que gira en medio del recuadro, adecuada para acciones cortas. A la derecha, el esqueleto: cuatro tarjetas grises con la forma de las reales (imagen, nombre y precio como bloques), adecuado para cargar una sección. Debajo, una escala de tiempo con los umbrales: menos de 1 segundo, nada; de 2 a 10 segundos, rueda; carga de página o sección, esqueleto; 10 segundos o más, barra de progreso.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se note que está cargando» | «Al pulsar "Pagar", reemplaza el texto del botón por una rueda de espera pequeña y el texto "Procesando…", deshabilita el botón mientras tanto y, si tarda más de 5 segundos, muestra debajo "Sigue procesando, no cierres la página". No cambies el tamaño del botón» |
| «Que no se vea en blanco mientras cargan los productos» | «Mientras cargan los productos destacados, muestra cuatro tarjetas esqueleto (rectángulos grises con un brillo suave) con la misma disposición que las tarjetas reales; al llegar los datos, que se reemplacen sin que nada salte» |

> **Laboratorio interactivo: Cargando contra esqueleto**
>
> Simula una conexión rápida, normal, lenta o muy lenta y carga los productos de Alimentos Ejemplo con nada, con una rueda de espera o con un esqueleto. Mira cuánto tiempo pasa sin señal de vida en cada caso y cuál se siente mejor.
>
> Si tu sistema pide menos movimiento, la rueda y el brillo del esqueleto se quedan quietos.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-lab-2

## Vacío (*empty state*): la pantalla sin datos y cómo convertirla en una invitación a actuar

El **estado vacío** (*empty state*) es lo que se ve cuando **no hay nada que mostrar**: un carrito sin productos, una búsqueda sin resultados, una lista que nadie ha llenado. Es el estado que más se olvida, porque en los diseños siempre hay datos. Y es una oportunidad: según Nielsen Norman Group, un buen [estado vacío](https://www.nngroup.com/articles/empty-state-interface-design/) comunica qué ocurre en el sistema, ayuda a aprender y ofrece un camino directo a la tarea clave.

Hay tres versiones, de peor a mejor:

1. **En blanco**: no hay nada. La persona no sabe si cargó, si falló o si está vacío.
2. **Que explica**: «No tienes pedidos todavía». Dice qué pasa, pero deja a la persona sin salida.
3. **Que invita a actuar**: un icono o ilustración, la explicación y un **botón principal** («Crear mi primer pedido»). Es la que convierte el vacío en el primer paso.

Las causas del vacío también se distinguen, porque el mensaje cambia: **primer uso** (aún no hay nada: se invita a crear), **sin resultados** (filtros o búsqueda sin coincidencias: se ofrece quitar filtros o corregir, como vimos en el capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html)) y **vaciado** (la persona borró todo: se confirma y se ofrece volver a empezar).

*Diagrama: **Tres pantallas vacías.** Tres recuadros del **panel de pedidos** (*orders dashboard*, la pantalla interna donde la empresa ve los pedidos de sus clientes) de Alimentos Ejemplo sin ningún pedido. A la izquierda, en blanco: solo los encabezados de la tabla y nada más. En el centro, el que explica: un texto «Todavía no hay pedidos este mes». A la derecha, el que invita a actuar: un icono de caja, el título «Aún no hay pedidos», la frase «Cuando un cliente compre, aparecerá aquí» y un botón principal «Crear un pedido de prueba». Debajo de cada uno, tres comprobaciones: ¿dice qué pasa?, ¿dice qué hacer? y ¿ofrece el botón?* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Que no quede vacío» | «Si el carrito está vacío, muestra un icono de caja, el título "Tu carrito está vacío", la frase "Agrega cajas de avena, harinas o conservas" y un botón principal "Ver productos". No cambies el resto de la página» |

> **Laboratorio interactivo: La pantalla vacía**
>
> Borra todos los pedidos del panel de pedidos de Alimentos Ejemplo y compara tres estados vacíos: el blanco, el que explica y el que invita a actuar. Prueba el botón de la tercera versión y mira qué comprueba el laboratorio en cada una.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-lab-3

## Error (*error*) y éxito (*success*): cómo se ven, qué dicen y cuánto duran

Los estados de **error** (*error*) y de **éxito** (*success*) dicen cómo terminó una acción. Se pide cuatro cosas de cada uno:

- **Cómo se ven**: color (rojo y verde), **un icono y un texto** (no solo color), y en un campo, el borde marcado.
- **Qué dicen**: el éxito confirma y dice qué pasó («Pago recibido»); el error dice qué falló y cómo arreglarlo (el capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html) detalla cómo se escribe).
- **Dónde aparecen**: el error, junto a lo que falló o en un **banner de alerta** (*alert banner*); el éxito, en un **aviso emergente** (*toast*) o en una pantalla de confirmación (las piezas del capítulo [5](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html)).
- **Cuánto duran**: el éxito puede irse solo; el **error se queda hasta que se resuelve**.

Un error muy común es que **la IA entregue solo el éxito**: «el pago funcionó» se diseñó, «el pago falló» nadie lo pidió, y la primera vez que falla un pago la persona ve la página congelada.

| Pedido vago | Pedido preciso |
|---|---|
| «Que avise si salió bien o mal» | «Cuando el pago funcione, muestra un banner de éxito verde con una marca y el texto "Pago recibido"; si falla, un banner de error rojo con un icono, el motivo y un botón "Reintentar" que se quede hasta resolverse. No uses solo el color» |

## Seleccionado (*selected*), activo en el menú (*current*) y arrastrado (*dragged*): los estados de la navegación y de las listas

Hay estados que no pasan en el instante sino que **se quedan**:

- **Seleccionado** (*selected*): un elemento de una lista, una **pestaña** (*tab*), una tarjeta o un **chip** (*chip*) que la persona eligió. Se marca con color de fondo o con una marca de verificación.
- **Activo en el menú** (*current*): el enlace de la **página donde estás**. En la **barra de navegación** (*navigation bar*), «Productos» aparece en verde, en negrita y con una línea mostaza debajo cuando estás en la página de productos. Sirve de «usted está aquí» junto a las **migas de pan** (*breadcrumbs*) del capítulo [2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html).
- **Arrastrado** (*dragged*): un elemento que la persona está moviendo, por ejemplo una tarjeta del panel de pedidos reordenada. Se levanta con una sombra y se hace un poco transparente.

Y como son estados distintos del *hover* y del foco, **se combinan**: una pestaña puede estar seleccionada **y** con el puntero encima **y** con foco, y cada combinación debe verse bien. Por eso la tabla de estados de un componente crece rápido, y por eso las **bibliotecas de componentes** (*component libraries*) del capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) los traen resueltos.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea en qué página estoy» | «En la barra de navegación, marca el enlace de la página actual ("Productos") con texto verde en negrita y una línea mostaza de 2 px debajo; los demás enlaces quedan en reposo. No cambies el orden de los enlaces» |

## El pedido que olvida los estados: por qué la IA entrega la cara normal y deja las demás sin hacer

Cuando alguien pide «un botón» o «una tarjeta», lo que recibe es lo que se **ve** en una captura: el reposo. Los demás estados no se ven en la captura, así que **no se piden, y lo que no se pide, la IA tiende a omitirlo o a resolverlo al azar**. Y los problemas aparecen donde nadie diseñó: el *hover* que no existe, el foco invisible, el botón de pago que se puede pulsar dos veces, la lista que se queda en blanco, el error sin texto.

La solución es dar la lista. Un pedido completo nombra los estados que cada componente necesita, y la forma más corta es **la matriz**: para cada componente, qué estados se piden. «Botón principal: reposo, puntero encima, foco, presionado, deshabilitado y cargando. Campo de texto (*text field*): reposo, foco, error y deshabilitado. Lista de productos: cargando (esqueleto), vacío y con datos.» Es un pedido de tres líneas que evita una semana de correcciones. El capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) lo vuelve parte de las «reglas de la casa» y el [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) lo incluye en la lista de revisión.

*Diagrama: **La matriz de estados.** Dos tablas con las mismas filas, los componentes de Alimentos Ejemplo (botón principal, campo de texto, enlace del menú, tarjeta de producto y lista de productos), y las mismas columnas, los estados (reposo, puntero encima, foco, presionado, deshabilitado, cargando, vacío, error). A la izquierda, «el pedido que olvida los estados»: solo la columna de reposo está marcada. A la derecha, «el pedido completo»: las celdas que cada componente necesita están marcadas, y las que no le corresponden (un enlace no tiene «vacío») llevan un guion.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-6))

### Práctica (en el navegador): Mira los estados de una página real sin tocar nada de lo que contiene

Abre la página principal de Wikipedia en español (`https://es.wikipedia.org/wiki/Wikipedia:Portada`). No escribas nada ni inicies sesión: solo recorres.

1. Pasa el puntero por encima de un enlace y de un botón. Anota cómo cambia cada uno.
2. Pulsa la tecla Tab varias veces y mira cómo se ve el **foco** al pasar por enlaces, por el **buscador** (*search bar*) y por los botones. Pulsa Shift y Tab juntas para volver atrás.
3. Mantén pulsado el botón del ratón sobre un enlace, sin soltar, y mira el estado **presionado**. Antes de soltar, mueve el puntero fuera del enlace y suelta: así no navega a ningún lado.
4. Si quieres ver el estado **cargando**, abre las herramientas del navegador (F12 en Windows y Linux, Cmd + Opción + I en macOS), entra a la pestaña «Red» y elige una velocidad lenta, como «3G lenta», y vuelve a cargar la página.

**Qué observar:** cuántos estados distintos provoca una persona en un minuto sin darse cuenta, cuáles se ven con claridad y cuáles casi no se distinguen (por ejemplo, un *hover* muy tenue) y qué muestra la página mientras carga lento: texto primero, imágenes después, o blanco.

> **Un caso real.** Un operador de comercio en línea de la región pidió a una IA «una tarjeta de producto con botón de compra» y recibió una tarjeta bonita. Al revisarla con el teléfono, el equipo notó que el botón no mostraba que estaba cargando y los clientes lo pulsaban dos veces: se generaban pedidos duplicados. La corrección no fue un cambio de diseño: fue pedir la lista de estados del botón, con el estado «cargando» y el botón deshabilitado mientras tanto. Desde entonces, cada pedido de un componente incluye sus estados.

> **En la práctica.** Las bibliotecas de componentes públicas traen cada componente con sus estados resueltos, y sus páginas de documentación los muestran uno por uno: el [Material Design 3](https://m3.material.io/foundations/interaction/states/overview) tiene una guía de estados de interacción, y el catálogo `component.gallery` incluye [botón](https://component.gallery/components/button/), [esqueleto](https://component.gallery/components/skeleton/), [rueda de espera](https://component.gallery/components/spinner/) y [estado vacío](https://component.gallery/components/empty-state/), con ejemplos de muchos sistemas. Pedir «un botón con todos los estados de Material Design 3» le da a la IA una referencia completa y no una invención.

Andrea ya sabe pedirlo: «el botón principal "Ver productos" con reposo, puntero encima, foco, presionado, deshabilitado y cargando, y una lista de productos con esqueleto y estado vacío». Con eso termina la parte de las piezas. En el capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) empieza otra: cómo se ordenan en la pantalla.

La idea clave: **Pide siempre los estados además de la cara normal: la mayoría de los problemas de una interfaz ocurren en el estado que nadie diseñó.**

### Pruébate

- **¿Por qué no se debe esconder una función importante detrás de un efecto *hover*?**
  Respuesta: Porque en el celular no existe pasar el puntero, y quien usa el teclado tampoco lo provoca: lo importante tiene que verse sin él.
- **¿Para qué sirve el contorno de foco y por qué nunca se quita sin poner otro?**
  Respuesta: Muestra a quien usa el teclado qué elemento está activo; sin él, la persona no sabe dónde está parada en la página.
- **¿Cuándo se usa una rueda de espera y cuándo un esqueleto?**
  Respuesta: La rueda, para esperas cortas de una acción (como pagar); el esqueleto, para cargar una página o una sección, con la forma del contenido que va a aparecer.
- **Un botón «Pagar» gris no dice por qué está apagado. ¿Qué se le agrega?**
  Respuesta: Una razón al lado, como «Agrega al menos una caja para pagar», o se deja activo y se avisa qué falta al pulsarlo.
- **¿Por qué suele fallar la primera vez que algo sale mal en una página generada por una IA?**
  Respuesta: Porque se pidió el estado de éxito y no el de error: lo que no se pide, la IA lo omite o lo resuelve al azar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se entera de que algo está cargando quien usa un **lector de pantalla** (*screen reader*, el programa que lee la página en voz alta) y no ve la rueda de espera?
   Pista: busca «aria-busy loading screen reader».
2. ¿Qué es una **actualización optimista** (*optimistic UI*) y por qué algunas aplicaciones muestran el éxito antes de que el servidor responda?
   Pista: busca «optimistic UI».
3. ¿Qué es el **estado de foco visible** (*focus-visible*) y por qué no aparece al hacer clic con el ratón pero sí con el teclado?
   Pista: busca «focus-visible vs focus».
4. ¿Qué es un **tiempo de espera agotado** (*timeout*) y qué estado de error debería mostrar una página cuando ocurre?
   Pista: busca «timeout error message UX».

### Para saber más

- [Material Design 3: estados de interacción (inglés)](https://m3.material.io/foundations/interaction/states/overview) · referencia
- [Nielsen Norman Group: indicadores de progreso (inglés)](https://www.nngroup.com/articles/progress-indicators/) · lectura
- [Nielsen Norman Group: diseño de estados vacíos (inglés)](https://www.nngroup.com/articles/empty-state-interface-design/) · lectura
- [W3C: criterio 2.4.7, foco visible (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) · referencia
