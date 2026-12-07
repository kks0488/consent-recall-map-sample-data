# Sample data disclosure

The walkthrough uses fictional people, companies, releases, withdrawals, edits and deliveries. The portraits, interview footage and character voices were generated with AI for a fictional consent-withdrawal case.

AI assistance: I used Claude, Codex and Gemini to draft and review the English text, the Skill instructions and the test scripts. The idea, the workflow, the test design and every decision are mine.

The tool list in `references/disclosure.md` inside the earlier build's [v5.4.6 Skill ZIP](evidence/v5.4.6/consent-recall-map.zip) names Google Flow (Nano Banana 2 and Veo Lite), FFmpeg and Kokoro-82M (Apache-2.0). Kokoro-82M was used only for draft narration; the narration in the demo video is my own voice. In the demo video, the short desk scenes at the start and end were generated with Google Flow; all NAS footage is screen-recorded from the test device. The background music was generated with ACE-Step 1.5 (MIT license; the model card allows commercial use of generated music). The file-level production records below give the model where it was recorded.

| Material | How it was made |
| --- | --- |
| Reference portrait and nine scene photos | The production plan names Google Flow for the fictional characters. The original files carry Google Content Credentials that identify generated media. Image model: **not recorded**. |
| 18 additional portraits | Google Flow with Nano Banana 2, using the fictional portrait and first scene image for each subject as image references. |
| Interviews and behind-the-scenes footage | The original clips carry Google Content Credentials that identify generated media. The fictional interview speech comes from the clips' audio. Per-clip video model, voice model and any separate voice tool: **not recorded**. |
| Playable source clips and seven initial finals | FFmpeg repeated, trimmed and assembled the generated footage and audio. It inserted black frames and silence for gaps in the staged edits. |
| Two P103 range comparison videos | FFmpeg rendered silent colored text slates using DejaVu Sans Bold. The [source and license table](NOTICE.md) links to the font terms. |
| Consent, edit, album and delivery records | I drafted synthetic test records with AI assistance. The album replies in the fixture are test data. |

FFmpeg cut the second-camera clip, `sources/cam-b-0412.mp4`, from 17 to 25 seconds of the synthetic `blair-interview.mp4` and slightly reframed it. `finals/teaser-main.mp4` uses seconds `[1,7)` of that second-camera clip, including its audio. The [P105 edit record](consent-recall-map-sample-data/projects/P105-teaser.edl) gives the six-second delivery range.

The [17 public edit exports](real-exports/README.md) come from OpenTimelineIO, its FCP and CMX3600 adapters, and DaVinci Resolve MCP. The source table names each upstream file and its Apache-2.0 or MIT license. The three distributed Resolve XML files replace a local account name in media paths.

On December 4, I ran the same one-sentence question twice on a UGREEN NAS with v5.5.5 installed from Skill Hub and the device's Qwen 3.5 35B model. The runs took 6 min 47 s and about 7 minutes. Both returned the two delivery rows and placed the footage at 4–8 s in the edit. See the [recorded reply](docs/expected-answer.md#a-recorded-reply).

The [earlier v5.4.6 results](evidence/v5.4.6/simulation-summary.md) report a static package check and simulation on a PC, not on the device.

The generated photographs retain their Google Content Credentials. The [fixture guide](consent-recall-map-sample-data/fixture-guide.md) documents the larger sample records.

I license the fictional samples under [CC BY 4.0](LICENSE). The [source and license table](NOTICE.md) identifies the font terms and the licenses for the public exports.

## Rebuild the plain-studio videos

To rebuild both finals, start at the repository root with an empty `plain-studio/finals/` folder. Use FFmpeg with libx264.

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
