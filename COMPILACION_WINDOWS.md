# Compilar SAVIP 1.1.2 en Windows x64

Esta guía produce `SAVIP.exe` y el ZIP portátil desde un clon limpio de este repositorio. Solo se necesita lo que está versionado, Python y las dependencias de PyPI. Los datos sintéticos de prueba se incluyen en el repositorio.

> El anexo ICOCIV del DANE **no** se necesita para compilar. Sí se necesita para **usar** el programa: el usuario lo descarga de la página del DANE (anexo ICOCIV, `.xlsx` o `.xlsb`) y lo carga con «Cargar archivo Excel».

## 1. Requisitos

| Requisito | Versión | Notas |
|---|---|---|
| Windows | 10 u 11, x64 | Compilación y destino |
| Python | **3.12.x de 64 bits**, referencia **3.12.10** | El lock fija ruedas `cp312` para Windows x64. Con otra versión menor (3.11, 3.13) no se instala. El instalador de python.org y el de Microsoft Store sirven |
| Git | cualquiera reciente | Para clonar |
| Internet | acceso a PyPI | Ruedas de PySide6, SciPy, NumPy, pandas, etc. (varios cientos de MB la primera vez) |
| Espacio en disco | ≥ 3 GB libres | Medido: `.venv-build` 1,2 GB; `build/` 71 MB; `dist/` 298 MB; `release/` 722 MB |
| PowerShell | Windows PowerShell 5.1 (incluido en Windows) | |

Dependencias con versión exacta:

- `requirements-lock.txt`: 32 paquetes de ejecución (PySide6 6.11.0, numpy 2.4.2, pandas 2.3.3, scipy 1.17.1, scikit-learn 1.8.0, statsmodels 0.14.6, matplotlib 3.10.9, reportlab 5.0.0, python-docx 1.2.0, openpyxl 3.1.5, pyxlsb 1.0.10, …).
- `requirements-build.txt`: PyInstaller 6.22.3, pyinstaller-hooks-contrib 2026.8, altgraph, pefile, pywin32-ctypes y setuptools.

## Reproducir la entrega desde Windows x64

Use Windows 10 u 11 x64, Git y Python 3.12.10 x64 de python.org con el lanzador `py`. En una carpeta nueva, desde PowerShell:

```powershell
git clone https://github.com/estebanojeda0615/SAVIP.git
cd SAVIP
git checkout --detach v1.1.2
if ($LASTEXITCODE) { throw "Etiqueta v1.1.2 no disponible" }
git rev-parse HEAD
py -3.12 -c "import sys, struct; assert sys.version_info[:3] == (3,12,10) and struct.calcsize('P') == 8"
py -3.12 -m venv .venv-test
.\.venv-test\Scripts\python.exe -m pip install --no-deps -r requirements-lock.txt -r requirements-test.txt
if ($LASTEXITCODE) { throw "Instalación incompleta" }
.\.venv-test\Scripts\python.exe -m pip check
if ($LASTEXITCODE) { throw "Dependencias incompatibles" }
.\.venv-test\Scripts\python.exe aplicacion.py
```

Cierre la aplicación y ejecute el perfil esencial desde la raíz. Cada archivo de pruebas se ejecuta en un proceso separado. Los 29 Golden de motor, economía, sesión y exportables forman parte de este perfil.

```powershell
.\.venv-test\Scripts\python.exe scripts\pruebas_fase0.py esenciales --junitxml=resultados/esenciales.xml
if ($LASTEXITCODE) { throw "Perfil esencial fallido" }
```

Los JUnit se escriben en `resultados/esenciales__*.xml`. Los generadores y sesiones sintéticas incluidos en `tests/fixtures/` y `tests/fixtures_dane_4g.py` permiten ejecutar el perfil desde el clon. Para generar un anexo demostrativo en la raíz:

```powershell
.\.venv-test\Scripts\python.exe -c "import sys; sys.path.insert(0,'tests'); from fixtures_dane_4g import anexo_dane_sintetico; anexo_dane_sintetico('demo_sintetica.xlsx')"
```

### Construir el ZIP por separado

Use un clon destinado a la compilación, con la misma etiqueta. El script escribe en `build/`, `dist/` y `release/`. Conserve la descarga oficial en otra carpeta. Para reproducir la selección de DLL de la compilación calificada, limite el PATH del proceso a Python y Windows. Ejecute este bloque en una ventana nueva de PowerShell.

