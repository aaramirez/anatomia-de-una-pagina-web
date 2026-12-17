---
titulo: "Capas y avisos: ventanas modales, paneles, descripciones y avisos emergentes"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Capas y avisos: ventanas modales, paneles, descripciones y avisos emergentes

*Cuando Andrea Salas le pide a la inteligencia artificial (IA) «avísale al cliente que agregó algo al carrito», la IA tiene seis maneras de hacerlo y elige una al azar: una ventana que tapa toda la página, un cartelito que se va solo, una franja que no se quita. Este capítulo nombra lo que aparece encima de la página, enseña a medir cuánto molesta cada pieza y a pedir la que corresponde al hecho.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, probó la tienda con la primera versión que le entregó la inteligencia artificial (IA, *artificial intelligence*). Pidió algo simple: «avísale al cliente que agregó la avena al carrito». Cada vez que pulsaba «Agregar al carrito», toda la página se oscurecía y aparecía una ventana en el centro con un botón «Aceptar». Para comprar cuatro cajas había que cerrar cuatro ventanas. Andrea no sabía cómo llamar a lo que quería: algo que dijera «listo» y se fuera solo. Este capítulo es el vocabulario de todo lo que aparece **encima** de la página, y de la pregunta que decide cuál usar: **¿cuánto debe molestar este aviso?**

Repasa antes, si hace falta, cómo se nombran los [botones y los enlaces](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html) y las [piezas que muestran contenido](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html): casi todas las piezas de este capítulo los llevan adentro.

## El mesero y el cartel: lo que interrumpe y lo que avisa sin interrumpir

En un restaurante hay dos maneras de darte una noticia. El **mesero** se acerca a la mesa, te interrumpe la conversación y espera tu respuesta: «el plato que pidió se acabó, ¿qué prefiere?». El **cartel** de la pared dice «hoy no hay postre» y tú lo lees o no, sin que nadie te detenga. Las dos maneras son correctas. Lo que no es correcto es mandar al mesero a decirte que el baño está a la izquierda, ni dejar solo un cartel para avisar que la cocina se incendia.

> **Imagínalo así.** Una página tiene los mismos dos modos. La **ventana modal** es el mesero: se planta delante, frena todo y exige una respuesta. El **aviso emergente** y la **descripción emergente** son el cartel: están ahí, se leen si se quiere y no frenan nada. Entre los dos hay un punto medio, el **banner de alerta**, que es un cartel que no se descuelga hasta que se arregla el problema. Elegir bien es decidir cuánto de la atención de la persona merece el mensaje.

Todas estas piezas tienen algo en común: aparecen **encima** de lo que ya había. La página sigue debajo, a veces oscurecida, a veces intacta. Por eso se llaman **capas superpuestas** (*overlays*). Ojo: no son las «capas» del [capítulo 1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) (estructura, componentes, estados…), que son maneras de mirar una página; aquí la capa superpuesta es algo que se pone **sobre** la página. La capa superpuesta es el lugar; el **aviso** es lo que dice. En este capítulo van juntos porque casi siempre se piden juntos: «un aviso que…», «una ventana que…».

*Diagrama: **La escalera de la molestia.** Siete piezas de la más discreta (arriba) a la más insistente (abajo). Cada peldaño dice cómo se llama en español y en inglés, si el usuario lo pidió o llegó solo, y qué hace con la página: la descripción emergente solo aparece si la pides; el aviso emergente llega solo y se va solo; el banner de alerta se queda; la ventana modal bloquea todo. A la derecha, una barra de «molestia» crece del uno al cinco. Regla de lectura: cuanto más abajo, más caro es en atención y más grave debe ser el hecho que lo justifica.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-1))

## Ventana modal (*modal*, *dialog*): bloquea el resto hasta que se responde

La **ventana modal** (*modal*, también *dialog*) es una ventana que aparece en el centro de la página, **bloquea** todo lo demás y no se va hasta que la persona responde. Detrás se ve la página cubierta por un **velo oscuro** (*scrim*): es la señal de que lo de atrás no responde. Dentro lleva un título, una frase corta y, casi siempre, dos botones: un **botón principal** (*primary button*) con la acción y un **botón secundario** (*secondary button*) para echarse atrás. Arriba a la derecha suele haber un **botón de icono** (*icon button*) con una equis para cerrar.

