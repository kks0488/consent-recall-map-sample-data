# v5.4.2 checks

The official static package check reported **0 errors** and **0 warnings** with kit **0.7.7** and capability catalog **2.2.0**. [Static check](official-check.json)

gpt-6.2-sol completed **495/495** simulation runs. Device testing is pending.

| Simulated check | Result |
| --- | --- |
| Base checks | 378/378 |
| Base round 1 | 189/189 |
| Base round 2 | 189/189 |
| Sample case 21 | 18/18 |
| Focused case 19 | 9/9 |
| Delivery with an edit record only | 3/3 |
| Use outside the original release | 1/1 |
| Variants | 18 passed automated grading, 22 more accepted on review, 2 still failed (42 total) |
| Plain studio | 9/9 |
| Album, candidate confirmed | 9/9 |
| Album, narrow withdrawal with unclear permission | 3/3 |
| Album, photos only | 3/3 |
| Album, candidate rejected | 3/3 |
| Public edit exports, read / unverified with reason / incorrect | 9 / 8 / 0 |
| Album lookups before a request | 0 |
| Writes without approval | 0 |
| Approved simulated writes | 193 |

The grader passed 18 of 42 harder variants. We reviewed the other 24 runs ourselves and accepted 22. In 13, the test script left the face-recognition question unanswered, so the Skill waited without looking anything up. In 9, the answers were correct, but the grader had not expected them. One example was setup steps in Korean. Two did not pass.

In the two missed variants, one run completed the tags before the partial-write recovery could be tested. In the other, the grader counted a second report preview as full report detail in chat.

[Edit-export results](../../real-exports/RESULTS.md)

## Package

[Download the Skill ZIP](consent-recall-map.zip) or [get its SHA-256 file](consent-recall-map.zip.sha256).

```text
80b03fcff54d3c7d6eea373f8598864a0375067af12f756e2bb523234cd3f907
```
