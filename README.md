### Moin

Tagsüber mach' ich Dinge bei [AS9136](https://github.com/wobcom).
Abends verschlimmbessere ich unser Zuhause. Dabei sind fünf Apps entstanden, gebaut genau so, wie wir sie
brauchen. Vielleicht passen sie auch zu dir, vielleicht nimmst du dir nur eine Idee mit. Beides freut mich.

---

<h2 align="center">Fünf Apps, ein Haus</h2>

<table align="center">
  <tr>
    <td align="center" width="20%"><a href="https://github.com/sty-re/styr"><img src="assets/styr.svg" width="72" alt=""></a><br><b>Styr</b><br><sub>Einkauf, Vorrat, Essen</sub></td>
    <td align="center" width="20%"><a href="https://github.com/sty-re/pleje"><img src="assets/pleje.svg" width="72" alt=""></a><br><b>Pleje</b><br><sub>Was im Haus dran ist</sub></td>
    <td align="center" width="20%"><a href="https://github.com/sty-re/vink"><img src="assets/vink.svg" width="72" alt=""></a><br><b>Vink</b><br><sub>Alarm</sub></td>
    <td align="center" width="20%"><a href="https://github.com/sty-re/klap"><img src="assets/klap.svg" width="72" alt=""></a><br><b>Klap</b><br><sub>Zeug aufs Flipdot</sub></td>
    <td align="center" width="20%"><a href="https://github.com/sty-re/torterei"><img src="assets/torterei.svg" width="72" alt=""></a><br><b>Torterei</b><br><sub>Kunden- und Tortenbuch</sub></td>
  </tr>
</table>

Die Namen sind dänisch, und jeder sagt, was die App tut:

- **Styr** heißt Steuerung. *Have styr på noget* bedeutet „etwas im Griff haben“.
- **Pleje** heißt Pflege, als Verb pflegen und warten.
- **Vink** ist ein Wink: ein Zeichen, ein Hinweis. *Vinke* heißt winken.
- **Klap** ist die Klappe, und genau daraus besteht eine Flipdot-Tafel.
- **Torterei** ist die Ausnahme und kein Dänisch: Torte und „-erei“, wie Bäckerei, nach dem Namen der Manufaktur.

Jede läuft für sich, aber richtig gut werden sie zusammen. Alle teilen dasselbe Gerüst: SvelteKit, ein Docker-Container,
dieselbe Anmeldung über OpenID Connect, eine echte App auf dem Home-Bildschirm von iPhone und iPad ohne App Store,
Push-Mitteilungen und Metriken für Grafana. Wer eine baut, hat die nächste schon halb fertig.

### Wie sie ineinandergreifen

**🛒 Styr weiß, was im Haus ist. Pleje weiß, was das Haus braucht.**
Pleje liest alle Batteriestände aus Home Assistant (Battery Notes), zählt die Zellen, die bald fällig sind,
zieht ab, was laut Styr noch in der Schublade liegt, und setzt nur den Rest auf die Einkaufsliste.
Tauschst du eine Batterie, bucht Pleje sie in Styr aus. Du kaufst nie wieder CR2032 auf Verdacht.

**🔧 Pleje rechnet mit echten Werten statt mit dem Kalender.**
Entkalken nach Getränken der Kaffeemaschine, Filter nach Betriebsstunden der Wärmepumpe, Spülmaschine nach Läufen:
Alles, was Home Assistant zählt, wird zur Fälligkeit. Springt ein Zähler zurück, trägt Pleje „erledigt“ von selbst ein.

**🔔 Vink macht aus deinem Monitoring etwas, das man auf dem Handy erträgt.**
Pleje meldet Überfälliges als Metrik, deine Alarmregeln entscheiden, Vink stellt zu: eine Mitteilung, die sich von
selbst wieder wegräumt, wenn das Problem weg ist, mit Verlauf und Stummschalten für eine Stunde oder bis morgen.
Fällt das Monitoring selbst aus, springt Home Assistant als Ersatzweg ein.

**🟩 Klap bringt alles an die Wand.**
Wer eine [fluepdot](https://github.com/Fluepke/fluepdot)-Tafel hat, schreibt mit Klap vom Sofa aus Text, Symbole und Zeichnungen darauf.
Über [fluepdot-ha](https://github.com/Subnet-Zero/fluepdot-ha) gelten Ruhezeiten, und wichtige Meldungen haben Vorrang.

**🎂 Torterei führt das Buch für eine kleine Tortenmanufaktur.**
Kunden, Termine im Kalender und jede Torte mit Fotos, auf demselben Gerüst wie Styr. Das Beispiel dafür, dass aus
„nur kurz eine Liste“ schnell eine richtige App wird, wenn das Fundament schon steht.

**✨ Und was als Nächstes kommt:** Vink schreibt den Wasseralarm auf die Tafel. Styr meldet „Essen ist fertig“, wenn der Timer im Kochmodus abläuft.
Pleje zeigt die Anleitung aus Paperless direkt neben der Aufgabe.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zusammenspiel-dunkel.svg">
    <img src="assets/zusammenspiel-hell.svg" width="100%" alt="Home Assistant liefert Zähler und Batterien an Pleje und die Liste an Styr, VictoriaMetrics liefert Läufe an Pleje und Alarme an Vink, Pleje und Styr teilen den Batterievorrat, Klap schreibt über Home Assistant auf die Tafel. Bald schreiben auch Styr und Vink auf die Tafel. Alle fünf teilen ein Gerüst.">
  </picture>
</p>

### Was du mitbringen solltest

| Du hast … | … dann bekommst du |
|---|---|
| **nur Home Assistant** | Styr komplett. Pleje mit Zeitplänen, Zählern und Batterien. Klap, wenn eine Flipdot-Tafel dranhängt. |
| **+ VictoriaMetrics oder Prometheus** | Pleje zählt Läufe und Betriebsstunden seit dem letzten Erledigen und erkennt Erledigtes von selbst. Alles schreibt eigene Metriken für deine Dashboards. |
| **+ vmalert oder Alertmanager** | Vink: Push-Mitteilungen für alle Alarme, auch die von Pleje. Pleje zeigt Funkgeräte, die verstummt sind. |
| **+ InfluxDB statt Prometheus** | Noch nicht. Bei uns läuft VictoriaMetrics, ein Anschluss an InfluxDB wäre aber der naheliegende nächste Schritt. |

Nichts davon ist ein fertiges Produkt mit Support. Es sind die Apps, mit denen wir jeden Tag leben, offen gelegt.
Issues, Ideen und Forks sind willkommen.

<p align="center">
  <a href="https://www.marienfeldt.net">marienfeldt.net</a> ·
  <sub>Viel davon entsteht zusammen mit <a href="https://claude.com/claude-code">Claude Code</a>, und mit Kaffee.</sub>
</p>