En Alimentos Ejemplo se ve cuando el cliente pulsa «Vaciar carrito»: aparece «¿Vaciar el carrito?», con «Sí, vaciar carrito» y «Mantener productos». Detrás queda la página, con su **encabezado** (*header*), la franja de arriba con el logo y la navegación. Es un buen uso: la acción borra algo, no se puede deshacer fácil y conviene que la persona se detenga un segundo. Un modal bien hecho cumple cuatro cosas:

- **Pregunta algo que solo la persona puede decidir**, o muestra algo que necesita ver antes de seguir.
- **Se puede cerrar de tres maneras**: con el botón de cerrar, con la tecla Esc y, salvo decisiones graves, con un clic en el velo.
- **Sus botones llevan verbos**: «Sí, vaciar carrito» y «Mantener productos», no «Sí» y «No»; el **microtexto** (*microcopy*, los textos chicos de botones y avisos) lo trata el capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html).
- **El teclado se queda adentro**: mientras está abierto, la tecla Tab recorre solo sus botones y, al cerrarlo, el foco vuelve al botón que lo abrió (el **foco**, *focus*, es la marca de qué elemento recibe el teclado; el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) lo detalla).

*Diagrama: **Anatomía de una ventana modal.** La página de Alimentos Ejemplo oscurecida al fondo y, en el centro, una ventana «¿Vaciar el carrito?». Líneas con puntos azules salen a sus partes, con su nombre en español y en inglés: velo oscuro (*scrim*), ventana modal (*modal*), título, texto, botón de icono para cerrar (*icon button*), botón principal «Sí, vaciar carrito» (*primary button*) y botón secundario «Mantener productos» (*secondary button*). Una nota recuerda que la página de atrás no responde hasta cerrar la ventana.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Pregúntale al cliente si de verdad quiere vaciar el carrito» | «Al pulsar "Vaciar carrito", abre una ventana modal centrada con el título "¿Vaciar el carrito?", un botón principal "Sí, vaciar carrito" y un botón secundario "Mantener productos"; el velo oscuro no se cierra con un clic fuera y la tecla Esc equivale a "Mantener productos". No cambies el encabezado» |

