# 30 Days About You

Jeden Tag ein Bild. Die Seite läuft über Vercel und wird bei jedem Commit auf `main` automatisch neu gebaut.

## Neues Bild hinzufügen

1. Bild in den Ordner `images/` hochladen und nach dem Tag benennen, z. B. `images/13.jpg`.
   Erlaubt sind `.jpg`, `.jpeg`, `.png` und `.webp`. Tage 1 bis 30.
2. Optional: In `texte.txt` eine Zeile ergänzen, z. B. `13: Dein Text zum Bild.`
3. Committen. Nach etwa einer Minute ist das Bild auf der Seite.

## Countdown

Bis zum 24.12.2026, 0:00 Uhr (deutsche Zeit) zeigt die Seite nur „Es ist noch nicht Weihnachten!“ und einen Timer.
Danach erscheint automatisch die normale Seite. Der Zeitpunkt steht in `index.html` bei `OPEN_AT`.
Über „Einloggen“ unten rechts kommt man mit dem Passwort schon vorher auf die normale Seite (bis zum Neuladen).

## Dateien

- `index.html` – die Seite
- `images/` – die Bilder der Tage
- `texte.txt` – Bildunterschriften (eine Zeile pro Tag)
- `deko/` – Hintergrundmuster (`1.png` … `12.png`), sonst Schleifen und Herzen
- `vercel.json` – sorgt dafür, dass neue Bilder und Texte sofort sichtbar sind
