---
title: "SAP y Pigment: cómo evitar que dos obras planifiquen la misma cuadrilla"
date: "2026/12/25"
description: "SAP negocia adquirir Pigment para conectar la planificación empresarial con la IA. Un caso práctico muestra cómo detectar excesos de capacidad entre varios proyectos de construcción."
tag: ia,erp,sap,pigment,construccion,planificacion
author: Marlon Falcon Hernandez
---

# SAP y Pigment: cómo evitar que dos obras planifiquen la misma cuadrilla

![Portada: dos obras compiten por 400 horas de una misma cuadrilla](/images/blog/ia-dic-2026/sap-pigment-dic25-portada.svg)

Cuando cada jefe de obra planifica sus recursos en una hoja independiente, es posible que todos los proyectos parezcan viables y que, al consolidarlos, descubramos que la empresa no tiene capacidad para ejecutarlos. La inteligencia artificial puede ayudar a encontrar estas inconsistencias, siempre que trabaje sobre una visión común de los datos.

## Qué han anunciado SAP y Pigment

El [22 de diciembre de 2026, SAP anunció negociaciones exclusivas para adquirir Pigment](https://news.sap.com/2026/12/sap-to-acquire-pigment-deliver-autonomous-enterprise-planning/), una plataforma de planificación empresarial con IA. La operación todavía está sujeta a consultas y aprobaciones; las empresas prevén que pueda cerrarse en el primer semestre de 2027, si se cumplen las condiciones.

El objetivo anunciado es relacionar la planificación financiera, las compras, los recursos humanos, las ventas y la cadena de suministro con los datos operativos y los agentes de SAP. En su [comunicado del mismo día](https://www.pigment.com/blog/pigment-joining-forces-with-sap-to-power-autonomous-planning), Pigment explica que ambas compañías seguirán funcionando por separado hasta el cierre. La conexión futura con el entorno de SAP es una intención anunciada, no una integración que deba darse por implantada en todos los ERP.

## Ejemplo: una empresa con dos obras y una cuadrilla compartida

Utilicemos un ejemplo ficticio para una misma semana. La cuadrilla eléctrica dispone de 400 horas productivas. Las obras A y B han planificado 260 y 220 horas respectivamente. La demanda conjunta es de 480 horas: faltan 80 horas, aunque por separado ninguna obra supera las 400 disponibles.

| Concepto | Horas |
| --- | ---: |
| Obra A | 260 |
| Obra B | 220 |
| Total requerido | 480 |
| Capacidad disponible | 400 |
| Déficit | 80 |

Si damos prioridad a las 260 horas de A, quedan 140 horas internas para B, que necesita 220. El responsable podría evaluar al menos dos opciones:

- Contratar 80 horas externas para B. A una tarifa ficticia de 30 euros/hora, supone 2.400 euros de contratación adicional, antes de impuestos y otros costes. Hay que confirmar la disponibilidad y comparar con lo previsto en el presupuesto.
- Trasladar 80 horas de B a otra semana, si allí existe capacidad y el plazo contractual lo permite.

![Diagrama: 480 horas requeridas frente a 400 disponibles, con dos alternativas para las 80 restantes](/images/blog/ia-dic-2026/sap-pigment-dic25-diagrama.svg)

La IA podría detectar la falta de capacidad, identificar las actividades afectadas y ayudar a presentar alternativas. La elección depende también de las fechas comprometidas, la cualificación de los trabajadores y el coste real.

## Cómo lo plantearía en Odoo y BIM 2.0

Relacionaría los recursos previstos en cada obra con un calendario común de empleados o cuadrillas. Cada asignación tendría proyecto, semana, especialidad, horas y estado. El motor de cálculo consolidaría las horas por recurso, evitando contabilizar dos veces una misma asignación.

Las propuestas de la IA quedarían separadas del plan aprobado. Una alternativa de contratación no crearía una orden de compra confirmada hasta que el responsable de obra y compras la validaran.

Esta es una propuesta de diseño para un ERP de construcción, no una afirmación de que Pigment ya se integre con BIM 2.0.

## Una prueba de aceptación

En una base de pruebas cargaría los dos proyectos ficticios y comprobaría que el sistema detecta 80 horas de déficit. Si se reduce la demanda de B a 140 horas, la alerta debe desaparecer. Si se cambia únicamente el centro de coste de una asignación, la capacidad total no debería variar.

El valor de la planificación asistida por IA está en ayudar a decidir con datos que se puedan comprobar, antes de comprometer recursos que la empresa no tiene disponibles.
