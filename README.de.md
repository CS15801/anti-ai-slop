# Anti-AI-Slop

[English](README.md) | **Deutsch**

Ein Skill für Claude, der KI-Muster aus Texten und Oberflächen entfernt. Die Anweisungen sind auf Englisch geschrieben. Claude antwortet trotzdem in deiner Sprache und überarbeitet einen Text in der Sprache, in der er geschrieben ist. Wortlisten und Beispiele gibt es für Deutsch und Englisch. Bei anderen Sprachen greifen nur die Strukturmuster.

Drei bestehende Skills stecken darin: [humanizer](https://github.com/blader/humanizer), [no-ai-slop](https://github.com/petergyang/no-ai-slop) und [unslop](https://github.com/heydamir/unslop). Dazu kommen Muster aus weiteren Sammlungen und ein Floskel-Lexikon für beide Sprachen.

## Vorher und nachher

Prompt: *"Schreib zwei Sätze zu unserer Trinkflasche: Edelstahl, 750 ml, hält 24 Stunden kalt, spülmaschinenfest."*

Ohne den Skill:

> Hebe dein Trinkerlebnis auf ein neues Level mit unserer eleganten, nachhaltigen Flasche, dem perfekten Begleiter für jedes Abenteuer. Mit viel Liebe zum Detail gefertigt, vereint sie nahtlos Stil und Funktionalität und hält deine Getränke volle 24 Stunden eiskalt.

Mit dem Skill:

> Eine 750-ml-Flasche aus Edelstahl, die Getränke 24 Stunden kalt hält. Sie darf in die Spülmaschine.

Gleiche Fakten, kein "neues Level", kein "nahtlos", kein "perfekter Begleiter". Die Beispiele zeigen typische Ausgaben und stammen nicht aus einem einzelnen Durchlauf.

## Installation

**Claude-App (Web, Desktop):** [anti-ai-slop.zip](https://github.com/CS15801/anti-ai-slop/raw/main/dist/anti-ai-slop.zip) herunterladen und in den Einstellungen von Claude als Skill hochladen. **Claude Code:** `git clone --depth 1 https://github.com/CS15801/anti-ai-slop.git && mkdir -p ~/.claude/skills && cp -r anti-ai-slop/skills/anti-ai-slop ~/.claude/skills/` ausführen. Danach `/anti-ai-slop` tippen oder Claude einfach bitten, den KI-Ton zu entfernen.

## Drei Modi

| Modus | Beispielauftrag | Ergebnis |
| --- | --- | --- |
| Redigieren (Standard) | "Das klingt nach KI, überarbeite es" | Überarbeiteter Volltext und eine kurze Liste der Änderungen |
| Prüfen | "Markiere KI-Muster, schreib nichts um" | Mustername, zitierte Stelle, Vorschlag zur Korrektur |
| UI entschlacken | "Diese Landingpage sieht vibecoded aus" | Audit, Gestaltungsrichtung zur Freigabe, dann neun Durchgänge am Code |

Redigieren eines vorhandenen Entwurfs:

> **Vorher:** Die Gallery 825 fungiert als Ausstellungsfläche der LAAA für zeitgenössische Kunst. Die Galerie verfügt über vier separate Bereiche und bietet mehr als 280 Quadratmeter.
>
> **Nachher:** Die Gallery 825 ist die Ausstellungsfläche der LAAA für zeitgenössische Kunst. Sie hat vier Räume mit zusammen 280 Quadratmetern.

## Verwendung

```
/anti-ai-slop Überarbeite diesen Text: [Text]
```

Ein Auftrag in normalen Worten genügt auch. Wer eine eigene Schreibprobe mitschickt, bekommt die Überarbeitung in diesem Stil.

## Inhalt

| Datei | Inhalt |
| --- | --- |
| [`SKILL.md`](skills/anti-ai-slop/SKILL.md) | Modi, Hausregeln und 50 Textmuster, die meisten mit Beispiel |
| [`patterns-de.md`](skills/anti-ai-slop/references/patterns-de.md) | Dieselben Muster mit deutschen Warnwörtern und Beispielen, wird bei deutschen Texten gelesen |
| [`phrase-lexicon.md`](skills/anti-ai-slop/references/phrase-lexicon.md) | Floskeln auf Deutsch und Englisch, teils mit Ersatz |
| [`ui-unslop.md`](skills/anti-ai-slop/references/ui-unslop.md) | Anleitung für Oberflächen |

## Grenzen

Der Skill stellt nicht fest, ob eine KI den Text geschrieben hat. Er benennt Muster, und die kommen auch bei Menschen vor. Ein einzelner Treffer beweist nichts.

Gedankenstriche streicht er immer. Das ist eine Hausregel, keine Grammatik. Wer sie behalten will, ändert Muster 14 und die Hausregeln in `SKILL.md` sowie Abschnitt 11 im Lexikon.

Wortlisten veralten, weil sich die Modelle ändern. Ergänzungen gern als Issue oder Pull Request.

## Quellen

Ohne diese Arbeiten gäbe es den Skill nicht:

| Projekt | Von | Lizenz | Verwendet für |
| --- | --- | --- | --- |
| [humanizer](https://github.com/blader/humanizer) | Siqi Chen | MIT | Textmuster 1 bis 33, angepasst |
| [no-ai-slop](https://github.com/petergyang/no-ai-slop) | Peter Yang | MIT | Modi, Redaktionsprinzipien, weitere Muster |
| [unslop](https://github.com/heydamir/unslop) | Damir Sokolovsky ([@heydamir](https://x.com/heydamir)) | CC BY 4.0 | Der gesamte UI-Teil |
| [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) | Wikipedia, WikiProject AI Cleanup | CC BY-SA 4.0 | Grundlage von humanizer |

Weitere Muster und Wörter stammen aus [tropes.md](https://gist.github.com/ossa-ma/f3baa9d25154c33095e22272c631f5a1) von ossa-ma, der Graphite-Studie 2026 ([Bericht bei t3n](https://t3n.de/news/ki-texte-erkennen-chatgpt-claude-phrasen-1766310/)) und der [Floskelliste von GIGA](https://www.giga.de/artikel/mit-diesen-floskeln-lassen-sich-chatgpt-ki-texte-erkennen/). Die übrigen Quellen stehen am Ende von `SKILL.md`.

Dieses Repo ist kein offizieller Ableger der genannten Projekte.

## Lizenz

Eigene Teile: [MIT](LICENSE). `ui-unslop.md` steht unter CC BY 4.0, aus Wikipedia übernommene Passagen unter CC BY-SA 4.0. Alle Hinweise: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
