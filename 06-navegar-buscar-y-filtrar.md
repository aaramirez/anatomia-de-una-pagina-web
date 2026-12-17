---
titulo: "Navegar, buscar y filtrar: cómo se encuentra lo que se busca"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Navegar, buscar y filtrar: cómo se encuentra lo que se busca

*Alimentos Ejemplo ya no vende cuatro productos sino doscientos, y Andrea Salas recibe quejas: «no encuentro la harina integral». Este capítulo nombra las tres maneras de encontrar algo en una tienda grande (el menú, el buscador y los filtros), las piezas de cada una, y cómo pedirlas para que la inteligencia artificial (IA) no te entregue un menú de cien enlaces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html.

Con la página de inicio de **Alimentos Ejemplo**, cuatro productos destacados alcanzaban. Pero el catálogo completo tiene **doscientos**, y **Andrea Salas**, coordinadora de mercadeo, ya recibió tres mensajes de clientes: «no encuentro la harina integral», «¿hay arvejas en lata más grande?», «no sé qué hay de postres». Le pidió a la inteligencia artificial (IA, *artificial intelligence*) «que se pueda encontrar todo más fácil» y recibió un menú con cuarenta enlaces. Hizo falta nombrar tres cosas distintas: un **menú**, un **buscador** y unos **filtros**. Este capítulo enseña cuándo sirve cada una y cómo se llama cada pieza.

Repasa, si hace falta, el [encabezado](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) (*header*) y la [barra de navegación](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) (*navigation bar*, *navbar*) del capítulo 2 y las [tarjetas](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html) (*cards*) y las [listas](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html) (*lists*) del 4: aquí se combinan.

## La biblioteca y su índice: tres maneras de encontrar un libro

Imagina que entras a una biblioteca grande a buscar un libro de cocina. Puedes hacerlo de tres maneras. Puedes **recorrer los pasillos** siguiendo los carteles («Ciencias», «Cocina», «Novela»): es lento, pero ves lo que hay y descubres cosas. Puedes **preguntarle al bibliotecario** con el título o con una idea («algo sobre pan»): es rápido si sabes qué quieres decir. O puedes ir al **fichero** de la biblioteca, el mueble con un cajón por cada característica (tema, año, idioma), y pedir «libros de cocina, publicados después de 2010, en español»: vas reduciendo el montón hasta que queda uno manejable.

> **Imagínalo así.** Las tres maneras de la biblioteca son las tres de una web. Los **carteles de los pasillos** son el **menú**: organizan todo por categorías y sirven cuando no se sabe bien qué se busca. El **bibliotecario** es el **buscador**: sirve cuando se sabe una palabra. Los **cajones del fichero** son los **filtros**: sirven cuando hay muchos resultados y hay que acotarlos por características. Ninguna sustituye a las otras. Un sitio grande necesita las tres, y se pide cada una por su nombre.

*Diagrama: **Tres maneras de encontrar algo.** Tres columnas, cada una con la escena de la biblioteca arriba y su equivalente en Alimentos Ejemplo debajo. «Recorrer los pasillos»: el menú (barra de navegación y menú desplegable), para explorar sin saber qué se busca. «Preguntarle al bibliotecario»: el buscador (*search bar*) con sugerencias, para quien tiene una palabra. «Pedir en el fichero»: los filtros (*filters*), el ordenamiento (*sort*) y los chips (*chips*), para acotar una lista larga. Debajo de cada columna, un ejemplo de frase del cliente: «¿qué venden?», «avena» y «conservas de menos de US$55».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-diagrama-1))

## Menú, submenú y menú desplegable (*dropdown menu*, *mega menu*): organizar muchos enlaces

La **barra de navegación** de la tienda tiene cuatro enlaces: Productos, Recetas, Nosotros y Contacto. Cuando una de esas entradas esconde varias, se abre un **menú desplegable** (*dropdown menu*): una lista de opciones que aparece debajo del enlace al pasar el puntero o al tocar. «Productos» despliega Cereales, Harinas, Conservas y Dulces. Si cada una de esas opciones tiene a su vez otras (Cereales: avena, granola, cereal de maíz), el nivel de adentro es un **submenú** (*submenu*).

