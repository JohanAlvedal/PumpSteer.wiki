Welcome to the PumpSteer wiki!

<html><head></head><body><h1>PumpSteer - Pre-boost Timing Konfiguration</h1>
<h2>📋 Översikt</h2>
<p>PumpSteer använder intelligent pre-boost för att värma upp huset innan kalla och dyra perioder. Den här guiden förklarar hur du justerar timing-inställningarna för optimala resultat baserat på ditt hus och dina preferenser.</p>
<hr>
<h2>⚙️ Grundläggande Koncept</h2>
<h3><strong>Vad är Pre-boost?</strong></h3>
<p>Pre-boost aktiveras när systemet förutser en period som är både:</p>
<ul>
<li><strong>Kall</strong>: Temperaturen sjunker under <code>target_temp - 2°C</code></li>
<li><strong>Dyr</strong>: Elpriset överstiger en dynamisk tröskel</li>
</ul>
<h3><strong>Timing-fönster</strong></h3>
<p>Istället för att aktivera pre-boost vid en fast tid innan peak, använder systemet ett <strong>optimalt timing-fönster</strong>:</p>
<pre><code>Peak kl 23:00
Trögt hus (inertia 3.0):
├─ För tidigt: kl 18:00 (5h innan) ❌
├─ OPTIMAL: kl 20:00-21:30 (1.5-3h innan) ✅
└─ För sent: kl 22:30 (0.5h innan) ❌
</code></pre>
<hr>
<h2>🎛️ Konfigurationsfiler</h2>
<h3><strong>Var du hittar inställningarna</strong></h3>
<p>Alla timing-konstanter finns i: <code>custom_components/pumpsteer/settings.py</code></p>
<pre><code class="language-python"># === FÖRBÄTTRADE PRE-BOOST TIMING KONSTANTER ===
PREBOOST_MIN_ADVANCE_FACTOR: Final[float] = 0.5   # Min advance = inertia * 0.5
PREBOOST_MAX_ADVANCE_FACTOR: Final[float] = 1.2   # Max advance = inertia * 1.2
PREBOOST_MIN_ADVANCE_HOURS: Final[float] = 1.0    # Absolut minimum förhandstid
PREBOOST_MAX_ADVANCE_HOURS: Final[float] = 3.0    # Absolut maximum förhandstid
SEVERITY_ADJUSTMENT_FACTOR: Final[float] = 0.3    # Hur mycket severity påverkar timing
</code></pre>
<hr>
<h2>📊 Timing-beräkning</h2>
<h3><strong>Formel för timing-fönster</strong></h3>
<pre><code class="language-python">min_advance = max(MIN_ADVANCE_HOURS, inertia * MIN_ADVANCE_FACTOR + severity_adjustment)
max_advance = min(MAX_ADVANCE_HOURS, inertia * MAX_ADVANCE_FACTOR + severity_adjustment)
</code></pre>
<h3><strong>Exempel med standardvärden</strong></h3>

Hus-typ | Inertia | Min Advance | Max Advance | Beskrivning
-- | -- | -- | -- | --
Lätt hus | 1.0 | 1.0h | 1.2h | Snabb respons, kort pre-boost
Standard | 2.0 | 1.0h | 2.4h | Balanserat
Trögt hus | 3.0 | 1.5h | 3.0h | Långsam respons, längre pre-boost
Mycket trögt | 4.0 | 2.0h | 3.0h | Begränsat av MAX_ADVANCE_HOURS


