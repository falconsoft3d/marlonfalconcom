---
title: "IFS Cloud 26R2: cómo detectar órdenes de mantenimiento duplicadas sin perder avisos"
date: 2026/12/08
description: "IFS usa IA para señalar posibles órdenes duplicadas. Un caso de maquinaria de obra muestra qué comprobar antes de descartar un aviso o cancelar una orden."
tag: ia, erp, mantenimiento, ifs, construccion
author: Marlon Falcon Hernandez
---

# IFS Cloud 26R2: cómo detectar órdenes de mantenimiento duplicadas sin perder avisos

![Dos avisos describen una vibración en la misma excavadora](/images/blog/ia-dic-2026/ifs-dic08-portada.svg)

A las ocho, el operador de una excavadora avisa de que la máquina vibra al arrancar. Veinte minutos después, el encargado abre otra orden porque «tiembla en frío». Si son dos avisos de la misma avería, despachar a dos técnicos desperdicia tiempo. Si en realidad describen problemas distintos, cerrar uno de ellos puede dejar una intervención sin hacer. La dificultad no está en comparar dos frases, sino en saber cuándo hablan del mismo incidente.

En su [versión de noviembre de 2026](https://www.ifs.com/en/ifs-cloud/releases), IFS Cloud 26R2 incorpora la detección de posibles órdenes de trabajo duplicadas con IA. Según la [documentación de IFS](https://docs.ifs.com/ifsclouddocs/26r2/lang/en/WorkProcessing/ActivityCheckForDuplicatesAtWorkOrderCreation.htm), cuando la comprobación está habilitada, el sistema compara el aviso nuevo con órdenes abiertas del mismo centro y organización de mantenimiento, dentro del periodo configurado. Si encuentra coincidencias, muestra una puntuación de similitud y una explicación. La persona que registra el aviso decide si sigue adelante. Si la IA no está disponible, puede crear la orden de todos modos.

## La misma máquina no siempre significa la misma avería

Volvamos a la excavadora ficticia. Antes de descartar el segundo aviso, el responsable comprueba el identificador de la máquina, la hora, el síntoma y lo anotado en la primera orden. Si coinciden y la orden abierta ya recoge el problema, añade la observación del encargado a esa orden en vez de enviar a otra cuadrilla. Pero si «tiembla» se refiere a vibración en el brazo al excavar, mientras que el aviso original habla del motor al arrancar, mantiene ambos registros y los deriva a diagnóstico.

![Comparar equipo, hora y síntoma: si es el mismo incidente, actualizar la orden abierta; si son averías distintas, conservar los dos avisos](/images/blog/ia-dic-2026/ifs-dic08-diagrama.svg)

*La decisión se toma comprobando el incidente, no solo el parecido entre los textos.*

Si las dos órdenes ya existen, la [guía de IFS para vincular y cancelar duplicados](https://docs.ifs.com/ifsclouddocs/26r2/lang/en/WorkProcessing/ActivityLinkAndCancelDuplicateWorkOrders.htm) advierte que puede haber impedimentos, como horas registradas o pedidos de compra abiertos. Yo revisaría esos vínculos antes de cancelar nada: una orden redundante puede contener la única foto del fallo o el pedido de un repuesto que ya está en camino.

## Una prueba antes de activar la revisión en toda la flota

Empezaría con una obra y un grupo de máquinas. Prepararía tres pares de avisos ya clasificados por el encargado: un duplicado escrito con otras palabras, dos averías distintas en la misma máquina y el mismo síntoma en dos máquinas diferentes. Compararía qué alerta la IA con la decisión del equipo. Mediría por separado cuántos duplicados detecta y cuántos avisos válidos acaba marcando por error, además del tiempo que tarda el encargado en revisar cada alerta.

Esta prueba también sirve si el mantenimiento se lleva en Odoo u otro ERP: no presupone una integración con IFS. Lo primero es que cada aviso identifique bien la máquina, la ubicación y el síntoma. Con esos datos, una sugerencia de duplicado puede evitar un segundo desplazamiento. Sin ellos, una puntuación alta no basta para decidir qué trabajo se deja de hacer.
