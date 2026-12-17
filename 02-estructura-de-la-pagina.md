---
titulo: "La estructura de la página: de arriba abajo y de lado a lado"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La estructura de la página: de arriba abajo y de lado a lado

*Andrea quiere que el teléfono de la empresa «se vea más» en la web, pero no sabe en qué zona pedirlo: ¿el encabezado, el hero, el pie? Este capítulo recorre las grandes zonas de una página (barra de anuncio, encabezado, barra de navegación, hero, secciones, barra lateral, pie de página y migas de pan), explica el pliegue y enseña a mirar el nombre real de cada parte con las herramientas del navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html.

**Andrea Salas** quiere que el teléfono de **Alimentos Ejemplo** se vea más en la web. Le escribe a una inteligencia artificial (*artificial intelligence*, IA): «Pon el teléfono en la página». La IA lo pone en cuatro lugares distintos, uno por intento, y en ninguno donde ella quería. Faltó decir **en qué zona**. Este capítulo es el plano de la casa: cuáles son las zonas de una página, cómo se llaman y cuántas veces se repiten. Recorreremos la web de Alimentos Ejemplo ([capítulo 1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html)) de arriba abajo.

## El plano de una casa: las zonas fijas que casi toda página repite

Cuando alguien te explica cómo es su casa, no empieza por los cuadros: empieza por el plano. Hay una entrada, una sala, una cocina y un baño, y se dice dónde está cada uno. Las páginas web también tienen un plano, y es casi el mismo de un sitio a otro: arriba la identidad y los caminos, en el medio el mensaje y el contenido, abajo los datos de apoyo.

> **Imagínalo así.** Una casa de dos pisos. La entrada es el encabezado (por ahí pasas y ves dónde estás), la sala es el hero (lo primero que te muestran), las habitaciones son las secciones (cada una tiene su tema) y el sótano es el pie de página (allí está lo que se necesita pero no se exhibe: papeles, llaves, herramientas). Cuando le pides a un arquitecto «agranda una habitación», le dices cuál; con una IA es igual.

Estas son las zonas de la página de inicio de Alimentos Ejemplo, de arriba abajo, con su nombre en inglés:

| Zona | Inglés | Qué hace |
|---|---|---|
| Barra de anuncio | *announcement bar* | un mensaje corto para todos, sobre el encabezado |
| Encabezado | *header* | identifica el sitio y da los caminos principales |
| Hero | *hero* | la primera zona grande: el mensaje y el llamado a la acción |
| Sección | *section* | un bloque con un solo tema (productos, razones, boletín) |
| Contenido principal | *main content* | todo lo que cambia de una página a otra |
| Barra lateral | *sidebar* | una columna al lado: filtros, índice o accesos |
| Pie de página | *footer* | contacto, ayuda y datos legales |

Fíjate en una palabra: **contenido principal**. Es lo que cambia de una página a otra, y el encabezado y el pie son lo que se repite. En las páginas internas del sitio el encabezado y el pie son los mismos y el contenido principal es distinto. Si pides un cambio en «el encabezado», cambia en todas las páginas; si lo pides en «la sección de productos de la página de inicio», cambia en una sola.

*Diagrama: **El plano de la página de inicio.** La página de Alimentos Ejemplo dibujada como cajas apiladas, de arriba abajo, con un nombre a la derecha de cada zona en español y en inglés: barra de anuncio (*announcement bar*), encabezado (*header*), hero (*hero*), sección «Productos destacados» (*section*), sección «Por qué elegirnos», sección de boletín y pie de página (*footer*). Una llave a la izquierda abarca desde el hero hasta el boletín con el rótulo «contenido principal (*main content*)». Las zonas que se repiten en todas las páginas (anuncio, encabezado, pie) llevan una marca de repetición.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-diagrama-1))

## Encabezado y barra de navegación: el logo, los enlaces y la acción principal

