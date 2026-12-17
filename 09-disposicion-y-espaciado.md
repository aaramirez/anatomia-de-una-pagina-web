---
titulo: "Disposición: cuadrícula, espaciado, alineación y jerarquía visual"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Disposición: cuadrícula, espaciado, alineación y jerarquía visual

*Andrea Salas quiere que la web de Alimentos Ejemplo se vea «más profesional» y que el tablero de ventas de Tomás Quintero se lea de un vistazo, pero no sabe decir qué le falta. Este capítulo le da las palabras: cuadrícula, columnas, margen, relleno, separación, alineación y jerarquía visual, con tres laboratorios para ver cada una moverse.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, mira la sección «Productos destacados» de la web y siente que algo no cuadra, pero no sabe qué. Esa misma tarde **Tomás Quintero**, el analista de inteligencia de negocios, le enseña su **tablero** (*dashboard*) de ventas y ella no encuentra la cifra del mes. Los dos problemas tienen el mismo origen: la **disposición** (*layout*), es decir, dónde va cada cosa, cuánto espacio tiene y qué se ve primero. Este capítulo da el vocabulario para pedir cambios de disposición con precisión. Lo que tenga que ver con el celular lo trata el capítulo [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html), y las reglas de buena interfaz que juntan todo esto, el [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html).

## La mesa bien puesta: lo que hace que una página se vea ordenada sin saber por qué

Piensa en una mesa bien puesta: el plato está centrado frente a cada silla, los cubiertos están a la misma distancia, las copas forman una fila. Nadie midió con regla, pero se nota que alguien lo hizo con cuidado. Si mueves un tenedor tres centímetros, todos lo notan sin poder decir qué cambió.

> **Imagínalo así.** La disposición de una página es la mesa puesta. Lo que hace que se vea ordenada no es ningún adorno: son reglas silenciosas, como que cada cosa tiene su lugar, que las distancias se repiten y que lo más importante está donde el ojo lo busca. Cuando alguien dice «se ve profesional», casi siempre quiere decir «las reglas se cumplen». Cuando dice «se ve raro», alguna regla se rompió y no sabe cuál.

Hay cuatro reglas silenciosas, y cada una tiene nombre: la **cuadrícula** decide dónde puede ir cada cosa, el **espaciado** decide cuánto aire hay entre las cosas, la **alineación** decide contra qué borde se apoyan y la **jerarquía visual** decide qué se mira primero. El resto del capítulo las presenta una por una, y cada una se puede pedir con una frase corta.

## Cuadrícula, columnas y contenedor: el esqueleto invisible de la página

Una **cuadrícula** (*grid*) es una trama invisible de columnas sobre la que se colocan los bloques de la página. Se divide en **columnas** (*columns*) del mismo ancho, con un hueco fijo entre ellas, y todo el contenido se apoya en ellas. La más usada es la de **12 columnas**, porque 12 se reparte en 2, 3, 4 y 6 partes iguales: media página son 6 columnas, un tercio son 4 y un cuarto son 3.

El **contenedor** (*container*) es la caja que limita el ancho del contenido. En una pantalla grande el contenido no debería estirarse de borde a borde: el contenedor lo mantiene en un ancho cómodo y lo centra, y lo que queda a los lados es el margen lateral. Sin contenedor, un titular se separa tanto de su botón que la mirada tiene que viajar toda la pantalla.

En la web de Alimentos Ejemplo, la cuadrícula se ve así: en el **hero** (*hero*, la franja grande de bienvenida), el texto ocupa 7 columnas y el tazón de avena 5; en «Productos destacados», cada una de las cuatro **tarjetas** (*cards*) ocupa 3; y en «Por qué elegirnos», cada beneficio ocupa 4. En todas las filas la suma da 12, y por eso los bordes de una sección quedan alineados con los de la siguiente. Las distancias de la página se miden en **píxeles** (*pixel*, px), el punto más pequeño de la pantalla.

*Diagrama: **La cuadrícula de 12 columnas sobre la web de Alimentos Ejemplo.** Arriba, la regla de las 12 columnas numeradas y, sobre ella, el contenedor centrado. Tres filas: el hero (texto en 7 columnas, imagen en 5), las cuatro tarjetas de producto (3 columnas cada una) y los tres beneficios (4 columnas cada uno). Entre columnas hay una separación fija. Lo que hace que la página se vea ordenada es que cada fila suma 12.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Que las secciones se vean más alineadas» | «Pon las tarjetas de producto en una cuadrícula de 12 columnas: cuatro tarjetas de 3 columnas cada una, con 16 px de separación, y no cambies el hero» |

