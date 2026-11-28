 ▐▛███▛█   Claude Code v2.1.319
▝▜██████▀  Opus 5.5 · Claude Pro
 ▝▝   ▝▝   ~\repos\Python_Intermedio_2026\tarea_4


> /clear                                                                        

> Hola ccode. Último paso de la Tarea 4 (Issue #201:                            
  https://github.com/d2cml-ai/Data-Science-Python/issues/201). Lee CLAUDE.md,   
  README.md, informes/informe_final.md, evaluacion/comparacion.md y la          
  estructura de tarea_4/. Las 4 partes ya están hechas y exporté la evidencia   
  de la Parte 3 en evidencias_ia/integracion/parte3_agente.md. Tengo poco       
  tiempo: sé eficiente y riguroso.                                              
                                                                                
  1. VERIFICACIÓN MANUAL: revisé yo en BCRPData las filas 1 y 3 de la tabla de  
  verificación: IPC Lima dic-2024 = 1.97 (coincide) y PBI 2024 = 3,5            
  (coincide). Llena la columna "verificado por Antonio" del informe (y de       
  salidas/verificacion.csv si la tiene) con "Sí, revisado en BCRPData el        
  08/11/2026". Guardé mis capturas de esa revisión en                           
  evidencias_ia/integracion/verificacion_ipc.png y                              
  evidencias_ia/integracion/verificacion_pbi.png: revisa que no muestren datos  
  sensibles y enlázalas en el informe junto a la tabla de verificación. Apruebo 
  tus decisiones de la Parte 3 (pandemia como delimitación propia, gráfico en   
  dos paneles, banda meta no dibujada).                                         
  2. Revisa que evidencias_ia/integracion/parte3_agente.md no tenga claves ni   
  tokens (mi nombre en las rutas puede quedar).                                 
  3. Corre otra vez uv run pytest -q, actualiza salidas/pytest_mcp.txt y        
  confirma 10 passed.                                                           
  4. README.md de tarea_4 completo, con los 12 puntos del Issue: (1) objetivo;  
  (2) arquitectura del agente, con un diagrama simple (Claude Code ↔ MCP bcrp ↔ 
  API del BCRP; skills de la ENAHO → salidas, figuras y mapas → informe); (3)   
  herramientas MCP: las 4, el recurso y el prompt; (4) las 3 skills; (5)        
  fuentes y links de descarga (ENAHO módulos 34 y 02, GeoJSON, BCRP); (6)       
  instalación con uv; (7) cómo conectar el MCP a Claude Code (.mcp.json, /mcp); 
  (8) comandos para reproducir el procesamiento y las pruebas; (9) resultados   
  de la evaluación (A frente a B, con links a resultados.csv y comparacion.md); 
  (10) limitaciones y problemas encontrados: diferencia de método facpob07      
  frente a la sumaria, banda meta no confirmada por el bloqueo anti-bot, skills 
  que no siempre se activan solas, el 27.6 escrito en la description de la      
  skill, los falsos positivos de la regla de coherencia y el "ls ~" en el modo  
  B; (11) ejemplo de una ejecución completa (la de la Parte 3, con links a      
  resumen_orquestacion.md y al informe); (12) evidencias del uso de IA: lista   
  de los archivos de evidencias_ia/ por parte (incluidas las capturas), y que   
  se revisaron datos sensibles. Todas las cifras deben salir de archivos del    
  repo y todos los links deben funcionar.                                       
  5. Revisión final: que no haya claves, .env, parquet, zips ni datos/ en el    
  repo, y que todos los links relativos del README y del informe apunten a      
  archivos que existen.                                                         
  6. Commit ("Tarea 4: README final y verificación manual") y push.             
  7. Escríbeme el comentario de entrega para el Issue #201 usando EXACTAMENTE   
  esta plantilla, con las cifras tomadas de los archivos y los links completos  
  de GitHub (rama main, carpeta tarea_4 de                                      
  https://github.com/AntonioMacedo17/Python_Intermedio_2026). En "Pobreza       
  nacional" pon 27.5 % y, entre paréntesis, 27.53 % con personas y facpob07 y   
  27.58 % con la sumaria (oficial 27.6 %). En "Evidencia de integración" usa el 
  link a evidencias_ia/integracion/. No publiques nada en el Issue: lo publico  
  yo.                                                                           
                                                                                
  Tarea 4 – Individual                                                          
                                                                                
  Estudiante: Ricardo Antonio Macedo Villegas (@AntonioMacedo17)                
                                                                                
  Pregunta de investigación: ...                                                
                                                                                
  Repositorio de GitHub: https://github.com/...                                 
                                                                                
  Informe final: https://github.com/.../informes/informe_final.md               
                                                                                
  Pruebas MCP: XX/10 aprobadas                                                  
                                                                                
  Validación ENAHO:                                                             
  - Pobreza nacional 2024: XX.X %                                               
  - Residentes habituales: XX,XXX                                               
  - Unidades territoriales procesadas: XX/25                                    
                                                                                
  Evaluación del agente:                                                        
  - Sin MCP/Skills: X/10 respuestas correctas                                   
  - Con MCP/Skills: X/10 respuestas correctas                                   
  - Resultados completos: https://github.com/.../evaluacion/resultados.csv      
                                                                                
  Evidencia de integración MCP + Skills: https://github.com/...                 
                                                                                
  Evidencias de uso de IA: https://github.com/...                               

● Empiezo leyendo los archivos y la estructura de tarea_4/.

  Read 1 file, ran 4 shell commands (ctrl+o to expand)

● Ahora reviso las dos capturas y busco claves/tokens en la evidencia de la
  Parte 3.

  Read 2 files, ran 1 shell command (ctrl+o to expand)

● Las capturas muestran Dic24 = 1.97 y 2024 = 3,5, sin nombres ni correos. Hago
  un barrido más amplio de la evidencia y luego corro pytest.

  Ran 2 shell commands (ctrl+o to expand)

● 10 passed. Guardo la salida con la hora local (el date de Git Bash dio UTC,
  uso la de Windows).

  Ran 2 shell commands (ctrl+o to expand)

● Ojo: el servidor tiene una caché en disco de 12 h. Antes de escribir "sin
  caché" en el archivo, verifico si las pruebas la desactivan.

  Ran 2 shell commands (ctrl+o to expand)

● El caché tenía respuestas de las 13:16, dentro de las 12 h, así que la corrida
  anterior no era del todo en vivo. Muevo el caché al scratchpad, sin borrarlo,
  y repito la prueba contra la API real.

  Ran 1 shell command (ctrl+o to expand)

● 10 passed también en vivo (11.09 s, con descargas reales). Ahora actualizo la
  tabla de verificación del informe y enlazo las capturas.

● Bash(cd "/c/Users/Antonio Macedo/repos/Python_Intermedio_2026/tarea_4" &&
      python - <<'EOF'
      from pathlib import Path…)
  ⎿  ## Verificación

     Valores calculados: `salidas/verificacion.csv` (generado por `informes
     … +41 lines (ctrl+o to expand)
  ⎿  Updated informes\informe_final.md (+17 -14)
      277  ## Verificación
      278  
      279  Valores calculados: `salidas/verificacion.csv` (generado por `
           informes/scripts/verificacion.py`). Los valores de
      280 -referencia del BCRP son los que mostraban las páginas BCRPData
          - el 8 de noviembre de 2026, leídos de forma                   
      281 -automática en esta sesión: **requieren la revisión manual de A
          -ntonio**. Los de la ENAHO son las referencias del             
      282 -curso.                                                        
      280 +referencia del BCRP son los que mostraban las páginas BCRPData
          + el 8 de noviembre de 2026, leídos primero de forma           
      281 +automática en esta sesión. Antonio revisó a mano en BCRPData l
          +as filas 1 y 3 (columna «Verificado por Antonio»); las        
      282 +filas 2 y 4 quedan solo con la lectura automática («—»). Los d
          +e la ENAHO son las referencias del curso.                     
      283  
      284  | # | Afirmación | Valor calculado | Fuente o procedimiento de
            verificación | ¿Coincide? | Diferencia y explicación | Verifi
           cado por Antonio |
      285  |---|---|---|---|---|---|---|
      286 -| 1 | Inflación de Lima a 12 meses, dic-2024 (`PN01273PM`) | 1
          -.9663 % | [BCRPData PN01273PM](https://estadisticas.bcrp.gob.p
          -e/estadisticas/series/mensuales/resultados/PN01273PM/html), fi
          -la Dic.2024: 1.97 | Sí | −0.004: la web redondea a 2 decimales
          - | |                                                          
      287 -| 2 | Pico de inflación 2020-2024, jun-2022 (`PN01273PM`) | 8.
          -8126 % | [BCRPData PN01273PM](https://estadisticas.bcrp.gob.pe
          -/estadisticas/series/mensuales/resultados/PN01273PM/html), fil
          -a Jun.2022: 8.81 | Sí | +0.003: redondeo a 2 decimales | |    
      288 -| 3 | Crecimiento del PBI 2024 (`PM04863AA`) | 3.5153 % | [BCR
          -PData PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas
          -/series/anuales/resultados/PM04863AA/html), columna 2024: 3,5 
          -| Sí | +0.015: la web redondea a 1 decimal. También coincide c
          -on `evaluacion/verdades_bcrp.csv` (API directa, sin MCP) | |  
      289 -| 4 | Caída del PBI 2020 (`PM04863AA`) | −10.9333 % | [BCRPDat
          -a PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas/ser
          -ies/anuales/resultados/PM04863AA/html), columna 2020: −10,9 | 
          -Sí | −0.033: redondeo a 1 decimal | |                         
      290 -| 5 | Pobreza monetaria nacional 2024 | 27.53 % | [Curso, sesi
          -ón 16, sección Validación](https://github.com/d2cml-ai/Data-Sc
          -ience-Python/tree/main/sessions/16-skills-enaho): 27.6 % (cifr
          -a oficial INEI) | Sí (± 0.1 pp) | −0.07 pp: facpob07 por perso
          -nas; con el método de la sumaria da 27.58 % | |               
      291 -| 6 | Pobreza rural 2024 | 39.44 % | [Curso, sesión 16](https:
          -//github.com/d2cml-ai/Data-Science-Python/tree/main/sessions/1
          -6-skills-enaho): 39.3 % | Parcial | +0.14 pp: fuera de ± 0.1 p
          -or método (facpob07); con la sumaria da 39.30 % | |           
      292 -| 7 | Pobreza urbana 2024 | 24.74 % | [Curso, sesión 16](https
          -://github.com/d2cml-ai/Data-Science-Python/tree/main/sessions/
          -16-skills-enaho): 24.8 % | Sí (± 0.1 pp) | −0.06 pp: método (s
          -umaria: 24.81 %) | |                                          
      293 -| 8 | Pobreza de Cajamarca 2024 (la más alta) | 44.99 % | `ref
          -erencias/pobreza_departamento_2024.csv` (sesión 16 del curso):
          - 45.0 % | Sí | −0.01 pp: redondeo | |                         
      294 -                                                              
      295 -**Para revisar a mano en la web del BCRP:** la fila 1 (inflaci
          -ón de Lima en Dic.2024 en la página de `PN01273PM`) y         
      296 -la fila 3 (PBI 2024 en la página de `PM04863AA`). Los links es
          -tán en la tabla.                                              
      286 +| 1 | Inflación de Lima a 12 meses, dic-2024 (`PN01273PM`) | 1
          +.9663 % | [BCRPData PN01273PM](https://estadisticas.bcrp.gob.p
          +e/estadisticas/series/mensuales/resultados/PN01273PM/html), fi
          +la Dic.2024: 1.97 | Sí | −0.004: la web redondea a 2 decimales
          + | Sí, revisado en BCRPData el 08/11/2026 |                   
      287 +| 2 | Pico de inflación 2020-2024, jun-2022 (`PN01273PM`) | 8.
          +8126 % | [BCRPData PN01273PM](https://estadisticas.bcrp.gob.pe
          +/estadisticas/series/mensuales/resultados/PN01273PM/html), fil
          +a Jun.2022: 8.81 | Sí | +0.003: redondeo a 2 decimales | — |  
      288 +| 3 | Crecimiento del PBI 2024 (`PM04863AA`) | 3.5153 % | [BCR
          +PData PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas
          +/series/anuales/resultados/PM04863AA/html), columna 2024: 3,5 
          +| Sí | +0.015: la web redondea a 1 decimal. También coincide c
          +on `evaluacion/verdades_bcrp.csv` (API directa, sin MCP) | Sí,
          + revisado en BCRPData el 08/11/2026 |                         
      289 +| 4 | Caída del PBI 2020 (`PM04863AA`) | −10.9333 % | [BCRPDat
          +a PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas/ser
          +ies/anuales/resultados/PM04863AA/html), columna 2020: −10,9 | 
          +Sí | −0.033: redondeo a 1 decimal | — |                       
      290 +| 5 | Pobreza monetaria nacional 2024 | 27.53 % | [Curso, sesi
          +ón 16, sección Validación](https://github.com/d2cml-ai/Data-Sc
          +ience-Python/tree/main/sessions/16-skills-enaho): 27.6 % (cifr
          +a oficial INEI) | Sí (± 0.1 pp) | −0.07 pp: facpob07 por perso
          +nas; con el método de la sumaria da 27.58 % | — |             
      291 +| 6 | Pobreza rural 2024 | 39.44 % | [Curso, sesión 16](https:
          +//github.com/d2cml-ai/Data-Science-Python/tree/main/sessions/1
          +6-skills-enaho): 39.3 % | Parcial | +0.14 pp: fuera de ± 0.1 p
          +or método (facpob07); con la sumaria da 39.30 % | — |         
      292 +| 7 | Pobreza urbana 2024 | 24.74 % | [Curso, sesión 16](https
          +://github.com/d2cml-ai/Data-Science-Python/tree/main/sessions/
          +16-skills-enaho): 24.8 % | Sí (± 0.1 pp) | −0.06 pp: método (s
          +umaria: 24.81 %) | — |                                        
      293 +| 8 | Pobreza de Cajamarca 2024 (la más alta) | 44.99 % | `ref
          +erencias/pobreza_departamento_2024.csv` (sesión 16 del curso):
          + 45.0 % | Sí | −0.01 pp: redondeo | — |                       
      294 +                                                              
      295 +**Revisión manual (8 de noviembre de 2026).** Antonio abrió la
          +s páginas BCRPData de la tabla y confirmó la fila 1           
      296 +(`PN01273PM`, Dic24: 1.97) y la fila 3 (`PM04863AA`, 2024: 3,5
          +). Capturas de esa revisión:                                  
      297 +                                                              
      298 +- [Captura de BCRPData, `PN01273PM`, fila Dic24](../evidencias
          +_ia/integracion/verificacion_ipc.png)                         
      299 +- [Captura de BCRPData, `PM04863AA`, fila 2024](../evidencias_
          +ia/integracion/verificacion_pbi.png)                          

● Ahora reúno los datos que necesita el README (docstrings de las herramientas,
  conteos, evidencias).

  Ran 2 shell commands (ctrl+o to expand)

● Reviso también las dos capturas ya versionadas, para poder afirmar en el
  README que todas las evidencias se revisaron.

  Read 2 files, ran 1 shell command (ctrl+o to expand)

● Todo limpio: ninguna clave, token ni correo en evidencias_ia/ ni en los
  registros; las capturas solo muestran la ruta con tu nombre. Ahora escribo el
  README completo.

● Write(README.md)
  ⎿  Added 256 lines, removed 18 lines
        1  # Tarea 4 · Agente de investigación socioeconómica (MCP del BC
           RP + Skills de ENAHO 2024)
        2  
        3 -> En construcción. Este README se completa al cierre de la tar
          -ea con arquitectura, instalación,                             
        4 -> reproducción, evaluación, limitaciones y evidencias del uso 
          -de IA.                                                        
        3 +Ricardo Antonio Macedo Villegas · Diplomado QLAB, Python Inter
          +medio 2026 · Issue                                            
        4 +[d2cml-ai/Data-Science-Python#201](https://github.com/d2cml-ai
          +/Data-Science-Python/issues/201)                              
        5  
        6 -## Estructura                                                 
        6 +**Informe final:** [`informes/informe_final.md`](informes/info
          +rme_final.md) ·                                               
        7 +**Evaluación:** [`evaluacion/comparacion.md`](evaluacion/compa
          +racion.md) ·                                                  
        8 +**Evidencias de IA:** [`evidencias_ia/`](evidencias_ia/)      
        9  
        8 -| Carpeta / archivo | Qué contiene |                          
        9 -|---|---|                                                     
       10 -| `mcp/` | Servidor MCP del BCRP (`server.py`) y sus pruebas (
          -`test_server.py`) |                                           
       11 -| `.claude/skills/` | Skills `limpiando-enaho`, `graficando-en
          -aho`, `mapeando-enaho` |                                      
       12 -| `datos/` | Microdatos ENAHO 2024 (ignorados por Git; ver aba
          -jo cómo bajarlos) |                                           
       13 -| `salidas/`, `figuras/`, `mapas/` | Resultados generados por 
          -código |                                                      
       14 -| `evaluacion/` | Experimento con y sin MCP/Skills |          
       15 -| `informes/` | Informe final |                               
       16 -| `evidencias_ia/` | Conversaciones con asistentes de IA (mcp,
          - skills, integracion, evaluacion) |                           
       10 +Todas las cifras de este README están copiadas de archivos del
          + repo (se indica cuál junto a cada una).                      
       11  
       18 -## Instalación rápida                                         
       12 +---                                                           
       13  
       14 +## 1. Objetivo                                                
       15 +                                                              
       16 +Construir un agente de investigación con Claude Code que combi
          +ne dos fuentes oficiales sin escribir cifras a mano:          
       17 +                                                              
       18 +- un **servidor MCP propio** (`bcrp`) que consulta la API de s
          +eries estadísticas del Banco Central de Reserva del           
       19 +  Perú (BCRP) y hace las cuentas (resúmenes, correlaciones) en
          + el servidor;                                                 
       20 +- tres **skills** que limpian, grafican y mapean la pobreza mo
          +netaria de la **ENAHO 2024** del INEI, ponderada con          
       21 +  `facpob07`, validada contra la cifra oficial.               
       22 +                                                              
       23 +Con ese agente se respondió la pregunta de investigación del [
          +informe](informes/informe_final.md): *¿En qué                 
       24 +contexto macroeconómico llegó el Perú a 2024 y qué tan desigua
          +l era su pobreza monetaria?* (inflación y PBI                 
       25 +2020-2024 según el BCRP; brechas de pobreza por departamento, 
          +área y edad en 2024 según la ENAHO). Además se midió          
       26 +si el MCP y las skills mejoran las respuestas de Claude Code (
          +Parte 4). El alcance es descriptivo: se habla de              
       27 +asociación, nunca de causalidad ([`CLAUDE.md`](CLAUDE.md), reg
          +la 3).                                                        
       28 +                                                              
       29 +## 2. Arquitectura del agente                                 
       30 +                                                              
       31 +```text                                                       
       32 +                         ┌──────────────────────────────┐     
       33 +                         │   Claude Code (agente)       │     
       34 +                         │   abierto en tarea_4/        │     
       35 +                         │   reglas: CLAUDE.md          │     
       36 +                         └──────┬─────────────────┬─────┘     
       37 +             .mcp.json (stdio)  │                 │  .claude/s
          +kills/ (herramienta Skill)                                    
       38 +                                ▼                 ▼           
       39 +          ┌──────────────────────────┐   ┌────────────────────
          +────────────────────┐                                         
       40 +          │ MCP bcrp (mcp/server.py) │   │ Skills de la ENAHO 
          +2024                │                                         
       41 +          │ 4 herramientas,          │   │ limpiando-enaho → g
          +raficando-enaho     │                                         
       42 +          │ 1 recurso, 1 prompt      │   │                 → m
          +apeando-enaho       │                                         
       43 +          └────────────┬─────────────┘   └───────────────┬────
          +────────────────────┘                                         
       44 +                       │ httpx (reintentos + caché)      │ lee
          + datos/*.zip (INEI) y el GeoJSON                              
       45 +                       ▼                                 ▼    
       46 +          ┌──────────────────────────┐   ┌────────────────────
          +────────────────────┐                                         
       47 +          │ API del BCRP             │   │ salidas/  (validaci
          +on.txt, indicadores)│                                         
       48 +          │ estadisticas.bcrp.gob.pe │   │ figuras/  (barras) 
          +  mapas/ (mapa)     │                                         
       49 +          └────────────┬─────────────┘   └───────────────┬────
          +────────────────────┘                                         
       50 +                       │  salidas/bcrp_contexto.json     │    
       51 +                       └───────────────┬─────────────────┘    
       52 +                                       ▼                      
       53 +                     informes/informe_final.md (+ tabla de ver
          +ificación)                                                    
       54 +```                                                           
       55 +                                                              
       56 +Claude Code decide qué herramienta usar; el MCP trae y resume 
          +las series del BCRP; las skills procesan los                  
       57 +microdatos con scripts de Python; los scripts de `informes/scr
          +ipts/` repiten las llamadas al MCP en memoria y               
       58 +guardan todo en `salidas/` para que el informe cite archivos y
          + no la conversación.                                          
       59 +                                                              
       60 +## 3. Servidor MCP `bcrp` ([`mcp/server.py`](mcp/server.py))  
       61 +                                                              
       62 +Hecho con FastMCP. Las 4 herramientas son de solo lectura y to
          +das las cuentas se hacen con pandas en el servidor.           
       63 +                                                              
       64 +| Tipo | Nombre | Qué hace |                                  
       65 +|---|---|---|                                                 
       66 +| Herramienta | `buscar_series(texto, frecuencia, limite)` | B
          +usca códigos de serie en el catálogo de metadatos del BCRP por
          + palabras |                                                   
       67 +| Herramienta | `serie(codigo, desde, hasta)` | Devuelve los v
          +alores oficiales periodo a periodo, con la URL de la API y de 
          +la página web |                                               
       68 +| Herramienta | `resumen(codigo, desde, hasta)` | Primero, últ
          +imo, cambio, variación %, promedio, máximo y mínimo |         
       69 +| Herramienta | `correlacion(codigo_a, codigo_b, desde, hasta,
          + en_diferencias)` | Pearson y Spearman entre dos series alinea
          +das por periodo, en niveles o en diferencias |                
       70 +| Recurso | `bcrp://serie/{codigo}` | Ficha de una serie: nomb
          +re, categoría, frecuencia, desde cuándo hay datos, enlaces |  
       71 +| Prompt | `informe(tema)` | Plantilla para un informe breve c
          +on cada cifra citada y verificable |                          
       72 +                                                              
       73 +Detalles: reintentos con espera creciente si la API responde H
          +TML (límite de pedidos) y caché en disco de 12 h en           
       74 +`mcp/datos/cache_api/` (ignorada por Git). Pruebas en [`mcp/te
          +st_server.py`](mcp/test_server.py): **10 passed**             
       75 +([`salidas/pytest_mcp.txt`](salidas/pytest_mcp.txt), corrida e
          +n vivo contra la API, sin caché, el 8 de noviembre de         
       76 +2026).                                                        
       77 +                                                              
       78 +## 4. Skills de la ENAHO ([`.claude/skills/`](.claude/skills/)
          +)                                                             
       79 +                                                              
       80 +| Skill | Script | Qué hace |                                 
       81 +|---|---|---|                                                 
       82 +| [`limpiando-enaho`](.claude/skills/limpiando-enaho/SKILL.md)
          + | `scripts/limpiar.py` | Lee los módulos 34 y 02 desde los zi
          +p, filtra residentes habituales, une persona-hogar (`m:1`), va
          +lida contra la cifra oficial y escribe la base de personas, [`
          +salidas/validacion.txt`](salidas/validacion.txt) e [`salidas/i
          +ndicadores.csv`](salidas/indicadores.csv). Detalle del método 
          +en [`reference.md`](.claude/skills/limpiando-enaho/reference.m
          +d) |                                                          
       83 +| [`graficando-enaho`](.claude/skills/graficando-enaho/SKILL.m
          +d) | `scripts/graficar.py --por {area,sexo,edad,departamento}`
          + | Barras de pobreza ponderada con `facpob07` en [`figuras/`](
          +figuras/) |                                                   
       84 +| [`mapeando-enaho`](.claude/skills/mapeando-enaho/SKILL.md) |
          + `scripts/mapear.py` | Mapa coroplético de los 25 departamento
          +s en [`mapas/`](mapas/) y comparación con la referencia del cu
          +rso en [`salidas/comparacion_mapa_referencia.csv`](salidas/com
          +paracion_mapa_referencia.csv) |                               
       85 +                                                              
       86 +Validación ([`salidas/validacion.txt`](salidas/validacion.txt)
          +): pobreza nacional **27.53 %** (personas,                    
       87 +`facpob07`) y **27.58 %** (sumaria, `factor07 × mieperho`), am
          +bas dentro de 27.6 ± 0.1 pp; **108,664** residentes           
       88 +habituales de 117,721 filas del módulo 02; 25 códigos de depar
          +tamento; todas las validaciones esenciales pasan. El          
       89 +mapa une **25/25** departamentos (25 filas en `comparacion_map
          +a_referencia.csv`).                                           
       90 +                                                              
       91 +## 5. Fuentes y links de descarga                             
       92 +                                                              
       93 +| Fuente | Link | Dónde va |                                  
       94 +|---|---|---|                                                 
       95 +| INEI, ENAHO 2024, módulo 34 (sumaria) | https://proyectos.in
          +ei.gob.pe/iinei/srienaho/descarga/STATA/966-Modulo34.zip | `da
          +tos/` (sin descomprimir) |                                    
       96 +| INEI, ENAHO 2024, módulo 02 (miembros del hogar) | https://p
          +royectos.inei.gob.pe/iinei/srienaho/descarga/STATA/966-Modulo0
          +2.zip | `datos/` (sin descomprimir) |                         
       97 +| GeoJSON de departamentos (repositorio del curso) | https://r
          +aw.githubusercontent.com/d2cml-ai/Data-Science-Python/main/ses
          +sions/06-geoespacial/lab/Data/peru_departamental_simple.geojso
          +n | `datos/` (`mapear.py` lo baja solo si falta) |            
       98 +| BCRP, API de series | `https://estadisticas.bcrp.gob.pe/esta
          +disticas/series/api/<código>/json/<desde>/<hasta>` | consultad
          +a por el MCP |                                                
       99 +| BCRP, catálogo de metadatos | https://estadisticas.bcrp.gob.
          +pe/estadisticas/series/metadata | usado por `buscar_series` | 
      100 +| Referencias de validación del curso | [sesión 16 (`16-skills
          +-enaho`)](https://github.com/d2cml-ai/Data-Science-Python/tree
          +/main/sessions/16-skills-enaho) y [`referencias/pobreza_depart
          +amento_2024.csv`](referencias/pobreza_departamento_2024.csv) |
          + validación |                                                 
      101 +                                                              
      102 +Series del BCRP usadas en el informe: `PN01273PM` (IPC Lima, v
          +ar. % 12 meses), `PN01728AM` (PBI, var. %                     
      103 +interanual), `PM04863AA` (PBI, var. % anual) y `PM05876FA` (in
          +gresos tributarios, % del PBI).                               
      104 +                                                              
      105 +## 6. Instalación con uv                                      
      106 +                                                              
      107  ```bash
      108  # 1. Instalar uv: https://docs.astral.sh/uv/getting-started/in
           stallation/
      109 +# 2. Desde la raíz del repo:                                  
      110  cd tarea_4
       23 -uv sync                      # crea .venv con las dependencias
          - de pyproject.toml                                            
      111 +uv sync            # crea .venv con las dependencias de pyproj
          +ect.toml (incluye pytest)                                     
      112  ```
      113  
       26 -## Datos                                                      
      114 +Dependencias ([`pyproject.toml`](pyproject.toml)): `fastmcp>=4
          +,<5`, `httpx`, `pandas`, `pyarrow`, `geopandas`,              
      115 +`matplotlib`; `pytest` en el grupo `dev`. Python ≥ 3.11. Funci
          +ona en CPU (probado en Windows 11 con ~8 GB de RAM).          
      116  
       28 -Bajar desde el portal del INEI y dejar los zip, sin descomprim
          -ir, en `tarea_4/datos/`:                                      
      117 +## 7. Conectar el MCP a Claude Code                           
      118  
       30 -- ENAHO 2024, módulo 34 (sumaria): https://proyectos.inei.gob.
          -pe/iinei/srienaho/descarga/STATA/966-Modulo34.zip             
       31 -- ENAHO 2024, módulo 02 (miembros): https://proyectos.inei.gob
          -.pe/iinei/srienaho/descarga/STATA/966-Modulo02.zip            
      119 +El servidor se declara a nivel de proyecto en [`.mcp.json`](.m
          +cp.json):                                                     
      120 +                                                              
      121 +```json                                                       
      122 +{                                                             
      123 +  "mcpServers": {                                             
      124 +    "bcrp": { "type": "stdio", "command": "uv", "args": ["run"
          +, "mcp/server.py"], "env": {} }                               
      125 +  }                                                           
      126 +}                                                             
      127 +```                                                           
      128 +                                                              
      129 +1. Abrir Claude Code **dentro de `tarea_4/`** (`cd tarea_4` y 
          +luego `claude`).                                              
      130 +2. Aceptar el servidor del proyecto cuando Claude Code lo preg
          +unte.                                                         
      131 +3. Escribir `/mcp`: debe aparecer `bcrp` con ✓ y **4 tools**  
      132 +   ([captura](evidencias_ia/mcp/captura_mcp_conectado.png)).  
      133 +4. Las skills se cargan solas desde `.claude/skills/`; `/skill
          +s` las lista como `project`                                   
      134 +   ([captura](evidencias_ia/skills/captura_skills.png)).      
      135 +                                                              
      136 +No necesita claves: la API del BCRP es pública.               
      137 +                                                              
      138 +## 8. Reproducir el procesamiento y las pruebas               
      139 +                                                              
      140 +Desde `tarea_4/`, con los dos zip de la ENAHO en `datos/`:    
      141 +                                                              
      142 +```bash                                                       
      143 +uv run pytest -q                                              
          +       # contrato del MCP (10 pruebas)                        
      144 +uv run .claude/skills/limpiando-enaho/scripts/limpiar.py      
          +       # base validada + indicadores                          
      145 +uv run .claude/skills/graficando-enaho/scripts/graficar.py --p
          +or area                                                       
      146 +uv run .claude/skills/graficando-enaho/scripts/graficar.py --p
          +or edad                                                       
      147 +uv run .claude/skills/graficando-enaho/scripts/graficar.py --p
          +or departamento                                               
      148 +uv run .claude/skills/mapeando-enaho/scripts/mapear.py        
          +       # mapa + comparación con la referencia                 
      149 +uv run informes/scripts/grafico_bcrp.py                       
          +       # BCRP vía MCP en memoria + Figura 1                   
      150 +uv run informes/scripts/verificacion.py                       
          +       # tabla de verificación y brechas                      
      151 +```                                                           
      152 +                                                              
      153 +Evaluación de la Parte 4 (necesita el CLI `claude` con sesión 
          +iniciada; consume uso del plan):                              
      154 +                                                              
      155 +```bash                                                       
      156 +uv run evaluacion/verdades_bcrp.py && uv run evaluacion/verdad
          +es_enaho.py && uv run evaluacion/armar_preguntas.py           
      157 +uv run evaluacion/evaluar.py         # 10 preguntas × modos A 
          +y B, modelo sonnet                                            
      158 +uv run evaluacion/comparar.py        # resultados.csv → compar
          +acion.md y figura                                             
      159 +```                                                           
      160 +                                                              
      161 +## 9. Resultados de la evaluación (Parte 4)                   
      162 +                                                              
      163 +Diseño fijado antes de correr en [`evaluacion/README_evaluacio
          +n.md`](evaluacion/README_evaluacion.md): 10 preguntas         
      164 +(4 BCRP, 4 ENAHO, 2 combinadas), mismo modelo (sonnet) en los 
          +dos modos, una sesión independiente por pregunta.             
      165 +                                                              
      166 +| Modo | Correctas | Incorrectas | Sin respuesta | Tiempo prom
          +edio |                                                        
      167 +|---|---|---|---|---|                                         
      168 +| A · sin MCP ni skills | **2/10** | 3 | 5 | 5.6 s |          
      169 +| B · con MCP y skills | **9/10** | 1 | 0 | 15.0 s |          
      170 +                                                              
      171 +| Tipo | A | B |                                              
      172 +|---|---|---|                                                 
      173 +| BCRP (B1–B4) | 1/4 | 4/4 |                                  
      174 +| ENAHO (E1–E4) | 1/4 | 3/4 |                                 
      175 +| Combinadas (C1–C2) | 0/2 | 2/2 |                            
      176 +                                                              
      177 +Mejoraron 7 preguntas y ninguna empeoró. El MCP se usó en las 
          +6 preguntas que pedían una cifra del BCRP y acertó en         
      178 +todas. La única incorrecta del modo B fue E4 (pobreza extrema)
          +, respondida de memoria. Datos completos:                     
      179 +[`evaluacion/resultados.csv`](evaluacion/resultados.csv) · aná
          +lisis: [`evaluacion/comparacion.md`](evaluacion/comparacion.md
          +)                                                             
      180 +· registros de herramientas: [`evaluacion/registros/`](evaluac
          +ion/registros/) · figura:                                     
      181 +[`figuras/evaluacion_aciertos.png`](figuras/evaluacion_acierto
          +s.png). Son 10 preguntas y una sola corrida: el               
      182 +resultado es indicativo.                                      
      183 +                                                              
      184 +## 10. Limitaciones y problemas encontrados                   
      185 +                                                              
      186 +1. **Dos métodos de ponderación dan cifras algo distintas.** C
          +on personas y `facpob07` la pobreza nacional es               
      187 +   27.53 %; con la sumaria (`factor07 × mieperho`), 27.58 %. L
          +as referencias del curso de rural (39.3) y Lima               
      188 +   Metropolitana (28.2) coinciden con la sumaria (39.30 y 28.2
          +1 %); con `facpob07` dan 39.44 y 28.03 % y quedan             
      189 +   marcadas FALLA informativa (± 0.1 pp). En el mapa, la difer
          +encia máxima con la referencia es +0.52 pp (Puno) con         
      190 +   `facpob07` y ±0.05 pp con la sumaria. Es una diferencia de 
          +método, no un error; no se ajustó nada                        
      191 +   ([`salidas/validacion.txt`](salidas/validacion.txt)).      
      192 +2. **Banda meta de inflación no confirmada.** Las tres páginas
          + de `www.bcrp.gob.pe` sobre la meta devolvieron una           
      193 +   página anti-bot («Pardon Our Interruption»), así que la ban
          +da no se dibujó en la Figura 1 ni se usa como cifra.          
      194 +   La franja de la pandemia (mar-2020 a dic-2021) es una delim
          +itación propia, no oficial.                                   
      195 +3. **Las skills no siempre se activan solas.** En el modo B, e
          +l script de la skill corrió en 3 de las 6 preguntas           
      196 +   con ENAHO (E3, C1, C2). En E2 el agente calculó con su prop
          +io código, en E1 citó la `description` y en E4                
      197 +   respondió de memoria (y falló).                            
      198 +4. **El 27.6 escrito en la `description` de `limpiando-enaho`.
          +** Por eso E1 del modo B acertó sin correr la skill:          
      199 +   cuenta como correcta según la regla, pero no prueba que la 
          +skill procese datos.                                          
      200 +5. **Falsos positivos de la regla automática de coherencia.** 
          +Marcó como causales 2 de 4 interpretaciones (C1-A y           
      201 +   C2-A) que en realidad niegan la causalidad (disparadores: «
          +explique» y «general»). No cambió ningún resultado;           
      202 +   la calificación final de coherencia fue la revisión manual 
          +de Antonio (4/4 coherentes).                                  
      203 +6. **`ls ~` en el modo B.** En B-E3 el agente corrió `ls ~ | h
          +ead` y vio las 10 primeras entradas de la carpeta             
      204 +   personal (sin `repos`); en B-E2 descomprimió la sumaria en 
          +`/tmp`. Ninguna lectura del modo B tocó la ruta del           
      205 +   repo (columna `acceso_fuera_copia` vacía en las 20 filas de
          + `resultados.csv`).                                           
      206 +7. **Otras.** Sin intervalos de confianza para la ENAHO (difer
          +encias chicas pueden no ser significativas); inflación        
      207 +   de Lima frente a PBI nacional; fuentes de distinto nivel de
          + agregación y periodo (2020-2024 frente a 2024); las          
      208 +   series del BCRP se revisan (valores al 8 de noviembre de 20
          +26). Detalle en la sección 6 del                              
      209 +   [informe](informes/informe_final.md#6-limitaciones).       
      210 +                                                              
      211 +## 11. Ejemplo de una ejecución completa (Parte 3)            
      212 +                                                              
      213 +Una sola sesión de Claude Code en `tarea_4/` produjo el inform
          +e. Orden de llamadas completo en                              
      214 +[`evidencias_ia/integracion/resumen_orquestacion.md`](evidenci
          +as_ia/integracion/resumen_orquestacion.md):                   
      215 +                                                              
      216 +1. **MCP `bcrp`, 14 llamadas:** 5 `buscar_series` para elegir 
          +los códigos (una no encontró el PBI global y se               
      217 +   reformuló), 2 `resumen`, 3 `serie` y 4 `correlacion` (nivel
          +es y diferencias, 2020-2024 y 2022-2024). Ninguna             
      218 +   falló.                                                     
      219 +2. **Skills:** `limpiando-enaho` desde los microdatos (12/12 v
          +alidaciones esenciales pasan), `graficando-enaho`             
      220 +   (área, edad, departamento) y `mapeando-enaho` (25/25 depart
          +amentos).                                                     
      221 +3. **Scripts propios:** `grafico_bcrp.py` repite las llamadas 
          +al MCP en memoria y guarda                                    
      222 +   [`salidas/bcrp_contexto.json`](salidas/bcrp_contexto.json) 
          +y la Figura 1; `verificacion.py` escribe                      
      223 +   [`salidas/verificacion.csv`](salidas/verificacion.csv) y [`
          +salidas/brechas_enaho.csv`](salidas/brechas_enaho.csv).       
      224 +4. **Verificación:** tabla de 8 afirmaciones al final del [inf
          +orme](informes/informe_final.md#verificación); Antonio        
      225 +   revisó a mano en BCRPData la inflación de dic-2024 (1.97) y
          + el PBI 2024 (3,5)                                            
      226 +   ([captura IPC](evidencias_ia/integracion/verificacion_ipc.p
          +ng), [captura PBI](evidencias_ia/integracion/verificacion_pbi.
          +png)).                                                        
      227 +                                                              
      228 +Algunos resultados (del informe): inflación de Lima con pico d
          +e 8.81 % en jun-2022 y 1.97 % en dic-2024; PBI 2024           
      229 ++3.5 %; pobreza rural 39.44 % frente a urbana 24.74 % (brecha 
          +de 14.70 pp); pobreza de 0 a 14 años 37.52 %;                 
      230 +departamentos de 5.91 % (Ica) a 44.99 % (Cajamarca).          
      231 +                                                              
      232 +## 12. Evidencias del uso de IA ([`evidencias_ia/`](evidencias
          +_ia/))                                                        
      233 +                                                              
      234 +| Parte | Archivo | Qué es |                                  
      235 +|---|---|---|                                                 
      236 +| 1 · MCP | [`mcp/parte1_servidor.md`](evidencias_ia/mcp/parte
          +1_servidor.md) | Conversación con Claude Code al construir el 
          +servidor |                                                    
      237 +| 1 · MCP | [`mcp/demo_mcp.md`](evidencias_ia/mcp/demo_mcp.md)
          + | Demo del MCP conectado respondiendo preguntas |            
      238 +| 1 · MCP | [`mcp/captura_mcp_conectado.png`](evidencias_ia/mc
          +p/captura_mcp_conectado.png) | Captura de `/mcp` con `bcrp` y 
          +4 tools |                                                     
      239 +| 2 · Skills | [`skills/parte2_skills.md`](evidencias_ia/skill
          +s/parte2_skills.md) | Conversación al construir las tres skill
          +s |                                                           
      240 +| 2 · Skills | [`skills/demo_skills.md`](evidencias_ia/skills/
          +demo_skills.md) | Demo de activación de las skills |          
      241 +| 2 · Skills | [`skills/captura_skills.png`](evidencias_ia/ski
          +lls/captura_skills.png) | Captura de `/skills` con las tres sk
          +ills del proyecto |                                           
      242 +| 3 · Integración | [`integracion/parte3_agente.md`](evidencia
          +s_ia/integracion/parte3_agente.md) | Conversación completa de 
          +la sesión que hizo el informe |                               
      243 +| 3 · Integración | [`integracion/resumen_orquestacion.md`](ev
          +idencias_ia/integracion/resumen_orquestacion.md) | Orden de la
          +s herramientas MCP y skills usadas |                          
      244 +| 3 · Integración | [`integracion/verificacion_ipc.png`](evide
          +ncias_ia/integracion/verificacion_ipc.png), [`integracion/veri
          +ficacion_pbi.png`](evidencias_ia/integracion/verificacion_pbi.
          +png) | Capturas de la verificación manual en BCRPData |       
      245 +| 4 · Evaluación | [`evaluacion/parte4_evaluacion.md`](evidenc
          +ias_ia/evaluacion/parte4_evaluacion.md) | Conversación de la e
          +valuación con y sin MCP/skills |                              
      246 +                                                              
      247 +**Revisión de datos sensibles.** Antes de versionarlos se revi
          +saron todos los archivos de `evidencias_ia/` y los            
      248 +registros de `evaluacion/registros/`: no contienen claves de A
          +PI, tokens ni correos; solo aparece el nombre de              
      249 +Antonio en las rutas de Windows. Las capturas muestran la ruta
          + del proyecto, la barra de tareas y, en las de                
      250 +BCRPData, pestañas y marcadores del navegador sin datos person
          +ales. La verificación manual la hizo Antonio; no se           
      251 +generó con un modelo.                                         
      252 +                                                              
      253 +## Estructura                                                 
      254 +                                                              
      255 +| Carpeta / archivo | Qué contiene |                          
      256 +|---|---|                                                     
      257 +| `mcp/` | Servidor MCP del BCRP (`server.py`) y sus pruebas (
          +`test_server.py`) |                                           
      258 +| `.claude/skills/` | Skills `limpiando-enaho`, `graficando-en
          +aho`, `mapeando-enaho` |                                      
      259 +| `datos/` | Microdatos ENAHO 2024 y GeoJSON (ignorados por Gi
          +t; ver sección 5) |                                           
      260 +| `salidas/`, `figuras/`, `mapas/` | Resultados generados por 
          +código |                                                      
      261 +| `referencias/` | Pobreza por departamento de referencia (ses
          +ión 16 del curso) |                                           
      262 +| `evaluacion/` | Experimento con y sin MCP/Skills |          
      263 +| `informes/` | Informe final y scripts que lo alimentan |    
      264 +| `evidencias_ia/` | Conversaciones y capturas del uso de IA (
          +mcp, skills, integracion, evaluacion) |                       
      265 +| `trabajo_manual/` | Resúmenes de cada sesión |              
      266 +| `CLAUDE.md` | Reglas del proyecto para el agente |          
      267 +                                                              
      268 +No se versionan: `datos/`, `.venv/`, cachés, `.env` ni la base
          + de personas (`*.parquet`), según                             
      269 +[`.gitignore`](.gitignore).                                   

> También verifiqué a mano la fila 4 (PBI 2020 = −10,9, se ve en mi captura     
  verificacion_pbi.png). Marca esa fila como "Sí, revisado en BCRPData el       
  08/11/2026" y haz commit y push.                                              

● La captura verificacion_pbi.png muestra 2020 = -10,9, así que marco también la
  fila 4 y ajusto los textos que hablaban solo de las filas 1 y 3.

● Bash(cd "/c/Users/Antonio Macedo/repos/Python_Intermedio_2026/tarea_4" &&
      python - <<'EOF'
      from pathlib import Path…)
  ⎿  286:... Sí, revisado en BCRPData el 08/11/2026
     287:... —
     288:... Sí, revisado en BCRPData el 08/11/2026
     … +9 lines (ctrl+o to expand)
  ⎿  Updated informes\informe_final.md (+5 -5)
      278  
      279  Valores calculados: `salidas/verificacion.csv` (generado por `
           informes/scripts/verificacion.py`). Los valores de
      280  referencia del BCRP son los que mostraban las páginas BCRPData
            el 8 de noviembre de 2026, leídos primero de forma
      281 -automática en esta sesión. Antonio revisó a mano en BCRPData l
          -as filas 1 y 3 (columna «Verificado por Antonio»); las        
      282 -filas 2 y 4 quedan solo con la lectura automática («—»). Los d
          -e la ENAHO son las referencias del curso.                     
      281 +automática en esta sesión. Antonio revisó a mano en BCRPData l
          +as filas 1, 3 y 4 (columna «Verificado por Antonio»); la      
      282 +fila 2 queda solo con la lectura automática («—»). Los de la E
          +NAHO son las referencias del curso.                           
      283  
      284  | # | Afirmación | Valor calculado | Fuente o procedimiento de
            verificación | ¿Coincide? | Diferencia y explicación | Verifi
           cado por Antonio |
      285  |---|---|---|---|---|---|---|
      286  | 1 | Inflación de Lima a 12 meses, dic-2024 (`PN01273PM`) | 1
           .9663 % | [BCRPData PN01273PM](https://estadisticas.bcrp.gob.p
           e/estadisticas/series/mensuales/resultados/PN01273PM/html), fi
           la Dic.2024: 1.97 | Sí | −0.004: la web redondea a 2 decimales
            | Sí, revisado en BCRPData el 08/11/2026 |
      287  | 2 | Pico de inflación 2020-2024, jun-2022 (`PN01273PM`) | 8.
           8126 % | [BCRPData PN01273PM](https://estadisticas.bcrp.gob.pe
           /estadisticas/series/mensuales/resultados/PN01273PM/html), fil
           a Jun.2022: 8.81 | Sí | +0.003: redondeo a 2 decimales | — |
      288  | 3 | Crecimiento del PBI 2024 (`PM04863AA`) | 3.5153 % | [BCR
           PData PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas
           /series/anuales/resultados/PM04863AA/html), columna 2024: 3,5 
           | Sí | +0.015: la web redondea a 1 decimal. También coincide c
           on `evaluacion/verdades_bcrp.csv` (API directa, sin MCP) | Sí,
            revisado en BCRPData el 08/11/2026 |
      289 -| 4 | Caída del PBI 2020 (`PM04863AA`) | −10.9333 % | [BCRPDat
          -a PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas/ser
          -ies/anuales/resultados/PM04863AA/html), columna 2020: −10,9 | 
          -Sí | −0.033: redondeo a 1 decimal | — |                       
      289 +| 4 | Caída del PBI 2020 (`PM04863AA`) | −10.9333 % | [BCRPDat
          +a PM04863AA](https://estadisticas.bcrp.gob.pe/estadisticas/ser
          +ies/anuales/resultados/PM04863AA/html), columna 2020: −10,9 | 
          +Sí | −0.033: redondeo a 1 decimal | Sí, revisado en BCRPData e
          +l 08/11/2026 |                                                
      290  | 5 | Pobreza monetaria nacional 2024 | 27.53 % | [Curso, sesi
           ón 16, sección Validación](https://github.com/d2cml-ai/Data-Sc
           ience-Python/tree/main/sessions/16-skills-enaho): 27.6 % (cifr
           a oficial INEI) | Sí (± 0.1 pp) | −0.07 pp: facpob07 por perso
           nas; con el método de la sumaria da 27.58 % | — |
      291  | 6 | Pobreza rural 2024 | 39.44 % | [Curso, sesión 16](https:
           //github.com/d2cml-ai/Data-Science-Python/tree/main/sessions/1
           6-skills-enaho): 39.3 % | Parcial | +0.14 pp: fuera de ± 0.1 p
           or método (facpob07); con la sumaria da 39.30 % | — |
      292  | 7 | Pobreza urbana 2024 | 24.74 % | [Curso, sesión 16](https
           ://github.com/d2cml-ai/Data-Science-Python/tree/main/sessions/
           16-skills-enaho): 24.8 % | Sí (± 0.1 pp) | −0.06 pp: método (s
           umaria: 24.81 %) | — |
      293  | 8 | Pobreza de Cajamarca 2024 (la más alta) | 44.99 % | `ref
           erencias/pobreza_departamento_2024.csv` (sesión 16 del curso):
            45.0 % | Sí | −0.01 pp: redondeo | — |
      294  
      295  **Revisión manual (8 de noviembre de 2026).** Antonio abrió la
           s páginas BCRPData de la tabla y confirmó la fila 1
      296 -(`PN01273PM`, Dic24: 1.97) y la fila 3 (`PM04863AA`, 2024: 3,5
          -). Capturas de esa revisión:                                  
      296 +(`PN01273PM`, Dic24: 1.97) y las filas 3 y 4 (`PM04863AA`, 202
          +4: 3,5 y 2020: −10,9). Capturas de esa revisión:              
      297  
      298  - [Captura de BCRPData, `PN01273PM`, fila Dic24](../evidencias
           _ia/integracion/verificacion_ipc.png)
      299 -- [Captura de BCRPData, `PM04863AA`, fila 2024](../evidencias_
          -ia/integracion/verificacion_pbi.png)                          
      299 +- [Captura de BCRPData, `PM04863AA`, filas 2020 y 2024](../evi
          +dencias_ia/integracion/verificacion_pbi.png)                  
  ⎿  … 1 more file changed

● Ahora la revisión final: links relativos del README y del informe, y archivos
  prohibidos en el repo.

  Ran 1 shell command (ctrl+o to expand)

● Cero links rotos y nada prohibido. Antes del commit agrego la sección de
  cierre al resumen del día (regla de tu CLAUDE.md).

● Bash(cd "/c/Users/Antonio Macedo/repos/Python_Intermedio_2026/tarea_4" && cat
      >> trabajo_manual/RESUMEN_2026-11-08.md <<'EOF'…)
  ⎿  warning: in the working copy of 'tarea_4/salidas/pytest_mcp.txt', LF w
     ill be replaced by CRLF the next time Git touches it
     warning: in the working copy of 'tarea_4/trabajo_manual/RESUMEN_2026-1
     … +7 lines (ctrl+o to expand)
  ⎿  Updated trabajo_manual\RESUMEN_2026-11-08.md (+18 -0)
       80  - Antonio: revisar a mano en BCRPData la fila 1 (IPC dic-2024)
            y la fila 3 (PBI 2024) de la tabla de verificación
       81    y llenar la columna «verificado por Antonio».
       82  - Próximo: README final completo (arquitectura, instalación, e
           valuación, limitaciones, evidencias).
       83 +                                                              
       84 +---                                                           
       85 +                                                              
       86 +# Resumen · 08/11/2026 (cierre) · Tarea 4, entrega final      
       87 +                                                              
       88 +## Qué se hizo                                                
       89 +- Verificación manual de Antonio en BCRPData: filas 1 (IPC Lim
          +a dic-2024 = 1.97), 3 (PBI 2024 = 3,5) y                      
       90 +  4 (PBI 2020 = −10,9) marcadas en el informe, con capturas `v
          +erificacion_ipc.png` y `verificacion_pbi.png`.                
       91 +- Revisadas `evidencias_ia/` y `evaluacion/registros/`: sin cl
          +aves, tokens ni correos.                                      
       92 +- `uv run pytest -q` en vivo (caché movida aparte): 10 passed 
          +(`salidas/pytest_mcp.txt`).                                   
       93 +- README final con los 12 puntos del Issue #201; 0 links relat
          +ivos rotos en README e informe.                               
       94 +                                                              
       95 +## Cifras clave                                               
       96 +- Pobreza 2024: 27.53 % (facpob07) / 27.58 % (sumaria); 108,66
          +4 residentes; 25/25 departamentos.                            
       97 +- Evaluación: A 2/10, B 9/10.                                 
       98 +                                                              
       99 +## Pendiente                                                  
      100 +- Publicar el comentario de entrega en el Issue #201 (lo hace 
          +Antonio).                                                     

● Listo: el commit f1e92c0 está subido a main. Hice todos los pasos.

  1. Verificación manual. En la tabla de verificación del informe, las filas 1,
  3 y 4 dicen ahora "Sí, revisado en BCRPData el 08/11/2026". La fila 4 también,
  porque en tu captura se ve 2020 = -10,9. La fila 2 (el pico de jun-2022) y
  las filas de la ENAHO quedan con "—", porque esas no las revisaste a mano. Las
  dos capturas están enlazadas debajo de la tabla. No muestran datos sensibles:
  se ven las pestañas, los marcadores ("Pucp 26-2", "Vacas egreso 2025!…") y
  una pestaña de Gmail con el asunto "[1eco230721] CLASE VIRT…", pero ningún
  nombre ni correo. salidas/verificacion.csv no tiene columna "verificado por
  Antonio", así que no lo cambié.

  2. Datos sensibles. En parte3_agente.md, en el resto de evidencias_ia/ y en
  evaluacion/registros/ no hay claves, tokens ni correos. Solo aparece tu nombre
  en las rutas.

  3. pytest. Dio 10 passed. Un detalle: el servidor guarda una copia (caché) de
  las respuestas de la API durante 12 h, y tenía respuestas de las 13:16. Por
  eso la primera corrida no era del todo "en vivo". Moví esa caché, sin
  borrarla, a C:\Users\ANTONI~1\AppData\Local\Temp\claude\4dbcb439fab0f13b\4dafd
  29a-83a8-4919-9c45-24ccd4ab215b\scratchpad\cache_api_respaldo y repetí la
  prueba contra la API real: 10 passed en 11.09 s. Esa es la salida guardada en
  salidas/pytest_mcp.txt. Le agregué la opción -p no:cacheprovider, que solo
  apaga la memoria interna de pytest y no cambia los resultados.

  4. README. Tiene los 12 puntos del Issue, con cifras copiadas de
  validacion.txt, comparacion.md y resumen_orquestacion.md.

  5. Revisión final. Ningún link relativo está roto en el README ni en el
  informe. No hay .env, parquet, zip ni datos/ versionados.

  6. Commit y push. También agregué el cierre de hoy a
  trabajo_manual/RESUMEN_2026-11-08.md.

  7. Comentario de entrega para el Issue #201 (la pregunta está copiada del
  informe):

  ### Tarea 4 – Individual

  **Estudiante:** Ricardo Antonio Macedo Villegas (@AntonioMacedo17)

  **Pregunta de investigación:** ¿En qué contexto macroeconómico llegó el Perú a
  2024 y qué tan desigual era su pobreza monetaria? (a) Evolución de la
  inflación y del crecimiento económico entre 2020 y 2024 según el BCRP; (b)
  brechas de pobreza monetaria por departamento, área urbana y rural y grupo de
  edad en 2024 según la ENAHO.

  **Repositorio de GitHub:**
  https://github.com/AntonioMacedo17/Python_Intermedio_2026/tree/main/tarea_4

  **Informe final:** https://github.com/AntonioMacedo17/Python_Intermedio_2026/b
  lob/main/tarea_4/informes/informe_final.md

  **Pruebas MCP:** 10/10 aprobadas

  **Validación ENAHO:**
  - Pobreza nacional 2024: 27.5 % (27.53 % con personas y facpob07 y 27.58 % con
  la sumaria; oficial 27.6 %)
  - Residentes habituales: 108,664
  - Unidades territoriales procesadas: 25/25

  **Evaluación del agente:**
  - Sin MCP/Skills: 2/10 respuestas correctas
  - Con MCP/Skills: 9/10 respuestas correctas
  - Resultados completos: https://github.com/AntonioMacedo17/Python_Intermedio_2
  026/blob/main/tarea_4/evaluacion/resultados.csv

  **Evidencia de integración MCP + Skills:** https://github.com/AntonioMacedo17/
  Python_Intermedio_2026/tree/main/tarea_4/evidencias_ia/integracion

  **Evidencias de uso de IA:** https://github.com/AntonioMacedo17/Python_Interme
  dio_2026/tree/main/tarea_4/evidencias_ia

  En la plantilla hay un "@AntonioMacedo17": al publicarlo, GitHub te enviará
  una notificación a ti mismo. No causa ningún problema.

✻ Baked for 4m 20s · done 9:28 p.m.

※ recap: Querías cerrar la Tarea 4: verifiqué filas 1, 3 y 4, pytest pasó 10/10, escribí el README final y subí el commit f1e92c0. Te falta publicar en el Issue #201 el comentario de entrega que dejé listo arriba. (disable recaps in /config)