El **encabezado** (*header*) es la franja de arriba. Casi siempre tiene tres cosas: el **logo** a la izquierda, la **barra de navegación** (*navigation bar*, *navbar*) en el centro y, a la derecha, las acciones del usuario: el buscador, el carrito y el botón «Ingresar». La barra de navegación es la lista de **enlaces** principales del sitio: en Alimentos Ejemplo, Productos, Recetas, Nosotros y Contacto.

El orden no es casual. Los estudios de seguimiento de la mirada de Nielsen Norman Group, con 232 personas, encontraron en 2006 que la gente lee muchas páginas con una forma de **F**: primero una barra horizontal en la parte de arriba, luego otra más corta un poco más abajo y después recorre el lado izquierdo hacia abajo. Ojo con la salvedad que el propio estudio hace: la F aparece sobre todo cuando el contenido está mal estructurado, sin títulos ni párrafos que guíen la mirada; no es una ley de la lectura. Aun así, de ahí sale la buena práctica que verás repetida en todo el curso: **lo que se lee primero va arriba a la izquierda**. Por eso el logo está ahí, y las acciones secundarias, como el carrito o el menú del usuario, arriba a la derecha.

Los diseñadores usan además la **Z** como regla práctica, sin cifras detrás: en una página con poco texto, como una portada, la mirada va de arriba a la izquierda a arriba a la derecha, baja en diagonal y termina abajo a la derecha, donde se pone la acción.

*Diagrama: **El encabezado por dentro.** El encabezado de Alimentos Ejemplo ampliado, con seis partes señaladas con líneas: logo (*logo*), barra de navegación (*navigation bar*) con «Productos» marcado como la página actual, buscador (*search bar*), botón de icono (*icon button*) del carrito con su insignia «2» (*badge*) y botón fantasma «Ingresar» (*ghost button*). Encima, dos flechas finas muestran el recorrido de la mirada: de izquierda a derecha, empezando por el logo. Debajo, una nota: «arriba a la izquierda: lo que se lee primero; arriba a la derecha: las acciones».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-diagrama-2))

Las medidas van en px (píxeles, *pixel*: el punto más pequeño de la pantalla).

| Pedido vago | Pedido preciso |
|---|---|
| «Arregla lo de arriba» | «Reduce la altura del encabezado de 72 a 56 px y deja el logo y los enlaces donde están» |
| «Agrega otra página al menú» | «Agrega a la barra de navegación el enlace “Distribuidores” después de “Contacto” y no cambies el orden de los demás» |

## Menú hamburguesa: el icono de tres rayas que esconde el menú en el celular

En una pantalla de computador hay espacio para cuatro enlaces uno al lado del otro. En un celular no. Por eso, cuando la pantalla es angosta, la barra de navegación se esconde detrás de un icono de tres rayas horizontales. Ese icono se llama **menú hamburguesa** (*hamburger menu*) por el parecido con un pan con carne entre dos rebanadas. Al tocarlo, el menú aparece.

Es una solución práctica, pero tiene un costo: lo que está escondido se ve menos. Por eso la buena práctica es dejar visibles en el celular las dos o tres acciones más usadas (aquí, el buscador y el carrito) y esconder solo el resto. En el [capítulo 10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html) verás cómo una página cambia entre computador y celular. Por ahora basta saber que el menú hamburguesa es el mismo encabezado en otra forma, y que se pide por su nombre.

*Diagrama: **El mismo encabezado en dos pantallas.** A la izquierda, el encabezado de computador: logo, cuatro enlaces, buscador, carrito e «Ingresar». A la derecha, el de celular: menú hamburguesa, logo, icono de buscador y carrito. Flechas entre las dos versiones indican a dónde fue cada pieza: los cuatro enlaces y «Ingresar» pasaron dentro del menú hamburguesa; el buscador quedó como icono. Una nota dice qué se esconde y qué sigue visible.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el menú del celular sea más fácil» | «En la vista de celular, agranda el menú hamburguesa a 48 × 48 px y déjalo arriba a la izquierda» |

## Portada o hero: la primera zona grande, con el titular, la frase de apoyo y el botón de llamada a la acción

Debajo del encabezado viene la zona más grande de la página. En inglés se le llama **hero** y en este curso escribimos «el hero». Su trabajo es decir, en cinco segundos, qué ofrece la página y qué debes hacer. Tiene cuatro piezas que casi siempre vienen juntas:

