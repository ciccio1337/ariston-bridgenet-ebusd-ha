# Elenco completo dei messaggi

Generato dai file CSV. Le descrizioni in inglese vengono dal progetto originale.

- **Lettura:** ebusd chiede il valore. **Broadcast** e **intercettato:** il valore passa già sul bus. **Scrittura:** parametro modificabile, disattivato in HA con il filtro predefinito.
- **HA:** ✔ se il messaggio diventa un'entità con il filtro di [`opzioni-addon.yaml`](../ebusd/opzioni-addon.yaml). Gli altri si leggono con `ebusctl read` o cambiando il filtro.

## Pompa di calore (`heatpump`)

| Messaggio | Descrizione | Campi | Registri | Tipo | HA |
|---|---|---|---|---|---|
| `boost_time` | HP boost time | valore (min) | `602b` | lettura |  |
| `cmd_c046` | Comandi EM->PDC c046/df9c | `unk_c046`, `unk_df9c` | `c046` | intercettato |  |
| `cmd_d5f0` | Comando EM->PDC d5f0 | `unk_d5f0` | `d5f0` | intercettato |  |
| `compressor_info` | Heatpump Compressor Data | `flow_meter` (L), `compressor_frequency`, `Param_684b` (X) | `6e13cb46d84b` | lettura |  |
| `compressor_info2` | Heatpump Compressor Data2 | `compressor_suction_temp` (°C), `compressor_discharge_temp` (°C) | `72177317ca466247` | lettura |  |
| `config_version_counter` | System Configuration Change Counter | valore | `d140` | lettura | ✔ |
| `cool_LWT_temp_offset` | HP Cooling LWT Correction | valore (°C) | `7f2b` | lettura | ✔ |
| `coolat_data` | Heatpump Coolant Data | `LWT_temp` (°C), `EWT_temp` (°C), `evaporator_temp` (°C), `coolant_temp` (°C) | `7610771079107117` | intercettato | ✔ |
| `heat_LWT_offset` | HP Heating LWT Correction | valore (°C) | `7d2b` | lettura |  |
| `heater_config_mode` | Configurazione resistenza PDC 13.2.1 | `value` | `1c23` | lettura | ✔ |
| `heatpump_3way_valve_dhw_heat` | HP 3Way valve | valore | `0601` | lettura |  |
| `heatpump_3way_valve_heat_cool` | HP 3Way valve | valore | `0701` | lettura |  |
| `heatpump_4way_valve_state` | Heatpump 4Way Valve State | valore | `1345` | lettura |  |
| `heatpump_anode` | HP Anode | valore | `1903` | lettura |  |
| `heatpump_base_pane_heater_state` | Heatpump Base Pane Heater State | valore | `1645` | lettura | ✔ |
| `heatpump_comp_discharge_temp` | Heatpump Compr Discharge Temp | valore (°C) | `7317` | lettura | ✔ |
| `heatpump_compr_current` | Heatpump Comp Current | valore (A) | `714f` | lettura | ✔ |
| `heatpump_compr_frequency` | Heatpump Compressor Frequency | valore (Hz) | `cb46` | lettura |  |
| `heatpump_compr_modulation` | Heatpump Compressor Modulation | valore (pct) | `c446` | lettura |  |
| `heatpump_compressor_state` | Heatpump Compr State | valore | `1145` | lettura |  |
| `heatpump_cond_pressure` | Heatpump Condenser Pressure | valore (bar) | `6d4f` | lettura | ✔ |
| `heatpump_condenser_outlet_temp` | Heatpump Condenser Outlet Temp | valore (°C) | `7117` | lettura | ✔ |
| `heatpump_electric_heater` | Heatpump Electric Heater | valore | `1c45` | lettura | ✔ |
| `heatpump_evap_pressure` | Heatpump Evapourator Pressure | valore (bar) | `6c4f` | lettura | ✔ |
| `heatpump_evaporator_temp` | Heatpump Evaporator Temp | valore (°C) | `7910` | lettura | ✔ |
| `heatpump_EWT_temp` | Heatpump Water Return Temp | valore (°C) | `7710` | lettura | ✔ |
| `heatpump_exp_valve` | Heatpump Espansion Valve | valore | `704f` | lettura |  |
| `heatpump_ext_pump` | HP Ext Pump | valore | `c700` | lettura |  |
| `heatpump_ext_temp` | External Temp | valore (°C) | `7810` | lettura | ✔ |
| `heatpump_ext_unit_info` | External Unit Info | `ext_temp` (°C), `inverter_nominal_power` (kW) | `78106947` | intercettato |  |
| `heatpump_fan1_speed` | Heatpump Fan1 Speed | valore | `6e4f` | lettura | ✔ |
| `heatpump_fan1_state` | Heatpump Fan1 State | valore | `1445` | lettura | ✔ |
| `heatpump_fan2_speed` | Heatpump Fan2 Speed | valore | `6f4f` | lettura | ✔ |
| `heatpump_fan2_state` | Heatpump Fan2 State | valore | `1545` | lettura | ✔ |
| `heatpump_flow_switch` | Flow Switch State | valore | `0c45` | lettura |  |
| `heatpump_flowmeter` | Heatpump Flow Meter | valore (L) | `6e13` | lettura | ✔ |
| `heatpump_info` | Heatpump Operating Mode | `heatpump_mode` | `d140ca46` | intercettato |  |
| `heatpump_inverter_nominal_power` | Heatpump Inverter Nominal Power | valore (kW) | `6947` | lettura | ✔ |
| `heatpump_last_error` | Heatpump Last Error - TBC | valore | `c54b` | lettura | ✔ |
| `heatpump_LWT_temp` | Heatpump Waterflow T emp | valore (°C) | `7610` | lettura | ✔ |
| `heatpump_main_pump` | HP Main Pump | valore | `c200` | lettura |  |
| `heatpump_mode` | Heatpump Operating Mode | valore | `ca46` | lettura | ✔ |
| `heatpump_other_info1` | Heatpump Other Info1 | `exp_valve`, `teo_temp` (°C) | `7910704f7417` | intercettato |  |
| `heatpump_power_consumption` | Heatpump Power Consumption | valore (W) | `63477c4f` | lettura | ✔ |
| `heatpump_preheater_state` | Heatpump PreHeater State | valore | `1245` | lettura | ✔ |
| `heatpump_safety_thermostat` | Heatpump Safety Thermostat | valore | `1a11` | lettura |  |
| `heatpump_shutoff_protection` | Heatpump Compressor Shutoff Protection | valore | `1045` | lettura |  |
| `heatpump_suction_temp` | Heatpump Suction Temp | valore (°C) | `7217` | lettura | ✔ |
| `heatpump_teo_temp` | Heatpump Condenser Outlet Water Temp | valore (°C) | `7417` | lettura | ✔ |
| `hp_request_status` | Richiesta EM->PDC (limite/modo/mandata) | `compr_limit` (%), `mode_req`, `lwt_target` (°C) | `c33e` | intercettato | ✔ |
| `hp_service_mode` | Servizio richiesto alla PDC | `service`, `delta_t` | `ce9c` | intercettato | ✔ |
| `live_compressor_temp` | Aspirazione/mandata compressore (letti da EM) | `suction_temp_live` (°C), `discharge_temp_live` (°C) | `7217731762476347` | intercettato | ✔ |
| `live_flags` | Registri 0845/1945/0af4 (letti da EM) | `unk_0845`, `unk_1945`, `unk_0af4` | `084519450af4` | intercettato |  |
| `live_power` | Potenza assorbita PDC (letta da EM) | `power_consumption_live` (W) | `7c4f` | intercettato | ✔ |
| `live_status_hp` | Stato PDC (portata/modo/compressore) | `flow_live` (l/min), `mode_live`, `compr_freq_live` (Hz), `compr_state_live` | `6e13ca46cb46d84b` | intercettato | ✔ |
| `pump_max_pwm` | HP Pump Max PWM | valore (pct) | `d32c` | lettura |  |
| `pump_min_pwm` | HP Pump Min PWM | valore (pct) | `d22c` | lettura |  |
| `pump_operation` | Pump Operation | valore | `c32a` | lettura, scrittura |  |
| `quiet_mode_status` | Modalita' silenziosa attiva | `quiet_mode` | `0b45` | intercettato | ✔ |
| `safety_thermostat_status` | Termostato di sicurezza 13.9.2 | `value` | `0316` | lettura | ✔ |
| `silent_mode` | Silent Mode | valore | `0320` | lettura, scrittura | ✔ |
| `water_pump_info` | Heatpump Water Pump Data | `main_pump_status`, `heat_dhw_valve_mode` | `c2000601` | intercettato |  |

