# the-Leinhos-l4yer

Persönliches, zweisprachiges IT-Portfolio als statische Webseite für Cloudflare Pages.

## Betriebshinweise

### Datumsgesteuerter Rollenwechsel ab 01.01.2027

Aktuelle Position: ZIEGRA Eismaschinen GmbH, IT-Systemadministrator.
Neue Position: Michael Wessel Informationstechnologie GmbH, Hauptansprechpartner und externer IT-Berater für sieben Kunden.

Die Anzeige schaltet automatisch um, sobald das Systemdatum des Besuchers den 01.01.2027, 00:00 Uhr deutscher Zeit erreicht.

- Stellschraube: ROLE_SWITCH_AT in script.js, Wert Date.parse('2027-01-01T00:00:00+01:00').
- Im HTML markieren data-role-state="current" und data-role-state="future" die beiden Zustände. Der Zukunftsstand trägt zusätzlich das Attribut hidden.
- Ohne JavaScript bleibt der Stand von 2026 sichtbar (Fail-safe).
- Der Zustand wird beim Laden gesetzt und danach jede Minute erneut geprüft, damit ein über Mitternacht geöffneter Tab korrekt umschaltet.

### Nach dem Wechsel manuell nachziehen

1. index.html: JSON-LD (jobTitle, worksFor) auf die neue Position ändern. Strukturierte Daten werden von Suchmaschinen nicht zuverlässig aus JavaScript übernommen, deshalb steht dort der statische Stand.
2. index.html: meta description und og:description an die neue Rolle anpassen.
3. sitemap.xml: lastmod aktualisieren.
4. Optional: Versionsangabe im Footer pflegen.

### Indexierung (Suchmaschinen)

- robots.txt: Allow: / mit Sitemap-Verweis.
- _headers: in der Produktion kein X-Robots-Tag.
- index.html: meta robots mit index, follow, max-image-preview:large.
- impressum.html und datenschutz.html: bewusst noindex, nofollow, noarchive, damit die Privatadresse nicht in Suchergebnissen erscheint. Beide Seiten bleiben über den Footer unmittelbar erreichbar.
- Kanonische URL: https://the-leinhos-l4yer.pages.dev/ . Bei eigener Domain in index.html (canonical, og:url), robots.txt und sitemap.xml austauschen.
- Dev-Branch: dort in _headers zusätzlich X-Robots-Tag: noindex, nofollow, noarchive setzen und beim Merge nach main nicht übernehmen.

### Lokale Entwicklung

Statische Dateien, kein Build-Schritt. Lokal testen:

    python3 -m http.server 8000

Das Kontaktformular benötigt Cloudflare Pages Functions unter /api/contact sowie die Umgebungsvariablen BREVO_API_KEY, TURNSTILE_SECRET, CONTACT_RECIPIENT und CONTACT_SENDER_EMAIL. Zusätzlich prüft contact.js den Origin gegen die erlaubten Hosts. Lokal ist der Formularversand daher nicht funktionsfähig.
