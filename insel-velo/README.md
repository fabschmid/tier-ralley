# 🏝️ Insel-Velo-Abenteuer 🚲

Ein eigenständiges, kinderfreundliches 3D-Abenteuer mit drei Inseln – bewusst
**nicht im Bauernhof** und unabhängig von den anderen Spielen.

> Grafik: detailreicher, stilisierter 3D-Stil mit Terrain, Wasser, Wolken und
> Animationen – nicht fotorealistisch.

## Spielen

`index.html` in einem modernen Browser öffnen – **Internet nötig**, weil
Three.js von einem CDN geladen wird – oder nach dem Merge auf GitHub Pages:
<https://fabschmid.github.io/tier-ralley/insel-velo/>

## Steuerung

| Aktion | Tastatur | Touch/Bildschirm |
|---|---|---|
| Pedalieren | W / ↑ | ▲ |
| Bremsen / rückwärts | S / ↓ | ▼ |
| Lenken | A D / ← → | ◀ ▶ |
| Springen | Leertaste | 🦘 |
| Absteigen / in Velo-Nähe wieder aufsteigen | F | 🚶/🚲 |
| Boot-Menü am Dock | E | 🚤 |
| Insel auswählen | 1, 2 oder 3 im Boot-Menü | Insel-Knopf |
| Zurück zum Dock | R | ↺ |
| Ton an/aus | M | 🔊/🔇 |
| Boot-Menü schließen | Esc | „Zurück zum Spiel“ |

## Absteigen und zu Fuß gehen

Mit **F** oder dem **🚶-Button** steigst du ab. Das Velo bleibt an seiner
Position stehen und die Figur wechselt in einen langsameren Geh-Modus. Gehe
zum abgestellten Velo und drücke **F** oder den jetzt als **🚲** angezeigten
Button, um wieder aufzusteigen. Das Aufsteigen funktioniert nur in einem
Umkreis von 3,2 Einheiten und nicht während eines Sprungs. **R** bringt dich
außerhalb der Bootfahrt mit dem Velo zurück ans Dock.

## Die drei Inseln

- **Pump-Track-Insel 🍲:** eine geschlossene Welle-Strecke mit rot-weißen
  Begrenzungen, Startbogen und sechs bunten **Töpfen als Hindernissen**.
  Auf der Strecke gibt es einen Pump-Boost; eine volle Runde bringt 100 Punkte.
  Vier weitere Töpfe stehen als Dekoration am Topf-Café und am Weg.
- **Berg-Insel ⛰️:** zwei überlagerte Berge, ein geschwungener Erdweg,
  Felsen, Tannen und eine rote Gipfel-Fahne. Das Velo folgt der Terrainhöhe;
  bergauf wird es langsamer, bergab rollt es schneller. Der Gipfel bringt
  einmalig 150 Punkte.
- **Palmen-Insel 🌴:** Palmen, Strand, Sonnenschirme, eine Muschel-Hütte und
  sechs sammelbare Muscheln (je 25 Punkte).

## Bootreisen

Am Dock **E** oder 🚤 drücken und eine andere Insel auswählen. Das Boot fährt
animiert über das Wasser, erzeugt Wellen und bringt dich zum Dock der Zielinsel.
Die erste Ankunft auf jeder Insel gibt 50 Punkte. Ohne Docknähe lässt sich das
Boot-Menü nicht öffnen. Zu Fuß muss man zuerst zum Velo zurückkehren und
aufsteigen. Während der Fahrt sind die Velo-Steuerung und das Boot-Menü
gesperrt. Die Routen zur Palmen-Insel führen über einen südlichen
Wasser-Wegpunkt; automatisierte Tests prüfen alle sechs Fahrtrichtungen auf
ausreichend Abstand zu allen Inselrändern.

## Kindgerecht und technisch

- Keine Verletzungs- oder Game-over-Mechanik: Ein Topf bremst nur kurz und
  wackelt lustig; Wasser blockiert die Weiterfahrt sanft.
- Tastatur und Touch sind verdrahtet; der Highscore wird lokal gespeichert.
- Reine Spiellogik ist von Three.js getrennt und mit Node testbar.
- Getestet wurden Inseldefinitionen, Dock- und Wasserpositionen, Bootdauer,
  Steigungen, Pump-Track-Wellen und Rundenzählung, Sprungphysik sowie ein
  Smoke-Test der kompletten Spieldatei mit simulierter Three.js-Umgebung sowie
  mit echten Three.js-Geometrien und -Materialien. Zusätzlich wurden Gipfel-
  und Pump-Track-Erreichbarkeit mit Fahrphysik geprüft. Eigene Tests decken
  Absteigen, Geh-Bewegung, stehen bleibendes Velo, Nahbereich beim Aufsteigen,
  F-Taste, Touch-Button sowie Sprung- und Boot-Sperren ab. Eine visuelle
  Browser-Prüfung war in der Sandbox nicht verfügbar.
