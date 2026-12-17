---
titulo: "Página adaptable: del escritorio al celular"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Página adaptable: del escritorio al celular

*Andrea Salas aprueba la web de Alimentos Ejemplo en su computadora y se entera por un cliente de que, en el celular, el menú se sale de la pantalla. Este capítulo explica cómo una misma página cambia de forma según el ancho de la pantalla, qué nombres tienen esos cambios y cómo se pide, y se revisa, que la página se vea bien en el teléfono.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, revisó la nueva página de inicio en la computadora de su oficina y le pareció perfecta. Esa tarde un cliente le escribe: «No puedo comprar desde el celular, el menú se sale de la pantalla y los botones son diminutos». Andrea nunca la miró en un teléfono. Este capítulo da las palabras para pedir y revisar lo que pasa en pantallas chicas, y se apoya en la disposición del capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html). También sirve para el **tablero** (*dashboard*) de Tomás Quintero, que Valeria Saavedra, la directora financiera, abre a veces desde el teléfono.

## El agua y el vaso: el mismo contenido toma la forma del recipiente

Si viertes un litro de agua en un vaso alto, en un plato hondo o en una botella, siempre es un litro, pero cada recipiente le da otra forma. Una página adaptable funciona igual: el contenido (el logo del **encabezado** (*header*), el **hero** (*hero*, la franja grande de bienvenida), las cuatro **tarjetas** (*cards*) de producto, el boletín) es el mismo, y lo que cambia es **cómo se reparte** según el ancho de la pantalla.

> **Imagínalo así.** El agua es el contenido y el vaso es la pantalla. Una página mal hecha es una jarra de agua que se pone en un vaso del que no cabe: se derrama por los lados. Una página adaptable es agua que toma la forma del vaso que le toca, sin perder una gota.

En muchos negocios, buena parte de las visitas llega desde un celular (las estadísticas de la propia web de cada negocio lo dicen), y una página que se ve bien solo en la computadora deja fuera a buena parte de los clientes. Por eso «que se vea bien en el celular» no es un detalle final: es una forma de diseñar.

*Diagrama: **El mismo contenido toma la forma del recipiente.** La web de Alimentos Ejemplo en tres anchos. En el celular, el encabezado lleva el **menú hamburguesa** (*hamburger menu*, el icono de tres rayas que esconde los enlaces), el hero apila texto e imagen y las tarjetas de producto van en una columna. En la tableta aparece la **barra de navegación** (*navigation bar*, la fila de enlaces de arriba) y las tarjetas van de dos en dos. En el escritorio hay buscador y las cuatro tarjetas caben en una fila. No se quita nada: todo se reacomoda.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-diagrama-1))

## Diseño adaptable y puntos de quiebre: el ancho en que la página cambia de disposición

El **diseño adaptable** (*responsive design*), o **página adaptable**, es la práctica de hacer que una misma página se ajuste al tamaño de la pantalla. El término lo propuso Ethan Marcotte en un artículo de la revista *A List Apart*, en 2010, que lo describió con tres ingredientes: cuadrículas flexibles, imágenes flexibles y reglas que cambian la disposición según el ancho. Quien lo programa usa nombres técnicos; para pedirlo bastan dos conceptos:

- Un **punto de quiebre** (*breakpoint*) es el ancho de pantalla en el que la disposición cambia. Por ejemplo: «a menos de 600 puntos de ancho, las tarjetas van en una columna; entre 600 y 899, en dos; desde 900, en cuatro».
- Un **ancho de pantalla** (*viewport width*) es lo que mide la ventana visible, medido en puntos (en la web, en **píxeles**, *pixel*, px: el punto más pequeño de la pantalla): los celulares modernos miden en vertical entre 360 y 430 puntos aproximadamente, las tabletas unos 768 y las laptops 1.024 o más.

Cada equipo o sistema de diseño elige sus puntos de quiebre. Material Design 3, de Google, por ejemplo, reparte las pantallas en cinco «clases de tamaño de ventana»: compacta (menos de 600 dp), mediana (de 600 a 839), expandida (de 840 a 1.199), grande (de 1.200 a 1.599) y extragrande (desde 1.600), según [la guía de Android para desarrolladores](https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes). Los cortes en 600 y 900 de este capítulo son un ejemplo propio, no los de Material. Lo que importa para pedirlo es saber que **hay un ancho en el que la página cambia, y que ese ancho se nombra con un número**.

