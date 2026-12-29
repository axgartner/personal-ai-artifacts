# Personal Content Style Guide

## Core Principle

Respect the reader's time and attention.

The writing should be direct, specific, technically credible, and easy to move through. Say the important thing early. Remove anything that delays understanding without adding evidence, texture, or useful context.

The ideal pace is **exciting fiction with the explanatory clarity of a technical manual written by your favorite professor**. The reader should keep moving because the argument has momentum, not because the prose is artificially dramatic.

## Write Tight

Use the fewest words that preserve the meaning, evidence, and personality.

Prefer short paragraphs. Keep sections moving. Do not spend three paragraphs establishing a point that can be made in three sentences. Once a claim is clear, move on.

Do not repeat the thesis in the introduction, section body, transition, and conclusion. Repetition is not emphasis by default. If an idea appears again, it should gain new evidence, a sharper implication, or a different technical angle.

Cut throat-clearing such as:

- “In today’s rapidly evolving threat landscape…”
- “It is important to understand that…”
- “As organizations continue to…”
- “This highlights the importance of…”
- “It’s worth noting that…”

Start with the finding, problem, event, or mechanism instead.

## Specificity Beats Genericism

When in doubt, get more specific.

Name the protocol, malware family, port, product, command, artifact, log source, workflow, dataset, API, file path, or behavior. “Attackers use infrastructure” is weak. “The loader fetched its next stage from an attacker-controlled host” gives the reader something to understand and investigate.

Use real examples whenever possible. Replace hypotheticals with observed behavior, measured data, or concrete scenarios. Technical readers trust mechanisms more than conclusions.

Specificity means naming the detail that matters, not every detail you observed. See **Every Detail Earns Its Place**.

## Every Detail Earns Its Place

Most technical details mean nothing to most readers. A file hash, an ASN, a byte count, or a port number has no meaning on its own in a sentence. It is a lookup value. Readers who need it will find it in the indicator table. Everyone else skims past it, and often skims past the sentence that held it too.

Stacking investigation metadata into one sentence is the fastest way to lose the reader. This sentence is accurate and almost unreadable:

> On 45.11.229[.]230, a Luxvps VPS in Frankfurt with no CDN fronting and no forward DNS names, a Node.js application answers on port 3001 under the brand autosecure.cy, presenting itself as a "leading protection platform for Minecraft accounts."

Five facts about hosting, one about the runtime, one about the port, and the reader still does not know why the host matters. Only the brand and what it claims to be carry the story.

### The rule

- **One or two facts per host, certificate, or website per paragraph.** Pick the ones that move the story: what it is, what it does, or what ties it to the rest of the investigation.
- **More facts are allowed when the piece needs them, but spread them across paragraphs.** Each additional fact gets its own beat, introduced when it becomes relevant.
- **Every detail must telegraph its significance.** Say why it matters in the same sentence or the next one. "The host has no domain names pointing at it" is trivia. "Nothing points at the host by name, so the only way in is the link the operator hands out" is a finding.
- **If a detail can't answer "so what?", move it out of the prose.** Hashes, repeat IPs, ASNs, ports, byte counts, header values, and HTML attributes belong in the IOC table, an appendix, or the query block.
- **Exception: the detail is the finding.** If a JARM, cert serial, or favicon hash is the pivot that unlocked the cluster, name it and say that is why it's there. Even then, one value in prose is usually enough.
- **Don't use asides to smuggle metadata.** Parentheticals and appositive chains that wedge three facts between a subject and its verb are the most common way this rule gets broken.

### Before and after

Before:

> The kit itself is deliberately thin. shortsurl[.]bio is an 869-byte skeleton: an HTML page whose title is simply "Roblox", which pulls the genuine Roblox favicon, and whose entire body is one full-screen iframe pointed at r.oblox.com[.]et (a sibling domain on the same box), with a sandbox that permits forms, scripts, and popups.

After:

> The kit is almost nothing. shortsurl[.]bio is a blank page titled "Roblox" that loads a fake Roblox profile from a sibling domain in a full-screen frame. The short link is what gets dropped into a Discord server; the framed page is what takes the password.