El error clásico es usar la ventana modal para lo que no necesita una decisión: confirmar que algo se guardó, dar la bienvenida, anunciar una promoción. Una ventana que interrumpe para decir algo que no pide respuesta enseña a las personas a cerrarla sin leerla, y entonces el día que sí importa tampoco la leen. El estudio de Nielsen Norman Group sobre [diálogos modales y no modales](https://www.nngroup.com/articles/modal-nonmodal-dialog/) resume esta regla: interrumpir es caro y solo se justifica cuando lo que sigue depende de la respuesta.

### Práctica (en el navegador): Mira cómo definen una ventana modal los sistemas de diseño

Abre la página de diálogos de Material Design 3 (`https://m3.material.io/components/dialogs`) y recorre sus ejemplos. No hace falta escribir nada ni registrarse.

1. Busca el ejemplo de un diálogo básico y localiza, con los nombres de esta sección, el velo oscuro, el título, el texto y los botones.
2. Cuenta cuántos botones tiene cada diálogo y en qué orden están (la acción que cancela, ¿va a la izquierda o a la derecha de la que confirma?).
3. Lee los textos de los botones: ¿son verbos o respuestas como «Sí» y «No»?

**Qué observar:** Material tiene su propio nombre para cada parte (por ejemplo, llama *scrim* al velo y *dialog* a la ventana), pero la forma es la de la figura: título, texto corto y botones con una acción clara. Si los textos de los botones fueran «Aceptar» y «Cancelar» no sabrías qué se acepta sin leer todo.

## Panel deslizante (*drawer*, *side sheet*): un panel que se desliza desde un lado

El **panel deslizante** (*drawer*, también *side sheet* o *sheet*) es un panel que entra desde un borde de la pantalla, casi siempre el derecho, y se queda mientras la persona lo usa. A diferencia de la ventana modal, **no está pensado para una decisión** sino para **trabajar un rato sin salir de la página**: revisar el carrito, aplicar filtros, ver el detalle de una fila. La página de atrás sigue ahí, a veces con velo y a veces sin él; el panel ocupa una columna y deja ver el resto.

En Alimentos Ejemplo es el carrito. Al pulsar el botón de icono del carrito en el encabezado, el panel se desliza desde la derecha con las cajas elegidas, el total, un botón principal «Ir a pagar» y un **botón fantasma** (*ghost button*, sin fondo de color, solo texto o solo borde) «Seguir comprando». El cliente puede revisar, quitar una caja y seguir comprando sin perder el sitio donde estaba, porque nunca salió de la página. En el celular el panel suele ocupar casi todo el ancho y entonces se parece mucho a una ventana modal: la diferencia está en que entra por un lado y lleva más contenido. El ancho de una pieza se mide en **píxeles** (*pixel*, px), el punto más pequeño de la pantalla; el panel del pedido de abajo mide 360.

*Diagrama: **Tres maneras de abrir el mismo contenido.** Tres miniaturas de la página de Alimentos Ejemplo, una al lado de otra. A la izquierda, la ventana modal: centrada, con velo sobre toda la página. En el centro, el panel deslizante: una columna a la derecha con el carrito y la página visible, con velo suave, a la izquierda. A la derecha, el globo con contenido (*popover*, se explica abajo): un globo pequeño pegado al botón que lo abrió, sin velo. Debajo de cada miniatura, una línea dice qué parte de la página sigue disponible: ninguna, casi ninguna o toda.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea lo que hay en el carrito» | «Al pulsar el botón de icono del carrito, abre un panel deslizante desde la derecha, de 360 px de ancho, con la lista de productos y, al final, un botón principal "Ir a pagar" y un botón fantasma "Seguir comprando"; la página de fondo no se mueve. No cambies el resto de la página» |

## Descripción emergente (*tooltip*) y globo con contenido (*popover*): pasar el puntero contra hacer clic

Son dos piezas parecidas que se confunden. La **descripción emergente** (*tooltip*) es un globito de una frase que aparece al **pasar el puntero** por encima de un elemento (o al enfocarlo con el teclado) y desaparece al retirarlo. Sirve para explicar un icono o una abreviatura: «Caja de 24 unidades de 500 g». No lleva elementos interactivos (botones ni enlaces): es una ayuda corta y en el celular no aparece, así que nada que haya que pulsar puede vivir ahí. Aun así, el globo debe poder alcanzarse con el puntero sin desaparecer y cerrarse con la tecla Esc, como piden las **WCAG** (*Web Content Accessibility Guidelines*, las pautas internacionales de accesibilidad web) en su [criterio 1.4.13](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html).

El **globo con contenido** (*popover*) aparece al **hacer clic** (o tocar) y se queda hasta que la persona hace clic afuera, pulsa Esc o lo cierra. Como se queda, puede llevar más: una tabla pequeña, un enlace, un botón. En la tienda, «Ver costos de envío» abre un globo con tres filas de precios y un enlace a la política de envíos.

La diferencia no es de tamaño sino de **quién lo pide**. El *tooltip* aparece por un gesto casi accidental (pasar por encima); el *popover* aparece por una decisión (un clic). Por eso el primero solo puede llevar ayuda opcional y el segundo puede llevar algo que importa. Y hay una consecuencia que se olvida con frecuencia: **en el celular no existe pasar el puntero**. Si la única forma de saber qué significa un icono es el *tooltip*, en el teléfono nunca se sabrá. Lo importante va visible o detrás de un clic, no escondido detrás de un gesto que el dedo no hace.

| Pedido vago | Pedido preciso |
|---|---|
| «Explica qué es eso de "caja de 24"» | «Agrega una descripción emergente al icono de información junto a "caja de 24 × 500 g" que aparezca al pasar el puntero y al enfocarlo con el teclado, con una sola frase de máximo 80 caracteres y sin botones ni enlaces. En el celular, que se muestre al tocar el icono» |

## Aviso emergente (*toast*): confirmar sin interrumpir

El **aviso emergente** (*toast*, llamado *snackbar* en Material Design) es un mensaje corto que **aparece solo, en una esquina o en el borde de abajo, y se va solo** a los pocos segundos. Es la respuesta correcta al problema de Andrea: «Avena en hojuelas agregada», con una acción chica como «Deshacer», que se apaga sin que nadie lo cierre. No frena nada: la persona sigue comprando.

Un aviso emergente bien hecho respeta tres reglas:

- **Dice algo que ya pasó y no exige nada.** Si la persona **debe** hacer algo, no es un aviso emergente: es un banner o una ventana.
- **Dura lo suficiente para leerse.** Las WCAG piden que el límite de tiempo se pueda ajustar o ampliar ([criterio 2.2.1](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)), y que los mensajes de estado se anuncien a quien usa un **lector de pantalla** (*screen reader*, el programa que lee la página en voz alta) sin quitarle el foco ([criterio 4.1.3](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)). Un aviso que desaparece en un segundo no lo lee nadie, y menos quien lee despacio.
- **No lleva información que no se pueda recuperar.** Un error de pago que aparece tres segundos y se evapora deja a la persona sin saber qué pasó. Lo que hay que poder releer no es un aviso emergente.

| Pedido vago | Pedido preciso |
|---|---|
| «Avisa que se agregó» | «Después de pulsar "Agregar al carrito", muestra un aviso emergente abajo a la izquierda con el texto "Avena en hojuelas agregada" y la acción "Deshacer"; que se cierre solo a los 6 segundos y que se pause mientras el puntero está encima. No cambies el botón ni el encabezado» |

## Banner de alerta (*alert banner*): el mensaje que se queda hasta que se resuelve

El **banner de alerta** (*alert banner*, a veces solo *banner* o *alert*) es una franja que se coloca **dentro de la página**, normalmente arriba del contenido que afecta, y **no se va hasta que el problema se resuelva** o la persona lo cierre a propósito. No tapa nada: empuja el contenido hacia abajo. Se acompaña de un icono y un color según su gravedad: azul de información, verde de éxito, ámbar de aviso, rojo de error (el capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) explica los colores con significado).

