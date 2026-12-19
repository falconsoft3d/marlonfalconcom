---
title: "Buildots Enterprise: cómo comparar el avance de dos obras sin mezclar mediciones"
date: 2026/12/12
description: "Buildots lanzó una plataforma para comparar obras con IA. Una prueba con instalaciones muestra cuándo el avance de dos proyectos es realmente comparable."
tag: ia, construccion, buildots, control-de-obra, bim
author: Marlon Falcon Hernandez
---

# Buildots Enterprise: cómo comparar el avance de dos obras sin mezclar mediciones

![Dos obras con bandejas eléctricas y un tablero común de avance](/images/blog/ia-dic-2026/buildots-dic12-portada.svg)

Una obra declara 400 metros de bandeja instalados y otra, 360. ¿Cuál va mejor? Antes de llevar esas cifras a un comité, preguntaría dos cosas: cuántos metros estaban previstos a la fecha de corte y qué entiende cada equipo por «instalado».

El 1 de diciembre de 2026, [Buildots anunció el lanzamiento de Buildots Enterprise](https://www.prnewswire.com/news-releases/buildots-enterprise-launches-providing-a-new-ai-ready-data-backbone-for-construction-302953781.html) y comunicó que ya estaba disponible. Según la empresa, la plataforma reúne los datos de varias obras bajo criterios comunes para comparar el avance respecto al plan y usar rendimientos históricos al revisar nuevos cronogramas. [Buildots también describe a Dot](https://buildots.com/blog/introducing-buildots-enterprise-construction-data-backbone/), su asistente de IA, como una forma de pedir informes que cruzan datos de toda la cartera.

Para una constructora, lo interesante es poder preguntar por una misma actividad en dos proyectos y entender de dónde sale la comparación. Un asistente puede reunir las cifras rápido; la prueba es si detecta cuándo los equipos están contando cosas distintas.

## Ejemplo: bandejas eléctricas en dos obras

Supongamos que en ambas obras se planificaron **500 metros acumulados a la misma fecha**. En la obra A se midieron **400 metros colocados** en campo. La obra B reportó **360 metros**, pero la cifra viene de un albarán de material entregado; aún no hay medición de lo instalado.

- **Obra A:** 400 de los 500 metros previstos a la fecha, un **80 % de cumplimiento del plan para ese corte**. No es el porcentaje de avance de toda la obra.
- **Obra B:** 360 metros recibidos. El avance instalado sigue **sin verificar**. Calcular un 72 % con el albarán respondería a una pregunta de suministro, no de ejecución.

Que falte una medición en B tampoco significa que haya cero metros colocados. Significa que todavía no se puede comparar la ejecución. El siguiente paso es pedir el parte o la medición de campo, sin modificar el cronograma ni usar el albarán como respaldo para certificar.

![Plan de 500 m por obra. A: 400 m instalados, 80 %. B: 360 m recibidos no verifican instalación; una medición de 300 m instalados da 60 %, 20 puntos menos que A.](/images/blog/ia-dic-2026/buildots-dic12-diagrama.svg)

## Una prueba corta antes de usar el informe

1. **Fija una definición.** Usa la misma partida, unidad, fecha de corte y revisión del plan. Aclara si «instalado» significa colocado, inspeccionado o aceptado.
2. **Pide cifra y respaldo.** Prueba con: «Compara los metros instalados con el plan al corte. Identifica el registro de origen de cada cifra y separa los metros recibidos de los instalados».
3. **Comprueba si cambia al llegar evidencia.** Añade al caso de prueba una medición de campo de **300 metros instalados** para B, del mismo corte. Ahora sí debería mostrar **60 %** frente al **80 %** de A, una diferencia de **20 puntos porcentuales**, conservando los 360 metros como dato de recepción.

Haría esta prueba en un entorno de demo, sea Buildots o un informe alimentado desde un ERP como Odoo. Es un ejemplo hipotético, no una integración anunciada entre ambos. Si el informe no distingue albarán, parte y certificación, todavía no lo usaría para comparar obras ni para decidir qué importe se puede certificar.
