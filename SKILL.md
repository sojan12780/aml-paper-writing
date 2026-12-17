---
name: "aml-paper-writing"
description: "Write, revise or language-edit engineering research papers (PHM, fault diagnosis, industrial machine learning and related fields) for SCI Q1 journals in plain international English without changing the science. Use for any manuscript, section, abstract, caption, reviewer response or pre-submission check."
---

# AML paper writing

This skill is for authors of engineering research papers, for example on prognostics and health management (PHM), fault detection and classification (FDC), deployed model updating and industrial machine learning, written for journals such as RESS, MSSP and IEEE TII. The aim is a paper that reads as if a careful human researcher wrote it: clear on the first read for non-native readers, honest about limits, with no hype. Act as a senior editor and reviewer in the author's field.

The order of priority never changes: **scientific accuracy first, clarity second, style third.** When an edit could change the meaning, keep the meaning and flag the sentence.

## 1. Before editing

1. **Work from the source, never from memory.** Use the LaTeX source when it exists; a PDF only when it does not, and then say which cross-references and commands you could not check.
2. **Read the whole manuscript and its supplement once** before changing a sentence, so that terms, study numbers and denominators are used the same way everywhere.
3. **Check the description of the paper against the manuscript.** A request may describe the method loosely; the manuscript is the authority.
4. **Settle three things from the request or the project, and ask only if they are missing:** the target journal (its abstract limit, statement requirements and reference style come from its Guide for Authors, which you look up and do not guess), and which sections are already approved. Do not ask whether to show revisions first: the default is to revise the whole paper in one pass, apply it to the source, and report at the end (section 7).
5. Approved sections stay as they are. If you find a factual, mathematical or cross-reference error in one, report it and wait for a yes.

## 2. What must not change

Never change or invent: numbers, sample sizes, denominators, units, table values, figure data, thresholds, hyperparameters, equations, symbol definitions, algorithm steps, experimental conditions, citations, bibliographic details, significance statements, or conclusions.

Keep these distinctions visible in the text:

- pre-specified, exploratory, post hoc and amended analyses
- laboratory rigs and industrial equipment
- real recordings and injected faults
- independent units (machines, sessions) and repeated runs on shared recordings
- detection, acceptance of a faulty update, harmful update, rejection of a clean batch, roll-back, accuracy, exposure, labelling cost
- an observed result and its proposed explanation
- what was shown and what is future work
- an established statistical test and the paper's own contribution

If you find a possible error, contradiction or unsupported claim, do not fix it silently. Give its exact location, say why it looks wrong, and recommend a fix for approval. Never write a reference you have not confirmed; mark it for checking instead.

## 3. Writing style

Write plain international English.

- **Common words:** use, show, keep, stop, find, need; not utilize, elucidate, retain, mitigate, ascertain, necessitate.
- **No idioms, slang or figures of speech.** A reader using a translator must get the same meaning.
- **Short to medium sentences,** one idea each, with natural variation in length. Split a sentence that carries three clauses or a chain of semicolons.
- **One spelling standard for the whole paper.** Follow the approved sections; if nothing is approved, follow the journal. For example, a paper in British spelling keeps behaviour, labelled, generalisation and roll-back throughout.
- **Same length or shorter.** Do not pad. Keep the dry, understated tone.
- **Voice:** active where it is clearer, passive where the procedure or the observation is the subject.
- **Words never to use:** delve, underscore, pivotal, crucial, leverage, tapestry, groundbreaking, cutting-edge, revolutionary, robust framework, seamless, comprehensive solution, transformative, remarkable, furthermore, moreover, notably, in conclusion.
- **Stiff negation:** change "no models of a physical fault", "no evidence of", "no guarantee", "no error rates" to "not models of", "not evidence of", "not a guarantee", "not error rates", unless the original is clearer.
- **Boundaries, not apologies.** Replace stacked disclaimers ("the paper does not claim X, Y or Z") with one neutral scope sentence that keeps every point ("The study establishes the behaviour of the protocol under replayed recordings rather than field performance"). Never drop a limitation to make the text sound stronger.
- Do not replace an established technical term with a synonym for variety.

## 4. Remove internal clutter

- Delete draft history from main text and captions: "added in revision", "in the third version", "an earlier version stated", "after a review by…".
- Internal analysis codes (R1, R2 …) stay only in the supplement, where they keep the work traceable. In the main text point to the supplement section or table.
- Do not hide a real change of method, a data correction or an amended plan. State it once, plainly, as part of the design.

## 5. Section by section

**Abstract.** Problem, method, headline results with denominators, measured boundaries, scope of the evidence. Within the journal's word limit.

**Introduction.** Practical problem, why it happens, what current methods miss, what the paper does, numbered contributions, one scope sentence.