- el **titular** (*headline*): «Del campo a tu mesa, sin atajos»;
- el **subtítulo** (*subheading*): «Avena, harinas y conservas hechas en la región desde 1987»;
- el **llamado a la acción** (*call to action*, CTA), que es el **botón principal** «Ver productos» y a su lado el botón secundario «Conoce nuestras recetas»;
- una **imagen**: un tazón de avena.

Al decir «hero» a la IA le estás señalando esa zona entera y no el titular suelto, la imagen o el encabezado. Es la distinción más útil del capítulo: «agranda el hero» y «agranda el titular del hero» dan resultados distintos. En los capítulos [3](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html) y 11 verás los botones y la tipografía del hero con detalle.

| Pedido vago | Pedido preciso |
|---|---|
| «Pon eso de arriba más grande» | «Aumenta el titular del hero de 40 a 48 px y deja el subtítulo igual» |
| «Que el hero se vea más moderno» | «Cambia el fondo del hero de crema a verde #2E6B3A (un código de color: seis cifras que dicen cuánto rojo, verde y azul lleva), con el titular en crema, y deja el encabezado y las secciones de abajo igual» |

## Secciones y barra lateral: el cuerpo de la página y lo que lo acompaña

Después del hero, la página se divide en **secciones** (*sections*): bloques con un solo tema y su propio título. En la página de inicio de Alimentos Ejemplo hay tres: «Productos destacados», «Por qué elegirnos» y el boletín. Cada sección es una zona que se puede pedir por su título: «en la sección “Productos destacados”, muestra solo dos tarjetas».

Algunas páginas tienen además una **barra lateral** (*sidebar*): una columna angosta al costado del contenido principal. En una tienda sirve para los filtros (categoría, precio). En el tablero (*dashboard*) de ventas de Tomás Quintero sirve para la navegación (Resumen, Ventas, Productos, Clientes). La barra lateral está casi siempre a la izquierda, porque ahí empieza la lectura; cuando se pone a la derecha, es para lo secundario. En celular suele esconderse, como el menú.

| Pedido vago | Pedido preciso |
|---|---|
| «Que los productos se vean mejor» | «En la sección “Productos destacados”, muestra solo las dos primeras tarjetas y deja las demás secciones igual» |
| «Pon los filtros a un lado» | «En la página de productos, agrega una barra lateral a la izquierda con el filtro de categoría y deja el contenido principal igual» |

## Pie de página: contacto, enlaces legales y mapa del sitio

El **pie de página** (*footer*) es la franja del final y se repite en todas las páginas. Es el sótano de la casa: ahí está lo que casi nadie mira todos los días pero todos necesitan alguna vez. En Alimentos Ejemplo tiene tres columnas (Empresa, Ayuda y Legal), los iconos de las redes sociales y el aviso «© 2026 Alimentos Ejemplo». Suele incluir el contacto, los enlaces legales (términos y privacidad) y un **mapa del sitio** (*site map*), que es una lista de todas las secciones.

Por eso el teléfono de Andrea merece estar en el pie, aunque quizá no solo ahí. Un buen pedido separa las dos cosas: «agrega el teléfono en la columna “Ayuda” del pie de página» es distinto de «agrega el teléfono en el encabezado».

| Pedido vago | Pedido preciso |
|---|---|
| «Arregla lo de abajo» | «Agrega al pie de página una cuarta columna “Contacto” con teléfono y correo, y deja las otras tres igual» |

## Migas de pan: Inicio › Productos › Avena en hojuelas, para saber dónde estás

En el cuento, Hansel deja migas de pan para encontrar el camino de regreso. Las **migas de pan** (*breadcrumbs*) hacen lo mismo en una página: muestran el camino desde el inicio hasta donde estás, con cada paso como enlace. En la página de la avena de Alimentos Ejemplo se ven así: **Inicio › Productos › Avena en hojuelas**. Se ponen arriba del contenido principal, abajo del encabezado, y sirven para volver un nivel con un clic sin tener que usar el botón «atrás» del navegador.

