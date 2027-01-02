---
title: "Sledge: cómo conservar el margen de la oferta adjudicada en el presupuesto de obra"
date: "2026/12/31"
description: "La beta abierta de Sledge conecta oferta, obra y facturación. Un ejemplo muestra cómo conservar la versión adjudicada y medir la desviación del margen durante la ejecución."
tag: ia,erp,odoo,bim,presupuestos,construccion
author: Marlon Falcon Hernandez
---

# Sledge: cómo conservar el margen de la oferta adjudicada en el presupuesto de obra

![Portada: tres revisiones de una oferta, con la segunda aprobada como origen del presupuesto de obra](/images/blog/ia-dic-2026/sledge-dic31-portada.svg)

En construcción es habitual preparar varias revisiones de una misma oferta antes de adjudicar el contrato. El departamento comercial conoce el precio aceptado; el equipo técnico trabaja con las mediciones y los costes; administración necesita una referencia para seguir la rentabilidad. Si cada equipo utiliza una versión distinta, el proyecto puede empezar con un presupuesto equivocado.

## Una novedad de diciembre

El [21 de diciembre de 2026, Sledge anunció la apertura gratuita de su beta pública](https://www.constructiondive.com/press-release/20261220-sledge-launches-free-construction-ai-open-beta-after-100-companies-join-pr/), orientada especialmente a pequeñas constructoras y empresas de oficios especializados. Según la compañía, la IA ayuda a preparar ofertas a partir de planos, generar partes diarios y organizar la información financiera. La propuesta incluye trasladar los datos de una oferta ganada al presupuesto, contrato y planificación del proyecto, con aprobación humana.

Su [descripción de la plataforma](https://www.getsledge.com/platform) presenta la oferta, la ejecución y las finanzas como etapas conectadas. La gratuidad anunciada corresponde a la beta, no necesariamente a los planes comerciales futuros. No he verificado una integración directa con Odoo ni su adaptación a formatos fiscales de otros países.

## Ejemplo: elegir la revisión correcta

Supongamos una obra ficticia con tres revisiones de oferta. Los importes se expresan sin impuestos y el coste previsto incluye los costes directos presupuestados.

| Revisión | Precio de venta | Coste previsto | Situación |
| --- | ---: | ---: | --- |
| R01 | 118.000 € | 90.000 € | Sustituida |
| R02 | 120.000 € | 96.000 € | Adjudicada |
| R03 | 125.000 € | 99.000 € | Borrador no contratado |

La referencia inicial es R02: 120.000 euros de ingresos y 96.000 euros de coste. El margen directo previsto es de **24.000 euros, un 20 % del precio de venta**. Copiar R03 por ser el archivo más reciente introduciría 5.000 euros de ingresos que el cliente no ha contratado.

Durante la ejecución, nuevas cotizaciones de proveedores elevan la previsión de coste total a 102.000 euros. Si no existen modificaciones contractuales aprobadas, el ingreso sigue siendo 120.000. El margen directo previsto pasa a 18.000 euros (15 %), con una desviación de 6.000 euros respecto al presupuesto inicial.

![Diagrama: oferta R02 adjudicada, coste base de 96.000 euros y previsión actual de 102.000 euros, con margen del 20 al 15 por ciento](/images/blog/ia-dic-2026/sledge-dic31-diagrama.svg)

## Cómo lo aplicaría con Odoo y BIM 2.0

En un ERP especializado en obra, guardaría la oferta aceptada como referencia vinculada al contrato, congelando su versión e identificando las partidas y recursos que originaron el presupuesto. Las compras, horas de personal y previsiones pendientes se imputarían contra esa referencia sin sustituirla automáticamente.

La IA puede ayudar a localizar la versión firmada y preparar la correspondencia de partidas, pero una coincidencia por fecha o nombre de archivo no demuestra adjudicación. El responsable comercial y el jefe de obra deben validar el documento y sus importes antes de activar la línea base.

## Prueba de aceptación

En un entorno ficticio cargaría las tres revisiones, marcaría únicamente R02 como adjudicada y crearía el proyecto. Después introduciría la previsión de coste de 102.000 euros. El resultado esperado es conservar los 96.000 euros iniciales, mostrar la desviación de 6.000 y calcular el nuevo margen del 15 %. Repetir la importación no debería crear otra obra ni duplicar partidas.

Esta es una prueba útil para cualquier herramienta que conecte ventas y ejecución: automatizar el traspaso de datos solo aporta valor si se mantiene la versión que realmente aprobó el cliente y se distingue del seguimiento económico posterior.
