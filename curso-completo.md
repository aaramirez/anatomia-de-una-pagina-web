# Anatomía de una página web: los nombres para pedirle cambios a la IA

> La nomenclatura de las interfaces para quien no es de tecnología: las partes de una página (encabezado, hero, barra lateral, pie), los componentes (botones, tarjetas, pestañas, modales, avisos), los formularios, los estados (hover, foco, cargando, vacío, error), la disposición, la tipografía y el color, los sistemas de diseño, la accesibilidad, las buenas prácticas (jerarquía, un solo desplazamiento, espaciado, vocabulario sin ambigüedad), los patrones de página y cómo pedirle cambios precisos a la IA, con un laboratorio por cada término.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/anatomia-de-una-pagina-web/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones, sus laboratorios y sus prácticas. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/temario.html.

## Parte 1 · Mirar una página con ojos nuevos

Por qué el vocabulario importa, cómo se presenta cada término y cómo se llaman las grandes partes de una página.

### 01. Del «ponle algo ahí arriba» al nombre exacto

Por qué una IA responde mejor a un nombre que a una descripción vaga, cómo se ve una página por capas y cómo se presenta cada término del curso.

- La cuenta del taxi: «llévame por ahí» contra «a la calle 5 con la avenida 10»; el pedido a una IA funciona igual
- Andrea Salas y sus tres primeros pedidos vagos: qué entendió la IA y qué quería Andrea
- Interfaz (*user interface*, UI), experiencia de usuario (*user experience*, UX) y diseño de interfaces: tres palabras que se confunden
- Una página tiene capas: estructura, componentes, estados, disposición, tipografía y color
- Cómo se presenta cada término del curso: nombre en inglés y en español, ejemplo vivo y par «pedido vago» frente a «pedido preciso»
- Por qué el inglés manda: las IA y las herramientas de diseño aprendieron con los nombres en inglés, y cómo usar ambos idiomas sin mezclarlos al azar
- La página de ejemplo de Alimentos Ejemplo, que el curso recorre de principio a fin

**Laboratorios**

- Hacer clic y saber: haz clic en cualquier parte de la página de ejemplo de Alimentos Ejemplo y mira su nombre en inglés y en español, y a qué capa pertenece
- El mismo pedido, tres resultados: elige un pedido vago de Andrea y mira tres páginas distintas que una IA podría producir, y luego el pedido preciso que da una sola

**La idea clave:** Una IA no adivina lo que imaginas: ejecuta lo que nombras, y cada nombre exacto le quita una decisión que habría tomado al azar.

### 02. La estructura de la página: de arriba abajo y de lado a lado

Las grandes zonas de una página y los nombres con que se pide mover, agregar o quitar cada una.

- El plano de una casa: las zonas fijas que casi toda página repite
- Encabezado (*header*) y barra de navegación (*navigation bar*, *navbar*): el logo, los enlaces y la acción principal
- Menú hamburguesa (*hamburger menu*): el ícono de tres rayas que esconde el menú en el celular
- Portada o *hero*: la primera zona grande, con el titular, la frase de apoyo y el botón de llamada a la acción (*call to action*, CTA)
- Secciones (*sections*) y barra lateral (*sidebar*): el cuerpo de la página y lo que lo acompaña
- Pie de página (*footer*): contacto, enlaces legales y mapa del sitio
- Migas de pan (*breadcrumbs*): Inicio > Productos > Salsas, para saber dónde estás
- El pliegue (*above the fold*): lo que se ve antes de bajar, y por qué lo más importante va ahí
- Inspeccionar elemento (*inspect element*): la radiografía de la página para ver cómo se llama cada parte, solo para mirar

**Laboratorios**

- Desarma la página: activa y desactiva cada zona (encabezado, hero, barra lateral, pie) de la página de Alimentos Ejemplo y mira cómo se llama cada hueco que queda
- ¿Dónde está el pliegue?: cambia la altura de la pantalla y mira qué queda arriba del pliegue y qué se pierde, y mueve el botón de compra hasta que se vea sin bajar
- Vago o preciso, estructura: elige un cambio (que el teléfono se vea más) y mira el pedido vago y el preciso para encabezado, hero y pie
- Inspector de juguete: haz clic en una parte de la página de ejemplo y mira su nombre, su tamaño, su color y su fuente, como en el panel real del navegador

