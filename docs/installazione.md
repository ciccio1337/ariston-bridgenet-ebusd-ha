# Installazione

Tempo richiesto: circa mezz'ora, con l'adattatore già collegato al bus.

## 1. Adattatore eBUS

Collegate e configurate l'adattatore seguendo le sue istruzioni, poi annotatene l'indirizzo IP. Conviene assegnargli un IP fisso nel router.

## 2. MQTT

1. Installate e avviate l'add-on **Mosquitto broker**.
2. In *Impostazioni > Dispositivi e servizi* aggiungete l'integrazione **MQTT**.

## 3. Add-on eBUSd

1. In *Impostazioni > Add-on > Raccolta di add-on > tre puntini > Archivi* aggiungete `https://github.com/LukasGrebe/ha-addons`.
2. Installate **eBUSd**, senza avviarlo.
3. Nella scheda *Configurazione* passate alla modifica YAML e incollate [`opzioni-addon.yaml`](../ebusd/opzioni-addon.yaml), mettendo l'IP del vostro adattatore.

Il prefisso davanti all'IP dipende dall'adattatore: `ens:` vale per quelli in modalità *enhanced* via rete. Per gli altri vedete la [documentazione di ebusd](https://github.com/john30/ebusd/wiki/2.-Run).

## 4. File di configurazione

Copiate questi **tre** file nella cartella dell'add-on:

- `_templates.csv`
- `ariston.csv`
- `ariston_extra.csv`
- `ariston_menu.csv` (facoltativo: parametri dei menu)

La cartella è `/addon_configs/XXXXXXXX_ebusd/`, dove la prima parte è un codice. Si raggiunge con l'add-on *Samba share* o *Studio Code Server*. Dentro l'add-on corrisponde a `/config/`.

> La vecchia posizione `/config/www/...` è da evitare: tutto ciò che sta in `www` è leggibile senza password da chi raggiunge Home Assistant.

## 5. Avvio e controllo

Avviate l'add-on e guardate il registro. Deve comparire:

```
read config files, got 336 messages
```

Il numero cambia se modificate i file. Le entità arrivano gradualmente:

| Dopo | Cosa trovate |
|---|---|
| pochi secondi | valori in tempo reale: modo, frequenza, portata |
| circa 15 minuti | contatori, ore, impostazioni delle zone |
| circa 30 minuti | impostazioni trasmesse solo periodicamente |

## 6. Sensori e COP

1. Copiate [`ariston_pdc.yaml`](../homeassistant/packages/ariston_pdc.yaml) in `/config/packages/`.
2. In `configuration.yaml` verificate che ci sia:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. *Strumenti per sviluppatori > YAML > Verifica configurazione*, poi riavviate Home Assistant.

I primi valori possono richiedere 15 minuti. I consumi giornalieri e mensili e il COP partono da zero al momento dell'installazione.

Ora potete aggiungere i [pannelli](pannelli.md).

## 7. Dashboard Energia

In *Impostazioni > Plance > Energia > Dispositivi individuali* aggiungete `sensor.pdc_energia_riscaldamento`, `sensor.pdc_energia_acs` e `sensor.pdc_energia_raffrescamento`.

## Problemi comuni

| Sintomo | Causa e rimedio |
|---|---|
| `element not found, field type ONOFF` | Manca `_templates.csv` |
| `error reading config files` | Un file CSV è stato alterato: ricopiatelo |
| `unable to load scan config` | Innocuo: i dispositivi Ariston non rispondono all'identificazione standard |
| `arbitration lost` ogni tanto | Normale su un bus condiviso: ebusd riprova al giro successivo |
| `arbitration lost` continuo | Controllate il segnale Wi-Fi e il cablaggio dell'adattatore |
| Entità "sconosciuta" dopo un'ora | Il dato non esiste o non viene mai trasmesso nel vostro impianto: si può disabilitare |
| Mancano mandata, ritorno o COP | Manca la riga `filter-name+=` nelle opzioni dell'add-on |
| Un altro valore nel log non compare in HA | Il filtro `filter-name` pubblica solo i messaggi con certe parole nel nome: aggiungete la vostra alla stessa riga, separata da `\|` |

## Prima di condividere un log

Il registro di avvio dell'add-on contiene la **password MQTT** (`--mqttpass`) e indirizzi della vostra rete. Cancellateli prima di pubblicarlo.
