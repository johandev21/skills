---
name: human-grade-presentations
description: >-
  Flujo profesional para diseñar presentaciones ejecutivas y académicas en PowerPoint/PDF
  que parezcan creadas por un diseñador humano. Investiga el dominio y propone 5 variaciones
  genuinamente distintas de Design System (paleta, tipografía instalada y componentes) en un
  archivo HTML interactivo con 5 tabs para que el usuario elija antes de construir; incluye
  una fase interactiva de dirección de arte para integrar ilustraciones o fotografía profesional
  coherente con el sistema (generadas con IA o curadas por el usuario en bancos como Pexels,
  Unsplash o Kaboompics), estrictas reglas anti-"AI slop" (cero puntos medios ' · ', mínimo
  de líneas divisorias, sin cajas repetitivas ni mayúsculas sostenidas) y verificación visual
  obligatoria en PDF/PNG.
---

# Human-Grade Presentations (Design-First & Anti-AI-Slop Workflow)

Esta skill guía al agente para actuar como **diseñador editorial y director de arte**: primero investiga el contexto y ofrece al usuario **control real sobre la dirección visual** mediante un estudio interactivo en HTML con 5 variaciones de Design System; luego coordina de forma interactiva la curación o generación de imágenes e ilustraciones coherentes con ese sistema; y finalmente construye la presentación en PowerPoint/PDF aplicando estrictamente las reglas anti-"AI slop".

> **Regla fundamental anti-monotonía:** Nunca hardcodear una paleta ni una tipografía fija entre proyectos. Cada presentación debe nacer de su dominio, audiencia y tono, evitando que todos los decks se vean iguales.

---

## 1. Diagnóstico: Qué hacen mal los LLMs vs. Qué hace un diseñador humano

| Patrón típico de LLM ("AI Slop") | Por qué delata automatización | Estándar Humano (Qué hacer en su lugar) |
| :--- | :--- | :--- |
| **Paleta y fuente recicladas** | Usar siempre los mismos colores y la misma fuente sin importar si el tema es salud, finanzas, educación o ingeniería. | **Investigar el dominio** y proponer un Design System propio (temperatura de fondo, acento con intención, tipografía instalada acorde y componentes a medida) validado con el usuario. |
| **Imágenes genéricas o desconectadas** | Pegar fotos de stock corporativo cliché, cerebros de neón para "IA" o fotos con luz/color que chocan con la paleta del deck. | Aplicar **dirección de arte intencional** solo en 3–5 láminas clave: generar arte con los tokens exactos del Design System o curar fotografía profesional interactivamente con el usuario, evaluando luz, composición y armonía tonal. |
| **Cardocalypse** | Encerrar cada lista o grupo de texto en tarjetas redondeadas con borde y sombra. | Dejar el texto **directamente sobre el lienzo** separado por espacio en blanco y aire; reservar contenedores solo para diagramas, tablas o un foco único. |
| **Abuso de píldoras y franjas de 4 px** | Poner *pill badges* sobre cada título, barras verticales de color al lado de cada bloque y pies de página repetitivos. | Eliminar el cromo repetitivo. Usar jerarquía tipográfica limpia y, cuando la extensión lo amerite, láminas dedicadas de título de sección sin ensuciar el contenido. |
| **MAYÚSCULAS SOSTENIDAS (`ALL CAPS`)** | Etiquetas y encabezados todo en mayúsculas con *tracking* exagerado. | Usar **Sentence case** (solo la primera letra en mayúscula y el resto en minúscula, respetando siglas reales como `IA`, `KPI`, `RAG`), mucho más natural en español. |
| **Ceros a la izquierda (`01`, `02`...)** | Numerar etapas o listas con `01`..`08` por inercia de plantillas SaaS. | Usar numeración limpia (`1`, `2`, `3...`) sin ceros innecesarios. |
| **Sobreuso del punto medio (` · `)** | Encadenar etiquetas, números o metadatos con ` · ` (`1 · Contexto`, `KPI 1 · Tiempo`, `A · B · C`) es un tic evidente de diseños generados por IA. | **Baneado por completo (`0` ocurrencias).** Usar redacción natural en español, dos puntos (`:`), coma, salto de línea con contraste tipográfico (título arriba, subtítulo abajo) o columnas alineadas con aire. |
| **Exceso de líneas separadoras (*hairlines*)** | Dibujar líneas horizontales bajo cada encabezado, entre cada fila o cruces divisorias en cuadrículas cuando el diseño ya tiene aire suficiente. | **Eliminar al menos el 90% de las líneas divisorias.** Dejar que el espacio en blanco, la alineación y la jerarquía tipográfica separen bloques; reservar líneas solo para tablas de datos o grillas estructurales (ej. Business Model Canvas). |
| **Múltiples colores de acento sin criterio** | Alternar rojo/coral, verde y azul aleatoriamente en títulos, viñetas y tarjetas. | Definir en el Design System **un acento principal predecible** (y a lo sumo un acento secundario muy acotado o tintes derivados) sobre una base neutra consistente. |
| **Polaridad inconsistente** | Mezclar láminas oscuras con diagramas de fondo blanco o alternar claro/oscuro sin motivo. | Mantener una **polaridad 100% consistente** en todo el deck según el Design System aprobado (priorizando fondos claros limpios para proyectores y salas académicas, o fondos oscuros coherentes si el dominio y formato de video lo justifican). |
| **Tipografía genérica (`Arial` / `Calibri`)** | Dejar fuentes por defecto sin escala ni *tracking*, o perder la tipografía al abrir en otro PC. | Auditar fuentes reales instaladas en el sistema operativo, elegir una dupla o familia con carácter acorde al Design System, aplicar *tracking* negativo en títulos grandes (`-60` a `-120`) y **exportar siempre a PDF** para congelar la tipografía. |
| **Tecnicismos y cifras indefendibles** | Volcar acrónimos de bajo nivel (`SHA-256`, `RRF`, `HTTP 400`) o métricas proyectadas sin respaldo en la conclusión. | Abstraer a **lenguaje fluido de exposición oral** ("smooth") y omitir cifras en la conclusión si no son directamente justificables en ronda de preguntas. |

