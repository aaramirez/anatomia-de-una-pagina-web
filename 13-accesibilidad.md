---
titulo: "Accesibilidad: que todas las personas puedan usar la página"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