No lo confundas con la **barra de anuncio** (*announcement bar*), la franja delgada sobre el encabezado de la tienda («Envío gratis en pedidos desde US$100»): la barra de anuncio promociona y es la misma en todas las páginas; el banner de alerta avisa de algo que le pasa **a esta persona** ahora. En el **proceso de pago** (*checkout*, los pasos para pagar una compra), el banner rojo «No pudimos procesar tu tarjeta» sobre el formulario es el ejemplo clásico: debe quedarse mientras el pago no funcione, porque es la única explicación de por qué la compra no avanza.

*Diagrama: **Cuatro avisos y lo que cada uno hace con el tiempo.** Una línea de tiempo común, de izquierda a derecha, con un evento («la persona pulsa "Agregar al carrito"») en el segundo cero. Cuatro filas: la descripción emergente existe solo mientras el puntero está encima; el aviso emergente aparece, dura unos segundos y se va solo; el banner de alerta aparece y se queda hasta el instante en que se resuelve el problema; la ventana modal aparece y se queda hasta que la persona responde. Cada barra termina con el motivo por el que se va.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Avisa que el pago falló» | «Si el pago falla, muestra un banner de alerta rojo con icono sobre el formulario de pago con el texto "No pudimos procesar tu tarjeta. Revisa los datos o prueba con otra tarjeta"; que no tenga botón de cerrar y que desaparezca cuando el pago funcione. No uses un aviso emergente» |

### Práctica (en el navegador): Mira un banner y un cartel de cookies bien hechos en el sistema de diseño del gobierno del Reino Unido

Abre las páginas del componente de aviso de notificación (`https://design-system.service.gov.uk/components/notification-banner/`) y del de cookies (`https://design-system.service.gov.uk/components/cookie-banner/`). Las *cookies* son pequeños archivos que un sitio guarda en el navegador para recordar a la persona. Son documentación pública, sin registro.

1. En el banner de notificación, localiza el título, el texto y el color de cada variante (información y éxito).
2. En el aviso de cookies, mira cuántas decisiones ofrece y con qué botones (¿hay uno principal y uno secundario?).
3. Lee cuándo dicen que se debe usar cada uno y cuándo no.

**Qué observar:** la documentación separa lo que es un aviso fijo (que se queda dentro de la página) de la petición de consentimiento, y cada una explica cuándo usarla. Fíjate también en que ninguno oculta el contenido de la página: el aviso de cookies ocupa una franja, no la pantalla entera.

## El nivel de molestia: de qué manera avisar según lo grave que es

Todo lo anterior cabe en una sola pregunta: **¿cuánto debe molestar este mensaje?** La respuesta depende de dos cosas, qué tan grave es el hecho y si la persona tiene que hacer algo.

