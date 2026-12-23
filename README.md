# Construcción de un artefacto para la detección de antipatrones en el ciclo de vida del desarrollo de software

**Proyecto de investigación `PIS-24-07`** · Laboratorio ADN Software · Escuela Politécnica Nacional

| | |
| --- | --- |
| Responsables | Pamela Flores (directora) · Carlos Anchundia (codirector) |
| Periodo | 2025-05 – 2026-10 |
| Estado | Finalizado |
| Página del proyecto | [adn-software.epn.edu.ec/es/proyectos/pis-24-07](https://adn-software.epn.edu.ec/es/proyectos/pis-24-07) |
| Licencia | [Apache 2.0](LICENSE) |

## Resumen

Los antipatrones son soluciones recurrentes pero ineficaces que dificultan mantener y refactorizar el software. La mayoría de los estudios sobre su detección se concentra en la implementación, aunque también aparecen en otras fases. Este proyecto desarrolló el **Artefacto Detector de Antipatrones ADN**, que integra cuatro herramientas para detectarlos en la gestión de proyectos, el análisis de requisitos, el diseño y la implementación, y las aplicó a trabajos de titulación de la Escuela Politécnica Nacional. Da continuidad al proyecto [PIS-23-28](https://github.com/software-adn-lab/pis-23-28-public).

## Objetivos

**General.** Desarrollar un artefacto para la detección de antipatrones durante el ciclo de vida del desarrollo de software, con el fin de mejorar la calidad de los procesos y productos de software.

**Específicos**

1. Identificar los problemas que generan los antipatrones en los proyectos de desarrollo de software.
2. Elaborar un procedimiento basado en evidencias que permita detectar antipatrones en las fases del ciclo de vida de desarrollo de software.
3. Construir un artefacto que permita la detección de antipatrones durante el ciclo de vida de desarrollo de software.
4. Evaluar el artefacto en base a un caso de estudio.

## Resultados

- **Clasificación por fase:** [antipatrones de gestión, requisitos, diseño e implementación](resultados/clasificacion-antipatrones-por-fase.md) que detectan los artefactos.
- **Proceso de detección:** [entradas, pasos y salidas](resultados/proceso-deteccion-por-fase.md) de cada fase.
- **Gestión de proyectos (DMAP):** en los 5 casos del estudio publicado se identificaron 7 antipatrones de Scrum, con 12 ocurrencias.
- **Requisitos (CUDMAG):** 489 de los 499 requisitos evaluados, tomados de 34 casos, presentan al menos un indicio de ambigüedad.
- **Diseño (CORE PERSE) e implementación:** [resultados por caso y limitaciones](resultados/resultados-evaluacion.md).

Detalle en [`resultados/`](resultados/) y datos en [`datos/`](datos/).

## Publicaciones

- Mosquera et al. (2026). *DMAP: An Artifact for Identifying Scrum Antipatterns in Software Projects*. CIbSE 2026. [doi:10.5753/cibse.2026.42482](https://doi.org/10.5753/cibse.2026.42482)
- Flores et al. (2026). *Approach for Management Antipattern Detection on Scrum Software Projects*. [doi:10.1007/978-3-032-28475-4_9](https://doi.org/10.1007/978-3-032-28475-4_9)
- Rivera et al. (2025). *Unraveling Software Antipatterns and Smells Definitions*. CIbSE 2025. [doi:10.5753/cibse.2025.35334](https://doi.org/10.5753/cibse.2025.35334)

Lista completa en [`publicaciones/`](publicaciones/).

## Artefactos

El [**Artefacto Detector de Antipatrones ADN**](https://github.com/software-adn-lab/art-detector-antipatrones) reúne en una sola aplicación web las herramientas de las cuatro fases. Cada una también se puede usar por separado.

| Gestión: DMAP | Requisitos: CUDMAG | Implementación |
| --- | --- | --- |
| ![Cuestionario de DMAP](_adjuntos/dmap-cuestionario.png) | ![Formulario de CUDMAG](_adjuntos/cudmag-formulario.png) | ![Panel del detector de implementación](_adjuntos/implementacion-panel.png) |

La fase de diseño la cubre CORE PERSE, una herramienta de línea de comandos. Enlaces a todos los repositorios en [`artefactos/`](artefactos/).

## Equipo

| Rol | Integrantes |
| --- | --- |
| Directora | [Pamela Flores](https://fis.epn.edu.ec/index.php/es/la-facultad/planta-docentes/217-flores-naranjo-pamela-catherine) |
| Codirector | [Carlos Anchundia](https://fis.epn.edu.ec/index.php/es/la-facultad/planta-docentes/219-anchundia-valencia-carlos-eduardo) |
| Colaboradores | [Marcela Mosquera](https://fis.epn.edu.ec/index.php/es/la-facultad/planta-docentes/381-mosquera-espinosa-evelyn-marcela) · Richard Rivera |
| Ayudantes de investigación | [Ximena Rocha](https://github.com/EveRocha11) · [Sebastian Sarasti](https://github.com/SebSar1) · [Jimmy Valladares](https://github.com/JotaValla) |
| Autores de las tesis de base | Jorge Segovia · Xavier Carpio · Jeremy Torres · David Averos |

## Cómo citar

Usa el botón **Cite this repository** de GitHub o los datos de [`CITATION.cff`](CITATION.cff).

## Contacto

Pamela Flores · pamela.flores@epn.edu.ec
