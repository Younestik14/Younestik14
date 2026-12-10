[← Volver a todos los proyectos](../README.md)

# Asistente SEA

> Programa de escritorio para Windows que lleva la agenda de 2º de SEA: clases, tareas, entregas, exámenes, notas por RA y apuntes. Se conecta con el Aula Virtual y con Claude.

**[⬇ Descargar el código (.zip)](https://github.com/Younestik14/asistente-sea/archive/refs/heads/main.zip)** · [Código en GitHub](https://github.com/Younestik14/asistente-sea) · Programa de escritorio · noviembre de 2026

![Agenda de hoy](https://github.com/Younestik14/asistente-sea/raw/main/docs/capturas/asistente-hoy.webp)

## El problema

Durante el curso hay que tener presentes muchas cosas a la vez: el horario, las entregas de cada módulo, las fechas de examen y las notas de cada resultado de aprendizaje (RA). Las notas son lo más complicado: cada actividad pesa distinto dentro de su RA y cada RA pesa distinto en el módulo, así que calcular la media a mano es lento y es fácil equivocarse. Además, mucha de esa información está en el Aula Virtual, repartida por cursos.

## La solución

Asistente SEA reúne todo en un programa que se abre al encender el ordenador:

- **Agenda de hoy:** las clases del día según el horario, con lo pendiente de cada módulo al lado, y un cuadro de apuntes mentales para lo que se te pase por la cabeza.
- **Semana y calendario:** lo urgente ordenado por fecha, con avisos antes de cada entrega o examen.
- **Módulos:** cada uno con sus tareas, exámenes, apuntes y notas por RA. La media del módulo se calcula sola.
- **Aula Virtual:** el programa lee cursos, tareas, notas y materiales y adivina a qué módulo pertenece cada curso por su código (0517, 0521…) o por palabras del nombre.
- **Claude:** una extensión para Claude Desktop le da acceso a tus datos, así que puedes preguntarle por tu semana o pedirle preguntas de repaso con tus apuntes.

## Cómo funciona por dentro

- **Electron:** una aplicación de escritorio hecha con tecnologías web. El proceso principal (`main.js`) guarda y lee los datos en disco; la ventana (`app.js`) dibuja la interfaz. Se comunican por un canal seguro (`preload.js`) con 13 operaciones: cargar, guardar, adjuntar, abrir, leer el Aula…
- **Datos en un único `datos.json`** dentro de la carpeta «Asistente SEA» del Escritorio. Se escribe de forma atómica y con copia de seguridad para no perder nada si se corta la luz.
- **Varios ordenadores:** como la carpeta está en OneDrive, si dos equipos editan a la vez OneDrive crea una copia en conflicto; el programa la detecta, **fusiona los cambios** de las dos versiones y aparta la copia.
- **Cálculos puros** (`calc.js`): medias ponderadas por RA y por módulo, avisos pendientes, fusión de datos y clases del día. Tienen pruebas automáticas que pasan.
- **Aula Virtual:** se abre en una ventana con su propia sesión, tú entras como siempre, y lo leído se convierte en datos de la app. La app nunca ve tu contraseña.
- **Extensión de Claude (MCP):** un pequeño servidor en Node.js que Claude Desktop arranca. Lee y escribe la misma carpeta, con la misma fusión que la app, y ofrece 8 herramientas:

| Herramienta | Qué hace |
|---|---|
| `ver_agenda` | Agenda de un día: clases, entregas, exámenes y apuntes mentales |
| `listar_pendientes` | Tareas, entregas y exámenes pendientes |
| `ver_modulos` | Módulos con su media, notas por RA y del Aula Virtual |
| `ver_horario` | Horario semanal |
| `leer_apuntes` | Texto de los apuntes |
| `crear_elemento` | Apuntar una tarea, entrega o examen |
| `editar_elemento` | Marcar como hecho o cambiar fecha o título |
| `anotar` | Añadir un apunte mental a la agenda |

## Capturas

**Semana.** Barra para añadir rápido, días de la semana con lo que vence cada uno, lista de lo urgente y media de cada módulo.

![Semana](https://github.com/Younestik14/asistente-sea/raw/main/docs/capturas/asistente-semana.webp)

**Notas por RA.** Cada RA con su peso, y dentro cada actividad con su peso y su nota. La nota del RA y la del módulo se calculan solas.

![Notas por RA](https://github.com/Younestik14/asistente-sea/raw/main/docs/capturas/asistente-notas.webp)

*Las capturas usan datos de ejemplo.*

## Instalación

Necesitas [Node.js](https://nodejs.org) 18 o superior.

```bash
npm install
npm start          # abre el programa
npm run dist       # crea AsistenteSEA.exe portable para Windows
npm test           # pruebas
```

## Guía de uso

1. **Arranca el programa.** El `.exe` es portable: no se instala. La primera vez crea la carpeta «Asistente SEA» en el Escritorio, con una subcarpeta por módulo (Apuntes y Entregas). En Ajustes puedes hacer que se abra al encender el ordenador.
2. **Revisa el horario.** Viene cargado el horario semanal; corrígelo si cambia. A partir de él se monta la agenda de cada día.
3. **Apunta lo que vaya saliendo.** En «Semana», escribe el título, elige si es tarea, entrega o examen, el módulo y la fecha, y pulsa «Añadir». Marca la casilla cuando lo termines.
4. **Usa los apuntes mentales.** En «Agenda de hoy», escribe cualquier cosa que no quieras olvidar («llevar el polímetro al taller»). Lo que no marques pasa al día siguiente.
5. **Introduce las notas.** Entra en un módulo → «Notas (RA)» → «+ Resultado de aprendizaje». Ponle nombre y peso, y dentro añade cada actividad (práctica, examen…) con su peso y su nota. La media aparece arriba.
6. **Guarda los apuntes.** En la pestaña «Apuntes» de cada módulo escribe texto o adjunta PDF e imágenes; se guardan en la carpeta del módulo.
7. **Conecta el Aula Virtual.** En Ajustes, comprueba la dirección del Aula y pulsa leer. Inicia sesión en la ventana que se abre; el programa trae cursos, tareas y notas y los coloca en su módulo.
8. **Usa Claude.** Pulsa «Abrir Claude» → instalar la extensión (una vez en cada ordenador). Después, en Claude Desktop, pide por ejemplo «¿qué tengo esta semana?», «apúntame el examen de CT el día 20» o «hazme preguntas de repaso con mis apuntes de ICT».

## Hecho con

Electron · Node.js · JavaScript · Model Context Protocol (MCP) · OneDrive
