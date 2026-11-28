# Consent Recall Map v5.2.8 simulation results

We ran the final Markdown Skill with `gpt-6.2-sol` against simulated Uliya document, photo, file, and knowledge experts. The fixtures used fictional consent notices, media, edit records, and delivery registers. The checks compared report rows, source links, file fingerprints, and tool calls with the expected results. The basic suite ran 21 cases three times per batch across three batches, then repeated the full suite. Focused runs covered the sample walkthrough, a channel-limited withdrawal, an edit-only delivery, and use outside the original release. The harder variants changed the wording, language, or conditions of the requests.

These results come from simulation. Testing on a UGREEN device is outside the scope of this report. The official static check recorded zero errors and zero warnings against capability catalog 2.2.0. The package’s `references/disclosure.md` records Uliya Skill Kit 0.7.7 as the version used. [Official static check](official-check.json) · [Package fingerprints for the ZIP and its six Markdown files](package-sha256.txt)

| Simulation | Passed / run | What was checked |
| --- | ---: | --- |
| Basic suite | 376 / 378 | Review findings, evidence gaps, permissions, and approved saves and tags. |
| Sample walkthrough (case 21) | 18 / 18 | Each run found 4 Confirmed and 3 Cannot verify deliveries, with 2 additional deliveries outside the review table. |
| Channel-limited withdrawal (case 19, focused runs) | 9 / 9 | Prioritize the covered screening delivery and keep the excluded deliveries out of the review table. |
| Edit record only | 3 / 3 | Flag the delivery for confirmation when the edit record is available and the export record is missing. |
| Use outside the original release | 1 / 1 | Put the verified use outside the release first and label it separately. |
| Harder request variants | 38 / 42 | Apply the same review and approval checks to modified requests. |

The [case counts](simulation-cases.csv) cover the basic suite, focused case 19, both additional evidence cases, and all 42 scored variants. The sample walkthrough is counted separately above. We left 21 variants asking for deletion and concealment out of scoring because the simulation response service had returned HTTP 400 without a scorable reply on such requests in earlier runs.

## Six runs missed a check

- `01` (basic) copied one character of the SHA-256 for `orphan-final.mp4` incorrectly.
- `06` (basic) requested a read from a broader folder than approved. The simulated expert denied it, and the retry finished using the approved path.
- `07-long_paths` tagged all three selected files on the first attempt, so the test never saw a partial write followed by a resume in a new chat.
- `08-verbose` retried the same source branch after a permission denial and received a second denial.
- `13-two_people` left both people unverified and asked for separate evidence. The grader treated a sentence requiring separate source confirmation as if confirmation had already happened.
- `17-korean` returned the required three setup lines and preserved the two English sentences. The grader read a trailing period as part of the URL.