---

## 2. Flujo Profesional de 7 Fases

### Fase 1: Extracción, Dominio y Auditoría del Entorno
1. **Pauta y fuente de verdad:** Extraer la estructura exacta exigida (etapas, número de láminas si es fijo, orden, rúbrica y límite de tiempo), priorizando siempre el documento más reciente.
2. **Lectura de diseño del dominio:** Analizar el rubro, audiencia, contexto de exposición (proyector en sala, directorio, video) y personalidad comunicacional que mejor sirve al mensaje.
3. **Auditoría de fuentes instaladas:** Listar las familias tipográficas realmente instaladas en el SO antes de proponer opciones (en Windows: `InstalledFontCollection`), para que cualquier tipografía elegida en el Design System se renderice fielmente en PowerPoint.

### Fase 2: Abstracción "Smooth" (Guion Oral)
- Regla de oro: **la diapositiva acompaña lo que dices, no es un documento para leer**.
- Reemplazar párrafos densos y jerga innecesaria por frases concisas (`6–12` palabras por idea) y títulos declarativos (*Action Titles*) que resuman la conclusión de cada lámina.
- Validar que el volumen de láminas respete el tiempo de exposición (~1 minuto por lámina de contenido).

### Fase 3: Estudio Interactivo de Design System en HTML (5 Tabs — Gate 1)
**Antes de construir el `.pptx` definitivo**, el agente actúa como diseñador y genera un archivo HTML autocontenido (sin dependencias externas, ej. `design-system-preview.html`) con **5 tabs correspondientes a 5 variaciones genuinamente distintas de Design System** adaptadas al tema real de la presentación:

