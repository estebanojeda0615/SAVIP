# SAVIP V1.1.2 · Acta de cierre de la evaluación 2D-3 y propuesta de 2D-6

24 de noviembre de 2026 · Rama `maintenance/v1.1.2-codex-recepcion-auditoria` · HEAD `8c25cf0bfcf06b3a75e13b4c10920b117c8503ab`

**Decisión aprobada.** Se cierra la evaluación 2D-3 con **NO-GO para el retiro conjunto**. Se conservan las doce definiciones y las pruebas que ejercen el clasificador heredado, incluida la del punto no finito. Se mantiene la entrega del punto finito con MAPE indefinido, las demás métricas disponibles y la comunicación pública de la versión. El borrador de 2D-6 queda para revisión. La referencia sigue siendo la V1.1.2 original empaquetada, fuente `6672529`, con AS-001 como única excepción numérica de Anti-Slop.

## Estado al retomar

| Lugar | Hecho comprobado localmente | Estado de la entrega |
|---|---|---|
| Checkout oficial `C:\Users\Esteban\Documents\ChatGPT\SAVIP\SAVIP_CODEX` | Rama y HEAD coinciden. El índice coincide con HEAD y los 761 archivos rastreados coinciden con la extracción de recepción, admitiendo LF/CRLF. `AGENTS.md` es el único archivo sin seguimiento. La nota de AS-024 está ausente. | El checkout sigue fuera de las raíces de escritura. Incorporación oficial de la nota y del acta pendiente. |
| Copia parcial del turno anterior `SAVIP_cierre_2D6_1795575629420` | La copia `padre` coincide con la base. En `candidata` había una nota nueva y seis archivos Python modificados. Los tres logs de Golden y huellas tienen longitud cero. Faltan el JUnit y las dos huellas de esa corrida. | Se preservó el trabajo parcial y se usó para redactar el diff. Esos lanzamientos carecen de resultados acreditables. |
| AS-024 | El parche aprobado añade las nueve líneas de `10_CIERRE_DOCUMENTAL_AS024.md`. En la preparación anterior se aplicó en copia y se cotejaron los archivos preexistentes. En este turno se verificó nuevamente su aplicabilidad en lectura. | Se entrega el texto exacto y se incluye en el parche documental. La matriz permanece intacta. |
| 2D-6 | Diff revisable de comentarios y docstrings sobre el padre. Se excluyeron del borrador las tres bajas de imports del tanteo anterior. | Propuesta. **Aplicabilidad y estructura comprobadas; validación de ejecución pendiente.** |

La nota AS-024 registra C-ALC-002 con la referencia histórica a `_mayor_horizonte_con` y distingue su criterio del máximo admisible de `_mayor_horizonte_permitido`. C-SEL-001 conserva `_seleccionar_modelo_rectangular` y la diferencia textual aceptada frente a `6672529`. SHA-256 del parche aprobado de solo nota: `8f5ed065001188887e40c0fac8c28f86bf38c14b4b27d07fecfa7bbbc2f661b6`.

## Disposición individual de 2D-3

**Las doce quedan conservadas.** El número de línea identifica la definición en `app_icociv/proyeccion/servicio_proyeccion.py` del padre. Las condiciones de la última columna servirían para abrir una evaluación futura. Requieren autorización y comparación exacta frente al padre real de esa intervención y frente a la referencia original.

