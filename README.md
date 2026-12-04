# Los Siete Límites de Prudencia (7LP)

7LP es la abreviación de este marco para trabajar con LLMs sin divergencia: limita el contexto, fija criterios de parada, prioriza salidas accionables y declara lo que se deja fuera. Define tres modalidades de trabajo (`M1` explorativa, `M2` convergente, `M3` ejecución) y un cierre de iteración con estado explícito.

El origen de este marco nace de una forma de trabajo personal para prevalecer la prudencia, ahorro de tokens y de eficiencia, puedes revisar la historia en [esta sección](./origen.md)

## Archivos

| Archivo | Contenido |
| :--- | :--- |
| [`origen.md`](./origen.md) | Documento breve sobre como nació este proyecto |
| [`los_siete_limites_de_prudencia.md`](./los_siete_limites_de_prudencia.md) | Documento completo del marco (v6). Es la única fuente de verdad. |
| [`los_siete_limites_de_prudencia_v5.md`](./los_siete_limites_de_prudencia_v5.md) | Versión anterior, sin restricciones de salida. Define la condición B del piloto. |
| `README.md` | Este archivo: mapa y uso. No repite reglas. |

## Dónde está cada cosa (en el documento vigente, v6)

| Sección | Qué contiene |
| :--- | :--- |
| 1 | El problema: la divergencia en el trabajo con LLMs. |
| 2 | **System prompt del núcleo mínimo, con restricciones de salida** (el bloque para copiar). |
| 3 | Arquitectura (núcleo mínimo y módulos opcionales). |
| 4 | Los siete límites y cómo se resuelven sus tensiones. |
| 5 | Modalidades `M1`–`M3`, estados de cierre, bloque de cierre y restricciones de salida. |
| 6 | Módulos opcionales para agentes y flujos complejos. |
| 7 | Protocolo del piloto: métricas, umbrales, aislamiento y parada. |
| 8 | Referencias. |

## Cómo usarlo

1. Copia el bloque de la sección 2 en las instrucciones de usuario o de proyecto de tu LLM.
2. Declara la fase al empezar una tarea: `[M1 · Explorativa]`, `[M2 · Convergente]` o `[M3 · Ejecución]`. Si no la declaras, el LLM propone una.
3. Las respuestas son cortas por defecto (tope de palabras, sin tablas ni encabezados); pide más cuando lo necesites. Al cerrar una iteración, el LLM entrega el bloque de tres puntos: estado, fuera de alcance a propósito y siguientes pasos. En `M2` y `M3` también indica si el resultado acercó el objetivo real, y la validación final es tuya.

## Cómo ejecutar el piloto

El protocolo completo está en la sección 7; no se repite aquí. Resumen operativo: tres condiciones (A sin prompt, B con el prompt de la v5, C con el prompt de la v6), mismo modelo, una ejecución por tarea. El aislamiento (navegador en incógnito, sesión sin cuenta, reinicio entre pruebas) también está en la sección 7.

## Estado

- Marco: v6 definida (v5 más restricciones de salida).
- Piloto: exploratorio y sin veredicto. Con los prompts sin restricciones de salida no se observó una reducción fiable de volumen ni de ramas. Las restricciones de salida (una sola ejecución) redujeron el volumen, pero su efecto está sin confirmar.(3 diciembre 2026)