```powershell
$pyDir = py -3.12 -c "import sys,pathlib;print(pathlib.Path(sys.executable).parent)"
$env:Path = "$pyDir;$pyDir\Scripts;$env:SystemRoot\System32;$env:SystemRoot;$env:SystemRoot\System32\WindowsPowerShell\v1.0"
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build_portatil.ps1
if ($LASTEXITCODE) { throw "Compilación incompleta" }
Get-FileHash .\release\SAVIP_1.1.2_Portatil_Windows_x64.zip -Algorithm SHA256
```

La ejecución utiliza los locks de ejecución y compilación. La reconstrucción funcional se comprueba con las versiones fijadas, las pruebas, la presencia de recursos y la autocomprobación del ejecutable extraído. Las marcas de tiempo, las DLL del sistema y el entorno pueden cambiar los bytes del ZIP reconstruido.

### Verificar los bytes distribuidos

Descargue el ZIP del Release de la etiqueta `v1.1.2` en una carpeta separada. En esa carpeta ejecute:

```powershell
$zip = (Resolve-Path .\SAVIP_1.1.2_Portatil_Windows_x64.zip).Path
if ((Get-FileHash $zip -Algorithm SHA256).Hash -ne '3849d420c562fa1e406a43b2ca18e4c4e534f1be70cb3fe649875979950b8027') { throw 'SHA-256 del ZIP distinto' }
$destino = Join-Path $env:TEMP ('SAVIP-verificacion-' + [guid]::NewGuid())
Expand-Archive -LiteralPath $zip -DestinationPath $destino
$exe = Join-Path $destino 'SAVIP_1.1.2_Portatil\SAVIP.exe'
$p = Start-Process $exe -ArgumentList '--autocomprobacion' -PassThru -Wait -RedirectStandardOutput "$destino\verificacion.txt"
Get-Content "$destino\verificacion.txt"
if ($p.ExitCode -ne 0) { throw "Falló la autocomprobación" }
```

El hash comprueba la identidad byte a byte con el portátil calificado. El resultado esperado al ejecutarlo es 7/7 y código 0.


Qué hace `build_portatil.ps1`:

1. **`scripts\build_exe.ps1`**
   - Comprueba Python 3.12 de 64 bits.
   - Crea desde cero `.venv-build\` dentro del clon.
   - Instala `requirements-lock.txt` y `requirements-build.txt` con `--no-deps` y ejecuta `pip check`.
   - Verifica las 32 versiones con `scripts\verificar_lock.py` y deja el registro en `release\verificacion_lock.json`.
   - Ejecuta 3 pruebas previas.
   - Limpia `build\` y `dist\` y ejecuta `PyInstaller packaging\SAVIP.spec --noconfirm --clean`.
   - Comprueba los recursos empaquetados y ejecuta `SAVIP.exe --autocomprobacion`. La compilación se aborta si falla.
2. **`scripts\empaquetar_portatil.py`**
   - Arma `release\SAVIP_1.1.2_Portatil_Windows_x64.zip` con una sola carpeta raíz `SAVIP_1.1.2_Portatil\`, que contiene `SAVIP.exe`, `_internal\` y `LEEME_PORTATIL.txt`.
   - Verifica el CRC de todas las entradas y escribe el `.sha256`.
3. **Prueba del ZIP extraído.** Lo extrae en una carpeta temporal y ejecuta allí `SAVIP.exe --autocomprobacion`, sin variables `PYTHON*`, `VIRTUAL_ENV` ni `CONDA*`.

Tiempo medido en el equipo de referencia (Windows 11, Python 3.12.10) desde un clon limpio: **6 minutos** en total, con la caché de pip del equipo ya poblada. Sin caché, la descarga de las ruedas añade un tiempo que depende de la conexión.

## 3. Salidas

| Ruta | Contenido |
|---|---|
| `dist\SAVIP\` | Distribución *onedir*: `SAVIP.exe` + `_internal\` (unos 1617 archivos) |
| `release\SAVIP_1.1.2_Portatil_Windows_x64.zip` | Paquete portátil para entregar (1.578 entradas en el ZIP calificado) |
| `release\SAVIP_1.1.2_Portatil_Windows_x64.zip.sha256` | Huella SHA-256 del ZIP |
| `release\SAVIP-1.1.2-windows\` | Copia de `dist\SAVIP` con `VERSION.txt` (la genera `build_exe.ps1`) |
| `release\verificacion_lock.json`, `release\autocomprobacion.txt` | Evidencia de la compilación |

`SAVIP.exe` necesita su carpeta `_internal\` al lado. No distribuya el EXE solo.

El SHA-256 del ZIP **no** coincide bit a bit con el de otra compilación, porque PyInstaller y el ZIP guardan marcas de tiempo. La reproducibilidad que se garantiza es funcional: las mismas versiones, los mismos archivos y la misma autocomprobación.

## 4. Verificar el EXE

```powershell
$v = Get-Content VERSION
(Get-Item "dist\SAVIP\SAVIP.exe").VersionInfo.ProductVersion
Start-Process dist\SAVIP\SAVIP.exe -ArgumentList --autocomprobacion -Wait -NoNewWindow -PassThru -RedirectStandardOutput auto.txt | Select-Object ExitCode
Get-Content auto.txt
Get-FileHash "release\SAVIP_${v}_Portatil_Windows_x64.zip" -Algorithm SHA256
```

- `ProductVersion` debe ser `1.1.2`.
- `ExitCode` debe ser `0`, y `auto.txt` debe mostrar «Autocomprobacion de SAVIP 1.1.2» con 7/7 comprobaciones.
- Después, abra `SAVIP.exe` con doble clic. La ventana se titula «SAVIP v1.1.2 — Sistema de Análisis de Variaciones de Precios».

## 5. Pruebas focalizadas

`build_exe.ps1` ya ejecuta 3 pruebas antes de compilar:

- `test_imports_modulos.py`
- `test_empalme_iccp_icociv.py`
- `test_auditoria_formulas_estadisticas.py`

La prueba de rutas de empaquetado se ejecuta así, desde la raíz del clon y con el entorno que crea el script:

```powershell
$env:QT_QPA_PLATFORM = "offscreen"
.\.venv-build\Scripts\python.exe -m pip install pytest==9.1.1
.\.venv-build\Scripts\python.exe -m pytest -q -p no:cacheprovider tests\test_rutas_empaquetado.py
```

pytest no forma parte del lock. Si lo instala en `.venv-build`, `verificar_lock.py` lo detectaría como paquete adicional, pero no pasa nada: `build_exe.ps1` recrea el entorno desde cero en cada compilación.

El perfil esencial incluye las sesiones sintéticas comprimidas en tests/fixtures/sesiones_sinteticas. Los perfiles adicionales históricos, de GUI y DANE se describen en scripts/pruebas_fase0.py y tienen requisitos propios.

## 6. Errores típicos

| Síntoma | Causa y solución |
|---|---|
| `Se requiere Python 3.12` | `python` apunta a otra versión. Instale Python 3.12 x64 o ponga su ruta primero en el PATH |
| `No se pudo ejecutar scripts…` / «la ejecución de scripts está deshabilitada» | Use `powershell -ExecutionPolicy Bypass -File …`, como en el paso 2 |
| `Fallo la instalacion de requirements-lock.txt` | Sin acceso a PyPI, proxy, o Python que no es 3.12 x64 |
| `El entorno de compilacion no reproduce requirements-lock.txt` | Un paquete difiere o sobra (por ejemplo, pytest instalado a mano). Vuelva a ejecutar el script: recrea `.venv-build` |
| `La autocomprobacion fallo` | Revise `release\autocomprobacion.txt` y `%LOCALAPPDATA%\SAVIP\logs`. Para depurar con consola: `.\scripts\build_exe.ps1 -Diagnostico` (genera `SAVIP-debug.exe`) |
| Mensajes `NativeCommandError` con `INFO:` de PyInstaller | No son errores: PyInstaller escribe sus mensajes por stderr. Lo que cuenta es el código de salida |
| SmartScreen «editor desconocido» al abrir el EXE | El EXE no está firmado. «Más información › Ejecutar de todas formas» si lo compiló usted |
| Ruta del clon muy larga | Clone en una ruta corta, por ejemplo `C:\src\SAVIP` |

## 7. GitHub Actions

`.github/workflows/build-windows.yml` se ejecuta solo a mano (*Actions › build-windows › Run workflow*):

- Usa `windows-latest` x64, Python 3.12.10 y `scripts\build_portatil.ps1`.
- Publica como artefacto el ZIP, su `.sha256`, `verificacion_lock.json` y `autocomprobacion.txt`.
- No hace commits, push ni releases, y no usa secretos.

El *runner* puede cambiar de imagen de Windows. Las versiones de Python y de todas las dependencias quedan fijadas.

## 8. Limpieza

```powershell
.\scripts\clean_build.ps1 -TodoIncluidoRelease
Remove-Item .venv-build -Recurse -Force
```
