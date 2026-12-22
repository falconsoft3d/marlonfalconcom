---
title: "JobPlanner: cómo comprobar los adicionales antes de preparar una factura de obra"
date: "2026/12/22"
description: "JobPlanner abrió su portal de desarrolladores y prevé un conector MCP. Un caso práctico distingue los adicionales aprobados de los pendientes antes de facturar."
tag: ia,erp,construccion,jobplanner,facturacion
author: Marlon Falcon Hernandez
---

# JobPlanner: cómo comprobar los adicionales antes de preparar una factura de obra

![Portada: un contrato de obra, dos adicionales con distinto estado y una factura pendiente de revisión](/images/blog/ia-dic-2026/jobplanner-dic22-portada.svg)

En una obra es frecuente que el alcance cambie entre el presupuesto inicial y la facturación. Un adicional puede estar valorado, ejecutado e incluso presentado al cliente sin que todavía exista una aprobación contractual. Si la IA reúne estas cifras en un informe, ¿cómo evitamos que convierta una propuesta pendiente en un importe que parece autorizado?

## Qué anunció JobPlanner

El [14 de diciembre de 2026, JobPlanner anunció su nuevo portal de desarrolladores](https://www.prnewswire.com/news-releases/jobplanner-launches-new-developer-portal-to-power-custom-construction-workflows-and-ai-integrations-302966614.html). Según el comunicado de la empresa, la API documentada permite acceder a información de gestión de proyectos, costes, presupuestos, modificaciones contractuales y facturas, entre otros registros.

En su [blog corporativo](https://jobplanner.com/post/why-smart-contractors-are-building-ai-workflows-on-top-of-their-pm-software-not-from-scratch), JobPlanner propone conectar herramientas propias de análisis e IA a esa API. Conviene distinguir las dos novedades: el portal se ha anunciado como lanzado; el conector MCP para asistentes como Claude y ChatGPT se prevé para el primer trimestre de 2027. Todavía no daría por hecho qué acciones permitirá ni qué controles tendrá ese conector.

## Ejemplo: tres importes que no deben sumarse sin contexto

En un entorno de prueba, imaginemos una certificación con estas partidas. Todas las cifras están expresadas sin impuestos:

| Concepto | Importe | Estado |
| --- | ---: | --- |
| Certificación ordinaria del período | 42.000 € | Aprobada |
| Adicional A | 6.000 € | Aprobado y certificado |
| Adicional B | 4.500 € | Presentado, pendiente de aprobación |

Supongamos que A no está incluido en la certificación ordinaria, que ninguno de los dos importes aprobados se ha facturado antes y que no hay anticipos ni retenciones en este ejercicio. El máximo importe asumido para preparar el borrador es **48.000 €**. Los **4.500 €** de B permanecen pendientes. Si una consulta suma los tres conceptos, mostrará 52.500 €, es decir, 4.500 € de más respecto a las condiciones de la prueba.

![Diagrama: 42.000 euros más 6.000 aprobados forman un borrador de 48.000; los 4.500 pendientes quedan fuera.](/images/blog/ia-dic-2026/jobplanner-dic22-diagrama.svg)

## Cómo comprobarlo con datos del ERP

Primero pediría un listado que muestre la referencia de cada adicional, su documento de aprobación, la revisión vigente y el vínculo con las certificaciones y facturas anteriores. También verificaría las unidades monetarias y la fecha de corte. El estado de una incidencia técnica no sustituye al estado contractual.

Después repetiría el ejercicio cambiando B a aprobado, pero sin certificarlo. Una respuesta fiable debe distinguir ese nuevo estado y mantener el borrador en 48.000 € bajo las reglas del ejemplo. Si más adelante B también se certifica, el cálculo podrá cambiar, siempre después de comprobar que no se facturó anteriormente.

En un ERP como Odoo, usaría identificadores de origen para relacionar cada línea con su evidencia y evitar duplicidades. No presupongo una integración existente entre Odoo y JobPlanner. La idea es aprovechar una interfaz de consulta para preparar la revisión, dejando la creación y validación de la factura al flujo autorizado de contabilidad.

El valor del piloto no es sumar más rápido. Es poder explicar por qué cada importe está dentro o fuera del borrador y demostrar que el total se reconstruye desde documentos concretos.
