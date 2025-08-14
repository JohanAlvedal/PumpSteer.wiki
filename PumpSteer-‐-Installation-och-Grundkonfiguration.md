**← [[[Tillbaka till huvudguiden](https://github.com/JohanAlvedal/PumpSteer/wiki)](https://github.com/JohanAlvedal/PumpSteer/wiki)](main-guide)**

Detta är den viktigaste guiden - följ stegen exakt i denna ordning!

---

## 🚀 Installation (Steg för steg)

### Steg 1: Installera Paketfilen (VIKTIGT FÖRST!)

**Innan du installerar PumpSteer måste du skapa alla nödvändiga helper-entiteter:**

1. **Skapa mappen** `/packages/` om den inte finns
2. **Skapa filen** `/packages/pumpsteer.yaml`
3. **Kopiera innehållet** från `other/packages.yaml` (se GitHub)
4. **Lägg till i configuration.yaml:**
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
5. **Starta om Home Assistant** - Nu skapas alla helper-entiteter automatiskt!

### Steg 2: Automatisera Temperaturprognos (FÖRENKLAT!)

**PumpSteer behöver timvis temperaturprognos i `input_text.hourly_forecast_temperatures`. Istället för manuell konfiguration, använd vår färdiga blueprint:**

[![Importera Blueprint](https://img.shields.io/badge/IMPORTERA%20BLUEPRINT%20TILL-MY%20🏠-41BDF5?style=for-the-badge&labelColor=54B4D3)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A//gist.githubusercontent.com/JohanAlvedal/48fb8b3e1ef5fc3a70b5c473be54e2fe/raw/blueprint.yaml)

#### Vad blueprinten gör:
- 🔄 Hämtar automatiskt 24-timmars temperaturprognoser
- 📊 Formaterar data som kommaseparerade värden för PumpSteer
- ⏰ Uppdaterar på konfigurerbara intervall (standard: var 30:e minut)
- 🌡️ Fungerar med SMHI, Met.no, OpenWeatherMap och fler

#### Snabb Setup:
1. **Importera blueprint** från knappen ovan
2. **Skapa automation** med din väderentitet
3. **Sätt mål** till `input_text.hourly_forecast_temperatures`
4. **Konfigurera uppdateringsintervall** (rekommenderat: var 30:e minut)

När den är konfigurerad får PumpSteer automatiskt färsk väderdata för optimala värmebeslut utan manuell intervention.

---

### Steg 3: Ladda ner PumpSteer via HACS

**Via HACS Custom Repository:**
1. Öppna HACS i Home Assistant
2. Klicka **⋮** (tre prickar) → **Custom repositories**
3. **Lägg till repository URL:** `https://github.com/JohanAlvedal/pumpsteer`
4. **Kategori:** Integration
5. Klicka **Add**
6. Sök efter **"PumpSteer"** i HACS
7. Klicka **Download**
8. **Starta om Home Assistant**

**Alternativ - Manuell installation:**
1. Ladda ner alla filer från GitHub
2. Kopiera `custom_components/pumpsteer/` till din `/config/custom_components/` mapp
3. Mapstrukturen ska vara: `/config/custom_components/pumpsteer/`
4. **Starta om Home Assistant**

### Steg 4: Verifiera Helper-entiteter

**Om du installerade paketfilen korrekt skapades alla dessa automatiskt:**

Kontrollera att följande entiteter nu finns:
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

**Om de saknas:**
1. Kontrollera att `packages: !include_dir_named packages` finns i configuration.yaml
2. Kontrollera att paketfilen ligger på rätt plats
3. Starta om Home Assistant igen

### Steg 5: Lägg till PumpSteer-integrationen

1. Gå till **Inställningar → Enheter & tjänster**
2. Klicka **+ Lägg till integration**
3. Sök efter **"PumpSteer"**
4. Följ konfigurationsguiden:
   - Välj din **inomhustemperatur-sensor**
   - Välj din **utomhustemperatur-sensor** 
   - Välj din **elpris-sensor**

### Steg 6: Kontrollera att temperaturprognosen fungerar

**Verifiera att blueprint-automationen körs:**
1. Gå till **Utvecklarverktyg → States**
2. Leta upp `input_text.hourly_forecast_temperatures`
3. **Värdet ska innehålla** komma-separerade temperaturer: `12.5,11.8,10.2,...`
4. **Om det är tomt:** Kontrollera att väderentiteten är rätt konfigurerad i blueprint-automationen

**Manuell test av automation:**
1. Gå till **Inställningar → Automationer & Scener**
2. Hitta din temperaturprognos-automation (skapad från blueprint)
3. Klicka **Kör** för att testa

---

## 📁 Viktiga filer från GitHub

Du behöver dessa filer från `other/` mappen:

### 📦 `other/packages.yaml`
**Kopiera hela innehållet** till `/config/packages/pumpsteer.yaml`
- Skapar alla helper-entiteter automatiskt
- Innehåller användbara template-sensorer  
- Inkluderar notifikationer och automationer

### 🎨 `other/pumpsteer_cards_for_lovelace`
**Färdiga dashboard-kort** för snygg övervakning
- Kopiera och klistra in i Lovelace
- Visar status, grafer och kontroller
- Anpassa efter dina behov

---

## ✅ Verifiering efter installation

### Kontrollera att allt fungerar:

1. **PumpSteer-sensorer finns:**
   - `sensor.pumpsteer` (huvudsensor)
   - `sensor.pumpsteer_ml_analysis` (AI-analys)

2. **Temperaturprognos uppdateras:**
   - `input_text.hourly_forecast_temperatures` har data
   - Blueprint-automation körs var 30:e minut

3. **Grundläggande funktionalitet:**
   ```yaml
   # Testa i Developer Tools → Templates
   {{ states('sensor.pumpsteer') }}  # Ska ge en temperatur
   {{ state_attr('sensor.pumpsteer', 'Mode') }}  # Ska ge ett läge
   {{ state_attr('sensor.pumpsteer', 'Status') }}  # Ska visa "OK"
   ```

4. **Inga fel i loggen:**
   - Kontrollera Home Assistant loggar
   - Inga kritiska fel från PumpSteer

---

## 🎛️ Grundinställningar

**Efter installation, ställ in dessa värden:**

### Måltemperatur
```yaml
input_number.indoor_target_temperature: 21°C  # Din önskade temperatur
```

### Aggressivitet (börja försiktigt)
```yaml
input_number.pumpsteer_aggressiveness: 2  # Börja med 2, öka gradvis
```

### Husets tröghet (uppskattat)
```yaml
input_number.house_inertia: 1.5  # Börja med 1.5 för normalt hus
```

### Sommartröskel
```yaml
input_number.pumpsteer_summer_threshold: 18°C  # När värme inte behövs
```

### Auto-tune (rekommenderat)
```yaml
input_boolean.autotune_inertia: "on"  # Låt AI optimera automatiskt
```

---

## 🚨 Vanliga installationsfel

### "Integration not found"
- **Lösning:** Starta om Home Assistant efter HACS-installation
- Kontrollera att custom_components/pumpsteer finns

### "Missing entities" i integrationen
- **Lösning:** Installera paketfilen FÖRST innan integrationen
- Starta om HA efter paketfil-installation

### Temperaturprognos är tom
- **Lösning:** Kontrollera väderentiteten i blueprint-automationen
- Testa `{{ state_attr('weather.ditt_väder', 'forecast') }}` i Developer Tools

### "Invalid configuration" fel
- **Lösning:** Kontrollera YAML-syntax i paketfilen
- Använd YAML-validator online

### Blueprint-automation fungerar inte
- **Lösning:** Kontrollera att din väderentitet stödjer `weather.get_forecasts`
- Verifiera att du valt rätt väderentitet vid blueprint-konfiguration

---

## ➡️ Nästa steg

**Installation klar? Fortsätt med:**

1. **[[[🔌 Värmepumpskoppling](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-V%C3%A4rmepumpskoppling)](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-V%C3%A4rmepumpskoppling)](heat-pump-connection)** - Koppla PumpSteer till din värmepump
2. **[[[⚙️ Konfiguration](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-Installation-och-Grundkonfiguration)](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-Installation-och-Grundkonfiguration)](configuration-guide)** - Finjustera alla inställningar  
3. **[[[📊 Dashboard](https://xxxxxx/chat/dashboard-guide)](https://XXXXXX/chat/dashboard-guide)](dashboard-guide)** - Skapa snygg övervakning

---

**← [[[Tillbaka till huvudguiden](https://github.com/JohanAlvedal/PumpSteer/wiki)](https://github.com/JohanAlvedal/PumpSteer/wiki)](main-guide) | [[[Nästa: Värmepumpskoppling →](https://claude.ai/chat/heat-pump-connection)](https://claude.ai/chat/heat-pump-connection)](heat-pump-connection)**