Cuando hay muchas opciones, el menú desplegable se vuelve una lista larga y difícil de recorrer con el puntero. Para eso existe el **megamenú** (*mega menu*): un panel grande, en columnas, que muestra de una vez todas las categorías y las subcategorías, a veces con una imagen o un destacado. Nielsen Norman Group lo recomienda para sitios con muchas opciones porque [todo está a la vista](https://www.nngroup.com/articles/mega-menus-work-well/), sin desplazamiento y agrupado.

Una confusión frecuente: **menú desplegable no es lo mismo que selector**. El **menú desplegable** lleva a otras partes del sitio o ejecuta acciones. El **selector** (*select*) es un campo de formulario: una lista que se abre para elegir **un valor** (la ciudad de entrega, la cantidad). Parecen iguales, pero el primero navega y el segundo captura un dato. El capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html) trata el segundo.

Y recuerda el **menú hamburguesa** (*hamburger menu*), el **botón de icono** (*icon button*, un botón que solo tiene un dibujo) con tres rayas del capítulo [2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html): en el celular esconde la barra de navegación entera. Es la misma navegación, plegada.

*Diagrama: **Menú desplegable y megamenú.** Dos marcos de navegador. A la izquierda, la barra de navegación de Alimentos Ejemplo con «Productos» abierto: un menú desplegable con cuatro opciones (Cereales, Harinas, Conservas, Dulces); líneas con nombre apuntan a la barra de navegación, al enlace que abre el menú (con una flecha hacia abajo), al menú desplegable y a una opción. A la derecha, el mismo enlace abierto como megamenú: un panel ancho con tres columnas de categorías con sus subcategorías y una tarjeta destacada. Una frase al pie dice cuándo usar cada uno: pocas opciones o muchas.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el menú tenga más opciones» | «En la barra de navegación, convierte "Productos" en un menú desplegable que se abra al pasar el puntero y con Enter, con cuatro opciones: Cereales, Harinas, Conservas y Dulces; en el celular, que se abra al tocar. No cambies Recetas, Nosotros ni Contacto» |

## Buscador (*search bar*): el cuadro, las sugerencias y el resultado vacío

El **buscador** (*search bar*) es un **campo de texto** (*text field*) con un botón de icono de lupa. Nielsen Norman Group recomienda que en la página de inicio sea [un cuadro donde se escribe, no un enlace, y que esté arriba y visible](https://www.nngroup.com/articles/search-visible-and-simple/): quien necesita buscar no debe buscar el buscador. En Alimentos Ejemplo vive en el encabezado, entre la barra de navegación y el botón de icono del carrito.

Un buscador completo tiene tres momentos:

1. **El cuadro vacío.** Muestra un **marcador de posición** (*placeholder*) como «Buscar productos», que da la pista de qué se puede escribir. Desaparece al escribir, por eso no sustituye a nada importante (el capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html) explica el problema de usarlo como etiqueta del campo).
2. **Las sugerencias** (*suggestions*, también *autocomplete*). Mientras se escribe, una lista debajo del cuadro propone productos o búsquedas: al teclear «ave» aparece «Avena en hojuelas», «Harina de avena». Ahorra teclas y corrige errores antes de que ocurran.
3. **Los resultados, o su ausencia.** Si hay resultados, aparece una lista con un **contador** («2 resultados para "avena"»). Si no hay ninguno, aparece el **resultado vacío**: la pantalla que decide si la persona se rinde o sigue buscando.

Ese resultado vacío es un **estado vacío** (*empty state*), y es tan importante que el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) vuelve sobre él. Una buena pantalla de «sin resultados» hace tres cosas: **repite lo que se buscó** («No encontramos "avna"»), **ofrece una salida** («¿Quisiste decir "avena"?», «Mira todas las harinas») y **no deja la pantalla en blanco**. El laboratorio «Buscador que se equivoca», más abajo, compara tres pantallas distintas.

