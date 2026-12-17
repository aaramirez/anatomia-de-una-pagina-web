---
titulo: "Del «ponle algo ahí arriba» al nombre exacto"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del «ponle algo ahí arriba» al nombre exacto

*Andrea Salas, de mercadeo de Alimentos Ejemplo, le pide a una inteligencia artificial (IA) tres cambios para la web y ninguno sale como ella imaginaba. Este capítulo explica por qué: una IA ejecuta lo que nombras, no lo que tienes en la cabeza. Aprenderás qué son una interfaz y una experiencia de usuario, las cinco capas en que se puede mirar cualquier página y cómo se presenta cada término del curso, y harás clic sobre la página de ejemplo para ponerle nombre a cada parte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html.

**Andrea Salas** es coordinadora de mercadeo de **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados. No es de tecnología. Pero esta mañana tiene que cambiar la web de la empresa y no quiere esperar dos semanas por un proveedor: le va a pedir los cambios a una inteligencia artificial (*artificial intelligence*, IA). En diez minutos obtiene tres páginas nuevas y ninguna es la que ella tenía en mente. El problema no está en la IA ni en Andrea. Está en las palabras. Este capítulo muestra por qué, y deja a Andrea (y a ti) con el primer mapa para empezar a nombrar.

## La cuenta del taxi: «llévame por ahí» contra «a la calle 5 con la avenida 10»

Sube a un taxi y di: «Llévame por ahí, hacia el centro». El conductor es amable y competente, pero tiene que decidir: ¿por cuál calle?, ¿hasta dónde es «el centro»?, ¿por la ruta más corta o por la más rápida? Te dejará en algún lugar razonable, probablemente no en el tuyo. Ahora di: «A la calle 5 con la avenida 10, por favor». No hay nada que decidir. El conductor no es más listo ahora: tú le quitaste las decisiones.

> **Imagínalo así.** El taxi. Un pedido vago deja al conductor con muchas decisiones, y cada una puede salir bien o mal. Un pedido con nombres exactos (calle, avenida, número) las toma todas por él. Con una IA pasa igual: lo que no le nombras, lo decide ella, y cada vez puede decidirlo distinto.

Una IA que genera páginas web hace lo mismo que el taxista. Recibe un texto, lo completa con lo que más se parece a páginas que ya conoce y entrega algo plausible. Si le dices «ponle algo más bonito arriba», «arriba» puede ser la barra de anuncio (*announcement bar*, la franja fina del borde superior), el encabezado (*header*) o el *hero* (la zona grande con el titular principal), y «más bonito» puede ser color, tamaño, tipografía o forma. Son tres lugares por cuatro cambios: doce resultados posibles, y todos cumplen el pedido a la letra.

*Diagrama: **El taxi y la IA.** A la izquierda, el pedido vago («llévame por ahí» / «ponle algo bonito arriba»): de un mismo punto de partida salen varios caminos distintos que terminan en lugares diferentes. A la derecha, el pedido preciso («a la calle 5 con la avenida 10» / «aumenta el titular del hero de 40 a 48 px», donde px es el píxel, *pixel*: el punto más pequeño de la pantalla): un solo camino a un solo destino. Cada nombre exacto elimina una bifurcación.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-diagrama-1))

## Andrea Salas y sus tres primeros pedidos vagos: qué entendió la IA y qué quería Andrea

Andrea escribió tres pedidos, tal como se los diría a una colega:

1. «Que se vea más moderno».
2. «Pon eso de arriba más grande».
3. «Que el botón resalte más».

Para ella cada frase es clara, porque tiene la página en la cabeza. Para la IA cada una es una lista de posibilidades. «Más moderno» puede ser un fondo oscuro, botones redondeados, otro tipo de letra o quitar elementos. «Eso de arriba» puede ser la barra de anuncio, el encabezado o el titular. «El botón» puede ser cualquiera de los que hay en la página de inicio.

*Diagrama: **Tres pedidos, muchas lecturas.** Tres columnas, una por pedido de Andrea. En cada una, arriba el pedido, en el medio las lecturas que una IA puede hacer de él (por ejemplo, para «Pon eso de arriba más grande»: la barra de anuncio, el encabezado, el titular del hero, todo el hero) y abajo, resaltado, lo que Andrea quería de verdad (el titular del hero). Una sola de las lecturas coincide con lo que ella pensaba.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-diagrama-2))

El primer laboratorio no es todavía de nombres: es para que sientas el problema. Elige un pedido de Andrea, mira tres resultados que una IA podría entregar, pídelo otra vez y verás que salen otros. Después prueba con el pedido preciso.

