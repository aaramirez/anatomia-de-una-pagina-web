---
titulo: "Mostrar contenido: tarjetas, listas, tablas y carruseles"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mostrar contenido: tarjetas, listas, tablas y carruseles

*Alimentos Ejemplo tiene productos, y Andrea tiene que decidir cómo mostrarlos: ¿tarjetas, lista, tabla o carrusel? Este capítulo presenta los componentes que organizan información (tarjeta, lista, tabla, pestañas, acordeón y carrusel), los detalles pequeños que dan contexto (avatar, insignia y chip) y las reglas de las imágenes, para que elijas el correcto y lo pidas por su nombre.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html.

**Andrea Salas** tiene que mostrar los productos de **Alimentos Ejemplo** en la web, y le escribe a una inteligencia artificial (*artificial intelligence*, IA): «Muestra los productos de una manera más ordenada». La IA los pone en una tabla, y luego en un carrusel, y luego en una lista. Los tres cumplen el pedido, pero cada uno se **lee** distinto. Este capítulo trata de elegir cómo se lee. Del [capítulo 3](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html) trae una idea: dentro de cada pieza que muestras hay una acción principal, y se pide como botón.

## El catálogo de la tienda: la misma información, mostrada de cinco maneras

Imagina un catálogo de papel. Puedes mostrar los productos como **tarjetas** sueltas con foto, como una **lista** de una línea por producto, como un cuadro con **columnas** para comparar (tabla), como secciones que se abren y se cierran, o como una **tira** que se hojea de lado. El producto es el mismo: cambia lo que la persona puede hacer con él. Con tarjetas **invitas**, con la lista **recorres**, con la tabla **comparas**, con las secciones **escondes** y con la tira **muestras uno a uno**.

> **Imagínalo así.** El catálogo de la tienda de barrio. Una pared con cajas bonitas y fotos grandes (tarjetas) invita a mirar. Una libreta con un renglón por producto (lista) permite recorrerlos rápido. Una hoja con columnas de precio, peso y marca (tabla) sirve para decidir cuál conviene. Un cajón que se abre y se cierra (acordeón) guarda lo que no se necesita siempre. Y la vitrina que rota (carrusel) muestra un producto a la vez.

Estos seis son los componentes de este capítulo, con sus nombres:

| Componente | Inglés | En una frase |
|---|---|---|
| Tarjeta | *card* | un bloque con imagen, título, texto y acción sobre una sola cosa |
| Lista | *list* | una fila por elemento, una debajo de otra |
| Tabla | *table* | filas y columnas, para comparar atributos |
| Pestañas | *tabs* | varios paneles, uno visible a la vez, con un rótulo para cambiar |
| Acordeón | *accordion* | secciones que se abren y se cierran una por una |
| Carrusel | *carousel* | una tira de elementos que se recorre de a uno o de a varios |

*Diagrama: **Los mismos cuatro productos, de cinco maneras.** Cinco dibujos pequeños, cada uno con los productos de Alimentos Ejemplo (avena, harina de maíz, arvejas, mermelada): cuatro tarjetas en cuadrícula, una lista de cuatro filas, una tabla con columnas de presentación y precio, un acordeón con una sección por producto (una abierta) y un carrusel con tres tarjetas visibles y flechas a los lados. Cada uno lleva su nombre en español y en inglés y un verbo: invita, recorre, compara, esconde, muestra uno a uno.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-diagrama-1))

El primer laboratorio compara cuatro de estas formas con la misma cantidad de productos: cinco, cincuenta y quinientos.

> **Laboratorio interactivo: Cuatro formas de mostrar lo mismo**
>
> Cambia los productos de Alimentos Ejemplo entre tarjetas, lista, tabla y carrusel, y elige si el catálogo tiene 5, 50 o 500 productos. Mira cuánto mide la página en cada caso, cuántos productos se ven sin desplazarse (*scroll*) y cuántos pasos hacen falta para recorrerlos todos. La lectura te dice cuál se lee mejor con esa cantidad.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-lab-1

## Tarjeta: imagen, título, texto y acción en un solo bloque

La **tarjeta** (*card*) es el componente más usado para mostrar productos, noticias o personas. Es un bloque con borde o sombra que junta, sobre **una sola cosa**, estas partes:

1. la **imagen** (*image*), arriba;
2. el **título** (*title*): el nombre del producto;
3. el **texto de apoyo** (*supporting text*): la presentación, por ejemplo «Caja de 24 × 500 g»;
4. el **dato clave**: el precio;
5. la **acción**: un botón como «Agregar al carrito».