## Energy Manager (`energymgr`)

| Messaggio | Descrizione | Campi | Registri | Tipo | HA |
|---|---|---|---|---|---|
| `antifreeze_temp` | Antifreeze Temp | valore (°C) | `6426` | broadcast, lettura | ✔ |
| `auto_function` | Auto Function | valore | `0520` | broadcast, scrittura |  |
| `aux_1_afr` | HV IN 3 | valore | `cc2a` | lettura |  |
| `aux_1_mean` | HV IN 3 | valore | `d42a` | lettura |  |
| `aux_2_afr_mean` | HV IN 3 | valore | `d32a` | lettura |  |
| `aux_2_pump` | HV IN 3 | valore | `cf2c` | lettura |  |
| `boiler_calculated_cost` | Boiler Current Calculated Cost | valore (c€) | `7147` | lettura |  |
| `boiler_disable_ext_temp_threshold` | Boiler disable ext. temp threshold | valore (°C) | `7126` | lettura, scrittura | ✔ |
| `boiler_estimated_cost` | Boiler Current Calculated Cost | valore (c€) | `7247` | lettura |  |
| `buffer_charge_hours` | Ore carica puffer | `heating` (h), `cooling` (h) | `5ad15bd1` | lettura | ✔ |
| `buffer_control_mode` | Controllo puffer 20.3.0 | `value` | `d62c` | lettura | ✔ |
| `buffer_enabled_mode` | Attivazione puffer 20.0.0 | `unk_0f20`, `unk_0f23`, `unk_1023`, `buffer_enabled` | `0f20` | broadcast | ✔ |
| `buffer_request_status` | Richiesta carica puffer | `buffer_request` | `1b45` | broadcast | ✔ |
| `buffer_setpoint_mode` | Setpoint puffer fisso o variabile 20.0.7 | `buffer_setpoint_mode` | `1f23` | broadcast | ✔ |
| `buffer_settings_temp` | Setpoint puffer 20.0.3 e seguenti | `buffer_sg_ready_temp` (°C), `buffer_comfort_temp` (°C), `buffer_heater_offset` (°C), `buffer_cooling_temp` (°C) | `682e` | broadcast | ✔ |
| `buffer_temp_status` | Temperatura puffer | `buffer_charging`, `buffer_temp` (°C) | `d99c` | broadcast | ✔ |
| `cleanse_buffer_mode` | Antilegionella e carica puffer | `cleanse_frequency` (min), `cleanse_start_timer`, `buffer_charge_mode`, `buffer_hysteresis` (°C) | `712b` | broadcast | ✔ |
| `cleanse_max_runtime` | Durata massima antilegionella | `cleanse_max_duration` (h) | `ca2a` | broadcast | ✔ |
| `cleanse_temp` | Temperatura antilegionella | `cleanse_temp` (°C) | `7d26` | broadcast | ✔ |
| `config_version_counter` | System Configuration Change Counter | valore | `d140` | lettura | ✔ |
| `cool_anticycle_time` | HP Cooling Anticycle Delay | valore (min) | `d927` | lettura |  |
| `cool_slope` | Cooling Slope | `z1_cool_slope`, `z2_cool_slope`, `z3_cool_slope` | `7577` | broadcast |  |
| `cooling_available` | Cooling Function Available | valore | `1023` | lettura |  |
| `cooling_status` | Cooling Status | valore | `0f23` | broadcast, scrittura | ✔ |
| `cooling_temp_range` | Cooling Temp Range | `z1_cool_range` | `0085010086010087010681` | broadcast | ✔ |
| `cooling_temps` | Cooling Temps Range | `z1_cool_temp` (°C), `z2_cool_temp` (°C), `z3_cool_temp` (°C), `cooling_setpoint_temp` (°C) | `6a75` | broadcast | ✔ |
| `day_temp_settings` |  | `Param_6176_UIN` (°C), `Param_6177_UIN` (°C), `z1_day_temp` (°C), `z2_day_temp` (°C) | `6176` | broadcast | ✔ |
| `dhw_comfort_mode` | DHW Comfort Mode | valore | `c028` | broadcast, lettura, scrittura | ✔ |
| `dhw_comfort_temp` | DHW Comfort Temp | valore (°C) | `6126` | broadcast, lettura, scrittura | ✔ |
| `dhw_current_target_temp` | DHW Current Target Temp | valore (°C) | `6147` | broadcast | ✔ |
| `dhw_economy_temp` | DHW Economy Temp | valore (°C) | `6226` | broadcast, lettura, scrittura | ✔ |
| `dhw_info_3` | DHW Temp Info | `dhw_comfort_temp` (°C), `dhw_reduced_temp` (°C) | `6126` | broadcast |  |
| `dhw_level_status` | Livello ACS attivo | `unk_d346`, `dhw_level` | `d346` | broadcast | ✔ |
| `dhw_max_charge_runtime` | Durata massima carica ACS con PDC 1.9.5 | `value` (min) | `d327` | lettura | ✔ |
| `dhw_pv_delta_t_setp` | PV Delta T DHW setpoint temp | valore (°C) | `762d` | lettura |  |
| `dhw_status` | DHW Status | valore | `0220` | broadcast, scrittura | ✔ |
| `dhw_store_temp` | DHW Storage Water Temp | valore (°C) | `7017` | lettura | ✔ |
| `dhw_thermal_cleansing_mode` | DHW Thermal Cleansing Function | valore | `0b20` | broadcast, lettura, scrittura | ✔ |
| `electric_cost` | Hybrid system electric cost €c-kwh | valore (c€) | `652b` | lettura, scrittura |  |
| `em_delta_t` | EM Delta T for Modulation | valore (°C) | `7b2b` | broadcast, lettura, scrittura |  |
| `energy_cooling` | Energia elettrica raffrescamento (da confermare) | `total` (kWh) | `56d957d9` | lettura | ✔ |
| `energy_dhw` | Energia elettrica ACS | `total` (kWh) | `54d955d9` | lettura | ✔ |
| `energy_heating` | Energia elettrica riscaldamento | `total` (kWh) | `52d953d9` | lettura | ✔ |
| `energymgr_aux1_input` | AUX 1 Input State | valore | `1e11` | lettura | ✔ |
| `energymgr_aux1_out` | HP Aux1 Output | valore | `1803` | lettura | ✔ |
| `energymgr_aux2_out` | HP Aux2 Output | valore | `1a03` | lettura | ✔ |
| `energymgr_hv_inv_1_status` | HV IN 1 | valore | `1d11` | lettura | ✔ |
| `energymgr_hv_inv_2_status` | HV IN 2 | valore | `1c11` | lettura | ✔ |
| `energymgr_hv_inv_3_status` | HV IN 3 | valore | `1f11` | lettura | ✔ |
| `error` | HP Casted Error | valore |  | broadcast |  |
| `ext_boiler_dhw_efficiency` | Hybrid external boiler DHW eff | valore | `762e` | lettura |  |
| `ext_boiler_heat_efficiency` | Hybrid external boiler heating eff | valore | `782d` | lettura |  |
| `ext_temp` | External Temp | valore (°C) | `7647` | broadcast | ✔ |
| `floor_drying_mode` | Asciugatura massetto 1.12.5 | `value` | `de28` | lettura | ✔ |
| `flow_setpoint_temp` | Ritorno e setpoint mandata | `return_temp` (°C), `flow_setpoint` (°C) | `769e` | broadcast | ✔ |
| `gas_cost` | Hybrid system gas cost €c-kwh | valore (c€) | `642b` | lettura, scrittura |  |
| `gas_electric_energy_ratio` | Hybrid gas vs electric energy ratio | valore | `682b` | lettura | ✔ |
| `gas_electric_max_cost_ratio` | Hybrid maximum gas to electric cost ratio | valore | `cb28` | lettura |  |
| `gas_electric_min_cost_ratio` | Hybrid minimum gas to electric cost ratio | valore | `cc28` | lettura |  |
| `heat_mode` | HV IN 1 | valore | `1c22` | lettura | ✔ |
| `heat_request` | Heating Request | `z1_heat_request`, `z2_heat_request`, `z3_heat_request` | `0191` | broadcast |  |
| `heat_request_mode` | Heating Request Mode | `z1_heat_request_mode`, `z2_heat_request_mode`, `z3_heat_request_mode` | `cb7f00ce79` | broadcast | ✔ |
| `heat_slope` | Heating Slope | `z1_heat_slope`, `z2_heat_slope`, `z3_heat_slope` | `6a71` | broadcast |  |
| `heat_temp_range` | Heating Temp Range | `z1_heat_range`, `z2_heat_range`, `z3_heat_range` | `0081` | broadcast | ✔ |
| `heat_therm_type_selection` | Heating Thermolregulation Type | `z1_therm_type`, `z2_therm_type`, `z3_therm_type` | `c079` | broadcast |  |
| `heater_1_hours` | Ore resistenza 1 1.14.3 | `value` (h) | `51d1` | lettura | ✔ |
| `heater_1_status` | Resistenza riscaldamento 1 1.18.5 | `value` | `1403` | lettura | ✔ |
| `heater_ch_stages_mode` | Stadi resistenza riscaldamento 1.3.1 | `value` | `dd28` | lettura | ✔ |
| `heating_mode` | Heating Mode | valore | `c728` | lettura | ✔ |
| `heating_status` | Heating Status | valore | `0120` | broadcast, scrittura | ✔ |
| `heatpump_and_boiler_operating_hours` | Heatpump and Boiler Combined Operating Hours | valore (h) | `4ed1` | lettura | ✔ |
| `heatpump_calculated_cost` | Heatpump Current Calculated Cost | valore (c€) | `6c47` | lettura |  |
| `heatpump_cooling_op_hours` | Heatpump Cooling Operating Hours | valore (h) | `54d1` | lettura | ✔ |
| `heatpump_defrost_op_hours` | Heatpump Defrosting Operating Hours | valore (h) | `47d1` | lettura | ✔ |
| `heatpump_dhw_buffer_op_hours` | Heatpump DHW Buffer Operating Hours | valore (h) | `56d1` | lettura | ✔ |
| `heatpump_estimated_cost` | Heatpump Current Calculated Cost | valore (c€) | `6d47` | lettura |  |
| `heatpump_heating_op_hours` | Heatpump Heating Operating Hours | valore (h) | `55d1` | lettura | ✔ |
| `heatpump_ingnition_cycles` | Heatpump Ignition Cycles | valore (n) | `40d8` | lettura | ✔ |
| `heatpump_only_op_hours` | Heatpump Only Operating Hours | valore (h) | `40d1` | lettura | ✔ |
| `hp_disable_ext_temp_threshold` | HP disable ext. temp threshold | valore (°C) | `7226` | lettura, scrittura | ✔ |
| `hv_inv_1_mean` | HV IN 1 | valore | `c92a` | lettura |  |
| `hv_inv_2_mean` | HV IN 2 | valore | `cb2a` | lettura |  |
| `hv_inv_3_mean` | HV IN 3 | valore | `0323` | lettura |  |
| `hybrid_logic` | Hybrid Logic | valore | `ce28` | lettura, scrittura |  |
| `hybrid_LWT_setpoint` | Hybrid LWT Setpoint | valore (°C) | `6047` | broadcast, lettura |  |
| `hybrid_mode` | Hybrid Mode | valore | `c628` | lettura, scrittura | ✔ |
| `hybrid_status` | Hybrid Status | valore | `c94b` | lettura | ✔ |
| `hydraulic_scheme` | Hydraulic Scheme | valore | `dc28` | lettura |  |
| `last_error` | Last Error | valore, `zone`, `year`, `month`, `day`, `time` | `0400` | lettura | ✔ |
| `live_6397` | Setpoint 6397/6497/6597 | `temp_6397` (°C), `temp_6497` (°C), `temp_6597` (°C) | `6397` | broadcast |  |
| `live_6447` | Registri 6447/cf9c/d79c | `temp_6447` (°C), `unk_cf9c`, `unk_d79c` | `6447` | broadcast |  |
| `live_6697` | Setpoint 6697/6797 | `temp_6697` (°C), `temp_6797` (°C) | `6697` | broadcast |  |
| `live_6f96` | Setpoint 6f96/6197/6297 | `temp_6f96` (°C), `temp_6197` (°C), `temp_6297` (°C) | `6f96` | broadcast |  |
| `live_d1f2` | Registri d1f2/d2f2/d3f2 | `unk_d1f2`, `unk_d2f2`, `unk_d3f2` | `d1f2` | broadcast |  |
| `live_status` | Stato live (pompa principale / stato sistema) | `main_pump_live`, `em_phase`, `hybrid_status_live` | `c200` | broadcast | ✔ |
| `new_request_runtime` | Attesa nuova richiesta 1.6.1 | `value` (s) | `d627` | lettura | ✔ |
| `night_temp_settings` |  | `Param_6277_UIN` (°C), `z1_night_temp` (°C), `z2_night_temp` (°C), `z3_night_temp` (°C) | `6277` | broadcast | ✔ |
| `protech_anode` | ProTech Anode | valore | `0d23` | lettura |  |
| `pump_antiblock` | Pump Antiblocking | valore | `1823` | lettura |  |
| `pump_overrun_runtime` | Post-circolazione 1.6.2 | `value` (min) | `d727` | lettura | ✔ |
| `pump_prerun_runtime` | Prefunzionamento circolatore 1.6.0 | `value` (s) | `d527` | lettura | ✔ |
| `pv_electric_cost` | Hybrid system PV electric cost €c-kwh | valore (c€) | `662b` | lettura, scrittura |  |
| `quiet_end_timer` | Fine modalita silenziosa 1.12.4 | `value` | `6a2b` | lettura | ✔ |
| `quiet_start_timer` | Inizio modalita silenziosa 1.12.3 | `value` | `692b` | lettura | ✔ |
| `room_thermostat_1_status` | Termostato ambiente 1 1.17.0 | `value` | `011f` | lettura | ✔ |
| `room_thermostat_2_status` | Termostato ambiente 2 1.17.1 | `value` | `021f` | lettura | ✔ |
| `setpoint_temp` | Current Setpoint Temp | `z1_setpoint_temp` (°C), `z2_setpoint_temp` (°C), `z3_setpoint_temp` (°C) | `6996` | broadcast | ✔ |
| `z1_active_mode` | Modo zona 1 in uso | `z1_mode`, `z2_mode`, `z3_mode` | `c194` | broadcast | ✔ |
| `z1_cool_offset` | Z1 Cool Thermoreg Offset | valore | `7571` | broadcast, lettura |  |
| `z1_cool_setpoint_temp_set` | Z1 Cooling Forced Setpoint Temp | valore (°C) | `7071` | broadcast, lettura, scrittura | ✔ |
| `z1_cool_slope` | Z1 Cool Thermoreg Slope | valore | `7671` | lettura |  |
| `z1_cool_temp_range` | Z1 cooling Temp Range | valore | `0681` | lettura, scrittura | ✔ |
| `z1_cool_therm_type_selection` | Z1 Cooling Thermoreg Type Selection | valore | `cb79` | lettura, scrittura |  |
| `z1_cool_water_max_temp` | Z1 Cooling Max Water Temp | valore (°C) | `7171` | lettura | ✔ |
| `z1_cool_water_min_temp` | Z1 Cooling Min Water Temp | valore (°C) | `7371` | lettura | ✔ |
| `z1_day_temp` | Z1 Day Temp | valore (°C) | `6271` | broadcast, lettura, scrittura | ✔ |
| `z1_heat_offset` | Z1 Heat Thermoreg Offset | valore | `6471` | broadcast, lettura, scrittura | ✔ |
| `z1_heat_request` | Z1 Heating Request | valore | `0191` | lettura |  |
| `z1_heat_request_mode` | Z1 Heating Request Mode | valore | `ce79` | lettura, scrittura | ✔ |
| `z1_heat_room_temp_infl` | Z1 Heating Room Temp Influence | valore | `c279` | lettura, scrittura | ✔ |
| `z1_heat_setpoint_temp_set` | Z1 Heat Set Temp | valore (°C) | `6571` | broadcast, lettura, scrittura | ✔ |
| `z1_heat_slope` | Z1 Heat Thermoreg Slope | valore | `6a71` | lettura, scrittura | ✔ |
| `z1_heat_temp_range` | Z1 Heating Temp Range | valore | `0081` | lettura, scrittura | ✔ |
| `z1_heat_therm_type_selection` | Z1 Heating Thermoreg Type Selection | valore | `c079` | lettura, scrittura |  |
| `z1_heat_water_max_temp` | Z1 Heating Max Water Temp | valore (°C) | `6071` | lettura, scrittura | ✔ |
| `z1_heat_water_min_temp` | Z1 Heating Min Water Temp | valore (°C) | `6171` | lettura, scrittura | ✔ |
| `z1_night_temp` | Z1 Night Temp | valore (°C) | `6371` | broadcast, lettura, scrittura | ✔ |
| `z1_room_temp` | Z1 Room Temp | valore (°C) | `7118` | broadcast, lettura | ✔ |
| `z1_setpoint_temp` | Z1 Current Setpoint | valore (°C) | `6996` | broadcast, lettura | ✔ |
| `z1_summer_winter_auto_switch` | Z1 Summer Winter Auto Switch | valore | `0781` | lettura |  |
| `z1_summer_winter_switch_delay_time` | Z1 Summer Winter Switch Delay Time | valore (min) | `7a71` | lettura |  |
| `z1_summer_winter_temp_thresh` | Z1 Summer Winter Threshold Temp | valore (°C) | `7971` | lettura | ✔ |
| `z2_cool_offset` | Z2 Cool Thermoreg Offset | valore | `7572` | lettura |  |
| `z2_cool_setpoint_temp_set` | Z2 Cooling Forced Setpoint Temp | valore (°C ) | `7072` | broadcast, lettura, scrittura | ✔ |
| `z2_cool_slope` | Z2 Cool Thermoreg Slope | valore | `7672` | lettura |  |
| `z2_cool_temp_range` | Z2 cooling Temp Range | valore | `0682` | lettura, scrittura | ✔ |
| `z2_cool_therm_type_selection` | Z2 Cooling Thermoreg Type Selection | valore | `cb7a` | lettura, scrittura |  |
| `z2_cool_water_max_temp` | Z2 Cooling Max Water Temp | valore (°C) | `7172` | lettura | ✔ |
| `z2_cool_water_min_temp` | Z2 Cooling Min Water Temp | valore (°C) | `7372` | lettura | ✔ |
| `z2_day_temp` | Z2 Day Temp | valore (°C) | `6272` | broadcast, lettura, scrittura | ✔ |
| `z2_heat_offset` | Z2 Heat Thermoreg Offset | valore | `6472` | broadcast, lettura, scrittura |  |
| `z2_heat_request` | Z2 Heating Request | valore | `0291` | lettura |  |
| `z2_heat_request_mode` | Z2 Heating Request Mode | valore | `ce7a` | lettura, scrittura | ✔ |
| `z2_heat_room_temp_infl` | Z2 Heating Room Temp Influence | valore | `c27a` | lettura, scrittura | ✔ |
| `z2_heat_setpoint_temp_set` | Z2 Heat Set Temp | valore (°C) | `6572` | lettura, scrittura | ✔ |
| `z2_heat_slope` | Z2 Heat Thermoreg Slope | valore | `6a72` | lettura, scrittura |  |
| `z2_heat_temp_range` | Z2 Heating Temp Range | valore | `0082` | lettura, scrittura | ✔ |
| `z2_heat_therm_type_selection` | Z2 Heating Thermoreg Type Selection | valore | `c07a` | lettura, scrittura |  |
| `z2_heat_water_max_temp` | Z2 Heating Max Water Temp | valore (°C) | `6072` | lettura, scrittura | ✔ |
| `z2_heat_water_min_temp` | Z2 Heating Min Water Temp | valore (°C) | `6172` | lettura, scrittura | ✔ |
| `z2_night_temp` | Z2 Night Temp | valore (°C) | `6372` | broadcast, lettura, scrittura | ✔ |
| `z2_room_temp` | Z2 Room Temp | valore (°C) | `7218` | broadcast, lettura | ✔ |
| `z2_setpoint_temp` | Z2 Current Setpoint | valore (°C) | `6a96` | broadcast, lettura | ✔ |
| `z2_summer_winter_auto_switch` | Z2 Summer Winter Auto Switch | valore | `0782` | lettura |  |
| `z2_summer_winter_switch_delay_time` | Z2 Summer Winter Switch Delay Time | valore (min) | `7a72` | lettura |  |
| `z2_summer_winter_temp_thresh` | Z2 Summer Winter Threshold Temp | valore (°C) | `7972` | lettura | ✔ |
| `z3_cool_offset` | Z3 Cool Thermoreg Offset | valore | `7573` | lettura |  |
| `z3_cool_setpoint_temp_set` | Z3 Cooling Forced Setpoint Temp | valore (°C) | `7073` | broadcast, lettura, scrittura | ✔ |
| `z3_cool_slope` | Z3 Cool Thermoreg Slope | valore | `7673` | lettura |  |
| `z3_cool_temp_range` | Z3 cooling Temp Range | valore | `0683` | lettura, scrittura | ✔ |
| `z3_cool_therm_type_selection` | Z3 Cooling Thermoreg Type Selection | valore | `cb7b` | lettura, scrittura |  |
| `z3_cool_water_max_temp` | Z3 Cooling Max Water Temp | valore (°C) | `7173` | lettura | ✔ |
| `z3_cool_water_min_temp` | Z3 Cooling Min Water Temp | valore (°C) | `7373` | lettura | ✔ |
| `z3_day_temp` | Z3 Day Temp | valore (°C) | `6273` | broadcast, lettura, scrittura | ✔ |
| `z3_heat_offset` | Z3 Heat Thermoreg Offset | valore | `6473` | lettura, scrittura |  |
| `z3_heat_offset_bcast` | Z3 Heating Offset | valore (°C) | `6473` | broadcast |  |
| `z3_heat_request` | Z3 Heating Request | valore | `0391` | lettura |  |
| `z3_heat_request_mode` | Z3 Heating Request Mode | valore | `ce7b` | lettura, scrittura | ✔ |
| `z3_heat_room_temp_infl` | Z3 Heating Room Temp Influence | valore | `c27b` | lettura, scrittura | ✔ |
| `z3_heat_setpoint_temp_set` | Z3 Heat Set Temp | valore (°C) | `6573` | lettura, scrittura | ✔ |
| `z3_heat_slope` | Z3 Heat Thermoreg Slope | valore | `6a73` | lettura, scrittura |  |
| `z3_heat_temp_range` | Z3 Heating Temp Range | valore | `0083` | lettura, scrittura | ✔ |
| `z3_heat_therm_type_selection` | Z3 Heating Thermoreg Type Selection | valore | `c07b` | lettura, scrittura |  |
| `z3_heat_water_max_temp` | Z3 Heating Max Water Temp | valore (°C) | `6073` | lettura, scrittura | ✔ |
| `z3_heat_water_min_temp` | Z3 Heating Min Water Temp | valore (°C) | `6173` | lettura, scrittura | ✔ |
| `z3_night_temp` | Z3 Night Temp | valore (°C) | `6373` | broadcast, lettura, scrittura | ✔ |
| `z3_room_temp` | Z3 Room Temp | valore (°C) | `7318` | broadcast, lettura | ✔ |
| `z3_setpoint_temp` | Z3 Current Setpoint | valore (°C) | `6b96` | broadcast, lettura | ✔ |
| `z3_summer_winter_auto_switch` | Z3 Summer Winter Auto Switch | valore | `0783` | lettura |  |
| `z3_summer_winter_switch_delay_time` | Z3 Summer Winter Switch Delay Time | valore (min) | `7a73` | lettura |  |
| `z3_summer_winter_temp_thresh` | Z3 Summer Winter Threshold Temp | valore (°C) | `7973` | lettura | ✔ |

