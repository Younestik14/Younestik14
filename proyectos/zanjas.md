[← Volver a todos los proyectos](../README.md)

# Herramienta de zanjas

> Herramienta que define la zanja adecuada para cada tipo de canalización eléctrica enterrada y genera su ficha de trabajo.

Cálculo y herramientas · noviembre de 2026 · *Descarga: próximamente*

## El problema

Cada canalización enterrada pide una zanja distinta según su tensión, si va directamente enterrada o bajo tubo, si cruza una acera o una calzada, y si comparte el recorrido con otros servicios. Cambian la profundidad, la anchura, el lecho y el relleno, la protección mecánica, la cinta de señalización y las separaciones. Consultar cada vez la ITC-BT-07, las normas de la compañía y las ordenanzas es lento y es fácil olvidar algún requisito.

## La solución

Una herramienta que recoge esos criterios y, a partir del tipo de canalización y sus datos, devuelve una **ficha de la zanja**: medidas, capas de relleno, protección, señalización y separaciones que hay que respetar.

## Tipos de zanja que resuelve

| Caso | Canalización | Dónde |
|---|---|---|
| 1 | Baja tensión directamente enterrada | Acera |
| 2 | Baja tensión bajo tubo | Calzada |
| 3 | Alumbrado exterior bajo tubo | Acera o calzada |
| 4 | Media tensión bajo tubo | Calzada |
| 5 | Zanja compartida de media y baja tensión | — |

La herramienta se probó con los cinco casos, uno por cada tipo, y de cada prueba salió su ficha.

## Guía de uso

1. **Elige el tipo de canalización:** BT o MT, directamente enterrada o bajo tubo, o una zanja compartida.
2. **Indica dónde va:** acera o calzada.
3. **Introduce los datos del trazado:** número de circuitos o de tubos, y si comparte zanja con otros servicios.
4. **Revisa la ficha:** medidas de la zanja, relleno por capas, protección mecánica, cinta de señalización y separaciones.
5. **Compruébala** con la norma de la compañía distribuidora de la zona antes de ejecutar la obra.
