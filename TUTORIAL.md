# Tutorial de GeoChemImp Warren (Warren Index 2007)

Guía paso a paso de la interfaz gráfica. El programa abre con la base
de datos de ejemplo (`geoquimica_simple.csv`) ya cargada y graficada.

## 1. La ventana

```
┌────────────────────────────────────────────────────────────┐
│ GeoChemImp                                                 │
├────────────────────────────────────────────────────────────┤
│ Archivo   Edicion   Opciones   Ayuda                       │
├────────────────────────────────────────────────────────────┤
│   geoquimica_simple.csv                                    │
├───────────────────────┬────────────────────────────────────┤
│   Base de Datos       │    Visualización de datos          │
│  (tabla editable)     │                                    │
│                       │   (Warren Index 2007)              │
└───────────────────────┴────────────────────────────────────┘
```

- **Panel izquierdo — Base de Datos:** tabla editable. Es la misma base
  que se grafica: lo que escribes aquí aparece en el diagrama.
- **Panel derecho — Visualización:** el diagrama.
- La barra gris bajo los menús muestra el archivo cargado.
- La división entre paneles se arrastra con el splitter central.

## 2. Cargar tus datos

**Archivo → Abrir datos...** (`Ctrl+O`)

Formatos aceptados: `.xlsx`, `.xls`, `.csv`, `.txt`, `.tsv`, `.dat`,
`.tab`, `.json`.

El programa reconoce las columnas automáticamente (sin mayúsculas ni
acentos de por medio):

- `Grupo` o `Sample` (o `Muestra`, `Id`, `Nombre`, `Rock`) identifica
  filas y agrupa puntos.
- Óxidos en wt %; **mínimo indispensable:** `Al2O3`, `CaO`, `K2O` y
  `Na2O` (de las que se calculan los moles del índice).

> Si no hay columna `Grupo`, la primera columna se toma como Grupo.

**Archivo → Nueva base de datos (vacía)** (`Ctrl+N`) crea una tabla
nueva y una fila en blanco.

## 3. Editar la tabla

Todo se edita directo en la tabla:

- **Doble clic** (o F2) en una celda abre el editor.
- **Edicion → Agregar fila / Agregar columna.**
- **Edicion → Deshacer / Rehacer** (`Ctrl+Z` / `Ctrl+Y`): hasta 50
  pasos, incluyendo ediciones de celda.
- **Edicion → Agrupar datos** ordena las filas por grupo (orden de
  primera aparición); **Desagrupar** restaura el orden anterior a
  agrupar.
- El diagrama se recalcula solo; si algo quedó a medias,
  **Archivo → Recalcular diagrama** (`Ctrl+R`).

## 4. Guardar

**Archivo → Guardar tabla como...** (`Ctrl+S`) — `.xlsx`, `.csv`,
`.json` o texto tabulado. El índice (Grupo/Muestra) se preserva.

## 5. El diagrama

- **Ejes:** (2Ca + Na + K)/Al (molar) horizontal vs K/Al (molar)
  vertical, escala cuadrada.
- **Warren Index** calculado automáticamente a partir de los moles
  de los óxidos presentes (Al₂O₃, CaO, K₂O, Na₂O).
- **Referencias:** 5 puntos minerales, elipse de *Illite*, guías
  *Na-Ca Loss*, *Plagioclase+Albite+K-Feldspar*, línea vertical en
  1, diagonal 1:1 y traceadas discontinuas.
- **Puntos:** un color y marcador por grupo (ciclo automático),
  leyenda con los grupos.

## 6. Referencias del diagrama

**Opciones → Referencias minerales y guías** — desmárcalas si
estorban; el gráfico se actualiza al instante.

## 7. Diálogo de Estilo

**Edicion → Estilo...** (`Ctrl+E`), dos grupos de controles:

- **Líneas:** estilo (sólida/discontinua/punteada/trait), color y
  grosor — aplica a las guías y traceadas del diagrama.
- **Marcadores (puntos de datos):** marcador, color y tamaño — aplica
  solo a los puntos de datos. En *Automático (por grupo)* cada grupo
  recibe un color y marcador del ciclo; en *Ninguno* se ocultan.

Pulsa **Aplicar** para ver el resultado.

## 8. Exportar la figura

**Opciones → Exportar figura (PNG)...** — elige carpeta, nombre y
resolución. La figura se exporta como está en pantalla (campos,
líneas, grupos y leyenda).

## 9. Atajos de teclado

| Atajo | Acción |
|---|---|
| `Ctrl+N` | Nueva base de datos |
| `Ctrl+O` | Abrir datos |
| `Ctrl+S` | Guardar tabla como |
| `Ctrl+R` | Recalcular diagrama |
| `Ctrl+Q` | Salir |
| `Ctrl+Z` / `Ctrl+Y` | Deshacer / Rehacer |
| `Ctrl+E` | Diálogo de Estilo |

## 10. Ejecutar sin interfaz instalada (opcional)

```bash
# Linux
chmod +x GeoChemImp && ./GeoChemImp

# Windows: doble clic en GeoChemImp.exe
```

Para compilar tu propia versión: `build_exe.bat` (Windows) o
`./build_exe.sh` (Linux), o bien el workflow de GitHub Actions que
compila en las dos plataformas. Detalles en el [README](README.md).
