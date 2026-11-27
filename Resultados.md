# Resultados

## Pruebas del software

| Nivel | Resultado |
|---|---|
| Unitarias (Unity Test Framework, modo editor) | 34 de 34 aprobadas: actividades (13), lógica y validaciones (9), persistencia (12) |
| Funcionales | RF-01 a RF-13 verificados sin errores críticos |
| Integración | Verificada en las 15 sesiones de campo; en 7 hubo reinicios por fallas técnicas, sin pérdida de datos |
| Rendimiento | FPS (≥ 60) y latencia (< 100 ms) observados, **no medidos formalmente**; muestreo de 5 registros por segundo verificado |

Para ejecutarlas: *Window → General → Test Runner → EditMode → Run All*.

---

## Validación con usuarios

### Protocolo
- Diseño de **un solo grupo**, con medición antes y después del tutorial.
- 15 trabajadores en dos visitas (22 y 30 de octubre de 2026).
- Sesiones de unos 40 minutos, con máximo 20 minutos continuos en RV.
- Revisión del Comité de Investigación y Ética de la Facultad de Ingeniería.
- Consentimiento informado, cuestionario de salud y criterios de exclusión (epilepsia, embarazo, mareo, vértigo, entre otros).
- Rostros censurados y nombres seudonimizados.

### Participantes (n = 15)
| Variable | Resumen |
|---|---|
| Edad | Media 26,3 años (20–36) |
| Género | 10 hombres, 5 mujeres |
| Experiencia en el sector | Mediana 3 años |
| Sin experiencia previa en RV | 93,3 % |
| Con capacitación postural previa | 93,3 % |
| Molestia recurrente asociada al trabajo | 53,3 % |

### Análisis
El REBA del análisis **se recalculó a partir de las muestras registradas**; no es el valor que se ve en pantalla. Solo se contaron las muestras en que la persona estaba trabajando: durante al menos 1 s con tronco flexionado más de 20°, una rodilla más de 60° o un brazo elevado más de 45°. Ese criterio se definió después de la primera visita y antes de la segunda. Se excluyeron 9 de 45 pares actividad-participante. La hipótesis principal se probó con Wilcoxon exacta unilateral (α = 0,05).

### Efecto sobre la postura
| Medida | Antes | Después | p | r |
|---|---|---|---|---|
| % del tiempo con REBA ≥ 8 (mediana) | 86,5 % | 71,6 % | 0,0013 | 0,73 |
| REBA mediano | 10,0 | 9,3 | 0,015 | 0,55 |

- 11 de 15 participantes redujeron su tiempo en riesgo alto o muy alto.
- 6 bajaron de categoría, 9 se mantuvieron y ninguno subió.
- El Grupo A (tronco, cuello, piernas) mejoró de 5,80 a 5,08.
- El Grupo B (brazos y muñecas) no cambió.
- **12 de 15 quedaron en riesgo alto:** una sesión corta no lleva las posturas a niveles bajos.

![Gráfica antes y después](imagenes/grafica-reba.png)

### Usabilidad y aceptación
**SUS:** 76,0/100; 13 de 15 superaron el umbral de 68. El punto más débil fue la necesidad de apoyo técnico.

| Constructo UTAUT | Media (de 5) |
|---|---|
| Expectativa de rendimiento | 4,22 |
| Expectativa de esfuerzo | 4,58 |
| Influencia social | 4,22 |
| Condiciones facilitadoras | 4,44 |
| Intención de uso | 4,57 |

### Percepción de riesgo y bienestar
- La mediana de percepción de riesgo no cambió: el resultado **no es concluyente**.
- 12 de 15 calificaron como cómoda la postura sugerida.
- Ninguna sesión se detuvo por molestias o mareo, y los 15 completaron el protocolo.

---
## Alcance y limitaciones
- El REBA por sensores no se validó contra un experto ni contra video.
- Los factores no medidos por sensores se definieron por actividad.
- La medición de brazos fue menos confiable; el corte fue la actividad más afectada (8 de 15 datos válidos).
- No hubo grupo de control: la mejora **no puede atribuirse solo al tutorial**.
- Se midió el efecto inmediato, sin seguimiento a largo plazo.
- El sistema todavía requiere acompañamiento técnico.
- Solo se evaluó el riesgo físico-postural, no el psicosocial ni el organizacional.