<html><head></head><body><h1>PumpSteer - Komplett Wiki Dokumentation</h1>
<h2>📚 Innehållsförteckning</h2>
<ol>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#installation-och-setup">Installation och Setup</a></li>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#konfiguration">Konfiguration</a></li>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#f%C3%B6rst%C3%A5-systemet">Förstå Systemet</a></li>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#avancerad-konfiguration">Avancerad Konfiguration</a></li>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#api-och-automatisering">API och Automatisering</a></li>
<li><a href="https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#underh%C3%A5ll-och-optimering">Underhåll och Optimering</a></li>
</ol>
<hr>
<h1>Installation och Setup</h1>
<h2>🎯 Förutsättningar</h2>
<h3><strong>Nödvändiga Integrationer</strong></h3>
<ul>
<li><strong>Nordpool</strong> eller annan elpris-integration</li>
<li><strong>Väderprognos</strong> med timvis temperaturdata</li>
<li><strong>Temperatur-sensorer</strong> för inomhus och utomhus</li>
<li><strong>Värmepump-integration</strong> som accepterar utomhustemperatur</li>
</ul>
<h3><strong>Rekommenderade Helper-entiteter</strong></h3>
<p>Skapa dessa i Home Assistant före installation:</p>
<pre><code class="language-yaml"># input_number helpers
input_number:
  pumpsteer_aggressiveness:
    name: "PumpSteer Aggressiveness"
    min: 0
    max: 5
    step: 0.1
    initial: 0.0
    icon: mdi:tune-vertical
  
  house_inertia:
    name: "House Inertia"
    min: 0.5
    max: 5.0
    step: 0.1
    initial: 1.0
    icon: mdi:home-thermometer
  
  pumpsteer_target_temp:
    name: "Target Temperature"
    min: 16
    max: 25
    step: 0.5
    initial: 21.0
    unit_of_measurement: "°C"
  
  pumpsteer_summer_threshold:
    name: "Summer Threshold"
    min: 10
    max: 25
    step: 0.5
    initial: 18.0
    unit_of_measurement: "°C"

# input_select helpers
input_select:
  pumpsteer_price_model:
    name: "Price Classification Model"
    options:
      - "hybrid"
      - "percentiles"
    initial: "hybrid"
    icon: mdi:chart-line

# Holiday mode helpers (valfritt)
input_boolean:
  pumpsteer_holiday_mode:
    name: "Holiday Mode"
    icon: mdi:airplane

input_datetime:
  pumpsteer_holiday_start:
    name: "Holiday Start"
    has_date: true
    has_time: true
  
  pumpsteer_holiday_end:
    name: "Holiday End"
    has_date: true
    has_time: true
</code></pre>
<h2>📦 Installation</h2>
<h3><strong>Via HACS (Rekommenderat)</strong></h3>
<ol>
<li>Öppna HACS i Home Assistant</li>
<li>Gå till "Integrations"</li>
<li>Klicka "Explore &amp; Download Repositories"</li>
<li>Sök efter "PumpSteer"</li>
<li>Klicka "Download"</li>
<li>Starta om Home Assistant</li>
</ol>
<h3><strong>Manuell Installation</strong></h3>
<ol>
<li>Ladda ner senaste release från GitHub</li>
<li>Extrahera till <code>custom_components/pumpsteer/</code></li>
<li>Starta om Home Assistant</li>
</ol>
<h3><strong>Initial Setup</strong></h3>
<ol>
<li>Gå till <strong>Inställningar</strong> → <strong>Enheter &amp; tjänster</strong></li>
<li>Klicka <strong>"Lägg till integration"</strong></li>
<li>Sök efter <strong>"PumpSteer"</strong></li>
<li>Följ setup-guiden</li>
</ol>
<hr>
<h1>Konfiguration</h1>
<h2>⚙️ Grundläggande Konfiguration</h2>
<h3><strong>Obligatoriska Entiteter</strong></h3>

Parameter | Beskrivning | Exempel
-- | -- | --
Indoor Temperature | Inomhustemperatur sensor | sensor.indoor_temperature
Outdoor Temperature | Utomhustemperatur sensor | sensor.outdoor_temperature
Electricity Price | Elpris sensor (Nordpool) | sensor.nordpool_kwh_se3_sek_3_10_025
Temperature Forecast | Temperaturprognos (CSV) | input_text.hourly_forecast_temperatures
Target Temperature | Måltemperatur | input_number.indoor_target_temperature
Summer Threshold | Sommartröskel | input_number.pumpsteer_summer_threshold


<h3><strong>Priskategorier</strong></h3>
<h4><strong>Hybrid-modell (Standard)</strong></h4>
<p>Jämför med 72-timmars historiskt genomsnitt:</p>
<ul>
<li><strong>Very Cheap</strong>: &lt; 60% av genomsnitt</li>
<li><strong>Cheap</strong>: 60-90% av genomsnitt</li>
<li><strong>Normal</strong>: 90-115% av genomsnitt</li>
<li><strong>Expensive</strong>: 115-140% av genomsnitt</li>
<li><strong>Very Expensive</strong>: &gt; 140% av genomsnitt</li>
</ul>
<h4><strong>Percentile-modell</strong></h4>
<p>Baserat på dagens prisfördelning:</p>
<ul>
<li><strong>Very Cheap</strong>: &lt; 10:e percentilen</li>
<li><strong>Cheap</strong>: 10-30:e percentilen</li>
<li><strong>Normal</strong>: 30-85:e percentilen</li>
<li><strong>Expensive</strong>: 85-95:e percentilen</li>
<li><strong>Very Expensive</strong>: &gt; 95:e percentilen</li>
</ul>
<h3><strong>Pre-boost Algoritm</strong></h3>
<ol>
<li><strong>Analysera nästa 6 timmar</strong> för temperatur och priser</li>
<li><strong>Identifiera peaks</strong> som är både kalla och dyra</li>
<li><strong>Beräkna severity</strong> baserat på temperaturfall och prisnivå</li>
<li><strong>Bestäm optimal timing</strong> baserat på house inertia</li>
<li><strong>Aktivera pre-boost</strong> inom optimal timing-fönster</li>
</ol>
<h2>📊 Sensor-attribut</h2>
<p>PumpSteer-sensorn exponerar omfattande information:</p>
<h3><strong>Nya Template-sensorer</strong></h3>
<p>Med package-filen får du också dessa praktiska sensorer:</p>
<pre><code class="language-yaml">sensor.pumpsteer_status_summary          # Human-readable status med emojis
sensor.pumpsteer_operating_mode          # Driftsläge med ikoner
sensor.virtualoputdoortemp_tempdiff      # Temperaturjustering (fake - real)
sensor.pumpsteer_indoor_target_diff      # Avvikelse från måltemperatur
sensor.pumpsteer_price_category          # Priskategori (clean format)
sensor.pumpsteer_current_price_level     # Prisnivå som procent
sensor.pumpsteer_next_hour_prediction    # Nästa timmes pristrend
sensor.pumpsteer_efficiency_score        # Kombination av komfort och kostnad
sensor.pumpsteer_data_quality            # Indikator för datatillgänglighet
sensor.pumpsteer_is_preboosting          # Boolean för pre-boost status
sensor.pumpsteer_is_braking              # Boolean för broms-status
</code></pre>
<h3><strong>Huvudattribut</strong></h3>
<pre><code class="language-yaml">Mode: "heating"                    # Aktuellt driftsläge
Fake Outdoor Temperature: 15.2    # Virtuell utomhustemperatur
Price Category: "expensive (hybrid)" # Priskategori
Status: "OK"                       # Systemstatus
</code></pre>
<h3><strong>Temperaturdata</strong></h3>
<pre><code class="language-yaml">Indoor Temperature: 20.8          # Aktuell inomhustemperatur
Outdoor Temperature: 5.2          # Verklig utomhustemperatur  
Target Temperature: 21.0          # Måltemperatur
Temp Error (°C): -0.2            # Skillnad mot mål
Summer Threshold: 18.0            # Sommartröskel
To Summer Threshold (°C): 12.8    # Grader till sommarläge
</code></pre>
<h3><strong>Prisdata</strong></h3>
<pre><code class="language-yaml">Current Price: 1.245              # Aktuellt elpris (SEK/kWh)
Max Price: 2.891                  # Högsta pris idag
Price Factor (%): 43.1            # Aktuellt pris som % av max
Next 3 Hours Prices: [1.25, 1.89, 2.45] # Kommande priser
Saving Potential (SEK/kWh): 1.646 # Möjlig besparing vs. max pris
Price Categories All Hours: ["cheap", "normal", ...] # Alla kategorier
</code></pre>
<h3><strong>Systeminställningar</strong></h3>
<pre><code class="language-yaml">Aggressiveness: 2.0               # Aggressivitetsnivå
Inertia: 2.5                      # Husets tröghet
Braking Threshold (%): 80.0       # Priströskel för bromsning
Holiday Mode: false               # Semesterläge aktivt
Decision Reason: "heating - Triggered by temperature" # Beslutsorsak
</code></pre>
<hr>
<h1>Troubleshooting</h1>
<h2>🚨 Vanliga Problem</h2>
<h3><strong>Problem: Sensorn visar "unavailable"</strong></h3>
<p><strong>Möjliga orsaker:</strong></p>
<ul>
<li>Någon obligatorisk entity saknas eller är otillgänglig</li>
<li>Felaktig konfiguration av entities</li>
<li>Integration ej korrekt installerad</li>
</ul>
<p><strong>Lösning:</strong></p>
<ol>
<li>Kontrollera att alla configurerade entities existerar:</li>
</ol>
<pre><code class="language-yaml"># Gå till Developer Tools &gt; States och sök efter dina entities
sensor.indoor_temperature
sensor.outdoor_temperature  
sensor.nordpool_kwh_se3_sek_3_10_025
input_number.indoor_target_temperature
input_number.pumpsteer_summer_threshold
</code></pre>
<ol start="2">
<li>Kolla loggar för specifika felmeddelanden:</li>
</ol>
<pre><code class="language-yaml"># configuration.yaml
logger:
  logs:
    custom_components.pumpsteer: debug
