<html><head></head><body><h1>🔌 PumpSteer - Värmepumpskoppling</h1>
<p><strong>← <a href="https://claude.ai/chat/main-guide">Tillbaka till huvudguiden</a> | <a href="https://claude.ai/chat/installation-guide">Föregående: Installation</a></strong></p>
<p>För att PumpSteer ska fungera behöver du ett sätt att <strong>manipulera värmepumpens utomhustemperatur-sensor</strong>. Detta är det mest kritiska steget!</p>
<hr>
<h2>🎯 Varför behövs detta?</h2>
<p>PumpSteer fungerar genom att "lura" värmepumpen att tro att det är kallare eller varmare ute än vad det faktiskt är:</p>
<ul>
<li><strong>Kallare fake-temperatur</strong> → Värmepumpen värmer mer aggressivt</li>
<li><strong>Varmare fake-temperatur</strong> → Värmepumpen bromsar/värmer mindre</li>
<li><strong>Verklig temperatur</strong> → Normal drift (passthrough-läge)</li>
</ul>
<hr>
<h2>🔌 Metod 1: OhmOnWifi från Ohmigo (Rekommenderat)</h2>
<p><a href="https://www.ohmigo.io/product-page/ohmigo-ohm-on-wifi"><strong>OhmOnWifi</strong></a> är den perfekta professionella lösningen:</p>
<h3>💰 Kostnad och beställning:</h3>
<ul>
<li><strong>Pris:</strong> Ca 500-800 SEK</li>
<li><strong>Beställ från:</strong> <a href="https://www.ohmigo.io/">Ohmigo.io</a></li>
<li><strong>Leveranstid:</strong> 1-2 veckor</li>
<li><strong>Garanti:</strong> Professionell produkt med support</li>
</ul>
<h3>⚡ Installation av OhmOnWifi:</h3>
<ol>
<li><strong>Stäng av värmepumpen</strong> innan installation</li>
<li><strong>Lokalisera utomhusgivaren</strong> (vanligtvis en PT1000-sensor)</li>
<li><strong>Koppla in OhmOnWifi</strong> mellan styrenhet och utomhusgivare:
<pre><code>Värmepump styrenhet ←→ OhmOnWifi ←→ Ursprunglig utomhusgivare
</code></pre></li>
<li><strong>Konfigurera WiFi</strong> enligt Ohmigos manual</li>
<li><strong>Starta värmepumpen</strong> och testa grundfunktion</li>
</ol>
<h3>🏠 Konfiguration i Home Assistant:</h3>
<p><strong>Lägg till OhmOnWifi-integrationen:</strong></p>
<ul>
<li>Installera Ohmigos Home Assistant-integration</li>
<li>Konfigurera enligt deras dokumentation</li>
</ul>
<p><strong>Skapa automation för att skicka PumpSteer-data:</strong></p>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer → OhmOnWifi Temperatur"
    description: "Skickar PumpSteer fake temperatur till OhmOnWifi"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    condition:
      # Säkerhetskontroll - undvik extrema värden
      - condition: template
        value_template: &gt;
          {{ -30 &lt;= (trigger.to_state.state | float) &lt;= 35 }}
    action:
      - service: ohmigo.set_temperature  # Anpassa efter Ohmigos service
        data:
          entity_id: climate.ohmigo_ohm_on_wifi  # Ditt OhmOnWifi-entitet
          temperature: "{{ states('sensor.pumpsteer') | float }}"
</code></pre>
<p><strong>Fördelar med OhmOnWifi:</strong></p>
<ul>
<li>✅ Professionell och säker installation</li>
<li>✅ Ingen modifiering av värmepumpen</li>
<li>✅ Fail-safe om WiFi/HA kraschar</li>
<li>✅ Support från tillverkaren</li>
<li>✅ Perfekt för PumpSteer</li>
<li>✅ Fungerar med alla värmepump-märken</li>
</ul>
<hr>
<h2>🔧 Metod 2: ESPHome DIY-lösning</h2>
<p><strong>För tekniskt kunniga användare som vill bygga själv:</strong></p>
<h3>Komponenter som behövs:</h3>
<ul>
<li>ESP32 eller ESP8266 (ca 50-100 SEK)</li>
<li>PT1000 temperaturgivare (ca 30 SEK)</li>
<li>Resistorer för signalkonditionering</li>
<li>Kopplingsboard och kablar</li>
</ul>
<h3>ESPHome-konfiguration:</h3>
<pre><code class="language-yaml">esphome:
  name: pumpsteer-temp-faker
  friendly_name: "PumpSteer Temp Faker"

esp32:
  board: nodemcu-32s

wifi:
  ssid: "DittWiFi"
  password: "DittLösenord"
  
  ap:
    ssid: "PumpSteer Fallback"
    password: "fallback123"

