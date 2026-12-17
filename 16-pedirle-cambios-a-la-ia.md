---
titulo: "Cómo pedirle cambios a la IA: de vago a preciso"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cómo pedirle cambios a la IA: de vago a preciso

*Andrea Salas ya sabe nombrar las partes de la web de Alimentos Ejemplo y del tablero de Tomás Quintero. Este último capítulo junta todo en un método: la fórmula del pedido preciso, cómo dar referencias y capturas, por qué se pide un cambio a la vez, cómo revisar el resultado en tres minutos y qué hacer cuando la IA se equivoca. Al final, Andrea resuelve sus tres pedidos vagos con una inteligencia artificial (IA) y escribe el pedido completo para la página y el tablero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html.

Hace quince capítulos, **Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, escribió tres pedidos: «que se vea más moderno», «pon eso de arriba más grande» y «que el botón resalte más». Las tres veces la inteligencia artificial (*artificial intelligence*, IA) hizo algo, y las tres veces no era lo que Andrea tenía en la cabeza. Ahora ya conoce el [encabezado y el hero](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) (*header* y *hero*), los botones, las **tarjetas** (*cards*), los estados, el espaciado y las reglas de una buena interfaz. Este capítulo convierte ese vocabulario en un método para pedir, tanto para la web como para el **tablero** (*dashboard*) de ventas de Tomás Quintero. Al final volverás a esos tres pedidos y los resolverás uno por uno.

## El encargo al maestro de obras: dónde, qué, cómo y con qué cuidado

Imagina que contratas a un maestro de obras para arreglar tu casa. Si le dices «mejora la cocina», no sabes qué recibirás: puede cambiar la mesada, pintar las paredes o tirar un muro. Si le dices «cambia la mesada de la cocina por una de granito gris, de 2 metros, sin tocar los gabinetes ni la pared», recibes lo que querías. El maestro de obras no es torpe: es que cada decisión que tú no tomas, la toma él con su gusto.

> **Imagínalo así.** La IA es un maestro de obras muy rápido y muy obediente que no conoce tu casa. Ejecuta con exactitud lo que le dices y rellena con su criterio lo que no le dices. Un pedido vago no sale «mal»: sale con el criterio de otra persona. Un pedido preciso le quita decisiones: dónde, qué, cuánto y qué no se toca.

Un **pedido** (*prompt*), en este curso, es el texto que le escribes a una IA para que cambie algo. Todo lo que aprendiste sirve para esto: el vocabulario del [capítulo 1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) es el que la IA conoce, porque aprendió leyendo millones de páginas y herramientas de diseño que usan esos nombres.

## La fórmula del pedido: componente, estado, lugar, cambio, cuánto y qué no tocar

Un pedido preciso responde seis preguntas. Las cinco primeras dicen **qué hacer** y la última dice **qué no hacer**:

1. **Componente** (*component*): ¿qué pieza? «El titular del hero», no «eso de arriba».
2. **Estado** (*state*): ¿en cuál? En reposo, con el puntero encima, con foco, deshabilitado, cargando, vacío o con error (el [capítulo 8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) los explica). Si no dices nada, se entiende que es el reposo.
3. **Lugar**: ¿en qué parte de la página? «En la sección hero, arriba a la izquierda».
4. **Cambio**: ¿qué se modifica? El tamaño de la letra, el color de fondo, las esquinas, el relleno (*padding*, el espacio por dentro).
5. **Cuánto**: ¿cuánto? Con cifra: «de 40 a 48 **píxeles** (*pixels*, px)». Una cifra se puede comprobar; «más grande» no.
6. **Qué no tocar**: ¿qué debe quedar exactamente igual? Es la parte que casi nadie escribe y la que más pedidos salva.

*Diagrama: **La fórmula del pedido preciso.** Seis cajas encadenadas: componente, estado, lugar, cambio, cuánto y qué no tocar. Debajo de cada una, su pregunta y la respuesta del ejemplo («el titular del hero», «en reposo», «sección hero, arriba a la izquierda», «aumentar el tamaño de la letra», «de 40 a 48 px», «el subtítulo, los botones y los colores»). Abajo, el pedido vago de Andrea con las respuestas que le faltan y el pedido preciso completo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-1))

