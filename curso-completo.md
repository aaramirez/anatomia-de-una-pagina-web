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
- Menú hamburguesa (*hamburger menu*): el icono de tres rayas que esconde el menú en el celular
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
- Botón principal (*primary button*): la acción principal, una sola por zona
- Botón secundario (*secondary button*) y botón fantasma (*ghost button*, *text button*): las acciones que acompañan sin competir
- Botón de peligro (*destructive button*): eliminar y cancelar, y por qué no se parecen al principal
- Enlace (*link*), botón de icono (*icon button*) y botón flotante (*floating action button*, FAB)
- Tamaños, etiquetas y la regla del verbo: «Comprar ahora», no «Aceptar»

**Laboratorios**

- Taller de botones: cambia el tipo (principal, secundario, fantasma), el tamaño y el texto de un botón y mira cómo se llama cada combinación
- Tres botones iguales: pon tres botones principales en la misma zona y mira que ninguno gana; reordénalos hasta que la jerarquía quede clara

**La idea clave:** Una pantalla tiene una acción principal: si todos los botones gritan igual, el usuario no sabe cuál tocar y la IA tampoco sabe cuál destacar.

### 04. Mostrar contenido: tarjetas, listas, tablas y carruseles

Los componentes que organizan información y las diferencias entre ellos, para elegir el correcto y pedirlo por su nombre.

- El catálogo de la tienda: la misma información, mostrada de cinco maneras
- Tarjeta (*card*): imagen, título, texto y acción en un solo bloque
- Lista (*list*) y tabla (*table*): cuándo una fila basta y cuándo se necesitan columnas
- Pestañas (*tabs*) y acordeón (*accordion*): esconder contenido sin sacarlo de la página
- Carrusel (*carousel*, *slider*): para qué sirve, para qué no y por qué muchas personas nunca ven la tercera imagen
- Avatar (*avatar*), insignia (*badge*) y chip (*chip*): los detalles pequeños que dan contexto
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
- Campo de texto (*text field*, *input*), etiqueta del campo (*label*) y marcador de posición (*placeholder*): por qué el *placeholder* no reemplaza a la etiqueta del campo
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

### 09. Disposición: cuadrícula, espaciado, alineación y jerarquía visual

Las palabras con que se pide más aire, más orden o más claridad sin decir «que se vea más bonito».

- La mesa bien puesta: lo que hace que una página se vea ordenada sin saber por qué
- Cuadrícula (*grid*), columnas (*columns*) y contenedor (*container*): el esqueleto invisible de la página
- Margen (*margin*) y relleno (*padding*): el espacio por fuera y por dentro de cada caja
- Espaciado (*spacing*) y espacio en blanco (*whitespace*): la regla de la escala de 4 u 8 puntos
- Alineación (*alignment*): izquierda, centro y justificado, y qué se lee mejor
- Jerarquía visual (*visual hierarchy*): tamaño, peso, color y posición para guiar la mirada
- Proximidad y agrupación: lo que está cerca se lee como relacionado

**Laboratorios**

- Margen y relleno: mueve los deslizadores de margen y de relleno de una tarjeta y mira qué parte crece, cuál es la de afuera y cuál la de adentro
- La cuadrícula invisible: activa la cuadrícula de 12 columnas sobre la página de Alimentos Ejemplo y mueve las secciones entre columnas
- Jerarquía en tres segundos: mira una página una vez y marca qué viste primero; cambia tamaños y pesos hasta que lo primero sea lo importante

**La idea clave:** Más aire, más orden y más contraste entre lo importante y lo secundario resuelven casi todo lo que llamamos «que se vea más profesional».

### 10. Página adaptable: del escritorio al celular

Cómo una misma página cambia de forma según el tamaño de la pantalla y cómo se pide que se vea bien en el teléfono.

- El agua y el vaso: el mismo contenido toma la forma del recipiente
- Diseño adaptable (*responsive design*) y puntos de quiebre (*breakpoints*): el ancho en que la página cambia de disposición
- Móvil primero (*mobile first*): por qué se diseña primero para el celular
- Qué cambia entre pantallas: columnas que se apilan, menú que se esconde, tablas que se desplazan
- Áreas táctiles (*touch targets*): el tamaño mínimo de un botón para un dedo
- Orientación (*portrait*, *landscape*) y la pantalla con muesca o con teclado abierto
- Revisar en el celular: cómo comprobar el resultado antes de aprobarlo

**Laboratorios**

- Estira la página: arrastra el ancho de la pantalla y mira dónde caen los puntos de quiebre, cómo se apilan las columnas y cuándo aparece el menú hamburguesa
- Dedo y cursor: toca una página con botones de 24, 32 y 48 puntos y mira cuántos clics se fallan
- El pedido que olvida el celular: compara lo que entrega una IA cuando pides «una página» y cuando pides «una página que se vea bien a 360 píxeles de ancho»

**Prácticas**

- En el navegador, abre las herramientas del desarrollador con F12 y activa la vista de dispositivo móvil sobre un sitio público. Qué observar: a qué ancho cambia el menú y qué se apila

**La idea clave:** En muchos negocios, buena parte de las visitas llega desde un celular: pide el cambio para el celular y revísalo en el celular antes de dar nada por bueno.

### 11. Tipografía, color e iconos

Las palabras con que se pide cambiar las letras, los colores y las imágenes pequeñas de una página.

- La ropa de la página: letras y colores que dicen quién es la marca
- Familia tipográfica (*font family*), con serifa (*serif*) y sin serifa (*sans-serif*): cómo elegir y cuántas usar
- Tamaño (*size*), peso (*weight*), interlineado (*line height*) y ancho de línea: lo que hace una lectura cómoda
- Paleta de colores (*color palette*): principal, secundario, de acento y neutros
- Colores semánticos: el rojo de error, el verde de éxito, el ámbar de aviso y el azul de información
- Contraste (*contrast*) y modo oscuro (*dark mode*): cómo se ve la misma paleta de noche
- Íconos (*icons*): estilo lineal o relleno, tamaño y cuándo llevan texto
- Nombrar un color sin inventar: valores hexadecimales, nombres y cómo pedirlo por referencia

**Laboratorios**

- Probador de letras: cambia familia, tamaño, peso e interlineado de un texto de Alimentos Ejemplo y mira cuál combinación se lee mejor en el celular
- Paleta con rol: asigna los colores de la marca a principal, acento, éxito y error y mira la página completa pintarse
- Claro y oscuro: activa el modo oscuro y mira qué colores se rompen, qué iconos desaparecen y qué sombras sobran

**La idea clave:** Pide la tipografía y el color por sus roles («color de acento», «texto secundario»), no por tonos sueltos: así cambian todos a la vez y combinan.

### 12. Sistemas de diseño: tokens, componentes y bibliotecas

Qué es un sistema de diseño, por qué hace que una página se vea coherente y cómo se aprovecha al pedirle cosas a una IA, sin entrar en el código.

- El manual de la cadena de tiendas: todas se ven igual porque siguen el mismo manual
- Sistema de diseño (*design system*): reglas, componentes y documentación en un solo lugar
- Tokens de diseño (*design tokens*): los valores con nombre, como «color principal» o «espacio mediano»
- Biblioteca de componentes (*component library*) y guía de estilo (*style guide*): la diferencia entre ambas
- Ejemplos públicos: Material Design de Google, Fluent de Microsoft, Carbon de IBM y Polaris de Shopify
- Herramientas de diseño y de IA que usan estos sistemas: de un diseño en Figma a una página generada
- Variantes y reutilización: un botón, muchos usos, un solo lugar donde cambiarlo
- Cómo pedirle a la IA que use el sistema de la empresa en lugar de inventar uno nuevo

**Laboratorios**

- Cambia un token, cambia todo: mueve el color principal y el radio de las esquinas y mira cómo se transforman a la vez los botones, las tarjetas y los campos de la página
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

- Abre el verificador de contraste de WebAIM y prueba el color del texto y del fondo de la página de tu empresa. Qué observar: qué razón da, si pasa el nivel AA y qué color de texto lo arregla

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

---

# Botones y enlaces: cada acción tiene su jerarquía

*Andrea le pide a una inteligencia artificial (IA) que «el botón resalte más» y la IA resalta el que no era. En este capítulo aprendes la diferencia entre un botón y un enlace, los tipos de botón (principal, secundario, fantasma, de peligro y de icono), el botón flotante y la regla del verbo, y practicas cómo se pide que una acción importe más o menos sin que todas compitan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html.

«Que el botón resalte más», le escribió **Andrea Salas** a una inteligencia artificial (*artificial intelligence*, IA), y la IA lo cumplió… con el botón «Ingresar» del encabezado (*header*). Ella pensaba en «Ver productos», el del *hero*, la zona grande de la portada. En la página de inicio de **Alimentos Ejemplo** hay varios botones y varios enlaces, y todos se parecen más de lo que parece. Este capítulo los separa por **para qué sirven**, porque esa es la única manera de pedir que uno destaque sin que los demás compitan. Antes de seguir, repasa en una línea lo del [capítulo 2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html): cada botón de este capítulo vive dentro de una zona (el hero, una tarjeta, el boletín), y esa zona es parte de cómo se le pide.

## El timbre y el cartel: un botón hace algo, un enlace lleva a otro lugar

Piensa en una puerta. El **timbre** hace algo: suena, avisa, pasa algo en el momento. El **cartel** de la calle te lleva a otro lugar: «Centro, 3 km». No haces nada con él más que seguirlo. Esa es la diferencia entre un botón y un enlace:

- Un **botón** (*button*) **hace algo** en la página: agregar al carrito, suscribirse, guardar, eliminar. Después de pulsarlo, sigues en el mismo lugar y algo cambió.
- Un **enlace** (*link*) **lleva a otro lugar**: otra página, otra sección o un documento. Después de pulsarlo, estás en otro sitio.

> **Imagínalo así.** El timbre y el cartel. Cuando pulsas el timbre, algo ocurre ahí mismo (suena). Cuando sigues un cartel, te desplazas a otro lugar. Si le dices a la IA «pon un botón» cuando querías ir a otra página, o «pon un enlace» cuando querías que algo se guardara, estás mezclando timbre y cartel.

Hay una trampa: lo que se ve no siempre coincide con lo que hace. «Ver productos», en el hero, **parece** un botón (tiene fondo de color y esquinas redondeadas), pero lleva a otra página, así que por dentro es un enlace con aspecto de botón. Casi todos los sitios hacen esto. Para pedir cambios no importa: lo que tú ves y nombras es un botón principal. Sí importa para dos cosas: cómo se **comporta** (si abre otra página o hace algo) y cómo lo **ven** quienes usan un lector de pantalla (*screen reader*), algo que verás en el [capítulo 13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html). La buena práctica: al pedir un cambio, di **qué debe pasar** al pulsarlo, no solo cómo se ve.

*Diagrama: **Botón y enlace.** Dos columnas. A la izquierda, el botón: «Agregar al carrito» sobre una tarjeta de Alimentos Ejemplo, con una flecha que vuelve a la misma página y un cambio visible (la insignia del carrito pasa de «2» a «3»). A la derecha, el enlace: «Recetas» en la barra de navegación (*navigation bar*), con una flecha que sale hacia otra página. Debajo, la regla: «hace algo aquí = botón; lleva a otro lugar = enlace». Una nota aclara que «Ver productos» lleva a otra página aunque tenga aspecto de botón.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-diagrama-1))

| Pedido vago | Pedido preciso |
|---|---|
| «Que los menús se noten más» | «Pon los enlaces de la barra de navegación en verde y subrayados al pasar el puntero, y deja los demás textos igual» |

Un **enlace** (*link*) suele verse como texto con otro color, a veces subrayado. En Alimentos Ejemplo son los de la barra de navegación (Productos, Recetas, Nosotros, Contacto) y los del pie de página (*footer*). Un enlace dentro de un párrafo se llama **enlace en línea** (*inline link*).

## Botón principal: la acción principal, una sola por zona

El **botón principal** (*primary button*) es el de la acción más importante de una zona. Es el más visible: tiene fondo de color y letra clara. En el hero de Alimentos Ejemplo es «Ver productos», verde con letra crema. A veces se le llama **llamado a la acción** (*call to action*, CTA): la invitación a hacer lo que la página quiere que hagas.

La regla de oro: **una sola por zona**. Una zona es el hero, una tarjeta, el formulario del boletín. Cada zona tiene como mucho un botón principal. En las tarjetas, «Agregar al carrito» es secundario para no competir con el «Ver productos» del hero. Si hay tres botones con el mismo fondo en el mismo lugar, ninguno es el principal: el ojo no sabe adónde ir. La jerarquía visual es una forma de decirle al usuario «empieza por aquí».

Cuando un sitio dice «el botón primario», está hablando de este mismo. En este curso siempre se dice **botón principal**.

Las medidas van en px (píxeles, *pixel*: el punto más pequeño de la pantalla).

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón resalte más» | «Haz que el botón principal “Ver productos” del hero mida 48 px de alto, con el mismo verde, y deja el botón secundario como está» |

## Botón secundario y botón fantasma: las acciones que acompañan sin competir

Al lado del botón principal suele haber otra opción que no debe competir con él. Para eso hay dos tipos:

- El **botón secundario** (*secondary button*) tiene **borde y sin fondo**, o un fondo muy suave. En el hero es «Conoce nuestras recetas». Dice «también puedes hacer esto», con menos fuerza.
- El **botón fantasma** (*ghost button*, también *text button*) tiene **solo texto**, o solo un borde fino, sin fondo. En el encabezado es «Ingresar». Es la acción que existe pero no empuja.

Los catálogos de componentes usan otros nombres para lo mismo. En Material Design 3 hay varios tipos de botón; tres de ellos se parecen a los de este curso: el *filled* (con fondo) hace de botón principal, el *outlined* (con contorno) de secundario y el *text* (de texto) de fantasma. El sistema de GOV.UK tiene un botón de color fuerte para la llamada a la acción de la página y otro, secundario, para las demás, y pide **evitar varios botones fuertes en una misma página**. Cuando abras esos catálogos en la práctica, verás que cada sistema pone sus nombres, pero la **jerarquía** es la misma: uno fuerte, otro suave, otro casi invisible.

*Diagrama: **Tres niveles de énfasis.** Tres botones de Alimentos Ejemplo en fila, de más a menos fuerte: botón principal «Ver productos» (fondo verde, letra crema), botón secundario «Conoce nuestras recetas» (borde verde, sin fondo) y botón fantasma «Ingresar» (solo texto). Bajo cada uno, cuántos caben por zona («uno», «uno o dos», «los que haga falta») y su nombre en Material Design 3 (*filled*, *outlined*, *text*).* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Haz que las recetas estorben menos» | «Convierte el botón secundario “Conoce nuestras recetas” en un botón fantasma de solo texto y deja el botón principal igual» |
| «Que el ingreso no se pierda» | «Cambia el botón fantasma “Ingresar” a un botón secundario con borde verde de 2 px y deja el carrito igual» |

### Práctica (en el navegador): Mira cómo nombra los botones un catálogo público

Abre el catálogo de botones de Material Design 3 ([m3.material.io/components/buttons/overview](https://m3.material.io/components/buttons/overview)) y el del sistema de diseño de GOV.UK ([design-system.service.gov.uk/components/button](https://design-system.service.gov.uk/components/button/)). Solo vas a leer y mirar las imágenes, sin registrarte.

1. En el catálogo de Material, anota los tipos de botón que muestra y su nombre en inglés.
2. Relaciona cada uno con el principal, el secundario o el fantasma de este curso.
3. En el de GOV.UK, anota los tipos de botón que hay y cuándo recomienda usar el de color fuerte y cuándo el secundario.
4. Busca en ambos una frase sobre cuántos botones principales deben aparecer en una misma pantalla.

**Qué observar:** los nombres cambian de un sistema a otro, pero la idea es la misma: un botón de mucho énfasis, otro de menos y uno casi invisible. Observa también en qué lugar de la pantalla ponen cada tipo y qué textos usan en los ejemplos: casi todas empiezan con un verbo.

## Botón de peligro: eliminar y cancelar, y por qué no se parecen al principal

Algunas acciones **no se pueden deshacer**: borrar la cuenta, vaciar el carrito, cancelar un pedido. Para ellas se usa el **botón de peligro** (*destructive button*): casi siempre rojo, para avisar «aquí hay riesgo». Su color lo separa del botón principal, que invita a avanzar: uno invita, el otro advierte.

Ejemplo en la página del carrito de Alimentos Ejemplo: «Ir a pagar» es el botón principal (verde); «Seguir comprando» es un botón fantasma, y «Vaciar el carrito» es un botón de peligro, pero **pequeño y apartado**, porque no queremos que se pulse por accidente. Dos reglas:

- **No pongas el botón de peligro pegado al principal.** Se pulsan sin querer cuando están juntos.
- **Cancelar no es peligro.** «Cancelar» cierra una ventana sin consecuencias: se pide como botón fantasma o secundario. El rojo se guarda para lo que destruye algo.

Una buena práctica adicional: antes de una acción de peligro, una **ventana modal** (*modal*) pregunta «¿Seguro?». Las ventanas modales están en el [capítulo 5](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html).

| Pedido vago | Pedido preciso |
|---|---|
| «Que no se borre el carrito sin querer» | «Cambia “Vaciar el carrito” a un botón de peligro pequeño, en rojo, separado 32 px de “Ir a pagar”, y deja “Ir a pagar” igual» |

## Enlace, botón de icono y botón flotante

Tres variantes más que verás todos los días:

- El **botón de icono** (*icon button*) es un botón que usa solo un dibujo, sin texto: el carrito, la lupa, la equis para cerrar. Ahorra espacio, pero exige que el dibujo se entienda sin palabras. En Alimentos Ejemplo, el carrito del encabezado es un botón de icono, con su insignia «2» pegada. Un buen botón de icono tiene además un **nombre escrito** que solo escucha quien usa un lector de pantalla (por ejemplo, «Carrito, 2 productos»). Eso es del capítulo 13.
- El **botón flotante** (*floating action button*, FAB) es un botón de icono grande y redondo que **flota** sobre la página en una esquina, casi siempre abajo a la derecha, y no se mueve cuando te desplazas. Sirve para la acción principal de una pantalla, sobre todo en el celular (por ejemplo, «Chatea con nosotros»). Material Design 3 lo describe en su catálogo.
- El **enlace** ya lo conoces: texto que lleva a otro lugar. Si necesita parecer botón, sigue siendo un enlace por dentro.

*Diagrama: **La familia de botones de la página de Alimentos Ejemplo.** Seis ejemplos en dos filas, cada uno con su nombre en español y en inglés: botón principal «Ver productos» (*primary button*), botón secundario «Agregar al carrito» (*secondary button*), botón fantasma «Ingresar» (*ghost button*), botón de peligro «Vaciar el carrito» (*destructive button*), botón de icono del carrito con insignia (*icon button*) y botón flotante de chat en la esquina de una pantalla de celular (*floating action button*, FAB). Debajo de cada uno, una frase de cuándo usarlo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Pon el carrito más visible» | «Agranda el botón de icono del carrito de 40 a 48 px y deja la insignia como está» |
| «Que haya ayuda en el celular» | «En la vista de celular, agrega un botón flotante de icono de chat, abajo a la derecha, con el texto “Ayuda”, y no cambies el pie de página» |

## Tamaños, texto del botón y la regla del verbo: «Comprar ahora», no «Aceptar»

Los botones se piden en **tamaños** (*sizes*): pequeño, mediano y grande. Un botón pequeño sirve dentro de una tarjeta o una tabla; uno grande, para el llamado a la acción del hero. Dos medidas importan más que el nombre del tamaño: el **alto** del botón y el **espacio alrededor**, que decide si se puede pulsar sin errar. Los tamaños mínimos de las áreas táctiles son una regla pública (de Apple, de Material y de las pautas WCAG 2.2, *Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web) y se explican en el [capítulo 13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html). Aquí solo recuerda que **en el celular los botones deben ser más grandes que en el computador**, porque se tocan con el dedo.

El **texto del botón** es lo que más ayuda y lo que más se descuida. La regla del verbo: **el texto de un botón empieza con un verbo que dice qué pasa al pulsarlo**. «Comprar ahora», «Guardar cambios», «Agregar al carrito», «Enviar mensaje». Evita los genéricos: «Aceptar», «OK», «Enviar», «Sí». Quien lee «Aceptar» tiene que acordarse de qué pregunta venía, y si la ventana cambia de lugar, ya no sabe qué acepta. Estos textos pequeños de botones, avisos y campos se llaman **microtexto** (*microcopy*), y es de las cosas que más mejora una página con menos trabajo.

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón diga algo mejor» | «Cambia el texto del botón principal del boletín de “Suscribirme” a “Quiero recibir novedades” y deja su color y su tamaño igual» |
| «Que se pueda comprar más fácil» | «En cada tarjeta, haz que el botón “Agregar al carrito” ocupe todo el ancho y mida 44 px de alto; no cambies el texto» |

*Diagrama: **Así sí, así no.** Dos columnas. A la izquierda, «así no»: tres botones principales iguales en el mismo hero («Ver productos», «Ver recetas», «Ver ofertas») y una ventana «¿Guardar los cambios?» con un botón «Aceptar» que no dice qué se acepta. A la derecha, «así sí»: un botón principal («Ver productos»), un botón secundario («Conoce nuestras recetas») y un botón fantasma («Ver ofertas»), y la misma ventana con un botón «Guardar cambios» que dice qué hace. Una flecha entre las columnas dice «una acción principal por zona y un verbo en cada botón».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-diagrama-4))

*Diagrama: **Tamaños de botón.** Tres botones principales de Alimentos Ejemplo de distinto alto: pequeño (32 px), mediano (40 px) y grande (48 px), con la cota de su alto. A su derecha, dónde se usa cada uno: pequeño dentro de una tarjeta o de una tabla, mediano en formularios y el encabezado, grande en el hero y en el celular. Una nota recuerda que las medidas mínimas de las áreas táctiles (según las pautas WCAG 2.2, de accesibilidad web) son una regla pública que se explica en el capítulo 13.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-diagrama-5))

Con todo esto, ya puedes montar un botón de la nada y ponerle nombre. El primer laboratorio es un taller: cambias el tipo, el tamaño, el estado y el texto, y la página te dice cómo se llama la combinación y qué le sobra.

> **Laboratorio interactivo: Taller de botones**
>
> Elige el tipo de botón (principal, secundario, fantasma, de peligro o de icono), su tamaño (pequeño, mediano o grande), su estado (reposo, puntero encima, foco, presionado o deshabilitado) y el texto del botón. A la derecha o debajo verás el botón colocado en la parte del hero de Alimentos Ejemplo y su nombre completo en español e inglés. Si eliges un texto que no empieza con un verbo, como «Aceptar», la lectura te lo advierte. Cambia a la vista de celular para ver cómo cambia el tamaño.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-lab-1

