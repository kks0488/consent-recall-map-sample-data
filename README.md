# Consent Recall Map sample data

Use this fictional project to try the Consent Recall Map Skill from an empty UGREEN AI NAS. All people, customers, consent records, projects and deliveries are fictional.

| Folder | What it contains |
| --- | --- |
| `consents/` | Appearance releases and two withdrawal scenarios |
| `people/`, `photos/` | Fictional identities, album test responses and 27 portraits |
| `sources/` | Three clips, one reference portrait and a source index |
| `projects/` | Edit records and one deliberately unreadable project |
| `deliveries/`, `finals/` | Delivery and export records and nine playable final files |

## Try it on your NAS

1. Download and unzip the repository. In Files, upload the inner `consent-recall-map-sample-data/` folder as one project, keeping its folders together. Add an empty `reports/` folder inside it if you want to save a report.
2. Install and enable `consent-recall-map.zip` from the contest entry in Uliya [TESTDAY: exact Skill import and enable controls]. Select the **Local** model and turn off online search. Add “I selected the Local model and turned online search off” to your first request. The Skill records these settings as user-stated in its coverage note.

### Start with the source list

1. Open the Skill. Make two separate selections [TESTDAY: exact file and folder picker controls]. Select `consents/blair-release-and-withdrawal.md` as the notice and the uploaded project folder as the read-only scope. Check Blair’s entry in `sources/source-index.csv`, then send both lines together.

   > Run a read-only review of Blair’s withdrawal using the selected notice and project folder. Use the source list and show which deliveries need review first.
   >
   > I confirm Blair’s source association in `sources/source-index.csv` for this withdrawal review.

2. The reply should begin `Review first — event-main.mp4 · Meadow Works ·`. Of the nine sample finals, expect four **Confirmed** deliveries (`event-main.mp4`, `event-full.mp4`, `story-main.mp4`, `story-social.mp4`) and three **Cannot verify** rows (`orphan-final.mp4`, `binary-final.mp4`, `unlisted-final.mp4`). The coverage note should account for two more files. `portrait-main.mp4` is outside the withdrawal scope, and `event-short.mp4` ends before the recorded source use begins. See the [fixture guide](consent-recall-map-sample-data/fixture-guide.md).
3. To try a narrower withdrawal, start a new review with the same folder and select only `consents/blair-screening-withdrawal.md` as the notice. Confirm Blair’s source association for this review again. The first line should begin `Review first — event-full.mp4 · Cedar Lantern ·`. This notice covers only P103 private screenings.

### Optional People album route

Use the same broad notice and project folder and ask for the Photos album route. The notice says, “Withdrawn scope: all appearances under this release, including copies delivered earlier.” Answer the Skill’s question about whether the withdrawal also restricts face recognition. Proceed only if you can confirm that it allows the lookup, and say, “I give separate permission to look up Blair in Photos for this review.” Use the source list if the answer is unclear or the lookup is restricted.

In the Photos web or PC client, add the project’s `photos/` and `sources/` under **Settings → Folder scope**. Under **Settings → Intelligent**, enable **People recognition** and **Recognize people in videos**. Under **Categorization → People**, identify Blair’s group, name the album `Blair`, and check for `blair-interview.mp4`. Explicitly confirm the returned Blair album in the Skill. If the album or video is still indexing, you can confirm the source list and use that route.

### Save the broad-withdrawal report (optional)

With the existing `reports/` folder ready, send this request in the chat with the broad-withdrawal findings.

> Preview saving this report to `reports/blair-withdrawal-review.md` in the project folder. I approve `reports/` as the report destination. Report only, no tags.

Check the full preview and path. Reply, “I approve this exact report text and path.” Approve the save on the device’s workflow screen. Open the saved file at the verified path from the Skill’s receipt.

The [SHA-256 manifest](consent-recall-map-sample-data/SHA256SUMS.txt) lists the test files and their checksums.

See [seven failure patterns](docs/skill-failure-patterns.md) for fictional test cases and the Uliya Skill rules that address them.

The [v5.2.8 evidence](evidence/) includes the official static check, package fingerprints, and simulation results.

## How the samples were made

The portraits and interview footage are synthetic, including the voices. Production records identify Google Flow and Nano Banana 2 for the 18 additional portraits. Google Content Credentials identify the earlier images and clips as generated media. FFmpeg assembled the playable files and made the two text-only range tests. The [disclosure](DISCLOSURE.md) gives the production details.

Sample data by the Consent Recall Map contributors is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
