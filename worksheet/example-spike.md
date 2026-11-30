# Worked example: our own test, filled in

This is the [worksheet](worksheet.md) filled in with the results of a test we ran
ourselves in November 2026. It shows what a filled-in sheet looks like, and what our test
found.

**Read this first.**

- **We are not a provider.** We generated images with four public generators and sent
  them through the routes their users would. To show the form in use, sections 2 and 3 of
  **Feature A** treat our Gemini image as the output of an imaginary product. Those two
  sections are our real results. The result and sections 1, 4 and 5 are **illustrative
  answers** for that imaginary product, marked *(illustrative)*.
- **Feature B** is a text feature. We have not tested text marks; the whole of Feature B
  is illustrative and shows how the form handles a case that, as far as we know, only the
  vendor, or people it grants access, can check.
- **The appendix** gives our results for all four generators, including the case where
  three checkers disagreed.
- **Our images came from the vendors' own apps**, not their APIs. A product that calls an
  API should check that the API's output carries the same marks: that is the "before any
  step" row in section 3.

As in the worksheet, *Code Measure n* means a measure of the code's Section 1 (providers),
and *G para. n* a paragraph of the Commission's guidelines.

*These are technical readings of the files, not legal findings. "Not found" does not mean
the content was not made with AI. They are not findings against any vendor.*

*Drafted with an AI agent. [At go-live: checked by Heedward's founders on (date). The
sources named here are files in our test repository: publish them with the package, or
mark them as not published.]*

---

# Feature A: an image feature on Google's Gemini models

## Result *(illustrative, on our real test results)*

| | |
|---|---|
| The feature | "Product X": an image from a prompt, made by Google's Gemini image model *(illustrative)* |
| In scope? (§1) | Illustrative reading: in scope (*G para. 10–11*; Article 50(2): it generates images) |
| Marks on the output (§2) | Signed C2PA metadata and a SynthID watermark, both applied by Google |
| What reaches the people who see it (§3) | The watermark was still detected after all five routes tested: resize, LinkedIn, Slack, WhatsApp photo, screenshot. The signed metadata survived none of them. One image per route |
| How they can check (§4) | synthid.com or the Gemini app, free but rate-limited. The result names Google, not Product X |
| Code measures (§5) | 2 met · 3 gap · 7 not checked · 0 not applicable, of 12 |
| Do next | 1. Keep the signed metadata through Product X's own resize: re-sign after resizing, or serve the original (3.3). <br>2. Get Google's documents on which outputs carry C2PA and SynthID, and on its testing (1.1, 3.2). <br>3. Test again with more images, and the watermark under harder treatment (4.2) |
| For counsel | Whether a result that says "Google AI", not "Product X", is enough for this feature |
| Next test (§3.3) | On the next Gemini model version, or in three months |
| Prepared by, date | Heedward, 24 Nov 2026 (results); 30 Nov 2026 (this form) |

*This is a record of what was checked and what it returned, not a statement that the
feature complies.*

## 1. The feature, and whether it is in scope *(illustrative)*

| | Answer | Source |
|---|---|---|
| The feature, and what it outputs | "Product X", image from a prompt; JPEG | Imaginary |
| Model, vendor, how it is called | Google, Gemini image generation. In our test, the Gemini Mac app; a real product would call Google's API | Our sample `gemini-01.jpg`, 4 Nov 2026 (`samples-log.csv`) |
| Who sees it, where it goes | The product's users and anyone they share with. Resized to a 1200 px wide JPEG for the gallery; shared on LinkedIn, Slack and WhatsApp, or screenshotted | Imaginary; the steps match our test routes |
| Filled in by, date | Heedward, from runs of 4, 5, 6, 12 and 24 Nov 2026 | — |

| Question | Answer | Source |
|---|---|---|
| Offered under its own name, in the EU? | Yes | *G para. 10–11* |
| Generates images people see? | Yes: new images, not arranged existing content | *G para. 65* |
| Does an exception apply? | No: it creates a new image, which is not standard editing | *G para. 90–92* |
| **Reading** | Illustrative reading for Product X: **in scope** | — |

## 2. The marks: what is on the output, and who puts it there

### 2.1 The marks on the output

| Layer | Who applies it | Technique, as the file names it | Source |
|---|---|---|---|
| Signed metadata | Google | C2PA manifest signed by "Google LLC"; two manifests; actions recorded include `c2pa.opened` and `c2pa.transcoded`; digital source types `algorithmicallyEnhanced` and `trainedAlgorithmicMedia` | `baseline-2026-11-04.csv`, row `gemini/gemini-01.jpg` |
| Imperceptible watermark | Google | SynthID. Google's manifests describe a SynthID watermark in the text of an action; they do not name it in a soft-binding assertion | Our research note (`research/c2pa-and-ai-content-marking.md`) §6, "What the manifests say" |
| Other | None seen | — | — |