El segundo laboratorio muestra qué pasa cuando no se respeta «una acción principal por zona».

> **Laboratorio interactivo: Tres botones iguales**
>
> Empiezas con tres botones principales en el hero de Alimentos Ejemplo: ninguno gana. Cambia el tipo de cada uno con su selector y reordénalos con las flechas hasta que la jerarquía quede clara: un solo botón principal, el primero de la fila, con un verbo, y el resto como secundario o fantasma. La lectura te dice qué te falta.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html#03-lab-2

La idea clave: **Una pantalla tiene una acción principal: si todos los botones gritan igual, el usuario no sabe cuál tocar y la IA tampoco sabe cuál destacar.**

### Pruébate

- **¿Cuál es la diferencia entre un botón y un enlace?**
  Respuesta: Un botón hace algo en la página (agregar al carrito, guardar). Un enlace lleva a otro lugar (otra página o sección). Un enlace puede tener aspecto de botón, pero por dentro sigue siendo un enlace.
- **¿Por qué debe haber un solo botón principal por zona?**
  Respuesta: Porque el principal le dice al usuario «empieza por aquí». Si hay varios iguales, ninguno destaca y el ojo no sabe dónde ir.
- **¿En qué se diferencian un botón secundario y un botón fantasma?**
  Respuesta: El secundario tiene borde (y a veces un fondo suave); el fantasma tiene solo texto o un borde muy fino. El fantasma es la acción más discreta.
- **Una pantalla tiene «Cancelar» en rojo y «Guardar cambios» en verde, uno al lado del otro. ¿Qué cambiarías?**
  Respuesta: «Cancelar» no destruye nada: debe ser un botón fantasma o secundario, no de peligro. El rojo se reserva para acciones como eliminar, y se separa del botón principal.
- **¿Qué es el microtexto y por qué mejora una página con poco trabajo?**
  Respuesta: Es el conjunto de textos pequeños de botones, avisos y campos (*microcopy*). Mejora la página porque cada botón dice qué pasa al pulsarlo, sin que haya que recordar una pregunta anterior.
- **¿Por qué «Aceptar» es un mal texto de botón?**
  Respuesta: Porque no dice qué pasa al pulsarlo. La regla del verbo pide un texto como «Guardar cambios» o «Comprar ahora» que se entienda sin recordar la pregunta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa que un botón sea **accesible** para quien usa un lector de pantalla?
   Pista: busca «accessible name button» y mira el capítulo 13 de este curso.
2. ¿Cuándo **no** conviene usar un botón flotante (FAB) aunque la acción sea importante?
   Pista: busca el componente «FAB» en Material Design 3 y lee la parte de cuándo no usarlo.
3. ¿Qué es la **ley de Fitts** y qué dice sobre el tamaño y la distancia de un botón?
   Pista: busca «ley de Fitts botones».
4. ¿Qué es una **prueba A/B** (*A/B test*) y cómo se usa para comparar dos textos de un mismo botón?
   Pista: busca «A/B testing button text» y el artículo «UI copy» de Nielsen Norman Group.

### Para saber más

- [Material Design 3: botones (inglés)](https://m3.material.io/components/buttons/overview) · catálogo
- [Material Design 3: botón flotante extendido (inglés)](https://m3.material.io/components/extended-fab/overview) · catálogo
- [GOV.UK Design System: Button (inglés)](https://design-system.service.gov.uk/components/button/) · catálogo
- [Apple Human Interface Guidelines: Buttons (inglés)](https://developer.apple.com/design/human-interface-guidelines/buttons) · referencia
- [Nielsen Norman Group: UI Copy (inglés)](https://www.nngroup.com/articles/ui-copy/) · referencia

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

---

# Capas y avisos: ventanas modales, paneles, descripciones y avisos emergentes

*Cuando Andrea Salas le pide a la inteligencia artificial (IA) «avísale al cliente que agregó algo al carrito», la IA tiene seis maneras de hacerlo y elige una al azar: una ventana que tapa toda la página, un cartelito que se va solo, una franja que no se quita. Este capítulo nombra lo que aparece encima de la página, enseña a medir cuánto molesta cada pieza y a pedir la que corresponde al hecho.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, probó la tienda con la primera versión que le entregó la inteligencia artificial (IA, *artificial intelligence*). Pidió algo simple: «avísale al cliente que agregó la avena al carrito». Cada vez que pulsaba «Agregar al carrito», toda la página se oscurecía y aparecía una ventana en el centro con un botón «Aceptar». Para comprar cuatro cajas había que cerrar cuatro ventanas. Andrea no sabía cómo llamar a lo que quería: algo que dijera «listo» y se fuera solo. Este capítulo es el vocabulario de todo lo que aparece **encima** de la página, y de la pregunta que decide cuál usar: **¿cuánto debe molestar este aviso?**

Repasa antes, si hace falta, cómo se nombran los [botones y los enlaces](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html) y las [piezas que muestran contenido](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html): casi todas las piezas de este capítulo los llevan adentro.

## El mesero y el cartel: lo que interrumpe y lo que avisa sin interrumpir

En un restaurante hay dos maneras de darte una noticia. El **mesero** se acerca a la mesa, te interrumpe la conversación y espera tu respuesta: «el plato que pidió se acabó, ¿qué prefiere?». El **cartel** de la pared dice «hoy no hay postre» y tú lo lees o no, sin que nadie te detenga. Las dos maneras son correctas. Lo que no es correcto es mandar al mesero a decirte que el baño está a la izquierda, ni dejar solo un cartel para avisar que la cocina se incendia.

> **Imagínalo así.** Una página tiene los mismos dos modos. La **ventana modal** es el mesero: se planta delante, frena todo y exige una respuesta. El **aviso emergente** y la **descripción emergente** son el cartel: están ahí, se leen si se quiere y no frenan nada. Entre los dos hay un punto medio, el **banner de alerta**, que es un cartel que no se descuelga hasta que se arregla el problema. Elegir bien es decidir cuánto de la atención de la persona merece el mensaje.

Todas estas piezas tienen algo en común: aparecen **encima** de lo que ya había. La página sigue debajo, a veces oscurecida, a veces intacta. Por eso se llaman **capas superpuestas** (*overlays*). Ojo: no son las «capas» del [capítulo 1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) (estructura, componentes, estados…), que son maneras de mirar una página; aquí la capa superpuesta es algo que se pone **sobre** la página. La capa superpuesta es el lugar; el **aviso** es lo que dice. En este capítulo van juntos porque casi siempre se piden juntos: «un aviso que…», «una ventana que…».

*Diagrama: **La escalera de la molestia.** Siete piezas de la más discreta (arriba) a la más insistente (abajo). Cada peldaño dice cómo se llama en español y en inglés, si el usuario lo pidió o llegó solo, y qué hace con la página: la descripción emergente solo aparece si la pides; el aviso emergente llega solo y se va solo; el banner de alerta se queda; la ventana modal bloquea todo. A la derecha, una barra de «molestia» crece del uno al cinco. Regla de lectura: cuanto más abajo, más caro es en atención y más grave debe ser el hecho que lo justifica.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-1))

## Ventana modal (*modal*, *dialog*): bloquea el resto hasta que se responde

La **ventana modal** (*modal*, también *dialog*) es una ventana que aparece en el centro de la página, **bloquea** todo lo demás y no se va hasta que la persona responde. Detrás se ve la página cubierta por un **velo oscuro** (*scrim*): es la señal de que lo de atrás no responde. Dentro lleva un título, una frase corta y, casi siempre, dos botones: un **botón principal** (*primary button*) con la acción y un **botón secundario** (*secondary button*) para echarse atrás. Arriba a la derecha suele haber un **botón de icono** (*icon button*) con una equis para cerrar.

En Alimentos Ejemplo se ve cuando el cliente pulsa «Vaciar carrito»: aparece «¿Vaciar el carrito?», con «Sí, vaciar carrito» y «Mantener productos». Detrás queda la página, con su **encabezado** (*header*), la franja de arriba con el logo y la navegación. Es un buen uso: la acción borra algo, no se puede deshacer fácil y conviene que la persona se detenga un segundo. Un modal bien hecho cumple cuatro cosas:

- **Pregunta algo que solo la persona puede decidir**, o muestra algo que necesita ver antes de seguir.
- **Se puede cerrar de tres maneras**: con el botón de cerrar, con la tecla Esc y, salvo decisiones graves, con un clic en el velo.
- **Sus botones llevan verbos**: «Sí, vaciar carrito» y «Mantener productos», no «Sí» y «No»; el **microtexto** (*microcopy*, los textos chicos de botones y avisos) lo trata el capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html).
- **El teclado se queda adentro**: mientras está abierto, la tecla Tab recorre solo sus botones y, al cerrarlo, el foco vuelve al botón que lo abrió (el **foco**, *focus*, es la marca de qué elemento recibe el teclado; el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) lo detalla).

*Diagrama: **Anatomía de una ventana modal.** La página de Alimentos Ejemplo oscurecida al fondo y, en el centro, una ventana «¿Vaciar el carrito?». Líneas con puntos azules salen a sus partes, con su nombre en español y en inglés: velo oscuro (*scrim*), ventana modal (*modal*), título, texto, botón de icono para cerrar (*icon button*), botón principal «Sí, vaciar carrito» (*primary button*) y botón secundario «Mantener productos» (*secondary button*). Una nota recuerda que la página de atrás no responde hasta cerrar la ventana.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Pregúntale al cliente si de verdad quiere vaciar el carrito» | «Al pulsar "Vaciar carrito", abre una ventana modal centrada con el título "¿Vaciar el carrito?", un botón principal "Sí, vaciar carrito" y un botón secundario "Mantener productos"; el velo oscuro no se cierra con un clic fuera y la tecla Esc equivale a "Mantener productos". No cambies el encabezado» |

El error clásico es usar la ventana modal para lo que no necesita una decisión: confirmar que algo se guardó, dar la bienvenida, anunciar una promoción. Una ventana que interrumpe para decir algo que no pide respuesta enseña a las personas a cerrarla sin leerla, y entonces el día que sí importa tampoco la leen. El estudio de Nielsen Norman Group sobre [diálogos modales y no modales](https://www.nngroup.com/articles/modal-nonmodal-dialog/) resume esta regla: interrumpir es caro y solo se justifica cuando lo que sigue depende de la respuesta.

### Práctica (en el navegador): Mira cómo definen una ventana modal los sistemas de diseño

Abre la página de diálogos de Material Design 3 (`https://m3.material.io/components/dialogs`) y recorre sus ejemplos. No hace falta escribir nada ni registrarse.

1. Busca el ejemplo de un diálogo básico y localiza, con los nombres de esta sección, el velo oscuro, el título, el texto y los botones.
2. Cuenta cuántos botones tiene cada diálogo y en qué orden están (la acción que cancela, ¿va a la izquierda o a la derecha de la que confirma?).
3. Lee los textos de los botones: ¿son verbos o respuestas como «Sí» y «No»?

**Qué observar:** Material tiene su propio nombre para cada parte (por ejemplo, llama *scrim* al velo y *dialog* a la ventana), pero la forma es la de la figura: título, texto corto y botones con una acción clara. Si los textos de los botones fueran «Aceptar» y «Cancelar» no sabrías qué se acepta sin leer todo.

## Panel deslizante (*drawer*, *side sheet*): un panel que se desliza desde un lado

El **panel deslizante** (*drawer*, también *side sheet* o *sheet*) es un panel que entra desde un borde de la pantalla, casi siempre el derecho, y se queda mientras la persona lo usa. A diferencia de la ventana modal, **no está pensado para una decisión** sino para **trabajar un rato sin salir de la página**: revisar el carrito, aplicar filtros, ver el detalle de una fila. La página de atrás sigue ahí, a veces con velo y a veces sin él; el panel ocupa una columna y deja ver el resto.

En Alimentos Ejemplo es el carrito. Al pulsar el botón de icono del carrito en el encabezado, el panel se desliza desde la derecha con las cajas elegidas, el total, un botón principal «Ir a pagar» y un **botón fantasma** (*ghost button*, sin fondo de color, solo texto o solo borde) «Seguir comprando». El cliente puede revisar, quitar una caja y seguir comprando sin perder el sitio donde estaba, porque nunca salió de la página. En el celular el panel suele ocupar casi todo el ancho y entonces se parece mucho a una ventana modal: la diferencia está en que entra por un lado y lleva más contenido. El ancho de una pieza se mide en **píxeles** (*pixel*, px), el punto más pequeño de la pantalla; el panel del pedido de abajo mide 360.

*Diagrama: **Tres maneras de abrir el mismo contenido.** Tres miniaturas de la página de Alimentos Ejemplo, una al lado de otra. A la izquierda, la ventana modal: centrada, con velo sobre toda la página. En el centro, el panel deslizante: una columna a la derecha con el carrito y la página visible, con velo suave, a la izquierda. A la derecha, el globo con contenido (*popover*, se explica abajo): un globo pequeño pegado al botón que lo abrió, sin velo. Debajo de cada miniatura, una línea dice qué parte de la página sigue disponible: ninguna, casi ninguna o toda.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea lo que hay en el carrito» | «Al pulsar el botón de icono del carrito, abre un panel deslizante desde la derecha, de 360 px de ancho, con la lista de productos y, al final, un botón principal "Ir a pagar" y un botón fantasma "Seguir comprando"; la página de fondo no se mueve. No cambies el resto de la página» |

## Descripción emergente (*tooltip*) y globo con contenido (*popover*): pasar el puntero contra hacer clic

Son dos piezas parecidas que se confunden. La **descripción emergente** (*tooltip*) es un globito de una frase que aparece al **pasar el puntero** por encima de un elemento (o al enfocarlo con el teclado) y desaparece al retirarlo. Sirve para explicar un icono o una abreviatura: «Caja de 24 unidades de 500 g». No lleva elementos interactivos (botones ni enlaces): es una ayuda corta y en el celular no aparece, así que nada que haya que pulsar puede vivir ahí. Aun así, el globo debe poder alcanzarse con el puntero sin desaparecer y cerrarse con la tecla Esc, como piden las **WCAG** (*Web Content Accessibility Guidelines*, las pautas internacionales de accesibilidad web) en su [criterio 1.4.13](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html).

El **globo con contenido** (*popover*) aparece al **hacer clic** (o tocar) y se queda hasta que la persona hace clic afuera, pulsa Esc o lo cierra. Como se queda, puede llevar más: una tabla pequeña, un enlace, un botón. En la tienda, «Ver costos de envío» abre un globo con tres filas de precios y un enlace a la política de envíos.

La diferencia no es de tamaño sino de **quién lo pide**. El *tooltip* aparece por un gesto casi accidental (pasar por encima); el *popover* aparece por una decisión (un clic). Por eso el primero solo puede llevar ayuda opcional y el segundo puede llevar algo que importa. Y hay una consecuencia que se olvida con frecuencia: **en el celular no existe pasar el puntero**. Si la única forma de saber qué significa un icono es el *tooltip*, en el teléfono nunca se sabrá. Lo importante va visible o detrás de un clic, no escondido detrás de un gesto que el dedo no hace.

| Pedido vago | Pedido preciso |
|---|---|
| «Explica qué es eso de "caja de 24"» | «Agrega una descripción emergente al icono de información junto a "caja de 24 × 500 g" que aparezca al pasar el puntero y al enfocarlo con el teclado, con una sola frase de máximo 80 caracteres y sin botones ni enlaces. En el celular, que se muestre al tocar el icono» |

## Aviso emergente (*toast*): confirmar sin interrumpir

El **aviso emergente** (*toast*, llamado *snackbar* en Material Design) es un mensaje corto que **aparece solo, en una esquina o en el borde de abajo, y se va solo** a los pocos segundos. Es la respuesta correcta al problema de Andrea: «Avena en hojuelas agregada», con una acción chica como «Deshacer», que se apaga sin que nadie lo cierre. No frena nada: la persona sigue comprando.

Un aviso emergente bien hecho respeta tres reglas:

- **Dice algo que ya pasó y no exige nada.** Si la persona **debe** hacer algo, no es un aviso emergente: es un banner o una ventana.
- **Dura lo suficiente para leerse.** Las WCAG piden que el límite de tiempo se pueda ajustar o ampliar ([criterio 2.2.1](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)), y que los mensajes de estado se anuncien a quien usa un **lector de pantalla** (*screen reader*, el programa que lee la página en voz alta) sin quitarle el foco ([criterio 4.1.3](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)). Un aviso que desaparece en un segundo no lo lee nadie, y menos quien lee despacio.
- **No lleva información que no se pueda recuperar.** Un error de pago que aparece tres segundos y se evapora deja a la persona sin saber qué pasó. Lo que hay que poder releer no es un aviso emergente.

| Pedido vago | Pedido preciso |
|---|---|
| «Avisa que se agregó» | «Después de pulsar "Agregar al carrito", muestra un aviso emergente abajo a la izquierda con el texto "Avena en hojuelas agregada" y la acción "Deshacer"; que se cierre solo a los 6 segundos y que se pause mientras el puntero está encima. No cambies el botón ni el encabezado» |

## Banner de alerta (*alert banner*): el mensaje que se queda hasta que se resuelve

El **banner de alerta** (*alert banner*, a veces solo *banner* o *alert*) es una franja que se coloca **dentro de la página**, normalmente arriba del contenido que afecta, y **no se va hasta que el problema se resuelva** o la persona lo cierre a propósito. No tapa nada: empuja el contenido hacia abajo. Se acompaña de un icono y un color según su gravedad: azul de información, verde de éxito, ámbar de aviso, rojo de error (el capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html) explica los colores con significado).

No lo confundas con la **barra de anuncio** (*announcement bar*), la franja delgada sobre el encabezado de la tienda («Envío gratis en pedidos desde US$100»): la barra de anuncio promociona y es la misma en todas las páginas; el banner de alerta avisa de algo que le pasa **a esta persona** ahora. En el **proceso de pago** (*checkout*, los pasos para pagar una compra), el banner rojo «No pudimos procesar tu tarjeta» sobre el formulario es el ejemplo clásico: debe quedarse mientras el pago no funcione, porque es la única explicación de por qué la compra no avanza.

*Diagrama: **Cuatro avisos y lo que cada uno hace con el tiempo.** Una línea de tiempo común, de izquierda a derecha, con un evento («la persona pulsa "Agregar al carrito"») en el segundo cero. Cuatro filas: la descripción emergente existe solo mientras el puntero está encima; el aviso emergente aparece, dura unos segundos y se va solo; el banner de alerta aparece y se queda hasta el instante en que se resuelve el problema; la ventana modal aparece y se queda hasta que la persona responde. Cada barra termina con el motivo por el que se va.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Avisa que el pago falló» | «Si el pago falla, muestra un banner de alerta rojo con icono sobre el formulario de pago con el texto "No pudimos procesar tu tarjeta. Revisa los datos o prueba con otra tarjeta"; que no tenga botón de cerrar y que desaparezca cuando el pago funcione. No uses un aviso emergente» |

### Práctica (en el navegador): Mira un banner y un cartel de cookies bien hechos en el sistema de diseño del gobierno del Reino Unido

Abre las páginas del componente de aviso de notificación (`https://design-system.service.gov.uk/components/notification-banner/`) y del de cookies (`https://design-system.service.gov.uk/components/cookie-banner/`). Las *cookies* son pequeños archivos que un sitio guarda en el navegador para recordar a la persona. Son documentación pública, sin registro.

1. En el banner de notificación, localiza el título, el texto y el color de cada variante (información y éxito).
2. En el aviso de cookies, mira cuántas decisiones ofrece y con qué botones (¿hay uno principal y uno secundario?).
3. Lee cuándo dicen que se debe usar cada uno y cuándo no.

**Qué observar:** la documentación separa lo que es un aviso fijo (que se queda dentro de la página) de la petición de consentimiento, y cada una explica cuándo usarla. Fíjate también en que ninguno oculta el contenido de la página: el aviso de cookies ocupa una franja, no la pantalla entera.

## El nivel de molestia: de qué manera avisar según lo grave que es

Todo lo anterior cabe en una sola pregunta: **¿cuánto debe molestar este mensaje?** La respuesta depende de dos cosas, qué tan grave es el hecho y si la persona tiene que hacer algo.

| Si el hecho… | Se usa… | Molesta… |
|---|---|---|
| es una ayuda que la persona pidió con el gesto | descripción emergente o globo con contenido | casi nada |
| ya pasó y no exige nada («guardado») | aviso emergente | poco |
| es una promoción o un anuncio general | barra de anuncio | poco, y es siempre igual |
| es un problema que debe resolver quien lo ve (falló el pago) | banner de alerta | algo, y se queda |
| es un trabajo que se hace sin salir de la página (revisar el carrito) | panel deslizante | a petición |
| exige decidir antes de seguir (vaciar el carrito) | ventana modal | mucho, y por eso es raro |

La regla de arriba abajo es sencilla: **empieza por la pieza que menos molesta y sube solo si el hecho lo pide**. En una página de ventas, la mayoría de los avisos son avisos emergentes y banners; la ventana modal debería aparecer pocas veces por sesión de compra. El laboratorio te deja practicarlo con seis hechos y seis piezas.

> **Laboratorio interactivo: Elige el aviso**
>
> Elige un hecho de la tienda de Alimentos Ejemplo (se guardó el pedido, falló el pago, hay una promoción…) y luego una de las seis piezas. La maqueta muestra cómo se vería el aviso encima de la página y el laboratorio dice si la molestia es proporcional al hecho, y por qué las demás piezas molestan de más o se quedan cortas.
>
> La maqueta es de Alimentos Ejemplo (empresa inventada). Las seis piezas son las del capítulo; cada hecho tiene una pieza que le queda bien.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-lab-1

Y un segundo laboratorio compara lo que **bloquea** cada capa superpuesta: el mismo contenido abierto como ventana modal, como panel deslizante y como globo con contenido, con la prueba de hacer clic en la página de atrás.

> **Laboratorio interactivo: Modal, panel o globo**
>
> Abre el detalle del carrito de tres maneras. En cada una, intenta pulsar «Agregar al carrito» en la página de atrás y mira qué zonas quedan bloqueadas, cómo se cierra la capa superpuesta y qué ocurre con el clic fuera.
>
> Cierra con el botón de la capa superpuesta, con la tecla Esc o con un clic fuera de ella, y mira cuál de las tres lo permite. La maqueta es de Alimentos Ejemplo (empresa inventada).
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-lab-2

## Cookies, suscripciones y ventanas que se abren solas: las malas prácticas más comunes

Las peores capas superpuestas no son las que están mal diseñadas sino las que no debían existir. Las más comunes:

- **El aviso de cookies que tapa la página.** Muchos sitios piden permiso para usar *cookies* y lo hacen con una ventana modal que impide leer nada. Una franja abajo o arriba, con botones del mismo peso para aceptar y para rechazar, cumple igual y no estorba.
- **La suscripción que salta antes de leer.** «¡Suscríbete a nuestro boletín!» a los dos segundos de entrar, antes de que la persona sepa qué vende el sitio. Si la oferta de boletín es importante, vive en una sección de la página (el boletín de Alimentos Ejemplo está justo antes del pie de página), no en una ventana que interrumpe.
- **La ventana que se abre al intentar salir.** Es la peor de la lista: castiga a quien decidió irse. No lleva a nada que la persona no haya podido pedir antes.
- **El botón de cerrar escondido.** Una equis pequeña, gris claro sobre blanco, que cuesta encontrarla. Si cerrar no es fácil, la capa superpuesta es una trampa. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) explica por qué un **área táctil** (*touch target*, la zona que responde al dedo) pequeña es un problema real.
- **Los avisos apilados.** Un aviso emergente que aparece encima de otro, un banner sobre una barra de anuncio y una ventana modal sobre todo: tres piezas pidiendo atención a la vez, y la persona sin saber cuál atender. Una página tiene **una** sola pieza pidiendo atención a la vez.
- **El aviso que cambia de lugar.** Si un día los avisos salen abajo a la derecha y otro día arriba al centro, la gente deja de mirar. Cada tipo de aviso tiene su lugar fijo.

