# Mapa de Procesos y Modelo de Ciclo de Vida — PetAdopt

> Generado con el workflow de flujo único. Representa los nueve procesos
> clave (ISO/IEC/IEEE 12207:2017) que se ejecutan en secuencia en cada
> incremento del modelo de ciclo de vida incremental. Los procesos
> estratégicos y de apoyo, y la justificación del modelo, están en la wiki
> (páginas 03a-Mapa-Procesos-Caracterizacion y 04c-Modelo-Ciclo-Vida).

## Proceso: 6.4.2 Definición de necesidades y requisitos de los interesados

- **Entradas:** Enunciado del proyecto y extensión del Paso 1, actores (wiki: 02b-Actores), necesidades del negocio (wiki: 02c-Necesidades-Negocio), retroalimentación de la validación del incremento anterior.
- **Actividades:** Identificar a los interesados y sus roles; obtener y analizar sus necesidades; resolver las ambigüedades del enunciado; acordar con el cliente las necesidades que cubre el incremento.
- **Salidas:** Necesidades de los interesados (wiki: 02d-Necesidades-Interesados), registro de ambigüedades y supuestos.
- **Recursos:** BABOK v3, representante del cliente, wiki del proyecto.

## Proceso: 6.4.3 Definición de requisitos del sistema/software

- **Entradas:** Necesidades de los interesados (NI-01 a NI-15), requisitos de calidad del enunciado, requisitos de interfaz (wiki: 02e-Requisitos-Interfaz).
- **Actividades:** Redactar los RF como historias de usuario con criterios de aceptación; definir los RNF con su característica de calidad, métrica y umbral; agrupar los requisitos por módulo; establecer la línea base de requisitos del incremento.
- **Salidas:** Requisitos funcionales y no funcionales (issues RF y RNF agrupados por módulo, vista Registro de Requisitos), línea base de requisitos.
- **Recursos:** Formularios de issues de GitHub, ISO/IEC 25010:2011, equipo del proyecto.

## Proceso: 6.4.4 Definición de la arquitectura

- **Entradas:** Línea base de requisitos, RNF de rendimiento, disponibilidad y seguridad, requisitos de interfaz INT-01 a INT-04, tecnologías definidas (Python con Django, base de datos SQL).
- **Actividades:** Definir los componentes principales del sistema (aplicación Django, base de datos, almacenamiento de imágenes, servicios externos); definir cómo escala la aplicación para atender 1.000 usuarios simultáneos; definir las interfaces con los servicios externos; registrar las decisiones de arquitectura.
- **Salidas:** Descripción de la arquitectura, registro de decisiones de arquitectura, definición de las interfaces externas.
- **Recursos:** Documentación de Django, herramientas de diagramación, arquitecto o líder técnico del equipo.

## Proceso: 6.4.5 Definición del diseño

- **Entradas:** Descripción de la arquitectura, requisitos de los módulos del incremento, RNF-06 (WCAG 2.1 AA) y RNF-14 (navegadores y pantallas).
- **Actividades:** Diseñar el modelo de datos de los módulos del incremento; diseñar las vistas, formularios y URL de Django; diseñar las pantallas con criterios de accesibilidad y adaptación a móviles; revisar el diseño con el equipo.
- **Salidas:** Modelo de datos del incremento, diseño de las pantallas, especificación de los componentes que se construirán.
- **Recursos:** Herramientas de diagramación y prototipado, guía WCAG 2.1, equipo de desarrollo.

## Proceso: 6.4.7 Implementación

- **Entradas:** Diseño del incremento, requisitos con sus criterios de aceptación, estándares de codificación.
- **Actividades:** Codificar los modelos, vistas y plantillas en Django, HTML, CSS y JavaScript; escribir las pruebas unitarias; documentar el código; integrar los cambios en el repositorio mediante pull requests revisados.
- **Salidas:** Código fuente de los módulos del incremento, pruebas unitarias, documentación técnica del código.
- **Recursos:** Python y Django, base de datos SQL, entorno de desarrollo, repositorio Git, equipo de desarrollo.

## Proceso: 6.4.8 Integración

- **Entradas:** Código del incremento, versión integrada del incremento anterior, servicios externos configurados (INT-01 a INT-04).
- **Actividades:** Integrar los módulos nuevos con la versión existente; conectar los servicios externos de correo, geocodificación, almacenamiento y monitoreo; desplegar la versión integrada en el entorno de pruebas; corregir los defectos de integración.
- **Salidas:** Versión integrada del sistema en el entorno de pruebas, registro de defectos de integración.
- **Recursos:** Entorno de pruebas, repositorio Git, cuentas de prueba de los servicios externos.

## Proceso: 6.4.9 Verificación

- **Entradas:** Versión integrada, criterios de aceptación de los RF, métricas y umbrales de los RNF.
- **Actividades:** Diseñar los casos de prueba a partir de los criterios de aceptación; ejecutar las pruebas funcionales y de regresión; ejecutar las pruebas de carga (RNF-01 a RNF-03), seguridad (RNF-09, RNF-10 y RNF-16) y accesibilidad (RNF-06); registrar y dar seguimiento a los defectos.
- **Salidas:** Casos de prueba, informe de verificación del incremento, registro de defectos.
- **Recursos:** Herramientas de pruebas automatizadas, de carga, de seguridad y de accesibilidad; entorno de pruebas; equipo de pruebas.

## Proceso: 6.4.10 Transición

- **Entradas:** Versión verificada, informe de verificación, entorno de producción.
- **Actividades:** Planificar el despliegue; migrar la base de datos de producción; desplegar el incremento; verificar el funcionamiento en producción; entregar la documentación de uso a refugios y administradores.
- **Salidas:** Incremento desplegado en producción, notas de versión, documentación de uso.
- **Recursos:** Entorno de producción, procedimiento de despliegue, servicio de monitoreo (INT-04).

## Proceso: 6.4.11 Validación

- **Entradas:** Incremento en producción, necesidades de los interesados, criterios de aceptación del cliente.
- **Actividades:** Planificar las sesiones de validación con adoptantes y refugios; observar la ejecución de tareas reales; aplicar el cuestionario SUS; analizar los resultados y registrar los ajustes para el siguiente incremento; obtener la aceptación del cliente.
- **Salidas:** Informe de validación (puntaje SUS y tasa de tareas completadas), acta de aceptación del incremento, solicitudes de mejora para el siguiente incremento.
- **Recursos:** Cuestionario SUS, usuarios representativos (al menos 8), representante del cliente.

