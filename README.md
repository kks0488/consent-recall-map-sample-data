# Consent Recall Map sample data

What you'll see with ordinary records: an edit file and a delivery sheet give the recipient, an edit range to check and **Needs confirmation — edit record only**, with the delivered position **Unknown**. Try this with `plain-studio/` or [your own project](docs/run-on-your-own-project.md). The full sample also keeps export records, so it shows more: **Review first** names `event-main.mp4` for Meadow Works, with four **Confirmed** deliveries, three **Cannot verify** rows and three more files explained in coverage.

The walkthrough uses fictional people, companies and records. The separate edit exports come from public projects.

| Folder | What it contains |
| --- | --- |
| `consents/` | Appearance releases and two withdrawal scenarios |
| `people/`, `photos/` | Fictional identities, album test responses and 27 portraits |
| `sources/` | Four clips, one reference portrait and a source index |
| `projects/` | Edit records and one deliberately unreadable project |
| `deliveries/`, `finals/` | Delivery and export records and ten playable final files |

## Try it on your NAS

1. Download this repository as a ZIP (Code → Download ZIP) and unzip it. GitHub's ZIP unpacks to an outer folder. The real project folder, `consent-recall-map-sample-data/`, is inside that outer folder, and `plain-studio/` sits next to it at the same level. In Files, upload `consent-recall-map-sample-data/` itself, not the outer folder. The outer folder also holds `evidence/` and `real-exports/`, which do not belong in the review.

   You should see: One project folder with its subfolders intact.

2. Import and enable the [v5.4.2 Skill ZIP](evidence/v5.4.2/consent-recall-map.zip) in Uliya. Select Local and turn off online search.

   This ZIP and the `consent-recall-map.zip` attached to the Devpost entry are the same file. Both have this SHA-256:

   `80b03fcff54d3c7d6eea373f8598864a0375067af12f756e2bb523234cd3f907`

   The value is also in the [checksum file](evidence/v5.4.2/consent-recall-map.zip.sha256).

   You should see: Consent Recall Map available in Uliya.

### Start with the source list

1. Attach `consents/blair-release-and-withdrawal.md` as a file and the uploaded project as a folder. Open `sources/source-index.csv` and check Blair’s row.

   You should see: Blair Rowan (`person-002`) listed with `sources/blair-interview.mp4`.

   Paste this message into the Skill chat.

   > Run a read-only review of Blair’s withdrawal using the selected notice and project folder. Use the source list and show which deliveries need review first.
   >
   > I confirm Blair’s source association in `sources/source-index.csv` for this withdrawal review.
   >
   > I selected the Local model and turned online search off.

2. Check the reply after “This step is review only.”

   You should see: **Review first** names `event-main.mp4` for Meadow Works.

   In the reply, `Play [10,15) s` means start at second 10 and stop before second 15, and **Cannot verify** means a record the Skill needs is missing or unclear, not that the file is clear.

   Pass = Meadow Works first, four **Confirmed** and three **Cannot verify**.

   **Confirmed**: `event-main.mp4`, `event-full.mp4`, `story-main.mp4`, `story-social.mp4`.

   **Cannot verify**: `orphan-final.mp4`, `binary-final.mp4`, `unlisted-final.mp4`.

   The coverage section lists three more files: `portrait-main.mp4` uses Avery’s portrait. `event-short.mp4` ends where Blair’s recorded source use begins. `teaser-main.mp4` uses a clip outside Blair’s confirmed source list. See the [fixture guide](consent-recall-map-sample-data/fixture-guide.md).

3. Start a new review with the same project folder and only `consents/blair-screening-withdrawal.md` as the notice. Resend the review request and source confirmation from step 1.

   You should see: **Review first** names `event-full.mp4` for Cedar Lantern. The notice covers only P103 private screenings. The Meadow Works delivery is outside the withdrawal scope and belongs only in the outside-scope note.

### Try the plain-studio delivery log

Upload `plain-studio/` as a separate project. Attach its `consents/blair-release-and-withdrawal.md` file and folder. Check Blair’s source in its `sources/source-index.csv` and paste this message.

> Run a read-only review. `projects/P103-studio-interview.xml` is the current edit for `studio-interview.mp4`. Resolve media paths from the XML’s folder and delivery filenames from `finals/`. I have no saved export record or render-time snapshot.
>
> I confirm Blair’s source association in `sources/source-index.csv` for this withdrawal review.

You should see: **Review first** names `studio-interview.mp4` for Cedar Lantern.

| What you have | What the review can show |
| --- | --- |
| Delivery log and the linked XML edit | `studio-interview.mp4` for Cedar Lantern shows **Needs confirmation** from the edit record. The edit range is `[4,8) s`. The delivered position is **Unknown**. |
| Delivery log with no linked edit | `studio-intro.mp4` for Harbor Paper stays **Cannot verify**. |