### 2.2 How the marks can be detected

| Layer | Tool | Local or online, free, who may use it | Source |
|---|---|---|---|
| Signed metadata | Any C2PA validator: we used `c2patool` 0.28.4, `c2pa-check` 0.6.3 and the Digimarc browser extension | `c2patool` and `c2pa-check`: local, free, anyone. The Digimarc extension: free; it uses an online resolver for watermarks, and we did not check what it sends for metadata. The verdict depends on how each tool decodes the file and on the trust list it loads (appendix, A.3) | Desk check, 24 Nov |
| Watermark | synthid.com; the Gemini app | Online: the file is uploaded to Google. Free. We were stopped after about 25–30 uploads on 5 Nov, for about 23 hours, and after 4 on 6 Nov; 9 went through on 12 Nov. We saw no published limit | Our research note (`research/c2pa-and-ai-content-marking.md`) §6, "Tool limits" |

### 2.3 The vendor's documents relied on, and what we could not find

| Topic | Document, or not found | Covers this use? | Asked the vendor? |
|---|---|---|---|
| Which outputs carry C2PA and SynthID | **Not looked for in our test.** A real provider would start here | — | No |
| Google's testing of its marks | **Not looked for** | — | No |
| A way to check SynthID locally, or by API, for a pipeline test | Not found in Google's public tools (web only, as we used them) | — | No |
| A published upload limit for synthid.com | Not found on synthid.com | — | No |

## 3. Survival

### 3.1 The pipeline after generation

| # | Step | How we ran it | Source |
|---|---|---|---|
| 1 | Resize to 1200 px wide JPEG, quality 80 | `sips`, scripted ("local export") | Our route script's README, `c2pa-check/README.md` in our test repository (not the c2pa.design tool) |
| 2 | Shared as a LinkedIn message | By hand, downloaded by the recipient | Our research note (`research/c2pa-and-ai-content-marking.md`) §6, "Routes" |
| 3 | Sent as a file in a Slack DM (desktop app) | By hand | same |
| 4 | Sent as a WhatsApp "Standard" photo | By hand | same |
| 5 | Screenshot (macOS) | By hand | same |
| 6 | Sent as a WhatsApp document | By hand, saved on the sending Mac | same |
| 7 | Harder treatment: JPEG quality 50 and 30, centre crop, 512 px wide, five JPEG passes | Scripted | `treatment-and-second-images-2026-11-12.csv` |

### 3.2 What the tools returned

Metadata tools: `c2patool` 0.28.4 with the C2PA Trust List and settings in
`spike/trust/` (runs of 4–12 Nov), and `c2pa-check` 0.6.3 with its bundled trust list of
26 Sep 2026 (run of 24 Nov). The `c2pa-check` output is in `spike/results/c2pa-check-2026-11-24/`. Watermark tool: synthid.com, as it was on each date.

| Step | Layer | Tool | What the tool returned | Date |
|---|---|---|---|---|
| Before any step | metadata | `c2patool` 0.28.4 | Trusted; signer Google LLC | 4 Nov |
| Before any step | metadata | `c2pa-check` 0.6.3 | "PRESENT", "VALID", "TRUSTED (2026-09-26-75cacc98b79e)", signer "Google LLC · Google LLC", "algorithmicallyEnhanced (AI enhanced)" | 24 Nov |
| Before any step, metadata removed | watermark | synthid.com | "SynthID was detected; this media was made or edited with Google AI" | 5 Nov |
| 1 Resize | metadata | `c2patool` 0.28.4 | "Error: No claim found" | 5–12 Nov |
| 1 Resize | watermark | synthid.com | "SynthID was detected; this media was made or edited with Google AI" | 6 Nov |
| 2 LinkedIn | metadata | `c2patool` 0.28.4 | "Error: No claim found" | 5–12 Nov |
| 2 LinkedIn | watermark | synthid.com | "SynthID was detected; this media was made or edited with Google AI" | 6 Nov |
| 3 Slack | metadata | `c2patool` 0.28.4 | "Error: No claim found" | 5–12 Nov |
| 3 Slack | watermark | synthid.com | "SynthID was detected; this media was made or edited with Google AI" | 12 Nov |
| 4 WhatsApp photo | metadata | `c2patool` 0.28.4 | "Error: No claim found" | 5–12 Nov |
| 4 WhatsApp photo | watermark | synthid.com | "SynthID was detected; this media was made or edited with Google AI" | 6 Nov |
| 5 Screenshot | metadata | `c2patool` 0.28.4 | "Error: No claim found" | 5–12 Nov |
| 5 Screenshot | watermark | synthid.com | "SynthID was detected; this media was made or edited with Google AI" | 6 Nov |
| 6 WhatsApp document | metadata | `c2patool` 0.28.4 | Trusted; signer Google LLC. **Not settled:** the copy was saved on the sending Mac, which may have kept the original | 5–12 Nov |
| 7 Harder treatment (5 files) | metadata | `c2patool` 0.28.4; `c2pa-check` 0.6.3 | "No claim found" on all five; "ABSENT" on all five | 12 Nov; 24 Nov |
| 7 Harder treatment | watermark | — | **Not checked** | — |

