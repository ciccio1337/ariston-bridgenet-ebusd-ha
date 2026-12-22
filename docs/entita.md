# Le entità spiegate

Ci sono due livelli:

- **`sensor.pdc_*`**: creati dal [pacchetto](../homeassistant/packages/ariston_pdc.yaml), con nomi chiari e stabili. **Usate questi** per pannelli e automazioni.
- **`sensor...ebusd...`**: creati da ebusd. Il nome cambia da un'installazione all'altra, per esempio `sensor.heating_ebusd_heatpump_live_power`.

**Affidabilità:** ✅ verificato sui log · 🟡 molto probabile · ❔ da confermare

**Frequenza:** *continua* = al massimo ogni 30 secondi circa, *periodica* = ogni 12-15 minuti circa.

## Funzionamento

| Entità | Significato | Messaggio ebusd | Frequenza | |
|---|---|---|---|---|
| `sensor.pdc_modo` | Cosa sta facendo la pompa | `live_status_hp` | continua | ✅ |
| `sensor.pdc_fase` | Fase decisa dalla centralina | `live_status` | continua | 🟡 |
| `sensor.pdc_stato_compressore` | Fermo, in avvio, in funzione, sbrinamento | `live_status_hp` | continua | 🟡 |
| `sensor.pdc_frequenza_compressore` | Velocità del compressore, in Hz | `live_status_hp` | continua | ✅ |
| `sensor.pdc_limite_compressore` | Limite imposto dalla centralina, in % | `hp_request_status` | continua | ✅ |
| `sensor.pdc_modalita_silenziosa` | Modalità silenziosa attiva **in questo momento** | `quiet_mode_status` | continua | ✅ |
| `sensor.pdc_circolatore` | Pompa dell'acqua accesa | `live_status` | continua | ✅ |
| `binary_sensor.pdc_compressore_in_funzione` | Acceso se la frequenza è maggiore di 0 | calcolato | continua | ✅ |
| `binary_sensor.pdc_sbrinamento` | Sbrinamento in corso | calcolato | continua | ✅ |

**"Ferma senza richiesta" non è un errore.** Nella configurazione originale questo stato si chiama `Soft_fail`, ma nei log compare sempre a pompa spenta e senza richieste.

**"Pausa di protezione"** (*timeguard*) è l'attesa obbligatoria prima di riavviare il compressore. Se compare spesso, la pompa sta facendo cicli brevi.

## Temperature e acqua

| Entità | Significato | Messaggio ebusd | Frequenza | |
|---|---|---|---|---|
| `sensor.pdc_mandata` | Acqua in uscita dalla pompa di calore | `coolat_data` | continua | ✅ |
| `sensor.pdc_ritorno` | Acqua di ritorno | `coolat_data` | continua | ✅ |
| `sensor.pdc_mandata_richiesta` | Temperatura chiesta dalla centralina | `hp_request_status` | continua | ✅ |
| `sensor.pdc_portata_acqua` | Portata, in L/min | `live_status_hp` | continua | ✅ |
| `sensor.pdc_temperatura_esterna` | Temperatura esterna | `ext_temp` | variabile | ✅ |
| `sensor.pdc_delta_t` | Mandata meno ritorno | calcolato | continua | ✅ |

## Acqua sanitaria, puffer e zone

| Entità | Significato | Messaggio ebusd | Frequenza | |
|---|---|---|---|---|
| `sensor.pdc_temperatura_acs` | Temperatura del bollitore | `dhw_store_temp` | periodica | ✅ |
| `sensor.pdc_obiettivo_acs` | Obiettivo ACS attuale | `dhw_current_target_temp` | variabile | ✅ |
| `sensor.pdc_livello_acs` | Economy o Comfort | `dhw_level_status` | continua | ✅ |
| `sensor.pdc_temperatura_puffer` | Sonda alta del puffer | `buffer_temp_status` | ogni minuto circa | 🟡 |
| `sensor.pdc_richiesta_puffer` | Il puffer chiede calore | `buffer_request_status` | continua | 🟡 |
| `sensor.pdc_carica_puffer` | Carica in corso. Su un altro impianto lo stesso registro indica il livello comfort/ridotto | `buffer_temp_status` | ogni minuto circa | ❔ |
| `sensor.pdc_temperatura_zona_1` | Temperatura ambiente della zona 1 | `z1_room_temp` | periodica | ✅ |
| `sensor.pdc_setpoint_zona_1` | Temperatura desiderata della zona 1 | `z1_setpoint_temp` | periodica | ✅ |