La diferencia se ve en la misma tabla que usa todo el curso. El **botón principal** (*primary button*) es el de la acción más importante de una zona: en el hero, «Ver productos».

| Pedido vago | Pedido preciso |
|---|---|
| «Pon eso de arriba más grande» | «Aumenta el tamaño de la letra del titular del hero de 40 a 48 px y deja el subtítulo igual» |
| «Que el botón resalte más» | «Cambia el color de fondo del botón principal "Ver productos" al color de acento (mostaza) con letras oscuras y no toques los demás botones» |
| «Que se vea más moderno» (primer cambio) | «Redondea las esquinas de las tarjetas de productos destacados de 13 a 16 px; no toques textos ni colores» |
| «Que se vea más moderno» (segundo cambio) | «Agrega una sombra suave a las tarjetas de productos destacados; no toques textos ni colores» |
| «Que se vea más moderno» (tercer cambio) | «Aumenta el relleno vertical de la sección hero de 48 a 64 px; no toques textos ni colores» |

El vocabulario de cada casilla ya lo aprendiste en los capítulos anteriores; lo nuevo es la **receta**. Pruébala en el redactor.

> **Laboratorio interactivo: Redactor de pedidos**
>
> Carga uno de los tres pedidos vagos de Andrea y mira cómo se convierte en un pedido preciso: componente, estado, lugar, cambio, cuánto y qué no tocar. Cambia cualquier selector y la frase se reescribe sola. Pulsa «Aplicar a la maqueta» para ver el cambio y pide uno por uno los tres cambios de «moderno». Deja vacío «Qué no tocar» y mira la advertencia.
>
> El redactor no usa inteligencia artificial: arma el pedido con plantillas y cambia la maqueta con reglas fijas. Sirve para ver cómo se ve una frase completa. Los cambios con «puntero encima» solo se notan al pasar el puntero sobre el botón «Ver productos».
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-1

Los tres pedidos de Andrea, resueltos con la fórmula, se ven así:

*Diagrama: **Los tres pedidos vagos de Andrea y su versión precisa.** Cuatro columnas por fila: el pedido vago, lo que la IA pudo entender (varias lecturas posibles), el pedido preciso y lo que cambia en la página. «Moderno» se descompone en tres cambios medibles; «eso de arriba» se vuelve el titular del hero con una cifra; «el botón» se vuelve el botón principal «Ver productos» con color y texto definidos.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-2))

Fíjate en que el primero no se resuelve con **un** pedido: «moderno» no es un cambio, es una impresión. Para obtenerla hay que decidir qué la produce (las esquinas, la sombra, el espacio) y pedir cada cosa. El segundo laboratorio muestra lado a lado qué hace la IA con cada versión.

> **Laboratorio interactivo: Antes y después**
>
> Elige uno de los tres pedidos de Andrea. A la izquierda verás lo que podría salir del pedido vago, y puedes pulsar «Pedir de nuevo» para ver otras dos interpretaciones; a la derecha, lo que sale del pedido preciso, que siempre es lo mismo. La lectura de abajo dice qué cambió además de lo que Andrea quería.
>
> Los resultados son ejemplos preparados de antemano, no de una IA real: una IA real puede dar otras interpretaciones del pedido vago, y justamente ese es el problema. Se muestra la parte de arriba de la página, en pequeño.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-2

### Práctica (en el navegador): Pide lo mismo de dos formas a la IA que ya uses

Esta práctica usa el asistente de IA que ya tengas (el de tu empresa si está permitido, o uno público y gratuito). Usa **solo** la maqueta de este curso: no pegues datos, nombres ni cifras reales de tu empresa.

1. Describe la web de Alimentos Ejemplo en tres líneas (encabezado con logo y navegación, hero con titular y dos botones, cuatro tarjetas de productos) y pídele a la IA que genere esa página.
2. Con la página generada, haz el primer pedido: «Que el botón resalte más».
3. En una conversación nueva con la misma página, haz el pedido preciso: «Cambia el color de fondo del botón principal "Ver productos" al color de acento (mostaza) con texto oscuro y no toques los demás botones».
4. Compara las dos respuestas: ¿cuál cambió solo lo que pediste y cuál tocó más botones?

