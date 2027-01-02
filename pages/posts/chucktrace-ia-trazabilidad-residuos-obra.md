---
title: "ChuckTrace: cómo comprobar el destino de los residuos de obra con inteligencia artificial"
date: "2026/12/28"
description: "Woodchuck lanza ChuckTrace para rastrear materiales de obra. Un ejemplo explica cómo evitar pesajes duplicados y calcular la recuperación documentada."
tag: ia,erp,construccion,sostenibilidad,residuos,chucktrace
author: Marlon Falcon Hernandez
---

# ChuckTrace: cómo comprobar el destino de los residuos de obra con inteligencia artificial

![Portada: contenedores de obra, documento de pesaje y trazabilidad hasta el destino del material](/images/blog/ia-dic-2026/chucktrace-dic28-portada.svg)

Al gestionar los residuos de una construcción, no basta con saber cuántas toneladas han salido de la obra. También interesa conocer dónde han terminado, cuánto ha costado su retirada y qué parte se ha recuperado realmente. La inteligencia artificial puede ayudar a reunir esa información y detectar registros incompletos.

## Qué ha anunciado Woodchuck

El [16 de diciembre de 2026, Woodchuck presentó ChuckTrace](https://www.businesswire.com/news/home/20261216829875/en/), una plataforma que combina visión artificial y seguimiento de materiales desde su origen hasta su destino. Según el anuncio de la empresa, se está desplegando entre sus clientes mediante dos productos con licencia: seguimiento operativo y elaboración de informes de sostenibilidad.

La [página del producto](https://woodchuck.ai/chucktrace/) describe la vinculación de fotografías, ubicación y documentos de pesaje con los movimientos de cada carga. También indica que las cámaras dependen de la configuración instalada, que la conexión automática con básculas está en desarrollo y que el módulo de sostenibilidad requiere el de seguimiento.

## Un ejemplo de control de residuos

Supongamos que en una semana se retiran 20 toneladas de una obra. En este ejercicio ficticio, los pesos netos son comparables y no hay pérdidas de masa entre recogida y destino.

| Carga | Peso neto | Destino documentado |
| --- | ---: | --- |
| R01: madera | 8 t | Recuperación |
| R02: metal | 4 t | Recuperación |
| R03: mezcla | 5 t | Eliminación |
| R04: otros | 3 t | Pendiente de comprobación |
| Total | 20 t | |

Hay 12 toneladas con recuperación documentada. Sobre las 20 retiradas, eso representa el 60 %. Otras 5 toneladas están destinadas a eliminación y todavía no conocemos el resultado de las 3 restantes. Si se recuperan todas estas últimas, alcanzaríamos el 75 %, pero aún no podemos afirmarlo.

Imaginemos además que recibimos dos veces el mismo justificante de R01. Si el sistema suma ambos documentos como cargas distintas, contabilizaría 28 toneladas en lugar de 20. Por eso comprobaría la identidad de cada movimiento antes de incorporar los datos al informe.

![Diagrama: de 20 toneladas retiradas, 12 tienen recuperación documentada, 5 eliminación y 3 destino pendiente](/images/blog/ia-dic-2026/chucktrace-dic28-diagrama.svg)

## Cómo lo llevaría al ERP

En un sistema como Odoo registraría la obra, el gestor de residuos, el identificador de carga, los pesos netos, las referencias de los albaranes y el resultado documentado. La IA podría extraer dichos datos de los justificantes y sugerir coincidencias, preservando los originales para revisión.

En el caso hipotético de que el servicio de retirada se facture a 35 euros por tonelada efectivamente recogida, las 20 toneladas supondrían 700 euros antes de impuestos. Contabilizar por duplicado las 8 toneladas de R01 añadiría indebidamente 280 euros. La conciliación con la factura es distinta del cálculo de recuperación: una carga retirada puede ser facturable sin que su destino final esté todavía acreditado.

ChuckTrace anuncia acceso mediante API para sistemas de clientes, pero eso no demuestra que exista un conector listo para Odoo. Tampoco una fotografía o una estimación de emisiones demuestra por sí sola el derecho a generar créditos de carbono.

## Una prueba antes de automatizar

Cargaría los cinco justificantes del ejemplo, incluyendo el repetido. El resultado esperado son cuatro movimientos distintos, 20 toneladas retiradas y una recuperación confirmada del 60 %. Después añadiría el justificante de destino de R04 y comprobaría que el indicador solo cambia tras validar el documento.

Así la IA ayuda tanto al responsable ambiental como al de costes de obra, sin convertir un dato pendiente en una cifra que ya se da por cierta.
