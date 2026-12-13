# AVD-Rechner 2027

Interaktiver Altersvorsorgedepot-Rechner (AVD) 2027 mit Entscheidungsbaum. Inklusive Zulagen, Steuern und Vergleich mit dem ETF-Depot. Läuft komplett lokal im Browser.

👉 **Live-Version: [saurmart.github.io/altersvorsorgedepot-rechner](https://saurmart.github.io/altersvorsorgedepot-rechner/)**

![Vorschau: Fragen, Ergebnis, Verlauf und Expertenmodus](docs/vorschau.png)

> **Stand der Zahlen: Dezember 2026.** Steuertarif 2026 (§ 32a EStG), Förderregeln nach dem Altersvorsorgereformgesetz. Keine Steuer- oder Anlageberatung.

## So funktioniert's

| 1 · Fragen | 2 · Ergebnis | Verlauf | Expertenmodus |
|:---:|:---:|:---:|:---:|
| <img src="docs/01-fragen.png" width="200" alt="Entscheidungsbaum mit acht Fragen"> | <img src="docs/02-ergebnis.png" width="200" alt="Ergebnis: AVD-Wert netto und Faustregel"> | <img src="docs/03-verlauf.png" width="200" alt="Grafik: eingezahlt, Zuschuss vom Staat, Gewinn"> | <img src="docs/04-experte.png" width="200" alt="Expertenmodus mit ETF-Vergleich"> |
| Passt das AVD überhaupt zu dir? | Was bringt es dir in Euro? | Woher kommt das Geld? | AVD gegen ETF-Depot |

1. **Fragen:** Acht kurze Fragen klären, ob das AVD für dich in Frage kommt. Die Antworten füllen den Rechner vor.
2. **Rechner:** In wenigen Schritten siehst du, was zu Rentenbeginn im AVD liegt, wie hoch die Monatsrate ist und wie viel vom Staat kommt.

## Funktionen

**Einfacher Modus** (nur das AVD)
- Grund- und Kinderzulage, Berufseinsteigerbonus, geplante Kinder
- Steuern heute und im Alter, automatisch aus Einkommen und Rente berechnet
- Krankenversicherung im Alter (pflichtversichert oder freiwillig)
- Auszahlplan bis 85 oder länger
- Grafik: eingezahlt, Zuschuss vom Staat, Gewinn
- Faustregel: Bis 150 € im Monat fast immer sinnvoll, alles darüber ist eine Wette

**Expertenmodus** (zusätzlich)
- Vergleich mit einem normalen ETF-Depot
- „Beste Wahl“ und Aufteilung der Sparrate auf AVD und ETF-Depot
- Bestehendes Depot, gesamte Sparrate, steigende Sparrate
- Einmalbetrag zu Rentenbeginn (bis 30 %), Sparerpauschbetrag, Kirchensteuer
- Stresstest mit 500 Börsenverläufen und Zukunftsszenario (höhere Steuern und Kassenbeiträge)

**Außerdem**
- Export als PDF und Excel, Eingaben speichern und laden
- FAQ und Regeln mit Quellen, dazu Videos von Finanztip, Finanzfluss und ZDF
- Hell- und Dunkelmodus (folgt dem Gerät), für Handy und Desktop

## Datenschutz

- Alle Berechnungen laufen im Browser. Die App schickt keine Eingaben an einen Server.
- Eingaben werden nur lokal im Browser gespeichert. Mit „Gespeicherte Eingaben löschen“ ganz unten auf der Seite lässt sich das jederzeit entfernen.
- Kein Tracking, keine Cookies, keine Schriften von Drittanbietern.
- Nur beim PDF- oder Excel-Export werden einmalig Bibliotheken von `cdnjs.cloudflare.com` geladen (jsPDF, SheetJS). Dabei werden keine Eingaben übertragen.
- GitHub Pages verarbeitet technisch die Zugriffe auf die Seite (z. B. IP-Adressen in Server-Logs), nicht aber deine Eingaben.

## Selbst nutzen

Kein Build-Schritt, keine Installation: `index.html` herunterladen und im Browser öffnen.

## Hinweise

- Der Rechner ist eine **Modellrechnung** mit vereinfachten Annahmen (konstante Rendite, Steuertarif von heute, 2 % Inflation bei der Steuer im Alter). Details in der App unter „Regeln → Was der Rechner vereinfacht“.
- Manche Details hängen von den Bedingungen der Anbieter ab, zum Beispiel Teilentnahmen. Die Kosten der Anbieter sind teilweise Annahmen.
- Steuerwerte und Förderregeln ändern sich. Den Stand oben beachten.

## Projektstruktur

```
index.html   die komplette App (HTML, CSS und JavaScript in einer Datei)
docs/        Screenshots für dieses README
README.md    diese Beschreibung
LICENSE      MIT-Lizenz
```

## Lizenz

[MIT](LICENSE) · Made with ❤️ by Matze