</code></pre>
<ol start="3">
<li>Rekonfigurera integrationen:
<ul>
<li>Gå till <strong>Inställningar</strong> → <strong>Enheter &amp; tjänster</strong></li>
<li>Hitta PumpSteer och klicka <strong>"Konfigurera"</strong></li>
<li>Uppdatera entity-referenser</li>
</ul>
</li>
</ol>
<h3><strong>Problem: Pre-boost aktiveras aldrig</strong></h3>
<p><strong>Möjliga orsaker:</strong></p>
<ul>
<li>Temperaturprognos saknas eller är felaktig</li>
<li>Timing-fönstret för smalt för din house inertia</li>
<li>Aggressiveness för hög (gör systemet okänsligt för priser)</li>
</ul>
<p><strong>Lösning:</strong></p>
<ol>
<li>Kontrollera temperaturprognos:</li>
</ol>
<pre><code class="language-yaml"># Developer Tools &gt; States
input_text.hourly_temperatures
# Bör innehålla: "5.2,4.8,3.1,2.5,1.8,0.9,..."
</code></pre>
<ol start="2">
<li>Aktivera debug-loggning och övervaka:</li>
</ol>
<pre><code>Pre-boost check: No cold+expensive hours found within forecast
Peak too far away: 4.5h &gt; 3.0h (will check again later)
Peak too close: 0.5h &lt; 1.5h (should have started earlier)
</code></pre>
<ol start="3">
<li>Justera timing-inställningar i <code>settings.py</code>:</li>
</ol>
<pre><code class="language-python">PREBOOST_MAX_ADVANCE_HOURS = 4.0  # Från 3.0
PREBOOST_MIN_ADVANCE_FACTOR = 0.3  # Från 0.5
</code></pre>
<h3><strong>Problem: Pre-boost aktiveras för ofta</strong></h3>
<p><strong>Lösning:</strong></p>
<ol>
<li>Öka aggressiveness i Home Assistant</li>
<li>Justera timing för smalare fönster:</li>
</ol>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR = 0.8
PREBOOST_MAX_ADVANCE_FACTOR = 1.0
</code></pre>
<h3><strong>Problem: Systemet reagerar inte på prisförändringar</strong></h3>
<p><strong>Kontrollera:</strong></p>
<ol>
<li>Nordpool-integration fungerar:</li>
</ol>
<pre><code class="language-yaml"># Attributet 'today' eller 'raw_today' bör finnas
sensor.nordpool_kwh_se3_sek_3_10_025
</code></pre>
<ol start="2">
<li>Priskategorisering fungerar:</li>
</ol>
<pre><code class="language-yaml"># Sensor-attribut bör visa:
Price Categories All Hours: ["cheap", "normal", "expensive", ...]
</code></pre>
<ol start="3">
<li>Aggressiveness inte 0 (passthrough-läge)</li>
</ol>
<h3><strong>Problem: Felaktiga temperaturvärden</strong></h3>
<p><strong>Vanliga orsaker:</strong></p>
<ul>
<li>Sensor returnerar sträng istället för numeriskt värde</li>
<li>Sensor i fel enhet (Fahrenheit istället för Celsius)</li>
<li>Sensor tillfälligt otillgänglig</li>
</ul>
<p><strong>Lösning:</strong></p>
<ol>
<li>Validera sensor-värden:</li>
</ol>
<pre><code class="language-yaml"># Developer Tools &gt; States
sensor.indoor_temperature: "20.5"  # ✅ Korrekt
sensor.indoor_temperature: "20.5°C" # ❌ Fel format
</code></pre>
<ol start="2">
<li>Skapa template sensor om nödvändigt:</li>
</ol>
<pre><code class="language-yaml">template:
  - sensor:
      - name: "Indoor Temperature Clean"
        unit_of_measurement: "°C"
        state: "{{ states('sensor.indoor_temperature') | float | round(1) }}"
</code></pre>
<h3><strong>Problem: Template-sensorer visas inte</strong></h3>
<p><strong>Orsaker:</strong></p>
<ul>
<li>Package-fil ej korrekt installerad</li>
<li>Home Assistant ej omstartad efter package-installation</li>
<li>Template-fel i package-filen</li>
</ul>
<p><strong>Lösning:</strong></p>
<ol>
<li>Kontrollera package-installation:</li>
</ol>
<pre><code class="language-yaml"># Kontrollera att filen finns:
packages/pumpsteer.yaml

# Kontrollera configuration.yaml:
homeassistant:
  packages: !include_dir_named packages