El primer laboratorio te deja mover las columnas.

> **Laboratorio interactivo: La cuadrícula invisible**
>
> Activa la cuadrícula de 12 columnas sobre la página de Alimentos Ejemplo. Con los deslizadores cambia cuántas columnas ocupa el texto del hero, cada tarjeta y cada beneficio, y mira qué pasa cuando una fila no suma 12: sobran columnas vacías o las tarjetas bajan a otra fila. Prueba también la separación entre columnas y quita el contenedor para ver el contenido pegado a los bordes.
>
> La cuadrícula de 12 columnas es la regla que más usan los sistemas de diseño porque 12 se divide en 2, 3, 4 y 6. Las bandas rojas son las columnas; la separación es el hueco entre ellas. Es una página de ejemplo: los valores no son de ningún sistema real.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-lab-2

## Margen y relleno: el espacio por fuera y por dentro de cada caja

Cada elemento de una página es una caja. Una tarjeta, un botón, una sección: todos tienen un borde invisible o visible, y alrededor de ese borde hay dos clases de espacio que se confunden a menudo:

- El **relleno** (*padding*) es el espacio por **dentro** de la caja, entre su borde y su contenido. Si lo aumentas, la caja crece y el contenido respira.
- El **margen** (*margin*) es el espacio por **fuera** de la caja, entre su borde y lo que la rodea. Si lo aumentas, la caja no cambia de tamaño: se aleja de sus vecinas.

Un tercer espacio completa el trío: la **separación** (*gap*), el hueco que se deja entre elementos vecinos de una misma fila o cuadrícula. La separación pertenece al grupo, no a cada elemento.

Una forma de recordarlo: un cuadro colgado en una pared. El marco con su cartulina es el relleno (la cartulina aleja la imagen del marco), el hueco de pared libre alrededor es el margen y la distancia entre dos cuadros de la misma pared es la separación.

*Diagrama: **Anatomía de dos tarjetas vecinas.** Cada tarjeta de producto tiene, de afuera hacia adentro: el margen (en ámbar, por fuera del borde), el borde, el relleno (en verde, por dentro) y el contenido. Entre las dos tarjetas queda la separación (en azul). Cada nombre sale con una línea a su zona, en español y en inglés. El relleno agranda la caja; el margen y la separación la alejan de lo que tiene alrededor.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-diagrama-1))

Esta confusión cuesta pedidos mal entendidos. Si Andrea dice «dale más espacio a las tarjetas», una inteligencia artificial (*artificial intelligence*, IA) puede aumentar el relleno (la tarjeta queda más grande por dentro), el margen (la tarjeta se aleja de las vecinas) o la separación de la cuadrícula. Los tres cambios se ven distintos.

| Pedido vago | Pedido preciso |
|---|---|
| «Dale más espacio a las tarjetas» | «Aumenta el relleno de las tarjetas de producto de 16 a 24 px y deja la separación entre tarjetas igual» |
| «Que no estén tan pegadas» | «Sube la separación entre las tarjetas de producto de 16 a 24 px; no toques el relleno ni el tamaño de las tarjetas» |

> **Laboratorio interactivo: Margen y relleno**
>
> Mueve los deslizadores de margen, relleno y separación de una tarjeta de producto y mira qué parte crece, cuál es la de afuera y cuál la de adentro. Las zonas se pintan con colores distintos, y debajo aparece el pedido preciso que corresponde al cambio que hiciste.
>
> Son dos tarjetas de producto de Alimentos Ejemplo. El contenido mide siempre lo mismo (130 puntos de ancho): lo que ves crecer o encogerse es solo el espacio. Los valores son píxeles (*pixel*, px), el punto más pequeño de la pantalla.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-lab-1

### Práctica (en el navegador): Mira el margen y el relleno de una página real

Abre la página de componentes del sistema de diseño del gobierno del Reino Unido, un sitio público hecho para leerse bien, y mira cómo lo midió quien lo hizo. No escribas en ningún formulario.

