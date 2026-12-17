---
titulo: "Tipografía, color e iconos"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tipografía, color e iconos

*Andrea Salas dice que la web de Alimentos Ejemplo «se ve vieja» y que el botón «no resalta», pero no sabe decir si el problema es la letra, el color o el tamaño. Este capítulo da los nombres de las letras, los colores y los iconos de una página, con tres laboratorios para probarlos, y la regla que los junta: pedirlos por su rol, no por un tono suelto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, le pide a una inteligencia artificial (*artificial intelligence*, IA): «Que la página se vea más moderna y que el botón resalte más». La IA cambia la letra, aclara los fondos, pinta el botón de un naranja chillón y le pone otro tamaño a todo. Andrea tenía en mente otra cosa y no sabe cómo decirlo. Lo que ella llama «moderno» es, casi siempre, una combinación de tres cosas con nombre: la **tipografía** (*typography*, las letras), el **color** y los **iconos** (las imágenes pequeñas). Este capítulo las presenta, y la disposición que las acompaña es la del capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html).

## La ropa de la página: letras y colores que dicen quién es la marca

Una persona se presenta con su ropa antes de abrir la boca: un traje, una camiseta de playa o un uniforme dicen algo distinto sobre quién llega. Una página hace lo mismo con sus **letras** y sus **colores**. La ropa no cambia lo que la persona sabe, pero cambia cómo se la recibe.

> **Imagínalo así.** La tipografía y el color son la ropa de la página. Una marca de alimentos de la región, con letra redondeada y verdes y crema cálidos, se ve cercana y natural; la misma marca con letra fina y negra sobre blanco se ve de farmacia. Nadie «vio» la diferencia como una regla: la sintió. Y como la ropa de una empresa, tiene que ser **coherente**: el mismo uniforme en todas las sucursales.

Cuando Andrea dice «se ve vieja», conviene descomponer la queja en preguntas: ¿la letra es de otra época (la familia)? ¿Está chica o apretada (el tamaño y el espacio entre líneas)? ¿Los colores están apagados o chocan (la **paleta** de colores, *color palette*)? ¿Los iconos son de estilos distintos? Cada pregunta tiene una palabra, y el pedido preciso sale de ahí.

## Familia tipográfica, con serifa y sin serifa: cómo elegir y cuántas usar

Una **familia tipográfica** (*font family*, también llamada **tipografía** o **fuente**) es un conjunto de letras diseñadas juntas: todos los tamaños y pesos con el mismo carácter. Hay dos grandes grupos:

- **Con serifa** (*serif*): las letras tienen pequeños remates en los extremos, como la letra de un libro impreso o de un periódico. Dan un aire clásico y serio.
- **Sin serifa** (*sans-serif*): letras de trazo limpio y sin remates. Es lo que usa casi cualquier aplicación o web moderna, y es la de la web de Alimentos Ejemplo.

Hay otros dos grupos que conviene saber nombrar: la **monoespaciada** (*monospace*), en la que todas las letras ocupan el mismo ancho, como en una máquina de escribir, y la **decorativa** (*display*, *script*), pensada para un logo o un titular suelto, no para leer un párrafo.

La regla para elegir es corta: **una familia, dos como máximo**. Una familia para todo el texto, y a lo sumo una segunda para los titulares. Mezclar tres o cuatro hace que la página se vea de segunda mano. Además, la familia debe poder verse en el dispositivo del lector: si una familia no está instalada, el navegador la reemplaza por otra y la página se ve distinta de como se diseñó. Por eso casi todos los sitios usan la tipografía del sistema (la que ya trae el aparato) o una descargada con la página. En Alimentos Ejemplo, una sola familia sin serifa para todo el texto basta; si hubiera una segunda, sería solo para el titular del **hero** (*hero*, la franja grande de bienvenida de la página).

| Pedido vago | Pedido preciso |
|---|---|
| «Que la letra se vea más moderna» | «Usa una familia sin serifa para todo el texto de la página y deja la familia con serifa solo para el titular del hero; no uses más de dos familias» |

### Práctica (en el navegador): Mira qué letra usa una página real

Vas a comparar a simple vista las letras de una página pública, sin cambiar nada en ella.

