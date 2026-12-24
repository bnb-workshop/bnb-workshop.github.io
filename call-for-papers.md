---
title: Call for Papers
description: Call for papers, key dates, tracks, and submission guidelines for the BnB workshop at ICLR 2027.
---
{% assign w = site.data.workshop %}

We invite contributions on structural priors for interpretability, alignment, and safety of frontier models. We equally welcome arguments for the opposing case, namely that scale and post-hoc alignment are sufficient, and that building constraints into a model costs capability without providing sufficient additional assurance.

{% if w.openreview_url != "" %}Submissions are handled via OpenReview. **[Submit your paper here]({{ w.openreview_url }}).**{% else %}Submissions will be handled via OpenReview. **The submission link will be posted here soon.**{% endif %}

## Key dates

{% include dates.html %}

## Topics of interest

Topics of interest include (but are not limited to):

**Safety and control by design.** We welcome research studying which properties a system can be built to have rather than trained to display. These include restricted action spaces, enforced abstention conditions, built-in halting conditions inside the inference loop, and closure of control properties under composition.

**Interpretability by design.** What do interpretable-by-design models allow that post-hoc methods cannot guarantee? This can include exploring whether interpretable models are genuinely auditable, and whether interpretability indeed leads to better monitoring, steering, and control than simpler approaches (e.g., prompting). Moreover, we welcome work discussing potential applications enabled by explicitly exposing otherwise opaque components of a model's reasoning.

**Causality by design.** Does explicitly introducing causal structure in the model's architecture or inference improve its generalisation? Can causal structures be incorporated in mid- or post-training? These works could include studies on alternative, more causally aligned approaches to chain-of-thought reasoning, as well as works studying failure modes of existing reasoning structural priors through the lens of causality.

**Different forms of priors.** What are some of the forms that structural priors incentivising alignment, interpretability, or safe behaviours may take? We welcome submissions discussing how structural priors may be introduced at different points of a frontier model's pipeline: its architecture, by modifying data collection, during pre-training, or during post-training. Crucially, we invite works exploring what sorts of guarantees one may impose by introducing priors at different stages of a model's training.

## Submission tracks

To encourage reach and incentivise submissions of works in progress, we have three tracks:

- **Tiny papers (2 pages):** This track should be used for discussing early, interesting research directions in a format that is accessible and concise. This track is designed to be an easy entry point for early career researchers or students that wish to break into AI research. As such, we will enforce a strict **no-generative-AI policy** for the write-up (although using AI for assisting with organization, coding, literature search, etc. is allowed).
- **Short papers (4 pages):** This track is designed for presenting early proofs of concept, works in progress, and position papers introducing some novel research insight or method. Therefore, one would not expect these submissions to have a fully evaluated method or contribution, but we will still expect these submissions to introduce novel ideas and to properly position themselves in the literature. Because this track is built to highlight interesting early works, we will enforce a strict **no-generative-AI policy** for the write-up (although using AI for assisting with organization, coding, literature search, etc. is allowed).
- **Long papers (up to 8 pages):** This track is for more polished works proposing or discussing novel ideas and research, where the evidence presented in favour of the paper's proposed method or claim is properly backed with at least a moderate amount of evidence (i.e., it is not just a proof-of-concept result). Please note that submitting to this track will require authors to nominate a reciprocal reviewer with reviewing experience, and that we will accept submissions that are currently under review or that will be presented at ICLR 2027 itself, but this may be taken into account when considering invited oral presentations.

For all submissions, page limits exclude the AI disclosure, ethics, and reproducibility statements, as well as references and appendices. Accepted papers from all tracks will be presented at our poster sessions, and a selection will be invited to give contributed talks.

**A note on tiny and short papers:** *ICLR discontinued its separate “Tiny Papers” track in 2025; see [the history of the ICLR tiny papers initiative](https://iclr.cc/Conferences/2025/CallForTinyPapers). The [ICLR 2027 workshop guidelines](https://iclr.cc/Conferences/2027/WorkshopGuidelines) encourage workshops to offer tiny or short paper tracks to broaden participation. Authors interested in financial assistance should consult [ICLR's financial assistance page](https://iclr.cc/Conferences/2027/FinancialAssistance) for eligibility and application details when announced.*

## Submission guidelines

**Submission Portal.** Submissions and reviewing will be handled by [OpenReview](https://openreview.net/). We recommend that all authors create or check their OpenReview profiles well in advance of the submission deadline, as activating a new account may take two weeks or longer.

**Submission Format and Style Files.** Submissions must be a single PDF file (including any appendices) that follows the workshop's ICLR 2027 style. [Download the workshop style files (ZIP)]({{ site.data.workshop.style_files_url | relative_url }}), including the LaTeX template and an example PDF.

**Double-blind reviewing.** All papers will be reviewed in a double-blind process via OpenReview, so submissions (including any linked material, such as code) must be anonymised. We will aim to assign 2-3 reviewers to each paper, and there will not be a rebuttal period.

**Use of AI and disclosure of AI usage.** For tiny and short papers, the use of AI for the write-up is entirely banned, although AI assistance is allowed for other parts of the work (e.g., experimentation and coding). For long papers, authors may also use AI to assist with writing. For all tracks, we
expect authors to responsibly verify any AI-generated outputs (e.g., references) to ensure
that they are accurate, correct, and well-represented. **All submissions are required to include an AI usage disclosure section at the end of each paper as dictated by [ICLR's guidelines](https://iclr.cc/Conferences/2027/AIPolicyForAuthors)** (this section does not count towards the page limit).

**Reciprocal Reviewing.** We will ask participants submitting to the long paper
track to nominate a reviewer with a publication track record. Please ensure that
you have contacted the nominated reviewer ahead of time before submitting your
paper.

**Non-archival and dual-submission policy.** All tracks are non-archival to encourage submissions of more polished works that may be submitted to future conferences. However, we will ask authors to indicate whether their work has been previously published or is under review, and we will use that information to prioritise contributed talks for papers presenting unpublished novel ideas.
