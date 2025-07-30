# Advanced Troubleshooting

## 🔍 Diagnostik-verktyg

### **Aktivera utökad loggning**
Lägg till i `configuration.yaml` för detaljerad felsökning:

```yaml
logger:
  default: info
  logs:
    custom_components.pumpsteer: debug
    custom_components.pumpsteer.sensor: debug
    custom_components.pumpsteer.pre_boost: debug
    custom_components.pumpsteer.electricity_price: debug
    homeassistant.components.template: info  # För template-sensorer
```

### **Debug-automation**
Skapa denna automation för kontinuerlig övervakning:

```yaml
automation:
  - alias: "PumpSteer Debug Logger"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
      - platform: time_pattern
        minutes: "/15"  # Var 15:e minut
    action:
      - service: logbook.log
        data:
          name: "PumpSteer Debug"
          message: >
            Status: {{ state_attr('sensor.pumpsteer', 'Status') }} |
            Mode: {{ state_attr('sensor.pumpsteer', 'Mode') }} |
            Fake Temp: {{ states('sensor.pumpsteer') }}°C |
            Real Temp: {{ state_attr('sensor.pumpsteer', 'Outdoor Temperature') }}°C |
            Price: {{ state_attr('sensor.pumpsteer', 'Current Price') }} |
            Category: {{ state_attr('sensor.pumpsteer', 'Price Category') }}
```

---

## 🚨 Vanliga Problem och Lösningar

### **Problem 1: Sensorn visar "unavailable"**

#### **Diagnos:**
```yaml
# Kontrollera i Developer Tools > States:
sensor.pumpsteer: unavailable
```

#### **Möjliga orsaker och lösningar:**

**A) Entity saknas eller felkonfigurerad:**
```yaml
# Kontrollera att alla obligatoriska entities finns:
sensor.indoor_temperature          # ✅ Ska finnas
sensor.outdoor_temperature         # ✅ Ska finnas  
sensor.nordpool_kwh_se3_sek_3_10_025  # ✅ Ska finnas
input_number.indoor_target_temperature  # ✅ Ska finnas
input_number.pumpsteer_summer_threshold  # ✅ Ska finnas
```

**Lösning:** Gå till **Inställningar** → **Enheter & tjänster** → **PumpSteer** → **Konfigurera** och uppdatera entity-referenser.

**B) Template-fel i package:**
```yaml
# Kolla loggar för:
ERROR (MainThread) [homeassistant.components.template] Template error
```

**Lösning:** Kontrollera template-syntax i package-filen, särskilt citattecken och pipar.

**C) PumpSteer integration ej laddad:**
```yaml
# Kolla loggar för:
ERROR (MainThread) [custom_components.pumpsteer] Error during update
```

**Lösning:** Starta om Home Assistant helt, kontrollera att integration är korrekt installerad.

---

### **Problem 2: Pre-boost aktiveras aldrig**

#### **Diagnos:**
```yaml
# Kontrollera dessa värden:
input_text.hourly_forecast_temperatures: "5.2,4.8,3.1,..."  # Ska ha temperaturdata
input_number.pumpsteer_aggressiveness: 2.0                  # Inte för hög
input_number.house_inertia: 2.5                            # Rimligt värde
```

#### **Möjliga orsaker:**

**A) Temperaturprognos saknas eller felaktig:**
```yaml
# Kontrollera automation "PumpSteer - Update Temperature Forecast"
# Kolla att den körs och uppdaterar input_text.hourly_forecast_temperatures
```

**Felsökning:**
1. Kör automationen manuellt
2. Kontrollera att `weather.home` eller `weather.forecast` finns
3. Testa template i Developer Tools:
```yaml
{% if state_attr('weather.home', 'forecast') %}
  {% set forecast = state_attr('weather.home', 'forecast') %}
  {{ forecast[:6] }}
{% endif %}
```

**B) Timing-fönstret för smalt:**
```yaml
# Om house_inertia = 1.0, pre-boost aktiveras bara 0.5-1.2h innan peak
# För tröga hus, öka inertia till 2.5-4.0
```