En Alimentos Ejemplo hay cuatro tarjetas en la sección «Productos destacados». Se ve que son cuatro objetos distintos, separados entre sí por un espacio, y que todos tienen las mismas partes en el mismo orden: eso es lo que hace de las tarjetas una **cuadrícula** (*grid*) que se recorre sin pensar.

Una tarjeta debe hablar de **una** cosa y tener **una** acción principal. Si una tarjeta tiene tres botones iguales, vuelve el problema del capítulo 3. Y como la tarjeta es un conjunto de piezas con nombre propio, se puede pedir pieza por pieza.

*Diagrama: **Anatomía de una tarjeta.** La tarjeta de «Arvejas en conserva» de Alimentos Ejemplo ampliada, con líneas que salen hacia cada parte: imagen (*image*) con la insignia «Nuevo» (*badge*), título (*title*), texto de apoyo con la presentación (*supporting text*), precio (*price*) y botón secundario «Agregar al carrito» (*secondary button*). Una llave la envuelve con el rótulo «tarjeta (*card*)».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-diagrama-2))

Las medidas van en px (píxeles, *pixel*: el punto más pequeño de la pantalla). El **relleno** (*padding*) es el espacio entre el borde de una pieza y su contenido.

| Pedido vago | Pedido preciso |
|---|---|
| «Que los productos se vean mejor» | «En cada tarjeta de producto, agrega una sombra suave y sube el relleno de 16 a 20 px; no cambies la imagen ni el precio» |
| «Que se entienda cómo se vende» | «En las tarjetas, pon la presentación («Caja de 24 × 500 g») en gris, a 14 px, debajo del nombre, y deja el precio igual» |

## Lista y tabla: cuándo una fila basta y cuándo se necesitan columnas

Una **lista** (*list*) es una fila por elemento, una debajo de otra. Cada fila puede llevar una imagen pequeña, un título, una línea de apoyo y una acción al final. Sirve para **recorrer** cuando importa el orden o el nombre: las preguntas frecuentes, los pedidos recientes, los resultados de una búsqueda.

Una **tabla** (*table*) añade **columnas**: cada una es un atributo, y se puede comparar de arriba abajo. Sirve cuando la persona necesita **comparar** cosas por varios atributos. Mira estos mismos productos como tabla:

| Producto | Presentación | Precio por caja | Precio por unidad |
|---|---|---|---|
| Avena en hojuelas | 24 × 500 g | US$48,00 | US$2,00 |
| Harina de maíz | 12 × 1 kg | US$42,00 | US$3,50 |
| Arvejas en conserva | 24 × 400 g | US$52,80 | US$2,20 |
| Mermelada de mora | 12 × 300 g | US$57,60 | US$4,80 |

En esta forma se ve algo que las tarjetas no mostraban: la harina cuesta menos por caja que las arvejas, pero más por unidad. Esa comparación es la razón de ser de la tabla. La regla práctica: **una fila basta cuando cada elemento es independiente; se necesitan columnas cuando hay que comparar**.

La tabla tiene tres reglas de buena práctica. Las **cabeceras de columna** (*column headers*) deben nombrar lo que hay debajo. Los **números** se alinean a la derecha, para que las cifras se comparen de un vistazo. Y una tabla muy ancha no se aprieta en el celular: se muestra con su **propio desplazamiento horizontal** (*scroll*), avisado, o se transforma en una lista de tarjetas (esto es de los capítulos 9 y 10). El sistema de diseño de GOV.UK la define como el componente para comparar información en filas y columnas, y advierte que nunca se usa para acomodar la página.

*Diagrama: **Lista y tabla.** A la izquierda, los productos como lista: una fila por producto con una imagen pequeña, el nombre, la presentación y un botón; debajo, la leyenda «recorrer». A la derecha, los mismos productos como tabla con cuatro columnas (producto, presentación, precio por caja, precio por unidad), con la cifra más baja de «precio por unidad» marcada, y la leyenda «comparar». Entre las dos, la regla: «una fila basta si cada elemento es independiente; columnas si hay que comparar».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se puedan comparar los productos» | «Agrega una vista de tabla a la página de productos con las columnas producto, presentación, precio por caja y precio por unidad, alineando los precios a la derecha; deja la vista de tarjetas como está» |

## Pestañas y acordeón: esconder contenido sin sacarlo de la página

La página de un producto tiene mucho que decir: descripción, ingredientes, información de entrega, preguntas frecuentes. Si todo se muestra a la vez, la página se hace larguísima. Dos componentes esconden contenido **sin sacarlo de la página**:

