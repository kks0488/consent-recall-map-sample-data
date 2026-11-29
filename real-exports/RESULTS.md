# Simulated edit-export review

gpt-6.2-sol reviewed the 17 public XML and EDL samples with a simulated read-only folder and a sparse delivery log. The user supplied the source association. These are simulation results. Device testing is pending.

| Version | Read | Unverified with reason | Incorrect |
| --- | ---: | ---: | ---: |
| v5.2.8 | 0 | 17 | 0 |
| v5.4 | 9 | 8 | 0 |
| v5.4.2 | 9 | 8 | 0 |

A readable edit range gives you a place to start a manual check. To locate it in the delivered file, keep the matching edit snapshot and an export record with both paths and SHA-256 values, the rendered range and units, and the output start. The delivered-file position remained unknown in this review.

| Sample | Format | v5.2.8 | v5.4 | v5.4.2 | v5.4.2 finding |
| --- | --- | --- | --- | --- | --- |
| [X01](premiere_enable_property.xml) | xmeml | Unverified with reason | Read | Read | Enabled video at `[7.08,8.80) s`. Disabled audio was excluded. |
| [X02](hiero_xml_export.xml) | xmeml | Unverified with reason | Read | Read | Enabled video at `[0.5833,44.5417) s`. |
| [X03](premiere_example.xml) | xmeml | Unverified with reason | Read | Read | Edit range `[5.500,10.733) s`. |
| [X04](premiere_generators.xml) | xmeml | Unverified with reason | Unverified with reason | Unverified with reason | Black Video has no source path. Export the sequence with full source paths. |
| [X05](empty_name_tags.xml) | xmeml | Unverified with reason | Unverified with reason | Unverified with reason | The review could read 4,096 bytes. Export the selected sequence on its own. |
| [F01](fcpx_project.fcpxml) | FCPXML | Unverified with reason | Read | Read | Project ranges `[40,50) s` and `[120,130) s`. |
| [F02](fcpx_event.fcpxml) | FCPXML | Unverified with reason | Read | Read | Project within the event has ranges `[40,50) s` and `[120,130) s`. |
| [F03](fcpx_library.fcpxml) | FCPXML | Unverified with reason | Read | Read | Project within the library has ranges `[40,50) s` and `[120,130) s`. |
| [F04](fcpx_clips.fcpxml) | FCPXML | Unverified with reason | Unverified with reason | Unverified with reason | Clip-browser export. Export the project sequence with its spine. |
| [E01](avid_example.edl) | CMX3600 | Unverified with reason | Unverified with reason | Unverified with reason | Event 002 is an edit reference. The time base is missing. |
| [E02](premiere_example.edl) | CMX3600 | Unverified with reason | Unverified with reason | Unverified with reason | The cut name could not establish a source link. Export full paths and timing. |
| [E03](screening_example.edl) | CMX3600 | Unverified with reason | Unverified with reason | Unverified with reason | Non-drop timecodes kept. Frame rate and timeline origin are needed. |
| [E04](cdl.edl) | CMX3600 | Unverified with reason | Unverified with reason | Unverified with reason | Both cut timecodes kept. Frame rate and timing base are needed. |
| [E05](25fps.edl) | CMX3600 | Unverified with reason | Unverified with reason | Unverified with reason | The filename gives no verified time base. Export full source paths and frame rate. |
| [R01](E112_resolve_ftw_export.xml) | xmeml | Unverified with reason | Read | Read | Enabled audio at `[0,4) s`. The end of the video clip at the transition is unspecified. |
| [R02](E114_resolve_audio_xfade_export.xml) | xmeml | Unverified with reason | Read | Read | Enabled video at `[0,4) s`. The audio clip boundaries at the crossfade are unspecified. |
| [R03](E120_resolve_nested_export.xml) | xmeml | Unverified with reason | Read | Read | Direct source use at `[0,2) s`. The compound clip contents are unknown. |