**Qué observar:** cuántos botones cambiaron en cada caso, si el texto se lee sobre el nuevo fondo y si algo más cambió sin que lo pidieras. Si la IA te devolvió dos versiones distintas para el mismo pedido vago, anótalo: es la variación que la fórmula quita. Más adelante, en la sección «Revisar el resultado», tendrás una lista para comprobarlo con método.

> **En la práctica.** Muchos equipos de diseño tienen hace años la misma costumbre con las personas, no con las IA: un **encargo de diseño** (*design brief*) dice qué se quiere, para quién, en qué lugar y qué no se puede cambiar. La fórmula del pedido es un encargo de diseño de una frase. Si tu empresa ya tiene uno para la web, úsalo como punto de partida: la IA agradece lo mismo que un diseñador.

## Dar referencias: una captura, un sitio parecido o un componente del sistema de diseño

A veces no hay palabra, pero sí hay ejemplo. Una **referencia** (*reference*) es algo que ya existe y que se señala en vez de describirse. Tres tipos sirven:

- **Una captura de pantalla** (*screenshot*) de tu propia página, para señalar la pieza («este botón»).
- **Un sitio parecido**: «con las tarjetas de productos como las de esta tienda: imagen arriba, nombre, precio y botón». Una referencia dice cómo se ve; **tú** sigues diciendo qué hacer, porque copiar un sitio entero no es el encargo.
- **Un componente del sistema de diseño**: es la mejor referencia porque ya tiene nombre y variantes. «Usa el botón principal del sistema de diseño de la empresa» es más preciso que «un botón bonito». Si no hay sistema propio, los catálogos públicos de [GOV.UK](https://design-system.service.gov.uk/components/) y de [Material Design 3](https://m3.material.io/components) muestran cómo se llama cada pieza y cómo se ve en cada estado. El [capítulo 12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica qué es un sistema de diseño.

Hay una referencia que siempre está a mano: el **nombre real** de la pieza. Las herramientas del navegador te dicen cómo se llama cada elemento de cualquier página, y te dejan ver cómo cambia al poner el puntero encima o al recibir el foco, sin tocar nada.

*Diagrama: **El panel de inspeccionar elementos.** A la izquierda, la página de Alimentos Ejemplo con el botón «Ver productos» marcado. A la derecha, el panel con el árbol de elementos: la fila del botón principal está resaltada y dice qué es, su class y su texto. Debajo, el control para forzar el estado «puntero encima» o «foco». Tres pasos numerados: elegir el elemento, leer su nombre y forzar el estado.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-3))

### Práctica (en el navegador): Mira los estados de un botón sin editar nada

Vas a mirar, en una página pública, cómo cambia un botón entre sus estados y a escribir cómo se lo pedirías a la IA. No escribes ni envías nada en ningún formulario.

