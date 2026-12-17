---
titulo: "Las reglas de una buena interfaz: jerarquía, orden, un solo desplazamiento, espacio y palabras claras"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las reglas de una buena interfaz: jerarquía, orden, un solo desplazamiento, espacio y palabras claras

*Cuando Andrea Salas pide «pon eso de arriba más grande» y «que el botón resalte más», pide, sin saberlo, dos reglas de buena interfaz. Este capítulo las nombra todas: la jerarquía tipográfica, lo que se lee primero, el desplazamiento único, el espacio, las palabras sin ambigüedad. Al final queda una lista corta, «las reglas de la casa para la inteligencia artificial (IA)», que puedes pegar al inicio de cada pedido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, le pasó a una **inteligencia artificial** (*artificial intelligence*, IA) su pedido «que se vea más moderno». La página volvió con una letra elegante pero diminuta, un menú que se desliza de lado y tres botones del mismo color. Era moderna, sí, y nadie sabía por dónde empezar. Tomás Quintero, el analista que cuida el **tablero** (*dashboard*) de ventas, le dijo algo que cambió su forma de pedir: «Moderno no es una regla. Hay reglas que no dependen de la moda, y se pueden exigir».

Este capítulo reúne esas reglas. Las anteriores te enseñaron a **nombrar** las partes de una página (el [capítulo 2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) las ordena y el [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) explica el espacio). Aquí aprendes a **juzgarlas**: cuándo una página está bien hecha y cómo pedirle a la IA que no la estropee. Todo se ilustra con la web de Alimentos Ejemplo y con el tablero de Tomás.

## La señalización de un aeropuerto: nadie la lee entera, y aun así todos encuentran su puerta

Entras a un aeropuerto que no conoces. No lees todos los carteles: buscas con la vista tu vuelo, sigues una flecha, te fijas en el número grande y llegas. Funciona porque quien diseñó la señalización decidió **qué se ve primero**, **dónde se pone cada cosa**, **cuánto espacio la separa de las demás** y **qué palabra se usa siempre** («Salidas», nunca «Partidas» en un cartel y «Embarque» en el siguiente). Nadie tuvo que explicarte nada.

> **Imagínalo así.** Una página bien hecha es un aeropuerto bien señalizado: el usuario no la lee, la escanea. Si en tres segundos encuentra el cartel grande (el titular), la flecha (el botón de la acción más importante) y su puerta (lo que vino a hacer), la interfaz funciona. Si tiene que detenerse a descifrarla, la señalización falló, aunque cada cartel por separado sea bonito.

Una **interfaz** (*user interface*, UI) buena se entiende sin manual. Que se entienda es lo que llamamos **experiencia de usuario** (*user experience*, UX) buena. Las cinco ideas del capítulo son las que decide el aeropuerto: jerarquía, orden de lectura, un solo desplazamiento, espacio y palabras claras. Si una IA las respeta, la página se parece menos a una ocurrencia y más a un trabajo profesional.

## Jerarquía visual y jerarquía tipográfica: pocos tamaños bien escalonados

La **jerarquía visual** (*visual hierarchy*) es el orden en que el ojo ve las cosas: lo más grande, oscuro o contrastado se ve antes. La **jerarquía tipográfica** (*type hierarchy*) es la parte de esa jerarquía que se logra solo con las letras: el **tamaño** (*size*), el **peso** (*weight*) y el color del texto. En la web de Alimentos Ejemplo hay cinco tamaños: el titular del **hero** (*hero*, la sección grande bajo el encabezado: «Del campo a tu mesa, sin atajos»), el título de sección («Productos destacados»), el subtítulo del hero, el texto normal y la nota pequeña («caja de 24 × 500 g»). En el hero hay además dos botones: el **botón principal** (*primary button*), el de la acción más importante, «Ver productos», y el **botón secundario** (*secondary button*), «Conoce nuestras recetas».

