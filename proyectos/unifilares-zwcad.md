[← Volver a todos los proyectos](../README.md)

# Unifilares de Excel a ZWCAD

> Rellenas una tabla de circuitos en Excel y un programa en AutoLISP dibuja el esquema unifilar completo en ZWCAD, con los símbolos de CADprofi.

Macro · octubre de 2026 · *Descarga: próximamente*

## El problema

Dibujar un esquema unifilar a mano en CAD lleva horas: colocar la barra, un magnetotérmico y un diferencial por circuito, rellenar sus datos, dibujar el cable con las rayas de los conductores y poner el receptor. Y si cambia un dato del cuadro, hay que redibujar.

## La solución

Los datos del cuadro se escriben en Excel, una fila por circuito, y el comando `UNIFILAR` dibuja el esquema entero de una vez: barra, protecciones con todos sus atributos, cable y receptor. Si algo no te gusta, deshaces con `U`, corriges el Excel y lo vuelves a lanzar.

```
══════╤══════════╤══════════╤══════   ← barra
      │          │          │
    [-F1]      [-F2]      [-F3]       ← magnetotérmico (tag, potencia, tensión, calibre)
    [-Q1]        │        [-Q3]       ← diferencial (opcional)
     ///        //         ///        ← cable con una raya por conductor
  Alumbrado   Tomas     Cocina        ← receptor
```

## Cómo funciona por dentro

- **Excel** con dos hojas: *Circuitos* (los datos) y *Catalogo*.
- La hoja se exporta a **CSV**, que el programa lee línea a línea.
- **`unifilar.lsp`** es un programa en **AutoLISP**, el lenguaje de programación de AutoCAD y ZWCAD. Recorre cada fila y, por cada circuito:
  1. dibuja la derivación desde la barra;
  2. inserta el bloque de magnetotérmico de CADprofi (`cpelv_e07_CP_01_0000_t1`) y rellena sus atributos;
  3. si `DIFERENCIAL` es `SI`, inserta debajo el diferencial (`cpelv_e07_CP_03_0000_t1`);
  4. dibuja el cable y tantas rayas inclinadas como conductores indique `CABLE` (lo que va antes de la `x`);
  5. escribe el receptor al final.
- Las líneas van a la capa `UNIF_LINEAS` y los textos a `UNIF_TEXTOS`; se crean solas.
- Todo el dibujo se agrupa en una sola operación, por eso un `U` lo deshace entero.

## Qué aparece en el dibujo

| Columna del Excel | Dónde sale |
|---|---|
| `CIRCUITO` | Texto sobre la barra |
| `TAG_MT`, `POTENCIA_KW`, `TENSION_V`, `CALIBRE_A` | Atributos del magnetotérmico |
| `DIFERENCIAL` | `SI` inserta el diferencial bajo el magnetotérmico |
| `TAG_DIF`, `CALIBRE_DIF_A`, `SENSIBILIDAD_MA` | Atributos del diferencial |
| `CABLE` | Texto junto al cable; el número antes de la `x` da las rayas |
| `RECEPTOR` | Texto al final del cable |

## Guía de uso

**Necesitas:** ZWCAD con CADprofi, Microsoft Excel, el libro `unifilar.xlsx` y el programa `unifilar.lsp`.

1. **Rellena la hoja Circuitos.** Una fila por circuito, desde la fila 2; no cambies los encabezados.
   - Números **sin unidades**: `16`, no `16A`. El programa añade A, V, kW y mA.
   - `DIFERENCIAL` admite `SI` o `NO`. Con `NO`, deja vacíos sus tres campos.
   - `CABLE` empieza por el número de conductores y una `x`: `3x2,5 mm2`.
2. **Exporta a CSV.** Haz clic en la pestaña Circuitos, pulsa <kbd>F12</kbd>, llámalo `circuitos` y elige **CSV (delimitado por comas)**. Acepta los avisos y **cierra el CSV** en Excel.
   > No uses «CSV UTF-8»: añade caracteres invisibles al principio y el programa no reconoce el primer encabezado.
3. **Prepara el dibujo.** Ábrelo en ZWCAD; debe contener los dos bloques de CADprofi. Si no, inserta una vez un magnetotérmico y un diferencial con CADprofi. No ejecutes `PURGE` antes, porque borraría sus definiciones.
4. **Carga el programa.** Escribe `APPLOAD`, elige `unifilar.lsp` y pulsa Cargar. Debe decir «unifilar.lsp cargado». Repítelo cada vez que abras ZWCAD.
5. **Dibuja.** Escribe `UNIFILAR`, elige `circuitos.csv` y haz clic en una zona vacía: será el extremo izquierdo de la barra. Escribe `ZOOM` y luego `E` para verlo entero.
6. **Corrige si hace falta.** `U` deshace el unifilar entero. Cambia el Excel, exporta de nuevo y repite el paso 5.

## Ajustes

Al principio de `unifilar.lsp` (se abre con el Bloc de notas):

| Parámetro | Valor | Qué controla |
|---|---|---|
| `*U-DX*` | 40 | Separación entre circuitos |
| `*U-GAP-BARRA*` | 15 | Distancia de la barra al magnetotérmico |
| `*U-GAP-APARATOS*` | 10 | Distancia entre magnetotérmico y diferencial |
| `*U-LARGO-CABLE*` | 40 | Longitud del tramo de cable |
| `*U-TICK-LARGO*`, `*U-TICK-SEP*`, `*U-TICK-ANG*` | 6 / 2 / 60 | Largo, separación y ángulo de las rayas |

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| «No se pudo leer el CSV» | Está abierto en Excel: ciérralo |
| «No encuentro la columna CIRCUITO» | Exportaste como CSV UTF-8 o cambiaste un encabezado: repite el paso 2 |
| Aviso de que falta un bloque | Inserta el símbolo una vez con CADprofi (paso 3) |
| No aparecen rayas | `CABLE` no empieza por número y `x` |
| Los textos se pisan | Aumenta `*U-DX*` |
| «Comando desconocido: UNIFILAR» | El programa no está cargado: paso 4 |

## Limitaciones de la versión 1

- Cada ejecución dibuja un unifilar nuevo; no actualiza uno existente.
- Una sola barra, y solo magnetotérmico y diferencial.
- El receptor es un texto, sin símbolo.

## Hecho con

Excel · CSV · AutoLISP · ZWCAD · CADprofi
