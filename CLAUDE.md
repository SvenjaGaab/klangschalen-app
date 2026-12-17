# CLAUDE.md: Klangschalen-App

## Worum es geht
Kleine PWA für Klangschalen-Meditation, für Svenja und ihre Frau, privat genutzt.
Ablauf: Klangschale auswählen, Timer stellen, am Ende erklingt die Schale.
Beide nutzen Android und haben die App als PWA auf dem Homescreen.
Soll kostenlos bleiben.

## Technik
- Reines HTML/JS ohne Build: `index.html` (Oberfläche, Timer, Audio), `manifest.json`, `sw.js` (Offline-Cache)
- Sounds: `tibetisch.mp3`, `klassisch.mp3`, `ombu.mp3`. Zwei sind von Pixabay Sounds, eine hat Svenja selbst aufgenommen (welche, ist hier noch nicht notiert, bei Svenja nachfragen)
- Neue Schale: Zeile in `BOWLS` in `index.html`, Dateiname in die Liste in `sw.js`, Versionsnummer `V` in `sw.js` hochzählen
- Bei jeder Änderung an gecachten Dateien `V` in `sw.js` hochzählen, sonst sehen die Handys die alte Version

## Hosting
- Privates GitHub-Repo SvenjaGaab/klangschalen-app, Netlify deployt automatisch aus `main` (kein Build-Befehl, Publish directory `.`)
- Jeder Push auf `main` geht live. Commits, die nicht live gehen sollen (z. B. nur Doku), bekommen `[skip netlify]` in die Commit-Nachricht

## Offene Ideen
- App eventuell öffentlich laufen lassen, dann die Sounds korrekt credieren (Pixabay-Lizenz prüfen)

## Arbeitsweise mit Svenja
- Deutsch, kurz, direkt. Technische Schritte einfach und bis auf Klick-Ebene erklären
- Keine Gedankenstriche in Texten
- Vorher sagen, was geändert wird, und auf ihr Okay warten. Kein Push ohne Okay
- Kleine Schritte, Ergebnis zeigen, dann weiter
- Nichts erfinden
