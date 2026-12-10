<p align="center"><img src="skills/job-finder-skill/assets/white-collar.png" width="144" alt="Job Finder Skill: ein weißer Hemdkragen"></p>

# Job Finder Skill

**Stellen finden. Bewerbungen vorbereiten. Den Überblick behalten.**

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

Ein Skill für die Jobsuche, der Profil, Stellen, Bewerbungsunterlagen, E-Mail-Entwürfe
und Fortschritt in Ihrem KI-Assistenten verbindet. Bringen Sie Ihren Lebenslauf und
Ihre Wünsche mit oder beginnen Sie mit einer Stellenanzeige, einem Entwurf oder
Arbeitgeberantworten. Setzen Sie an der passenden Stelle mit Ihrem Kontext fort.

Sie bestimmen Beruf, Erfahrungsniveau, Land, Arbeitszeit, Vertragsart, Arbeitsmodell
und Sprache. Der Skill hat kein vorgegebenes Kandidatenprofil oder Stellenziel.
Ihre aktuellen Wünsche bestimmen Suche und Unterlagen.

## Was der Skill übernimmt

| Schritt | Ergebnis |
| --- | --- |
| Profil verstehen | Belegte Fakten, Wünsche, Ausschlüsse und aktuelle Ziele |
| Stellen finden | Aktuelle Angebote, anhand Ihrer Kriterien geprüft und mit Quellen versehen |
| Eine Stelle bewerten | Anforderungen im Vergleich zu Ihrer Erfahrung, mit Lücken und offenen Bedingungen |
| Unterlagen erstellen | Angepasster Lebenslauf, Anschreiben und E-Mail mit erklärten Änderungen |
| Bewerbung vorbereiten | Benötigte Dateien, ein ungesendeter E-Mail-Entwurf oder ein ausgefülltes Formular |
| Fortschritt verfolgen | Bestätigte Bewerbungen, Prüfliste, Antworten, Ergebnisse und nächste Schritte |
| Später fortsetzen | Privates Profil und gespeicherter Stand für eine andere Sitzung oder ein anderes Gerät |

Nutzen Sie den gesamten Ablauf oder einzelne Schritte. Dokumentbearbeitung benötigt
keine E-Mail-Verbindung oder Tabelle. Aktuelle Suche benötigt Webzugriff; Ablage,
native Entwürfe und Übersicht verwenden Ihre gewählten Verbindungen. Vor einer
neuen Kontaktaufnahme wird die Kontakthistorie geprüft.

## Erste Schritte

1. Laden Sie das Repository herunter oder klonen Sie es. Kopieren Sie den gesamten
   Ordner `skills/job-finder-skill` nach `~/.agents/skills/` (unter Windows
   `.agents/skills/` in Ihrem Benutzerprofil). Dort sollte `job-finder-skill/SKILL.md` liegen.
2. Öffnen Sie eine Codex-Sitzung und wählen Sie `$job-finder-skill`. Falls der Skill
   fehlt, starten Sie Codex neu. Ersetzen Sie beim Update die bisherige Kopie.
