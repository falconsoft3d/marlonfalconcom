---
title: "Procore retira Magpie 1.1 y 2.0: cómo comprobar tus agentes personalizados"
date: 2026/12/10
description: "Procore anunció el cambio automático a Magpie 3.0 para agentes que aún usan 1.1 o 2.0. Una prueba con partes diarios ayuda a detectar qué cambió."
tag: ia, construccion, procore, agentes, control-de-obra
author: Marlon Falcon Hernandez
---

# Procore retira Magpie 1.1 y 2.0: cómo comprobar tus agentes personalizados

![Dos partes de obra: 42 metros firmados frente a 55 metros en borrador](/images/blog/ia-dic-2026/procore-magpie-dic10-portada.svg)

## Qué cambia el 10 de diciembre

El [aviso de Procore del 8 de diciembre](https://support.procore.com/product-releases/weekly-release-notes/december-2026) fija el 10 de diciembre de 2026 para retirar Magpie 1.1 y 2.0. Son versiones del motor de IA de Procore y Datagrid. Según el aviso, los agentes personalizados que todavía usen alguna de esas dos versiones pasarán automáticamente a Magpie 3.0. Los que ya usan 2.5 o 3.0 no cambian por esta retirada. Lo primero, por tanto, es mirar la versión configurada, no asumir que hay que migrar todos los agentes.

La [guía de actualización de Procore](https://support.procore.com/products/online/procore-ai/tutorials/upgrade-agents-to-a-new-magpie-version) explica dos cambios en la configuración de 3.0: las tres secciones de instrucciones se sustituyen por un único campo y la selección de modelo pasa a ser un nivel de esfuerzo. Procore indica que los niveles más altos pueden tardar más y consumir más créditos. Yo comprobaría primero que se conservan las reglas de negocio, antes de ajustar el esfuerzo.

## Un parte diario que no debe inventar el avance

Imaginemos un agente personalizado que prepara un resumen diario de avance para la jefatura de obra. Hay tres registros de prueba: un parte firmado que confirma 42 metros de canalización; un borrador posterior que dice 55; y un parte de otro frente que no indica ninguna cantidad. El resultado esperado no es un resumen más elegante: son **42 metros confirmados, 55 pendientes de validar y ninguna cifra inventada** para el otro frente.

![Con los mismos partes y la misma pregunta, se revisan el estado, la cifra y el enlace antes de aprobar el resultado](/images/blog/ia-dic-2026/procore-magpie-dic10-diagrama.svg)

Si el agente presenta 55 como ejecutados solo porque el borrador es más reciente, cambiaría la instrucción: «Usa únicamente partes firmados para calcular avance confirmado. Si difieren de un borrador, muestra la diferencia por separado y enlaza ambos». Luego repetiría la prueba sin cambiar a la vez los registros ni el nivel de esfuerzo.

## Qué dejar verificado

Guardaría, por cada agente relevante, la versión, las instrucciones vigentes, tres o cuatro casos de referencia y el resultado esperado. Si ya no puedes ejecutar la versión antigua, compara la nueva salida con resultados aprobados que tengas guardados, o con una revisión manual. Mediría errores de clasificación y tiempo de revisión. Hasta que el agente distinga bien entre borrador y confirmación, no usaría su salida para certificar avance ni actualizar el ERP.

El cambio automático ahorra tocar la configuración de cada agente. No sustituye una prueba con datos cuya respuesta ya conoces.
