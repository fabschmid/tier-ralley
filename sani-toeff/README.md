# 🚑 Sanitäts-Töff

3D-Fahrspiel für Kinder: Mit dem Sanitäts-Töff durch die Stadt fahren und
Menschen in Not helfen – mit echtem 3D (Three.js), Schatten und Verkehr.

## Spielen

`index.html` im Browser öffnen – **Internetverbindung nötig** (die 3D-Engine
Three.js wird von einem CDN geladen) – oder nach dem Merge auf GitHub Pages:
<https://fabschmid.github.io/tier-ralley/sani-toeff/>

## Steuerung

| Aktion | Tastatur | Touch |
|---|---|---|
| Gas / Bremse | ↑ ↓ oder W S | ▲ ▼ |
| Lenken | ← → oder A D | ◀ ▶ |
| Helfen (gedrückt halten) | Leertaste | ➕ |
| Martinshorn | H | 🚨 |

## Spielidee

- Zum Einsatzort mit dem roten Kreuz fahren, anhalten und ➕ gedrückt halten.
- Je schneller geholfen wird, desto mehr Punkte (100–150 pro Einsatz).
- Material (3 🩹) ist begrenzt: Ist es leer, an der Zentrale (großes Kreuz)
  anhalten und auffüllen.
- Geduld-Balken pro Einsatz: Läuft er ab, wartet die Person nicht mehr
  (kein Game Over, es kommt einfach ein neuer Einsatz).
- Schwierigkeit steigt sanft: alle 3 Hilfe-Einsätze eine neue Stufe mit
  mehr Verkehr und kürzerer Geduld (min. 25 s, max. 5 Autos).
- Im Grün ist der Töff langsam – auf der Straße bleiben lohnt sich.
- Highscore wird lokal gespeichert (🏆).
