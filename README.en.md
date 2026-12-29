# ARTEX: the tool, its instances and its consoles

[Leer en español](README.md)

ARTEX is a penetration testing platform run by AI agents. It was released in July 2026 for auditors, and since August state-sponsored groups and criminals have used it too. This research by [Nodus Inteligencia](https://www.nodusinteligencia.com/en/) gathers 6,278 consoles in 70 countries, 45 published campaigns and the registration of the consoles that Shodan places in Spain.

- **Article:** <https://www.nodusinteligencia.com/en/investigacion-artex.html>
- **Full report:** [44-page PDF](informe/nodus-informe-artex-2026-12-es.pdf), in Spanish, TLP:CLEAR
- **Data:** 24 CSV tables in [`datos/`](datos/), with Spanish headers explained in [`datos/README.md`](datos/README.md)

![Graph of ARTEX with its variants, campaigns and addresses](imagenes/telar-artex.webp)

## Key findings

| | |
|---|---|
| Distinct consoles gathered | **6,278**, in 70 countries |
| Published campaigns, cases and advisories | **45** |
| Actors that have used it | **13** |
| Consoles also seen in an attack | **36** |
| Consoles that Shodan and public lists place in Spain | **358** |
| Of the 344 whose registration was checked, in Spanish ranges | **3** |

1. **ARTEX is now a common attack tool**, used by state-sponsored groups and criminals alike. High confidence.
2. **Taking the code down did not stop it.** The author removed it on 8 October and Intezer has counted 7,596 new consoles since. High confidence.
3. **Spain is not a console hotspot, it is a geolocation error.** Of the 344 addresses whose registration was checked, 341 are registered abroad. Most sit in ranges that Vodafone ONO sold to other companies, and location tables have not caught up. High confidence.
4. **A single setup accounts for 81% of the "Spanish" consoles.** The range 82.158.204[.]0/23 holds 290 of them, with the same version, language and page. Who runs it is unknown. High confidence.
5. **Address lists are useful for looking back, not for blocking.** A console lasts a median of 8 days, and 91% of the addresses in the most complete public list carry no context. High confidence.

A console is the panel of whoever runs ARTEX, not a victim's machine. Auditors with permission use it too, so finding one does not prove an attack.

## The data

| Folder | Contents |
|---|---|
| [`datos/consolas/`](datos/consolas/) | Consoles by country, network, variant, port and version; ranges with the most consoles, ArtexFleet panels and other firms' counts |
| [`datos/espana/`](datos/espana/) | Consoles placed in Spain, their country of registration and the transfers of their ranges |
| [`datos/campanas/`](datos/campanas/) | The 45 campaigns with their source, the 13 actors, the timeline, 42 vulnerabilities and 46 MITRE ATT&CK techniques |
| [`datos/indicadores/`](datos/indicadores/) | The 36 consoles seen in an attack, the addresses in the two FBI advisories, detection signals, and Shodan fingerprints and queries |

Addresses are defanged (`192.0.2[.]1`). Do not connect to them or add them to a blocklist without checking them first.

## Method and limits

Consoles were found in Shodan by title, product and page fingerprints, and merged with public lists, mainly [Cipher Cortex's](https://github.com/CipherCortex/artex-iocs). Range registration comes from RIPE NCC. The data is from 27 December 2026. No console was accessed and no request was sent to any address in this research. Three consoles have a Spanish registration; we do not publish their address or operator. Vodafone ONO, Virtual Systems and Sollutium appear as holders or network providers, and nothing links them to ARTEX.

## How to cite

> Nodus Inteligencia (2026). *ARTEX: the tool, its instances and its consoles*. 28 December 2026. https://www.nodusinteligencia.com/en/investigacion-artex.html

## Licence and contact

Text and tables by Nodus Inteligencia may be used and shared for non-commercial purposes, with credit and a link to <https://www.nodusinteligencia.com/> ([CC BY-NC 4.0](LICENSE)). Third-party material keeps its own terms: see [`TERCEROS.md`](TERCEROS.md). Contact: <contacto@nodusinteligencia.com>.
