<p align="center"><img src="skills/job-finder-skill/assets/job-finder-mark.png" width="144" alt="Logo von Job Finder Skill"></p>

# Job Finder Skill

**Stelle finden. Lebenslauf anpassen. Bewerben, wenn Sie bereit sind.**

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Українська](README.uk.md)

Geben Sie Ihrem KI-Assistenten eine Stellenanzeige und Ihren Lebenslauf. Job
Finder Skill zeigt, welche Anforderungen Ihre Erfahrung abdeckt, was offen
bleibt und wie Sie Ihre Bewerbung darauf zuschneiden. Sie entscheiden, was
versendet wird.

<p align="center"><img src="docs/job-search-loop-figma.png" width="520" alt="Jobsuche im Kreislauf. Stelle finden, Lebenslauf anpassen, bewerben und wieder von vorn."></p>

## Im KI-Client installieren

Führen Sie mit Node.js 22.20 oder neuer diesen Befehl im Terminal aus und wählen
Sie Ihre Clients aus.

```sh
npx skills add kapustazh/job-finder-skill --skill job-finder-skill
```

Unterstützt werden unter anderem Codex, Claude Code, Cursor und Gemini CLI.
Mit `-g` steht der Skill in allen Projekten Ihres Benutzerkontos zur Verfügung.
Für private Repositories benötigen Sie Zugriff über Git, GitHub CLI oder SSH.
[Weitere Skills und manuelle Installation](docs/installation.md)

Für die Installation direkt in Codex fügen Sie diese Zeile in einen lokalen Chat ein.

```text
$skill-installer Installiere https://github.com/kapustazh/job-finder-skill/tree/main/skills/job-finder-skill im Ordner .agents/skills meines Benutzerprofils.
```

Wählen Sie nach der Installation `job-finder-skill` in Ihrem Client aus. In
Codex rufen Sie ihn mit `$job-finder-skill` auf.

## An einer Stelle ausprobieren

Eine Remote-Stelle bietet 24–30 Wochenstunden und verlangt Erfahrung mit
Lieferantenterminen und Tabellenberichten. Der Skill kann Ihren Lebenslauf damit
abgleichen und darauf hinweisen, dass das zulässige Arbeitsland noch offen ist.

[Stelle und Lebenslauf aus dem Beispiel ausprobieren](docs/workflow.md#try-it-with-sample-data). Das geht im Chat ohne Kontoverknüpfung.

Für ein ausführlicheres Beispiel gibt es einen [vollständigen Musterlebenslauf als PDF und eine Junior-Entwicklerstelle](docs/workflow.md#try-it-with-a-full-cv).

## Was der Skill außerdem kann

- Aktuelle Stellen nach Ihren Kriterien finden und die Quellen angeben.
- Lebenslauf oder Anschreiben anpassen, wichtige Änderungen erklären und E-Mail-Entwürfe oder Formulare vorbereiten.
- Bestätigte Bewerbungen und Antworten erfassen und den Fortschritt privat speichern.

Sie können bei jedem Schritt einsteigen. Die Stellensuche braucht Webzugriff.
Für E-Mail-Entwürfe, die Bewerbungsübersicht und den Dateiexport nutzt der Skill
die Werkzeuge Ihres Clients. Gesprächs- und Bewerbungssprache wählen Sie getrennt.

[Weitere Beispiele](docs/workflow.md) · [Vollständiger Ablauf](docs/pipeline.md) · [Ablauf als SVG](docs/pipeline.svg)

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
- [Logodateien](docs/brand.md)

[MIT](LICENSE). Die Lizenz erlaubt die kommerzielle Weitergabe.
