# Write a BLOX_VID story with an AI

This page is for AI agents (Claude Code, Codex, Cursor, Gemini CLI and others) and AI chats that can open links.
If you're a person, give your AI the line in the [README](README.md#use-your-own-ai).

BLOX_VID turns one file, `story.json`, into a blocky, Roblox-style 3D video on a free Google Colab GPU.
**Your job is to write that file.** You don't render anything: the user does that in the Colab notebook.

## Steps

1. **Find out what the video is about.** If the user gave you an idea, go with it and pick the rest yourself. If they
   didn't, ask one short question. Many users are on a phone, so keep messages short.
2. **Read every option** in [STORY_OPTIONS.md](https://raw.githubusercontent.com/cheever-aiinfluencer/blox-vid-free/main/STORY_OPTIONS.md).
   If you can't open it, the lists on this page are enough for a good story.
3. **Write the story** using only the fields and values listed. Anything else is rejected.
4. **Check it** and fix every problem (see below).
5. **Hand it over** and tell the user what to do next (see below).

## Check the story

If you can run commands, use the same checker the notebook uses. It needs Python 3 and nothing else (no Blender, no GPU):

```bash
curl -L -o blox_vid_code.zip https://github.com/cheever-aiinfluencer/blox-vid-free/releases/latest/download/blox_vid_code.zip
python3 -m zipfile -e blox_vid_code.zip blox_vid
cd blox_vid
python3 -m bloxvid.validate ../my_story.json
```

It prints each mistake in plain words and exits with code 1 until the story is good. Fix everything and run it again
until it says `Story looks good.` On Windows, use `python` instead of `python3`.

The unzipped folder also has example stories in `stories/` and a full guide to the "In this town" format in
`assets/story_kits/in_this_town.md`. Read that one before writing a story in that style.

If you can't run commands, go through the rules below one by one. The notebook runs the checker again anyway.

## Hand it over

- **If you can save files:** save it with a short lowercase name like `my_story.json`. The user puts it in
  `My Drive/BLOX_VID/stories/` (step 1 of the notebook makes that folder), then types its name in step 4.
- **If you're a chat:** reply with the whole story as one `json` code block and nothing after it. The user runs
  step 1, pastes the story into the paste cell under **"No Gemini? Use any AI chat instead"**, runs that cell, then
  goes on to step 4.

The notebook: https://colab.research.google.com/github/cheever-aiinfluencer/blox-vid-free/blob/main/BLOX_VID.ipynb

A 40-second video takes about 35 minutes to make, and longer ones take longer. For a first try, aim for 20 to 40 seconds.

## A complete example

```json
{
  "title": "Nobody Says Hello",
  "size": [1080, 1920],
  "fps": 30,
  "narrator": "max",
  "cast": {
    "max": {"use": "max", "at": [-1.5, 0], "look_at": "mia"},
    "mia": {"use": "mia", "at": [1.5, 0], "look_at": "max"},
    "walt": {"skin": "#c98e63", "top": "buttonup", "shirt": "#5a7d4f", "pants": "#3b3b46",
             "hair": "short", "hair_color": "#d8d8d8", "glasses": "glasses", "at": [4.5, 1], "look_at": "mia"}
  },
  "shots": [
    {"dur": 2.4, "cam": "fly", "place": "street", "narrate": "In this town, saying hello costs five dollars."},
    {"dur": 2.0, "cam": "medium:max", "narrate": "So everybody just nods.", "faces": {"max": "smug"}},
    {"dur": 2.4, "cam": "wide", "place": "cafe", "who": ["walt", "mia"], "narrate": "At the cafe, people order with their eyebrows."},
    {"dur": 1.8, "cam": "close:walt", "narrate": "Walt got a soup he did not want.", "faces": {"walt": "hollow"}, "move": "push"},
    {"dur": 2.2, "cam": "two:max,mia", "place": "classroom", "narrate": "Then the new girl walked in and waved."},
    {"dur": 1.4, "cam": "close:mia", "say": "mia", "line": "HELLO EVERYBODY!", "acts": {"mia": "wave"}, "move": "shake"},
    {"dur": 2.4, "cam": "medium:max", "narrate": "There were thirty of us. That's a hundred and fifty dollars.", "faces": {"max": "shock"}},
    {"dur": 1.6, "cam": "two:max,mia", "say": "max", "line": "Hello.", "acts": {"max": "wave"}, "faces": {"max": "soft"}},
    {"dur": 2.2, "cam": "close:max", "narrate": "Best five dollars I ever spent.", "faces": {"max": "happy"}}
  ]
}
```

## Rules the checker enforces

- The file is one JSON object with `cast` and `shots`. Colours are `"#rrggbb"`.
- Character names are short lowercase words. Give each one an `at` spot at least 2 apart from the others, and a `look_at`.
- `at` is `[left/right, forward/back]`: keep left/right between -12 and 12, and forward/back between -4 and 4.
- Every shot needs `dur` (seconds) and `cam`.
- A shot has **either** `narrate` (a voice-over, nobody's mouth moves) **or** `say` + `line` (a character talks), never both.
- `faces` and `acts` are written as `{"name": "value"}`.
- Only use characters that are in the `cast`.

## The lists you'll use most

| Field | Values |
|---|---|
| `cam` | `wide` · `two` or `two:NAME,NAME` · `close:NAME` · `medium:NAME` · `low:NAME` · `ots:NAME:OTHER` · `zoom:NAME` · town shots with no name: `fly` · `aerial` · `pan` |
| `place` | `street` · `downtown` · `crossing` · `cafe` · `classroom` · `house`. Put it on the first shot of a new scene. Later shots stay there |
| `acts` | `idle` · `talk` · `wave` · `cheer` · `jump` · `shrug` · `point` · `facepalm` · `think` · `scared` · `walk` · `run` · `sleep` · `faint` · `asleep` · `wake` · `bounce` · `startle` |
| `faces` | `neutral` · `soft` · `happy` · `excited` · `laugh` · `love` · `happycry` · `surprised` · `shock` · `scared` · `nervous` · `think` · `sad` · `crying` · `angry` · `fierce` · `annoyed` · `smug` · `cringe` · `squint` · `stare` · `tired` · `hollow` · `sleepy` · `wink` |
| `move` | `still` · `push` · `pull` · `shake` · `snap` · `whip` |
| Ready-made characters | `{"use": "max"}` · `{"use": "mia"}` |
| `top` | `tee` · `hoodie` · `jersey` · `jacket` · `buttonup` · `stripes` · `suit` · `sweater` |
| `hair` | `textured_fade` · `spiky_textured` · `spiky_mess` · `space_buns` · `short` · `swoop` · `spiky` · `messy` · `buzz` · `curly` · `long` · `ponytail` · `pigtails` · `bun` · `none` |
| Colours | `skin` · `shirt` · `pants` · `shoes` · `accent` · `hair_color` · `hat_color` · `glasses_color` |
| `hat`, `glasses` | hats: `cap` · `beanie` · `tophat` · `cat_ears` · `headset` · `shark_hood`. Glasses: `glasses` · `shades` |

Leave `look`, `time` and `studs` out unless the user asks for them. Voices, captions, sound effects and most faces are
added automatically.

## What makes a good one

- **Say the idea in the first line.** No greeting and no intro.
- **Give the main character something small they want**, and put the idea in the way.
- **Every example ends on a punchline**, not a description. Show what people do because of it.
- **Each beat is bigger than the last.**
- **Set up the ending early**, then finish with a line that calls back to the first one.
- **Keep shots short:** 1.2 to 2.5 seconds, with a new camera angle almost every line. People speak about 4 words a second.
- **Change places** every 3 or 4 shots.
- **Write something original.** Don't copy another creator's script or use real people.

## If the user already has a .json from another app

Don't just rename it. Rewrite it in this format: keep their characters and lines, turn each scene into one or more
shots, and swap anything that isn't in the lists for the closest option. Tell the user in one line what you swapped.