**C) Inga peaks detekteras:**
Aktivera debug-loggning och leta efter:
```
Pre-boost check: No cold+expensive hours found within forecast
```

**Lösning:** Kontrollera att både temperaturer och priser varierar tillräckligt.

---

### **Problem 3: Template-sensorer fungerar inte**

#### **Diagnos:**
```yaml
# Dessa sensorer ska finnas efter package-installation:
sensor.pumpsteer_status_summary: unknown
sensor.virtualoputdoortemp_tempdiff: unavailable
```

#### **Lösningar:**

**A) Package inte aktiverat:**
```yaml
# Kontrollera configuration.yaml:
homeassistant:
  packages: !include_dir_named packages
```

**B) Template-fel:**
```yaml
# Kolla loggar för:
WARNING (MainThread) [homeassistant.components.template] Template variable error
```

**Vanliga template-fel:**
```yaml
# ❌ Fel:
{{ state_attr('sensor.pumpsteer', 'Mode') | title }}

# ✅ Rätt:
{{ state_attr('sensor.pumpsteer', 'Mode') | default('unknown') | title }}
```

**C) PumpSteer sensor otillgänglig:**
Template-sensorer är beroende av `sensor.pumpsteer`. Om huvudsensorn är unavailable blir template-sensorerna också det.

---

### **Problem 4: Felaktiga temperaturvärden**

#### **Diagnos:**
```yaml
sensor.pumpsteer: 999  # Extremt värde
# eller
sensor.pumpsteer: -999
```

#### **Möjliga orsaker:**

**A) Sensor returnerar fel format:**
```yaml
# ❌ Problematiska format:
sensor.indoor_temperature: "20.5°C"  # Innehåller text
sensor.indoor_temperature: "unknown"  # Inte numeriskt
```

**Lösning:** Skapa rensad template-sensor:
```yaml
template:
  - sensor:
      - name: "Indoor Temperature Clean"
        state: >
          {% set temp = states('sensor.indoor_temperature') %}
          {% if temp not in ['unknown', 'unavailable'] %}
            {{ temp | regex_replace('[^0-9.-]', '') | float }}
          {% else %}
            {{ states('sensor.some_backup_temp') }}
          {% endif %}
        unit_of_measurement: "°C"
```

**B) Extrema aggressiveness-värden:**
```yaml
# Kontrollera rimliga värden:
input_number.pumpsteer_aggressiveness: 0-5  # Max 5
input_number.house_inertia: 0.5-5.0         # Max 5
```

---

### **Problem 5: Prisdata fungerar inte**

#### **Diagnos:**
```yaml
# Kontrollera Nordpool-integration:
sensor.nordpool_kwh_se3_sek_3_10_025:
  attributes:
    today: [0.5, 0.6, 0.7, ...]  # Ska finnas
    raw_today: [...]              # Alternativ
```

#### **Lösningar:**

**A) Nordpool-integration ej konfigurerad:**
1. Installera Nordpool via HACS
2. Konfigurera för din elområde (SE1-SE4)
3. Vänta på första datauppdatering

**B) Fel entity-namn:**
```yaml
# Vanliga nordpool entity-namn:
sensor.nordpool_kwh_se3_sek_3_10_025  # Standard
sensor.nordpool_se3                   # Alternativ
sensor.electricity_price              # Custom
```

**C) Prisdata-format fel:**
```yaml
# Testa i Developer Tools > Template:
{{ state_attr('sensor.nordpool_kwh_se3_sek_3_10_025', 'today') }}
# Ska returnera lista med 24 priser
```

---

## 🛠️ Avancerade Diagnostik-metoder

