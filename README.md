# SNHU Travel · Portafolio de CS 250ES

Francis Joseph Anton Giler · Southern New Hampshire University

En SNHU Travel desarrollé un prototipo en Java que permite recorrer cinco escapadas de bienestar. En la simulación pasé por los roles de propietario del producto, desarrollador, evaluador y Scrum Master. En mi [revisión y retrospectiva del sprint](./CS250_Retrospectiva_Francis_Giler.docx) explico cómo cambió mi forma de ver una misma función al tener que priorizarla, programarla y probarla.

## ¿Cómo interpreto las necesidades del usuario y las convierto en un programa? ¿Cómo me ayudan las historias de usuario?

Al escribir la historia del filtro de presupuesto, me pareció que «precio máximo» se entendía por sí solo. La duda apareció al preparar la prueba. Si tengo 800 € para viajar, ¿me sirve que la aplicación me enseñe una escapada de 790 € que cobra otros 25 € obligatorios? Yo la descartaría. Por eso hoy escribiría la historia así: «Como viajero con un presupuesto fijo, quiero ver escapadas cuyo precio total por persona pueda pagar para elegir sin sorpresas al reservar». Identificar quién usará la función y para qué la necesita me ayuda a escribir criterios que se puedan comprobar (Agile Delivery Community, 2016).

En el caso de prueba CP-02 propuse que, con un límite de 800 €, apareciera una escapada de 800,00 € y se excluyera otra de 800,01 €. Antes de programar el filtro, confirmaría con la propietaria del producto qué cargos entran en el total. Aprendí que puedo diseñar una prueba muy precisa y aun así estar probando una suposición mía.

## ¿Cómo abordo el desarrollo y qué prácticas ágiles quiero mantener?

Prefiero empezar por algo pequeño que pueda poner en manos de otra persona. Al ordenar las siete historias del proyecto, puse las recomendaciones personalizadas en primer lugar y la lista de destinos en quinto. Al preparar la demostración entendí la dependencia: incluso la mejor recomendación pierde valor si el viajero no puede recorrer las opciones. Desarrollé la navegación y, cuando el proyecto pasó a centrarse en bienestar, pude conservarla y adaptar las cinco fichas. Las recomendaciones por perfil quedaron pendientes de integración.

En futuros proyectos quiero mantener la revisión del sprint para probar lo entregado con quienes lo usarán y la retrospectiva para decidir qué cambiar en nuestra forma de trabajar (Schwaber & Sutherland, 2020). En mi próximo refinamiento pediré un caso límite antes de empezar cada historia. Al cerrar el sprint contaré cuántas pruebas tuve que rehacer por una regla que podía haber aclarado antes. Así sabré si esa conversación nos ahorró trabajo.

## ¿Qué significa para mí ser un buen miembro del equipo de desarrollo?

Para mí significa hacer que otra persona pueda tomar una buena decisión con la información que le doy. En el correo de la simulación le pregunté a Christy, la propietaria del producto, si una caminata sin móvil y un hotel con spa encajaban por igual en la idea de bienestar. A Brian, el evaluador, le pedí el texto y el resultado que esperaba al avanzar una ficha y volver atrás. Cada uno necesitaba una pregunta distinta para ayudarnos con el mismo cambio.

Como desarrollador, agrupé el nombre, la imagen y la actividad de cada destino para que avanzaran juntos. Como evaluador, mi forma de comprobarlo era volver desde la primera ficha, el Montseny, hasta Menorca y verificar que aparecieran la cala y el contador «5 de 5». Si asumiera el rol de Scrum Master, llevaría esa prueba a la revisión y daría espacio al equipo para explicar qué sigue pendiente. Esa es la responsabilidad que quiero mantener en cualquier rol: decir con claridad qué he comprobado, reconocer dónde tengo dudas y pedir ayuda a tiempo.

## Referencias

Agile Delivery Community. (2016, 23 de mayo). *Writing user stories*. GOV.UK. <https://www.gov.uk/service-manual/agile-delivery/writing-user-stories>

Schwaber, K., & Sutherland, J. (2020). *La Guía Scrum*. Scrum Guides. <https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Spanish-European.pdf>