<hr>
<h2>🔧 Justerings-guide</h2>
<h3><strong>Scenario 1: Pre-boost startar för tidigt</strong></h3>
<p><strong>Problem</strong>: "Systemet börjar värma 4 timmar innan det behövs"</p>
<p><strong>Lösning</strong>: Minska timing-faktorer</p>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR = 0.3  # Från 0.5
PREBOOST_MAX_ADVANCE_FACTOR = 1.0  # Från 1.2
</code></pre>
<p><strong>Resultat</strong>:</p>
<ul>
<li>Inertia 3.0 → timing-fönster: 0.9-3.0h (från 1.5-3.6h)</li>
<li>Mer aggressiv timing</li>
</ul>
<h3><strong>Scenario 2: Pre-boost startar för sent</strong></h3>
<p><strong>Problem</strong>: "Huset hinner bli kallt innan uppvärmningen börjar"</p>
<p><strong>Lösning</strong>: Öka timing-faktorer</p>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR = 0.8  # Från 0.5  
PREBOOST_MAX_ADVANCE_FACTOR = 1.5  # Från 1.2
</code></pre>
<p><strong>Resultat</strong>:</p>
<ul>
<li>Inertia 3.0 → timing-fönster: 2.4-4.5h → begränsat till 2.4-3.0h</li>
<li>Mer konservativ timing</li>
</ul>
<h3><strong>Scenario 3: Timing-fönstret är för brett</strong></h3>
<p><strong>Problem</strong>: "Systemet är för opredictable, vill ha tightare kontroll"</p>
<p><strong>Lösning</strong>: Minska absoluta gränser</p>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_HOURS = 1.5  # Från 1.0
PREBOOST_MAX_ADVANCE_HOURS = 2.5  # Från 3.0
</code></pre>
<p><strong>Resultat</strong>: Alla hus begränsas till 1.5-2.5h timing-fönster</p>
<h3><strong>Scenario 4: Systemet ignorerar peaks med låg severity</strong></h3>
<p><strong>Problem</strong>: "Vill att systemet reagerar på mindre peaks också"</p>
<p><strong>Lösning</strong>: Öka severity-påverkan</p>
<pre><code class="language-python">SEVERITY_ADJUSTMENT_FACTOR = 0.5  # Från 0.3
</code></pre>
<p><strong>Resultat</strong>: Större påverkan av peak-svårighetsgrad på timing</p>
<hr>
<h2>🏠 Hustyp-specifika Rekommendationer</h2>
<h3><strong>Lätta hus (villa, nybygge, bra isolering)</strong></h3>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR = 0.3
PREBOOST_MAX_ADVANCE_FACTOR = 0.8
PREBOOST_MIN_ADVANCE_HOURS = 0.5
PREBOOST_MAX_ADVANCE_HOURS = 2.0
</code></pre>
<p><em>Sätter inertia till 1.0-1.5 i Home Assistant</em></p>
<h3><strong>Standard hus (äldre villa, normal isolering)</strong></h3>
<pre><code class="language-python"># Använd standardvärden
PREBOOST_MIN_ADVANCE_FACTOR = 0.5
PREBOOST_MAX_ADVANCE_FACTOR = 1.2
</code></pre>
<p><em>Sätter inertia till 2.0-2.5 i Home Assistant</em></p>
<h3><strong>Tunga hus (betong, dålig isolering, bergvärme)</strong></h3>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR = 0.8
PREBOOST_MAX_ADVANCE_FACTOR = 1.5
PREBOOST_MIN_ADVANCE_HOURS = 1.5
PREBOOST_MAX_ADVANCE_HOURS = 4.0
</code></pre>
<p><em>Sätter inertia till 3.0-4.0 i Home Assistant</em></p>
<hr>
<h2>🧪 Testning och Finjustering</h2>
<h3><strong>Steg 1: Aktivera debug-loggning</strong></h3>
<pre><code class="language-yaml"># configuration.yaml
logger:
  logs:
    custom_components.pumpsteer.pre_boost: debug
</code></pre>
<h3><strong>Steg 2: Övervaka beslut</strong></h3>
<p>Kolla Home Assistant loggar för meddelanden som:</p>
<pre><code>PREBOOST ACTIVATED (OPTIMAL TIMING): Peak in 2.5h (optimal: 1.5-3.0h)
Peak too far away: 4.5h &gt; 3.0h (will check again later)  
Peak too close: 0.5h &lt; 1.5h (should have started earlier)
</code></pre>
<h3><strong>Steg 3: Iterativ justering</strong></h3>
<ol>
<li><strong>Vecka 1</strong>: Testa standardvärden, observera beteende</li>
<li><strong>Vecka 2</strong>: Justera en parameter åt gången</li>
<li><strong>Vecka 3</strong>: Finjustera baserat på resultat</li>
</ol>
<h3><strong>Steg 4: Säsongsanpassning</strong></h3>
<pre><code class="language-python"># Vinter (mer konservativ)
PREBOOST_MIN_ADVANCE_FACTOR = 0.7
PREBOOST_MAX_ADVANCE_FACTOR = 1.4