*Diagrama: **Los puntos de quiebre sobre una regla de anchos.** De 0 a 1.280 puntos, con dos puntos de quiebre en 600 y en 900. Menos de 600: disposición de celular (una columna, menú hamburguesa); de 600 a 899: tableta (dos columnas); desde 900: escritorio (cuatro columnas y buscador visible). Las marcas en 390, 768, 1.024 y 1.280 son anchos típicos de un celular, una tableta, una laptop y un monitor.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se adapte al celular» | «Haz que la página cambie de disposición en dos puntos de quiebre: a menos de 600 px, una columna y menú hamburguesa; entre 600 y 899, dos columnas; desde 900, cuatro columnas. No cambies los colores ni los textos» |

El primer laboratorio es el más visual del capítulo: arrastras el ancho y ves dónde cae cada cambio.

> **Laboratorio interactivo: Estira la página**
>
> Arrastra el ancho de la pantalla de 320 a 1.280 puntos y mira dónde caen los puntos de quiebre: cuándo las tarjetas pasan de cuatro columnas a dos y a una, cuándo el hero apila el texto y la imagen y cuándo aparece el menú hamburguesa. La regla de arriba marca la posición actual entre los dos puntos de quiebre.
>
> Los puntos de quiebre de este ejemplo (600 y 900 px) son los de una página inventada: cada equipo o sistema de diseño fija los suyos. La maqueta se muestra encogida para caber en tu pantalla, pero está calculada al ancho que marca el deslizador.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-lab-1

## Móvil primero: por qué se diseña primero para el celular

Hay dos maneras de preparar una página para ambas pantallas. La primera es diseñar la versión de escritorio completa y luego «encoger» todo para el teléfono: es lo que más se hace y lo que más sale mal, porque el celular recibe lo que sobró. La segunda, el enfoque **móvil primero** (*mobile first*), es empezar por la pantalla más chica y agregar cosas al ensanchar: es más fácil agregar espacio que quitar contenido.

La idea la propuso el diseñador [Luke Wroblewski](https://lukew.com/ff/entry.asp?933) en 2009, con tres razones: el uso del móvil crecía rápido, la pantalla chica obliga a decidir qué es lo más importante, y los teléfonos tienen capacidades (ubicación, cámara, toque con varios dedos) que el escritorio no. De ahí sale una regla fácil de pedir: **lo que no cabe en el celular probablemente no es lo más importante**.

Hay una trampa que explica por qué ayuda decirlo. Un teléfono que abre una página sin instrucciones para móvil, según la guía de web.dev de Google, la dibuja a un ancho de unos 980 puntos, como si fuera un escritorio, y la encoge para que quepa. Resultado: todo se ve, pero a un tamaño diminuto. Una inteligencia artificial (*artificial intelligence*, IA) que no sabe que quieres el celular suele producir exactamente eso.

| Pedido vago | Pedido preciso |
|---|---|
| «Hazme una página para la empresa» | «Hazme una página de inicio para Alimentos Ejemplo, diseñada primero para 360 px de ancho y luego ampliada para tableta (768) y escritorio (1.280)» |

> **Laboratorio interactivo: El pedido que olvida el celular**
>
> Compara lo que entrega una IA cuando le pides solo «una página» y cuando le pides una página con detalles para el celular. Marca, uno a uno, los cinco detalles de un pedido preciso (los 360 píxeles de ancho, el menú hamburguesa, las tarjetas en una columna, los botones de al menos 48 puntos y el cero desplazamiento horizontal) y mira qué se corrige en el teléfono de la derecha con cada uno.
>
> Cada celular muestra la misma página de Alimentos Ejemplo, solo la parte de arriba. Si el pedido no dice nada del celular, una IA suele diseñar para escritorio. La pantalla del teléfono es de 360 puntos de ancho; el lab la dibuja un poco más chica para que quepa en tu pantalla.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-lab-3

## Qué cambia entre pantallas: columnas que se apilan, menú que se esconde, tablas que se desplazan

Casi todos los cambios entre escritorio y celular son tres, y cada uno tiene nombre:

- **Columnas que se apilan.** Las columnas lado a lado pasan a una debajo de otra: las cuatro tarjetas de producto, que en el escritorio van en una fila, en el celular van una tras otra. El orden de lectura se conserva: lo que estaba arriba a la izquierda sigue estando primero.
- **Menú que se esconde.** La barra de navegación (Productos, Recetas, Nosotros, Contacto) no cabe en un teléfono: se esconde detrás de un **botón de icono** (*icon button*, un botón que es solo un dibujo) con tres rayas, el menú hamburguesa. Los enlaces siguen existiendo: solo están a un toque.
- **Tablas que se desplazan.** Una tabla con muchas columnas, como la de productos más vendidos del tablero de Tomás, no se puede apilar sin perder sentido. Es una de las pocas excepciones aceptadas al «un solo desplazamiento» (el capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) lo explica): la tabla conserva su ancho, tiene su propio **desplazamiento horizontal** (*horizontal scroll*) y se avisa con un borde difuminado o una flecha, de modo que la página en sí no se desplaza de lado.