**Prácticas**

- En el navegador, haz clic derecho sobre un botón de un sitio público, elige «Inspeccionar» y pasa el cursor sobre los elementos del panel, sin editar nada. Qué observar: qué parte de la página se resalta, cuál es su nombre y qué tamaño tiene
- Abre la página principal de un sitio público de noticias o de una tienda y señala, sin inspeccionar nada, el encabezado, la barra de navegación, el hero y el pie. Qué observar: qué zonas se repiten en las páginas internas del mismo sitio y cuáles cambian

**La idea clave:** Antes de pedir un cambio, di en qué zona ocurre: «en el hero» y «en el pie» son dos lugares distintos para la IA, aunque para ti sea «la página».

## Parte 2 · Las piezas con que se arma una página

Los componentes: botones, tarjetas, listas, tablas, capas emergentes, avisos y la navegación, cada uno con su nombre y su pedido preciso.

### 03. Botones y enlaces: cada acción tiene su jerarquía

La diferencia entre un botón y un enlace, los tres tipos de botón y cómo se pide que una acción importe más o menos.

- El timbre y el cartel: un botón hace algo, un enlace lleva a otro lugar
- Botón primario (*primary button*): la acción principal, una sola por zona
- Botón secundario (*secondary button*) y botón fantasma (*ghost button*, *text button*): las acciones que acompañan sin competir
- Botón de peligro (*destructive button*): eliminar y cancelar, y por qué no se parecen al primario
- Enlace (*link*), botón de ícono (*icon button*) y botón flotante (*floating action button*, FAB)
- Tamaños, etiquetas y la regla del verbo: «Comprar ahora», no «Aceptar»

**Laboratorios**

- Taller de botones: cambia el tipo (primario, secundario, fantasma), el tamaño y la etiqueta de un botón y mira cómo se llama cada combinación
- Tres botones iguales: pon tres botones primarios en la misma zona y mira que ninguno gana; reordénalos hasta que la jerarquía quede clara

**La idea clave:** Una pantalla tiene una acción principal: si todos los botones gritan igual, el usuario no sabe cuál tocar y la IA tampoco sabe cuál destacar.

### 04. Mostrar contenido: tarjetas, listas, tablas y carruseles

Los componentes que organizan información y las diferencias entre ellos, para elegir el correcto y pedirlo por su nombre.

- El catálogo de la tienda: la misma información, mostrada de cinco maneras
- Tarjeta (*card*): imagen, título, texto y acción en un solo bloque
- Lista (*list*) y tabla (*table*): cuándo una fila basta y cuándo se necesitan columnas
- Pestañas (*tabs*) y acordeón (*accordion*): esconder contenido sin sacarlo de la página
- Carrusel (*carousel*, *slider*): para qué sirve, para qué no y por qué muchas personas nunca ven la tercera imagen
- Avatar (*avatar*), insignia (*badge*) y etiqueta (*tag*): los detalles pequeños que dan contexto
- Imágenes, ilustraciones y vídeo: proporción, recorte y texto sobre una imagen

**Laboratorios**

- Cuatro formas de mostrar lo mismo: cambia los productos de Alimentos Ejemplo entre tarjetas, lista, tabla y carrusel y mira cuál se lee mejor con 5, con 50 y con 500
- Pestañas o acordeón: reparte el contenido de una página de producto (descripción, ingredientes, preguntas) en pestañas y en acordeón y mira cuál esconde mejor lo importante
- Insignias y avatares: agrega una insignia «Nuevo» y un contador a una tarjeta y mira cómo se llama cada elemento

**La idea clave:** Elegir el componente es decidir cómo se lee: la tabla compara, la tarjeta invita, la lista recorre y el carrusel esconde.

### 05. Capas y avisos: modales, cajones, tooltips y notificaciones

Lo que aparece encima de la página y avisa algo al usuario, con su nombre y su nivel de molestia.

- El mesero y el cartel: lo que interrumpe y lo que avisa sin interrumpir
- Modal o diálogo (*modal*, *dialog*): una ventana que bloquea el resto hasta que se responde
- Cajón (*drawer*, *side sheet*): un panel que se desliza desde un lado
- *Tooltip* (globo de ayuda) y *popover* (globo con contenido): la diferencia entre pasar el cursor y hacer clic
- Notificación o *toast* (aviso temporal) y *snackbar*: confirmar sin interrumpir
- *Banner* (aviso fijo) y alerta (*alert*): el mensaje que se queda hasta que se resuelve
- El nivel de molestia: de qué manera avisar según lo grave que es
- Cookies, suscripciones y ventanas que se abren solas: las malas prácticas más comunes

