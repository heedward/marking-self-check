# Marking self-check: the reliance and survival worksheet

<!-- This copy's header (what was read, what it was checked against, what was not done,
     who drafted it with which agent and model) is established for this copy alone.
     Never copy it from another filled-in sheet. -->

**Worksheet version 0.2, 30 November 2026.** It checks one AI output feature against:

- **the requirement:** Article 50(2) of the AI Act, Regulation (EU) 2024/1689, with
  Article 50(5) on how the information reaches people;
- **the checklist:** the *Code of Practice on Transparency of AI-Generated Content*,
  Section 1 (providers), 10 June 2026, cited as *Code Measure n*.

The Commission's *Guidelines on the implementation of the transparency obligations for
certain AI systems under Article 50*, C(2026) 7702 final, 5 November 2026, are not a
second checklist. They are cited, as *G para. n*, where they explain how Article 50
applies. If any of these texts has changed since, the numbers here may no longer match.

*Drafted with an AI agent. Checked by Heedward's founders on 30 November 2026.*

## Result

*Fill this in last, from the sections below, in about 250 words; the reasons belong in
the sections. Each gap and each "not checked" is an open point: Do next names the ones to
take up first.*

| | |
|---|---|
| The feature | |
| In scope? (§1) | In scope / out of scope / unclear |
| Marks on the output (§2) | |
| What reaches the people who see it (§3) | |
| How they can check (§4) | |
| Code measures (§5) | __ met · __ gap · __ not checked · __ not applicable, of 12 |
| Do next (up to three, each with its measure) | 1. <br>2. <br>3. |
| For counsel | None, or the questions |
| Next test (§3.3) | |
| Prepared by, date · Reviewed by (inside your organisation), date | |

*This is a record of what was checked and what it returned, not a statement that the
feature complies.*

---

## Read this first

**What it is.** A form for one AI output feature of your product, such as an image
generator, a voice feature, a text summary or a chat answer. It records the marks on your
output, whether they reach the people who see it, how those people can check, and where
you stand on each measure of the code. Use it to answer a customer's procurement or
security questionnaire, give it to an auditor, or keep it for yourself.

**What it is not.** It does not tell you that you comply, and it does not replace your
lawyer. Heedward does not certify, does not perform conformity assessment and does not
provide legal advice.

**Every tool result in this form carries this line, and yours should too:**

> *This is a technical reading of the file, not a legal finding. "Not found" does not
> mean the content was not made with AI.*

**How to fill it in.**

1. One copy per output feature. Two features on the same model are still two copies,
   because what happens to their output differs.
2. Give every answer a **source**: a file and line in your code, a link to a document
   with the date you read it, "the vendor told us" with a date, a row in §3, or
   **unknown**. *Unknown* is a valid answer; a guess is not.
3. Write what a tool returned, not what you conclude from it.
4. If an AI agent drafted a line, mark it **[agent]** until a person has checked it.
5. Fill in the result last. It sits at the top so that readers see it first.

---

## What Article 50(2) asks

> Providers of AI systems, including general-purpose AI systems, generating synthetic
> audio, image, video or text content, shall ensure that the outputs of the AI system are
> marked in a machine-readable format and detectable as artificially generated or
> manipulated. Providers shall ensure their technical solutions are effective,
> interoperable, robust and reliable as far as this is technically feasible, taking into
> account the specificities and limitations of various types of content, the costs of
> implementation and the generally acknowledged state of the art, as may be reflected in
> relevant technical standards. This obligation shall not apply to the extent the AI
> systems perform an assistive function for standard editing or do not substantially alter
> the input data provided by the deployer or the semantics thereof, or where authorised by
> law to detect, prevent, investigate or prosecute criminal offences.

Article 50(5) adds how the information reaches people:

> The information referred to in paragraphs 1 to 4 shall be provided to the natural
> persons concerned in a clear and distinguishable manner at the latest at the time of the
> first interaction or exposure. The information shall conform to the applicable
> accessibility requirements.

The Act says what is required, not how. The code of practice, Section 1, says how: it
lists the measures a provider takes to meet Article 50(2) and (5). **If you signed the
code**, its measures are your commitments. **If you did not**, the guidelines expect you to
show by "other adequate means" that you meet Article 50, for instance with a gap analysis
against an adequate code (*G para. 148*). Either way, §5 takes you through the code one
measure at a time.

