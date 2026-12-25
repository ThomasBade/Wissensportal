# Wissensportal – Repository-Migration

Stand: 25. Dezember 2026. Basiscommit: `f4e0c6fbf9dc0b58e3c87fc0cf7c4d2d8d956f72`.

## Abgrenzung

- Repository: https://github.com/ThomasBade/Wissensportal
- Primäre Website: https://www.thomas-bade.de/
- Vorgesehener Pages-Spiegel: https://thomasbade.github.io/Wissensportal/ (nach Deployment separat auf Erreichbarkeit prüfen).
- 55 Graph-Seiten, 229 Knoten, 1.876 Beziehungen, 20 interaktive Werkzeuge. Bestehende IDs, Claims, Reviewstatus und Extraktionszeitpunkte bleiben erhalten.
- Die vier kanonischen Fachseitenpfade esf.html, nursing.html, praevention.html und tripod.html entsprechen der vom Eigentümer bereitgestellten Sitemap vom 25.12.2026. Der nur im Pages-Spiegel geführte ISO/IEC-42001-Beitrag bleibt im separaten KG-Sitemap. Die technische Erreichbarkeit aller URLs ist separat zu verifizieren.
- Der Root-Sitemap enthält 56 URLs des Repository-Bestands (inklusive Einstieg zum Knowledge Graph und Entwickler-Seite). Die neuere lokale Sitemap mit 59 URLs darf erst nach Übernahme der dazugehörigen Quelldateien und Graph-Neuerfassung synchronisiert werden. Der lokale Windows-Bestand ist nicht Teil dieser Migration.
- Diese Migration normalisiert Referenzen und aktualisiert Integritätsprüfsummen; keine erneute fachliche Inhalts- oder SEO/GEO-Analyse. Vorhandene Content-Hashes der früheren Extraktion bleiben unverändert und sind bei der vollständigen Neuerfassung zu erneuern.

## Abnahme

`python scripts/validate_site.py` ausführen; anschließend GitHub Actions und die neuen Pages-Adressen prüfen. Lizenz und kanonische Primärdomain bleiben unverändert. Kein externer IndexNow-Aufruf im Rahmen der Migration.
