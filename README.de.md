<p align="center"><img src="skills/work-pipeline/assets/white-collar.png" width="144" alt="Work Skill: ein weißer Hemdkragen"></p>

# Work Skill

**Erfahrung klar beschreiben. Jede Bewerbung persönlich gestalten.**

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

Ein Skill für Bewerbungsunterlagen in Ihrem KI-Assistenten. Verbessern Sie Ihren
Lebenslauf, überarbeiten Sie ein Anschreiben oder kürzen Sie eine Bewerbungs-E-Mail.
Sie erhalten eine überarbeitete Fassung, Erklärungen zu wichtigen Änderungen und
eine Liste der Angaben, die noch bestätigt werden müssen. Beginnen Sie mit einem
Dokument; Stellensuche und Bewerbungsübersicht kommen bei Bedarf hinzu.

## Warum es diesen Skill gibt

Ihre Erfahrung steht bereits fest. Die Herausforderung ist, die passenden Aspekte
für eine Stelle auszuwählen und in der richtigen Sprache verständlich zu machen.
Work Skill macht daraus ein Gespräch: Sie bringen einen Entwurf mit, bestimmen
die Zielgruppe und prüfen eine Fassung, die auf Ihrer tatsächlichen Erfahrung beruht.

Der Ablauf eignet sich für Berufseinstieg, Berufswechsel, Wiedereinstieg und
erfahrene Fachkräfte. Sie bestimmen Beruf, Land und Arbeitsmodell. Die Dokumentation
ist auf Englisch, Russisch und Deutsch verfügbar; die Sprache der Unterlagen folgt
Ihrem Auftrag. Erfolge, Qualifikationen und Sprachniveaus werden nicht erfunden.

## Beginnen Sie mit Ihrer Aufgabe

| Ihre Grundlage | Ihr Ergebnis |
| --- | --- |
| Ein Lebenslauf | Klarere Struktur und Formulierungen mit erklärten Änderungen |
| Lebenslauf und Stellenanzeige | Relevante Erfahrung, nachvollziehbare Anforderungen und Lücken |
| Entwurf eines Anschreibens oder einer E-Mail | Eine prägnante Fassung in gewünschter Sprache und Tonalität |
| Wunsch nach einer englischen oder deutschen Fassung | Eine Überarbeitung ohne erfundene lokale Abschlüsse |
| Erfahrung für Berufswechsel oder Berufseinstieg | Belegte übertragbare Fähigkeiten und Projekte |
| Suchkriterien und optionale Verbindungen | Geprüfte Stellen, Unterlagen, Entwürfe und Bewerbungsübersicht |

Die reine Dokumentbearbeitung benötigt weder Gmail noch Google Drive, eine Tabelle
oder Websuche. Vor der Vorbereitung einer neuen Kontaktaufnahme mit einem
Unternehmen muss die Kontakthistorie geprüft werden.

## Mit einem Dokument ausprobieren

Kopieren Sie `skills/work-pipeline` in Ihr Codex-Skill-Verzeichnis, üblicherweise
`~/.codex/skills/work-pipeline` (unter Windows `.codex/skills/work-pipeline` in Ihrem
Benutzerprofil). Aktualisieren Sie die Sitzung und prüfen Sie, ob `$work-pipeline`
verfügbar ist. Der installierte Skill behält diesen Namen; das Produkt heißt Work Skill.

Fügen Sie Ihr Dokument hinzu und schreiben Sie:

```text
Nutze $work-pipeline. Überarbeite meinen Lebenslauf auf Englisch für diese Stelle.
Behalte die Fakten des ursprünglichen Lebenslaufs bei. Zeige wichtige Änderungen
als Vorher/Nachher und liste offene Fragen separat auf. Liefere einen bearbeitbaren Entwurf.
```

Weitere Beispiele:

- „Kürze diese Bewerbungs-E-Mail und behalte meinen Ton bei.“
- „Prüfe mein Anschreiben und erkläre die drei hilfreichsten Änderungen.“
- „Passe meinen Lebenslauf als Lehrkraft an eine Vollzeitstelle in meiner Stadt an.“
- „Erstelle eine deutsche Fassung, ohne meine Qualifikationen zu verändern.“
- „Erkläre meinen Berufswechsel nur anhand der Erfahrung aus diesen Dateien.“

Standardmäßig erhalten Sie verwendbaren Text. PDF/DOCX benötigen verfügbare
Dokumentwerkzeuge; Darstellung, Speicherung und Upload werden gesondert geprüft.
Eine eigene Export-Engine ist nicht enthalten.

## So funktioniert der Ablauf

```mermaid
flowchart LR
    A[Dokument und Ziel] --> B[Fakten und Zielgruppe prüfen]
    B --> C[Überarbeiten, anpassen oder übersetzen]
    C --> D[Neue Fassung und erklärte Änderungen]
    D --> E[Ihre Prüfung]
    E -->|optional| F[Geprüfter Export und private Ablage]
```

Die [vollständige Pipeline und Modulübersicht](docs/pipeline.md) zeigt die optionale
Suche, Kontaktprüfung, E-Mail-Entwürfe und Dokumentation. Dieses Repository enthält
einen Skill mit thematischen Anleitungen, keine mehreren unabhängigen Agenten.

## Optionale Verbindungen und Kontaktregeln

Nutzen Sie bei Bedarf Ihre eigenen Speicher-, E-Mail- und Tabellenverbindungen.
Der Skill enthält Anleitungen und eine Profilvorlage; er installiert oder
autorisiert keine Google-Verbindungen. Mehr dazu: [Verbindungen](docs/connections.md).

Vor einer neuen Kontaktaufnahme werden das dauerhafte Kontaktprotokoll und die
Gmail-Historie nach Unternehmen, Marken, Domains und Empfängern geprüft, einschließlich
Portalbewerbungen. Jeder frühere Kontakt sperrt weitere Kontakte über andere Stellen,
Mitarbeitende und Kanäle, auch bei unzustellbaren Nachrichten. Fehlende oder unklare
Historie sperrt die Kontaktaufnahme. Nur ein neuer ausdrücklicher Auftrag, dieses
konkrete Unternehmen erneut zu kontaktieren, hebt die Sperre auf. Unabhängige
Dokumentbearbeitung bleibt möglich. Ein Entwurf erlaubt keinen Versand. Nach einem
autorisierten Versand werden Unternehmen, Empfänger, Kanal, Datum und Nachrichten-
oder Bewerbungs-ID sofort protokolliert; unklare Ergebnisse werden zuerst abgeglichen.

Kein eingebauter Zeitplaner, keine automatische Google-Verbindung und keine Zusage
für Vorstellungsgespräche oder ATS-Erfolg. Persönliche Unterlagen gehören in Ihre
private Ablage außerhalb des Repositorys. Für den Assistenten und verbundene Dienste
gelten deren eigene Bedingungen zur Datenverarbeitung.

## Weitere Informationen

- [Skill-Anleitung](skills/work-pipeline/SKILL.md) und [Dokumentbearbeitung](skills/work-pipeline/references/editing.md)
- [Produktvergleich](docs/comparison.md)
- [Positionierung und Demo-Ablauf](docs/product.md)
- [Abnahmeszenarien und Validierung](docs/acceptance.md)
- [Vorlage für das private Profil](skills/work-pipeline/assets/WORK_PROFILE.template.md)
- [Logo und Generierungs-Prompt](docs/brand.md)

[MIT](LICENSE). Die Lizenz erlaubt die kommerzielle Weitergabe; Ergebnisse bei der
Jobsuche und die Verfügbarkeit externer Verbindungen werden nicht garantiert.
