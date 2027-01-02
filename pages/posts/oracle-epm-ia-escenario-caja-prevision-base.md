---
title: "Oracle EPM: cómo probar un escenario de caja con IA sin tocar la previsión base"
date: 2026/12/09
description: "Las nuevas funciones de Strategic Modeling permiten analizar escenarios financieros y preparar alternativas para aprobación. Un ejemplo de obra muestra cómo validar el resultado."
tag: ia, erp, oracle, epm, construccion
author: Marlon Falcon Hernandez
---

# Oracle EPM: cómo probar un escenario de caja con IA sin tocar la previsión base

![El cobro previsto de 120.000 euros se desplaza de marzo a abril en el escenario](/images/blog/ia-dic-2026/oracle-epm-dic09-portada.svg)

## Qué incorpora Oracle

La actualización de noviembre de 2026 de [Oracle Fusion Cloud EPM](https://docs.oracle.com/en/cloud/saas/readiness/epm/2026/epm-nov26/26nov-epm-wn-f52298.htm) documenta nuevas funciones de IA para Strategic Modeling en Planning. Permiten explorar modelos existentes, comparar resultados y examinar qué cuentas o fórmulas explican una diferencia. También pueden preparar una propuesta y, tras su aprobación, crear un escenario nuevo que herede del original, aplicar los cambios aprobados y verificar el cálculo. Oracle indica que estas funciones no sirven para modificar escenarios existentes ni para crear modelos desde cero.

Es distinto de pedirle a un asistente que lea una cifra del ERP: aquí se trata de ensayar qué pasaría si cambia un supuesto. Oracle programó para el 9 de diciembre una [sesión sobre configuración de asistentes EPM en AI Agent Studio](https://www.oracle.com/developer/day-one-and-beyond/fusion-erp-epm/). Una sesión de formación no significa que la función esté activada en todas las cuentas: la [guía de Oracle](https://docs.oracle.com/en/cloud/saas/enterprise-performance-management-common/cgsad/using_ai_agents_for_cloud_epm.html) detalla qué clientes pueden acceder y cómo se configuran los asistentes.

## Ejemplo: una certificación se cobra un mes más tarde

Supongamos que en una obra la previsión incluye el cobro de una certificación de 120.000 euros en marzo. El cliente avisa de que podría pagar en abril, pero hay un vencimiento de 80.000 euros a proveedores en marzo. La pregunta útil no es «¿cuál es el beneficio de la obra?», sino «¿cómo queda la caja de marzo si movemos solo este cobro, dejando intactos los vencimientos?».

![En la base, marzo incluye cobro de 120.000 euros y pago de 80.000; en el escenario el cobro pasa a abril y el pago queda en marzo](/images/blog/ia-dic-2026/oracle-epm-dic09-diagrama.svg)

*Ejemplo ficticio: marzo tiene 120.000 euros menos de caja que en la previsión base, no necesariamente un saldo negativo.*

Si ese fuera el único cambio, la caja al cierre de marzo sería 120.000 euros menor que en la previsión base. Que quede negativa depende del saldo inicial y del resto de cobros y pagos. La certificación y la fecha del proveedor no cambian en el ERP por hacer este ejercicio.

## Qué comprobar en el piloto

1. **Conciliar la base.** Usar vencimientos contrastados, no solo fechas de factura. Dejar claro qué cobros están confirmados y cuáles son estimaciones.
2. **Cambiar una sola variable.** Revisar obra, importe y meses antes de aprobar el escenario. Así es más fácil explicar por qué cambia el saldo.
3. **Comparar contra un cálculo manual.** Comprobar el total de marzo, el desplazamiento a abril y que la previsión original siga intacta.

El piloto merece ampliarse si Finanzas puede reproducir el resultado y explicar la diferencia sin rehacer el trabajo. Si la fecha de cobro no se puede rastrear hasta su origen, primero arreglaría ese dato: un escenario calculado más rápido no compensa una previsión mal alimentada.
