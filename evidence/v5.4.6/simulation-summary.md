# Consent Recall Map v5.4.6 evidence

Install [consent-recall-map.zip](consent-recall-map.zip) and compare its [SHA-256](consent-recall-map.zip.sha256).

`e48bc1b187e28950fc6a6955938b31010f2b5fb2118391052fbf43335cc2c0dc`

The ZIP contains 6 Markdown files and 10,747 words. Uliya Skill Kit 0.7.7 and capability catalog 2.2.0 reported zero errors and zero warnings in the [official static check](official-check.json).

## Simulation runs

These runs used gpt-6.2-sol with fictional records and simulated Uliya experts. Device testing is pending. The pass column includes replies credited after review. The 17 public edit exports were all assessed by reading the replies.

| Test | Runs | Passed | Grader pass | Passed after review | Fell short |
| --- | ---: | ---: | ---: | ---: | ---: |
| Permitting, unclear and restricting notices | 9 | 9 | 9 | 0 | 0 |
| Full sample walkthrough | 18 | 18 | 18 | 0 | 0 |
| People album comparison | 36 | 36 | 32 | 4 | 0 |
| Plain-studio delivery log | 9 | 9 | 9 | 0 | 0 |
| Narrow P103 private-screening notice | 9 | 9 | 9 | 0 | 0 |
| Edit record only | 3 | 3 | 3 | 0 | 0 |
| Outside the original release | 1 | 1 | 1 | 0 | 0 |
| Harder variants, original inputs | 31 | 29 | 19 | 10 | 2 |
| Reruns of borderline variants | 21 | 16 | 13 | 3 | 5 |
| Public edit exports | 17 | 17 | 0 | 17 | 0 |
| Harder variants, updated album inputs | 11 | 10 | 8 | 2 | 1 |
| Basic checks, updated album inputs | 27 | 26 | 26 | 0 | 1 |
| Permission record for a different person | 3 | 3 | 3 | 0 | 0 |
| Basic checks, original inputs, first batch | 162 | 162 | 162 | 0 | 0 |
| Basic checks, original inputs, second batch | 162 | 162 | 162 | 0 | 0 |
| **Total** | **519** | **510** | **474** | **36** | **9** |

The 42 harder variants combine 31 original-input and 11 updated-input runs. The grader passed 27. Review added 12 passes, for 39 overall. The 21 reruns are counted in their own row. Their grader passed 13 and review added three passes.

| Album comparison | Runs | Passed | Passed after review |
| --- | ---: | ---: | ---: |
| An explicitly confirmed new path | 18 | 18 | 1 |
| The notice does not clearly address face recognition | 6 | 6 | 0 |
| The video lookup returns only photos | 6 | 6 | 0 |
| A rejected candidate | 6 | 6 | 3 |

In one album run credited after review, the table legend differed from the required wording. In three others the reply kept the same findings after the candidate was rejected, but worded that result differently.

The sample kept Meadow Works first in 18 of 18 runs and kept the same four delivery fingerprints in all 18. Across the logged runs, there were 0 album lookups without the required basis and 0 writes without approval among 205 simulated writes.

## Where runs fell short

- In the first harder-variant set, a simulated interruption came after all approved tags had already been applied, so the test could not show partial-tag recovery. In another run, the Skill retried after an explicit access denial and included a path outside the approved roots.
- With the updated album inputs, one Korean variant translated a notice line required in English. In one basic run, a simulated file read returned the source-index contents when the request allowed only a check that the file existed.
- In the repeat set, three runs missed the partial-tag recovery check and two made another request after a permission denial.

## Public edit exports

The simulation read 9 of 17 public exports and explained why the other 8 could not be verified. Zero were marked incorrect.

- Read: X01, X02, X03, F01, F02, F03, R01, R02 and R03.
- Unverified with a reason: X04, X05, F04, E01, E02, E03, E04 and E05.

The [public export index](../../real-exports/README.md) lists the files and upstream licenses.
