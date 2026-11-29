# Sample data disclosure

The walkthrough uses fictional people, companies, releases, withdrawals, edits and deliveries. The faces and voices are synthetic.

The Skill disclosure lists Google Flow (Nano Banana 2) for sample photos, Google Flow Veo Lite for sample video and its audio, FFmpeg for clip assembly, and Kokoro-82M (Apache-2.0) for demo narration. The tool list is in `references/disclosure.md` inside the [Skill ZIP](evidence/v5.4.2/consent-recall-map.zip).

| Material | How it was made |
| --- | --- |
| Reference portrait and nine scene photos | The production plan names Google Flow for the fictional characters. The original files carry Google Content Credentials that identify generated media. The specific image model is unrecorded in the original file records. |
| 18 additional portraits | Google Flow with Nano Banana 2, using the fictional portrait and first scene image for each subject as image references. |
| Interviews and behind-the-scenes footage | The original clips carry Google Content Credentials that identify generated media. The fictional interview speech comes from the clips' audio. The video and voice models and any separate voice tool are unrecorded in the original file records. |
| Playable source clips and seven initial finals | FFmpeg repeated, trimmed and assembled the generated footage and audio. It inserted black frames and silence for gaps in the staged edits. |
| Two P103 range comparison videos | FFmpeg created colored text slates for the full and short exports. |
| Consent, edit, album and delivery records | The contributors drafted synthetic test records with OpenAI Codex. The album replies in the fixture are test data. |

The second-camera clip, `sources/cam-b-0412.mp4`, was cut from the synthetic `blair-interview.mp4` from 17 to 25 seconds and slightly reframed with FFmpeg.

The [17 public edit exports](real-exports/README.md) come from OpenTimelineIO, its FCP and CMX3600 adapters, and DaVinci Resolve MCP. The source table names each upstream file and its Apache-2.0 or MIT license. The three distributed Resolve XML files replace a local account name in media paths.

The [v5.4.2 results](evidence/v5.4.2/simulation-summary.md) report a static package check and gpt-6.2-sol simulations. Testing on a UGREEN NAS is pending.

The generated photographs retain their Google Content Credentials. The [fixture guide](consent-recall-map-sample-data/fixture-guide.md) describes what to expect when trying the Skill.

The Consent Recall Map contributors license the fictional samples under [CC BY 4.0](LICENSE). The public exports retain their [upstream licenses](real-exports/NOTICE.md).