1. Abre [design-system.service.gov.uk/components](https://design-system.service.gov.uk/components/) en el navegador.
2. Abre las herramientas del navegador: F12 en Windows y Linux, o Cmd + Opción + I en macOS. Pulsa el botón de seleccionar elemento (arriba a la izquierda del panel) y pasa el puntero sobre uno de los bloques de la página.
3. En el panel de estilos busca el diagrama de cajas concéntricas (suele llamarse «Computed» o «Calculado»): en Chrome y Edge la zona naranja es el margen, la franja amarilla el borde, la verde el relleno y la azul el contenido. La separación no se dibuja ahí: es el hueco entre las cajas de dos elementos vecinos.
4. Pasa el puntero sobre dos elementos vecinos y anota el margen y el relleno de cada uno en el diagrama de cajas; la separación sale de medir a ojo el hueco que queda entre los dos bordes.

**Qué observar:** los tres espacios no se mezclan: el diagrama de cajas te dice cuánto valen el margen y el relleno, y el hueco entre las cajas vecinas te dice si se separan por margen o por separación de la cuadrícula. Fíjate también en que los valores se repiten (el mismo número sale una y otra vez) y que son pocos: es la escala de la siguiente sección. No cambies nada: solo mirar.

## Espaciado y espacio en blanco: la regla de la escala de 4 u 8 puntos

El **espaciado** (*spacing*) es el conjunto de todas las distancias de una página: márgenes, rellenos y separaciones. El **espacio en blanco** (*white space*, también llamado espacio negativo) es el aire que queda sin contenido, y no es espacio perdido: es lo que le da forma a lo que sí hay. Una página «apretada» no tiene poco espacio, tiene un espaciado demasiado chico o desigual.

La regla que usan casi todos los diseñadores es elegir una **escala de espaciado** corta y no salirse de ella. Las guías de Material Design 3, de Google, mencionan unidades base de 4 y de 8 dp (*density-independent pixels*, píxeles independientes de la densidad de la pantalla). El sistema de diseño del gobierno del Reino Unido usa múltiplos de 5 px. Cambia la unidad, pero la idea es la misma: 4, 8, 12, 16, 24, 32, 48, y nunca 13 ni 19.

La escala sirve para tres cosas. Primero, la **consistencia**: dos tarjetas distintas tienen el mismo relleno porque salen de la misma escala. Segundo, la **velocidad** de decidir: nadie discute si son 17 o 18 px. Tercero, el **ritmo**: el ojo percibe que las distancias se repiten y lo lee como orden, aunque no sepa explicarlo.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea menos apretado» | «Usa una escala de espaciado de 8 px (8, 16, 24, 32, 48) en toda la página y sube el relleno de las secciones de 16 a 32 px; no cambies los tamaños de letra» |

En el tablero de Tomás el espaciado también manda: las cuatro **tarjetas de indicador** (*KPI cards*, cada una con una cifra clave) tienen la misma separación, y el espacio entre el encabezado y la primera fila es mayor que el que hay entre las tarjetas, porque son grupos distintos. Esa idea tiene nombre, la proximidad, y la vemos al final del capítulo, después de la alineación y la jerarquía visual.

## Alineación: izquierda, centro y justificado, y qué se lee mejor

La **alineación** (*alignment*) dice contra qué borde se apoyan los elementos. En el texto hay tres: a la izquierda (*left*), centrada (*center*) y justificada (*justified*, con los dos bordes rectos).

- **Izquierda:** todas las líneas empiezan en el mismo punto y el ojo vuelve siempre al mismo borde. Es la mejor para párrafos y la que se espera en español.
- **Centro:** ambos extremos son irregulares, y el ojo tiene que buscar dónde empieza cada línea. Sirve para un titular corto o un mensaje breve, no para un párrafo.
- **Justificado:** los dos bordes son rectos, pero el programa reparte el sobrante entre las palabras y quedan huecos desiguales. Las pautas de accesibilidad **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), en su criterio de presentación visual (el nivel más exigente, llamado **AAA**, *triple A*), recomiendan no justificar el texto de lectura.

Alinear no es solo el texto: es que los bordes de los elementos coincidan. Si el logo, el titular del hero y la primera tarjeta empiezan en la misma línea vertical, la página se siente ordenada; si cada uno empieza unos píxeles más adelante, se siente descuidada sin que se sepa por qué. En una tabla, el texto se alinea a la izquierda y los números a la derecha, para que las unidades queden bajo las unidades.

*Diagrama: **Tres alineaciones del mismo párrafo.** Dibujado como líneas: a la izquierda, todas empiezan en el mismo borde y terminan donde terminan (la que mejor se lee); al centro, las dos puntas son irregulares (solo para titulares cortos); a la derecha, justificado, con huecos desiguales entre palabras (evitarlo en columnas angostas).* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Pon todo más ordenado» | «Alinea a la izquierda el titular, el subtítulo y los dos botones del hero con el logo del encabezado, y alinea a la derecha los números de la columna Ventas de la tabla» |