**Laboratorios**

- Elige el aviso: da un evento (se guardó el pedido, falló el pago, hay una promoción) y arrastra el componente correcto; mira por qué los demás molestan de más
- Modal, cajón o popover: abre el mismo contenido de tres maneras y mira qué parte de la página queda bloqueada en cada una

**La idea clave:** El aviso debe molestar en proporción a lo grave del hecho: un *toast* confirma, un modal exige una decisión y un *banner* no se va hasta que se resuelve.

### 06. Navegar, buscar y filtrar: cómo se encuentra lo que se busca

Los componentes con que el usuario se mueve por un sitio grande y encuentra lo que quiere entre cientos de cosas.

- La biblioteca y su índice: tres maneras de encontrar un libro
- Menú, submenú y menú desplegable (*dropdown menu*, *mega menu*): organizar muchos enlaces
- Buscador (*search bar*): el cuadro, las sugerencias que aparecen al escribir y el resultado vacío
- Filtros (*filters*) y ordenamiento (*sort*): reducir la lista y cambiar su orden
- Chips (*chips*): los filtros aplicados que se ven y se quitan con una equis
- Paginación (*pagination*), «cargar más» (*load more*) y desplazamiento infinito (*infinite scroll*)
- Indicador de pasos (*stepper*) y barra de progreso (*progress bar*): decir dónde está el usuario en un proceso

**Laboratorios**

- Catálogo con filtros: filtra los productos de Alimentos Ejemplo por categoría y precio y mira cómo se llaman el panel, los chips y el contador de resultados
- Paginación contra desplazamiento infinito: recorre 200 productos de las dos maneras y mira dónde se pierde el pie de página
- Buscador que se equivoca: escribe una búsqueda sin resultados y mira cuál de tres pantallas vacías ayuda de verdad

**Prácticas**

- Abre el catálogo público de componentes component.gallery y busca «pagination», «tabs» y «toast». Qué observar: qué nombres distintos le da cada sistema de diseño al mismo componente

**La idea clave:** El usuario no recorre el sitio, lo consulta: un buen buscador y buenos filtros valen más que un menú con cien enlaces.

## Parte 3 · Formularios y estados

Cómo pide datos una página y cómo se ve cada componente según lo que le esté pasando.

### 07. Formularios: campos, etiquetas y validación

Cada pieza de un formulario con su nombre, las reglas para que se llene sin errores y cómo se pide un mensaje de error útil.

- El formulario en papel: lo que se pide, cómo se llena y qué pasa si se hace mal
- Campo de texto (*text field*, *input*), etiqueta (*label*) y marcador de posición (*placeholder*): por qué el *placeholder* no reemplaza a la etiqueta
- Lista desplegable (*select*, *dropdown*), casilla (*checkbox*) y botón de opción (*radio button*): elegir una o varias
- Interruptor (*toggle*, *switch*) y deslizador (*slider*): dos maneras de elegir sin escribir
- Selector de fecha (*date picker*), carga de archivos (*file upload*) y campos con formato (teléfono, tarjeta)
- Validación (*validation*): cuándo avisar, mientras se escribe o al enviar
- Mensajes de error (*error messages*): qué pasó, dónde y cómo se arregla, sin culpar al usuario
- Pocos campos, bien agrupados: por qué cada campo de más pierde clientes

**Laboratorios**

- Armador de formularios: arrastra los campos de un formulario de suscripción de Alimentos Ejemplo y mira cómo se llama cada uno y qué componente conviene para cada dato
- Casilla, opción o interruptor: da diez decisiones (aceptar términos, elegir el tamaño, recibir avisos) y elige el componente; el laboratorio explica cuál sobra
- El error útil: escribe mal un correo, un teléfono y una fecha y compara tres mensajes de error, el que culpa, el vago y el que ayuda

**Prácticas**

- Abre un formulario público de registro o de contacto, déjalo vacío y presiona enviar sin escribir nada, sin enviar datos reales. Qué observar: cuándo aparecen los errores, cómo se marcan y si el mensaje dice cómo arreglarlos

