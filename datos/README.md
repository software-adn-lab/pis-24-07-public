# Datos

Todos los archivos son CSV en UTF-8, separados por comas. La columna `id_caso` relaciona las tablas entre sí.

## casos-de-estudio.csv

Los 35 trabajos de titulación usados como casos de estudio.

| Columna | Significado |
| --- | --- |
| `id_caso` | Código del caso (`SC` y un número) |
| `titulo` | Título del trabajo, abreviado en algunos casos |
| `enlace` | Página del trabajo en el repositorio digital de la EPN |
| `dmap`, `cudmag`, `core_perse`, `implementacion` | `si` cuando hay resultados publicados aquí de ese artefacto |

## dmap-antipatrones.csv

Una fila por cada antipatrón de Scrum detectado. SC166 y SC168 se evaluaron sin detecciones, por eso no tienen filas.

| Columna | Significado |
| --- | --- |
| `muestra` | `publicada` (los 5 casos del artículo) o `ampliada` |
| `antipatron_scrum` | Nombre del antipatrón en DMAP |
| `actividad_scrum` | Actividad de Scrum a la que pertenece |

## mapeo-scrum-gestion.csv

Relación entre antipatrones de Scrum y de gestión, según el código de DMAP.

| Columna | Significado |
| --- | --- |
| `antipatron_scrum`, `actividad_scrum`, `antipatron_gestion` | Elementos relacionados |
| `nivel_nplf` | `N`, `P`, `L` o `F` |
| `vinculacion` | El mismo nivel en palabras: no vinculado, débil, moderada o fuerte |

## cudmag-ambiguedades.csv

Una fila por cada requisito evaluado con el cuestionario general. No se incluye el texto del requisito.

| Columna | Significado |
| --- | --- |
| `id_requisito` | Identificador del requisito en el trabajo original |
| `lexica`, `sintactica`, `referencial`, `cuantificadores_vagos`, `voz_pasiva`, `contexto_omitido` | `si`, `no` o `posible` (el evaluador respondió «no estoy seguro») |
| `requisito_ambiguo` | `si` cuando hay al menos una ambigüedad detectada o posible |

## core-perse-clases.csv

Una fila por cada clase que CORE PERSE marcó. Las clases sin indicios no aparecen.

| Columna | Significado |
| --- | --- |
| `ejecucion` | Número de ejecución. Solo SC174 tiene dos, con contextos distintos |
| `clase` | Nombre de la clase en el diagrama |
| `resultado` | `god class` o `sospechosa` |
| `puntaje` | Puntaje de God Class que asigna la herramienta |
| `wmc`, `atfd`, `tcc`, `fan_in`, `fan_out`, `lrc` | Métricas calculadas para la clase |

## implementacion-condiciones.csv

Una fila por cada combinación de caso, repositorio y antipatrón.

| Columna | Significado |
| --- | --- |
| `repositorio` | Indica si el código se comparte con otro caso o qué componente se analizó |
| `condiciones_cumplidas`, `condiciones_totales` | Condiciones del antipatrón según el modelo de Moha et al. |
| `resultado` | `no detectado`, `probable` o `detectado` |

## Cómo se obtuvieron

Las tablas se extrajeron de los informes que generó cada artefacto. Los resultados de CUDMAG se leyeron de capturas de pantalla mediante reconocimiento óptico de caracteres.