| Definición | Consumidores o contrato que justifican conservarla | Condición para reconsiderar |
|---|---|---|
| `_seleccionar_horizonte_permitido` · 3263 | El inventario no detectó llamadas ejecutables. C-ALC-003 exporta su ubicación. | Resolver el tratamiento documental de la fila. Cotejar H solicitado/entregado, modelo, índice y trayectoria con `test_efg_horizonte_solicitado_no_cambia_modelo_ni_trayectoria`. |
| `_aplicar_salvaguarda_benchmarks` · 3142 | La llaman o inspeccionan remediación R2 y cierre metodológico. C-SAL-001 publica su ubicación. | Migrar esas lecturas y cotejar las dos pruebas PS01, el modelo entregado, SSE/RMSE y los campos públicos de salvaguarda. |
| `_puntaje_rmse_ponderado` · 3112 | La salvaguarda heredada usa su puntuación. | Resolver primero ese consumidor y cotejar orden, empates y pares comunes con PS01 y la prueba de selección rectangular de `test_metodologia_n0_12_h24`. |
| `_backtesting_por_modelo_horizonte` · 2350 | La usan el puntaje ponderado y el evaluador. | Resolver ambos usos y comparar W, orígenes, RMSE y MAE por paso con PS02. |
| `_evaluar_horizontes_proyeccion` · 2533 | Usada por la salvaguarda, inspeccionada por fundamentación, cierre e integración FHG. El espía de fase 1A obtiene la función por nombre. C-ALC-001 cita su ubicación. | Migrar el espía y contrastar la tabla de los 24 pasos y la respuesta sin errores finitos comunes. Conservar la guarda AST de la ruta vigente y cotejar la matriz. |
| `_clasificar_evidencia_horizonte` · 2740 | La llama el evaluador. Su veto explícito de punto no finito y sus lectores AS-007 siguen protegidos. | Resolver la incidencia funcional por separado, migrar los consumidores y contrastar punto, permiso, estado, razón y avisos de ambos casos. Conservar la prueba inversa de punto finito con banda incalculable. |
| `_estado_por_horizonte` · 2416 | El clasificador produce estados con su ayuda. | Resolver el clasificador y cotejar estados y advertencias en horizonte corto y extendido, incluida la prueba de escasez con n=36, 37 y 41. |
| `_mensaje_horizonte_no_permitido` · 3308 | La rama denegada del clasificador construye su mensaje con esta función. | Proteger por separado el motivo de punto imposible y el de falta de evidencia común para elegir modelo. |
| `_comparacion_desde_backtesting` · 2486 | Usada en el evaluador y en pruebas de cierre metodológico. | Migrar ensayos directos. Cotejar las métricas, la decisión y el texto público frente a los benchmarks, además de PS01 y PS02. |
| `peor_que_benchmark_naive` · 2451 | La invoca la comparación heredada. C-BEN-002 exporta su ubicación y su lectura descriptiva frente a uno. | Proteger la ficha y la lectura con razón = 1, razón > 1 y benchmark como modelo. Migrar `test_la_comparacion_con_el_benchmark_es_frente_a_uno`. |
| `_tipo_uso_horizonte` · 2362 | Auxiliar compartido con el antiguo 2D-1. El clasificador sigue leyendo su rótulo. | Resolver el último consumidor y cotejar rótulos a ambos lados de las fronteras en sesiones y exportables. |
| `_mayor_horizonte_permitido` · 3274 | Auxiliar compartido con el antiguo 2D-1. La salvaguarda lo llama dos veces. BGHC y cierre metodológico prueban huecos entre horizontes permitidos. | Resolver esas lecturas. Verificar H1 permitido, H2 denegado y H3 permitido → máximo 3; todos denegados → 0. Cotejar reapertura heredada y las 17 columnas históricas. |

**Ubicaciones que se exportan.** En `app_icociv/estadistica/criterios.py`, C-ALC-001 remite al evaluador, C-ALC-003 al selector de horizonte, C-SAL-001 a la salvaguarda y C-BEN-002 a la comparación con el benchmark naive. Ninguno de los parches modifica ese archivo. La nota aprobada de AS-024 trata únicamente C-ALC-002 y C-SEL-001.

**Consumidores residuales.** Los dos `test_p0c_*` importan el clasificador. En el diagnóstico archivado su recolección falló por la ausencia de `tests.test_p0c_retiro_intervalos_no_sustentados`. BGHC importa el clasificador y consulta el máximo admisible en H1–H3. R3 ya usa `_texto_evidencia_oos` y conserva la protección migrada en `test_as007_contratos_r3_vigentes.py`. El script AS-028 `pruebas/prueba_horizonte_dinamico_ui_reportes.py` ya está desacoplado de las doce; conserva su recorrido manual. Permanecen asimismo los controles de fundamentación, presentación, remediación R2, vocabulario VC, P0-G, cierre metodológico, integración FHG y la guarda 1A que usa `getattr`.

## Incidencia funcional independiente · Proyección generada con índice solicitado vacío

**Estado: abierta para un lote de producto.** El ensayo archivado usó 36 meses y H1. Después de seleccionar el modelo lineal, sustituyó en memoria el primer punto de la trayectoria por `NaN`. La API devolvió `proyeccion_generada=True`, `accion=permitir` e `indice_proyectado=None`. El clasificador heredado devolvió `permitido=False` y `clasificacion=no_viable`. La fuente de la original y la recepción reprodujeron la diferencia. Se conserva `test_g7_un_punto_no_finito_sigue_bloqueando`. Para una futura corrección se deberá acordar la respuesta pública ante NaN e infinito y verificar que el caso de punto finito con banda incalculable continúa entregándose.