La **escala tipográfica** (*type scale*) es la lista de tamaños permitidos. La de la maqueta es corta: cinco tamaños, 40, 28, 18, 16 y 13 **píxeles** (*pixels*, px; un píxel es el punto más pequeño de la pantalla). Lo importante es que **cada escalón se nota**: si el titular mide 20 px y el texto 16, el ojo no distingue cuál manda y todo parece igual de importante. El capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) explica cómo se construye la escala; aquí basta con una regla práctica del curso: los tamaños son pocos (los cinco de la maqueta) y el salto entre los niveles que compiten por la atención, el titular, el título y el texto, debe verse a simple vista. El subtítulo de 18 px se separa del texto de 16 por su lugar y su color gris, no solo por el tamaño. Además, **no más de dos familias de letra** (*font family*): una para los títulos y otra para el texto, o una sola.

*Diagrama: **Jerarquía plana contra jerarquía escalonada.** A la izquierda, «así no»: el hero de Alimentos Ejemplo con el titular, el subtítulo y el texto casi del mismo tamaño y peso, y tres tipos de letra mezclados; el ojo no sabe dónde empezar. A la derecha, «así sí»: titular de 40 px en negrita, subtítulo de 18 px, texto de 16 px y nota de 13 px, con una sola familia de letra. Los números muestran el orden de lectura que produce cada versión.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-diagrama-1))

Aquí vive el pedido de Andrea que dice «pon eso de arriba más grande». «Más grande» ayuda solo si se dice **cuál nivel** y **cuánto**. Y a veces el problema no es el tamaño sino que los niveles vecinos se parecen.

| Pedido vago | Pedido preciso |
|---|---|
| «Pon eso de arriba más grande» | «Aumenta el titular del hero de 40 a 48 px, déjalo en negrita y deja el subtítulo igual en 18 px» |
| «Que se vea más profesional» | «Usa una sola familia de letra y solo tres tamaños: 40 px para el titular, 18 px para el subtítulo y 16 px para el texto» |

> **Laboratorio interactivo: Escala tipográfica**
>
> Mueve el tamaño del titular, del subtítulo y del texto, o prueba los tres ajustes de ejemplo. El laboratorio mide cuántas veces es más grande cada nivel que el siguiente y te dice si se distinguen o si todo parece igual de importante. Después cambia las familias de letra: con más de dos, la página empieza a parecer un cartel de feria.
>
> El hero es el de Alimentos Ejemplo, una empresa inventada. Los umbrales del laboratorio son la regla práctica del curso, no una norma: un nivel se distingue del siguiente cuando es al menos 1,25 veces mayor, y se nota poco entre 1,1 y 1,25.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-lab-2

### Práctica (en el navegador): La prueba de entrecerrar los ojos

Abre en el navegador una página pública (por ejemplo `https://www.gov.uk/` o la portada de Wikipedia en español), sin iniciar sesión ni escribir nada. Aléjate de la pantalla o entrecierra los ojos hasta que el texto se vea borroso.

1. Anota las tres primeras cosas que notas (no las que debería ver, sino las que ves).
2. Fíjate en qué parte de la pantalla están: arriba a la izquierda, arriba a la derecha, el centro.
3. Cuenta cuántos niveles de tamaño distingues entre el titular, los títulos y el texto.
4. Repite con la web de una empresa que conozcas.

**Qué observar:** si lo primero que notas es lo que la página quería que notaras (el nombre, la acción principal) o es otra cosa (una imagen, un aviso). Si distingues tres o cuatro niveles claros, la jerarquía funciona; si todo es del mismo gris, es plana. Es la prueba más barata para revisar el resultado de una IA antes de la lista de comprobación del capítulo 16.

## Lo más relevante, primero: cómo se recorre una pantalla