</code></pre>
<ol start="2">
<li>Starta om Home Assistant helt</li>
<li>Kontrollera template-sensorer:</li>
</ol>
<pre><code class="language-yaml"># Developer Tools &gt; States, sök efter:
sensor.pumpsteer_status_summary
sensor.virtualoputdoortemp_tempdiff
sensor.pumpsteer_efficiency_score
</code></pre>
<h2>🔍 Debug-verktyg</h2>
<h3><strong>Aktivera utökad loggning</strong></h3>
<pre><code class="language-yaml"># configuration.yaml
logger:
  default: info
  logs:
    custom_components.pumpsteer: debug
    custom_components.pumpsteer.sensor: debug
    custom_components.pumpsteer.pre_boost: debug
    custom_components.pumpsteer.electricity_price: debug
</code></pre>
<h3><strong>Använd Developer Tools</strong></h3>
<ol>
<li><strong>States-flik</strong>: Kontrollera entity-värden och attribut</li>
<li><strong>Services-flik</strong>: Testa automation-anrop</li>
<li><strong>Template-flik</strong>: Testa template-logik för prognoser</li>
</ol>
<h3><strong>Skapa test-automatisering</strong></h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer Debug Info"
    trigger:
      - platform: time_pattern
        minutes: "/15"  # Var 15:e minut
    action:
      - service: logbook.log
        data:
          name: "PumpSteer Debug"
          message: &gt;
            Mode: {{ state_attr('sensor.pumpsteer', 'Mode') }},
            Price: {{ state_attr('sensor.pumpsteer', 'Current Price') }},
            Category: {{ state_attr('sensor.pumpsteer', 'Price Category') }},
            Fake Temp: {{ states('sensor.pumpsteer') }},
            Status: {{ states('sensor.pumpsteer_status_summary') }}
</code></pre>
<h3><strong>Använd nya template-sensorer för debugging</strong></h3>
<pre><code class="language-yaml"># Kontrollera dessa sensorer för snabb diagnos:
sensor.pumpsteer_data_quality           # Datakvalitet
sensor.pumpsteer_status_summary         # Läsbar status
sensor.pumpsteer_efficiency_score       # Prestanda-indikator
</code></pre>
<hr>
<h1>Avancerad Konfiguration</h1>
<h2>🎯 Optimering för Olika Värmepumpar</h2>
<h3><strong>Luft/Vatten-värmepumpar</strong></h3>
<ul>
<li><strong>Högre aggressiveness</strong> (3-4): Snabb respons på prisförändringar</li>
<li><strong>Lägre inertia</strong> (1.0-2.0): Snabbare temperaturförändring</li>
<li><strong>Kortare pre-boost</strong> timing för effektivitet</li>
</ul>
<h3><strong>Bergvärme/Vatten-värmepumpar</strong></h3>
<ul>
<li><strong>Lägre aggressiveness</strong> (1-2): Jämnare drift</li>
<li><strong>Högre inertia</strong> (2.5-4.0): Långsammare temperaturförändring</li>
<li><strong>Längre pre-boost</strong> timing för optimal effekt</li>
</ul>
<h3><strong>Hybridlösningar</strong></h3>
<ul>
<li><strong>Medel aggressiveness</strong> (2-3): Balansera olika värmekällor</li>
<li><strong>Anpassad inertia</strong> baserat på primär värmekälla</li>
<li><strong>Seasonal adjustment</strong> av parametrar</li>
</ul>
<h2>⚡ Dashboard Setup</h2>
<h3><strong>Grundläggande Dashboard</strong></h3>
<pre><code class="language-yaml">type: entities
title: PumpSteer
entities:
  - entity: sensor.pumpsteer_status_summary
    name: Status
  - entity: sensor.pumpsteer_operating_mode
    name: Driftsläge
  - entity: sensor.pumpsteer
    name: Virtuell Utomhustemperatur
  - entity: sensor.virtualoputdoortemp_tempdiff
    name: Temperaturjustering
  - entity: sensor.pumpsteer_indoor_target_diff
    name: Måltemperatur-avvikelse
  - entity: sensor.pumpsteer_efficiency_score
    name: Effektivitet
  - entity: input_number.pumpsteer_aggressiveness
    name: Aggressiveness
  - entity: input_number.house_inertia
    name: Hus-tröghet
</code></pre>
<h3><strong>Avancerad Dashboard med Kontroller</strong></h3>
<pre><code class="language-yaml">type: vertical-stack
cards:
  - type: entities
    title: "Status &amp; Kontroller"
    entities:
      - entity: sensor.pumpsteer_status_summary
      - entity: sensor.pumpsteer_efficiency_score
      - entity: input_number.pumpsteer_aggressiveness
      - entity: input_number.house_inertia
      - entity: input_number.indoor_target_temperature
      - entity: input_boolean.holiday_mode

  - type: history-graph
    title: "Temperaturer (24h)"
    hours_to_show: 24
    entities:
      - entity: sensor.pumpsteer
        name: "Virtuell utomhus"
      - entity: sensor.real_outdoor_temperature
        name: "Verklig utomhus"
</code></pre>
<h2>⚡ Avancerade Automationer</h2>
<h3><strong>Automatisk Säsongsanpassning</strong></h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer Seasonal Adjustment"
    trigger:
      - platform: numeric_state
        entity_id: sensor.outdoor_temperature
        below: 5
        for: "24:00:00"
    action:
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 3.0  # Mer aggressiv på vintern
      
  - alias: "PumpSteer Summer Mode"
    trigger:
      - platform: numeric_state
        entity_id: sensor.outdoor_temperature
        above: 15
        for: "48:00:00"
    action:
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 1.0  # Mindre aggressiv på sommaren
</code></pre>
<h3><strong>Smart Holiday Detection</strong></h3>
<pre><code class="language-yaml">automation:
  - alias: "Auto Holiday Mode"
    trigger:
      - platform: device_tracker
        entity_id: device_tracker.family_phones
        to: 'not_home'
        for: "02:00:00"
    condition:
      - condition: state
        entity_id: calendar.holidays
        state: 'on'
    action:
      - service: input_boolean.turn_on
        target:
          entity_id: input_boolean.pumpsteer_holiday_mode
</code></pre>
<h3><strong>Prisvarning och Notifieringar</strong></h3>
<pre><code class="language-yaml">automation:
  - alias: "Expensive Price Alert"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
        attribute: Price Category
    condition:
      - condition: template
        value_template: &gt;
          {{ 'very_expensive' in trigger.to_state.attributes['Price Category'] }}
    action:
      - service: notify.mobile_app
        data:
          title: "Mycket dyrt elpris!"
          message: &gt;
            PumpSteer har aktiverat prisbromsning. 
            Pris: {{ state_attr('sensor.pumpsteer', 'Current Price') }} SEK/kWh
</code></pre>
<h2>🏠 Multi-zon Setup</h2>
<p>För hus med flera värmezoner:</p>
<pre><code class="language-yaml"># Separata PumpSteer-instanser för varje zon
# Zon 1: Huvudhus
sensor.pumpsteer_main_house
# Konfiguration med aggressiveness: 2.0, inertia: 2.5

# Zon 2: Annexbyggnad  
sensor.pumpsteer_annex
# Konfiguration med aggressiveness: 3.0, inertia: 1.5

# Samordning mellan zoner
automation:
  - alias: "Coordinate Multi-Zone Heating"
    trigger:
      - platform: state
        entity_id: 
          - sensor.pumpsteer_main_house
          - sensor.pumpsteer_annex
        attribute: Mode
    action:
      - service: script.coordinate_heating_zones
