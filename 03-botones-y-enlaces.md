---
titulo: "Botones y enlaces: cada acción tiene su jerarquía"
curso: "Anatomía de una página web: los nombres para pedirle cambios a la IA"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/anatomia-de-una-pagina-web/03-botones-y-enlaces.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