Los ojos no leen una página como un libro. Un estudio de seguimiento ocular del Nielsen Norman Group (**NN/g**, una consultora de usabilidad) publicado en 2006, con 232 usuarios, mostró que en páginas con mucho texto la gente recorre una **F**: lee una línea de arriba hacia el lado derecho, baja un poco y lee otra línea más corta, y después recorre el borde izquierdo hacia abajo. El propio estudio advierte que esa F aparece sobre todo cuando el contenido está mal estructurado. Para las páginas más visuales, con pocas palabras, los diseñadores usan una regla práctica, la **Z**: del logo a las acciones de arriba a la derecha, en diagonal hasta abajo a la izquierda y de nuevo a la derecha, hasta cerrar en el botón principal. La Z es una convención de diseño, no un resultado de ese estudio. Ninguna de las dos es una ley física, son tendencias de gente que escanea, y por eso sirven para decidir **dónde poner cada cosa**.

De ahí salen cuatro hábitos:

1. **Lo que decide, arriba y a la izquierda.** El logo, el titular y lo que explica qué es la página. Quien lee de izquierda a derecha empieza ahí.
2. **Arriba a la derecha, las acciones y el menú del usuario.** El carrito con su **insignia** (*badge*, el numerito pegado), «Ingresar» y el **avatar** (*avatar*, el círculo con las iniciales o la foto de la persona). Es donde el ojo los busca en casi todos los sitios, y por eso en la web de Alimentos Ejemplo el carrito está en la esquina derecha del encabezado.
3. **El botón principal, donde el ojo cierra el recorrido.** En un hero de solo texto, a la izquierda, justo bajo el titular («Ver productos»); en una página con la imagen a la derecha, como la de Alimentos Ejemplo, el ojo cierra la Z en ese mismo botón, que queda bajo el titular y frente a la imagen; en un formulario, abajo a la derecha de lo que se llena.
4. **En un tablero, los datos clave en la primera fila.** En el tablero de Tomás, las cuatro **tarjetas de indicador** (*KPI cards*, recuadros con una cifra grande: Ventas del mes, Pedidos, Clientes activos y Margen bruto) van arriba, antes del gráfico y de la tabla. Quien abre el tablero un lunes quiere un número antes que una explicación.

*Diagrama: **Dónde mira el ojo en la web de Alimentos Ejemplo.** La página de inicio dibujada con tres capas de información: el recorrido en F (flechas numeradas por las líneas del titular y por el borde izquierdo), el recorrido en Z para las partes visuales y las zonas rotuladas: arriba a la izquierda, logo y titular («lo que decide»); arriba a la derecha, buscador, carrito y «Ingresar» («acciones y menú del usuario»); abajo del titular, el botón principal («donde el ojo termina»). A la derecha, el tablero de Tomás con sus cuatro tarjetas en la primera fila.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-diagrama-2))