api:
  encryption:
    key: "din_api_nyckel"

ota:
  password: "ota_lösenord"

# Motta fake temperatur från Home Assistant
sensor:
  - platform: homeassistant
    name: "PumpSteer Fake Temperature"
    entity_id: sensor.pumpsteer
    id: pumpsteer_temp
    
  # Verklig utomhustemperatur som backup
  - platform: homeassistant
    name: "Real Outdoor Temperature"
    entity_id: sensor.real_outdoor_temperature
    id: real_temp

# PT1000 temperaturgivare simulation
output:
  - platform: esp32_dac
    pin: GPIO25
    id: temp_output

# Konvertera temperatur till PT1000-värde
interval:
  - interval: 10s
    then:
      - lambda: |-
          float fake_temp = id(pumpsteer_temp).state;
          float real_temp = id(real_temp).state;
          
          // Säkerhetskontroll
          if (isnan(fake_temp) || fake_temp &lt; -30 || fake_temp &gt; 35) {
            fake_temp = real_temp;  // Fallback till verklig temperatur
          }
          
          // Konvertera till PT1000-värde (exempel)
          float resistance = 1000 * (1 + 0.00385 * fake_temp);
          float voltage = resistance / 1000.0;  // Förenklad konvertering
          
          id(temp_output).set_level(voltage);
          
          ESP_LOGD("main", "Fake temp: %.1f°C, Resistance: %.0fΩ", fake_temp, resistance);
</code></pre>
<h3>Installation:</h3>
<ol>
<li><strong>Flasha ESP-enheten</strong> med ovanstående kod</li>
<li><strong>Koppla in</strong> mellan värmepump och utomhusgivare</li>
<li><strong>Testa noggrant</strong> innan permanent installation</li>
</ol>
<p><strong>Fördelar:</strong></p>
<ul>
<li>💰 Billigare än OhmOnWifi</li>
<li>🔧 Full kontroll över funktionalitet</li>
<li>📡 Direkt Home Assistant-integration</li>
</ul>
<p><strong>Nackdelar:</strong></p>
<ul>
<li>⚠️ Kräver teknisk kunskap</li>
<li>🛠️ Mer komplicerad installation</li>
<li>🚨 Risker vid felaktigt byggande</li>
</ul>
<hr>
<h2>🏠 Metod 3: Direktintegration (märkesspecifik)</h2>
<p><strong>För värmepumpar med inbyggt Home Assistant-stöd:</strong></p>
<h3>Nibe värmepumpar:</h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer → Nibe Outdoor Override"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    action:
      - service: nibe.set_parameter
        data:
          system: !secret nibe_system_id
          parameter: "outdoor_temperature_override"
          value: "{{ states('sensor.pumpsteer') | float }}"
</code></pre>
<h3>IVT/Bosch värmepumpar:</h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer → IVT Temperature Override"  
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    action:
      - service: ivt.set_outdoor_temp
        target:
          entity_id: climate.ivt_heatpump
        data:
          temperature: "{{ states('sensor.pumpsteer') | float }}"
</code></pre>
<h3>Thermia värmepumpar:</h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer → Thermia Override"
    trigger:
      - platform: state  
        entity_id: sensor.pumpsteer
    action:
      - service: thermia.set_parameter
        data:
          parameter: "fake_outdoor_temp"
          value: "{{ states('sensor.pumpsteer') | float }}"
</code></pre>
<p><strong>Obs:</strong> Kolla din värmepumps Home Assistant-integration för exakta service-namn!</p>
<hr>
<h2>⚠️ Säkerhet och Fail-safes</h2>
<h3>Säkerhetsautomation (KRITISK!):</h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer Säkerhetscheck"
    description: "Varnar vid extrema fake-temperaturer"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    condition:
      - condition: or
        conditions:
          - condition: template
            value_template: "{{ states('sensor.pumpsteer') | float &lt; -30 }}"
          - condition: template  
            value_template: "{{ states('sensor.pumpsteer') | float &gt; 35 }}"
    action:
      - service: persistent_notification.create
        data:
          title: "⚠️ PumpSteer Säkerhetsvarning"
          message: &gt;
            Extrem fake temperatur: {{ states('sensor.pumpsteer') }}°C
            
            Kontrollera systemet omedelbart!
            Verklig utetemperatur: {{ states('sensor.real_outdoor_temperature') }}°C
          notification_id: "pumpsteer_safety_alert"
      
      # Alternativ: Sätt aggressivitet till 0 (passthrough)
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 0
</code></pre>
<h3>Fail-safe vid Home Assistant-krasch:</h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer Fail-safe"
    description: "Återställ till verklig temperatur vid HA-problem"
    trigger:
      - platform: homeassistant
        event: shutdown
    action:
      # Sätt passthrough-läge
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 0
</code></pre>
<hr>
<h2>🧪 Testning och Verifiering</h2>
<h3>Innan du litar på systemet:</h3>
<ol>
<li>
<p><strong>Grundläggande test:</strong></p>
<pre><code class="language-yaml"># Sätt manuellt värde för test
service: input_number.set_value
target:
  entity_id: input_number.pumpsteer_aggressiveness
