# Garten24h: redaktionelle Pflege

Öffentliche Website: https://www.garten24h.de
GitHub: marketingDUO/garten_24h, Branch main. Der vorhandene Workflow .github/workflows/deploy.yml veröffentlicht dist/ über die hinterlegten Hetzner-Secrets per SFTP. Diesen funktionierenden Workflow erhalten. Nicht auf eine andere Domain oder einen neuen Hosting-Dienst wechseln.
Sites-Projekt: appgprj_6a9fd4acd6648191ab03f61be226cf50. Auch die Sites-Fassung aktuell halten; der aktuelle öffentliche GitHub-Stand enthält die Ladezeit-Optimierungen und ist die Grundlage für Content-Updates.

## Jede Woche
- Genau einen eigenständigen, nützlichen deutschsprachigen Beitrag erstellen, passend zur Saison und zu Garten24h: Bewässerung, Hunter/Rain Bird, Regnertypen, Steuerung/Sensoren, Mähroboter, Rollrasen, Gartenpflege, Heckenschnitt oder Baumarbeiten.
- Zuerst content/garden-articles.json lesen. Keine Themen wiederholen; keine erfundenen Referenzprojekte, Leistungen, Preise, Produktmerkmale oder Sicherheitsversprechen.
- Eigene Formulierungen. Keine Quellenlisten oder externen Links im Beitrag. Technische oder rechtliche Details bei Bedarf anhand verlässlicher Informationen prüfen, aber keine exakten gefährlichen Arbeitsanleitungen oder pauschalen Rechtsbehauptungen ergänzen.
- Vier bis sechs konkrete Abschnitte, eine hilfreiche Kurzcheckliste, passende interne Leistungslinks. Für jeden neuen Beitrag ein eigenes, thematisch passendes KI-Bild generieren. Keine Bilder anderer Beiträge wiederverwenden. Optimiertes WebP unter dist/assets/gartenwissen-ai/<slug>.webp speichern. Im JSON `image`, `imageAlt` (konkrete Bildbeschreibung) und `imageGenerated: true` setzen. Die sichtbare Kennzeichnung „KI-generiert“ in Übersicht, Startseitenvorschau und Artikelansicht beibehalten; generierte Szenen nie als echte Referenzprojekte darstellen.
- Neues JSON-Objekt entsprechend dem vorhandenen Schema ergänzen. `week`, `published`, `modified` sind das echte aktuelle Datum (Europe/Berlin). Das nachträglich erstellte Archiv umfasst 19 Themenwochen 03.08.–07.12.2026 mit tatsächlichem Veröffentlichungsdatum 08.12.2026. Neue Artikel nicht rückdatieren.
- `node build.mjs` ausführen. Es generiert Bestandsseiten, Baumseiten, danach Blog, Sitemap, Weiterleitungen und Startseitenvorschau. Aktuelle CSS unter dist/garden-blog-v2.css und Filter-JS unter dist/garden-blog-v1.js erhalten. Bei CSS-Änderungen den Dateinamen versionieren (langfristiger Browsercache). Neue Highlight-CTA gegebenenfalls jahreszeitlich anpassen (derzeit im Generator „Wintercheck lesen“).
- Änderungen anhand der generierten Dateien prüfen: ein H1 je Artikel, gültiges JSON-LD, eindeutige Titel/Canonical, Bilder und interne Links vorhanden, Beitragsanzahl/Filter, keine geschlossene Ladenadresse.
- Änderungen in GitHub main per normalem Fast-forward (mit Erwartung des zuletzt gelesenen HEAD) veröffentlichen; keine parallelen Änderungen überschreiben. Bestehenden Deploy beobachten, bis success oder failure. Bei Fehler nicht als veröffentlicht melden.
- Öffentliche neue Beitrags-URL und Blog prüfen. Sites-Version synchronisieren und speichern/veröffentlichen, ohne die bestehende Freigabe zu verändern. Bei nur teilweise erfolgreicher Veröffentlichung Status klar benennen.

## Geschlossener Standort
Das frühere Ladengeschäft am Mädewalder Weg ist geschlossen. Keine Ladenwerbung, Öffnungszeiten, Anfahrt, Ladenfotos oder entsprechenden Adressdaten in Navigation, Footer, Kontakt, Artikeln oder strukturierten Daten verwenden. Alte /ladengeschaeft-Adressen leiten zum Kontakt. Die Firmenanschrift im bestehenden Impressum ist davon unabhängig.