*Diagrama: **El buscador en sus tres momentos.** Tres marcos pequeños de izquierda a derecha. Primero, el cuadro vacío con su marcador de posición «Buscar productos» y el botón de icono de la lupa. Segundo, la persona ha escrito «ave» y debajo del cuadro se despliega una lista de sugerencias («Avena en hojuelas» y «Harina de avena») con la parte escrita resaltada. Tercero, la persona buscó «avna» y no hay resultados: la pantalla dice «No encontramos "avna"», sugiere «¿Quisiste decir avena?» y ofrece el enlace «Ver todos los productos». Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se pueda buscar» | «Agrega un buscador en el encabezado, entre la barra de navegación y el icono del carrito, con el marcador "Buscar productos" y sugerencias de hasta cinco productos mientras se escribe. Si no hay resultados, muestra "No encontramos «avna». ¿Quisiste decir «avena»?" y un enlace "Ver todos los productos". No cambies el resto del encabezado» |

> **Laboratorio interactivo: Buscador que se equivoca**
>
> Escribe una búsqueda en el buscador de Alimentos Ejemplo (prueba «avena», «avna» o «pasta»), mira las sugerencias que aparecen al escribir y, cuando no hay resultados, cambia entre tres pantallas vacías. El laboratorio marca cuál de las tres dice qué se buscó, ofrece una salida y corrige el error.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-lab-3

## Filtros (*filters*) y ordenamiento (*sort*): reducir la lista y cambiar su orden

Con doscientos productos, buscar por palabra no basta: la persona sabe que quiere «conservas, de menos de US$55», no una palabra exacta. Para eso están los **filtros** (*filters*): controles que **reducen** la lista según una característica. Se agrupan en un **panel de filtros** (*filter panel*), a la izquierda en el escritorio o detrás de un botón en el celular, y usan los componentes de formulario del capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html): **casillas** (*checkbox*) para elegir varias categorías, un **deslizador** (*slider*) o dos campos para un rango de precio, **botones de opción** (*radio button*) para una sola elección.

El **ordenamiento** (*sort*) es distinto: no quita nada, **cambia el orden** de lo que hay («menor precio», «mayor precio», «nombre de la A a la Z»). Se pone arriba de la lista, a la derecha, normalmente en un selector. Confundirlos es común: «filtrar por precio» deja menos productos; «ordenar por precio» deja los mismos, en otro orden. Y junto a ambos va el **contador de resultados** (*result count*): «3 de 12 productos». Sin él, la persona no sabe si el filtro funcionó.

Cuando los filtros dejan cero productos, la pantalla vacía de nuevo debe ayudar: decir qué filtros están activos y ofrecer «Quitar filtros». Y los filtros deberían mostrar **cuántos resultados** daría cada opción antes de elegirla, para evitar llegar a una lista vacía por sorpresa.

*Diagrama: **Anatomía de un catálogo con filtros.** El catálogo de Alimentos Ejemplo en un marco de navegador: a la izquierda, el panel de filtros con casillas de categoría y un deslizador de precio; arriba de las tarjetas, el contador «3 de 12 productos» y un selector de ordenamiento «Ordenar por: menor precio»; debajo, una fila de chips con los filtros aplicados (Cereales, Conservas y Hasta US$55) y la acción «Limpiar todo»; y una **cuadrícula** (*grid*, filas y columnas iguales) de tarjetas de producto. Líneas con nombre señalan cada una de estas piezas en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-diagrama-4))

> **Laboratorio interactivo: Catálogo con filtros**
>
> Filtra los doce productos de Alimentos Ejemplo por categoría y por precio máximo, y cámbiales el orden. Mira cómo se llaman el panel de filtros, los chips y el contador de resultados, y qué pasa cuando los filtros no dejan ningún producto.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-lab-1

| Pedido vago | Pedido preciso |
|---|---|
| «Que se pueda filtrar» | «En la página de productos, agrega un panel de filtros a la izquierda con casillas de categoría (Cereales, Harinas, Conservas, Dulces) y un deslizador de precio máximo, y arriba de las tarjetas un contador "3 de 12 productos" y un selector "Ordenar por" con menor precio, mayor precio y nombre. No cambies las tarjetas» |