> **Laboratorio interactivo: El mismo pedido, tres resultados**
>
> Elige uno de los tres pedidos de Andrea y mira tres resultados distintos que una IA podría producir. Activa «Marcar lo que cambió» para ver, con un borde rojo punteado, qué partes de la página tocó cada intento (casi siempre más de las que Andrea quería). Pulsa «Pedirlo otra vez» y salen otros tres. Después cambia a «Pedido preciso»: los tres intentos son iguales.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-lab-2

Fíjate en que los resultados vagos no son errores. Cada uno cumple la frase. Lo que falla es que la frase no trae suficiente información, y la IA, como el taxista, rellena con una suposición.

## Interfaz, experiencia de usuario y diseño de interfaces: tres palabras que se confunden

En el curso vas a leer tres expresiones muy parecidas. Conviene separarlas desde ahora.

- La **interfaz de usuario** (*user interface*, UI) es lo que se ve y se toca: botones, textos, colores, imágenes, menús. Es la superficie por donde la persona conversa con el sistema.
- La **experiencia de usuario** (*user experience*, UX) es lo que la persona vive al usarlo: si encontró lo que buscaba, cuánto tardó en comprar, si se confundió o se frustró. Incluye la interfaz, pero también la velocidad, el lenguaje y lo que pasa cuando algo falla.
- El **diseño de interfaces** (*interface design*) es el oficio de decidir cómo se ve y cómo se comporta la interfaz. Lo hacen diseñadores, y hoy también lo hace una IA cuando le pides una página.

Una forma sencilla de recordarlo: la interfaz es el mostrador de la tienda, la experiencia es cómo te fue comprando, y el diseño es quien decidió dónde poner el mostrador. Una tienda puede tener un mostrador hermoso y una experiencia mala (la caja está lejos y la cola es larga). Este curso trata sobre todo de la interfaz, porque es lo que se puede **nombrar** y pedir, pero cuida la experiencia: cada término viene con la buena práctica que lo acompaña. La referencia más conocida de esas prácticas son las diez **heurísticas de usabilidad** (*usability heuristics*) de Jakob Nielsen, publicadas en 1994; el capítulo 14 las usa como punto de partida.

*Diagrama: **Tres palabras, tres preguntas.** Tres círculos que se solapan con un ejemplo de Alimentos Ejemplo en cada uno. Interfaz (UI): «¿qué veo y qué toco?», con el botón «Agregar al carrito». Experiencia de usuario (UX): «¿cómo me fue?», con «compré en tres clics y sin dudar». Diseño de interfaces: «¿quién decidió cómo se ve?», con «poner el botón al pie de cada tarjeta». En la zona común, la frase «lo que le pides a la IA».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-diagrama-3))

Cuando le pides algo a una IA, casi siempre estás hablando de la interfaz («pon el botón verde») y esperas una mejor experiencia («que se compre más fácil»). Si pides solo el efecto («que se compre más fácil»), la IA tiene que adivinar qué parte de la interfaz tocar. Si nombras la parte, la adivinanza se acaba.

## Una página tiene capas: estructura, componentes, estados, disposición, tipografía y color

Una página parece una sola cosa, pero se puede mirar como un edificio, por pisos. Cada piso responde una pregunta distinta, y cada capítulo del curso se detiene en uno.

| Capa | Qué responde | Ejemplo en Alimentos Ejemplo | Capítulos |
|---|---|---|---|
| **Estructura** (*structure*) | ¿Qué zonas tiene la página? | encabezado (*header*), *hero*, pie de página (*footer*) | 2 |
| **Componentes** (*components*) | ¿De qué piezas está hecha cada zona? | botones (*buttons*), tarjetas (*cards*), buscador (*search bar*), casilla (*checkbox*) | 3 al 7 |
| **Estados** (*states*) | ¿Cómo se ve cada pieza según lo que le pasa? | el botón en reposo, con el puntero encima, deshabilitado (*disabled*) | 8 |
| **Disposición** (*layout*) | ¿Dónde y con cuánto espacio va cada cosa? | cuatro tarjetas en una cuadrícula (*grid*), con separación | 9 y 10 |
| **Tipografía y color** (*typography and color*) | ¿Cómo se lee y cómo se ve? | titular de 40 px (píxeles), verde de la marca | 11 |