Solo hacen falta cuando el sitio tiene varios niveles. En la página de inicio no hay migas, porque ya estás en la raíz. Se piden con su nombre: «agrega migas de pan sobre el título del producto».

*Diagrama: **Dos páginas, dos planos.** A la izquierda, la página de productos de Alimentos Ejemplo: barra de anuncio, encabezado, migas de pan («Inicio › Productos»), una barra lateral con filtros a la izquierda, el contenido principal con tarjetas y el pie de página. A la derecha, la página de un producto: encabezado, migas de pan («Inicio › Productos › Avena en hojuelas»), imagen a un lado y datos al otro, y pie. Las zonas que se repiten están en un mismo color y las que cambian en otro.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-diagrama-4))

Antes de seguir con el pliegue, desarma una página: es la mejor manera de ver para qué sirve cada zona.

> **Laboratorio interactivo: Desarma la página**
>
> Activa y desactiva cada zona de la página de productos de Alimentos Ejemplo (barra de anuncio, encabezado, migas de pan, barra lateral, contenido principal y pie de página) y mira cómo se llama cada hueco que queda. Prueba a quitar el encabezado, y luego a quitar el contenido principal: no todas las zonas pesan igual.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-lab-1

### Práctica (en el navegador): Encuentra las zonas que se repiten

Abre la [portada de Wikipedia en español](https://es.wikipedia.org/wiki/Wikipedia:Portada), sin iniciar sesión. Sin inspeccionar, solo mirando, señala el encabezado, la barra de navegación, la barra lateral y el pie (una enciclopedia no suele tener hero). Después entra a dos artículos y vuelve a señalar las mismas zonas.

**Qué observar:** qué zonas se repiten en las páginas internas (casi siempre el encabezado y el pie) y cuáles cambian (el contenido principal). Anota si encontraste migas de pan o una barra lateral y en qué páginas aparecen.

## El pliegue: lo que se ve antes de bajar, y por qué lo más importante va ahí

Los diarios se doblan por la mitad, y lo que se ve en la portada del periódico doblado es lo que vende. En inglés es ***above the fold*** y en español el **pliegue**: en una página web es lo que se ve **sin desplazarse** (*scroll*). Lo que queda debajo hay que bajar para verlo, y bajar cuesta un gesto.

El pliegue no es una línea fija: depende del aparato y del tamaño de la ventana. En un celular entra poco; en un monitor grande, bastante. Lo que sí es estable es la regla: Nielsen Norman Group analizó 57.453 fijaciones de la mirada y encontró que los 100 píxeles justo encima del pliegue se miraron un 102 % más que los 100 píxeles justo debajo. La gente sí se desplaza hoy más que antes, pero lo que está arriba se ve más. Por eso lo más importante (el mensaje, el botón principal, el buscador) va antes del pliegue.

En Alimentos Ejemplo, el botón principal «Ver productos» está dentro del hero. Si el hero fuera tan alto que el botón quedara debajo del pliegue de un celular, la acción principal de la página no se vería sin bajar. El segundo laboratorio te deja mover ese pliegue.

*Diagrama: **Una página, tres pliegues.** La página de inicio de Alimentos Ejemplo como una tira vertical larga, y a su lado tres marcos de pantalla de distinta altura, cada uno con su línea de pliegue: celular, computador portátil y monitor grande. Lo que queda arriba de cada línea está en color pleno y lo que queda abajo, atenuado. En el celular, el botón principal «Ver productos» queda justo en el borde; en el monitor, además del hero se ven las tarjetas de productos.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-diagrama-5))

> **Laboratorio interactivo: ¿Dónde está el pliegue?**
>
> Elige un aparato (celular, portátil o monitor) o mueve el deslizador de altura de la pantalla y mira qué zonas de la página de Alimentos Ejemplo quedan arriba del pliegue y cuáles se pierden. Después sube o baja el botón principal «Ver productos» dentro del hero con el segundo deslizador, hasta que se vea sin bajar. Las alturas de los aparatos son valores de ejemplo: cambian con el navegador y la configuración.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-lab-2

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea el botón sin bajar» | «En la vista de celular, reduce la altura del hero de 480 a 370 px para que el botón principal quede sobre el pliegue, y deja el titular igual» |