Per le zone 2 e 3 esistono gli stessi messaggi, con `z2_` e `z3_`.

## Energia e rendimento

| Entità | Significato | Origine | |
|---|---|---|---|
| `sensor.pdc_potenza_elettrica` | Potenza assorbita, in W | `live_power` | ✅ |
| `sensor.pdc_energia_riscaldamento` | kWh elettrici totali per il riscaldamento | `energy_heating` | ✅ |
| `sensor.pdc_energia_acs` | kWh elettrici totali per l'ACS | `energy_dhw` | ✅ |
| `sensor.pdc_energia_raffrescamento` | kWh elettrici totali per il raffrescamento | `energy_cooling` | ❔ |
| `sensor.pdc_potenza_termica` | Calore ceduto all'acqua, in W | calcolato | stima |
| `sensor.pdc_cop_istantaneo` | Potenza termica diviso elettrica | calcolato | stima |
| `sensor.pdc_cop_giornaliero`, `sensor.pdc_cop_mensile` | COP sul periodo | calcolato | stima |
| `sensor.pdc_energia_termica`, `sensor.pdc_energia_elettrica` | Energia ricavata dalle potenze | calcolato | stima |

Ogni energia ha anche la versione `_giorno` e `_mese`, per esempio `sensor.pdc_energia_acs_mese`.

La potenza `live_power` è quella dichiarata dall'unità esterna: circolatore ed elettronica interna possono non essere compresi.

## Statistiche e diagnostica

| Entità | Significato | Origine | |
|---|---|---|---|
| `sensor.pdc_avviamenti_oggi` | Accensioni del compressore da mezzanotte | calcolato | ✅ |
| `sensor.pdc_ore_compressore_oggi` | Ore di funzionamento da mezzanotte | calcolato | ✅ |
| `sensor.pdc_sbrinamenti_oggi` | Sbrinamenti da mezzanotte | calcolato | ✅ |
| `sensor.pdc_ore_totali` | Ore totali di funzionamento | `heatpump_only_op_hours` | ✅ |
| `sensor.pdc_ore_acs`, `sensor.pdc_ore_sbrinamento` | Ore totali in ACS e in sbrinamento | `heatpump_dhw_buffer_op_hours`, `heatpump_defrost_op_hours` | ✅ |
| `sensor.pdc_ore_carica_puffer` | Ore totali di carica del puffer in riscaldamento | `buffer_charge_hours` | 🟡 |
| `sensor.pdc_pressione_evaporazione`, `_condensazione` | Pressioni del refrigerante, in bar | `heatpump_evap_pressure`, `heatpump_cond_pressure` | ✅ |
| `sensor.pdc_temperatura_aspirazione`, `_scarico` | Refrigerante prima e dopo il compressore | `live_compressor_temp` | ✅ |
| `sensor.pdc_temperatura_evaporatore` | Batteria esterna | `coolat_data` | ✅ |

**Avviamenti di oggi:** se si riavvia Home Assistant o si ricaricano i template mentre il compressore è acceso, il conteggio aumenta di uno. Il totale registrato dalla macchina è in `heatpump_ingnition_cycles`.

## Altre entità utili di ebusd

Non sono nel pacchetto, ma si trovano tra le entità MQTT:

| Messaggio | Contenuto |
|---|---|
| `heatpump_ingnition_cycles` | Avviamenti totali del compressore |
| `heatpump_fan1_speed`, `heatpump_fan2_speed` | Velocità dei ventilatori |
| `heatpump_compr_current` | Corrente del compressore |
| `heatpump_electric_heater` | Resistenza elettrica di supporto |
| `buffer_charge_hours` | Ore di carica del puffer, caldo e freddo |
| `heatpump_heating_op_hours`, `heatpump_cooling_op_hours` | Ore di riscaldamento e raffrescamento: sull'impianto di prova, con puffer, valgono sempre 0 |
| `last_error` | Ultimo errore registrato, con data |
| `z1_heat_water_min_temp`, `z1_heat_water_max_temp` | Limiti di mandata della zona 1 |
| `z1_heat_slope`, `z1_heat_offset` | Curva climatica della zona 1 |

L'[elenco completo](elenco-completo.md) comprende tutti i messaggi, con il registro corrispondente.
