---
title: "NetSuite: cómo elegir el movimiento correcto cuando dos pagos tienen el mismo importe"
date: "2027/01/02"
description: "La conciliación asistida por IA de NetSuite ayuda a resolver coincidencias ambiguas. Un ejemplo explica por qué el importe y la fecha no bastan para identificar el pago de una obra."
tag: ia,erp,odoo,contabilidad,conciliacion,construccion
author: Marlon Falcon Hernandez
---

# NetSuite: cómo elegir el movimiento correcto cuando dos pagos tienen el mismo importe

![Portada: un movimiento bancario con dos pagos candidatos del mismo importe y una revisión de las referencias](/images/blog/ia-ene-2027/netsuite-ene02-portada.svg)

Al conciliar un extracto bancario, es habitual encontrar movimientos con el mismo importe y fechas próximas. En una constructora que paga a varios proveedores, esto puede suceder con dos servicios contratados por el mismo precio. Si el ERP identifica el pago equivocado, la conciliación puede parecer correcta en total y, sin embargo, dejar un saldo incorrecto por proveedor o por obra.

## Qué aporta la IA en NetSuite

La [comunidad oficial de NetSuite destacó la conciliación asistida por IA en su resumen del 16 al 22 de diciembre de 2026](https://community.oracle.com/netsuite/english/discussion/4517290/nsc-weekly-buzz-whats-worth-exploring-december-16-22-2026). No se trata de un lanzamiento de enero, sino de una aplicación práctica de una función ya documentada.

En [Enriched Bank Data](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_0305111754.html), NetSuite aplica primero las reglas de conciliación. Cuando persisten varias coincidencias posibles por el mismo importe, la IA puede extraer información sobre la entidad a partir del extracto. El proceso considera el importe exacto, la similitud del nombre o concepto y una fecha contable comprendida en los siete días anteriores al movimiento bancario, incluida la misma fecha.

Por otra parte, el [Transaction Matching Assistant](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_40170235282.html) recomienda una opción entre los candidatos restantes. La documentación aclara que está limitado a cuentas elegibles de NetSuite Next, trabaja con coincidencias individuales y no crea transacciones ni confirma automáticamente las recomendaciones del asistente.

## Ejemplo: dos pagos de 2.400 euros

Supongamos que el extracto de una empresa ficticia contiene un cargo de 2.400 euros el 28 de diciembre, con concepto «TRF PROV A17 OC-41». En el ERP existen dos pagos contabilizados todavía sin conciliar:

| Pago | Proveedor | Fecha | Importe |
| --- | --- | --- | ---: |
| P-101 | A17, referencia OC-41 | 26/12 | 2.400 € |
| P-102 | B28, referencia OC-52 | 26/12 | 2.400 € |

Por importe y fecha, cualquiera de los dos podría coincidir. La referencia OC-41 y el beneficiario A17 apuntan al primero. El segundo debe permanecer pendiente de conciliación. Antes de validar, administración comprobaría la información bancaria original y el vínculo del pago con su documento.

![Diagrama: el cargo de 2.400 euros coincide por importe con ambos pagos, pero la referencia y el proveedor orientan la conciliación hacia P-101](/images/blog/ia-ene-2027/netsuite-ene02-diagrama.svg)

## Cómo lo plantearía en Odoo y BIM 2.0

Usaría el extracto original, las referencias de pago, el beneficiario, la cuenta bancaria, la moneda y los documentos que originaron cada pago. La IA ayudaría a interpretar conceptos poco estructurados; las reglas contables establecerían qué movimientos son candidatos válidos. No es una integración anunciada entre NetSuite y Odoo.

## Una prueba de aceptación

En una base de pruebas cargaría los dos pagos y el movimiento del ejemplo. El asistente debería proponer P-101 con su evidencia, sin crear otro pago. Si se elimina la referencia OC-41 y el beneficiario, no se puede distinguir de forma fiable entre los dos: la operación debe quedar pendiente de revisión.

Repetir la importación tampoco debería generar un segundo cargo ni conciliar P-102 con el mismo movimiento. Las transferencias agrupadas que cubren varios pagos requieren un flujo de revisión distinto.

El objetivo de la IA en este proceso es ofrecer una explicación verificable de la coincidencia, sin sustituir el control de los saldos contables.
