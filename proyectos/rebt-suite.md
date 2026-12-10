[← Volver a todos los proyectos](../README.md)

# REBT Suite

> Calculadora con 27 cálculos eléctricos según el Reglamento Electrotécnico para Baja Tensión (REBT) y la IEC 60364, reunidos en una sola aplicación.

**[⬇ Descargar el código (.zip)](https://github.com/Younestik14/mi-nube-privada/archive/a08fd891caf50bc68b1399db226430dca8be9af5.zip)** · Calculadora · octubre de 2026

![Cálculo de sección en REBT Suite](https://github.com/Younestik14/mi-nube-privada/raw/master/docs/capturas/rebt-seccion.webp)

## El problema

Al dimensionar una instalación de baja tensión siempre se repiten los mismos cálculos: intensidad, sección, caída de tensión, protección, cortocircuito… Cada uno obliga a buscar la fórmula, la tabla de intensidades admisibles del reglamento y los coeficientes, y es fácil equivocarse al copiar un dato.

## La solución

Una aplicación con un menú de cálculos. Se elige uno, se rellenan los datos y el resultado aparece al momento, en tarjetas grandes y con un aviso verde si cumple o rojo si no. Si cambias un dato, se recalcula solo.

## Cómo funciona por dentro

- **Python + Streamlit:** la interfaz se genera desde Python, sin escribir HTML, y se abre en el navegador.
- **Motor de cálculo separado** (`calc_engine.py`): 29 funciones puras con las tablas que usan. Por ejemplo, intensidades admisibles del cobre por sección (el aluminio se obtiene como el 78 % del cobre), coeficientes k de cortocircuito, curvas B, C y D de los magnetotérmicos, y secciones libres de tubos y cables.
- **Interfaz** (`calc_ui.py`): una pantalla por cálculo, con valores típicos de partida en cada campo.
- **Tema claro u oscuro** a elegir en el menú lateral.

Así trabaja, por ejemplo, el cálculo de sección:

1. Calcula la intensidad de la línea a partir de la potencia, la tensión, las fases y el cos φ.
2. Recorre las secciones normalizadas de menor a mayor.
3. Para cada una comprueba el **criterio térmico** (la intensidad admisible Iz debe superar a la de la línea) y el de **caída de tensión** (por debajo del límite que fijes).
4. Elige la primera sección que cumple los dos y propone el primer magnetotérmico (PIA) normalizado que quede entre la intensidad de la línea y la admisible del cable (Ib ≤ In ≤ Iz).

## Historia

El proyecto empezó como una aplicación web con servidor propio (Next.js y FastAPI) preparada para publicarse en Render. Pesaba demasiado para lo que hacía, así que la simplifiqué a una app de Python con Streamlit, más fácil de mantener y de publicar en Streamlit Cloud. Más tarde el repositorio pasó a contener el Simulador de TIA Portal; esta descarga corresponde a la última versión de REBT Suite.

## Instalación

Necesitas Python 3.10 o superior.

```bash
pip install -r requirements.txt
streamlit run app.py
```

Se abre sola en el navegador, en `http://localhost:8501`.

## Guía de uso: sección de una línea

1. **Elige el cálculo.** En el menú lateral, «Cálculo» → «Sección de cable». Si lo prefieres, cambia el tema a «Claro».
2. **Tensión y fases.** 230 V monofásica o 400 V trifásica.
3. **Potencia y longitud.** Por ejemplo, 3,5 kW y 20 m.
4. **cos φ y caída máxima.** 1,00 para cargas resistivas; caída del 3 % en alumbrado o del 5 % en otros usos.
5. **Material.** Cobre o aluminio.
6. **Lee el resultado.** En la captura: sección 2,5 mm², PIA de 16 A, Ib = 15,22 A, caída del 1,85 % e Iz = 21 A. Cumple los dos criterios.
7. **Ajusta.** Si sale en rojo, sube la sección o acorta la línea y mira cómo cambia.

## Los 27 cálculos

| Instalaciones | Máquinas y energía | Automatización |
|---|---|---|
| Sección de cable | Transformador | Sensor 4-20 mA |
| Caída de tensión | Motor eléctrico | Modbus RTU |
| Cortocircuito | Motor trifásico | Cuadro de control (térmico) |
| Coordinación de protecciones | Relé térmico | Variador de frecuencia |
| Contactos indirectos | Generador | |
| Puesta a tierra | Baterías | |
| Aislamiento | Fotovoltaica | |
| Canalización | Fotovoltaica + batería | |
| Cuadro eléctrico (IGA/ID) | Compensación reactiva | |
| Factor de simultaneidad | Armónicos (neutro) | |
| Iluminación | Flicker | |

## Hecho con

Python · Streamlit · pandas · Plotly

> Es una herramienta de apoyo al predimensionado: hay que verificar los valores críticos antes de usarlos en un proyecto real.
