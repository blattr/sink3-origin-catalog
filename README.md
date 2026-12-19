# sink3 Origin — Katalog

Kataloge von [sink3 Origin](https://origin.sink3.com), je Erzeugnis eine Datei. Ein Katalog beschreibt, was Origin für ein Erzeugnis erfasst: Arten von Lieferanten, Erfassungsbereiche, Event-Typen mit ihren Feldern, Verknüpfungsregeln und den Prüfauftrag für die KI-Prüfung. Die Origin-App baut daraus Formulare, JSON Schemas und den Warenfluss; der Data Ingest prüft seine Profile dagegen. Beide ziehen vor jedem Build die neueste Version dieses Repos.

Maßgeblich ist die Lösungsdefinition von Origin (`sink3-docs/solutions/origin/sink3-origin-definition-v1.md`, Abschnitt „Katalog“).

| Datei | Erzeugnis | Präfix | Arten von Lieferanten |
|---|---|---|---|
| `coffee.json` | Kaffee | `origin.coffee.` | `farmer`, `lab` |
| `mango.json` | Mango | `origin.mango.` | `farmer`, `packhouse`, `lab` |
| `pepper.json` | Pfeffer | `origin.pepper.` | `farmer`, `processor`, `lab` |
| `cashew.json` | Cashew | `origin.cashew.` | `farmer`, `processor`, `lab` |

## Aufbau

| Teil | Inhalt |
|---|---|
| `product` | Schlüssel des Erzeugnisses, gleich dem Dateinamen |
| `schema_id_prefix` | `origin.<product>.`; das Schema eines Event-Typs heißt `origin.<product>.<event_type>` |
| `supplier_types` | Arten von Lieferanten in fester Reihenfolge (`label`, `description`). Das Label geht beim Einladen in die Teilnahme ein und steuert, welche Schemas ein Lieferant sieht |
| `modules` | Erfassungsbereiche: `id`, `audience` (`exporter` oder ein Label aus `supplier_types`), `description`, `event_types` |
| `event_types` | je Event-Typ `description` und `fields`, in der Reihenfolge der Lieferkette |
| `rules` | Verknüpfungsregeln `from` → `to` als `typ/feld`; `from` ist die Herkunft, `to` das verweisende Event |
| `agent_instructions` | Prüfauftrag für den Agentic Service, Englisch, höchstens 8.000 Zeichen |

Ein Feld hat `key`, `type`, `required` und `description`, je nach Typ dazu `ref`, `prefix`, `check_char`, `values`, `pattern`, `unit`, `min` und `max`.

## Regeln

- **Grundgerüst:** Alle Kataloge enthalten dieselben Event-Typen von der Parzelle bis zur Abfahrt, mit denselben verknüpfenden Feldern und Regeln, dazu Proben und Befunde für Ernten und Chargen. Die App kennt sie fest.
- **Dienstleister** (Packbetrieb, Verarbeiter) verweisen mit `lot_id` (`external_ref`) auf die Charge des Exporteurs.
- **Append-only:** Event-Typen, Feldschlüssel, Feldtypen und Werte werden ergänzt, nie umbenannt oder umgedeutet. Eine geänderte Bedeutung ist ein neuer Schlüssel.
- **Beschreibungen** sind Englisch und Teil der Schemas. Jede Änderung führt beim nächsten Aktualisieren im Exporteur-Portal zu einer neuen Schema-Version; deshalb gezielt ändern.
- **ID-Präfixe:** Neue Präfixe erhalten ein Prüfzeichen (`check_char`). `PLOT`, `HRV`, `DLV`, `LOT` und `SHP` bleiben ohne.
- **Keine Übersetzungen:** Bezeichnungen je Sprache liegen in der App.

## Prüfen

Das Repo selbst prüft nichts. Die App lädt beim Build alle Kataloge und prüft sie in einem Test auf Aufbau, Verweise, Regeln, Grundgerüst, die Länge des Prüfauftrags und vollständige Übersetzungen; der Data Ingest prüft seine Profile beim Laden gegen den Katalog. Ein fehlerhafter Katalog bricht damit den nächsten Build ab, bevor etwas deployt wird. Solange die App die Kataloge dieses Repos noch nicht zieht, gibt es diese Prüfung noch nicht.