Hay una razón más profunda, la **ley de Fitts** (*Fitts's law*, Paul Fitts, 1954): el tiempo para alcanzar un objetivo con el puntero o con el dedo crece con la distancia y baja cuando el objetivo es grande. Por eso el botón principal es grande y está cerca del texto que lo explica, y por eso los botones diminutos arrinconados dan tantas equivocaciones.

> **Laboratorio interactivo: ¿Dónde mira primero?**
>
> Es el tablero de ventas de Tomás. Elige la pregunta que alguien se hace el lunes («¿cuánto se vendió?», «¿cómo está el margen?») y mueve las tarjetas con los botones: sube la que decide a la primera posición, o pon el gráfico antes que las tarjetas. El laboratorio numera el recorrido de lectura y estima cuántos elementos hay que mirar antes de encontrar la respuesta. La estimación es didáctica, no una medición.
>
> Es el tablero de ventas de Tomás Quintero, analista de Alimentos Ejemplo (empresa inventada). Los números en círculo son el orden en que se recorre la pantalla: por filas, de izquierda a derecha y de arriba abajo, como en el patrón en F. Los segundos son una estimación didáctica (0,7 s por tarjeta, 2,5 s por gráfico, 3,5 s por tabla, y 1,5 s más si hay que desplazarse); no son una medición. Las cifras son las del tablero del curso, en noviembre de 2026.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-lab-3

| Pedido vago | Pedido preciso |
|---|---|
| «Que el tablero se entienda mejor» | «Pon las cuatro tarjetas de indicador en la primera fila, con Ventas del mes arriba a la izquierda, y el gráfico de líneas debajo; la tabla queda igual» |
| «Mueve el carrito a un lugar más visible» | «Deja el carrito con su insignia arriba a la derecha del encabezado, junto a Ingresar, y no cambies la barra de navegación» |

## Un solo desplazamiento: sin desplazamiento anidado ni horizontal

El **desplazamiento** (*scroll*) vertical de toda la página es lo que la gente espera hacer: la rueda del ratón, el dedo hacia arriba. NN/g lo resume en su guía sobre el desplazamiento horizontal: el estándar dominante para recorrer contenido largo es el vertical. Las dos cosas que lo rompen son:

- **El desplazamiento anidado** (*nested scroll*): una caja con su propia barra *dentro* de una página que ya se desplaza. El dedo cae en la caja, la caja se mueve, la página no, y la persona queda «atrapada». Pasa con listas en una ventana de altura fija, con mapas incrustados y con **ventanas modales** (*modal*, las que se abren sobre la página) muy largas.
- **El desplazamiento horizontal** (*horizontal scroll*): contenido que se sale por un lado y obliga a arrastrar de lado. En el celular es peor, porque el gesto de arrastrar de lado compite con otros gestos del teléfono. Si tu tabla o tu página lo muestran, quien las lee no sabe que hay más.

La regla: **la página se desplaza en una sola dirección, hacia abajo, y con una sola barra: la de la página entera.** Lo que no cabe en el ancho se reacomoda, no se corta. Hay dos excepciones razonables, y siempre avisadas: un **carrusel** (*carousel*) con flechas y puntos visibles, y una **tabla** (*table*) realmente ancha, como la de productos más vendidos del tablero, con su propio desplazamiento horizontal y una sombra en el borde que avisa «hay más». Y para el celular existe una salida mejor: convertir cada fila de la tabla en una tarjeta apilada. Hay una tercera excepción conocida, la **lista con detalle** de una pantalla grande (capítulo [15](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html)), donde la lista y el detalle se desplazan cada uno por su lado dentro de una página que no se mueve.

*Diagrama: **Tres maneras de mostrar contenido que no cabe.** A la izquierda, dos «así no»: una caja con su propia barra de desplazamiento dentro de la página (desplazamiento anidado) y una fila de tarjetas que se sale por el borde derecho con una barra horizontal debajo. A la derecha, dos «así sí»: las tarjetas reacomodadas en dos filas dentro del ancho, y la tabla ancha del tablero con su desplazamiento horizontal avisado por una sombra y un rótulo, junto a su versión de celular, donde cada fila se vuelve una tarjeta apilada.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-diagrama-3))

### Práctica (en el navegador): Busca desplazamientos escondidos con la vista de celular

Elige un sitio público (por ejemplo `https://www.gov.uk/` o la portada de Wikipedia en español) y no escribas nada en él. Abre las herramientas del navegador con F12 en Windows y Linux o Cmd + Opción + I en macOS, y activa la vista de dispositivo (el icono de teléfono y tableta arriba a la izquierda del panel). Elige un celular de la lista o fija un ancho de 390 px.

1. Desplázate de arriba abajo con el dedo simulado (arrastra con el ratón) por toda la página inicial.
2. Intenta arrastrar de lado en la página y en cualquier tabla, carrusel o lista que veas.
3. Fíjate si el puntero cae en alguna zona que se mueve por separado mientras el resto de la página queda quieta.