## Jerarquía visual: tamaño, peso, color y posición para guiar la mirada

La **jerarquía visual** (*visual hierarchy*) es el orden en que el ojo recorre una página, y se decide con cuatro palancas:

1. **Tamaño:** lo grande se ve primero.
2. **Peso** (*weight*): la letra en negrita pesa más que la delgada.
3. **Color y contraste** (*contrast*): lo que contrasta con el fondo, como un botón con el **color de acento** (*accent color*, el color vivo que se reserva para llamar la atención) sobre un fondo crema, salta a la vista.
4. **Posición:** se mira primero arriba y a la izquierda (el capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) explica los patrones de lectura en F y en Z).

Es lo que hay detrás de los tres pedidos vagos de Andrea. «Pon eso de arriba más grande» pide una palanca (tamaño) sin decir sobre qué elemento. «Que el botón resalte más» pide otra (color y contraste) sin decir cuánto. Y «que se vea más moderno» es una mezcla de las cuatro que nadie sabría repetir. Cuando todo pesa igual, la página parece plana, y la mirada no sabe dónde empezar. Cuando todo grita, tampoco: si todo está en negrita y en color, nada destaca. La jerarquía se logra con **contraste entre lo importante y lo secundario**: pocos elementos fuertes y muchos discretos.

El ejemplo más claro es el tablero de Tomás. Las cuatro tarjetas de indicador (Ventas del mes, Pedidos, Clientes activos, Margen bruto) tienen el mismo tamaño y a primera vista valen lo mismo, pero Valeria Saavedra, la directora financiera, siempre busca la primera. Si esa cifra es más grande y lleva el color de acento, se encuentra en tres segundos. Si todas son iguales y además una barra lateral oscura atrae la mirada, la cifra que importa se pierde.

*Diagrama: **El mismo tablero con jerarquía plana y con jerarquía clara.** A la izquierda, el título y los cuatro indicadores del mismo tamaño y peso: nada guía la mirada. A la derecha, un título más grande y en negrita y el indicador «Ventas del mes» más grande y con el color de acento; los otros tres, más pequeños. Abajo, las cuatro palancas: tamaño, peso, color y contraste, y posición.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Pon eso de arriba más grande» | «Aumenta el titular del hero de 40 a 48 px y deja el subtítulo igual» |
| «Que el dato importante se vea» | «En el tablero, sube la cifra de la tarjeta Ventas del mes de 26 a 36 px, ponla en el color de acento y deja las otras tres tarjetas como están» |

> **Laboratorio interactivo: Jerarquía en tres segundos**
>
> Mira el tablero de ventas de Tomás durante tres segundos y marca qué viste primero. Después cambia el tamaño del título, el de las cifras y el de «Ventas del mes», el peso y el color de acento, hasta que lo primero que mira el ojo sea la cifra que importa. Los números rojos que aparecen al responder son el orden de lectura de una simulación sencilla.
>
> Pulsa «Mirar 3 segundos»: el tablero se verá tres segundos y se desenfocará. Luego marca lo primero que miraste.
>
> En un marco angosto (celular) el tablero cambia a su versión de celular: una columna, indicadores en 2×2 y sin el gráfico, que se vería ilegible. El orden «según la mirada» es una simulación sencilla: suma el tamaño, el peso, el contraste y la posición de cada zona. No sustituye una prueba con personas, pero muestra por qué una barra lateral oscura puede ganarle a la cifra que importa.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-lab-3

## Proximidad y agrupación: lo que está cerca se lee como relacionado

La última regla es la más poderosa: **lo que está cerca se lee como relacionado**. Se llama **proximidad** (*proximity*), y es uno de los principios de la psicología de la Gestalt, la escuela que estudió cómo el cerebro agrupa lo que ve. Si dos cosas están cerca, la mirada las junta; si están lejos, las separa. No hace falta una línea ni una caja.

En una tarjeta de producto, el nombre, la presentación y el precio van cerca entre sí y lejos del siguiente producto. Si el espacio fuera el mismo entre todas las líneas, no se sabría de qué producto es cada precio. Para agrupar basta con una regla: **el espacio dentro de un grupo es menor que el espacio entre grupos**. Es la razón por la que la separación de una cuadrícula suele ser menor que el espacio entre secciones, y por la que una sección tiene más aire arriba que el que hay entre su título y su contenido.

