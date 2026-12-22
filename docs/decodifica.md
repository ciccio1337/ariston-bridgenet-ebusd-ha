# Come sono stati decodificati i registri

Per chi vuole capire, verificare o continuare il lavoro.

## Metodo

Sono state analizzate circa 35 ore di traffico grezzo (570.000 messaggi validi, dicembre 2026), confrontando i registri ignoti con quelli noti, con il comportamento dell'impianto e con altri progetti pubblici. I contatori di energia sono stati verificati integrando nel tempo la potenza `7c4f`: lo scarto è in genere entro il 5%.

## Chi parla sul bus

| Indirizzo | Dispositivo |
|---|---|
| `13` / `18` | Energy Manager, la centralina (master / slave) |
| `1e` | Pompa di calore |
| `7f` / `84` | Gateway e Sensys |
| `31` | ebusd |
| `fe` | Broadcast, a tutti |

## Formato dei messaggi

| Comando | Uso |
|---|---|
| `2000` | Lettura di uno o più registri. Risposta: un byte di validità, poi i valori |
| `2001`, `200e` | Lettura con valore, minimo e massimo |
| `2010`, `200f` | Broadcast di valori |
| `2020` | Scrittura |

- Un registro ha un ID di 2 byte. Nelle letture il valore occupa 2 byte se il primo byte dell'ID è tra `40` e `bf`, altrimenti 1.
- I numeri sono *little endian*. Le temperature sono in decimi di grado.
- I contatori a 32 bit occupano due registri consecutivi: prima la parte bassa, poi quella alta.
- **Attenzione al byte di validità:** nelle definizioni serve `IGN:1` prima del valore, altrimenti si legge la maschera.

## Registri decodificati

| Registro | Significato | Stato |
|---|---|---|
| `52d9`+`53d9` | Energia elettrica riscaldamento, unità 10 kJ (360 = 1 kWh) | ✅ |
| `54d9`+`55d9` | Energia elettrica ACS | ✅ |
| `56d9`+`57d9` | Energia elettrica raffrescamento | ❔ dedotto dalla posizione |
| `5ad1`, `5bd1` | Ore di carica puffer, caldo e freddo | 🟡 |
| `759e` | Temperatura alta del puffer | 🟡 |
| `769e` | Sonda bassa del puffer; qui coincide con il ritorno | 🟡 |
| `649f` | Setpoint di mandata in uso, uguale a `6047` | ✅ |
| `1b45` | Richiesta di carica del puffer | 🟡 |
| `d99c` | 1/2: carica puffer oppure livello ridotto/comfort | ❔ |
| `d746` | Livello ACS: 1 economy, 2 comfort | ✅ |
| `c446` | Limite di frequenza del compressore, % | ✅ |
| `1ef3` | Modalità silenziosa attiva | ✅ |
| `cd46` | Modo richiesto alla pompa | ✅ |
| `6a47` | Mandata richiesta alla pompa | ✅ |
| `d09c` | Servizio richiesto: 0 ferma, 2 ACS o post-circolazione, 10 riscaldamento | 🟡 |
| `659f` | Delta T richiesto, 5,0 K | 🟡 |
| `6197`-`6797` | Mandata calcolata per le zone 1-7 | 🟡 |
| `c33e` | Conto alla rovescia di comunicazione | 🟡 |

### Fase della centralina (`c74b`)

| Valore | Significato |
|---|---|
| 20 / 71 | ACS / fine ACS |
| 161 / 162 | Riscaldamento, prima ora / a regime |
| 178 | Avvio del circolatore |
| 74 | Post-circolazione |
| 190 / 191 | Ferma / richiesta in attesa (il 191 viene da un altro progetto) |

### Stato del compressore (`d84b`)

| Valore | Significato |
|---|---|
| 1 | In arresto |
| 10 / 19 | Standby / fermo |
| 11 | Pausa di protezione |
| 12, 13, 14 | Fasi di avvio |
| 15 | In funzione |
| 18 | Sbrinamento |

## Modalità silenziosa e limite del compressore

Sull'impianto di prova la modalità silenziosa (`1ef3` = 1) limita il compressore al 75% (`c446`). Quando si disattiva, il limite passa al 100% entro pochi secondi; quando si riattiva, torna al 75%. Osservato nei log del 9 e 10 dicembre 2026, durante la carica ACS.

Il limite riguarda la potenza massima: a basso carico il compressore modula comunque molto sotto. Gli orari sono in `quiet_start_timer` e `quiet_end_timer` (menu 1.12.3 e 1.12.4).

## Come regola il puffer

Con setpoint fisso (`1f23` = 0) la carica parte quando `759e` scende sotto *setpoint − isteresi* e finisce al setpoint.

| Registro | Parametro | Menu Sensys |
|---|---|---|
| `692e` | Setpoint comfort riscaldamento | 20.0.3 |
| `672e` | Isteresi | 20.0.2 |
| `1f23` | Setpoint fisso o variabile | 20.0.7 |
| `d12c` | Carica con una o due sonde | 20.0.1 |
| `7d2b` | Offset di mandata della pompa | 17.2.3 |

I numeri di menu possono cambiare con il modello e la versione del software.

## Lettura dei parametri

Su questa centralina (`18`) ebusd ottiene i parametri solo con il comando `2000`: a `2001` arriva una risposta vuota. La pompa (`1e`) invece risponde anche a `2001`. Una risposta `01 00` significa che il registro non esiste.

I registri `c194`-`c794` sono il modo delle zone 1-7: 0 spento, 1 programma orario, 2 manuale. `6247` vale 19 solo a pompa ferma, ma non è chiaro cosa misuri. Quasi tutti gli altri registri senza nome che passano sul bus sono parametri delle zone 4-7.

## Ancora da capire

`6247`, `6347`, `6447`, `cf9c`, `d79c`, `d1f2`, `d2f2`, `d3f2`, `d3f9`, `ddf2`, `d5f0`, `c046`, `df9c`, `0845`, `1945`, `0af4`, `d346`.

I contatori di ore `55d1` (riscaldamento) e `54d1` (raffrescamento) su questo impianto valgono 0; il totale è in `40d1`.

I contatori di **calore prodotto** (`46d9`-`49d9`, `5cd9`, `5dd9`) su questo impianto valgono 0: per questo il COP è calcolato.

## Come contribuire

1. Aggiungete alle opzioni dell'add-on `--lograwdata`, `--lograwdatafile=/config/raw.log` e `--lograwdatasize=10000`.
2. Annotate con l'orario cosa fa l'impianto: avvio ACS, cambio setpoint, sbrinamento, raffrescamento.
3. Aprite una segnalazione con le righe interessanti e modello della macchina, **senza password, indirizzi e numeri di serie**.

Sono particolarmente utili log in **raffrescamento** e di impianti con più zone.
