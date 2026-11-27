# General

### Estructura del código (`TG-Grupo13/Assets`)

| Carpeta | Contenido |
|---|---|
| `Scripts/Datos` | Modelos y persistencia |
| `Scripts/Lógica` | Flujo, administración, actividades, interacción y usuario |
| `Scripts/Presentación` | Tutoriales, retroalimentación e interfaz |
| `Scripts/JoyconVR` | Comunicación, postura, REBA y registro |
| `Tests/Editor` | Pruebas unitarias |
| `Escenas` | Núcleo (`Core`), menús, tutoriales, actividades y pantallas de flujo |

### Persistencia y archivos

- `usuarios.json`: perfiles e historial. Usa escritura atómica, copia de la versión anterior y hasta 14 respaldos diarios.
- Validaciones: nombre no repetido, edad entre 18 y 80 años, y protección de la sesión activa y del único administrador.
- Solo los administradores tienen contraseña, guardada como hash **SHA-256**.

| Archivo de la sesión | Contenido |
|---|---|
| `muestras.csv` | Subtarea, ángulos, puntos por segmento y REBA (5 por segundo) |
| `crudos.csv` | Orientaciones sin procesar |
| `eventos.csv` | Calibraciones, cambios de fase, semáforo y fallas |
| `sesion.json` | Parámetros con los que se midió |
| `resumen_participantes.csv` | Participante × actividad × momento |
| `resumen_subtareas.csv` | Lo mismo, por subtarea |

En los resultados, cada persona se identifica con un código numérico.

---

## Tecnologías

| Herramienta | Uso | Alternativas descartadas |
|---|---|---|
| Unity 6000.4.5f1 + C# | Motor, lógica y persistencia | Unreal Engine |
| OpenXR, XR Interaction Toolkit 3.4.1, XR Hands | Configuración XR e interacción | — |
| Meta XR SDK 205, Meta Movement SDK, Horizon Link | Agarre, seguimiento corporal y conexión del visor | — |
| Joy-Con + servidores C++ por UDP | Captura postural | Kinect, Vicon, solo seguimiento del visor |
| Blender | Modelado 3D y maniquíes | Autodesk Maya |
| Figma | Diseño UX/UI | Adobe XD, Balsamiq |
| Visual Paradigm, draw.io | Diagramas | LucidChart |
| GitHub | Control de versiones | — |
| Excel | Gestión (Kanban, Gantt) | Trello, Notion, Jira |
| GeoGebra | Medición de ángulos | — |
| Python | Análisis estadístico | Excel |

---

