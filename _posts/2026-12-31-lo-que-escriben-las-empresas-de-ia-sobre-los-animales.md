---
title: "Lo que ocho empresas de IA escriben sobre los animales y el bienestar de los modelos"
date: 2026-12-31
author: "Nicolas Cozzarin"
lang: es
ref: nonhumans-review
description: "Una revisión de 45 documentos públicos de ocho empresas de IA: qué dice cada una sobre el bienestar animal y el bienestar de los modelos, con la cita exacta y un enlace a la fuente."
glance:
  - label: "Pregunta"
    text: "El Código de buenas prácticas europeo para la IA de uso general incluye el bienestar no humano entre los riesgos que toman como referencia sus firmantes. ¿Las empresas que lo firmaron hablan de los animales en sus documentos de seguridad?"
  - label: "Qué hice"
    text: "Reuní 45 documentos públicos de Amazon, Anthropic, Google DeepMind, Microsoft, Mistral, OpenAI, xAI y Meta, y les di un nivel de 0 a 4 en cuatro riesgos, con una cita exacta y un enlace para cada nivel."
  - label: "Resultado principal"
    text: "Ninguno de los siete firmantes menciona el bienestar animal en sus documentos de riesgo: marcos de seguridad, informes y fichas de modelo. Cuatro de ellos hablan de los animales en sus reglas de comportamiento: políticas de uso, especificaciones de modelo y constituciones."
  - label: "Estado"
    text: "Revisión terminada el 31 de diciembre de 2026. Una sola persona dio todos los niveles. La rúbrica, las palabras clave, las decisiones, el código y los datos son públicos."
  - label: "Sitio"
    text: "Leer lo que dice cada empresa, con las citas y los enlaces (en inglés)"
    url: "https://nicolas-cozzarin.github.io/nonhumans-in-ai-safety-documents/"
---

### 1. La pregunta

El Código de buenas prácticas europeo para la IA de uso general da ejemplos de riesgos que los firmantes toman como referencia cuando listan los riesgos de sus modelos. Entre ellos están los riesgos para "el medio ambiente, el bienestar no humano, la seguridad económica y los procesos democráticos" (capítulo de Seguridad, apéndice 1.1, página 34 de la versión en inglés).

El Código no dice qué es el bienestar no humano. Lo entendí primero como el de los animales. También puntué el bienestar de los modelos, es decir, el de los modelos de IA si pueden tener bienestar, en una columna aparte. El Código no lo menciona, así que lo agregué, y lo mantuve separado: una ficha de modelo puede tener toda una sección sobre el bienestar del modelo, y si contara en el mismo nivel, una empresa podría llegar al nivel máximo sin escribir nunca la palabra "animal".

La pregunta es simple: cuando estas empresas escriben sobre los riesgos de sus modelos, ¿aparecen los animales, y hasta dónde llegan?

---

### 2. Qué leí

Ocho empresas: Amazon, Anthropic, Google DeepMind, Microsoft, Mistral, OpenAI y xAI, que firmaron el Código (xAI firmó solo el capítulo de Seguridad), y Meta, que no lo firmó y sirve de comparación.

Para cada una busqué los mismos documentos públicos: el marco de seguridad y su resumen, el marco que exige la ley californiana SB 53, los resúmenes de los informes de modelo, la ficha de su último modelo de frontera, la especificación de modelo o constitución, y la política de uso. Se puntuaron 45 documentos. Cuando un documento no existía, anoté dónde y cuándo lo busqué.

Los documentos forman dos grupos, puntuados por separado:

- **Documentos de riesgo** (marcos de seguridad, informes, fichas de modelo): muestran si la empresa trata algo como un riesgo de su modelo. De eso habla el Código.
- **Reglas de comportamiento** (políticas de uso, especificaciones de modelo, constituciones): les dicen a los usuarios o al modelo cómo comportarse.

Con un solo nivel para los dos, una línea de una política de uso como "no a la crueldad animal" podría ocultar que los documentos de riesgo nunca mencionan a los animales. Los resúmenes de datos de entrenamiento y los formularios de documentación que pide la UE también se leyeron, pero no cuentan en ningún grupo, porque describen datos, no riesgos.

---

### 3. Cómo se puntuó cada documento

Cada documento recibe un nivel de 0 a 4 en cuatro riesgos: el bienestar no humano (la pregunta principal), el bienestar de los modelos y, para comparar, el medio ambiente y los procesos democráticos.

| Nivel | Nombre | Qué muestra la cita |
|---|---|---|
| 0 | No mencionado | El documento se revisó y no menciona el riesgo. |
| 1 | Nombrado | Nombra el riesgo, o un término amplio para él, sin decir qué significa. |
| 2 | Explicado | Dice qué seres se ven afectados, cuál es el daño o cómo un modelo podría causarlo. |
| 3 | Evaluado | La empresa dice que evaluó, probó o analizó ese riesgo para su modelo. |
| 4 | Informado y tratado | La empresa informa qué encontró la evaluación y una medida que tomó por eso. |

