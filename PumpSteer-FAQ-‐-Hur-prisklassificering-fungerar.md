

## Grundläggande frågor

### Hur klassar PumpSteer elpriser?

PumpSteer använder två olika metoder för att klassificera elpriser:

1. **Percentilbaserad klassificering** - Jämför dagens priser med varandra
1. **Hybridklassificering med historik** - Jämför med genomsnittet från de senaste dagarna

### Vilka priskategorier finns?

PumpSteer delar in elpriser i sex kategorier:

- **`negative_price`** - Negativa priser
- **`very_cheap`** - Mycket billigt (≤ 0,20 kr/kWh eller lägsta 20% av dagens priser)
- **`cheap`** - Billigt (≤ 0,50 kr/kWh eller under historiskt genomsnitt)
- **`normal`** - Normalt (runt historiskt genomsnitt)
- **`expensive`** - Dyrt (över historiskt genomsnitt)
- **`very_expensive`** - Mycket dyrt (högsta priserna)

## Hur klassificeringen fungerar

### Vad är “hybridklassificering med historik”?

Detta är PumpSteer:s smartaste klassificeringsmetod:

1. **Hämtar historik**: Tittar på elpriser från de senaste 72 timmarna (konfigurerbart)
1. **Beräknar genomsnitt**: Räknar ut ett genomsnittspris från historiken
1. **Klassificerar relativt**: Jämför dagens priser med det historiska genomsnittet

**Exempel:**

- Historiskt genomsnitt: 1,00 kr/kWh
- Aktuellt pris: 0,60 kr/kWh → Klassas som “cheap”
- Aktuellt pris: 1,50 kr/kWh → Klassas som “expensive”

### Vad händer med negativa priser?

Negativa elpriser klassas alltid som `negative_price` oavsett andra faktorer. Detta är den bästa tiden att maximera uppvärmningen!

### Hur används aggressivitetsnivån?

Aggressivitetsnivån (0-5) påverkar hur PumpSteer reagerar på prisförändringar:

- **0 (Mycket försiktig)**: Reagerar endast på extrema prisskillnader
- **1-2 (Försiktig)**: Måttlig anpassning till priser
- **3 (Normal)**: Balanserad approach
- **4-5 (Aggressiv)**: Maximal prisoptimering, kan påverka komforten

## Praktisk användning

### Hur kan jag se prisklassificeringen?

Titta på PumpSteer-sensorns attribut i Home Assistant:

- **Mode**: Visar aktuellt läge (heating/braking/neutral)
- **Current Price**: Aktuellt elpris
- **Max Price**: Dagens högsta pris

### När aktiveras “preboost”-läge?

Preboost aktiveras när:

1. Kommande timmar har betydligt högre priser än nu
1. Nuvarande pris klassas som “cheap” eller “very_cheap”
1. Aggressivitetsnivån tillåter det

**Praktiskt exempel:**

- Kl 08: Pris 0,50 kr/kWh (cheap)
- Kl 17-19: Prognostiserat 2,00 kr/kWh (very_expensive)
- → PumpSteer startar preboost kl 08 för att lagra värme

### När aktiveras “braking”-läge?

Braking aktiveras när:

- Aktuellt pris klassas som “expensive” eller “very_expensive”
- Värmepumpen “lurats” tro att det är varmare ute än det är
- Uppvärmningen minimeras för att spara pengar

### Hur påverkar “house_inertia” klassificeringen?

House inertia (husets tröghet) påverkar inte prisklassificeringen direkt, men styr hur aggressivt PumpSteer kan agera:

- **Låg tröghet (0-3)**: Huset kyls/värms snabbt → Försiktigare styrning
- **Hög tröghet (7-10)**: Huset behåller temperaturen länge → Mer aggressiv styrning

## Felsökning och tips

### Varför visar min sensor “unknown”?

Detta kan bero på:

- Otillräckligt med prisdata (behöver minst 5 priser)
- Elprisentiteten är inte tillgänglig
- Ogiltiga värden i prisdatan

### Hur optimerar jag klassificeringen?

1. **Korrekt elprisentitet**: Kontrollera att din Nordpool/Tibber-integration fungerar
1. **Justera aggressivitet**: Börja med nivå 3 och justera efter behov
1. **Kalibrera house_inertia**: Testa olika värden baserat på ditt hus
1. **Övervaka loggarna**: Kolla Home Assistant-loggar för varningar

### Vanliga misstag

- **För hög aggressivitet**: Kan leda till komfortförlust
- **Fel house_inertia**: Kan göra systemet instabilt
- **Ignorera väderprognos**: Glöm inte fylla i temperaturprognosen

## Avancerade funktioner

### Kan jag anpassa klassificeringsgränserna?

Ja, genom att modifiera filen `settings.py`:

- `CHEAP_MULTIPLIER`: Justerar gränsen för “cheap”
- `EXPENSIVE_MULTIPLIER`: Justerar gränsen för “expensive”
- `ABSOLUTE_CHEAP_LIMIT`: Fast gräns för billiga priser

### Hur fungerar semesterläget med priser?

Under semesterläge:

- Måltemperaturen sänks till 16°C
- Prisoptimering fortsätter men med lägre bastemperatur
- Aktiveras endast när utetemperaturen är under sommartröskeln

-----

*För mer tekniska detaljer, se källkoden på GitHub: https://github.com/JohanAlvedal/PumpSteer*