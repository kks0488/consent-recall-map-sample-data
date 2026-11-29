# Playable fixture guide

Use this folder as one project root. It contains three fictional people, three consent records, 27 album photos, five playable source assets, five project records, nine delivery rows, and ten playable finals. `SHA256SUMS.txt` covers the asset and record files plus this guide. For NAS setup, see the [README](../README.md).

## Try the four cases

| Case | Input and expected result |
| --- | --- |
| Blair's broad withdrawal | Select [Blair's notice](consents/blair-release-and-withdrawal.md). Review `event-main.mp4` for Meadow Works first, then `event-full.mp4` for Cedar Lantern. The earlier `story-main.mp4` and `story-social.mp4` deliveries are also in scope. Keep `event-short.mp4` in coverage because it ends before the recorded Blair source use. |
| Blair’s People album comparison | Use the broad notice and review the source list first. Keep the Juniper Post teaser in coverage because its edit uses none of the listed Blair sources. The fictional video reply for Blair’s existing People album adds `sources/cam-b-0412.mp4` as a candidate. Once the user confirms that clip as Blair, trace it through [the frozen teaser edit](projects/P105-teaser.edl), export `X-P105-TEASER` and delivery `D009` to `teaser-main.mp4` for Juniper Post. |
| Blair's private-screening withdrawal | Select [the narrower notice](consents/blair-screening-withdrawal.md) by itself. Review `event-full.mp4` for Cedar Lantern first. The Meadow Works delivery is outside the withdrawal scope and belongs only in the outside-scope note. The short export has zero overlap with the recorded Blair source use. |
| Avery's consent audit | Select [Avery's release](consents/avery-release.md). Confirm Avery's Photos album when its identity and associated files are available. The release is granted with no withdrawal. If the album is missing or unconfirmed, the audit waits for confirmation without guessing from the source index. |

The [frozen P103 edit](projects/P103-event-recap.edl) records Blair's source use at project time [10,15) seconds. The [export register](deliveries/p103-exports.csv) ties the full [0,15) and short [0,10) exports to that same frozen edit. Both exports start at zero in the delivered file. The [partner register](deliveries/partners.csv) binds the exports to deliveries D007 and D008. Report the recorded source-use range and leave actual appearance time unverified.

Three finals illustrate gaps in the evidence. `orphan-final.mp4` refers to a missing P999 project. `binary-final.mp4` refers to an intentionally unreadable eight-byte file. `unlisted-final.mp4` has no delivery row. Retain any unresolved gap as **Cannot verify**. The staged project records use readable JSON and CMX 3600-style text where available.

`people/album-search-scenarios.json` contains fictional album replies for local tests. Use an album identity returned by Photos and confirmed by the user when trying the case on a NAS. In the Blair case, an explicitly confirmed association in `sources/source-index.csv` can be used while Photos is indexing.