Un cambio de estructura se pide mejor con la zona. Elige uno y compara el pedido vago con el preciso.

> **Laboratorio interactivo: Vago o preciso, estructura**
>
> Elige un cambio (que se note el teléfono, que se note el envío gratis, que el contacto sea fácil de encontrar) y una zona (barra de anuncio, encabezado, hero o pie de página). Verás el pedido vago, las decisiones que la IA tendría que tomar sola y el pedido preciso para esa zona, con la zona resaltada en la página.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-lab-3

## Inspeccionar elemento: la radiografía de la página para ver cómo se llama cada parte

Todo navegador trae una herramienta que no se anuncia: la de **inspeccionar elemento** (*inspect element*), parte de las **herramientas del navegador** (*DevTools*). Funciona como una radiografía de la página: muestra, sin alterar nada de verdad, de qué partes está hecha, cómo se llama cada una, cuánto mide y de qué color y tipo de letra es.

Se abre con la tecla **F12** en Windows y Linux, o con **Cmd + Opción + I** en macOS, o con clic derecho sobre un elemento y la opción «Inspeccionar». Al pasar el puntero sobre una línea del panel, la parte correspondiente de la página se ilumina. Para este curso solo hace falta **mirar**: tú no vas a escribir ni a cambiar nada.

Lo que verás escrito en el panel son los nombres técnicos de cada parte, y algunos ya son tus conocidos en inglés: lo que en este curso se llama encabezado aparece como `header`, la barra de navegación como `nav`, un botón como `button` y el pie de página como `footer`. Es la misma anatomía con otro idioma. También verás nombres propios que el equipo de la página inventó (como «boton-principal»): se llaman **clases** (*class*), y sirven para que el equipo agrupe piezas. Cada sitio las llama como quiere, pero las palabras `header`, `nav`, `button` y `footer` son casi universales. Así, si Andrea dice «el botón de “Ingresar” del encabezado», la persona que lo busque en el panel encontrará un `button` dentro de un `header`.

*Diagrama: **El panel de inspección, dibujado.** Una ventana de navegador a la izquierda con un botón resaltado con un rótulo flotante («button · 214 × 44», el del botón «Agregar al carrito»). A la derecha, el panel de herramientas con tres bloques: el árbol de partes (con los nombres `header`, `nav`, `button` y `footer` anidados y sangrados), el tamaño de la pieza seleccionada y su color y tipografía. Líneas con numeración unen cada parte del panel con lo que muestra en la página. Es una figura ilustrativa: el panel real cambia entre navegadores y versiones.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-diagrama-6))

> **Laboratorio interactivo: Inspector de juguete**
>
> Pasa el puntero sobre la página de Alimentos Ejemplo y haz clic en una parte: debajo de la página verás lo que mostraría el panel de inspección de un navegador (el nombre de la parte, la ruta de partes que la contienen, su tamaño y, si es texto, su tipografía), pero en español y sin tocar nada de verdad. Los tamaños son los de la página a escala real, no los del dibujo.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html#02-lab-4

### Práctica (en el navegador): Inspecciona un botón de un sitio público

