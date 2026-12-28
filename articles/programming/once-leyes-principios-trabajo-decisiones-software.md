---
title: 'Once leyes y principios para pensar mejor, estimar con realismo y no romper lo que funciona'
image: 'https://raw.githubusercontent.com/lgzarturo/arthurolg-blog-posts/refs/heads/main/articles/images/once-leyes-principios-trabajo-decisiones-software.webp'
description: 'Guía práctica de 11 leyes y principios para tomar mejores decisiones en el trabajo: Peter, Chesterton, Hanlon, Parkinson, Goodhart, Brooks y más.'
author: 'Arturo López'
date: '2026-12-28'
label: 'Programación'
---

Un lunes por la mañana abres un archivo antiguo lleno de condicionales extraños, una estimación que se duplicó otra vez y una junta urgente donde alguien propone meter tres personas más para alcanzar la fecha de entrega. Tienes dos salidas: improvisar con instinto o detenerte a reconocer el patrón que se repite frente a ti.

Las **leyes y principios para tomar mejores decisiones en el trabajo** no son fórmulas matemáticas infalibles ni frases para decorar diapositivas. Son modelos mentales que condensan errores recurrentes de estimación, diseño, incentivos y comunicación humana. Conocer su origen, sus límites reales y cómo aplicarlos te permite diagnosticar problemas cotidianos antes de pagarlos en retrabajo, fricción o tiempo perdido.

En este recorrido reviso once clásicos —incluida la **Ley de Brooks**, junto con cuatro principios complementarios muy útiles para el día a día. Cada apartado combina su fuente original, por qué importa, cómo aplicarlo con criterio y un ejemplo concreto de software o gestión cotidiana.

## 1. Por qué importa conocer estas leyes y principios

Cuando empecé a liderar proyectos técnicos, creía que cada tropiezo era único: aquel módulo fallaba por mala suerte, aquel lanzamiento se atrasaba por falta de compromiso y aquel cambio rompía producción por descuido. Con el tiempo entendí algo más incómodo: los mismos fallos aparecían en empresas distintas, con lenguajes distintos y con personas muy capaces.

