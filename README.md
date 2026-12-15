# Autokauf-Verhandlung – Claude-Skill für den deutschen Automarkt

Ein Skill für Claude, der beim Kauf oder Leasing eines Autos in Deutschland hilft – komplett auf Deutsch.

Die Idee: Statt im Autohaus unter Zeitdruck zu verhandeln, holt man per E-Mail schriftliche Angebote von mehreren Autohäusern gleichzeitig ein und lässt sie gegeneinander bieten. Claude übernimmt dabei Recherche, E-Mail-Entwürfe, Vergleichstabelle und Rechenkontrolle.

## Was der Skill macht

- Bedarf klären (Modell, Ausstattung, Budget, Kauf/Finanzierung/Leasing, Inzahlungnahme)
- Marktpreise, Herstelleraktionen und staatliche E-Auto-Förderung recherchieren
- Unabhängige Ankaufsangebote fürs Altfahrzeug einholen
- E-Mails an 8–15 Autohäuser entwerfen und im Rundlauf nachverhandeln
- Alle Angebote in einer Vergleichstabelle mit Gesamtpreis inkl. Überführung und Zulassung führen
- Typische Verkaufstaktiken erkennen und benennen
- Bestellung bzw. Kaufvertrag vor der Unterschrift prüfen

## Dateien

- `SKILL.md` – die Anleitung für Claude
- `references/email-vorlagen.md` – E-Mail-Vorlagen an Autohäuser (Sie-Form)
- `references/verkaufstaktiken.md` – Verkaufstaktiken und Gegenmittel

## Installation

1. Repository als ZIP herunterladen (grüner Button „Code“ → „Download ZIP“) oder klonen.
2. In Claude unter Einstellungen → Skills (bzw. „Capabilities“) den Ordner als ZIP hochladen. `SKILL.md` muss oben im Ordner liegen.
3. Danach einfach eine Frage zum Autokauf stellen, z. B. „Ich möchte einen VW ID.3 kaufen – wie gehe ich vor?“

## Hinweise

- Prämien, Förderbedingungen, Zinsen und Gebühren ändern sich laufend. Der Skill weist Claude an, aktuelle Zahlen zu prüfen statt veraltete als Tatsache zu nennen.
- Keine Rechts- oder Finanzberatung. Bei rechtlichen Fragen: Verbraucherzentrale oder ADAC.

## Herkunft und Lizenz

Angepasst an den deutschen Markt auf Basis von [IdentityCop/car-negotiation-skill](https://github.com/IdentityCop/car-negotiation-skill) (US-Markt, Englisch). MIT-Lizenz, siehe `LICENSE`.