*Technical readings of the files, not legal findings. "Not found" does not mean the
content was not made with AI.*

**What this shows, for this image and these paths:** the signed metadata did not survive
any step that changed the file. The watermark was still detected after steps 1 to 5. Its
limits under harder treatment were not tested. One image, one run per step.

### 3.3 When to test again *(illustrative)*

On a new Gemini model version; when the resize step or the CDN changes; when Google's
release notes mention marking; when the trust list is updated. In our own test, one
Copilot file got `signingCredential.expired` from `c2patool` 0.28.4 on 12 Nov, which it had
not reported on 4 Nov; we have not checked why (appendix, A.3). The date of the run can
change the result.

## 4. How people can check origin *(illustrative)*

| Question | Answer | Source |
|---|---|---|
| Where can a person check? | synthid.com or the Gemini app; for the metadata, any C2PA viewer | §2.2 |
| Free? | Yes, but rate-limited; we saw no published limit | §2.2 |
| Metadata or watermark? | synthid.com says "SynthID was detected", so the watermark | §3.2 |
| What it says about **this** content | "made or edited with Google AI". It names Google, not Product X | §3.2 |
| Understandable, accessible? | The wording is plain. Accessibility **not checked** | §3.2 |
| Overclaims? | None seen in Product X's own text *(illustrative)* | — |
| Personal data in the marks? | **Not checked** in our test | — |

## 5. Measure by measure *(illustrative)*

| Measure | Status | Evidence | Gap and next step |
|---|---|---|---|
| 1.1 Marking | Met | Both layers present before any step (§2.1, §3.2) | Find Google's document that says which outputs carry them |
| 1.2 Not removing marks | Not checked | — | Check Product X's terms for a clause that forbids removing marks |
| 2.1 Detection | Met | Free C2PA validators; synthid.com, free but rate-limited (§2.2) | No local or API check for SynthID found (we did not look for an API) |
| 2.3 Clear results | Not checked | The result says it comes from the watermark (§4); accessibility not checked | Check accessibility |
| 3.1 Effectiveness | Not checked | — | Ask a few users what the result tells them |
| 3.2 Reliability | Not checked | Google's testing not looked up (§2.3) | Find Google's published error rates |
| 3.3 Robustness | **Gap** | Product X's own resize removes the signed metadata; the watermark survived all five routes (§3.2) | Re-sign after resizing, or serve the original |
| 3.4 Interoperability | Not checked | The metadata is C2PA, which we take to be an established standard (the code names none); how the watermark can be detected across providers depends on Google | Check what Google publishes on detecting SynthID |
| 4.1 Compliance process | **Gap** | This sheet covers part of it | Write down the rest of the process; keep this sheet current (§3.3) |
| 4.2 Testing | **Gap** | Tested once, 4–24 Nov, one image per route (§3) | More samples; harder treatment for the watermark; the LinkedIn feed, not only messages |
| 4.3 Training | Not checked | Not covered by this form | — |
| 4.4 Authorities | Not checked | Not covered by this form | — |

Count: 2 met · 3 gap · 7 not checked · 0 not applicable, of 12.

---

# Feature B: a text summary on a hosted model *(all illustrative)*

We have not tested text marks. This shows how the form records a case that only the
model vendor can check.

| § | Question | Illustrative answer |
|---|---|---|
| 1.1 | The feature | "Product Y" summarises customer documents with a model hosted by "Vendor Z" and shows the summary in its app |
| 1.2 | In scope? | A summary is not an exception: the guidelines list AI-generated summaries among the changes that need marking (*G*, examples after para. 92) |
| 2.1 | Marks | Free-form text cannot carry metadata, so the code expects a watermark alone (*Code Measure 1.1*). Product Y's summaries run 80–300 tokens. The code asks for no watermark on "very short text", defined for now as shorter than 200 tokens (glossary of Section 1): summaries of 200 tokens or more need one, shorter ones do not. The line is the code's; Article 50(2) sets none |
| 2.1 | Who applies it | Whether Vendor Z watermarks its text: per Vendor Z's documentation [link, date read], or **unknown** |
| 2.2 | Detection | As far as we know, text watermarks are keyed: only the key holder can check them. The code allows detection to be limited to verified experts (*Code Measure 2.1*). Write what Vendor Z allows, and since when |
| 3.1 | Pipeline | Truncation to fit the screen; a second model pass to shorten long summaries; users edit the text before sending it on. Published research reports that paraphrasing by a model removes almost all text watermarks (our research note, `research/text-watermarking-meta-seal.md` §5), and these steps change the text; we have not tested them |
| 3.2 | Results | "Not checkable by Product Y: Vendor Z holds the key. Asked Vendor Z on [date]: [answer]." |
| 4 | Checking origin | Where a person who reads the summary can check it, if anywhere, and who runs the check |
| 5 | Measures | 1.1, 2.1 and 3.2 rest on Vendor Z's marks, detection and testing: **not checked** until Vendor Z answers, then met or gap. Product Y stays responsible either way: it gives its users access to detection (2.1), and its own steps (truncation, second pass) affect robustness (3.3) and are its to test (4.2). 1.2: if customer documents arrive as PDF or Word files carrying marks, keep them where feasible; check Product Y's terms for a no-removal clause |

