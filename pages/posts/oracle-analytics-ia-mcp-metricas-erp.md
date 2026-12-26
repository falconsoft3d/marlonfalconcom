---
title: "Oracle Analytics prueba consultas de IA sobre las métricas del ERP"
date: 2026/12/06
description: "Oracle prueba consultas SQL de IA sobre su modelo de negocio. Un ejemplo de compras muestra por qué la definición del indicador importa más que la pregunta."
tag: ia, erp, oracle-analytics, mcp, compras
author: Marlon Falcon Hernandez
---

# Oracle Analytics prueba consultas de IA sobre las métricas del ERP

![Panel de compras con tres filas de datos](/images/blog/ia-dic-2026/oracle-dic07-portada.svg)

El viernes, dirección pide saber cuánto queda comprometido en compras. El ERP tiene los pedidos, las recepciones y las facturas, pero esos tres registros no responden a la misma pregunta. Si la IA mezcla lo pendiente de recibir con lo recibido pero no facturado, puede devolver un número razonable que lleve a una decisión equivocada.

En sus [notas de noviembre de 2026](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acswn/), Oracle documentó una herramienta **en vista previa** para ejecutar consultas SQL desde un cliente de IA conectado al servidor MCP de Oracle Analytics Cloud. La consulta se hace sobre el modelo semántico de Analytics: la capa donde se definen las medidas, las relaciones y el nivel de detalle con que se analizan los datos. No significa que la IA tenga acceso directo al ERP ni que sepa por sí sola cuál es el indicador que la empresa necesita. El resultado depende del modelo disponible y de lo que se le pida.

## Un pedido, tres cifras correctas

En un ejemplo ficticio, una constructora compra 100 unidades a 50 € cada una. A la fecha de corte ha recibido 60 y tiene 40 facturadas. Sin impuestos ni descuentos, hay tres cifras distintas:

- **2.000 € pendientes de recibir:** 40 unidades que todavía no llegaron.
- **1.000 € recibidos sin facturar:** 20 unidades que ya llegaron, pero aún no están en factura.
- **3.000 € del pedido todavía sin facturar:** la suma de las dos anteriores.

Para logística interesa la primera cifra. Para preparar el cierre, la segunda puede servir como punto de partida para revisar un devengo. Para compras, la tercera responde a otra pregunta. Yo evitaría llamar a las tres «comprometido»: pondría el nombre, la unidad de medida y la fecha de corte en el propio informe.

![Del ERP al modelo semántico y al usuario autorizado: 2.000 euros pendientes de recibir, 1.000 recibidos sin facturar y 3.000 todavía sin facturar](/images/blog/ia-dic-2026/oracle-dic07-diagrama.svg)

*Las tres cifras parten del mismo pedido. Los permisos del usuario delimitan qué obras puede consultar la IA.*

## Cómo probarlo con un ERP

Empezaría por definir esas tres medidas y validarlas contra un informe del ERP con el mismo corte. Después repetiría la consulta con un pedido parcialmente recibido, uno cancelado y otro con dos recepciones y dos facturas. Este último caso sirve para detectar si, al cruzar ambos registros, se multiplica el importe. La prueba no pasa si el total cuadra por casualidad pero el detalle por línea no.

Usaría un entorno de pruebas y un usuario limitado a las obras incluidas en el piloto. La [guía de Oracle](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsdv/access-oracle-analytics-cloud-mcp-server.html) indica que las herramientas operan con los permisos del usuario que obtiene el token. Además de comprobar un resultado correcto, verificaría que el mismo usuario no pueda consultar otra obra. Esto también es aplicable si el origen de datos es Odoo: primero se acuerda el indicador y se prueba su cálculo; después se evalúa el asistente. No hace falta suponer una integración específica entre Odoo y Oracle para aplicar ese criterio.
