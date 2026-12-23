# Resultados de la evaluación

Los artefactos se aplicaron a trabajos de titulación de la Escuela Politécnica Nacional, identificados con un código `SC`. Cada artefacto tiene sus propios criterios de selección, por eso la cobertura varía.

| Artefacto | Casos con resultados |
| --- | --- |
| DMAP | 26 |
| CUDMAG | 34 |
| CORE PERSE | 12 |
| Implementación | 7 |

Los resultados indican lo que señalan los artefactos a partir de la documentación disponible. No son una valoración de la calidad de los trabajos ni de sus autores.

## Gestión de proyectos: DMAP

El estudio publicado en [CIbSE 2026](https://doi.org/10.5753/cibse.2026.42482) partió de 164 trabajos y analizó 5 en detalle (SC31, SC47, SC52, SC86 y SC94). Después, el artefacto se aplicó a otros 21 casos.

| Antipatrón de Scrum | Casos publicados (5) | Total de casos (26) |
| --- | --- | --- |
| Planning too detailed | 4 | 17 |
| #NoDocumentation | 3 | 16 |
| 100% in advance | 0 | 15 |
| Unfinished business | 1 | 5 |
| Not enforcing the time-box | 1 | 3 |
| #NoRetro | 0 | 1 |
| No routine | 1 | 1 |
| Outdated issues | 1 | 1 |
| Over-sized | 1 | 1 |
| **Ocurrencias** | **12** | **60** |

En SC166 y SC168 no se detectó ningún antipatrón. Datos: [`dmap-antipatrones.csv`](../datos/dmap-antipatrones.csv).

## Análisis de requisitos: CUDMAG

Se evaluaron 499 requisitos de 34 casos con el cuestionario general. 489 (98,0 %) presentan al menos un indicio de ambigüedad.

| Tipo de ambigüedad | Detectada | % de requisitos | Posible |
| --- | --- | --- | --- |
| Contexto omitido | 425 | 85,2 % | 11 |
| Léxica | 362 | 72,5 % | 27 |
| Cuantificadores vagos | 353 | 70,7 % | 50 |
| Referencial | 30 | 6,0 % | 1 |
| Voz pasiva | 17 | 3,4 % | 7 |
| Sintáctica | 13 | 2,6 % | 4 |

«Posible» corresponde a la respuesta «no estoy seguro». La ambigüedad condicional no se evaluó en esta muestra. Datos: [`cudmag-ambiguedades.csv`](../datos/cudmag-ambiguedades.csv).

## Diseño: CORE PERSE

Los diagramas de clases de los trabajos se transcribieron a XMI para poder analizarlos.

| Caso | Clases analizadas | God Class | Sospechosas |
| --- | --- | --- | --- |
| SC47 | 60 | 4 | 6 |
| SC52 | 15 | 5 | 0 |
| SC164 | 43 | 5 | 17 |
| SC165 | 19 | 2 | 11 |
| SC167 | 12 | 2 | 6 |
| SC168 | 21 | 4 | 16 |
| SC174 | 20 | 8 | 0 |
| SC174 (2.ª ejecución) | 20 | 2 | 6 |
| SC176 | 11 | 2 | 3 |
| SC182 | 19 | 5 | 0 |
| SC191 | 24 | 1 | 11 |
| SC192 | 36 | 7 | 0 |
| SC193 | 40 | 6 | 9 |
| **Total (primera ejecución)** | **320** | **51** | **79** |

**Limitaciones**

- SC174 se ejecutó dos veces, con textos de contexto distintos, y el resultado cambió. Se muestran ambas.
- En todas las clases reportadas, ATFD, Fan-In y Fan-Out valen 0. Los resultados de God Class se apoyan sobre todo en WMC y TCC.
- No se reportó ningún caso de Hub-Like Dependency. Como Fan-In y Fan-Out valen 0, esto no permite concluir que no exista.

Datos: [`core-perse-clases.csv`](../datos/core-perse-clases.csv).

## Implementación: detector basado en SonarQube Cloud

Cada celda muestra las condiciones cumplidas sobre el total.

| Caso | Blob | Functional Decomposition | Spaghetti Code | Swiss Army Knife |
| --- | --- | --- | --- | --- |
| SC47 y SC52 | 1/3 | 3/5 (probable) | 3/5 (probable) | 0/1 |
| SC180 y SC183 | 2/3 (probable) | 4/5 (probable) | 5/5 (**detectado**) | 0/1 |
| SC181, componente 1 | 1/3 | 2/5 | 3/5 (probable) | 0/1 |
| SC181, componente 2 | 1/3 | 2/5 | 2/5 | 0/1 |
| SC190 | 0/3 | 3/5 (probable) | 3/5 (probable) | 0/1 |
| SC193 | 1/3 | 3/5 (probable) | 4/5 (probable) | 0/1 |

SC47 y SC52 comparten repositorio de código, igual que SC180 y SC183, por lo que tienen el mismo resultado. SC181 tiene dos componentes analizados por separado. Datos: [`implementacion-condiciones.csv`](../datos/implementacion-condiciones.csv).
