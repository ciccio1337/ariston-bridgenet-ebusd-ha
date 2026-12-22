# Pompa di calore Ariston / Elco in Home Assistant, via eBUS

Legge i dati di una pompa di calore **del gruppo Ariston con bus BridgeNet** (provato su **Elco AEROTOP MONO 11X**) direttamente dal bus, in locale e senza cloud, e li porta in Home Assistant tramite [ebusd](https://github.com/john30/ebusd).

> **English:** ebusd configuration for Ariston / Elco BridgeNet heat pumps (tested on an Elco AEROTOP MONO 11X), with extra decoded registers (energy counters, buffer, compressor state, live power), a Home Assistant package with COP calculation and ready-made Lovelace dashboards. Documentation is in Italian. Based on the work of [wrongisthenewright](https://github.com/wrongisthenewright/ebusd-configuration-ariston-bridgenet), GPL-3.0.

## Cosa si ottiene

- **Funzionamento in tempo reale:** modo, frequenza e stato del compressore, portata, mandata e ritorno, potenza assorbita.
- **Energia:** contatori elettrici separati per riscaldamento, acqua sanitaria (ACS) e raffrescamento.
- **Rendimento:** potenza termica e COP istantaneo, giornaliero e mensile.
- **ACS, puffer e zone:** temperature, obiettivi, richieste.
- **Diagnostica:** pressioni, temperature del circuito frigorifero, ore, avviamenti, sbrinamenti.
- **Pannelli pronti** da incollare in Home Assistant.

## Screenshot

| Panoramica | Energia e COP |
|---|---|
| ![Vista Panoramica](docs/screenshot/panoramica.png) | ![Vista Energia e COP](docs/screenshot/energia.png) |
| **Tecnico** | **Grafici ApexCharts** |
| ![Vista Tecnico](docs/screenshot/tecnico.png) | ![Grafici ApexCharts](docs/screenshot/grafici.png) |

Dati reali, ripresi meno di un'ora dopo l'installazione: per questo i grafici sono ancora quasi vuoti.

## Contenuto

| Cartella | File | A cosa serve |
|---|---|---|
| `ebusd/` | [`ariston.csv`](ebusd/ariston.csv) | Definizioni principali, dal progetto originale con alcune correzioni |
| | [`ariston_extra.csv`](ebusd/ariston_extra.csv) | Registri decodificati in questo progetto |
| | [`ariston_menu.csv`](ebusd/ariston_menu.csv) | Facoltativo: parametri dei menu Sensys, in sola lettura |
| | [`_templates.csv`](ebusd/_templates.csv) | Tipi di dato usati dagli altri due: **obbligatorio** |
| | [`opzioni-addon.yaml`](ebusd/opzioni-addon.yaml) | Configurazione dell'add-on |
| `homeassistant/` | [`packages/ariston_pdc.yaml`](homeassistant/packages/ariston_pdc.yaml) | Sensori con nomi stabili, COP, contatori |
| | [`lovelace/pompa_di_calore.yaml`](homeassistant/lovelace/pompa_di_calore.yaml) | Plancia con schede native |
| | [`lovelace/grafici_apexcharts.yaml`](homeassistant/lovelace/grafici_apexcharts.yaml) | Grafici avanzati, facoltativi |

## Documentazione

1. [Installazione passo per passo](docs/installazione.md)
2. [Le entità spiegate](docs/entita.md)
3. [I pannelli](docs/pannelli.md)
4. [Come sono stati decodificati i registri](docs/decodifica.md)
5. [Elenco completo dei messaggi](docs/elenco-completo.md)

## Cosa serve

| Componente | Obbligatorio | Note |
|---|---|---|
| Adattatore eBUS | sì | Vedi l'[elenco nel wiki di ebusd](https://github.com/john30/ebusd/wiki/6.-Hardware) |
| [Add-on eBUSd](https://github.com/LukasGrebe/ha-addons) | sì | Provato con la versione 26.1.11 |
| Add-on Mosquitto e integrazione MQTT | sì | Creano le entità in Home Assistant |
| [ApexCharts Card](https://github.com/RomRider/apexcharts-card) (HACS) | no | Solo per i grafici avanzati |

## Su quale impianto è stato provato

Pompa di calore **Elco AEROTOP MONO 11X**, **senza caldaia**, con Energy Manager, interfaccia Sensys, gateway, puffer e bollitore ACS, in riscaldamento e ACS invernali, con Home Assistant 2026.12. Il raffrescamento non è ancora stato verificato.

Altri impianti BridgeNet (Ariston, Chaffoteaux, Elco) possono avere registri diversi. **Se avete una caldaia**, nel file `ariston.csv` togliete `#NO-BOILER# ` all'inizio delle righe che la riguardano.

## Avvertenze

- Collegarsi al bus può invalidare la garanzia. Nell'impianto c'è la tensione di rete: se non siete pratici, fatevi aiutare da un tecnico.
- Con la configurazione proposta ebusd **legge soltanto**. `ariston.csv` contiene anche comandi di scrittura, che Home Assistant non mostra se si usa il filtro predefinito. Abilitateli solo se sapete cosa state cambiando.
- Progetto amatoriale, non affiliato ad Ariston, fornito senza garanzie.

## Crediti e licenza

- `ariston.csv` e `_templates.csv` derivano da [wrongisthenewright/ebusd-configuration-ariston-bridgenet](https://github.com/wrongisthenewright/ebusd-configuration-ariston-bridgenet). Senza quel lavoro questo progetto non esisterebbe.
- Per confrontare i registri sono stati utili [koszoaron/ebusd-ariston-nimbus](https://github.com/koszoaron/ebusd-ariston-nimbus), [claytonn73/ariston-nimbus-ebusd](https://github.com/claytonn73/ariston-nimbus-ebusd), [gigg0at/ebusd-elco-mono2](https://github.com/gigg0at/ebusd-elco-mono2), [gatisvil/nimbus-flex-ebusd](https://github.com/gatisvil/nimbus-flex-ebusd), [SietseWijnker/atag-energion-ebusd](https://github.com/SietseWijnker/atag-energion-ebusd) e [ysard/ebusd_configuration_chaffoteaux_bridgenet](https://github.com/ysard/ebusd_configuration_chaffoteaux_bridgenet).
- Analisi dei log e documentazione realizzate con l'aiuto di Claude (Anthropic).

Licenza [GPL-3.0](LICENSE), la stessa del progetto originale.

### Modifiche ad `ariston.csv` rispetto all'originale (dicembre 2026)

- Righe della caldaia disattivate con `#NO-BOILER# `.
- Corretti sei registri (`714f`, `1145`, `1345`, `1445`, `1545`, `1645`) che leggevano il byte di validità al posto del valore: gli stati risultavano sempre "on".
- Aggiunta la lettura periodica (`r1`, `r2`, `r9`) a messaggi che altrimenti restavano "sconosciuti".
