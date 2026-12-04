# Tools for the checks

All free, as of 24 November 2026. Check each tool's own page for changes. Run everything
locally. Nothing in this file uploads the user's files, and nothing in it downloads or
installs a tool: the user installs the tools once, as the README's "Set-up for the
checks" says.

## Signed metadata: `c2pa-check`

Open source (MIT or Apache-2.0), by c2pa.design: github.com/c2pa-design/c2pa-check.
Tested on version 0.6.3.

**Not installed?** Do not install it yourself, and do not run it through `npx`, which
downloads it on every run. Ask the user to do the one-time set-up in the README ("Set-up
for the checks"): version 0.6.3 from the project's GitHub release, with its checksum
checked. Then confirm with `c2pa-check --version`. If the user would rather not install
it, use `c2patool` if they have it, or record the check as not run.

**Run offline.** `--offline` keeps it on the bundled trust list and stops its error
reports; the environment variable stops them too:

Write the output to a temporary folder outside the project, not into it:

```bash
OUT="$(mktemp -d)"
C2PA_TELEMETRY=0 c2pa-check path/to/sample.jpg --offline --format json > "$OUT/sample.c2pa.json"
C2PA_TELEMETRY=0 c2pa-check 'samples/**/*.{jpg,png,webp}' --offline --format json > "$OUT/all.c2pa.json"
```

`trust status` does not take `--offline`; do not run it. The trust list version is in the
JSON.

**What to copy into the sheet** (JSON, one object per file):

| Field | Goes in §3.2 as |
|---|---|
| `.result.engine.name`, `.result.engine.version` | Tool and version |
| `.result.engine.trust_list_version` | Trust list and its date |
| `.result.credential.status` (for example `valid_trusted`, or absent) | What the tool returned |
| `.result.validation.errors[].code` | What the tool returned, word for word |
| `.result.signer.organization` | What the tool returned |
| `.result.source.digital_source_type` | What the tool returned |
| `.result.asset.sha256` | Which file it was |

With `jq`:

```bash
jq '.[] | {file: .target, tool: .result.engine.name, version: .result.engine.version,
  trust_list: .result.engine.trust_list_version, status: .result.credential.status,
  errors: [.result.validation.errors[]?.code], signer: .result.signer.organization,
  source: .result.source.digital_source_type, sha256: .result.asset.sha256}' sample.c2pa.json
```

For personal data (skill rule 7), look at `.result.signer` and `.result.metadata.fields`.

## Signed metadata: `c2patool`

The Content Authenticity Initiative's own tool. If the user has it, `c2patool --version`
and `c2patool path/to/sample.jpg`. Its trust verdict depends on the trust settings it is
given; without them it can read a trusted file as untrusted. Record which settings were
used.

## Different tools, different verdicts

On our own test (November 2026), one image read *invalid* in `c2patool` 0.28.4 and in
`c2pa-check` 0.6.3, and *trusted* in a browser extension. The tools differ in how they
decode the file and in the trust list they load; we have not confirmed which list the
extension uses. A
validation result can also change with the date it is run, for example when a certificate
expires. That is why §3.2 records the tool, its version, the trust list and the date for
every result. Do not reconcile different verdicts; record each.

## A live endpoint: `markproof`

Open source (Apache-2.0): github.com/Tippel-AI/markproof. Unreleased as of 24 Nov 2026.
Do not install it yourself. If the user has set it up (README, "Set-up for the checks"),
run it from a temporary folder outside the project:

```bash
MP="$(mktemp -d)"   # outside the project
cd "$MP" && markproof init              # writes a starting markproof.yaml here
markproof run --config markproof.yaml --report-dir "$MP/report"
```

It calls the user's running endpoint as a user would and checks what arrives, including
C2PA on media. Point it only at an endpoint the user owns, with their OK, and preferably
staging. In its config, `applicability` records which obligations the user declares; an
obligation declared not applicable is skipped and named as skipped. Its text-watermark
rule needs the `synthid` extra and the watermark keys, which only the key holder has.

## Watermarks: the vendor's own detector

The image watermarks we tested (SynthID, OpenAI's, Microsoft's InvisMark) could be read only
with the vendor's own tool, or not at all; some others, such as TrustMark, have open
decoders. Some detectors run only as an online service. Using one uploads the file to the vendor.
Tell the user so, and let them run it and paste the answer.

| Vendor mark | Detector, as of 24 Nov 2026 | Note |
|---|---|---|
| Google SynthID | Google's SynthID Detector (synthid.com), web upload | We were rate-limited after about 25–30 uploads in a day; we saw no published limit |
| OpenAI | OpenAI's own verification tool, web upload | On our test it also reported SynthID on OpenAI images |
| Microsoft InvisMark (Copilot) | No public detector found | Record "not checkable" |
| Adobe TrustMark | Open-source decoder (github.com/adobe/trustmark) | The Digimarc browser extension also recovers credentials from TrustMark and Digimarc marks, through an online resolver |

Record the detector's answer word for word, with the date. A "not detected" from one
vendor's tool says nothing about another vendor's mark.

## Text

Free-form text cannot carry metadata, so the code of practice expects a watermark alone
(Measure 1.1). The code exempts very short text and says free-form text over 200 tokens
must still be watermarked (Sub-measure 1.1.2). Text
watermarks are statistical and keyed: only whoever holds the key can check them, and the
code allows access to detection to be restricted, with access kept for verified expert
users (Sub-measures 1.1.2, 2.1.2). If the model
vendor holds the key, the user cannot check their own output unless the vendor grants
access. Published research reports that paraphrasing largely removes text watermarks (for
example, Meta's TextSeal2 paper, October 2026); truncation and a second model pass change
the text too. We have not tested this ourselves.

In §3.2, write: "Not checkable by us: the key holder is [vendor]." Draft a short question
the user can send the vendor: whether the model's text output is watermarked, how it can
be detected, by whom, and what the vendor has tested.
