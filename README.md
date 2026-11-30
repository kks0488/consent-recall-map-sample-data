# Consent Recall Map sample data

What you'll see with ordinary records: an edit file and a delivery sheet give the recipient, an edit range to check and **Needs confirmation — edit record only**, with the delivered position **Unknown**. Try this with `plain-studio/` or [your own project](docs/run-on-your-own-project.md). The full sample also keeps export records, so it shows more: **Review first** names `event-main.mp4` for Meadow Works, with four **Confirmed** deliveries, three **Cannot verify** rows and three more files explained in coverage. When the notice permits face recognition, the first reply also offers to compare the album you name with the paperwork. In the simulation, that added `teaser-main.mp4` for Juniper Post, a delivery the paperwork missed.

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

2. Import and enable the [v5.4.6 Skill ZIP](evidence/v5.4.6/consent-recall-map.zip) in Uliya. Select Local and turn off online search.

   Use this ZIP and check that the `consent-recall-map.zip` attached to the Devpost entry has the same SHA-256.

   `e48bc1b187e28950fc6a6955938b31010f2b5fb2118391052fbf43335cc2c0dc`

   The value is also in the [checksum file](evidence/v5.4.6/consent-recall-map.zip.sha256).

   You should see: Consent Recall Map available in Uliya.

### Prepare Photos for the album comparison (optional)

If you skip it, answer No to the album question and still get the full source-list result.

To prepare the album, in Photos on web or PC open **Settings → Folder scope → +** and add `photos/` and `sources/`. In **Settings → Intelligent**, enable **People recognition** and **Recognize people in videos**. In **Categorization → People**, name the album `Blair` when it appears. Skip this section if Photos is still indexing.

Photos does the people recognition on these clips, before and outside the Skill. The broad sample notice includes a permission for this lookup. That sentence is part of the fictional sample.

### Start with the source list

1. Attach `consents/blair-release-and-withdrawal.md` as a file and the uploaded project as a folder. Open `sources/source-index.csv` and check Blair’s row.

   You should see: Blair Rowan (`person-002`) listed with `sources/blair-interview.mp4`.

   Paste this message into the Skill chat.

   > Run a read-only review of Blair’s withdrawal using the selected notice and project folder. Use the source list and show which deliveries need review first.
   >
   > I confirm Blair’s source association in `sources/source-index.csv` for this withdrawal review.
   >
   > I selected the Local model and turned online search off.

2. Check the reply after "This step is review only."

   You should see: The reply quotes the notice's permission and asks:

   > The notice permits this: "Locating my footage: for this withdrawal review only, the studio may consult the People album it already keeps for me." (/review/consents/blair-release-and-withdrawal.md). Shall I compare the People album you name with the paperwork? Reply Yes with the album name, or No.

   Below that, without waiting for your answer, **Review first** names `event-main.mp4` for Meadow Works.

   Pass = Meadow Works first, four **Confirmed** and three **Cannot verify**.

   **Confirmed**: `event-main.mp4`, `event-full.mp4`, `story-main.mp4`, `story-social.mp4`.

   **Cannot verify**: `orphan-final.mp4`, `binary-final.mp4`, `unlisted-final.mp4`.

   The coverage section lists three more files: `portrait-main.mp4` uses Avery's portrait. `event-short.mp4` ends where Blair's recorded source use begins. `teaser-main.mp4` uses a clip outside Blair's confirmed source list. See the [fixture guide](consent-recall-map-sample-data/fixture-guide.md).

   Under the table:

   > `Play [10,15) s (00:00:10–00:00:15)` means start at second 10 and stop before second 15, and Cannot verify means evidence is missing or unclear.

3. Answer the album question. Reply `No` if you skipped Photos. Otherwise paste this.

   > Yes, compare my Blair album.

   You should see: Photos returned one candidate, **Blair**. It asks: "Reply **Confirm Blair** to search that album within `/review/photos` and `/review/sources`, or **Neither** to keep the source-list review only."

4. Reply `Confirm Blair` if it's the album you named. Otherwise, reply `Neither`.

   You should see: **In both**: `blair-interview.mp4`. **In the confirmed album, not on the source list**: `cam-b-0412.mp4`, marked **Needs confirmation**. Then: "**Does `cam-b-0412.mp4` show Blair Rowan?** Reply **Yes** or **No**."

   If Photos returns no video paths, including when it returns only photos, is still indexing, or gives an error, coverage shows "Album comparison incomplete" and the source-list findings stand.

5. Open `sources/cam-b-0412.mp4` in Files and watch it. We cut this second-camera clip from the same synthetic interview. Reply `Yes` only if it shows Blair.

   You should see: "Your confirmation that `/review/sources/cam-b-0412.mp4` shows Blair added **one confirmed delivery: `teaser-main.mp4` to Juniper Post**." The final table has five **Confirmed** rows, with Meadow Works still first. The `teaser-main.mp4` row says to play `[0,6) s` and check D009, "found through the album comparison". Steps 2 to 5 show simulation replies. Device results can differ.

6. Leave Photos as you found it. The Skill did not change your Photos settings, but the preparation for this section did. In **Settings → Intelligent**, set **People recognition** and **Recognize people in videos** back to how they were before. In **Settings → Folder scope**, take out `photos/` and `sources/` if you added them only for this test. In **Categorization → People**, undo the `Blair` name if you gave it only for this test.

   You should see: The folder scope and recognition settings you had before you started.

   If the notice does not clearly address face recognition, the review continues with the source list. To add the album comparison, name the album and the record that permits it. Coverage then lists your words as `User-stated basis — not verified by the Skill`. If Photos returns a candidate, the Skill asks you to confirm it. If you are not sure the person agreed to this lookup, stay with the source list.

   If the notice restricts face recognition, the Skill quotes that sentence, uses the source list only and never offers the album comparison.

7. Start a new review with the same project folder and only `consents/blair-screening-withdrawal.md` as the notice. Resend the review request and source confirmation from step 1.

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

### Save the broad-withdrawal report (optional)

Create an empty `reports/` folder inside the project. Paste this request in the chat with the broad-withdrawal findings.

> Preview saving this report to `reports/blair-withdrawal-review.md` in the project folder. I approve `reports/` as the report destination. Report only, no tags.

You should see: The preview shows the report text and destination.

Check the text and path. Reply “I approve this exact report text and path.” Approve the save when the device prompts you.

You should see: The verified path to the saved report. Open the file there.

The [SHA-256 manifest](consent-recall-map-sample-data/SHA256SUMS.txt) lists the test files and their checksums.

## Run it on your own project

The Skill reviews one project folder at a time. [What to prepare, which edit formats it reads, the message to paste and the labels to expect](docs/run-on-your-own-project.md).

## Test evidence

In the v5.4.6 simulation, all 324 original-input basic checks passed, and 26 of 27 new basic checks passed. All 18 sample runs passed. The grader passed 27 of 42 harder variants. We reviewed the other 15 runs and accepted 12. Three fell short.

The edit-export simulation read 9 of 17 public samples, gave reasons for leaving 8 unverified and had 0 results marked incorrect.

Device results will be added after our device day.

- [v5.4.6 static check, simulation results and ZIP checksum](evidence/v5.4.6/simulation-summary.md)
- [Public edit exports and licenses](real-exports/README.md)

## How the samples were made

The fictional portraits, interviews and voices are synthetic. The [disclosure](DISCLOSURE.md) lists the tools and how each sample was made.

The fictional sample data is licensed under [CC BY 4.0](LICENSE). The public edit exports retain their [upstream licenses](real-exports/NOTICE.md).
