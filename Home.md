# Uso de Realidad Virtual como Herramienta para Capacitación Postural Ergonómica en Floricultores

**Proyecto de grado ISIST-2610-13 · Pontificia Universidad Javeriana · Facultad de Ingeniería · Bogotá, 2026**

## Resumen

Los trastornos musculoesqueléticos (TME) son la primera causa de discapacidad laboral en el mundo y afectan al sector floricultor colombiano, donde la capacitación tradicional ha mostrado efectos limitados sobre los hábitos posturales.

Este proyecto desarrolló una **aplicación de realidad virtual (RV)** que recrea las tareas de **siembra, deshierbe y corte de lirios** de una empresa floricultora colaboradora. La postura del trabajador se captura con **mandos Joy-Con**, junto con el visor y sus controles, y se evalúa con el método **REBA** (*Rapid Entire Body Assessment*, el cual es un método ergonómico que evalúa el riesgo asociado a una postura) antes y después de un tutorial guiado.

| Resultado principal (15 trabajadores) | Antes | Después |
|---|---|---|
| Tiempo de trabajo en riesgo REBA alto o muy alto (mediana) | 86,5 % | 71,6 % (p = 0,0013) |
| REBA mediano mientras se trabaja | 10,0 | 9,3 (p = 0,015) |

Usabilidad: **SUS 76/100**. Intención de uso (UTAUT): **4,57/5**.

> Los resultados son **indicativos**: muestra pequeña, un solo grupo y efecto inmediato. No es un estudio clínico.


## 🌷 Contexto y problema

La floricultura es un sector clave en Colombia: genera al menos **200.000 empleos directos e indirectos**, el 65 % concentrados en Cundinamarca, y ha convertido al país en el **segundo exportador mundial de flores**. Tiene además una alta participación femenina.

Labores como la siembra, el corte, la clasificación y el armado de ramos exigen **movimientos repetitivos y posturas forzadas** que favorecen los TME. Por otro lado, las capacitaciones tradicionales (charlas, talleres, videos) son pasivas, de manera que el trabajador no practica ni identifica sus propios riesgos. Además, sostener los cambios de conducta es difícil por la alta rotación de personal.

**Problema abordado:** la ausencia de una estrategia de capacitación **activa** que permitiera a los floricultores practicar y mejorar sus posturas en las tareas de mayor exigencia biomecánica.

### ¿Por qué realidad virtual?
- Permite **practicar** en un entorno seguro, controlado y repetible, sin exponerse a los riesgos de la tarea real.
- La inmersión favorece la retención frente a la observación pasiva.
- Integra **práctica y evaluación** en un mismo entorno.
- Las herramientas de visión por computador y las apps móviles revisadas son reactivas o informativas: diagnostican, pero no ofrecen un espacio de práctica.
- Los sensores inerciales no dependen de la iluminación.

> El sistema es una herramienta **complementaria** de prevención. No elimina el riesgo biomecánico ni reemplaza el rediseño ergonómico del puesto de trabajo.

---

## Objetivos

**General.** Desarrollar una aplicación de realidad virtual para capacitar floricultores en sus gestos posturales mientras hacen tareas agrícolas.

**Específicos.**
1. Identificar los riesgos ergonómicos posturales asociados a las tareas agrícolas de los floricultores.
2. Diseñar la arquitectura de la simulación a partir de los factores de riesgo físico y las actividades identificadas.
3. Implementar la simulación de realidad virtual para la capacitación.
4. Probar el sistema con un grupo de agricultores o, en su defecto, con los líderes administradores de las plantaciones.
5. Estimar el impacto económico y social de la implementación del sistema en la reducción de TME *(exclusivo de Ingeniería Industrial)*.

---

## Metodología

El proyecto siguió **Disciplined Agile Delivery (DAD)** durante 16 semanas, con trabajo semanal en Kanban.

| Fase | Semanas | Enfoque |
|---|---|---|
| Incepción | 1–4 | Definición del problema, visita de campo, diagnóstico REBA y requerimientos |
| Construcción | 4–10 | Arquitectura, diseño UX, implementación y pruebas internas |
| Transición | 11–14 | Validación con usuarios, ajustes e impacto económico |
| Transversal | 1–16 | Documentación y sustentación |

**Estándares:** ISO 9241-210:2019 e ISO 9241-171:2008 (diseño centrado en el usuario y accesibilidad), ISO/IEC 25010:2023 (calidad del software), método REBA, SUS y UTAUT.