1. Abre la página del [botón del sistema de diseño de GOV.UK](https://design-system.service.gov.uk/components/button/) en tu navegador de escritorio.
2. Abre las herramientas del navegador: F12 en Windows y Linux, Cmd + Opción + I en macOS. Pulsa el icono de la flecha en la esquina del panel (o clic derecho sobre un botón verde y «Inspeccionar») y haz clic en un botón de la página.
3. En el panel de estilos, busca el botón de estados del elemento (en Chrome se llama «:hov», de *hover*, puntero encima). Marca primero «puntero encima» y mira cómo cambia el botón; desmárcalo y marca «foco».
4. Anota con palabras qué cambia en cada estado: el color de fondo, un contorno, un subrayado.
5. Escribe el pedido que le harías a la IA para que **un botón tuyo** tenga esos mismos estados, usando la fórmula (componente, estado, lugar, cambio, cuánto y qué no tocar).

**Qué observar:** el estado de puntero encima cambia el color; el estado de foco suma un contorno bien visible, que es lo que usa quien navega con teclado. Ninguno de los dos se ve si no lo fuerzas, y por eso un pedido que dice «el botón» sin decir «en foco» deja ese estado a criterio de la IA. Compáralo con lo que aprendiste en el [capítulo 8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html).

## Un cambio a la vez: por qué los pedidos largos se ejecutan a medias y cómo partirlos

Imagina pedirle a alguien, de un tirón, siete mandados distintos en siete tiendas. Es probable que vuelva con cinco, y que uno esté mal. Con la IA pasa lo mismo, y es peor porque **no avisa** qué dejó sin hacer. En un pedido largo se pierden cambios (nadie nota que falta uno), se mezclan (el color que pediste para un botón se aplica a todos) y se rompen otras cosas que no se nombraron. Por eso la regla es **un cambio por pedido**, en este orden: pedir, mirar, aprobar y recién entonces pedir el siguiente.

*Diagrama: **Un pedido de siete cambios frente a siete pedidos de un cambio.** A la izquierda, un solo pedido con siete cambios produce un resultado típico: dos bien hechos, dos a medias (el botón principal y la letra), dos omitidos (el logo y las opiniones) y uno roto (el campo de correo, que hace desaparecer la casilla). A la derecha, siete pedidos cortos se revisan uno a uno y todos quedan bien. El resultado del pedido largo es un ejemplo: una IA real a veces lo hace todo bien, pero entonces no hay forma de saberlo sin revisar los siete.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-4))

La fórmula ayuda a partir un pedido largo: cada «cambio» del pedido se vuelve una línea de la fórmula. Y si un cambio necesita más de uno (como «moderno»), cada parte es su propio pedido. Esto no quiere decir que debas hacer siete viajes siempre: para cambios pequeños e independientes entre sí, dos o tres juntos suelen funcionar. Lo importante es que cada cambio que pides lo puedas comprobar después.

> **Laboratorio interactivo: Un cambio a la vez**
>
> Compara las dos formas de pedir los mismos siete cambios sobre la página de Alimentos Ejemplo. Con «Un pedido de siete cambios» envías todo junto y miras qué salió, qué quedó a medias, qué se omitió y qué se rompió. Con «Siete pedidos» envías uno por uno y compruebas la maqueta antes del siguiente.
>
> El resultado del pedido largo es un ejemplo típico y preparado de antemano: una IA real a veces lo hace todo bien. Lo que no cambia es que, mientras más cosas pides juntas, más difícil es ver cuál salió mal.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-3

## Usar capturas de pantalla: marcar lo que se ve mal y pedir que se lea la imagen

