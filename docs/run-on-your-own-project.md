# Run it on your own project

The Skill reads your saved records without rendering the video again. It reviews one project folder at a time. If a person appears in several projects, run one review per project folder and save one report per project.

Most studios will see **Needs confirmation — edit record only** first. That gives you the recipient and an edit range to check. The position in the delivered file stays **Unknown**, so you play the delivered file to find the scene. **Confirmed** needs records most studios do not keep yet: an export record, the edit snapshot from export time, and the final's SHA-256.

## What to prepare

Put these in one project folder:

- **The edit, exported as text.** Use an XML or EDL export of the sequence that was delivered (see the format list below).
- **The delivery sheet as CSV.** Each row should name the delivered file and its recipient.
- **The withdrawal notice.** The sample notices are Markdown files.
- **A source list**, such as `sources/source-index.csv`, tying the person to their source clips. You confirm it in your message.
- **The delivered files**, for example in `finals/`.
- **An empty `reports/` folder**, if you want to save a report.

The edit must be linked to the exact delivered file, either in the sheet or in your message. A matching file name alone is not enough.

## Formats

The Skill can read:

- Final Cut Pro 7 XML (xmeml) from Premiere Pro or Resolve. Export the exact sequence and keep media paths and the sequence rate.
- Final Cut Pro XML (FCPXML). Select the project and export its XML with media references.
- CMX 3600 EDL with source-file comments, frame rate and timecode origin.
- Text project JSON with explicit timing.
- CSV export and delivery registers.

The Skill cannot read, or cannot verify:

- **Binary project files.** It cannot read these. Export a text record instead.
- **FCPXML holding only browser clips or compound resources.** There is no project playback range. Export the project timeline with its spine.
- **EDLs with only reel names or cut names, or without frame rate and timeline origin.** Export full source paths and timing, or export the same sequence as XML.
- **Nested sequences and speed changes.** These are untested. If the timing is not explicit, the result is **Cannot verify**.
- **Very long files.** A delivery register is read up to 262,144 bytes. One public XML sample stopped after 4,096 bytes. For long XML, export the selected sequence on its own.

In our simulated review of 17 public exports, 9 were read: six xmeml files from Premiere Pro, Hiero and Resolve, and three FCPXML project, event and library exports. None of the five CMX 3600 EDL samples was read. They lacked a time base, frame rate, timeline origin or full source paths. These are simulation results. See [Public edit exports, licenses and results](../real-exports/README.md).

## What to paste

Attach the withdrawal notice as a file and the project as a folder. Replace the bracketed parts.

> Run a read-only review. `projects/[your edit file]` is the current edit for `[delivered file name]`. Resolve media paths from the XML’s folder and delivery filenames from `finals/`. I have no saved export record or render-time snapshot.
>
> I confirm [person]’s source association in `sources/source-index.csv` for this withdrawal review.

If you selected Local and turned online search off, you can add: “I selected the Local model and turned online search off.” The Skill records this as stated by you. It cannot check it.

## Labels to expect

- **Needs confirmation — edit record only**: the recipient and `Play [x,y) s (edit timeline). Final position Unknown`. This is the usual first result.
- **Cannot verify**: a record is missing or unclear. The row names what is missing and what to keep next time.
- **Confirmed**: only when the export record, the edit snapshot from export time and a matching final SHA-256 are all present.
- **Used outside the original release**: listed first when the records show use outside the projects the original release permits.

Each unresolved row says what to keep next time, following the Skill's Keep at export time guide. The first step is usually to add an export ID to the delivery sheet.