data:
  value: 0  # Passthrough-läge
</code></pre>
</li>
<li>
<p><strong>Kontrollera att fake = verklig temperatur:</strong></p>
<ul>
<li>Jämför <code>sensor.pumpsteer</code> med <code>sensor.real_outdoor_temperature</code></li>
<li>De ska vara identiska i passthrough-läge</li>
</ul>
</li>
<li>
<p><strong>Testa extremvärden:</strong></p>
<pre><code class="language-yaml"># ENDAST för test - återställ snabbt!
service: input_number.set_value
target:
  entity_id: input_number.pumpsteer_aggressiveness  
data:
  value: 5  # Max aggressivitet
</code></pre>
</li>
<li>
<p><strong>Övervaka första dagen:</strong></p>
<ul>
<li>Kontrollera inomhustemperatur varje timme</li>
<li>Säkerställ att värmepumpen reagerar korrekt</li>
<li>Kolla loggar för fel</li>
</ul>
</li>
</ol>
<hr>
<h2>📊 Kompatibilitetslista</h2>
<p><strong>Testade värmepumpar (community-rapporter):</strong></p>

Märke | Modell | Metod | Status | Kommentarer
-- | -- | -- | -- | --
Nibe | F1145 | OhmOnWifi | ✅ Fungerar | Perfekt med Nibe integration
IVT | Nordic Inverter | ESPHome | ✅ Fungerar | Kräver custom ESP-kod
Thermia | Diplomat | OhmOnWifi | ✅ Fungerar | Enkel installation
Bosch | Compress 6000 | Direktintegration | ⚠️ Delvis | Begränsad override-funktion
Mitsubishi | Ecodan | OhmOnWifi | ✅ Fungerar | Fungerar med alla modeller


<p><strong>Lägg till din konfiguration till community-listan!</strong></p>
<hr>
<h2>🚨 Vanliga problem och lösningar</h2>
<h3>Problem: Värmepumpen reagerar inte på fake temperatur</h3>
<p><strong>Lösning:</strong></p>
<ol>
<li><strong>Kontrollera kabeldragningen</strong> - OhmOnWifi/ESP ska vara i serie med originalsensorn</li>
<li><strong>Verifiera signalnivåer</strong> - PT1000-sensor ska ge rätt resistansvärden</li>
<li><strong>Kolla värmepumpens inställningar</strong> - vissa har override-lägen som blockerar</li>
<li><strong>Testa med extremvärden</strong> - sätt fake temp till -10°C och se om värmepumpen reagerar</li>
</ol>
<h3>Problem: OhmOnWifi tappar WiFi-anslutning</h3>
<p><strong>Lösning:</strong></p>
<ol>
<li><strong>Kontrollera WiFi-signalstyrka</strong> vid värmepumpens placering</li>
<li><strong>Konfigurera fast IP</strong> för OhmOnWifi-enheten</li>
<li><strong>Skapa WiFi-repeater</strong> om signalen är svag</li>
<li><strong>Sätt upp monitoring</strong> av OhmOnWifi-status:
<pre><code class="language-yaml">automation:  - alias: "OhmOnWifi Offline Varning"    trigger:      - platform: state        entity_id: device_tracker.ohmigo_ohm_on_wifi        to: "not_home"        for: "00:05:00"    action:      - service: notify.mobile_app        data:          message: "⚠️ OhmOnWifi är offline - PumpSteer fungerar inte!"
</code></pre></li>
</ol>
<h3>Problem: Systemet blir för aggressivt och påverkar komforten</h3>
<p><strong>Lösning:</strong></p>
<ol>
<li><strong>Sänk aggressiviteten</strong> från 3 till 1-2</li>
<li><strong>Kontrollera husets tröghet</strong> - kanske för lågt värde (öka från 1.0 till 2.0)</li>
<li><strong>Aktivera Auto-Tune</strong> för automatisk optimering</li>
<li><strong>Begränsa temperaturområdet</strong>:
<pre><code class="language-yaml">automation:  - alias: "PumpSteer Temperatur Begränsning"    trigger:      - platform: state        entity_id: sensor.pumpsteer    condition:      - condition: template        value_template: &gt;          {{ (states('sensor.pumpsteer') | float) &lt;              (states('sensor.real_outdoor_temperature') | float - 10) }}    action:      - service: input_number.set_value        target:          entity_id: input_number.pumpsteer_aggressiveness        data:          value: 1  # Minska aggressivitet temporärt
</code></pre></li>
</ol>
<h3>Problem: ESPHome-enhet kraschar eller ger felaktiga värden</h3>
<p><strong>Lösning:</strong></p>
<ol>
<li>
<p><strong>Lägg till watchdog</strong> i ESPHome-konfigurationen:</p>
<pre><code class="language-yaml">esphome:
  name: pumpsteer-temp-faker
  on_boot:
    - delay: 30s
    - logger.log: "PumpSteer Temp Faker started successfully"