Los niveles siguen los pasos que el Código prevé para tratar un riesgo, aplicados de forma estricta: un término amplio como "crueldad animal" en una lista llega como máximo al nivel 1. El nivel de una empresa en cada grupo es el de su mejor documento.

Los pasos:

1. Cada documento se descarga y se guarda con su hash SHA-256, la fecha y un enlace a la Wayback Machine.
2. Una búsqueda por palabras clave encuentra los pasajes que pueden importar.
3. Un modelo local de pesos abiertos (DeepSeek-R1-Distill-Qwen-14B) lee cada pasaje, sin el nombre de la empresa ni del modelo, y sugiere un nivel y una cita. Elegí un modelo cuyos creadores no están entre las empresas evaluadas. Solo sugiere.
4. Doy cada nivel final a mano, con una cita exacta y su página, verificada palabra por palabra contra el archivo guardado. Cada 0 tiene una nota.

Antes de puntuar a ninguna empresa, probé el método con tres documentos piloto y publiqué la rúbrica y la lista de palabras clave. En el piloto, el modelo local también leyó las 90 páginas de los documentos piloto, para ver si la búsqueda por palabras clave dejaba algo afuera. Encontró 32 pasajes que la búsqueda no había encontrado, y ninguno nombraba uno de los cuatro riesgos. Cada decisión sobre el alcance o los niveles, 36 en total, está escrita en un archivo de decisiones. Dos de ellas cambiaron las reglas después de congelar la rúbrica, y el archivo dice qué niveles modificaron.

---

### 4. Qué encontré

Contando las siete empresas que firmaron el Código:

- **Los animales en los documentos de riesgo: 0 de 7.** Ningún marco de seguridad, informe o ficha de modelo de un firmante menciona el bienestar animal.
- **Los animales en las reglas de comportamiento: 4 de 7.** La política de uso de xAI prohíbe "participar en crueldad animal" y las pautas de Gemini de Google excluyen la "violencia gratuita contra los animales" (nivel 1 las dos). La constitución de Anthropic nombra los daños a "seres no humanos" y el "bienestar de los animales y de todos los seres sintientes" (nivel 2). La especificación de modelo de OpenAI tiene el nivel más alto, 3, con ejemplos detallados sobre bienestar animal.
- **Qué animales:** el único grupo de animales que aparece en los documentos puntuados son las mascotas, en la constitución de Anthropic y en la especificación de OpenAI. Ningún documento habla de peces, camarones, pulpos o insectos.
- **El bienestar de los modelos:** solo Anthropic lo trata en un documento de riesgo. Su última ficha de modelo evalúa el bienestar del modelo (nivel 3), y su constitución informa dos medidas tomadas en parte por esa razón: algunos modelos pueden terminar conversaciones con usuarios abusivos, y Anthropic se comprometió a conservar los pesos de los modelos que desplegó (nivel 4).
- **Para comparar:** cuatro de los siete firmantes evalúan los riesgos para los procesos democráticos en sus documentos de riesgo (nivel 3). Ninguno lo hace para el medio ambiente.

Las empresas ya saben tratar un daño a la sociedad como un riesgo de su modelo: evalúan cómo podría usarse mal en elecciones y en política. Los animales todavía no llegaron a ese punto. Cuando aparecen, es en las reglas de comportamiento, no en la evaluación de riesgos.

---

### 5. Límites

- Solo documentos públicos. Los firmantes del Código envían informes más completos a la Oficina Europea de IA.
- El Código da el bienestar no humano como ejemplo, no como obligación. Un 0 no es un incumplimiento del Código.
- Un 0 muestra que los documentos no mencionan el riesgo. No muestra que la empresa no haga nada.
- La revisión muestra lo que las empresas escriben, no cómo se comportan sus modelos.
- Una empresa que publica más documentos tiene más chances de llegar a un nivel alto. Para que sea justo, solo cuenta la ficha del último modelo de frontera de cada empresa.
- Una sola persona, yo, dio todos los niveles. Las citas son públicas y cualquiera puede verificarlas, pero ningún segundo revisor puntuó todavía los documentos.

---

### 6. El sitio

El sitio muestra dos tablas, una para los documentos de riesgo y otra para las reglas de comportamiento. Al pasar el cursor o tocar una celda se ve la cita exacta, el documento y la página, con un enlace a la fuente.

**[Leer lo que dice cada empresa](https://nicolas-cozzarin.github.io/nonhumans-in-ai-safety-documents/)** (en inglés). La rúbrica, la lista de palabras clave, las decisiones, el código y los datos están en el [repositorio fuente](https://github.com/nicolas-cozzarin/aixaaudit).

**Tecnologías:** Python, PyMuPDF, Beautiful Soup, pandas, Ollama con un modelo local de pesos abiertos, archivos CSV, y HTML, CSS y JavaScript simples en GitHub Pages.