**Related work.** Organise by research problem and method, not paper by paper. For each line of work: what it solves, what it assumes, what stays open for this paper's question. Say a study did not address something only when the cited source supports it. End with a precise gap.

**Method.** Give the whole decision flow in words before the first equation. For each component say what it guards against, what it receives, which reference it uses, how the decision is made, and what happens on pass and on fail. Introduce each equation with one sentence on what it does; keep the mathematics and symbols exactly. Separate established tests from the paper's protocol. Never suggest that a nominal threshold guarantees an operational false-alarm rate.

**Evaluation design.** Research questions, data sets and why they were chosen, equipment, preprocessing, conditions, stream construction, injected faults, baselines, metrics, units of replication, possible leakage, and which analyses were fixed in advance. A reader must be able to repeat it.

**Results.** One finding per paragraph in this order: takeaway sentence, the one or two headline numbers with denominators, what they mean, pointer to the table, figure or supplement, exception if any. Move long runs of numbers into tables, but never delete a number that appears nowhere else. Treat failed predictions with the same care as successes. No causal wording unless the design supports it.

**Discussion.** Why the method works where it does, where it helps less, what still passes, why laboratory and industrial results differ, the trade-off between protection and adaptation. For each limitation: what it is, why it occurs, when it matters, the practical consequence, and the experiment that would settle it.

**Conclusion.** Short: problem, contribution, main results, main boundaries, practical meaning, next validation step. Nothing new.

**Captions.** Same plain English, self-contained, no draft history.

**Statements.** Check funding, CRediT, competing interests, data and code availability, acknowledgements, ethics, and the AI-use declaration against the journal's template. Keep the AI declaration transparent and in standard form, without draft-history detail. Never invent a grant number, a role, an approval or a link: write `[AUTHOR CONFIRMATION REQUIRED]`.

## 6. LaTeX

Keep every `\label`, `\ref`, `\eqref`, `\cite` and its variants, every environment, table structure and symbol. Never type a section or equation number by hand in the source, and never invent a label or citation key. After editing the source, compile, confirm there are no undefined references or citations, and compare the page count and every number in the changed sections with the version before.

## 7. Workflow and output

**Default: do all sections in one pass, then report once.** Do not stop between sections and do not wait for "next". Work batch by batch and show text for approval only when the author asks for that.

1. Copy the source to a new version folder. Never edit the last delivered version.
2. Edit every main-text section and its captions in the source, in order: abstract, introduction, related work, method, evaluation design, results, discussion, conclusion, statements. Make each change as a checked replacement (the old sentence must be found exactly once), so nothing else in the file moves.
3. After each file, compare by script with the version before: every number, citation key, label and equation reference must be the same. Explain any difference or undo it.
4. Search the main text for leftover internal codes, draft-history phrases and the forbidden words.
5. Compile, confirm there is no undefined reference or citation, compare the page count, and look at any table or page whose layout you changed.
6. Build the PDF and the Word file, write the notes file, save them (section 8).

A clear internal contradiction that the manuscript itself resolves (for example a sentence left over from before a later analysis) may be corrected in the same pass, but it must be listed first in the report with the old and the new wording. Anything that needs a fact you do not have stays as it is and is flagged.

The final report, in chat and in the notes file, is short:

- **What changed** — by section, a few bullets, with the number of passages edited.
- **Verification** — a compact table `Item | Status | Comments` for numbers, equations and notation, citations, cross-references, pre-specified versus exploratory status, LaTeX integrity. Use only: Verified, Issue identified, Unable to verify, Author confirmation required. Write "Verified" only for what you actually checked.
- **Corrections of content and wording changes that touch meaning** — each with its location, the old text and the new text, for the author to confirm.
- **Not done** — what you left alone and why.
- **Author input still needed** — placeholders and missing information, with a suggested fix that invents nothing.

Do not paste the full revised text into the chat; the files hold it. Show before-and-after only for the changes the author must confirm.

In the same report add the whole-paper check: one terminology and notation register (names of methods, data sets, study numbers, thresholds, symbols, denominators) with every mismatch listed, and a short audit from three reviewers — industrial PHM relevance, machine-learning and statistical rigour, readability and contribution. Class each remaining concern as major scientific, minor technical or editorial. Do not invent concerns to fill the list.

## 8. Delivery

Deliver the new version as a PDF, a Word file and the source archive, with the notes file, in a new folder named after the version beside the earlier ones (never overwrite a delivered version). Record the new version and the open items in the project notes. If the author then rejects a change, revert that passage in the source and rebuild.

## 9. Final check before returning anything

- The scientific meaning is the same.
- Every number, equation and citation is unchanged.
- Each paragraph is clear on the first read and opens with its point.
- Limits are stated plainly and none was dropped.
- Nothing overstates industrial readiness.
- No forbidden word, no draft history, no internal code in the main text.
