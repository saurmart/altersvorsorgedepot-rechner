# AVD-Rechner 2027

Interaktiver Entscheidungsbaum und Rechner für das neue **Altersvorsorgedepot (AVD)**, das ab dem 1. Januar 2027 die Riester-Rente ablöst.

Live-Version: https://saurmart.github.io/altersvorsorgedepot-rechner/

Die App beantwortet zwei Fragen:

1. **Passt das AVD zu mir?** Acht kurze Fragen (Entscheidungsbaum)
2. **Was bringt es mir in Euro?** Rechner mit Zulagen, Steuern, Krankenversicherung und Auszahlung

> **Stand der Zahlen: Dezember 2026.** Steuertarif 2026 (§ 32a EStG), Förderregeln nach dem Altersvorsorgereformgesetz.

## Funktionen

- **Einfacher Modus:** nur das AVD, in vier Schritten
- **Expertenmodus:** zusätzlich Vergleich mit einem normalen ETF-Depot, „Beste Wahl“ und Aufteilung auf Töpfe, bestehendes Depot, steigende Sparrate, Einmalbetrag, Sparerpauschbetrag, Stresstest (Monte Carlo) und Zukunftsszenario
- Grund- und Kinderzulage, Berufseinsteigerbonus, Günstigerprüfung, geplante Kinder
- Steuersätze heute und im Alter automatisch aus Einkommen und Rente
- Grafiken zum Verlauf (eingezahlt, Zuschuss vom Staat, Gewinn)
- Export als PDF und Excel, Speichern und Laden der Eingaben als JSON
- FAQ und Regeln mit Quellenangaben
- Hell- und Dunkelmodus (folgt der Geräteeinstellung), für Handy und Desktop gebaut

## Benutzung

Es gibt keinen Build-Schritt und keine Abhängigkeiten, die man installieren muss. `index.html` im Browser öffnen, fertig.

### Als Webseite veröffentlichen (GitHub Pages)

1. Repository auf GitHub anlegen und alle Dateien hochladen
2. **Settings → Pages → Build and deployment**
3. Source: **Deploy from a branch**, Branch: `main`, Ordner: `/ (root)`, speichern
4. Nach ein bis zwei Minuten ist die App erreichbar unter `https://<dein-benutzername>.github.io/<repo-name>/`

## Datenschutz

- Alle Berechnungen laufen im Browser. Die App schickt keine Eingaben an einen Server.
- Eingaben werden nur lokal im Browser gespeichert (`localStorage`). Mit „Gespeicherte Eingaben löschen“ ganz unten auf der Seite lässt sich das jederzeit entfernen.
- Kein Tracking, keine Cookies, keine eingebundenen Schriften von Drittanbietern.
- Nur beim PDF- oder Excel-Export werden einmalig Bibliotheken von `cdnjs.cloudflare.com` geladen (jsPDF, jspdf-autotable, SheetJS). Dabei werden keine Eingaben übertragen.
- Beim Hosting über GitHub Pages verarbeitet GitHub technisch die Zugriffe (z. B. IP-Adressen in Server-Logs). Das betrifft das Ausliefern der Seite, nicht die Eingaben.

## Wichtige Hinweise

- **Keine Steuer- oder Anlageberatung.** Der Rechner ist eine Modellrechnung mit vereinfachenden Annahmen (konstante Rendite, Steuertarif von heute, Inflation pauschal 2 % bei der Steuer im Alter). Einzelheiten stehen in der App unter „Regeln → Was der Rechner vereinfacht“.
- Einige Details des AVD hängen von den späteren Bedingungen der Anbieter ab (z. B. Teilentnahmen). Anbieterkosten sind teilweise Annahmen.
- Steuerwerte und Förderregeln ändern sich. Vor Nutzung den Stand oben prüfen.

## Impressum

Wer die Seite in Deutschland öffentlich und nicht rein privat anbietet, braucht unter Umständen ein Impressum (§ 5 DDG). Dafür liegt die Vorlage `IMPRESSUM.md` bei. Ob eine Pflicht besteht, im Zweifel rechtlich prüfen lassen.

## Projektstruktur

```
index.html     die komplette App (HTML, CSS und JavaScript in einer Datei)
README.md      diese Beschreibung
LICENSE        MIT-Lizenz
IMPRESSUM.md   Vorlage, nur bei Bedarf ausfüllen
.nojekyll      sorgt dafür, dass GitHub Pages die Datei unverändert ausliefert
```

## Lizenz

[MIT](LICENSE). Made with ♥ by Matze.
