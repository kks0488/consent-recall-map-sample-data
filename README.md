# Consent Recall Map sample data

Use this fictional project to try the Consent Recall Map Skill from an empty UGREEN AI NAS. The people, companies and records in the walkthrough are fictional. The separate edit-export samples come from public projects.

| Folder | What it contains |
| --- | --- |
| `consents/` | Appearance releases and two withdrawal scenarios |
| `people/`, `photos/` | Fictional identities, album test responses and 27 portraits |
| `sources/` | Four clips, one reference portrait and a source index |
| `projects/` | Edit records and one deliberately unreadable project |
| `deliveries/`, `finals/` | Delivery and export records and ten playable final files |

## Try it on your NAS

1. Download and unzip this branch from GitHub. In Files, upload the inner `consent-recall-map-sample-data/` folder as one project, keeping its folders together. Add an empty `reports/` folder inside it if you want to save a report.
2. Import and enable the [v5.4.2 Skill ZIP](evidence/v5.4.2/consent-recall-map.zip) in Uliya. Select **Local** and turn off online search. To record these settings in the coverage note, add “I selected the Local model and turned online search off” to your message. The note records what you tell the Skill.

### Start with the source list

1. Open the Skill. Use separate file and folder selections. Select `consents/blair-release-and-withdrawal.md` as the notice and the uploaded project folder as the read-only scope. Check Blair’s entry in `sources/source-index.csv`, then send both lines together.

   > Run a read-only review of Blair’s withdrawal using the selected notice and project folder. Use the source list and show which deliveries need review first.
   >
   > I confirm Blair’s source association in `sources/source-index.csv` for this withdrawal review.

2. After the review-only line, **Review first** should name `event-main.mp4` for Meadow Works. Of the ten sample finals, expect four **Confirmed** deliveries (`event-main.mp4`, `event-full.mp4`, `story-main.mp4`, `story-social.mp4`) and three **Cannot verify** rows (`orphan-final.mp4`, `binary-final.mp4`, `unlisted-final.mp4`). Account for three more files in coverage. `portrait-main.mp4` uses Avery’s source and has no recorded use of Blair’s source. `event-short.mp4` has no overlap between the export and the recorded source use. `teaser-main.mp4` has no recorded use of a Blair source from the confirmed source list. See the [fixture guide](consent-recall-map-sample-data/fixture-guide.md).
3. To try a narrower withdrawal, start a new review with the same folder and select only `consents/blair-screening-withdrawal.md` as the notice. Confirm Blair’s source association for this review again. After the review-only line, **Review first** should name `event-full.mp4` for Cedar Lantern. This notice covers only P103 private screenings.

### Try the plain-studio delivery log

The [studio folder](plain-studio/) has a delivery log with filename, recipient and sent date. From the repository root, run this once to prepare the studio media using FFmpeg with libx264.

```sh
mkdir -p plain-studio/finals
test -e plain-studio/sources/blair-interview.mp4 ||
  cp consent-recall-map-sample-data/sources/blair-interview.mp4 plain-studio/sources/
cd plain-studio
ffmpeg -nostdin -v error -n -f lavfi \
  -i 'color=c=0x192631:s=640x360:r=25:d=4' \
  -vf 'drawbox=x=64:y=154:w=512:h=52:color=0x477d83:t=fill,drawbox=x=64:y=222:w=160:h=4:color=0xcbdede:t=fill' \
  -an -c:v libx264 -threads 2 -movflags +faststart finals/studio-intro.mp4
ffmpeg -nostdin -v error -n -i finals/studio-intro.mp4 \
  -ss 1 -t 4 -i sources/blair-interview.mp4 \
  -filter_complex '[1:v]scale=640:360:force_original_aspect_ratio=decrease,pad=640:360:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=25[excerpt];[0:v][excerpt]concat=n=2:v=1:a=0[out]' \
  -map '[out]' -an -c:v libx264 -threads 2 -movflags +faststart finals/studio-interview.mp4
```

Run `shasum -a 256 -c SHA256SUMS` from `plain-studio/` to compare with the [reference checksums](plain-studio/SHA256SUMS). FFmpeg builds can encode the videos differently.

