# LifeBetter AIoT — Proyecto Capstone (PTY4614)

Plataforma SaaS para la gestión inteligente de condominios: gastos comunes según la Ley 21.442, pagos con Webpay Plus, control de acceso con lectura de patentes (LPR) y pases QR, encomiendas, comunidad y un asistente normativo con IA. Tiene una plataforma web (Django) y una app móvil (Expo) para residentes y conserjes.

- **Equipo:** Gabriela Antúnez Torres · Ariel (Israel Ignacio) Oñate Calfulen
- **Sección:** 002V · Duoc UC, sede Plaza Oeste · Escuela de Informática y Telecomunicaciones
- **Docente:** Luis Alberto Bravo Yanes
- **Código fuente:** repositorio `Ela04/LifeBetter_Project` (privado)

Este repositorio reúne la documentación y las evidencias de las 3 fases.

## Estado del proyecto (30-11-2026, commit 936716b del código)

| Indicador                         | Resultado                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------ |
| Funcionalidades especificadas     | 192 (191 completadas, 1 en progreso: cliente LPR de borde con cámara física) |
| Casos de prueba                   | 78 de 78 aprobados (CP01 a CP74)                                               |
| Pruebas automatizadas (pytest)    | 147 de 147 PASSED                                                              |
| Defectos detectados en el Ciclo 4 | 4, todos corregidos                                                            |
| Entorno                           | Local (Python 3.14.7, Django 5.2.19, app Expo)                                 |

## Estructura

Los archivos individuales siguen el formato `Apellido_Nombre_N.N_APT122_Documento.docx`.

### Fase 1 — Definición del proyecto

- [`Evidencias Individuales`](<Fase 1/Evidencias Individuales>): autoevaluación de competencias (1.1), diario de reflexión (1.2) y autoevaluación (1.3) de cada integrante.
- [`Evidencias Grupales`](<Fase 1/Evidencias Grupales>): formativa 1.4, guía 1.5 de definición del proyecto, presentación y planilla de evaluación.
- [`Evidencias Proyecto`](<Fase 1/Evidencias Proyecto>):
  - **Documentos de Diseño:** requerimientos IEEE 830, historias de usuario, casos de uso, diagramas de clases y actividad, modelo de base de datos, mockups y Carta Gantt.
  - **Documentos de Gestión:** plan del proyecto, actas de reunión, estados de avance, CANVAS, stakeholders y resolución de conflictos.

### Fase 2 — Desarrollo del proyecto

- [`Evidencias Individuales`](<Fase 2/Evidencias Individuales>): diario de reflexión 2.1 de cada integrante.
- [`Evidencias Grupales`](<Fase 2/Evidencias Grupales>): guía 2.4 de desarrollo, guía 2.6 del informe final y planilla de evaluación del avance.
- [`Evidencias Proyecto/Documento de Diseño`](<Fase 2/Evidencias Proyecto/Documento de Diseño>): IEEE 830, historias de usuario, casos de uso y clases en su versión 2.0 (con el diagrama de clases), plan de pruebas, planilla de 78 casos de prueba (`Casos_de_Prueba.xlsx`) y resultados de pruebas con las fichas de CP01 a CP66.
- [`Evidencias Proyecto/Documentos de Gestión`](<Fase 2/Evidencias Proyecto/Documentos de Gestión>): plan del proyecto v2.0, matriz de las 192 funcionalidades (`Modulos_y_Estado_de_Avance_20-11_.xlsx`) y Gantt del plan de pruebas.
- [`Evidencias Proyecto/Evidencias de Sistema/Base de datos`](<Fase 2/Evidencias Proyecto/Evidencias de Sistema/Base de datos>): modelo lógico, 5 diagramas relacionales, script SQL y descripción de las 34 tablas.
- [`Evidencias Proyecto/Evidencias de Sistema/WEB y APP Móvil`](<Fase 2/Evidencias Proyecto/Evidencias de Sistema/WEB y APP Móvil>): una carpeta por caso de prueba con sus capturas reales y la salida completa de pytest (147 passed).
- [`Presentación Proyecto Fase 2.pptx`](<Fase 2/Evidencias Proyecto/Presentación Proyecto Fase 2.pptx>): presentación del avance.

### Fase 3 — Presentación del proyecto

- [`Evidencias Grupales`](<Fase 3/Evidencias Grupales>): `Presentación Final del proyecto (Español).pptx` con el problema, la solución, la arquitectura, los módulos por rol, el proceso de ingeniería y el guion de la demo en vivo.

Pendiente: diarios de reflexión 3.1 y presentación final ante la comisión con fecha 05/12/2026 (20 minutos de exposición con demo y 10 de preguntas).