## Chips (*chips*): los filtros aplicados que se ven y se quitan con una equis

Un filtro que se aplicó y no se ve es una trampa: la persona vuelve a la lista una hora después, ve pocos productos y cree que el catálogo está vacío. Por eso los filtros aplicados se muestran como **chips** (*chips*): rótulos pequeños y redondeados, uno por filtro («Conservas», «Hasta US$55»), cada uno con una **equis** para quitarlo. Están arriba de la lista, junto al contador, y suelen terminar con un **botón fantasma** (*ghost button*, sin fondo de color, solo texto o solo borde) «Limpiar todo».

No confundas el chip con otras piezas pequeñas. La **insignia** (*badge*) del capítulo [4](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html) («Nuevo», el «2» del carrito) **informa** y no se toca. El chip **se toca**: quita o selecciona. Y la **etiqueta del campo** (*label*), que veremos en el siguiente capítulo, es el texto que nombra un campo de formulario; no tiene nada que ver con los dos.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea qué filtros puse» | «Arriba de las tarjetas, muestra un chip por cada filtro aplicado, con su texto y una equis para quitarlo, y un botón fantasma "Limpiar todo" al final de la fila. El contador debe decir "3 de 12 productos". No cambies el panel de filtros» |

## Paginación (*pagination*), «cargar más» (*load more*) y desplazamiento infinito (*infinite scroll*)

Si la lista final tiene doscientos productos, no se muestran todos juntos. Hay tres maneras de repartirlos, y cada una cambia cómo se recorre la página:

- **Paginación** (*pagination*): doce productos por página, con «Anterior», números de página y «Siguiente» abajo. Cada página tiene su propia dirección. La persona sabe **dónde está** («página 3 de 17») y puede volver al mismo punto. Y el **pie de página** (*footer*, la franja del final, con el contacto y la ayuda) siempre está al alcance, al final.
- **Cargar más** (*load more*): se muestran doce y un botón «Cargar más productos» agrega otros doce debajo. La persona decide cuándo ver más, y el pie de página sigue al final, aunque se aleja con cada clic.
- **Desplazamiento infinito** (*infinite scroll*): al llegar abajo, la página agrega más productos sola. Es fluido en redes sociales, donde no se busca nada en particular. En una tienda tiene problemas: no hay un final claro, **el pie de página se escapa con cada desplazamiento** (solo aparece cuando ya se cargaron todos los productos y, en una lista que no termina, nunca llega: los enlaces de contacto y de ayuda quedan inaccesibles) y, si la persona entra a un producto y vuelve, la lista suele reiniciarse arriba. Nielsen Norman Group lo resume: el [desplazamiento infinito](https://www.nngroup.com/articles/infinite-scrolling-tips/) no es adecuado para todos los sitios y para algunos es mejor la paginación o un botón «Cargar más».

Una pista para decidir: si la gente **busca algo concreto y vuelve a la lista**, usa paginación o «Cargar más». Si **no busca nada en particular y solo mira**, el desplazamiento infinito puede servir.

*Diagrama: **Tres maneras de repartir doscientos productos.** Tres columnas con la lista de Alimentos Ejemplo y el pie de página. Paginación: doce tarjetas, la barra «Anterior 1 2 3 … 17 Siguiente» y el pie de página justo debajo, siempre alcanzable. Cargar más: doce tarjetas, un botón «Cargar más productos» y el pie debajo; tras cada clic el pie se aleja un poco. Desplazamiento infinito: tarjetas que se agregan sin parar y un pie de página dibujado lejos, con línea punteada, que nunca llega. Debajo de cada columna, una frase dice lo que ocurre al volver de un producto.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-diagrama-5))

> **Laboratorio interactivo: Paginación contra desplazamiento infinito**
>
> Recorre los doscientos productos de las tres maneras. Cuenta cuántos pasos cuesta llegar al pie de página en cada una y mira qué pasa cuando entras a un producto y vuelves.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-lab-2