Ponerles nombre cambia la conversación. En lugar de discutir culpas personales, puedes señalar un mecanismo conocido y diseñar una respuesta mejor. Ya exploré esa diferencia en mi texto sobre [liderazgo técnico basado en principios](https://www.arthurolg.com/article/programming_liderazgo-tecnico-principios): las recetas caducan rápido, mientras que los patrones humanos se mantienen vigentes.

Conviene leer estas once leyes con rigor crítico. Varias se citan mal en internet, otras tienen matices científicos recientes y ninguna reemplaza el contexto. Úsalas como preguntas de diagnóstico, no como sentencias absolutas. Si sabes qué trampa buscas, reduces el costo de caer en ella por pura inercia.

## 2. Principio de Peter

El educador Laurence J. Peter y el escritor Raymond Hull publicaron en 1969 [*The Peter Principle: Why Things Always Go Wrong*](https://archive.org/details/peterprinciplewh0000pete), donde enunciaron que en una jerarquía toda persona tiende a ascender hasta su nivel de incompetencia. La idea nació como sátira, pero la evidencia posterior le dio peso real. En 2019, un [estudio en *The Quarterly Journal of Economics*](https://doi.org/10.1093/qje/qjz022) analizó miles de ascensos en ventas B2B (empresas que venden a otras empresas) y confirmó que promover a los mejores vendedores individuales se correlaciona negativamente con su desempeño como gerentes.

Importa porque confunde dos oficios distintos: ejecutar con excelencia y coordinar a otros. En software pasa todo el tiempo cuando la empresa asciende a quien programa mejor para gestionar presupuestos, conflictos y desempeño, perdiendo a un gran desarrollador y ganando un líder frustrado.

Para aplicarlo, exige rutas de carrera paralelas (especialista técnico y gestión) y evalúa las habilidades del puesto destino antes del ascenso. Si lideras un equipo, ofrece pruebas de responsabilidad acotada antes de hacer el cambio definitivo.

## 3. La cerca de Chesterton

Ese mismo reflejo de cambiar cosas sin medir el impacto tiene un antídoto en el ensayo de G. K. Chesterton incluido en [*The Thing* (1929)](https://catholiclibrary.org/library/view?docId=Contemporary-US/Chesterton_The_Thing.html), capítulo *«The Drift from Domesticity»*. Chesterton plantea el caso de alguien que encuentra una cerca en medio del camino y quiere derribarla porque no le ve utilidad.

> «Si no ves para qué sirve, ciertamente no te dejaré quitarla… cuando puedas regresar y decirme que sí entiendes su utilidad, quizá te permita destruirla.»

Importa porque el código legado (sistemas antiguos que siguen en producción) rara vez nació así por capricho. Cuando alguien borra una validación extraña o un reintento manual porque «se ve feo», suele resucitar un error raro ocurrido años atrás durante una caída de red o un cambio regulatorio.

Para aplicarla, antes de refactorizar (reestructurar código sin cambiar su comportamiento), revisa el historial de Git, lee los comentarios de incidencias y pregunta a quienes mantienen el sistema. Si tras investigar descubres que la razón original ya desapareció, retira la cerca con seguridad y deja una nota breve explicándolo.

## 4. La navaja de Hanlon

A veces investigar por qué existe una cerca revela que no hubo ningún plan oculto, sino un simple despiste. La Navaja de Hanlon advierte: no atribuyas a la maldad lo que puede explicarse adecuadamente por la estupidez, entendida en la práctica como error, falta de contexto o cansancio. Según documenta [Quote Investigator](https://quoteinvestigator.com/2016/12/30/not-malice/), la frase se imprimió en *Murphy’s Law Book Two* (1980) gracias a Robert J. Hanlon, aunque tiene antecedentes similares en Goethe (1774) y Robert A. Heinlein (1941).

Importa porque asumir mala fe envenena el clima de trabajo y dispara discusiones defensivas. Cuando un compañero despliega una configuración errónea un viernes o un área entrega requisitos incompletos, interpretar el fallo como sabotaje cierra la puerta a encontrar la falla real del proceso.

Para aplicarla, empieza los análisis posteriores a incidentes asumiendo buena intención y buscando qué guía, prueba automática o permiso faltaba. Eso sí, conserva límites: en seguridad informática o gobernanza, la navaja sirve como hipótesis inicial, no como permiso para ignorar controles de auditoría.

## 5. Ley de Parkinson

Aunque descartes la mala fe, el diseño de las fechas límite sigue saboteando entregas. En su ensayo satírico publicado en *The Economist* el 19 de noviembre de 1955 —recogido en las referencias sobre la [Ley de Parkinson](https://en.wikipedia.org/wiki/Parkinson%27s_law)—, C. Northcote Parkinson observó que el trabajo se expande hasta llenar el tiempo disponible para completarlo.

Importa porque el exceso de holgura rara vez produce calma; suele multiplicar reuniones, perfeccionismo cosmético y cambios de alcance. Si concedes un mes para construir una pantalla de exportación CSV que toma tres días de trabajo neto, aparecerán debates interminables sobre bordes, filtros hipotéticos y abstracciones innecesarias.

Para aplicarla, acota los ciclos con bloques de tiempo fijos (*timeboxing*, asignar una ventana cerrada a una tarea concreta), como detallé en mi guía sobre [productividad con Kanban y sprints ágiles](https://www.arthurolg.com/article/programming_mejora-productividad-desarrollo-con-kanban-sprints-agiles). Define un resultado mínimo verificable antes de abrir el editor y corta la reunión a la mitad cuando la agenda no exija una hora completa. Ojo con confundir rigor con presión absurda: el objetivo es enfocar la atención, no fabricar jornadas imposibles.

## 6. El efecto Dunning-Kruger

Cuando el tiempo aprieta, el exceso de confianza pesa tanto como la falta de técnica. En 1999, Justin Kruger y David Dunning publicaron [cuatro estudios en el *Journal of Personality and Social Psychology*](https://pubmed.ncbi.nlm.nih.gov/10626367/) donde el cuartil inferior en pruebas de lógica, gramática y humor quedó cerca del percentil 12, pero se autoevaluó en el percentil 62. Los autores propusieron una «doble carga»: carecer de habilidad también limita la metacognición (capacidad de evaluar cuánto sabes realmente).

Aquí vale una aclaración honesta. El famoso dibujo del «monte de la estupidez» no sale en el artículo original; es una simplificación posterior. Además, en 2020, [Gignac y Zajenkowski demostraron en *Intelligence*](https://linkinghub.elsevier.com/retrieve/pii/S0160289620300271) con 929 participantes que gran parte del patrón estadístico clásico surge de ruido de medición y regresión a la media (tendencia estadística de los puntajes extremos a acercarse al promedio).

Aun con ese matiz, el principio sirve como recordatorio de humildad. Para aplicarlo, contrasta tus supuestos con revisiones de código, métricas reales y pares con experiencia distinta; así evitas tanto la soberbia temprana como el desgaste que describí al hablar de [cómo vencer el síndrome del impostor](https://www.arthurolg.com/article/codigo-serenidad-mindfulness-programadores).

## 7. Ley de Hick

Una vez que aceptas tus propios puntos ciegos, conviene cuidar la carga mental de quien usa tu producto. La Ley de Hick-Hyman nació de los experimentos de W. E. Hick (1952) y [Ray Hyman (1953)](https://pubmed.ncbi.nlm.nih.gov/13052851/), y muestra que el tiempo de reacción de elección crece de forma logarítmica con el número de alternativas o la entropía informacional (cantidad de incertidumbre medida en bits): $\text{RT} = a + b \log_2(n + 1)$.

Importa porque cada botón, configuración o parámetro adicional cobra un pequeño peaje cognitivo. En un panel administrativo saturado de treinta acciones al mismo nivel visual, la persona duda, se equivoca o abandona el flujo. Lo mismo ocurre cuando diseñas una función con doce banderas booleanas opcionales.

Sin embargo, la revisión de [Proctor y Schneider (2018)](https://pubmed.ncbi.nlm.nih.gov/28434379/) recuerda sus límites: con práctica repetida o alta compatibilidad estímulo-respuesta (cuando la acción física encaja de forma intuitiva con la señal), ese retraso se aplana casi a cero. Para aplicarla bien, reduce opciones en flujos esporádicos o de bienvenida, agrupa acciones por prioridad y conserva atajos completos para quienes usan la herramienta todos los días.

## 8. Ley de Goodhart

Reducir opciones ayuda a decidir, pero elegir el indicador equivocado distorsiona cualquier estrategia. En 1975, el economista Charles Goodhart escribió —según documentan las fuentes históricas sobre la [Ley de Goodhart](https://en.wikipedia.org/wiki/Goodhart%27s_law)— que toda regularidad estadística tiende a colapsar cuando se ejerce presión sobre ella para fines de control. Curiosamente, la frase más famosa («cuando una medida se convierte en un objetivo, deja de ser una buena medida») no es suya, sino de la antropóloga Marilyn Strathern en su [artículo sobre auditorías universitarias (1997)](https://www.cambridge.org/core/journals/european-review/article/abs/improving-ratings-audit-in-the-british-university-system/FC2EE640C0C44E3DB87C29FB666E9AAB).

Importa porque las personas optimizan lo que las evalúa. Si mides a un equipo por líneas de código escritas, obtendrás funciones infladas; si premias cerrar tickets rápidos, verás parches frágiles y problemas divididos artificialmente. Ya abordé un caso actual en mi artículo sobre [por qué la IA debe mejorar el trabajo y no solo multiplicarlo](https://www.arthurolg.com/article/technology_mas-alla-teclear-codigo-ia-ingenieria-productividad-condiciones): producir más código no equivale a entregar más valor.

Para aplicarla, acompaña siempre cada métrica con una métrica de contrapeso. Si vigilas la velocidad de entrega, vigila también la tasa de incidentes en producción y el tiempo real de uso de la función.

## 9. Ley de Hofstadter

Incluso con métricas sanas, las estimaciones de calendario suelen derrumbarse. En [*Gödel, Escher, Bach: An Eternal Golden Braid* (1979)](https://archive.org/details/godelescherbach00doug), página 152, Douglas Hofstadter acuñó una ley autorreferencial célebre: «Siempre toma más tiempo del que esperas, incluso cuando tienes en cuenta la Ley de Hofstadter».

Importa porque el cerebro tiende a planear el camino feliz y olvida la fricción invisible: entornos locales que fallan, permisos corporativos pendientes, migraciones de base de datos lentas o pruebas inestables. Cuando prometes integrar una pasarela de pagos en tres días y añades un día de colchón «por si acaso», la revisión de seguridad y los casos de error con reembolsos parciales consumen la semana entera.

Para aplicarla, descompón el trabajo en piezas pequeñas, mide cuánto tardaron tareas comparables en el pasado en lugar de adivinar desde cero y comunica rangos con incertidumbre explícita («entre cinco y ocho días hábiles según la aprobación de accesos»). Estimar con datos históricos no elimina las sorpresas, pero reduce drásticamente el engaño optimista.

## 10. El principio de Pareto

Cuando las estimaciones muestran que no alcanza el tiempo para todo, toca priorizar con frialdad. Vilfredo Pareto publicó [*Cours d’économie politique* (1896–1897)](https://archive.org/details/fp-0148-2), donde modeló mediante una ley de potencia (una distribución muy desigual donde pocos elementos concentran la mayoría del peso) el reparto del ingreso y la tierra. Pareto nunca escribió una regla universal del «80/20». Fue el consultor Joseph M. Juran quien la popularizó en gestión de calidad (1951) y luego publicó un *mea culpa* en *Quality Progress* (mayo de 1975) aclarando que la proporción exacta cambia en cada caso: puede ser 70/30, 90/10 o 95/5.

Importa porque no todo esfuerzo genera el mismo retorno. En mantenimiento de software, una fracción pequeña de módulos suele concentrar la mayoría de los fallos en producción; en producto, pocas funciones sostienen casi toda la retención de clientes.

Para aplicarlo, revisa datos reales antes de actuar: consulta tus registros de errores, el perfilado de rendimiento o las consultas más lentas en base de datos. Ataca primero ese núcleo pequeño de alto impacto y pospone las mejoras marginales hasta haber resuelto el cuello de botella real.

## 11. La navaja de Occam

Priorizar lo esencial lleva directo a simplificar la explicación y el diseño. La [*Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/simplicity/) aclara que la famosa cita latina «las entidades no deben multiplicarse más allá de lo necesario» no aparece literalmente en los textos conservados de Guillermo de Ockham, aunque refleja su principio de parsimonia: es inútil hacer con más lo que puede lograrse con menos.

Importa porque la complejidad seduce. Ante un problema de rendimiento intermitente, resulta tentador imaginar una condición de carrera exótica en el núcleo del sistema operativo antes de revisar si falta un índice en la tabla o si se agotó el grupo de conexiones. En arquitectura, la misma tentación empuja a desplegar microservicios cuando un monolito modular resolvería el negocio con la mitad del costo operativo, algo que también conecté con el diseño por sustracción en mi ensayo sobre [si Miguel Ángel fuera arquitecto de software](https://www.arthurolg.com/article/programming_miguel-angel-arquitectura-software-patrones-sustraccion).

Para aplicarla, ordena las hipótesis de la más simple y verificable a la más compleja. Empieza revisando registros, entradas reales y configuraciones recientes antes de reescribir infraestructura o introducir nuevas capas de abstracción.

## 12. Ley de Brooks

La simplificación también aplica a cómo organizas a las personas cuando el calendario arde. En [*The Mythical Man-Month* (1975)](https://archive.org/details/mythicalmanmonth00broo), capítulo 2, a partir de su experiencia dirigiendo el desarrollo del sistema operativo OS/360 en IBM, Frederick P. Brooks Jr. formuló una verdad incómoda: añadir personal a un proyecto de software retrasado hace que se retrase aún más.

La razón es matemática y humana. Quienes recién llegan requieren tiempo de incorporación que se le resta al equipo experto, y los canales de comunicación entre *n* personas crecen como $n(n-1)/2$. Pasar de 4 a 8 integrantes no duplica los enlaces de coordinación: los dispara de 6 a 28. Por eso, en una recta final con entregas vencidas, sumar programadores externos suele multiplicar reuniones y errores de integración.

Para aplicarla, evita rescatar fechas tardías con incorporaciones masivas. En su lugar, recorta alcance no crítico, automatiza verificaciones repetitivas o negocia una entrega por fases. Si de verdad necesitas crecer el equipo, hazlo para las siguientes iteraciones y aísla primero un módulo claro para no frenar el núcleo en curso.

## 13. Leyes y principios complementarios para el día a día

### Cuatro principios que completan el mapa

Leídas juntas, las leyes de Parkinson y Brooks muestran un hilo común: el problema rara vez es la pereza individual, sino el costo oculto de la coordinación y los incentivos. Cuatro principios complementarios cierran ese mapa:

- **Ley de Conway (1968):** en [*«How Do Committees Invent?»*](https://www.melconway.com/Home/Committees_Paper.html), Melvin Conway mostró que las organizaciones diseñan sistemas que copian su estructura de comunicación.
- **Ley de Gall (1975–1977):** en [*Systemantics*](https://archive.org/details/systemanticshows00gall), John Gall advirtió que todo sistema complejo funcional evolucionó desde un sistema simple que funcionaba.
- **Revelación de Sturgeon (1958):** en [*Venture Science Fiction*](https://archive.org/details/Venture_v02n02_1958-03_Gorgon776), Theodore Sturgeon escribió que el noventa por ciento de todo es basura (reservó «Ley de Sturgeon» para «nada es siempre absolutamente así»).
- **Efecto Cobra (2001):** popularizado por Horst Siebert como ejemplo de [incentivo perverso](https://en.wikipedia.org/wiki/Perverse_incentive). La fábula de Delhi carece de respaldo sólido; en Hanói (1902) sí se documentó que pagar solo por colas de rata llevó a soltar ratas vivas.

### Tabla rápida de consulta

| Ley o principio | Qué error ayuda a evitar | Pregunta práctica antes de actuar |
| :--- | :--- | :--- |
| Principio de Peter | Promover por talento técnico a un rol distinto | ¿Estoy evaluando habilidades del puesto nuevo o solo del actual? |
| Cerca de Chesterton | Borrar reglas o código legado sin contexto | ¿Puedo explicar con certeza por qué se creó esto? |
| Navaja de Hanlon | Asumir mala fe ante errores cotidianos | ¿Qué falla de contexto, proceso o herramienta explica esto? |
| Ley de Parkinson | Inflar tareas cuando sobra margen de tiempo | ¿Qué entrega mínima verificable cabe en un bloque cerrado? |
| Efecto Dunning-Kruger | Confiar a ciegas en la propia estimación inicial | ¿Qué dato externo o revisión independiente puede refutarme? |
| Ley de Hick | Saturar pantallas o configuraciones con opciones | ¿Cuáles opciones necesita de verdad quien entra por primera vez? |
| Ley de Goodhart | Optimizar un indicador a costa del resultado real | ¿Cómo podría alguien cumplir esta meta empeorando el producto? |
| Ley de Hofstadter | Prometer fechas asumiendo el escenario ideal | ¿Qué dice el historial de tareas parecidas más sus bloqueos? |
| Principio de Pareto | Repartir esfuerzo parejo en causas menores | ¿Qué fracción pequeña concentra el mayor impacto o daño? |
| Navaja de Occam | Depurar o diseñar con complejidad prematura | ¿Ya descarté la explicación o arquitectura más simple? |
| Ley de Brooks | Sumar gente tarde para salvar una fecha vencida | ¿Qué alcance recorto para no disparar la coordinación? |

## Conclusión

Si vuelves al dilema del lunes por la mañana —el archivo antiguo, la estimación vencida y la propuesta de sumar tres personas más—, el cambio no está en trabajar más horas ni en memorizar citas bonitas. Está en frenar cinco minutos y reconocer qué mecanismo actúa antes de mover una sola pieza.

Ninguna de estas once leyes reemplaza tu criterio ni tu empatía. Su verdadero valor aparece cuando las usas como lupa: para proteger una validación que sí hacía falta, cuestionar una métrica que nadie pensó dos veces o aceptar que el sistema complejo de mañana solo nace si hoy haces funcionar uno sencillo.

La próxima vez que una decisión se sienta urgente, elige una sola pregunta de la tabla anterior y respóndela con evidencia antes de actuar.

Si quieres comentar o compartir tu experiencia, escríbeme en [X (@algforge)](https://x.com/algforge) o abre un issue en el [repositorio](https://github.com/lgzarturo/arthurolg-blog-posts/issues). Una estrella en [GitHub](https://github.com/lgzarturo) también ayuda.

## Referencias

- [The Peter Principle: Why Things Always Go Wrong, Laurence J. Peter y Raymond Hull (Internet Archive)](https://archive.org/details/peterprinciplewh0000pete)
- [Promotions and the Peter Principle, Benson, Li y Shue (The Quarterly Journal of Economics, 2019)](https://doi.org/10.1093/qje/qjz022)
- [The Thing — «The Drift from Domesticity», G. K. Chesterton (Catholic Library, 1929)](https://catholiclibrary.org/library/view?docId=Contemporary-US/Chesterton_The_Thing.html)
- [Never Attribute to Malice That Which Is Adequately Explained by Stupidity, Quote Investigator](https://quoteinvestigator.com/2016/12/30/not-malice/)
- [Parkinson’s law, Wikipedia (referencia al ensayo de C. Northcote Parkinson en *The Economist*, 1955)](https://en.wikipedia.org/wiki/Parkinson%27s_law)
- [Unskilled and unaware of it, Justin Kruger y David Dunning (JPSP / PubMed, 1999)](https://pubmed.ncbi.nlm.nih.gov/10626367/)
- [The Dunning–Kruger effect is (mostly) a statistical artefact, Gignac y Zajenkowski (Intelligence, 2020)](https://linkinghub.elsevier.com/retrieve/pii/S0160289620300271)
- [Stimulus information as a determinant of reaction time, Ray Hyman (JEP / PubMed, 1953)](https://pubmed.ncbi.nlm.nih.gov/13052851/)
- [Hick’s law for choice reaction time: A review, Proctor y Schneider (QJEP / PubMed, 2018)](https://pubmed.ncbi.nlm.nih.gov/28434379/)
- [Goodhart’s law, Wikipedia (referencia al documento de Charles Goodhart, 1975)](https://en.wikipedia.org/wiki/Goodhart%27s_law)
- [«Improving ratings»: audit in the British University system, Marilyn Strathern (European Review, 1997)](https://www.cambridge.org/core/journals/european-review/article/abs/improving-ratings-audit-in-the-british-university-system/FC2EE640C0C44E3DB87C29FB666E9AAB)
- [Gödel, Escher, Bach: An Eternal Golden Braid, Douglas R. Hofstadter (Internet Archive, 1979)](https://archive.org/details/godelescherbach00doug)
- [Cours d’économie politique (vol. 2), Vilfredo Pareto (Internet Archive, 1897)](https://archive.org/details/fp-0148-2)
- [Simplicity, Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/simplicity/)
- [The Mythical Man-Month: Essays on Software Engineering, Frederick P. Brooks Jr. (Internet Archive, 1975)](https://archive.org/details/mythicalmanmonth00broo)
- [How Do Committees Invent?, Melvin E. Conway (Datamation, 1968)](https://www.melconway.com/Home/Committees_Paper.html)
- [Systemantics: How Systems Work and Especially How They Fail, John Gall (Internet Archive, 1977)](https://archive.org/details/systemanticshows00gall)
- [Venture Science Fiction (vol. 2, n.º 2, columna «On Hand» de Theodore Sturgeon, marzo de 1958)](https://archive.org/details/Venture_v02n02_1958-03_Gorgon776)
- [Perverse incentive, Wikipedia (referencia a Horst Siebert, 2001, y Michael G. Vann, 2003)](https://en.wikipedia.org/wiki/Perverse_incentive)