3. Probieren Sie die [Beispielstelle und den Beispiel-Lebenslauf](docs/workflow.md#try-it-with-sample-data)
   aus, bevor Sie eigene Daten hinzufügen oder Konten verbinden.

Für Ihre eigene Suche fügen Sie Ihren Lebenslauf und Ihre Wünsche hinzu.

```text
Nutze $job-finder-skill. Organisiere meine Jobsuche anhand dieses Lebenslaufs und
meiner Wünsche. Finde passende aktuelle Stellen und erkläre die Eignung. Prüfe
für die von mir gewählten Stellen die Kontakthistorie und bereite Unterlagen
und Entwürfe vor. Halte fest, was vorbereitet, tatsächlich eingereicht und noch
zu prüfen ist. Sende keine Nachrichten und reiche keine Formulare ein.
```

Weitere Aufgaben:

- „Erkläre diese Stelle und das Unternehmen und vergleiche sie mit meiner Erfahrung.“
- „Behalte das Layout; passe Titel, Profil und relevante Erfahrung an diese Stelle an.“
- „Kürze das Anschreiben und zeige mir einen Musterentwurf vor den weiteren.“
- „Nutze meinen freigegebenen E-Mail-Stil und füge die Lebenslaufdatei als Anhang hinzu.“
- „Gleiche gesendete Bewerbungen und Arbeitgeberantworten mit der Übersicht ab.“
- „Bereinige doppelte Einträge und zeige eine kompakte Prüfliste.“
- „Speichere den Kontext, damit ich auf einem anderen Gerät fortsetzen kann.“

Arbeitszeit, Beruf, Land und Dokumentensprache folgen Ihrem Auftrag, nicht diesen
Beispielen. Die Dokumentation ist auf Englisch, Russisch und Deutsch verfügbar;
die Sprache der Bewerbungsunterlagen bestimmen Sie.

## Der Ablauf

```mermaid
flowchart LR
    A[Profil und Wünsche] --> B[Stellen finden und prüfen]
    B --> C[Eignung und Bedingungen erklären]
    C --> D[Kontakthistorie prüfen]
    D --> E[Unterlagen und Entwürfe anpassen]
    E --> F[Ihre Prüfung und Kontrolle des Versands]
    F --> G[Antworten und nächste Schritte erfassen]
    G --> A
```

Siehe [Modulübersicht und vollständige Diagramme](docs/pipeline.md),
[SVG zum Herunterladen](docs/pipeline.svg) und [praktische Dialogabläufe](docs/workflow.md).
Das Paket enthält einen Skill mit thematischen Anleitungen. Er verwendet die für
die Aufgabe verfügbaren Werkzeuge; eine eigene Suchmaschine oder Kontoverbindungen
sind nicht enthalten.

## Ihre Einstellungen und Kontrolle

Das private Profil hält freigegebenes Layout, Ton und Länge der Anschreiben,
Anhangsformat, Linkbeschriftungen und die in Bewerbungen zu nennenden Bedingungen
fest. Neueste datierte Korrekturen haben Vorrang vor alten PDFs und gesendeten
Beispielnachrichten. Mehr dazu: [Verbindungen und Ablage](docs/connections.md) sowie
[Profilvorlage](skills/job-finder-skill/assets/WORK_PROFILE.template.md).

Vor einem neuen Kontakt werden das dauerhafte Protokoll und die relevante Gmail-
Historie nach Unternehmen, Marken, Domains und Empfängern geprüft, einschließlich
Portalbewerbungen. Frühere Kontakte, auch unzustellbare Nachrichten, sperren weitere
Kontakte über andere Stellen, Mitarbeitende und Kanäle. Fehlende oder unklare
Historie sperrt den Kontakt. Nur ein neuer ausdrücklicher Auftrag für dieses
konkrete Unternehmen erlaubt einen erneuten Kontakt. Ein Entwurf erlaubt keinen
Versand. Autorisierte Sendungen werden sofort mit Nachweis protokolliert.

PDF/DOCX benötigen Dokumentwerkzeuge; Export, Darstellung, Anhänge und Speicherung
werden gesondert geprüft. Hintergrundaufgaben benötigen eine eigene Einrichtung.
Persönliche Daten bleiben in Ihrer privaten Ablage. Eine Einstellung wird nicht garantiert.

## Paketdokumentation

- [Skill-Anleitung](skills/job-finder-skill/SKILL.md)
- [Produktvergleich](docs/comparison.md) und [Produktgeschichte und Demo](docs/product.md)
- [Abnahmeszenarien und Prüfergebnisse](docs/acceptance.md)
- [Logo und Generierungs-Prompt](docs/brand.md)

[MIT](LICENSE). Die Lizenz erlaubt die kommerzielle Weitergabe.