*Diagrama: **Tres piezas a la vez, o una sola.** A la izquierda, así no: la misma página con una ventana de cookies, una ventana de suscripción al boletín y un aviso emergente al mismo tiempo, tres piezas pidiendo atención. A la derecha, así sí: una sola franja de cookies abajo, el boletín como una sección más de la página y un solo aviso a la vez. Regla de lectura: si dos mensajes compiten por la atención, uno sobra o puede esperar.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html#05-diagrama-5))

> **Un caso real.** Un operador de comercio en línea de la región le pidió a una IA «un aviso al agregar productos» y recibió una ventana modal con un botón «OK». En las pruebas con clientes, la gente la cerraba apenas aparecía, sin leerla, y varios decían que «la tienda se trababa» cada vez que agregaban algo. El equipo cambió la pieza, no el texto: un aviso emergente con la acción «Deshacer». El mismo mensaje, sin interrupción. El pedido que corrigió el resultado no hablaba de colores ni de redacción: nombraba la pieza.

> **En la práctica.** Los sistemas de diseño públicos tienen una página por cada una de estas piezas, con cuándo usarla y cuándo no. Material Design 3 documenta los [diálogos](https://m3.material.io/components/dialogs) y los [avisos emergentes](https://m3.material.io/components/snackbar); el sistema de diseño del gobierno del Reino Unido, el [banner de notificación](https://design-system.service.gov.uk/components/notification-banner/). Si le pides a una IA «un diálogo según Material Design 3» o «un banner de notificación como el de GOV.UK», le das un modelo completo con sus estados, y no una invención suya. El capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica cómo se aprovechan estos sistemas al pedir.

Andrea ya sabe qué escribir: «un aviso emergente con la acción "Deshacer" cuando se agregue algo, y un banner de alerta cuando falle el pago». Dos piezas, cada una en su lugar. El resto del carrito se resuelve con un panel deslizante. Lo que le queda por aprender es cómo se encuentra lo que se busca en una tienda de cientos de productos, que es el tema del capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html).

La idea clave: **El aviso debe molestar en proporción a lo grave del hecho: un aviso emergente confirma, una ventana modal exige una decisión y un banner de alerta no se va hasta que se resuelve.**

### Pruébate

- **Un cliente pulsa «Agregar al carrito» y la IA entrega una ventana modal con «Aceptar». ¿Qué pieza habría sido mejor y por qué?**
  Respuesta: Un aviso emergente (*toast*): el hecho ya pasó y no exige una decisión; la ventana modal interrumpe para decir algo que no pide respuesta.
- **¿En qué se diferencian una descripción emergente (*tooltip*) y un globo con contenido (*popover*)?**
  Respuesta: La descripción aparece al pasar el puntero o enfocar y desaparece al retirarlo, así que solo lleva una frase sin botones; el globo aparece con un clic o un toque y se queda, así que puede llevar tablas, enlaces y botones.
- **¿Por qué no se debe esconder una explicación importante solo en una descripción emergente?**
  Respuesta: Porque en el celular no existe pasar el puntero y porque quien usa un lector de pantalla o solo el teclado puede no activarla; lo importante va visible o tras un clic.
- **¿En qué se diferencian la barra de anuncio y el banner de alerta?**
  Respuesta: La barra de anuncio es una franja fija sobre el encabezado, igual para todos, que promociona («Envío gratis desde US$100»); el banner de alerta avisa de algo que le pasa a esta persona ahora y se queda dentro de la página hasta que se resuelve.
- **Escribe un pedido preciso para que la IA avise que falló el pago.**
  Respuesta: Debe nombrar la pieza (banner de alerta), dónde va (sobre el formulario de pago), el texto, que no se cierre hasta resolverse y qué no usar o tocar (por ejemplo, no un aviso emergente).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **región en vivo** (*ARIA live region*) y cómo hace que un lector de pantalla anuncie un aviso emergente sin quitarle el foco a la persona?
   Pista: busca «ARIA live region».
2. ¿Qué diferencia hay entre las cookies **necesarias**, las de **analítica** y las de **publicidad**, y cuáles suelen requerir el permiso de la persona?
   Pista: busca «tipos de cookies necesarias analíticas publicidad».
3. ¿Qué es un **patrón oscuro** (*dark pattern*) y por qué una ventana que se abre al salir o un botón de cerrar escondido caben en esa definición?
   Pista: busca «dark patterns UX ejemplos».
4. ¿Qué significa que un diálogo sea **modal** o **no modal** en la especificación de HTML?
   Pista: busca «dialog modal non-modal MDN».

### Para saber más

- [Nielsen Norman Group: modal y no modal (inglés)](https://www.nngroup.com/articles/modal-nonmodal-dialog/) · lectura
- [Material Design 3: diálogos (inglés)](https://m3.material.io/components/dialogs) · referencia
- [GOV.UK Design System: banner de notificación (inglés)](https://design-system.service.gov.uk/components/notification-banner/) · referencia
- [W3C: criterio 4.1.3, mensajes de estado (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) · referencia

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

---

# Formularios: campos, etiquetas y validación

*El boletín de Alimentos Ejemplo recibió doscientas suscripciones con el correo mal escrito, y Andrea Salas no entiende por qué: el formulario «funcionaba». Este capítulo nombra cada pieza de un formulario (campo de texto, etiqueta del campo, casilla, botón de opción, interruptor, selector), cuándo se avisa un error y cómo se pide un mensaje que ayude en vez de regañar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html.

El boletín de **Alimentos Ejemplo** está justo antes del **pie de página** (*footer*, la franja del final): un campo para el correo, una casilla «Acepto recibir novedades» y el botón «Suscribirme». **Andrea Salas**, coordinadora de mercadeo, abrió la lista de suscriptores y encontró correos como «andrea@correo» y «andrea.correo.com». Le había pedido a la inteligencia artificial (IA, *artificial intelligence*) «un formulario para el boletín». Funcionaba: guardaba lo que se escribiera. Lo que no hacía era **avisar cuando algo estaba mal**. Un formulario es la parte de la página donde la persona **te da datos**, y por eso es donde más se rompe la confianza. Este capítulo enseña cómo se llama cada pieza para poder pedir cada cosa por separado.

Es el capítulo donde se encuentran todas las piezas pequeñas que ya vimos: los [botones](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html), las [capas y avisos](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html) y los [filtros](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html), que por dentro son campos de formulario.

## El formulario en papel: lo que se pide, cómo se llena y qué pasa si se hace mal

Piensa en el formulario de inscripción de un gimnasio. Tiene renglones con un **título** («Nombre completo»), un espacio para escribir, casillas para marcar («Acepto el reglamento»), opciones entre las que elegir una («Plan mensual / anual») y, al final, un lugar para firmar. Quien lo recibe revisa que no falte nada y, si falta algo, **lo devuelve diciendo qué**: «falta su cédula».

> **Imagínalo así.** Un formulario web es ese papel con una diferencia: quien lo revisa es la página, en el momento. Y como el papel, se puede hacer bien o mal. Un papel bien hecho tiene cada renglón titulado, los obligatorios marcados y un ejemplo cuando el formato no es obvio; un papel mal hecho tiene renglones sin título, no dice qué es obligatorio y, cuando se llena mal, lo devuelve con un sello que dice «INCORRECTO». Todo lo que sigue es cómo se llaman las partes del papel bueno.

El formulario se compone de **campos** (*fields*), cada uno con su **etiqueta del campo** (*label*), y de un **botón principal** (*primary button*) que lo envía: «Suscribirme». Lo que sigue es una galería de campos: de qué tipo hay, cuándo usar cada uno y cómo se pide.

## Campo de texto (*text field*), etiqueta del campo (*label*), marcador de posición (*placeholder*) y texto de ayuda (*helper text*)

El **campo de texto** (*text field*, *input*) es el rectángulo donde se escribe: un correo, un nombre, una cantidad. Casi siempre se acompaña de tres textos distintos, que se confunden mucho:

- La **etiqueta del campo** (*label*) es el texto que **nombra** lo que se pide: «Correo electrónico». Va **encima** del campo (o a su lado) y **siempre está visible**. Es lo que lee un **lector de pantalla** (*screen reader*, el programa que lee la página en voz alta) cuando la persona llega al campo.
- El **marcador de posición** (*placeholder*) es un texto gris **dentro** del campo, que **desaparece al escribir**: un ejemplo del formato, como «nombre@correo.com».
- El **texto de ayuda** (*helper text*) es una frase chica **debajo** del campo que da una instrucción: «Solo te escribiremos una vez al mes».

La confusión más común es dejar solo el marcador y quitar la etiqueta, para que el formulario «se vea limpio». Nielsen Norman Group lo estudió y [concluye que los marcadores de posición hacen más daño que bien](https://www.nngroup.com/articles/form-design-placeholders/) cuando reemplazan a la etiqueta: al empezar a escribir el nombre del campo desaparece y la persona no puede verificar qué estaba llenando, ni revisar el formulario antes de enviarlo. Las pautas de accesibilidad exigen que cada campo tenga [etiquetas o instrucciones](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html). La regla es simple: **la etiqueta nombra, el marcador ejemplifica, el texto de ayuda explica**, y ninguno sustituye a los otros.

Dos detalles más. Un campo **obligatorio** (*required field*) se marca igual en todo el formulario: o con «(obligatorio)» o con un asterisco que el formulario explica; lo más claro es marcar los **opcionales**, con «(opcional)», si son la minoría. Y el campo **deshabilitado** (*disabled*), uno de los **estados** (*states*) que veremos en el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html), se muestra apagado.

*Diagrama: **Anatomía de un campo de texto.** A la izquierda, el campo «Correo electrónico» del boletín de Alimentos Ejemplo con sus partes señaladas en español y en inglés: etiqueta del campo (*label*) encima, campo de texto (*text field*), marcador de posición (*placeholder*) «nombre@correo.com» en gris dentro del campo y texto de ayuda (*helper text*) debajo. A la derecha, la versión «así no»: un campo solo con marcador, sin etiqueta; al escribir, el texto ya no dice qué se pide. Una nota indica que la etiqueta no puede desaparecer.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-diagrama-1))

| Pedido vago | Pedido preciso |
|---|---|
| «Agrega un lugar para el correo» | «En el boletín, agrega un campo de texto con la etiqueta del campo "Correo electrónico" encima, el marcador de posición "nombre@correo.com" y el texto de ayuda "Solo te escribiremos una vez al mes". No uses el marcador en lugar de la etiqueta. No cambies el botón "Suscribirme"» |

## Selector (*select*), casilla (*checkbox*) y botón de opción (*radio button*): elegir una o varias

Cuando las respuestas posibles son conocidas, no hay que dejar que la persona las escriba: se le dan para elegir. Hay tres piezas, y se distinguen por dos preguntas: **¿se puede elegir más de una?** y **¿cuántas opciones hay?**

- La **casilla** (*checkbox*) es un cuadrito que se marca o se desmarca. Sirve para una opción de «sí o no» que se confirma al enviar («Acepto recibir novedades») o para **varias opciones marcables a la vez** («Me interesan: recetas, ofertas, productos nuevos»).
- El **botón de opción** (*radio button*) es un círculo; en un grupo, **se elige una sola** y las otras se apagan. Sirve para **pocas opciones** (hasta cinco más o menos) **que se ven todas a la vez**: «Semanal, Quincenal, Mensual» para elegir cada cuánto llegan las novedades.
- El **selector** (*select*) es una lista que se abre para elegir **una** opción entre **muchas**: el país de entrega, el departamento. Se usa cuando las opciones no caben a la vista. No lo confundas con el **menú desplegable** (*dropdown menu*) del capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html): el menú lleva a otras páginas; el selector captura un dato.

La regla práctica: **una de pocas, botón de opción; una de muchas, selector; varias, casillas; un sí o no al enviar, casilla**. Un error clásico es usar un selector para tres opciones: obliga a abrir la lista para ver lo que cabía a la vista.

## Interruptor (*switch*, *toggle*) y deslizador (*slider*): dos maneras de elegir sin escribir

El **interruptor** (*switch*, *toggle*) parece una casilla, pero hace otra cosa: **su efecto es inmediato**, sin botón de enviar. Es el interruptor de la luz: lo mueves y la luz cambia. Sirve para ajustes que se aplican al instante: «Avisos de ofertas: activado». La casilla, en cambio, **espera** al botón de enviar. La diferencia se resume en una pregunta: ¿cuándo cambia algo? Al instante: interruptor. Al enviar el formulario: casilla.

El **deslizador** (*slider*) es una barra con un control que se arrastra, y sirve para elegir un **valor dentro de un rango** donde la precisión exacta no importa: el precio máximo en un filtro, el volumen. Cuando sí importa el número exacto, un campo de texto numérico es mejor, o ambos juntos: el deslizador con el número a su lado.

*Diagrama: **Cinco piezas para elegir sin escribir.** Cinco columnas con una miniatura de cada pieza y su nombre en español y en inglés: casilla (*checkbox*), botón de opción (*radio button*), selector (*select*), interruptor (*switch*) y deslizador (*slider*). Debajo de cada una, tres líneas: cuántas opciones permite (varias, una de pocas, una de muchas, sí o no inmediato, un valor en un rango), cuándo surte efecto (al enviar o al instante) y un ejemplo de Alimentos Ejemplo: «Me interesan las recetas», «Frecuencia de los avisos», «Departamento de entrega», «Avisos de ofertas» y «Precio máximo».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el cliente elija cada cuánto quiere novedades» | «En el boletín, agrega tres botones de opción con los textos "Semanal", "Quincenal" y "Mensual", con "Mensual" ya elegida; no uses un selector porque son pocas opciones. No cambies el botón "Suscribirme"» |
| «Que pueda activar los avisos» | «En ajustes, agrega un interruptor con el texto "Avisos de ofertas" que se aplique al instante, sin botón de guardar, y con el estado en texto ("Activado" o "Desactivado") al lado. No cambies las demás opciones» |

> **Laboratorio interactivo: Casilla, opción o interruptor**
>
> Diez decisiones del día a día de la tienda (aceptar términos, elegir el tamaño, recibir avisos, el país de entrega…). Elige el componente que corresponde a cada una y el laboratorio te dice por qué sí o por qué no, y cuál sobra.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-lab-2

## Selector de fecha (*date picker*), carga de archivos (*file upload*) y campos con formato

Hay datos que merecen su propia pieza:

- El **selector de fecha** (*date picker*) abre un calendario para elegir el día. Evita errores de formato (¿día/mes o mes/día?) y permite **bloquear** fechas imposibles: la entrega de Alimentos Ejemplo es en 48 horas, así que, con hoy 16/12/2026, el calendario no permite elegir fechas anteriores al 18/12/2026. Cuando la persona conoce la fecha de memoria (su cumpleaños), puede ser más rápido escribirla con tres campos separados (día, mes, año), como hace el [componente de fecha de GOV.UK](https://design-system.service.gov.uk/components/date-input/).
- La **carga de archivos** (*file upload*) es el botón «Elegir archivo» o el recuadro «Arrastra tu archivo aquí». Dice qué tipos se aceptan (PDF, un documento, o JPG, una foto) y de qué tamaño máximo (en **MB**, *megabytes*, la medida del peso de un archivo), antes de elegir y no después de fallar.
- Los **campos con formato** (teléfono, número de tarjeta, código postal) muestran un **ejemplo** del formato y, a veces, lo van completando solos con espacios o guiones mientras se escribe. Un buen campo de teléfono acepta lo que la persona escribe con o sin espacios, y **no la obliga a adivinar** el formato.

*Diagrama: **Tres piezas para datos especiales.** A la izquierda, un selector de fecha de Alimentos Ejemplo con la etiqueta «Fecha de entrega»: un calendario del mes con los días anteriores al 18 apagados y el día elegido resaltado. En el centro, una carga de archivos con un recuadro de borde punteado, el texto «Arrastra tu archivo aquí o elige uno» y debajo «Documento (PDF) o foto (JPG)» y «hasta 5 MB (megabytes)». A la derecha, un campo de teléfono con formato: etiqueta «Teléfono de contacto», marcador «300 123 4567» y texto de ayuda «Puedes escribirlo con o sin espacios».* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-diagrama-3))

## Validación (*validation*): cuándo avisar, mientras se escribe o al enviar

La **validación** (*validation*) es la revisión que hace la página de lo que la persona escribió: «¿esto parece un correo?». Lo que se pide al diseñar es **cuándo** avisar, y hay tres momentos:

1. **Mientras se escribe** (*on input*): el aviso aparece letra a letra. Es útil solo para contadores y requisitos que se van cumpliendo (una contraseña que debe tener 8 caracteres). Para el correo es insoportable: grita «correo inválido» apenas se escribe la primera letra.
2. **Al salir del campo** (*on blur*): el aviso aparece cuando la persona termina de escribir y pasa al siguiente. La persona ya sabe qué quiso poner y todavía está cerca del campo; el riesgo es regañar a quien escribe despacio o cambia de campo para volver más tarde.
3. **Al enviar** (*on submit*): el aviso aparece cuando pulsa «Suscribirme». Es el último recurso: concentra todos los errores a la vez, lejos de donde se cometieron. **Siempre hay que validar al enviar**, porque quien no tocó un campo no lo ha revisado nunca. Su costo es que, si es el **único** momento, el aviso llega lejos de donde se cometió el error; por eso va con un resumen arriba que lleve a cada campo.

No hay una única respuesta, y conviene saberlo antes de pedirla. El sistema de diseño del gobierno del Reino Unido recomienda [validar solo al enviar](https://design-system.service.gov.uk/patterns/validation/), con un resumen de errores arriba y un mensaje junto a cada campo, y **no** avisar al salir de un campo, porque quien escribe despacio recibe el regaño antes de terminar. Muchas tiendas, en cambio, prefieren avisar **al salir del campo**, para que el aviso esté cerca del error. Lo que casi nadie defiende es avisar **letra a letra** el formato de un correo. La conclusión práctica: **valida siempre al enviar, decide por escrito si además avisas al salir del campo, y reserva el aviso mientras se escribe para los requisitos que se van cumpliendo**. Esa decisión se pide con todas sus letras.

*Diagrama: **Tres momentos para validar un correo.** Tres columnas con el mismo campo de correo y una línea de tiempo. Mientras se escribe: el aviso «Correo no válido» aparece desde la primera letra («a») y desaparece al terminar; molesta por anticipado. Al salir del campo: la persona escribe «andrea@correo» y pasa al siguiente campo; entonces aparece «Falta el punto y el final del correo, por ejemplo .com». Al enviar: la persona llena todo y pulsa «Suscribirme»; aparecen todos los errores juntos, con un resumen arriba. Cada columna lleva una valoración: demasiado pronto, cerca del error pero con riesgo de regañar a quien escribe despacio, y la red de seguridad que siempre se necesita.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-diagrama-4))

## Mensajes de error (*error messages*): qué pasó, dónde y cómo se arregla, sin culpar al usuario

Cuando la validación detecta un problema, el **mensaje de error** (*error message*) es todo lo que la persona tiene para arreglarlo. Un buen mensaje de error responde cuatro cosas:

1. **Qué pasó**: «Falta la arroba (@) en el correo».
2. **Dónde**: justo **debajo del campo** con el problema, y con el borde del campo marcado, para que se vea de un vistazo cuál es.
3. **Cómo se arregla**: «Ejemplo: andrea@correo.com».
4. **Sin culpar**: «Falta…» o «No pudimos leer…», no «Escribiste mal» ni «Entrada inválida».

El color rojo **no basta** por sí solo: se acompaña de un icono y de texto, porque no todas las personas distinguen el rojo (el capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) lo explica). Las pautas WCAG (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web) piden que el error se [identifique con texto](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) y se describa. Y hay un detalle importante: **no se borra lo escrito**. Si la persona se equivocó en un carácter del correo, no debería tener que reescribirlo entero.

*Diagrama: **Tres mensajes para el mismo error.** El campo «Correo electrónico» con el valor «andrea@correo» y tres mensajes debajo. Primero, el que culpa: «Escribiste mal tu correo», con una cruz. Segundo, el vago: «Entrada no válida», con una cruz. Tercero, el que ayuda: «Falta el final del correo (por ejemplo, .com). Ejemplo: andrea@correo.com», con una marca de verificación y cuatro líneas que señalan sus partes: qué pasó, dónde (debajo del campo, con el borde marcado), cómo se arregla y sin culpar.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Que avise si el correo está mal» | «Valida el correo al enviar el formulario y también al salir del campo, nunca mientras se escribe. Si falta la arroba, muestra debajo del campo, en rojo y con un icono, "Falta la @ en el correo. Ejemplo: andrea@correo.com" y marca el borde del campo; no borres lo escrito. No cambies el botón "Suscribirme"» |

> **Laboratorio interactivo: El error útil**
>
> Escribe a propósito un correo, un teléfono y una fecha mal, y mira tres estilos de mensaje de error: el que culpa, el vago y el que ayuda. Cambia también el momento en que se valida: mientras escribes, al salir del campo o al enviar.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-lab-3

### Práctica (en el navegador): Mira cómo documenta un sistema de diseño público un campo de texto y su error

Abre la página del campo de texto del sistema de diseño del gobierno del Reino Unido (`https://design-system.service.gov.uk/components/text-input/`) y la del mensaje de error (`https://design-system.service.gov.uk/components/error-message/`). Son documentación con ejemplos: no hay nada que enviar ni cuenta que crear.

