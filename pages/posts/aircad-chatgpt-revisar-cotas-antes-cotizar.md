---
title: "Aircad en ChatGPT: cómo revisar una cota antes de pedir precio"
date: "2026/12/21"
description: "Aircad permite medir y editar CAD desde una conversación. Una prueba de carpintería muestra cómo distinguir hueco, marco y revisión antes de cotizar."
tag: ia,construccion,cad,planos,presupuestos
author: Marlon Falcon Hernandez
---

# Aircad en ChatGPT: cómo revisar una cota antes de pedir precio

![Portada: un alzado de carpintería distingue la cota del hueco de la cota del marco](/images/blog/ia-dic-2026/aircad-dic21-portada.svg)

Un plano puede mostrar dos anchos correctos y aun así provocar un presupuesto equivocado. Si el proveedor lee la medida del hueco como si fuera el ancho del marco, el error ya está en la solicitud de precio, por muy claro que parezca el dibujo.

## Qué anunció Aircad

El [2 de diciembre de 2026, Aircad anunció que su complemento ya estaba disponible en ChatGPT](https://aircad.com/blog/aircad-in-chatgpt). El fabricante dice que, una vez conectada la cuenta de Aircad, se pueden medir elementos, anotar revisiones sobre el dibujo y preparar láminas acotadas. También enumera DXF y PDF entre los formatos de exportación. Su [documentación para asistentes](https://aircad.com/docs/assistants) distingue entre consultar una geometría y editarla.

La novedad es que la consulta puede hacerse sobre el dibujo, no solo sobre una captura pegada en un chat. Aun así, la herramienta no sabe por sí sola cuál de dos elementos es el que el proveedor debe presupuestar. Eso lo define el plano de referencia y, si falta información, lo aclara quien hizo la medición.

## Una prueba con un hueco y dos revisiones

En un ejercicio ficticio prepararía dos DXF del mismo alzado, con unidades de dibujo en milímetros. En la revisión R01, el hueco mide **1.480 mm**. En la revisión R02, el parte actualizado indica **1.500 mm**. El marco dibujado en R02 mide **1.470 mm** de ancho exterior. La diferencia es de 30 mm en total; el dibujo no demuestra por sí solo si se reparte entre ambos lados ni si esa separación es la adecuada para el montaje.

Pediría al asistente: «Identifica la revisión de este archivo y mide el ancho del hueco y el ancho exterior del marco por separado. Indica las unidades y qué líneas has medido. No modifiques la geometría». Verificaría ambas medidas en el visor CAD y comprobaría que las cifras aparecen con nombres distintos en la lámina exportada. Una cifra sin el elemento al que corresponde no supera la prueba.

![Diagrama: R01 tiene un hueco de 1.480 mm; R02 indica hueco de 1.500 mm y marco de 1.470 mm. La versión revisada queda solo para cotización.](/images/blog/ia-dic-2026/aircad-dic21-diagrama.svg)

## Qué guardaría con la solicitud

Si R02 está validada para pedir precio, archivaría el PDF y el DXF con la misma referencia de revisión. En la solicitud del ERP anotaría el ancho del hueco, el ancho exterior **propuesto** del marco y la indicación «Para cotización. Medición en obra antes de fabricar». Eso se puede hacer manualmente en Odoo sin asumir una integración con Aircad.

Repetiría la prueba abriendo R01 a propósito. Si el asistente mezcla medidas de las dos revisiones, usa una unidad incorrecta o no distingue hueco de marco, no usaría su salida para el proveedor. En este caso, el ahorro está en detectar la confusión antes de enviar el plano, no en eliminar la comprobación en obra.
