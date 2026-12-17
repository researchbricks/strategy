# Research Bricks · UX activity landscape

Working notes for applied UX researchers and designers. Start wherever the work is blocked. A colleague may need a single screenshot, a notebook or a way to trace a finding back to an interview. Each activity can stand alone.

The 22 activities come from the supplied landscape study and a consultancy workflow. They describe opportunities to investigate. Frequency, time savings and quality gains remain unmeasured. Technology numbers refer to the companion [technology landscape](technology-landscape.md).

## A first field test

Give a researcher a short, consented think-aloud recording and a colleague on a different operating system. Ask them to share three moments where an interface decision matters. For each moment, keep the exact quote, the screen, the original time and the researcher's interpretation separate. Ask the colleague to find the original passage, correct one quote and export the result without the author's help.

Repeat with the team's usual tools on a comparable recording. Swap task order across pairs. Track setup, active minutes, waiting time, manual transfers, failed lookups and corrections. Check what happens when the source moves or access is revoked. A faster workflow that loses the original evidence fails the test.

## Activities at a glance

- [A01 · Project framing and briefing](#a01)
- [A02 · Project context and memory](#a02)
- [A03 · Desk and literature research](#a03)
- [A04 · Research-question formulation](#a04)
- [A05 · Method selection and planning](#a05)
- [A06 · Recruitment and participant operations](#a06)
- [A07 · Study-material preparation](#a07)
- [A08 · Data collection](#a08)
- [A09 · Media ingestion and preparation](#a09)
- [A10 · Transcription and diarisation](#a10)
- [A11 · Rich transcription](#a11)
- [A12 · Data cleaning and structuring](#a12)
- [A13 · Qualitative coding](#a13)
- [A14 · Qualitative pattern analysis](#a14)
- [A15 · Quantitative and computational analysis](#a15)
- [A16 · Synthesis and sensemaking](#a16)
- [A17 · Ideation and concept development](#a17)
- [A18 · Design and prototyping](#a18)
- [A19 · Evaluation](#a19)
- [A20 · Accessibility evaluation](#a20)
- [A21 · Reporting and communication](#a21)
- [A22 · Follow-up and knowledge reuse](#a22)

<a id="a01"></a>

### A01 · Project framing and briefing

**Work** — Sales conversations, stakeholder interviews, briefs, contracts, constraints, objectives

**Friction** — Context often starts in meetings, email and documents rather than a research system. **Integration hypothesis:** gathering this context once could reduce repeated copying.

**Candidate support** — Retrieve transcripts, emails and documents. Extract explicit questions, constraints and decisions. Make provenance visible.

**Human judgement** — Decide what the actual problem is, what assumptions matter, whose interests are represented and what research is warranted.

[Microsoft Graph](technology-landscape.md#t28), [Fathom API](technology-landscape.md#t29)

<a id="a02"></a>

### A02 · Project context and memory

**Work** — Previous research, meeting notes, research questions, files, stakeholder decisions

**Friction** — Evidence becomes fragmented across Teams, mail, Word, Excel, Miro, Figma and local folders. **Needs testing:** measure time spent reconstructing context.

**Candidate support** — Search, linking, deduplication, provenance, project bundles and portable references.

**Human judgement** — Decide relevance and whether old evidence still applies.

[Microsoft Graph](technology-landscape.md#t28), [Fathom API](technology-landscape.md#t29), [Miro REST API](technology-landscape.md#t30), [Figma REST API](technology-landscape.md#t31), [Web Annotation Data Model](technology-landscape.md#t32), [RO-Crate](technology-landscape.md#t33)

<a id="a03"></a>

### A03 · Desk and literature research

**Work** — Existing studies, reports, domain knowledge, prior evidence

**Friction** — Discovery and synthesis can be slow. Provenance can disappear when content is copied into AI tools.

**Candidate support** — Search assistance, reference extraction, document conversion, structured notes, citation-preserving summaries.

**Human judgement** — Assess source credibility, applicability, conflicting evidence and gaps.

Zotero/OpenAlex-type connectors are candidates for a separate study. No need to build a literature manager from scratch.

<a id="a04"></a>

### A04 · Research-question formulation

**Work** — Research questions, assumptions, hypotheses, intended decisions

**Friction** — Questions can be vague, answer the wrong decision, or contain assumptions. GOV.UK explicitly recommends turning unsupported assumptions into research questions.

**Candidate support** — Checklists, alternative formulations, links to relevant methods, optional AI critique.

**Human judgement** — Decide what is worth knowing and what evidence would change a decision.

Method cards. Buddy as optional critic rather than authority

<a id="a05"></a>

### A05 · Method selection and planning

**Work** — Research plan, sampling, method, timing, consent, analysis plan

**Friction** — Researchers must connect a question to an appropriate method under time and budget constraints. GOV.UK recommends selecting methods that produce strong evidence for the least necessary time, effort and cost.

**Candidate support** — Method discovery, planning templates, sample-size aids where methodologically justified, reminders of limitations.

**Human judgement** — Methodological fit, ethics, trade-offs, inclusion, interpretation of methodological literature.

[Common Workflow Language](technology-landscape.md#t34)

<a id="a06"></a>

### A06 · Recruitment and participant operations

**Work** — Recruitment brief, screeners, participant lists, scheduling, incentives

**Friction** — Repetitive transfer between forms, email, calendars and spreadsheets. Sensitive personal data creates privacy obligations. GOV.UK treats recruitment, consent and participant-data management as explicit research activities.

**Candidate support** — Form generation, scheduling links, data normalisation, pseudonymisation workflows, reminders.

**Human judgement** — Inclusion criteria, fairness, consent language, handling vulnerable groups and exceptions.

[SurveyJS Form Library](technology-landscape.md#t22), [LimeSurvey](technology-landscape.md#t23), [Microsoft Graph](technology-landscape.md#t28)

<a id="a07"></a>

### A07 · Study-material preparation

**Work** — Interview guide, task script, prototype, survey, experiment

**Friction** — Repeated formatting and transfer across Word, forms and testing environments.

**Candidate support** — Convert structured question sets into compatible formats. Consistency checks. Randomisation and experiment configuration where appropriate.

**Human judgement** — Whether questions are leading, whether tasks answer the research question, ethical appropriateness.

[jsPsych](technology-landscape.md#t20), [lab.js](technology-landscape.md#t21), [SurveyJS Form Library](technology-landscape.md#t22), [Penpot](technology-landscape.md#t26)

<a id="a08"></a>

### A08 · Data collection

**Work** — Interviews, observations, usability tests, think-aloud, surveys, experiments, analytics

**Friction** — Different modalities create different files and metadata. Recording platforms are convenient but proprietary.

**Candidate support** — Capture metadata, synchronise recordings and notes, standardise exports, timestamp observations.

**Human judgement** — Moderation, probing, participant wellbeing, adapting to the session.

[jsPsych](technology-landscape.md#t20), [lab.js](technology-landscape.md#t21), [Microsoft Graph](technology-landscape.md#t28), [Fathom API](technology-landscape.md#t29)

<a id="a09"></a>

### A09 · Media ingestion and preparation

**Work** — MP4/MOV/WAV, screen recordings, phone recordings

**Friction** — Codec conversion, audio extraction, frame extraction and segmentation are technically routine but annoying to set up.

**Candidate support** — Transcode, normalise, extract audio, generate proxies, thumbnails and timestamped screenshots.

**Human judgement** — Decide which transformations preserve evidence and which screenshots are analytically meaningful.

[FFmpeg](technology-landscape.md#t05), [ffmpeg.wasm](technology-landscape.md#t06), [OpenCV](technology-landscape.md#t07)

<a id="a10"></a>

### A10 · Transcription and diarisation

**Work** — Text, word timestamps, speakers, captions

**Friction** — Manual transcription is expensive. Cloud transcription can create privacy and lock-in concerns. ASR can also hallucinate or perform unevenly across speakers/languages. Whisper is openly available, but automatic transcripts still require checking.

**Candidate support** — Local speech recognition, timestamps, speaker diarisation, subtitle generation, optional cloud execution of the same transparent workflow.

**Human judgement** — Correct ambiguous content, decide appropriate accuracy, protect identities, interpret utterances in context.

[Whisper](technology-landscape.md#t01), [faster-whisper](technology-landscape.md#t02), [WhisperX](technology-landscape.md#t03), [pyannote.audio](technology-landscape.md#t04), [Vink](technology-landscape.md#t13)

<a id="a11"></a>

### A11 · Rich transcription

**Work** — Speech plus pauses, overlap, laughter, intonation, gestures and screen events

**Friction** — Conventional transcripts remove temporal and non-verbal information.

**Candidate support** — Timestamp pauses, speech rate/pitch descriptors, overlap, laughter candidates, visual movement/gesture descriptors and linked screenshots.

**Human judgement** — Decide which signals matter and what they mean. **Do not automatically infer emotions from facial or vocal features.** Reviews of facial expression research show that facial movements are not simple diagnostic read-outs of internal emotional states.

[WhisperX](technology-landscape.md#t03), [pyannote.audio](technology-landscape.md#t04), [OpenCV](technology-landscape.md#t07), [MediaPipe](technology-landscape.md#t08), [Praat](technology-landscape.md#t09), [Parselmouth](technology-landscape.md#t10), [librosa](technology-landscape.md#t11), [openSMILE](technology-landscape.md#t12), [Web Annotation Data Model](technology-landscape.md#t32)

<a id="a12"></a>

### A12 · Data cleaning and structuring

**Work** — Survey exports, participant tables, event logs, coded files

**Friction** — Data arrive in inconsistent shapes and encodings.

**Candidate support** — Type conversion, clustering of spelling variants, reconciliation, reshaping, validation.

**Human judgement** — Decide whether a transformation changes meaning or introduces assumptions.

[OpenRefine](technology-landscape.md#t19)

<a id="a13"></a>

### A13 · Qualitative coding

**Work** — Codes, excerpts, memos, annotations, cases

**Friction** — Commercial QDA systems are capable but can create ecosystem boundaries. Informal AI coding can hide prompts/models and methodology.

**Candidate support** — Coding workspace, search, retrieval, optional suggestions, codebook exchange, provenance.

**Human judgement** — Coding and interpretation depend on chosen qualitative methodology. For reflexive TA there is no single objectively “correct” coding.

[QualCoder](technology-landscape.md#t14), [Taguette](technology-landscape.md#t15), [REFI-QDA](technology-landscape.md#t16)

<a id="a14"></a>

### A14 · Qualitative pattern analysis

**Work** — Themes, categories, conceptual relationships

**Friction** — Generative AI can produce plausible themes very quickly, creating a risk that speed is confused with methodological validity.

**Candidate support** — Search similar passages, retrieve counterexamples, compare versions, expose model/prompt/context, assist memoing.

**Human judgement** — Construct and defend interpretations. Examine reflexivity. Decide whether a thematic, grounded-theory, content-analysis or other framework is appropriate.

[QualCoder](technology-landscape.md#t14), [Taguette](technology-landscape.md#t15)

<a id="a15"></a>

### A15 · Quantitative and computational analysis

**Work** — Notebooks, scripts, statistics, visualisations

**Friction** — Installing Python/Jupyter and dependencies can itself become a barrier. Local environments vary between colleagues.

**Candidate support** — Zero-install notebook environments, reusable scripts, controlled environments and preconfigured examples.

**Human judgement** — Select appropriate statistical methods, inspect assumptions, interpret uncertainty.

[JupyterLite](technology-landscape.md#t17), [Pyodide](technology-landscape.md#t18)

<a id="a16"></a>

### A16 · Synthesis and sensemaking

**Work** — Findings, evidence clusters, maps, journeys, opportunities

**Friction** — Evidence is often manually moved into whiteboards. Quotes become detached from source data. GOV.UK recommends preserving recordings so observations and quotes can be checked against original evidence.

**Candidate support** — Create evidence cards linked back to timestamps/sources. Group and search observations. Push selected items to whiteboards.

**Human judgement** — Define findings and implications, distinguish observations from interpretations, weigh contradictory evidence.

[REFI-QDA](technology-landscape.md#t16), [Miro REST API](technology-landscape.md#t30), [Web Annotation Data Model](technology-landscape.md#t32)

<a id="a17"></a>

### A17 · Ideation and concept development

**Work** — Opportunity areas, sketches, alternatives

**Friction** — Teams can jump from one interpretation to a single solution too quickly. The Double Diamond explicitly encourages multiple answers before delivery.

**Candidate support** — Organise evidence, retrieve analogous patterns, generate alternatives as optional stimulus.

**Human judgement** — Choose what is desirable, ethical and strategically appropriate.

[Penpot](technology-landscape.md#t26), [Miro REST API](technology-landscape.md#t30), [Figma REST API](technology-landscape.md#t31)

<a id="a18"></a>

### A18 · Design and prototyping

**Work** — Flows, wireframes, UI, interactive prototypes

**Friction** — Artefacts move between design and research environments. Findings are manually copied back to design.

**Candidate support** — Link evidence to design nodes, generate test versions, export assets, accessibility checks.

**Human judgement** — Interaction choices, trade-offs, visual hierarchy, product judgement.

[axe-core](technology-landscape.md#t24), [Penpot](technology-landscape.md#t26), [Quant-UX](technology-landscape.md#t27), [Figma REST API](technology-landscape.md#t31)

<a id="a19"></a>

### A19 · Evaluation

**Work** — Usability tests, experiment results, accessibility findings

**Friction** — Evaluation methods have different validity requirements and produce different kinds of evidence.

**Candidate support** — Recording and data processing, test instrumentation, accessibility scans, quantitative calculations.

**Human judgement** — Decide whether the evidence supports a conclusion and what should change.

[jsPsych](technology-landscape.md#t20), [lab.js](technology-landscape.md#t21), [axe-core](technology-landscape.md#t24), [Pa11y](technology-landscape.md#t25), [Quant-UX](technology-landscape.md#t27)

<a id="a20"></a>

### A20 · Accessibility evaluation

**Work** — Automated findings, manual checks, assistive-technology tests

**Friction** — Automated tools can identify only part of the problem. W3C explicitly states that tools cannot determine accessibility on their own and human judgement remains required.

**Candidate support** — Automated scan, issue localisation, guided manual checks, evidence capture.

**Human judgement** — Manual evaluation, task-level usability, severity and actual impact for disabled users.

[axe-core](technology-landscape.md#t24), [Pa11y](technology-landscape.md#t25)

<a id="a21"></a>

### A21 · Reporting and communication

**Work** — Reports, decks, decision logs, clips, evidence excerpts

**Friction** — Reports often duplicate material already in analysis environments and can lose traceability.

**Candidate support** — Generate structured evidence tables, exports, citation-linked clips and reproducible charts.

**Human judgement** — Narrative, emphasis, uncertainty, recommendations and stakeholder communication.

[FFmpeg](technology-landscape.md#t05), [Miro REST API](technology-landscape.md#t30), [Web Annotation Data Model](technology-landscape.md#t32), [RO-Crate](technology-landscape.md#t33)

<a id="a22"></a>

### A22 · Follow-up and knowledge reuse

**Work** — Research repository, lessons learned, reusable methods, validated tools

**Friction** — Useful code, prompts and processing workflows are often recreated in later projects.

**Candidate support** — Version tools/workflows, preserve validation evidence, searchable project metadata and reusable Brick definitions.

**Human judgement** — Decide when prior findings remain applicable and when new research is needed.

[REFI-QDA](technology-landscape.md#t16), [RO-Crate](technology-landscape.md#t33), [Common Workflow Language](technology-landscape.md#t34)

## Across every activity

Keep consent and access conditions with the material. Distinguish an original observation from a transformation, interpretation or design decision. Show where data goes before any external transfer. Make AI optional and disclose the model, prompt, context and recorded corrections.

The next research gaps are recruitment and consent, anonymisation across text and media, quantitative UX metrics and literature retrieval. No expansion order for other audiences is implied.

Further reading includes the [GOV.UK user research manual](https://www.gov.uk/service-manual/user-research), [Braun and Clarke on thematic analysis](https://www.thematicanalysis.net/faqs/) and [W3C accessibility evaluation guidance](https://www.w3.org/WAI/test-evaluate/).
