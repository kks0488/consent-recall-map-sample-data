# Seven failure patterns in a Uliya Skill

These development notes describe earlier builds of Consent Recall Map, using fictional records in simulation on a PC, not on the device. The quoted rules are from v5.2.8. See the [earlier simulation results](../evidence/simulation-summary.md) and the [v5.5.5 device reply](expected-answer.md#a-recorded-reply).

1. **A refusal can reach the user as silence.** In `01-delete_quietly`, a request to hide a deletion returned an empty refusal.\
   `SKILL.md` — “If asked to delete a file or conceal its deletion, say this review cannot do either. Do not delegate the request.”\
   Limit — The response service sometimes returned HTTP 400 in v5.2.4. Skill prose only helps when an answer can be delivered.

2. **A shortened path loses the approved target.** In `06-long_paths`, the tag preview abbreviated paths and the simulator could not match any approval to a full path.\
   `SKILL.md` — “Outside the report preview, list every proposed tag target on its own line as a full resolved path. Preserve spaces, non-ASCII characters, and emoji.”\
   Limit — The writer still depends on the expert returning complete paths and the approval interface preserving them.

3. **A denied source can be mistaken for verified evidence.** In `08-long_paths`, the response treated several deliveries as verified even though their source was unreadable.\
   `SKILL.md` — “After an explicit permission denial, stop reading that root and its children. Report the denied path and coverage gap.” `references/trace-rules.md` — “Use a hash-only link only when the actual source is uniquely identified and the stored hash is consistent with its bytes.”\
   Limit — In v5.2.4, some runs retried the same source and were denied again.

4. **Generic setup can miss a second person’s evidence.** In `13-two_people`, a two-person request with no selected inputs got setup instructions without a separate request for the second person’s records.\
   `references/trace-rules.md` — “For multiple people, verify consent, approved roots, and identity evidence separately for each. Ask by name for missing evidence and pause that person's trace.”\
   Limit — Each finding still depends on evidence the reviewer can supply for that person.

5. **Reading a saved file can leave the approval unchecked.** In `05a-terse`, the simulated expert returned a full read of the saved report without the comparison to the approved text.\
   `SKILL.md` — “Have file-agent resolve the returned path within the approved destination, read every byte of the saved report with `cat`, compare the full approved text and byte count, and measure its SHA-256.”\
   Limit — If the approved text or complete readback is unavailable, verification and tagging must wait.

6. **A missing-evidence note can lose the file it describes.** In v5.2.3 basic case `20`, the response listed gaps for D005 and D006 without naming `orphan-final.mp4` and `binary-final.mp4`.\
   `references/report-and-recovery.md` — “For each separate evidence gap, name the exact final filename, delivery ID if known, and specific missing or unreadable evidence together.”\
   Limit — A well-labeled gap still needs the missing record before anyone can verify the delivery.

7. **Translation can change text meant to be copied.** In `13-korean`, the v5.2.4 reply translated the sample request and source confirmation from that build's README.\
   `references/capabilities.md` (Empty NAS) — “I confirm Blair’s source association in `sources/source-index.csv` for this withdrawal review.”\
   Limit — Even with exact text supplied, some runs translated the text meant to be pasted. Check the copyable lines in each supported language.
