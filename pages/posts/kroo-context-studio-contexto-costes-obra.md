---
title: "Kroo Context Studio: cómo dar contexto de obra a los datos del ERP"
date: "2027/01/01"
description: "Kroo anunció una capa de contexto para datos de construcción. Un ejemplo muestra cómo distinguir coste facturado, compromiso pendiente y permisos antes de consultar una obra con IA."
tag: ia,erp,odoo,bim,construccion,costos
author: Marlon Falcon Hernandez
---

# Kroo Context Studio: cómo dar contexto de obra a los datos del ERP

![Portada: datos de presupuesto, compras y contabilidad que pasan por una capa de contexto antes de ser consultados por IA](/images/blog/ia-ene-2027/kroo-ene01-portada.svg)

Conectar un asistente de inteligencia artificial al ERP no es suficiente para que entienda cómo trabaja una constructora. Una partida puede tener un código en el presupuesto, otro identificador en compras y una cuenta analítica en contabilidad. Además, varios proyectos pueden utilizar los mismos códigos. Antes de pedirle a la IA que calcule el coste de una obra, necesitamos explicar qué representa cada dato y cómo se relaciona con los demás.

## Qué anunció Kroo

El [10 de diciembre de 2026, Kroo presentó Context Studio](https://www.getkroo.com/media/news/kroo-launches-context-studio), una herramienta orientada a conectar e interpretar la información de sistemas de construcción. Según la compañía, su plataforma reúne datos de ERP, gestión de proyectos, presupuestos y planificación en un repositorio gestionado por Kroo o alojado por el cliente.

La novedad permite aplicar modelos de datos propios de la construcción, definir relaciones específicas de cada empresa y configurar permisos de acceso. Kroo también describe su asistente Kris, cuadros de mando y una conexión MCP para utilizar herramientas de IA sobre los datos unificados. El anuncio situaba la disponibilidad de Context Studio para sus clientes a partir de enero de 2027; no he confirmado el estado de ese despliegue ni una integración directa con Odoo.

## Ejemplo: el mismo código no significa la misma obra

Supongamos que una empresa tiene dos proyectos ficticios y tres registros relacionados con el código local 03. Los importes son sin impuestos:

| Obra | Documento | Concepto | Importe |
| --- | --- | --- | ---: |
| A | OC-21, línea 1 | Hormigón contratado | 8.000 € |
| A | F-45, línea 1 | Factura vinculada a OC-21 | 5.000 € |
| B | F-92, línea 1 | Movimiento de tierras | 2.000 € |

Si el asistente suma las filas únicamente por el código 03, devolverá 15.000 euros. El resultado sería incorrecto para la obra A por dos motivos: incluye una factura de otra obra y suma el pedido completo a una factura que ya forma parte de ese compromiso.

Para la obra A, el importe facturado es de 5.000 euros y quedan 3.000 euros pendientes de facturar del pedido, suponiendo que no ha habido modificaciones ni cancelaciones. El compromiso económico total es de 8.000 euros, no 13.000 ni 15.000. Es un indicador de facturación y compromiso de compra; el coste devengado requiere comprobar también las recepciones y los criterios contables.

![Diagrama: obra A con 5.000 euros facturados y 3.000 pendientes, mientras la factura de 2.000 euros de obra B queda fuera](/images/blog/ia-ene-2027/kroo-ene01-diagrama.svg)

## Cómo lo aplicaría con Odoo y BIM 2.0

Definiría una correspondencia entre empresa, obra, partida de presupuesto, línea de pedido y línea de factura. Cada registro conservaría su identificador de origen y su estado. El código local sería un atributo descriptivo, no una clave universal. La IA podría explicar las cifras y señalar documentos sin correspondencia, pero los cálculos dependerían de reglas explícitas y de registros vinculados.

## Prueba de aceptación

En un entorno de prueba, cargaría los tres registros de la tabla. El usuario con acceso solo a la obra A debería ver 5.000 euros facturados y 3.000 pendientes, sin consultar ni revelar datos de la obra B. Al importar F-45 una segunda vez, ambos importes deberían permanecer iguales. Si el responsable recibe acceso a ambas obras, la consulta global debe separar los resultados por proyecto.

Con estas comprobaciones, el contexto deja de ser una simple descripción para convertirse en una parte verificable del diseño del ERP.