1. Abre [es.wikipedia.org](https://es.wikipedia.org/) y entra a cualquier artículo.
2. Compara el título del artículo con un párrafo: ¿usan la misma familia o dos distintas? ¿Cuál tiene serifa (remates en los extremos de las letras) y cuál no?
3. Cuenta cuántos tamaños de letra distintos ves en la pantalla (título, subtítulos, párrafo, notas al pie, menú) y ordénalos de mayor a menor.
4. Cuenta cuántos caracteres caben en una línea completa de un párrafo (cuenta una línea, no el artículo) y mira si pasa de 80.
5. Opcional: abre las herramientas del navegador (F12 en Windows y Linux, Cmd + Opción + I en macOS), selecciona el título y mira en el panel de estilos el nombre de la familia: es una lista de nombres de letras, de la preferida a la de reserva.

**Qué observar:** cuántas familias hay en total (casi siempre una o dos), cuántos tamaños tiene la escala y si el ancho de línea cae entre 45 y 75 caracteres. El sitio puede cambiar su diseño con el tiempo: lo que importa es el método, mirar cada página con las palabras de este capítulo.

## Tamaño, peso, interlineado y ancho de línea: lo que hace una lectura cómoda

Cuatro medidas deciden si un texto es cómodo de leer, y cada una se puede pedir con una cifra:

- **Tamaño** (*size*): la altura de la letra. El cuerpo de lectura en la web de Alimentos Ejemplo mide 16 **píxeles** (*pixel*, px: el punto más pequeño de la pantalla); menos de eso cansa, sobre todo en el celular.
- **Peso** (*weight*): lo gruesa que es la letra. El peso normal (400) para el cuerpo y la negrita (700) para destacar. Un peso muy delgado pierde fuerza sobre fondos claros en pantallas chicas.
- **Interlineado** (*line height*): el espacio de una línea a la siguiente, como múltiplo del tamaño. Entre 1,4 y 1,6 es el rango cómodo para párrafos. Las pautas de accesibilidad **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), en su versión 2.2 (criterio 1.4.12, nivel AA), piden que el contenido siga funcionando si quien lee ajusta el interlineado a 1,5 veces el tamaño de la letra y el espaciado de letras y palabras.
- **Ancho de línea** (*line length*): cuántos caracteres caben en una línea. La regla clásica de la tipografía editorial es de 45 a 75; las pautas WCAG, en su criterio de presentación visual (el nivel más exigente, **AAA**, *triple A*), fijan el tope en 80. Líneas largas cansan porque el ojo pierde dónde empieza la siguiente; muy cortas, porque salta a cada rato.

*Diagrama: **Las medidas del texto.** Un párrafo dibujado como líneas: el tamaño es la altura de la letra, el interlineado la distancia entre líneas y el ancho de línea cuántos caracteres caben (de 45 a 75). A la derecha, las dos familias (con serifa y sin serifa) y los dos pesos (normal y negrita) comparados, y la jerarquía tipográfica como el resultado de combinarlos.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-diagrama-1))

Cuando las medidas se combinan con orden, se obtiene una **jerarquía tipográfica** (*type hierarchy*): qué se lee primero, qué después y qué es una nota. La herramienta es la **escala tipográfica** (*type scale*), una lista corta de tamaños que se usan siempre y nunca otros. Alimentos Ejemplo usa cinco: 40 para el titular del hero, 28 para los títulos de sección, 18 para el subtítulo, 16 para el cuerpo y 13 para las notas. En el celular el titular puede bajar a 32 px: es el tamaño de celular del titular, no un sexto nivel de la escala.

*Diagrama: **La escala tipográfica de Alimentos Ejemplo.** De mayor a menor: titular del hero (40 px), título de sección (28), subtítulo (18), cuerpo (16) y nota o texto de ayuda (13). Cada nivel se distingue del siguiente a simple vista; con cinco tamaños y dos pesos se arma casi cualquier página.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el texto se lea mejor en el celular» | «Sube el texto de los párrafos de 14 a 16 px y el interlineado a 1,5; limita el ancho de línea a unos 65 caracteres y no cambies los titulares» |
| «Pon eso de arriba más grande» | «Aumenta el titular del hero de 40 a 48 px y deja el subtítulo igual» |