</code></pre>
<hr>
<h1>API och Automatisering</h1>
<h2>🔌 Service Calls</h2>
<h3><strong>Manuell Trigger av Pre-boost</strong></h3>
<pre><code class="language-yaml"># Forcera pre-boost (för testning)
service: pumpsteer.force_preboost
target:
  entity_id: sensor.pumpsteer
data:
  duration_hours: 2
  reason: "Manual trigger for testing"
</code></pre>
<h3><strong>Justera Inställningar via Automation</strong></h3>
<pre><code class="language-yaml"># Dynamisk justering baserat på elpris
service: input_number.set_value
target:
  entity_id: input_number.pumpsteer_aggressiveness
data:
  value: &gt;
    {% set price = state_attr('sensor.pumpsteer', 'Current Price') | float %}
    {% if price &gt; 3.0 %}
      4.0
    {% elif price &gt; 2.0 %}
      3.0
    {% elif price &gt; 1.0 %}
      2.0
    {% else %}
      1.0
    {% endif %}
</code></pre>
<h2>📊 Integration med Andra System</h2>
<h3><strong>InfluxDB/Grafana Dashboards</strong></h3>
<pre><code class="language-yaml"># Logga alla viktiga metriker
sensor:
  - platform: template
    sensors:
      pumpsteer_metrics:
        value_template: "{{ states('sensor.pumpsteer') }}"
        attributes:
          mode: "{{ state_attr('sensor.pumpsteer', 'Mode') }}"
          price_category: "{{ state_attr('sensor.pumpsteer', 'Price Category') }}"
          current_price: "{{ state_attr('sensor.pumpsteer', 'Current Price') }}"
          indoor_temp: "{{ state_attr('sensor.pumpsteer', 'Indoor Temperature') }}"
          outdoor_temp: "{{ state_attr('sensor.pumpsteer', 'Outdoor Temperature') }}"
          aggressiveness: "{{ state_attr('sensor.pumpsteer', 'Aggressiveness') }}"
</code></pre>
<h3><strong>Node-RED Integration</strong></h3>
<pre><code class="language-javascript">// Node-RED flow för avancerad logik
msg.payload = {
    mode: msg.payload.attributes.Mode,
    fake_temp: parseFloat(msg.payload.state),
    real_temp: msg.payload.attributes["Outdoor Temperature"],
    price: msg.payload.attributes["Current Price"],
    category: msg.payload.attributes["Price Category"]
};

// Skicka till värmepump-controller
return msg;
</code></pre>
<h3><strong>MQTT Integration</strong></h3>
<pre><code class="language-yaml"># Publicera PumpSteer-data till MQTT
automation:
  - alias: "Publish PumpSteer to MQTT"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    action:
      - service: mqtt.publish
        data:
          topic: "pumpsteer/status"
          payload: &gt;
            {
              "fake_temperature": {{ states('sensor.pumpsteer') }},
              "mode": "{{ state_attr('sensor.pumpsteer', 'Mode') }}",
              "price_category": "{{ state_attr('sensor.pumpsteer', 'Price Category') }}",
              "timestamp": "{{ now().isoformat() }}"
            }
</code></pre>
<hr>
<h1>Underhåll och Optimering</h1>
<h2>🔧 Regelbundet Underhåll</h2>
<h3><strong>Veckovis Kontroll</strong></h3>
<ul>
<li>[ ] Kontrollera att temperaturprognosen uppdateras korrekt</li>
<li>[ ] Verifiera att elpris-data finns tillgänglig</li>
<li>[ ] Granska loggar för fel eller varningar</li>
<li>[ ] Kontrollera att alla helper-entiteter har rimliga värden</li>
</ul>
<h3><strong>Månadsvis Optimering</strong></h3>
<ul>
<li>[ ] Analysera PumpSteer-prestanda vs. värmepump-förbrukning</li>
<li>[ ] Justera aggressiveness baserat på resultat</li>
<li>[ ] Uppdatera seasonal settings vid behov</li>
<li>[ ] Backup av konfiguration</li>
</ul>
<h3><strong>Säsongsvis Justering</strong></h3>
<ul>
<li>[ ] <strong>Vinter</strong>: Öka aggressiveness, justera pre-boost timing</li>
<li>[ ] <strong>Sommar</strong>: Minska aggressiveness, fokus på comfort</li>
<li>[ ] <strong>Vår/Höst</strong>: Balanserade inställningar</li>
</ul>
<h2>📈 Prestanda-analys</h2>
<h3><strong>KPI:er att Övervaka</strong></h3>
<pre><code class="language-yaml"># Template sensors för analys
template:
  - sensor:
      - name: "PumpSteer Efficiency Score"
        state: &gt;
          {% set comfort_score = 100 - (state_attr('sensor.pumpsteer', 'Temp Error (°C)') | abs * 10) %}
          {% set cost_score = state_attr('sensor.pumpsteer', 'Saving Potential (SEK/kWh)') * 20 %}
          {{ (comfort_score + cost_score) / 2 | round(1) }}
        unit_of_measurement: "%"
      
      - name: "Daily Cost Savings"
        state: &gt;
          {% set savings = state_attr('sensor.pumpsteer', 'Saving Potential (SEK/kWh)') %}
          {% set consumption = states('sensor.heat_pump_power') | float / 1000 %}
          {{ (savings * consumption * 24) | round(2) }}
        unit_of_measurement: "SEK"
</code></pre>
<h3><strong>Långsiktig Trend-analys</strong></h3>
<pre><code class="language-yaml"># Utility meters för historisk data
utility_meter:
  pumpsteer_monthly_savings:
    source: sensor.daily_cost_savings
    cycle: monthly
  
  pumpsteer_monthly_comfort:
    source: sensor.pumpsteer_efficiency_score
    cycle: monthly