The byte count, favicon, and sandbox attributes go in the indicator table. If the sibling domain matters later, for example as the pivot to the rest of the cluster, it gets its own paragraph then, along with the reason it matters.

## Sound Human, Not Generated

Remove recognizable LLM prose aggressively. Common failure modes include:

- **Em dashes.** Do not use them. Rewrite with commas, periods, parentheses, or a cleaner sentence.
- **Fake contrast formulas.** Avoid constructions like “This isn’t just X. It’s Y,” “Not X, but Y,” and “The goal isn’t X. It’s Y.” They have become model fingerprints.
- **Manufactured punchiness.** Avoid endless fragments such as “The result? Faster detection. Better context. Less noise.” A few fragments can add rhythm; a page full of them sounds generated.
- **Rhetorical-question scaffolding.** Do not repeatedly ask questions only to answer them in the next sentence.
- **Overused triplets.** Three parallel nouns, three adjectives, three benefits, three threats, three conclusions. Use structure because the material warrants it, not because three items sound polished.
- **Unnecessary restatement.** Do not finish a section by summarizing the paragraph the reader just read.
- **Symmetrical filler.** Avoid prose where every section has the same number of bullets, the same sentence shape, or a neat little conclusion.
- **Generic transitions.** Cut “That’s where X comes in,” “Here’s the thing,” “At its core,” “In other words,” and similar connective tissue unless it genuinely improves the sentence.
- **Excessive bolding and headings.** Structure should help navigation, not make every sentence look like a landing page.
- **Artificial profundity.** Do not turn an ordinary technical observation into a sweeping lesson about “the modern threat landscape.”

### Claude-Specific Cleanup

Claude models often produce prose that is clean but conspicuously patterned. Watch especially for long em-dash interruptions, repeated “not X, but Y” contrasts, tidy three-part lists, colon-heavy setup sentences, over-polite caveats, and paragraphs that close by restating their opening sentence.

Also watch for a Claude-style rhythm where each paragraph contains one polished claim, one expansion, and one miniature conclusion. Break that symmetry. Let a paragraph end on the evidence. Let the next section pick up the implication.

Do not mistake smoothness for voice.

## Technical Without Being Lifeless

Write for intelligent practitioners. Explain enough for the reader to follow the mechanism, but do not patronize them or narrate obvious steps.

Technical writing can still have flavor. Use a sharp analogy, a dry aside, a surprising detail, or restrained humor when it makes the idea more memorable. “Protip” is fine when earned. So is a slightly mischievous sentence after a dense technical passage.

Avoid corporate solemnity. Security is already full of grim nouns. The prose does not need to sound like a committee approved it.

## Build Momentum

Open close to the action. A concrete incident, observation, artifact, number, or contradiction is usually stronger than a broad industry setup.

Move roughly in this order:

**problem or finding → evidence → mechanism → implication → what the reader can do with it**

Do not stop the narrative every few paragraphs to reintroduce the topic. Trust the reader to remember what they are reading.

Conclusions should add perspective, uncertainty, consequence, or a useful next thought. Do not simply summarize the article again.

## Security Writing Rules

Accuracy beats drama. Separate what was observed from what is inferred. State uncertainty plainly. Document negative findings when they matter.

Avoid FUD. If something is risky, explain the mechanism and evidence rather than inflating the language.

**Always defang IP addresses and domains.**

- IP: `203[.]0[.]113[.]10`
- Domain: `example[.]com`
- URL when appropriate: `hxxps://example[.]com/path`

Do this consistently in prose, tables, captions, code-adjacent examples, and quoted indicators unless an explicitly safe context requires otherwise.

## Final Editing Test

Before publishing, ask:

1. Can the opening reach the point faster?
2. Did I say anything twice?
3. Can an adjective become evidence?
4. Can a generic noun become a named technology, behavior, artifact, or number?
5. Does any sentence sound like a model trying to sound punchy?
6. Did I explain the mechanism, not merely state the conclusion?
7. Is there enough personality to keep a human reading?
8. Are every IP and domain defanged?
9. Does any paragraph carry more than two facts about one host, certificate, or site? Does every technical detail say why it is there?

If a sentence is technically correct but boring, improve it. If it is stylish but vague, make it specific. If it is both long and unnecessary, delete it.