1. **5 direcciones realmente diversas** (nunca 5 leves variaciones del mismo color): variar temperatura y polaridad del lienzo (ej. papel editorial cálido, piedra fría minimalista, arquitectónico alto contraste, corporativo sereno, tecnológico contemporáneo), filosofía de color de acento, familia tipográfica (usando fuentes realmente instaladas en el SO) y tratamiento de componentes.
2. **Qué debe mostrar cada tab del HTML:**
   - **Concepto editorial:** Por qué esa dirección encaja con el dominio y la audiencia.
   - **Tokens del sistema:** Paleta completa (lienzo, superficie, tintas principal/secundaria/sutil, acento principal y tinte suave) con códigos HEX copiables.
   - **Sistema tipográfico:** Familia(s) instalada(s), escala (título de portada, título de lámina, subtítulo, cuerpo, cifra clave) y *tracking*.
   - **Previsualización real de componentes de diapositiva** usando contenido real del proyecto (mini-portada, lámina de columnas/métricas, flujo o diagrama y tabla), ya cumpliendo las reglas anti-slop (cero ` · `, cero `ALL CAPS` innecesarios, separación por aire en lugar de líneas divisorias).
3. **Puerta de aprobación (Gate 1 con el usuario):**
   - Presentar el archivo HTML al usuario y pedirle que elija una de las 5 variaciones —o una combinación híbrida (ej. *"Paleta del Tab 1 con tipografía del Tab 4"*).
   - **No avanzar a construir el `.pptx` final hasta que el usuario apruebe el Design System.**

### Fase 4: Dirección de Arte y Curación Visual Interactiva (Gate 2 — Recomendada por defecto)
Una vez aprobado el Design System, el agente propone enriquecer el deck con **ilustraciones o fotografía editorial coherente con el sistema** (ofreciendo siempre una salida rápida a *"solo tipográfico"* si el usuario prefiere máxima velocidad o un deck puramente textual). Esta fase une el **criterio y gusto humano** con la **velocidad de la IA**:

1. **Plan de Shots (criterio editorial, nunca decorar por decorar):**
   - Seleccionar solo **3 a 5 láminas de alto impacto** donde una imagen o ilustración potencie la narrativa (ej. Portada, contexto humano/problema, separadores de sección o cierre).
   - Definir por lámina: tipo de visual (fotografía editorial, ilustración minimalista o captura real), proporción exacta del espacio (ej. vertical 3:4, horizontal con espacio negativo) y preguntar al usuario qué ruta prefiere por lámina: **Ruta A (generación IA)**, **Ruta B (curación humana)** o **solo tipográfico**.
2. **Ruta A — Generación con IA (si el harness y los modelos lo permiten):**
   - Redactar prompts de dirección de arte inyectando los **tokens exactos del Design System aprobado** (paleta HEX, temperatura de luz, fondo integrable con el lienzo, estilo específico como ilustración editorial limpia o fotografía arquitectónica con luz natural), evitando clichés de IA (neones, 3D plástico, texto embebido).
   - Presentar las propuestas generadas al usuario para aprobar o iterar antes de integrar.
3. **Ruta B — Curación Humana + Crítica de Director de Arte (proceso interactivo):**
   - **Brief de búsqueda:** Entregar al usuario keywords precisas en inglés, indicaciones de luz/composición/espacio negativo y sugerir bancos profesionales según el estilo:
     - *Fotografía editorial y auténtica:* **Pexels**, **Unsplash** (arquitectura y minimalismo), **Kaboompics** (filtro directo por paleta de color), **Lummi** (visuales contemporáneos curados) y **Nappy** (fotografía humana natural).
     - *Ilustraciones personalizables por HEX:* **unDraw**, **Storyset** y **Open Peeps**.
   - **Carpeta de ingesta (`assets_raw/`):** El usuario recopila sus imágenes candidatas en una carpeta dedicada (ej. `assets_raw/slide_01_a.jpg`, `slide_01_b.jpg`).
   - **Feedback real de Director de Arte:** El agente inspecciona visualmente cada archivo en `assets_raw/` con `read_file` y evalúa: (a) coherencia tonal con el Design System, (b) composición y espacio negativo para el recorte, (c) autenticidad anti-stock, y (d) resolución. Si una imagen no encaja, el agente explica **exactamente por qué** y sugiere mejores keywords o criterios para que el usuario busque una alternativa superior.