Which measures serve which part of the Act, and where this form covers them:

| What the Act asks | Code measures | In this form |
|---|---|---|
| Output **marked** in a machine-readable format (Art. 50(2)) | 1.1, 1.2 | §2 |
| Output **detectable** as AI-generated (Art. 50(2)) | 2.1 | §2.2, §4 |
| Marking and detection that are **effective**, **reliable**, **robust** and **interoperable** (Art. 50(2)) | 3.1, 3.2, 3.3, 3.4 | §2, §3, §4 |
| Information given **clearly** and **accessibly** (Art. 50(5)) | 2.3 | §4 |
| How a provider **shows** all this: no such duty in Article 50, but the code ties it to Art. 50(2) and (5) (its Commitment 4) | 4.1–4.4 | §3.3, this sheet |

---

## 1. The feature, and whether it is in scope

### 1.1 The feature

| | Your answer | Source |
|---|---|---|
| The feature, and what it outputs: image, audio, video, free-form text, or text in a file | | |
| The model and its vendor (name, version), and how you call it (API, SDK, your own weights) | | |
| Who sees the output, and where it goes after generation (stored, shown, downloaded, shared, sent by API) | | |
| Filled in by (name or role), date | | |

### 1.2 Is it in scope?

| Question | Answer | Source |
|---|---|---|
| Do you place the feature on the market or put it into service (including building it and using it yourself) under your own name or trademark, in the EU or with its output used in the EU? (*G para. 10–11*) | | |
| Does it generate or change images, audio, video or text that people see or hear? Not covered: reproducing, ranking or arranging existing content; short strings such as single words, captions, alt-text and UI labels; source code; output meant only for machine-to-machine processing, with no exposure to people (*G para. 65, 68*) | | |
| Does an exception apply? The exceptions: standard editing that keeps the meaning (grammar, format, translation, minor crops), output that does not substantially change the input data provided by the deployer (*G para. 12*) or its meaning, and use authorised by law to fight crime (*G para. 89–93*). AI-generated summaries of text are not exceptions, nor is paraphrasing or rewriting that changes style, structure and meaning beyond mere grammatical and minor stylistic correction (*G*, examples after para. 92) | | |
| **Your reading: in scope, out of scope, or unclear** | | |

Rare cases are left out of this form. The Act has three exceptions (*G para. 89*); these
cases come from the Commission's reading of technical feasibility and costs (*G para. 81,
85*). If one of these might fit your feature, read the paragraph and take it to counsel:

- AI in physical products with a closed, mainly instructive environment, where technical
  measures in the product stop the output from leaving it; there, less robust metadata
  alone may be enough (*G para. 86*; *Code Measure 1.1*);
- output that is strictly technical, seen only by a limited, pre-defined number of
  professionals inside the provider's and deployer's organisations, and not meant to leave
  them, with appropriate safeguards against reasonably foreseeable misuse. All three must
  hold, and public and consumer-facing systems are excluded (*G para. 87*);
- real-time content that is never stored, where marking is not technically feasible and
  people are told it is AI-generated (*G para. 88*).

*For counsel*, only what the texts above do not settle for your feature: ______

If the feature is out of scope, stop here and keep this page with your reasons. If it is
unclear, fill in the rest anyway: you will need it if counsel says it is in.

---

## 2. The marks: what is on the output, and who puts it there

You may rely on your model vendor's marks, detection and testing, but you remain
responsible for them, and the record of what you rely on is yours (marks: *G para. 74*,
*Code Measure 1.1*; detection: *G para. 78*, *Code Measure 2.1*; documents and testing:
*Code Measures 4.1, 4.2*).

### 2.1 The marks on the output

For images, audio, video and text in a file, the code expects two layers: signed metadata
and an imperceptible watermark. Free-form text cannot carry metadata, so it gets a
watermark alone. The code exempts very short text from the watermark, and defines it, for
now, as text shorter than 200 tokens (*Code Measure 1.1* and the glossary of Section 1).
Text in a file still carries signed metadata, whatever its length. The 200-token line is
the code's: Article 50(2) sets none.

