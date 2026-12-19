---
title: "Mendix y la IA: qué revisar antes de llevar a producción una app de recepción de obra"
date: 2026/12/19
description: "La beta de Mendix permite modificar aplicaciones con agentes de IA sin abrir Studio Pro. Una prueba de recepción muestra qué revisar antes de conectar una app al ERP."
tag: ia, mendix, erp, construccion, recepcion-de-materiales
author: Marlon Falcon Hernandez
---

# Mendix y la IA: qué revisar antes de llevar a producción una app de recepción de obra

![Un albarán de obra pasa por una revisión antes de llegar al ERP](/images/blog/ia-dic-2026/mendix-dic19-portada.svg)

Un camión llega con 64 sacos, pero en el albarán figuran 80. La persona que recibe la carga quiere anotar la diferencia desde el móvil. Compras, en cambio, necesita que el ERP muestre solo los 64 que realmente llegaron. Generar la pantalla con IA puede ser rápido. Lo difícil es acordar qué hace esa pantalla con las dos cifras y comprobar que la aplicación respeta esa decisión.

El 15 de diciembre de 2026, [Siemens anunció el desarrollo sin interfaz visual en Mendix](https://news.siemens.com/en-us/siemens-mendix-headless/). Según el comunicado, la beta pública de Mendix CLI comenzó el 18 de diciembre y la disponibilidad general está prevista para el primer trimestre de 2027. La novedad permite a los equipos trabajar con agentes de programación sin abrir Studio Pro. Los cambios se hacen sobre el mismo modelo de aplicación que luego se puede inspeccionar en el entorno visual de Mendix. Eso facilita la revisión, pero no sustituye la comprobación de la lógica que necesita la obra.

## Qué le pediría al agente

En una prueba ficticia, le pediría una pantalla que conserve tres datos distintos: cantidad pedida, cantidad que indica el albarán y cantidad contada en obra. La propuesta se quedaría en una rama de pruebas, sin conexión al ERP de producción. Antes de revisar la interfaz, el responsable de almacén y el de compras acordarían qué cantidad se da por recibida y cómo se documenta la diferencia. En este ejemplo, una discrepancia deja el parte pendiente de revisión; la aplicación no modifica existencias por sí sola.

Usaría un pedido de 100 sacos. El albarán dice 80 y el recuento da 64. La pantalla debe conservar los tres números y mostrar dos diferencias: **16 sacos respecto al albarán** y **36 todavía pendientes del pedido**, si se aprueban los 64 contados. Probaría también un caso sin discrepancia y otro sin recuento: un campo vacío no equivale a cero ni autoriza a tomar la cifra del albarán como cierta.

![Pedido de 100, albarán de 80 y recuento de 64; revisión antes de registrar la recepción](/images/blog/ia-dic-2026/mendix-dic19-diagrama.svg)

## Cuándo lo daría por bueno

Abriría en Studio Pro el modelo modificado para que el equipo vea de dónde salen las dos diferencias y qué sucede al guardar el parte. Guardaría los tres resultados esperados junto con la versión revisada y el nombre de quien valida el proceso. Así, cuando un agente vuelva a tocar la aplicación, se pueden repetir las mismas pruebas en vez de comparar pantallas a ojo.

Si las recepciones se llevan en Odoo u otro ERP, probaría primero el traspaso en un entorno de ensayo y cotejaría el parte con la recepción de destino. El anuncio de Siemens no acredita una integración directa con Odoo. Mi criterio para avanzar sería sencillo: si no podemos explicar por qué llegaron 64 sacos al registro y qué pasó con los otros 36, la app todavía no está lista.
