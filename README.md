# Anti-AI-Slop

**English** | [Deutsch](README.de.md)

A Claude skill that removes AI patterns from writing and interfaces. The instructions are in English. Claude answers in your language and edits a text in the language it is written in. Word lists and examples cover English and German. In other languages it works from the structural patterns alone.

It merges three existing skills: [humanizer](https://github.com/blader/humanizer), [no-ai-slop](https://github.com/petergyang/no-ai-slop) and [unslop](https://github.com/heydamir/unslop). On top of that come patterns from other collections and a phrase lexicon for both languages.

## Before and after

Prompt: *"Write two sentences for our water bottle: steel, 750 ml, keeps drinks cold for 24 hours, dishwasher safe."*

Without the skill:

> Elevate your hydration game with our sleek, eco-friendly bottle, the perfect companion for every adventure. Crafted with precision, it seamlessly blends style and functionality to keep your drinks ice-cold for a full 24 hours.

With the skill:

> A 750 ml steel bottle that keeps drinks cold for 24 hours. It goes in the dishwasher.

Same facts, no "elevate", no "seamlessly", no "perfect companion". The examples are written to illustrate typical output, not copied from one specific run.

## Installation

**Claude app (web, desktop):** download [anti-ai-slop.zip](https://github.com/CS15801/anti-ai-slop/raw/main/dist/anti-ai-slop.zip) and upload it as a skill in Claude's settings. **Claude Code:** run `git clone --depth 1 https://github.com/CS15801/anti-ai-slop.git && mkdir -p ~/.claude/skills && cp -r anti-ai-slop/skills/anti-ai-slop ~/.claude/skills/`. Then type `/anti-ai-slop` or just ask Claude to remove the AI tone.

## Three modes

| Mode | Example request | Result |
| --- | --- | --- |
| Edit (default) | "This sounds like AI, rework it" | The full edited text and a short list of changes |
| Detect | "Flag AI patterns, don't rewrite" | Pattern name, quoted passage, suggested fix |
| Unslop UI | "This landing page looks vibecoded" | An audit, a design direction for you to approve, then nine passes over the code |

Edit mode on an existing draft:

> **Before:** Gallery 825 serves as LAAA's exhibition space for contemporary art. The gallery features four separate areas and boasts more than 280 square meters.
>
> **After:** Gallery 825 is LAAA's exhibition space for contemporary art. It has four rooms totaling 280 square meters.

## Usage

```
/anti-ai-slop Edit this text: [text]
```

Asking in plain words works too. Include a sample of your own writing and the edit will follow that style.

## Contents

| File | What it holds |
| --- | --- |
| [`SKILL.md`](skills/anti-ai-slop/SKILL.md) | Modes, house rules and 50 text patterns, most with an example |
| [`patterns-de.md`](skills/anti-ai-slop/references/patterns-de.md) | The same patterns with German warning words and examples, read for German text |
| [`phrase-lexicon.md`](skills/anti-ai-slop/references/phrase-lexicon.md) | Stock phrases in German and English, some with replacements |
| [`ui-unslop.md`](skills/anti-ai-slop/references/ui-unslop.md) | Guide for interfaces |

## Limits

The skill does not tell you whether an AI wrote a text. It names patterns, and people use those too. A single hit proves nothing.

It always removes em and en dashes. That is a house rule, not grammar. To keep them, change pattern 14 and the house rules in `SKILL.md`, plus section 11 of the lexicon.

Word lists go stale as models change. Additions are welcome as issues or pull requests.

## Credits

This skill would not exist without:

| Project | By | License | Used for |
| --- | --- | --- | --- |
| [humanizer](https://github.com/blader/humanizer) | Siqi Chen | MIT | Text patterns 1 to 33, adapted |
| [no-ai-slop](https://github.com/petergyang/no-ai-slop) | Peter Yang | MIT | Modes, editing principles, further patterns |
| [unslop](https://github.com/heydamir/unslop) | Damir Sokolovsky ([@heydamir](https://x.com/heydamir)) | CC BY 4.0 | The entire UI part |
| [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) | Wikipedia, WikiProject AI Cleanup | CC BY-SA 4.0 | The basis of humanizer |

More patterns and words come from [tropes.md](https://gist.github.com/ossa-ma/f3baa9d25154c33095e22272c631f5a1) by ossa-ma, the 2026 Graphite study ([t3n report, German](https://t3n.de/news/ki-texte-erkennen-chatgpt-claude-phrasen-1766310/)) and the [GIGA phrase list](https://www.giga.de/artikel/mit-diesen-floskeln-lassen-sich-chatgpt-ki-texte-erkennen/). The remaining sources are listed at the end of `SKILL.md`.

This repo is not affiliated with any of these projects.

## License

Original parts: [MIT](LICENSE). `ui-unslop.md` is under CC BY 4.0, passages taken from Wikipedia under CC BY-SA 4.0. All notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