*Diagrama: **Proximidad y escala de espaciado.** A la izquierda, así no: seis líneas con la misma distancia entre sí, y no se sabe qué precio es de qué producto. A la derecha, así sí: 8 puntos dentro de cada producto y 32 entre productos, y se ven dos grupos. Abajo, la escala de espaciado con cuadrados de 4, 8, 12, 16, 24, 32 y 48 puntos.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html#09-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Se ve todo mezclado» | «Reduce la separación entre el nombre, la presentación y el precio de cada tarjeta a 4 px, y sube la separación entre tarjetas a 24 px» |

> **En la práctica.** Los sistemas de diseño públicos publican su escala de espaciado y su cuadrícula como parte de sus reglas: Material Design 3, el sistema del gobierno del Reino Unido y el de IBM ([Carbon](https://carbondesignsystem.com/elements/spacing/overview/)) tienen una página dedicada al espaciado, con la lista de valores permitidos. Así, cuando un equipo pide «separación mediana», todos hablan de la misma distancia. El capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica cómo estos valores con nombre se vuelven **tokens** (*design tokens*).

Reunido todo: la cuadrícula decide dónde cabe cada cosa, el espaciado cuánto aire lleva, la alineación contra qué borde se apoya y la jerarquía qué se ve primero. Con estas cuatro palabras, el pedido «que se vea más profesional» se convierte en una lista de cambios que la IA puede ejecutar y Andrea puede revisar.

La idea clave: **Más aire, más orden y más contraste entre lo importante y lo secundario resuelven casi todo lo que llamamos «que se vea más profesional».**

### Pruébate

- **Una tarjeta tiene el contenido pegado al borde. ¿Subes el margen o el relleno?**
  Respuesta: El relleno: es el espacio por dentro, entre el borde y el contenido. El margen alejaría la tarjeta de sus vecinas, no despegaría el contenido del borde.
- **Una fila de la cuadrícula tiene tarjetas de 5 columnas. ¿Qué pasa y cómo se arregla?**
  Respuesta: En una cuadrícula de 12 caben solo dos tarjetas de 5 columnas y sobran 2 columnas vacías. Se arregla con tarjetas de 3, 4 o 6 columnas, que dividen 12 sin sobrante.
- **¿Por qué se recomienda alinear a la izquierda un párrafo en lugar de justificarlo?**
  Respuesta: Porque al justificar, el programa reparte el espacio sobrante entre las palabras y quedan huecos desiguales; con la alineación a la izquierda todas las líneas empiezan en el mismo borde y el ojo vuelve siempre al mismo punto.
- **En el tablero de Tomás, las cuatro tarjetas de indicador son iguales y no se encuentra la cifra que importa. ¿Qué palancas puedes mover?**
  Respuesta: Tamaño (cifra mayor), peso (negrita), color y contraste (color de acento) y posición (la primera de la izquierda), solo en la tarjeta que decide.
- **¿Qué principio explica que el precio se lea como parte de su producto y no del siguiente?**
  Respuesta: La proximidad: lo que está cerca se lee como relacionado, y por eso el espacio dentro de un grupo debe ser menor que el espacio entre grupos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las **leyes de la Gestalt** y cuáles, además de la proximidad, se usan al diseñar una página?
   Pista: busca «leyes de la Gestalt diseño de interfaces».
2. ¿Qué es el **ritmo vertical** (*vertical rhythm*) en tipografía y por qué usa una unidad base?
   Pista: busca «vertical rhythm baseline grid».
3. ¿Qué es la **proporción áurea** y por qué los diseñadores discuten si de verdad se aplica a las interfaces?
   Pista: busca «golden ratio design myth».
4. ¿Qué es la **regla de los tercios** y en qué se parece y en qué se distingue de una cuadrícula de 12 columnas?
   Pista: busca «rule of thirds layout».

### Para saber más

- [Sistema de diseño del gobierno del Reino Unido: escala de espaciado (inglés)](https://design-system.service.gov.uk/styles/spacing/) · referencia
- [Material Design 3: espaciado y cuadrículas (inglés)](https://m3.material.io/foundations/layout/understanding-layout/spacing) · referencia
- [Leyes de la Gestalt (Wikipedia)](https://es.wikipedia.org/wiki/Leyes_de_la_Gestalt) · lectura
- [Carbon (IBM): espaciado (inglés)](https://carbondesignsystem.com/elements/spacing/overview/) · referencia
- [WCAG 2.2: presentación visual (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html) · norma