**La idea clave:** Un formulario bien hecho se llena sin pensar y, cuando falla, dice qué pasó y cómo arreglarlo; el mensaje de error es parte del producto, no un trámite.

### 08. Los estados: cómo cambia cada componente según lo que le pasa

Un componente no es una imagen fija: tiene un estado normal, uno al pasar el cursor, uno al enfocar, uno deshabilitado, uno cargando y uno de error.

- El semáforo: un mismo objeto con varias caras según el momento
- Normal (*default*), al pasar el cursor (*hover*), enfocado (*focus*) y presionado (*active*, *pressed*)
- Deshabilitado (*disabled*): por qué un botón se apaga y cómo avisar la razón
- Cargando (*loading*): rueda de espera (*spinner*) y esqueleto (*skeleton*) y cuándo usar cada uno
- Vacío (*empty state*): la pantalla sin datos y cómo convertirla en una invitación a actuar
- Error (*error*) y éxito (*success*): cómo se ven, qué dicen y cuánto duran
- Seleccionado (*selected*), activo en el menú (*current*) y arrastrado (*dragged*): los estados de la navegación y de las listas
- El pedido que olvida los estados: por qué la IA entrega la cara normal y deja las demás sin hacer

**Laboratorios**

- Un botón, todos sus estados: cambia el estado de un botón (normal, hover, foco, activo, deshabilitado, cargando) y mira cómo se llama y cómo se pide cada uno
- Cargando contra esqueleto: simula una conexión lenta y mira qué se siente con una rueda, con un esqueleto y con nada
- La pantalla vacía: borra todos los pedidos de un tablero de Alimentos Ejemplo y compara tres estados vacíos, el blanco, el que explica y el que invita a actuar

**La idea clave:** Pide siempre los estados además de la cara normal: la mayoría de los problemas de una interfaz ocurren en el estado que nadie diseñó.

## Parte 4 · El aspecto: disposición, color, sistemas y accesibilidad

Cómo se ordenan las cosas en la pantalla, cómo se eligen letras y colores, qué es un sistema de diseño y cómo se cuida que todas las personas puedan usar la página.

### 09. Disposición: rejilla, espaciado, alineación y jerarquía visual

Las palabras con que se pide más aire, más orden o más claridad sin decir «que se vea más bonito».

- La mesa bien puesta: lo que hace que una página se vea ordenada sin saber por qué
- Rejilla (*grid*), columnas (*columns*) y contenedor (*container*): el esqueleto invisible de la página
- Margen (*margin*) y relleno (*padding*): el espacio por fuera y por dentro de cada caja
- Espaciado (*spacing*) y espacio en blanco (*whitespace*): la regla de la escala de 4 u 8 puntos
- Alineación (*alignment*): izquierda, centro y justificado, y qué se lee mejor
- Jerarquía visual (*visual hierarchy*): tamaño, peso, color y posición para guiar la mirada
- Proximidad y agrupación: lo que está cerca se lee como relacionado

**Laboratorios**

- Margen y relleno: mueve los deslizadores de margen y de relleno de una tarjeta y mira qué parte crece, cuál es la de afuera y cuál la de adentro
- La rejilla invisible: activa la rejilla de 12 columnas sobre la página de Alimentos Ejemplo y mueve las secciones entre columnas
- Jerarquía en tres segundos: mira una página una vez y marca qué viste primero; cambia tamaños y pesos hasta que lo primero sea lo importante

**La idea clave:** Más aire, más orden y más contraste entre lo importante y lo secundario resuelven casi todo lo que llamamos «que se vea más profesional».

### 10. Página adaptable: del escritorio al celular

Cómo una misma página cambia de forma según el tamaño de la pantalla y cómo se pide que se vea bien en el teléfono.

- El agua y el vaso: el mismo contenido toma la forma del recipiente
- Diseño adaptable (*responsive design*) y puntos de quiebre (*breakpoints*): el ancho en que la página cambia de disposición
- Móvil primero (*mobile first*): por qué se diseña primero para el celular
- Qué cambia entre pantallas: columnas que se apilan, menú que se esconde, tablas que se desplazan
- Zonas táctiles (*touch targets*): el tamaño mínimo de un botón para un dedo
- Orientación (*portrait*, *landscape*) y la pantalla con muesca o con teclado abierto
- Revisar en el celular: cómo comprobar el resultado antes de aprobarlo