# Sommar (mer aggressiv)  
PREBOOST_MIN_ADVANCE_FACTOR = 0.3
PREBOOST_MAX_ADVANCE_FACTOR = 1.0
</code></pre>
<hr>
<h2>📈 Vanliga Scenarios och Lösningar</h2>
<h3><strong>"Pre-boost aktiveras aldrig"</strong></h3>
<p><strong>Möjliga orsaker:</strong></p>
<ul>
<li>Timing-fönstret är för smalt</li>
<li>Severity-trösklar för höga</li>
<li>Inertia-värdet för lågt</li>
</ul>
<p><strong>Lösning:</strong></p>
<pre><code class="language-python">PREBOOST_MAX_ADVANCE_FACTOR = 1.5  # Bredare fönster
PREBOOST_MIN_ADVANCE_HOURS = 0.5   # Lägre minimum
</code></pre>
<h3><strong>"Pre-boost aktiveras för ofta"</strong></h3>
<p><strong>Lösning:</strong></p>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR = 0.8  # Smalare fönster
PREBOOST_MAX_ADVANCE_FACTOR = 1.0
# + öka aggressiveness i Home Assistant
</code></pre>
<h3><strong>"Systemet missar riktigt dyra peaks"</strong></h3>
<p><strong>Kontrollera:</strong></p>
<ul>
<li><code>aggressiveness</code> i Home Assistant (lägre = känsligare för pris)</li>
<li>Timing-fönstret kanske är fel för din inertia</li>
</ul>
<hr>
<h2>🎯 Snabb-referens</h2>
<h3><strong>Gör systemet mer konservativt (tidigare start):</strong></h3>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR += 0.2
PREBOOST_MAX_ADVANCE_FACTOR += 0.3
</code></pre>
<h3><strong>Gör systemet mer aggressivt (senare start):</strong></h3>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_FACTOR -= 0.2
PREBOOST_MAX_ADVANCE_FACTOR -= 0.2
</code></pre>
<h3><strong>Minska timing-variation:</strong></h3>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_HOURS = 1.5
PREBOOST_MAX_ADVANCE_HOURS = 2.5
</code></pre>
<h3><strong>Öka timing-variation:</strong></h3>
<pre><code class="language-python">PREBOOST_MIN_ADVANCE_HOURS = 0.5
PREBOOST_MAX_ADVANCE_HOURS = 4.0
</code></pre>
<hr>
<h2>⚠️ Viktiga Anteckningar</h2>
<ol>
<li><strong>Starta om Home Assistant</strong> efter ändringar i settings.py</li>
<li><strong>Ändra endast en parameter åt gången</strong> för att förstå påverkan</li>
<li><strong>Övervaka i minst en vecka</strong> innan du gör stora ändringar</li>
<li><strong>Backup:a settings.py</strong> innan du gör ändringar</li>
<li><strong>Kombinera med rätt inertia-värde</strong> i Home Assistant för bästa resultat</li>
</ol>
<hr>
<h2>🔍 Debug-tips</h2>
<h3><strong>Använd sensor-attribut för att förstå beslut:</strong></h3>
<pre><code>Mode: preboost
Decision Reason: preboost - Triggered by pre-boost (cold &amp; expensive forecast)
Current Hour: 18
Next 3 Hours Prices: [1.45, 2.85, 3.21]
</code></pre>
<h3><strong>Kolla loggarna för timing-information:</strong></h3>
<pre><code>Pre-boost timing: inertia=3.0, severity=1.4 → 1.7-3.4h advance
Peak at hour 3: severity=1.40, optimal advance: 1.7-3.0h, actual: 3.0h
</code></pre>
<h3><strong>Testa olika scenarios:</strong></h3>
<ul>
<li>Skapa test-prognoser med extrema värden</li>
<li>Justera inertia tillfälligt för att se effekter</li>
<li>Använd template-sensorer för att simulera olika förhållanden</li>
</ul></body></html>