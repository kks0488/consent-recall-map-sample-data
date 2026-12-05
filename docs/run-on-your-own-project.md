# Run it on your own project

Start a new Uliya chat for one project at a time. Attach the project folder and its withdrawal notice, then ask “Who needs review after [name] withdrew consent?”

## What to prepare

- **The withdrawal notice.** Include the person's name, the withdrawal date and scope, and the source clip if the notice identifies it. The [sample notice](../plain-studio/consents/blair-release-and-withdrawal.md) shows one way to write this down.
- **The delivery log.** Give each delivered file its own row with the name, recipient and date sent. See the [sample delivery log](../plain-studio/deliveries/delivery-log.csv).
- **The edit as a text record.** Include source paths and frame rates. Use the sequence that went out, and note which delivered file it goes with.
- **The source list.** If the notice leaves out the clip, include a list that ties the person to the exact source path.

## Edit formats

The device walkthrough used Premiere-style XML (xmeml). Export the sequence with its source paths, rate and timeline start. The Skill also has instructions for FCPXML and EDL. For FCPXML, export the project timeline with media references. For EDL, include source-file paths, frame rate and timecode origin. The [public edit examples](../real-exports/README.md) include records used in simulation on a PC, not on the device.

## Read the answer

The first sentences name the file to check first. The table gives the delivery details, the range in the edit and the range in the source clip. If the delivery is tied to the edit only by a similar file name, the Evidence column may show just the edit file, so confirm that match yourself. If the link is missing, look for dashes in both range columns and check the delivered copy manually. Compare with the [sample answer](expected-answer.md).

## Trace an export (optional)

This is not part of the short review in v5.5.5. If you need the position in a delivered video, ask for an export review and provide the exact edit snapshot, exported range with units, where the delivered video starts in that range, and a delivery entry that links to the export. Keep the file checksums with those records so the version used for the review can be checked.
