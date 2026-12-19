---
title: "Miter Intelligence: cómo revisar los partes de obra antes de cerrar nómina"
date: "2026/12/14"
description: "Miter lanza un asistente para auditar partes de horas. Una prueba con dos obras ayuda a separar errores de imputación de horas pendientes de aprobar."
tag: ia,construccion,erp,nomina,costes
author: Marlon Falcon Hernandez
---

# Miter Intelligence: cómo revisar los partes de obra antes de cerrar nómina

![Portada: dos partes de horas se revisan por separado antes del cierre de nómina](/images/blog/ia-dic-2026/miter-dic14-portada.svg)

Cuando una partida de obra se pasa de presupuesto, antes de cambiar la cuadrilla conviene mirar los partes. Ocho horas cargadas a la obra equivocada pueden inflar el coste de un proyecto y esconder el de otro, aunque la nómina total no cambie.

## Qué lanzó Miter

El [9 de diciembre de 2026, Miter presentó Miter Intelligence](https://www.miter.com/resources/introducing-miter-intelligence/), una capa de IA que cruza datos de horas, nómina, costes de obra y gastos. El proveedor describe rutinas de revisión que pueden señalar incidencias antes del cierre y un asistente que muestra los cambios propuestos para que alguien los apruebe.

La [página del producto](https://www.miter.com/ai/) indica que, en el lanzamiento, los Super Admins podían usarlo en el navegador; el acceso para otros perfiles se ampliaría después. El asistente puede preparar la revisión, pero el cierre de nómina lo sigue ejecutando una persona. Son capacidades descritas por Miter, no resultados de una prueba independiente ni una integración con Odoo.

## Una prueba con dos obras y dos incidencias distintas

Montaría un piloto con datos ficticios. El martes, la **obra A** tiene 32 horas aprobadas y la **obra B** tiene 24. Dentro de las 32 de A hay un parte de 8 horas cuyo diario de obra, validado por el encargado, lo sitúa en B. Además, hay otro parte de **4 horas en B pendiente de aprobar**.

Le pediría al asistente que localice las dos incidencias y adjunte la referencia de cada parte. La primera debería generar una propuesta para cambiar la imputación de A a B. La segunda solo debería aparecer como pendiente: el sistema no tiene confirmación suficiente para incorporarla al total aprobado.

![Diagrama: A pasa de 32 a 24 horas, B de 24 a 32; otras 4 horas de B quedan pendientes y el total aprobado sigue en 56](/images/blog/ia-dic-2026/miter-dic14-diagrama.svg)

Antes de aprobar el cambio, comprobaría que el sistema muestra la obra y partida originales, las de destino y quién valida el ajuste. Después volvería a consultar los totales: **A: 24 horas; B: 32; total aprobado: 56**. Las 4 horas pendientes siguen aparte. Si el cambio de obra afecta también a la tarifa o a un plus, lo trataría como una segunda excepción y pediría a nómina que lo valide por separado.

## Qué medir antes de implantarlo

Mediría cuántos partes detecta correctamente y cuántos obliga a volver a revisar. También compararía el historial antes y después: no debería cambiar nada al generar la propuesta, y tras aprobarla debería quedar claro quién autorizó qué. Si aplicas esta prueba en Odoo, puedes usar los partes y sus cuentas analíticas como punto de partida. Lo importante es que el responsable de obra pueda seguir la cifra hasta el parte que la explica.
