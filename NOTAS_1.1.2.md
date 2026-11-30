# SAVIP 1.1.2 para Windows x64

Entrega Anti-Slop sobre `8c25cf0bfcf06b3a75e13b4c10920b117c8503ab`. Incorpora la nota aprobada de AS-024, el acta de conservación de las doce definiciones de 2D-3 y los cambios de comentarios y docstrings de 2D-6. Conserva la metodología de la V1.1.2 original (`6672529`). AS-001 es la única excepción numérica aprobada, limitada al desbordamiento extremo de la SSE. D1, D2 y la auditoría estadística posterior corresponden a entregas separadas.

| Artefacto calificado | Identidad |
|---|---|
| ZIP Windows x64 | 131.019.330 bytes, SHA-256 `3849d420c562fa1e406a43b2ca18e4c4e534f1be70cb3fe649875979950b8027` |
| SAVIP.exe dentro del ZIP | SHA-256 `0f68e095bb08f4da709228c3667c9a16cce8334f2d09510064fc4552dee38091` |
| Paquete | 1.578 entradas, Python 3.12.10 x64 y PyInstaller 6.22.3 |
| Calificación previa | 801/801 esenciales, incluidos 29 Golden. Cero diferencias de huellas entre padre y candidata y autocomprobación del ZIP aislado 7/7. |

## Insumos y alcance

Las pruebas esenciales, los Golden y la compilación utilizan archivos versionados y paquetes fijados disponibles desde PyPI. El ejemplo sintético puede abrirse con «Cargar archivo Excel». Para análisis reales, descargue el anexo correspondiente a su mes desde el histórico de [ICOCIV del DANE](https://www.dane.gov.co/index.php/estadisticas-por-tema/precios-y-costos/indice-de-costos-de-la-construccion-de-obras-civiles-icociv). Puede seleccionarse desde cualquier carpeta.

| Insumo opcional para repetir el caso institucional | Procedencia, ubicación y comprobación |
|---|---|
| `anex-ICOCIV-ago2026.xlsx` | DANE, ICOCIV, agosto de 2026. Copia de trabajo en una carpeta privada externa al clon. 42.186.574 bytes. SHA-256 `fd903a5f86ca96d3642d56d6bda3b6c0e8d46c0d0034b0839f56a8dcb333287d`. |
| `Prueba20-10-2026.json` | Sesión institucional privada. Requiere obtener una copia autorizada del custodio. Seleccionarla con Abrir sesión. 76.080.004 bytes. SHA-256 `2d2b2e3deffa1adbc09f38620a1a7670366f57dc5c84cda544b1e03aba2dfa3d`. |

Compruebe cada archivo con `Get-FileHash -LiteralPath <ruta> -Algorithm SHA256`. El caso privado conserva abril de 2027 (H8) como ejecución y junio de 2027 (H10) como consulta. La calificación de CSV, reapertura y exportables se hizo con la primera compilación de pruebas. Para el ZIP definitivo están documentados la composición y el control integrado. El recorrido institucional completo sobre ese ZIP, Windows sin Python instalado, escalas 125 % y 150 %, pantalla dividida y segundo monitor siguen pendientes. Los presupuestos y las sesiones institucionales se excluyen de la distribución.
