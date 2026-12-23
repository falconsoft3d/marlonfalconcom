---
title: "Touchplan: del dictado en obra a una tarea lista para validar"
date: "2026/12/23"
description: "Touchplan presenta un asistente de voz para la planificación de obra. Un ejemplo muestra cómo revisar fechas, restricciones y responsables antes de confirmar una tarea."
tag: ia,construccion,touchplan,planificacion,erp
author: Marlon Falcon Hernandez
---

# Touchplan: del dictado en obra a una tarea lista para validar

![Portada: una nota de voz de obra se transforma en una ficha de planificación pendiente de revisión](/images/blog/ia-dic-2026/touchplan-dic23-portada.svg)

Un jefe de obra recorre una planta, detecta un trabajo pendiente y toma nota. Al final del día, alguien tendrá que trasladar esa información al plan semanal. En ese intervalo pueden perderse detalles tan importantes como la zona, la cuadrilla responsable o las restricciones que impiden empezar el trabajo.

## Qué ha anunciado Touchplan

El [15 de diciembre de 2026, Touchplan anunció Plan Assistant](https://touchplan.io/media/touchplan-launches-ai-powered-plan-assistant-for-voice-enabled-ticket-creation/), una función de IA que convierte una descripción oral del trabajo en una ficha de planificación. Según el fabricante, propone campos como la descripción, la fecha de inicio, la duración y el responsable. La persona puede revisarlos, corregirlos y guardar la ficha en el plan compartido.

La función se anunció como disponible tanto en ordenador como en móvil. Su interés está en reducir la entrada manual de datos dentro de la planificación colaborativa de producción, no en sustituir las decisiones del equipo de obra.

## Ejemplo: una tarea que todavía no está liberada

Imaginemos un edificio en el que el encargado dicta el lunes:

> El jueves colocamos 24 metros de bandeja eléctrica en la planta 2, zona B. Necesitamos dos jornadas, pero antes tiene que terminar la inspección de soportes.

Supongamos que en este proyecto el jueves corresponde al día 7 de enero de 2027. El borrador podría incluir:

- **Trabajo:** instalación de bandeja eléctrica, 24 m.
- **Ubicación:** planta 2, zona B.
- **Inicio previsto:** jueves 7 de enero.
- **Duración prevista:** dos jornadas.
- **Responsable:** pendiente de confirmar.
- **Restricción:** inspección de soportes pendiente.

Estos datos son ficticios. La mención de una fecha en una nota de voz no demuestra que la inspección esté aprobada ni que haya una cuadrilla asignada. Si la IA asigna por defecto a un electricista que no participa en esa zona, habrá generado una ficha aparentemente completa pero incorrecta.

![Diagrama: dictado, ficha propuesta, comprobación de restricciones y confirmación; si falta la inspección, queda pendiente](/images/blog/ia-dic-2026/touchplan-dic23-diagrama.svg)

## Cómo trasladaría esta idea a un ERP de construcción

Para un sistema como Odoo con BIM 2.0, diseñaría el flujo de captura de forma que la descripción original quede vinculada a la tarea propuesta. Antes de confirmar el trabajo, contrastaría la partida presupuestaria, la unidad de medida, la ubicación, la disponibilidad de materiales y la persona responsable.

La cantidad de 24 metros corresponde al trabajo previsto. No debería convertirse automáticamente en una medición ejecutada, una certificación ni una salida de almacén. Son registros diferentes, con sus propias fechas y evidencias.

La propuesta tampoco presupone una integración existente entre Touchplan y Odoo. Es un criterio de diseño aplicable a cualquier sistema que permita llevar la información de campo a la planificación y al control económico.

## Qué probaría antes de implantarlo

Realizaría una prueba con diez notas de voz ficticias: algunas completas, otras con fechas relativas, ubicaciones ambiguas o restricciones sin resolver. Mediría cuántos borradores mantienen correctamente el significado de la nota y cuánto tiempo requiere corregirlos. Una tarea bloqueada no debe pasar a un compromiso firme sin revisar su restricción.

El objetivo es que la persona pueda capturar una observación en segundos, pero que el plan siga siendo fiable para quienes van a ejecutar el trabajo.
