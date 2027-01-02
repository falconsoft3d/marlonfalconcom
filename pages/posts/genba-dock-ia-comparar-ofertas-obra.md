---
title: "GENBA Dock: cómo comparar ofertas de obra con inteligencia artificial sin confundir su alcance"
date: "2026/12/27"
description: "Arent incorpora la comparación de ofertas de subcontratistas a GENBA Dock. Un ejemplo muestra cómo detectar exclusiones y comparar el coste del mismo alcance."
tag: ia,erp,construccion,presupuestos,compras,genba-dock
author: Marlon Falcon Hernandez
---

# GENBA Dock: cómo comparar ofertas de obra con inteligencia artificial sin confundir su alcance

![Portada: dos ofertas de subcontratistas se comparan por alcance y coste](/images/blog/ia-dic-2026/genba-dic27-portada.svg)

Cuando una constructora recibe dos presupuestos para la misma partida, el más barato en apariencia puede terminar siendo el más caro. El problema no está necesariamente en los precios unitarios, sino en lo que cada proveedor ha incluido en su oferta.

## Qué ha anunciado Arent

El [22 de diciembre de 2026, Arent anunció la disponibilidad de la versión web de su herramienta de presupuestos GENBA Dock](https://arent.co.jp/news/genba-dock-arch-estimate-civil-quality/). En el [comunicado completo de la empresa](https://prtimes.com/main/html/rd/p/000000182.000063436.html) se describe una funcionalidad de IA para leer y comparar ofertas de subcontratistas, junto con propuestas de ajuste de precios y revisión de partidas antes de emitir un presupuesto.

El producto parte de cantidades ya obtenidas. La extracción de mediciones desde planos 2D y la importación de cantidades desde BIM aparecen como ampliaciones futuras en ese comunicado. No las daría por disponibles en el módulo de presupuestos actual.

## Dos ofertas para una misma partida

Supongamos que precisamos instalar 100 metros de barandilla de una especificación determinada. En este ejercicio ficticio, las dos ofertas respetan dicha especificación y cantidad. La primera incluye suministro, montaje y transporte; la segunda solo incluye suministro.

| Concepto | Oferta A | Oferta B |
| --- | ---: | ---: |
| Importe ofertado | 14.000 € | 12.500 € |
| Montaje | Incluido | No incluido |
| Transporte | Incluido | No incluido |

Para comparar, estimamos que el montaje de B costaría 1.600 euros y el transporte 400 euros, a partir de tarifas hipotéticas externas que todavía habría que confirmar. Todos los importes del ejercicio excluyen IVA.

La oferta B parece ahorrar 1.500 euros. Sin embargo, al añadir los dos servicios, su coste estimado alcanza 14.500 euros frente a los 14.000 de A. La diferencia se invierte: B costaría 500 euros más. Para que B fuera realmente más económica, tendríamos que conseguir montaje y transporte por menos de 1.500 euros en conjunto.

![Diagrama: A cubre el alcance por 14.000 euros; B parte de 12.500 y suma 2.000 de costes estimados, resultando 14.500 euros](/images/blog/ia-dic-2026/genba-dic27-diagrama.svg)

## Cómo plantearía el comparativo en Odoo y BIM 2.0

Cada línea del comparativo tendría referencia a la partida del presupuesto, cantidad, unidad, proveedor, revisión de oferta y condiciones. Además, registraría explícitamente las exclusiones y la fuente de los costes necesarios para completar el alcance.

La IA puede ayudar a localizar esas diferencias en las ofertas. Si el documento no aclara el transporte, no debería asignar automáticamente un coste cero. Marcaría esa condición como pendiente y pediría al responsable de compras que la verifique.

El importe original de la oferta se conservaría intacto. Los costes complementarios formarían parte de una columna separada de comparación, no de una modificación del presupuesto recibido. Este es un diseño posible en el ERP, no una integración anunciada entre GENBA Dock y Odoo.

## Una prueba de aceptación

En una base de pruebas cargaría las dos ofertas ficticias, ocultando deliberadamente una exclusión en una nota al pie. El asistente debe identificarla y citar la página o línea correspondiente. Si se desconoce el coste de montaje, la comparación debe mostrar que el alcance de B aún no está valorado por completo.

Una vez confirmados todos los importes, el cálculo debe ser reproducible sin la IA. La adjudicación sigue dependiendo de compras y del responsable técnico, que también valoran los plazos, las garantías y las condiciones contractuales.
