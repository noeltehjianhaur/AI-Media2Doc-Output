# AI-Media2Doc-Output
Private generated transcript records published by AI-Media2Doc.

## Mandatory audio/video output folder naming

All existing and future audio/video transcript outputs must use:

`records/audio-video/YYYY/MM/<Readable summary title>-YYYYMMDD-HHMMSS-NN/`

- Derive the readable title from the transcript summary's key content or title.
  Avoid generic or automatically generated names.
- Use the recording date and time in UTC, with a matching year and month in the
  parent path. If the recording time is unavailable, use the output's creation
  time in UTC instead; do not treat it as the recording time.
- Start the two-digit sequence `NN` at `00` and increment it if the same title
  and timestamp would otherwise collide.
- Keep manifest paths consistent with the output folder.

Example: `records/audio-video/2026/09/Agent-Reach Tool to access XHS-20260918-185903-00/`
