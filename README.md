# Website IG Diessbach (igdiessbach.ch)

Neue Website der Interessengemeinschaft Diessbach, gebaut mit [Astro](https://astro.build) und gehostet auf [Netlify](https://www.netlify.com).
Grundlage: [`docs/IGD-Website-Relaunch-Briefing.md`](docs/IGD-Website-Relaunch-Briefing.md).

## Stand

| Phase | Inhalt | Status |
|---|---|---|
| 1 – Grundgerüst | Astro-Projekt, Design-System, Layout, Navigation, Netlify-Konfiguration | ✅ erledigt |
| 2 – Inhalte | Alle Seiten mit Texten, Chronik aus Archiv, Impressum/Datenschutz | 🟡 grösstenteils erledigt |
| 3 – Funktionen | Formulare, Anmeldung, .ics, CMS + Logins, täglicher Rebuild | ✅ erledigt und eingerichtet |
| 4–5 | Review und Launch-Vorbereitung | 🟡 laufend |
| 6 | **Go-live vorgezogen auf Anfang Januar 2027** (Entscheid 4.12.2026), offizielle Präsentation an der 20. HV (13.5.2027), danach laufende Weiterentwicklung | geplant |

Alles, was noch fehlt, ist auf der Test-Adresse als orange gestrichelter Kasten **«Platzhalter»** markiert. Unter igdiessbach.ch (live) werden diese Kästen automatisch ausgeblendet, ebenso die Abschnitte Leistungsbilanz (bis Inhalte da sind) und WhatsApp-Kanal (bis ein Link eingetragen ist).

## Wo ist was?

| Was | Wo |
|---|---|
| Personen (Namen, Rollen, Anliegen, Zitate) | `src/data/personen.json` |
| Porträts (4:5, gleicher Dateiname wie in personen.json) | `src/assets/personen/` |
| Gruppenfoto, Kampagnenbilder | `src/assets/kampagne/` |
| Anlässe (eine Datei pro Anlass) | `src/content/anlaesse/` |
| Beiträge «Aktuelles» | `src/content/aktuelles/` |
| Gemeindeversammlungen mit Empfehlungen | `src/content/gemeindeversammlungen/` |
| Chronik | `src/data/chronik.json` |
| Statuten und weitere PDFs | `public/dokumente/` |
| Fotos der Anlässe | `src/assets/anlaesse/` |
| Vereinsadresse, E-Mail, WhatsApp-Link, Menü | `src/lib/site.ts` |
| Farben, Schrift, Grundstil | `src/styles/global.css` |
| Logo (SVG, nachgezeichnet) | `src/components/Logo.astro` |
| Logo-Original (JPG) | `design/logo/` |
| Weiterleitungen alte Jimdo-Adressen | `netlify.toml` |
| Formulare (Kontakt, Anliegen, Mitglied, Anmeldung) | `src/components/Formular.astro`, Danke-Seite `src/pages/danke.astro` |
| Kalender-Dateien (.ics) | `src/pages/anlaesse/[slug].ics.ts` |
| Pflege-Programm (Sveltia CMS) | `public/admin/config.yml`, aufrufbar unter `/admin/` |
| Täglicher Rebuild | `.github/workflows/taeglicher-rebuild.yml` |
| Kurzanleitung Pflege-Programm (für den Vorstand) | `docs/anleitung-pflege/` (Markdown und PDF) |

Vergangene Anlässe wandern automatisch in die «Rückblicke». Die Seite ist bis zum Go-live für Suchmaschinen gesperrt. Sie wird erst freigegeben, sobald sie unter `igdiessbach.ch` läuft.

## Für Entwickler

```bash
npm install
npm run dev       # lokale Vorschau auf http://localhost:4321
npm run build     # fertige Website in dist/
```

Hilfsskripte:
- `node scripts/favicons.mjs`: erzeugt die Favicons aus dem Logo-Zeichen
- `node scripts/og-bild.cjs`: erzeugt das WhatsApp-Vorschaubild `public/og-standard.png` (vorher `npm run build && npm run preview` starten)

## Einrichtung (einmalig, durch Lorenz) – ✅ erledigt am 1.11.2026

1. **Formulare:** Netlify → Projekt → *Forms* → Formularerkennung aktivieren; unter *Form notifications* E-Mail-Benachrichtigung an die gewünschte Adresse.
2. **Täglicher Rebuild:** Netlify → *Build & deploy* → *Build hooks* → Hook erstellen; URL in GitHub als Secret `NETLIFY_BUILD_HOOK` speichern.
3. **Pflege-Programm:** GitHub-OAuth-App erstellen (Redirect URI `https://api.netlify.com/auth/done`, «Expire user access tokens» aus), in Netlify unter *Access & security → OAuth* als GitHub-Provider eintragen. Pflegende brauchen ein GitHub-Konto mit Schreibrecht auf das Repo.

## To-do (offene Punkte)

- [ ] WhatsApp-Kanal eröffnen, Link in `src/lib/site.ts` eintragen
- [ ] Logo als Vektordatei (liefert Lorenz) – bis dahin nachgezeichnetes SVG
- [ ] Zitate «Darum engagiere ich mich» je Person
- [ ] Leistungsbilanz 2023–2026 (3–5 Punkte)
- [ ] Ressorts Gemeinderat 2027–2030 und Ergebnis Gemeindepräsidium (22.11.2026)
- [ ] Gemeindewappen: Erlaubnis der Gemeinde – Anfrage am 4.12.2026 verschickt, **Antwort ausstehend**
- [ ] Hochaufgelöstes Dorffoto für die Startseite
- [ ] Zeit/Ort Apfelchüechli-Plausch 22.1.2027 und 20. HV 13.5.2027, Traktanden GV 1.12.2026
- [ ] Impressum und Datenschutz vom Vorstand prüfen lassen
- [ ] Funktionsadressen info@ / praesidium@ / anlaesse@ einrichten
- [ ] Antwortfrist bei «Ihr Anliegen» (Vorschlag: innert zwei Wochen) bestätigen
- [x] Jimdo: Empfänger des alten Kontaktformulars auf info@igdiessbach.ch umgestellt (3.11.2026)
- [x] Jimdo: Vertragspartner auf den Verein geändert – von beiden Seiten unterzeichnet und von Jimdo umgesetzt (Dezember 2026)
- [x] Domain-Inhaber: Zustimmung des bisherigen Inhabers liegt schriftlich vor (4.11.2026, Formular «Änderung des Vertragsinhabers» inkl. Domains); Original bei den Vereinsunterlagen, nicht im Repo
- [x] Domain-Kontaktdaten (WHOIS) auf den Verein geändert, mit gültiger Telefonnummer und E-Mail ausserhalb von igdiessbach.ch (Dezember 2026)
- [x] Jimdo: E-Mail geprüft (3.11.2026) – keine Postfächer, keine Weiterleitungen vorhanden. Neu eingerichtet und getestet: Weiterleitung **info@igdiessbach.ch → Lorenz**
- [x] Jimdo: Kündigung geprüft – möglich «zum Ende der Vertragslaufzeit 09.07.2027». **Jetzt noch nicht kündigen, keine Zahlungsmethode hinterlegen.**
- [ ] Dezember 2026: **eigenes Hosttech-Kundenkonto für den Verein** eröffnen (Login mit privater Adresse, nicht @igdiessbach.ch; Zugangsdaten bei den Vereinsunterlagen); prüfen, ob E-Mail-Weiterleitungen ohne Hosting möglich sind
- [ ] Ende Dezember 2026: in Jimdo «Transfercode anfordern», Domain zu Hosttech übertragen; **gleich danach** Weiterleitung info@ bei Hosttech anlegen; DNS zuerst weiter auf Jimdo zeigen lassen
- [ ] Bis spätestens Juni 2027: Jimdo-Paket per 09.07.2027 kündigen – **niemals «Domain löschen» wählen** (auf der Kündigungsseite vorausgewählt)
- [ ] Anfang Januar 2027 (Go-live): DNS bei Hosttech auf Netlify umstellen, Domain in Netlify hinzufügen, HTTPS prüfen; Beitrag «Unsere neue Website ist online» freigeben; Jimdo bleibt bis 9.7.2027 als Rückfallebene
- [ ] Vor dem Go-live: Freigabe Impressum/Datenschutz durch den Vorstand (per WhatsApp mit Frist)
- [ ] Vor dem Go-live: GitHub-Projekt in ein Vereinskonto verschieben
- [ ] Beim Go-live: Michaela und Helena für das Pflege-Programm freischalten (GitHub-Konto erstellen, als Collaborator einladen, Einladung annehmen)
- [ ] Beim Go-live: E-Mail-Benachrichtigung der Formulare von Lorenz auf die Funktionsadressen umstellen
- [ ] Beim Go-live: in der GitHub-OAuth-App «IG Diessbach Pflege» die Homepage-URL auf igdiessbach.ch ändern
