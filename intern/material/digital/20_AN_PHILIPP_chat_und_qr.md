# An Philipp: Hahnke-Chat + Rückmeldung QR-Bogen

## 1. Hahnke-Chat (fertig, bitte hosten)
Datei: `material/digital/hahnke-chat.html` (hängt an). Eine einzige HTML-Datei, keine Abhängigkeiten.

**Bitte:**
- Unter `philsing1.github.io/lh772/hahnke/index.html` ablegen.
- Oben im Script die zwei Platzhalter ersetzen:
  - `video2:` → Link zu Johannes' Video 2 (Waschraum)
  - `portal:` → Link zu deinen Login-Seiten (z. B. `…/lh772/mailbox/`); Babyphone und Kamera-Portal ergänzen, sobald es sie gibt
  - optional `finaleAudio:` → Hahnkes Auflösung
- QR für den Chat auf den Ermittlungsauftrag (B01) setzen.

**Ablauf (zum Testen):** Codewort „Gemälde“ → Plätze/Bereiche nennen („2D“, „Paul“, „Galley“ …) → 8 Siegel: 1G, 2D, 2G, 10D/10G, 10K, WC 2, First-Galley, Cockpit → im Cockpit „Wiederherstellen“ → nach allen Siegeln: Handy-Fund + Video-2-Link → 10 Fallfragen nacheinander → Finale „Herr Kapitän, öffnen Sie den Pilotenkoffer“.
Extras: „Code“ = Decodierscheibe-Erklärung, „Hilfe“ = wie viele Siegel fehlen, „reset spiel“ = Neustart. Fortschritt bleibt im Handy gespeichert.

## 2. QR-Bogen: Korrekturen
Alle 3 Seiten (lotta / mailbox / tim) laufen. Passt inhaltlich. Bitte noch:

1. **Audios nicht über Google Drive.** Auf dem Handy springt sonst die Drive-App bzw. der Drive-Viewer auf (oder eine Anmeldung, falls nicht „jeder mit Link“). MP3s ins Repo legen und direkt in der Seite mit `<audio>` abspielen:
   - `A1_tim-sprachnachricht.mp3` (1:05)
   - `V4_lotta-facecall.mp3` (1:33)
   - `A3_mailbox-miriam.mp3` (0:15, ist ca. 10 dB leiser als die anderen → lauter machen)
2. **Längen anpassen:** Tim-Kärtchen 0:58 → **1:05**, Mailbox-Eintrag 0:12 → **0:15**.
3. **Mailbox:** zweite Nachricht fehlt noch, die Käufer-Nachricht (Fr 08.09.23, ca. 21:55, „Ware morgen früh in Bangkok am Crew-Ausgang“). Audio nehmen wir noch auf; Eintrag kannst du schon anlegen.
4. **Startseite** `lh772/` zeigt „Seite nicht gefunden“. Egal, solange niemand dort landet; sonst einfach auf Telecomi-Optik umleiten.
5. PIN-Login der Mailbox bitte einmal selbst durchtesten.

## 3. Entscheidung Login-Seiten
Statt einer gemeinsamen Login-Seite bleiben es deine einzelnen Seiten (mailbox, später babyphone, kamera). Der Chat verlinkt darauf.

## 4. Zwei neue Seiten (fertig gebaut, bitte 1:1 hochladen)
Die QR-Codes im Kabinenplan zeigen schon auf diese Adressen, also **genau so** ablegen:
- `material/digital/kamera/` → `lh772/kamera/` (index.html + 8 JPGs). Kamera-Portal: Login, 5 sichtbare Aufnahmen, 3 gelöschte; Wiederherstellungscode nennt Hahnke im Chat.
- `material/digital/testament/` → `lh772/testament/` (index.html). Es fehlen noch `testament.mp3` und `testament_standbild.jpg` im selben Ordner.
- `material/digital/hahnke-chat.html` → `lh772/hahnke/index.html` (QR liegt in `material/ersatz/qr/QR_hahnke.png`, kommt auf B01).
- `material/digital/kabinenplan/` → `lh772/plan/` (index.html + img/). Digitaler Kabinenplan: Siegel antippen → Abfrage „von Hahnke freigegeben?“ → Inhalt klappt auf. Im Galley-Siegel ist noch der Platzhalter `DIKTIERGERAET_LINK` drin.
- Mailbox: bitte die lauter gemachten Dateien aus `material/ersatz/audio/` nehmen (A3 Miriam, A4 Käufer 21:55).
