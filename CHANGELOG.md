# Änderungsprotokoll

## Repository-Migration – 2026-12-25

- Repository in `Wissensportal` umbenannt; GitHub- und Pages-Verweise in Quellen, Daten, Exporten und Integrationskonfiguration konsolidiert.
- Vier kanonische Fachseitenadressen an die bereitgestellte XML-Sitemap angeglichen; Pages-exklusiven Beitrag im KG-Sitemap belassen.
- 55 Seiten, 229 Knoten und 1.876 Beziehungen konsistent dokumentiert; 20 interaktive Werkzeuge.
- Manifest-Prüfsummen erneuert und CI-Prüfung auf veraltete Referenzen, Seiteninventar und Exportkonsistenz erweitert.
- Keine neue fachliche Auswertung; ursprüngliche Extraktionsprovenienz bleibt erhalten.

## 2.0.0 - 2026-08-06

- Stabile URIs für Seiten- und Begriffsknoten ergänzt.
- Kontrolliertes Vokabular, Synonymregister, Klassen- und Relationskatalog veröffentlicht.
- Alle produktiven Kanten um eindeutige IDs, Prädikate, Status, Konfidenz und Provenienz erweitert.
- Ungeprüfte Inferenz technisch von der Veröffentlichung als Fakt ausgeschlossen.
- Dataset-JSON-LD, Turtle/RDF, JSON Schemas, SHACL-Grundregeln und statischen Agenten-Endpunkt ergänzt.
- Build-Manifest mit SHA-256-Prüfsummen und erweiterte CI-Validierung eingeführt.
- Dashboard um semantische und provenancebezogene Endpunkte erweitert.

Alle wesentlichen Änderungen an Datenmodell, Exporten und Veröffentlichungsprozess werden hier dokumentiert.

## 1.0.0 – 2026-08-03

- Marken-Icon und Browser-Favicons in die Knowledge-Graph-Oberfläche aufgenommen.
- Fehlendes Nachdenken-Icon `assets/img/team/think.png` ergänzt und die vorgesehenen Verweise wiederhergestellt.
- Fehlende Bilddateien und falsche Bildpfade auf 17 HTML-Seiten korrigiert; Deployment-Prüfung für lokale Bildverweise ergänzt.
- Quellcode und Knowledge-Graph-Daten unter CC BY-NC-SA 4.0 gestellt und Nutzungsbedingungen ergänzt.
- Dashboard-Datenstand auf den aktuellen Plattformstand gesetzt und veraltete Browser-Caches für Graph-Daten ausgeschlossen.
- Lokalen Quellpfad aus den öffentlich ausgelieferten Graph-Metadaten entfernt.
- GitHub-Zitierfunktion über `CITATION.cff` ergänzt.
- Methodik und Grenzen der GEO-Scores dokumentiert.
- Root-Endpunkte für `robots.txt`, `llms.txt`, `llms-full.txt` und `sitemap.xml` ergänzt.
- Repository-Dokumentation auf kanonische Produktions-URLs und maschinenlesbare Exporte ausgerichtet.
- Stripe-Architektur für statische Verkaufsseiten und geschützte Bezahlangebote dokumentiert.
