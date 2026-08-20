[⬅ Volver al índice](00-Home.md)

# 8. Uso de Inteligencia Artificial

Esta sección se incluye de forma **obligatoria** conforme al enunciado del Challenge #1, que exige declarar el uso de herramientas de Inteligencia Artificial generativa durante el desarrollo del reto y/o la redacción de la Wiki.

## 8.1 Herramienta de IA consultada

**Claude (Anthropic)**, en su modalidad Cowork/Claude Code, fue utilizada como asistente de apoyo técnico y de redacción durante la etapa final de documentación y empaquetado del proyecto.

## 8.2 Alcance del uso de la IA

El diseño conceptual del sistema (arquitectura de sensores, modelo matemático de fusión de datos — VPD, índice evaporativo, tasa de descenso, riesgo hídrico —, umbrales de alerta, esquema de conexión en Wokwi y el firmware base) fue desarrollado previamente por el equipo, incluyendo el documento de diseño propio *"Sistema de Alerta Temprana de Riesgo Hídrico"* y los archivos de simulación (`sketch.ino`, `diagram.json`, *custom chips* en C para BME280, INA219 y panel solar).

Sobre esa base ya construida por el equipo, se usó Claude para:

1. **Estructurar y redactar la Wiki técnica** siguiendo exactamente los siete puntos exigidos en el enunciado del Challenge #1 (resumen, solución propuesta, configuración experimental, autoevaluación, conclusiones, anexos, uso de IA).
2. **Generar diagramas UML y de bloques** (diagrama de estados, de secuencia, de componentes y de bloques hardware/software) en formato Mermaid a partir de la lógica ya implementada en `sketch.ino`.
3. **Verificar de forma independiente los cálculos del modelo** (VPD, índice evaporativo, radiación estimada y riesgo hídrico) para los casos de prueba de la Sección 5, ejecutando el mismo conjunto de fórmulas del firmware en un script de Python separado y comparando resultados.
4. **Organizar el repositorio** en una estructura estándar de GitHub (README, Wiki, `firmware/`, `hardware/`, `video/`) lista para publicarse.
5. **Redactar un modelo de negocio (Business Model Canvas)** y una tabla de restricciones/estándares de ingeniería, a partir del contexto del problema descrito en el enunciado oficial.


---
[⬅ Anterior: Conclusiones y trabajo futuro](07-Conclusiones-Trabajo-Futuro.md) · [⬆ Índice](00-Home.md) · [Siguiente: Equipo de trabajo ➡](09-Equipo-Roles.md)