| Layer | Who applies it: you, the model vendor, a third party | Technique, as the vendor names it | Source |
|---|---|---|---|
| Signed metadata (for example C2PA) | | | |
| Imperceptible watermark | | | |
| Other (fingerprint, log), if any | | | |

### 2.2 How the marks can be detected

| Layer | Detection tool or service | Runs locally or online? Free? Who may use it? | Source |
|---|---|---|---|
| Signed metadata | | | |
| Imperceptible watermark | | | |

As far as we know, only whoever holds the key can check a text watermark. While such
detection is less reliable, the code allows access to be restricted, for a limited time,
to verified experts, who must still have it (*Code Measure 2.1*). The guidelines mention
no such limit: the means of detection must be available to the people who may see the
content (*G para. 75*). Here the form follows the code. Write down whether you, or the
people who see your output, can check it at all.

### 2.3 The vendor's documents you rely on, and what you could not find

| Topic (marking, detection, the vendor's testing) | Document (link, date read), or "not found" and where you looked | Covers your use? | Asked the vendor? (date, answer) |
|---|---|---|---|
| | | | |

---

## 3. Survival: do the marks reach the people who see the output?

A vendor's test does not cover what **your** pipeline does to the output after
generation. This section does. The code asks for testing "under conditions that are
representative of real-world use", before release and regularly after (*Code Measure
4.2*), and for marks that survive common changes such as recompression, resizing and
screenshots (*Code Measure 3.3*).

### 3.1 Your pipeline after generation

List every step the output goes through before a person sees it. Typical steps: resize,
format conversion (PNG to JPEG or WebP), compression, an image optimiser or CDN setting,
a template or overlay, export or download, copy and paste, sharing to chat apps or social
platforms. For text: truncation, a second model pass, templates, user edits, export.

| # | Step | Where it happens (file:line, service, setting) | Source |
|---|---|---|---|
| 1 | | | |
| 2 | | | |

### 3.2 What the tools returned

One row per sample and step. **Record the tool, its version and, for signed metadata,
the trust list and its date.** Different tools can read the same file differently: in
our own test, one image read *invalid* in two tools and *trusted* in a third.

| Sample | Step | Layer | Tool and version | Trust list and its date | What the tool returned, word for word | Date run |
|---|---|---|---|---|---|---|
| | before any step | metadata | | | | |
| | before any step | watermark | | | | |
| | | | | | | |

*This is a technical reading of the file, not a legal finding. "Not found" does not mean
the content was not made with AI.*

**Tools you can use, all free** (as of 24 Nov 2026; check their own pages):

| Case | Tool | Note |
|---|---|---|
| Signed metadata in files or at a URL | `c2pa-check` (github.com/c2pa-design/c2pa-check) or `c2patool` (Content Authenticity Initiative) | Run `c2pa-check` with `--offline`, so it sends nothing. It reports the trust list snapshot it used |
| Your live endpoint, as a user receives the output | `markproof` (github.com/Tippel-AI/markproof) | Unreleased at the time of writing. Writes a report that can be signed |
| A vendor's watermark | The vendor's own detector | Some run only as an online service: uploading a sample sends it to the vendor. Use samples you are allowed to share |
| Text watermarks | Only the holder of the watermark key can check them | If that is your vendor, write down what they tell you, and when |

### 3.3 When you test again

Marks can fail silently, and not only when you release something new. Test again, and
add rows, when:

- the model or the model version changes;
- a step in 3.1 changes, including a CDN or optimiser setting;
- the vendor changes its marking (watch its release notes);
- a signing certificate expires, or the trust list you check against is updated;
- at a fixed interval in any case: ______ .

---

## 4. How people can check where the content came from

The guidelines say the means of detection must be available to the people who may see
the content, and the result must reach them clearly when they want to check (*G para. 75,
77*).

| Question | Your answer | Source |
|---|---|---|
| Where can a person who sees your output check it? (link, page, tool) | | |
| Is it free to use? | | |
| Does the result say whether it comes from metadata or a watermark? | | |
| What does it say about **your** content, word for word? Does it name the model vendor or your product? | | |
| Can people understand it, and is it accessible to people with disabilities? | | |
| Does anything you show claim more than the tool can tell (for example "verified human")? | | |
| Do your marks carry personal data, such as user names, emails or account IDs? (*G para. 94*) | | |

