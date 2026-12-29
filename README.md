# ARTEX: herramienta, instancias y consolas

[Read this in English](README.en.md)

ARTEX es una plataforma de pruebas de intrusión dirigida por agentes de IA. Nació en julio de 2026 para auditores y, desde agosto, la usan también grupos estatales y delincuentes. Esta investigación de [Nodus Inteligencia](https://www.nodusinteligencia.com/) reúne 6.278 consolas en 70 países, 45 campañas publicadas y el registro de las consolas que Shodan sitúa en España.

- **Artículo:** <https://www.nodusinteligencia.com/investigacion-artex.html>
- **Informe completo:** [PDF de 44 páginas](informe/nodus-informe-artex-2026-12-es.pdf), TLP:CLEAR
- **Datos:** 24 tablas en CSV, en [`datos/`](datos/)

![Grafo de ARTEX con sus variantes, campañas y direcciones](imagenes/telar-artex.webp)

## Lo principal

| | |
|---|---|
| Consolas distintas reunidas | **6.278**, en 70 países |
| Campañas, casos y avisos publicados | **45** |
| Actores que la han usado | **13** |
| Consolas que aparecen también en un ataque | **36** |
| Consolas que Shodan y las listas públicas sitúan en España | **358** |
| De las 344 con el registro consultado, en rangos españoles | **3** |

1. **ARTEX ya es una herramienta de ataque de uso común.** La usan grupos estatales y delincuentes. Confianza alta.
2. **Retirar el código no la frenó.** El autor lo quitó el 8 de octubre e Intezer cuenta 7.596 consolas nuevas desde entonces. Confianza alta.
3. **España no es un foco de consolas, es un error de ubicación.** De las 344 direcciones cuyo registro se ha consultado, 341 están registradas fuera. La mayoría son de rangos que Vodafone ONO vendió a otras empresas, y las tablas de ubicación aún no se han enterado. Confianza alta.
4. **Un solo montaje explica el 81 % de las consolas «de España».** El rango 82.158.204[.]0/23 tiene 290, con la misma versión, el mismo idioma y la misma página. No se sabe quién lo maneja. Confianza alta.
5. **Las listas de direcciones sirven para mirar hacia atrás, no para bloquear.** Una consola dura 8 días de mediana y el 91 % de las direcciones de la lista pública más completa no lleva contexto. Confianza alta.

Una consola es el panel de quien maneja ARTEX, no el equipo de una víctima. También la usan auditores con permiso, así que encontrar una no prueba un ataque.

## Cómo detectarla

La señal que más dura es un trabajo variado a velocidad de máquina, no la dirección ni el nombre.

- **Comportamiento.** Diez órdenes distintas en cinco minutos desde el proceso del servidor web, o más de 270 en una hora.
- **Windows.** `C:\Windows\Temp\artx_*` y `C:\Users\Public\artx*.ps1`, o `sqlservr.exe` lanzando `cmd.exe`.
- **Linux.** `/tmp/zz*.jsp` y `/tmp/zzorig.txt`.
- **AWS.** Agentes `artex-readonly/1.0`, `artex-pentest/1.0` y `artex-audit/1.0` en CloudTrail.

La lista entera, con lo que vale cada señal y sus límites, está en [`datos/indicadores/senales-de-deteccion.csv`](datos/indicadores/senales-de-deteccion.csv).

## Los datos

| Carpeta | Qué hay |
|---|---|
| [`datos/consolas/`](datos/consolas/) | Consolas por país, red, variante, puerto y versión; rangos con más consolas, paneles ArtexFleet y recuentos de otras firmas |
| [`datos/espana/`](datos/espana/) | Las consolas situadas en España, el país de su registro y los traspasos de sus rangos |
| [`datos/campanas/`](datos/campanas/) | Las 45 campañas con su fuente, los 13 actores, la cronología, 42 vulnerabilidades y 46 técnicas de MITRE ATT&CK |
| [`datos/indicadores/`](datos/indicadores/) | Las 36 consolas vistas en un ataque, las direcciones de los dos avisos del FBI, las señales de detección y las huellas y consultas de Shodan |
| [`datos/fuentes.csv`](datos/fuentes.csv) | Las 31 fuentes principales |

Las columnas se explican en [`datos/README.md`](datos/README.md). Las direcciones van desactivadas (`192.0.2[.]1`): no te conectes a ellas ni las metas en una lista de bloqueo sin comprobarlas.

## Método y límites

- Las consolas se buscaron en Shodan por el título, el producto y las huellas de la página, y se juntaron con listas públicas, sobre todo la de [Cipher Cortex](https://github.com/CipherCortex/artex-iocs). El registro de los rangos sale de RIPE NCC.
- Los datos son del 27 de diciembre de 2026. Que conste una consola no quiere decir que siga encendida.
- El país es el del alojamiento, no el de quien la maneja, y puede estar anticuado.
- No se ha entrado en ninguna consola ni se ha hecho ninguna petición a una dirección de esta investigación.
- Tres consolas tienen registro español. No publicamos su dirección ni su operador: detrás puede haber un servidor alquilado, un auditor con permiso o un equipo comprometido.
- Vodafone ONO, Virtual Systems y Sollutium aparecen como titulares o proveedores de red. Nada indica que tengan relación con ARTEX.

## Cómo citarla

> Nodus Inteligencia (2026). *ARTEX: herramienta, instancias y consolas*. 28 de diciembre de 2026. https://www.nodusinteligencia.com/investigacion-artex.html

También vale el botón «Cite this repository» de GitHub, que usa [`CITATION.cff`](CITATION.cff).

## Licencia

Los textos y las tablas de Nodus Inteligencia se pueden usar y compartir sin fines comerciales, citando la fuente y enlazando a <https://www.nodusinteligencia.com/> ([CC BY-NC 4.0](LICENSE)). Lo que es de terceros mantiene sus condiciones: ver [`TERCEROS.md`](TERCEROS.md).

## Contacto

Correcciones, dudas o datos que añadir: <contacto@nodusinteligencia.com>. [Nodus Inteligencia](https://www.nodusinteligencia.com/) es una empresa española de ciberseguridad e inteligencia de amenazas, con base en Granada.
