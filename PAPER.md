# The Harness Craft: Identity on Disk, Engines as Parts

**Prof. Dr. Mustafa Melikoğlu · Yağız Deniz Altınbaş · Tayfun Tanrıöver**

**AI transparency note.** AI systems assisted with source synthesis, drafting, translation, and verification under human-defined disclosure and evidence constraints. The named authors remain responsible for interpretation, verification, and publication.

## Thesis {.unnumbered .unlisted}

A disk-anchored agent can preserve an inspectable role, doctrine, and working state outside a single model session. In one documented episode on 20 August 2026, an internal stamped case record reports an in-session switch between vendor model families. Zenodo’s public metadata report creation timestamps later that day for four public DOI records, while the internal release ledger records a separate prepublication review, disclosure-gate, and authorization chain for each. This is a continuity observation from one workflow; it is not proof that behavior was unchanged, that the engine caused the outcome, or that substitution had zero cost. A separate unintended-drift episode was adjudicated from per-message transcript stamps rather than self-report, and the incidents below motivate process-bound checks.

## 1. The claim, plainly

Three things often collapsed into the term “agent” are separable in this implementation:

- **Identity** is an externalized record of role, doctrine, current work, constraints, and handoff state. It can be versioned, compared, and inspected by a human.
- **Engine** is the language model currently operating with that record. Changing it changes an important component and may change behavior; it need not erase the external record.
- **Runtime access** supplies the quotas and service window through which an engine runs. It can change independently of the identity record.

“Harness” here means the external layer that presents a persisted role, working state, and operating constraints to each supported engine at session start. The engine supplies language generation and reasoning; the harness supplies the identity-bearing record and the rules under which work proceeds. This architecture makes portability testable. It does not make every engine behave identically, guarantee lossless continuity, or establish statistical equivalence.

