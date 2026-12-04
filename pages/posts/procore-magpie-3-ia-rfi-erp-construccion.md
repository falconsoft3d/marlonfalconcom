---
title: "Procore Magpie 3.0: qué aporta la IA a las consultas de obra"
date: 2026/12/03
description: "Procore actualiza su motor de IA para consultar varios registros de obra. Un ejemplo práctico para conectar consultas técnicas, planificación y compras sin perder el control."
tag: ia, construccion, erp, bim, odoo
author: Marlon Falcon Hernandez
---

# Procore Magpie 3.0: qué aporta la IA a las consultas de obra

![Responsable de obra revisando un plano frente a una estructura en construcción](/images/blog/ia-dic-2026/procore-magpie-portada.webp)

Cuando una consulta técnica retrasa un frente de obra, normalmente no basta con encontrar el documento donde se abrió. Hay que saber quién debe contestar, qué actividad depende de la respuesta y si ya hay una compra comprometida. Ese cruce de información es donde una IA bien integrada puede empezar a ahorrar tiempo.

El 19 de noviembre de 2026, Procore pasó a **Magpie 3.0**, su motor de razonamiento para Procore AI y Datagrid. Según su [documentación oficial](https://v2.support.procore.com/en-gb/faq-what-is-magpie-in-procore-ai), el motor puede consultar varios registros en una misma tarea y combinar lo que encuentra. Entre los ejemplos del fabricante están revisar varias solicitudes de información técnica (RFI) y contrastar planos con el mismo título para evitar usar una revisión obsoleta. La actualización no se aplica por defecto a todos los agentes personalizados existentes: Procore indica que estos deben migrarse manualmente.

## Una prueba que haría en una obra real

En lugar de pedirle a un agente que «analice toda la obra», empezaría con una pregunta de la reunión semanal: **¿qué consultas pendientes bloquean trabajos previstos para los próximos siete días?**

Para contestarla bien, cada consulta debe vincularse con una actividad del cronograma o, como mínimo, con un frente de obra. El resultado debería incluir la fecha en que se necesita la respuesta, el responsable y el enlace al registro original. Si falta el vínculo con el cronograma, prefiero que el sistema diga «no puedo determinar el impacto» antes de que asigne una prioridad de memoria.

![Cuatro pasos: identificar la RFI, vincularla al cronograma, cruzarla con la orden de compra y decidir con evidencia](/images/blog/ia-dic-2026/procore-magpie-diagrama.svg)

*Ejemplo de flujo entre la oficina técnica, la planificación y compras.*

## Qué haría desde el ERP

El siguiente paso sería cruzar esa lista con las órdenes de compra ya emitidas. Imaginemos que todavía no está aprobada la revisión del plano que define una partida de carpintería, pero el proveedor ya tiene una fecha de entrega. Una alerta con el número de la orden, la consulta pendiente y la fecha prevista permite decidir si conviene confirmar, retrasar o renegociar la entrega. **Ese cruce es una propuesta de implementación**, no una integración con Odoo anunciada por Procore.

Para un primer piloto usaría acceso de solo lectura y dos semanas de reuniones reales. Mediría el tiempo que toma preparar la lista, cuántos bloqueos válidos detecta y cuántos cita sin respaldo. Dejaría en manos del responsable cualquier cambio de plazo, presupuesto u orden de compra.

Mi criterio: si en la reunión podemos abrir la evidencia y decidir más rápido, el piloto aporta valor. Si primero tenemos que comprobar de nuevo cada dato, todavía queda trabajo por hacer en la calidad y en los vínculos de los registros.