| Si el hecho… | Se usa… | Molesta… |
|---|---|---|
| es una ayuda que la persona pidió con el gesto | descripción emergente o globo con contenido | casi nada |
| ya pasó y no exige nada («guardado») | aviso emergente | poco |
| es una promoción o un anuncio general | barra de anuncio | poco, y es siempre igual |
| es un problema que debe resolver quien lo ve (falló el pago) | banner de alerta | algo, y se queda |
| es un trabajo que se hace sin salir de la página (revisar el carrito) | panel deslizante | a petición |
| exige decidir antes de seguir (vaciar el carrito) | ventana modal | mucho, y por eso es raro |

La regla de arriba abajo es sencilla: **empieza por la pieza que menos molesta y sube solo si el hecho lo pide**. En una página de ventas, la mayoría de los avisos son avisos emergentes y banners; la ventana modal debería aparecer pocas veces por sesión de compra. El laboratorio te deja practicarlo con seis hechos y seis piezas.

> **Laboratorio interactivo: Elige el aviso**
>
> Elige un hecho de la tienda de Alimentos Ejemplo (se guardó el pedido, falló el pago, hay una promoción…) y luego una de las seis piezas. La maqueta muestra cómo se vería el aviso encima de la página y el laboratorio dice si la molestia es proporcional al hecho, y por qué las demás piezas molestan de más o se quedan cortas.
>
> La maqueta es de Alimentos Ejemplo (empresa inventada). Las seis piezas son las del capítulo; cada hecho tiene una pieza que le queda bien.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-lab-1

Y un segundo laboratorio compara lo que **bloquea** cada capa superpuesta: el mismo contenido abierto como ventana modal, como panel deslizante y como globo con contenido, con la prueba de hacer clic en la página de atrás.

> **Laboratorio interactivo: Modal, panel o globo**
>
> Abre el detalle del carrito de tres maneras. En cada una, intenta pulsar «Agregar al carrito» en la página de atrás y mira qué zonas quedan bloqueadas, cómo se cierra la capa superpuesta y qué ocurre con el clic fuera.
>
> Cierra con el botón de la capa superpuesta, con la tecla Esc o con un clic fuera de ella, y mira cuál de las tres lo permite. La maqueta es de Alimentos Ejemplo (empresa inventada).
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-lab-2

## Cookies, suscripciones y ventanas que se abren solas: las malas prácticas más comunes

Las peores capas superpuestas no son las que están mal diseñadas sino las que no debían existir. Las más comunes:

- **El aviso de cookies que tapa la página.** Muchos sitios piden permiso para usar *cookies* y lo hacen con una ventana modal que impide leer nada. Una franja abajo o arriba, con botones del mismo peso para aceptar y para rechazar, cumple igual y no estorba.
- **La suscripción que salta antes de leer.** «¡Suscríbete a nuestro boletín!» a los dos segundos de entrar, antes de que la persona sepa qué vende el sitio. Si la oferta de boletín es importante, vive en una sección de la página (el boletín de Alimentos Ejemplo está justo antes del pie de página), no en una ventana que interrumpe.
- **La ventana que se abre al intentar salir.** Es la peor de la lista: castiga a quien decidió irse. No lleva a nada que la persona no haya podido pedir antes.
- **El botón de cerrar escondido.** Una equis pequeña, gris claro sobre blanco, que cuesta encontrarla. Si cerrar no es fácil, la capa superpuesta es una trampa. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) explica por qué un **área táctil** (*touch target*, la zona que responde al dedo) pequeña es un problema real.
- **Los avisos apilados.** Un aviso emergente que aparece encima de otro, un banner sobre una barra de anuncio y una ventana modal sobre todo: tres piezas pidiendo atención a la vez, y la persona sin saber cuál atender. Una página tiene **una** sola pieza pidiendo atención a la vez.
- **El aviso que cambia de lugar.** Si un día los avisos salen abajo a la derecha y otro día arriba al centro, la gente deja de mirar. Cada tipo de aviso tiene su lugar fijo.

*Diagrama: **Tres piezas a la vez, o una sola.** A la izquierda, así no: la misma página con una ventana de cookies, una ventana de suscripción al boletín y un aviso emergente al mismo tiempo, tres piezas pidiendo atención. A la derecha, así sí: una sola franja de cookies abajo, el boletín como una sección más de la página y un solo aviso a la vez. Regla de lectura: si dos mensajes compiten por la atención, uno sobra o puede esperar.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-5))

