# Datos de la investigación de ARTEX

CSV en UTF-8, separados por comas y con cabecera. Fechas en formato AAAA-MM-DD. Las direcciones van desactivadas: cambia `[.]` por `.` para usarlas. Una celda vacía quiere decir que no consta. Datos a 27 de diciembre de 2026.

## `consolas/`

| Fichero | Filas | Contenido |
|---|---|---|
| `variantes.csv` | 7 | Nombre, qué es y consolas de cada variante. Vacío: no hemos identificado consolas suyas |
| `consolas-por-pais.csv` | 13 | Los trece países con más consolas |
| `consolas-por-red.csv` | 12 | Las doce redes con más consolas, de 720 |
| `rangos-con-mas-consolas.csv` | 27 | Rangos con 25 consolas o más |
| `puertos.csv` | 8 | Puertos más vistos. Una consola puede responder en varios |
| `versiones.csv` | 8 | Versiones más vistas. Solo 1.122 consolas dicen la suya |
| `paneles-artexfleet.csv` | 3 | Los tres paneles de despliegue masivo encontrados |
| `recuentos-publicados.csv` | 8 | Lo que han contado otras firmas. No son comparables: cada una mide otra cosa |

## `espana/`

De las 358 consolas que Shodan y las listas públicas sitúan en España, 290 son de un mismo bloque, 65 están repartidas y 3 tienen registro español y no se publican.

| Fichero | Filas | Contenido |
|---|---|---|
| `consolas.csv` | 65 | Las repartidas. `vista` es la última vez que la vio Shodan; vacía, si solo consta en listas públicas |
| `bloque-290.csv` | 290 | Las del rango 82.158.204[.]0/23 |
| `pais-del-registro.csv` | 11 | País que figura en el registro de las 344 consultadas |
| `traspasos-de-rangos.csv` | 22 | Cuándo cambió de titular cada rango y quién lo recibió, según RIPE NCC |
| `ultima-vez-vista.csv` | 4 | Cuándo se vio por última vez cada consola con fecha |

## `campanas/`

| Fichero | Filas | Contenido |
|---|---|---|
| `campanas.csv` | 45 | Fecha, sector, resumen y fuente. `vinculo_con_artex` dice qué afirma la fuente sobre el uso de ARTEX |
| `actores.csv` | 13 | Actores que la han usado según fuentes públicas |
| `cronologia.csv` | 16 | De la publicación del código al 27 de diciembre |
| `vulnerabilidades.csv` | 42 | CVE citadas junto a ARTEX y la confianza que les da su fuente |
| `tecnicas-attck.csv` | 46 | Técnicas de MITRE ATT&CK citadas por el FBI y Microsoft |

## `indicadores/`

Que una dirección figure aquí no prueba que se haya usado para atacar ni que quien la aloja lo sepa.

| Fichero | Filas | Contenido |
|---|---|---|
| `consolas-en-campanas.csv` | 36 | Consolas que figuran también en una campaña publicada. Las más útiles para buscar hacia atrás |
| `direcciones-fbi.csv` | 126 | Direcciones de los dos avisos. El FBI pide comprobarlas antes de bloquear |
| `senales-de-deteccion.csv` | 12 | Qué buscar, dónde, cuánto vale (valoración nuestra) y qué límite tiene |
| `huellas-shodan.csv` | 5 | Huellas para reconocer estos montajes si cambian de red |
| `consultas-shodan.csv` | 6 | Consultas y resultados del 27 de diciembre. Se solapan: no se suman |

## `fuentes.csv`

Las 31 fuentes principales, con su enlace. La de cada campaña está en `campanas/campanas.csv`.