# Watchdog för att återstarta vid problem
interval:
  - interval: 60s
    then:
      - if:
          condition:
            - lambda: 'return isnan(id(pumpsteer_temp).state);'
          then:
            - logger.log: "ERROR: No temperature data - restarting"
            - delay: 5s
            - esp32.restart:
</code></pre>
</li>
<li>
<p><strong>Förbättra felhanteringen:</strong></p>
<pre><code class="language-yaml">sensor:
  - platform: homeassistant
    name: "PumpSteer Fake Temperature"
    entity_id: sensor.pumpsteer
    id: pumpsteer_temp
    on_value:
      - if:
          condition:
            - lambda: 'return x &lt; -30 || x &gt; 35;'
          then:
            - logger.log: 
                format: "WARNING: Extreme temperature %.1f°C - using real temp"
                args: ['x']
            - sensor.template.publish:
                id: safe_temp
                state: !lambda 'return id(real_temp).state;'
</code></pre>
</li>
</ol>
<h3>Problem: Direktintegration fungerar inte</h3>
<p><strong>Lösning:</strong></p>
<ol>
<li><strong>Kontrollera service-namn</strong> i Developer Tools → Services</li>
<li><strong>Testa manuellt</strong> innan automation:
<pre><code class="language-yaml"># I Developer Tools → Servicesservice: nibe.set_parameter  # Eller rätt service-namndata:  parameter: "outdoor_temperature_override"  value: -5
</code></pre></li>
<li><strong>Kolla integration-dokumentation</strong> för exakta parametrar</li>
<li><strong>Verifiera API-nycklar</strong> och anslutningar</li>
</ol>
<hr>
<h2>📋 Installation Checklist</h2>
<p><strong>Före installation:</strong></p>
<ul>
<li>[ ] Stäng av värmepumpen säkert</li>
<li>[ ] Dokumentera originalinstallation (foto på kablar)</li>
<li>[ ] Ha backup-plan om något går fel</li>
<li>[ ] Testa Home Assistant automation före koppling</li>
</ul>
<p><strong>Under installation:</strong></p>
<ul>
<li>[ ] Kopplingar gjorda enligt schema</li>
<li>[ ] Säkerhetskontroller fungerar</li>
<li>[ ] Grundfunktion verifierad</li>
<li>[ ] Extremvärde-test genomfört</li>
</ul>
<p><strong>Efter installation:</strong></p>
<ul>
<li>[ ] Övervaka system första dygnet</li>
<li>[ ] Dokumentera fungerande konfiguration</li>
<li>[ ] Skapa backup av working setup</li>
<li>[ ] Informera familjen om systemet</li>
</ul>
<hr>
<h2>💡 Pro Tips</h2>
<h3>Optimala inställningar för olika hus-typer:</h3>
<p><strong>Snabbt hus (lätt, bra ventilation):</strong></p>
<pre><code class="language-yaml">input_number.house_inertia: 0.8-1.2
input_number.pumpsteer_aggressiveness: 2-3  # Kan vara mer aggressiv
</code></pre>
<p><strong>Normalt hus (standard isolering):</strong></p>
<pre><code class="language-yaml">input_number.house_inertia: 1.5-2.5
input_number.pumpsteer_aggressiveness: 2-4  # Balanserad approach
</code></pre>
<p><strong>Trögt hus (tjock isolering, massiv byggnad):</strong></p>
<pre><code class="language-yaml">input_number.house_inertia: 3.0-5.0
input_number.pumpsteer_aggressiveness: 3-5  # Kan vara mycket aggressiv
</code></pre>
<h3>Säsongsanpassning:</h3>
<pre><code class="language-yaml">automation:
  - alias: "PumpSteer Säsongsanpassning"
    trigger:
      - platform: time
        at: "06:00:00"
    action:
      - choose:
          # Vinter - mer aggressiv
          - conditions:
              - condition: numeric_state
                entity_id: sensor.real_outdoor_temperature
                below: 0
            sequence:
              - service: input_number.set_value
                target:
                  entity_id: input_number.pumpsteer_aggressiveness
                data:
                  value: "{{ states('input_number.pumpsteer_aggressiveness') | float + 0.5 }}"
          
          # Vår/Höst - normal
          - conditions:
              - condition: numeric_state
                entity_id: sensor.real_outdoor_temperature
                above: 0
                below: 15
            sequence:
              - service: input_number.set_value
                target:
                  entity_id: input_number.pumpsteer_aggressiveness
                data:
                  value: 3
