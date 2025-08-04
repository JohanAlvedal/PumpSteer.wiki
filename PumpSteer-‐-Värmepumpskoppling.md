<html><head></head><body><h1>🔌 PumpSteer - Värmepumpskoppling</h1>
<p><strong>← <a href="https://github.com/JohanAlvedal/PumpSteer/wiki">Tillbaka till huvudguiden</a> | <a href="https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-Installation-och-Grundkonfiguration">Föregående: Installation</a></strong></p>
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
<li><strong>Pris:</strong> Ca 1000 SEK</li>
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