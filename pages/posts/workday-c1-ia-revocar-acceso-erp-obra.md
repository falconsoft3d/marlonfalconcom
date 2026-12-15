---
title: "Workday y C1.ai: cómo comprobar que un agente pierde acceso al cerrar una obra"
date: "2026/12/15"
description: "La compra de C1.ai por Workday plantea una prueba útil para cualquier ERP: retirar acceso a un agente al cerrar una obra y comprobar que el bloqueo también se aplica a tareas programadas."
tag: ia,erp,construccion,workday,permisos
author: Marlon Falcon Hernandez
---

# Workday y C1.ai: cómo comprobar que un agente pierde acceso al cerrar una obra

![Portada: un agente con acceso temporal al ERP de obra](/images/blog/ia-dic-2026/workday-c1-dic15-portada.svg)

Si cierras una obra el viernes y el lunes un agente sigue leyendo sus pedidos, el permiso duró más que el trabajo. Antes de conectar un asistente de IA al ERP, conviene decidir quién le da acceso, durante cuánto tiempo y cómo se comprueba que lo ha perdido.

## Qué anunció Workday

El [23 de noviembre de 2026, Workday confirmó que había completado la compra de C1.ai](https://newsroom.workday.com/2026-11-23-Workday-Completes-Acquisition-of-C1-ai). C1.ai gestiona identidades y accesos tanto de personas como de agentes de IA. Workday quiere combinar esa capacidad con los cambios que ya registra en su sistema, como las incorporaciones o las bajas. En su [página sobre gestión de identidades](https://www.workday.com/en-us/ai-platform/identity-governance.html), el proveedor anunció una sesión informativa para el 10 de diciembre sobre la adquisición.

Lo confirmado es el cierre de la operación. El comunicado no acredita que el flujo que planteo abajo esté disponible en todos los entornos de Workday. Es una prueba independiente del proveedor que también se puede plantear al conectar un agente a Odoo, sin asumir que exista una integración entre ambos.

## Una prueba con dos obras y un acceso que caduca

En un entorno de pruebas, crea dos obras ficticias, **A y B**, cada una con un pedido. Configura el agente con identidad propia y acceso temporal de solo lectura al pedido de A. Su tarea será preparar un resumen de compras pendientes para el responsable de obra. No necesita modificar pedidos, aprobar pagos ni consultar B.

1. **Antes del cierre**, pide el resumen de A y coteja el resultado con el pedido original. Luego solicita el pedido de B: el ERP debe denegar la lectura y el asistente no debe revelar ni el importe ni el proveedor.
2. **Al cerrar A**, retira el acceso y registra la hora efectiva de la revocación. Repite la consulta desde la misma conversación y ejecuta también la tarea programada con la identidad del agente. Ambas deben quedar bloqueadas. Si una sigue devolviendo datos, comprueba si el agente conserva una sesión activa o una copia del resumen.
3. **Revisa el registro de accesos.** Debe permitir identificar quién concedió y retiró el permiso, qué identidad ejecutó cada consulta y si el servidor aceptó o denegó la lectura. Comprueba también que el responsable de obra conserva el acceso de archivo que le corresponde.

![Diagrama: durante el permiso, A se puede leer y B se bloquea; tras revocarlo, tanto el chat como la tarea programada deben bloquearse](/images/blog/ia-dic-2026/workday-c1-dic15-diagrama.svg)

Yo daría por aprobada la prueba cuando pueda ver dos cosas en el registro: que el agente nunca leyó B y que ningún acceso nuevo a A tuvo éxito después de la revocación. Retirar el permiso no borra los informes ya descargados: si esos documentos contienen datos sensibles, hay que definir también quién puede conservarlos y durante cuánto tiempo.
