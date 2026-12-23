# Proceso para detectar antipatrones en cada fase

| Fase | Artefacto | Entrada | Salida |
| --- | --- | --- | --- |
| Gestión de proyectos | DMAP | Documentación de un proyecto que usa Scrum | Antipatrones de Scrum y de gestión relacionados, en PDF |
| Análisis de requisitos | CUDMAG | Requisitos en lenguaje natural | Tipos de ambigüedad de cada requisito |
| Diseño | CORE PERSE | Diagrama de clases UML en XMI 2.1 y contexto del proyecto | Informe JSON con clases y métricas |
| Implementación | Detector basado en SonarQube Cloud | Código fuente analizado en SonarQube Cloud | Panel web e informe PDF |

## 1. Gestión de proyectos: DMAP

1. Se reúne la evidencia documental de las actividades de Scrum.
2. Se responde un cuestionario de 45 preguntas de sí o no, tres por cada antipatrón.
3. La herramienta identifica los antipatrones de Scrum según las respuestas.
4. Cada antipatrón se relaciona con antipatrones de gestión mediante la escala NPLF, adaptada de ISO/IEC 33020:2019.

**Selección de casos:** acceso completo al documento y sus anexos, uso exclusivo de Scrum y desarrollo de un producto de software.

## 2. Análisis de requisitos: CUDMAG

1. Se extrae cada requisito como unidad de análisis.
2. Se elige el tipo de evaluación: condicional o general.
3. Se responde el cuestionario. Cada respuesta puede ser sí, no o no estoy seguro.
4. Las reglas de inferencia indican qué tipos de ambigüedad presenta el requisito.

**Selección de casos:** acceso completo al documento, especificación de requisitos explícita y redactada en lenguaje natural.

## 3. Diseño: CORE PERSE

1. El diagrama de clases en XMI se convierte en una estructura interna.
2. Se calculan las métricas de cada clase: WMC, ATFD, TCC, Fan-In, Fan-Out y LRC.
3. Se calibran los umbrales, de forma fija o según el contexto del proyecto.
4. Las reglas heurísticas marcan las clases que cumplen el patrón de un antipatrón o se acercan a él.

**Selección de casos:** diagramas legibles y convertibles a UML, al menos 10 clases o entidades persistentes y publicación desde 2010.

## 4. Implementación: detector basado en SonarQube Cloud

1. SonarQube Cloud inspecciona el código y registra sus *code smells*.
2. La herramienta los recupera por la API y los traduce a los *smells* del modelo de Moha et al.
3. Se cuenta cuántas condiciones de cada antipatrón se cumplen.
4. El resultado es **no detectado** si se cumple menos de la mitad de las condiciones, **probable** si se cumple al menos la mitad y **detectado** si se cumplen todas.

**Selección de casos:** acceso al documento y al código fuente, y desarrollo de un producto de software.
