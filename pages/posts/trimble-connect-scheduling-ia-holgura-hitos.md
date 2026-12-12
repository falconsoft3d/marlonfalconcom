---
title: "Trimble Connect Scheduling: cuándo un retraso cambia el hito de obra"
date: 2026/12/07
description: "Trimble conecta el cronograma con datos de obra para sugerir ajustes. Un ejemplo muestra cómo distinguir un retraso local de un hito amenazado."
tag: ia, construccion, planificacion, trimble, bim
author: Marlon Falcon Hernandez
---

# Trimble Connect Scheduling: cuándo un retraso cambia el hito de obra

![Cronograma de obra con una holgura y un hito resaltados](/images/blog/ia-dic-2026/trimble-dic07-portada.svg)

El viernes avisan que la subcontrata de impermeabilización no podrá entrar el lunes. ¿Hay que mover la entrega de la cubierta? Antes de llamar al cliente, el planificador necesita dos cosas: saber cuánto margen queda en esa actividad y comprobar si la alternativa cabe en el plan de las cuadrillas.

El [9 de noviembre de 2026, Trimble presentó Connect Scheduling](https://news.trimble.com/2026-11-09-Trimble-Launches-New-AI-Accelerated-Scheduling-Solution-to-Help-Contractors-Protect-Project-Milestones). Según el fabricante, vincula el cronograma maestro con datos de obra, como la planificación de las próximas semanas, partes diarios y previsiones meteorológicas. El sistema evalúa riesgos y propone ajustes en la secuencia para que el equipo los revise y apruebe. El comunicado indica disponibilidad en Norteamérica; no da una fecha de lanzamiento en España o Latinoamérica.

## Dos días de retraso no siempre son dos días en la entrega

Pensemos en una obra ficticia. La impermeabilización puede empezar hasta el martes sin mover el hito de entrega, según el cronograma vigente. Si la cuadrilla pasa del lunes al miércoles, consume el día de margen disponible y, si nada más cambia, el hito se desplaza un día laborable. No es lo mismo un retraso en el arranque que un retraso de la misma duración en la entrega.

Una sugerencia podría ser adelantar la preparación de una zona independiente mientras llega la cuadrilla. Suena bien en un Gantt, pero solo vale si esa zona está liberada, hay acceso y las dos actividades no compiten por el mismo personal o equipo. Si hay una prueba de estanqueidad pendiente, tampoco conviene tratarla como un trámite que se puede solapar sin validación técnica. La propuesta merece revisión precisamente porque la secuencia puede parecer viable en el papel y no serlo en obra.

![Lunes previsto, martes último inicio sin mover el hito y miércoles inicio real; el hito se desplaza un día laborable](/images/blog/ia-dic-2026/trimble-dic07-diagrama.svg)

*En este ejemplo ficticio, el martes absorbe el primer día de retraso. Mover el arranque al miércoles retrasa el hito un día laborable.*

## Qué le pediría al piloto

Usaría una copia del cronograma aprobado y reproduciría tres incidencias: una que consume holgura sin mover el hito, otra que sí lo mueve y una tercera que propone una recuperación inviable por falta de cuadrilla. Para aceptar una alerta, pediría que señalara la actividad afectada, el dato que la disparó, cuándo se actualizó y qué dependencia explica el efecto sobre la fecha. Compararía la respuesta con el cálculo del planificador, no solo con su impresión durante la reunión.

La línea base aprobada debe quedar intacta: las hipótesis se prueban en el escenario de trabajo. Si una propuesta obliga a mover una entrega de proveedor o contratar más recursos, llevaría ese coste al ERP para decidir si merece la pena, sin dar por hecha ninguna integración. El resultado que buscaría no es una lista más larga de alertas, sino detectar a tiempo el retraso que sí exige tomar una decisión.
