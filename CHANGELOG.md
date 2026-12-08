# Changelog — Humanitas

Todas las versiones siguen [Keep a Changelog](https://keepachangelog.com/es/1.1.0/)
y [Versionado Semántico](https://semver.org/lang/es/).

---

## [3.2.0] — 2026-12-08

Evidencia anclada a los resúmenes, adaptada a humanidades, ciencias sociales y derecho, sin pasos nuevos para la persona usuaria.

### Añadido
- **Fichas de las obras** (agente `extractor`, ~1 llamada por cada 10 obras con resumen): enfoque, fuentes analizadas, tesis, si es **tesis propia o posición ajena** que la obra solo expone o critica, y una frase literal del resumen. El código comprueba que la frase figura en el resumen; si no, el redactor recibe el resumen. Las obras sin resumen se citan por su título. Descarga en CSV.
- **Debates entre obras** (agente `contra`, 1 llamada): interpretaciones, escuelas o posiciones doctrinales enfrentadas; se conservan solo las líneas con dos índices válidos, el redactor los recibe para presentarlos como debate y aparecen en la sección Lagunas.
- **`[EVIDENCIA NECESARIA: …]`**: el redactor deja la marca en vez de afirmar sin respaldo (en el idioma de la revisión); la Auditoría las lista y cuenta.
- **Números comprobados por código**: cantidades, porcentajes, artículos o leyes de una frase con [n] deben aparecer en el resumen de alguna de las obras citadas; los que no, se listan en la Auditoría.
- **Declaración de uso de IA** generada a partir de lo que se ejecutó, en la Auditoría y como Anexo C de las descargas.
- Campo opcional **«Alcance: qué entra y qué no»**, que reciben el explorador, el redactor y el metodólogo.

### Cambiado
- El redactor, el revisor base, el localizador y la pasada de cobertura trabajan con las fichas, con reglas para no atribuir a la autoría lo que solo expone, no dar por asentado lo discutido y no inventar fechas, normas, artículos ni sentencias.
- El agente `verifier` pasa a ser un **revisor ciego**: recibe solo la sección y las fichas de lo que cita (antes, solo títulos) y revisa respaldo, atribución, datos y debates omitidos.
- La **metodología** ya no inventa criterios de inclusión ni procedimientos: el metodólogo recibe los pasos realmente ejecutados (incluido que no se leyeron textos completos ni bases oficiales de legislación o jurisprudencia).

### Corregido
- Un aviso de límite por minuto se mostraba como «tu cuenta no tiene saldo» y no se reintentaba. Los 429 se clasifican ahora por su código y los límites por minuto se reintentan con la espera que pide el proveedor.
- Los errores de clave, permisos o saldo quedaban ocultos (el explorador los anotaba como «no devolvió JSON válido»). Ahora detienen la revisión en el acto con el mensaje original del proveedor, y un 403 ya no se presenta como clave no reconocida.

---

## [3.1.1] — 2026-11-22

### Cambiado
- La pasada de cobertura se quedaba muy por debajo del objetivo. Cada sección recibe ahora un mínimo de obras que integrar (lo que falta repartido entre las secciones restantes) y el tope sube a todo lo que falta. El prompt ya no invita a descartar obras dudosas, solo las que no tienen relación con la sección.
- Si tras recorrer todas las secciones sigue sin alcanzarse el objetivo, se hace una segunda vuelta.

### Añadido
- El registro técnico explica cada cambio descartado: no añade obras nuevas, pierde citas existentes (con sus índices), recorta el texto más de un 10 % o falla la llamada.

---

## [3.1.0] — 2026-11-21

### Cambiado
- La bibliografía quedaba casi siempre por debajo de 20 referencias. El corpus que ve el redactor pasa de 25 obras fijas a 30 (borrador rápido), 50 (estándar) o 60 (exhaustiva). Las configuraciones guardadas con el antiguo valor por defecto (25) se actualizan solas.
- El localizador ya no se limita a «las 15 obras más relevantes», que el redactor acababa citando en todas las secciones.
- Cada sección recibe los índices que aún no ha citado ninguna sección anterior y un mínimo de obras distintas.

### Añadido
- Pasada de cobertura al final de la redacción: si el texto cita menos obras distintas que el objetivo (70 % del corpus, entre 30 y 40), cada sección integra las no citadas que encajen. Solo se acepta si añade obras nuevas sin perder citas ni más del 10 % del texto.

---

## [3.0.0] — 2026-10-23

Rediseño sobre los módulos de la plataforma Forja (interfaz y motor), tomando como base el de Doctoralia v3.

### Añadido
- Interfaz en español, inglés y portugués, con selector y `?lang=`; el idioma de la revisión sigue siendo independiente.
- Proveedores de IA: OpenAI, Google Gemini y Anthropic Claude, con la clave de cada persona y desplegable con los modelos de la clave.
- Ejemplo sin clave ni red, en los tres idiomas (obras ficticias marcadas `[DEMO]`), que muestra la eliminación de una cita fuera de rango y de una autor-año inventada.
- Aviso previo al envío con muestra y enmascarado de correo, DNI/NIE y teléfono.
- Secciones de consulta (Artículo, Auditoría, Lagunas, Historial, Agentes y prompts) fuera del recorrido lineal.
- Tipo documental también en Semantic Scholar, CrossRef, RIS y DOI resueltos; los nombres «Apellidos, Nombre» conservan los apellidos compuestos.
- Bibliografía alfabética también en MLA y formato propio para tesis en todos los estilos; textos fijos de las referencias en el idioma del documento.
- Migración automática desde la v2: clave de OpenAI, clave de Semantic Scholar, tokens por agente e historial (como archivo de solo descarga).

### Cambiado
- «Citas resueltas» cuenta los marcadores que el modelo emitió y el código eliminó.
- El coste se calcula con precios que escribe la persona; ya no hay tabla de precios en el código.
- Word se genera dentro de la página, sin librerías externas; la política de seguridad solo admite las seis bases y los tres proveedores.

### Retirado
- Los agentes `entropy`, `voice`, `formatter` y `conclusion_writer`, que figuraban en la lista pero nunca se ejecutaban.
- Los proxies públicos de arXiv (sacaban las consultas a terceros); arXiv se consulta solo por DataCite.
- El parche específico de `gpt-6-luna`: el módulo de proveedores adapta los parámetros a cada modelo.

---

## [2.0.0] — 2026-08-31

Versión centrada en la **integridad de las citas** y en adecuar la herramienta a cómo se
cita realmente en humanidades, ciencias sociales y derecho. En la v1 el redactor escribía
a partir de un texto generado por otro agente, citaba con marcadores de tipo
`[Autor, Año]` que nada garantizaba que existieran, y la lista de referencias usaba
numeración `[1] [2] [3]`: dos sistemas de citación incompatibles conviviendo en el mismo
documento. En la v2 las citas se anclan a un corpus numerado y se verifican en el
navegador con código determinista.

### Añadido

**Citación anclada y verificable**
- El corpus recuperado se congela como lista numerada `[1]…[N]` y se entrega íntegro al
  redactor, que solo puede citar por índice.
- Validación determinista en JavaScript: se extraen todos los marcadores, se eliminan los
  que caen fuera de rango y las citas de tipo `[Autor, Año]`. La comprobación no se delega
  al modelo de lenguaje.
- Si una sección se genera sin ninguna cita, se reescribe automáticamente exigiéndolas.
- **Conversión real al estilo elegido.** Chicago, APA y Harvard producen citas
  autor-fecha; MLA produce autor sin fecha; IEEE y Vancouver quedan numéricas. En los
  estilos autor-fecha la bibliografía se alfabetiza; en los numéricos se renumera por
  orden de aparición.
- Las referencias finales son **solo las efectivamente citadas**.
- `narrator` y `polish` se descartan automáticamente si su reescritura destruye citas.

**Tratamiento de monografías y capítulos**
- Nuevo campo de tipo documental propagado desde OpenAlex y CrossRef, con formato de
  referencia diferenciado para libro, capítulo, tesis y artículo.
- El índice de relevancia premia la condición de monografía en lugar de penalizarla, y
  reduce el peso del recuento bruto de citas (del 45 % al 28 %), que en estas disciplinas
  mide sobre todo qué está indexado.
- Métrica de proporción de monografías y capítulos, con aviso cuando la bibliografía es
  exclusivamente de artículos.
- Aviso en el checkpoint cuando no se ha recuperado ninguna monografía, sugiriendo
  importar la bibliografía nuclear.

**Panel de Auditoría (nuevo)**
- Métricas verificables: citas resueltas, densidad, cobertura del corpus, monografías,
  amplitud temporal, concentración de editoriales y revistas (HHI), acceso abierto y
  retractaciones.
- Tabla de citación por sección.
- Hallazgos de `skeptic`, `verifier` y `thread`, que en la v1 se ejecutaban y se
  descartaban sin usarse.
- Desglose del consumo real de tokens y coste por agente.

**Fuentes y corpus**
- Checkpoint de fuentes antes de redactar, que no existía: permite revisar lo recuperado
  y cancelar antes de gastar tokens en la redacción.
- Comprobación de retractaciones en OpenAlex, sin coste de tokens.
- Deduplicación por DOI normalizado con fusión campo a campo; similitud de Jaccard
  ≥ 0,88 con coincidencia de año como criterio subsidiario, más estricto que en apps
  biomédicas por la abundancia de ediciones y series con títulos casi idénticos.
- Búsquedas en paralelo con concurrencia configurable.
- Importación de bibliografía propia en BibTeX, RIS o listas de DOI, con reconocimiento
  del tipo documental.

**Trazabilidad y exportación**
- Diagrama de flujo de selección en SVG descargable, con los recuentos reales.
- Sección metodológica redactada sobre cifras reales, no inventadas por el modelo.
- Exportación a `.docx` OOXML real, generada sin dependencias externas.
- Exportación de las obras citadas en BibTeX, con el tipo de entrada correcto
  (`@book`, `@incollection`, `@article`).
- Exportación de `humanitas_run.json` con consultas, corpus, métricas y consumo.

**Interfaz**
- Contador de coste real en vivo y vista previa en streaming.
- Nuevos conmutadores: auditoría de contenido, checkpoint de fuentes, exclusión de
  retractados, pulido de estilo, streaming y periodo flexible.

### Cambiado

- **El filtro temporal ahora funciona.** En la v1 el deslizador de años era decorativo:
  su valor solo aparecía en el texto de la metodología y no filtraba ni acotaba ninguna
  búsqueda. Al implementarlo se comprobó que una ventana de treinta años elimina el canon
  disciplinar, así que el periodo es **flexible por defecto** —orienta las consultas sin
  descartar obras anteriores— y, en modo estricto, las monografías y capítulos se
  conservan igualmente. El rango sube hasta 80 años.
- **PubMed** pasa de `esummary` a `efetch` en XML: los resúmenes ahora se recuperan de
  verdad. En la v1 el campo llegaba siempre vacío.
- **OpenAlex, CrossRef, Europe PMC y Semantic Scholar** reciben el rango temporal y
  devuelven tipo documental y editorial.
- El límite de resumen sube de 500 a 900–1.200 caracteres.
- El historial y el borrador migran de `localStorage` a **IndexedDB**, con 20 entradas y
  su traza. Migración automática.
- La exportación a Word deja de ser HTML renombrado a `.doc`.
- El `narrator`, que en la v1 se ejecutaba siempre sin posibilidad de desactivarlo,
  queda **desactivado por defecto**: era una tercera reescritura del mismo texto.
- El «Quality Score /100» se sustituye por «citas resueltas». El juicio del `referee` se
  mantiene, etiquetado como autoevaluación no calibrada.
- arXiv usa una cadena de reintentos en lugar de depender de un único proxy.
- Prompts reescritos en español, con la regla de citación por índice como restricción
  explícita, y estructuras por defecto en el idioma de salida.
- **La presentación ya no anuncia fuentes que no se consultan.** El onboarding afirmaba
  interrogar JSTOR, SSRN, PhilPapers, HeinOnline y Dialnet; ninguna de ellas aparecía en
  el código. Ahora se nombran las seis bases realmente consultadas.

### Corregido

- **Clave de API de Semantic Scholar expuesta** en el código fuente servido públicamente.
  Eliminada; se sustituye por un campo opcional para la clave propia del usuario.
  *Quien haya desplegado la v1 debe revocar esa clave.*
- **Inyección de HTML** a través de títulos de obras, texto de lagunas y tema del usuario.
  Todo el contenido de terceros se escapa antes de insertarse en el DOM.
- Los agentes `skeptic`, `verifier` y `thread` se invocaban y su respuesta se descartaba
  sin asignar, consumiendo tokens sin efecto alguno.
- Incoherencia entre el sistema de citación del texto y el de la lista de referencias.
- Deduplicación por los primeros 50 caracteres del título, que fusionaba obras distintas.
- Fallos silenciosos al guardar en `localStorage` por exceso de cuota.
- La estimación de coste era una constante sin relación con el consumo real.

### Seguridad

- Revocar la clave de Semantic Scholar de la v1 es **obligatorio** al actualizar. La misma
  credencial estaba embebida en más de una aplicación del catálogo.

---

## [1.x] — anterior

Pipeline de 20 agentes en 5 fases, selector de disciplina (ciencias sociales, humanidades,
derecho) y tipo de trabajo, 6 bases bibliográficas, asistente de 3 pasos, detección de
lagunas doctrinales, editor de tokens por agente y exportación a Markdown, `.doc`, LaTeX
y texto plano.
