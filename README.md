# GeoChemImp — Diagrama del Warren Index (2007)

Programa con interfaz gráfica en español para el
**diagrama del Warren Index (2007)**: (2Ca + Na + K)/Al (molar) vs
K/Al (molar), con los puntos de referencia mineralógicos
(albita-plagioclasa, caolinita-clorita, feldespato potásico-biotita,
K-mica, Na-smectita), la elipse de *Illita* y las guías de pérdida
de Na-Ca — todos calculados a partir de elementos mayores (moles).

<p align="center">
  <img src="img/vista_previa_gui.png" width="49%" alt="Vista previa de la interfaz">
</p>

## ¿Qué hace?

- **Warren Index (2007):** (2Ca + Na + K)/Al vs K/Al en base
  molar, calculado automáticamente a partir de los óxidos presentes.
- **Puntos de referencia mineralógicos** (albita/plagioclasa,
  caolinita/clorita, feldespato potásico/biotita, K-mica,
  Na-smectita), elipse de *Illita*, guías *Na-Ca Loss* y
  *Plagioclase+Albite+K-Feldspar* — conmutables desde *Opciones*.
- **Datos por grupo**: cada grupo se dibuja con su propio color y
  marcador, y va a la leyenda.
- **Base de datos editable** en la propia ventana (tabla tipo hoja de
  cálculo), con **deshacer/rehacer**, **agregar fila/columna** y
  **agrupar/desagrupar**.
- **Diálogo de Estilo**: el grupo *Líneas* dirige las guías y el
  grupo *Marcadores* dirige los puntos, con opción automática por
  grupo.
- **Exportar figura (PNG)** para el artículo o la práctica.
- Formatos de archivo: `.xlsx`, `.xls`, `.csv`, `.txt`, `.tsv`, `.dat`,
  `.tab` y `.json`.

## Instalación

### Opción A — Ejecutable (sin instalar nada)

- **Windows 10/11 (x64):** descarga `GeoChemImp.exe` (artifacts de
  [Actions](../../actions/workflows/build.yml) o releases) y ejecútalo
  con doble clic.
- **Linux (x64):** descarga `GeoChemImp`, dale permisos y ejecútalo:

  ```bash
  chmod +x GeoChemImp
  ./GeoChemImp
  ```

El ejecutable trae embebida la base de datos de ejemplo
(`data/geoquimica_simple.csv`), así que arranca ya graficando.

### Opción B — Desde el código fuente

Requiere Python 3.10+ (Anaconda/Miniconda o del sistema):

```bash
pip install -r requirements.txt
python warren_gui.py
```


## Compilar tu propio ejecutable

| Plataforma | Cómo |
|---|---|
| **Windows** | Doble clic en `build_exe.bat` (necesita Python en el PATH). Resultado: `dist\GeoChemImp.exe` |
| **Linux/macOS** | `./build_exe.sh` (o `python -m PyInstaller GeoChemImp.spec --noconfirm`). Resultado: `dist/GeoChemImp` |
| **GitHub Actions** | Actions → *Build* → *Run workflow* (o sube un tag `v*`): compila en runners de **Windows y Linux** a la vez y deja los dos binarios como artifacts descargables |

Los tres usan el mismo `GeoChemImp.spec` (PyInstaller *onefile*, sin consola,
datos de ejemplo embebidos).


## Formato de los datos

La primera hoja/tabla debe tener:

- Una columna **`Grupo`** o **`Sample`** (o `Muestra`/`Id`/`Nombre`/
  `Rock`) para identificar y agrupar las muestras.
- Columnas de óxidos en **wt %** (mínimo `Al2O3`, `CaO`, `K2O` y
  `Na2O`, de las que se calculan los moles; acepta mayúsculas y
  minúsculas indistintamente).

Ejemplo (incluido en `data/geoquimica_simple.csv`):

| Sample | type | Al2O3 | CaO | Na2O | K2O |
|---|---|---|---|---|---|
| Chacho 001 | Intrusive | 14.95 | 3.47 | 2.56 | 4.2 |
| Chacho 002 | Intrusive | 11.96 | 0.64 | 2.61 | 4.7 |

## Tutorial

Guía completa paso a paso en [TUTORIAL.md](TUTORIAL.md): carga de
datos, edición de la tabla, menús, atajos de teclado, diálogo de
estilo, referencias del diagrama y exportación.

## Referencias

- Warren, C. (2007) — *Warren Index* (título del diagrama
  original), para evaluar la alteración en términos de los
  cambios relatives de Ca, Na, K y Al.
- Puntos de referencia mineralógicos y guías del script original
  (`warren index.py`, clases de yacimientos, 2025).

## Origen y contacto

El script original del diagrama (`warren index.py`) fue escrito por el autor
durante sus clases de **Yacimientos Minerales** (Universidad de Sonora),
donde se usaba para el manejo de datos geoquímicos en las prácticas.
La versión con interfaz gráfica amplía ese script original.

**Contacto (profesor):**
Juan Manuel Hernández Cazares — juan.hernandez@unison.mx

## Licencia

[MIT](LICENSE) — Copyright (c) 2026 Juan M. Hernández C.

