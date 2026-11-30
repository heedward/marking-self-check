# What the worksheet's questions rest on

The sheet measures one feature against **Article 50(2) of the AI Act** (the requirement),
using the **code of practice, Section 1** as the checklist. The **guidelines** are cited
only where they explain a term. Read at the source on 24 November 2026, and the measure
list checked again on 30 November 2026:

- Regulation (EU) 2024/1689 (the AI Act), Article 50(2). The sheet quotes it in full.
- *Code of Practice on Transparency of AI-generated Content*, Section 1 (providers),
  10 June 2026. Cited as *Code Measure n*.
- European Commission, *Guidelines on the implementation of the transparency obligations
  for certain AI systems under Article 50 of Regulation (EU) 2024/1689*, C(2026) 7702
  final, 5 November 2026. Cited as *G para. n*.

These are short paraphrases for finding the right paragraph, not the text itself. Quote the
source when an answer depends on the wording, and tell the user if the texts have changed
since the date above. None of this is legal advice.

**What the code is to the user.** Section 1 serves Article 50(2) and (5). If they signed
the code, its measures are their commitments. If not, the guidelines expect them to show
compliance by "other adequate means", for instance with a gap analysis against an adequate
code (G para. 148). Commitment 4 (Measures 4.1–4.4) is the code's way of showing
compliance, not a word of Article 50(2).

## Who is the provider

| Point | Source |
|---|---|
| A provider develops an AI system, or has it developed, and offers it under its own name or trademark, paid or free; also when established outside the EU, if the output is used in the EU | G para. 10 |
| A company offering a chatbot, image generator or agent under its own name is the provider for Article 50(1) and/or (2) | G, example after para. 11 |

## What is in scope

| Point | Source |
|---|---|
| Systems that generate or manipulate audio, image, video or text | G para. 57–59 |
| AI agents: only outputs that are content people perceive | G para. 63 |
| Out: reproducing, selecting, ranking or arranging existing content; internal analytical processes that extract and structure data without summarising | G para. 65 |
| Out: content not meant to be perceived, interpreted or acted on by people | G para. 67 |
| Out: short strings (single words, captions, alt-text, UI labels), source code and configuration, machine-to-machine output, intermediate steps of closed production workflows | G para. 68 |

## Exceptions

| Point | Source |
|---|---|
| Standard editing: readability, grammar, format, without changing meaning, style or intent | G para. 90 |
| No substantial alteration of the input data the deployer provided; assessed case by case | G para. 91 |
| A system that does both: the exception covers only the minor edits | G para. 92 |
| Examples: grammar fixes, translation, compression, minor crops are exempt; summaries, paraphrasing or rewriting that changes style, structure or meaning need marking | G, examples after para. 92 |
| Authorised by law to detect, prevent, investigate or prosecute criminal offences (the third exception) | G para. 89, 93 |
| Not an exception, but narrowly defined cases where less robust metadata alone may be enough: AI in physical products with a technically controlled, closed environment, mainly instructive | G para. 86 |
| Not one of the three exceptions, but cases where no marking may be required: strictly technical output, a limited number of professionals inside the provider's and deployer's organisations, not meant to leave them; never public or consumer-facing systems; all three conditions met | G para. 87 |
| Likewise: real-time ephemeral content, only when marking is not technically feasible and people are made aware | G para. 88 |

## Marking and detection

| Point | Source |
|---|---|
| Two elements: machine-readable marking, and detectability; one alone is not enough | G para. 69–70 |
| Marking may rely on an upstream model provider or a third party; the provider remains responsible | G para. 74 |
| Means of detection must be available to the people exposed to the content | G para. 75 |
| Detection: publicly available standard solutions; where none exist, own or third-party detection for a limited time | G para. 76 |
| The detection result reaches people clearly, at the latest when they want to verify a piece of content | G para. 77 |
| If another actor provides detection, the provider makes sure it meets Article 50(2) and (5) | G para. 78 |
| Effective, reliable, robust, interoperable | G para. 79 |
| No processing of the creator's information for marking and detection; data protection applies | G para. 94 |
| Non-signatories of the code show "other adequate means", for instance a gap analysis against the code | G para. 148 |

## The code of practice, Section 1

The 12 measures that are not optional, in the order of the sheet's §5:

| Measure | Serves | Point | Source |
|---|---|---|---|
| 1.1 | 50(2) marked | At least two layers, signed metadata (1.1.1) and an imperceptible watermark (1.1.2), for audio, images, video and text in a file; free-form text: a watermark alone. No watermark on very short text, defined for now as shorter than 200 tokens (Glossary); text in a file keeps its signed metadata whatever its length. One layer is enough for AI in closed physical products. Article 50(2) itself sets no length line | Code Measure 1.1, Sub-measures 1.1.1, 1.1.2; Section 1 Glossary, "Very short text" |
| 1.2 | 50(2) marked | Best efforts to keep existing metadata marks on input the system transforms; terms or documentation prohibit others from removing marks; no tools that circumvent marks | Code Measure 1.2 |
| 2.1 | 50(2) detectable | A detection mechanism for each marking technique; free of charge, a fee only in narrow high-volume cases; open to the audience that sees the content; text-watermark detection may be limited to verified experts; uploads handled privately; a signed result on request | Code Measure 2.1, Sub-measures 2.1.1–2.1.4 |
| 2.3 | 50(5) clear | Results clear to lay people; say whether they come from metadata, a watermark or forensics; accessible to people with disabilities | Code Measure 2.3 |
| 3.1 | 50(2) effective | People can access the detection result and understand its meaning; a user-based assessment, no numeric metric | Code Measure 3.1 |
| 3.2 | 50(2) reliable | Low detection error rates, shown on varied content, own and others' | Code Measure 3.2 |
| 3.3 | 50(2) robust | Survives common processing (recompression, screenshots, format change, cropping, scaling; for text, paraphrasing and translation) and adversarial attacks; not required where only one metadata layer is allowed | Code Measure 3.3 |
| 3.4 | 50(2) interoperable | Metadata to established standards (the code names none; C2PA is our example); public information on detecting other marks; an interoperability solution for watermark detection by 2 February 2027 | Code Measure 3.4 |
| 4.1 | the code | A documented, up-to-date compliance process; proportionate for SMEs; vendor documentation may be used | Code Measure 4.1 |
| 4.2 | the code | Testing before release and regularly, representative of real-world use; downstream providers may rely on upstream testing if it meets the measure, without prejudice to their own responsibility; follow up on shortcomings | Code Measure 4.2 |
| 4.3 | the code | Proportionate training for the people responsible | Code Measure 4.3 |
| 4.4 | the code | Cooperation with market surveillance authorities: documentation and access on their reasoned request | Code Measure 4.4 |

Optional, not counted in §5: 1.3 richer provenance information; 1.4 a perceptible-label
option for deployers; 2.2 forensic detection; 2.4 literacy material; 3.5 advancing the
state of the art.