Las capas explican por qué un mismo cambio puede pedirse de formas muy distintas. «Que el botón sea más visible» puede ser un pedido de **componentes** (cambiar de botón secundario a botón principal), de **estados** (que se note cuando el puntero está encima), de **disposición** (ponerlo más arriba) o de **color** (usar el acento mostaza). Saber en qué capa estás te dice qué palabra usar.

*Diagrama: **Las cinco capas de una página.** Cinco láminas apiladas, como un mazo de transparencias, con la página de Alimentos Ejemplo debajo. De abajo hacia arriba: estructura (solo las zonas, en cajas vacías), componentes (las piezas dentro de las cajas), estados (un botón en tres aspectos: reposo, puntero encima, deshabilitado), disposición (las mismas piezas con líneas de cuadrícula y separación) y tipografía y color (todo pintado y con letra). A la derecha, el capítulo del curso que explica cada capa.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-diagrama-4))

La separación en capas no es una invención de este curso: los sistemas de diseño (*design systems*) públicos (Material Design 3, de Google, o el sistema de diseño del gobierno del Reino Unido) se organizan de manera parecida, con catálogos de componentes, reglas de disposición y guías de tipografía y color. Los verás en las prácticas.

## Cómo se presenta cada término del curso: nombre en inglés y en español, ejemplo vivo y par «pedido vago» frente a «pedido preciso»

Del capítulo 2 al 15 cada término importante se presenta igual, para que aprendas el patrón y lo reconozcas:

1. **El nombre**, en español y en inglés, con el inglés en cursiva: **botón principal** (*primary button*).
2. **Qué es**, en una frase y con una analogía cuando ayuda.
3. **Dónde se ve** en la web de Alimentos Ejemplo.
4. **Un ejemplo vivo** en un laboratorio donde lo tocas y lo cambias.
5. **El par de pedidos**, vago y preciso, en una tabla como esta:

| Pedido vago | Pedido preciso |
|---|---|
| «Pon eso de arriba más grande» | «Aumenta el titular del hero de 40 a 48 px y deja el subtítulo igual» |
| «Que el botón resalte más» | «Haz que el botón principal “Ver productos” del hero mida 48 px de alto y deja el botón secundario como está» |

Mira qué tienen en común los pedidos precisos. Todos nombran **el componente** (el titular, el botón principal), **dónde está** (el hero), **qué cambia** (el tamaño), **cuánto** (de 40 a 48 px) y **qué no se toca** (el subtítulo, el botón secundario). Esa receta de cinco partes es el destino del curso, y el capítulo 16 la formaliza. Mientras tanto, no la teorices: cada capítulo la aplica al término que presenta, y cuando llegues al final la usarás sin pensar.

*Diagrama: **El cuadro de un término.** Un cuadro ampliado del botón principal con las cinco partes numeradas: ① nombre bilingüe, ② qué es, ③ dónde se ve (con un recuadro sobre «Ver productos» en la maqueta), ④ ejemplo vivo (el rótulo de laboratorio) y ⑤ el par «pedido vago» / «pedido preciso». Debajo, la receta del pedido preciso con sus cinco partes: componente, dónde está, qué cambia, cuánto, qué no se toca.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-diagrama-5))

## Por qué el inglés manda: las IA y las herramientas de diseño aprendieron con los nombres en inglés

Casi todo el vocabulario de las interfaces nació en inglés. Los catálogos públicos de componentes (Material Design 3, el sistema de diseño del gobierno del Reino Unido, Carbon de IBM) están escritos en inglés. También la documentación de las herramientas de diseño y la de los navegadores. Una IA que genera páginas aprendió de mucho material público como ese, y por eso suele reconocer «*hero*» o «*footer*» mejor que una descripción como «la parte grande del principio».

Eso no significa que tengas que escribir tus pedidos en inglés. Significa tres cosas prácticas:

- **Aprende los dos nombres** de cada término. Este curso siempre da el español y el inglés, y después usa el español.
- **Escribe el pedido en tu idioma y pon el término en inglés entre paréntesis la primera vez**: «Convierte el botón «Ingresar» en un botón fantasma (*ghost button*)». Así tú y la IA saben de qué hablan, y quien lea el pedido después también.
- **No mezcles al azar.** Si una frase dice «botón», que no diga «CTA» (*call to action*, llamada a la acción) dos líneas más abajo para lo mismo. Un término por concepto: es la regla que este curso cumple de principio a fin, y por eso verás siempre «botón principal» y nunca «botón primario» ni «botón destacado».

Una excepción útil: cuando abras las herramientas del navegador o un catálogo público, los nombres estarán en inglés. Reconocerlos es parte del trabajo.

