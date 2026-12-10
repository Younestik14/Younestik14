[← Volver a todos los proyectos](../README.md)

# Planner SEA

> Aplicación web instalable para organizar los trabajos en grupo de 2º de Sistemas Electrotécnicos y Automatizados: tareas, plazos, diario del proyecto, material con presupuesto y cálculos eléctricos según el REBT.

**[▶ Abrir Planner SEA](https://younestik14.github.io/planner-sea/)** · [Código en GitHub](https://github.com/Younestik14/planner-sea) · Aplicación web · noviembre de 2026

![Inicio de Planner SEA](https://github.com/Younestik14/planner-sea/raw/main/docs/capturas/planner-inicio.webp)

## El problema

En los proyectos de clase, la organización estaba repartida en varios sitios a la vez: el grupo de WhatsApp para avisos, un documento para las tareas, una hoja de cálculo para el material y otra para el presupuesto. Nadie sabía con seguridad qué le tocaba, qué estaba retrasado o cuánto se había gastado, y la información se perdía entre mensajes.

## La solución

Planner SEA reúne todo eso en una sola aplicación pensada para cómo trabaja un grupo de FP:

- Cada **proyecto** tiene su tablero de tareas, su cronograma y su calendario.
- Cada **tarea** tiene prioridad, fechas, responsables, subtareas, comentarios y horas dedicadas.
- El **diario** sustituye al grupo de WhatsApp para lo importante: avisos fijados, encuestas y reuniones con confirmación de asistencia.
- El **material** se lleva con cantidades, precios, proveedor y estado del pedido, y de ahí sale el presupuesto.
- **Cálculos SEA** resuelve los cálculos eléctricos del proyecto sin salir de la app.

## Cómo funciona por dentro

- **Web estática** alojada gratis en GitHub Pages: HTML, CSS y JavaScript sin frameworks.
- **Supabase** como base de datos, inicio de sesión y tiempo real: cuando un compañero cambia algo, los demás lo ven al momento sin recargar.
- **Inicio de sesión con Google.** La primera vez cada persona escribe su nombre real y el administrador aprueba su acceso.
- **PWA:** un *service worker* permite instalarla en el móvil y abrirla sin conexión (los datos sí necesitan internet).
- **Cálculos SEA** está separado en dos partes: `calc-core.js`, con las tablas del reglamento y los cálculos puros, y `calc-view.js`, con el asistente paso a paso. La lógica tiene **42 pruebas automáticas** y todas pasan.

El código está organizado por responsabilidad:

| Archivo | Qué contiene |
|---|---|
| `core.js` | Configuración, estado, roles, carga de datos, tiempo real y rutas |
| `layout.js` | Estructura de la página, notificaciones, ventanas y atajos de teclado |
| `views.js` | Inicio, perfil, tablero, cronograma, calendario, diario, equipo, lista, notas y estadísticas |
| `actions.js` | Crear y editar tareas, chat, miembros, búsqueda y exportar |
| `work.js` | Forma de trabajar del grupo: estados, partes del proyecto, revisión, incidencias y sesiones |
| `tools.js` | Reuniones, material, mi semana, notas privadas, anuncio general y estadísticas de uso |
| `docs.js` | Planos con marcas, decisiones, presupuesto, memoria y presentación |
| `more.js` | Tablón de clase para todo el curso |
| `extras.js` | Favoritos, Ctrl+K, clic derecho, vista previa y fechas en lenguaje natural |
| `calc-core.js` / `calc-view.js` | Cálculos SEA |

## Capturas

**Tablero del proyecto.** Columnas Por hacer, En proceso, En revisión y Hecho. Cada tarjeta muestra prioridad, fecha, subtareas, horas y responsables.

![Tablero](https://github.com/Younestik14/planner-sea/raw/main/docs/capturas/planner-tablero.webp)

**Cronograma.** Diagrama de Gantt con la línea de hoy y la fecha de entrega del proyecto.

![Cronograma](https://github.com/Younestik14/planner-sea/raw/main/docs/capturas/planner-cronograma.webp)

**Material.** Lista de artículos con totales: pendiente de pedir, pedido y recibido. Se importa y exporta a Excel y genera el presupuesto en PDF.

![Material](https://github.com/Younestik14/planner-sea/raw/main/docs/capturas/planner-material.webp)

**Cálculos SEA.** Cada cálculo indica la ITC que aplica y si el resultado cumple.

![Cálculos SEA](https://github.com/Younestik14/planner-sea/raw/main/docs/capturas/planner-calculos.webp)

*Las capturas usan datos de ejemplo.*

## Guía de uso

1. **Entra con tu cuenta de Google.** Abre la web y pulsa «Entrar con Google». La primera vez escribe tu nombre y apellidos reales y espera a que el administrador te acepte; la página se actualiza sola.
2. **Instálala en el móvil.** En Android, con Chrome o Edge: menú ⋮ → «Instalar aplicación». En iPhone, con Safari: Compartir → «Añadir a pantalla de inicio» → «Añadir».
3. **Elige tu proyecto.** En la barra lateral aparecen los proyectos activos con su progreso y su fecha de entrega. Si no hay ninguno, el administrador puede crearlo desde una plantilla.
4. **Crea y reparte tareas.** En el Tablero, «Agregar tarea». Asigna prioridad (urgente, importante, media o baja), fecha de inicio y de fin, y uno o varios responsables. Arrástrala entre columnas según avance, o pide revisión cuando la termines.
5. **Organiza la semana.** En «Mis tareas» ves solo lo tuyo, ordenado por fecha. En «Hoy» puedes montar tu plan del día.
6. **Apunta las horas.** Dentro de cada tarea registra el tiempo dedicado. En Estadísticas y Equipo se ve la participación de cada miembro.
7. **Usa el Diario.** Publica avisos, fija los importantes, crea encuestas y convoca reuniones con lugar y hora; cada compañero confirma si va.
8. **Lleva el material.** En Material añade cada artículo con cantidad, precio y proveedor y cambia su estado a Pedido o Recibido. Usa «Presupuesto PDF» para la memoria.
9. **Haz los cálculos.** Abre «Cálculos SEA», elige el cálculo y sigue los pasos. Por ejemplo, la sección de una línea se calcula en cinco pasos: tipo de línea, carga, cable, condiciones, y longitud y protección.

## Cálculos incluidos

| Cálculo | Qué resuelve |
|---|---|
| Sección de una línea | Intensidad admisible, caída de tensión, sección mínima y protección, todo a la vez |
| Intensidad y potencia | Monofásica o trifásica, con su fórmula |
| Protección | PIA o fusible gG para una línea ya conocida (Ib e Iz) |
| Previsión de cargas | Viviendas, servicios generales, locales, oficinas, industrias y garajes (ITC-BT-10) |
| Diámetro de tubos | Diámetro mínimo según el número y la sección de los conductores (ITC-BT-21) |
| Puesta a tierra | Resistencia de picas, placas o conductor enterrado y tensión de contacto (ITC-BT-18) |
| Compensación de reactiva | Batería de condensadores para mejorar el factor de potencia |
| Cortocircuito | Icc desde la potencia de cortocircuito, poder de corte y comprobación térmica del cable |

## Hecho con

HTML · CSS · JavaScript · Supabase · PWA · GitHub Pages · Node.js (pruebas)
