---
title: "Business Central Expense Agent: cómo controlar el gasto de un desplazamiento a obra"
date: "2026/12/30"
description: "Microsoft anuncia la disponibilidad general de Expense Agent. Un ejemplo de desplazamiento a obra muestra cómo distinguir presupuesto aprobado, gastos justificados y excepciones."
tag: ia,erp,businesscentral,odoo,gastos,construccion
author: Marlon Falcon Hernandez
---

# Business Central Expense Agent: cómo controlar el gasto de un desplazamiento a obra

![Portada: un informe de desplazamiento a obra con billetes, justificantes y un indicador de presupuesto superado](/images/blog/ia-dic-2026/expense-agent-dic30-portada.svg)

Cuando un jefe de obra se desplaza para supervisar una instalación, los gastos pueden aparecer en distintos momentos: el billete comprado antes de viajar, la factura del hotel al regreso y los recibos de taxi durante las visitas. El reto no consiste solamente en extraer importes de los documentos, sino en saber a qué proyecto corresponden y si encajan en el presupuesto autorizado.

## Qué ha anunciado Microsoft

El [16 de diciembre de 2026, Microsoft anunció la disponibilidad general de Expense Agent para Dynamics 365 Business Central](https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2026/12/16/business-central-expense-agent/). El agente interpreta justificantes, ayuda a evaluar las políticas de gastos de la empresa y vincula operaciones con los movimientos de tarjetas corporativas. Las solicitudes de viaje permiten aprobar un gasto estimado antes de que se produzca.

La [documentación de Business Central online](https://learn.microsoft.com/en-us/dynamics365/business-central/expense-management/expense-agent-overview) distingue la aprobación de la solicitud de viaje de la aprobación posterior del informe de gastos. También separa las reglas deterministas de la evaluación mediante IA. La disponibilidad de cada función depende de la configuración del entorno; no es una integración automática con Odoo.

## Ejemplo: visita técnica a una obra

Imaginemos una empresa que autoriza un desplazamiento con un límite de 480 euros. El técnico presenta los siguientes gastos ficticios, en euros, con impuestos incluidos a efectos de este ejemplo.

| Concepto | Importe | Justificación |
| --- | ---: | --- |
| Hotel | 260 € | Factura y fechas de la visita |
| Tren | 140 € | Billete del desplazamiento |
| Taxis | 45 € | Recibos asociados al itinerario |
| Cena | 70 € | Recibo, sin motivo profesional documentado |
| Total | 515 € | |

Los gastos del hotel, tren y taxis suman 445 euros y tienen documentación inicial. La cena queda pendiente de aclaración. Si se justificaran todos, el desembolso superaría en 35 euros el límite autorizado. El sistema debe señalar ambas situaciones por separado: falta de evidencia en una línea y desviación económica en el conjunto del viaje.

![Diagrama: presupuesto autorizado de 480 euros frente a un gasto declarado de 515, con 445 documentados y 70 pendientes de justificación](/images/blog/ia-dic-2026/expense-agent-dic30-diagrama.svg)

## Cómo lo aplicaría en Odoo y BIM 2.0

En un ERP especializado en construcción, cada gasto debería conservar el justificante original, el empleado, la solicitud de viaje, la obra y, cuando corresponda, la cuenta analítica. La IA podría proponer una clasificación a partir de la fecha y del documento, pero si el técnico visitó dos proyectos durante el mismo viaje, no debería decidir el reparto sin información suficiente.

El objetivo es que el responsable de obra pueda revisar la imputación y que administración valide los justificantes y las reglas de reembolso. Un recibo legible no acredita por sí solo ni la naturaleza profesional del gasto ni el derecho a deducir impuestos.

## Una prueba antes de implantar el flujo

Cargaría los cuatro justificantes en un entorno de prueba. Verificaría que el sistema conserve el límite de 480 euros, muestre el gasto declarado de 515 y mantenga los 70 euros pendientes sin ocultar la desviación de 35. Después añadiría el motivo profesional de la cena y comprobaría que desaparece esa alerta, pero no la desviación presupuestaria. El informe seguiría sujeto a revisión.

Esta distinción es importante: la IA puede reducir la carga de captura y análisis, mientras que los controles económicos deben conservar su independencia. Así el ERP ayuda a controlar el coste de cada obra antes de cerrar el mes, sin convertir una estimación aprobada en una autorización ilimitada de gasto.
