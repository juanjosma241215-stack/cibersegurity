# Constitución del proyecto de detección de anomalías en inicios de sesión

> **Etapa SDD:** 1. Constitución

| Campo | Valor |
|---|---|
| Proyecto | Detección de anomalías en inicios de sesión |
| Versión | 1.0 |
| Responsable | Equipo de dos aprendices del proyecto cibersegurity |
| Fecha | 2026-11-26 |
| Estado | En revisión por la pareja |

## 1. Propósito

Construiremos una aplicación local para que un analista pueda cargar registros ficticios de autenticación, identificar patrones inusuales y examinar los eventos que originaron cada alerta. Esta constitución establece los acuerdos de desarrollo que seguiremos ambos integrantes y que deberán respetar las herramientas de IA que utilicemos.

## 2. Tecnologías obligatorias

| Tecnología | Uso | Justificación |
|---|---|---|
| Python 3 | Implementar la aplicación y sus pruebas | Permite trabajar con archivos, análisis de datos y aprendizaje automático en un mismo lenguaje. |
| CSV y pandas | Leer, validar y agrupar eventos de autenticación | Los datos de ejemplo pueden inspeccionarse manualmente y contrastarse con los resultados de la aplicación. |
| scikit-learn | Evaluar un modelo de detección de anomalías | Permite puntuar comportamientos inusuales y comparar los resultados con los de una regla explícita. |
| Streamlit | Mostrar en una interfaz local el archivo cargado, las alertas y su evidencia | Ambos integrantes pueden construir y probar el recorrido del usuario desde Python. |
| Git y GitHub | Registrar versiones y revisar cambios en pareja | Permiten identificar qué cambió, quién lo revisó y a qué tarea corresponde. |

## 3. Principios de desarrollo

- Separaremos la lectura y validación de datos, la detección y la presentación de resultados. La misma lógica de detección deberá poder probarse sin abrir la interfaz.
- Cada alerta indicará el método que la generó y permitirá consultar los eventos de origen. Para una regla mostraremos la condición cumplida. Para el modelo mostraremos la puntuación y los datos observados.
- Ante datos inválidos, la aplicación indicará la fila o columna que requiere corrección. Conservaremos intacto el archivo de entrada.
- Cada integrante probará sus cambios con ejemplos reproducibles. Incluiremos actividad habitual, actividad inusual y casos que puedan producir falsas alarmas.

## 4. Convenciones de programación

- Usaremos nombres descriptivos en español, sin espacios ni tildes en los identificadores. Los archivos Python, módulos, variables y funciones usarán `snake_case`, por ejemplo `validar_registros`. Las clases usarán `PascalCase`.
- Mantendremos los ejemplos ficticios separados del código y de las pruebas. Cada módulo tendrá una responsabilidad identificable.
- Documentaremos el motivo de decisiones que afecten al resultado, como la elección de una ventana de tiempo o el tratamiento de duplicados. El README explicará cómo ejecutar la aplicación y reproducir el ejemplo.

## 5. Restricciones no negociables

- La primera versión analizará registros ficticios de autenticación cargados desde CSV. Quedan fuera el monitoreo de redes en vivo, el análisis de malware, la detección de phishing y el fraude bancario.
- La aplicación será de solo lectura respecto de los sistemas de autenticación. Ninguna alerta bloqueará cuentas ni modificará permisos.
- Una alerta representa un patrón que merece revisión. La interfaz deberá permitir que el analista examine la evidencia antes de sacar conclusiones.

## 6. Seguridad y privacidad

- Los ejemplos contendrán identificadores ficticios de usuario y dispositivo, fecha y hora del intento y resultado del acceso. Cada fila podrá identificarse dentro del archivo para reconstruir una alerta.
- Excluiremos registros reales, datos personales, contraseñas, tokens y claves de los archivos de prueba, mensajes de diagnóstico y repositorio.
- Validaremos las columnas requeridas, los campos vacíos, las fechas y los valores de resultado admitidos antes del análisis. El tratamiento de duplicados quedará definido en la especificación.
- El procesamiento se hará en el equipo local. Los registros cargados se usarán durante la sesión y no se enviarán a servicios externos ni a asistentes de IA.

## 7. Reglas para el uso de IA

1. Leer esta constitución y la especificación aprobada antes de programar. Seguir el orden acordado en `PLAN.md` y `TASKS.md`.
2. Implementar una tarea verificable a la vez. Consultar a la pareja cuando una ambigüedad afecte al alcance, a los datos o al comportamiento de una alerta.
3. Respetar las tecnologías acordadas y explicar los archivos modificados, el requisito atendido y las limitaciones conocidas.
4. Revisar el código generado antes de integrarlo. Solo registrar una prueba como exitosa cuando se haya ejecutado y su resultado coincida con el esperado.
5. Para evaluar el detector, separar los ejemplos de ajuste de los de evaluación. Registrar tanto las alertas incorrectas como los casos inusuales que el detector omitió.

## 8. Control de versiones

- Repositorio del equipo: [juanjosma241215-stack/cibersegurity](https://github.com/juanjosma241215-stack/cibersegurity).
- Mantendremos la versión integrada en `main`. Cada integrante trabajará en una rama por tarea, por ejemplo `feat/carga-csv` o `docs/especificacion`.
- Cada commit describirá un cambio concreto, por ejemplo `Valida las fechas del archivo CSV`.
- Quien implemente una tarea adjuntará la evidencia en la revisión. El otro integrante comprobará el resultado antes de integrarlo. Alternaremos la autoría y la revisión durante el proyecto.

## 9. Gestión de cambios

Cualquiera de los dos podrá proponer un cambio. Registraremos su motivo y su impacto en los requisitos, las tareas y las pruebas. Cuando ambos estemos de acuerdo, actualizaremos los documentos afectados y anotaremos la decisión.

| Fecha | Regla modificada | Justificación | Aprobó |
|---|---|---|---|
| 2026-11-26 | Redacción inicial de la versión 1.0 | Acordar el alcance, el uso de datos ficticios y la forma de trabajar en pareja. | Pendiente de revisión conjunta |

## 10. Checklist de aprobación

- [x] Tecnologías definidas para revisión.
- [x] Principios y convenciones documentados.
- [x] Restricciones explícitas.
- [x] Seguridad y privacidad consideradas.
- [ ] Reglas para la IA aprobadas por ambos integrantes.
- [ ] Constitución revisada y aprobada por ambos integrantes.

**Estado final:** En revisión.
