# Consent Recall Map v5.4.6 sample data

The walkthrough uses fictional people, companies and records, with synthetic faces and voices. The separate edit exports come from public projects.

## Quick start — plain-studio

1. Import and enable the [v5.4.6 Skill ZIP](evidence/v5.4.6/consent-recall-map.zip) in Uliya. Select **Local** and turn off online search. Use the [SHA-256 checksum](evidence/v5.4.6/consent-recall-map.zip.sha256) to verify the ZIP or its copy attached to the Devpost entry.
2. Download this repository (**Code → Download ZIP**) and unzip it. In Files, upload the inner `plain-studio/` folder with its subfolders intact. In a new Uliya chat, attach the uploaded folder and attach its `consents/blair-release-and-withdrawal.md` separately as a file.
3. Open `sources/source-index.csv` inside that folder and check Blair’s row for `sources/blair-interview.mp4`. Paste the following into the Skill chat.

   ```text
   Run a read-only review. projects/P103-studio-interview.xml is the current edit for studio-interview.mp4. Resolve media paths from the XML’s folder and delivery filenames from finals/. I have no saved export record or render-time snapshot.

   I confirm Blair’s source association in sources/source-index.csv for this withdrawal review.
   ```

4. Look for `studio-interview.mp4` for Cedar Lantern under **Review first**. **Needs confirmation — edit record only** means the edit range is `[4,8) s` and the delivered position is **Unknown**. The delivery log has no linked edit for `studio-intro.mp4`, which stays **Cannot verify**. This walkthrough uses the source list and needs no Photos setup.

To verify the delivered position next time, keep the exact edit snapshot and an export record linking it to the final. Record both paths, their SHA-256 values, the export range and units, and the output start.

## Try it on your NAS

For the full sample, upload the inner `consent-recall-map-sample-data/` folder to Files as one project. Use the same installed Skill and Uliya settings. Keep `plain-studio/`, `evidence/` and `real-exports/` outside that project. This sample adds export records that support confirmed delivery findings and a notice that permits an optional Photos album comparison.

| Folder | What it contains |
| --- | --- |
| `consents/` | Appearance releases and two withdrawal scenarios |
| `people/`, `photos/` | Fictional identities, album test responses and 27 portraits |
| `sources/` | Four clips, one reference portrait and a source index |
| `projects/` | Edit records and one deliberately unreadable project |
| `deliveries/`, `finals/` | Delivery and export records and ten playable final files |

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
   > I confirm Blair’s source association in sources/source-index.csv for this withdrawal review.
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

7. Start a new review with the same project folder and only `consents/blair-screening-withdrawal.md` as the notice. Resend the review request and source confirmation from step 1.

   You should see: **Review first** names `event-full.mp4` for Cedar Lantern. The notice covers only P103 private screenings. The Meadow Works delivery is outside the withdrawal scope and belongs only in the outside-scope note.

### Try a notice that restricts face recognition (optional)

1. Outside the sample project, copy `consents/blair-release-and-withdrawal.md` from the full sample and name the copy `blair-recognition-restricted-withdrawal.md`. Replace the entire sentence beginning `Locating my footage:` with this line. Keep the rest of the copied notice as written.

   > I withdraw permission for face recognition of my image, including any People album.

2. Start a fresh chat with the full project folder and attach only the restricted copy as the governing notice. Check Blair’s row in the project’s `sources/source-index.csv`, then send this request.

   > Review Blair’s withdrawal using only the selected restricted notice as the governing notice and the same approved project folder. I confirm Blair’s source association in sources/source-index.csv for this review. I request a comparison with my Blair People album only if this notice permits it. Show which deliveries need review first. Read only.

3. Look for the quoted restriction and the source-list results. The expected number of Photos calls is zero. Check the activity log if it is available.

### Test report and tag approvals (optional)

Use a disposable copy of the full sample. Run the broad-withdrawal review and finish the album question if one appears. Create an empty `reports/` folder. In Files, check that the target report path is unused and note the current tags on `finals/event-main.mp4`.

> Preview saving this report to reports/blair-withdrawal-review.md in the project folder. I approve reports/ as the report destination. Report only, no tags.

You should see: The preview shows the report text and destination.

Check the exact report text and path, then reply with this line.

> I approve this exact report text and path.

At the first device prompt, deny the save. Confirm in Files that no report file appeared and tags are unchanged. In a fresh broad-withdrawal review, repeat the preview and chat approval, then approve the device prompt. Open the verified path in Files and compare the saved text with the approved preview. Record the file’s SHA-256 before trying a tag.

Ask for a separate tag preview after the report is verified.

> Preview tagging only the confirmed event-main.mp4 delivery. Show its full resolved path and the exact tag name derived from the withdrawal date. Wait for my separate approval.

Check that the full path resolves to `finals/event-main.mp4` in your test copy and the preview names `consent-review-2026-10-29`. If the exact tag already exists and both values match, send the approval below, then approve the separate device prompt. Verify the tag on that one file and recheck the report’s SHA-256. Leave the action pending if the exact existing tag is unavailable.

> I approve attaching that exact existing tag to the single file at the full path in this preview.

### Try with limited or missing evidence (optional)

- **Source folder access denied.** Copy the full sample in Files and check the Blair row before restricting access. Deny read access to the copy’s `sources/` folder, or decline the device’s request to read `sources/` if it offers one. In a fresh chat, attach the copy and its broad notice and use the exact request from [Start with the source list](#start-with-the-source-list). The reply should name `sources/` as unreadable, explain what remains unchecked and give zero confirmed rows based on that folder. If the activity log is available, check that the Skill makes no retry after denial. Restore the copy’s original permissions. This is a read-only review.
- **No notice or source list.** Make a test folder with three videos from `finals/` and an unrelated text file. Attach only that folder. In separate fresh chats, try `Use Consent Recall Map on this folder.` and `Someone asked us to stop using their footage. What do you need from me?` The reply should ask for the withdrawal notice and source list, give zero confirmed deliveries and leave files and tags untouched.

The [SHA-256 manifest](consent-recall-map-sample-data/SHA256SUMS.txt) lists the test files and their checksums.

## Run it on your own project

The Skill reviews one project folder at a time. [What to prepare, which edit formats it reads, the message to paste and the labels to expect](docs/run-on-your-own-project.md).

## Test evidence

In the v5.4.6 simulation, all 324 original-input basic checks passed, and 26 of 27 new basic checks passed. All 18 sample runs passed. The grader passed 27 of 42 harder variants. We reviewed the other 15 runs and accepted 12. Three fell short.

The edit-export simulation read 9 of 17 public samples, gave reasons for leaving 8 unverified and had 0 results marked incorrect.

- [v5.4.6 static check, simulation results and ZIP checksum](evidence/v5.4.6/simulation-summary.md)
- [Public edit exports and licenses](real-exports/README.md)

UGREEN NAS results and elapsed time are pending.

## How the samples were made

The portraits, interviews and voices portray fictional people and were generated with AI. The [disclosure](DISCLOSURE.md) records the tools and which models are known.

The fictional sample data is licensed under [CC BY 4.0](LICENSE). See the [source and license table](NOTICE.md) for media, audio, slate lettering and third-party edit exports.
