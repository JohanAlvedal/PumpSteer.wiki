# Denna sida är under uppbyggnad så vissa delar är inte klara 

# PumpSteer - Intelligent Värmepumpskontroll för Home Assistant

PumpSteer är en avancerad Home Assistant-integration som optimerar din värmepump baserat på elpriser, väderprognos och maskininlärning. Systemet kan spara pengar genom att värma när elen är billig och undvika dyr uppvärmning.

## 🎯 Vad gör PumpSteer?

- **Smart temperaturkontroll** - Justerar värmepumpens "fake" utomhustemperatur för optimal drift
- **Elprisoptimering** - Värmer när elen är billig, bromsar när den är dyr
- **Pre-boost** - Värmar i förväg innan kalla och dyra perioder
- **AI-lärande** - Lär sig ditt hus och optimerar automatiskt
- **Semesterläge** - Sänker temperaturen automatiskt under semester

---

## 📋 Systemkrav

### Obligatoriska sensorer som du måste ha:
- ✅ **Inomhustemperatur-sensor** (t.ex. från termostat eller separat sensor)
- ✅ **Utomhustemperatur-sensor** (från väder-integration eller egen sensor)
- ✅ **Elpris-sensor** (från Nordpool, Tibber, eller liknande)
- ✅ **Väg att manipulera värmepumpens utomhustemperatur** (OhmOnWifi, ESPHome, etc.)

### Rekommenderade integrationer:
- 📡 **Nordpool** eller **Tibber** för elpriser
- 🌤️ **Met.no** eller **OpenWeatherMap** för väderprognos
- 🏠 **Värmepump-integration** som kan ta emot temperaturdata

---

## 📚 Installationsguider

Följ guiderna i denna ordning:

### 1. [[📦 Installation och Grundkonfiguration](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-Installation-och-Grundkonfiguration)](installation-guide)
**BÖRJA HÄR!** - Steg-för-steg installation via HACS och grundläggande setup
- Paketfiler och helper-entiteter
- Custom repository i HACS
- Temperaturprognos-automation

### 2. [[🔌 Värmepumpskoppling](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-V%C3%A4rmepumpskoppling)](heat-pump-connection)
**KRITISKT!** - Hur du kopplar PumpSteer till din värmepump
- OhmOnWifi från Ohmigo (rekommenderat)
- ESPHome DIY-lösningar
- Märkesspecifika integrationer

### 3. [[⚙️ Konfiguration och Inställningar](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-Installation-och-Grundkonfiguration)](configuration-guide)
**OPTIMERING** - Detaljerad guide för alla inställningar
- Aggressivitet och husets tröghet
- AI/ML inställningar
- Avancerade alternativ

### 4. [[📊 Dashboard och Övervakning](https://XXXXXXX/dashboard-guide)](dashboard-guide)
**VISUALISERING** - Skapa snygga dashboards
- Färdiga Lovelace-kort
- Grafer och statistik
- Statusövervakning

### 5. [[🛠️ Felsökning och Support](https://XXXXXXX/chat/troubleshooting-guide)](troubleshooting-guide)
**HJÄLP** - Lösningar på vanliga problem
- Vanliga fel och fixes
- Debug-instruktioner
- Community support

---

## 🚀 Quick Start Checklist

**Innan du börjar:**
- [ ] Home Assistant körs stabilt
- [ ] Du har elpriser i HA (Nordpool/Tibber)
- [ ] Du har väderintegrationer
- [ ] Du kan modifiera värmepumpens temperaturgivare

**Installation (30-60 minuter):**
- [ ] Installera paketfilen först
- [ ] Skapa temperaturprognos-automation
- [ ] Lägg till PumpSteer via HACS custom repository
- [ ] Konfigurera integration med dina sensorer
- [ ] Koppla till värmepumpen (OhmOnWifi etc.)
- [ ] Testa att allt fungerar

**Första veckan:**
- [ ] Låt systemet samla data (AI-inlärning)
- [ ] Övervaka temperaturer och comfort
- [ ] Justera aggressivitet vid behov
- [ ] Aktivera Auto-Tune för automatisk optimering

---

## 💡 Viktiga koncept

### Aggressivitet (0-5)
Hur mycket PumpSteer prioriterar besparingar över komfort:
- **0** = Ingen optimering (vanlig termostat)
- **3** = Balanserad (rekommenderat att börja med)
- **5** = Maximal besparing

### Husets Tröghet (0.1-5.0)  
Hur snabbt ditt hus reagerar på temperaturändringar:
- **1.0** = Snabbt hus (lätt, bra ventilation)
- **2.0** = Normalt hus (standard isolering)
- **4.0** = Trögt hus (tjock isolering, massivt)

### Pre-boost
Systemet värmer i förväg när det förutsäger:
- Kall väderperiod OCH
- Höga elpriser samtidigt

---

## 🎉 Fördelar med PumpSteer

### 💰 Ekonomiska fördelar:
- **10-30% lägre värmekostnader** genom smart timing
- **Undviker dyra pristoppar** automatiskt
- **Optimerar pre-boost** för bästa kostnad/nytta

### 🏠 Komfortfördelar:
- **Bibehåller önskad temperatur** med smart styrning
- **Förutsäger behov** och värmer i förväg
- **Lär sig ditt hus** och optimerar över tid

### 🤖 AI-fördelar:
- **Automatisk optimering** av alla inställningar
- **Kontinuerlig förbättring** baserat på prestanda
- **Personliga rekommendationer** för ditt hus

---

## 🆘 Support och Community

- 💬 **GitHub Issues:** [[Rapportera buggar](https://github.com/JohanAlvedal/pumpsteer/issues)](https://github.com/JohanAlvedal/pumpsteer/issues)
- 📖 **Detaljerad dokumentation:** Använd navigationen ovan
- 🏠 **Home Assistant Community:** [[Community Forum](https://community.home-assistant.io/)](https://community.home-assistant.io/)
- 📱 **Discord/Slack:** [PumpSteer Community] (om tillgängligt)

---

## ⚡ Senaste nytt

**Version 1.3.1-beta:**
- ✨ Förbättrad ML-algoritm med auto-tune
- 🔧 Bättre pre-boost timing
- 🐛 Bugfixar för stabilitet
- 📊 Nya dashboard-komponenter

**Kommande funktioner:**
- 🌡️ Multi-zon stöd
- 📱 Mobilapp
- ☁️ Cloud-baserad optimering
- 🔌 Fler värmepump-integrationer

---

**Redo att börja? Gå till [[📦 Installation och Grundkonfiguration](https://github.com/JohanAlvedal/PumpSteer/wiki/PumpSteer-%E2%80%90-Installation-och-Grundkonfiguration)](installation-guide)!**

---

*Version: 1.3.1-beta | Författare: @johanalvedal | Licens: MIT*