**Qué observar:** si la página aparece completa a lo ancho y se mueve en un solo sentido, o si hay una franja que se desplaza de lado (¿tiene flechas o puntos que lo avisen?). Si encuentras una zona con su propio desplazamiento, esa es la que anotarías como «desplazamiento anidado» en un pedido de corrección. Si no encuentras ninguna, mejor: es lo normal en sitios bien hechos. Los resultados dependen del sitio y de la fecha, que cambian.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea bien en el celular» | «Quita el desplazamiento horizontal de la sección Productos destacados: en 390 px muestra las tarjetas en dos columnas dentro del ancho y deja el resto igual» |
| «Haz que la lista de pedidos se vea completa» | «Elimina la altura fija y el desplazamiento propio de la lista de pedidos del tablero: que se desplace con la página» |

## Espaciado suficiente y agrupación: espacio en blanco, proximidad y áreas táctiles

El **espacio en blanco** (*white space*) es el vacío entre las cosas. No es un desperdicio: es lo que separa los grupos. La regla de la **proximidad** (*proximity*) dice que lo que está cerca se lee como grupo, y lo que está lejos se lee como otra cosa. Por eso, en una tarjeta de producto, el nombre, la presentación («caja de 24 × 500 g») y el precio están juntos, y el botón «Agregar al carrito» va un poco más abajo. Y por eso la **separación** (*gap*) *entre* tarjetas debe ser mayor que el **relleno** (*padding*) *dentro* de cada una: así se nota dónde termina una y empieza la siguiente. El capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) es el dueño de esos términos; aquí interesa la consecuencia: un espaciado apretado hace que todo parezca una masa y que se toque lo que no se quería.

El mismo criterio vale para el dedo. Un **área táctil** (*touch target*) es la zona que responde al toque. Si es muy chica o está pegada a otra, se toca la equivocada. Las pautas de accesibilidad **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web) 2.2 piden al menos 24 × 24 píxeles para el área táctil ([criterio 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)), y su nivel más exigente, 44 × 44. Las medidas y sus excepciones las explica el capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html). Aquí la regla práctica es: **botones del tamaño de un dedo y con aire entre ellos**, sobre todo los **botones de icono** (*icon button*, los que llevan solo un dibujo, como el carrito).

*Diagrama: **Espaciado apretado contra espaciado suficiente.** La misma sección «Productos destacados» dos veces. A la izquierda, «así no»: tarjetas pegadas, textos sin aire y dos botones de icono tan juntos que el dedo cubre los dos. A la derecha, «así sí»: la separación entre tarjetas mayor que el relleno interior, el nombre y el precio agrupados, el botón separado del grupo y los botones de icono con espacio entre ellos. Debajo, la huella de un dedo sobre cada versión muestra qué botón se toca.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-diagrama-4))

> **Laboratorio interactivo: Detector de malas prácticas**
>
> Activa en la página de Alimentos Ejemplo un desplazamiento anidado, un desplazamiento horizontal, un espaciado apretado o una jerarquía plana, solos o juntos. La página muestra el defecto, la lectura te dice cómo se llama en español y en inglés, por qué molesta y el pedido preciso que lo arregla. Es el vocabulario para reconocer lo que sale mal en el resultado de una IA.
>
> Es la página de inicio de Alimentos Ejemplo, una empresa inventada, recortada a la parte que muestra los defectos. Las barras del desplazamiento anidado y horizontal están dibujadas: el laboratorio no desplaza nada de verdad, para no atraparte a ti con el defecto que estudia.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-lab-1

| Pedido vago | Pedido preciso |
|---|---|
| «Se ve apretado» | «Sube la separación entre las tarjetas de Productos destacados de 8 a 24 px y deja el relleno interior de cada tarjeta en 16 px» |
| «Los botones son difíciles de tocar» | «Haz que los botones de icono del encabezado midan al menos 44 × 44 px de área táctil y deja 8 px de separación entre ellos» |

## Intuitivo quiere decir conocido: convenciones, consistencia y señales de uso