- Las **pestañas** (*tabs*) son una fila de rótulos («Descripción», «Ingredientes», «Preguntas») y debajo **un solo panel visible**. Al pulsar otro rótulo, cambia el panel. Sirven cuando las secciones son **del mismo nivel y se leen una a una**.
- El **acordeón** (*accordion*) es una columna de títulos; al pulsar uno, **se abre su contenido debajo** y empuja lo demás. Pueden abrirse varios a la vez. Sirven cuando hay **muchas secciones de longitud desigual** o en el celular, donde las pestañas no caben.

Los dos tienen el mismo defecto: **lo escondido se ve menos**. Nielsen Norman Group, en su artículo sobre acordeones en computador, señala que reducen la visibilidad del contenido y aumentan el costo de interacción. El sistema de GOV.UK es todavía más tajante: no se usa un acordeón para el contenido que todos necesitan ver. Por eso lo que es crítico (el precio, el botón de agregar, el plazo de entrega) no se esconde: va a la vista, y se esconde lo que algunos buscan a veces.

*Diagrama: **Pestañas, acordeón y carrusel.** Tres dibujos de la página del producto «Avena en hojuelas». Pestañas: tres rótulos en fila («Descripción» activo, «Ingredientes», «Preguntas») y debajo solo el panel de la activa. Acordeón: tres títulos en columna con un signo más o menos, uno abierto y dos cerrados. Carrusel: una tira de tres fotos del producto con flechas a los lados y unos puntos que indican la tercera de siete. Debajo de cada uno, cuándo conviene: «secciones del mismo nivel», «muchas secciones o celular» y «fotos del mismo producto».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-diagrama-4))

El segundo laboratorio compara pestañas y acordeón con el mismo contenido.

> **Laboratorio interactivo: Pestañas o acordeón**
>
> Reparte el contenido de la página del producto «Avena en hojuelas» (descripción, ingredientes, información de entrega y preguntas) en pestañas, en acordeón o todo a la vista. Elige qué pregunta busca el visitante («¿trae gluten?», «¿cuándo llega?», «¿cuánto dura?») y mira cuántos clics necesita y cuánto mide la página en cada caso. Cambia la sección que está abierta al principio y verás cómo esconder lo importante cuesta clics.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-lab-2

| Pedido vago | Pedido preciso |
|---|---|
| «Que la página del producto sea más corta» | «En la página del producto, muestra “Descripción”, “Ingredientes” y “Preguntas frecuentes” en pestañas, con “Descripción” abierta, y deja el precio y el botón “Agregar al carrito” fuera de las pestañas» |
| «Que las preguntas no ocupen tanto» | «Convierte las preguntas frecuentes del producto en un acordeón, con todas cerradas al inicio, y deja el resto de la página igual» |

## Carrusel: para qué sirve, para qué no y por qué muchas personas nunca ven la tercera imagen

Un **carrusel** (*carousel*) es una tira de elementos de los que se ve uno o unos pocos a la vez; el resto se recorre con flechas, puntos o deslizando el dedo. Es el único componente de este capítulo que rompe una buena práctica del curso: **un solo desplazamiento vertical, y nada de desplazamiento horizontal**. El carrusel es la excepción permitida, pero con cautela.

Nielsen Norman Group lo ha estudiado y su conclusión es clara: **no puedes contar con que la gente vea lo que hay en un carrusel**. Muchas personas se desplazan de inmediato más allá de estas imágenes grandes y se pierden el contenido de todos los fotogramas menos el primero. Además, quien ve un solo fotograma puede quedarse con una idea equivocada de lo que ofrece la empresa. Y si el carrusel avanza solo, el movimiento molesta a quien está leyendo.

Entonces, ¿para qué sirve? Para **mostrar varios elementos del mismo tipo cuando hay poco espacio**: las fotos de un producto, las reseñas, una fila de productos relacionados. Y ¿para qué no? Para **mensajes que deben ver todos**: la promoción principal, el envío gratis o el botón principal. Eso va en el hero (*hero*) fijo, no en el segundo fotograma de un carrusel. Si usas uno: que no avance solo, que muestre cuántos elementos hay («3 de 7») y que las flechas sean grandes.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vean más fotos del producto» | «En la página del producto, agrega un carrusel con 5 fotos debajo de la imagen principal, con flechas a los lados, sin avance automático y con un contador “1 de 5”; deja el resto de la página igual» |

### Práctica (en el navegador): Mira el mismo componente con tres nombres