### **1. Entity State Inspector**
```yaml
# Skapa denna automation för djupanalys:
automation:
  - alias: "PumpSteer Entity Inspector"
    trigger:
      - platform: event
        event_type: call_service
        event_data:
          domain: script
          service: pumpsteer_inspect
    action:
      - service: persistent_notification.create
        data:
          title: "PumpSteer Entity Inspector"
          message: >
            **Huvudsensor:**
            State: {{ states('sensor.pumpsteer') }}
            Status: {{ state_attr('sensor.pumpsteer', 'Status') }}
            Mode: {{ state_attr('sensor.pumpsteer', 'Mode') }}
            
            **Inputs:**
            Target: {{ states('input_number.indoor_target_temperature') }}
            Aggressiveness: {{ states('input_number.pumpsteer_aggressiveness') }}
            Inertia: {{ states('input_number.house_inertia') }}
            
            **Template Sensors:**
            Status Summary: {{ states('sensor.pumpsteer_status_summary') }}
            Temp Diff: {{ states('sensor.virtualoputdoortemp_tempdiff') }}
            Efficiency: {{ states('sensor.pumpsteer_efficiency_score') }}
```

### **2. Prognos-validator**
```yaml
script:
  validate_temperature_forecast:
    sequence:
      - service: script.turn_on
        target:
          entity_id: script.log_forecast_data
      - delay: "00:00:02"
      - service: persistent_notification.create
        data:
          title: "Temperaturprognos Validering"
          message: >
            **Rådata:**
            {{ states('input_text.hourly_forecast_temperatures') }}
            
            **Parsing test:**
            {% set temps = states('input_text.hourly_forecast_temperatures').split(',') %}
            Count: {{ temps | length }}
            First 6: {{ temps[:6] }}
            
            **Väder-entity:**
            Available: {{ states('weather.home') != 'unavailable' }}
            Forecast: {{ state_attr('weather.home', 'forecast') != none }}

  log_forecast_data:
    sequence:
      - service: logbook.log
        data:
          name: "Temperature Forecast Debug"
          message: >
            Raw: {{ states('input_text.hourly_forecast_temperatures') }}
            Length: {{ states('input_text.hourly_forecast_temperatures').split(',') | length }}
```

### **3. Pris-algoritm tester**
```yaml
# Testa prisklassificering:
script:
  test_price_classification:
    sequence:
      - service: persistent_notification.create
        data:
          title: "Pris-klassificering Test"
          message: >
            **Aktuell modell:** {{ states('input_select.pumpsteer_price_model') }}
            
            **Råpriser:** {{ state_attr('sensor.nordpool_kwh_se3_sek_3_10_025', 'today')[:6] }}
            
            **Klassificering:** {{ state_attr('sensor.pumpsteer', 'Price Categories All Hours')[:6] }}
            
            **Aktuell kategori:** {{ state_attr('sensor.pumpsteer', 'Price Category') }}
```

---

## 📊 Prestanda-övervakning

### **1. Kontinuerlig övervakning**
```yaml
# Lägg till i package-filen:
sensor:
  - platform: template
    sensors:
      pumpsteer_health_score:
        value_template: >
          {% set status = state_attr('sensor.pumpsteer', 'Status') %}
          {% set last_update = state_attr('sensor.pumpsteer', 'Last Updated') %}
          {% set efficiency = states('sensor.pumpsteer_efficiency_score') | int(0) %}
          
          {% if status == 'OK' and efficiency > 50 %}
            100
          {% elif status == 'OK' %}
            75
          {% elif status != 'OK' %}
            25
          {% else %}
            0
          {% endif %}
        unit_of_measurement: "%"
        icon: mdi:heart-pulse

automation:
  - alias: "PumpSteer Health Monitor"
    trigger:
      - platform: numeric_state
        entity_id: sensor.pumpsteer_health_score
        below: 50
    action:
      - service: persistent_notification.create
        data:
          title: "⚠️ PumpSteer Hälsoproblem"
          message: >
            Hälsopoäng: {{ states('sensor.pumpsteer_health_score') }}%
            Status: {{ state_attr('sensor.pumpsteer', 'Status') }}
            Senaste uppdatering: {{ state_attr('sensor.pumpsteer', 'Last Updated') }}
```

