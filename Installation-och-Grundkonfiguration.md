
# PumpSteer: installationsguide för Home Assistant 2025.1+

 
Den här guiden sammanfattar den senaste verifierade installationen av PumpSteer för Home Assistant 2025.12. Följ stegen i ordning för att undvika saknade entiteter eller integrationsfel.
 
## 1. Installera paketfilen först (kräver omstart)
1. Skapa mappen `/config/packages/` om den saknas.
2. Skapa filen `/config/packages/pumpsteer.yaml`.
3. Kopiera hela innehållet från `other/packages.yaml` i detta repo.
4. Lägg till följande i `configuration.yaml` (gäller oförändrat i Home Assistant 2025.12):
```yaml
homeassistant:
packages: !include_dir_named packages
```
5. Starta om Home Assistant så att alla helper-entiteter skapas.
 
## 2. Temperaturprognos via blueprint (rek.)
PumpSteer behöver timvisa prognoser i `input_text.hourly_forecast_temperatures`. I Home Assistant 2025.12 fungerar blueprint-importen oförändrat:
 
[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgist.githubusercontent.com%2FJohanAlvedal%2F48fb8b3e1ef5fc3a70b5c473be54e2fe%2Fraw%2Fpumpsteer_temperature_forcast.yaml)
 
1. Importera blueprinten via knappen.
2. Skapa en automation med din väderentitet som källa.
3. Sätt mål till `input_text.hourly_forecast_temperatures`.
4. Ange uppdateringsintervall (t.ex. var 30:e minut). `weather.get_forecasts`-tjänsten är oförändrad i 2025.12 och stöds av SMHI, Met.no, OpenWeatherMap m.fl.
 
## 3. Installera integrationen
### Via HACS (Custom Repository)
1. Öppna **HACS → ⋮ → Custom repositories**.
2. Lägg till `https://github.com/JohanAlvedal/pumpsteer` med kategori **Integration**.
3. Installera **PumpSteer** och starta om Home Assistant.
 
### Manuell installation
1. Ladda ner repot och kopiera `custom_components/pumpsteer/` till `/config/custom_components/pumpsteer/`.
2. Starta om Home Assistant.
 
## 4. Lägg till PumpSteer-integrationen
1. Gå till **Inställningar → Enheter & tjänster → + Lägg till integration**.
2. Sök efter **PumpSteer** och följ guiden:
- Välj inomhus- och utomhustemperatursensor.
- Välj elpris-sensor.
 
## 5. Verifiera helper-entiteterna
Efter omstart ska följande entiteter finnas (skapade av paketet):
- `input_number.indoor_target_temperature`
- `input_number.pumpsteer_aggressiveness`
- `input_number.house_inertia`
- `input_number.pumpsteer_summer_threshold`
- `input_boolean.holiday_mode`
- `input_boolean.autotune_inertia`
- `input_datetime.holiday_start`
- `input_datetime.holiday_end`
- `input_text.hourly_forecast_temperatures`
- `input_select.pumpsteer_price_model`
 
Om något saknas:
- Kontrollera att `packages: !include_dir_named packages` ligger under `homeassistant:` i `configuration.yaml`.
- Säkerställ sökvägen `/config/packages/pumpsteer.yaml` och starta om Home Assistant igen.
 
## 6. Bekräfta temperaturprognosen
1. Öppna **Utvecklarverktyg → States** och kontrollera `input_text.hourly_forecast_temperatures`.
2. Värdet ska vara en kommaseparerad lista med 24 temperaturer (t.ex. `12.5,11.8,10.2,...`).
3. Om tomt: kontrollera blueprint-automationens väderentitet och kör automationen manuellt via **Inställningar → Automationer & Scener**.
 
## 7. Grundinställningar efter installation
- `input_number.indoor_target_temperature`: t.ex. `21`
- `input_number.pumpsteer_aggressiveness`: börja med `2`
- `input_number.house_inertia`: t.ex. `1.5`
- `input_number.pumpsteer_summer_threshold`: t.ex. `18`
- `input_boolean.autotune_inertia`: `on`
 
## 8. Vanliga fel (gäller även 2025.12)
- **"Integration not found"**: starta om efter installation i HACS.
- **"Missing entities"**: paketfilen måste installeras och Home Assistant startas om innan integrationen läggs till.
- **Temperaturprognos är tom**: väderentiteten måste stödja `weather.get_forecasts` och vara vald i automationen.
- **"Invalid configuration"**: kontrollera YAML-syntax i `pumpsteer.yaml` och i `configuration.yaml`.
- **Blueprint körs inte**: verifiera att automationen är aktiverad och att väderintegrationen stöds i 2025.12 (SMHI/Met.no/OWM fungerar).
 
## 9. Nästa steg
När ovan är klart kan du fortsätta med:
- Värmepumpskoppling: `PumpSteer ‐ Värmepumpskoppling` i projektets wiki.
- Konfiguration och finjustering: `PumpSteer ‐ Installation och Grundkonfiguration` i wikin.
- Dashboard-exempel: `other/pumpsteer_cards_for_lovelace` i repot kan importeras i Lovelace.