Next time, save the exact edit snapshot and an export record linking it to the final. Record both paths, SHA-256 values, export range, units and output start.

### Optional album comparison

Compare a People album you named with the paperwork. To prepare the album, in Photos on web or PC open **Settings → Folder scope → +** and add `photos/` and `sources/`. In **Settings → Intelligent**, enable **People recognition** and **Recognize people in videos**. In **Categorization → People**, name the album `Blair` when it appears. Skip this section if Photos is still indexing.

Photos does the people recognition on these clips, before and outside the Skill. The broad sample notice includes a permission for this lookup. That sentence is part of the fictional sample.

1. In the broad-withdrawal chat, ask the Skill to compare the `Blair` album with the source list.

   You should see: The Skill quotes the notice’s permission and asks you to approve the lookup.

   If the notice is silent, the Skill asks whether the withdrawal restricts face recognition. If you are not sure what the person agreed to, say so and stay with the source list. The Skill then stops the comparison and keeps the source-list findings. Continue only if the notice or another record shows the person agreed to this lookup.

2. Paste this to approve the lookup.

   > I approve looking up my existing Blair People album in Photos for this withdrawal review.

   You should see: If Photos returns an album, the Skill asks you to confirm it.

3. Confirm `Blair` if it’s the album you named. Otherwise, reply `Neither`.

   You should see: The Skill checks photos and videos in the approved folders for that album. Your Photos settings stay the same.

4. Check coverage if the album or its videos don’t come back.

   You should see: The Skill records what failed or wasn’t available and closes with the source-list findings.

5. Compare the two result groups.

   You should see: In the simulation, `blair-interview.mp4` appeared under **In both the album and the confirmed source list**. `cam-b-0412.mp4` appeared under **In the confirmed album, not on the source list**. Device results can differ.

6. If Photos returns `cam-b-0412.mp4`, watch it before confirming it shows Blair.

   You should see: In the simulation, confirming the clip added `teaser-main.mp4` for Juniper Post through P105 and delivery `D009`. The reply showed five **Confirmed** deliveries, with Meadow Works still first.

7. Leave Photos as you found it. The Skill did not change your Photos settings, but the preparation for this section did. In **Settings → Intelligent**, set **People recognition** and **Recognize people in videos** back to how they were before. In **Settings → Folder scope**, take out `photos/` and `sources/` if you added them only for this test. In **Categorization → People**, undo the `Blair` name if you gave it only for this test.

   You should see: The folder scope and recognition settings you had before you started.

### Save the broad-withdrawal report (optional)

Create an empty `reports/` folder inside the project. Paste this request in the chat with the broad-withdrawal findings.

> Preview saving this report to `reports/blair-withdrawal-review.md` in the project folder. I approve `reports/` as the report destination. Report only, no tags.

You should see: The preview shows the report text and destination. It lists checksum matches, full checksums for confirmed finals, and paths and reasons for unresolved and coverage-only files.

Check the text and path. Reply “I approve this exact report text and path.” Approve the save when the device prompts you.

You should see: The verified path to the saved report. Open the file there.

If you request tags, review and separately approve the exact targets and proposed `consent-review-YYYY-MM-DD` tag.

The [SHA-256 manifest](consent-recall-map-sample-data/SHA256SUMS.txt) lists the test files and their checksums.

See [seven failure patterns](docs/skill-failure-patterns.md) for fictional test cases and the Uliya Skill rules that address them.

## Run it on your own project

The Skill reviews one project folder at a time. Most studios will see **Needs confirmation — edit record only** first: the recipient and an edit range to check, with the position in the delivered file **Unknown**. [What to prepare, which edit formats it reads, the message to paste and the labels to expect](docs/run-on-your-own-project.md).

## Test evidence

The v5.4.2 simulation passed 378/378 base checks and 18/18 sample checks. The grader passed 18 of 42 harder variants. We reviewed the other 24 runs ourselves and accepted 22. In 13, the test script left the face-recognition question unanswered, so the Skill waited without looking anything up. In 9, the answers were correct, but the grader had not expected them. One example was setup steps in Korean. Two did not pass.

The edit-export simulation read 9 of 17 public samples, gave reasons for leaving 8 unverified and had 0 results marked incorrect.

Device results will be added after our device day.

- [v5.4.2 static check, simulation results and ZIP checksum](evidence/v5.4.2/simulation-summary.md)
- [Public edit exports, licenses and results](real-exports/README.md)
- [v5.2.8 simulation evidence](evidence/simulation-summary.md)

## How the samples were made

The fictional portraits, interviews and voices are AI-generated. The [disclosure](DISCLOSURE.md) lists the tools and how each sample was made.

The fictional sample data is licensed under [CC BY 4.0](LICENSE). The public edit exports retain their [upstream licenses](real-exports/NOTICE.md).