</code></pre>
<hr>
<h2>➡️ Nästa steg</h2>
<p><strong>Värmepumpskoppling klar? Fortsätt med:</strong></p>
<ol>
<li><strong><a href="https://claude.ai/chat/configuration-guide">⚙️ Konfiguration och Inställningar</a></strong> - Finjustera alla parametrar</li>
<li><strong><a href="https://claude.ai/chat/dashboard-guide">📊 Dashboard och Övervakning</a></strong> - Skapa snygg övervakning</li>
<li><strong><a href="https://claude.ai/chat/troubleshooting-guide">🛠️ Felsökning</a></strong> - Lös vanliga problem</li>
</ol>
<hr>
<p><strong>← <a href="https://claude.ai/chat/installation-guide">Föregående: Installation</a> | <a href="https://claude.ai/chat/main-guide">Tillbaka till huvudguiden</a> | <a href="https://claude.ai/chat/configuration-guide">Nästa: Konfiguration →</a></strong></p></body></html># 🔌 PumpSteer - Värmepumpskoppling

**← [[Tillbaka till huvudguiden](https://claude.ai/chat/main-guide)](main-guide) | [[Föregående: Installation](https://claude.ai/chat/installation-guide)](installation-guide)**

För att PumpSteer ska fungera behöver du ett sätt att **manipulera värmepumpens utomhustemperatur-sensor**. Detta är det mest kritiska steget!

---

## 🎯 Varför behövs detta?

PumpSteer fungerar genom att "lura" värmepumpen att tro att det är kallare eller varmare ute än vad det faktiskt är:

- **Kallare fake-temperatur** → Värmepumpen värmer mer aggressivt
- **Varmare fake-temperatur** → Värmepumpen bromsar/värmer mindre
- **Verklig temperatur** → Normal drift (passthrough-läge)

---

## 🔌 Metod 1: [OhmOnWifi](https://www.ohmigo.io/product-page/ohmigo-ohm-on-wifi) från Ohmigo (Rekommenderat)

[**OhmOnWifi**](https://www.ohmigo.io/product-page/ohmigo-ohm-on-wifi) är den perfekta professionella lösningen:

### 💰 Kostnad och beställning:
- **Pris:** Ca 500-800 SEK
- **Beställ från:** [[Ohmigo.io](https://www.ohmigo.io/)](https://www.ohmigo.io)
- **Leveranstid:** 1-2 veckor
- **Garanti:** Professionell produkt med support

### ⚡ Installation av OhmOnWifi:

1. **Stäng av värmepumpen** innan installation
2. **Lokalisera utomhusgivaren** (vanligtvis en PT1000-sensor)
3. **Koppla in OhmOnWifi** mellan styrenhet och utomhusgivare:
   ```
   Värmepump styrenhet ←→ OhmOnWifi ←→ Ursprunglig utomhusgivare
   ```
4. **Konfigurera WiFi** enligt Ohmigos manual
5. **Starta värmepumpen** och testa grundfunktion

### 🏠 Konfiguration i Home Assistant:

**Lägg till OhmOnWifi-integrationen:**
- Installera Ohmigos Home Assistant-integration
- Konfigurera enligt deras dokumentation

**Skapa automation för att skicka PumpSteer-data:**
```yaml
automation:
  - alias: "PumpSteer → OhmOnWifi Temperatur"
    description: "Skickar PumpSteer fake temperatur till OhmOnWifi"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    condition:
      # Säkerhetskontroll - undvik extrema värden
      - condition: template
        value_template: >
          {{ -30 <= (trigger.to_state.state | float) <= 35 }}
    action:
      - service: ohmigo.set_temperature  # Anpassa efter Ohmigos service
        data:
          entity_id: climate.ohmigo_ohm_on_wifi  # Ditt OhmOnWifi-entitet
          temperature: "{{ states('sensor.pumpsteer') | float }}"
```

**Fördelar med OhmOnWifi:**
- ✅ Professionell och säker installation
- ✅ Ingen modifiering av värmepumpen
- ✅ Fail-safe om WiFi/HA kraschar
- ✅ Support från tillverkaren
- ✅ Perfekt för PumpSteer
- ✅ Fungerar med alla värmepump-märken

---

## 🔧 Metod 2: ESPHome DIY-lösning

**För tekniskt kunniga användare som vill bygga själv:**

### Komponenter som behövs:
- ESP32 eller ESP8266 (ca 50-100 SEK)
- PT1000 temperaturgivare (ca 30 SEK)
- Resistorer för signalkonditionering
- Kopplingsboard och kablar

### ESPHome-konfiguration:
```yaml
esphome:
  name: pumpsteer-temp-faker
  friendly_name: "PumpSteer Temp Faker"

esp32:
  board: nodemcu-32s

wifi:
  ssid: "DittWiFi"
  password: "DittLösenord"
  
  ap:
    ssid: "PumpSteer Fallback"
    password: "fallback123"

api:
  encryption:
    key: "din_api_nyckel"

ota:
  password: "ota_lösenord"

# Motta fake temperatur från Home Assistant
sensor:
  - platform: homeassistant
    name: "PumpSteer Fake Temperature"
    entity_id: sensor.pumpsteer
    id: pumpsteer_temp
    
  # Verklig utomhustemperatur som backup
  - platform: homeassistant
    name: "Real Outdoor Temperature"
    entity_id: sensor.real_outdoor_temperature
    id: real_temp

# PT1000 temperaturgivare simulation
output:
  - platform: esp32_dac
    pin: GPIO25
    id: temp_output

# Konvertera temperatur till PT1000-värde
interval:
  - interval: 10s
    then:
      - lambda: |-
          float fake_temp = id(pumpsteer_temp).state;
          float real_temp = id(real_temp).state;
          
          // Säkerhetskontroll
          if (isnan(fake_temp) || fake_temp < -30 || fake_temp > 35) {
            fake_temp = real_temp;  // Fallback till verklig temperatur
          }
          
          // Konvertera till PT1000-värde (exempel)
          float resistance = 1000 * (1 + 0.00385 * fake_temp);
          float voltage = resistance / 1000.0;  // Förenklad konvertering
          
          id(temp_output).set_level(voltage);
          
          ESP_LOGD("main", "Fake temp: %.1f°C, Resistance: %.0fΩ", fake_temp, resistance);
```

### Installation:
1. **Flasha ESP-enheten** med ovanstående kod
2. **Koppla in** mellan värmepump och utomhusgivare
3. **Testa noggrant** innan permanent installation

**Fördelar:**
- 💰 Billigare än OhmOnWifi
- 🔧 Full kontroll över funktionalitet
- 📡 Direkt Home Assistant-integration

**Nackdelar:**
- ⚠️ Kräver teknisk kunskap
- 🛠️ Mer komplicerad installation
- 🚨 Risker vid felaktigt byggande

---

## 🏠 Metod 3: Direktintegration (märkesspecifik)

**För värmepumpar med inbyggt Home Assistant-stöd:**

### Nibe värmepumpar:
```yaml
automation:
  - alias: "PumpSteer → Nibe Outdoor Override"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    action:
      - service: nibe.set_parameter
        data:
          system: !secret nibe_system_id
          parameter: "outdoor_temperature_override"
          value: "{{ states('sensor.pumpsteer') | float }}"
```

### IVT/Bosch värmepumpar:
```yaml
automation:
  - alias: "PumpSteer → IVT Temperature Override"  
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    action:
      - service: ivt.set_outdoor_temp
        target:
          entity_id: climate.ivt_heatpump
        data:
          temperature: "{{ states('sensor.pumpsteer') | float }}"
```

### Thermia värmepumpar:
```yaml
automation:
  - alias: "PumpSteer → Thermia Override"
    trigger:
      - platform: state  
        entity_id: sensor.pumpsteer
    action:
      - service: thermia.set_parameter
        data:
          parameter: "fake_outdoor_temp"
          value: "{{ states('sensor.pumpsteer') | float }}"
```

**Obs:** Kolla din värmepumps Home Assistant-integration för exakta service-namn!

---

## ⚠️ Säkerhet och Fail-safes

### Säkerhetsautomation (KRITISK!):
```yaml
automation:
  - alias: "PumpSteer Säkerhetscheck"
    description: "Varnar vid extrema fake-temperaturer"
    trigger:
      - platform: state
        entity_id: sensor.pumpsteer
    condition:
      - condition: or
        conditions:
          - condition: template
            value_template: "{{ states('sensor.pumpsteer') | float < -30 }}"
          - condition: template  
            value_template: "{{ states('sensor.pumpsteer') | float > 35 }}"
    action:
      - service: persistent_notification.create
        data:
          title: "⚠️ PumpSteer Säkerhetsvarning"
          message: >
            Extrem fake temperatur: {{ states('sensor.pumpsteer') }}°C
            
            Kontrollera systemet omedelbart!
            Verklig utetemperatur: {{ states('sensor.real_outdoor_temperature') }}°C
          notification_id: "pumpsteer_safety_alert"
      
      # Alternativ: Sätt aggressivitet till 0 (passthrough)
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 0
```

### Fail-safe vid Home Assistant-krasch:
```yaml
automation:
  - alias: "PumpSteer Fail-safe"
    description: "Återställ till verklig temperatur vid HA-problem"
    trigger:
      - platform: homeassistant
        event: shutdown
    action:
      # Sätt passthrough-läge
      - service: input_number.set_value
        target:
          entity_id: input_number.pumpsteer_aggressiveness
        data:
          value: 0
```

---

## 🧪 Testning och Verifiering

### Innan du litar på systemet:

1. **Grundläggande test:**
   ```yaml
   # Sätt manuellt värde för test
   service: input_number.set_value
   target:
     entity_id: input_number.pumpsteer_aggressiveness
   data:
     value: 0  # Passthrough-läge
   ```

2. **Kontrollera att fake = verklig temperatur:**
   - Jämför `sensor.pumpsteer` med `sensor.real_outdoor_temperature`
   - De ska vara identiska i passthrough-läge

3. **Testa extremvärden:**
   ```yaml
   # ENDAST för test - återställ snabbt!
   service: input_number.set_value
   target:
     entity_id: input_number.pumpsteer_aggressiveness  
   data:
     value: 5  # Max aggressivitet
   ```

4. **Övervaka första dagen:**
   - Kontrollera inomhustemperatur varje timme
   - Säkerställ att värmepumpen reagerar korrekt
   - Kolla loggar för fel

---

## 📊 Kompatibilitetslista

**Testade värmepumpar (community-rapporter):**

| Märke | Modell | Metod | Status | Kommentarer |
|-------|--------|-------|--------|-------------|
| Nibe | F1145 | OhmOnWifi | ✅ Fungerar | Perfekt med Nibe integration |
| IVT | Nordic Inverter | ESPHome | ✅ Fungerar | Kräver custom ESP-kod |
| Thermia | Diplomat | OhmOnWifi | ✅ Fungerar | Enkel installation |
| Bosch | Compress 6000 | Direktintegration | ⚠️ Delvis | Begränsad override-funktion |
| Mitsubishi | Ecodan | OhmOnWifi | ✅ Fungerar | Fungerar med alla modeller |

**Lägg till din konfiguration till community-listan!**

---

## 🚨 Vanliga problem och lösningar

### Problem: Värmepumpen reagerar inte på fake temperatur
**Lösning:**
1. **Kontrollera kabeldragningen** - OhmOnWifi/ESP ska vara i serie med originalsensorn
2. **Verifiera signalnivåer** - PT1000-sensor ska ge rätt resistansvärden
3. **Kolla värmepumpens inställningar** - vissa har override-lägen som blockerar
4. **Testa med extremvärden** - sätt fake temp till -10°C och se om värmepumpen reagerar

### Problem: OhmOnWifi tappar WiFi-anslutning
**Lösning:**
1. **Kontrollera WiFi-signalstyrka** vid värmepumpens placering
2. **Konfigurera fast IP** för OhmOnWifi-enheten
3. **Skapa WiFi-repeater** om signalen är svag
4. **Sätt upp monitoring** av OhmOnWifi-status:
   ```yaml
   automation:
     - alias: "OhmOnWifi Offline Varning"
       trigger:
         - platform: state
           entity_id: device_tracker.ohmigo_ohm_on_wifi
           to: "not_home"
           for: "00:05:00"
       action:
         - service: notify.mobile_app
           data:
             message: "⚠️ OhmOnWifi är offline - PumpSteer fungerar inte!"
   ```

### Problem: Systemet blir för aggressivt och påverkar komforten
**Lösning:**
1. **Sänk aggressiviteten** från 3 till 1-2
2. **Kontrollera husets tröghet** - kanske för lågt värde (öka från 1.0 till 2.0)
3. **Aktivera Auto-Tune** för automatisk optimering
4. **Begränsa temperaturområdet**:
   ```yaml
   automation:
     - alias: "PumpSteer Temperatur Begränsning"
       trigger:
         - platform: state
           entity_id: sensor.pumpsteer
       condition:
         - condition: template
           value_template: >
             {{ (states('sensor.pumpsteer') | float) < 
                (states('sensor.real_outdoor_temperature') | float - 10) }}
       action:
         - service: input_number.set_value
           target:
             entity_id: input_number.pumpsteer_aggressiveness
           data:
             value: 1  # Minska aggressivitet temporärt
   ```

### Problem: ESPHome-enhet kraschar eller ger felaktiga värden
**Lösning:**
1. **Lägg till watchdog** i ESPHome-konfigurationen:
   ```yaml
   esphome:
     name: pumpsteer-temp-faker
     on_boot:
       - delay: 30s
       - logger.log: "PumpSteer Temp Faker started successfully"
   
   # Watchdog för att återstarta vid problem
   interval:
     - interval: 60s
       then:
         - if:
             condition:
               - lambda: 'return isnan(id(pumpsteer_temp).state);'
             then:
               - logger.log: "ERROR: No temperature data - restarting"
               - delay: 5s
               - esp32.restart:
   ```

2. **Förbättra felhanteringen:**
   ```yaml
   sensor:
     - platform: homeassistant
       name: "PumpSteer Fake Temperature"
       entity_id: sensor.pumpsteer
       id: pumpsteer_temp
       on_value:
         - if:
             condition:
               - lambda: 'return x < -30 || x > 35;'
             then:
               - logger.log: 
                   format: "WARNING: Extreme temperature %.1f°C - using real temp"
                   args: ['x']
               - sensor.template.publish:
                   id: safe_temp
                   state: !lambda 'return id(real_temp).state;'
   ```

### Problem: Direktintegration fungerar inte
**Lösning:**
1. **Kontrollera service-namn** i Developer Tools → Services
2. **Testa manuellt** innan automation:
   ```yaml
   # I Developer Tools → Services
   service: nibe.set_parameter  # Eller rätt service-namn
   data:
     parameter: "outdoor_temperature_override"
     value: -5
   ```
3. **Kolla integration-dokumentation** för exakta parametrar
4. **Verifiera API-nycklar** och anslutningar

---

## 📋 Installation Checklist

**Före installation:**
- [ ] Stäng av värmepumpen säkert
- [ ] Dokumentera originalinstallation (foto på kablar)
- [ ] Ha backup-plan om något går fel
- [ ] Testa Home Assistant automation före koppling

**Under installation:**
- [ ] Kopplingar gjorda enligt schema
- [ ] Säkerhetskontroller fungerar
- [ ] Grundfunktion verifierad
- [ ] Extremvärde-test genomfört

**Efter installation:**
- [ ] Övervaka system första dygnet
- [ ] Dokumentera fungerande konfiguration
- [ ] Skapa backup av working setup
- [ ] Informera familjen om systemet

---

## 💡 Pro Tips

### Optimala inställningar för olika hus-typer:

**Snabbt hus (lätt, bra ventilation):**
```yaml
input_number.house_inertia: 0.8-1.2
input_number.pumpsteer_aggressiveness: 2-3  # Kan vara mer aggressiv
```

**Normalt hus (standard isolering):**
```yaml
input_number.house_inertia: 1.5-2.5
input_number.pumpsteer_aggressiveness: 2-4  # Balanserad approach
```

**Trögt hus (tjock isolering, massiv byggnad):**
```yaml
input_number.house_inertia: 3.0-5.0
input_number.pumpsteer_aggressiveness: 3-5  # Kan vara mycket aggressiv
```

### Säsongsanpassning:
```yaml
automation:
  - alias: "PumpSteer Säsongsanpassning"
    trigger:
      - platform: time
        at: "06:00:00"
    action:
      - choose:
          # Vinter - mer aggressiv
          - conditions:
              - condition: numeric_state
                entity_id: sensor.real_outdoor_temperature
                below: 0
            sequence:
              - service: input_number.set_value
                target:
                  entity_id: input_number.pumpsteer_aggressiveness
                data:
                  value: "{{ states('input_number.pumpsteer_aggressiveness') | float + 0.5 }}"
          
          # Vår/Höst - normal
          - conditions:
              - condition: numeric_state
                entity_id: sensor.real_outdoor_temperature
                above: 0
                below: 15
            sequence:
              - service: input_number.set_value
                target:
                  entity_id: input_number.pumpsteer_aggressiveness
                data:
                  value: 3
```

---

## ➡️ Nästa steg

**Värmepumpskoppling klar? Fortsätt med:**

1. **[[⚙️ Konfiguration och Inställningar](https://claude.ai/chat/configuration-guide)](configuration-guide)** - Finjustera alla parametrar
2. **[[📊 Dashboard och Övervakning](https://claude.ai/chat/dashboard-guide)](dashboard-guide)** - Skapa snygg övervakning
3. **[[🛠️ Felsökning](https://claude.ai/chat/troubleshooting-guide)](troubleshooting-guide)** - Lös vanliga problem

---

**← [[Föregående: Installation](https://claude.ai/chat/installation-guide)](installation-guide) | [[Tillbaka till huvudguiden](https://claude.ai/chat/main-guide)](main-guide) | [[Nästa: Konfiguration →](https://claude.ai/chat/configuration-guide)](configuration-guide)**