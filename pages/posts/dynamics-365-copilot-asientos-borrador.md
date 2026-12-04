---
title: "Dynamics 365 prueba la IA para preparar asientos de cierre"
date: 2026/12/04
description: "Microsoft prueba una función de Copilot que prepara asientos para revisión. Así evaluaría su utilidad en el cierre de una constructora."
tag: ia, erp, contabilidad, construccion, dynamics-365
author: Marlon Falcon Hernandez
---

# Dynamics 365 prueba la IA para preparar asientos de cierre

![Responsable financiero revisando un documento con una obra al fondo](/images/blog/ia-dic-2026/dynamics-cierre-portada.webp)

La factura del subcontratista llega en diciembre, pero el trabajo quedó certificado en noviembre. Antes de cerrar el mes hay que encontrar la certificación, comprobar qué parte sigue sin facturar e imputar el coste a la obra correcta. Lo que me interesa de la IA en este caso es si puede preparar ese trabajo sin saltarse la revisión contable.

En su [actualización del 30 de noviembre de 2026](https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2026/11/30/dynamics-365-finance-whats-new/), Microsoft explicó que una función de Copilot para preparar asientos en Dynamics 365 Finance está en **vista previa pública**. Según la compañía, puede preparar borradores para ajustes, reclasificaciones y gastos devengados cuya documentación llega tarde. El contable revisa y contabiliza el asiento. Microsoft indica que el conector de Dynamics 365 para Copilot Cowork y el servidor MCP de su ERP sí están disponibles de forma general; eso no convierte la función de asientos en una prestación disponible para todos por defecto.

## Una prueba con un cierre de obra ya revisado

Yo empezaría con un cierre anterior, donde ya sabemos qué asientos se aprobaron. Pediría al asistente que busque certificaciones de subcontrata aprobadas antes del cierre y compruebe si a esa fecha hay una factura contabilizada. Para cada caso, debería indicar la obra, el período, el importe pendiente y los documentos que sustentan el cálculo. Si no puede demostrar que una factura corresponde a esa certificación, tendría que marcarla como dudosa.

Pondría a prueba un caso sencillo: una certificación de **12.000 euros** y una factura parcial de **8.000 euros**, ambas cifras sobre la misma base y sin impuestos. Si la factura corresponde a la misma obra, al mismo alcance y ya se contabilizó en el período, quedan **4.000 euros** por evaluar. Llegar a esa diferencia no basta para decidir un asiento: el equipo contable también tiene que revisar retenciones, anticipos y posibles provisiones previas. Una factura parcial no es lo mismo que una obra con una parte pendiente de certificar.

![Certificación de 12.000 euros menos factura de 8.000: la IA propone revisar 4.000; el contable valida y decide](/images/blog/ia-dic-2026/dynamics-cierre-diagrama.svg)

*Ejemplo simplificado: ninguna propuesta de IA se contabiliza sola.*

## Qué medir antes de dar acceso de escritura

Compararía el tiempo empleado contra el proceso manual y contaría cuántos borradores se aceptan sin correcciones, cuántos requieren ajustar la obra o el importe y cuántos carecen de evidencia suficiente. Incluiría al menos un registro duplicado y un documento de otra compañía para comprobar que el asistente no los usa por error.

Este piloto se puede plantear también en otro ERP, como Odoo, si los documentos y las dimensiones analíticas están vinculados. Es una idea de implementación, no una integración anunciada por Microsoft. Empezaría con acceso de solo lectura y mantendría la contabilización fuera del alcance del asistente. Si el responsable ya puede abrir los documentos, entender el cálculo y revisar la propuesta más rápido que antes, el piloto tiene sentido.