Una captura vale más que tres párrafos cuando algo «se ve raro». Para tomarla: en Windows, **Windows + Mayúscula + S** (herramienta Recortes, [guía de Microsoft](https://support.microsoft.com/en-us/windows/use-snipping-tool-to-capture-screenshots-00246869-1843-655f-f220-97299b865f6b)); en macOS, **Cmd + Mayúscula + 4** ([guía de Apple](https://support.apple.com/es-lamr/guide/mac-help/mh26782/mac)). Pega la imagen en la conversación con la IA. Tres hábitos hacen que funcione:

- **Marca lo que importa.** Un círculo rojo alrededor de la pieza y una flecha. Una captura de toda la pantalla sin marca deja que la IA elija qué mirar.
- **Dile qué mirar con el vocabulario del curso.** «En la captura, el **botón de icono** (*icon button*) del carrito, arriba a la derecha del encabezado, se ve pegado a su **insignia** (*badge*) "2". Aumenta la separación entre ellos de 4 a 8 px. No toques nada más.»
- **Acompaña la imagen con texto.** La IA puede leer mal una captura pequeña o con letra chica. El texto fija lo que ve; la imagen solo ayuda a ubicarlo.

Una captura también sirve **después**: la del resultado que no te gustó, junto con la de cómo lo esperabas, es un pedido de corrección casi completo. Cuida lo que incluyes: una captura del tablero real de tu empresa lleva cifras reales, y esas no se comparten con una IA externa.

## Revisar el resultado en el celular, en los estados y con el teclado: la lista de comprobación de tres minutos

Cuando la IA devuelve algo, lo primero que se ve es que **se ve bien** en tu pantalla grande. El defecto suele estar en lo que no se ve a primera vista. Cuatro pruebas, de tres minutos en total, cubren la mayoría:

1. **Celular** (1 minuto). Abre las herramientas del navegador y activa la vista de celular (390 px). Busca desplazamiento horizontal, zonas que se desplazan dentro de la página y botones demasiado juntos ([capítulo 10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)).
2. **Estados** (1 minuto). Pasa el puntero, llega con Tab y mira cada botón y campo: ¿cambian? ¿existe el estado de error, el de carga, el vacío? ([capítulo 8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html)).
3. **Contraste** (30 segundos). Texto normal, 4,5 a 1; texto grande, 3 a 1. Lo mides con el [verificador de WebAIM](https://webaim.org/resources/contrastchecker/) ([capítulo 13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html)).
4. **Teclado** (30 segundos). Recorre la página con Tab y Enter: se llega a todo y siempre se ve dónde está el foco.

*Diagrama: **La lista de comprobación de tres minutos.** Cuatro tarjetas con sus tiempos: celular, estados, contraste y teclado, cada una con dos o tres cosas que mirar. Debajo, qué hacer si una falla: pedir la corrección con la fórmula del pedido y repetir la lista completa, porque una corrección puede romper otra cosa.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-5))

Cuando una prueba falla, no se rechaza todo: se escribe un pedido de corrección con la misma fórmula («haz que el botón de icono del carrito se alcance con Tab y tenga un contorno de foco visible; no toques su posición») y se **vuelve a pasar la lista completa**. Es el hábito que separa a quien usa bien la IA de quien aprueba lo que se ve bonito. Las ocho [reglas de la casa](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) del capítulo 14, con la frase sobre las pautas de accesibilidad (**WCAG**, *Web Content Accessibility Guidelines*) del capítulo 13, sirven de criterio de aprobación.

> **Laboratorio interactivo: Lista de revisión**
>
> Elige una de las cuatro versiones que entregó la IA y haz las pruebas de la lista (celular, estados, contraste y teclado). Cada prueba muestra su evidencia. Cuando decidas, aprueba o pide correcciones: el laboratorio te dice qué defectos había, cuáles no probaste y cómo escribir el pedido de corrección.
>
> Cada versión esconde cero, uno o dos defectos distintos. Haz las pruebas que quieras (cada una te muestra la evidencia) y decide. El laboratorio te dice después cuáles defectos había y cuáles no probaste.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-4

## Qué hacen las herramientas de hoy: IA que genera páginas, edita con un clic y propone variantes

En diciembre de 2026 hay varios tipos de herramientas, y el vocabulario de este curso sirve en todas. Los nombres que siguen son ejemplos públicos del mercado, no recomendaciones, y cambian rápido.

- **Generar una página desde una descripción.** Herramientas como [v0](https://v0.dev) (de Vercel) y [Lovable](https://docs.lovable.dev) producen una interfaz a partir de texto. Entre más precisa la descripción (qué secciones, qué componentes, qué estados), menos hay que corregir.
- **Editar con un clic.** Algunas permiten seleccionar una pieza de la página y pedir el cambio sobre ella, lo que resuelve el «dónde» por ti. Aun así, el «cuánto» y el «qué no tocar» siguen siendo tuyos.
- **Proponer variantes.** Piden dos o tres versiones de un mismo pedido para elegir. Es útil para «moderno», pero cada variante es una interpretación: sigues necesitando decidir qué cambios aceptas, uno por uno.
- **Asistentes de uso general, como [Claude](https://www.anthropic.com/claude).** Crean y modifican páginas y componentes dentro de la conversación y aceptan capturas de pantalla. Pedir tableros e interfaces interactivas en Claude es el tema de [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/temario.html), un curso en preparación que usa la nomenclatura de este.

Para pedidos de página y de tablero en general, y sobre cómo conversar con una IA, el curso [«IA generativa»](https://aaramirez.github.io/ia-generativa/) completa lo que aquí se limita a las interfaces. Si algún día quieres ver cómo se escribe de verdad una página, está [«Páginas web»](https://aaramirez.github.io/paginas-web/); este curso nunca entra en el código.

## Cuando la IA se equivoca: deshacer, versionar y pedir de nuevo con más contexto

Se va a equivocar, y no es un fracaso: es el procedimiento normal. Tres reflejos:

- **Deshacer primero.** La mayoría de las herramientas tienen un botón de deshacer o un historial de versiones. Volver a la última versión buena cuesta un clic; arreglar sobre un desastre cuesta mucho más.
- **Guardar la versión buena antes del siguiente pedido.** Una **versión** (*version*) es una copia que puedes recuperar. Antes de pedir algo grande, guarda o nombra la versión actual («2026-12-16, antes de las tarjetas»). Así «romper algo» deja de dar miedo.
- **Pedir de nuevo con más contexto, no con más insistencia.** «Hazlo mejor» no añade información. Lo que sí sirve es decir qué salió mal y qué esperabas:

> «En el último resultado, el botón "Agregar al carrito" de las tarjetas también quedó en mostaza. Yo pedí solo el botón principal "Ver productos" del hero. Vuelve a dejar los botones de las tarjetas como estaban (verde con borde) y conserva lo demás.»

Ese pedido repite la fórmula: componente, lugar, qué cambia y qué no. Si tras dos intentos sigue mal, parte el cambio en otros más pequeños o vuelve a la versión guardada y cambia el enfoque.

*Diagrama: **El flujo cuando la IA se equivoca.** Tres participantes: Andrea, la IA y el historial de versiones. Se lee de arriba abajo, siguiendo las flechas numeradas ①②③. Primero Andrea pide un cambio y la IA devuelve algo equivocado (① y ②); Andrea deshace y el historial vuelve a la última versión buena (③ y ④); guarda esa versión con un nombre (⑤); y pide de nuevo diciendo qué salió mal, qué esperaba y qué no tocar (⑥ y ⑦). A la derecha, las cuatro fases del flujo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-6))

### Pruébate

- **¿Cuáles son las seis partes de un pedido preciso?**
  Respuesta: Componente, estado, lugar, cambio, cuánto y qué no tocar. Las cinco primeras dicen qué hacer; la última, qué dejar igual.
- **Andrea pide «que se vea más moderno». ¿Por qué no se resuelve con un solo pedido?**
  Respuesta: Porque «moderno» no es un cambio sino una impresión. Hay que decidir qué la produce (esquinas, sombra, espacio) y pedir cada cosa por separado, con su cifra.
- **¿Por qué un pedido con siete cambios sale peor que siete pedidos de uno?**
  Respuesta: Porque la IA puede omitir cambios sin avisar, aplicar uno a más piezas de las pedidas o romper algo que no se nombró; con siete juntos es difícil saber cuál falló.
- **Al revisar un resultado ves que el botón mostaza tiene texto blanco. ¿Qué prueba de la lista lo detecta y qué medida cumple?**
  Respuesta: La de contraste. El texto blanco sobre mostaza da 2,2 a 1 y el mínimo para texto normal es 4,5 a 1.
- **¿Qué haces cuando la IA devuelve algo peor que antes?**
  Respuesta: Deshaces a la última versión buena y pides de nuevo diciendo qué salió mal, qué esperabas y qué no tocar, en lugar de insistir con «hazlo mejor».

## Proyecto final: el pedido completo de Andrea para la página y el tablero de Alimentos Ejemplo

**Andrea** ya tiene todo para su proyecto: dejar la página de inicio y el tablero de ventas de **Tomás Quintero** como los imagina, sin un solo «eso». Primero pega al inicio de la conversación las ocho **reglas de la casa** que escribió en el [capítulo 14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html): jerarquía clara, lo importante primero, un solo desplazamiento, espacio suficiente, botones con verbo, un término por concepto, convenciones conocidas y «cambia solo lo pedido», más la frase «Cumple el nivel AA de WCAG 2.2» del [capítulo 13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html). Después hace los pedidos de uno en uno, y tras cada uno pasa la lista de tres minutos.

**La página de inicio** (cinco pedidos, que resuelven sus tres pedidos vagos):

1. «Aumenta el tamaño de la letra del titular del hero de 40 a 48 px. No toques el subtítulo ni los botones.» (Resuelve «pon eso de arriba más grande».)
2. «Cambia el color de fondo del botón principal "Ver productos" del hero al color de acento (mostaza), con letras oscuras. No toques el botón secundario "Conoce nuestras recetas" ni los botones de las tarjetas.» (Resuelve «que el botón resalte más».)
3. «Redondea las esquinas de las tarjetas de productos destacados de 13 a 16 px. No toques los textos, los precios ni los colores.»
4. «Agrega una sombra suave a las tarjetas de productos destacados. No toques los textos, los precios ni los colores.»
5. «Aumenta el relleno vertical de la sección hero, arriba y abajo, de 48 a 64 px. No toques los otros apartados.» (Con el 3 y el 4, resuelve «que se vea más moderno».)

**El tablero de ventas** (tres pedidos más):

6. «En la primera fila del tablero, aumenta el tamaño del valor de las cuatro **tarjetas de indicador** (*KPI cards*: "Ventas del mes US$8,3 millones", "Pedidos 83.300", "Clientes activos 200.000" y "Margen bruto 40 %") de 26 a 32 px. No toques los rótulos ni los colores.»
7. «En la barra lateral, aumenta el tamaño del texto de las secciones de 14 a 16 px. No toques los nombres (Resumen, Ventas, Productos y Clientes) ni los colores.»
8. «En la tabla de los productos más vendidos, aumenta el relleno vertical de las filas de 5 a 8 px, sin agregar desplazamiento propio. No toques las columnas ni los datos.»

Ocho pedidos, ocho comprobaciones, ocho versiones guardadas. Si Andrea quiere agregar «un tablero más claro», eso ya es un patrón: lo nombra como en el [capítulo 15](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html), y desde ahí vuelve a empezar con la fórmula.

Recapitula lo que recorriste con los capítulos del curso:

- [1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) por qué los nombres; [2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) estructura de la página.
- [3](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html) a [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html): botones y enlaces, contenido, capas y avisos, navegar y filtrar, formularios y estados.
- [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) a [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html): disposición, página adaptable, tipografía y color, sistemas de diseño.
- [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) a [15](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html): accesibilidad, buenas prácticas y patrones de página.

La idea clave: **Un buen pedido a la IA dice qué componente, en qué estado, dónde, qué cambia, cuánto y qué se queda igual, se pide de a un cambio y se revisa en el celular, en los estados, en el contraste y con el teclado.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **control de versiones** (*version control*) y por qué los equipos de software guardan cada cambio con un nombre?
   Pista: busca «qué es el control de versiones Git para no programadores».
2. ¿Qué es la **ventana de contexto** (*context window*) de una IA y qué pasa cuando una conversación es muy larga?
   Pista: busca «context window LLM explicación».
3. ¿Qué son las **instrucciones personalizadas** o las instrucciones de proyecto de un asistente de IA y cómo servirían para guardar «las reglas de la casa»?
   Pista: busca «custom instructions asistente IA».
4. ¿Qué es una **guía de estilo de marca** (*brand guidelines*, también llamada sistema de marca) y qué decisiones de diseño suele fijar?
   Pista: busca «brand guidelines ejemplo».
5. ¿Qué diferencia hay entre un **modelo multimodal** y uno que solo entiende texto, y por qué importa al pegar una captura?
   Pista: busca «modelo multimodal imágenes y texto».

### Para saber más

- [Chrome DevTools: referencia de CSS y estados del elemento (inglés)](https://developer.chrome.com/docs/devtools/css/reference) · referencia
- [GOV.UK Design System: botón](https://design-system.service.gov.uk/components/button/) · referencia
- [Nielsen Norman Group: 10 heurísticas de usabilidad (inglés)](https://www.nngroup.com/articles/ten-usability-heuristics/) · lectura
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
