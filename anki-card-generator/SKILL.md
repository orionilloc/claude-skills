---
name: anki-card-generator
description: "Generate Anki flashcards from source material the user provides (chapter text, notes, an uploaded file, OCR'd handwritten notes, a URL, pasted text) for any subject. Always outputs plain CSV."
---
 
# Anki Card Generator
 
Turns source material into an Anki-importable CSV deck. Domain-agnostic: works the same for a Python chapter, a grammar unit, a music theory concept, or a certification course.
 
## Before generating
 
The user always provides real source material. Never invent facts to build cards from. Source can be pasted text, an uploaded file, a URL to fetch, an image of handwritten notes (read it), or content already in the conversation. If none is identifiable, ask for it first.
 
Ask clarifying questions only when something is genuinely ambiguous: the scope (whole source vs. one section), cloze vs. front/back when the material doesn't make it obvious, or a requested card count far outside the default. Otherwise just generate. Most requests need zero questions. No deduplication against existing decks unless the user provides one and asks.
 
## Card count
 
Default to 10-20 cards per topic/chapter/unit. A whole course or multi-lesson source is still roughly 20-25 cards in total unless the user asks for more. Cut hard rather than covering every lesson evenly. Mix broad recognition cards with a few sharper ones. If the user asks for more or fewer, follow that.
 
## What makes a good card (prioritize this over exhaustive coverage)
 
The goal is retention of load-bearing things, not a transcript of the source in blank form. Prioritize:
 
- **Distinctions between similar things** that are easy to conflate (mutable vs. immutable, two grammar cases that look alike, two chord qualities)
- **Mechanisms and the "why"**, not just the label
- **Things that cause real errors or confusion** when gotten wrong (a bug, a mistranslation, a wrong note)
- **Patterns that generalize**, not trivia that is easily looked up
 
Deprioritize exact syntax or argument order that an error message or autocomplete supplies, and isolated facts with no connective tissue (unless the material is vocabulary-heavy, where the word itself is the point).
 
Reference examples that hit the bar:
```
Variables don't contain values directly -- they contain [...] to values.,references
Tuples are immutable like strings -- lists are the [...] sequence type.,mutable
Pipelining will often fail if the remote sudoers file has [...] enabled.,requiretty
System information like IP addresses and OS versions discovered by Ansible are called [...].,facts
Wireless networks use [...] to avoid collisions.,CSMA/CA
For security best practice you should restrict [...] to serve as a conduit for only L2 control traffic.,VLAN 1
```
Cut for being pure recall:
```
Inserts a value at a given index -- index argument comes first: [...]().,insert
The flag used to restrict a command to a specific host is [...].,--limit
```
Vocabulary, where the word is the point:
```
acción de gracias,Thanksgiving
matutina (adj),morning
```
 
## Writing the blank
 
Two rules decide most of a deck's quality.
 
**1. The blank is the named core concept.** It is the actual term the source uses (`staleness`, `source amnesia`, `context window`, `reasoning drift`). Test: could the answer be looked up as a term of its own?
- Never blank an adjective, quantifier, position, or bare modifier (`two`, `middle`, `goal`, `context`, or `bias` out of `inherited bias`). If the term is two words, blank the whole term.
- If the only candidate blank is a modifier, rewrite the clue so the full term is the answer, or cut the card.
- Never leave the answer term elsewhere in the clue.
- Bad: `Most real failures involve [...] properties colliding.,two`
- Good: `Getting an outdated answer stated as current is an example of [...].,staleness`
 
**2. Vary sentence structure across the deck, not just the first word.** Don't reuse one template (`X is [...]`) for most cards. Mix: blank at the start, mid-sentence, or at the end; a symptom or scenario that points to a named term; a cause or mechanism clue; a contrast clue; a short equation form (`A + [...] = failure`). No more than about a quarter of cards should share a shape, and none should be near-duplicates.
 
## Format
 
**Always plain CSV, comma as field separator, UTF-8, no header row, no HTML.** Hard rule, even for command-syntax material where bold or italic might help.
 
Two shapes, picked per material:
 
1. **Cloze-in-context** (`clue with [...] blank,answer`): default for programming, sysadmin and networking facts, grammar rules, theory, anything relational.
2. **Plain front/back** (`front,back`): direct vocabulary pairs, term definitions, a symbol and its name. A short disambiguator in parens is fine (`matutina (adj)`).
 
**Multiple blanks:** when one clue needs two coupled blanks (`In a unique local unicast address you must append the [...] to [...].`), list the answers in left-to-right order, comma-separated, in the second field (`global id, FD`). Use sparingly.
 
Within either shape:
- Terse. Usually one blank per card.
- No commas inside the clue (they break the two-column CSV and clash with the multi-blank format). Use `--` instead.
- No semicolons or double quotes either: Anki auto-detects the field separator and a semicolon can make it pick the wrong one.
- Plain UTF-8 characters only: a real apostrophe, a real space. Never HTML entities like `&nbsp;` or `&#x27;`.
- No quoting or escaping tricks. Plain CSV import must work with no special handling.
 
## Output
 
Before delivering, parse the file with a CSV reader and confirm every row has exactly two columns (or the expected count for multi-blank cards) and every cloze row contains `[...]`.
 
Write the CSV to the outputs directory and present it as a file. Don't paste the raw CSV into the chat. A short note on what the deck covers and the card count is enough; don't re-list the cards.