Cuando se dice que una interfaz es «intuitiva» casi nunca se habla de intuición. Se habla de que **ya la conocías**. Un carrito de compras arriba a la derecha, un logo arriba a la izquierda que lleva al inicio, una lupa que abre el buscador: son **convenciones** (*conventions*), costumbres aprendidas en otros sitios. Una IA que las respeta produce páginas que nadie tiene que estudiar. Una IA que «innova» pone el carrito abajo a la izquierda y obliga a explicar.

Dos ideas más completan la lista:

- **Consistencia** (*consistency*): lo igual se ve igual y se llama igual. Todos los botones principales de Alimentos Ejemplo son verdes con letras crema y tienen el mismo redondeo; si uno fuera rojo y cuadrado, parecería otra función. Es lo que garantiza un **sistema de diseño** (*design system*), tema del capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html).
- **Señal de uso** (*affordance*): la apariencia que dice qué se puede hacer con algo. Un botón con relieve o color se ve «tocable»; un texto gris sin subrayado parece un rótulo. Un **botón fantasma** (*ghost button*), como el «Ingresar» del encabezado, es tocable pero discreto, por eso se reserva para lo secundario.

Para revisar todo esto con una lista conocida existen las **heurísticas de Nielsen** (*Nielsen's usability heuristics*), diez principios que el investigador Jakob Nielsen publicó en 1994 y que NN/g mantiene vigentes. Entre ellas: mostrar el estado del sistema (el botón «Agregar al carrito» debe avisar que lo agregó), usar el lenguaje del usuario y no el de la empresa, dar control y libertad (poder deshacer), seguir convenciones y mantener consistencia, prevenir errores, preferir reconocer a recordar, y ayudar a entender y arreglar los errores. No hace falta memorizarlas: sirven como lista de control para revisar lo que la IA produjo. La teoría completa de la usabilidad está en el curso [«Interacción humano-computador»](https://aaramirez.github.io/interaccion-humano-computador/).

> **En la práctica.** Los sistemas de diseño que publican las grandes empresas y los gobiernos, como **Material Design 3** y el **GOV.UK Design System**, existen precisamente para que las convenciones no se reinventen en cada pantalla: documentan cómo se ve y cómo se llama cada botón, cada campo y cada aviso. Cuando le pides a una IA «usa el estilo de Material» o «sigue el sistema de diseño de la empresa», le estás pidiendo todas las convenciones a la vez, con los nombres que ya conoces. El capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) lo desarrolla.

## Vocabulario sin ambigüedad: el microtexto, los botones con verbo y un término por concepto

El **microtexto** (*microcopy*) son los textos chicos de la interfaz: lo que dice un botón, un aviso, un campo. Es lo que más se descuida y lo que más confunde. Tres reglas lo cuidan.

**Botones con verbo.** Un botón debe decir **qué va a pasar**, no solo que algo va a pasar. «Aceptar» no dice nada: ¿acepto qué? «Guardar cambios», «Descartar cambios» o «Seguir editando» sí. En una ventana que pregunta «¿Salir sin guardar?», los botones «Aceptar» y «Cancelar» son una trampa, porque «Cancelar» puede significar cancelar la salida o cancelar los cambios. Y hay que dejar claro cuál es el botón principal y cuál el secundario, como en el hero: «Ver productos» y «Conoce nuestras recetas».

**Un solo término por concepto.** Si en la barra de navegación dice «Productos», en el pie de página «Catálogo» y en el correo «Artículos», una persona se pregunta si son lo mismo. El curso entero practica esta regla: una cosa, un nombre. En la web, el «carrito» no se vuelve «cesta» ni «bolsa» en otra pantalla.