**MAPE.** Con el mes 13 en `5e-13`, el ensayo archivado obtuvo MAPE indefinido, punto **128.15184323958317** y RMSE y MAE **109.29527368604685**. Se conserva la respuesta pública actual y el tratamiento de las métricas definidas. El aviso específico «MAPE no calculable para este horizonte» sigue perteneciendo al clasificador heredado. D1, D2 y la incidencia del punto quedan registrados fuera de esta limpieza.

## Propuesta de 2D-6

| Archivo | Cambio propuesto |
|---|---|
| `app_icociv/estadistica/analisis_series.py` | Corregir dos referencias a la antigua función de máximo y describir la función diagnóstica de la continuidad y de Ljung-Box. |
| `app_icociv/interfaz/presentacion_resultados.py` | Explicar cómo se reconstruye el estado en una sesión que carece de `resultado_horizonte_solicitado`. |
| `app_icociv/proyeccion/servicio_proyeccion.py` | Identificar el veto del punto como histórico y aclarar la lectura vigente del diagnóstico de banda y cobertura. |
| `app_icociv/reportes/contenido.py` | Aclarar de dónde proceden los estados y clasificaciones leídos por el informe. Conservar los diccionarios y sus rótulos. |
| `tests/test_cierre_metodologico.py` | Precisar qué comprueba el ensayo histórico del máximo con huecos y a qué ruta pertenecen las heurísticas. |
| `tests/test_fase2c_contratos_vigentes.py` | Actualizar la descripción del módulo de contratos de la ruta rectangular. |

**Imports.** El tanteo anterior proponía retirar `aplicar_ajuste_calendario`, `eneros_en_horizonte` y `calcular_metricas`. El diff documental conserva los tres nombres. Una lectura estática local no descarta consumidores externos del espacio de nombres. También conserva `UMBRAL_RRMSE_PEOR_BENCHMARK` y `TOLERANCIA_RRMSE_BENCHMARK`, que una prueba histórica lee a través de `servicio_proyeccion`.

## Disposición de los 31 hallazgos de auditoría

La numeración corresponde a `M460_2bcfa648_03_MATRIZ_HALLAZGOS_ANTISLOP.csv`. La disposición indica qué hacer **en este cierre**. «Retirado» identifica el defecto o la dependencia especificados y la evidencia histórica de su resolución. «Conservado» también comprende elementos que requieren caracterización separada antes de modificarlos.

