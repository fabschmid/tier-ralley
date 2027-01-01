# 🐴 Bauernhof-Welt 🐔

Offene 3D-Bauernhof-Welt für Kinder (Three.js): alle Hoftiere entdecken,
streicheln für Punkte, kleine Tiere hochheben und sanft werfen, auf Pferd
und Esel reiten, in Bauernhaus und Scheune hineingehen und alle Tiere
hinter sich herlaufen lassen.

## Spielen

`index.html` im Browser öffnen – **Internet nötig** (Three.js wird von einem
CDN geladen) – oder auf GitHub Pages:
<https://fabschmid.github.io/tier-ralley/bauernhof/>

## Steuerung

| Aktion | Tastatur | Touch |
|---|---|---|
| Laufen | WASD / Pfeiltasten | ▲ ▼ ◀ ▶ |
| Streicheln (halten) | E | 💚 |
| Hochheben / Hinstellen | F | ✋ |
| Sanft werfen | Q | 🤾 |
| Reiten / Absteigen | R | 🏇 |
| Tür: rein / raus | T | 🚪 |
| Alle Tiere rufen (Folgen an/aus) | C | 🐾 |

## Spielidee

- **11 Tierarten**: Pferd, Esel, Kuh, Schwein, Schaf, Ziege, Huhn, Ente,
  Hase, Katze, Hund – in einer Welt mit Bauernhaus, Scheune, Silo,
  Weiden mit Zäunen, Teich, Maisfeld, Heubalen und Bäumen.
- **Streicheln = Punkte**: +10 pro Streicheleinheit, +60 beim ersten Mal
  pro Tierart (Neuentdeckungs-Bonus). Die Tierleiste oben zeigt, welche
  Arten schon gestreichelt wurden. Herzen inklusive!
- **Hochheben & Werfen**: kleine Tiere lassen sich tragen und sanft werfen –
  sie landen weich, bekommen Herzen und hüpfen weiter. Große Tiere sind
  zu schwer.
- **Reiten**: Pferd (schnell) und Esel; beim Galopp gibt es Extrapunkte.
- **Begehbare Häuser** 🚪: vor der Tür des Bauernhauses oder der Scheune
  stehen und T/🚪 drücken. Drinnen gibt es Möbel (Tisch, Bett, Bilder,
  Teppich) bzw. Heubalen und Tierboxen – Wände und Möbel sind solid.
  Mit T/🚪 an der Innentür geht es wieder nach draußen. Im Sattel geht
  das Hineingehen nicht (erst absteigen).
- **Folgen-Modus** 🐾: mit C/🐾 rufen alle Tiere – sie laufen in Formation
  hinter dem Spieler her (auch beim Reiten). Nochmal drücken schickt sie
  zurück auf ihre Weiden. In Innenräumen warten sie draußen.
- Kindgerecht: kein Game Over, keine verletzten Tiere, verzeihende
  Steuerung, Highscore wird lokal gespeichert.
