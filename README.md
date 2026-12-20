### Moin

Tagsüber mach' ich Dinge bei [AS9136](https://github.com/wobcom). Abends bastel ich an unserem Zuhause.
Dabei sind ein paar Apps entstanden, die wir jeden Tag benutzen.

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

Die Namen sind dänisch.

- **Styr** heißt Steuerung. *Have styr på noget* sagt man, wenn man etwas im Griff hat.
- **Pleje** heißt Pflege.
- **Vink** heißt Wink oder Hinweis.
- **Klap** heißt Klappe. Davon hat unsere Flipdot-Tafel 1840 Stück.
- **Torterei** ist kein Dänisch. So heißt die Tortenmanufaktur, deren Kundenbuch die App führt.

Gebaut sind alle gleich, mit SvelteKit in Docker, Anmeldung per OpenID Connect, Push und Metriken.
Auf iPhone und iPad liegen sie als Web-App auf dem Home-Bildschirm.

### Wie sie zusammenhängen

- Pleje liest die Batteriestände aus Home Assistant und gleicht sie mit dem Vorrat in Styr ab. Was fehlt, setzt ein Knopf auf die Einkaufsliste. Nach einem Wechsel bucht Pleje die Batterie in Styr aus.
- Wartung richtet sich nach Zählern aus Home Assistant, etwa Getränke bis zum Entkalken oder Läufe der Spülmaschine. Springt ein Zähler zurück, trägt Pleje die Wartung selbst als erledigt ein.
- Pleje schreibt Metriken, vmalert macht daraus Alarme, Vink schickt sie aufs Handy. Ist das Problem behoben, verschwindet die Mitteilung wieder.
- Klap schreibt über Home Assistant auf die Flipdot-Tafel. Ruhezeiten und Vorrang regelt die Integration [fluepdot-ha](https://github.com/Subnet-Zero/fluepdot-ha).
- Torterei hängt an nichts davon, teilt aber das Gerüst.

Geplant ist, dass Vink und Styr auf die Tafel schreiben, Alarme und den Küchentimer. Pleje soll Anleitungen aus Paperless zeigen.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zusammenspiel-dunkel.svg?v=2">
    <img src="assets/zusammenspiel-hell.svg?v=2" width="100%" alt="Home Assistant liefert Zähler und Batterien an Pleje und die Liste an Styr, VictoriaMetrics liefert Läufe an Pleje und Alarme an Vink, Pleje und Styr teilen den Batterievorrat, Klap schreibt über Home Assistant auf die Tafel. Bald schreiben auch Styr und Vink auf die Tafel. Alle fünf teilen ein Gerüst.">
  </picture>
</p>

### Voraussetzungen

| Vorhanden | Dann geht |
|---|---|
| Home Assistant | Styr, Pleje mit Zeitplänen, Zählern und Batterien, Klap mit einer Flipdot-Tafel |
| VictoriaMetrics oder Prometheus | Pleje zählt Läufe seit der letzten Wartung |
| vmalert oder Alertmanager | Vink |
| InfluxDB | noch nicht |

Fertige Produkte sind das nicht. Wir benutzen sie, und vielleicht kann jemand etwas davon gebrauchen.

<p align="center"><sub><a href="https://www.marienfeldt.net">marienfeldt.net</a> · gebaut mit Claude Code</sub></p>
