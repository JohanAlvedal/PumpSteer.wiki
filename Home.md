# Package Installation Guide

## 🎯 Översikt

Package-filen är det enklaste sättet att komma igång med PumpSteer. Den innehåller alla nödvändiga helper-entiteter, template-sensorer och automationer i en enda fil.

## 🚀 Snabbstart

### **Steg 1: Ladda ner package-filen**
Spara följande som `packages/pumpsteer.yaml` i din Home Assistant konfiguration:

```yaml
# PumpSteer Package - Komplett konfiguration
# Placera i: config/packages/pumpsteer.yaml

input_number:
  pumpsteer_aggressiveness:
    name: PumpSteer Aggressiveness
    min: 0
    max: 5
    step: 0.1
    unit_of_measurement: "level"
    icon: mdi:lightning-bolt-circle
    mode: box
    initial: 0.0

  pumpsteer_summer_threshold:
    name: Summer Mode Threshold
    min: 0
    max: 30
    step: 0.5
    unit_of_measurement: "°C"
    mode: box
    initial: 18.0

  indoor_target_temperature:
    name: Indoor Target Temperature
    min: 16
    max: 27
    step: 0.5
    unit_of_measurement: "°C"
    icon: mdi:thermometer
    mode: box
    initial: 21.0

  house_inertia:
    name: House Inertia
    min: 0.5
    max: 5.0
    step: 0.1
    icon: mdi:home-thermometer
    mode: box
    initial: 1.0

  integral_temp_error:
    name: "Integral Temperature Error"
    min: -1000
    max: 1000
    step: 0.1
    unit_of_measurement: "°C·h"
    mode: box
    initial: 0

  pumpsteer_integral_gain:
    name: "PumpSteer Integral Gain"
    min: 0.0
    max: 1.0
    step: 0.01
    mode: slider
    unit_of_measurement: ""
    icon: mdi:tune
    initial: 0.05

input_text:
  hourly_forecast_temperatures:
    name: Hourly Forecast Temperatures
    max: 500
    initial: ""

input_boolean:
  holiday_mode:
    name: Semestermode aktivt
    icon: mdi:beach
    initial: false

input_datetime:
  holiday_start:
    name: Semester börjar
    has_date: true
    has_time: true

  holiday_end:
    name: Semester slutar
    has_date: true
    has_time: true

input_select:
  pumpsteer_price_model:
    name: "PumpSteer Price Model"
    options:
      - "hybrid"
      - "percentiles"
    initial: "hybrid"
    icon: mdi:chart-line

template:
  - sensor:
      - name: "Real Outdoor Temperature"
        state: >
          {{ state_attr('sensor.pumpsteer', 'Outdoor Temperature') | default('unavailable') }}
        unit_of_measurement: "°C"
        device_class: temperature
        availability: >
          {{ state_attr('sensor.pumpsteer', 'Outdoor Temperature') is not none }}

      - name: "VirtualOutdoorTemp Tempdiff"
        state: >
          {% set fake = states('sensor.pumpsteer') | float(0) %}
          {% set real = state_attr('sensor.pumpsteer', 'Outdoor Temperature') | float(0) %}
          {{ (fake - real) | round(1) }}
        unit_of_measurement: "°C"
        icon: mdi:thermometer-minus
        availability: >
          {{ states('sensor.pumpsteer') not in ['unavailable', 'unknown'] }}

      - name: "PumpSteer Indoor Target Diff"
        state: >
          {% set actual = state_attr('sensor.pumpsteer', 'Indoor Temperature') | float(0) %}
          {% set target = state_attr('sensor.pumpsteer', 'Target Temperature') | float(0) %}
          {{ (actual - target) | round(1) }}
        unit_of_measurement: "°C"
        icon: mdi:home-thermometer-outline
        availability: >
          {{ state_attr('sensor.pumpsteer', 'Indoor Temperature') is not none }}

      - name: "PumpSteer Operating Mode"
        state: >
          {{ state_attr('sensor.pumpsteer', 'Mode') | default('unknown') | title }}
        icon: >
          {% set mode = state_attr('sensor.pumpsteer', 'Mode') %}
          {% if mode == 'preboost' %}
            mdi:flash
          {% elif mode == 'heating' %}
            mdi:fire
          {% elif mode == 'cooling' %}
            mdi:snowflake
          {% elif mode == 'neutral' %}
            mdi:pause-circle
          {% elif mode == 'summer_mode' %}
            mdi:weather-sunny
          {% elif mode in ['braking_by_price', 'braking_by_temp'] %}
            mdi:car-brake-alert
          {% elif mode == 'passthrough' %}
            mdi:transit-connection-variant
          {% elif mode == 'error' %}
            mdi:alert-circle
          {% else %}
            mdi:help-circle
          {% endif %}

      - name: "PumpSteer Status Summary"
        state: >
          {% set mode = state_attr('sensor.pumpsteer', 'Mode') | default('unknown') %}
          {% set price_cat = state_attr('sensor.pumpsteer', 'Price Category') | default('unknown') %}
          {% set temp_diff = state_attr('sensor.pumpsteer', 'Temp Error (°C)') | default(0) | float %}
          
          {% if mode == 'preboost' %}
            🔥 Pre-boost aktiv
          {% elif mode == 'braking_by_price' %}
            💰 Prisbromsning ({{ price_cat.split('(')[0].strip() if '(' in price_cat else price_cat }})
          {% elif mode == 'braking_by_temp' %}
            🌡️ Temperaturbromsning ({{ temp_diff | round(1) }}°C över mål)
          {% elif mode == 'heating' %}
            🔥 Uppvärmning ({{ temp_diff | round(1) }}°C under mål)
          {% elif mode == 'cooling' %}
            ❄️ Kylning ({{ temp_diff | round(1) }}°C över mål)
          {% elif mode == 'summer_mode' %}
            ☀️ Sommarläge
          {% elif mode == 'neutral' %}
            ⚖️ Neutral (±{{ temp_diff | abs | round(1) }}°C)
          {% elif mode == 'holiday' %}
            🏖️ Semesterläge
          {% else %}
            ❓ {{ mode | title }}
          {% endif %}

      - name: "PumpSteer Current Price Level"
        unit_of_measurement: "%"
        state: >
          {% set price = state_attr('sensor.pumpsteer', 'Current Price') | float(0) %}
          {% set max_price = state_attr('sensor.pumpsteer', 'Max Price') | float(1) %}
          {{ (price / max_price * 100) | round(0) }}
        icon: mdi:cash-percent
        availability: >
          {{ state_attr('sensor.pumpsteer', 'Current Price') is not none }}

      - name: "PumpSteer Efficiency Score"
        unit_of_measurement: "%"
        state: >
          {% set temp_error = state_attr('sensor.pumpsteer', 'Temp Error (°C)') | default(0) | abs | float %}
          {% set saving_potential = state_attr('sensor.pumpsteer', 'Saving Potential (SEK/kWh)') | default(0) | float %}
          
          {% set comfort_score = 100 - (temp_error * 20) %}
          {% set comfort_score = [0, comfort_score] | max %}
          
          {% set cost_score = (saving_potential * 25) | round(0) %}
          {% set cost_score = [0, cost_score] | min(100) %}
          
          {{ ((comfort_score + cost_score) / 2) | round(0) }}
        icon: mdi:medal
        state_class: measurement

automation:
  - alias: "PumpSteer - Update Temperature Forecast"
    description: "Uppdatera temperaturprognos för PumpSteer pre-boost"
    trigger:
      - platform: time_pattern
        minutes: "/30"
      - platform: homeassistant
        event: start
    condition:
      - condition: template
        value_template: >
          {{ has_value('weather.home') or has_value('weather.forecast') }}
    action:
      - service: input_text.set_value
        target:
          entity_id: input_text.hourly_forecast_temperatures
        data:
          value: >
            {% if state_attr('weather.home', 'forecast') %}
              {% set forecast = state_attr('weather.home', 'forecast') %}
            {% elif state_attr('weather.forecast', 'forecast') %}
              {% set forecast = state_attr('weather.forecast', 'forecast') %}
            {% else %}
              {% set forecast = [] %}
            {% endif %}
            
            {% set temps = [] %}
            {% for item in forecast[:24] %}
              {% if item.temperature is defined %}
                {% set temps = temps + [item.temperature] %}
              {% endif %}
            {% endfor %}
            
            {% if temps | length > 0 %}
              {{ temps | join(',') }}
            {% else %}
              {{ states('input_text.hourly_forecast_temperatures') }}
            {% endif %}

  - alias: "PumpSteer - High Price Alert"
    description: "Notifiering vid mycket höga elpriser"
    trigger:
      - platform: template
        value_template: >
          {{ 'very_expensive' in (state_attr('sensor.pumpsteer', 'Price Category') | default('')) }}
    condition:
      - condition: template
        value_template: >
          {{ trigger.to_state.attributes.get('Price Category') != trigger.from_state.attributes.get('Price Category') }}
    action:
      - service: persistent_notification.create
        data:
          title: "⚡ Mycket högt elpris!"
          message: >
            PumpSteer har aktiverat prisbromsning.
            
            💰 Pris: {{ state_attr('sensor.pumpsteer', 'Current Price') }} SEK/kWh
            📊 Kategori: {{ state_attr('sensor.pumpsteer', 'Price Category') }}
            🏠 Läge: {{ state_attr('sensor.pumpsteer', 'Mode') | title }}
          notification_id: "pumpsteer_high_price"

utility_meter:
  pumpsteer_daily_efficiency:
    source: sensor.pumpsteer_efficiency_score
    cycle: daily
```

