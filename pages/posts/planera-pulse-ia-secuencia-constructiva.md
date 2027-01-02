---
title: "Planera Pulse: cómo detectar una secuencia de obra que no se puede ejecutar"
date: "2026/12/24"
description: "Planera presenta agentes de IA apoyados en la programación CPM. Un ejemplo muestra cómo detectar trabajos ordenados correctamente en el calendario, pero incompatibles con la ejecución física."
tag: ia,construccion,planera,planificacion,erp
author: Marlon Falcon Hernandez
---

# Planera Pulse: cómo detectar una secuencia de obra que no se puede ejecutar

![Portada: dos secuencias de planificación comparadas sobre la sección de un edificio](/images/blog/ia-dic-2026/planera-dic24-portada.svg)

Un cronograma sin actividades desconectadas puede seguir siendo imposible de ejecutar. Si se programa el cierre de un falso techo antes de terminar las instalaciones que deben quedar ocultas, las fechas pueden cuadrar en el calendario y, sin embargo, obligar a desmontar lo que ya se ha construido.

## Qué ha presentado Planera

El [15 de diciembre de 2026, Planera anunció Pulse y nuevos agentes de planificación](https://planera.work/post/planera-pulse-ai-construction-scheduling-agents). Según el fabricante, Pulse combina modelos de IA con su motor de programación por camino crítico (CPM), que realiza los cálculos de fechas, holguras y dependencias.

Entre las funciones anunciadas como disponibles para sus clientes destaca Constructability Agent. Revisa si el orden de las actividades resulta coherente con la ejecución de la obra, permite incorporar procedimientos propios y relaciona las observaciones con las tareas que las originan. El comunicado también describe un conector MCP de solo lectura para consultar los cronogramas desde asistentes como ChatGPT. No significa que esos asistentes puedan modificar el programa automáticamente.

## Ejemplo: cinco jornadas, dos secuencias distintas

Supongamos una zona de oficinas con tres actividades, una única cuadrilla por especialidad y relaciones de fin a inicio, sin solapes ni tiempos adicionales. Las duraciones son ficticias.

| Actividad | Programa inicial | Secuencia propuesta |
| --- | --- | --- |
| Cierre del falso techo (2 jornadas) | Días 1–2 | Días 4–5 |
| Instalaciones sobre el techo (2 jornadas) | Días 3–4 | Días 1–2 |
| Inspección de instalaciones (1 jornada) | Día 5 | Día 3 |

En ambos casos se han encadenado cinco jornadas de trabajo. La primera alternativa podría ser válida desde el punto de vista de las relaciones temporales introducidas, pero no respeta el procedimiento de la obra: cerrar el techo impediría realizar y revisar las instalaciones sin volver a abrirlo.

![Diagrama: falso techo cerrado antes de instalaciones frente a instalaciones, inspección y cierre en ese orden; ambos ejemplos suman cinco jornadas](/images/blog/ia-dic-2026/planera-dic24-diagrama.svg)

La segunda propuesta mantiene las duraciones del ejemplo, aunque antes de aceptarla habría que comprobar la disponibilidad real de las cuadrillas, los materiales y la persona encargada de inspeccionar. La IA debería mostrar la dependencia que cuestiona y su justificación, no dar por aprobada una inspección pendiente.

## Cómo llevar esta comprobación al ERP

En un ERP de construcción como Odoo con BIM 2.0, vincularía las actividades del cronograma con las partidas del presupuesto, sus ubicaciones y las restricciones del proyecto. Si cambia el orden de ejecución, revisaría los compromisos de recursos y las fechas de entrega de materiales asociadas a esas partidas.

Una corrección del cronograma no modifica por sí sola el importe del presupuesto ni autoriza compras adicionales. Si implica un cambio económico, debe quedar identificado y revisado. Esta es una propuesta de diseño de procesos; no presupone una integración existente entre Planera y Odoo.

## Una prueba antes de implantarlo

Prepararía una copia de un cronograma con diez dependencias: algunas correctas, otras físicamente incompatibles y otras que solo se pueden decidir consultando las especificaciones. Un responsable de obra establecería previamente cuáles requieren corrección. Compararía después las alertas de la IA con ese criterio, incluyendo los errores que no detecte.

El resultado útil es una lista de actividades concretas para revisar, con su motivo y evidencia, antes de aprobar la nueva versión del programa. La calidad del cronograma depende tanto del cálculo de sus fechas como de que el trabajo se pueda ejecutar en el orden previsto.
