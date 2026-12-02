# Sample sources and licenses

The Consent Recall Map contributors license the fictional sample data under [Creative Commons Attribution 4.0 International](LICENSE). The portraits, footage and voices portray fictional people. Paths inside `sources/`, `photos/` and `finals/` below refer to the [full sample project](consent-recall-map-sample-data/).

| Files | Source and production | License |
| --- | --- | --- |
| `sources/avery-portrait.jpg` and nine `photos/*_scene*.jpg` files | Google Flow production plan and Google Content Credentials. Image model not recorded. | [CC BY 4.0](LICENSE) |
| 18 `photos/*_extra*.jpg` files | Google Flow, Nano Banana 2, using the fictional characters’ existing portraits as references. | [CC BY 4.0](LICENSE) |
| `sources/avery-interview.mp4`, `sources/blair-interview.mp4`, `sources/casey-broll.mp4` and their audio | Synthetic footage and character audio from the original clips, assembled with FFmpeg. Per-clip video and voice models not recorded. | [CC BY 4.0](LICENSE) |
| Seven initial finals and their audio — `binary-final.mp4`, `event-main.mp4`, `orphan-final.mp4`, `portrait-main.mp4`, `story-main.mp4`, `story-social.mp4`, `unlisted-final.mp4` | FFmpeg edits of the synthetic source footage and its audio. Black frames and silence fill staged gaps. | [CC BY 4.0](LICENSE) |
| `sources/cam-b-0412.mp4`, `finals/teaser-main.mp4` and their audio | FFmpeg excerpt and reframe from the same synthetic Blair interview. The teaser uses `[1,7)` of the second-camera clip. | [CC BY 4.0](LICENSE) |
| `finals/event-full.mp4` and `finals/event-short.mp4` | Silent colored text slates rendered with FFmpeg to show the staged P103 export ranges. | [CC BY 4.0](LICENSE) for the videos |
| Lettering rendered into `event-full.mp4` and `event-short.mp4` | DejaVu Sans Bold (`DejaVuSans-Bold.ttf`). The repository contains the rendered lettering. | Bitstream Vera terms for the font, with DejaVu changes in the public domain. [Upstream font license](https://github.com/dejavu-fonts/dejavu-fonts/blob/version_2_37/LICENSE) |
| `plain-studio/sources/blair-interview.mp4` and `plain-studio/finals/studio-*.mp4` | A copy of the synthetic Blair source, including its audio. Both studio finals are silent. FFmpeg drew the opening slate and inserted a source-video excerpt in `studio-interview.mp4`. | [CC BY 4.0](LICENSE) |
| Fictional consent, source, album, edit and delivery records | Staged records drafted with OpenAI Codex. | [CC BY 4.0](LICENSE) |
| 14 upstream edit records in `real-exports/` | OpenTimelineIO and its FCP and CMX3600 adapters. | Apache-2.0. [File-by-file sources](real-exports/README.md) and [upstream notices](real-exports/NOTICE.md) |
| Three Resolve XML records in `real-exports/` | DaVinci Resolve MCP project. Local account names in media paths were replaced with `fixture-user`. | [MIT](real-exports/davinci-resolve-mcp-LICENSE.txt). [File-by-file sources](real-exports/README.md) |

For more on the media, including model records and the plain-studio build, see the [production disclosure](DISCLOSURE.md).