## La página de ejemplo de Alimentos Ejemplo, que el curso recorre de principio a fin

Esta es la página que vas a mirar durante todo el curso. Es la página de inicio de **Alimentos Ejemplo** (dirección ficticia `alimentos-ejemplo.test`). De arriba abajo tiene (el inglés de cada nombre está en el pie de la figura que sigue):

- una **barra de anuncio** («Envío gratis en pedidos desde US$100»);
- un **encabezado** con el logo, la **barra de navegación** (Productos, Recetas, Nosotros, Contacto), un **buscador**, el **botón de icono** del carrito con su **insignia** «2» y un **botón fantasma** «Ingresar»;
- el **hero**, con el titular «Del campo a tu mesa, sin atajos», un subtítulo, un **botón principal** «Ver productos», un **botón secundario** «Conoce nuestras recetas» y la imagen de un tazón de avena;
- la sección **«Productos destacados»**, con cuatro **tarjetas** (avena, harina de maíz, arvejas en conserva y mermelada de mora, que se venden por caja);
- la sección **«Por qué elegirnos»**, con tres iconos y su texto;
- el **boletín**, con un **campo de texto**, una **casilla** y un botón principal «Suscribirme»;
- el **pie de página**, con tres columnas, iconos de redes y el aviso de derechos.

Más adelante aparecen otras piezas en otras páginas: las **migas de pan** (*breadcrumbs*) en la página de un producto, y un **tablero** (*dashboard*) de ventas que mantiene Tomás Quintero, el analista de inteligencia de negocios, y que mira de vez en cuando Valeria Saavedra, la directora financiera. Los mismos tres pedidos de Andrea te acompañan hasta el capítulo 16, donde por fin salen bien.

*Diagrama: **La página de Alimentos Ejemplo con sus nombres.** La página de inicio dibujada de arriba abajo, con líneas que salen de cada parte hacia su nombre en español y, debajo, en inglés: barra de anuncio (*announcement bar*), encabezado (*header*), logo, barra de navegación (*navigation bar*), buscador (*search bar*), botón de icono (*icon button*) con insignia (*badge*), botón fantasma (*ghost button*), hero, titular, botón principal (*primary button*), botón secundario (*secondary button*), sección (*section*), tarjeta (*card*), campo de texto (*text field*), casilla (*checkbox*) y pie de página (*footer*).* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-diagrama-6))

Ahora te toca a ti. El laboratorio siguiente es esta misma página dibujada, y cada parte te dice su nombre cuando haces clic. Puedes resaltar una capa entera, cambiar el estado de los botones o ver la página como en un celular.

> **Laboratorio interactivo: Hacer clic y saber**
>
> Haz clic en cualquier parte de la página de ejemplo de Alimentos Ejemplo, o elígela de la lista, y lee su nombre en español y en inglés, a qué capa pertenece, el pedido vago y el pedido preciso que le corresponden y en qué capítulo se explica. «Subir al contenedor» selecciona la pieza que contiene a la que miras (un botón, luego su zona, luego la página). Prueba «Resaltar una capa» para ver todas las partes de una capa a la vez, cambia el estado de los botones y pasa a la vista de celular para encontrar el menú hamburguesa.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html#01-lab-1

### Práctica (en el navegador): Ponle nombre a una página que no es tuya