| ID | Disposición | Justificación |
|---|---|---|
| AS-001 | Retirado | La fase 1B corrigió el desbordamiento del RMSE informativo. Única excepción numérica aprobada. |
| AS-002 | Conservado | Los normalizadores de período sirven a formatos persistidos y visibles distintos. Una unificación requiere caracterizar esos contratos. |
| AS-003 | Conservado | De las 31 definiciones del inventario 2C, 19 ya se retiraron y 12 se conservan por decisión expresa. |
| AS-004 | Conservado | Hay consumidores del CSV de 100 columnas y lecturas de sesiones antiguas. D1 y D2 tienen decisiones de producto independientes. |
| AS-005 | Conservado | Los auxiliares de UI y utilidades requieren verificar llamadas, uso en pruebas y formatos de sesión individualmente. |
| AS-006 | Retirado en el alcance de 1A | Las propiedades de selección se trasladaron al selector rectangular. Los contratos históricos residuales están identificados en 2D-3. |
| AS-007 | Bloqueado parcialmente | Hay fixtures y pruebas migrados. Los dos P0-C y BGHC conservan dependencias; los fallos históricos necesitan seguimiento por ID y motivo. |
| AS-008 | Diferido a producto | El ciclo de vida de las animaciones requiere verificación de liberación y comportamiento en Qt. |
| AS-009 | Diferido a producto | Registrar trazas en trabajadores cambia la salida de diagnóstico. |
| AS-010 | Conservado | Reorganizar imports privados de Excel, sesiones y widgets cambia dependencias entre módulos. |
| AS-011 | Conservado | Las validaciones económicas y estadísticas tienen reglas y mensajes propios que deben cotejarse antes de compartir implementación. |
| AS-012 | Conservado | Centralizar trabajadores exige proteger estados de ocupado, finalización y errores de la ventana. |
| AS-013 | Bloqueado | Retirar la selección automática residual requiere resolver el contrato de los llamadores directos de backtesting. |
| AS-014 | Conservado | La banda continúa como diagnóstico interno; P0-C/IC95 sigue cancelado en las salidas públicas. |
| AS-015 | Conservado | Descomponer el motor excede la corrección de referencias y exige caracterización de todas sus salidas. |
| AS-016 | Conservado | Las tres clases de fila del CSV conservan orden, vacíos y columnas históricas. |
| AS-017 | Conservado | Los scripts de empaquetado quedan para su fase y requieren verificar consumidores de distribución. |
| AS-018 | Diferido a producto | Cambiar textos visibles o reglas de reconocimiento de cabeceras afecta entradas o mensajes. |
| AS-019 | Diferido a producto | El contraste afecta el tema visual y requiere comprobar ambos modos. |
| AS-020 | Diferido a producto | Títulos, signos y marcadores de vacío son contenido visible. |
| AS-021 | Conservado con propuesta parcial | Se entrega la corrección focalizada de referencias obsoletas; el resto del historial técnico se conserva. |
| AS-022 | Conservado | Separar sentencias de forma masiva introduce cambios ajenos a las referencias identificadas. |
| AS-023 | Conservado | Elegir entre componentes de tarjeta exige revisar uso, estado y apariencia. |
| AS-024 | Conservado | Matriz íntegra; las dos decisiones aprobadas quedan en nota externa a la matriz. Incorporación oficial pendiente. |
| AS-025 | Conservado | La consolidación de helpers exige probar equivalencia por llamador, en especial períodos y selección de controles. |
| AS-026 | Conservado | La migración de colores a tokens se revisaría junto con el tema y sus valores efectivos. |
| AS-027 | Conservado | La normalización global del BOM es independiente y produciría un diff amplio. |
| AS-028 | Conservado | Los scripts manuales siguen siendo consumidores de API. El auxiliar restaurado en `7993060` continúa fuera de este retiro. |
| AS-029 | Diferido a producto | Cambiar el hilo de validación y los repintados modifica la interacción durante la carga. |
| AS-030 | Conservado | La separación de responsabilidades de los widgets requiere pruebas de sesión, señales y navegación. |
| AS-031 | Diferido a producto | El criterio visual para los iconos requiere una decisión de diseño. |

El inventario de **31 definiciones AS-003** es distinto de los 31 hallazgos anteriores. La lectura nueva de `01_INVENTARIO_DEFINICIONES_AS003.csv` frente a las definiciones AST de los módulos en recepción confirma 10 ausencias de 2D-4, una de 2D-5, dos de 2D-2 y seis de 2D-1. Las once de 2D-3 y la compartida marcada 2D-1/2D-3 están presentes. La tabla individual de este informe registra las doce.

## Evidencias, límites y pendientes

**Controles nuevos de este turno.** Inspección local de rama, HEAD, índice, archivos rastreados y elementos sin seguimiento. Lectura de `AGENTS.md`, del plan y cierre previos y de `SAVIP_2D3_informe_preparacion.md` (SHA-256 `fd6bf2a2712d35416e83fbf726f905c97a681592584b28afb40590767109209f`). `git apply --no-index --check` y `--numstat` aceptaron el parche de la nota y la propuesta de 2D-6 sobre la copia padre. En los seis archivos, el AST coincide después de excluir los docstrings y las posiciones de origen. Esto verifica que el diff preserva importaciones, llamadas, literales ejecutables y aserciones. El texto fuente de las doce definiciones coincide íntegramente; el archivo de la matriz está fuera del diff. Los docstrings propuestos sí cambiarían para quien consulte `__doc__`.

**Evidencia archivada.** Las dos sondas de 2D-3 obtuvieron JSON idéntico en `6672529` y `8c25cf0`. Los 29 Golden y 801 esenciales corresponden al cierre anterior de 2D-1. Al preparar 2D-3, la revisión automática rechazó la batería ampliada de recepción por telemetría HTTPS hacia `dc.services.visualstudio.com`. Para los tres logs vacíos del tanteo de 2D-6 no hay un motivo acreditado en esos archivos. No se les atribuye ese rechazo ni un resultado aprobado.

**Pendiente.** Incorporar el cierre documental desde un checkout escribible. Revisar el diff de 2D-6 y, si se autoriza su aplicación, validar la huella padre/candidata, los Golden de motor, economía, sesiones y exportables y las pruebas focalizadas y esenciales correspondientes. En este turno se usaron únicamente lecturas y comprobaciones locales, sin batería ampliada ni solicitudes de red.
