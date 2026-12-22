# Pannelli

Richiedono il pacchetto [`ariston_pdc.yaml`](../homeassistant/packages/ariston_pdc.yaml) (vedi [installazione](installazione.md), punto 6). Usano solo entità `sensor.pdc_*`, quindi non vanno adattati ai nomi del vostro impianto.

## Come aggiungerli

1. *Impostazioni > Plance > Aggiungi plancia > Nuova plancia da zero*.
2. Aprite la plancia, poi *matita > tre puntini > Editor di configurazione testuale*.
3. Cancellate il contenuto e incollate quello del file.

## Pompa di calore

File: [`pompa_di_calore.yaml`](../homeassistant/lovelace/pompa_di_calore.yaml). Solo schede native.

| Vista | Contenuto |
|---|---|
| **Panoramica** | Stato attuale, temperature, ACS e puffer, riepilogo di oggi, grafico delle 24 ore |
| **Energia e COP** | COP, consumi per servizio, grafico giornaliero, contatori totali |
| **Tecnico** | Circuito frigorifero, limiti, zona 1, cicli del compressore |

![Vista Panoramica](screenshot/panoramica.png)

![Vista Energia e COP](screenshot/energia.png)

![Vista Tecnico](screenshot/tecnico.png)

## Grafici avanzati

File: [`grafici_apexcharts.yaml`](../homeassistant/lovelace/grafici_apexcharts.yaml). Serve **ApexCharts Card**, da HACS.

- Cicli del compressore, con mandata, ritorno e puffer
- Potenza e COP
- COP giornaliero degli ultimi 30 giorni
- Avviamenti al giorno (limitati ai giorni conservati dal recorder, 10 se non modificato)

![Grafici ApexCharts](screenshot/grafici.png)

## Come leggere i dati

- **COP istantaneo:** oscilla molto e perde significato all'avvio e durante gli sbrinamenti. Per valutare l'impianto usate quello giornaliero o mensile.
- **Precisione del COP:** è una stima basata sulle sonde della macchina. Un errore di 0,3 °C su un delta T di 4 °C lo sposta di circa l'8%.
- **Raffrescamento:** la potenza termica diventa negativa. Il COP calcolato vale solo per riscaldamento e ACS.
- **Avviamenti:** molti cicli da 10-15 minuti indicano che la casa assorbe meno calore del minimo prodotto dalla pompa. Pochi cicli lunghi sono preferibili.