---

## 5. Measure by measure: the code of practice, Section 1

Section 1 of the code has 12 measures that are not optional. Each has a row below. Give
every row one status, and leave none blank:

- **met**: you do what the measure asks, and the evidence is in this sheet or in a
  document you can name;
- **gap**: you checked, and something is missing. Write what, and the next step;
- **not checked**: nobody has looked yet, so it says nothing either way;
- **not applicable**: the measure does not fit this feature. Say why (for example, 3.3
  for AI in a closed physical product that is allowed a single layer of metadata).

| Measure | Serves | What it asks, in short | Status | Evidence | Gap and next step |
|---|---|---|---|---|---|
| 1.1 Marking | 50(2) marked | Signed metadata and a watermark; for free-form text, a watermark alone. Text under 200 tokens is exempt from the watermark | | §2.1 | |
| 1.2 Not removing marks | 50(2) marked | Keep existing metadata marks on content your system takes in and transforms, where feasible; forbid intentionally removing or tampering with metadata marks in your terms or documentation, except for legitimate purposes such as security audits and research (for free and open-source releases, a notice in the documentation is enough); offer no tools that strip marks | | §2.1, your terms | |
| 2.1 Detection | 50(2) detectable | A detection tool for each kind of mark, open to the people who may see the content (for free-form text, see §2.2); free of charge (providers under 1,000,000 monthly users may charge a fee only in narrow cases, never to authorities, researchers, media and similar); a signed copy of the result on request; uploads deleted after detection; a replacement if the tool is retired | | §2.2, §4 | |
| 2.3 Clear results | 50(5) clear | Understandable, accessible results that say, to the extent technically feasible, whether they come from metadata or a watermark, and include any extra information the mark carries | | §4 | |
| 3.1 Effectiveness | 50(2) effective | People can reach the detection result and understand what it means | | §4 | |
| 3.2 Reliability | 50(2) reliable | Low detection error rates, measured on varied content, yours and others' | | §2.3, §3 | |
| 3.3 Robustness | 50(2) robust | Marks and detection keep working through common changes (recompression, resizing, screenshots, format changes; for text, paraphrasing) and deliberate attacks | | §3 | |
| 3.4 Interoperability | 50(2) interoperable | Metadata to an established standard (C2PA is our example; the code names none); public information on how to detect your other marks; an interoperable way to detect watermarks by 2 February 2027 | | §2 | |
| 4.1 Compliance process | Commitment 4: 50(2), (5) | A written, up-to-date description of how you meet these measures; your vendor's documents may be part of it | | this sheet, for what it covers | |
| 4.2 Testing | Commitment 4: 50(2), (5) | Tests before release and regularly, in real-world conditions; you may rely on the vendor's tests if they meet this measure, and you stay responsible; follow up on what fails | | §3 | |
| 4.3 Training | Commitment 4: 50(2), (5); also Art. 4 | Proportionate training for the people who build the feature and are responsible for these measures | | not covered by this form | |
| 4.4 Authorities | Commitment 4: 50(2), (5); in line with Art. 74 | Give the market surveillance authority your documentation and access to marking and detection on its reasoned request | | not covered by this form | |

Count: __ met · __ gap · __ not checked · __ not applicable, of 12. The four add up to 12.
Copy the count to the result.

**Optional measures, not counted:** 1.3 richer provenance information in the metadata,
1.4 a visible-label option for your customers, 2.2 forensic detection, 2.4 material that
helps people understand marks, 3.5 research. Note here any you do: ______

---

**A second pair of eyes.** If you want an outside view of a filled-in sheet, send it to
us, with anything confidential removed, and we will review it free of charge and tell
you what we would check next. Tell us, too, what this form is missing. Our review is not
an audit, a certification, an assurance or legal advice; please do not cite it as a
Heedward review of your compliance.
Send it to hello@heedward.com. How we handle what you send is on our privacy page,
heedward.com/privacy.

*Heedward, Sofia. Version 0.2, 30 November 2026.*