1. En el campo de texto, localiza con los nombres del capítulo la etiqueta, el texto de ayuda y el campo.
2. Baja al ejemplo «con mensaje de error» y señala qué, dónde y cómo se arregla.
3. Fíjate en cómo se escribe el mensaje: ¿culpa a la persona o dice qué falta?

**Qué observar:** el sistema pone la etiqueta siempre visible y encima del campo, el texto de ayuda debajo de la etiqueta y el mensaje de error pegado al campo, con el borde marcado, y escribe los mensajes diciendo qué falta, no quién se equivocó. Es el mismo orden que la figura de este capítulo.

## Pocos campos, bien agrupados: por qué cada campo de más pierde clientes

Cada campo es un pequeño trabajo que se le pide a la persona. El de «Correo» lo hace en dos segundos; el de «Dirección de la oficina de la empresa donde trabaja» la hace pensar. Por eso la pregunta de diseño no es «¿qué datos nos servirían?» sino **«¿qué datos necesitamos ahora?»**. El boletín de Alimentos Ejemplo necesita el correo y el consentimiento. El nombre sirve para saludar, pero se puede pedir **después**, o marcarse «(opcional)».

Tres reglas ayudan:

- **Pide solo lo imprescindible** y marca lo opcional.
- **Agrupa lo que va junto**: la dirección de envío en un bloque, los datos de pago en otro, cada bloque con su título. Lo que está cerca se lee como relacionado (el capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) explica la proximidad).
- **Una columna**: los campos uno debajo de otro se llenan más rápido y se confunden menos que en dos columnas, salvo pares muy cortos (día y mes, nombre y apellido).

Y al armar un formulario, se **ordena como se piensa**, no como lo guarda la base de datos: primero lo que la persona sabe de memoria, al final lo que tiene que buscar.

*Diagrama: **El formulario del boletín con todas sus piezas nombradas.** Un título, el campo de texto «Correo electrónico» con su etiqueta, su marcador y su texto de ayuda, el campo opcional «Nombre», un selector de ciudad, tres casillas de intereses, una casilla «Quiero avisos por mensaje de texto», la casilla de aceptación y el botón principal «Suscribirme». Cada pieza lleva su nombre en español y en inglés, y un asterisco marca los campos obligatorios, con su explicación («* Campo obligatorio») al pie. Es una versión ampliada a propósito, para ver todas las piezas en un solo lugar; el boletín real puede quedarse en el correo y la casilla de aceptación.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-diagrama-6))

> **Laboratorio interactivo: Armador de formularios**
>
> Arma el formulario de suscripción de Alimentos Ejemplo escogiendo los campos que pides. Toca un campo para ver su nombre y qué componente conviene; el laboratorio avisa cuando pides demasiado y cuando falta algo imprescindible.
>
> Toca un campo dentro de la maqueta para ver su nombre y el componente que conviene. La maqueta es de Alimentos Ejemplo (empresa inventada).
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html#07-lab-1

> **Un caso real.** Un operador de comercio en línea de la región tenía un formulario de registro con catorce campos, entre ellos fecha de nacimiento, cargo y empresa, y notó que mucha gente llegaba a la mitad y se iba. Cuando le pidió a una IA «un formulario más corto», la IA quitó campos al azar. Cuando le pidió «un formulario de registro con tres campos (correo, contraseña y aceptación de términos), los demás opcionales en el perfil, con validación al enviar (y también al salir de cada campo) y mensajes que digan cómo arreglarlo», salió lo que se buscaba. Pedir con los nombres cambió el resultado.

> **En la práctica.** Los sistemas de diseño públicos documentan cada campo con sus estados y sus mensajes: el de [GOV.UK](https://design-system.service.gov.uk/components/text-input/) tiene páginas para el campo de texto, las [casillas](https://design-system.service.gov.uk/components/checkboxes/), los [botones de opción](https://design-system.service.gov.uk/components/radios/) y la [fecha](https://design-system.service.gov.uk/components/date-input/). `component.gallery` los reúne con los nombres que usa cada sistema. Pedir «un campo de texto con etiqueta, texto de ayuda y mensaje de error como el de GOV.UK» le da a la IA un modelo completo, con sus textos.

Andrea ya sabe pedirlo: «un boletín con un campo de texto de correo con etiqueta y texto de ayuda, una casilla de aceptación, validación al enviar (y, si se decide, también al salir del campo) y un mensaje que diga cómo arreglar». Los formularios ponen a prueba algo que apenas tocamos: que cada pieza se ve distinta según lo que le pasa. De eso trata el capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html).

La idea clave: **Un formulario bien hecho se llena sin pensar y, cuando falla, dice qué pasó y cómo arreglarlo: el mensaje de error es parte del producto, no un trámite.**

### Pruébate

- **¿Por qué el marcador de posición no reemplaza a la etiqueta?**
  Respuesta: Porque desaparece al escribir: la persona no puede verificar qué estaba llenando, y el lector de pantalla puede no anunciarlo. La etiqueta nombra el campo y siempre está visible.
- **¿Cuándo se usa un botón de opción, cuándo una casilla y cuándo un selector?**
  Respuesta: Botón de opción para elegir una de pocas opciones visibles; casilla para varias opciones o un sí o no que se confirma al enviar; selector para una de muchas opciones que no caben a la vista.
- **¿Cuál es la diferencia entre un interruptor y una casilla?**
  Respuesta: El interruptor surte efecto al instante, sin botón de enviar; la casilla espera al envío del formulario.
- **¿Por qué no se valida el formato de un correo letra a letra?**
  Respuesta: Porque el aviso aparece antes de que la persona termine de escribir y molesta por anticipado, sobre todo a quien escribe despacio; se valida al enviar (siempre) y, si se decide, al salir del campo.
- **Un mensaje de error dice «Entrada no válida». ¿Qué le falta?**
  Respuesta: Decir qué pasó, dónde y cómo se arregla (por ejemplo, «Falta la @ en el correo. Ejemplo: andrea@correo.com»), sin culpar a la persona.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **autocompletado del navegador** (*autofill*) y qué atributos indican al navegador qué dato pide cada campo?
   Pista: busca «autocomplete attribute MDN».
2. ¿Por qué un campo de **teléfono** o de **tarjeta** no debería ser un campo numérico, aunque solo lleve dígitos?
   Pista: busca «input type number vs text for phone».
3. ¿Qué es un **CAPTCHA** y por qué se considera una barrera de accesibilidad en un formulario?
   Pista: busca «CAPTCHA accessibility».
4. ¿Qué es la **contraseña visible** (*show password*) y por qué se recomienda un botón para mostrarla?
   Pista: busca «show password toggle usability».

### Para saber más

- [Nielsen Norman Group: los marcadores de posición en los formularios son dañinos (inglés)](https://www.nngroup.com/articles/form-design-placeholders/) · lectura
- [GOV.UK Design System: patrón de validación (inglés)](https://design-system.service.gov.uk/patterns/validation/) · referencia
- [W3C: criterio 3.3.1, identificación de errores (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) · referencia
- [W3C: etiquetas de los campos (inglés)](https://www.w3.org/WAI/tutorials/forms/labels/) · lectura

---

# Los estados: cómo cambia cada componente según lo que le pasa

*Andrea Salas le pidió a la inteligencia artificial (IA) «el botón Ver productos» y recibió un botón verde precioso. Al pasar el puntero no pasaba nada, con el teclado no se veía dónde estaba, al pagar con el carrito vacío se podía pulsar igual, y cuando la conexión era lenta la página parecía congelada. Este capítulo nombra las caras de cada componente (reposo, puntero encima, foco, presionado, deshabilitado, cargando, vacío, error, éxito) y enseña a pedirlas todas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html.

**Andrea Salas** abrió en su teléfono la página que le entregó la inteligencia artificial (IA, *artificial intelligence*) y probó el botón «Ver productos». Se veía perfecto: verde, redondeado, con la tipografía de la marca. Pero en la computadora no cambiaba al pasarle el puntero, al recorrer la página con el teclado no se veía cuál botón estaba activo, el botón «Pagar» se podía pulsar con el carrito vacío y, con la conexión lenta, la lista de productos se quedaba en blanco tantos segundos que Andrea pensó que la tienda se había caído. Todo funcionaba. Lo que faltaba eran **los estados**: las caras que un componente muestra según lo que le esté pasando. Este es el capítulo que cierra la parte de componentes, porque casi todos los capítulos anteriores se quedaron en la cara de reposo.

## El semáforo: un mismo objeto con varias caras según el momento

Un semáforo es un solo aparato con tres caras: rojo, ámbar y verde. Nadie dice «hay tres semáforos». Todos entendemos que es **el mismo objeto** diciendo algo distinto según el momento. Un botón es igual: es un solo componente que, según lo que le pase, se ve de una forma u otra. Cada una de esas formas es un **estado** (*state*).

> **Imagínalo así.** Un semáforo apagado, o con una sola luz fija, no sirve para cruzar la calle. Un botón con un solo aspecto, el de reposo, tampoco sirve para usar la página: quien pasa el puntero no sabe si el botón «ve» que está encima, quien usa el teclado no sabe dónde está parado, quien pulsó no sabe si el clic llegó. Cada cara le dice a la persona algo que necesita saber en ese momento. Y una IA que solo recibe «hazme un semáforo» pinta una sola luz.

La idea es sencilla y su consecuencia es grande: **una interfaz** (*user interface*, lo que la persona ve y toca) **no es una imagen, es un conjunto de imágenes que se alternan según lo que ocurre**. Cuando alguien dice «el botón se ve bien», casi siempre habla de una sola de esas imágenes. El Material Design 3 de Google dedica una [sección completa a los estados de interacción](https://m3.material.io/foundations/interaction/states/overview) precisamente porque es donde las interfaces suelen quedar a medias.

*Diagrama: **Las seis caras de un botón.** El **botón principal** (*primary button*, el de la acción más importante de la zona) «Ver productos» del **hero** (*hero*, la primera zona grande de la página) de Alimentos Ejemplo seis veces, en una fila: reposo (*default*), puntero encima (*hover*, un tono más oscuro), foco (*focus*, con un contorno azul alrededor), presionado (*pressed*, aún más oscuro y un poco más pequeño), deshabilitado (*disabled*, gris apagado) y cargando (*loading*, con una rueda de espera y el texto «Cargando…»). Debajo de cada uno, su nombre en español y en inglés, y una frase que dice qué cambia y quién lo provoca: el puntero, el teclado, el clic, el sistema.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-1))

## Reposo (*default*), puntero encima (*hover*), foco (*focus*) y presionado (*pressed*, *active*)

Cuatro estados que cualquier persona provoca sin saberlo:

- El **reposo** (*default*) es la cara normal: nadie está interactuando. Es la que se muestra en las capturas y en los diseños, y la única que se suele pedir.
- El **puntero encima** (*hover*) ocurre al pasar el puntero (el ratón o el panel táctil) sin pulsar. Es una señal de «esto se puede pulsar»: el botón se oscurece un poco, el **enlace** (*link*) se subraya. Solo existe en dispositivos con puntero: **en el celular no hay *hover***, así que nada importante puede depender de él.
- El **foco** (*focus*) marca cuál elemento recibe lo que se teclea. Se llega a él con la tecla Tab y se ve como un **contorno** alrededor del elemento. Su grosor se mide en **píxeles** (*pixel*, px), el punto más pequeño de la pantalla, y su color se escribe con un **código de color** como #1d4ed8, un azul: se usa azul y no el mostaza de la marca porque el mostaza no contrasta lo bastante sobre el fondo crema. Es lo que permite usar la página sin ratón, y por eso las pautas de accesibilidad exigen que sea [visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html). **Nunca se quita el contorno de foco** sin poner otro mejor: es la causa de que muchas personas se pierdan en una página. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) lo explica con detalle.
- El **presionado** (*pressed*, también *active*) dura mientras se mantiene el clic o el toque. Confirma que el gesto llegó: el botón «se hunde», se oscurece más o se achica un poco.

Los tres últimos son respuestas al usuario; el reposo es la ausencia de respuesta. Por eso es importante que **cada uno sea distinguible de los otros**: si el *hover* y el reposo casi no se distinguen, el *hover* no cumple su función.

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón reaccione» | «Cuando se pase el puntero sobre el botón principal "Ver productos" del hero, oscurece su fondo verde un 10 % con una transición de 0,15 segundos, sin cambiar su tamaño ni su texto. No toques los demás botones» |
| «Que se vea dónde estoy con el teclado» | «Cuando cualquier botón, enlace o campo reciba el foco con la tecla Tab, muestra un contorno azul #1d4ed8 de 3 px separado 2 px del elemento; no lo quites nunca. No cambies el estado de reposo» |
| «Que se note el clic» | «Mientras se mantenga presionado el botón principal, oscurécelo otro 10 % y reduce su tamaño un 3 %. Al soltar, que vuelva a su reposo» |

*Diagrama: **Cómo pasa un botón de un estado a otro.** Un diagrama de estados con cajas y flechas. En la fila de arriba, el camino del ratón: reposo, puntero encima (al acercar el puntero), presionado (al mantener el clic), cargando (al soltar, mientras el sistema trabaja) y, al terminar, éxito o error. En la fila de abajo, el camino del teclado: reposo, foco (con la tecla Tab), presionado (con Enter o la barra espaciadora). Una flecha de regreso lleva de cada estado al reposo cuando el puntero se va o el foco sale. Aparte, en gris, deshabilitado: un estado al que no se llega con el usuario, lo decide el sistema.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-2))

> **Laboratorio interactivo: Un botón, todos sus estados**
>
> Elige un estado del botón principal «Ver productos» del hero (reposo, puntero encima, foco, presionado, deshabilitado o cargando) y mira cómo se llama, qué cambia y cómo se pide. Prueba el botón de verdad con el puntero y con la tecla Tab, y marca la casilla que simula una IA que solo entrega el estado de reposo.
>
> El botón de la maqueta es de verdad: pasa el puntero, pulsa Tab hasta llegar a él y mantenlo presionado. Los botones de arriba solo fuerzan el aspecto.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-lab-1

## Deshabilitado (*disabled*): por qué un botón se apaga y cómo avisar la razón

Un componente **deshabilitado** (*disabled*) está presente pero **no responde**: se ve apagado, en gris, y no se puede pulsar ni enfocar con el teclado. Se usa cuando la acción **todavía no es posible**: «Pagar» con el carrito vacío, «Siguiente» con un **campo obligatorio** (*required field*, uno que hay que llenar) sin llenar.

El problema es que un botón gris **no dice por qué**. Quien lo ve se pregunta «¿está roto?». Hay dos maneras de resolverlo:

1. **Explicar la razón al lado**, con un **texto de ayuda** (*helper text*): «Agrega al menos una caja para pagar».
2. **No deshabilitar, y avisar al pulsar**: dejar el botón activo y, si falta algo, mostrar el error junto al campo que falta. Es lo que muchos sistemas de diseño prefieren cuando la razón no es obvia, porque el aviso le llega a quien lo pidió.

Y una regla: lo deshabilitado **debe seguir siendo legible**. Gris claro sobre blanco que no se lee no es «apagado»: es ilegible. El capítulo [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) vuelve sobre el **contraste** (*contrast*).

*Diagrama: **El botón apagado que no dice por qué.** A la izquierda, «así no»: un botón «Pagar» gris sin ninguna explicación, junto a un carrito vacío; la persona no sabe si falló algo. A la derecha, «así sí»: el mismo botón gris con un texto de ayuda debajo, «Agrega al menos una caja para pagar», y un enlace «Ver productos». Debajo, una tercera opción: el botón activo y, al pulsarlo con el carrito vacío, un aviso que dice qué falta.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Que no se pueda pulsar si falta algo» | «Deshabilita el botón "Pagar" mientras el carrito esté vacío: fondo gris claro y texto gris oscuro legible, y debajo el texto de ayuda "Agrega al menos una caja para pagar". Que se active apenas haya una caja. No cambies el botón "Seguir comprando"» |

## Cargando (*loading*): rueda de espera (*spinner*) y esqueleto (*skeleton*), y cuándo usar cada uno

Cuando una acción o una página tarda, la persona necesita saber que **algo está pasando**. Eso es el estado **cargando** (*loading*). Jakob Nielsen resumió hace décadas los [tres límites de tiempo](https://www.nngroup.com/articles/response-times-3-important-limits/) que se perciben: hasta **0,1 segundos** se siente instantáneo y no hace falta ningún aviso; hasta **1 segundo** la persona nota la espera pero sigue concentrada; hasta **10 segundos** conserva la atención, y más allá empieza a distraerse.

Con eso se eligen las piezas:

- **Nada**, si tarda menos de 1 segundo: una animación de menos de un segundo distrae más de lo que ayuda.
- La **rueda de espera** (*spinner*), un círculo que gira, para esperas cortas y de una **acción**: pulsar «Pagar» y esperar la respuesta. Nielsen Norman Group la recomienda para [esperas de entre 2 y 10 segundos](https://www.nngroup.com/articles/progress-indicators/).
- El **esqueleto** (*skeleton*), unos rectángulos grises con la forma de lo que va a aparecer, para la carga de una **página o de una sección**: las **tarjetas** (*cards*) de productos aparecen como bloques grises que se llenan. El esqueleto da una idea de la **disposición** (*layout*) y [reduce la espera percibida](https://www.nngroup.com/articles/skeleton-screens/).
- La **barra de progreso** (*progress bar*) con porcentaje, para esperas de **10 segundos o más**, porque dice cuánto falta.

Y dos reglas: **un botón que carga se deshabilita** mientras tanto, para que un doble clic no pague dos veces, y **el esqueleto tiene la misma disposición que el contenido real**, para que al llegar los datos nada salte de sitio. Para quien tiene activada la preferencia de menos movimiento, las animaciones se detienen y queda una versión quieta.

*Diagrama: **Nada, rueda de espera y esqueleto.** Tres miniaturas de la sección «Productos destacados» mientras cargan. A la izquierda, «nada»: un recuadro en blanco, y debajo la duda de la persona: «¿se colgó?». En el centro, la rueda de espera: un círculo que gira en medio del recuadro, adecuada para acciones cortas. A la derecha, el esqueleto: cuatro tarjetas grises con la forma de las reales (imagen, nombre y precio como bloques), adecuado para cargar una sección. Debajo, una escala de tiempo con los umbrales: menos de 1 segundo, nada; de 2 a 10 segundos, rueda; carga de página o sección, esqueleto; 10 segundos o más, barra de progreso.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-4))

| Pedido vago | Pedido preciso |
|---|---|
| «Que se note que está cargando» | «Al pulsar "Pagar", reemplaza el texto del botón por una rueda de espera pequeña y el texto "Procesando…", deshabilita el botón mientras tanto y, si tarda más de 5 segundos, muestra debajo "Sigue procesando, no cierres la página". No cambies el tamaño del botón» |
| «Que no se vea en blanco mientras cargan los productos» | «Mientras cargan los productos destacados, muestra cuatro tarjetas esqueleto (rectángulos grises con un brillo suave) con la misma disposición que las tarjetas reales; al llegar los datos, que se reemplacen sin que nada salte» |

> **Laboratorio interactivo: Cargando contra esqueleto**
>
> Simula una conexión rápida, normal, lenta o muy lenta y carga los productos de Alimentos Ejemplo con nada, con una rueda de espera o con un esqueleto. Mira cuánto tiempo pasa sin señal de vida en cada caso y cuál se siente mejor.
>
> Si tu sistema pide menos movimiento, la rueda y el brillo del esqueleto se quedan quietos.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-lab-2

## Vacío (*empty state*): la pantalla sin datos y cómo convertirla en una invitación a actuar

El **estado vacío** (*empty state*) es lo que se ve cuando **no hay nada que mostrar**: un carrito sin productos, una búsqueda sin resultados, una lista que nadie ha llenado. Es el estado que más se olvida, porque en los diseños siempre hay datos. Y es una oportunidad: según Nielsen Norman Group, un buen [estado vacío](https://www.nngroup.com/articles/empty-state-interface-design/) comunica qué ocurre en el sistema, ayuda a aprender y ofrece un camino directo a la tarea clave.

Hay tres versiones, de peor a mejor:

1. **En blanco**: no hay nada. La persona no sabe si cargó, si falló o si está vacío.
2. **Que explica**: «No tienes pedidos todavía». Dice qué pasa, pero deja a la persona sin salida.
3. **Que invita a actuar**: un icono o ilustración, la explicación y un **botón principal** («Crear mi primer pedido»). Es la que convierte el vacío en el primer paso.

Las causas del vacío también se distinguen, porque el mensaje cambia: **primer uso** (aún no hay nada: se invita a crear), **sin resultados** (filtros o búsqueda sin coincidencias: se ofrece quitar filtros o corregir, como vimos en el capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html)) y **vaciado** (la persona borró todo: se confirma y se ofrece volver a empezar).

*Diagrama: **Tres pantallas vacías.** Tres recuadros del **panel de pedidos** (*orders dashboard*, la pantalla interna donde la empresa ve los pedidos de sus clientes) de Alimentos Ejemplo sin ningún pedido. A la izquierda, en blanco: solo los encabezados de la tabla y nada más. En el centro, el que explica: un texto «Todavía no hay pedidos este mes». A la derecha, el que invita a actuar: un icono de caja, el título «Aún no hay pedidos», la frase «Cuando un cliente compre, aparecerá aquí» y un botón principal «Crear un pedido de prueba». Debajo de cada uno, tres comprobaciones: ¿dice qué pasa?, ¿dice qué hacer? y ¿ofrece el botón?* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-5))

| Pedido vago | Pedido preciso |
|---|---|
| «Que no quede vacío» | «Si el carrito está vacío, muestra un icono de caja, el título "Tu carrito está vacío", la frase "Agrega cajas de avena, harinas o conservas" y un botón principal "Ver productos". No cambies el resto de la página» |

> **Laboratorio interactivo: La pantalla vacía**
>
> Borra todos los pedidos del panel de pedidos de Alimentos Ejemplo y compara tres estados vacíos: el blanco, el que explica y el que invita a actuar. Prueba el botón de la tercera versión y mira qué comprueba el laboratorio en cada una.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-lab-3

## Error (*error*) y éxito (*success*): cómo se ven, qué dicen y cuánto duran

Los estados de **error** (*error*) y de **éxito** (*success*) dicen cómo terminó una acción. Se pide cuatro cosas de cada uno:

