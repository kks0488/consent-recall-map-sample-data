# Sample data disclosure

This pack uses fictional subjects, customers, consent notices, edit records, and delivery records. The faces and voices are synthetic. It contains no real person or customer data.

The v5.2.8 Skill disclosure lists Google Flow (Nano Banana 2) for sample photos, Google Flow Veo Lite for sample video and its audio, FFmpeg for clip assembly, and Kokoro-82M (Apache-2.0) for demo narration. The tool list is in `references/disclosure.md` inside `consent-recall-map.zip`.

| Material | How it was made |
| --- | --- |
| Reference portrait and nine scene photos | The production plan names Google Flow for the fictional characters. The original files carry Google Content Credentials that identify generated media. The specific image model is unrecorded in the original file records. |
| 18 additional portraits | Google Flow with Nano Banana 2, using the fictional portrait and first scene image for each subject as image references. |
| Interviews and behind-the-scenes footage | The original clips carry Google Content Credentials that identify generated media. The fictional interview speech comes from the clips' audio. The video and voice models and any separate voice tool are unrecorded in the original file records. |
| Playable source clips and seven initial finals | FFmpeg repeated, trimmed and assembled the generated footage and audio. It inserted black frames and silence for gaps in the staged edits. |
| Two P103 range comparison videos | FFmpeg created colored text slates for the full and short exports. |
| Consent, edit, album and delivery records | The contributors drafted synthetic test records with OpenAI Codex. The album replies in the fixture are test data. |

The generated photographs retain their Google Content Credentials. The [fixture guide](consent-recall-map-sample-data/fixture-guide.md) describes what to expect when trying the Skill.

Sample data by the Consent Recall Map contributors is licensed under [CC BY 4.0](LICENSE).