**Laboratorios**

- Estira la página: arrastra el ancho de la pantalla y mira dónde caen los puntos de quiebre, cómo se apilan las columnas y cuándo aparece el menú hamburguesa
- Dedo y cursor: toca una página con botones de 24, 32 y 48 puntos y mira cuántos clics se fallan
- El pedido que olvida el celular: compara lo que entrega una IA cuando pides «una página» y cuando pides «una página que se vea bien a 360 píxeles de ancho»

**Prácticas**

- En el navegador, abre las herramientas del desarrollador con F12 y activa la vista de dispositivo móvil sobre un sitio público. Qué observar: a qué ancho cambia el menú y qué se apila

**La idea clave:** La mayoría de tus visitantes llega desde un celular: pide el cambio para el celular y revísalo en el celular antes de dar nada por bueno.

### 11. Tipografía, color e íconos

Las palabras con que se pide cambiar las letras, los colores y las imágenes pequeñas de una página.

- La ropa de la página: letras y colores que dicen quién es la marca
- Familia tipográfica (*font family*), con serifa (*serif*) y sin serifa (*sans-serif*): cómo elegir y cuántas usar
- Tamaño (*size*), peso (*weight*), interlineado (*line height*) y ancho de línea: lo que hace una lectura cómoda
- Paleta de colores (*color palette*): primario, secundario, de acento y neutros
- Colores semánticos: el rojo de error, el verde de éxito, el ámbar de aviso y el azul de información
- Contraste (*contrast*) y modo oscuro (*dark mode*): cómo se ve la misma paleta de noche
- Íconos (*icons*): estilo lineal o relleno, tamaño y cuándo llevan texto
- Nombrar un color sin inventar: valores hexadecimales, nombres y cómo pedirlo por referencia

**Laboratorios**

- Probador de letras: cambia familia, tamaño, peso e interlineado de un texto de Alimentos Ejemplo y mira cuál combinación se lee mejor en el celular
- Paleta con rol: asigna los colores de la marca a primario, acento, éxito y error y mira la página completa pintarse
- Claro y oscuro: activa el modo oscuro y mira qué colores se rompen, qué íconos desaparecen y qué sombras sobran

**La idea clave:** Pide la tipografía y el color por sus roles («color de acento», «texto secundario»), no por tonos sueltos: así cambian todos a la vez y combinan.

### 12. Sistemas de diseño: tokens, componentes y bibliotecas

Qué es un sistema de diseño, por qué hace que una página se vea coherente y cómo se aprovecha al pedirle cosas a una IA, sin entrar en el código.

- El manual de la cadena de tiendas: todas se ven igual porque siguen el mismo manual
- Sistema de diseño (*design system*): reglas, componentes y documentación en un solo lugar
- Tokens de diseño (*design tokens*): los valores con nombre, como «color primario» o «espacio mediano»
- Biblioteca de componentes (*component library*) y guía de estilo (*style guide*): la diferencia entre ambas
- Ejemplos públicos: Material Design de Google, Fluent de Microsoft, Carbon de IBM y Polaris de Shopify
- Herramientas de diseño y de IA que usan estos sistemas: de un diseño en Figma a una página generada
- Variantes y reutilización: un botón, muchos usos, un solo lugar donde cambiarlo
- Cómo pedirle a la IA que use el sistema de la empresa en lugar de inventar uno nuevo

**Laboratorios**

- Cambia un token, cambia todo: mueve el color primario y el radio de las esquinas y mira cómo se transforman a la vez los botones, las tarjetas y los campos de la página
- Tres sistemas, el mismo botón: mira un botón y un campo en Material, Fluent y Carbon y compara cómo se llama y cómo se ve lo mismo
- Página sin sistema: compara dos versiones de una página, una con reglas y otra donde cada botón es distinto, y cuenta las inconsistencias

**Prácticas**

- Abre la documentación pública de Material Design y busca el componente «Button» y la sección de «Color». Qué observar: cuántas variantes de botón define y cómo se llaman los roles de color

**La idea clave:** Un sistema de diseño es el vocabulario de la empresa convertido en piezas: si tu IA lo conoce, cada pedido sale coherente con todo lo demás.

### 13. Accesibilidad: que todas las personas puedan usar la página