### **2. Logrotation och arkivering**
```yaml
# Lägg till för att undvika överfulla loggar:
logger:
  default: info
  logs:
    custom_components.pumpsteer: info  # Ändra från debug efter felsökning
```

---

## 🔄 Recovery-procedurer

### **1. Soft Reset**
```yaml
script:
  pumpsteer_soft_reset:
    sequence:
      - service: homeassistant.reload_config_entry
        target:
          entity_id: sensor.pumpsteer
      - delay: "00:00:05"
      - service: persistent_notification.create
        data:
          title: "PumpSteer Soft Reset"
          message: "Config entry reloaded"
```

### **2. Hard Reset**
```yaml
script:
  pumpsteer_hard_reset:
    sequence:
      # Återställ alla inputs till default
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 0.0
      - service: input_number.set_value
        target:
          entity_id: input_number.house_inertia
        data:
          value: 1.0
      - service: input_number.set_value
        target:
          entity_id: input_number.indoor_target_temperature
        data:
          value: 21.0
      - service: input_boolean.turn_off
        target:
          entity_id: input_boolean.holiday_mode
      - service: persistent_notification.create
        data:
          title: "PumpSteer Hard Reset"
          message: "Alla inställningar återställda till default"
```

---

## 💡 Prevention Tips

### **1. Regelbunden hälsokontroll**
- Kontrollera logs veckovis för varningar
- Övervaka `sensor.pumpsteer_efficiency_score`
- Verifiera att temperaturprognos uppdateras

### **2. Backup-rutiner**
```yaml
# Spara konfiguration regelbundet:
script:
  backup_pumpsteer_config:
    sequence:
      - service: logbook.log
        data:
          name: "PumpSteer Backup"
          message: >
            Aggressiveness: {{ states('input_number.pumpsteer_aggressiveness') }}
            Inertia: {{ states('input_number.house_inertia') }}
            Target: {{ states('input_number.indoor_target_temperature') }}
            Summer: {{ states('input_number.pumpsteer_summer_threshold') }}
```

### **3. Förebyggande övervakning**
```yaml
binary_sensor:
  - platform: template
    sensors:
      pumpsteer_healthy:
        value_template: >
          {{ states('sensor.pumpsteer') not in ['unavailable', 'unknown'] and
             state_attr('sensor.pumpsteer', 'Status') == 'OK' }}
        device_class: problem
```

---

## 🎯 När du ska kontakta support

### **Samla denna information innan du rapporterar problem:**

1. **Home Assistant version:** `{{ states.sensor.current_version.state }}`
2. **PumpSteer version:** Se manifest.json
3. **Relevanta loggar:** Från perioden då problemet uppstod
4. **Entity-status:** Screenshots från Developer Tools > States
5. **Konfiguration:** Anonymiserad kopia av din config

### **Skapa debug-rapport automatiskt:**
```yaml
script:
  create_debug_report:
    sequence:
      - service: persistent_notification.create
        data:
          title: "PumpSteer Debug Report"
          message: >
            **System Info:**
            HA Version: {{ states('sensor.current_version') }}
            PumpSteer State: {{ states('sensor.pumpsteer') }}
            Status: {{ state_attr('sensor.pumpsteer', 'Status') }}
            
            **Configuration:**
            Aggressiveness: {{ states('input_number.pumpsteer_aggressiveness') }}
            Inertia: {{ states('input_number.house_inertia') }}
            Price Model: {{ states('input_select.pumpsteer_price_model') }}
            
            **Current Conditions:**
            Mode: {{ state_attr('sensor.pumpsteer', 'Mode') }}
            Decision: {{ state_attr('sensor.pumpsteer', 'Decision Reason') }}
            Last Update: {{ state_attr('sensor.pumpsteer', 'Last Updated') }}
```

---

*För ytterligare hjälp, besök [[GitHub Issues](https://github.com/JohanAlvedal/PumpSteer/issues)](https://github.com/JohanAlvedal/PumpSteer/issues) eller diskussionsforum.*