Abre el catálogo público de componentes [component.gallery](https://component.gallery/) y busca «card», «tabs», «accordion», «carousel» y «avatar». Solo mira y compara; no hace falta registrarte.

1. Para cada componente, abre su página y fíjate en la lista de **nombres alternativos** que le dan los distintos sistemas de diseño.
2. Anota para «card» y «accordion» dos nombres distintos que aparezcan.
3. Mira cuántos ejemplos de «carousel» lo muestran con puntos o con contador y cuántos no.
4. Vuelve a la página de [GOV.UK Design System: Accordion](https://design-system.service.gov.uk/components/accordion/) y lee cuándo recomienda usar un acordeón y cuándo no.

**Qué observar:** el mismo componente tiene varios nombres según el sistema, y ninguno es «el» correcto: lo importante es que dentro de tu proyecto uses uno solo, y que lo escribas de la misma forma en todos tus pedidos. Observa también que el catálogo de GOV.UK pide no usar un acordeón para el contenido que todos necesitan ver.

## Avatar, insignia y chip: los detalles pequeños que dan contexto

Hay piezas pequeñas que no son un componente por sí mismas, pero que se pegan a otras y les dan contexto. Se confunden mucho, y por eso conviene separarlas:

- El **avatar** (*avatar*) es una imagen pequeña y redonda que representa a una persona: una foto, o sus iniciales sobre un fondo de color. Está, por ejemplo, arriba a la derecha en la página, junto al nombre de quien inició sesión («AS» de Andrea Salas).
- La **insignia** (*badge*) es el numerito o rótulo **pegado a otra pieza** que avisa algo. En Alimentos Ejemplo hay tres: el «2» del carrito, el «Nuevo» de las arvejas y el «−10 %» de la mermelada. La insignia se mira; no se toca ni se quita.
- El **chip** (*chip*) es un rótulo pequeño que se puede **seleccionar o quitar**: por ejemplo, los filtros aplicados en un catálogo («Sin conservantes ×»). En algunos sistemas a un rótulo de categoría que no se toca se le llama **etiqueta** (*tag*); en este curso, para no mezclarlo con la **etiqueta del campo** (*label*) de un formulario, usaremos siempre **chip** para el rótulo seleccionable o quitable e **insignia** para el rótulo pegado que solo informa.

La diferencia que importa: la insignia **informa** y el chip **se opera**.

*Diagrama: **Tres detalles pequeños.** Tres grupos con un ejemplo de Alimentos Ejemplo cada uno. Avatar (*avatar*): un círculo con las iniciales «AS» junto al nombre «Andrea». Insignia (*badge*): el «2» pegado al icono del carrito y el «Nuevo» pegado a la imagen de una tarjeta; se señala que se pegan a otra pieza. Chip (*chip*): tres chips «Sin conservantes ×», «Región Norte ×» y «Región Sur ×» sobre un listado, con la equis marcada como «se quita». Debajo de cada grupo, una frase: «representa a alguien», «avisa algo» y «se elige o se quita».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-diagrama-5))

> **Laboratorio interactivo: Insignias y avatares**
>
> Agrega y quita una insignia «Nuevo», una insignia «−10 %», el contador del carrito, un avatar y dos chips sobre una tarjeta de Alimentos Ejemplo, y haz clic en cada pieza para ver cómo se llama. Prueba pulsar un chip: se quita y se vuelve a poner, porque el chip se opera; en cambio la insignia solo informa. Cambia el contador del carrito a 10 y mira cómo se escribe cuando es largo.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-lab-3

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea que hay oferta» | «Pon la insignia “−10 %” de la mermelada en mostaza, arriba a la izquierda de la imagen, y deja la insignia “Nuevo” igual» |
| «Que se note lo que llevo» | «Aumenta la insignia del carrito de 18 a 22 px y deja el carrito igual» |

## Imágenes, ilustraciones y video: proporción, recorte y texto sobre una imagen

Las imágenes llenan una página, y se piden con tres palabras:

- **Proporción** (*aspect ratio*): la relación entre ancho y alto. Las más comunes son **1 : 1** (cuadrada), **4 : 3** (la de las fotos de siempre) y **16 : 9** (la de las pantallas de video). En una cuadrícula de tarjetas, todas las imágenes deben tener la misma proporción: si no, las tarjetas quedan desparejas.
- **Recorte** (*crop*): qué parte de la imagen se muestra cuando el espacio no es de su proporción. Una foto horizontal en un cuadro cuadrado se recorta a los lados. El recorte puede cortar justo lo importante (el tazón de avena) y por eso se pide dónde centrarlo.
- **Texto sobre una imagen** (*text over image*): poner el titular sobre una foto. Es vistoso, pero el texto se pierde si la foto tiene zonas claras u oscuras. La solución habitual es una capa semitransparente entre la foto y el texto. El contraste (*contrast*) se estudia en el [capítulo 11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html).