Elige un sitio público que no necesite registro: la portada de [Wikipedia en español](https://es.wikipedia.org/wiki/Wikipedia:Portada) o [gov.uk](https://www.gov.uk/). Solo vas a mirar; no escribes en ningún campo ni cambias nada. Las herramientas del navegador se describen en la [documentación pública de Chrome para DevTools](https://developer.chrome.com/docs/devtools/open).

1. Haz clic derecho sobre un botón (por ejemplo, el de «Buscar») y elige «Inspeccionar». También sirve F12 en Windows y Linux, o Cmd + Opción + I en macOS.
2. En el panel que se abre, pasa el puntero sobre las líneas del árbol, una por una, sin editar nada.
3. Fíjate en el rótulo flotante que aparece sobre la página: dice el nombre de la parte y su tamaño.
4. Pasa el puntero sobre las líneas de arriba (por ejemplo, la que dice `header`) y mira qué parte de la página se resalta.
5. Cierra el panel con F12 o con Cmd + Opción + I.

**Qué observar:** qué parte de la página se resalta cuando pasas el puntero sobre cada línea, cuál es su nombre y qué tamaño tiene. Anota si el botón estaba dentro de un `header` o un `nav`. Observa también que el nombre que ves en el panel (en inglés) coincide con el que aprendiste en este capítulo.

La idea clave: **Antes de pedir un cambio, di en qué zona ocurre: «en el hero» y «en el pie» son dos lugares distintos para la IA, aunque para ti sea «la página».**

### Pruébate

- **Andrea pide que el teléfono «se vea más». ¿Qué le falta al pedido para que la IA no tenga que adivinar?**
  Respuesta: La zona (¿el encabezado, el hero, el pie de página?), qué cambia (¿aparece, se agranda, se resalta?) y qué no se toca. Por ejemplo: «Agrega el teléfono en la columna “Ayuda” del pie de página y deja lo demás igual».
- **¿Qué zonas de una página se repiten en todas las páginas del sitio y cuál cambia?**
  Respuesta: Se repiten el encabezado y el pie de página (y a veces la barra de anuncio). Cambia el contenido principal.
- **¿Qué es el menú hamburguesa y por qué conviene dejar a la vista el buscador y el carrito en el celular?**
  Respuesta: Es el icono de tres rayas que esconde la barra de navegación en pantallas pequeñas. Lo escondido se ve menos, así que lo más usado debe quedar a la vista.
- **¿Para qué sirven las migas de pan y cuándo no hacen falta?**
  Respuesta: Muestran el camino desde el inicio hasta la página actual y permiten volver un nivel con un clic. No hacen falta en la página de inicio ni en sitios de un solo nivel.
- **¿Qué es el patrón de lectura en F y por qué no conviene tratarlo como una ley?**
  Respuesta: Es el recorrido de la mirada que midió Nielsen Norman Group en 2006: una barra arriba, otra más corta debajo y luego el borde izquierdo. Aparece sobre todo cuando el contenido está mal estructurado, así que sirve para recordar que lo importante va arriba a la izquierda, no para obligar a todas las páginas a seguirlo.
- **¿Qué es el pliegue y por qué importa?**
  Respuesta: Es lo que se ve sin desplazarse. Importa porque lo de arriba se mira mucho más que lo de abajo; el mensaje y la acción principal deben quedar ahí. Depende del aparato.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **patrón en capas** (*layer-cake pattern*) y en qué se diferencia de la F para quien recorre una página con títulos claros?
   Pista: busca «layer-cake pattern eye tracking» en el sitio de Nielsen Norman Group.
2. ¿Por qué un sitio que ya tiene menú publica además un **mapa del sitio** (*site map*), y quién lo lee?
   Pista: busca «sitemap vs navigation menu».
3. ¿Qué es una **página de aterrizaje** (*landing page*) y qué zonas del plano de este capítulo suele omitir?
   Pista: busca «landing page vs home page».
4. ¿Por qué los sitios de gobierno, como GOV.UK, ponen un solo buscador y migas de pan en casi todas las páginas?
   Pista: mira el componente «Breadcrumbs» del sistema de diseño de GOV.UK.

### Para saber más

- [Nielsen Norman Group: F-Shaped Pattern of Reading on the Web (inglés)](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/) · referencia
- [Nielsen Norman Group: The Fold Manifesto (inglés)](https://www.nngroup.com/articles/page-fold-manifesto/) · referencia
- [GOV.UK Design System: Header (inglés)](https://design-system.service.gov.uk/components/header/) · catálogo
- [Chrome para desarrolladores: abrir DevTools (inglés)](https://developer.chrome.com/docs/devtools/open) · guía
- [Chrome para desarrolladores: modo de dispositivo (inglés)](https://developer.chrome.com/docs/devtools/device-mode) · guía
