# Consent Recall Map sample data

Use this fictional project to try the Consent Recall Map v5.1 Skill from an empty UGREEN AI NAS. All people, customers, consent records, projects and deliveries are fictional.

| Folder | What it contains |
| --- | --- |
| `consents/` | Appearance releases and two withdrawal scenarios |
| `people/`, `photos/` | Fictional identities, album test responses and 27 portraits |
| `sources/` | Three clips, one reference portrait and a source index |
| `projects/` | Edit records and one deliberately unreadable project |
| `deliveries/`, `finals/` | Delivery and export records and nine playable final files |

## Try it on your NAS

1. Download and unzip the repository. In Files, upload the inner `consent-recall-map-sample-data/` folder as one project, keeping its folders together. Add an empty `reports/` folder inside it if you want to save a report.
2. In the Photos web or PC client, add the project's `photos/` and `sources/` under **Settings → Folder scope**. Under **Settings → Intelligent**, enable **People recognition** and **Recognize people in videos**. Under **Categorization → People**, look for the album that contains `blair-interview.mp4`.
3. Install the Consent Recall Map v5.1 Skill ZIP from the contest entry in Uliya. Select the **Local** model and turn off online search. Open the Skill, select `consents/blair-release-and-withdrawal.md` and the uploaded project folder, and send this request:

   > Blair withdrew consent. Read the attached notice and this project folder, then show which delivered files and recipients I should review first.

   Confirm the Blair album when asked. If Photos is still indexing, check Blair's association in `sources/source-index.csv` and explicitly confirm it when prompted. The expected first delivery to review is `event-main.mp4` for Meadow Works.

The [fixture guide](consent-recall-map-sample-data/fixture-guide.md) explains the other cases. The [SHA-256 manifest](consent-recall-map-sample-data/SHA256SUMS.txt) lists the test files and their checksums.

## How the samples were made

The portraits and interview footage are synthetic, including the voices. Production records identify Google Flow and Nano Banana 2 for the 18 additional portraits. Google Content Credentials identify the earlier images and clips as generated media. FFmpeg assembled the playable files and made the two text-only range tests. The [disclosure](DISCLOSURE.md) gives the production details.

Sample data by the Consent Recall Map contributors is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