Las cuatro prácticas básicas que puedes pedir y verificar sin ser técnico, y por qué ayudan a todos y no solo a quien tiene una discapacidad.

- La rampa y la escalera: lo que se hace para algunas personas termina sirviendo a todas
- Contraste suficiente (*color contrast*): las razones 4,5 a 1 y 3 a 1 de las pautas WCAG (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web)
- Texto alternativo (*alt text*): describir la imagen para quien no la ve y cómo se pide
- Teclado (*keyboard navigation*) y foco visible (*focus indicator*): usar la página sin ratón
- Lector de pantalla (*screen reader*), etiquetas y orden de lectura: cómo escucha la página una persona ciega
- No depender solo del color, subtítulos y tamaños de letra ajustables
- Pedirle a la IA que revise la accesibilidad de lo que generó y qué no puede comprobar por sí sola

**Laboratorios**

- Medidor de contraste: elige el color del texto y del fondo de un botón y mira la razón de contraste, si pasa o no pasa y una alternativa que sí pasa
- Solo con el teclado: recorre la página de Alimentos Ejemplo con Tab y Enter, y mira dónde se pierde el foco y cuáles botones no se alcanzan
- Cómo la ve una persona daltónica: activa filtros de daltonismo sobre un gráfico del tablero y mira qué colores se confunden

**Prácticas**

- Abre el verificador de contraste de WebAIM (webaim.org/resources/contrastchecker) y prueba el color del texto y del fondo de la página de tu empresa. Qué observar: qué razón da, si pasa el nivel AA y qué color de texto lo arregla

**La idea clave:** La accesibilidad se pide y se verifica con cuatro cosas concretas, contraste, texto alternativo, teclado y foco visible, y se revisa antes de publicar, no después.

### 14. Las reglas de una buena interfaz: jerarquía, orden, un solo desplazamiento, espacio y palabras claras

Las buenas prácticas que hacen que una página se entienda sin explicarla, cómo reconocer cuando se rompen y cómo exigírselas a la IA en cada pedido.

- La señalización de un aeropuerto: nadie la lee entera, y aun así todos encuentran su puerta
- Jerarquía visual y jerarquía tipográfica (*type scale*): pocos tamaños bien escalonados para título, subtítulo, texto y notas, y no más de dos familias de letra
- Lo más relevante, primero: cómo se recorre una pantalla (los patrones de lectura en F y en Z), arriba lo que decide, la acción principal donde el ojo la espera y los datos clave del tablero en la primera fila
- Un solo desplazamiento: evitar el desplazamiento dentro de otro desplazamiento (*nested scroll*, scroll anidado) y el desplazamiento horizontal (*horizontal scroll*), sobre todo en el celular, y qué hacer con las tablas anchas
- Espaciado suficiente y agrupación: espacio en blanco (*white space*), proximidad para mostrar qué va junto y áreas táctiles del tamaño de un dedo
- Intuitivo quiere decir conocido: convenciones, consistencia y señales de uso (*affordance*), con las heurísticas de Nielsen como lista de control
- Vocabulario sin ambigüedad: el microtexto (*microcopy*), botones con verbo («Guardar cambios», no «Aceptar»), un solo término por concepto y mensajes de error que dicen qué hacer
- Las reglas de la casa para la IA: una lista corta de buenas prácticas que se pega al inicio de cada pedido y se revisa en cada resultado

**Laboratorios**

- Detector de malas prácticas: activa en la página de Alimentos Ejemplo un scroll anidado, un desplazamiento horizontal, espaciado apretado o una jerarquía plana, y mira el problema, cómo se llama y el pedido que lo arregla
- Escala tipográfica: mueve el tamaño del título, el subtítulo y el texto, y mira cuándo se distingue cada nivel y cuándo todo parece igual de importante
- ¿Dónde mira primero?: reordena las tarjetas del tablero de ventas y mira el recorrido de lectura y cuánto tarda en encontrarse el dato que decide
- Palabras que no se confunden: elige entre etiquetas ambiguas y claras para botones y mensajes, y mira cuántas personas simuladas se equivocan con cada una

**Prácticas**

- Abre un sitio público en el navegador, activa la vista de celular de las herramientas del desarrollador y recorre la página sin editar nada. Qué observar: si aparece desplazamiento horizontal, si hay una zona con su propio desplazamiento dentro de la página y si los botones tienen espacio suficiente para el dedo

