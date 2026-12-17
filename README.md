# Consent Recall Map v5.5.5 sample data

## One withdrawal. Two deliveries. Which file should the editor open first?

> Runs below used Skill v5.5.5 on Dec 4. Skill v5.5.10, submitted Dec 17 for UGREEN finals, shares plain-studio; test results are on [Devpost](https://devpost.com/software/consent-recall-map).

### Try it in 3 steps

1. Install **Consent Recall Map** from UGREEN Skill Hub in Uliya's Smart Task Agent. Download the fictional **plain-studio** sample (18 MB, link below) and unpack it into your Personal Folder on the NAS.
2. Start a new chat. Attach the `plain-studio` folder and `plain-studio/consents/blair-release-and-withdrawal.md`, then ask: **"Who needs review after Blair Rowan withdrew consent?"**
3. Compare the reply with the [expected answer](docs/expected-answer.md). It should name `studio-interview.mp4`, sent to Cedar Lantern on 2026-10-30, with Blair's footage at **4–8 s in the edit**, and list `studio-intro.mp4`, sent to Harbor Paper on 2026-10-28, with no edit record linked to it. The sample has no export record, so the reply also says that the position inside the delivered file is not confirmed.

On December 4, I ran the installed v5.5.5 Skill twice with the NAS's own model, Qwen 3.5 35B. One run took 6 min 47 s and the other took about 7 minutes. Both got the two delivery rows and the edit range right. The two replies were worded differently, and the second went a step too far: its advice column said Cedar Lantern should delete its copy before anything showed the footage was in it. So compare the rows and numbers, and treat the advice column as a draft. That's two runs on this small sample.

The Skill drafts text for you to review. It doesn't send, delete, or re-render anything.

[Download plain-studio.zip](https://github.com/kks0488/consent-recall-map-sample-data/releases/download/v5.5.5/plain-studio.zip) · SHA-256 `ab226a17bd30ab4367ed41727ae8a3c83ba60f61af431b217acca13431c20342` · all people and clients in the sample are fictional.

## Known limits in v5.5.5, and what comes next

The NAS runs used a Premiere-style XML edit record. I didn't test EDL or FCPXML on the device. Those formats record the start of the timeline differently.

Without an export record, the matching file names only point to a delivery worth reviewing. The "Not confirmed" line flags what the missing export record leaves open. In later PC simulations of larger projects with mixed edit formats or delivery names that differed from the edit names, the edit-range column was often blank or wrong. I haven't published those runs here. Next I'll use export records to match deliveries to their exact ranges and handle timelines that start somewhere other than zero.

The edit record calls the frame rate `timebase`. In earlier runs where I had pasted the instructions into the chat, the NAS model sometimes repeated that field without reading it as frames per second. Both installed v5.5.5 runs divided by 25 correctly.

I also tried saving twice in a chat where I'd pasted the instructions. The NAS asked for approval before each write, as expected. Both attempts ended with "A folder with the same name exists." I haven't tried saving from the installed v5.5.5 Skill, so there's no saved report or read-back to show.

### Remove the Skill and sample

Ask Uliya, "Please uninstall the skill 49518753/consent-recall-map." It replies that the Skill has been uninstalled. I did this on the test NAS on December 4 and then reinstalled the same version.

The Skill is Markdown and installs no service or script. To remove the sample, delete `plain-studio` from your Personal Folder. After a successful save, the report would be a single file at the path shown in the approval prompt, and deleting that file removes it.

### Ask a follow-up

You can also ask, in the same chat, which source clip the edit used and what its in and out points were. I didn't test follow-ups on the NAS with v5.5.5.

## Run it on your own project

Use one project folder per review. See [what to prepare and how to read the answer](docs/run-on-your-own-project.md).

## Optional

Each of these is a separate request from the short review above. I didn't measure them on the NAS with v5.5.5.

- **Trace an export.** If you kept an edit snapshot and export record, ask which part of that export overlaps the footage in the edit. The device runs measured the edit range only.
- **Compare a People album.** If the notice permits the lookup, name the album you already keep for that person. Check any extra clip yourself before using it as evidence.
- **Preview a report or tags.** Ask to see the report text and destination before approving a write. Tagging is a separate request after a report has been saved and checked.

The [larger fictional fixture](consent-recall-map-sample-data/) includes sample export records, two withdrawal notices and a Photos comparison case. See its [file checksums](consent-recall-map-sample-data/SHA256SUMS.txt). Use the plain-studio walkthrough above to compare with the measured runs.

## Test evidence

- [Recorded v5.5.5 device reply](docs/expected-answer.md#a-recorded-reply)
- [Earlier v5.4.6 package check, ZIP checksum and results from simulation on a PC, not on the device](evidence/v5.4.6/simulation-summary.md)
- [Public edit exports and licenses](real-exports/README.md)

## How the samples were made

The walkthrough uses fictional people, companies and records, with synthetic faces and voices. The separate edit exports come from public projects. See the [production disclosure](DISCLOSURE.md).

The fictional sample data is licensed under [CC BY 4.0](LICENSE). See the [source and license table](NOTICE.md) for media, audio, slate lettering and third-party edit exports.
