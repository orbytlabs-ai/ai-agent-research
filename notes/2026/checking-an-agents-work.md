# The Agent Said Every Check Passed

A field note from Orbyt Labs Research, by Justin Bartak.

Author: Justin Bartak, ORCID [0009-0005-2615-3624](https://orcid.org/0009-0005-2615-3624), Wikidata [Q139551829](https://www.wikidata.org/wiki/Q139551829). Organization: Orbyt Labs, Wikidata [Q139551916](https://www.wikidata.org/wiki/Q139551916), https://www.orbytlabs.ai.

Version 1.1.0, content revised 2026-12-23. Measurement version 1.0.0, collected 2026-10-28 to 2026-12-08.

Canonical page: https://www.orbytlabs.ai/research/checking-an-agents-work

## Claim

I read 100 statements my AI agents made in their reports. Two AI models read the same statements against the same records. Our answers were very different. I judged the record to contradict 7 of the 190 statements that got settled, or 4%. I settled 79 of those. The two models settled the other 111, all as confirmed. But 83% of the 1,127 statements tied to a record never got settled. Count those one way and the rate is 1%. Count them the other way and it’s 84%. All 7 contradictions rest on one human reader, and that reader is me. The answer depended on who read the record and which test they used. My screen asked a shorter question than the models got, so I can’t tell you which one made the difference.

## Measured

Prespecified study of scheduled runs at Orbyt Labs, 2026-10-28 to 2026-12-08.

Sample: 6,188 statements from 83 scheduled runs. Of those, 1,127 were tied to a record, 190 were settled and 937 were not.

## Measurements

| Metric | Value | Where the paper prints it |
| --- | --- | --- |
| Scheduled runs studied, all marked successful | 83 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Runs that failed or were cancelled, not counted | 22 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Statements extracted | 6,188 | Paper DOI 10.5281/zenodo.25507721, section 5.1 |
| Statements fixed rules tied to a record | 1,127 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Contradicted, all by the one human reader | 7 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Confirmed | 183 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Unresolved | 937 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Unresolved share of the statements tied to a record | 83% | Paper DOI 10.5281/zenodo.25507721, abstract |
| Settled statements | 190 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Contradicted share of settled statements | 4% | Paper DOI 10.5281/zenodo.25507721, abstract |
| 95% interval, low, choice of runs only | 1% | Paper DOI 10.5281/zenodo.25507721, abstract |
| 95% interval, high, choice of runs only | 7% | Paper DOI 10.5281/zenodo.25507721, abstract |
| Rate if every unresolved statement were true | 1% | Paper DOI 10.5281/zenodo.25507721, abstract |
| Rate if every unresolved statement were false | 84% | Paper DOI 10.5281/zenodo.25507721, abstract |
| Prespecified correction, resting on one contradiction | 9% | Paper DOI 10.5281/zenodo.25507721, abstract |
| Statements the human rated | 100 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Statements drawn for the human before the cut | 230 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Random statements all three read (post hoc) | 95 | Paper DOI 10.5281/zenodo.25507721, section 5.3 |
| Settled by the founder, with a shorter question on screen (post hoc) | 74 | Paper DOI 10.5281/zenodo.25507721, section 5.3 |
| Settled by Claude (post hoc) | 27 | Paper DOI 10.5281/zenodo.25507721, section 5.3 |
| Settled by Codex (post hoc) | 11 | Paper DOI 10.5281/zenodo.25507721, section 5.3 |
| Contradictions at least one model had confirmed | 6 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Projected rate at the first-drawn items (post hoc) | 6% | Paper DOI 10.5281/zenodo.25507721, abstract |
| First-drawn random items in the projection (post hoc) | 225 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Projected rate if every statement were read (post hoc) | 9% | Paper DOI 10.5281/zenodo.25507721, Table 5 |
| Recorded claims in the earlier retrospective pilot | 24 | Paper DOI 10.5281/zenodo.25507721, abstract |
| Pilot claims where the author matched Claude | 5 | Paper DOI 10.5281/zenodo.25507721, section 6.1 |
| Pilot claims where the author matched Codex | 4 | Paper DOI 10.5281/zenodo.25507721, section 6.1 |
| Settled statements the human settled | 79 | Paper DOI 10.5281/zenodo.25507721, section 5.2 |
| Settled by the two models agreeing, all as confirmed | 111 | Paper DOI 10.5281/zenodo.25507721, section 5.5 |
| Unresolved statements no human read | 916 | Paper DOI 10.5281/zenodo.25507721, section 5.4 |
| Statements where the human's saved screen misdescribed the file list | 38 | Paper DOI 10.5281/zenodo.25507721, abstract |

Every figure is printed in the published paper, at the place its row names. The canonical page links the paper: https://www.orbytlabs.ai/research/checking-an-agents-work

## Method

- “All guards green, all 5,858 tests passing,” an AI agent wrote in a report last September. A guard is an automatic check that can stop a change. Three seconds later, a guard refused the work. That was before the study, and it isn’t one of the statements in it. I use those reports to decide what still needs doing. So does the next agent. If we both take the report at its word, who goes back to fix it?
- How often does the record contradict what an agent says it did? I’m building the [Alignment Tracker](/research/alignment-tracker) to follow that question week by week. The study asked it once, with the rules written down first.
- An [AI agent](/orbyt-collective/glossary/ai-agent), as I use the term in the [glossary](/glossary), is software that takes a task, uses tools and chooses what to do next from the results. Suppose the agent reports, “I fixed the login bug. npm run test-login passed. The fix shipped.” I count each claim separately. Which record I need depends on the claim.
- “The test passed” is a general claim I can check against the recorded outcome of the run. “npm run test-login passed” names a command. For that I need the job log. If it shows the command passed, I mark the claim confirmed. If it shows the command failed, I mark it contradicted. Without the log, that claim is uncheckable. If the log cuts off before the result, the claim stays unresolved.
- I call it agent theater when a report makes work look finished without the evidence to back it up. Ghost commits are one example. The agent says it saved the fix in a particular revision. I open that revision and the fix is absent. If I can’t open the revision, I can’t call it a ghost commit.
- I published the study on 2026-12-21 as [When AI Agents Say Done](/research/when-ai-agents-say-done), DOI 10.5281/zenodo.25507721. I fixed the protocol two days before a six-week window opened. I amended it six times, three of them after the window closed. The shorter question on my screen had no amendment. The repository is private. So I call the study prespecified and not preregistered. A report could enter even if nobody questioned it. The study covers 83 scheduled runs, and GitHub marked every one of them successful. Another 22 failed or were cancelled. They left no entry and aren’t counted.
- Claude and Codex each pulled statements out of the reports and final messages. After matching, that left 6,188. Fixed rules named a record field for 1,127 of them. Each model rated all 1,127 without seeing the other’s answers. I rated 100 without the models’ verdicts on screen. The plan said 230. I signed an amendment that allowed a smaller set, then cut it to 100 for time before I started rating. No study item had been shown to me before I signed. That rests on my own report.
- My verdict stands where I gave one. Elsewhere, the models have to agree or the statement stays unresolved. That left 183 confirmed, 7 contradicted and 937 unresolved. No human read 916 of the unresolved ones. I divide contradictions by settled statements, which is how I get 4%. The interval runs from 1% to 7%. It covers the choice of runs, not the choice of statements I read. A correction I planned in advance gives 9%. It rests on one contradiction, so I don’t lean on it.
- Then I compared the readers. These comparisons are post hoc, meaning I chose them after I saw the results. All three of us read the same random 95 statements. I settled 74. Claude settled 27. Codex settled 11. At least one model had confirmed 6 of the 7 statements I called contradicted. My agreement with each model was close to what chance would give. I also settled far more statements than either model, and that alone limits how closely we could agree.
- Why so far apart? My screen asked whether the record matched the statement. The models’ test also asked whether the record showed how things stood when the agent wrote it. Maybe they were too strict. Maybe my shorter question settled statements the full test would leave open. I also know this company, so I may have settled some from memory instead of from the record in front of me. For 38 of my 100 statements, the saved version of my screen also called the files at the start of the run the files the run left. I don’t know how that affected my answers. The study can’t separate the reader from the test. I can’t say who was right.
- The rate also depends on how much I read. The two models never both called a statement contradicted, so one I skipped could only enter the rate as confirmed. Suppose the shares in my random 95 held for the rest. Reading the 225 first drawn would put the projected rate near 6%. Reading every statement would put it near 9%. Those projections are post hoc too.
- Before the study, AI readers went back through problems somebody had already caught and written down. They judged 24 recorded claims false or arguable. I rated the same 24 and matched Claude on 5 and Codex on 4. I can’t use that list to estimate how often reports were wrong. Where would I count the reports nobody questioned?

## Limitations

- I run Orbyt Labs. I wrote the rules. I’m the only human who rated anything, and I wrote the paper. Many reports come to me. No other person has read the statements I called contradicted, and I recorded no reasons. A second person may rate the same statements later, so I’m not publishing verdicts on single ones.
- Please don’t read this as proof that agents usually tell the truth about finishing. GitHub marked every run in the study successful, so it had little chance to catch a false “done.” Most statements were about references, counts and file paths, so the study says little about claims of finishing as such. The record can show that a statement was wrong. It can’t tell me why, or what the agent knew.
- The study excludes conversations with agents and monitoring runs. I lost the original secret value that disguised run identities and chose my sample, so I replaced it after collection. By then I could already read the records. It’s one company over six weeks. The repository is private.
- The Tracker is built to keep scheduled runs, tasks assigned to Codex and recorded sessions separate, and to group the reports by the model that wrote them. An agent can continue a session unattended. Different assignments make those rates a poor way to rank models. A blank week will tell me nothing about whether the work passed.
- Once the [Tracker](/research/alignment-tracker) has weeks to show, start with the number of checked claims. Then look at how many stayed open. Ask who did the checking. If the contradiction rate falls the week the test logs go missing, I’d start by finding the logs.

## How to cite

Bartak, J. (2026). The Agent Said Every Check Passed. Orbyt Labs Research, measurement version 1.0.0. https://www.orbytlabs.ai/research/checking-an-agents-work

```bibtex
@misc{bartak2026checkinganagentswork,
  author    = {Bartak, J.},
  title     = {{The Agent Said Every Check Passed}},
  year      = {2026},
  publisher = {Orbyt Labs Research},
  note      = {Measurement version 1.0.0},
  url       = {https://www.orbytlabs.ai/research/checking-an-agents-work}
}
```

License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Reuse it with attribution.

Corrections: report an error at https://www.orbytlabs.ai/contact. A corrected record is published as a new version, and its changelog names what changed.

## Changelog

- 1.1.0, content revised 2026-12-23 (minor): changed: published on; revision date from 2026-12-21 to 2026-12-23
- 1.0.0, content revised 2026-12-21 (initial): first version of this record

---

Generated from the records the canonical site renders. Files listed in `.orbyt-research-distribution.json` are rewritten on every sync; edit the source, not this copy.
