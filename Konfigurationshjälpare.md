<html><head></head><body><h1>Konfigurationshjälpare för Temperaturstyrning</h1>
<h2><code>input_number.house_inertia</code></h2>
<h3>Vad den gör</h3>
<p>Hjälparen representerar hemmets termiska tröghet och är konfigurerad som ett tal mellan <strong>0 och 5</strong> med steg <strong>0,1</strong>, vilket gör det möjligt att beskriva om huset reagerar snabbt eller långsamt på värmeändringar.</p>
<ul>
<li><strong>Standardvärde:</strong> 1,0 (används om inget värde är satt)</li>
<li><strong>Syfte:</strong> Ger styrningen ett rimligt startvärde att falla tillbaka på</li>
</ul>
<p>Sensorn hämtar värdet och använder det i temperatur- och förvärmningslogiken. Bland annat matas det vidare till <strong>pre-boost-modulen</strong> som beräknar hur tidigt systemet ska börja värma inför kalla/dyra perioder.</p>
<p><strong>ML-funktionalitet:</strong></p>
<ul>
<li>ML-sensorn markerar <code>house_inertia</code> som en nyckelparameter</li>
<li>Auto-tune-funktionen analyserar värmeperiodernas längd för att avgöra om trögheten bör höjas eller sänkas</li>
<li>Rekommendationerna använder fasta tröskelvärden:
<ul>
<li><strong>Långa värmeperioder</strong> → förslag om att öka trögheten</li>
<li><strong>Mycket korta perioder</strong> → förslag om att sänka trögheten</li>
</ul>
</li>
</ul>
<h3>När ska den ändras?</h3>
<h4>Automatisk justering</h4>
<p>Om du har aktiverat <code>input_boolean.autotune_inertia</code> uppdaterar automationen värdet automatiskt utifrån ML-rekommendationerna och loggar ändringen. Manuella ingrepp behövs då sällan.</p>
<h4>Manuell justering</h4>
<p>Om auto-tune är avstängt kan du själv:</p>
<ul>
<li><strong>Höja värdet</strong> när huset reagerar långsamt (t.ex. tjock betongplatta)</li>
<li><strong>Sänka värdet</strong> när huset är lätt att värma</li>
</ul>
<h4>Efter större förändringar</h4>
<p>Efter stora förändringar (bättre isolering, ny värmestrategi) är det rimligt att:</p>
<ul>
<li>Manuellt justera värdet, eller</li>
<li>Tillfälligt låta auto-tune samla in nya sessioner innan du låser det</li>
</ul>
<blockquote>
<p><strong>💡 Tips:</strong> Systemet behöver färsk data innan större beslut fattas.</p>
</blockquote>
<hr>
<h2><code>input_number.pumpsteer_integral_gain</code></h2>
<h3>Vad den gör</h3>
<p>Hjälparen definieras som <strong>integralförstärkningen</strong> (0–1 i steg om 0,01) för temperaturregleringen och används av ML-sensorn som en central parameter i styrslingan.</p>
<p><strong>Auto-tune-funktionen:</strong></p>
<ul>
<li>Analyserar uppvärmningssessioner</li>
<li>Beräknar hur temperaturfelet utvecklas (mål minus faktisk temperatur) mellan start och slut</li>
<li>Upptäcker drifter över tid</li>
</ul>
<p><strong>Justeringslogik:</strong></p>
<ul>
<li><strong>Positiv snittdrift</strong> (systemet hamnar för kallt) → ökar förstärkningen i steg om 0,05 upp till max 1,0</li>
<li><strong>Negativ drift</strong> (överskjut) → sänker förstärkningen motsvarande</li>
<li><strong>Begränsning:</strong> Justeringar max en gång varannan dag</li>
</ul>
<p><strong>Beteende:</strong></p>
<ul>
<li><strong>Vid aktiv auto-tune:</strong> Integrationen skriver tillbaka det nya värdet och skickar en notis</li>
<li><strong>Vid inaktiv auto-tune:</strong> Skapar en rekommendation istället för direkt ändring</li>
</ul>
<h3>När ska den ändras?</h3>
<h4>Automatisk hantering</h4>
<p>Med auto-tune påslaget sköts uppdateringen automatiskt. Automationen tillämpar ML-rekommendationen med rimliga fallback-värden.</p>
<h4>Manuell justering (auto-tune av)</h4>
<ul>
<li><strong>Höj förstärkningen</strong> när integrerade temperaturfel fortsätter att växa positivt (huset förblir för kallt och behöver mer korrigering)</li>
<li><strong>Sänk förstärkningen</strong> vid återkommande överskjutningar</li>
</ul>
<h4>Efter hårdvaruändringar</h4>
<p>Efter större hårdvaruändringar eller sensorbyten:</p>
<ol>
<li>Återställ värdet till en mittnivå (t.ex. 0,3–0,4)</li>
<li>Låt nya sessioner samla in data innan finjustering</li>
<li>Auto-tune kräver ett antal uppvärmningspass innan ändringar föreslås</li>
</ol>
<hr>
<h2><code>input_number.integral_temp_error</code></h2>
<h3>Vad den gör</h3>
<p>Hjälparen lagrar det <strong>ackumulerade temperaturfelet</strong> i enheten <strong>°C·h</strong> och är definierad mellan <strong>–1000 och 1000</strong>. Detta gör att regulatorn kan hålla reda på hur länge och hur mycket innetemperaturen avviker från målet.</p>
<p><strong>ML-integration:</strong></p>
<ul>
<li>ML-sensorn markerar den som "Accumulated temperature error"</li>
<li>Exponerar värdet som ett attribut för analys tillsammans med förstärkningen och trögheten</li>
</ul>
<p><strong>Beräkning:</strong></p>
<ul>
<li>Temperaturfel = mål minus faktisk temperatur</li>
<li><strong>Positivt värde:</strong> huset legat för kallt</li>
<li><strong>Negativt värde:</strong> huset varit för varmt</li>
</ul>
<p><strong>Automatisk hantering:</strong>
När automationen "Apply all ML recommendations" körs:</p>
<ul>
<li>Hämtas värdet från ML-sensorns attribut</li>
<li>Skrivs tillbaka till hjälparen</li>
<li>Fallback till befintligt värde om analysen saknar data</li>
<li>Skyddar mot nollställning vid ogiltiga lägen</li>
</ul>
<h3>När ska den ändras?</h3>
<h4>Normal drift</h4>
<p>I normal drift behöver du <strong>inte</strong> justera värdet manuellt. Det fungerar som regulatorns "minne" och hålls synkroniserat av automationen så länge ML-sensorn levererar giltig data.</p>
<h4>Efter systemändringar</h4>
<p>Vid stora systemändringar (nya sensorer, omkalibrering, större renovering):</p>
<ul>
<li><strong>Manuellt nollställ</strong> värdet för att rensa den ackumulerade historiken</li>
<li>Kommande driftmätningar börjar från noll</li>
<li>Hjälper auto-tune att bedöma nya driftmönster utan gammal bias</li>
</ul>
<h4>Snabbt växande fel</h4>
<p>Om felet växer snabbt åt ena hållet är det en signal om att justera integralförstärkningen (manuellt eller via auto-tune), eftersom dessa två hjälpare är avsedda att arbeta tillsammans i regleringen.</p>
<hr>
<h2>Sammanfattning</h2>

Parameter | Funktion | Auto-tune | Manuell justering
-- | -- | -- | --
house_inertia | Termisk tröghet (0-5) | ✅ Med autotune_inertia | Höj för tröga hus, sänk för snabba
pumpsteer_integral_gain | Integralförstärkning (0-1) | ✅ Analyserar temperaturdrift | Höj vid underkyla, sänk vid överskjut
integral_temp_error | Ackumulerat fel (°C·h) | ✅ Synkroniseras automatiskt | Nollställ efter stora ändringar

</body></html>