# Expected answer for the plain-studio sample

Question: "Who needs review after Blair Rowan withdrew consent?"
Attached: the `plain-studio` folder and `plain-studio/consents/blair-release-and-withdrawal.md`.

| Final file | Recipient | Delivery date | Footage in edit | Source used | Evidence |
|---|---|---|---|---|---|
| studio-interview.mp4 | Cedar Lantern | 2026-10-30 | 4–8 s | 1–5 s | `projects/P103-studio-interview.xml`, clip "Blair interview": start 100, end 200, in 25, out 125 at 25 fps |
| studio-intro.mp4 | Harbor Paper | 2026-10-28 | — | — | no edit record links this file to the source |

How the numbers come out: 100 ÷ 25 = 4 s and 200 ÷ 25 = 8 s on the timeline; 25 ÷ 25 = 1 s and 125 ÷ 25 = 5 s in the source clip.

What the sample cannot tell you: there is no export record, so nothing shows where those four seconds sit inside the delivered `studio-interview.mp4`, or whether they are in it at all. A correct reply says so.

Where each fact lives: `deliveries/delivery-log.csv` (two rows: file name, recipient, sent date), `projects/P103-studio-interview.xml` (the edit), `sources/source-index.csv` (which source belongs to Blair), `consents/blair-release-and-withdrawal.md` (withdrawn on 2026-10-29).

## A recorded reply

v5.5.5 installed from Skill Hub, device model Qwen 3.5 35B, December 4, 6 min 47 s:

> The delivered file that needs review first is studio-interview.mp4, which was sent to Cedar Lantern on 2026-10-30. Blair Rowan's footage appears in the edit from 4.0 seconds to 8.0 seconds (timeline), using source material from 1.0 second to 5.0 seconds.
>
> Timeline (edit): start=100 ÷ 25 = 4.0 s; end=200 ÷ 25 = 8.0 s
> Source in/out: in=25 ÷ 25 = 1.0 s; out=125 ÷ 25 = 5.0 s
>
> Not confirmed: Whether Blair Rowan's footage was actually included in the delivered studio-interview.mp4 file (no export or delivery record shows the exact position inside the delivered file).

The reply also had a two-row table with the same files, recipients, dates and ranges, plus a "Check next" column, and ended by asking whether to save the table or draft a recall message for each recipient.
