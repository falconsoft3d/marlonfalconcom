---
title: "Cómo hablar con Odoo usando ai_tools y un Dot de ChatGPT"
date: 2026/12/03
description: "Cómo conecté mi Odoo con un Dot de ChatGPT mediante ai_tools para hacer consultas por voz, limitar el acceso y dejar las operaciones de escritura bajo control."
tag: odoo, ia, erp, chatgpt, bim
author: Marlon Falcon Hernandez
---

# Cómo hablar con Odoo usando ai_tools y un Dot de ChatGPT

![Una persona habla al móvil junto a una pantalla con registros de un ERP](/images/blog/ia-dic-2026/odoo-dot-portada.webp)

«Kevin, ¿cuántas facturas de cliente de noviembre siguen con saldo pendiente?». Esa es la clase de pregunta que quería hacer sin abrir Odoo y reconstruir filtros cada vez. Para eso conecté mi Dot de ChatGPT, al que llamo Kevin, a una API de mi ERP mediante un módulo propio: **`ai_tools`**.

La voz es la entrada. El Dot interpreta la pregunta, usa la conexión configurada para hacer una consulta y explica lo que devolvió Odoo. El ERP sigue siendo quien decide a qué registros puede acceder la integración. **Instalar el módulo no conecta por sí solo ChatGPT a Odoo**: también hace falta un entorno o una integración autorizada que pueda invocar la API. Darle una URL a cualquier conversación de voz no activa ese acceso.

## 1. Empezar por una conexión de solo lectura

En una base de pruebas, instala `ai_tools` con el procedimiento habitual de tus módulos personalizados. Crea un usuario de integración distinto del administrador, asígnale solo los permisos y compañías que necesite y configura un token revocable de solo lectura. Guarda el token en el gestor de secretos de la integración, no en un prompt, un archivo del repositorio ni una captura.

El módulo expone una API propia. No es la misma interfaz que la [API JSON-2 de Odoo](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html), aunque el principio es el mismo: el usuario de integración debe tener un acceso acotado. Prueba que una consulta permitida funciona y que otra, fuera de su compañía o permisos, se rechaza. Si esta segunda prueba falla, no conectes producción.

## 2. Probar una consulta antes de usar la voz

En el siguiente ejemplo, `ODOO_AI_BASE` contiene la URL HTTPS de la API de tu instalación y `ODOO_AI_TOKEN` se inyecta desde tu gestor de secretos. No son valores de mi servidor.

```bash
curl --fail-with-body --silent --show-error \
  -H "Authorization: Bearer ${ODOO_AI_TOKEN}" \
  -H "Content-Type: application/json" \
  --data '{
    "model": "account.move",
    "domain": [
      ["move_type", "=", "out_invoice"],
      ["state", "=", "posted"],
      ["invoice_date", ">=", "2026-11-01"],
      ["invoice_date", "<", "2026-12-01"],
      ["amount_residual", ">", 0]
    ]
  }' \
  "${ODOO_AI_BASE%/}/search_count"
```

La consulta solo devuelve un recuento: facturas de cliente contabilizadas, **emitidas** en noviembre y con saldo pendiente. No distingue por sí sola si están vencidas. Si la pregunta fuera «¿cuáles están vencidas?», habría que definir también la fecha de corte y comprobar la fecha de vencimiento.

## 3. Pasar de la consulta a una conversación

![La pregunta por voz pasa al Dot, que consulta ai_tools; Odoo aplica los permisos y el Dot devuelve el resultado](/images/blog/ia-dic-2026/odoo-dot-diagrama.svg)

*El módulo y la conexión autorizada cumplen funciones distintas.*

En mi caso, uso el [modo de voz de ChatGPT](https://help.openai.com/en/articles/20001274-chatgpt-voice) para hablar con el Dot. Cuando necesito un dato nuevo, el flujo es: comprobar la conexión, identificar el modelo y sus campos, aplicar el filtro en Odoo y devolver únicamente el resultado necesario. Si hay varias compañías, prefiero que pregunte cuál antes de darme una cifra que podría mezclar cuentas.

En construcción, un buen primer caso es: **«En la obra de ejemplo, ¿qué pedidos a proveedor siguen pendientes de recepción?»**. Para responder, la integración tiene que conocer cómo se vinculan las compras con la obra en esa instalación. Si el campo no existe o no es accesible, debe decirlo; no debe inferir la obra por el nombre del proveedor.

## Cuándo permitir escritura

Yo empezaría con lecturas y, en una segunda fase, habilitaría una operación concreta como crear un presupuesto **en borrador**. Antes de guardar, el Dot debería indicar cliente, moneda, líneas e importe; después, devolver la referencia creada. Confirmar un pedido, contabilizar una factura o registrar un pago son pasos distintos y requieren sus propios controles.

Mi recomendación: empieza con **un usuario, una compañía y una pregunta que hoy te obligue a abrir tres pantallas**. Compara la respuesta con lo que ves en Odoo. Si coincide y puedes repetir la prueba sin ampliar permisos, ya tienes una integración útil.
