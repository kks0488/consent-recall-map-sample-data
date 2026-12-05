# Consent Recall Map v5.5.5 sample data

## One withdrawal. Two deliveries. Which file should the editor open first?

### Try it in 3 steps

1. Install **Consent Recall Map** from UGREEN Skill Hub in Uliya's Smart Task Agent. Download the fictional **plain-studio** sample (18 MB, link below) and unpack it into your Personal Folder on the NAS.
2. Start a new chat. Attach the `plain-studio` folder and `plain-studio/consents/blair-release-and-withdrawal.md`, then ask: **"Who needs review after Blair Rowan withdrew consent?"**
3. Compare the reply with the [expected answer](docs/expected-answer.md). It should name `studio-interview.mp4`, sent to Cedar Lantern on 2026-10-30, with Blair's footage at **4–8 s in the edit**, and list `studio-intro.mp4`, sent to Harbor Paper on 2026-10-28, with no edit record linked to it. The sample has no export record, so the reply also says that the position inside the delivered file is not confirmed.

What I measured: v5.5.5 installed from Skill Hub, the NAS's own model (Qwen 3.5 35B), December 4. Two runs took 6 min 47 s and about 7 minutes, and both gave the correct edit range. A local model words its reply differently each time, so compare the rows and numbers, not the sentences.

The Skill only drafts text for you to review. Nothing is sent, deleted or re-rendered.

[Download plain-studio.zip](<release link>) · SHA-256 `ab226a17bd30ab4367ed41727ae8a3c83ba60f61af431b217acca13431c20342` · every person and client in it is fictional.

## Known limits in v5.5.5, and what comes next

- **One edit format measured.** The device runs used a Premiere-style XML edit record. EDL and FCPXML records, where the timeline origin is written differently, were not measured on the device.
- **No export record, no playback position.** The Skill places the footage in the edit. It links a delivered file to that edit by name when no export record exists, and says so in the "Not confirmed" line. Reading export records to tie each delivered file to its exact range is the next step.
- **Saving the table.** The NAS asked for approval before writing, as it should. I tried saving twice, in a chat where the instructions were pasted in rather than run from the installed Skill; both writes then failed with "A folder with the same name exists". Saving from the installed v5.5.5 was not tried, so a saved report and its read-back are not shown.
- **Frame rate wording.** One edit record gives the rate as `timebase`. The device model sometimes passed that field along without treating it as frames per second; the next version names it explicitly.
- **Larger projects.** In simulation on a PC, not on the device, projects with several edit-record formats, or with delivered files named differently from their edits, often came back with the edit-range column empty or wrong. The device numbers above are for the small plain-studio sample only. Next: link deliveries through export records, and handle timeline origins that do not start at zero.
- **Run-to-run variance.** A local model does not answer the same way twice. Two of two installed runs were correct on this sample; that is a small number, and I state it as such.

### Remove it

Ask Uliya: "Please uninstall the skill 49518753/consent-recall-map." It replies that the Skill has been uninstalled; I did this on the test NAS on December 4 and reinstalled the same version afterwards. The Skill is Markdown only: it installs no service and no script. The sample is an ordinary folder: delete `plain-studio` from your Personal Folder when you are done. If you ever approve a save, the report is one file at the path shown in the approval prompt, and deleting that file removes it.

### Ask again

You can ask a follow-up in the same chat, for example "Which source clip did that edit use, and from where to where?" Follow-up questions were not timed on the device.

## Run it on your own project

Use one project folder per review. See [what to prepare and how to read the answer](docs/run-on-your-own-project.md).

## Optional

These requests are not part of the short review in v5.5.5, and I did not measure them on the device with this version. Ask for the specific task you want to try.

- **Trace an export.** If you kept the edit snapshot and export record, ask which part of that export overlaps the footage in the edit. The review uses the range and start of that exact export to place the footage in the delivered file.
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