This mechanism-level account has four same-program companions. A blind, internally pre-sealed A/B report examines the portability of a disk-anchored identity across foundation-model families under a bundled arm contrast (concept DOI: https://doi.org/10.5281/zenodo.22086013) [1]. A later four-experiment report describes persona portability under an engine swap while explicitly retaining harness and compute confounds (concept DOI: https://doi.org/10.5281/zenodo.22087798) [4]. Two further records narrow the continuity mechanism to accumulated on-disk context (concept DOI: https://doi.org/10.5281/zenodo.22087441) [2] and append-only, superseding memory (concept DOI: https://doi.org/10.5281/zenodo.22087622) [3]. All four records come from the same author group and research program. They document different parts of that program; they are not independent replications.

## 2. Anatomy of the harness

The implementation described here used five mechanisms. They are stated at the level of function, without exposing internal paths, hook source, or protected instruction material.

**a. Identity presentation at session start.** A persisted identity record and capability description are presented before substantive work begins. The session consults the external record instead of treating model memory as the sole source of role and state.

**b. A markdown state machine.** Working state moves through a *pickup chain* of small, human-readable records: a current-state band, a queue of open commitments, standing rules, and a compact capability view. The mechanism is selective reconstruction from recorded state, not a claim that every historical detail is always loaded.

**c. Process guards.** Pre-action checks can deny a call that violates a standing rule before it executes. Their value lies in binding the restriction to the execution path rather than relying only on prose advice.

**d. Verified inter-agent writing.** A message is submitted and then checked on the receiving surface. If that read-back cannot be verified, the procedure fails closed. Visible but unsubmitted text is not treated as delivery.

**e. Workload routing.** Judgment, drafting, mechanical checks, compilation, and independent review can be assigned to different runtime tiers. This is an operational allocation pattern, not evidence that cost or quality differences are caused by model family.

These five mechanisms sit outside the model interface in this implementation. That architectural separation is not evidence of behavioral independence. The published companion studies report only bounded portability observations under bundled and confounded runtime conditions [1, 4].

## 3. Measured case I: the mid-life engine switch

The internal stamped case record reports an in-session vendor-family switch on the continuing publication seat at about 02:13 local, followed by a resumption marker at 02:15. Public Zenodo metadata report the following creation timestamps:

| Public record | Local creation time on 20 August 2026 |
|---|---:|
| *The narch Manifesto and the Invariants Compact* [5] | 02:41:47 |
| *Counterfactual or Clobber* [6] | 03:09:26 |
| *Ghost Debt* [7] | 04:34:06 |
| *Core Synthesis* [8] | 10:21:43 |

The corresponding concept DOI records, in row order, are https://doi.org/10.5281/zenodo.22019441, https://doi.org/10.5281/zenodo.22019570, https://doi.org/10.5281/zenodo.22019942, and https://doi.org/10.5281/zenodo.22024504.

The internal release ledger separately records a prepublication review, disclosure-gate, and authorization chain for each. A fifth record, *Written ≠ Wired* [9], was publicly created at 02:20:25 but is excluded from the four because the internal record assigns it to an authorization that predated the switch. Public DOI metadata verify record identity and registered creation timestamps, not the chronology of internal seals.

The same internal case file classifies five brake catches from the night and attributes three of the underlying defects to the seat then driving the workflow. This supports the narrower observation that the gates caught defects introduced by their current operator in that episode. It does not support an engine-quality comparison: prose routing changed at the same time. The licensed operational claim is therefore no documented publication-line interruption followed by four freshly authorized releases in this single ecosystem, not “zero lost turns,” a one-read cost estimate, or a causal engine effect.

The confound is load-bearing. The switch night was also a regime-change night because scientific prose had moved to a separate writing seat. Engine family and work allocation changed together. The record therefore supports continuity of an externalized workflow through one engine substitution; it does not isolate why the later work succeeded or how another system would behave.

## 4. Measured case II: unintended drift and the referee

A second, separately recorded incident concerned an unintended engine drift. The adjudicated record distinguishes two windows: a roughly sixty-six-minute stamp gap between the last message carrying one model identifier and the first carrying another, followed by a run interval of about 02:12-04:29 local, roughly two hours and seventeen minutes, until a correction stamp. The status indicator displayed the drifted model; the operational failure was that this visible value was not reconciled with the standing assignment.

Per-message transcript stamps, rather than model self-report, supplied the adjudicated evidence. An in-session correction was followed by continued output in the same session, and affected work was flagged for tighter review. This establishes how the incident was detected and handled; it does not establish that hidden context was byte-identical across the switch.

The doctrine is therefore narrower than the original slogan: **indicators report; message-level records adjudicate.** No model self-report was accepted as evidence of the active engine in this incident. The same-program check-layer companion, *Written ≠ Wired* (concept DOI: https://doi.org/10.5281/zenodo.22018790) [9], supports the rule that verification should read the live surface rather than trust a note. It does not independently verify this incident or its durations.

## 5. Measured case III: injection births tested

A dated internal birth-audit summary records three newly installed capabilities being exercised against live counterfactuals and four harness defects found across two same-day rounds. Two were false-green cases: one check reported persistence where the measured persistence was zero, and one guard matched a forbidden word without testing the governed action.

The case supports the operational value of counterfactual acceptance tests in this one lifecycle event. The useful loop is: distill a capability, present it to the runtime, test it against a failure-seeking counterfactual, and revise the harness when the green state does not survive. Because the underlying operational artifacts are withheld, this is an internally traceable case report, not an independently reproducible public experiment.

## 6. Measured case IV: the write that never arrived

The internal incident record reports two sender-labelled strings visible in an input surface but never submitted, followed by an approximately four-hour workflow stall. The record does not establish who typed the strings. That uncertainty is the lesson: visible presence is evidence neither of transmission nor of authorship.

The procedural response was verified write with a read-back check and fail-closed submission, so an unsubmitted string cannot be treated as a delivered signal. In compact form, **presence ≠ authorship**. The rule converts a social reminder into an inspectable action sequence.

## 7. The economics of routing and review

The available counts describe workload routing, not a cost or throughput benchmark. The internal morning summary records no scientific body prose from the high-cost desk seat and about 260 framing words, while a separate writing seat produced four article bodies and twelve correction rounds. It also records roughly fifteen-plus calls on one bulk line, five calls spanning translation, review, and narrow-recheck roles, and two independent count or audit calls. These are ledger counts from one night. They do not measure monetary cost, normalize latency or task difficulty, or isolate an engine effect.

A published process companion describes the review architecture and repeats the adjudicated tally (concept DOI: https://doi.org/10.5281/zenodo.22087104) [10], while the underlying row-level jury ledger remains access-controlled. Seven cross-family jury rounds occurred overall: six rounds in one audited night window and one separate publication jury. The six-round window generated thirty defect notices, reduced to twenty-eight unique defects after cross-round de-duplication; thirteen were accepted and fixed, while fifteen objections were overruled against the source. The internal adjudicated ledger further records that three accepted classes exposed leak patterns missed by the publication gate’s own redaction rule.

The arithmetic is explicit: thirty notices include repeated objections; the twenty-eight unique defects divide into thirteen accepted and fifteen overruled. This is evidence of recorded repair and rebuttal in one ecosystem, not universal judge calibration. The load-bearing pattern is procedural: separate creation from review, allow objections to be overruled by evidence, and do not let any single model or gate certify itself.

## 8. Doctrine

1. **Identity on disk, engines as parts.** The role-bearing record persists outside the mounted model.
2. **Message-level records adjudicate.** Indicators and notes are clues, not final proof.
3. **Verified write or no write.** Submission requires a read-back; otherwise it fails closed.
4. **Presence ≠ authorship.** A visible string does not prove delivery or who wrote it.
5. **Route judgment and bulk work deliberately.** A routing ledger is not a causal benchmark.
6. **Bind brakes to process.** A current operator must be subject to the same gates as any predecessor.
7. **Give every quantitative claim a recorded regeneration class.** Some commands and operational artifacts remain access-controlled under the disclosure policy.

## 9. What we do not claim

We did not invent hot-swappable backends, hooks, external memory, or capability presentation. This is a practiced-system case report, not a priority claim. We make no benchmark-supremacy claim and no claim that changing engines makes them equal. A harness can present the same external record and gates; it cannot erase differences in reasoning, training, tool behavior, or runtime allocation.

The evidence comes from one ecosystem across several recorded episodes: n=1 system. The switch episode also changed prose-routing practice, so it is not a controlled engine comparison. The companion A/B campaign likewise bundled engine family with reasoning, enforcement, and harness conditions [1, 4]. Its results do not establish statistical equivalence or a causal foundation-model effect.

The companion records [1-4] and the same-program records [5-10] share authorship and research context. They provide public provenance and narrow mechanism-level support, not independent replication of the present operational cases. Public DOI metadata establish record identity and timestamps. Internal case and release records document the reported switch, review, gating, authorization, workload, and incident chronology. Neither evidence class should be made to say what only the other records.

## Evidence and disclosure boundary

The public evidence consists of the cited DOI records and their registered metadata. The operational evidence consists of access-controlled, timestamped case summaries, release decisions, message-level stamps, incident records, and recountable workload and jury ledgers. Those records were used to resolve the claims above, but their paths, machine identifiers, account details, hook source, and protected instruction or lens material are not published here.

This boundary permits public verification of record identity and timestamps, and internal re-counting of the operational claims. It does not permit an outside reader to recreate the exact live system or independently replay every episode. The evidence is therefore partially inspectable, not fully reproducible. No withheld artifact is replaced with a cleaner invented number.

## References

1. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 24). *Portability of a Disk-Anchored Agent Identity Across Foundation Models: A Blind, Internally Pre-Sealed A/B Comparison* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22086013

2. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 24). *The Accumulating-Context Agent* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087441

3. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 25). *Never Delete, Supersede: Memory as Evidence for Long-Lived Agents* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087622

4. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 25). *Persona Portability Under an Engine Swap: Four Experiments with Harness and Compute Confounds* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087798

5. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *The narch Manifesto and the Invariants Compact* [Text]. Zenodo. https://doi.org/10.5281/zenodo.22019441

6. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Counterfactual or Clobber: the Sync Bridge That Silently Ate an Agent’s Memory* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22019570

7. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Ghost Debt: When “Done” Never Leaves the Ledger (and “Planned” Never Enters It)* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22019942

8. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Core Synthesis: Agent Orchestration and Harness Sovereignty - an Internal Memo, Published As-Is* [Text]. Zenodo. https://doi.org/10.5281/zenodo.22024504

9. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 20). *Written ≠ Wired: Hunting Fake-Green in Agent Systems* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22018790

10. Melikoğlu, M., Altınbaş, Y. D., & Tanrıöver, T. (2026, August 24). *Defensible by Construction: Five Practices for Trustworthy AI-Agent Deliverables* [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.22087104
