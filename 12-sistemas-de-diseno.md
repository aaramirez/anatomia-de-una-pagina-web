---
titulo: "Sistemas de diseño: tokens, componentes y bibliotecas"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas de diseño: tokens, componentes y bibliotecas

*Andrea Salas y Tomás Quintero descubren que la web de Alimentos Ejemplo y el tablero de ventas usan dos verdes distintos y tres estilos de botón, porque cada uno se hizo por separado. Este capítulo explica qué es un sistema de diseño, qué son los tokens, los componentes y las bibliotecas, y cómo se le pide a una IA que use el sistema de la empresa en lugar de inventar uno nuevo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, abre la web de la empresa en una pestaña y el **tablero** (*dashboard*) de ventas de **Tomás Quintero** en otra, y algo le molesta: el verde del logo de la web no es el verde del encabezado del tablero, el botón «Ver productos» tiene las esquinas más redondas que el botón de filtros del tablero y las letras no son las mismas. Nadie se equivocó. Cada pieza se hizo en un momento distinto, por una persona distinta, con una inteligencia artificial (*artificial intelligence*, IA) distinta, y cada una decidió por su cuenta. Lo que les falta es un **sistema de diseño**. Este capítulo explica qué es, y retoma lo de los capítulos [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) (espaciado), [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) (colores y letras) y [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) (estados) como las piezas que el sistema reúne.

## El manual de la cadena de tiendas: todas se ven igual porque siguen el mismo manual

Entra a dos sucursales de una cadena de tiendas en ciudades distintas: el mismo cartel, el mismo uniforme, los productos acomodados igual, el mostrador en el mismo lugar. No es casualidad ni telepatía: hay un **manual** que dice cómo se hace cada cosa, y quien abre una tienda nueva lo sigue, sin inventar.

> **Imagínalo así.** Un sistema de diseño es el manual de la cadena de tiendas, pero para una web, un tablero o una aplicación. Dice de qué color es el botón principal, cuánto mide una esquina, qué letra se usa para un titular y cómo se llama cada pieza. Quien construye una pantalla nueva, sea una persona o una IA, no decide cómo se ve cada cosa: la toma del manual. Por eso todas se ven de la misma empresa.

*Diagrama: **El manual de la cadena y el sistema de diseño.** Arriba, un manual con las reglas de la marca (logo, colores, letras, cartel) del que salen tres tiendas que se ven iguales aunque estén en ciudades distintas. Abajo, el equivalente digital: el sistema de diseño de Alimentos Ejemplo, del que salen la web de la empresa, el tablero de Tomás y la aplicación de pedidos, que comparten botones, colores y letras.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-diagrama-1))

El tercer laboratorio de este capítulo es el que muestra lo que pasa **sin** manual: dos páginas que dicen lo mismo, una con reglas y otra sin ellas.

> **Laboratorio interactivo: Página sin sistema**
>
> Compara dos versiones de una página de Alimentos Ejemplo, una con reglas y otra donde cada elemento se hizo por su cuenta. Haz clic en la versión B en lo que no es coherente con el resto (botones, títulos, verdes, espacios, letras, iconos) y cuenta cuántas de las ocho inconsistencias encuentras. Puedes mostrar las ocho para comprobarlo.
>
> Las dos páginas dicen lo mismo y las dos «funcionan». La B tiene ocho incoherencias entre sus propios elementos: busca botones, letras, colores, espacios e iconos que no se parecen entre sí. Un clic en un elemento de B lo marca si es una de las ocho.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-lab-3

## Sistema de diseño: reglas, componentes y documentación en un solo lugar

Un **sistema de diseño** (*design system*) es, según el Nielsen Norman Group, una colección viva de recursos y estándares para gestionar el diseño a escala con componentes y patrones reutilizables. Dicho para Andrea: **un lugar donde están las reglas, las piezas hechas y la explicación de cómo usarlas**.

Un sistema trae tres cosas juntas:

1. **Reglas** (principios y valores): cuál es el color principal, qué tamaños de letra existen, cuánto espacio va entre las cosas.
2. **Componentes** (*components*): las piezas ya construidas, como el botón, la **tarjeta** (*card*), el **campo de texto** (*text field*), la **insignia** (*badge*), las pestañas y la **ventana modal** (*modal*, una capa superpuesta, *overlay*, que tapa la página mientras se decide algo; no son las capas de la página del capítulo [1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html); las explica el capítulo [5](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html)). Cada una con sus variantes y estados.
3. **Documentación:** el texto que explica cuándo usar cada pieza, cuándo no y cómo se llama. Sin documentación, el sistema es un montón de piezas sin instrucciones.