- **Cómo se ven**: color (rojo y verde), **un icono y un texto** (no solo color), y en un campo, el borde marcado.
- **Qué dicen**: el éxito confirma y dice qué pasó («Pago recibido»); el error dice qué falló y cómo arreglarlo (el capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html) detalla cómo se escribe).
- **Dónde aparecen**: el error, junto a lo que falló o en un **banner de alerta** (*alert banner*); el éxito, en un **aviso emergente** (*toast*) o en una pantalla de confirmación (las piezas del capítulo [5](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html)).
- **Cuánto duran**: el éxito puede irse solo; el **error se queda hasta que se resuelve**.

Un error muy común es que **la IA entregue solo el éxito**: «el pago funcionó» se diseñó, «el pago falló» nadie lo pidió, y la primera vez que falla un pago la persona ve la página congelada.

| Pedido vago | Pedido preciso |
|---|---|
| «Que avise si salió bien o mal» | «Cuando el pago funcione, muestra un banner de éxito verde con una marca y el texto "Pago recibido"; si falla, un banner de error rojo con un icono, el motivo y un botón "Reintentar" que se quede hasta resolverse. No uses solo el color» |

## Seleccionado (*selected*), activo en el menú (*current*) y arrastrado (*dragged*): los estados de la navegación y de las listas

Hay estados que no pasan en el instante sino que **se quedan**:

- **Seleccionado** (*selected*): un elemento de una lista, una **pestaña** (*tab*), una tarjeta o un **chip** (*chip*) que la persona eligió. Se marca con color de fondo o con una marca de verificación.
- **Activo en el menú** (*current*): el enlace de la **página donde estás**. En la **barra de navegación** (*navigation bar*), «Productos» aparece en verde, en negrita y con una línea mostaza debajo cuando estás en la página de productos. Sirve de «usted está aquí» junto a las **migas de pan** (*breadcrumbs*) del capítulo [2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html).
- **Arrastrado** (*dragged*): un elemento que la persona está moviendo, por ejemplo una tarjeta del panel de pedidos reordenada. Se levanta con una sombra y se hace un poco transparente.

Y como son estados distintos del *hover* y del foco, **se combinan**: una pestaña puede estar seleccionada **y** con el puntero encima **y** con foco, y cada combinación debe verse bien. Por eso la tabla de estados de un componente crece rápido, y por eso las **bibliotecas de componentes** (*component libraries*) del capítulo [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) los traen resueltos.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea en qué página estoy» | «En la barra de navegación, marca el enlace de la página actual ("Productos") con texto verde en negrita y una línea mostaza de 2 px debajo; los demás enlaces quedan en reposo. No cambies el orden de los enlaces» |

## El pedido que olvida los estados: por qué la IA entrega la cara normal y deja las demás sin hacer

Cuando alguien pide «un botón» o «una tarjeta», lo que recibe es lo que se **ve** en una captura: el reposo. Los demás estados no se ven en la captura, así que **no se piden, y lo que no se pide, la IA tiende a omitirlo o a resolverlo al azar**. Y los problemas aparecen donde nadie diseñó: el *hover* que no existe, el foco invisible, el botón de pago que se puede pulsar dos veces, la lista que se queda en blanco, el error sin texto.

La solución es dar la lista. Un pedido completo nombra los estados que cada componente necesita, y la forma más corta es **la matriz**: para cada componente, qué estados se piden. «Botón principal: reposo, puntero encima, foco, presionado, deshabilitado y cargando. Campo de texto (*text field*): reposo, foco, error y deshabilitado. Lista de productos: cargando (esqueleto), vacío y con datos.» Es un pedido de tres líneas que evita una semana de correcciones. El capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) lo vuelve parte de las «reglas de la casa» y el [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) lo incluye en la lista de revisión.

*Diagrama: **La matriz de estados.** Dos tablas con las mismas filas, los componentes de Alimentos Ejemplo (botón principal, campo de texto, enlace del menú, tarjeta de producto y lista de productos), y las mismas columnas, los estados (reposo, puntero encima, foco, presionado, deshabilitado, cargando, vacío, error). A la izquierda, «el pedido que olvida los estados»: solo la columna de reposo está marcada. A la derecha, «el pedido completo»: las celdas que cada componente necesita están marcadas, y las que no le corresponden (un enlace no tiene «vacío») llevan un guion.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html#08-diagrama-6))

### Práctica (en el navegador): Mira los estados de una página real sin tocar nada de lo que contiene

Abre la página principal de Wikipedia en español (`https://es.wikipedia.org/wiki/Wikipedia:Portada`). No escribas nada ni inicies sesión: solo recorres.

1. Pasa el puntero por encima de un enlace y de un botón. Anota cómo cambia cada uno.
2. Pulsa la tecla Tab varias veces y mira cómo se ve el **foco** al pasar por enlaces, por el **buscador** (*search bar*) y por los botones. Pulsa Shift y Tab juntas para volver atrás.
3. Mantén pulsado el botón del ratón sobre un enlace, sin soltar, y mira el estado **presionado**. Antes de soltar, mueve el puntero fuera del enlace y suelta: así no navega a ningún lado.
4. Si quieres ver el estado **cargando**, abre las herramientas del navegador (F12 en Windows y Linux, Cmd + Opción + I en macOS), entra a la pestaña «Red» y elige una velocidad lenta, como «3G lenta», y vuelve a cargar la página.

**Qué observar:** cuántos estados distintos provoca una persona en un minuto sin darse cuenta, cuáles se ven con claridad y cuáles casi no se distinguen (por ejemplo, un *hover* muy tenue) y qué muestra la página mientras carga lento: texto primero, imágenes después, o blanco.

> **Un caso real.** Un operador de comercio en línea de la región pidió a una IA «una tarjeta de producto con botón de compra» y recibió una tarjeta bonita. Al revisarla con el teléfono, el equipo notó que el botón no mostraba que estaba cargando y los clientes lo pulsaban dos veces: se generaban pedidos duplicados. La corrección no fue un cambio de diseño: fue pedir la lista de estados del botón, con el estado «cargando» y el botón deshabilitado mientras tanto. Desde entonces, cada pedido de un componente incluye sus estados.

> **En la práctica.** Las bibliotecas de componentes públicas traen cada componente con sus estados resueltos, y sus páginas de documentación los muestran uno por uno: el [Material Design 3](https://m3.material.io/foundations/interaction/states/overview) tiene una guía de estados de interacción, y el catálogo `component.gallery` incluye [botón](https://component.gallery/components/button/), [esqueleto](https://component.gallery/components/skeleton/), [rueda de espera](https://component.gallery/components/spinner/) y [estado vacío](https://component.gallery/components/empty-state/), con ejemplos de muchos sistemas. Pedir «un botón con todos los estados de Material Design 3» le da a la IA una referencia completa y no una invención.

Andrea ya sabe pedirlo: «el botón principal "Ver productos" con reposo, puntero encima, foco, presionado, deshabilitado y cargando, y una lista de productos con esqueleto y estado vacío». Con eso termina la parte de las piezas. En el capítulo [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) empieza otra: cómo se ordenan en la pantalla.

La idea clave: **Pide siempre los estados además de la cara normal: la mayoría de los problemas de una interfaz ocurren en el estado que nadie diseñó.**

### Pruébate

- **¿Por qué no se debe esconder una función importante detrás de un efecto *hover*?**
  Respuesta: Porque en el celular no existe pasar el puntero, y quien usa el teclado tampoco lo provoca: lo importante tiene que verse sin él.
- **¿Para qué sirve el contorno de foco y por qué nunca se quita sin poner otro?**
  Respuesta: Muestra a quien usa el teclado qué elemento está activo; sin él, la persona no sabe dónde está parada en la página.
- **¿Cuándo se usa una rueda de espera y cuándo un esqueleto?**
  Respuesta: La rueda, para esperas cortas de una acción (como pagar); el esqueleto, para cargar una página o una sección, con la forma del contenido que va a aparecer.
- **Un botón «Pagar» gris no dice por qué está apagado. ¿Qué se le agrega?**
  Respuesta: Una razón al lado, como «Agrega al menos una caja para pagar», o se deja activo y se avisa qué falta al pulsarlo.
- **¿Por qué suele fallar la primera vez que algo sale mal en una página generada por una IA?**
  Respuesta: Porque se pidió el estado de éxito y no el de error: lo que no se pide, la IA lo omite o lo resuelve al azar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se entera de que algo está cargando quien usa un **lector de pantalla** (*screen reader*, el programa que lee la página en voz alta) y no ve la rueda de espera?
   Pista: busca «aria-busy loading screen reader».
2. ¿Qué es una **actualización optimista** (*optimistic UI*) y por qué algunas aplicaciones muestran el éxito antes de que el servidor responda?
   Pista: busca «optimistic UI».
3. ¿Qué es el **estado de foco visible** (*focus-visible*) y por qué no aparece al hacer clic con el ratón pero sí con el teclado?
   Pista: busca «focus-visible vs focus».
4. ¿Qué es un **tiempo de espera agotado** (*timeout*) y qué estado de error debería mostrar una página cuando ocurre?
   Pista: busca «timeout error message UX».

### Para saber más

- [Material Design 3: estados de interacción (inglés)](https://m3.material.io/foundations/interaction/states/overview) · referencia
- [Nielsen Norman Group: indicadores de progreso (inglés)](https://www.nngroup.com/articles/progress-indicators/) · lectura
- [Nielsen Norman Group: diseño de estados vacíos (inglés)](https://www.nngroup.com/articles/empty-state-interface-design/) · lectura
- [W3C: criterio 2.4.7, foco visible (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html) · referencia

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

---

# Accesibilidad: que todas las personas puedan usar la página

*Andrea Salas quiere que el botón «Ver productos» resalte más y está a punto de pedirle a una inteligencia artificial (IA) un color de moda. Antes de hacerlo, este capítulo le muestra que un botón que resalta mucho pero no se lee deja afuera a clientes, y le enseña las cuatro cosas concretas que puede pedir y comprobar sin ser técnica: contraste, texto alternativo, teclado con foco visible y no depender solo del color.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, tiene en la cabeza su tercer pedido vago: «que el botón resalte más». Su primera idea es pintarlo de mostaza, el color de acento de la marca, con las letras blancas. Se ve vistoso. Pero **Tomás Quintero**, el analista que mantiene el tablero de ventas, le recuerda algo que ella no había pensado: hay clientes que no verían esas letras, y el **tablero** (*dashboard*) de ventas de Tomás, que mira **Valeria Saavedra**, la directora financiera, tiene un gráfico que algunos compañeros no pueden leer. Este capítulo es el de los nombres para pedir que la página la pueda usar cualquier persona, y para comprobar que la inteligencia artificial (*artificial intelligence*, IA) lo cumplió.

## La rampa y la escalera: lo que se hace para algunas personas termina sirviendo a todas

Imagina la entrada de un edificio con cuatro peldaños. Alguien propone agregar una rampa «para las personas en silla de ruedas». Cuando la rampa existe, la usan también quien empuja un coche de bebé, quien arrastra una maleta, quien tiene una pierna enyesada, el repartidor con cajas y, al final, casi todo el mundo. Lo hecho para unos pocos terminó siendo la entrada de todos.

> **Imagínalo así.** La rampa de una entrada. Nadie la considera un favor especial: es parte de una entrada bien hecha. Con una página web pasa igual. El contraste suficiente, el texto alternativo, el teclado y las letras ajustables nacieron para personas ciegas, con baja visión, daltónicas o con movilidad reducida, y hoy los usa quien mira el celular al sol, quien tiene una mano ocupada, quien está en un bus lleno o quien tiene 55 años y ya no lee letra pequeña.

La **accesibilidad** (*accessibility*, a veces escrita «a11y») es la propiedad de que una página pueda ser percibida, entendida y usada por la mayor cantidad posible de personas, con sus capacidades y sus dispositivos distintos. No es una función aparte que se agrega al final: es una forma de construir. Y para Alimentos Ejemplo es también un asunto de negocio: cada cliente que no puede leer el precio o llegar al botón «Agregar al carrito» es una venta perdida.

*Diagrama: **La rampa de la web.** A la izquierda, una entrada con escalera: pasa quien puede subir peldaños. A la derecha, la misma entrada con rampa: pasan además la silla de ruedas, el coche de bebé, la maleta, la pierna enyesada y las cajas. Abajo, la traducción a la web: contraste, texto alternativo, teclado con foco visible y lector de pantalla son la rampa de la página. Lo que nació para algunas personas lo usa todo el mundo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-diagrama-1))

Hay una ayuda para el camino: las **pautas de accesibilidad para el contenido web** (*Web Content Accessibility Guidelines*, **WCAG**), publicadas por el **W3C** (*World Wide Web Consortium*, el consorcio que fija los estándares de la web). La versión vigente es la **WCAG 2.2** (2023). Cada requisito se llama **criterio** y tiene un nivel: **A** (lo mínimo), **AA** (el nivel que casi todas las leyes y contratos piden) y **AAA** (el más exigente). Nadie espera que memorices los criterios: basta con saber sus nombres para pedirlos. «Cumple el nivel AA de WCAG 2.2» es una frase que la IA entiende, y que en una licitación o un contrato se entiende igual. Esas pautas están ordenadas por cuatro principios (que la página se pueda percibir, operar, entender y que funcione con distintas herramientas), pero en este capítulo vamos directo a las cuatro prácticas que más se ven.

## Contraste suficiente (*color contrast*): las razones 4,5 a 1 y 3 a 1 de las pautas WCAG

El **contraste** (*contrast*) es la diferencia de luminosidad entre el color del texto y el color del fondo. Un gris claro sobre blanco se ve elegante en el monitor de diseño y desaparece en un celular a pleno sol.

Las pautas lo miden con una **razón de contraste** (*contrast ratio*), un número entre 1 a 1 (el mismo color: invisible) y 21 a 1 (negro sobre blanco). Para el nivel AA, el criterio 1.4.3 pide:

- **4,5 a 1** para el texto normal.
- **3 a 1** para el **texto grande** (*large text*): desde 24 **píxeles** (*pixels*, px), el punto más pequeño de la pantalla, o desde unos 18,7 px si va en negrita.

El nivel AAA sube el texto normal a **7 a 1**. Lo que se mide es la combinación, no un color suelto: el mismo mostaza es un buen fondo para letras oscuras y un mal fondo para letras blancas. Con la paleta de Alimentos Ejemplo (cada color se escribe con su **código de color**, como `#2E6B3A`):

| Combinación | Razón | Resultado |
|---|---|---|
| Letras crema `#FFF8EC` sobre el verde `#2E6B3A` | 6,06 a 1 | Pasa AA |
| Letras blancas sobre el mostaza `#E0A526` | 2,19 a 1 | No pasa |
| Letras oscuras sobre el mostaza | 7,19 a 1 | Pasa AA y AAA |
| Gris de la marca sobre el crema de fondo | 4,83 a 1 | Pasa AA |

El primer pedido de Andrea, un botón mostaza con letras blancas, no pasa. Ese botón es el **botón principal** (*primary button*) «Ver productos», el de la acción más importante, y vive en el **hero** (*hero*), la sección grande bajo el encabezado. Hay un segundo contraste que se olvida: el de lo que no es texto, como el borde de un campo de texto o un icono sin palabras. El criterio 1.4.11 pide **3 a 1** para esas partes, para que se vean los límites de lo que se puede tocar.

*Diagrama: **Contraste, así no y así sí.** A la izquierda, dos errores comunes: letras blancas sobre mostaza (2,19 a 1) y gris claro sobre blanco (2,03 a 1); ninguno pasa ni siquiera el mínimo de 3 a 1. A la derecha, tres combinaciones que sí pasan: crema sobre verde (6,06 a 1), oscuro sobre mostaza (7,19 a 1) y gris de la marca sobre crema (4,83 a 1). Abajo, la escala de 1 a 1 hasta 21 a 1, con los umbrales de 3, 4,5 y 7.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-diagrama-2))

| Pedido vago | Pedido preciso |
|---|---|
| «Que el botón resalte más» | «Cambia el botón principal del hero a un fondo mostaza con letras oscuras, con razón de contraste de al menos 4,5 a 1, y no cambies su tamaño ni su texto» |

El primer laboratorio te deja probar tus propias combinaciones.

> **Laboratorio interactivo: Medidor de contraste**
>
> Elige el color del texto y el del fondo del botón «Ver productos», o parte de una de las cuatro combinaciones de ejemplo. Mira la razón de contraste, si pasa el nivel AA para texto normal, el AA para texto grande y el AAA. Cuando no pasa, el laboratorio propone una alternativa del mismo tono que sí pasa: pruébala con el botón y lee el pedido preciso que sale. Cambia a texto grande y mira cuánto se relaja la exigencia.
>
> El botón del laboratorio es solo un dibujo: sirve para mirar el contraste. Fórmula de las pautas WCAG 2.2 (criterio 1.4.3): se compara la luminancia relativa del texto y del fondo. Las cifras son las mismas que da el verificador de WebAIM.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-lab-1

### Práctica (en el navegador): Mide el contraste de tu propia página con el verificador de WebAIM

Abre el verificador de contraste de WebAIM, que es público, gratuito y no pide registro. Los valores que escribirás los sacas de mirar tu página: no copies datos de tu empresa a ningún otro sitio.

1. Abre `https://webaim.org/resources/contrastchecker/`.
2. En «Foreground Color» escribe el color del texto y en «Background Color» el del fondo. Si no los conoces, usa los de Alimentos Ejemplo: `2E6B3A` de fondo y `FFF8EC` de texto.
3. Anota la razón (*contrast ratio*) y mira los avisos «Pass» o «Fail» de cada fila.
4. Cambia el color del texto poco a poco hasta que pase el nivel AA de texto normal.
5. Prueba el mostaza `E0A526` con texto blanco y luego con texto `1F2421`.

**Qué observar:** qué razón da cada combinación, si pasa el nivel AA para texto normal y para texto grande, y qué color de texto lo arregla sin cambiar el fondo. Fíjate en que el verificador separa «Normal Text» de «Large Text» y que una combinación puede pasar una y fallar la otra.

## Texto alternativo (*alt text*): describir la imagen para quien no la ve y cómo se pide

Una persona ciega no ve la imagen del tazón de avena de la **tarjeta** (*card*) de cada producto. Un cliente con un plan de datos limitado la tiene desactivada. Un motor de búsqueda tampoco la «ve». Para todos ellos existe el **texto alternativo** (*alt text*), una descripción corta que acompaña a la imagen y que el lector de pantalla pronuncia en su lugar.

Reglas para pedirlo bien:

- **Describe lo que importa**, no todo lo que se ve: «Tazón de avena en hojuelas con fruta» es suficiente.
- **Corto**, una frase. Sin empezar con «imagen de» ni «foto de»: el lector de pantalla ya anuncia que es una imagen.
- **Si la imagen es un enlace o un botón de icono** (*icon button*, el que lleva un dibujo en lugar de palabras), el texto describe lo que pasa al activarla («Ir al carrito», no «carrito»).
- **Si solo decora**, una guarda de adorno o una sombra, se pide que sea **decorativa** (*decorative*) y el lector de pantalla la salta.
- **Un gráfico del tablero** necesita el texto alternativo de la conclusión, y los datos en una tabla cerca: «Las ventas bajan de 11,2 millones en diciembre a 8,3 en noviembre, después de un pico de fin de año».

*Diagrama: **Texto alternativo, así no y así sí.** La imagen del tazón de avena de la tarjeta de producto, y tres lecturas posibles del lector de pantalla: sin texto alternativo («imagen» y el nombre del archivo), con un texto vago («foto») y con uno bueno («Tazón de avena en hojuelas con fruta»). A la derecha, cuándo se pide: si la imagen informa, una frase corta; si solo decora, se marca como decorativa. Abajo, el pedido vago y el preciso a la IA.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-diagrama-3))

| Pedido vago | Pedido preciso |
|---|---|
| «Ponle descripciones a las imágenes» | «En cada tarjeta de producto, agrega un texto alternativo con el nombre y cómo se ve; las guardas de adorno, márcalas como decorativas, y no toques los textos visibles» |

### Práctica (en el navegador): Mira el texto alternativo de una imagen en una página pública

Solo mirar: no vas a editar nada en la página. Usarás las herramientas del navegador sobre un artículo de Wikipedia.

1. Abre `https://es.wikipedia.org/wiki/Avena` en tu navegador.
2. Haz clic derecho sobre una imagen del artículo y elige «Inspeccionar» (también con F12 en Windows y Linux, o Cmd + Opción + I en macOS).
3. En el panel de las herramientas busca, entre lo que está escrito de la imagen, el texto alternativo: aparece después de la palabra «alt».
4. Prueba con otras tres imágenes del artículo: una foto, un gráfico y un icono pequeño.

**Qué observar:** si cada imagen tiene su descripción, cuáles son cortas y útiles, y cuáles están vacías (una imagen decorativa bien marcada tiene el texto alternativo vacío, no ausente). Pregúntate si podrías entender el artículo oyendo solo esos textos.

## Teclado (*keyboard navigation*) y foco visible (*focus indicator*): usar la página sin ratón

Muchas personas no usan ratón: quien tiene un temblor, una lesión en la mano, quien usa un lector de pantalla, quien prefiere ir rápido con el teclado. Para ellas, la **navegación con teclado** (*keyboard navigation*) es la única forma de moverse: **Tab** avanza al siguiente elemento que se puede usar, **Mayús + Tab** retrocede, **Enter** activa un botón o un enlace y la **barra espaciadora** marca una casilla o también activa un botón.

El **foco** (*focus*) es el elemento que el teclado tiene en este momento, el que recibirá el Enter. Para que se note, la página debe dibujar el **indicador de foco** (*focus indicator*), normalmente un contorno grueso alrededor. Sin él, pulsas Tab y no sabes dónde estás; es como caminar por un edificio con las luces apagadas.

Dos cosas se pueden comprobar sin ser técnico:

1. **Todo lo que se puede usar con el ratón se alcanza con Tab**: los enlaces de la barra de navegación, el buscador, el botón de icono del carrito, los botones del hero y «Agregar al carrito» en cada tarjeta.
2. **El orden de Tab sigue el orden de lectura**: de arriba abajo y de izquierda a derecha. Si el foco salta del encabezado al pie de página y después vuelve al hero, algo está mal.

*Diagrama: **El recorrido de Tab en la página de inicio.** Diez paradas numeradas sobre el encabezado y el hero de Alimentos Ejemplo: logo, los cuatro enlaces, el buscador, el carrito, Ingresar y los dos botones del hero. Abajo, el contraste que importa: el botón «Ver productos» sin indicador de foco (así no) y con un contorno grueso y contrastado (así sí).* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-diagrama-4))

