# MedicIA: registros de asistencia de IA para la reentrega

**Alcance:** documentación de respaldo para las OBS-17 y OBS-87. Se distinguen las transcripciones publicadas, los resúmenes, las instrucciones del harness y los extractos textuales conservados durante la corrección. Los extractos de este archivo no son conversaciones completas ni constancias de validación por parte de los integrantes.

## Registros disponibles en repositorios

- [Carpeta `docs/ia` de MedicIA, revisión `4a647df`](https://github.com/GMGonzaloMata/MedicIA/tree/4a647df196837aa34277f74964ddd5d4cfdd2667/docs/ia). Incluye las sesiones de desarrollo conservadas por Gonzalo Mata y los resúmenes retrospectivos de Luciano Aquino.
- [Codex, 16/11/2026: paquete de EchoNext-Mini](https://github.com/GMGonzaloMata/MedicIA/blob/4a647df196837aa34277f74964ddd5d4cfdd2667/docs/ia/2026-11-16_codex_29a2d1ce.md) y [Claude Code, 29/11/2026: planificación de SHD para PDF](https://github.com/GMGonzaloMata/MedicIA/blob/4a647df196837aa34277f74964ddd5d4cfdd2667/docs/ia/2026-11-29_claude-code_ab50aab5.md). Ambos archivos son transcripciones depuradas.
- [ChatGPT, 20/11/2026: interpretación de FEVI y E022](https://github.com/GMGonzaloMata/MedicIA/blob/4a647df196837aa34277f74964ddd5d4cfdd2667/docs/ia/2026-11-20_chatgpt_aquino-fevi.md) y [ChatGPT, 21/11/2026: cuadernos y comparativa SHD](https://github.com/GMGonzaloMata/MedicIA/blob/4a647df196837aa34277f74964ddd5d4cfdd2667/docs/ia/2026-11-21_chatgpt_aquino-cardiopatia-estructural.md). Ambos archivos son resúmenes retrospectivos, no transcripciones.
- [Harness de corrección del informe, revisión `d9668f5`](https://github.com/luchoaquinopla/harness-doc/tree/d9668f5d18c4901dda372cdfc5beb9b2abc28a07), con las instrucciones del orquestador, el redactor, el revisor y [el caso de aplicación de la OBS-61](https://github.com/luchoaquinopla/harness-doc/blob/d9668f5d18c4901dda372cdfc5beb9b2abc28a07/OBS-61.md). Este material acredita el procedimiento de revisión, no una conversación individual.

El `README.md` de `docs/ia` menciona como enlazado un proyecto privado de ChatGPT. La copia actual del AE4 no lo incluye porque el acceso a las conversaciones sin sesión no quedó comprobado. Los enlaces anteriores identifican directamente los archivos de respaldo.

## Extractos textuales de la corrección del AE4

Origen: intercambios de reentrega de Luciano Aquino con Codex, en el entorno del harness de corrección documental. Las respuestas se identifican como extractos del asistente y no se atribuyen a los integrantes.

### OBS-21. Corrección de la tabla 5.4

**Pedido textual del usuario**

> okey ahora revisa la OBS 21, y fijate de corregir la tabla nomas pq ya esta solucionado eso en el codigo

**Fragmento textual de la respuesta del asistente**

> Verifiqué que la tabla quedó legible en la **página 88** del PDF y que no cambió la paginación. No toqué el código ni la matriz de respuesta.

**Artefacto donde se puede cotejar el resultado:** AE4, tabla 5.4, p. 88; [registro L20 de MedicIA](https://github.com/GMGonzaloMata/MedicIA/blob/4a647df196837aa34277f74964ddd5d4cfdd2667/odd/tasks/global-quality.md#L56-L58).

### OBS-87. Declaración de uso de IA

**Pedido textual del usuario**

> hagamos eso, para eso quiero que revises si esta tanto el harness de medicIA y el harness de correccion que usamos, para completar mucho mas el uso de IA

**Fragmento textual de la respuesta del asistente**

> Actualicé la **Declaración de uso de IA del AE4** y verifiqué cómo quedó en las **pp. 189–192 del PDF**. Ahora distingue los dos harnesses y qué evidencia respalda cada uno:

**Artefacto donde se puede cotejar el resultado:** Declaración de uso de IA del AE4; pp. 189–192 en la exportación de aquella revisión. En la exportación cotejada después de actualizar el índice, corresponde a pp. 191–194.

### Cotejo del índice y las listas

**Pedido textual del usuario**

> okey corregi las 23 entradas y verifica que el indice y las listas queden bien en el PDF y decime si nosotros podemos corregir la OBS 17 sin depende de gonzalo

**Fragmento textual de la respuesta del asistente**

> Corregí las **23 entradas** de los anexos A, E y G. La primera exportación mostró **4 referencias más** desplazadas por cambios en el documento, así que también las ajusté. En el **PDF final de 258 páginas**, cotejé las **237 entradas del índice y las listas**: todas coinciden con los folios impresos.

**Artefacto donde se puede cotejar el resultado:** Exportación `AE4-MedicIA-indice-listas-verificacion-final.pdf`, pp. 4–15. El recuento corresponde a esa exportación.

## Cobertura y publicación

El material acredita los intercambios identificados y las fuentes versionadas citadas. La conservación parcial de los registros no permite reconstruir todas las instrucciones de las etapas anteriores ni atribuir una verificación humana que no conste. Si se requiere un registro original que no se conserva, corresponde indicar la ausencia y consultar si la cátedra admite evidencia alternativa.

Se publica este registro como complemento de la declaración de uso de IA del AE4. Las referencias se fijan a revisiones identificables; el acceso a este archivo no implica acceso a los intercambios de las etapas no conservadas ni al proyecto privado.