## Sensys (`sensys`)

| Messaggio | Descrizione | Campi | Registri | Tipo | HA |
|---|---|---|---|---|---|
| `Address_23_sw_version` | Boiler-SW-Ver | `value` | `000000` | lettura |  |
| `energymgr_sw_version` | Boiler-SW-Ver | `value` | `000000` | lettura | ✔ |
| `heatpump_sw_version` | Boiler-SW-Ver | `value` | `000000` | lettura |  |
| `live_cff9` | Registri cff9/ddf2 | `unk_cff9`, `unk_ddf2` | `cff9` | broadcast |  |
| `live_d3f9` | Registro d3f9 | `unk_d3f9` | `d3f9` | broadcast |  |
| `remote_command_sw_version` | RC-SW-Ver | `value` | `000000` | lettura |  |

## Gateway (`gateway`)

| Messaggio | Descrizione | Campi | Registri | Tipo | HA |
|---|---|---|---|---|---|
| `gateway_activation_state` | Gateway Activation | valore | `c4f0` | lettura |  |
| `gateway_ntp` | Gateway NTP enabled | valore | `1421` | lettura, scrittura |  |
| `gateway_sw_update` | Gateway SW Update | valore | `c89c` | lettura |  |
| `gateway_wifi` | Gateway Wifi | valore | `0921` | lettura, scrittura |  |
| `gateway_wifi_signal` | Gateway Wifi Signal Level | valore | `c3f0` | lettura |  |
| `gateway_wifi_state` | Gateway Wifi | valore | `cc4b` | lettura |  |
| `internet_wheather` | Internet Wheather | valore | `0488` | lettura, scrittura |  |
| `internet_wheather_temp_offset` | Internet Wheather Temp Offset | valore (°C) | `7426` | broadcast, scrittura | ✔ |

## Bus (`broadcast`)

| Messaggio | Descrizione | Campi | Registri | Tipo | HA |
|---|---|---|---|---|---|
| `boiler_serial_number` | BoilerSerial | `value` |  | broadcast |  |
| `bus_control` | Bus Control |  |  | broadcast |  |
| `cast_date` | Cast Date | `time`, `date` |  | broadcast |  |
| `ebus_reset` | Reset ebus | `ebus_reset` | `ffffffffffffffffffffffff23fe00` | broadcast, scrittura |  |
| `gw_serial_number` | GWSerial | `value` |  | broadcast |  |
| `hp_serial_number` | HPSerial | `value` |  | broadcast |  |
| `sensys_serial_number` | SystemSerial | `value` |  | broadcast |  |