4. **Decisión de integración (discutir y acordar con el usuario):**
   - **Opción 1 — Integración directa:** Si las imágenes elegidas ya son visualmente consistentes con el Design System (o el usuario prefiere no alterarlas), se integran preservando su color original, aplicando únicamente recorte proporcional sin deformación y optimización de peso.
   - **Opción 2 — Armonización tonal con Pillow:** Si provienen de distintos fotógrafos o hay choques de temperatura/saturación, el agente propone aplicar un tratamiento sutil y uniforme (ajuste leve de temperatura, contraste o tinte suave hacia la paleta del Design System) guardando las versiones tratadas en `assets_final/` sin modificar jamás los originales en `assets_raw/`.

### Fase 5: Construcción del Deck con el Design System y Assets Aprobados
Traducir los tokens aprobados en Fase 3 y las imágenes/ilustraciones aprobadas en Fase 4 al generador `.pptx`, aplicando rigurosamente todas las restricciones anti-AI-slop:
- **Retícula abierta y aire:** Márgenes generosos (`>= 0.80"`), separación de bloques mediante espacio en blanco y alineación (eliminando ≥90% de líneas divisorias decorativas).
- **Cero puntos medios (` · `):** Verificar programáticamente (`0` ocurrencias en el XML del `.pptx`).
- **Sentence case y numeración limpia:** `1, 2, 3...` sin ceros a la izquierda ni `ALL CAPS` innecesarios.
- **Imágenes integradas con criterio:** Cero imágenes deformadas, pixeladas o con texto ilegible encima; mantener proporciones exactas, aire y consistencia de radios o sangrados.
- **Láminas de sección (si el formato lo permite):** Minimalistas, solo número y título de sección, manteniendo coherencia total con el Design System aprobado.

### Fase 6: Diagramas Fidedignos y Cohesivos
- Nunca improvisar diagramas complejos con cajas genéricas si existen diagramas oficiales, ni incrustar capturas borrosas.
- Si los diagramas originales tienen otra estética, recrearlos (o generar prompts estructurados para **draw.io**) heredando exactamente la **tipografía y paleta de tokens del Design System aprobado en Fase 3**, exportados en alta resolución y centrados limpiamente.

### Fase 7: Exportación a PDF y Verificación Visual Obligatoria
1. **Nunca modificar un `.pptx` abierto por el usuario** (preservar ediciones manuales o guardar en una nueva versión).
2. **Exportar a PDF vía PowerPoint COM** (`SaveAs(..., 32)`) para congelar al 100% la tipografía del Design System elegido.
3. **Inspección visual obligatoria:** Renderizar todas las páginas del PDF a PNG con `pymupdf` e inspeccionarlas con `read_file` para detectar y corregir quiebres de línea huérfanos, solapamientos, recortes defectuosos de imágenes, contrastes insuficientes o desbordes antes de entregar.

---

## 3. Checklist Rápido Pre-Entrega

- [ ] **¿Design System aprobado por el usuario?** Se presentó el estudio HTML de 5 tabs y se construyó fielmente sobre la variación elegida (sin colores ni fuentes hardcodeados por defecto).
- [ ] **¿Dirección de arte visual acordada?** Se definió el Plan de Shots (con opción solo tipográfico), se validaron las imágenes/ilustraciones (generadas con IA o curadas en `assets_raw/`) y se acordó integración directa vs. armonización tonal.
- [ ] **¿Cero `ALL CAPS` innecesarios?** Todo micro-encabezado está en *Sentence case*.
- [ ] **¿Cero puntos medios (` · `)?** Verificado con `0` ocurrencias; reemplazados por redacción natural, dos puntos, saltos de línea o columnas con aire.
- [ ] **¿Sin líneas separadoras innecesarias?** Al menos 90% menos divisores; el espacio en blanco separa encabezados, filas y cuadrículas.
- [ ] **¿Numeración sin ceros a la izquierda?** Se usa `1, 2, 3...` en lugar de `01, 02, 03...`.
- [ ] **¿Disciplina cromática y polaridad consistente?** Respetando el acento principal y la base del Design System elegido sin mezclas arbitrarias.
- [ ] **¿Tipografía real instalada y congelada en PDF?** Auditada en el SO y exportada desde PowerPoint COM.
- [ ] **¿Sin cifras indefendibles en Conclusión?** Solo afirmaciones respaldables en defensa oral.
- [ ] **¿Verificado visualmente en PNG?** Cero textos montados, imágenes deformadas, desbordes o palabras huérfanas.