Las **ilustraciones** (*illustrations*) y los **iconos** (*icons*) se distinguen de las fotos en que son dibujos: el hero de Alimentos Ejemplo usa un tazón de avena dibujado. Un **video** (*video*) se pide además con su control: si empieza solo o no, si tiene sonido, si se ve una imagen fija antes de reproducirlo. Un video que se reproduce solo y con sonido molesta a casi todos.

*Diagrama: **Proporción, recorte y texto sobre imagen.** Tres paneles. Proporciones: tres marcos del mismo tazón de avena, 1 : 1, 4 : 3 y 16 : 9, cada uno con su nombre. Recorte: una foto horizontal dentro de un cuadrado, con la zona recortada atenuada, a la izquierda sin centrar (se corta el tazón) y a la derecha centrada en el tazón. Texto sobre imagen: a la izquierda el titular sobre la foto sin capa (se pierde en la zona clara) y a la derecha con una capa oscura semitransparente (se lee).* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html#04-diagrama-6))

| Pedido vago | Pedido preciso |
|---|---|
| «Que las fotos de los productos sean iguales» | «Recorta las imágenes de las tarjetas a proporción 1 : 1, centradas en el producto, y deja el resto de la tarjeta igual» |
| «Cambia la foto por algo más vivo» | «Cambia la imagen del hero por la de un tazón de avena con frutas, en proporción 1 : 1, y deja el texto igual» |

La idea clave: **Elegir el componente es decidir cómo se lee: la tabla compara, la tarjeta invita, la lista recorre y el carrusel esconde.**

### Pruébate

- **Quieres que Valeria compare el precio por unidad de los cuatro productos. ¿Qué componente pides y por qué?**
  Respuesta: Una tabla: tiene columnas para cada atributo, y compararlos de arriba abajo es justo lo que hace falta. Las tarjetas muestran cada producto aislado y la lista, solo un renglón.
- **¿Qué partes tiene una tarjeta de producto?**
  Respuesta: Una imagen, un título, un texto de apoyo (la presentación), un dato clave (el precio) y una acción (un botón). Habla de una sola cosa y tiene una acción principal.
- **¿Cuándo conviene el acordeón en lugar de las pestañas?**
  Respuesta: Cuando hay muchas secciones o de longitud muy distinta, o en el celular, donde no caben los rótulos en fila. Las pestañas sirven para pocas secciones del mismo nivel que se leen una a una.
- **¿Por qué no es buena idea poner el envío gratis solo en el segundo fotograma de un carrusel?**
  Respuesta: Porque muchas personas no ven nada más allá del primer fotograma. Lo que debe ver todo el mundo va en una zona fija, como el hero.
- **¿Cuál es la diferencia entre una insignia y un chip?**
  Respuesta: La insignia está pegada a otra pieza y solo informa («Nuevo», «2»). El chip es un rótulo que se puede seleccionar o quitar, como un filtro aplicado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **jerarquía visual** y cómo ayuda una tarjeta a que la imagen, el título y el precio se lean en ese orden?
   Pista: busca «visual hierarchy cards» y mira el componente «Card» de Material Design 3.
2. ¿Qué significan **cabeceras de columna** (*column headers*) bien hechas y por qué importan para quien usa un lector de pantalla?
   Pista: busca «accessible table headers» y lee el catálogo de tabla de GOV.UK.
3. ¿Qué es la **carga diferida** (*lazy loading*) de imágenes y por qué hace más rápida una página con muchas tarjetas?
   Pista: busca «lazy loading images».
4. ¿Qué es el **texto alternativo** (*alt text*) de una imagen y quién lo necesita?
   Pista: busca «alt text imágenes accesibilidad» y mira el capítulo 13 de este curso.

### Para saber más

- [Nielsen Norman Group: Designing Effective Carousels (inglés)](https://www.nngroup.com/articles/designing-effective-carousels/) · referencia
- [Nielsen Norman Group: Tabs, Used Right (inglés)](https://www.nngroup.com/articles/tabs-used-right/) · referencia
- [Nielsen Norman Group: Accordions on Desktop (inglés)](https://www.nngroup.com/articles/accordions-on-desktop/) · referencia
- [Material Design 3: tarjetas (inglés)](https://m3.material.io/components/cards/overview) · catálogo
- [GOV.UK Design System: Table (inglés)](https://design-system.service.gov.uk/components/table/) · catálogo
- [component.gallery: catálogo de componentes (inglés)](https://component.gallery/) · catálogo
