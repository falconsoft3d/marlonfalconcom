---
title: "Fujitsu y SAP: cómo comprobar que una prueba de ERP cubre el requisito"
date: "2026/12/17"
description: "Fujitsu combina agentes propios con IA de SAP para implantar ERP. Una prueba de compras muestra cómo detectar si un caso generado por IA deja fuera el límite de aprobación."
tag: ia,erp,sap,implantacion,compras
author: Marlon Falcon Hernandez
---

# Fujitsu y SAP: cómo comprobar que una prueba de ERP cubre el requisito

![Portada: una regla de compras pasa del requisito a una prueba con tres importes](/images/blog/ia-dic-2026/fujitsu-sap-dic17-portada.svg)

Un asistente puede redactar en segundos una prueba de aprobación de compras. El problema llega cuando propone probar con 8.000 € y con 12.000 €, pero nadie comprueba qué sucede justo en el límite de 10.000 €. Los dos casos pueden pasar y la regla seguir mal configurada.

## Qué anunció Fujitsu

El [16 de diciembre de 2026, Fujitsu anunció](https://global.fujitsu/en-global/pr/news/2026/12/16-01) que está desarrollando un modelo de implantación de SAP que combina agentes propios con herramientas de IA de SAP, entre ellas Joule for Consultants según el proyecto. El modelo abarca desde la definición de requisitos hasta las operaciones. Fujitsu describe un proceso de revisión humana de los resultados generados y ya lo está validando en su proyecto interno OneERP+ y en proyectos seleccionados de clientes. El inicio de los servicios comerciales se anunció para enero de 2027: el comunicado no equivale a disponibilidad general en diciembre.

Fujitsu informa de una reducción aproximada del 50 % en el tiempo de **desarrollo nuevo** en OneERP+. Es una cifra de su experiencia interna, no una estimación del ahorro en cualquier implantación ni del tiempo total del proyecto. Para valorar el resultado en otro ERP, mediría también cuánto cuesta revisar y corregir las pruebas que propone la IA.

## Una prueba de compras que detecta el error en el límite

En una base de pruebas, el responsable de Compras aprueba este requisito ficticio: **todo pedido de 10.000 € o más, sin IVA, necesita aprobación de un responsable distinto del comprador**. Usa tres pedidos en euros, con el mismo proveedor, centro de coste y condiciones. Cambia solo el importe.

1. **9.999,99 €:** el comprador puede confirmar sin pasar por esta aprobación adicional.
2. **10.000,00 €:** el comprador no puede confirmar directamente. Prueba esa acción con su cuenta y luego comprueba que el responsable sí puede aprobar con la suya.
3. **10.000,01 €:** debe aplicarse el mismo recorrido que en el importe exacto.

![Diagrama: por debajo de 10.000 euros no se exige aprobación adicional; a partir de ese importe se comprueban los dos roles](/images/blog/ia-dic-2026/fujitsu-sap-dic17-diagrama.svg)

Si el ERP permite confirmar el pedido de 10.000,00 € con el usuario comprador, el requisito no se cumple, aunque los otros dos casos funcionen. Guarda el importe, el usuario y el resultado que mostró el sistema. Después de corregirlo, repite los tres casos: el ajuste no debe bloquear también el pedido que está justo por debajo del umbral.

## Qué medir antes de ampliar el piloto

Compara cuánto tarda el equipo en **preparar, revisar y ejecutar** el mismo conjunto de pruebas con y sin asistente. Anota también si detecta el fallo sembrado en la base de pruebas. Para un piloto en SAP u Odoo, usaría el mismo criterio: solo hay ahorro útil si se conserva la cobertura y un responsable puede demostrar, con el resultado del ERP, que se cumple la regla de negocio.