No necesitas registrarte ni escribir nada: solo mirar. Abre la página principal de un sitio público, por ejemplo [gov.uk](https://www.gov.uk/) o la [portada de Wikipedia en español](https://es.wikipedia.org/wiki/Wikipedia:Portada).

1. Sin hacer clic en nada, busca y señala con el dedo en la pantalla: el encabezado, la barra de navegación, el buscador, un botón, un enlace y el pie de página.
2. Escribe en una hoja, para cada uno, su nombre en español y en inglés con el vocabulario de este capítulo.
3. Elige una de las cinco capas (estructura, componentes, estados, disposición, tipografía y color) y anota tres cosas de la página que pertenecen a ella.
4. Redacta un pedido vago y uno preciso para cambiar una de las partes que nombraste (por ejemplo, el buscador).

**Qué observar:** cuántas partes de la página lograste nombrar sin dudar y cuántas no tenían nombre en tu lista. Esas últimas son las que el curso te va a enseñar. Observa también que un sitio de gobierno y una enciclopedia usan casi las mismas piezas que una tienda: encabezado, navegación, buscador y pie. Los nombres se repiten de un sitio a otro, y eso es lo que los hace útiles para pedir cambios.

> **En la práctica.** Los equipos de diseño de empresas grandes escriben esta nomenclatura y la publican. **Material Design 3**, de Google, y el **sistema de diseño del gobierno del Reino Unido** (*GOV.UK Design System*) tienen un catálogo con cada componente, su nombre, cuándo usarlo y cuándo no. **Carbon**, de IBM, y el sistema de diseño de Atlassian hacen lo mismo. Son ejemplos públicos del mercado, no recomendaciones de compra: sirven para comprobar que el nombre que usas es el que usa el resto de la industria. En el capítulo 12 verás qué es un sistema de diseño y cómo pedirle a una IA que use el de tu empresa.

Antes de seguir, una advertencia sobre los números del curso: la web de Alimentos Ejemplo es inventada, y lo mismo sus precios, sus ventas y sus clientes. Las medidas (40 px de titular, 24 px de separación; px es la abreviatura de píxel) son valores de ejemplo para practicar el lenguaje, no recomendaciones universales. Cuando una medida sí sea una regla pública, como el tamaño mínimo de un área táctil, el curso lo dirá y te llevará a la fuente oficial.

La idea clave: **Una IA no adivina lo que imaginas: ejecuta lo que nombras, y cada nombre exacto le quita una decisión que habría tomado al azar.**

### Pruébate

- **Andrea pide «Pon eso de arriba más grande». ¿Por qué es un pedido vago y qué le falta?**
  Respuesta: «Eso» y «arriba» no nombran el componente ni dónde está: pueden ser la barra de anuncio, el encabezado o el titular del hero. Tampoco dice cuánto. Le faltan el componente, el lugar, el cambio, la cantidad y qué no se toca.
- **¿Qué diferencia hay entre interfaz de usuario y experiencia de usuario?**
  Respuesta: La interfaz es lo que se ve y se toca (botones, textos, colores). La experiencia es lo que la persona vive al usarla: si encontró lo que buscaba, cuánto tardó, si se confundió. Una buena interfaz no garantiza una buena experiencia.
- **«Que el botón resalte más» puede pedirse desde varias capas. ¿Cuáles?**
  Respuesta: Componentes (cambiar de botón secundario a botón principal), disposición (colocarlo más arriba o dejarle más espacio alrededor), tipografía y color (usar el color de acento o un texto más grande) y estados (cómo se ve con el puntero encima).
- **¿Por qué conviene aprender los nombres en inglés aunque escribas el pedido en español?**
  Respuesta: Porque los catálogos de componentes, las herramientas de diseño y las del navegador usan esos nombres, y una IA los reconoce con más seguridad que una descripción vaga. Se escribe el pedido en español y el término en inglés entre paréntesis la primera vez.
- **Un pedido preciso nombra cinco cosas. ¿Cuáles?**
  Respuesta: El componente, dónde está, qué cambia, cuánto cambia y qué no se toca.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las **diez heurísticas de usabilidad** de Jakob Nielsen y cuál de ellas se parece más a la regla «un término por concepto»?
   Pista: busca «10 usability heuristics Nielsen» y fíjate en «coincidencia entre el sistema y el mundo real» y en «consistencia y estándares».
2. ¿Cómo y cuándo nacieron los **sistemas de diseño** (*design systems*) y quién publicó los primeros?
   Pista: busca «history of design systems» y compara la fecha de lanzamiento de Material Design con la de otros catálogos públicos.
3. ¿Qué es un **prototipo** (*prototype*) de una interfaz y en qué se diferencia de la página final?
   Pista: busca «prototipo de interfaz de usuario».
4. ¿Qué es un **modelo de lenguaje** y por qué puede responder distinto cada vez al mismo pedido?
   Pista: busca «modelo de lenguaje respuestas no deterministas» y mira «IA generativa», el curso hermano de esta biblioteca.

### Para saber más

- [Nielsen Norman Group: 10 Usability Heuristics for User Interface Design (inglés)](https://www.nngroup.com/articles/ten-usability-heuristics/) · referencia
- [Nielsen Norman Group: Definition of User Experience (inglés)](https://www.nngroup.com/articles/definition-user-experience/) · referencia
- [Material Design 3: componentes (inglés)](https://m3.material.io/components) · catálogo
- [GOV.UK Design System: componentes (inglés)](https://design-system.service.gov.uk/components/) · catálogo
- [«IA generativa», curso de esta biblioteca](https://aaramirez.github.io/ia-generativa/) · lectura
