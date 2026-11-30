# SAVIP — Sistema de Análisis de Variaciones de Precios

**Versión 1.1.2** · Aplicación de escritorio para Windows x64 · Autor: **Esteban Ojeda**

Cierre Anti-Slop y 2D-6 para Windows x64. [Notas de la versión](NOTAS_1.1.2.md).

SAVIP ayuda a actualizar precios de presupuestos de obra civil con los índices **ICOCIV** (Índice de Costos de la Construcción de Obras Civiles) que publica el DANE en Colombia. Carga el anexo oficial del DANE, proyecta la serie elegida hasta la fecha objetivo del presupuesto y calcula el valor actualizado de cada actividad. Guarda el trabajo en sesiones y exporta el resultado a Excel, PDF o Word.

## Qué hace

- **Carga del anexo ICOCIV del DANE** (`.xlsx` o `.xlsb`), que el usuario descarga de la página del DANE. El repositorio no incluye ese archivo.
- **Proyecciones ICOCIV.** Proyecta la serie hasta 24 meses (H24) desde el último dato observado. Compiten 21 candidatos: 10 modelos base (interpretables y de referencia), sus variantes con estacionalidad anual Fourier K=1 y Seasonal Naive. Se elige el de menor RMSE fuera de muestra, medido con *backtesting* rectangular y ventana expansiva común a todos.
- **Fecha objetivo consultable.** Se puede cambiar el horizonte (por ejemplo H11 → H23) sobre la trayectoria ya calculada, sin volver a ejecutar el motor. Se puede deshacer y rehacer.
- **Comparación histórica de I0.** Un deslizador explora escenarios de índice base. Los valores registrados no se modifican.
- **Empalme ICCP → ICOCIV.** Lleva presupuestos con base en el antiguo ICCP al ICOCIV. La serie histórica ICCP viaja con la aplicación (`app_icociv/datos/iccp_historico.json`).
- **Resultados, sesiones y exportación.** Las sesiones se guardan en `.json`. Se exporta a Excel (5 hojas, con fórmulas), PDF y DOCX. El tema claro u oscuro se recuerda entre usos.
- Los importes se redondean con la regla económica `ROUND_HALF_UP`.

## Limitaciones estadísticas y responsabilidad

- La banda **±MAE(h)** que acompaña cada punto proyectado es el error absoluto medio histórico del *backtesting* para ese horizonte. **No es un intervalo de confianza** ni una probabilidad de cobertura.
- Las proyecciones son estimaciones a partir de la serie publicada. No garantizan el valor que el DANE publique después. Si llega un anexo más reciente, conviene actualizar los análisis con él.
- SAVIP es una herramienta de apoyo. Las cifras de cualquier presupuesto deben ser revisadas y aprobadas por el profesional responsable. El autor no asume responsabilidad por decisiones tomadas solo con los resultados del programa.

## Descarga para Windows x64

La etiqueta de esta entrega es `v1.1.2`. El archivo y su SHA-256 se identifican en [las notas](NOTAS_1.1.2.md). Consulte los [releases del proyecto](https://github.com/estebanojeda0615/SAVIP/releases).

## Usar la versión portátil

1. Extraiga **todo** el ZIP `SAVIP_1.1.2_Portatil_Windows_x64.zip`. No ejecute el programa desde dentro del ZIP.
2. Abra `SAVIP_1.1.2_Portatil\SAVIP.exe`. No hace falta instalar Python. La carpeta `_internal\` debe quedar siempre junto al EXE.
3. Cargue el anexo ICOCIV del DANE (botón «Cargar archivo Excel»). Luego use Proyecciones, Empalme y Resultados.

El ejecutable no tiene firma digital, así que Windows SmartScreen puede advertir «editor desconocido». Las instrucciones para el usuario final están en [`packaging/LEEME_PORTATIL.txt`](packaging/LEEME_PORTATIL.txt), que también va dentro del ZIP.

## Ejecutar, probar, compilar y verificar

Siga en orden la [guía para Windows](COMPILACION_WINDOWS.md). Incluye el clon de la etiqueta, el arranque desde fuente, las pruebas esenciales con sus Golden, la construcción aislada y la comprobación del ZIP descargado.

## Estructura

| Ruta | Contenido |
|---|---|
| `aplicacion.py` | Punto de entrada (interfaz o `--autocomprobacion`) |
| `app_icociv/` | Código de la aplicación: `estadistica/`, `proyeccion/`, `validacion/` (backtesting), `servicios/` (fecha objetivo, empalme, actualización), `interfaz/` (PySide6, tema, recursos SVG/PNG), `reportes/`, `exportables/`, `persistencia/` (sesiones), `datos/` (ICCP histórico) |
| `packaging/` | `SAVIP.spec` (PyInstaller, onedir), icono, metadatos de versión del EXE, `LEEME_PORTATIL.txt` |
| `scripts/` | `build_portatil.ps1` (una orden), `build_exe.ps1`, `empaquetar_portatil.py`, `verificar_lock.py`, `clean_build.ps1`, `package_release.ps1` |
| `requirements-lock.txt` | Las 32 dependencias de ejecución con versión exacta |
| `requirements-build.txt` | PyInstaller 6.22.3 y sus dependencias, con versión exacta |
| `tests/`, `pruebas/` | Pruebas automatizadas y guiones de prueba manual |
| `VERSION` | Fuente única del número de versión |

## Pruebas

El perfil esencial utiliza los datos sintéticos incluidos. Los perfiles históricos, de escritorio y con datos DANE tienen requisitos propios. La sesión institucional se obtiene del custodio según las [notas de versión](NOTAS_1.1.2.md).

## Licencia

Este repositorio todavía no declara una licencia de código abierto. Las dependencias de terceros conservan sus propias licencias: PySide6/Qt (LGPL), NumPy, pandas, SciPy, scikit-learn, statsmodels, matplotlib, ReportLab, python-docx, openpyxl, pyxlsb y otras. Quien redistribuya el ejecutable debe cumplir esas licencias. El paquete compilado incluye solo algunos de esos avisos, por ejemplo el de NumPy.
