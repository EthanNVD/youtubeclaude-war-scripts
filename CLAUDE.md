# Project: Two Sides of War — script writing only

- This repo writes English documentary scripts in the "Two Sides of War" voice with the skill `two-sides-war-script-writer`
  (`.claude/skills/two-sides-war-script-writer/SKILL.md`): research topics, write from a title, or rewrite an old script/SRT.
- Talk to the user in Vietnamese. The scripts are in English.
- Outputs go to `scripts_out/<slug>/`: `<slug>_script_en.txt` (clean narration), `<slug>_script_en_tagged.txt` (speaker labels), `<slug>_sources.md`.
- **Videos are made in another repo:** `youtubeclaude-video` (`D:\youtubeclaude-video`). After the voice is recorded, the user puts the voice
  and/or SRT in `D:\youtubeclaude-video\projects\<slug>\input\` and the video skill there takes over. Do not build video here.
- Never invent facts, quotes or sources. Never publish anything. Do not commit transcripts of other channels.