</code></pre>
<h2>🆙 Uppgraderingsguide</h2>
<h3><strong>Innan Uppgradering</strong></h3>
<ol>
<li><strong>Backup konfiguration</strong>:</li>
</ol>
<pre><code class="language-bash">cp -r custom_components/pumpsteer/ pumpsteer_backup_$(date +%Y%m%d)/
</code></pre>
<ol start="2">
<li><strong>Dokumentera nuvarande inställningar</strong>:</li>
</ol>
<pre><code class="language-yaml"># Spara aktuella värden
aggressiveness: {{ states('input_number.pumpsteer_aggressiveness') }}
inertia: {{ states('input_number.house_inertia') }}
target_temp: {{ states('input_number.pumpsteer_target_temp') }}
</code></pre>
<ol start="3">
<li><strong>Exportera konfiguration från UI</strong></li>
</ol>
<h3><strong>Efter Uppgradering</strong></h3>
<ol>
<li><strong>Kontrollera loggar</strong> för fel eller varningar</li>
<li><strong>Verifiera alla entities</strong> finns kvar</li>
<li><strong>Testa grundfunktionalitet</strong> i 24-48 timmar</li>
<li><strong>Återställ anpassade inställningar</strong> vid behov</li>
</ol>
<h3><strong>Rollback-procedur</strong></h3>
<pre><code class="language-bash"># Om problem uppstår
rm -rf custom_components/pumpsteer/
cp -r pumpsteer_backup_YYYYMMDD/ custom_components/pumpsteer/
# Starta om Home Assistant
</code></pre>
<hr>
<h2>🎓 Tips och Tricks</h2>
<h3><strong>Optimala Inställningar för Olika Scenarios</strong></h3>
<p><strong>Energioptimerat (spara pengar)</strong>:</p>
<ul>
<li>Aggressiveness: 4-5</li>
<li>Inertia: Enligt hus-typ</li>
<li>Holiday mode: Aktivt när borta</li>
</ul>
<p><strong>Komfortoptimerat (jämn temperatur)</strong>:</p>
<ul>
<li>Aggressiveness: 1-2</li>
<li>Inertia: Lägre än verkligt värde</li>
<li>Striktare temperature thresholds</li>
</ul>
<p><strong>Balanserat (rekommenderat)</strong>:</p>
<ul>
<li>Aggressiveness: 2-3</li>
<li>Inertia: Enligt verkligt hus-typ</li>
<li>Säsongsanpassning av parametrar</li>
</ul>
<h3><strong>Vanliga Misstag att Undvika</strong></h3>
<ol>
<li><strong>För hög aggressiveness</strong>: Kan orsaka komfortproblem</li>
<li><strong>Fel inertia-värde</strong>: Påverkar pre-boost timing negativt</li>
<li><strong>Glömma säsongsanpassning</strong>: Suboptimal prestanda</li>
<li><strong>Inte övervaka systemet</strong>: Missar optimeringsmöjligheter</li>
<li><strong>För snabba justeringar</strong>: Låt systemet stabiliseras mellan ändringar</li>
</ol>
<h3><strong>Community Resources</strong></h3>
<ul>
<li>GitHub Issues för bug reports och feature requests</li>
<li>Home Assistant Community Forum för diskussioner</li>
<li>Discord-kanal för real-time support</li>
<li>Wiki för senaste dokumentation och guider</li>
</ul>
<hr>
<p><em>Denna dokumentation uppdateras regelbundet. Kontrollera GitHub-repot för senaste versionen.</em></p></body></html># PumpSteer - Komplett Wiki Dokumentation

## 📚 Innehållsförteckning