**Errores que dicen qué hacer.** «Error 400» es una frase para quien programó la página. «Falta la arroba en el correo. Escríbelo así: nombre@correo.test» le dice a quien lo escribió qué hacer. Ese es el sentido de la heurística de Nielsen sobre ayudar a reconocer, diagnosticar y recuperarse de los errores; NN/g tiene una guía sobre cómo escribir [mensajes de error](https://www.nngroup.com/articles/error-message-guidelines/).

*Diagrama: **Palabras que confunden y palabras que guían.** Tres pares «así no / así sí» tomados de la web de Alimentos Ejemplo. Una ventana que pregunta «¿Salir sin guardar?» con «Aceptar» y «Cancelar» contra la misma ventana con «Descartar cambios» y «Seguir editando». El campo del boletín con el aviso «Error 400» contra «Falta la arroba en el correo. Escríbelo así: nombre@correo.test». Y tres secciones que llaman distinto al mismo concepto («Productos», «Catálogo», «Artículos») contra la versión que usa siempre «Productos».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-diagrama-5))

> **Laboratorio interactivo: Palabras que no se confunden**
>
> Elige una situación (salir de un formulario, enviar el pedido, ver un error, buscar en el menú) y alterna entre la versión ambigua y la clara. Cien personas simuladas «tocan» el botón y el laboratorio pinta de rojo las que se equivocan. Las proporciones son inventadas para ilustrar la diferencia, no vienen de un estudio.
>
> Cien personas simuladas «tocan» la pantalla: las rojas se equivocan y las verdes aciertan. Las proporciones son inventadas para ilustrar la diferencia entre una versión ambigua y una clara, no vienen de un estudio; lo que sí es real es la razón de cada confusión. La web es la de Alimentos Ejemplo, una empresa inventada.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html#14-lab-4

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón resalte más» | «Haz que Suscribirme sea el único botón principal del boletín: fondo verde, letras crema y 48 px de alto; la casilla y el campo quedan igual» |
| «Mejora los textos de los botones» | «Cambia el texto Aceptar por Guardar cambios en la ventana de perfil y Cancelar por Seguir editando; no cambies el texto de ningún otro botón» |

## Las reglas de la casa para la IA: una lista corta que se pega al inicio de cada pedido

Todo lo anterior cabe en una lista corta. Es la que Andrea pega **al inicio de cada pedido**, antes de pedir el cambio concreto, y la que usa después para revisar lo que la IA devolvió. Se llama «las reglas de la casa» porque es lo que la casa (Alimentos Ejemplo) exige a cualquier página o tablero que se haga para ella. Es la misma que retoma el capítulo [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) dentro del método del pedido preciso.

> **Las reglas de la casa para la IA** 1. **Jerarquía clara.** Un solo titular por pantalla, la escala de cinco tamaños de la maqueta (40, 28, 18, 16 y 13 px, la del capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html)), no más de dos familias de letra, y que el titular, el título y el texto se distingan entre sí. 2. **Lo importante, primero.** Lo que decide va arriba a la izquierda; las acciones y el menú del usuario, arriba a la derecha; el botón principal, donde el ojo termina el recorrido; en un tablero, los indicadores clave en la primera fila. 3. **Un solo desplazamiento.** Solo vertical y de toda la página: sin desplazamiento anidado y sin desplazamiento horizontal, salvo una tabla ancha avisada, un carrusel con flechas o la lista con detalle de una pantalla grande. 4. **Espacio suficiente.** Más separación entre grupos que dentro de cada grupo, y botones del tamaño de un dedo con aire entre ellos. 5. **Botones con verbo.** Un solo botón principal por zona (el hero, el boletín), con una acción clara («Guardar cambios», no «Aceptar»). 6. **Un término por concepto.** Cada cosa se llama igual en toda la página, y cada error dice qué pasó y qué hacer. 7. **Convenciones conocidas.** Logo arriba a la izquierda, carrito arriba a la derecha, enlaces que parecen enlaces; no inventes un patrón donde ya existe uno. 8. **Cambia solo lo pedido.** No toques nada que no se haya nombrado, y revisa el resultado en el celular antes de darlo por bueno.

