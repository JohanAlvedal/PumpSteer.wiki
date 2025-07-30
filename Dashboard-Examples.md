## 🎯 Översikt

Här finns copy-paste klara Lovelace-konfigurationer för PumpSteer dashboards. Alla exempel fungerar med package-filen och de automatiskt skapade template-sensorerna.

---

## 📱 Grundläggande Dashboard

### **Enkel Status-översikt**
Perfekt för att få en snabb överblick:

```yaml
type: entities
title: PumpSteer Status
entities:
  - entity: sensor.pumpsteer_status_summary
    name: Status
    icon: mdi:information
  - entity: sensor.pumpsteer_operating_mode
    name: Driftsläge
  - entity: sensor.pumpsteer
    name: Virtuell Utomhustemperatur
    icon: mdi:thermometer-bluetooth
  - entity: sensor.virtualoputdoortemp_tempdiff
    name: Temperaturjustering
  - entity: sensor.pumpsteer_indoor_target_diff
    name: Måltemperatur-avvikelse
  - entity: sensor.pumpsteer_efficiency_score
    name: Effektivitet
```

### **Resultat:**
![Status Overview Example](https://via.placeholder.com/400x200/2196F3/FFFFFF?text=Status+Overview)

---

## 🎛️ Kontroll-dashboard

### **Komplett kontrollpanel med inställningar**

```yaml
type: vertical-stack
cards:
  # Status-sektion
  - type: entities
    title: "📊 Aktuell Status"
    entities:
      - entity: sensor.pumpsteer_status_summary
        name: "Status"
      - entity: sensor.pumpsteer_operating_mode
        name: "Driftsläge"
      - entity: sensor.pumpsteer_efficiency_score
        name: "Effektivitet"
      - entity: sensor.pumpsteer_current_price_level
        name: "Prisnivå"

  # Temperatur-kontroller
  - type: entities
    title: "🌡️ Temperatur-kontroller"
    entities:
      - entity: input_number.indoor_target_temperature
        name: "Måltemperatur"
      - entity: input_number.pumpsteer_summer_threshold
        name: "Sommartröskel"
      - entity: sensor.pumpsteer_indoor_target_diff
        name: "Avvikelse från mål"

  # System-kontroller
  - type: entities
    title: "⚙️ System-inställningar"
    entities:
      - entity: input_number.pumpsteer_aggressiveness
        name: "Aggressiveness"
      - entity: input_number.house_inertia
        name: "Hus-tröghet"
      - entity: input_select.pumpsteer_price_model
        name: "Prismodell"

  # Semester-kontroller
  - type: entities
    title: "🏖️ Semesterläge"
    entities:
      - entity: input_boolean.holiday_mode
        name: "Aktivera semester"
      - entity: input_datetime.holiday_start
        name: "Starttid"
      - entity: input_datetime.holiday_end
        name: "Sluttid"
```

---

## 📊 Grafisk Dashboard

### **Dashboard med historik och grafer**

```yaml
type: vertical-stack
cards:
  # Snabb-status
  - type: horizontal-stack
    cards:
      - type: button
        entity: sensor.pumpsteer_operating_mode
        name: "Driftsläge"
        show_state: true
        tap_action:
          action: more-info
      - type: button
        entity: sensor.pumpsteer_efficiency_score
        name: "Effektivitet"
        show_state: true
        tap_action:
          action: more-info
      - type: button
        entity: sensor.pumpsteer_current_price_level
        name: "Prisnivå"
        show_state: true
        tap_action:
          action: more-info

  # Temperatur-graf
  - type: history-graph
    title: "Temperaturer (24h)"
    hours_to_show: 24
    refresh_interval: 30
    entities:
      - entity: sensor.pumpsteer
        name: "Virtuell utomhus"
      - entity: sensor.real_outdoor_temperature
        name: "Verklig utomhus"
      - entity: sensor.pumpsteer_indoor_target_diff
        name: "Målskillnad"

  # Effektivitets-graf
  - type: history-graph
    title: "Prestanda (24h)"
    hours_to_show: 24
    refresh_interval: 30
    entities:
      - entity: sensor.pumpsteer_efficiency_score
        name: "Effektivitet (%)"
      - entity: sensor.pumpsteer_current_price_level
        name: "Prisnivå (%)"

  # Snabb-kontroller
  - type: horizontal-stack
    cards:
      - type: entities
        title: "Justera"
        entities:
          - entity: input_number.pumpsteer_aggressiveness
          - entity: input_number.house_inertia

      - type: entities  
        title: "Status"
        entities:
          - entity: sensor.pumpsteer_status_summary
          - entity: input_boolean.holiday_mode
```

---

## 🖥️ Tablet Dashboard

### **Optimerad för större skärmar**

```yaml
type: horizontal-stack
cards:
  # Vänster kolumn - Status
  - type: vertical-stack
    cards:
      - type: glance
        title: "Status"
        entities:
          - entity: sensor.pumpsteer_operating_mode
            name: "Läge"
          - entity: sensor.pumpsteer_efficiency_score
            name: "Effektivitet"
          - entity: sensor.pumpsteer_current_price_level
            name: "Prisnivå"

      - type: gauge
        entity: sensor.pumpsteer_efficiency_score
        name: "Effektivitet"
        min: 0
        max: 100
        severity:
          green: 80
          yellow: 60
          red: 40

      - type: entities
        title: "Temperatur"
        entities:
          - entity: sensor.pumpsteer
            name: "Virtuell"
          - entity: sensor.real_outdoor_temperature
            name: "Verklig"
          - entity: sensor.virtualoputdoortemp_tempdiff
            name: "Justering"

  # Mitten kolumn - Grafer
  - type: vertical-stack
    cards:
      - type: history-graph
        title: "Temperaturer"
        hours_to_show: 12
        entities:
          - sensor.pumpsteer
          - sensor.real_outdoor_temperature

      - type: markdown
        content: >
          ## {{ states('sensor.pumpsteer_status_summary') }}
          
          **Virtuell temperatur:** {{ states('sensor.pumpsteer') }}°C
          
          **Justering:** {{ states('sensor.virtualoputdoortemp_tempdiff') }}°C
          
          **Effektivitet:** {{ states('sensor.pumpsteer_efficiency_score') }}%

  # Höger kolumn - Kontroller
  - type: vertical-stack
    cards:
      - type: entities
        title: "Temperatur-kontroller"
        entities:
          - entity: input_number.indoor_target_temperature
          - entity: input_number.pumpsteer_summer_threshold
          - entity: sensor.pumpsteer_indoor_target_diff
            name: "Målskillnad"

      - type: entities
        title: "System-kontroller"
        entities:
          - entity: input_number.pumpsteer_aggressiveness
          - entity: input_number.house_inertia
          - entity: input_select.pumpsteer_price_model

      - type: entities
        title: "Semester"
        entities:
          - entity: input_boolean.holiday_mode
          - entity: input_datetime.holiday_start
          - entity: input_datetime.holiday_end
```

---

## 🔧 Felsöknings-dashboard

### **För debugging och problemlösning**

```yaml
type: entities
title: "🔧 PumpSteer Debug"
entities:
  # System-hälsa
  - type: section
    label: "System-hälsa"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Status
    name: "Status"
    icon: mdi:check-circle
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Last Updated
    name: "Senast uppdaterad"
    icon: mdi:clock

  # Sensor-data
  - type: section
    label: "Sensor-data"
  - entity: sensor.pumpsteer
    name: "Virtuell utomhustemperatur"
  - entity: sensor.real_outdoor_temperature
    name: "Verklig utomhustemperatur"
  - entity: sensor.pumpsteer_indoor_target_diff
    name: "Temperaturskillnad"
  - entity: input_text.hourly_forecast_temperatures
    name: "Temperaturprognos (rådata)"

  # Pris-data
  - type: section
    label: "Pris-data"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Current Price
    name: "Aktuellt pris"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Price Category
    name: "Priskategori"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Next 3 Hours Prices
    name: "Nästa 3h priser"

  # Besluts-information
  - type: section
    label: "Besluts-information"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Mode
    name: "Aktuellt läge"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Decision Reason
    name: "Beslutsorsak"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Aggressiveness
    name: "Aggressiveness"
  - type: attribute
    entity: sensor.pumpsteer
    attribute: Inertia
    name: "Inertia"
```

---

## 🎨 Anpassning

### **Ändra ikoner**
```yaml
entities:
  - entity: sensor.pumpsteer_operating_mode
    name: "Driftsläge"
    icon: mdi:din-egen-ikon  # Byt till valfri ikon
```

### **Ändra färger**
```yaml
# För gauge-komponenter:
severity:
  green: 80  # Grönt över 80%
  yellow: 60 # Gult mellan 60-80%
  red: 40    # Rött under 60%
```

### **Anpassa grafer**
```yaml
# För history-graph:
hours_to_show: 48        # Visa 48 timmar istället för 24
refresh_interval: 60     # Uppdatera var 60:e sekund
```

---

## 📱 Mobil-optimering

### **Kompakt mobil-vy**

```yaml
type: entities
title: PumpSteer
entities:
  - entity: sensor.pumpsteer_status_summary
    type: custom:fold-entity-row
    head:
      entity: sensor.pumpsteer_status_summary
      name: "Status"
    entities:
      - entity: sensor.pumpsteer_operating_mode
      - entity: sensor.pumpsteer_efficiency_score
      - entity: sensor.pumpsteer_current_price_level

  - entity: input_number.indoor_target_temperature
    name: "Mål"
  - entity: input_number.pumpsteer_aggressiveness
    name: "Aggr."
  - entity: input_boolean.holiday_mode
    name: "Semester"
```

---

## 💡 Tips

### **Använd conditional cards**
```yaml
type: conditional
conditions:
  - entity: sensor.pumpsteer_operating_mode
    state: "Preboost"
card:
  type: markdown
  content: "🔥 **PRE-BOOST AKTIV** - Förbereder för kall period!"
```

### **Skapa avancerade automationer**
```yaml
# Visa olika dashboards beroende på läge
type: conditional
conditions:
  - entity: input_boolean.holiday_mode
    state: "on"
card:
  # Visa semester-dashboard
```

---

## 🎯 Nästa steg

Efter att du skapat din dashboard, kolla [[Advanced Troubleshooting](https://github.com/JohanAlvedal/PumpSteer/wiki/Advanced%E2%80%90Troubleshooting)](Advanced-Troubleshooting) för tips om felsökning och optimering!