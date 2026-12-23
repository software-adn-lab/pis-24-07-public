# Clasificación de antipatrones por fase

## 1. Gestión de proyectos (DMAP)

Los antipatrones de gestión se reconocen a través de prácticas disfuncionales de Scrum. La vinculación indica la fuerza de la relación en la escala NPLF: **P** débil, **L** moderada, **F** fuerte.

| Antipatrón de gestión | Descripción | Antipatrones de Scrum vinculados |
| --- | --- | --- |
| **Fire Drill** | Periodos largos de pasividad seguidos de una fase intensa y caótica antes de las entregas | Over-sized (F), Unfinished business (L), Not delivering the Sprint Goal (F) |
| **Glass Case Plan** | Plan inicial que no se actualiza y se supone suficiente para todo el proyecto | Status report (L), Outdated issues (L), Too little planning (F), No Sprint Review (P), #NoRetro (L), #NoDocumentation (P) |
| **Inflexible Plan** | Plan que no se adapta a los cambios de requisitos o prioridades | Over-sized (F), 100% in advance (F), Planning too detailed (F) |
| **Road to Nowhere** | Falta de planificación clara | No routine (P), Outdated issues (L), Too little planning (F), No business objective, no Sprint Goal, just random stuff (L), No Sprint Review (P), #NoRetro (L) |
| **Project Mismanagement** | Falta de control y seguimiento durante la ejecución | Not enforcing the time-box (L), Unfinished business (L), Not delivering the Sprint Goal (F), Death by PowerPoint (P), #NoDocumentation (P) |

El mapeo completo está en [`mapeo-scrum-gestion.csv`](../datos/mapeo-scrum-gestion.csv).

## 2. Análisis de requisitos (CUDMAG)

En esta fase no hay una taxonomía formal de antipatrones. El artefacto trabaja con los *requirement smells*, en concreto con la ambigüedad.

| Tipo de ambigüedad | Descripción |
| --- | --- |
| **Condicional** | Fallos lógicos, temporales o de consistencia en estructuras del tipo «si… entonces» |
| **Léxica** | Palabras o frases con más de un significado según el contexto |
| **Sintáctica** | Construcciones que admiten más de una interpretación gramatical |
| **Referencial** | Pronombres o referencias cuya identidad no está clara |
| **Cuantificadores vagos** | Expresiones imprecisas de cantidad o frecuencia |
| **Voz pasiva** | Oraciones que omiten quién realiza la acción |
| **Contexto omitido** | Faltan condiciones, excepciones o valores para entender el comportamiento |

## 3. Diseño (CORE PERSE)

| Antipatrón | Descripción | Métricas principales |
| --- | --- | --- |
| **God Class** | Clase que concentra demasiada lógica, datos y responsabilidades | WMC, ATFD, TCC |
| **Hub-Like Dependency** | Clase que acumula un número excepcional de dependencias | Fan-In, Fan-Out |

## 4. Implementación (detector basado en SonarQube Cloud)

| Antipatrón | Descripción | *Smells* asociados |
| --- | --- | --- |
| **Blob** | Clase que concentra el control y se apoya en clases que solo guardan datos | Data Class, Large Class, Low Cohesion, Controller Class, Controller Method |
| **Spaghetti Code** | Código sin estructura clara, difícil de entender y mantener | No Polymorphism, No Inheritance, Long Method, Method No Parameter, Class Global Variable |
| **Functional Decomposition** | Fragmentación en funciones aisladas, con poca orientación a objetos | Field Private, Class One Method, Procedural Names, No Polymorphism, No Inheritance |
| **Swiss Army Knife** | Componente que ofrece demasiadas interfaces complejas | Multiple Interface |
