---
title: "AISP: cómo pasar de las mediciones del plano a un pedido de materiales"
date: "2026/12/26"
description: "H2Corporation refuerza su plataforma de IA para medir y cotizar materiales. Un ejercicio con revestimientos muestra cómo distinguir superficie neta, merma y unidades de compra."
tag: ia,erp,construccion,mediciones,compras,aisp
author: Marlon Falcon Hernandez
---

# AISP: cómo pasar de las mediciones del plano a un pedido de materiales

![Portada: un plano de revestimientos se transforma en mediciones verificadas y cajas de material](/images/blog/ia-dic-2026/aisp-dic26-portada.svg)

Una IA puede medir correctamente un plano y, aun así, generar una propuesta de compra equivocada. En construcción, la cantidad medida, la cantidad presupuestada y la cantidad que se debe pedir al proveedor no siempre coinciden.

## Qué ha anunciado H2Corporation

El [25 de diciembre de 2026, H2Corporation anunció una ronda de inversión de 2.300 millones de yenes](https://www.h2corporation.co.jp/post/series-a-announcement), liderada conjuntamente por Brick & Mortar Ventures y NEA. La empresa japonesa prevé dedicar parte de los fondos a ampliar su tecnología de interpretación de planos y sus operaciones internacionales.

Su plataforma AISekisan Platform (AISP) está orientada al proceso de cotización y pedidos de materiales de construcción. En su [página de producto](https://www.h2corporation.co.jp/aisp), H2 explica que combina la extracción de cantidades de dibujos 2D con el catálogo de productos, las reglas de precios y la creación de pedidos a partir de ofertas confirmadas. La empresa describe conexiones con sistemas ERP existentes; eso no garantiza que exista un conector listo para cualquier instalación de Odoo.

## Ejemplo: del metro cuadrado a la caja

Supongamos una obra ficticia con 240 m² brutos de pared para revestir. Según las reglas de medición acordadas para este ejercicio, debemos descontar 20 m² de huecos. La ficha del material indica cajas de 2,4 m² y el técnico establece un 5 % de merma. El precio ficticio del proveedor es 19,20 euros por caja, sin impuestos ni transporte.

| Concepto | Cantidad |
| --- | ---: |
| Superficie bruta | 240 m² |
| Huecos a descontar | 20 m² |
| Superficie neta | 220 m² |
| Superficie con 5 % de merma | 231 m² |
| Cajas enteras necesarias | 97 |
| Superficie comprada | 232,8 m² |
| Coste del pedido | 1.862,40 € |

El redondeo se hace hacia arriba: 231 / 2,4 = 96,25 cajas. Si se calcula la merma sobre la superficie bruta, se pedirían 105 cajas en lugar de 97. La diferencia son 8 cajas y 153,60 euros. La merma real debe validarse con la disposición de las piezas y las recomendaciones del fabricante, no deducirse automáticamente del ejemplo.

![Diagrama: 240 m² menos 20 m² de huecos da 220 m² netos; con merma y redondeo se compran 97 cajas, frente a las 105 del cálculo incorrecto](/images/blog/ia-dic-2026/aisp-dic26-diagrama.svg)

## Cómo lo llevaría al ERP

En un modelo de datos para Odoo y BIM 2.0, conservaría la revisión del plano y la medición neta en la partida, el porcentaje de merma como regla explícita y el formato de embalaje en la ficha del producto. La solicitud de compra mostraría las cajas y su equivalencia en metros cuadrados, manteniendo el origen de cada cantidad.

La IA puede ayudar a localizar superficies y preparar alternativas. El cálculo de unidades, el redondeo y la tarifa vigente deberían ejecutarse con reglas comprobables. El pedido quedaría en borrador hasta que compras valide la referencia, las cantidades y las condiciones.

## Una prueba antes de automatizar

Carguemos dos planos ficticios, uno con los huecos correctamente identificados y otro sin ellos. El segundo debe quedar pendiente de validación, no producir automáticamente una compra. Después, cambiemos el embalaje a 3 m² por caja: con los mismos 231 m² necesarios, el resultado debe pasar a 77 cajas, sin alterar los 220 m² medidos de obra.

El objetivo es reducir el tiempo de preparación de ofertas y pedidos sin perder la posibilidad de reconstruir cada importe desde el plano original.