> **Laboratorio interactivo: Probador de letras**
>
> Cambia la familia, el tamaño, el peso, el interlineado y el ancho de línea de un texto de Alimentos Ejemplo y mira cuál combinación se lee mejor en el celular. Una lectura te dice, en cada medida, si está en el rango cómodo, y el ancho de línea se mide de verdad con la letra que elijas.
>
> El texto es el de la web de Alimentos Ejemplo. Los caracteres por línea se miden de verdad con la letra que elijas; la «decorativa» depende de lo que tenga instalado tu equipo.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-lab-1

## Paleta de colores: principal, secundario, de acento y neutros

La **paleta de colores** es la lista corta de colores que usa una marca, y cada uno tiene un **rol**, es decir, un trabajo en la página:

- El **color principal** (*primary color*): el color de la marca, el que se usa en el **botón principal** (*primary button*, el de la acción más importante de la zona), los enlaces y el logo. En Alimentos Ejemplo es el verde.
- El **color secundario** (*secondary color*): un color de apoyo para elementos de segunda importancia, como el **botón secundario** (*secondary button*, el de borde y sin fondo) o los fondos de algunas secciones. No toda marca lo usa.
- El **color de acento** (*accent color*): un color vivo, usado con mucha moderación, para llamar la atención sobre algo concreto: una **insignia** (*badge*, el rótulo pequeño pegado a otro elemento, como «Nuevo») o una oferta. En Alimentos Ejemplo es la mostaza.
- Los **neutros** (*neutral colors*): fondos, textos y bordes, desde el blanco o el crema hasta el casi negro, con grises intermedios. Son la mayor parte de la página.

La proporción habitual: los neutros dominan, el principal ocupa los puntos de acción y el acento es un toque. Cuando todo es de color, nada destaca (ya lo vimos con la jerarquía en el capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html)).

Lo que vuelve útil a una paleta es el **rol**. Si Andrea pide «cambia el verde del botón a azul», la IA puede cambiar solo ese botón, y el logo, los enlaces y la insignia quedan verdes: la página queda a medias. Si pide «cambia el color principal a azul», se cambian todos los lugares donde se usa el color principal. El capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica cómo esos roles se guardan con nombre (los **tokens**, *design tokens*).

*Diagrama: **La paleta de Alimentos Ejemplo, con sus roles.** Cinco colores con su nombre en español y en inglés y dónde se usan: verde (color principal), mostaza (acento), crema (fondo), casi negro (texto) y gris (texto secundario). Abajo, el pedido por rol cambia todos los lugares a la vez, y el pedido por tono suelto deja lugares sin cambiar.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón resalte más» | «Cambia el botón principal «Ver productos» del hero de verde a mostaza (el color de acento) con texto oscuro, y deja los demás botones como están» |
| «Que se vea más moderno» | «Mantén el color principal verde y el fondo crema, y usa la mostaza solo para las insignias y los resaltados» |

> **Laboratorio interactivo: Paleta con rol**
>
> Asigna los colores de la marca a los roles de color principal, acento, éxito, error, fondo y texto, y mira la página completa pintarse. Una lista de seis combinaciones te dice, con su razón de contraste, cuáles se leen bien y cuáles no, cada una con su **razón de contraste** (*contrast ratio*, cuántas veces más luminoso es un color que el otro): prueba, por ejemplo, la mostaza como color del texto.
>
> Las razones de contraste se calculan con la fórmula de las pautas WCAG 2.2: 4,5 a 1 para texto normal y 3 a 1 para iconos y bordes. El texto de cada botón y de cada insignia se elige solo (blanco o tinta, el que más contraste dé). Verde, mostaza, crema, tinta y gris son los colores de la marca; ladrillo, azul y blanco los agrega el laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-lab-2

## Colores semánticos: el rojo de error, el verde de éxito, el ámbar de aviso y el azul de información

Cuatro colores tienen un significado casi universal y por eso se llaman **semánticos** (*semantic colors*), porque el color aporta significado:

| Rol | Color habitual | Dónde se ve en Alimentos Ejemplo |
|---|---|---|
| Éxito (*success*) | verde | «Pedido enviado: lo recibes en 48 horas» |
| Error (*error*) | rojo | «Falta tu correo para suscribirte» |
| Aviso (*warning*) | ámbar o naranja | «Quedan 3 cajas de este producto» |
| Información (*info*) | azul | «Entrega en 48 horas» |

Hay dos reglas. La primera: **el color semántico no se reutiliza** para otra cosa; si el rojo es el de error, un botón de «Comprar» no debería ser rojo, porque se leería como una advertencia. La segunda, que la accesibilidad exige: **nunca solo color**. Una persona daltónica puede no distinguir el verde del rojo, así que cada mensaje lleva además un **icono** y un **texto** (el capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) lo trata con detalle).

*Diagrama: **Los cuatro colores semánticos, con icono y texto.** Éxito (verde, marca de verificación), error (rojo, exclamación), aviso (ámbar, triángulo) e información (azul, i). Abajo, así no: dos puntos de color, uno verde y uno rojo, sin texto, que una persona daltónica no distingue; así sí: icono, color y texto juntos.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se note cuando algo sale mal» | «Muestra el mensaje de error del campo «Tu correo» en rojo, con un icono de exclamación y el texto «Escribe un correo válido», debajo del campo; no cambies el color del borde del resto de los campos» |

## Contraste y modo oscuro: cómo se ve la misma paleta de noche

El **contraste** (*contrast*) es la diferencia de luminosidad entre un color y otro, normalmente el texto y su fondo. Se mide con la razón de contraste: de 1 a 1 (idénticos, no se ve nada) a 21 a 1 (negro sobre blanco). Las pautas WCAG 2.2 (criterio 1.4.3, nivel AA) piden **4,5 a 1** para el texto normal y **3 a 1** para el texto grande, que son los de 24 píxeles o más, o unos 18,7 píxeles o más en negrita. Los iconos y los bordes de los controles también piden 3 a 1, pero por otro criterio, el 1.4.11 (contraste de los componentes de la interfaz y los objetos gráficos, nivel AA).

Con esa vara, la paleta de Alimentos Ejemplo tiene una trampa: el verde principal sobre el crema da más de 6 a 1 y pasa con holgura, pero la mostaza, usada como color de texto sobre el crema, da cerca de 2 a 1 y no se lee. Por eso la mostaza es un color de **fondo** (el de una insignia, con texto oscuro encima), no de letra. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) ve cómo verificarlo.

El **modo oscuro** (*dark mode*) es una versión de la interfaz con fondos oscuros y textos claros, que muchos usuarios eligen en su dispositivo por la noche o por comodidad. No se hace invirtiendo los colores: cada rol necesita una versión pensada para el fondo oscuro. El verde oscuro de la marca, que sobre el crema es excelente, sobre un fondo casi negro da menos de 3 a 1 y desaparece; hay que **aclararlo**. Las sombras, que dan relieve sobre fondos claros, no se ven sobre fondos oscuros: se sustituyen por un borde fino o un fondo algo más claro. Un logo oscuro necesita su versión clara, y una foto con fondo crema necesita un fondo transparente. Los colores del modo oscuro se escriben con **códigos de color** (*color codes*), que se explican al final del capítulo.

*Diagrama: **La misma paleta en modo claro y en modo oscuro.** Seis combinaciones con su razón de contraste: texto sobre fondo (14,9 y 15,1 a 1), verde principal sobre crema (6,1 a 1), mostaza como texto sobre crema (2,1 a 1, no pasa), verde aclarado sobre fondo oscuro (9,1 a 1) y verde original sobre fondo oscuro (2,8 a 1, no pasa). Mínimo para texto: 4,5 a 1.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Que tenga modo oscuro» | «Agrega un modo oscuro con el fondo #14171A y el texto #ECEBE6; aclara el verde principal para que su contraste sobre el fondo sea de al menos 4,5 a 1; cambia el logo a su versión clara y reemplaza las sombras por un borde fino; no cambies la disposición» |

