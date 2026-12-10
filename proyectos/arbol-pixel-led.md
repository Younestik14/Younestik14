[← Volver a todos los proyectos](../README.md)

# Árbol de Navidad Pixel LED

> Árbol de Navidad hecho con LEDs direccionables, en el que cada píxel se controla por separado para crear efectos de luz.

Electrónica · noviembre de 2026 · *Descarga: próximamente*

## La idea

En una tira LED normal todos los LEDs se encienden a la vez y del mismo color. En una tira de **LEDs direccionables**, cada LED lleva un pequeño chip y tiene su propia «dirección», así que se puede elegir el color y el brillo de cada punto por separado. Repartiendo la tira por la forma de un árbol, cada LED se convierte en un píxel y se pueden dibujar animaciones: cascadas, destellos o colores que suben por el árbol.

## Cómo funciona

```
Fuente de alimentación ──┬────────────── + / − ──────────────┐
                         │                                    │
                  Microcontrolador ── línea de datos ──► LED1 → LED2 → … → LEDn
```

- La **fuente** alimenta la tira y el controlador. Cuantos más LEDs y más brillo, más corriente hace falta.
- El **microcontrolador** envía por una sola línea de datos el color de cada LED, uno detrás de otro.
- Cada LED se queda con su color y pasa el resto de los datos al siguiente.
- Un **efecto** es simplemente un bucle que recalcula los colores de todos los píxeles muchas veces por segundo.

## Guía de montaje

1. **Monta la tira sobre la estructura** del árbol siguiendo un recorrido continuo, del pie a la punta o en zigzag.
2. **Alimenta la tira** con una fuente de la tensión de los LEDs y con la potencia suficiente para todos.
3. **Conecta la línea de datos** del controlador a la entrada de la tira y une las masas.
4. **Carga los efectos** en el controlador y elige el que se reproduce.
