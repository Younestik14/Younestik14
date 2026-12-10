[← Volver a todos los proyectos](../README.md)

# Simulador de TIA Portal

> Simulador educativo de PLC Siemens S7-1200 y S7-1500 para practicar programación en lenguaje de contactos (KOP / Ladder) sin licencia de TIA Portal ni autómata físico.

**[⬇ Descargar el código (.zip)](https://github.com/Younestik14/mi-nube-privada/archive/refs/heads/master.zip)** · [Código en GitHub](https://github.com/Younestik14/mi-nube-privada) · Programa de escritorio · octubre de 2026

![Editor del simulador](https://github.com/Younestik14/mi-nube-privada/raw/master/docs/capturas/tia-editor.webp)

## El problema

Para practicar programación de autómatas hace falta TIA Portal, que es un programa de pago y muy pesado, y un autómata real o PLCSIM. Fuera del taller del instituto es difícil practicar.

## La solución

Un programa ligero que imita la forma de trabajar de TIA Portal para lo básico del lenguaje KOP: se crea el proyecto, se eligen bloques, se dibujan redes con contactos y bobinas, y se prueban con un panel HMI de entradas y salidas.

> **Estado actual:** el editor, el árbol de proyecto, el HMI y el guardado funcionan. **El modo RUN todavía no ejecuta el programa**: las salidas no reaccionan a las entradas. Es la siguiente parte por hacer.

## Cómo funciona por dentro

- **Electron + React + TypeScript**, compilado con Vite y con estilos de Tailwind CSS.
- El proyecto es una lista de **bloques** (OB, FB, FC, DB) y cada bloque una lista de **redes**. Cada red guarda sus elementos en orden, su comentario y su salida.
- Cada elemento tiene un **tipo** (contacto NA, bobina, TON…) y una **dirección** con el formato de Siemens: entradas `I0.0`, salidas `Q0.0`, marcas `M0.0`, temporizadores `T1`, contadores `C1`.
- La **memoria de proceso** (I, Q, M, T, C y DB) y el contador de ciclos están preparados para la ejecución.
- El proyecto se guarda y se abre como **JSON**.

## La interfaz

| Zona | Qué hay |
|---|---|
| Barra superior | Selector de CPU (S7-1200 / S7-1500), botones STOP, RUN y DEBUG, y estado de la CPU |
| Izquierda | Árbol de proyecto, paleta de 21 elementos, dirección del elemento y botones de redes |
| Centro | La red activa dibujada como escalera: los elementos unidos por la línea de corriente |
| Derecha | HMI con entradas (casillas) y salidas (lámparas), y la memoria |

## Elementos disponibles

| Grupo | Elementos |
|---|---|
| Contactos | NA, NC, flanco positivo (P), flanco negativo (N) |
| Bobinas | Normal, Set, Reset, Negada |
| Temporizadores | TON (retardo a la conexión), TOF (a la desconexión), TP (impulso) |
| Contadores | CTU (ascendente), CTD (descendente), CTUD |
| Operaciones | Comparador, Matemática, MOVE |
| Lógica | NOT, AND, OR, XOR |

## Instalación

Necesitas [Node.js](https://nodejs.org) 18 o superior.

```bash
npm install
npm run dev                       # modo desarrollo
npm run build && npm run package  # crea el instalable
```

## Guía de uso: un arranque con temporizador

Ejemplo: al pulsar `I0.0`, si `I0.1` no está activa, la salida `Q0.0` se enciende tras un retardo.

1. **Elige la CPU** arriba a la izquierda, por ejemplo S7-1200.
2. **Selecciona OB1 → Network 1** en el árbol de proyecto.
3. **Contacto NA:** pulsa «Contacto NO» en la paleta, escribe `I0.0` en la dirección y pulsa «+ Añadir bloque».
4. **Contacto NC:** pulsa «Contacto NC», escribe `I0.1` y añádelo.
5. **Temporizador:** pulsa «TON», escribe `T1` y añádelo.
6. **Bobina:** pulsa «Bobina», escribe `Q0.0` y añádela. La red queda como en la captura.
7. **Guarda** con «Guardar proyecto»: se descarga un archivo JSON que puedes abrir otro día con «Cargar proyecto».
8. **Otras redes y bloques:** «+ Red» añade otra red al bloque; «+ FB», «+ FC» o «+ DB» añaden bloques nuevos.

## Hecho con

Electron · React · TypeScript · Vite · Tailwind CSS

*Proyecto educativo, sin relación con Siemens.*
