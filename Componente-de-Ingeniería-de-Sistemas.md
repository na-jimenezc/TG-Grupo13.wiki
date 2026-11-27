# Componente de Ingeniería de Sistemas

## Funcionalidades principales

- Gestión de perfiles (crear, consultar, actualizar, eliminar) y administradores.
- Tres actividades inmersivas: siembra, deshierbe y corte.
- Tutoriales guiados con maniquíes e íconos de controles.
- Captura postural y cálculo REBA por cada lado del cuerpo, **5 veces por segundo**.
- Semáforo postural durante el tutorial.
- Retroalimentación positiva con vibración y mensajes.
- Panel del Game Master para controlar la sesión.
- Resultados en el visor, historial por participante y exportación a CSV/JSON.
- Soporte para participantes diestros y zurdos.

## Roles

| Rol | Interfaz | Responsabilidad |
|---|---|---|
| **Participante** (floricultor) | Visor Meta Quest 3S | Realiza las actividades y los tutoriales |
| **Game Master** (administrador) | Computador anfitrión, con mouse | Gestiona perfiles, calibra, controla el flujo y consulta resultados |

El Game Master controla el avance y el participante no usa botones para avanzar. Así se evitan conflictos entre las entradas del visor y las del mouse.

## Flujo de una sesión
- Las actividades seleccionadas se ejecutan siempre en el orden **siembra → deshierbe → corte** (cola FIFO).
- Al inicio de cada momento hay una **recalibración rápida de 4 segundos**.
- El tutorial se puede saltar.
- Avanzar sin cumplir la meta exige confirmación (avance forzado).
- La sesión se puede terminar en cualquier momento y queda registrada como **interrumpida**.

## Actividades

| | Siembra | Deshierbe | Corte |
|---|---|---|---|
| **Meta** | Sembrar 10 bulbos | Guardar 20 ortigas en la bolsa | Armar 5 ramos (5 tallos cada uno) y llevarlos al balde |
| **Objetos** | Canasta, pala, bulbos, puntos de siembra | Bolsa, ortigas | Tijeras, tallos, capuchón, malla de entutorado, balde |
| **Tutorial** | 6 pasos; meta de 5 bulbos | 4 pasos; meta de 8 ortigas | 6 pasos; termina con un ramo en la malla |

**Mecánicas clave**
- **Siembra:** la canasta, sostenida con ambas manos, se inclina más de 50° durante al menos 0,25 s para esparcir los bulbos. Con la pala y el gatillo se cava, y al soltar el bulbo sobre el hueco queda sembrado.
- **Deshierbe:** la ortiga se considera arrancada al separarse al menos 10 cm del suelo. Si se suelta antes, vuelve a su lugar.
- **Corte:** el gatillo corta el tallo, que pasa a la mano secundaria. Luego se deshoja con la mano dominante, se nivelan cinco tallos con las tijeras y se suelta un capuchón a menos de 15 cm del ramo.

**Ayudas de interacción:** la pala, la bolsa y las tijeras que caen reaparecen a los 2 s; las tijeras se guardan en el cinturón; el capuchón se repone solo.

**Retroalimentación:** cambios visuales, sonidos y contadores; vibración en el control de la mano dominante en cada acción que suma al progreso; mensajes a la mitad de la meta y al cumplirla.


## Controles del visor

| Control | Función |
|---|---|
| Joystick izquierdo / derecho | Desplazamiento / rotación |
| Grip | Tomar, sujetar y transportar objetos |
| Trigger | Activar herramientas (cavar, cortar, deshojar) |

## Monitoreo y retroalimentación postural

### Captura

| Parte del cuerpo | Fuente |
|---|---|
| Tronco, pelvis, muslos y piernas | 6 Joy-Con |
| Cabeza (cuello) | Visor |
| Brazos, antebrazos y muñecas | Controles del visor, a través del avatar |

- La aplicación promedia las últimas **15 lecturas** de cada Joy-Con para reducir el ruido.
- Un Joy-Con sin datos por más de **0,5 s** se excluye del cálculo hasta que vuelva.
- Si un servidor se cae, la comunicación se restablece sola y el evento queda registrado.