Las pautas WCAG exigen que todo se pueda operar con teclado (criterio 2.1.1) y que el foco sea visible (criterio 2.4.7). La versión 2.2 añadió además un criterio sobre el tamaño del **área táctil** (*touch target*), la zona donde un dedo o un puntero acierta: al menos **24 por 24 píxeles** (criterio 2.5.8, nivel AA). Tiene excepciones: puede ser más chica si a su alrededor queda espacio libre (un círculo de 24 px centrado en ella no toca otra área táctil), si el mismo control existe en otra parte con el tamaño suficiente, si es un enlace dentro de una frase, si el tamaño lo fija el navegador o si el tamaño chico es esencial. Una versión más exigente (2.5.5, nivel AAA) pide 44 por 44. Cuando el cap. [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) hable del espaciado, volverá a esta medida.

| Pedido vago | Pedido preciso |
|---|---|
| «Que se pueda usar con el teclado» | «Haz que todos los enlaces y botones del encabezado y del hero se alcancen con Tab en orden de lectura y se activen con Enter; muestra un contorno de foco de 3 px con alto contraste; no cambies el diseño» |

> **Laboratorio interactivo: Solo con el teclado**
>
> Recorre la página de inicio de Alimentos Ejemplo con los botones Tab, Mayús + Tab y Enter. Cada parada se numera y el laboratorio dice dónde está el foco. Activa tres defectos, uno por uno: sin foco visible, un carrito que el teclado no alcanza y un orden de Tab desordenado, y mira cómo se pierde quien usa teclado. Cada defecto trae el pedido preciso para arreglarlo.
>
> El laboratorio simula la tecla Tab con botones para que no te quedes atrapado: en una página real, Tab y Mayús + Tab hacen lo mismo. Los números azules marcan el orden en que el teclado visita cada elemento; el contorno rojo, un elemento que el teclado no alcanza.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-lab-2

### Práctica (en el navegador): Recorre una página pública usando solo la tecla Tab

Abre `https://www.gov.uk/`, un sitio del gobierno del Reino Unido conocido por su cuidado de la accesibilidad, y no uses el ratón.

1. Pulsa Tab una vez y mira qué aparece: muchos sitios muestran primero un enlace «Skip to main content» (saltar al contenido principal).
2. Sigue pulsando Tab diez veces y anota qué elemento se enfoca en cada una.
3. Pulsa Mayús + Tab para volver atrás y Enter sobre un enlace para entrar.
4. Repite en un sitio comercial cualquiera, sin escribir ni comprar nada.

**Qué observar:** si siempre sabes dónde está el foco, si el orden sigue el de lectura, si alguna parte (un menú, un carrusel) te atrapa o no se alcanza, y qué sitio lo hace mejor.

## Lector de pantalla (*screen reader*), etiquetas y orden de lectura: cómo escucha la página una persona ciega

Un **lector de pantalla** (*screen reader*) es un programa que lee en voz alta lo que hay en la pantalla y deja moverse con el teclado. Ejemplos del mercado: **NVDA** (*Non Visual Desktop Access*) y **JAWS** (*Job Access With Speech*) en Windows, VoiceOver en los equipos de Apple y TalkBack en Android. La persona no ve la maqueta: oye una lista, de arriba abajo, de lo que cada elemento *dice de sí mismo*.

De ahí salen tres requisitos que cualquiera puede pedir:

- **Cada cosa que se puede usar tiene un nombre.** Un botón de icono del carrito sin nombre se oye como «botón». Con nombre se oye «Carrito, 2 productos, botón».
- **Cada campo tiene su etiqueta del campo** (*label*) visible y asociada: «Tu correo» y no solo un marcador de posición (*placeholder*) que desaparece al escribir. El formulario del boletín (cap. [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html)) lo explica a fondo.
- **El orden de lectura sigue el orden visual** y los títulos están bien jerarquizados, para que la persona pueda saltar de sección en sección, como quien hojea un libro por los capítulos.

*Diagrama: **Cómo escucha la página una persona ciega.** A la izquierda, la tarjeta de «Avena en hojuelas». En el centro, lo que dice el lector de pantalla cuando está bien hecha: imagen con su texto alternativo, título, presentación, precio y un botón con nombre completo. A la derecha, la versión mal hecha: «Imagen», cuatro «Botón» idénticos y un carrito sin nombre. Cuatro tarjetas con cuatro botones que dicen lo mismo no se pueden usar.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-diagrama-5))

El mejor ejemplo de un mal nombre son los botones iguales: cuatro tarjetas con cuatro «Agregar al carrito» se oyen idénticos si no dicen a qué producto pertenecen. Por eso se pide que cada botón se identifique: «Agregar al carrito, Avena en hojuelas».

| Pedido vago | Pedido preciso |
|---|---|
| «Que lo pueda leer un lector de pantalla» | «Dale nombre al botón de icono del carrito con el número de productos, haz que cada botón “Agregar al carrito” diga a qué producto pertenece, y deja el aspecto visual igual» |

## No depender solo del color, subtítulos y tamaños de letra ajustables

Tres últimos hábitos, de los que más se olvidan:

**El color no puede ser la única pista.** Quien no distingue el rojo del verde, o ve la página en un celular con el brillo al mínimo, pierde la información. La regla de las pautas (criterio 1.4.1): si algo se comunica con color, también debe comunicarse de otra forma. Un campo con error: borde rojo, un icono de advertencia y un mensaje que lo dice con palabras. Un gráfico del tablero: color, un trazo o una marca distinta en cada línea y el nombre escrito junto a ella.

*Diagrama: **No depender solo del color.** Arriba, un campo de texto con error: solo el borde rojo (así no) frente a borde rojo, icono de advertencia y el mensaje «Escribe un correo con arroba, por ejemplo ana@correo.test» (así sí). Abajo, el gráfico de líneas de ventas por región: tres colores con leyenda aparte frente a tres colores con trazos distintos, una marca en cada línea y su nombre al final.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-diagrama-6))

**Los videos y el audio llevan subtítulos.** Un video de la fábrica sin subtítulos no sirve para una persona sorda, ni para alguien que lo mira en el transporte con el sonido apagado, ni para quien no domina el idioma. También se pide una transcripción cuando el contenido es solo audio.

**El tamaño del texto se puede ajustar.** Quien usa el zoom del navegador o aumenta la letra del celular debe poder leer hasta el doble de tamaño sin que el contenido se corte ni aparezca desplazamiento horizontal (criterio 1.4.4). Una página adaptable (cap. [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)) ya lo hace casi sola; las letras diminutas fijas con píxeles de más lo rompen.

> **Laboratorio interactivo: Cómo la ve una persona daltónica**
>
> Aplica filtros de daltonismo (sin rojo, sin verde, sin azul) o de escala de grises al gráfico de ventas por región del tablero de Tomás Quintero. Mira qué colores se confunden y cuál es la pareja problemática. Después activa «Añadir trazos, marcas y nombres» y comprueba cómo desaparece la confusión: el gráfico se lee igual con cualquier filtro.
>
> Los filtros son una simulación aproximada (matrices de Machado y otros, 2009) de cómo se ven los colores con tres tipos de daltonismo (color blindness) y sin color. Para quien ve sin daltonismo sirven para comprobar el gráfico; no reemplazan una prueba con personas. La forma más común de daltonismo dificulta distinguir el rojo del verde.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html#13-lab-3

> **Un caso real.** Un operador de internet por fibra hasta la casa (*Fiber To The Home*, FTTH) de la región rediseñó su portal de atención (caso ilustrativo, no un cliente concreto) con un botón de pago verde claro con letras blancas, muy de moda, y recibió reclamos de clientes que no encontraban dónde pagar. La revisión mostró una razón de contraste de poco más de 2 a 1. Cambiar el color del texto a un tono oscuro, sin tocar el diseño, resolvió el caso en una tarde. La lección es la misma de Alimentos Ejemplo: una página puede estar terminada y bonita, y seguir siendo inutilizable para una parte de los clientes.

## Pedirle a la IA que revise la accesibilidad de lo que generó y qué no puede comprobar por sí sola

Una IA que genera páginas puede cumplir casi todo lo anterior si se lo pides, y también puede revisar lo que acaba de generar. Dos usos:

1. **Pedirlo desde el principio**, como una regla más que se suma a las ocho reglas de la casa del cap. [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html): «Cumple el nivel AA de WCAG 2.2: contraste, texto alternativo, teclado con foco visible y no depender solo del color».
2. **Pedir una revisión por criterios**: «Revisa esta página contra el nivel AA de WCAG 2.2. Lista cada problema con su lugar, su criterio y el cambio mínimo que lo arregla; no cambies nada todavía».

Pero hay cosas que ninguna IA comprueba sola y que debes mirar tú:

- **Si el texto alternativo dice lo correcto.** La IA puede escribir «imagen de producto» y darlo por cumplido.
- **El orden real de Tab y el foco visible**: se prueban pulsando Tab, como en el laboratorio.
- **Cómo suena con un lector de pantalla de verdad.** Es una prueba que requiere un lector o, mejor, una persona que lo use.
- **El contraste sobre imágenes y degradados**, donde el fondo cambia de un lugar a otro.
- **La comprensión**: si los mensajes de error y los textos se entienden. Eso lo prueban personas.

Un revisor automático detecta a lo sumo una parte de los problemas: lo demás es trabajo humano. Por eso se revisa antes de publicar y no después, cuando ya hay clientes afuera. La teoría de cómo se evalúa una interfaz con personas está en el curso [«Interacción humano-computador»](https://aaramirez.github.io/interaccion-humano-computador/); el HTML que hay detrás de todo esto, en [«Páginas web»](https://aaramirez.github.io/paginas-web/). Los pedidos completos se arman en el cap. [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html).

La idea clave: **La accesibilidad se pide y se verifica con cuatro cosas concretas, contraste, texto alternativo, teclado y foco visible, y se revisa antes de publicar, no después.**

### Pruébate

- **Un botón tiene letras blancas sobre fondo mostaza y da una razón de 2,19 a 1. ¿Pasa el nivel AA? ¿Qué cambiarías?**
  Respuesta: No pasa: el texto normal pide 4,5 a 1 y el grande, 3 a 1. Se cambia el color del texto a uno oscuro (7,19 a 1) o el fondo a uno más oscuro, sin tocar nada más.
- **¿Qué se pide como texto alternativo para una imagen que solo es una guarda de adorno?**
  Respuesta: Que se marque como decorativa, con texto vacío, para que el lector de pantalla la salte; no se escribe una descripción.
- **Pulsas Tab diez veces en una página y no ves dónde está el foco. ¿Qué falla y cómo se pide?**
  Respuesta: Falta el indicador de foco visible. Se pide un contorno grueso y contrastado en todo lo que se puede usar con teclado.
- **¿Por qué un campo de texto con el borde rojo como único aviso de error no cumple?**
  Respuesta: Porque depende solo del color: quien no distingue el rojo, o ve con poca luz, no se entera. Se añade un icono y un mensaje con palabras.
- **¿Qué no puede comprobar por sí sola una IA al revisar la accesibilidad?**
  Respuesta: Si el texto alternativo es el correcto, el orden real del teclado, cómo suena con un lector de pantalla, el contraste sobre imágenes y si los textos se entienden: eso lo revisan personas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un enlace de salto al contenido (*skip link*) y por qué muchas páginas lo esconden hasta que se pulsa Tab?
   Pista: busca «skip to main content» y «skip link accesibilidad».
2. ¿Qué diferencia hay entre baja visión, ceguera y daltonismo, y qué necesita cada grupo de una página?
   Pista: busca «tipos de discapacidad visual y la web» en el sitio de la iniciativa de accesibilidad del W3C (*Web Accessibility Initiative*, WAI).
3. ¿Qué leyes de accesibilidad digital existen en tu país o región, y a quién obligan?
   Pista: busca «ley de accesibilidad web» y el nombre de tu país.
4. ¿Qué es el modo de contraste alto del sistema operativo y cómo cambia el aspecto de una página?
   Pista: busca «modo de contraste alto Windows» y «forced colors».
5. ¿Qué cambió entre WCAG 2.1 y WCAG 2.2, y qué criterios nuevos te tocan a ti además del tamaño del área táctil?
   Pista: busca «What's new in WCAG 2.2» en el sitio del W3C.

### Para saber más

- [WCAG 2.2, la norma completa del W3C (inglés)](https://www.w3.org/TR/WCAG22/) · referencia
- [Contraste (mínimo), criterio 1.4.3 explicado (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · referencia
- [Tamaño del objetivo (mínimo), criterio 2.5.8 (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · referencia
- [Tutorial de imágenes y texto alternativo del W3C (inglés)](https://www.w3.org/WAI/tutorials/images/) · lectura
- [Verificador de contraste de WebAIM](https://webaim.org/resources/contrastchecker/) · herramienta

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

---

# Patrones de página: aterrizaje, tablero, formulario por pasos, lista con detalle y configuración

*Andrea Salas necesita una página para lanzar la mermelada de mora y un tablero más claro para Tomás Quintero. Este capítulo reúne las piezas de los capítulos anteriores en las cinco plantillas que cubren casi todo lo que se pide, y enseña a pedirlas por su nombre en lugar de describirlas desde cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, tiene dos encargos esta semana: una página para lanzar la mermelada de mora y una revisión del tablero de ventas de **Tomás Quintero**, el analista de inteligencia de negocios. Hace un mes habría escrito «hazme una página bonita para vender la mermelada». Ahora ya sabe nombrar el **hero** (*hero*), la **tarjeta** (*card*), el **botón principal** (*primary button*) y la **barra lateral** (*sidebar*). Falta el último escalón: nombrar la pantalla **completa**. Este capítulo reúne lo aprendido en cinco plantillas y muestra cómo se pide cada una.

## Las plantillas de la oficina: casi toda pantalla es una variación de unas pocas

En una oficina nadie redacta una carta desde la hoja en blanco. Hay una plantilla de factura, una de acta de reunión, una de solicitud de vacaciones. Cada una ya trae sus partes en el orden de siempre, y quien la llena solo cambia los datos. Las pantallas funcionan igual: una persona que entra a la web de Alimentos Ejemplo, a su tablero de ventas o al sistema de pedidos reconoce de inmediato qué clase de pantalla tiene delante, aunque nunca la haya visto.

A esa plantilla se le llama **patrón** (*pattern*): una solución de pantalla que se repite porque funciona, con un nombre, unas piezas fijas y un orden habitual. Un patrón no es un componente (un botón, una tarjeta) sino una **combinación** de componentes y secciones. Los capítulos anteriores nombraron las piezas; este nombra los conjuntos.

> **Imagínalo así.** Las plantillas de la oficina. Una plantilla de factura siempre trae el membrete arriba, los datos del cliente a la izquierda, la tabla de productos al centro y el total abajo a la derecha. Si le pides a alguien «hazme una factura», no le explicas dónde va cada cosa. Con las pantallas pasa igual: «una página de aterrizaje con hero, tres beneficios y precios» le dice a una persona, o a una inteligencia artificial (*artificial intelligence*, IA), el orden, las piezas y el propósito de la pantalla en una sola frase.

Cinco patrones cubren casi todo lo que se pide en una empresa como Alimentos Ejemplo:

| Patrón | Para qué sirve | Ejemplo en Alimentos Ejemplo |
|---|---|---|
| Página de aterrizaje (*landing page*) | convencer a alguien de hacer **una** cosa | el lanzamiento de la mermelada de mora |
| Tablero (*dashboard*) | mirar cifras de un vistazo y decidir | el tablero de ventas de Tomás |
| Formulario de varios pasos (*multi-step form*) | pedir muchos datos sin abrumar | el alta de una tienda cliente |
| Lista con detalle (*master-detail*) | recorrer muchos elementos y abrir uno | los pedidos de las tiendas |
| Configuración (*settings*) | ajustar cómo se comporta algo | las alertas del tablero |

Quedan fuera, por ahora, las pantallas de una sola pieza que se verán al final del capítulo (inicio de sesión, error 404, confirmación, carrito). El primer laboratorio entrena la mirada para reconocerlas.

> **Laboratorio interactivo: Reconoce el patrón**
>
> Diez pantallas de ejemplo, dibujadas como esquemas, esperan su patrón. Elige una (con el ratón, o con Tab y Enter) y asígnala a uno de los cinco patrones con los botones. El laboratorio te dice si acertaste y marca en el dibujo **las piezas que delatan** el patrón: la barra lateral y las tarjetas de indicador del tablero, el indicador de pasos del formulario por pasos, la lista a la izquierda del detalle. Si te equivocas, te dice qué pieza te engañó.
>
> Las pantallas son esquemas inventados para el curso, no capturas de ninguna marca. Con el teclado: Tab para recorrer las pantallas, Enter para elegir una y Tab para llegar a los cinco botones de patrón.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-lab-1

## Página de aterrizaje (*landing page*): hero, beneficios, prueba social, precios y llamado a la acción

Una **página de aterrizaje** (*landing page*) es la página a la que llega una persona después de tocar un anuncio, un enlace de correo o un código QR (*Quick Response*, respuesta rápida). Tiene **un solo propósito**: que haga una cosa (comprar, pedir una muestra, suscribirse). Por eso casi no tiene navegación: cada enlace que sale de la página es una puerta de escape.

Sus piezas, de arriba abajo, casi siempre en este orden:

1. **Encabezado** (*header*) corto: logo y, a lo sumo, un botón. A veces ni siquiera lleva barra de navegación.
2. **Hero** (*hero*): titular, subtítulo, **botón principal** (*primary button*) y una imagen. Es lo que se lee primero, arriba a la izquierda (capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html)).
3. **Beneficios** (*benefits*): tres o cuatro iconos con una frase cada uno. Responden «¿qué gano yo?», no «¿qué tiene el producto?».
4. **Prueba social** (*social proof*): lo que dicen otros que ya compraron, en tarjetas con una opinión, un nombre y un oficio. Tiene que ser verdadera: una opinión inventada engaña a quien lee.
5. **Precios** (*pricing*): una o varias tarjetas con el precio, lo que incluye y su propio botón. Si hay una opción recomendada, se marca con una insignia.
6. **Llamado a la acción** (*call to action*, CTA) final: una franja que repite el botón principal para quien llegó hasta abajo convencido.
7. **Pie de página** (*footer*): lo legal y los contactos, sin competir con el botón.

*Diagrama: **Anatomía de una página de aterrizaje.** En el centro, una página de lanzamiento de la mermelada de mora dibujada con rectángulos: encabezado corto, hero con titular y un botón principal, tres beneficios con icono, tres tarjetas de opinión, una tarjeta de precio, una franja final con el botón repetido y el pie de página. A los lados, cada sección con su nombre en español y en inglés, en el orden en que se recorre de arriba hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-1))

Lo que suele salir mal: poner **dos o tres propósitos** (comprar, suscribirse y leer el blog, todo en la misma pantalla), esconder el botón principal después de mucho texto, o llenarla de beneficios que son características («12 frascos de 300 g») en lugar de ventajas («lista para untar, sin conservantes artificiales»). La tabla muestra cómo se traduce el primer hallazgo a un pedido:

| Pedido vago | Pedido preciso |
|---|---|
| «Hazme una página bonita para vender la mermelada» | «Crea una página de aterrizaje para la Mermelada de mora con un hero (titular, subtítulo y botón principal «Pedir caja»), tres beneficios con icono, una fila de tres opiniones de tiendas, una tarjeta de precio de la caja de 12 × 300 g (US$57,60) con la insignia «−10 %» y una franja final que repita el botón. Sin barra de navegación» |

### Práctica (en el navegador): Lista las secciones de una página de aterrizaje pública

Abre en el navegador la página de descarga de un producto público, por ejemplo `https://www.mozilla.org/es-ES/firefox/new/`. Solo vas a mirar: no descargues nada ni escribas en ningún campo. Baja por la página de arriba abajo y apunta, en un papel o en una hoja de cálculo, cada sección con su nombre del curso (encabezado, hero, beneficios, prueba social, precios, llamado a la acción, pie de página). Después busca el botón principal y cuenta cuántas veces se repite.

1. Haz la lista de secciones en el orden en que aparecen.
2. Marca cuáles de las siete piezas de este capítulo existen y cuáles no.
3. Anota las veces que aparece el botón principal y con qué texto.

**Qué observar:** cuántas secciones tiene la página, en qué orden aparecen el precio y la prueba social (si existen: hay productos gratuitos que no tienen precio) y dónde se repite el botón principal. Compara con la anatomía de la figura anterior. La página puede cambiar con el tiempo y según tu país: lo que importa es el método de lista, no que coincida una por una.

## Tablero (*dashboard*): tarjetas de indicador, gráficos, filtros y la jerarquía de lo que se mira primero

Un **tablero** (*dashboard*) es una pantalla para **mirar** cifras y decidir, no para llenar datos. Su pregunta es «¿cómo vamos?», y debe contestarse en cinco segundos. El de Tomás Quintero tiene las piezas clásicas:

- **Barra lateral** (*sidebar*) a la izquierda con las secciones: Resumen, Ventas, Productos, Clientes.
- **Encabezado** con el título («Ventas · noviembre 2026») y, a la derecha, los **filtros** (*filters*): Región (Todas, Norte, Centro, Sur) y Periodo.
- **Tarjetas de indicador** (*KPI cards*, de *Key Performance Indicator*): una cifra grande con su rótulo. En el de Tomás, **Ventas del mes** US$8,3 millones, **Pedidos** 83.300, **Clientes activos** 200.000 y **Margen bruto** 40 %.
- Un **gráfico de líneas** (*line chart*) con las ventas de los últimos doce meses.
- Una **tabla** (*table*) de los productos más vendidos.

*Diagrama: **Anatomía del tablero de ventas de Tomás.** Una pantalla dibujada con rectángulos: un encabezado con el título «Ventas · noviembre 2026» y dos filtros a la derecha, la barra lateral con cuatro opciones, una fila de cuatro tarjetas de indicador, un gráfico de líneas de doce meses y una tabla de productos. Cada pieza lleva su nombre en español y en inglés. La fila de tarjetas está justo debajo del título porque es lo primero que se lee.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-2))

Lo que importa en un tablero es la **jerarquía de lo que se mira primero**. La vista recorre la pantalla de arriba hacia abajo y de izquierda a derecha (el patrón de lectura en F del capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html)). Así que arriba, en la primera fila, va lo que decide; el detalle va abajo. Valeria Saavedra, la directora financiera, abre el tablero para saber si se cumplieron las ventas. Si esa cifra está en la última tarjeta, a la derecha y debajo de un gráfico, tiene que buscarla, y lo que hay que buscar se pasa por alto.

Qué suele salir mal: **demasiadas tarjetas** (ninguna destaca), gráficos sin título que dicen qué miden, filtros que no se ven aplicados («¿estas cifras son de todas las regiones o del Norte?») y una tabla ancha que se desborda en el celular (ver capítulo [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)). Cuál gráfico usar para cada indicador es tema de otro curso: [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/temario.html), en preparación.

> **Laboratorio interactivo: Arma un tablero**
>
> Tienes el tablero de ventas de Tomás con sus cuatro tarjetas, el gráfico y la tabla. Elige qué dato debe encontrar Valeria primero y mueve las tarjetas con los botones ◀ y ▶, o súbelas por encima del gráfico, para ver cómo cambia el **recorrido de lectura**: los números sobre cada pieza indican en qué puesto se lee. Prueba también la jerarquía plana (todo del mismo tamaño) frente a una tarjeta destacada, y mira cuántas piezas se leen antes de llegar al dato que decide.
>
> Haz clic en una tarjeta del tablero para elegirla. Los números negros son el orden de lectura (arriba a la izquierda primero, como en el patrón de lectura en F) y el rojo marca el dato que Valeria busca. Es una regla simplificada para ver la idea, no una medición: una tarjeta destacada se cuenta justo después del título y los filtros. Las cifras son las del tablero de ejemplo de Alimentos Ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-lab-2

| Pedido vago | Pedido preciso |
|---|---|
| «Que el tablero se vea más ordenado» | «En el tablero de ventas, deja la fila de cuatro tarjetas de indicador justo debajo del título, con Ventas del mes primero y en tamaño mayor; pon el gráfico de líneas debajo y la tabla al final. No cambies los filtros ni la barra lateral» |

## Formulario de varios pasos (*multi-step form*, *wizard*): pasos, progreso, volver y guardar

Un **formulario de varios pasos** (*multi-step form*, también llamado *wizard*, «asistente») reparte un formulario largo en pantallas cortas, cada una con un tema. Piensa en una ventanilla de banco que no te pide todos los datos de golpe sino que va pasando por «tus datos», «tu dirección» y «confirma». Cada paso es fácil por sí solo, y saber cuántos faltan baja la sensación de peso. El capítulo [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html) explica los campos; este patrón los **organiza**.

Sus piezas:

- **Indicador de pasos** (*stepper*): «Paso 2 de 3» o tres círculos numerados unidos por una línea.
- **Título del paso** (*step title*): una palabra («Entrega»).
- **Campos de texto** con su **etiqueta del campo** (*label*) y, cuando hace falta, un **texto de ayuda** (*helper text*).
- Un **botón principal** «Continuar» y un **botón fantasma** «Atrás». Volver no debe borrar lo que ya se escribió.
- Un enlace «Guardar y salir» para quien no puede terminar ahora.
- Al final, un paso de **revisión** donde se ve todo junto antes de enviar.

*Diagrama: **Anatomía de un formulario de tres pasos.** La pantalla del paso 2 («Entrega») del alta de una tienda cliente: arriba, el indicador de pasos con tres círculos (el primero ya hecho, el segundo activo, el tercero pendiente) y el enlace «Guardar y salir»; debajo, el título del paso, tres campos de texto con su etiqueta, el texto de ayuda de uno de ellos y, abajo, el botón fantasma «Atrás» a la izquierda y el botón principal «Continuar» a la derecha. Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-3))