### **Steg 2: Aktivera packages**
Lägg till i din `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

### **Steg 3: Starta om Home Assistant**
Starta om för att ladda alla nya entiteter.

### **Steg 4: Konfigurera PumpSteer Integration**
Gå till **Inställningar** → **Enheter & tjänster** → **PumpSteer** → **Konfigurera**

Använd dessa entity-namn:
- **Target Temperature**: `input_number.indoor_target_temperature`
- **Summer Threshold**: `input_number.pumpsteer_summer_threshold`
- **Temperature Forecast**: `input_text.hourly_forecast_temperatures`
- **Holiday Mode**: `input_boolean.holiday_mode`
- **Holiday Start**: `input_datetime.holiday_start`
- **Holiday End**: `input_datetime.holiday_end`

## ✅ **Vad du får:**

### **Helper-entiteter:**
- ✅ Aggressiveness kontroll (0-5)
- ✅ Hus-tröghet inställning
- ✅ Måltemperatur kontroll
- ✅ Sommartröskel
- ✅ Semesterläge med datum
- ✅ Prismodell-väljare

### **Template-sensorer:**
- ✅ `sensor.pumpsteer_status_summary` - Läsbar status med emojis
- ✅ `sensor.pumpsteer_operating_mode` - Driftsläge med ikoner
- ✅ `sensor.virtualoputdoortemp_tempdiff` - Temperaturjustering
- ✅ `sensor.pumpsteer_indoor_target_diff` - Måltemperatur-avvikelse
- ✅ `sensor.pumpsteer_efficiency_score` - Prestanda-indikator
- ✅ `sensor.pumpsteer_current_price_level` - Prisnivå i procent

### **Automationer:**
- ✅ Automatisk temperaturprognos-uppdatering
- ✅ Notifieringar vid höga elpriser
- ✅ Statistik med utility meters

## 🔧 **Anpassningar:**

### **Ändra väder-entity:**
Om din väder-entity inte heter `weather.home` eller `weather.forecast`, uppdatera automationen:

```yaml
# I automation "PumpSteer - Update Temperature Forecast"
# Ändra denna rad:
{{ has_value('weather.din_vader_entity') }}

