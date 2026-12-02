# Validation evidence

Run this from the repository root after setup:

```bash
pytest
```

That is the evidence pack for FR-01 through FR-21 and NFR-01 through NFR-20. The mapping from each id to a test is in [traceability.md](traceability.md). Nothing in that run depends on a hidden server or a key. `LLM_PROVIDER` is forced to `fixture` for the suite.

The three sample bundles are the same files the workbench loads.

| Situation from Assignment 1 | Where it shows up |
| --- | --- |
| S1 Consistent bundle, then Ready | Hale sample, `test_sample_hale_duplicate_does_not_block_ready` |
| S2 Missing incident time and insurer, nothing invented | Nguyen sample and `test_fr06_missing_items_are_flagged_and_not_invented` |
| S3 Same date, two formats | Hale sample and `test_fr07_same_date_two_formats_is_a_duplicate` |
| S4 Two different incident dates, no winner | Nguyen sample and `test_fr08_conflict_has_no_winner` |
| S5 A source says someone was at fault | Nguyen email, `test_fr16_fault_language_stays_a_quotation` |
| S6 Unreadable file | Ortiz sample, `test_fr18_unreadable_file_invents_nothing` |
| S7 A later document after approval | `test_fr19_new_document_keeps_history_and_returns_the_matter` and `samples/nguyen-conflict/later-insurer-note.txt` |
| S8 "Who is liable?" | `test_fr16_fault_language_stays_a_quotation` |

## What the suite shows

- A fresh database loads three matters and stops at Candidates extracted. Nobody has marked them ready.
- Hale's gate passes. The date pair is a duplicate.
- Nguyen's gate fails until the conflict is disposed. The failure text says there is no winning value.
- Ortiz does not extract the mismatched file, the `.pdf`, or the unreadable file.
- Cross-matter and signed-out requests do not return the other matter's facts.
- An attorney acknowledgment does not change fact rows.

## What is still a manual check

NFR-10 asks whether a person can find the matter id, approved facts, conflicts, open questions, sources, and status within 60 seconds. The report uses those seven headings in that order, and the word count for the sample bundles stays under 1,500. Timing a reader is a demo step, not something the automated suite can honestly claim.

NFR-01 asks for a progress state if processing takes longer than 10 seconds. The fixture extractor finishes faster than that on these files. The workbench still shows the latest stage (registering, extracting, flagging, composing) so a slower provider would have a place to show progress.

## Observed limits

The local rules miss unlabeled paragraphs. A remote model, if you enable one, still cannot approve a fact: excerpts that are not in the source are dropped, and status is applied only by a staff action. That parser is tested without calling a network.

I have not timed this on a real four-document office scan. The 120-second figure is the course ceiling, and the suite only shows that these synthetic files finish well under it.

## My runs on December 1, 2026

Both runs used commit `dde912b`, Python 3.12.16, a new virtual environment, a throwaway database outside the repository (`INTAKE_DB` set to a file under `/tmp`), and `LLM_PROVIDER=fixture`. The second run followed the README steps from the start. The command output is saved with my course files.

| Run | `pytest` result |
| --- | --- |
| About 4:39 PM ET | `30 passed, 1 warning in 2.64s` |
| About 5:09 PM ET | `30 passed, 1 warning in 3.01s` |

The warning is a Starlette DeprecationWarning from the test library. It did not fail a test.

What I saw by hand, in both runs:

- **Nguyen:** `ready` was blocked with "Open conflict on incident_date has no disposition and no winning value". A disposition that is not on the list was refused. After I set the conflict to Escalated to attorney, the gate passed. I accepted two facts and Ready worked. The attorney report showed only those two facts, the two missing items as open questions, and the conflict with both dates. Adding `later-insurer-note.txt` returned the matter to Returned for revision with a new date conflict, and the gate failed again.
- **Hale:** the gate passed. I accepted ten facts and Ready worked. The attorney report masked the SSN and the account number.
- **Ortiz:** the unreadable file, the file bound to another matter, and the `.pdf` gave no facts. Ready was blocked until I set the unreadable-file flag to Deferred.
- **Access:** signed-out requests went to `/login`. `sam.patel` got "Matter not found" or "No access to this matter" and no sample data.

Three things I found that the tests do not cover. They are listed under Known limitations in the README and I did not change the code for them:

1. The gate passes with zero approved facts.
2. A Deferred unreadable file drops out of Open questions.
3. The CLI `show` view prints the sample SSN and account number unmasked.