Cuándo conviene: cuando hay más de unos pocos campos, cuando se pueden agrupar por tema o cuando algunos datos solo se necesitan según las respuestas anteriores. Cuándo no: un formulario de tres campos (nombre, correo, mensaje) en tres pasos solo agrega clics. Lo que más suele salir mal: pasos que no se pueden revisar, un «Atrás» que pierde los datos, un indicador de pasos que miente (dice «2 de 3» y luego aparecen cinco pasos) y pedir datos que todavía no hacen falta. La **divulgación progresiva** (*progressive disclosure*), mostrar solo lo necesario en cada momento, es la idea que sostiene el patrón; la describe el [Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/).

> **Laboratorio interactivo: Formulario de tres pasos**
>
> Un formulario de alta de tienda tiene nueve campos. Asigna cada uno al paso 1, 2 o 3, o decide no pedirlo todavía, y activa o no el indicador de pasos y el enlace «Guardar y salir». Mira la versión larga (todo en una pantalla) frente a tu versión por pasos. **Aviso:** los porcentajes salen de un modelo de ejemplo, inventado para el laboratorio, no de mediciones reales: sirven para ver cómo se mueve el resultado al agrupar y quitar campos, no para predecir el de una empresa.
>
> **Modelo de ejemplo, no medición real.** Cada campo suma una «fricción» (obligatorio 1, opcional 0,5, formas de pago 1,5, el dato fiscal 2) y cada pantalla pierde una parte de las personas que crece más rápido que la fricción: pantallas más cargadas, más abandono. El indicador de pasos y el enlace «Guardar y salir» reducen esa pérdida, y cada paso extra cuesta un pequeño clic. Los números son inventados para ver el efecto de agrupar y quitar campos; no los uses para predecir el resultado de ninguna empresa.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-lab-3

| Pedido vago | Pedido preciso |
|---|---|
| «El formulario de alta de tiendas es muy largo, arréglalo» | «Convierte el formulario de alta en tres pasos: Datos de la tienda, Entrega y Revisión. Muestra «Paso 2 de 3» arriba, el botón fantasma «Atrás» y el botón principal «Continuar» abajo, y un enlace «Guardar y salir». No cambies los campos ni sus etiquetas del campo» |

## Lista con detalle (*master-detail*): la lista a la izquierda y el elemento a la derecha

En una **lista con detalle** (*master-detail*) la pantalla se parte en dos: a la izquierda una **lista** (*list*) de elementos y a la derecha el **panel de detalle** del elemento elegido. Es el patrón del correo electrónico (los mensajes a la izquierda, el mensaje abierto a la derecha) y del sistema de pedidos de las tiendas de Alimentos Ejemplo. Su gracia es que no hay que ir y volver: se recorre la lista y el detalle cambia sin salir de la pantalla.

Piezas:

- **Buscador** (*search bar*) y **filtros** encima de la lista (capítulo [6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html)).
- La **lista**, con filas iguales: nombre, una línea de apoyo y, a menudo, una **insignia** (*badge*) de estado.
- El **elemento seleccionado**, resaltado: es la señal de «este es el que estás viendo».
- El **panel de detalle**: título, insignia, datos, una **tabla** de líneas y los **botones de acción** (el principal arriba o abajo y el resto como botones secundarios).
- En el celular, las dos columnas no caben: la lista ocupa toda la pantalla y el detalle se abre **encima**, con una flecha para volver (capítulo [10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)). Material Design lo llama «lista-detalle» entre sus [disposiciones canónicas](https://m3.material.io/foundations/layout/canonical-layouts).

*Diagrama: **Anatomía de una lista con detalle.** La pantalla de pedidos: a la izquierda, un buscador y una lista de cuatro pedidos de tiendas (#1042 a #1045), con el segundo resaltado como elemento seleccionado; a la derecha, el panel de detalle del pedido #1043, con una insignia «Pendiente», una tabla con tres líneas de producto que suman US$211,20 y, abajo, los botones de acción, entre ellos «Marcar como entregado». Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-4))

Este patrón trae una **excepción conocida** a la regla del capítulo [14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) de un solo desplazamiento: en una pantalla grande de altura fija, la lista y el detalle se desplazan cada uno por su lado, y funciona porque la página en sí no se mueve y cada panel muestra su barra. Se acepta solo así, avisada. Si además la página entera se desplaza, aparece el **desplazamiento anidado** (*nested scroll*): la persona no sabe qué parte se mueve. En el celular se evita por completo. Otros fallos: no resaltar el elemento seleccionado, filas tan parecidas que no se distinguen y un detalle sin botón de acción claro.

| Pedido vago | Pedido preciso |
|---|---|
| «Quiero ver los pedidos y sus detalles» | «Crea una pantalla de lista con detalle: a la izquierda un buscador y la lista de pedidos con el nombre de la tienda y una insignia de estado; a la derecha el detalle del pedido seleccionado con una tabla de productos y el botón principal «Marcar como entregado». Resalta la fila seleccionada. En el celular, muestra la lista y abre el detalle encima» |

## Configuración o ajustes (*settings*): secciones, interruptores y el botón de guardar

Una pantalla de **configuración** (*settings*, también «ajustes») es donde la persona cambia cómo se comporta algo: sus avisos, su idioma, su privacidad. Se reconoce por tener muchas **filas** con una pregunta y un control, agrupadas por tema. En el tablero de Tomás, por ejemplo, está la configuración de **alertas**: avisarle por correo cuando las ventas caen por debajo de la meta.

Piezas:

- Un **menú de secciones** a la izquierda (Cuenta, Notificaciones, Privacidad) o, en el celular, una lista que abre cada sección.
- **Títulos de sección** y **filas**: una pregunta clara (la etiqueta del campo), un **texto de ayuda** que dice qué pasa al activarla y el control a la derecha.
- Controles según el tipo de decisión: **interruptor** (*switch*) para encender o apagar, **casilla** (*checkbox*) para elegir varias opciones, **botones de opción** (*radio button*) para elegir una, **selector** (*select*) para una lista larga.
- Una **barra de acciones** al pie con el **botón principal** «Guardar cambios» y un botón fantasma «Descartar cambios». Un interruptor que se aplica al instante (como el de encender las luces) no necesita guardar; los que se confirman en grupo, sí. Hay que decidirlo y ser coherente: mezclar los dos modos en la misma pantalla confunde.

*Diagrama: **Anatomía de una pantalla de configuración.** La sección «Notificaciones» de las alertas del tablero: un menú de secciones a la izquierda (con «Notificaciones» seleccionada); a la derecha, un título de sección, dos filas con etiqueta, texto de ayuda e interruptor, un grupo de dos casillas para elegir canales y, al pie, la barra de acciones con el botón principal «Guardar cambios» y el botón fantasma «Descartar cambios». Cada pieza lleva su nombre en español y en inglés.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html#15-diagrama-5))

Lo que suele salir mal: rótulos ambiguos («Activar» sin decir qué), interruptores cuyo estado no se entiende (¿«Sí» significa que recibo o que no recibo avisos?), un botón «Guardar» escondido al final de una página muy larga y cambios que se pierden al salir sin avisar. El capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) cubre los estados de cada control.

| Pedido vago | Pedido preciso |
|---|---|
| «Que el usuario pueda configurar sus avisos» | «Crea una pantalla de configuración de alertas con un menú de secciones a la izquierda (Cuenta, Notificaciones, Privacidad) y, en Notificaciones, dos interruptores con texto de ayuda («Ventas por debajo de la meta», «Resumen semanal por correo»), dos casillas de canal (Correo, Celular) y una barra al pie con el botón principal «Guardar cambios» y el botón fantasma «Descartar cambios»» |

## Otras páginas que se piden a menudo: inicio de sesión, error 404, confirmación y carrito

Además de los cinco patrones, hay pantallas pequeñas que aparecen en casi todo producto. Se piden por su nombre, y vale la pena conocer sus piezas:

- **Inicio de sesión** (*login*, *sign in*): un contenedor centrado con dos campos de texto (correo y contraseña), un botón principal «Ingresar», un enlace «¿Olvidaste tu contraseña?» y, si se permite, una opción para crear cuenta. Sin barra de navegación: la persona está haciendo una sola cosa.
- **Error 404** (*not found*): la página que sale cuando el enlace no existe. Debe decir con palabras claras qué pasó («No encontramos esta página»), no culpar a la persona y ofrecer una salida: un botón «Volver al inicio» y, mejor, un buscador.
- **Confirmación** (*confirmation page*): la que aparece al terminar una acción. Dice que **sí** funcionó, resume lo que se hizo (número de pedido, fecha) y dice qué sigue. Es un **estado de éxito** (capítulo [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html)) a pantalla completa. El GOV.UK Design System tiene un [patrón de páginas de confirmación](https://design-system.service.gov.uk/patterns/confirmation-pages/) muy claro.
- **Carrito** (*cart*): la lista de lo elegido, con cantidad editable, precio por línea, un resumen del total y un botón principal «Ir a pagar». Es la puerta del **proceso de pago** (*checkout*), que suele ser en sí un formulario de varios pasos.

> **En la práctica.** Los catálogos de patrones son públicos y se pueden consultar sin registro. El GOV.UK Design System, del gobierno del Reino Unido, publica [patrones completos](https://design-system.service.gov.uk/patterns/) (páginas de confirmación, de preguntas, de errores) con el porqué de cada decisión. Material Design define las [disposiciones canónicas](https://m3.material.io/foundations/layout/canonical-layouts) (lista-detalle, panel de apoyo, galería). Carbon, el sistema de IBM, tiene guías para [tableros de datos](https://carbondesignsystem.com/data-visualization/dashboards/). Los tres son ejemplos públicos del mercado: no hay que adoptarlos, pero sirven para saber cómo suena un buen nombre de patrón.

## Cómo describir un patrón completo con las piezas que ya sabes nombrar

Con el vocabulario del curso, describir una pantalla completa es una frase con tres partes: **el nombre del patrón**, **sus piezas en orden** y **lo que no se toca o no se quiere**. Compara estas dos versiones del pedido de Andrea para el lanzamiento:

> Vago: «Hazme una página para el lanzamiento de la mermelada, que se vea moderna y que la gente compre.»

> Preciso: «Crea una **página de aterrizaje** para la Mermelada de mora con: **hero** (titular «Mermelada de mora, como la de casa», subtítulo, **botón principal** «Pedir caja» e imagen de un frasco), **tres beneficios** con icono, **tres tarjetas de opinión** de tiendas, **una tarjeta de precio** de la caja de 12 × 300 g (US$57,60) con la insignia «−10 %» y una **franja final** con el botón repetido. Usa los colores y la tipografía de la web actual. Sin barra de navegación.»

La segunda contiene el patrón, siete piezas, los textos exactos y una restricción. No dice «moderno»: ese adjetivo se reemplazó por decisiones concretas (capítulo [11](https://aaramirez.github.io/anatomia-de-una-pagina-web/11-tipografia-color-e-iconos.html)). El orden de la receta, que formaliza el capítulo [16](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html), es: **patrón, piezas, textos, qué no se toca**.

Dos consejos finales. Primero, si no sabes qué patrón es, **descríbele a la IA el propósito** («quiero que una tienda nueva se dé de alta con pocos datos») y pídele que proponga el patrón con sus piezas antes de dibujar nada: es más barato corregir una lista que una pantalla. Segundo, un patrón es un punto de partida, no una cárcel: puedes pedir «un tablero con una barra de filtros arriba en lugar de la barra lateral», porque ya sabes cómo se llaman las piezas que cambias.

La idea clave: **Antes de describir una pantalla desde cero, nómbrala como un patrón: «una página de aterrizaje con hero, tres beneficios y precios» ya dice el noventa por ciento.**

### Pruébate

- **¿Por qué una página de aterrizaje casi no lleva barra de navegación?**
  Respuesta: Porque tiene un solo propósito (que la persona haga una cosa) y cada enlace que sale de la página es una puerta de escape. Lo que sí lleva es el botón principal, que se repite.
- **En el tablero de Tomás, Valeria busca si se cumplieron las ventas. ¿Dónde debería estar esa cifra y por qué?**
  Respuesta: En la primera tarjeta de la primera fila, arriba a la izquierda y con el tamaño mayor, porque la mirada recorre la pantalla de arriba abajo y de izquierda a derecha, y lo que decide debe leerse primero.
- **¿Cuándo no conviene un formulario de varios pasos?**
  Respuesta: Cuando hay pocos campos (por ejemplo tres): partirlo solo agrega clics. Conviene cuando hay muchos campos agrupables por tema o que dependen de respuestas anteriores.
- **¿Cómo se ve en el celular una lista con detalle?**
  Respuesta: La lista ocupa toda la pantalla y el detalle se abre encima, con una flecha para volver; las dos columnas no caben a la vez.
- **¿Cuándo una pantalla de configuración necesita «Guardar cambios» y cuándo no?**
  Respuesta: Los controles que se aplican al instante (un interruptor que enciende algo) no lo necesitan; los que se confirman en grupo, sí. Lo importante es elegir un modo y no mezclarlos en la misma pantalla.
- **Reescribe «hazme una página para vender» usando el nombre del patrón y las piezas.**
  Respuesta: «Crea una página de aterrizaje con hero (titular, subtítulo y botón principal), tres beneficios con icono, tres opiniones de clientes, una tarjeta de precio y una franja final con el botón repetido. Sin barra de navegación.»

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **prueba A/B** (*A/B test*) y cómo se usa para decidir entre dos versiones de una página de aterrizaje?
   Pista: busca «prueba A/B qué es».
2. ¿Qué es la **tasa de conversión** (*conversion rate*) y qué conversión mide una página de aterrizaje?
   Pista: busca «tasa de conversión definición».
3. ¿Qué es la **carga cognitiva** (*cognitive load*) y qué tiene que ver con partir un formulario en pasos?
   Pista: busca «cognitive load UX».
4. ¿Qué es un **boceto de baja fidelidad** (*wireframe*) y en qué se parecen los dibujos de este capítulo?
   Pista: busca «wireframe qué es».

### Para saber más

- [Wizards: Definition and Design Recommendations, Nielsen Norman Group (inglés)](https://www.nngroup.com/articles/wizards/) · lectura
- [Progressive Disclosure, Nielsen Norman Group (inglés)](https://www.nngroup.com/articles/progressive-disclosure/) · lectura
- [Patrones del GOV.UK Design System (inglés)](https://design-system.service.gov.uk/patterns/) · catálogo
- [Disposiciones canónicas de Material Design 3 (inglés)](https://m3.material.io/foundations/layout/canonical-layouts) · catálogo

---

# Cómo pedirle cambios a la IA: de vago a preciso

*Andrea Salas ya sabe nombrar las partes de la web de Alimentos Ejemplo y del tablero de Tomás Quintero. Este último capítulo junta todo en un método: la fórmula del pedido preciso, cómo dar referencias y capturas, por qué se pide un cambio a la vez, cómo revisar el resultado en tres minutos y qué hacer cuando la IA se equivoca. Al final, Andrea resuelve sus tres pedidos vagos con una inteligencia artificial (IA) y escribe el pedido completo para la página y el tablero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html.

Hace quince capítulos, **Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, escribió tres pedidos: «que se vea más moderno», «pon eso de arriba más grande» y «que el botón resalte más». Las tres veces la inteligencia artificial (*artificial intelligence*, IA) hizo algo, y las tres veces no era lo que Andrea tenía en la cabeza. Ahora ya conoce el [encabezado y el hero](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) (*header* y *hero*), los botones, las **tarjetas** (*cards*), los estados, el espaciado y las reglas de una buena interfaz. Este capítulo convierte ese vocabulario en un método para pedir, tanto para la web como para el **tablero** (*dashboard*) de ventas de Tomás Quintero. Al final volverás a esos tres pedidos y los resolverás uno por uno.

## El encargo al maestro de obras: dónde, qué, cómo y con qué cuidado

Imagina que contratas a un maestro de obras para arreglar tu casa. Si le dices «mejora la cocina», no sabes qué recibirás: puede cambiar la mesada, pintar las paredes o tirar un muro. Si le dices «cambia la mesada de la cocina por una de granito gris, de 2 metros, sin tocar los gabinetes ni la pared», recibes lo que querías. El maestro de obras no es torpe: es que cada decisión que tú no tomas, la toma él con su gusto.

> **Imagínalo así.** La IA es un maestro de obras muy rápido y muy obediente que no conoce tu casa. Ejecuta con exactitud lo que le dices y rellena con su criterio lo que no le dices. Un pedido vago no sale «mal»: sale con el criterio de otra persona. Un pedido preciso le quita decisiones: dónde, qué, cuánto y qué no se toca.

Un **pedido** (*prompt*), en este curso, es el texto que le escribes a una IA para que cambie algo. Todo lo que aprendiste sirve para esto: el vocabulario del [capítulo 1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) es el que la IA conoce, porque aprendió leyendo millones de páginas y herramientas de diseño que usan esos nombres.

## La fórmula del pedido: componente, estado, lugar, cambio, cuánto y qué no tocar

Un pedido preciso responde seis preguntas. Las cinco primeras dicen **qué hacer** y la última dice **qué no hacer**:

1. **Componente** (*component*): ¿qué pieza? «El titular del hero», no «eso de arriba».
2. **Estado** (*state*): ¿en cuál? En reposo, con el puntero encima, con foco, deshabilitado, cargando, vacío o con error (el [capítulo 8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html) los explica). Si no dices nada, se entiende que es el reposo.
3. **Lugar**: ¿en qué parte de la página? «En la sección hero, arriba a la izquierda».
4. **Cambio**: ¿qué se modifica? El tamaño de la letra, el color de fondo, las esquinas, el relleno (*padding*, el espacio por dentro).
5. **Cuánto**: ¿cuánto? Con cifra: «de 40 a 48 **píxeles** (*pixels*, px)». Una cifra se puede comprobar; «más grande» no.
6. **Qué no tocar**: ¿qué debe quedar exactamente igual? Es la parte que casi nadie escribe y la que más pedidos salva.

*Diagrama: **La fórmula del pedido preciso.** Seis cajas encadenadas: componente, estado, lugar, cambio, cuánto y qué no tocar. Debajo de cada una, su pregunta y la respuesta del ejemplo («el titular del hero», «en reposo», «sección hero, arriba a la izquierda», «aumentar el tamaño de la letra», «de 40 a 48 px», «el subtítulo, los botones y los colores»). Abajo, el pedido vago de Andrea con las respuestas que le faltan y el pedido preciso completo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-1))

La diferencia se ve en la misma tabla que usa todo el curso. El **botón principal** (*primary button*) es el de la acción más importante de una zona: en el hero, «Ver productos».

| Pedido vago | Pedido preciso |
|---|---|
| «Pon eso de arriba más grande» | «Aumenta el tamaño de la letra del titular del hero de 40 a 48 px y deja el subtítulo igual» |
| «Que el botón resalte más» | «Cambia el color de fondo del botón principal "Ver productos" al color de acento (mostaza) con letras oscuras y no toques los demás botones» |
| «Que se vea más moderno» (primer cambio) | «Redondea las esquinas de las tarjetas de productos destacados de 13 a 16 px; no toques textos ni colores» |
| «Que se vea más moderno» (segundo cambio) | «Agrega una sombra suave a las tarjetas de productos destacados; no toques textos ni colores» |
| «Que se vea más moderno» (tercer cambio) | «Aumenta el relleno vertical de la sección hero de 48 a 64 px; no toques textos ni colores» |

El vocabulario de cada casilla ya lo aprendiste en los capítulos anteriores; lo nuevo es la **receta**. Pruébala en el redactor.

> **Laboratorio interactivo: Redactor de pedidos**
>
> Carga uno de los tres pedidos vagos de Andrea y mira cómo se convierte en un pedido preciso: componente, estado, lugar, cambio, cuánto y qué no tocar. Cambia cualquier selector y la frase se reescribe sola. Pulsa «Aplicar a la maqueta» para ver el cambio y pide uno por uno los tres cambios de «moderno». Deja vacío «Qué no tocar» y mira la advertencia.
>
> El redactor no usa inteligencia artificial: arma el pedido con plantillas y cambia la maqueta con reglas fijas. Sirve para ver cómo se ve una frase completa. Los cambios con «puntero encima» solo se notan al pasar el puntero sobre el botón «Ver productos».
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-1

Los tres pedidos de Andrea, resueltos con la fórmula, se ven así:

*Diagrama: **Los tres pedidos vagos de Andrea y su versión precisa.** Cuatro columnas por fila: el pedido vago, lo que la IA pudo entender (varias lecturas posibles), el pedido preciso y lo que cambia en la página. «Moderno» se descompone en tres cambios medibles; «eso de arriba» se vuelve el titular del hero con una cifra; «el botón» se vuelve el botón principal «Ver productos» con color y texto definidos.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-2))

Fíjate en que el primero no se resuelve con **un** pedido: «moderno» no es un cambio, es una impresión. Para obtenerla hay que decidir qué la produce (las esquinas, la sombra, el espacio) y pedir cada cosa. El segundo laboratorio muestra lado a lado qué hace la IA con cada versión.

> **Laboratorio interactivo: Antes y después**
>
> Elige uno de los tres pedidos de Andrea. A la izquierda verás lo que podría salir del pedido vago, y puedes pulsar «Pedir de nuevo» para ver otras dos interpretaciones; a la derecha, lo que sale del pedido preciso, que siempre es lo mismo. La lectura de abajo dice qué cambió además de lo que Andrea quería.
>
> Los resultados son ejemplos preparados de antemano, no de una IA real: una IA real puede dar otras interpretaciones del pedido vago, y justamente ese es el problema. Se muestra la parte de arriba de la página, en pequeño.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-2

### Práctica (en el navegador): Pide lo mismo de dos formas a la IA que ya uses

Esta práctica usa el asistente de IA que ya tengas (el de tu empresa si está permitido, o uno público y gratuito). Usa **solo** la maqueta de este curso: no pegues datos, nombres ni cifras reales de tu empresa.

1. Describe la web de Alimentos Ejemplo en tres líneas (encabezado con logo y navegación, hero con titular y dos botones, cuatro tarjetas de productos) y pídele a la IA que genere esa página.
2. Con la página generada, haz el primer pedido: «Que el botón resalte más».
3. En una conversación nueva con la misma página, haz el pedido preciso: «Cambia el color de fondo del botón principal "Ver productos" al color de acento (mostaza) con texto oscuro y no toques los demás botones».
4. Compara las dos respuestas: ¿cuál cambió solo lo que pediste y cuál tocó más botones?

**Qué observar:** cuántos botones cambiaron en cada caso, si el texto se lee sobre el nuevo fondo y si algo más cambió sin que lo pidieras. Si la IA te devolvió dos versiones distintas para el mismo pedido vago, anótalo: es la variación que la fórmula quita. Más adelante, en la sección «Revisar el resultado», tendrás una lista para comprobarlo con método.

> **En la práctica.** Muchos equipos de diseño tienen hace años la misma costumbre con las personas, no con las IA: un **encargo de diseño** (*design brief*) dice qué se quiere, para quién, en qué lugar y qué no se puede cambiar. La fórmula del pedido es un encargo de diseño de una frase. Si tu empresa ya tiene uno para la web, úsalo como punto de partida: la IA agradece lo mismo que un diseñador.

## Dar referencias: una captura, un sitio parecido o un componente del sistema de diseño

A veces no hay palabra, pero sí hay ejemplo. Una **referencia** (*reference*) es algo que ya existe y que se señala en vez de describirse. Tres tipos sirven:

- **Una captura de pantalla** (*screenshot*) de tu propia página, para señalar la pieza («este botón»).
- **Un sitio parecido**: «con las tarjetas de productos como las de esta tienda: imagen arriba, nombre, precio y botón». Una referencia dice cómo se ve; **tú** sigues diciendo qué hacer, porque copiar un sitio entero no es el encargo.
- **Un componente del sistema de diseño**: es la mejor referencia porque ya tiene nombre y variantes. «Usa el botón principal del sistema de diseño de la empresa» es más preciso que «un botón bonito». Si no hay sistema propio, los catálogos públicos de [GOV.UK](https://design-system.service.gov.uk/components/) y de [Material Design 3](https://m3.material.io/components) muestran cómo se llama cada pieza y cómo se ve en cada estado. El [capítulo 12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html) explica qué es un sistema de diseño.

Hay una referencia que siempre está a mano: el **nombre real** de la pieza. Las herramientas del navegador te dicen cómo se llama cada elemento de cualquier página, y te dejan ver cómo cambia al poner el puntero encima o al recibir el foco, sin tocar nada.

*Diagrama: **El panel de inspeccionar elementos.** A la izquierda, la página de Alimentos Ejemplo con el botón «Ver productos» marcado. A la derecha, el panel con el árbol de elementos: la fila del botón principal está resaltada y dice qué es, su class y su texto. Debajo, el control para forzar el estado «puntero encima» o «foco». Tres pasos numerados: elegir el elemento, leer su nombre y forzar el estado.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-3))

### Práctica (en el navegador): Mira los estados de un botón sin editar nada

Vas a mirar, en una página pública, cómo cambia un botón entre sus estados y a escribir cómo se lo pedirías a la IA. No escribes ni envías nada en ningún formulario.

1. Abre la página del [botón del sistema de diseño de GOV.UK](https://design-system.service.gov.uk/components/button/) en tu navegador de escritorio.
2. Abre las herramientas del navegador: F12 en Windows y Linux, Cmd + Opción + I en macOS. Pulsa el icono de la flecha en la esquina del panel (o clic derecho sobre un botón verde y «Inspeccionar») y haz clic en un botón de la página.
3. En el panel de estilos, busca el botón de estados del elemento (en Chrome se llama «:hov», de *hover*, puntero encima). Marca primero «puntero encima» y mira cómo cambia el botón; desmárcalo y marca «foco».
4. Anota con palabras qué cambia en cada estado: el color de fondo, un contorno, un subrayado.
5. Escribe el pedido que le harías a la IA para que **un botón tuyo** tenga esos mismos estados, usando la fórmula (componente, estado, lugar, cambio, cuánto y qué no tocar).

**Qué observar:** el estado de puntero encima cambia el color; el estado de foco suma un contorno bien visible, que es lo que usa quien navega con teclado. Ninguno de los dos se ve si no lo fuerzas, y por eso un pedido que dice «el botón» sin decir «en foco» deja ese estado a criterio de la IA. Compáralo con lo que aprendiste en el [capítulo 8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html).

## Un cambio a la vez: por qué los pedidos largos se ejecutan a medias y cómo partirlos

Imagina pedirle a alguien, de un tirón, siete mandados distintos en siete tiendas. Es probable que vuelva con cinco, y que uno esté mal. Con la IA pasa lo mismo, y es peor porque **no avisa** qué dejó sin hacer. En un pedido largo se pierden cambios (nadie nota que falta uno), se mezclan (el color que pediste para un botón se aplica a todos) y se rompen otras cosas que no se nombraron. Por eso la regla es **un cambio por pedido**, en este orden: pedir, mirar, aprobar y recién entonces pedir el siguiente.

*Diagrama: **Un pedido de siete cambios frente a siete pedidos de un cambio.** A la izquierda, un solo pedido con siete cambios produce un resultado típico: dos bien hechos, dos a medias (el botón principal y la letra), dos omitidos (el logo y las opiniones) y uno roto (el campo de correo, que hace desaparecer la casilla). A la derecha, siete pedidos cortos se revisan uno a uno y todos quedan bien. El resultado del pedido largo es un ejemplo: una IA real a veces lo hace todo bien, pero entonces no hay forma de saberlo sin revisar los siete.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-4))

La fórmula ayuda a partir un pedido largo: cada «cambio» del pedido se vuelve una línea de la fórmula. Y si un cambio necesita más de uno (como «moderno»), cada parte es su propio pedido. Esto no quiere decir que debas hacer siete viajes siempre: para cambios pequeños e independientes entre sí, dos o tres juntos suelen funcionar. Lo importante es que cada cambio que pides lo puedas comprobar después.

> **Laboratorio interactivo: Un cambio a la vez**
>
> Compara las dos formas de pedir los mismos siete cambios sobre la página de Alimentos Ejemplo. Con «Un pedido de siete cambios» envías todo junto y miras qué salió, qué quedó a medias, qué se omitió y qué se rompió. Con «Siete pedidos» envías uno por uno y compruebas la maqueta antes del siguiente.
>
> El resultado del pedido largo es un ejemplo típico y preparado de antemano: una IA real a veces lo hace todo bien. Lo que no cambia es que, mientras más cosas pides juntas, más difícil es ver cuál salió mal.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-3

## Usar capturas de pantalla: marcar lo que se ve mal y pedir que se lea la imagen

Una captura vale más que tres párrafos cuando algo «se ve raro». Para tomarla: en Windows, **Windows + Mayúscula + S** (herramienta Recortes, [guía de Microsoft](https://support.microsoft.com/en-us/windows/use-snipping-tool-to-capture-screenshots-00246869-1843-655f-f220-97299b865f6b)); en macOS, **Cmd + Mayúscula + 4** ([guía de Apple](https://support.apple.com/es-lamr/guide/mac-help/mh26782/mac)). Pega la imagen en la conversación con la IA. Tres hábitos hacen que funcione:

- **Marca lo que importa.** Un círculo rojo alrededor de la pieza y una flecha. Una captura de toda la pantalla sin marca deja que la IA elija qué mirar.
- **Dile qué mirar con el vocabulario del curso.** «En la captura, el **botón de icono** (*icon button*) del carrito, arriba a la derecha del encabezado, se ve pegado a su **insignia** (*badge*) "2". Aumenta la separación entre ellos de 4 a 8 px. No toques nada más.»
- **Acompaña la imagen con texto.** La IA puede leer mal una captura pequeña o con letra chica. El texto fija lo que ve; la imagen solo ayuda a ubicarlo.

Una captura también sirve **después**: la del resultado que no te gustó, junto con la de cómo lo esperabas, es un pedido de corrección casi completo. Cuida lo que incluyes: una captura del tablero real de tu empresa lleva cifras reales, y esas no se comparten con una IA externa.

## Revisar el resultado en el celular, en los estados y con el teclado: la lista de comprobación de tres minutos

Cuando la IA devuelve algo, lo primero que se ve es que **se ve bien** en tu pantalla grande. El defecto suele estar en lo que no se ve a primera vista. Cuatro pruebas, de tres minutos en total, cubren la mayoría:

1. **Celular** (1 minuto). Abre las herramientas del navegador y activa la vista de celular (390 px). Busca desplazamiento horizontal, zonas que se desplazan dentro de la página y botones demasiado juntos ([capítulo 10](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html)).
2. **Estados** (1 minuto). Pasa el puntero, llega con Tab y mira cada botón y campo: ¿cambian? ¿existe el estado de error, el de carga, el vacío? ([capítulo 8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html)).
3. **Contraste** (30 segundos). Texto normal, 4,5 a 1; texto grande, 3 a 1. Lo mides con el [verificador de WebAIM](https://webaim.org/resources/contrastchecker/) ([capítulo 13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html)).
4. **Teclado** (30 segundos). Recorre la página con Tab y Enter: se llega a todo y siempre se ve dónde está el foco.

*Diagrama: **La lista de comprobación de tres minutos.** Cuatro tarjetas con sus tiempos: celular, estados, contraste y teclado, cada una con dos o tres cosas que mirar. Debajo, qué hacer si una falla: pedir la corrección con la fórmula del pedido y repetir la lista completa, porque una corrección puede romper otra cosa.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-5))

Cuando una prueba falla, no se rechaza todo: se escribe un pedido de corrección con la misma fórmula («haz que el botón de icono del carrito se alcance con Tab y tenga un contorno de foco visible; no toques su posición») y se **vuelve a pasar la lista completa**. Es el hábito que separa a quien usa bien la IA de quien aprueba lo que se ve bonito. Las ocho [reglas de la casa](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) del capítulo 14, con la frase sobre las pautas de accesibilidad (**WCAG**, *Web Content Accessibility Guidelines*) del capítulo 13, sirven de criterio de aprobación.

> **Laboratorio interactivo: Lista de revisión**
>
> Elige una de las cuatro versiones que entregó la IA y haz las pruebas de la lista (celular, estados, contraste y teclado). Cada prueba muestra su evidencia. Cuando decidas, aprueba o pide correcciones: el laboratorio te dice qué defectos había, cuáles no probaste y cómo escribir el pedido de corrección.
>
> Cada versión esconde cero, uno o dos defectos distintos. Haz las pruebas que quieras (cada una te muestra la evidencia) y decide. El laboratorio te dice después cuáles defectos había y cuáles no probaste.
>
> Se usa en la página: https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-lab-4

## Qué hacen las herramientas de hoy: IA que genera páginas, edita con un clic y propone variantes

En diciembre de 2026 hay varios tipos de herramientas, y el vocabulario de este curso sirve en todas. Los nombres que siguen son ejemplos públicos del mercado, no recomendaciones, y cambian rápido.

- **Generar una página desde una descripción.** Herramientas como [v0](https://v0.dev) (de Vercel) y [Lovable](https://docs.lovable.dev) producen una interfaz a partir de texto. Entre más precisa la descripción (qué secciones, qué componentes, qué estados), menos hay que corregir.
- **Editar con un clic.** Algunas permiten seleccionar una pieza de la página y pedir el cambio sobre ella, lo que resuelve el «dónde» por ti. Aun así, el «cuánto» y el «qué no tocar» siguen siendo tuyos.
- **Proponer variantes.** Piden dos o tres versiones de un mismo pedido para elegir. Es útil para «moderno», pero cada variante es una interpretación: sigues necesitando decidir qué cambios aceptas, uno por uno.
- **Asistentes de uso general, como [Claude](https://www.anthropic.com/claude).** Crean y modifican páginas y componentes dentro de la conversación y aceptan capturas de pantalla. Pedir tableros e interfaces interactivas en Claude es el tema de [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/temario.html), un curso en preparación que usa la nomenclatura de este.

Para pedidos de página y de tablero en general, y sobre cómo conversar con una IA, el curso [«IA generativa»](https://aaramirez.github.io/ia-generativa/) completa lo que aquí se limita a las interfaces. Si algún día quieres ver cómo se escribe de verdad una página, está [«Páginas web»](https://aaramirez.github.io/paginas-web/); este curso nunca entra en el código.

## Cuando la IA se equivoca: deshacer, versionar y pedir de nuevo con más contexto

Se va a equivocar, y no es un fracaso: es el procedimiento normal. Tres reflejos:

- **Deshacer primero.** La mayoría de las herramientas tienen un botón de deshacer o un historial de versiones. Volver a la última versión buena cuesta un clic; arreglar sobre un desastre cuesta mucho más.
- **Guardar la versión buena antes del siguiente pedido.** Una **versión** (*version*) es una copia que puedes recuperar. Antes de pedir algo grande, guarda o nombra la versión actual («2026-12-16, antes de las tarjetas»). Así «romper algo» deja de dar miedo.
- **Pedir de nuevo con más contexto, no con más insistencia.** «Hazlo mejor» no añade información. Lo que sí sirve es decir qué salió mal y qué esperabas:

> «En el último resultado, el botón "Agregar al carrito" de las tarjetas también quedó en mostaza. Yo pedí solo el botón principal "Ver productos" del hero. Vuelve a dejar los botones de las tarjetas como estaban (verde con borde) y conserva lo demás.»

Ese pedido repite la fórmula: componente, lugar, qué cambia y qué no. Si tras dos intentos sigue mal, parte el cambio en otros más pequeños o vuelve a la versión guardada y cambia el enfoque.

*Diagrama: **El flujo cuando la IA se equivoca.** Tres participantes: Andrea, la IA y el historial de versiones. Se lee de arriba abajo, siguiendo las flechas numeradas ①②③. Primero Andrea pide un cambio y la IA devuelve algo equivocado (① y ②); Andrea deshace y el historial vuelve a la última versión buena (③ y ④); guarda esa versión con un nombre (⑤); y pide de nuevo diciendo qué salió mal, qué esperaba y qué no tocar (⑥ y ⑦). A la derecha, las cuatro fases del flujo.* ([ver el diagrama](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html#16-diagrama-6))

### Pruébate

- **¿Cuáles son las seis partes de un pedido preciso?**
  Respuesta: Componente, estado, lugar, cambio, cuánto y qué no tocar. Las cinco primeras dicen qué hacer; la última, qué dejar igual.
- **Andrea pide «que se vea más moderno». ¿Por qué no se resuelve con un solo pedido?**
  Respuesta: Porque «moderno» no es un cambio sino una impresión. Hay que decidir qué la produce (esquinas, sombra, espacio) y pedir cada cosa por separado, con su cifra.
- **¿Por qué un pedido con siete cambios sale peor que siete pedidos de uno?**
  Respuesta: Porque la IA puede omitir cambios sin avisar, aplicar uno a más piezas de las pedidas o romper algo que no se nombró; con siete juntos es difícil saber cuál falló.
- **Al revisar un resultado ves que el botón mostaza tiene texto blanco. ¿Qué prueba de la lista lo detecta y qué medida cumple?**
  Respuesta: La de contraste. El texto blanco sobre mostaza da 2,2 a 1 y el mínimo para texto normal es 4,5 a 1.
- **¿Qué haces cuando la IA devuelve algo peor que antes?**
  Respuesta: Deshaces a la última versión buena y pides de nuevo diciendo qué salió mal, qué esperabas y qué no tocar, en lugar de insistir con «hazlo mejor».

## Proyecto final: el pedido completo de Andrea para la página y el tablero de Alimentos Ejemplo

**Andrea** ya tiene todo para su proyecto: dejar la página de inicio y el tablero de ventas de **Tomás Quintero** como los imagina, sin un solo «eso». Primero pega al inicio de la conversación las ocho **reglas de la casa** que escribió en el [capítulo 14](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html): jerarquía clara, lo importante primero, un solo desplazamiento, espacio suficiente, botones con verbo, un término por concepto, convenciones conocidas y «cambia solo lo pedido», más la frase «Cumple el nivel AA de WCAG 2.2» del [capítulo 13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html). Después hace los pedidos de uno en uno, y tras cada uno pasa la lista de tres minutos.

**La página de inicio** (cinco pedidos, que resuelven sus tres pedidos vagos):

1. «Aumenta el tamaño de la letra del titular del hero de 40 a 48 px. No toques el subtítulo ni los botones.» (Resuelve «pon eso de arriba más grande».)
2. «Cambia el color de fondo del botón principal "Ver productos" del hero al color de acento (mostaza), con letras oscuras. No toques el botón secundario "Conoce nuestras recetas" ni los botones de las tarjetas.» (Resuelve «que el botón resalte más».)
3. «Redondea las esquinas de las tarjetas de productos destacados de 13 a 16 px. No toques los textos, los precios ni los colores.»
4. «Agrega una sombra suave a las tarjetas de productos destacados. No toques los textos, los precios ni los colores.»
5. «Aumenta el relleno vertical de la sección hero, arriba y abajo, de 48 a 64 px. No toques los otros apartados.» (Con el 3 y el 4, resuelve «que se vea más moderno».)

**El tablero de ventas** (tres pedidos más):

6. «En la primera fila del tablero, aumenta el tamaño del valor de las cuatro **tarjetas de indicador** (*KPI cards*: "Ventas del mes US$8,3 millones", "Pedidos 83.300", "Clientes activos 200.000" y "Margen bruto 40 %") de 26 a 32 px. No toques los rótulos ni los colores.»
7. «En la barra lateral, aumenta el tamaño del texto de las secciones de 14 a 16 px. No toques los nombres (Resumen, Ventas, Productos y Clientes) ni los colores.»
8. «En la tabla de los productos más vendidos, aumenta el relleno vertical de las filas de 5 a 8 px, sin agregar desplazamiento propio. No toques las columnas ni los datos.»

Ocho pedidos, ocho comprobaciones, ocho versiones guardadas. Si Andrea quiere agregar «un tablero más claro», eso ya es un patrón: lo nombra como en el [capítulo 15](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html), y desde ahí vuelve a empezar con la fórmula.

Recapitula lo que recorriste con los capítulos del curso:

- [1](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) por qué los nombres; [2](https://aaramirez.github.io/anatomia-de-una-pagina-web/02-estructura-de-la-pagina.html) estructura de la página.
- [3](https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html) a [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html): botones y enlaces, contenido, capas y avisos, navegar y filtrar, formularios y estados.
- [9](https://aaramirez.github.io/anatomia-de-una-pagina-web/09-disposicion-y-espaciado.html) a [12](https://aaramirez.github.io/anatomia-de-una-pagina-web/12-sistemas-de-diseno.html): disposición, página adaptable, tipografía y color, sistemas de diseño.
- [13](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) a [15](https://aaramirez.github.io/anatomia-de-una-pagina-web/15-patrones-de-pagina.html): accesibilidad, buenas prácticas y patrones de página.

La idea clave: **Un buen pedido a la IA dice qué componente, en qué estado, dónde, qué cambia, cuánto y qué se queda igual, se pide de a un cambio y se revisa en el celular, en los estados, en el contraste y con el teclado.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **control de versiones** (*version control*) y por qué los equipos de software guardan cada cambio con un nombre?
   Pista: busca «qué es el control de versiones Git para no programadores».
2. ¿Qué es la **ventana de contexto** (*context window*) de una IA y qué pasa cuando una conversación es muy larga?
   Pista: busca «context window LLM explicación».
3. ¿Qué son las **instrucciones personalizadas** o las instrucciones de proyecto de un asistente de IA y cómo servirían para guardar «las reglas de la casa»?
   Pista: busca «custom instructions asistente IA».
4. ¿Qué es una **guía de estilo de marca** (*brand guidelines*, también llamada sistema de marca) y qué decisiones de diseño suele fijar?
   Pista: busca «brand guidelines ejemplo».
5. ¿Qué diferencia hay entre un **modelo multimodal** y uno que solo entiende texto, y por qué importa al pegar una captura?
   Pista: busca «modelo multimodal imágenes y texto».

### Para saber más

- [Chrome DevTools: referencia de CSS y estados del elemento (inglés)](https://developer.chrome.com/docs/devtools/css/reference) · referencia
- [GOV.UK Design System: botón](https://design-system.service.gov.uk/components/button/) · referencia
- [Nielsen Norman Group: 10 heurísticas de usabilidad (inglés)](https://www.nngroup.com/articles/ten-usability-heuristics/) · lectura
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