A estas ocho se suma una frase del capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html): «Cumple el nivel AA de WCAG 2.2». Las reglas no sustituyen al pedido preciso (el qué, dónde y cuánto, que enseña el capítulo [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html)): lo acompañan. Funcionan porque la IA sigue las instrucciones que le das, pero rellena con su gusto lo que no dices. Las reglas llenan ese vacío con **tu** gusto, el de la casa.

La idea clave: **Una buena interfaz se entiende sin explicarla: jerarquía clara, lo importante primero, un solo desplazamiento, espacio para respirar y palabras que significan una sola cosa.**

### Pruébate

- **En el hero de Alimentos Ejemplo, el titular mide 20 px, el subtítulo 18 y el texto 16. ¿Qué problema hay y cómo lo pedirías?**
  Respuesta: El titular casi no se distingue de lo demás y todo parece igual de importante. Se pide por componente, nivel y cantidad: «Aumenta el titular del hero de 20 a 40 px y deja el subtítulo en 18 px y el texto en 16 px».
- **¿Dónde espera el ojo encontrar el carrito y el menú del usuario, y por qué importa?**
  Respuesta: Arriba a la derecha del encabezado, porque es donde se buscan las acciones en casi todos los sitios. Una convención respetada ahorra explicar.
- **La sección Productos destacados muestra sus tarjetas en una fila que se corta por el borde derecho. ¿Cómo se llama el problema y cuál es la salida?**
  Respuesta: Desplazamiento horizontal. Se reacomodan las tarjetas dentro del ancho (por ejemplo, dos columnas en el celular).
- **¿Qué botón es mejor en una ventana que pregunta «¿Salir sin guardar?»: «Aceptar» o «Descartar cambios»? ¿Por qué?**
  Respuesta: «Descartar cambios», porque dice qué va a pasar. «Aceptar» no deja claro qué se acepta.
- **El menú dice «Productos», el pie dice «Catálogo» y la tienda dice «Artículos». ¿Qué regla se rompe?**
  Respuesta: Un término por concepto: tres nombres para lo mismo hacen dudar si son tres cosas distintas.
- **¿Por qué se pega la lista de reglas al inicio de cada pedido y no solo una vez?**
  Respuesta: Porque cada pedido es nuevo para la IA, que rellena con su propio gusto lo que no se le dice. La lista pone ahí el gusto de la casa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué principios de agrupación visual de la Gestalt, además de la proximidad, existen (similitud, cierre, continuidad) y cómo se ve cada uno en una interfaz?
   Pista: busca «leyes de la Gestalt diseño de interfaces».
2. ¿Qué dice la **ley de Hick** sobre el número de opciones en un menú y cuándo conviene dividirlas?
   Pista: busca «Hick's law UX».
3. ¿Qué son los cuatro principios de diseño que se recuerdan con la sigla **CRAP** (contraste, repetición, alineación, proximidad), de la diseñadora Robin Williams?
   Pista: busca «principios CRAP Robin Williams».
4. ¿Qué es el **desplazamiento infinito** (*infinite scroll*) y por qué algunas páginas lo evitan y usan paginación?
   Pista: busca «infinite scroll vs pagination usabilidad».
5. ¿Qué es una **prueba de los cinco segundos** (*five-second test*) y cómo se hace?
   Pista: busca «five second test usability».

### Para saber más

- [NN/g: 10 heurísticas de usabilidad (inglés)](https://www.nngroup.com/articles/ten-usability-heuristics/) · referencia
- [NN/g: el patrón de lectura en F (inglés)](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/) · lectura
- [NN/g: cuidado con el desplazamiento horizontal (inglés)](https://www.nngroup.com/articles/horizontal-scrolling/) · lectura
- [NN/g: guía de mensajes de error (inglés)](https://www.nngroup.com/articles/error-message-guidelines/) · lectura
- [Leyes de UX: ley de Fitts (inglés)](https://lawsofux.com/fittss-law/) · lectura
- [WCAG 2.2: tamaño de objetivo, mínimo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · referencia
