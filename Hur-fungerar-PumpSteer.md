<hr>
<h1>FAQ – Hur fungerar PumpSteers reglering?</h1>
<h3>1. Hur startar regleringen?</h3>
<p>Systemet beräknar differensen:</p>
<pre><code>diff = inne - börvärde
</code></pre>
<ul>
<li>
<p><strong>Värmeläge:</strong> om <code inline="">diff &lt; -0,5 °C</code></p>
</li>
<li>
<p><strong>Bromsläge:</strong> om <code inline="">diff &gt; +0,5 °C</code></p>
</li>
<li>
<p><strong>Neutralt läge:</strong> annars</p>
</li>
</ul>
<p>Aggressiviteten begränsas alltid till intervallet <strong>0–5</strong>.</p>
<hr>
<h3>2. Vad innebär passthrough-läge?</h3>
<p>Om aggressiviteten är <strong>0</strong> skickas den verkliga utetemperaturen rakt igenom utan justering. Läget markeras som <strong>passthrough</strong>.</p>
<hr>
<h3>3. Hur mycket sänks den virtuella utetemperaturen när värme behövs?</h3>
<p>När huset är mer än 0,5 °C kallare än börvärdet:</p>
<pre><code>fake_temp = ute + diff * aggressiveness * 0,2
</code></pre>
<p>Resultatet begränsas inom säkerhetsintervallet innan värmeläget rapporteras.</p>
<hr>
<h3>4. Hur bromsas överskottsvärme?</h3>
<p>När huset är mer än 0,5 °C varmare än börvärdet:</p>
<pre><code>fake_temp = ute + diff * aggressiveness * 0,4
</code></pre>
<ul>
<li>
<p>Fake-tempen får <strong>aldrig understiga</strong> bromsgolvet</p>
<ul>
<li>
<p>Vinter: <code inline="">ute + 10 °C</code></p>
</li>
<li>
<p>Sommar: fast nivå</p>
</li>
</ul>
</li>
<li>
<p>Höga elpriser kan dessutom tvinga upp fake-temp ytterligare för att blockera värmeproduktion.</p>
</li>
</ul>
<hr>
<h3>5. Vad händer inom komfortzonen?</h3>
<p>Så länge temperaturfelet är inom <strong>±0,5 °C</strong> används den verkliga utetemperaturen. Läget markeras som <strong>neutralt</strong>.</p>
<hr>
<h3>6. Vilka säkerhetsgränser finns?</h3>
<p>Den virtuella utetemperaturen begränsas alltid inom:</p>
<pre><code>−25 °C ≤ fake_temp ≤ +25 °C
</code></pre>
<p>Om gränserna nås loggas det, vilket förhindrar att systemet driver pumpen hårdare än tillåtet.</p>
<hr>
<h3>7. Vad händer när både inne- och utetemperaturen fortsätter sjunka?</h3>
<p>Så länge <code inline="">diff &lt; -0,5 °C</code> fortsätter fake-tempen att minska linjärt enligt formeln i värmeläget.<br>
Men fake-temp kan <strong>aldrig sjunka under −25 °C</strong>, oavsett underskott.</p>
<hr>
<h2>Exempel på beräkningar</h2>

Scenario | Inne/target (°C) | Agg | Ute (°C) | diff (°C) | Kompensation | Fake-temp | Resultatläge
-- | -- | -- | -- | -- | -- | -- | --
Passthrough | 21,0 / 21,0 | 0 | −3 | 0,0 | 0,0 | −3,0 | passthrough
Komfortzon | 20,7 / 21,0 | 3 | −5 | −0,3 | – | −5,0 | neutral
Mild värmebehov | 20,0 / 21,0 | 2 | −2 | −1,0 | −0,4 | −2,4 | heating
Kraftigare värmebehov | 18,5 / 21,0 | 4 | −5 | −2,5 | −2,0 | −7,0 | heating
Samma underskott, kallare ute | 18,5 / 21,0 | 4 | −12 | −2,5 | −2,0 | −14,0 | heating
Teoretiskt extremt tapp | −9,0 / 21,0 | 5 | −10 | −30,0 | −30 → klipps | −25,0 | heating (säkerhetsgräns)
Bromsning vintertid | 22,5 / 21,0 | 3 | 5 | +1,5 | +1,8 → lyfts till 15 | 15,0 | braking_by_temp