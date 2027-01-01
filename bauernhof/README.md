# 🐴 Bauernhof-Welt 🐔

Eine große, detailliertere 3D-Bauernhof-Welt für Kinder (Three.js): 32 Tiere
in 11 Arten entdecken, streicheln für Punkte, kleine Tiere hochheben und sanft
werfen, reiten, Häuser betreten, ernten, füttern und Minispiele spielen.

> Grafik: bewusst kinderfreundlicher, detailreicher 3D-Stil – nicht fotorealistisch.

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
| Ein Tier rufen / wechseln / nach Hause schicken | C | 🐾 |
| Timing-Ernte starten | H | 🌾 |
| Zielwurf-Füttern starten | G | 🌽 |
| Sitzen / Schlafen / Aufstehen | B | 💺 |
| Springen (zu Fuß & beim Reiten) | Leertaste | 🦘 |
| Minispiel: Aktion auslösen | Leertaste / Enter | großer Aktionsbutton |
| Minispiel abbrechen | Esc | „Abbrechen“ |

## Die große Welt

- **Obstgarten im Westen** mit Apfelbäumen und Bienenstöcken.
- **Gemüsegarten im Osten** mit Karotten, Kohl, Kürbissen und Vogelscheuche.
- **Blumenwiese im Süden** mit Picknickdecke, Korb, großer Eiche und
  animierten Schmetterlingen.
- Steinwege und ein Steinplatz, Erdwege, roter Offenstall, verschönerte
  Scheune mit Wetterfahne sowie rote Zäune und schaltbare Tore.
- Detailliertere Modelle mit runden Körpern, Augen, Hufe und Gefieder,
  Himmelsverlauf, fernen Hügeln, weicheren Wolken und ACES-Tonmapping.

## Minispiele

- **Timing-Ernte** 🌾: H/🌾 in Mais-Nähe drücken. Den roten Marker mit
  Leertaste/Enter oder dem Aktionsbutton im grünen Feld stoppen.
  Guter Treffer: **+8 Punkte**, perfekter Treffer in der Mitte: **+15**.
  Der Mais wächst nach 25 Sekunden nach.
- **Zielwurf-Füttern** 🌽: G/🌽 in Tier-Nähe drücken. Das Zielkreuz in der
  Mitte der Scheibe treffen. Guter Treffer: **+10 Punkte**, Volltreffer:
  **+20**, dazu Herzen und ein Freudenhüpfer.
- Fehlversuche kosten **keinen Mais** und die Pflanze bleibt stehen.
  **Esc** oder „Abbrechen“ beendet jedes Minispiel ohne Strafe.
  Während eines Minispiels pausiert die Welt.

## Weitere Aktivitäten

- **Streicheln** 💚: +10 Punkte, erste Streicheleinheit pro Tierart +60.
- **Hochheben & sanftes Werfen** ✋🤾: kleine Tiere landen weich und hüpfen
  weiter; große Tiere sind zu schwer.
- **Reiten** 🏇: Pferd und Esel, jetzt mit erhöhtem Tempo; Galopp gibt
  Extrapunkte. Auch zu Fuß ist das Tempo erhöht, die Lenkung wurde
  entsprechend angepasst.
- **Ein Begleiter** 🐾: genau ein Tier folgt, Wechsel durch Näherkommen zu
  einem anderen Tier; es holt auch beim schnelleren Galopp auf.
- **Begehbare Häuser** 🚪 und **schaltbare Zauntore** ⛓️, auch im Sattel.
- **Sitzen & Schlafen** 💺 im Bauernhaus, mit 💤 und Abdunklung.
- **Hof-Helfer** 👩‍🌾: Bäuerin Anna und Bauer Ben schenken in ihrer Nähe
  Maiskolben (Geschenk-Vorrat max. 10).
- **Längere, dickere Arme** sind reine Optik mit Arm-Schwung beim Laufen.
  **Alle Interaktionsreichen bleiben unverändert.**

Kindgerecht: kein Game Over, keine verletzten Tiere, Fehlversuche ohne
Verlust, Highscore wird lokal gespeichert.
