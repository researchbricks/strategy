# Research Bricks · Open technology landscape

The [activity landscape](ux-activity-landscape.md) maps 22 research and design activities. This inventory maps 34 candidate tools, services and standards back to those activities. The numbers are identifiers. The order carries no product commitment.

## What to try first

1. **Start with a selected moment.** Give FFmpeg a local recording and three manually chosen timestamps. Export images and a small index containing source identifier, requested time, actual frame time and output name. Test a phone recording with variable frame rate. Compare each image with playback.
2. **Add text.** Import an existing timestamped transcript first. Offer local Whisper when none exists. Keep the original text alongside corrections. Test Flemish speech, overlapping voices, silence and names against manual review. Check omissions and invented words as well as time drift. See the [Whisper model card](https://github.com/openai/whisper/blob/main/model-card.md).
3. **Test handover.** Let another researcher open the result without the original software. Export selected evidence only. Compare a folder with CSV and images against a QualCoder exchange file. Check codes, timestamps, memos, redactions and broken links individually.
4. **Test instant notebooks separately.** Try a simple CSV notebook and one with an unsupported dependency. Measure whether a colleague can run, save and reopen the first and gets an actionable explanation for the second.

## How to read the inventory

These are working notes distilled from the supplied research. Project links are starting points for verification. The original citation identifiers could not be resolved from the pasted text. Licence and runtime details are provisional and version dependent. Check the actual release, build flags, weights, data and service terms before distribution. No integration was benchmarked here.

| ID | Project or specification | Related activities |
|---|---|---|
| [T01](#t01) | [Whisper](https://github.com/openai/whisper) | [A10](ux-activity-landscape.md#a10) |
| [T02](#t02) | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | [A10](ux-activity-landscape.md#a10) |
| [T03](#t03) | [WhisperX](https://github.com/m-bain/whisperX) | [A10](ux-activity-landscape.md#a10), [A11](ux-activity-landscape.md#a11) |
| [T04](#t04) | [pyannote.audio](https://github.com/pyannote/pyannote-audio) | [A10](ux-activity-landscape.md#a10), [A11](ux-activity-landscape.md#a11) |
| [T05](#t05) | [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html) | [A09](ux-activity-landscape.md#a09), [A21](ux-activity-landscape.md#a21) |
| [T06](#t06) | [ffmpeg.wasm](https://ffmpegwasm.netlify.app/) | [A09](ux-activity-landscape.md#a09) |
| [T07](#t07) | [OpenCV](https://opencv.org/license/) | [A09](ux-activity-landscape.md#a09), [A11](ux-activity-landscape.md#a11) |
| [T08](#t08) | [MediaPipe](https://github.com/google-ai-edge/mediapipe) | [A11](ux-activity-landscape.md#a11) |
| [T09](#t09) | [Praat](https://praat.org/) | [A11](ux-activity-landscape.md#a11) |
| [T10](#t10) | [Parselmouth](https://github.com/YannickJadoul/Parselmouth) | [A11](ux-activity-landscape.md#a11) |
| [T11](#t11) | [librosa](https://github.com/librosa/librosa) | [A11](ux-activity-landscape.md#a11) |
| [T12](#t12) | [openSMILE](https://www.audeering.com/research/opensmile/) | [A11](ux-activity-landscape.md#a11) |
| [T13](#t13) | [Vink](https://pmc.ncbi.nlm.nih.gov/articles/PMC10981346/) | [A10](ux-activity-landscape.md#a10) |
| [T14](#t14) | [QualCoder](https://github.com/ccbogel/QualCoder) | [A13](ux-activity-landscape.md#a13), [A14](ux-activity-landscape.md#a14) |
| [T15](#t15) | [Taguette](https://github.com/remram44/taguette) | [A13](ux-activity-landscape.md#a13), [A14](ux-activity-landscape.md#a14) |
| [T16](#t16) | [REFI-QDA](https://www.qdasoftware.org/) | [A13](ux-activity-landscape.md#a13), [A16](ux-activity-landscape.md#a16), [A22](ux-activity-landscape.md#a22) |
| [T17](#t17) | [JupyterLite](https://jupyterlite.readthedocs.io/en/stable/troubleshooting.html) | [A15](ux-activity-landscape.md#a15) |
| [T18](#t18) | [Pyodide](https://pyodide.org/en/stable/) | [A15](ux-activity-landscape.md#a15) |
| [T19](#t19) | [OpenRefine](https://openrefine.org/) | [A12](ux-activity-landscape.md#a12) |
| [T20](#t20) | [jsPsych](https://www.jspsych.org/) | [A07](ux-activity-landscape.md#a07), [A08](ux-activity-landscape.md#a08), [A19](ux-activity-landscape.md#a19) |
| [T21](#t21) | [lab.js](https://lab.js.org/) | [A07](ux-activity-landscape.md#a07), [A08](ux-activity-landscape.md#a08), [A19](ux-activity-landscape.md#a19) |
| [T22](#t22) | [SurveyJS Form Library](https://github.com/surveyjs/survey-library) | [A06](ux-activity-landscape.md#a06), [A07](ux-activity-landscape.md#a07) |
| [T23](#t23) | [LimeSurvey](https://github.com/LimeSurvey/LimeSurvey) | [A06](ux-activity-landscape.md#a06) |
| [T24](#t24) | [axe-core](https://github.com/dequelabs/axe-core) | [A18](ux-activity-landscape.md#a18), [A19](ux-activity-landscape.md#a19), [A20](ux-activity-landscape.md#a20) |
| [T25](#t25) | [Pa11y](https://github.com/pa11y/pa11y) | [A19](ux-activity-landscape.md#a19), [A20](ux-activity-landscape.md#a20) |
| [T26](#t26) | [Penpot](https://github.com/penpot/penpot) | [A07](ux-activity-landscape.md#a07), [A17](ux-activity-landscape.md#a17), [A18](ux-activity-landscape.md#a18) |
| [T27](#t27) | [Quant-UX](https://github.com/KlausSchaefers/quant-ux) | [A18](ux-activity-landscape.md#a18), [A19](ux-activity-landscape.md#a19) |
| [T28](#t28) | [Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/resources/calltranscript) | [A01](ux-activity-landscape.md#a01), [A02](ux-activity-landscape.md#a02), [A06](ux-activity-landscape.md#a06), [A08](ux-activity-landscape.md#a08) |
| [T29](#t29) | [Fathom API](https://developers.fathom.ai/) | [A01](ux-activity-landscape.md#a01), [A02](ux-activity-landscape.md#a02), [A08](ux-activity-landscape.md#a08) |
| [T30](#t30) | [Miro REST API](https://developers.miro.com/) | [A02](ux-activity-landscape.md#a02), [A16](ux-activity-landscape.md#a16), [A17](ux-activity-landscape.md#a17), [A21](ux-activity-landscape.md#a21) |
| [T31](#t31) | [Figma REST API](https://developers.figma.com/docs/rest-api/) | [A02](ux-activity-landscape.md#a02), [A17](ux-activity-landscape.md#a17), [A18](ux-activity-landscape.md#a18) |
| [T32](#t32) | [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) | [A02](ux-activity-landscape.md#a02), [A11](ux-activity-landscape.md#a11), [A16](ux-activity-landscape.md#a16), [A21](ux-activity-landscape.md#a21) |
| [T33](#t33) | [RO-Crate](https://www.researchobject.org/ro-crate/) | [A02](ux-activity-landscape.md#a02), [A21](ux-activity-landscape.md#a21), [A22](ux-activity-landscape.md#a22) |
| [T34](#t34) | [Common Workflow Language](https://www.commonwl.org/) | [A05](ux-activity-landscape.md#a05), [A22](ux-activity-landscape.md#a22) |

## Experiments from the study

A indicates an early test, B further exploration and C a constraint or concern. These are qualitative judgements.

| Priority | Experiment | Rationale | Check |
|---|---|---|---|
| **A** | **Video → timestamped screenshots with FFmpeg** | Mature open engine. Clear I/O. Frequent UX artefact. Low interpretive risk. Excellent CWL fit. | Setup-to-result time versus current practice. Useful extraction modes. Windows/macOS/browser consistency. Licence-safe build. |
| **A** | **Local video/audio → reviewed transcript with faster-whisper/Whisper** | Open code+weights. Removes installation barrier. Useful across interview workflows. | Accuracy/correction time across actual UX recordings and languages. Compute requirements. Privacy UX. Provenance export. |
| **A** | **Transcript + word timing + optional speaker segments via WhisperX** | Links text to original evidence and enables clips/screenshots/coding. | Alignment quality. Model-download experience. Diarisation errors. Licence/model terms. |
| **A** | **Open notebook in JupyterLite** | Directly removes Python/Jupyter installation work and reuses an existing application. | Which researcher-relevant packages work in WASM. Load time. Persistence. Fallback route for unsupported notebooks. |
| **A** | **QualCoder + REFI-QDA import/export bridge** | Reuses existing QDA rather than creating another one. Creates portability. | Fidelity of transcripts/codes/memos/media links. Round-trip losses. Researcher workflow. |
| **A** | **axe-core/Pa11y accessibility Brick + guided human checks** | Straightforward automation with strong standards basis, while explicitly preserving human evaluation. | Report comprehensibility for designers. False/misleading results. How manual evidence is attached. |
| **A/B** | **Teams/Fathom project-context import** | Attacks real context fragmentation without rebuilding meeting software. | OAuth/admin friction. Privacy expectations. Portability after disconnect. How much copying it actually eliminates. |
| **A/B** | **Evidence → Miro/Figma links/cards** | Connects open analysis to environments teams already use. | Whether researchers want push, pull or just deep links. Preservation of source provenance. API constraints. |
| **B** | **Rich multimodal transcript** | Could expose information lost in plain transcripts while combining several mature research technologies. | Which observable features researchers actually use. Correction burden. False positives. Accessible presentation. No emotion overclaiming. |
| **B** | **jsPsych/lab.js experiment packaging** | Opens a route from UX testing into reusable behavioural experiments. | Authoring experience, deployment, participant data handling, timing requirements and method guidance. |
| **B** | **OpenRefine as data-cleaning application** | Mature open application solves an adjacent problem already. Little reason to rebuild it. | Smooth project/file handoff. Operation provenance. Usefulness for actual UX datasets. |
| **B** | **SurveyJS/LimeSurvey integration** | Reuse existing open survey technology rather than build another survey system. | Which layer Research Bricks adds beyond link/open/export. Consent/data-storage requirements. |
| **B/C** | **RO-Crate + Web Annotation research bundle prototype** | Could solve portability and provenance across Bricks and applications. | Whether the metadata remains understandable, whether other software can consume it, and whether it materially reduces integration work. |
| **C / watch** | **openSMILE integration** | Technically relevant for rich audio analysis. | Commercial licensing and necessity relative to Praat/librosa must be resolved first. |
| **C / avoid as default** | **Automated emotion inference** | Superficially attractive for “rich transcripts”, but scientific interpretation is hazardous. | Do not make it a default capability absent a clearly defined research method, validated model/domain and explicit researcher choice. Facial signals in particular do not support naïve universal emotion labels. |

## Evidence and reuse

Try CWL to describe execution, Web Annotation to link observations to selected passages, REFI-QDA for qualitative exchange and RO-Crate to package related files. Test each independently. Keep a plain export available. A connector should request only the chosen files or board items and show the destination before sending anything.

For each run, record the input reference, software version, settings, model and prompt where relevant, output, transformations, access limits and reviewer corrections. Keep sensitive records under the project's access controls. Test installation, output correctness and methodological suitability separately. A measured pause may be useful evidence. Its meaning depends on context.

## Candidate profiles

<a id="t01"></a>

### T01 · [Whisper](https://github.com/openai/whisper)

Audio → multilingual transcript. Model family supports speech recognition and related speech tasks.

**Openness** — **MIT for both code and official model weights.**

**Runtime** — Python/PyTorch. Widely reused foundation.

**Possible use** — **High-priority Brick foundation.** Input audio/video plus model/language/options. Output transcript + timestamps + provenance. Could execute locally or on paid compute without changing the method definition.

**Check** — ASR output is evidence processing, not ground truth. Published evaluations have documented hallucinations and demographic/language performance differences. Researcher correction remains necessary for important material.


<a id="t02"></a>

### T02 · [faster-whisper](https://github.com/SYSTRAN/faster-whisper)

Whisper inference implemented with CTranslate2. Transcript segments/timestamps.

**Openness** — MIT code.

**Runtime** — Python ≥3.9 in current package metadata.

**Possible use** — **Very strong execution candidate** for a Whisper Brick, particularly when local performance matters. The exact model licence must still be tracked separately when non-OpenAI weights are selected.

**Check** — Performance claims must be benchmarked on Research Bricks hardware rather than copied from upstream benchmarks.


<a id="t03"></a>

### T03 · [WhisperX](https://github.com/m-bain/whisperX)

ASR + word-level timing. Optionally speaker diarisation through pyannote dependencies.

**Openness** — BSD-2-Clause code. Dependencies have their own licences.

**Runtime** — Python package depends on faster-whisper, PyTorch and pyannote.audio.

**Possible use** — **High-value compositional Brick/workflow** when UX research needs word-level links between transcript, video and screenshots.

**Check** — Alignment models and diarisation models need separate model/licence checks. Higher installation complexity argues for packaging rather than asking researchers to install it manually.


<a id="t04"></a>

### T04 · [pyannote.audio](https://github.com/pyannote/pyannote-audio)

Speaker diarisation and related speech segmentation pipelines.

**Openness** — MIT toolkit code.

**Runtime** — Python/PyTorch. Active toolkit.

**Possible use** — Useful optional stage: audio → speaker-labelled segments/overlap information.

**Check** — **Code licence is not the same as model terms.** Particular pretrained models may require separate acceptance/access. Speaker labels can also be wrong. Do not silently treat them as participant identity.


<a id="t05"></a>

### T05 · [FFmpeg](https://ffmpeg.org/ffmpeg-filters.html)

Media decode/encode, audio extraction, frame extraction, filtering and format conversion. Its filters support frame-rate and scene-change based processing.

**Openness** — Primarily LGPL 2.1+. Enabling optional GPL components changes applicable licensing.

**Runtime** — Native CLI/library across major platforms. Long-lived infrastructure.

**Possible use** — **Exceptional Brick candidate.** Video → audio. Video → timestamped screenshots. Proxy generation. Cropping. Conversion. Its deterministic operations are straightforward to test.

**Check** — Distribution must record the exact FFmpeg build/configuration because licence obligations depend on enabled components.


<a id="t06"></a>

### T06 · [ffmpeg.wasm](https://ffmpegwasm.netlify.app/)

FFmpeg-derived processing in a browser via WebAssembly.

**Openness** — JS wrapper MIT. Underlying FFmpeg core keeps its own LGPL/GPL/component obligations.

**Runtime** — Browser/WASM.

**Possible use** — **Promising browser-local path** for small/medium media operations such as screenshot extraction without installation.

**Check** — **Needs performance testing** on long/high-resolution recordings. Browser memory and CPU constraints may make native/cloud execution more appropriate.


<a id="t07"></a>

### T07 · [OpenCV](https://opencv.org/license/)

General computer-vision and image/video processing.

**Openness** — Apache-2.0 for current OpenCV.

**Runtime** — C++ plus Python/Java interfaces across desktop/mobile platforms.

**Possible use** — Useful for frame comparison, deduplication, cropping, visual-change detection and preprocessing after FFmpeg.

**Check** — An image-processing library does not itself validate behavioural interpretations.


<a id="t08"></a>

### T08 · [MediaPipe](https://github.com/google-ai-edge/mediapipe)

On-device pipelines for landmarks and perception tasks on image/video streams.

**Openness** — Apache-2.0 code in the project.

**Runtime** — Native/mobile/web pipelines. WASM-related build support exists.

**Possible use** — **Interesting experimental source of observable non-verbal features:** head/hand/pose movement or presence over time.

**Check** — Do not turn landmarks into unsupported psychological states. Model-specific accuracy and bias must be assessed separately.


<a id="t09"></a>

### T09 · [Praat](https://praat.org/)

Detailed phonetic/acoustic analysis.

**Openness** — GPL-3-or-later.

**Runtime** — Mature native phonetics application/library ecosystem.

**Possible use** — Strong foundation for **prosodic descriptors** such as pitch/timing rather than “emotion recognition”. Could be exposed through carefully scoped wrappers.

**Check** — Acoustic measurements require method-specific parameter choices. Pitch is not a direct emotion label.


<a id="t10"></a>

### T10 · [Parselmouth](https://github.com/YannickJadoul/Parselmouth)

Python interface to Praat.

**Openness** — GPL-3-or-later.

**Runtime** — Python bridge to Praat.

**Possible use** — Attractive for a Python/CWL Brick that needs reproducible Praat analyses without rebuilding algorithms.

**Check** — GPL implications need consideration for distribution. Methodological parameters still need explicit documentation.


<a id="t11"></a>

### T11 · [librosa](https://github.com/librosa/librosa)

General Python audio-analysis library.

**Openness** — ISC.

**Runtime** — Python scientific stack.

**Possible use** — Good low-level building block for signal features, timing and spectral analyses when a complete Praat workflow is unnecessary.

**Check** — Features are measurements, not validated inferences about participant intention or emotion.


<a id="t12"></a>

### T12 · [openSMILE](https://www.audeering.com/research/opensmile/)

Speech/audio feature extraction widely used in affective-computing research.

**Openness** — Source is available, but the standard openSMILE licence is restricted to private, research and educational use rather than a general permissive commercial open-source licence.

**Runtime** — Native/Python ecosystem.

**Possible use** — **Scientifically interesting, but not a clean default dependency for a commercial Research Bricks distribution.** Treat as optional/reference unless licensing is resolved.

**Check** — Licensing is the main blocker. Emotion-oriented features also risk overinterpretation.


<a id="t13"></a>

### T13 · [Vink](https://pmc.ncbi.nlm.nih.gov/articles/PMC10981346/)

Whisper-oriented transcription application designed for qualitative research. Its published evaluation included authentic interview material across 14 languages and a usability pilot.

**Openness** — **Licence/source packaging needs re-verification before reuse.**

**Runtime** — Existing research-oriented application.

**Possible use** — Valuable **reference implementation** because it demonstrates that exposing Whisper through a researcher-friendly interface is itself useful.

**Check** — Published proof-of-principle evidence is encouraging but does not establish universal accuracy or quantified time saving for Research Bricks.


<a id="t14"></a>

### T14 · [QualCoder](https://github.com/ccbogel/QualCoder)

QDA for text, images, audio and video. Codes, categories, reports and multimedia selections.

**Openness** — LGPL-3.0. Current 4.0 release changed to LGPLv3.

**Runtime** — Python desktop app. Check release compatibility.

**Possible use** — **High-priority integration target as an existing application and interchange endpoint**, not something to rebuild. Potentially open a project, import structured transcripts and export coded material.

**Check** — Its availability of AI features does not make those analyses methodologically valid by default. Research Bricks should preserve method/prompt/model provenance when such functions are used.


<a id="t15"></a>

### T15 · [Taguette](https://github.com/remram44/taguette)

Import documents, highlight passages, apply tags, export highlights/tags/projects.

**Openness** — BSD-3-Clause.

**Runtime** — Local/server Python app. Changelog shows releases through late 2025.

**Possible use** — A simpler textual-QDA alternative. Useful especially where QualCoder is more application than needed.

**Check** — Less suitable for rich audiovisual analysis than QualCoder.


<a id="t16"></a>

### T16 · [REFI-QDA](https://www.qdasoftware.org/)

Open interchange model for QDA sources, segments, codes, annotations, memos, cases and other project entities. `.qdpx` project exchange and `.qdc` codebooks.

**Openness** — Open interoperability specification/schema.

**Runtime** — Implemented by multiple QDA packages including QualCoder.

**Possible use** — **Strategically important.** Research Bricks should prefer producing/importing an established interchange format over inventing a proprietary qualitative-analysis schema where REFI is sufficient.

**Check** — Current exchange is not guaranteed lossless between different packages and the public project format does not provide general round-tripping. Software differences can alter data on import.


<a id="t17"></a>

### T17 · [JupyterLite](https://jupyterlite.readthedocs.io/en/stable/troubleshooting.html)

JupyterLab-style notebooks running entirely in the browser using WebAssembly-based kernels. Files and notebooks can be edited and saved in-browser.

**Openness** — BSD-3-Clause.

**Runtime** — Static web deployment. Pyodide and Xeus Python kernels available.

**Possible use** — **High-value “application Brick”**: open a notebook without Homebrew, Python installation or terminal setup. It can be embedded rather than recreated.

**Check** — It is **not a drop-in replacement for ordinary Jupyter**. Packages requiring unsupported native libraries, multiprocessing or filesystem behaviour may fail.


<a id="t18"></a>

### T18 · [Pyodide](https://pyodide.org/en/stable/)

CPython/scientific environment compiled for browser WebAssembly. `micropip` installs pure-Python or compatible wasm wheels.

**Openness** — Open-source browser Python ecosystem. Individual package licences remain separate.

**Runtime** — Underpins one JupyterLite Python route.

**Possible use** — Useful for lightweight browser Bricks and notebooks with zero host installation.

**Check** — Native Python packages not compiled for WebAssembly remain a major compatibility boundary.


<a id="t19"></a>

### T19 · [OpenRefine](https://openrefine.org/)

Load, explore, clean, reconcile and augment messy tabular data.

**Openness** — BSD-3-Clause.

**Runtime** — Java application. Established open project with governance/community.

**Possible use** — Excellent candidate for opening/cleaning recruitment lists, survey exports or mixed spreadsheets without rebuilding a data-cleaning interface.

**Check** — Cleaning operations can change substantive meaning. Operation history and review matter.


<a id="t20"></a>

### T20 · [jsPsych](https://www.jspsych.org/)

Browser framework for behavioural experiments with timeline/plugin architecture and response collection.

**Openness** — MIT.

**Runtime** — JavaScript/browser, with an academic publication and established research use.

**Possible use** — **Strong bridge from UX into behavioural science.** A Research Brick could package a reproducible study while keeping jsPsych as the execution engine.

**Check** — Study validity depends on task design, sampling, timing requirements and analysis—not merely on using jsPsych.


<a id="t21"></a>

### T21 · [lab.js](https://lab.js.org/)

Browser-based behavioural study framework plus visual builder.

**Openness** — Core library Apache-2. Builder components have different licensing, including AGPL components.

**Runtime** — Browser/JavaScript.

**Possible use** — Another strong experiment candidate, particularly where visual study construction matters.

**Check** — Licence needs to be checked at component level before embedding/distribution.


<a id="t22"></a>

### T22 · [SurveyJS Form Library](https://github.com/surveyjs/survey-library)

JSON-defined forms/surveys embedded in web applications.

**Openness** — MIT for the Form Library. Other SurveyJS products/components have separate commercial licensing.

**Runtime** — Browser/JavaScript.

**Possible use** — Useful as an **open survey-rendering building block** where Research Bricks needs questionnaire execution, rather than building a form engine.

**Check** — Do not generalise the MIT licence to the entire SurveyJS product family. Survey methodology remains a separate concern.


<a id="t23"></a>

### T23 · [LimeSurvey](https://github.com/LimeSurvey/LimeSurvey)

Full self-hosted survey platform.

**Openness** — GPL-2.0-or-later.

**Runtime** — PHP/database web application.

**Possible use** — Better treated as a **full application / connector** than decomposed into Bricks.

**Check** — Operationally heavier than SurveyJS. Integration should not duplicate its mature survey management.


<a id="t24"></a>

### T24 · [axe-core](https://github.com/dequelabs/axe-core)

Automated browser accessibility testing engine for HTML interfaces.

**Openness** — MPL-2.0.

**Runtime** — JavaScript/browser/test environments.

**Possible use** — **High-priority evaluation Brick** producing structured accessibility findings that can be attached to design/test evidence.

**Check** — W3C says automated tools cannot determine accessibility alone. A Brick must present results as findings requiring appropriate human/manual evaluation, not an “accessible/not accessible” verdict.


<a id="t25"></a>

### T25 · [Pa11y](https://github.com/pa11y/pa11y)

Command-line/Node accessibility testing, producing structured page issues.

**Openness** — LGPL-3.0-only.

**Runtime** — Node/CLI.

**Possible use** — Strong CWL/CLI candidate for repeatable URL-based checks, especially in workflows/CI.

**Check** — Same automation limitation as axe. Manual accessibility evaluation remains necessary.


<a id="t26"></a>

### T26 · [Penpot](https://github.com/penpot/penpot)

Open-source browser design/prototyping application with self-hosting options.

**Openness** — MPL-2.0.

**Runtime** — Browser/web app.

**Possible use** — Useful as an open design endpoint/reference. Likely integrate or launch it rather than reproduce its editor.

**Check** — Full product scope is far beyond a Brick. Interoperability should be explored before deep embedding.


<a id="t27"></a>

### T27 · [Quant-UX](https://github.com/KlausSchaefers/quant-ux)

Open-source prototyping/usability-testing environment with interaction analysis.

**Openness** — GPL-3.0.

**Runtime** — Web application.

**Possible use** — **Interesting watch/integration candidate** because it spans design and testing rather than just drawing screens.

**Check** — Needs deeper technical/API and validation review before prioritisation.


<a id="t28"></a>

### T28 · [Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/resources/calltranscript)

APIs for Microsoft 365 artefacts. Teams APIs can retrieve meeting transcript/recording resources subject to permissions. Graph also exposes OneDrive/SharePoint files, Outlook messages and Excel workbooks.

**Openness** — API/service is proprietary. Microsoft’s Python SDK is MIT, which does **not** make the Microsoft service open.

**Runtime** — Cloud API/OAuth.

**Possible use** — **High practical connector priority** for UX teams already living in Microsoft 365. Import assets into an open project representation rather than making Research Bricks dependent on Graph internally.

**Check** — Tenant permissions, admin policies, privacy, rate/API changes and service dependence.


<a id="t29"></a>

### T29 · [Fathom API](https://developers.fathom.ai/)

API access to meeting outputs including transcripts, summaries/action items for authorised meetings.

**Openness** — Proprietary cloud service/API.

**Runtime** — External API.

**Possible use** — Useful optional connector to ingest existing meeting context rather than making researchers copy transcripts manually.

**Check** — Dependence on an external processor. Permissions/data handling must be explicit.


<a id="t30"></a>

### T30 · [Miro REST API](https://developers.miro.com/)

Read/create/update board items and upload certain board assets.

**Openness** — Proprietary service/API.

**Runtime** — External cloud API.

**Possible use** — Useful bidirectional boundary: push evidence cards/screenshots to an existing workspace while retaining canonical evidence outside Miro.

**Check** — API limits, auth and proprietary representation. Avoid making Miro the only copy of evidence.


<a id="t31"></a>

### T31 · [Figma REST API](https://developers.figma.com/docs/rest-api/)

Read a JSON representation of files/nodes and render selected nodes as images. Also offers comments/webhooks.

**Openness** — Proprietary service/API.

**Runtime** — External cloud API.

**Possible use** — Useful for linking research findings to designs, fetching prototype/design context and generating test artefacts.

**Check** — Rate limits and plan/seat constraints exist and can change. Treat Figma as optional integration rather than platform foundation.


<a id="t32"></a>

### T32 · [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/)

W3C model for annotations consisting of bodies/targets, including annotation of segments of resources and timed multimedia.

**Openness** — W3C Recommendation/open web standard.

**Runtime** — JSON/web data model.

**Possible use** — **Less obvious but highly relevant foundation:** one annotation could point to transcript text, video time range, screenshot or document fragment without inventing a proprietary annotation model.

**Check** — General-purpose standard. UX-specific conventions would still need profiles/examples.


<a id="t33"></a>

### T33 · [RO-Crate](https://www.researchobject.org/ro-crate/)

JSON-LD-based packaging/metadata approach for research objects, software, workflows and related resources. Current specification is 1.3.

**Openness** — Open specification/documentation.

**Runtime** — Data/metadata standard rather than execution engine.

**Possible use** — **Promising portability layer** for a Research Bricks project: inputs, outputs, provenance, notebooks, workflow files and evidence could travel together. This is an integration hypothesis, not a settled architecture.

**Check** — Adds metadata complexity. Value must be demonstrated in a real export/import workflow.


<a id="t34"></a>

### T34 · [Common Workflow Language](https://www.commonwl.org/)

Portable descriptions of command-line tools and workflows.

**Openness** — Open community standard. Current official specification family includes CWL v1.2.

**Runtime** — Workflow/tool description. Execution depends on compatible runners.

**Possible use** — Already highly aligned with Research Bricks: use CWL for executable operations instead of creating another tool schema.

**Check** — Not every UI application or proprietary API naturally maps to a command-line operation. Do not force all integrations into one execution model.
