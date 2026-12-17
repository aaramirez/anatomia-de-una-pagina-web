---
titulo: "Formularios: campos, etiquetas y validación"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
