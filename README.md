## Curso de Python Intermedio - QLAB (2026)

Trabajos de Antonio Macedo Villegas para el Diplomado QLAB (Python Intermedio 2026). Cada tarea vive en su
propia carpeta, con su README, sus datos procesados y las instrucciones para reproducirla. Las cifras de esta
tabla están copiadas del README de cada tarea.

| Proyecto | Pregunta | Resultado principal | Carpeta | En vivo |
|---|---|---|---|---|
| **Tarea 2** · OCR y transcripción | ¿Pueden convertirse documentos escaneados y entrevistas en audio peruanas en un archivo de texto estructurado y buscable? | Parakeet transcribe con WER 0,286 (Whisper small: 0,302); PaddleOCR logra CER 0,024 en impresos; la extracción con Gemini coincide con la auditoría humana en 17/20 casos (85 %). | [`tarea_2/`](tarea_2/) | [Dashboard (Streamlit)](https://tarea2-voces-docus-peru.streamlit.app) |
| **Tarea 3** · ¿Quién financia al Estado peruano? | ¿Cómo se compara la estructura tributaria del Perú con la de América Latina, la OCDE y los países nórdicos (2000–2024), y cómo se asocia con la desigualdad y el gasto social? | En 2023 la presión tributaria del Perú es 16.7 % del PIB (ALC: 21.5 %; OCDE: 33.7 %) y el IGV recauda 3.6 veces lo que la renta de personas. | [`tarea_3/`](tarea_3/) | [Dashboard (GitHub Pages)](https://antoniomacedo17.github.io/Python_Intermedio_2026/) |
| **Tarea 3.1** · Incendios: ¿a quién afecta? | ¿Cuántas personas viven a 1, 3 y 5 km de los incendios activos de la semana, dónde están, y cuánto se quemó en Mazamari (Satipo, Junín)? | 827 672 personas (2,31 % del Perú) viven a ≤ 5 km de alguno de los 327 incendios de vegetación activos; en Mazamari se quemaron 112 ha con severidad moderada o alta. | [`tarea_3_1/`](tarea_3_1/) | [Reportaje interactivo](https://antoniomacedo17.github.io/Python_Intermedio_2026/incendios/) |
| **Tarea 4** · Agente con MCP del BCRP + skills de la ENAHO 2024 | ¿En qué contexto macroeconómico llegó el Perú a 2024 y qué tan desigual era su pobreza monetaria? | Pobreza monetaria 2024 de 27.53 % (rural 39.44 % frente a urbana 24.74 %); con el MCP y las skills el agente acertó 9/10 preguntas, frente a 2/10 sin ellos. | [`tarea_4/`](tarea_4/) | [Informe final](tarea_4/informes/informe_final.md) |

**Proyecto relacionado:** [CifraVerificada](https://github.com/AntonioMacedo17/cifraverificada), en un repositorio aparte.

## Cómo usé IA

- Programé con **Claude Code** (Anthropic) como asistente de código y redacción.
- Yo definí las preguntas, elegí las fuentes y decidí cómo validar cada resultado. Las transcripciones de
  referencia y las auditorías "manuales" las hice yo, sin modelos.
- Cada cifra sale de un archivo generado por código y se contrasta con una referencia: transcripciones
  manuales (tarea 2), `indicadores.json` y referencias marcadas como verificadas o no (tarea 3), reportes
  oficiales (tarea 3.1) y una tabla de verificación revisada a mano en BCRPData (tarea 4).
- Las conversaciones y capturas del proceso están en [`tarea_2/evidencias_ia/`](tarea_2/evidencias_ia/) y
  [`tarea_4/evidencias_ia/`](tarea_4/evidencias_ia/). La tarea 3 lo declara en la sección 8 de su README.
