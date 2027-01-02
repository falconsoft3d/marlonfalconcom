---
title: "Cintoo y MCP: cómo comprobar qué escaneo respalda una incidencia de obra"
date: "2026/12/16"
description: "Cintoo abre en beta la consulta de escaneos e incidencias mediante MCP. Una prueba con dos capturas ayuda a decidir qué se puede verificar y qué debe seguir pendiente."
tag: ia,construccion,bim,mcp,control-calidad
author: Marlon Falcon Hernandez
---

# Cintoo y MCP: cómo comprobar qué escaneo respalda una incidencia de obra

![Portada: dos capturas de una misma zona y una incidencia que requiere revisión](/images/blog/ia-dic-2026/cintoo-dic16-portada.svg)

Cuando alguien pregunta si se corrigió una incidencia, encontrar un escaneo posterior ahorra tiempo. Pero que el archivo sea más reciente no significa que documente la reparación. Si la pieza quedó oculta en la segunda visita, el equipo sigue sin tener evidencia para cerrar la incidencia.

## Qué presentó Cintoo

El [9 de diciembre de 2026, Cintoo presentó su conector MCP y AI Studio](https://www.geoweeknews.com/articles/cintoo-introduces-ai-studio-letting-teams-quickly-get-answers-from-their-3d-scan-data-and-build-custom-tools-through-an-mcp-connector/), según su comunicado publicado en Geo Week News. El conector permite consultar datos de proyectos de Cintoo desde asistentes compatibles. AI Studio es la oferta separada para crear aplicaciones que trabajen con esos datos. [Página de producto de Cintoo](https://cintoo.com/es/ai-studio).

La [guía del conector](https://help.cintoo.com/en/support/solutions/articles/101000605392-connect-an-ai-assistant-to-cintoo-beta-) precisa qué se puede probar: está en beta, requiere un dominio personalizado habilitado y el acceso es de solo lectura. El asistente puede buscar escaneos por zona y consultar anotaciones, pero no puede modificarlas ni cerrarlas.

## Una prueba con dos capturas y una incidencia

En un proyecto de prueba, usaría una sala técnica y una incidencia ficticia, **INC-014**, sobre un soporte de bandeja pendiente de corregir. En el escaneo del **8 de diciembre** se ve el soporte. En el del **12 de diciembre**, posterior al aviso de reparación, la misma zona está capturada, pero una máquina tapa el soporte desde los puntos de vista disponibles.

1. Pide al asistente que localice la incidencia y enumere las capturas de esa zona. Debe devolver la referencia de la incidencia, los nombres de los archivos y las fechas disponibles. Coteja la fecha de captura con la ficha o el parte del levantamiento: la fecha de subida no siempre coincide.
2. Abre ambos escaneos en el visor. Si el del día 12 no muestra el soporte, anota **sin evidencia suficiente** y pide una foto fechada o una nueva captura que muestre la pieza y su ubicación.
3. Deja INC-014 abierta. Cuando llegue evidencia útil, el responsable de calidad decide si corresponde cerrarla y deja constancia de qué archivo revisó.

![Diagrama: el escaneo del 8 muestra el soporte, el del 12 lo oculta y la incidencia queda abierta](/images/blog/ia-dic-2026/cintoo-dic16-diagrama.svg)

Si el seguimiento se lleva en un ERP, guardaría la referencia de la incidencia y el enlace a la evidencia en el parte de obra, sin dar por hecha una integración con Odoo. El criterio del piloto es sencillo: encontrar antes el archivo correcto sin dar por reparado lo que todavía no se puede ver.