| Pedido vago | Pedido preciso |
|---|---|
| «Que no cargue todos de golpe» | «Muestra 12 productos por página con paginación abajo (Anterior, números, Siguiente) y deja el pie de página siempre al final; no uses desplazamiento infinito. Al volver de un producto, que la lista quede en la misma página. No cambies las tarjetas» |

### Práctica (en el navegador): Compara cómo llaman a paginación, pestañas y avisos en distintos sistemas de diseño

Un **sistema de diseño** (*design system*) es el conjunto de piezas y reglas que una organización reutiliza para que todas sus pantallas se parezcan. Abre el catálogo público `https://component.gallery/` y entra a las páginas de «Pagination» (`https://component.gallery/components/pagination/`), «Tabs» (`https://component.gallery/components/tabs/`) y «Toast» (`https://component.gallery/components/toast/`). No hay registro ni formularios.

1. En «Pagination», busca la sección «Name distribution» (distribución de nombres) y la lista de ejemplos, y anota los nombres distintos que le da cada sistema de diseño al componente.
2. Haz lo mismo en «Tabs» y en «Toast».
3. Abre el ejemplo de dos sistemas distintos y compara cuántos números de página muestra cada uno y si tiene «Anterior» y «Siguiente».

**Qué observar:** el mismo componente tiene varios nombres según el sistema: la página de «Toast» lista varios nombres alternativos, y la de «Tabs» indica que también se conoce como *tabbed interface*. Por eso conviene pedirle a la IA el nombre más usado y, si hace falta, el del sistema de diseño que quieres imitar. Fíjate también en que el comportamiento (anterior, siguiente, números) casi no cambia: lo que cambia es el aspecto.

## Indicador de pasos (*stepper*) y barra de progreso (*progress bar*): decir dónde está el usuario en un proceso

Cuando una tarea tiene varios pasos (el **proceso de pago**, *checkout*, con envío, pago y confirmación), la persona necesita saber **dónde está, cuánto falta y si puede volver**. Hay dos piezas:

- El **indicador de pasos** (*stepper*) muestra los pasos con nombre, en una fila: «1 Envío, 2 Pago, 3 Confirmación». Marca el paso actual (resaltado), los **hechos** (con una marca de verificación) y los **pendientes** (apagados). Sirve cuando los pasos son pocos y con nombre.
- La **barra de progreso** (*progress bar*) muestra **cuánto** se ha avanzado, como una barra que se llena. Sirve cuando se sabe el total pero los pasos no tienen nombre (una carga de archivo, un formulario largo) o cuando el proceso es una espera.