> **Un caso real.** Un operador de comercio en línea de la región le pidió a una IA «un aviso al agregar productos» y recibió una ventana modal con un botón «OK». En las pruebas con clientes, la gente la cerraba apenas aparecía, sin leerla, y varios decían que «la tienda se trababa» cada vez que agregaban algo. El equipo cambió la pieza, no el texto: un aviso emergente con la acción «Deshacer». El mismo mensaje, sin interrupción. El pedido que corrigió el resultado no hablaba de colores ni de redacción: nombraba la pieza.

> **En la práctica.** Los sistemas de diseño públicos tienen una página por cada una de estas piezas, con cuándo usarla y cuándo no. Material Design 3 documenta los [diálogos](https://m3.material.io/components/dialogs) y los [avisos emergentes](https://m3.material.io/components/snackbar); el sistema de diseño del gobierno del Reino Unido, el [banner de notificación](https://design-system.service.gov.uk/components/notification-banner/). Si le pides a una IA «un diálogo según Material Design 3» o «un banner de notificación como el de GOV.UK», le das un modelo completo con sus estados, y no una invención suya. El capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica cómo se aprovechan estos sistemas al pedir.

Andrea ya sabe qué escribir: «un aviso emergente con la acción "Deshacer" cuando se agregue algo, y un banner de alerta cuando falle el pago». Dos piezas, cada una en su lugar. El resto del carrito se resuelve con un panel deslizante. Lo que le queda por aprender es cómo se encuentra lo que se busca en una tienda de cientos de productos, que es el tema del capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html).

La idea clave: **El aviso debe molestar en proporción a lo grave del hecho: un aviso emergente confirma, una ventana modal exige una decisión y un banner de alerta no se va hasta que se resuelve.**

### Pruébate

- **Un cliente pulsa «Agregar al carrito» y la IA entrega una ventana modal con «Aceptar». ¿Qué pieza habría sido mejor y por qué?**
  Respuesta: Un aviso emergente (*toast*): el hecho ya pasó y no exige una decisión; la ventana modal interrumpe para decir algo que no pide respuesta.
- **¿En qué se diferencian una descripción emergente (*tooltip*) y un globo con contenido (*popover*)?**
  Respuesta: La descripción aparece al pasar el puntero o enfocar y desaparece al retirarlo, así que solo lleva una frase sin botones; el globo aparece con un clic o un toque y se queda, así que puede llevar tablas, enlaces y botones.
- **¿Por qué no se debe esconder una explicación importante solo en una descripción emergente?**
  Respuesta: Porque en el celular no existe pasar el puntero y porque quien usa un lector de pantalla o solo el teclado puede no activarla; lo importante va visible o tras un clic.
- **¿En qué se diferencian la barra de anuncio y el banner de alerta?**
  Respuesta: La barra de anuncio es una franja fija sobre el encabezado, igual para todos, que promociona («Envío gratis desde US$100»); el banner de alerta avisa de algo que le pasa a esta persona ahora y se queda dentro de la página hasta que se resuelve.
- **Escribe un pedido preciso para que la IA avise que falló el pago.**
  Respuesta: Debe nombrar la pieza (banner de alerta), dónde va (sobre el formulario de pago), el texto, que no se cierre hasta resolverse y qué no usar o tocar (por ejemplo, no un aviso emergente).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **región en vivo** (*ARIA live region*) y cómo hace que un lector de pantalla anuncie un aviso emergente sin quitarle el foco a la persona?
   Pista: busca «ARIA live region».
2. ¿Qué diferencia hay entre las cookies **necesarias**, las de **analítica** y las de **publicidad**, y cuáles suelen requerir el permiso de la persona?
   Pista: busca «tipos de cookies necesarias analíticas publicidad».
3. ¿Qué es un **patrón oscuro** (*dark pattern*) y por qué una ventana que se abre al salir o un botón de cerrar escondido caben en esa definición?
   Pista: busca «dark patterns UX ejemplos».
4. ¿Qué significa que un diálogo sea **modal** o **no modal** en la especificación de HTML?
   Pista: busca «dialog modal non-modal MDN».

### Para saber más

- [Nielsen Norman Group: modal y no modal (inglés)](https://www.nngroup.com/articles/modal-nonmodal-dialog/) · lectura
- [Material Design 3: diálogos (inglés)](https://m3.material.io/components/dialogs) · referencia
- [GOV.UK Design System: banner de notificación (inglés)](https://design-system.service.gov.uk/components/notification-banner/) · referencia
- [W3C: criterio 4.1.3, mensajes de estado (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) · referencia