> **Laboratorio interactivo: Claro y oscuro**
>
> Activa el modo oscuro y mira qué se rompe: el logo que desaparece, el icono del carrito que se pierde, las sombras que ya no se ven, la foto con su cuadro crema. Marca los arreglos de uno en uno, o todos a la vez, y mira cómo vuelve la página a leerse.
>
> En modo oscuro no basta con invertir blanco por negro: cada color necesita una versión pensada para el fondo oscuro. Estos seis fallos son los que más se repiten. Tampoco todos los fallos se ven igual de graves: marca uno a uno y mira cuál cambia más la página.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-lab-3

### Práctica (en el navegador): Mide un contraste con el verificador de WebAIM

Usarás una herramienta pública y gratuita para medir la razón de contraste entre dos colores, sin registrarte ni escribir datos reales.

1. Abre [webaim.org/resources/contrastchecker](https://webaim.org/resources/contrastchecker/).
2. Escribe en el campo «Foreground Color» el valor 2E6B3A (el verde de la marca) y en «Background Color» el valor FFF8EC (el crema).
3. Anota la razón de contraste y lee las filas «Normal Text», «Large Text» y «Graphical Objects and User Interface Components».
4. Cambia el color del primer plano a E0A526 (la mostaza) y repite.
5. Con el mostaza, prueba a cambiar el color del fondo a 1F2421 (el casi negro) y mira qué razón da.

**Qué observar:** el verde sobre el crema pasa AA en todas las filas (AAA solo en texto grande); la mostaza sobre el crema no pasa en ninguna, pero la mostaza sobre el casi negro sí. Es la razón por la que el color de acento se usa como fondo con texto oscuro encima, no como color de letra. Si cambias los valores, anota cuál es el mínimo de cada fila: 4,5 para texto normal, 3 para texto grande y para componentes.

## Iconos: estilo lineal o relleno, tamaño y cuándo llevan texto

Un **icono** (*icon*) es un dibujo pequeño que sustituye o acompaña a una palabra: la lupa del buscador, el carrito, las tres rayas del menú hamburguesa. Se deciden tres cosas:

- **Estilo:** **lineal** (*outline*, solo el trazo) o **relleno** (*filled*, sólido). Se elige uno y se mantiene en toda la página: mezclarlos se ve descuidado. Por eso los iconos se toman de una **familia** (como Material Symbols, de Google, Feather o Font Awesome), diseñada para que todos combinen.
- **Tamaño:** 24 puntos es la medida habitual para iconos de interfaz. El tamaño del dibujo no es el del **área táctil**: un icono de 24 puede tener alrededor un área de 48 para el dedo (capítulo [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)).
- **Con texto o sin él:** un icono que todos conocen (lupa, carrito, casa) puede ir solo, con su **texto alternativo** (*alt text*) para quien no lo ve. Un icono ambiguo, como una flecha curva, un engranaje o tres puntos, necesita texto al lado.

*Diagrama: **Tres decisiones sobre iconos.** Estilo: el mismo carrito, lineal y relleno; se usa uno solo. Tamaño: el mismo icono a 16, 24 y 32 puntos, con 24 como medida habitual. Texto: un carrito se entiende solo; un icono ambiguo lleva texto al lado.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html#11-diagrama-6))

| Pedido vago | Pedido preciso |
|---|---|
| «Ponle iconos a los beneficios» | «En «Por qué elegirnos», pon un icono lineal de 32 px sobre cada texto, de una misma familia, en el color principal; no uses iconos de relleno» |
| «Que el carrito se vea más» | «Aumenta el icono del carrito del encabezado de 24 a 28 px, mantén su insignia «2» y deja el resto del encabezado igual» |

## Nombrar un color sin inventar: valores hexadecimales, nombres y cómo pedirlo por referencia

«Un verde», «el verde de siempre», «verde moderno»: cada persona se imagina uno distinto. Para pedir un color con precisión hay tres maneras, de más a menos exacta:

1. **Valor hexadecimal** (*hex code*, el código de color): el color escrito como un número de seis cifras precedido por una almohadilla. El verde de la marca de Alimentos Ejemplo es #2E6B3A; la mostaza, #E0A526; el crema, #FFF8EC. Es el modo más exacto: cualquier herramienta de diseño o de IA entiende el mismo color. No hace falta saber cómo se calcula; basta con copiarlo, y casi cualquier herramienta de diseño lo muestra al elegir un color.
2. **Nombre del rol:** «el color principal», «el color de acento», «el fondo». Es la manera preferida cuando ya existe una paleta, porque no repite el valor y respeta el modo oscuro.
3. **Por referencia:** «el verde de la hoja del logo», «el mismo mostaza de la insignia “Nuevo”», «un tono más oscuro que el color principal». Es útil cuando no tienes el valor a mano, pero deja margen de interpretación: conviene pedir después una confirmación con el valor.

Una buena regla: **el valor hexadecimal se escribe una vez** (en la definición del color principal) y de ahí en adelante se pide por rol. Y cuando se quiere ajustar, se dice cuánto: «un 10 % más oscuro», no «más oscuro».

| Pedido vago | Pedido preciso |
|---|---|
| «Pon un verde más bonito» | «Cambia el color principal de #2E6B3A a un verde un 10 % más oscuro, y comprueba que el texto blanco del botón principal siga teniendo un contraste de al menos 4,5 a 1» |

> **En la práctica.** Las herramientas de diseño como Figma muestran el valor hexadecimal de cada color al seleccionarlo, y los sistemas de diseño públicos como Material Design 3 organizan el color en roles con nombre (principal, secundario, error, superficie, entre otros), de los que sale la versión clara y la oscura. Cuando pides «el color principal» a una IA que conoce el sistema de la empresa, ella va a ese rol y no inventa un verde nuevo.

La idea clave: **Pide la tipografía y el color por sus roles («color de acento», «texto secundario»), no por tonos sueltos: así cambian todos a la vez y combinan.**

### Pruébate

- **¿Por qué se recomienda no usar más de dos familias tipográficas?**
  Respuesta: Porque mezclar muchas hace que la página se vea de segunda mano y rompe la jerarquía; una familia para el texto y, a lo sumo, otra para los titulares da coherencia.
- **Un párrafo tiene 110 caracteres por línea. ¿Qué problema tiene y cómo se arregla?**
  Respuesta: Es demasiado largo: el ojo pierde dónde empieza la siguiente línea (WCAG fija el tope en 80). Se limita el ancho de línea a unos 45 a 75 caracteres.
- **¿Por qué la mostaza de Alimentos Ejemplo no sirve para el texto sobre fondo crema?**
  Respuesta: Porque su razón de contraste con el crema es de cerca de 2 a 1, y el mínimo para texto normal es 4,5 a 1. Sirve de fondo con texto oscuro encima.
- **¿Qué se gana pidiendo «cambia el color principal» en lugar de «cambia el verde del botón»?**
  Respuesta: Que cambian todos los lugares donde se usa el color principal (botones, enlaces, logo), y no solo uno; la página queda coherente.
- **En modo oscuro, el logo verde oscuro casi desaparece. ¿Qué pides?**
  Respuesta: Una versión clara del logo, y aclarar el verde principal para que el contraste sobre el fondo oscuro sea de al menos 3 a 1 (4,5 a 1 si es texto).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **kerning** y el **tracking** en tipografía y qué efecto tienen en la lectura?
   Pista: busca «kerning vs tracking».
2. ¿Qué es una **fuente variable** (*variable font*) y por qué reduce el peso de una página?
   Pista: busca «variable fonts web».
3. ¿Qué es el **espacio de color** (*color space*) sRGB y por qué un color se ve distinto en pantallas distintas?
   Pista: busca «sRGB color space».
4. ¿Qué tipos de **daltonismo** hay y qué porcentaje de la población lo tiene?
   Pista: busca «color blindness types prevalence».
5. ¿Qué es la **psicología del color** y por qué los estudios sobre su efecto en las ventas son discutidos?
   Pista: busca «color psychology marketing evidence».

### Para saber más

- [WCAG 2.2: contraste mínimo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · norma
- [WCAG 2.2: espaciado del texto (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) · norma
- [WCAG 2.2: presentación visual (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html) · norma
- [Verificador de contraste de WebAIM (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
- [Material Design 3: roles de color (inglés)](https://m3.material.io/styles/color/roles) · referencia
- [Material Design 3: tipografía (inglés)](https://m3.material.io/styles/typography/overview) · referencia