Además cambian cosas más finas: el hero baja el titular de 40 a 32 puntos (el tamaño de celular de la escala del capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html)), las imágenes se recortan o se encogen, el buscador pasa a ser un icono y los botones se ensanchan hasta ocupar todo el ancho.

*Diagrama: **Los tres cambios típicos entre escritorio y celular.** Columnas que se apilan (las cuatro tarjetas pasan a una columna), menú que se esconde (la barra de navegación pasa a un menú hamburguesa) y tabla que se desplaza (la tabla ancha conserva su ancho y gana un desplazamiento horizontal avisado, sin que la página se desplace de lado).* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el menú no se salga en el celular» | «A menos de 600 px, reemplaza la barra de navegación del encabezado por un menú hamburguesa que abra la lista de enlaces; deja el logo y el carrito visibles» |
| «Que la tabla se vea bien en el celular» | «En el celular, deja la tabla de productos más vendidos con su ancho y dale desplazamiento horizontal con un borde difuminado que avise; no hagas que la página entera se desplace de lado» |

> **En la práctica.** Muchas plantillas de tiendas en línea nacen con estos tres comportamientos ya resueltos, y los sistemas de diseño públicos los documentan como «patrones»: Material Design 3 explica cómo reorganizar una pantalla según su clase de tamaño, y el sistema del gobierno del Reino Unido incluye ejemplos de navegación que se pliega. Cuando pides «el menú hamburguesa estándar», le estás diciendo a la IA que use una solución ya probada en lugar de inventar una.

## Áreas táctiles: el tamaño mínimo de un botón para un dedo

Con el ratón se apunta con la punta de una flecha de pocos píxeles. Con el dedo se toca con la yema, que mide más o menos un centímetro, y que además tapa lo que toca. Por eso un botón pequeño que se maneja bien con el cursor es una trampa en el celular: el toque cae en el vecino, o en ningún lado.

El **área táctil** (*touch target*) es la zona que responde al toque de un botón, un enlace o un icono. Hay cifras públicas que se pueden pedir:

- Las pautas de accesibilidad **WCAG 2.2** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web; criterio 2.5.8, nivel AA, el nivel intermedio de exigencia) piden como mínimo **24 × 24 píxeles** para cada área, con una excepción: se admite menos si hay espacio libre alrededor.
- Las [guías de accesibilidad de **Apple**](https://developer.apple.com/design/human-interface-guidelines/accessibility) recomiendan **44 × 44 puntos**.
- **Material Design**, de Google, recomienda, en su [guía de accesibilidad para Android](https://support.google.com/accessibility/android/answer/7101858), **48 × 48 dp** (*density-independent pixels*, píxeles independientes de la densidad de la pantalla).

El área táctil puede ser **mayor que lo que se ve**: un icono de 24 puntos puede tener alrededor un área invisible de 48. Eso se pide así: «el icono del carrito mide 24 puntos pero su área táctil es de 48 × 48». El tema de la accesibilidad completa está en el capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html).

*Diagrama: **Cuatro áreas táctiles, a escala tres veces mayor que la real.** 24 × 24 px (el mínimo de WCAG 2.2), 32 × 32, 44 × 44 pt (Apple) y 48 × 48 dp (Material). En cada cuadrado, el mismo círculo representa la yema del dedo: cuanto más chico el cuadrado, más fácil es tocar al vecino.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Que los botones se puedan tocar bien» | «Haz que todos los botones y enlaces del encabezado y las tarjetas tengan un área táctil de al menos 48 × 48 puntos, con 8 px de separación entre ellos; no cambies su aspecto» |

> **Laboratorio interactivo: Dedo y cursor**
>
> Toca un botón de 24, 32, 44 o 48 puntos, diez veces con cada tamaño, y compara cuántos toques aciertan con el dedo y con el cursor. El laboratorio simula el desvío natural del dedo con un pequeño error al azar en cada toque: apuntas siempre al centro, y lo que cambia es el tamaño del botón. Los resultados de cada prueba quedan en una tabla.
>
> Es una simulación: el dedo no es tan preciso como el cursor, así que el lab desvía al azar cada toque unos puntos (como el temblor y el tamaño de la yema). Apuntas al centro cada vez; lo que cambia es el tamaño del botón. Las medidas son puntos de pantalla (px en la web). Cada vez que pruebas un tamaño y una entrada, el resultado queda en la tabla.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-lab-2

## Orientación y la pantalla con muesca o con teclado abierto

Un teléfono se puede girar. En **vertical** (*portrait*) la pantalla es alta y angosta; en **horizontal** (*landscape*) es ancha y baja. La página debería funcionar en las dos: las pautas WCAG 2.2 (criterio 1.3.4, nivel AA) piden que el contenido no se limite a una sola orientación, salvo que sea esencial. En horizontal el ancho cambia, y por tanto puede cambiar la disposición: es el mismo mecanismo de los puntos de quiebre.

Hay dos situaciones más que casi nadie recuerda al pedir:

- **La muesca y los bordes** (*notch*, *safe area*): muchos teléfonos tienen una muesca o esquinas redondeadas, y el contenido debe quedar dentro del **área segura**, para que un botón no quede detrás de la cámara.
- **El teclado abierto**: al tocar un **campo de texto** (*text field*), el teclado ocupa la mitad de la pantalla y puede **tapar el campo en el que se escribe** o el botón de enviar. En el boletín de Alimentos Ejemplo («Tu correo» y «Suscribirme»), es el caso típico.

*Diagrama: **Orientación, muesca y teclado.** Un celular en vertical (una columna) y en horizontal (dos columnas, con el área segura marcada con línea punteada). A la derecha, el mismo formulario con el teclado abierto: en la versión mala, el teclado tapa el campo; en la buena, la página se desplaza para que el campo quede visible sobre el teclado.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html#10-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Que funcione bien al girar el teléfono» | «Verifica la página en vertical y en horizontal; en horizontal, deja las tarjetas en dos columnas y mantén el contenido dentro del área segura, lejos de la muesca» |
| «Que el formulario sea cómodo» | «Cuando el teclado esté abierto en el celular, desplaza la página para que el campo «Tu correo» y el botón «Suscribirme» sigan visibles» |

## Revisar en el celular: cómo comprobar el resultado antes de aprobarlo

La regla de oro del capítulo: **no se aprueba un cambio sin verlo en el celular**. Una IA puede decir «ya está adaptado» y no haberlo comprobado. Hay tres maneras de revisarlo, de menos a más fiable:

1. **El modo de dispositivo** (*device mode*) **del navegador.** Las herramientas del navegador (*DevTools*) simulan un celular en la misma ventana: eliges un modelo y la página se ve a su ancho.
2. **Achicar la ventana** del navegador de la computadora hasta que sea angosta: sirve para ver dónde caen los puntos de quiebre.
3. **Un teléfono real**, el de Andrea, el de un compañero. Es la prueba que no engaña: dedo de verdad, teclado de verdad, luz de verdad. Conviene probar al menos un iPhone y un Android.

Al revisar, hay cuatro preguntas fijas: ¿hay **desplazamiento horizontal** (la página se mueve hacia los lados)? ¿Se alcanzan todos los botones con el dedo? ¿Se lee el texto sin acercarlo? ¿Se ve el menú y se abre?

### Práctica (en el navegador): Activa la vista de celular sobre un sitio público

Vas a ver cómo se comporta una página real a distintos anchos, sin cambiar nada en ella.

1. Abre [es.wikipedia.org](https://es.wikipedia.org/) en tu navegador.
2. Abre las herramientas del navegador: F12 en Windows y Linux, o Cmd + Opción + I en macOS.
3. Pulsa el botón de «modo de dispositivo» (un icono de celular y tableta, arriba a la izquierda del panel) y elige un celular de la lista, o arrastra el borde para cambiar el ancho a mano.
4. Empieza en 1.024 px y baja el ancho poco a poco hasta unos 360 px. Anota a qué ancho cambia el menú de arriba y qué se apila.
5. Gira el modo de dispositivo (hay un icono de rotación) y mira qué cambia.

**Qué observar:** a qué ancho exacto el menú se convierte en un icono (ese es un punto de quiebre), qué cosas se apilan (columnas, imágenes), si en algún momento aparece desplazamiento horizontal y cuánto miden de alto los enlaces del menú comparados con tu dedo. Si el resultado difiere de lo que describe el capítulo, es normal: cada sitio elige sus propios puntos de quiebre.

La idea clave: **En muchos negocios, buena parte de las visitas llega desde un celular: pide el cambio para el celular y revísalo en el celular antes de dar nada por bueno.**

### Pruébate

- **¿Qué es un punto de quiebre y quién lo elige?**
  Respuesta: Es el ancho de pantalla en el que la disposición de la página cambia (por ejemplo, de cuatro columnas a dos). Lo elige el equipo o el sistema de diseño de la página; no es una cifra universal.
- **¿Por qué se recomienda diseñar «móvil primero»?**
  Respuesta: Porque es más fácil agregar espacio y contenido al ensanchar que quitarlos al encoger, y porque la pantalla chica obliga a decidir qué es lo más importante.
- **Un botón de icono mide 24 × 24 puntos y los dedos lo fallan. ¿Qué se pide?**
  Respuesta: Un área táctil de al menos 44 (Apple) o 48 (Material) puntos, aunque el dibujo siga midiendo 24, y suficiente separación con los vecinos.
- **¿Qué cambia del menú de Alimentos Ejemplo entre el escritorio y el celular?**
  Respuesta: La barra de navegación se esconde detrás del menú hamburguesa, y los enlaces (Productos, Recetas, Nosotros, Contacto) siguen existiendo detrás de un toque.
- **Un teléfono abre una página sin instrucciones para móvil. ¿Por qué todo se ve diminuto?**
  Respuesta: Porque la dibuja a un ancho de unos 980 puntos, como si fuera un escritorio, y la encoge para que quepa. Por eso el pedido debe decir que es para el celular.
- **La IA contesta «ya adapté la página al celular». ¿Cómo lo compruebas?**
  Respuesta: Con el modo de dispositivo del navegador y, mejor, con un teléfono real: buscas desplazamiento horizontal, botones tocables, texto legible y el menú abierto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **pixel ratio** (*device pixel ratio*) y por qué 1.080 píxeles físicos son 360 dp de ancho?
   Pista: busca «device pixel ratio».
2. ¿Qué son las **consultas de contenedor** (*container queries*) y en qué se diferencian de los puntos de quiebre por ancho de pantalla?
   Pista: busca «container queries responsive design».
3. ¿Qué son las **imágenes adaptables** (*responsive images*) y por qué el celular no debería descargar la foto de escritorio?
   Pista: busca «responsive images srcset».
4. ¿Qué es una **aplicación web progresiva** (*PWA*) y en qué se parece y se diferencia de una página adaptable?
   Pista: busca «progressive web app».

### Para saber más

- [web.dev: fundamentos del diseño web adaptable (inglés)](https://web.dev/articles/responsive-web-design-basics) · referencia
- [A List Apart: «Responsive Web Design», de Ethan Marcotte (inglés)](https://alistapart.com/article/responsive-web-design/) · lectura
- [WCAG 2.2: tamaño mínimo del objetivo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · norma
- [Material 3 en Android: clases de tamaño de ventana (inglés)](https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes) · referencia
- [Apple: guías de accesibilidad (inglés)](https://developer.apple.com/design/human-interface-guidelines/accessibility) · referencia
- [Luke Wroblewski: «Mobile First» (inglés)](https://lukew.com/ff/entry.asp?933) · lectura
- [Diseño web adaptable (Wikipedia)](https://es.wikipedia.org/wiki/Dise%C3%B1o_web_adaptable) · lectura