# Och denna:
{% set forecast = state_attr('weather.din_vader_entity', 'forecast') %}
```

### **Anpassa notifieringar:**
Ändra från `persistent_notification` till din mobilapp:

```yaml
# Ändra denna del i automation "PumpSteer - High Price Alert":
action:
  - service: notify.mobile_app_din_telefon  # Istället för persistent_notification
    data:
      title: "⚡ Mycket högt elpris!"
      message: "PumpSteer har aktiverat prisbromsning..."
```

## ⚠️ **Vanliga problem:**

### **Problem: Template-sensorer visas inte**
**Lösning:**
1. Kontrollera att `packages` är aktiverat i `configuration.yaml`
2. Starta om Home Assistant helt
3. Kolla loggar för template-fel

### **Problem: Temperaturprognos uppdateras inte**
**Lösning:**
1. Kontrollera att ditt väder-entity finns och fungerar
2. Uppdatera entity-namnet i automationen
3. Testa manuellt i Developer Tools > Template

### **Problem: PumpSteer hittar inte entities**
**Lösning:**
Använd exakt dessa namn när du konfigurerar PumpSteer:
- `input_number.indoor_target_temperature`
- `input_number.pumpsteer_summer_threshold`
- `input_text.hourly_forecast_temperatures`

## 🎯 **Nästa steg:**
Efter installation, gå till [[Dashboard Examples](https://github.com/JohanAlvedal/PumpSteer/wiki/Dashboard-Examples) för att skapa snygga kontrollpaneler!