[← Volver a todos los proyectos](../README.md)

# Cargador 36/48 V con lógica cableada

> Cargador de la estación de carga y custodia de patinetes eléctricos que elige solo entre baterías de 36 V y 48 V, sin Arduino ni programa: con relés de vigilancia de tensión, contactores enclavados y un temporizador.

Electrónica y automatismos · octubre de 2026 · Parte de un proyecto en grupo

## El problema

En la estación de patinetes cada usuario llega con una batería distinta: los más habituales son de 36 V (cargan a 42 V) y de 48 V (cargan a 54,6 V). Conectar un cargador equivocado puede dejar la batería a medias o, peor, sobrecargarla. La estación tiene que elegir el cargador correcto ella sola y de forma segura.

## La solución

Dos cargadores comerciales, un **Newell de 42 V / 2 A** y un **HPGAAVD de 54,6 V / 2 A**, y un cuadro de mando a 24 V DC que decide cuál se enciende midiendo la tensión de la batería. Todo con lógica cableada: sin programa que pueda colgarse.

El diseño sigue **tres reglas de seguridad**:

1. **Decidir en frío.** La tensión de la batería se mide con los dos cargadores apagados, justo al pulsar marcha. La elección queda enclavada en el relé KA2 y no cambia durante la carga.
2. **El reposo es 42 V.** Si K2, KA4 o KA2 fallan o se quedan sin tensión, el mando elige el cargador de 42 V. Lo peor que puede pasar es que un patinete de 48 V no se cargue del todo.
3. **Un solo cargador a la vez.** Los contactores KM2 y KM3 están enclavados entre sí, y los diodos V1 y V2 impiden que la salida de un cargador alimente a la otra.

## Cómo funciona

**Potencia (230 V AC y bus DC).** Q1 (RCBO 2P C6 30 mA) alimenta dos ramas, cada una con su contactor (KM2 o KM3) y una base Schuko de carril donde se enchufa el cargador. Así no se corta ningún cable original. La salida de cada cargador entra por un jack de panel, pasa por su diodo Schottky y se une en el **bus DC**, protegido por un fusible F3 de 3 A. El bus llega por el brazo hasta un selector S3 y dos **cables en espiral**, uno para cada tipo de conector. Q2 alimenta la fuente G1 de 24 V para el mando.

**Mando (24 V DC, 14 vías).** Dos relés de vigilancia de tensión Siemens 3UG4631 miden el bus:

| Relé | Función | Ajuste | Si falla |
|---|---|---|---|
| K1 | Permiso de marcha y sobretensión | Ventana de 30,0 V a 55,5 V | Contacto abierto: no hay marcha |
| K2 | Detección de batería de 48 V | Más de 43,0 V | Contacto abierto: se elige el de 42 V |
| KT1 | Retardo antes de conectar el cargador | 2 s a la conexión | Cae al instante con KA1 |

## Secuencia de una carga

1. **Reposo.** El piloto verde H1 indica plaza libre. Ningún cargador recibe 230 V.
2. **El usuario ancla y conecta.** La mordaza cierra el final de carrera B1. Al enchufar el cable, K1 y K2 leen la batería. Con más de 43 V, K2 excita KA4.
3. **Pulsa marcha (S1).** Si K1 da permiso, KA1 se enclava. Si en ese instante KA4 está excitado, también se enclava KA2 y fija el perfil de 48 V; si no, queda el de 36 V.
4. **A los 2 s arranca el cargador.** KT1 alimenta KM2 (42 V) o KM3 (54,6 V) según KA2. El piloto ámbar H2 indica que está cargando.
5. **El cargador termina solo.** Cada cargador hace su carga a corriente y tensión constantes y deja de dar corriente al llenarse.
6. **Retirada.** Al abrir el anclaje o pulsar paro (S0), cae KA1, se desconecta el cargador y la plaza vuelve a reposo.

## Qué hace en cada caso

| Situación | Tensión medida | Respuesta |
|---|---|---|
| Patinete de 36 V | 30 – 42 V | Carga con el de 42 V |
| Patinete de 48 V | 43 – 54 V | Carga con el de 54,6 V |
| Patinete de 48 V muy descargado | 39 – 43 V | Carga con el de 42 V: sin riesgo, pero incompleta |
| Sin patinete, o puerto con diodo | ≈ 0 V | No arranca |
| Batería pequeña (24 V) | < 30 V | No arranca |
| Batería de 52 o 60 V | > 55,5 V | No arranca |
| El cargador de 42 V da más de 43 V (avería) | > 43 V con KM2 | Fallo enclavado: piloto rojo H3, rearme con llave S2 |
| Compartimento a más de 65 °C | — | Corte por el termostato BT1 |
| Se abre el anclaje a mitad de carga | — | Corte por B1 |
| Se va la alimentación de 24 V | — | Todo cae y, al volver, queda en reposo |

## Guía de uso (para el usuario de la estación)

1. Comprueba que el piloto **verde** está encendido: la plaza está libre.
2. Coloca el patinete y **cierra el anclaje**.
3. Elige con el selector la **espiral** cuyo conector encaja en tu patinete y enchúfala.
4. Pulsa el botón **verde de marcha**.
5. A los 2 segundos se enciende el piloto **ámbar**: está cargando. El LED del propio cargador se pone verde al terminar.
6. Para llevártelo, pulsa **paro** o abre el anclaje, y desenchufa.
7. Si se enciende el piloto **rojo**, hay un fallo: avisa al responsable, que rearma con la llave.

## Materiales principales

| Ref. | Elemento | Características |
|---|---|---|
| Q1, Q2 | RCBO | 2P · C6 (carga) y C2 (mando) · 30 mA · tipo A |
| G1 | Fuente de carril DIN | 230 V AC / 24 V DC · 30 W |
| KM2, KM3 | Contactores | 2 polos NA · AC-1 ≥ 10 A · bobina 24 V DC |
| K1, K2 | Relés de vigilancia de tensión | Siemens 3UG4631-1AW30 |
| KA1 – KA4 | Relés auxiliares | 24 V DC, 2 o 4 conmutados |
| KT1 | Temporizador | Retardo a la conexión, 24 V DC |
| T1 / T2 | Cargadores | Newell 42 V 2 A / HPGAAVD 54,6 V 2 A |
| V1, V2 | Diodos Schottky | 100 V · ≥ 10 A, sobre disipador |
| F3 | Fusible DC | 3 A rápido · ≥ 80 V DC |
| S3 | Selector de espiral | Levas 1-0-2 |
| BT1 | Termostato | Abre a 65 °C |
| H1 – H3 | Pilotos LED | Verde libre · ámbar cargando · rojo fallo |

## Pendiente de validar con material real

- Que K1 y K2 lean bien la batería con los cargadores apagados, porque algunos puertos llevan diodo.
- Que los cargadores arranquen al recibir 230 V con la batería ya conectada.
- El tiempo de enclavamiento de KA2 frente al de KT1.

## Hecho con

Lógica cableada · relés de vigilancia de tensión · contactores · 24 V DC · esquemas de potencia y de mando según IEC
