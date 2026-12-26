---
title: "Chaos y Finch: cómo comparar dos anteproyectos sin confundir superficie útil y construida"
date: "2026/12/20"
description: "Chaos incorpora Finch a su cartera. Un ejemplo con dos anteproyectos muestra cómo verificar superficies y objetivos antes de trasladar una variante al presupuesto."
tag: ia,construccion,bim,finch,estimacion
author: Marlon Falcon Hernandez
---

# Chaos y Finch: cómo comparar dos anteproyectos sin confundir superficie útil y construida

![Portada: dos plantas esquemáticas separan superficie útil de zonas comunes y estructura](/images/blog/ia-dic-2026/finch-dic20-portada.svg)

Un anteproyecto puede ganar superficie construida y, al mismo tiempo, ofrecer menos metros útiles de vivienda. Si la IA genera varias distribuciones en minutos, comprobar esa diferencia importa más que decidir cuál tiene el mejor render.

## Qué anunció Chaos

El [9 de diciembre de 2026, Chaos anunció la compra de ArchFinch AB](https://www.chaos.com/press/chaos-has-acquired-finch-to-take-architects-from-brief-to-building), la empresa detrás de Finch. La herramienta genera opciones de distribución a partir del programa del cliente y las reglas del estudio, y permite contrastarlas con objetivos de superficie y mezcla de viviendas mientras se exploran variantes.

La adquisición no equivale a una nueva función disponible dentro de Enscape. En sus [preguntas frecuentes](https://www.chaos.com/finch), Chaos sitúa la integración más profunda en el segundo trimestre de 2027, como objetivo, y aclara que Finch sigue siendo un producto separado. Para probarlo hoy, partiría de lo que ya ofrece Finch, no de la integración anunciada.

## Una comparación con dos variantes

Supongamos que un promotor pide 24 viviendas y fija un **mínimo de 1.800 m² útiles de vivienda**, excluyendo zonas comunes. En el ejemplo, la superficie construida incluye también zonas comunes, muros y otros espacios no computados como útiles. Ambas opciones cumplen el número de viviendas; lo que cambia es su distribución:

| Variante | Superficie construida | Útil de vivienda | Útil / construida | Objetivo |
| --- | ---: | ---: | ---: | --- |
| A | 2.400 m² | 1.824 m² | 76 % | Cumple por 24 m² |
| B | 2.500 m² | 1.750 m² | 70 % | Faltan 50 m² |

![Comparativa: A alcanza 1.824 m² útiles y supera el mínimo de 1.800; B, pese a tener más superficie construida, se queda en 1.750 m² útiles.](/images/blog/ia-dic-2026/finch-dic20-diagrama.svg)

La variante B tiene 100 m² construidos más, pero 74 m² útiles de vivienda menos. Con un coste hipotético de **1.350 €/m² construido**, esa diferencia añade **135.000 €** a la estimación inicial de B, si se mantiene la misma tarifa. No es un presupuesto de ejecución: no recoge diferencias de estructura, fachada o instalaciones, que deben medirse por separado.

## Qué pasaría al presupuesto

1. **Fija las reglas antes de generar variantes.** Anota qué cuenta como superficie útil, qué incluye la construida y qué revisión del modelo usas. Aplica la misma convención a las dos opciones.
2. **Coteja una planta en el modelo BIM.** Comprueba las viviendas y revisa cómo se clasifican pasillos comunes, huecos y terrazas. Si hay una discrepancia, corrige el recuento antes de extrapolarlo al edificio.
3. **Registra solo una estimación con su revisión.** En el ERP, por ejemplo Odoo, guardaría la superficie que sirve de base, la tarifa supuesta y la variante revisada. Es un traspaso de datos controlado, no una integración anunciada.

La prueba del piloto es si dos personas pueden reconstruir el resultado desde el modelo y llegar a la misma conclusión. Aquí la variante A pasa el filtro de superficie; eso aún no demuestra que sea la mejor solución ni que cumpla el resto del programa.
