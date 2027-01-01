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
| Tür rein/raus & Zauntor auf/zu | T | 🚪 |
| Ein Tier rufen (Folgen an/aus/wechseln) | C | 🐾 |
| Mais ernten | H | 🌾 |
| Tier füttern | G | 🌽 |
| Sitzen / Schlafen / Aufstehen | B | 💺 |
| Springen (zu Fuß & beim Reiten) | Leertaste | 🦘 |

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
- **Ein Tier folgt** 🐾: mit C/🐾 rufst du das Tier in deiner Nähe – genau
  **eins** folgt dir hinterher (auch beim Reiten). Geh zu einem anderen Tier
  und drücke wieder C, um zu wechseln; ohne Tier in der Nähe schickst du den
  Begleiter nach Hause. In Innenräumen wartet er draußen.
- **Sichtbare Türen** 🚪: In Bauernhaus und Scheune gibt es jetzt eine
  richtige Tür mit Rahmen, Klinke und „RAUS"-Schild über der Tür.
- **Schaltbare Zauntore** ⛓️: Alle Weiden und der Hofeingang haben sichtbare
  Holztore mit Torpfosten. Mit T/🚪 in Tor-Nähe auf- und zumachen – auch im
  Sattel. Geschlossen blockiert das Tor, geöffnet ist der Durchgang frei;
  die Tore schwingen animiert auf und zu.
- **26 Tiere** (6 neue: 2 Hühner, 1 Ente, 1 Hase, 1 Schwein, 1 Schaf).
- **Beinanimation**: Pferd und Esel (und alle Vierbeiner) bewegen beim
  Reiten, Folgen und Laufen die Beine im diagonalen Gang.
- **Weiter werfen**: Tiere fliegen jetzt etwas weiter und länger.
- **Springen** 🦘: Beim Reiten mit Leertaste/🦘 springen – Pferd höher als
  Esel, über niedrige Zäune hinweg, mit angezogenen Beinen in der Luft.
- **Hellere Optik**: freundlicherer Himmel, mehr Sonnen- und Umgebungslicht,
  helleres Gras.
- **32 Tiere** (6 weitere: Pferd, Kuh, Ziege, Huhn, Hase, Ente).
- **Sitzen & Schlafen** 💺: Im Bauernhaus ans Bett oder den Stuhl gehen und
  B/💺 drücken – sitzen, im Bett liegen mit 💤 und abdunkelndem Bildschirm.
  Aufwachen mit B/💺 oder einer Richtungstaste.
- **Hof-Helfer** 👩‍🌾: Bäuerin Anna und Bauer Ben arbeiten mit Hacke auf dem
  Maisfeld. Wer in ihrer Nähe ist, bekommt alle paar Sekunden einen
  Maiskolben geschenkt (max. 10 auf Vorrat).
- **Schönere Welt** 🪨: Steinwege mit Steintextur und Steinplatz auf dem Hof,
  Erdwege zu Feld und Scheune, roter Offenstall mit Boxen und Heu,
  verschönerte Scheune (weiße Eckbretter, Fenster, Heuluke, Wetterfahne)
  und rote Zäune/Tore.
- **Springen zu Fuß** 🦘: Leertaste/🦘 funktioniert jetzt auch ohne Tier.
- **Ernten & Füttern** 🌾🌽: Am Maisfeld im Norden H/🌾 drücken (+5 Punkte,
  Mais wächst nach 25 s nach), dann mit G/🌽 ein Tier in der Nähe füttern
  (+10 Punkte, Herzen und Freudenhüpfer). Der Mais-Vorrat steht oben im HUD.
- Kindgerecht: kein Game Over, keine verletzten Tiere, verzeihende
  Steuerung, Highscore wird lokal gespeichert.