**La idea clave:** Una buena interfaz se entiende sin explicarla: jerarquía clara, lo importante primero, un solo desplazamiento, espacio para respirar y palabras que significan una sola cosa.

## Parte 5 · Patrones y cómo pedirle a la IA

Las páginas completas que se repiten, el método para pedir cambios precisos y el proyecto final.

### 15. Patrones de página: aterrizaje, tablero, formulario por pasos, lista con detalle y configuración

Las cinco plantillas que cubren casi todo lo que se pide, con las piezas de cada una y lo que suele salir mal.

- Las plantillas de la oficina: casi toda pantalla es una variación de unas pocas
- Página de aterrizaje (*landing page*): hero, beneficios, prueba social (*social proof*), precios y llamada a la acción
- Tablero (*dashboard*): tarjetas de indicador, gráficos, filtros y la jerarquía de lo que se mira primero
- Formulario de varios pasos (*multi-step form*, *wizard*): pasos, progreso, volver y guardar
- Lista con detalle (*master-detail*): la lista a la izquierda y el elemento a la derecha
- Configuración o ajustes (*settings*): secciones, interruptores y el botón de guardar
- Otras páginas que se piden a menudo: inicio de sesión, error 404, confirmación y carrito
- Cómo describir un patrón completo con las piezas que ya sabes nombrar

**Laboratorios**

- Reconoce el patrón: mira diez capturas de pantallas reales y arrastra cada una a su patrón; el laboratorio marca las piezas que lo delatan
- Arma un tablero: el tablero de ventas de Tomás Quintero, el analista de inteligencia de negocios de Alimentos Ejemplo, con las piezas del curso, y mira cómo cambia la lectura al mover la jerarquía
- Formulario de tres pasos: convierte un formulario largo en tres pasos y mira cuántos abandonan en cada versión

**Prácticas**

- Abre la página de aterrizaje de un producto público y haz una lista de sus secciones de arriba abajo. Qué observar: cuántas secciones tiene, en qué orden aparecen el precio y la prueba social y dónde se repite el botón principal

**La idea clave:** Antes de describir una pantalla desde cero, nómbrala como un patrón: «una página de aterrizaje con hero, tres beneficios y precios» ya dice el noventa por ciento.

### 16. Cómo pedirle cambios a la IA: de vago a preciso

El método completo para escribir un pedido que una IA cumple a la primera, y el flujo de revisar, corregir y no romper lo que ya estaba bien.

- El encargo al maestro de obras: dónde, qué, cómo y con qué cuidado
- La fórmula del pedido: componente, estado, lugar, cambio y qué no tocar
- Dar referencias: una captura, un sitio parecido o un componente del sistema de diseño
- Un cambio a la vez: por qué los pedidos largos se ejecutan a medias y cómo partirlos
- Usar capturas de pantalla (*screenshots*): marcar lo que se ve mal y pedir que se lea la imagen
- Revisar el resultado en el celular, en los estados y con el teclado: la lista de comprobación de tres minutos
- Qué hacen las herramientas de hoy: IA que genera páginas, edita con un clic y propone variantes (v0, Lovable, Claude y otras, como ejemplos públicos)
- Cuando la IA se equivoca: deshacer, versionar y pedir de nuevo con más contexto
- Proyecto final: el pedido completo de Andrea para la página y el tablero de Alimentos Ejemplo

**Laboratorios**

- Redactor de pedidos: pega un pedido vago de Andrea y mira cómo se transforma, paso a paso, en uno que nombra el componente, el estado, el lugar y lo que no se toca
- Antes y después: elige un pedido y mira lado a lado la página que produce la versión vaga y la que produce la precisa
- Un cambio a la vez: parte un pedido de siete cambios en siete pedidos y mira qué queda mal en el pedido largo
- Lista de revisión: aprueba o rechaza un resultado marcando celular, estados, contraste y teclado, y mira lo que se te pasó

**Prácticas**

- Con el panel «Inspeccionar» abierto en un sitio público, fuerza el estado «:hover» de un botón y luego «:focus», sin editar nada. Qué observar: qué cambia en cada estado y cómo se lo pedirías a la IA

**La idea clave:** Un buen pedido a la IA dice qué componente, en qué estado, dónde, qué cambia y qué se queda igual, y se pide de a un cambio y se revisa en el celular.