No lo confundas con la **rueda de espera** (*spinner*), el círculo que gira en los estados de **cargando** (*loading*), que veremos en el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html). Para una espera corta, Nielsen Norman Group recomienda una [animación en bucle](https://www.nngroup.com/articles/progress-indicators/) solo para esperas de entre 2 y 10 segundos, y una barra con porcentaje para las de 10 segundos o más. Y un detalle de accesibilidad: el paso actual **no puede distinguirse solo por el color**; lleva también un número o una marca (el capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) explica por qué).

*Diagrama: **Indicador de pasos y barra de progreso.** Arriba, un indicador de pasos de Alimentos Ejemplo con tres pasos: «Envío» con una marca de verificación (hecho), «Pago» resaltado (actual) y «Confirmación» apagado (pendiente); cada estado con su nombre en español y en inglés. Debajo, una barra de progreso al 66 % con el texto «Paso 2 de 3». Al final, una comparación «Así no / Así sí»: tres círculos que solo se distinguen por el color contra tres círculos con número y marca de verificación.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html#06-diagrama-6))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea en qué paso voy» | «En el proceso de pago, muestra arriba un indicador de pasos con tres pasos con nombre (Envío, Pago, Confirmación), el actual resaltado con su número y los anteriores con una marca de verificación; no lo distingas solo con color. Debajo, el texto "Paso 2 de 3". No cambies el formulario» |

> **Un caso real.** Un operador de comercio en línea de la región tenía un catálogo grande con desplazamiento infinito. Los clientes se quejaban de que «no se podía llegar al final» y el área de atención recibía llamadas porque el teléfono y el correo, en el pie de página, no se alcanzaban. El equipo pidió el cambio con el nombre de las piezas: «paginación de 24 productos por página, con el pie de página siempre al final, y chips para los filtros aplicados». Nadie tuvo que explicar qué era un «catálogo que se pueda recorrer»: bastó el vocabulario.

> **En la práctica.** El catálogo `component.gallery` reúne ejemplos reales de cada una de estas piezas, con los nombres que usa cada sistema de diseño. Los patrones de navegación y de búsqueda de [Material Design 3](https://m3.material.io/components) y del [sistema de diseño del gobierno del Reino Unido](https://design-system.service.gov.uk/components/pagination/) incluyen su documentación de cuándo usarlos. Una IA conoce estos nombres: pedirle «una paginación como la de GOV.UK» le da un modelo completo, con su comportamiento y sus textos. El capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica cómo aprovechar los sistemas de diseño en los pedidos.

Andrea ya sabe pedir las tres maneras de encontrar: «un menú desplegable para Productos, un buscador con sugerencias y un panel de filtros con chips». El siguiente capítulo ([7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html)) entra a las piezas que usan los filtros y el buscador por dentro: los campos, las casillas y los selectores.

La idea clave: **El usuario no recorre el sitio, lo consulta: un buen buscador y buenos filtros valen más que un menú con cien enlaces.**

### Pruébate

- **¿En qué se diferencian filtrar y ordenar una lista de productos?**
  Respuesta: Filtrar quita productos que no cumplen una característica (menos productos); ordenar deja los mismos productos en otro orden.
- **¿Cuál es la diferencia entre un menú desplegable y un selector?**
  Respuesta: El menú desplegable navega a otras partes del sitio o ejecuta una acción; el selector es un campo de formulario donde se elige un valor.
- **Una tienda con desplazamiento infinito recibe quejas de que no se encuentra el teléfono de contacto. ¿Cuál es la causa y qué se pide en su lugar?**
  Respuesta: El pie de página casi nunca se alcanza porque la lista sigue creciendo cuando se baja; se pide paginación (o «Cargar más») con el pie de página siempre al final.
- **¿Qué tres cosas debe hacer una buena pantalla de «sin resultados»?**
  Respuesta: Repetir lo que se buscó, ofrecer una salida (corrección, categorías o «Ver todos») y no dejar la pantalla en blanco.
- **¿En qué se diferencian un chip y una insignia?**
  Respuesta: El chip se toca (quita o selecciona un filtro) y la insignia solo informa («Nuevo», el número del carrito).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **búsqueda por facetas** (*faceted search*) y en qué se diferencia de un filtro simple?
   Pista: busca «faceted search ecommerce».
2. ¿Qué es la **arquitectura de la información** (*information architecture*) y qué tiene que ver con cómo se organiza un menú?
   Pista: busca «information architecture menú categorías».
3. ¿Qué es una **ordenación por relevancia** y cómo decide un buscador cuál resultado va primero?
   Pista: busca «relevance ranking search».
4. ¿Qué es la **tolerancia a errores de escritura** (*fuzzy search*) y cómo logra un buscador entender «avna»?
   Pista: busca «fuzzy search distancia de Levenshtein».

### Para saber más

- [Nielsen Norman Group: megamenús funcionan bien (inglés)](https://www.nngroup.com/articles/mega-menus-work-well/) · lectura
- [Nielsen Norman Group: buscador visible y simple (inglés)](https://www.nngroup.com/articles/search-visible-and-simple/) · lectura
- [Nielsen Norman Group: desplazamiento infinito (inglés)](https://www.nngroup.com/articles/infinite-scrolling-tips/) · lectura
- [component.gallery: catálogo de componentes (inglés)](https://component.gallery/) · referencia
