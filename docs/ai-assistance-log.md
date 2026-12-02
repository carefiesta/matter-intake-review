# AI assistance log

Written December 1, 2026. This is my record of how an AI coding assistant helped with this project, what I kept, and how it was checked. I am a student, and I will correct anything here that does not match what I remember.

## How I used it

- I used an AI coding assistant as a helper. It gave me first drafts of the report wording, the prototype code, the tests, and the repository docs (README, CONTRIBUTING, and the notes in `docs`). I treated each draft as a draft, not as finished work.
- The shape of the prototype comes from my own Assignment 1 and Assignment 2 work: the problem, the requirements, and the Document Intelligence design with a separate quality gate.
- The test counts, quotes, and screenshots in my report come from running the program. They are not generated text.
- The assistant also ran the checks below for me when I asked. I have the saved output. When I record my demo video I will go through the steps myself.

## What I kept, and what I did not change

| Item | Decision | Why |
| --- | --- | --- |
| Injury Law Office problem | Kept | It is the course scenario and my Assignment 1 baseline. |
| Document Intelligence with a separate quality gate | Kept | I wanted "Ready" to be its own check, not a side effect of writing the report. |
| Simple line rules to find facts, no key needed | Kept | The project runs on any computer. The outside-model option stays off. |
| Conflicts block Ready, missing items do not | Kept | This is the careful rule from Assignment 2 while questions Q1 and Q9 are still open. |
| Proof of demand | Not claimed | I did not interview an office, so I did not write that I did. |
| Local only, no deployment | Kept | The project is a bounded course prototype. |
| Code after my December 1 checks | Not changed | I wrote the three problems I found as known limits instead. |

## How I checked it

| Check | What I saw | Date |
| --- | --- | --- |
| `pytest` from the repository folder | `30 passed, 1 warning in 2.64s` (about 4:39 PM ET) | December 1, 2026 |
| `pytest` again in a new environment, following the README | `30 passed, 1 warning in 3.01s` (about 5:09 PM ET) | December 1, 2026 |
| Nguyen conflict blocks Ready | Blocked with "Open conflict on incident_date has no disposition and no winning value". After "Escalated to attorney" and two accepted facts, Ready worked. The attorney report showed only those facts and kept both dates. Adding the later insurer note sent it back to Returned for revision. | December 1, 2026 |
| Hale path | The two date formats were treated as duplicates. Ready worked after ten accepted facts. The attorney report hid the SSN and account number. | December 1, 2026 |
| Ortiz problem files | The unreadable file, the other-case file, and the PDF gave no facts. Ready stayed blocked until the unreadable file was dealt with. | December 1, 2026 |
| Signed out, and `sam.patel` | Signed out was sent to the sign-in page. `sam.patel` got "Matter not found" or "No access to this matter" and no sample data. | December 1, 2026 |
| Reading every module line by line | Not done. I checked behavior, not every line of code. | |

## Still unfinished

- The gate lets a case be marked ready with no accepted facts.
- A Deferred unreadable file stops showing as an open question.
- The command-line `show` view prints the sample SSN and account number unmasked.
- Questions Q1, Q3, Q5, Q9, Q10, and Q11 are still unanswered by an office. I did not interview anyone.
- It has only been run on three made-up cases. There is no real office data and no hosted version.
- I still need to record the demo video.