Upload `plain-studio/` as a separate project. Select its withdrawal notice and folder. Confirm Blair’s source association from `sources/source-index.csv` and send the following message.

> Run a read-only review. `projects/P103-studio-interview.xml` is the current edit for `studio-interview.mp4`. Resolve media paths from the XML’s folder and delivery filenames from `finals/`. I have no saved export record or render-time snapshot.

| What you have | What the review can show |
| --- | --- |
| Delivery log and the linked XML edit | `studio-interview.mp4` for Cedar Lantern **needs confirmation (edit record only)**. Play `[4,8) s` as an edit-based starting point. The position in the delivered file is **Unknown**. |
| Delivery log with no linked edit | `studio-intro.mp4` for Harbor Paper stays **Cannot verify**. |
| What to keep at the next export | Save the exact edit snapshot and an export record tying it to the final file. Record both paths and SHA-256 values, the exported range and units, and the output start. |

### Optional album comparison

In the chat with your broad-withdrawal findings, ask the Skill to compare your existing Blair People album with the source list. You choose whether to use People recognition. If you opt in and need to prepare the album, add `photos/` and `sources/` in the Photos web or PC client under **Settings → Folder scope**. In **Settings → Intelligent**, turn on **People recognition** and **Recognize people in videos**. Find Blair under **Categorization → People**, name the album `Blair`, and check for both Blair clips once indexing finishes.

1. Check the permission the Skill quotes from the selected notice. With a notice that is silent about recognition, answer whether it restricts face recognition. If you are unsure, keep the source-list findings.
2. Give separate permission to look up the existing Blair album in Photos for this review.
3. Confirm the returned album after the Skill lists it. The Skill uses your confirmations for identity and leaves recognition settings alone.
4. The Skill queries video and photos in the approved folders for that album.
5. Check the two groups. In the simulation, `blair-interview.mp4` appeared in both and `cam-b-0412.mp4` appeared under “In the confirmed album, not on the source list.”
6. If Photos returns `cam-b-0412.mp4`, check it yourself before confirming the new clip. The confirmed-candidate simulation added **`teaser-main.mp4` for Juniper Post** through P105 and delivery `D009`. It showed five Confirmed deliveries, with Meadow Works still first. If Photos returns only images or the video lookup cannot finish, keep the source-list findings and check the reason in coverage.

### Save the broad-withdrawal report (optional)

With the existing `reports/` folder ready, send this request in the chat with the broad-withdrawal findings.

> Preview saving this report to `reports/blair-withdrawal-review.md` in the project folder. I approve `reports/` as the report destination. Report only, no tags.

Check the full preview and path. The evidence ledger reports whether measured and recorded SHA-256 values match and prints the full value for confirmed final-file checks. Unresolved and coverage-only files show their path and reason. Reply, “I approve this exact report text and path.” Approve the save on the device’s workflow screen. Open the saved file at the verified path from the Skill’s receipt. If you choose to tag files instead of keeping the report-only plan, review the exact targets and the proposed `consent-review-YYYY-MM-DD` tag before approving.

The [SHA-256 manifest](consent-recall-map-sample-data/SHA256SUMS.txt) lists the test files and their checksums.

See [seven failure patterns](docs/skill-failure-patterns.md) for fictional test cases and the Uliya Skill rules that address them.

## Test evidence

The v5.4.2 simulation passed **378/378** base checks, **18/18** sample checks and **40/42** variants. The edit-export simulation read **9** of **17** public samples, gave reasons for leaving **8** unverified and had **0** results marked incorrect. Device testing is pending.

- [v5.4.2 static check, simulation results and ZIP checksum](evidence/v5.4.2/simulation-summary.md)
- [Public edit exports, licenses and results](real-exports/README.md)
- [v5.2.8 simulation evidence](evidence/simulation-summary.md)

## How the samples were made

The portraits and interview footage are synthetic, including the voices. Production records identify Google Flow and Nano Banana 2 for the 18 additional portraits. Google Content Credentials identify the earlier images and clips as generated media. FFmpeg assembled the playable files and made the two text-only range tests. The [disclosure](DISCLOSURE.md) gives the production details.

The fictional sample data is licensed under [CC BY 4.0](LICENSE). The public edit exports retain their [upstream licenses](real-exports/NOTICE.md).