1. [[Installation och Setup](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#installation-och-setup)](#installation-och-setup)
2. [[Konfiguration](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#konfiguration)](#konfiguration)
3. [[Förstå Systemet](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#f%C3%B6rst%C3%A5-systemet)](#förstå-systemet)
4. [[Troubleshooting](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#troubleshooting)](#troubleshooting)
5. [[Avancerad Konfiguration](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#avancerad-konfiguration)](#avancerad-konfiguration)
6. [[API och Automatisering](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#api-och-automatisering)](#api-och-automatisering)
7. [[Underhåll och Optimering](https://claude.ai/chat/6efc2f9a-881f-4cb5-9e7a-e60bd223c7c0#underh%C3%A5ll-och-optimering)](#underhåll-och-optimering)

---

# Installation och Setup

## 🎯 Förutsättningar

### **Nödvändiga Integrationer**
- **Nordpool** eller annan elpris-integration
- **Väderprognos** med timvis temperaturdata
- **Temperatur-sensorer** för inomhus och utomhus
- **Värmepump-integration** som accepterar utomhustemperatur

### **Rekommenderade Helper-entiteter**
Skapa dessa i Home Assistant före installation:

```yaml
# input_number helpers
input_number:
  pumpsteer_aggressiveness:
    name: "PumpSteer Aggressiveness"
    min: 0
    max: 5
    step: 0.1
    initial: 0.0
    icon: mdi:tune-vertical
  
  house_inertia:
    name: "House Inertia"
    min: 0.5
    max: 5.0
    step: 0.1
    initial: 1.0
    icon: mdi:home-thermometer
  
  pumpsteer_target_temp:
    name: "Target Temperature"
    min: 16
    max: 25
    step: 0.5
    initial: 21.0
    unit_of_measurement: "°C"
  
  pumpsteer_summer_threshold:
    name: "Summer Threshold"
    min: 10
    max: 25
    step: 0.5
    initial: 18.0
    unit_of_measurement: "°C"

# input_select helpers
input_select:
  pumpsteer_price_model:
    name: "Price Classification Model"
    options:
      - "hybrid"
      - "percentiles"
    initial: "hybrid"
    icon: mdi:chart-line

# Holiday mode helpers (valfritt)
input_boolean:
  pumpsteer_holiday_mode:
    name: "Holiday Mode"
    icon: mdi:airplane

input_datetime:
  pumpsteer_holiday_start:
    name: "Holiday Start"
    has_date: true
    has_time: true
  
  pumpsteer_holiday_end:
    name: "Holiday End"
    has_date: true
    has_time: true
```

## 📦 Installation

### **Via HACS (Rekommenderat)**
1. Öppna HACS i Home Assistant
2. Gå till "Integrations"
3. Klicka "Explore & Download Repositories"
4. Sök efter "PumpSteer"
5. Klicka "Download"
6. Starta om Home Assistant

### **Manuell Installation**
1. Ladda ner senaste release från GitHub
2. Extrahera till `custom_components/pumpsteer/`
3. Starta om Home Assistant

### **Initial Setup**
1. Gå till **Inställningar** → **Enheter & tjänster**
2. Klicka **"Lägg till integration"**
3. Sök efter **"PumpSteer"**
4. Följ setup-guiden

---

# Konfiguration

## ⚙️ Grundläggande Konfiguration

### **Obligatoriska Entiteter**
| Parameter | Beskrivning | Exempel |
|-----------|-------------|---------|
| **Indoor Temperature** | Inomhustemperatur sensor | `sensor.indoor_temperature` |
| **Outdoor Temperature** | Utomhustemperatur sensor | `sensor.outdoor_temperature` |
| **Electricity Price** | Elpris sensor (Nordpool) | `sensor.nordpool_kwh_se3_sek_3_10_025` |
| **Temperature Forecast** | Temperaturprognos (CSV) | `input_text.hourly_forecast_temperatures` |
| **Target Temperature** | Måltemperatur | `input_number.indoor_target_temperature` |
| **Summer Threshold** | Sommartröskel | `input_number.pumpsteer_summer_threshold` |

### **Temperaturprognos Setup**
För att aktivera pre-boost behöver du en automation som uppdaterar temperaturprognosen:

```yaml
automation:
  - alias: "Update Temperature Forecast for PumpSteer"
    trigger:
      - platform: time_pattern
        hours: "*"  # Varje timme
    action:
      - service: input_text.set_value
        target:
          entity_id: input_text.hourly_temperatures
        data:
          value: >
            {% set temps = [] %}
            {% for i in range(24) %}
              {% set temp = state_attr('weather.forecast', 'forecast')[i].temperature %}
              {% set temps = temps + [temp] %}
            {% endfor %}
            {{ temps | join(',') }}
```

## 🎛️ Avancerade Inställningar

### **Aggressiveness (0-5)**
Kontrollerar hur aggressivt systemet reagerar:
- **0**: Passthrough-läge (ingen påverkan)
- **1-2**: Mild påverkan på temperatur och priser
- **3-4**: Moderat påverkan, balanserar komfort och kostnad
- **5**: Maximal påverkan, prioriterar kostnad över komfort

### **House Inertia (0.5-5.0)**
Beskriver husets termiska tröghet:
- **0.5-1.0**: Lätt hus (snabb temperaturförändring)
- **1.5-2.5**: Standard hus (normal isolering)
- **3.0-4.0**: Trögt hus (betong, dålig isolering)
- **4.5-5.0**: Mycket trögt hus (bergvärme, massiva väggar)

---

# Förstå Systemet

## 🧠 Systemlogik

### **Driftslägen**
PumpSteer kan köra i flera lägen beroende på förhållanden:

| Läge | Trigger | Fake Temperature | Beskrivning |
|------|---------|------------------|-------------|
| **Passthrough** | Aggressiveness = 0 | = Utomhustemperatur | Ingen påverkan |
| **Summer Mode** | Utomhus > Summer threshold | = Utomhustemperatur | Ingen uppvärmning |
| **Heating** | Inomhus < Target - 0.5°C | Lägre än utomhus | Aktiverar uppvärmning |
| **Braking (Temp)** | Inomhus > Target + 0.5°C | Högre än utomhus | Minskar uppvärmning |
| **Braking (Price)** | Dyrt elpris | +22.5°C | Stoppar uppvärmning p.g.a. pris |
| **Pre-boost** | Kall+dyr period väntas | -15°C | Förvärmer innan dyr period |
| **Holiday** | Holiday mode aktiv | Enligt holiday temp | Sänkt temperatur |

### **Priskategorier**

#### **Hybrid-modell (Standard)**
Jämför med 72-timmars historiskt genomsnitt:
- **Very Cheap**: < 60% av genomsnitt
- **Cheap**: 60-90% av genomsnitt
- **Normal**: 90-115% av genomsnitt
- **Expensive**: 115-140% av genomsnitt
- **Very Expensive**: > 140% av genomsnitt

#### **Percentile-modell**
Baserat på dagens prisfördelning:
- **Very Cheap**: < 10:e percentilen
- **Cheap**: 10-30:e percentilen
- **Normal**: 30-85:e percentilen
- **Expensive**: 85-95:e percentilen
- **Very Expensive**: > 95:e percentilen

### **Pre-boost Algoritm**
1. **Analysera nästa 6 timmar** för temperatur och priser
2. **Identifiera peaks** som är både kalla och dyra
3. **Beräkna severity** baserat på temperaturfall och prisnivå
4. **Bestäm optimal timing** baserat på house inertia
5. **Aktivera pre-boost** inom optimal timing-fönster

## 📊 Sensor-attribut

PumpSteer-sensorn exponerar omfattande information:

### **Nya Template-sensorer**
Med package-filen får du också dessa praktiska sensorer:

```yaml
sensor.pumpsteer_status_summary          # Human-readable status med emojis
sensor.pumpsteer_operating_mode          # Driftsläge med ikoner
sensor.virtualoputdoortemp_tempdiff      # Temperaturjustering (fake - real)
sensor.pumpsteer_indoor_target_diff      # Avvikelse från måltemperatur
sensor.pumpsteer_price_category          # Priskategori (clean format)
sensor.pumpsteer_current_price_level     # Prisnivå som procent
sensor.pumpsteer_next_hour_prediction    # Nästa timmes pristrend
sensor.pumpsteer_efficiency_score        # Kombination av komfort och kostnad
sensor.pumpsteer_data_quality            # Indikator för datatillgänglighet
sensor.pumpsteer_is_preboosting          # Boolean för pre-boost status
sensor.pumpsteer_is_braking              # Boolean för broms-status
```

### **Huvudattribut**
```yaml
Mode: "heating"                    # Aktuellt driftsläge
Fake Outdoor Temperature: 15.2    # Virtuell utomhustemperatur
Price Category: "expensive (hybrid)" # Priskategori
Status: "OK"                       # Systemstatus
```

### **Temperaturdata**
```yaml
Indoor Temperature: 20.8          # Aktuell inomhustemperatur
Outdoor Temperature: 5.2          # Verklig utomhustemperatur  
Target Temperature: 21.0          # Måltemperatur
Temp Error (°C): -0.2            # Skillnad mot mål
Summer Threshold: 18.0            # Sommartröskel
To Summer Threshold (°C): 12.8    # Grader till sommarläge
```

### **Prisdata**
```yaml
Current Price: 1.245              # Aktuellt elpris (SEK/kWh)
Max Price: 2.891                  # Högsta pris idag
Price Factor (%): 43.1            # Aktuellt pris som % av max
Next 3 Hours Prices: [1.25, 1.89, 2.45] # Kommande priser
Saving Potential (SEK/kWh): 1.646 # Möjlig besparing vs. max pris
Price Categories All Hours: ["cheap", "normal", ...] # Alla kategorier
```

### **Systeminställningar**
```yaml
Aggressiveness: 2.0               # Aggressivitetsnivå
Inertia: 2.5                      # Husets tröghet
Braking Threshold (%): 80.0       # Priströskel för bromsning
Holiday Mode: false               # Semesterläge aktivt
Decision Reason: "heating - Triggered by temperature" # Beslutsorsak
```

---

# Troubleshooting

## 🚨 Vanliga Problem

### **Problem: Sensorn visar "unavailable"**

**Möjliga orsaker:**
- Någon obligatorisk entity saknas eller är otillgänglig
- Felaktig konfiguration av entities
- Integration ej korrekt installerad

**Lösning:**
1. Kontrollera att alla configurerade entities existerar:
```yaml
# Gå till Developer Tools > States och sök efter dina entities
sensor.indoor_temperature
sensor.outdoor_temperature  
sensor.nordpool_kwh_se3_sek_3_10_025
input_number.indoor_target_temperature
input_number.pumpsteer_summer_threshold
```

2. Kolla loggar för specifika felmeddelanden:
```yaml
# configuration.yaml
logger:
  logs:
    custom_components.pumpsteer: debug
```

3. Rekonfigurera integrationen:
   - Gå till **Inställningar** → **Enheter & tjänster**
   - Hitta PumpSteer och klicka **"Konfigurera"**
   - Uppdatera entity-referenser

### **Problem: Pre-boost aktiveras aldrig**

**Möjliga orsaker:**
- Temperaturprognos saknas eller är felaktig
- Timing-fönstret för smalt för din house inertia
- Aggressiveness för hög (gör systemet okänsligt för priser)

**Lösning:**
1. Kontrollera temperaturprognos:
```yaml
# Developer Tools > States
input_text.hourly_temperatures
# Bör innehålla: "5.2,4.8,3.1,2.5,1.8,0.9,..."
```

2. Aktivera debug-loggning och övervaka:
```
Pre-boost check: No cold+expensive hours found within forecast
Peak too far away: 4.5h > 3.0h (will check again later)
Peak too close: 0.5h < 1.5h (should have started earlier)
```

3. Justera timing-inställningar i `settings.py`:
```python
PREBOOST_MAX_ADVANCE_HOURS = 4.0  # Från 3.0
PREBOOST_MIN_ADVANCE_FACTOR = 0.3  # Från 0.5
```

### **Problem: Pre-boost aktiveras för ofta**

**Lösning:**
1. Öka aggressiveness i Home Assistant
2. Justera timing för smalare fönster:
```python
PREBOOST_MIN_ADVANCE_FACTOR = 0.8
PREBOOST_MAX_ADVANCE_FACTOR = 1.0
```

### **Problem: Systemet reagerar inte på prisförändringar**

**Kontrollera:**
1. Nordpool-integration fungerar:
```yaml
# Attributet 'today' eller 'raw_today' bör finnas
sensor.nordpool_kwh_se3_sek_3_10_025
```

2. Priskategorisering fungerar:
```yaml
# Sensor-attribut bör visa:
Price Categories All Hours: ["cheap", "normal", "expensive", ...]
```

3. Aggressiveness inte 0 (passthrough-läge)

### **Problem: Felaktiga temperaturvärden**

**Vanliga orsaker:**
- Sensor returnerar sträng istället för numeriskt värde
- Sensor i fel enhet (Fahrenheit istället för Celsius)
- Sensor tillfälligt otillgänglig

**Lösning:**
1. Validera sensor-värden:
```yaml
# Developer Tools > States
sensor.indoor_temperature: "20.5"  # ✅ Korrekt
sensor.indoor_temperature: "20.5°C" # ❌ Fel format
```

2. Skapa template sensor om nödvändigt:
```yaml
template:
  - sensor:
      - name: "Indoor Temperature Clean"
        unit_of_measurement: "°C"
        state: "{{ states('sensor.indoor_temperature') | float | round(1) }}"
```

### **Problem: Template-sensorer visas inte**

**Orsaker:**
- Package-fil ej korrekt installerad
- Home Assistant ej omstartad efter package-installation
- Template-fel i package-filen

**Lösning:**
1. Kontrollera package-installation:
```yaml
# Kontrollera att filen finns:
packages/pumpsteer.yaml

# Kontrollera configuration.yaml:
homeassistant:
  packages: !include_dir_named packages
```

2. Starta om Home Assistant helt
3. Kontrollera template-sensorer:
```yaml
# Developer Tools > States, sök efter:
sensor.pumpsteer_status_summary
sensor.virtualoputdoortemp_tempdiff
sensor.pumpsteer_efficiency_score
```

## 🔍 Debug-verktyg

### **Aktivera utökad loggning**
```yaml
# configuration.yaml
logger:
  default: info
  logs:
    custom_components.pumpsteer: debug
    custom_components.pumpsteer.sensor: debug
    custom_components.pumpsteer.pre_boost: debug
    custom_components.pumpsteer.electricity_price: debug
```

### **Använd Developer Tools**
1. **States-flik**: Kontrollera entity-värden och attribut
2. **Services-flik**: Testa automation-anrop
3. **Template-flik**: Testa template-logik för prognoser

### **Skapa test-automatisering**
```yaml
automation:
  - alias: "PumpSteer Debug Info"
    trigger:
      - platform: time_pattern
        minutes: "/15"  # Var 15:e minut
    action:
      - service: logbook.log
        data:
          name: "PumpSteer Debug"
          message: >
            Mode: {{ state_attr('sensor.pumpsteer', 'Mode') }},
            Price: {{ state_attr('sensor.pumpsteer', 'Current Price') }},
            Category: {{ state_attr('sensor.pumpsteer', 'Price Category') }},
            Fake Temp: {{ states('sensor.pumpsteer') }},
            Status: {{ states('sensor.pumpsteer_status_summary') }}
```

### **Använd nya template-sensorer för debugging**
```yaml
# Kontrollera dessa sensorer för snabb diagnos:
sensor.pumpsteer_data_quality           # Datakvalitet
sensor.pumpsteer_status_summary         # Läsbar status
sensor.pumpsteer_efficiency_score       # Prestanda-indikator
```

---

# Avancerad Konfiguration

## 🎯 Optimering för Olika Värmepumpar

### **Luft/Vatten-värmepumpar**
- **Högre aggressiveness** (3-4): Snabb respons på prisförändringar
- **Lägre inertia** (1.0-2.0): Snabbare temperaturförändring
- **Kortare pre-boost** timing för effektivitet

### **Bergvärme/Vatten-värmepumpar**
- **Lägre aggressiveness** (1-2): Jämnare drift
- **Högre inertia** (2.5-4.0): Långsammare temperaturförändring
- **Längre pre-boost** timing för optimal effekt

### **Hybridlösningar**
- **Medel aggressiveness** (2-3): Balansera olika värmekällor
- **Anpassad inertia** baserat på primär värmekälla
- **Seasonal adjustment** av parametrar

## ⚡ Dashboard Setup

### **Grundläggande Dashboard**
```yaml
type: entities
title: PumpSteer
entities:
  - entity: sensor.pumpsteer_status_summary
    name: Status
  - entity: sensor.pumpsteer_operating_mode
    name: Driftsläge
  - entity: sensor.pumpsteer
    name: Virtuell Utomhustemperatur
  - entity: sensor.virtualoputdoortemp_tempdiff
    name: Temperaturjustering
  - entity: sensor.pumpsteer_indoor_target_diff
    name: Måltemperatur-avvikelse
  - entity: sensor.pumpsteer_efficiency_score
    name: Effektivitet
  - entity: input_number.pumpsteer_aggressiveness
    name: Aggressiveness
  - entity: input_number.house_inertia
    name: Hus-tröghet
```

### **Avancerad Dashboard med Kontroller**
```yaml
type: vertical-stack
cards:
  - type: entities
    title: "Status & Kontroller"
    entities:
      - entity: sensor.pumpsteer_status_summary
      - entity: sensor.pumpsteer_efficiency_score
      - entity: input_number.pumpsteer_aggressiveness
      - entity: input_number.house_inertia
      - entity: input_number.indoor_target_temperature
      - entity: input_boolean.holiday_mode

  - type: history-graph
    title: "Temperaturer (24h)"
    hours_to_show: 24
    entities:
      - entity: sensor.pumpsteer
        name: "Virtuell utomhus"
      - entity: sensor.real_outdoor_temperature
        name: "Verklig utomhus"
```

## ⚡ Avancerade Automationer

### **Automatisk Säsongsanpassning**
```yaml
automation:
  - alias: "PumpSteer Seasonal Adjustment"
    trigger:
      - platform: numeric_state
        entity_id: sensor.outdoor_temperature
        below: 5
        for: "24:00:00"
    action:
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 3.0  # Mer aggressiv på vintern
      
  - alias: "PumpSteer Summer Mode"
    trigger:
      - platform: numeric_state
        entity_id: sensor.outdoor_temperature
        above: 15
        for: "48:00:00"
    action:
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 1.0  # Mindre aggressiv på sommaren
```

### **Smart Holiday Detection**
```yaml
automation:
  - alias: "Auto Holiday Mode"
    trigger:
      - platform: device_tracker
        entity_id: device_tracker.family_phones
        to: 'not_home'
        for: "02:00:00"
    condition:
      - condition: state
        entity_id: calendar.holidays
        state: 'on'
    action:
      - service: input_boolean.turn_on
        target:
          entity_id: input_boolean.pumpsteer_holiday_mode
```

### **Prisvarning och Notifieringar**
```yaml
automation:
  - alias: "Expensive Price Alert"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
        attribute: Price Category
    condition:
      - condition: template
        value_template: >
          {{ 'very_expensive' in trigger.to_state.attributes['Price Category'] }}
    action:
      - service: notify.mobile_app
        data:
          title: "Mycket dyrt elpris!"
          message: >
            PumpSteer har aktiverat prisbromsning. 
            Pris: {{ state_attr('sensor.pumpsteer', 'Current Price') }} SEK/kWh
```

## 🏠 Multi-zon Setup

För hus med flera värmezoner:

```yaml
# Separata PumpSteer-instanser för varje zon
# Zon 1: Huvudhus
sensor.pumpsteer_main_house
# Konfiguration med aggressiveness: 2.0, inertia: 2.5

# Zon 2: Annexbyggnad  
sensor.pumpsteer_annex
# Konfiguration med aggressiveness: 3.0, inertia: 1.5

# Samordning mellan zoner
automation:
  - alias: "Coordinate Multi-Zone Heating"
    trigger:
      - platform: state
        entity_id: 
          - sensor.pumpsteer_main_house
          - sensor.pumpsteer_annex
        attribute: Mode
    action:
      - service: script.coordinate_heating_zones
```

---

# API och Automatisering

## 🔌 Service Calls

### **Manuell Trigger av Pre-boost**
```yaml
# Forcera pre-boost (för testning)
service: pumpsteer.force_preboost
target:
  entity_id: sensor.pumpsteer
data:
  duration_hours: 2
  reason: "Manual trigger for testing"
```

### **Justera Inställningar via Automation**
```yaml
# Dynamisk justering baserat på elpris
service: input_number.set_value
target:
  entity_id: input_number.pumpsteer_aggressiveness
data:
  value: >
    {% set price = state_attr('sensor.pumpsteer', 'Current Price') | float %}
    {% if price > 3.0 %}
      4.0
    {% elif price > 2.0 %}
      3.0
    {% elif price > 1.0 %}
      2.0
    {% else %}
      1.0
    {% endif %}
```

## 📊 Integration med Andra System

### **InfluxDB/Grafana Dashboards**
```yaml
# Logga alla viktiga metriker
sensor:
  - platform: template
    sensors:
      pumpsteer_metrics:
        value_template: "{{ states('sensor.pumpsteer') }}"
        attributes:
          mode: "{{ state_attr('sensor.pumpsteer', 'Mode') }}"
          price_category: "{{ state_attr('sensor.pumpsteer', 'Price Category') }}"
          current_price: "{{ state_attr('sensor.pumpsteer', 'Current Price') }}"
          indoor_temp: "{{ state_attr('sensor.pumpsteer', 'Indoor Temperature') }}"
          outdoor_temp: "{{ state_attr('sensor.pumpsteer', 'Outdoor Temperature') }}"
          aggressiveness: "{{ state_attr('sensor.pumpsteer', 'Aggressiveness') }}"
```

### **Node-RED Integration**
```javascript
// Node-RED flow för avancerad logik
msg.payload = {
    mode: msg.payload.attributes.Mode,
    fake_temp: parseFloat(msg.payload.state),
    real_temp: msg.payload.attributes["Outdoor Temperature"],
    price: msg.payload.attributes["Current Price"],
    category: msg.payload.attributes["Price Category"]
};

// Skicka till värmepump-controller
return msg;
```

### **MQTT Integration**
```yaml
# Publicera PumpSteer-data till MQTT
automation:
  - alias: "Publish PumpSteer to MQTT"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    action:
      - service: mqtt.publish
        data:
          topic: "pumpsteer/status"
          payload: >
            {
              "fake_temperature": {{ states('sensor.pumpsteer') }},
              "mode": "{{ state_attr('sensor.pumpsteer', 'Mode') }}",
              "price_category": "{{ state_attr('sensor.pumpsteer', 'Price Category') }}",
              "timestamp": "{{ now().isoformat() }}"
            }
```

---

# Underhåll och Optimering

## 🔧 Regelbundet Underhåll

### **Veckovis Kontroll**
- [ ] Kontrollera att temperaturprognosen uppdateras korrekt
- [ ] Verifiera att elpris-data finns tillgänglig
- [ ] Granska loggar för fel eller varningar
- [ ] Kontrollera att alla helper-entiteter har rimliga värden

### **Månadsvis Optimering**
- [ ] Analysera PumpSteer-prestanda vs. värmepump-förbrukning
- [ ] Justera aggressiveness baserat på resultat
- [ ] Uppdatera seasonal settings vid behov
- [ ] Backup av konfiguration

### **Säsongsvis Justering**
- [ ] **Vinter**: Öka aggressiveness, justera pre-boost timing
- [ ] **Sommar**: Minska aggressiveness, fokus på comfort
- [ ] **Vår/Höst**: Balanserade inställningar

## 📈 Prestanda-analys

### **KPI:er att Övervaka**
```yaml
# Template sensors för analys
template:
  - sensor:
      - name: "PumpSteer Efficiency Score"
        state: >
          {% set comfort_score = 100 - (state_attr('sensor.pumpsteer', 'Temp Error (°C)') | abs * 10) %}
          {% set cost_score = state_attr('sensor.pumpsteer', 'Saving Potential (SEK/kWh)') * 20 %}
          {{ (comfort_score + cost_score) / 2 | round(1) }}
        unit_of_measurement: "%"
      
      - name: "Daily Cost Savings"
        state: >
          {% set savings = state_attr('sensor.pumpsteer', 'Saving Potential (SEK/kWh)') %}
          {% set consumption = states('sensor.heat_pump_power') | float / 1000 %}
          {{ (savings * consumption * 24) | round(2) }}
        unit_of_measurement: "SEK"
```

### **Långsiktig Trend-analys**
```yaml
# Utility meters för historisk data
utility_meter:
  pumpsteer_monthly_savings:
    source: sensor.daily_cost_savings
    cycle: monthly
  
  pumpsteer_monthly_comfort:
    source: sensor.pumpsteer_efficiency_score
    cycle: monthly
```

## 🆙 Uppgraderingsguide

### **Innan Uppgradering**
1. **Backup konfiguration**:
```bash
cp -r custom_components/pumpsteer/ pumpsteer_backup_$(date +%Y%m%d)/
```

2. **Dokumentera nuvarande inställningar**:
```yaml
# Spara aktuella värden
aggressiveness: {{ states('input_number.pumpsteer_aggressiveness') }}
inertia: {{ states('input_number.house_inertia') }}
target_temp: {{ states('input_number.pumpsteer_target_temp') }}
```

3. **Exportera konfiguration från UI**

### **Efter Uppgradering**
1. **Kontrollera loggar** för fel eller varningar
2. **Verifiera alla entities** finns kvar
3. **Testa grundfunktionalitet** i 24-48 timmar
4. **Återställ anpassade inställningar** vid behov

### **Rollback-procedur**
```bash
# Om problem uppstår
rm -rf custom_components/pumpsteer/
cp -r pumpsteer_backup_YYYYMMDD/ custom_components/pumpsteer/
# Starta om Home Assistant
```

---

## 🎓 Tips och Tricks

### **Optimala Inställningar för Olika Scenarios**

**Energioptimerat (spara pengar)**:
- Aggressiveness: 4-5
- Inertia: Enligt hus-typ
- Holiday mode: Aktivt när borta

**Komfortoptimerat (jämn temperatur)**:
- Aggressiveness: 1-2
- Inertia: Lägre än verkligt värde
- Striktare temperature thresholds

**Balanserat (rekommenderat)**:
- Aggressiveness: 2-3
- Inertia: Enligt verkligt hus-typ
- Säsongsanpassning av parametrar

### **Vanliga Misstag att Undvika**
1. **För hög aggressiveness**: Kan orsaka komfortproblem
2. **Fel inertia-värde**: Påverkar pre-boost timing negativt
3. **Glömma säsongsanpassning**: Suboptimal prestanda
4. **Inte övervaka systemet**: Missar optimeringsmöjligheter
5. **För snabba justeringar**: Låt systemet stabiliseras mellan ändringar

### **Community Resources**
- GitHub Issues för bug reports och feature requests
- Home Assistant Community Forum för diskussioner
- Discord-kanal för real-time support
- Wiki för senaste dokumentation och guider

---

*Denna dokumentation uppdateras regelbundet. Kontrollera GitHub-repot för senaste versionen.*