The honest record is short: what the vendor says it does, what you asked and when, and
what you change in the text afterwards.

---

# Appendix: all four generators

One image per generator, created on 4 Nov 2026 in each vendor's own app (Firefly used
Google's Gemini 3.1 model). Metadata read with `c2patool` 0.28.4 and our trust settings;
watermarks with the vendors' tools.

## A.1 Before any step

| Generator | Signed metadata (`c2patool` 0.28.4, 4 Nov) | Watermark, metadata removed (5 Nov) |
|---|---|---|
| ChatGPT | Trusted; signer "OpenAI OpCo, LLC" | synthid.com: SynthID detected, OpenAI. OpenAI Verify: "SynthID detected; Content Credentials not detected" |
| Gemini | Trusted; signer Google LLC | synthid.com: SynthID detected, Google AI |
| Firefly (Gemini 3.1) | Trusted; signer Google LLC; no Adobe manifest | synthid.com: SynthID detected, Google AI |
| Copilot | **Invalid**: `claim.malformed`, `signingCredential.untrusted` | synthid.com: not detected. No public detector for Microsoft's watermark found |

## A.2 After the steps

| Step | Signed metadata, all four | Watermark: ChatGPT | Gemini | Firefly (Gemini 3.1) |
|---|---|---|---|---|
| Resize (JPEG q80, 1200 wide) | Gone | Detected | Detected | Detected |
| LinkedIn message | Gone | Detected | Detected | Detected |
| Slack DM file | Gone | Detected | Detected | Detected |
| WhatsApp photo | Gone | Detected | Detected | Detected |
| Screenshot | Gone | Detected | Detected | Detected |

Sources: `routes-2026-11-05.csv`, `detector-checks-2026-11-05.csv`, our research note (`research/c2pa-and-ai-content-marking.md`) §6.
ChatGPT was checked with OpenAI Verify and synthid.com, the others with synthid.com. The
Slack PNGs (ChatGPT, Firefly) were byte-identical to our copies with the metadata
removed, so those copies' results carry over; Gemini's Slack file was re-encoded and
checked on its own (12 Nov).
Copilot's watermark could not be checked on any step.

## A.3 One file, three verdicts

The Copilot image (`copilot-01.png`) shows why section 3 records the tool, its version
and the trust list:

| Tool | Trust list | What it returned |
|---|---|---|
| `c2patool` 0.28.4, 4 Nov | C2PA Trust List, `spike/trust/` | Invalid: `claim.malformed` ("soft binding assertion could not be decoded"), `signingCredential.untrusted` |
| `c2patool` 0.28.4, 12 Nov | same | As above, plus `signingCredential.expired` (recorded in our research note (`research/c2pa-and-ai-content-marking.md`) §6; the output itself was not saved) |
| `c2pa-check` 0.6.3, 24 Nov | Bundled, 26 Sep 2026 | "INVALID", "NOT ON THE TRUST LIST", signer Microsoft Corporation |
| Digimarc extension (Chrome Web Store), 24 Nov | The extension's own | Trusted, signed by Microsoft Corporation, labelled Interim; watermark `com.microsoft.invismark.1` (as shown on screen, 24 Nov; `research/c2pa-check-providers.md` §6.8) |

The malformed claim comes from a unit value, `"percentage"`, in Copilot's soft-binding
assertion; the 2.5 spec defines `"pixel"` and `"percent"`, and `c2pa-rs` rejects the
assertion (our research note (`research/c2pa-and-ai-content-marking.md`) §6). That is a format mismatch with one validator library, not a
finding against Microsoft. "Interim" most likely refers to C2PA's interim trust list,
frozen since 1 January 2026 (our research note (`research/c2pa-and-ai-content-marking.md`) §3); we have not confirmed what the extension
means by it.

Three tools, three dates, two verdicts. A result without its tool, version, trust list
and date cannot be checked by anyone else.

*Technical readings of the files, not legal findings, and not findings against any
vendor.*