No es un tamaño de empresa lo que lo justifica, sino la cantidad de pantallas. Una empresa con una sola página no lo necesita; una con una web, un tablero, una aplicación y un portal de proveedores, sí, porque cada pantalla nueva sin sistema es una pantalla que se verá distinta de las demás.

*Diagrama: **Las capas de un sistema de diseño.** De abajo hacia arriba: tokens (valores con nombre), componentes (botón principal, tarjeta, campo de texto), **patrones** (*patterns*, combinaciones de componentes que resuelven una tarea: encabezado, formulario de suscripción, tabla con filtros) y páginas (la página de inicio, el tablero de ventas). A la izquierda, la guía de estilo; a la derecha, la biblioteca de componentes. Todo junto es el sistema de diseño.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-diagrama-2))

## Tokens de diseño: los valores con nombre, como «color principal» o «espacio mediano»

El **token de diseño** (*design token*) es un valor con nombre. En lugar de escribir el verde de la marca, con código de color #2E6B3A, en cada botón, cada enlace y cada logo, se guarda **una vez** con el nombre «color principal», y todo lo demás se refiere a ese nombre. Según el Nielsen Norman Group, los tokens son «valores con nombre que guardan las decisiones visuales de un sistema», y como son datos pueden leerlos igual las herramientas de diseño y el código, y no dependen de una plataforma.

Los tokens típicos son de cinco familias, con medidas en **píxeles** (*pixel*, px: el punto más pequeño de la pantalla):

| Familia | Ejemplo de nombre | Valor en Alimentos Ejemplo |
|---|---|---|
| Color | color principal, color de acento, color de fondo | verde, mostaza, crema |
| Tipografía | tamaño del cuerpo, tamaño del titular | 16 y 40 px |
| Espacio | espacio pequeño, mediano, grande | 8, 16 y 32 px |
| Radio de las esquinas (*corner radius*) | radio mediano | 8 px |
| Sombra y borde | sombra de tarjeta | suave |

La gran ventaja: **un cambio, un solo lugar**. Si Andrea decide que el verde pase a ser más oscuro, se cambia el valor del token y se actualizan, solos, el botón principal, los enlaces, el logo y la insignia, en la web y en el tablero. Quien describe el cambio a la IA habla del token, no de cada elemento. Existe incluso un formato abierto para que las herramientas intercambien tokens: lo desarrolla el grupo de la comunidad del W3C (*World Wide Web Consortium*, el organismo que define los estándares de la web), el *Design Tokens Community Group*, y se presenta en designtokens.org.

*Diagrama: **De un token a sus usos.** El token color principal (verde) alimenta cinco lugares: botón principal, enlace, insignia, icono del carrito y borde del campo con foco. Al cambiar el valor del token a azul, los cinco cambian a la vez sin tocarlos uno por uno.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Cambia el verde por uno más oscuro» | «Cambia el token color principal de #2E6B3A a un verde un 10 % más oscuro, en un solo lugar, y no cambies ningún botón por separado» |

> **Laboratorio interactivo: Cambia un token, cambia todo**
>
> Mueve el color principal, el radio de las esquinas y el espacio mediano, y mira cómo se transforman a la vez los botones, la insignia, la tarjeta y el campo de la página. Cambia después al modo «sin tokens»: cada elemento guarda su propio valor y hay que cambiarlos uno por uno, con el riesgo de olvidar alguno.
>
> Son los mismos siete elementos de la web de Alimentos Ejemplo. Con tokens, el color, el radio y el espacio salen de tres valores con nombre y todo cambia a la vez. Sin tokens, cada elemento guarda su propio valor y hay que cambiarlos uno por uno (elige cuál en la lista).
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-lab-1

## Biblioteca de componentes y guía de estilo: la diferencia entre ambas

Dos palabras se confunden mucho:

- La **biblioteca de componentes** (*component library*) es el **catálogo de piezas** listas para usar: botón, tarjeta, campo, menú, aviso. Cada pieza tiene su nombre, sus variantes, sus estados y sus propiedades que se pueden ajustar. Es donde se mira qué existe.
- La **guía de estilo** (*style guide*) es la **explicación de cómo usarlas**: qué tono tiene la marca, cuándo se usa cada color, cómo se escriben los botones (con verbo: «Guardar cambios», no «Aceptar»), qué iconos hay y cómo se combina todo. Existen guías de marca, de contenido y de aspecto visual.

Una imagen sencilla: la biblioteca es la caja de piezas de un juego de construcción, y la guía de estilo es el folleto de instrucciones. El **sistema de diseño** es la caja y el folleto juntos, más los valores (tokens) con los que se pintaron las piezas. Hoy muchos sistemas ya ponen la guía dentro de la propia biblioteca, de modo que cada componente trae sus reglas de uso.

| Pedido vago | Pedido preciso |
|---|---|
| «Usa los botones de siempre» | «Usa los componentes de la biblioteca de Alimentos Ejemplo: el botón principal para «Ver productos» y el botón secundario para «Conoce nuestras recetas»; sigue la guía de estilo para el texto de los botones» |

## Ejemplos públicos: Material Design de Google, Fluent de Microsoft, Carbon de IBM y Polaris de Shopify

Muchas empresas grandes publican su sistema de diseño, completo y gratuito, y sirven de referencia a cualquier equipo:

- **Material Design** (Google): Material Design 3 define sus componentes, roles de color y tipografía en [m3.material.io](https://m3.material.io/) (es el sistema detrás de las aplicaciones de Android y de muchos productos web de Google).
- **Fluent** (Microsoft): Fluent 2, el sistema de las aplicaciones de Microsoft, en [fluent2.microsoft.design](https://fluent2.microsoft.design/).
- **Carbon** (IBM): el sistema de IBM, en [carbondesignsystem.com](https://carbondesignsystem.com/).
- **Polaris** (Shopify): el sistema de la plataforma de tiendas Shopify, en [polaris.shopify.com](https://polaris.shopify.com/).
- **GOV.UK Design System:** el sistema del gobierno del Reino Unido, en [design-system.service.gov.uk](https://design-system.service.gov.uk/), famoso por su claridad y su accesibilidad.

Todos resuelven el mismo problema, pero **cada uno nombra las cosas a su manera**. El botón con fondo de color es *filled button* en Material, *primary* en Fluent y en Carbon. El botón de solo borde es *outlined button* en Material, *outline* en Fluent y *tertiary* en Carbon. Un campo de texto es *text field* en Material, *input* en Fluent y *text input* en Carbon. En este curso usamos nombres propios (botón principal, secundario, fantasma, campo de texto) y los sistemas mismos admiten las equivalencias: lo que importa es que, dentro de una empresa, haya **un** vocabulario.

> **Laboratorio interactivo: Tres sistemas, el mismo botón**
>
> Mira un botón y un campo de texto en Material, Fluent y Carbon y compara cómo se llama y cómo se ve lo mismo. Elige qué quieres pedir (la acción principal, una secundaria con borde o una mínima sin caja) y verás el nombre que le da cada sistema, y el nombre que le damos en el curso. Con el campo de texto puedes cambiar entre reposo, foco y error.
>
> Los dibujos son aproximaciones del aspecto de cada sistema (colores y formas típicos), hechas para este curso: no son las piezas oficiales. Los nombres sí son los de la documentación pública de cada uno: Material Design 3 (Google), Fluent 2 (Microsoft) y Carbon (IBM).
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-lab-2

### Práctica (en el navegador): Mira la documentación pública de Material Design

Vas a ver cómo está organizado un sistema de diseño real. Solo leerás: no necesitas cuenta.

1. Abre [m3.material.io/components](https://m3.material.io/components) y busca el componente «Buttons» (botones).
2. En la página del componente, mira la sección de «Types» o «Overview» y anota cuántos tipos de botón define y cómo se llaman.
3. Abre [m3.material.io/styles/color/roles](https://m3.material.io/styles/color/roles) y anota los nombres de los roles de color que aparecen (por ejemplo «primary», «secondary», «error», «surface»).
4. Vuelve a los botones y mira en qué estados se muestra cada uno (reposo, puntero encima, foco, presionado, deshabilitado).

**Qué observar:** cuántas variantes de botón define (los cinco tipos clásicos son elevated, filled, filled tonal, outlined y text; la documentación actual puede sumar otros) y cómo se llaman los roles de color, y fíjate en que cada rol tiene su par para el texto que va encima («on primary»). Es el mismo orden que este capítulo: componente, variantes, estados y colores con nombre. Si tu navegador tarda en cargar la documentación, espera unos segundos: se arma sola.

## Herramientas de diseño y de IA que usan estos sistemas: de un diseño en Figma a una página generada

Los sistemas de diseño no viven en un documento, sino en las **herramientas** con que se trabaja:

- **Herramientas de diseño** como Figma permiten guardar colores, letras y espacios con nombre y armar los componentes una vez para reutilizarlos en cualquier pantalla. Quien diseña elige «botón principal» de una lista, no dibuja un botón nuevo.
- **Bibliotecas de componentes ya programadas.** Los sistemas públicos suelen venir también en versión programada (Material, Fluent y Carbon la publican), de modo que un equipo técnico las usa tal cual.
- **Herramientas de IA** que generan una página a partir de una descripción o de un diseño. Si la IA conoce el sistema, el resultado sale con sus piezas; si no, **inventa uno**, y de ahí salen los verdes y los botones que no se parecen.

Para Andrea esto se traduce en una práctica: antes de pedirle una pantalla nueva a una IA, conviene tener el sistema de la empresa **por escrito**, aunque sea una página con los colores, las letras, los tamaños y los nombres de los componentes, para pegarla al inicio del pedido. El capítulo [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) enseña cómo se arma un pedido completo.

## Variantes y reutilización: un botón, muchos usos, un solo lugar donde cambiarlo

Un **componente** (*component*) es una pieza construida una vez y usada muchas. Una **variante** (*variant*) es una versión del mismo componente con otro aspecto o propósito, sin dejar de ser él mismo. El botón es el ejemplo clásico: el **botón principal** (con fondo de color), el **botón secundario** (solo borde) y el **botón fantasma** (solo texto) son tres variantes del mismo componente. Cada uno tiene además sus **estados** (reposo, puntero encima, foco, presionado, deshabilitado: lo vimos en el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html)), que no son variantes sino momentos de la misma variante.

*Diagrama: **Un componente, tres variantes y cuatro estados.** El botón se define una vez en un solo lugar y de esa definición salen todas sus combinaciones: botón principal (con fondo de color), secundario (solo borde) y fantasma (solo texto), cada uno en reposo, con el puntero encima, con foco y deshabilitado. Son doce combinaciones de una sola pieza.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-diagrama-4))

El valor de la reutilización es doble. El primero es la **coherencia**: «Ver productos» y «Suscribirme» son el mismo botón principal con otro texto, y por eso se ven como parientes. El segundo es el **cambio centralizado**: si el botón principal pasa de esquinas de 8 a 12 px, se cambia en la definición del componente y todos los botones principales del sitio se actualizan.

Y aparece una regla de oro del vocabulario: **si dos cosas se ven distintas y se llaman igual, o se ven iguales y se llaman distinto, el sistema tiene un problema**. Por eso el curso insiste en un solo término por concepto.

| Pedido vago | Pedido preciso |
|---|---|
| «Haz otro botón como ese pero más pequeño» | «Agrega al botón principal una variante pequeña (de 32 px de alto) para usar dentro del boletín, y úsala en «Suscribirme»; no crees un botón nuevo desde cero» |

## Cómo pedirle a la IA que use el sistema de la empresa en lugar de inventar uno nuevo

Una IA que no conoce el sistema hace lo que haría un diseñador nuevo sin manual: **improvisa**, y cada pedido sale un poco distinto. Cuatro hábitos lo evitan:

1. **Nombrar el sistema.** Si usan uno público (Material, Fluent, Carbon), se dice: «usa los componentes de Material Design 3». Si es propio, se pega su descripción.
2. **Pedir por componente y por token,** no por apariencia: «usa el botón principal» y «usa el color principal», no «un botón verde». Es el hábito de pedir por rol del capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html).
3. **Prohibir la invención.** Una frase corta y repetida: «no inventes colores, tamaños ni componentes nuevos; si falta algo, dímelo». Se parece a las reglas 7 («Convenciones conocidas») y 8 («Cambia solo lo pedido») de las «reglas de la casa para la IA» del capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html).
4. **Revisar contra el sistema.** Al recibir el resultado, comparar: ¿el botón es el principal? ¿El color es el del token? ¿Hay algo que no existe en la biblioteca?

*Diagrama: **El mismo pedido con y sin sistema.** A la izquierda, sin sistema: «hazme un botón verde» produce, en tres pedidos distintos, tres botones distintos (otro radio, otra letra, otro verde). A la derecha, con sistema: «usa el botón principal del sistema de diseño de Alimentos Ejemplo» produce siempre el mismo botón, tomado de la biblioteca de componentes y respetando los tokens.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html#12-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Haz una pantalla más de la web» | «Crea la página de contacto con los componentes del sistema de diseño de Alimentos Ejemplo: encabezado, campo de texto, botón principal, pie de página; usa solo sus tokens (color principal #2E6B3A, espacio mediano de 16 px, radio de 8 px) y no inventes nada nuevo» |

> **En la práctica.** Cuando un equipo de producto usa una herramienta de diseño como Figma, algunos sistemas públicos se ofrecen como bibliotecas que se pueden duplicar: el equipo copia la biblioteca, cambia los valores de los tokens por los de su marca y reutiliza los componentes. Los asistentes de IA que generan interfaces rinden mejor cuando se les da esa biblioteca o su descripción, porque dejan de adivinar. Es el mismo principio de este capítulo: lo que está por escrito y con nombre se puede pedir; lo que no, se inventa.

La idea clave: **Un sistema de diseño es el vocabulario de la empresa convertido en piezas: si tu IA lo conoce, cada pedido sale coherente con todo lo demás.**

### Pruébate

- **¿Cuál es la diferencia entre una biblioteca de componentes y una guía de estilo?**
  Respuesta: La biblioteca es el catálogo de piezas listas para usar (botón, tarjeta, campo); la guía de estilo explica cómo y cuándo usarlas, con el tono de la marca y las reglas. El sistema de diseño reúne ambas más los tokens.
- **¿Qué es un token de diseño y qué ventaja da?**
  Respuesta: Un valor con nombre (por ejemplo «color principal») que se guarda una vez y todo lo demás referencia. Cambiarlo en un lugar actualiza todos sus usos a la vez.
- **El botón principal, el secundario y el fantasma, ¿son tres componentes o tres variantes?**
  Respuesta: Tres variantes de un solo componente: la misma pieza con distinto énfasis. Los estados (reposo, puntero encima, foco…) son otra cosa: momentos de cada variante.
- **Una IA te devuelve un botón verde distinto del de la web. ¿Qué pedido evita el problema?**
  Respuesta: Uno que nombre el sistema y el componente («usa el botón principal del sistema de diseño de Alimentos Ejemplo») y que prohíba inventar valores nuevos, con el sistema pegado o descrito al inicio.
- **¿Por qué el mismo botón se llama de forma distinta en Material, Fluent y Carbon?**
  Respuesta: Porque cada sistema nombra sus piezas a su manera (por ejemplo «filled button», «primary» y «primary»); lo importante es que, dentro de una empresa, se use un solo vocabulario y se acepten las equivalencias.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **deuda de diseño** (*design debt*) y cómo se parece a la deuda técnica?
   Pista: busca «design debt inconsistency».
2. ¿Qué hace el **diseño atómico** (*atomic design*) de Brad Frost y por qué sus «átomos» recuerdan a los tokens y componentes?
   Pista: busca «atomic design Brad Frost».
3. ¿Qué es un **tema** (*theme*) y por qué un mismo sistema puede tener varios (por ejemplo, claro y oscuro)?
   Pista: busca «design system theming».
4. ¿Qué es **Storybook** y cómo ayuda a documentar una biblioteca de componentes?
   Pista: busca «Storybook component documentation».

### Para saber más

- [Nielsen Norman Group: Design Systems 101 (inglés)](https://www.nngroup.com/articles/design-systems-101/) · lectura
- [Material Design 3: componentes (inglés)](https://m3.material.io/components) · referencia
- [Carbon Design System: botón (inglés)](https://carbondesignsystem.com/components/button/usage/) · referencia
- [Fluent 2: botón (inglés)](https://fluent2.microsoft.design/components/web/react/core/button/usage) · referencia
- [Design Tokens Community Group (inglés)](https://www.designtokens.org/) · norma
