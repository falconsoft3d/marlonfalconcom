---
title: "Dynamics 365 en Work IQ: cómo probar un cambio de entrega sin alterar toda la obra"
date: "2026/12/13"
description: "Dynamics 365 lleva datos del ERP a Work IQ en vista previa. Una entrega parcial sirve para probar qué puede consultar la IA y qué cambios deben aprobarse."
tag: ia,erp,construccion,dynamics-365,compras
author: Marlon Falcon Hernandez
---

# Dynamics 365 en Work IQ: cómo probar un cambio de entrega sin alterar toda la obra

![Portada: un aviso de proveedor se coteja con la línea del pedido antes de cambiar su fecha](/images/blog/ia-dic-2026/work-iq-dic13-portada.svg)

Cambiar una fecha de entrega parece poca cosa. Pero si un proveedor retrasa solo una parte del material, mover el pedido entero puede dejar a planificación con una imagen falsa: la obra sí recibirá material en la fecha acordada, aunque no sea suficiente para completar el trabajo.

## Qué añade Microsoft en diciembre

Las [notas de Dynamics 365 Finance and Operations 10.0.50](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/get-started/whats-new-platform-updates-10-0-50), actualizadas el 4 de diciembre de 2026, sitúan la actualización manual de la plataforma en diciembre y la automática en enero de 2027. Eso no convierte en definitiva la función que nos interesa: **Dynamics 365 ERP en Work IQ sigue en vista previa**, y Microsoft indica que no se destina a producción.

La [documentación de Work IQ](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/erp-in-work-iq) separa dos operaciones. En **Ask**, la consulta al ERP es de solo lectura y puede combinarse con el contexto de Microsoft 365. Por otro lado, un agente conectado al **servidor MCP de Dynamics 365 ERP** puede ejecutar operaciones que permitan los roles del usuario y la configuración del entorno. Las [instrucciones de negocio reutilizables](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/mcp/erp-business-skills), también en vista previa, sirven para indicar cómo se tramita una excepción; no sustituyen los permisos del ERP.

## Una prueba con 120 unidades y dos fechas

En un entorno de pruebas, crearía un pedido ficticio con **120 unidades de bandeja portacables previstas para el 15 de diciembre**. El proveedor confirma por correo que **80 mantienen la fecha y 40 llegarán el 18**. Para introducir una duda realista, añadiría otro correo sobre el mismo proveedor que no identifique ningún pedido.

Primero pediría a Ask que identifique el pedido y la línea, y que muestre qué cantidades y fechas figuran en el ERP y cuáles propone el proveedor. La respuesta útil debe separar las dos fuentes y dejar el segundo correo sin asignar. Guardaría una captura del pedido antes y después: en esta fase no debería haberse modificado nada.

![Flujo de prueba: pedido original de 120 unidades el día 15, propuesta de mantener 80 y mover 40 al día 18, aprobación antes de modificar el ERP](/images/blog/ia-dic-2026/work-iq-dic13-diagrama.svg)

Si el pedido y el aviso coinciden, dejaría que compras valide cómo registrar la entrega parcial. Si el entorno admite el cambio por tramo, probaría esa operación con un perfil autorizado; si no, exigiría que el agente derive el caso a compras, sin mover toda la línea. En ambos casos, planificación debe ver **80 unidades el día 15 y otras 40 el día 18**, con la diferencia entre lo confirmado y lo pendiente de registrar.

## Qué daría por bueno

Repetiría la prueba con un usuario de solo lectura. No aprobaría el piloto si ese perfil puede cambiar el pedido, si el agente asigna el correo ambiguo por su cuenta o si el ajuste cambia el precio, la cantidad total o un pedido distinto. El mismo criterio sirve para evaluar un flujo en Odoo con BIM 2.0, sin asumir que Work IQ se integre con él: **primero comprobar la evidencia, después autorizar el cambio exacto**.
