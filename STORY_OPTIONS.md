# BLOX_VID — Everything You Can Choose

Your video is one file, `story.json`. Below is every option you can put in it.
Change a word or a colour, run the notebook again, and the video changes.

In the notebook, **look**, **time**, **studs** and everyone's **body** shape are also dropdowns in step 4, so you can try them without touching the story file.

Colours are written like `"#e2463f"`. Any colour picker online gives you this code.

**Your own character from photos:** step 2 in the notebook takes any photos (a selfie, an outfit, a haircut, an avatar screenshot), has Nano Banana redraw them as one front / side / back sheet, and builds the character from BLOX_VID's own parts. `KIND` = `person` (everything), `hair` or `outfit` (only that, put on the character named in `PUT_ON`). `CUT_OUT_HAIR` also has Nano Banana cut out just the hair (no head) for a clean hair colour. It is saved in `my_characters` (use it as `{"use": "me"}`), with a `.glb` and `.blend` you can take to any other app. No key? The cell under it gives a prompt for the free Gemini app: save its picture as `sheet.png` in your photo folder.

**Don't want to write it yourself?** Step 3 in the notebook interviews you (Gemini asks a few questions, one at a
time) and writes the whole story for you. Every story is checked before it's made: if something is wrong, you get
a plain-words list of what to fix, and the interview fixes it by itself. Other kinds of videos: see `STORY_KITS.md`.

---

## 1. The video

| Option | What it does | Choices |
|---|---|---|
| `title` | Name of your video | any text |
| `size` | Shape of the video | `[1080, 1920]` tall (Shorts/TikTok) · `[1920, 1080]` wide (YouTube) |
| `fps` | Smoothness | `30` (normal) · `24` (film look) · `60` (extra smooth, slower to make) |
| `place` | Where the video starts (shots can move to other places, see "Places") | a place: `street` (default) · `downtown` · `crossing` · `cafe` · `classroom` · `house` |
| `extras` | People walking by and cars driving past in outdoor places | `on` (default) · `off` |
| `sfx` | Sound effects | `auto` (default: whooshes on new places, booms under push-ins, thuds when people fall, and more, all under the voice) · `mine` (only the ones shots ask for) · `off` |
| `time` | Time of day | `day` · `golden` (sunset glow) · `night` |
| `look` | Colour, lighting and shade | `natural` (soft, true-to-life) · `vivid` (bright candy colours, light soft shadows, a gentle glow, default) |
| `studs` | Roblox stud ground | `spots` (a few studded patches, default) · `all` (the whole ground is studded) · `none` |
| `stud_style` | Shape of the studs | `bumps` (raised round studs) · `inlet` (sunken rounded squares) |
| `mood` | The feeling of the video: sets everyone's resting face | `neutral` · `happy` · `silly` · `chill` · `sad` · `scary` · `tense` · `angry` |
| `auto_faces` | Faces picked for you from the words (see "Faces happen by themselves") | `true` (default) · `false` |
| `staging` | If people stand in a clump or right in front of each other, spread them out side by side (same left-to-right order) so every camera angle reads | `auto` (default) · `as_written` (keep everyone exactly where the story puts them) |
| `camera_check` | Checks every shot for blocked faces and cameras stuck in things, and moves the camera to fix them | `fix` (default) · `report` (only tell me) · `off` |
| `voice` | Characters speak their lines out loud. Talking shots last exactly as long as their line | `on` (default) · `off` |
| `narrator` | The main character who tells the story as "I". Their own lines use the narrator's voice | a character's name |
| `voices` | Who reads the lines | `mixed` (the narrator reads the narration lines, characters say their own short lines in their own voices; the default when a story has narration lines) · `narrator` (one voice reads every line) · `characters` (everyone gets a voice of their own) |
| `narrator_voice` | The narrator's voice | any character `voice` below, default `am_adam` |
| `voice_fx` | The sound of every voice | `bright` (a little higher and quicker, clear and natural, default) · `town` (sped up and higher, a cartoony sound) · `natural` · `deep` |
| `my_voice_fx` | The sound of your own recorded voice (notebook step 4b: lines you record replace the computer voices) | `natural` (default, your voice as it is) · `bright` · `town` · `deep` |
| `voice_speed` | How fast everyone talks before the effect | `0.8` (slow) to `1.3` (fast), default `1.03` |
| `pronounce` | Words the voice says wrong, and how to say them (a respelling, or sounds between slashes) | a word list, e.g. {"Kai": "kye"} |
| `captions` | Big words on screen, the word being said in yellow | `on` (default) · `off` |

---

## 2. Your characters (`cast`)

Give each character a short name (like `max` or `mia`) and pick their look.

**Quick start: ready-made characters.** Start from one and change anything you like:
`"max": {"use": "max", "at": [-2, 0]}` or, with a different shirt, `"max": {"use": "max", "shirt": "#3a7bd5"}`.

| Character | Looks like |
|---|---|
| `max` | Red hoodie, swoop hair, happy |
| `mia` | Yellow tee, long auburn hair, purple eyes |

### Body and clothes
| Option | What it does | Choices |
|---|---|---|
| `body` | Body shape | `blocky` (classic square blocks) · `rounded` (soft rounded body, slimmer arms and legs) |
| `skin` | Skin colour | any colour |
| `top` | Shirt style | `tee` · `hoodie` · `jersey` · `jacket` · `buttonup` · `stripes` · `suit` (jacket, shirt and tie) · `sweater` (knit pattern band) |
| `shirt` | Shirt colour | any colour |
| `accent` | Second colour (stripes, jersey trim, hoodie strings) | any colour |
| `inner` | Colour of the shirt under a `jacket` or `suit` | any colour |
| `tie` | Tie colour on a `suit` | any colour |
| `pattern` | Pattern on the shirt (lines use `accent`) | `plaid` |
| `crop` | Short top that shows the belly | `true` · `false` |
| `sleeve_color` | Sleeves a different colour from the shirt (like a tee over long sleeves) | any colour |
| `sleeves` | Sleeve length | `short` · `long` · `none` |
| `graphic` | Picture on the front of the shirt | `smiley` · `star` · `heart` · `bolt` · `tree` |
| `graphic_color` | Colour of that picture | any colour |
| `number` | Number on a `jersey` | any number, like `"23"` |
| `pants` | Pants colour | any colour |
| `shoes` | Shoe colour | any colour |
| `sole` | Shoe sole colour | any colour |
| `skirt` | A skirt, in this colour (legs then show `socks` and skin) | any colour |
| `skirt_accent` | A stripe along the skirt's hem | any colour |
| `skirt_length` | How far down the skirt goes | `0.6` (short) to `1.2` (long), default `0.85` |
| `socks` | Sock or boot colour with a skirt | any colour |
| `sock_height` | How high the socks go | `0.2` (ankle) to `0.9` (thigh), default `0.45` |

### Hair
| Option | What it does | Choices |
|---|---|---|
| `hair` | Hairstyle | see the list below |
| `hair_color` | Hair colour. Leave it out to keep the style's own colour. | any colour |
| `fade` | Short faded sides painted on the head | `none` · `low` · or the name of any hairstyle to borrow its fade |
| `fade_color` | Colour of the fade | any colour |

**Hairstyles**

| Name | Looks like |
|---|---|
| `textured_fade` | Short textured top swept forward, barber fade on the sides |
| `spiky_textured` | Longer spiky locks swept forward, soft fade |
| `spiky_mess` | Tall wild spikes in every direction, full back |
| `space_buns` | Two round buns on top with a centre part and curly strands framing the face |
| `short` · `swoop` · `spiky` · `messy` · `buzz` · `curly` | Simple classic styles |
| `long` · `ponytail` · `pigtails` · `bun` | Simple longer styles |
| `none` | Bald |

More styles are being added. You can also make your own from pictures (see section 6).

### Hats
| Option | What it does | Choices |
|---|---|---|
| `hat` | A hat | `cap` · `beanie` · `tophat` · `cat_ears` · `headset` · `shark_hood` (leave it out for no hat) |
| `hat_color` | Hat colour | any colour |
| `hat_accent` | Second hat colour (top hat band, inside of cat ears, headset band) | any colour |
| `glasses` | Glasses | `glasses` (thin frames) · `shades` (dark sunglasses) |
| `glasses_color` | Frame colour | any colour |
| `mustache` | A mustache, in this colour | any colour |

### Face
| Option | What it does | Choices |
|---|---|---|
| `face_style` | Drawn face instead of a face pack | `classic` (black bean eyes) · `glossy` (big shiny coloured eyes) |
| `iris` | Eye colour (for `glossy`) | any colour |
| `freckles` | Freckles | `true` · `false` |
| `face_pack` | Which set of face pictures | `toon` (default) · `toon_lashes` (with eyelashes) · `toon_alt` · your own folder in `my_faces` (see FACE_PACKS.md) · `none` (use `face_style` instead) |
| `face` | Their resting expression (instead of the one `mood` gives) | any expression below |
| `voice_fx` | Their own voice effect (e.g. `town` for a squeaky little brother) | `bright` · `town` · `natural` · `deep` |
| `voice` | Their own voice, even in `narrator` mode (so the narrator can read everyone but one). Left out: the narrator reads them, or with `"voices": "characters"` one is picked for them | `am_adam` · `am_michael` · `am_eric` · `am_liam` · `am_puck` · `am_echo` · `am_fenrir` · `am_onyx` · `af_heart` · `af_bella` · `af_nicole` · `af_sarah` · `af_sky` · `af_nova` · `af_jessica` · `af_river` · `bm_george` · `bm_lewis` · `bf_emma` · `bf_isabella` (b = British) |

**Expressions:** `neutral` · `soft` · `happy` · `excited` · `laugh` · `love` · `happycry` · `surprised` · `shock` · `scared` · `nervous` · `think` · `sad` · `crying` · `angry` · `fierce` · `annoyed` · `smug` · `cringe` · `squint` · `stare` · `tired` · `hollow` (dead inside) · `sleepy` · `wink`

### Where they stand
| Option | What it does | Choices |
|---|---|---|
| `at` | Their spot, as `[left/right, forward/back]` | numbers like `[-3, 0]`. Keep left/right between -12 and 12, forward/back between -4 and 4 |
| `look_at` | Who they face at the start | another character's name |
| `turn` | Or turn them by an angle | degrees, like `45` |

---

## 3. Shots (`shots`)

A video is a list of shots. Each shot is one camera angle.

| Option | What it does | Choices |
|---|---|---|
| `dur` | How long the shot lasts, in seconds | 1.2 to 2.5 keeps Shorts fast |
| `cam` | Camera angle | see below |
| `say` | Who is talking (their mouth moves; everyone else looks at them) | a character's name |
| `line` | What they say | any text |
| `narrate` | What the narrator says over this shot (a voice-over: nobody's mouth moves). Most In This Town lines are this | any text |
| `acts` | What each character does | see below |
| `faces` | Lock a character's expression for the whole shot | any expression |
| `react` | How a listener reacts to the line (timed for you) | any expression |
| `mood` | The feeling of just this shot | same choices as the video's `mood` |
| `cam_fix` | Set to `false` to keep this shot's camera exactly as written | `true` (default) · `false` |
| `place` | Move to another place from this shot on (later shots stay there until one says another place) | a place, like `cafe` |
| `who` | Who is in this scene, if it isn't clear from who talks and who the camera shows | a list of names, like ["max", "mia"] |
| `move` | How the camera moves during the shot | `still` (default) · `push` (slowly in: great under a punchline or a twist) · `pull` (slowly out: reveals the chaos) · `shake` (a short rattle on a loud moment) · `snap` (a fast springy push-in that overshoots a touch: punchlines, reveals) · `whip` (a whip-pan in from the side with a little wind-up). Add a bounce curve with `push:springPlayful` (curves: `smooth`, `springPlayful`, `springSnappy`, `springBouncy`, `springHeavy`, `anticipateOut`, `easeOutBack`) |
| `pops` | Props that spring into the shot at a moment (a plate lands, a phone appears) | see below |
| `transition` | How this shot starts | `cut` (default, and what almost every In This Town Short uses) · `whip` (a fast blurry spin) · `swipe` (a fast blurry slide) · `zoom` (a quick punch in) |
| `sfx` | Extra sound effects on this shot, or `none` for no automatic ones | a sound: one name, a list like ["pop", "ding"], or [{"name": "ding", "at": 0.8}] (seconds into the shot) |

**The camera checks itself.** Before anything is drawn, every shot is checked for: someone standing in front of
the face we need to see, the talker's face turned away (even side-on), someone half out of a two-shot, the camera
inside a tree, wall or person, or something huge right in front of the lens. A shot with a problem gets its camera
turned, raised, moved in or pulled back, the smallest move that fixes it without cutting anyone off.
The preview tells you which shots were moved, and which still need a look.

**Faces happen by themselves.** You don't have to set any faces. The words in `line`, the action and the
`mood` pick them, right on the word that causes them:
- "haha" → laugh · "no way!" → shock · "ugh" → annoyed · "uh oh" → nervous · "behind you" → scared · "this is fine" → dead inside
- **Shouting** (`!` or CAPITALS) makes faces bigger and mouths open wider. "not cute" is understood as annoyed.
- **Listeners react** a moment after the words: a joke makes them laugh, a shout makes them nervous.
- **Actions** have faces too: `cheer` is excited, `facepalm` is annoyed, `scared` is scared.
- The mouth follows the letters it's saying (closed on m/b/p, round on o/oo, teeth on s/t).

Want a face on an exact word? Put it in square brackets in the line: `"No way [shock] you did that"`.
For someone else, add their name: `"That's my homework [mia:smug]"`. Brackets are never spoken or shown.

**Camera angles**

| Name | Shows |
|---|---|
| `wide` | The whole scene |
| `two` | The speaker and who they talk to. `two:max,mia` picks the two |
| `close:max` | Close-up of max's face |
| `medium:max` | max from the waist up |
| `low:max` | Looking up at max (makes them look big) |
| `ots:max:mia` | Over max's shoulder, looking at mia |
| `zoom:max` | Swoops down from the sky straight into a close-up of max (a great first shot) |
| `fly` | Town shot: a drone sweep over the place, people walking and cars driving by |
| `aerial` | Town shot: high above the place, turning slowly |
| `pan` | Town shot: slides sideways along the street |

**Places.** Every story can visit several places. Give a shot `"place": "cafe"` and from there on the video is in
the café, until another shot says another place. Only the people who talk, act or are named by the camera in that
scene are there (add `"who"` to bring someone along who stays quiet). A town shot (`fly`, `aerial`, `pan`) shows the
place itself, so it is perfect for a line like "In this town..." or for jumping to a new place. Places:

| Place | What's there |
|---|---|
| `street` | A sunny suburb street: houses, lawns, trees and a road |
| `downtown` | Shops and tall buildings, wide pavements, benches and parasols |
| `crossing` | A busy crossroads: zebra crossings, traffic lights and cars |
| `cafe` | A cosy café: counter, round tables, chairs and a menu |
| `classroom` | A school classroom: desks, a whiteboard, the teacher's desk and a clock |
| `house` | Inside a house: a living room with a sofa and TV, and a kitchen at the back |

**Sound effects** (for a shot's `sfx`; they are added on their own too, unless the story says `"sfx": "off"`).
Your own: put .wav or .ogg files in `My Drive/BLOX_VID/my_sfx/` and use the file name.

| Sound | What it is for |
|---|---|
| `whoosh` | A soft short whoosh: a cut to a new place |
| `whoosh_fast` | A fast crisp whoosh: whip and swipe transitions |
| `whoosh_big` | Something flying past, falling pitch: a swoop down from the sky |
| `whoosh_air` | A wide breathy whoosh: a town fly-over |
| `pop` | A soft rounded pop: someone popping in, a little surprise |
| `pop_mouth` | A pop made with the lips: a cute or silly beat |
| `boom` | A deep heavy thud with a swell: the punchline, the reveal |
| `boom_big` | A heavy low boom: the biggest moment of the video |
| `impact` | A heavy punch with a crack and a boom: a loud, shaky moment |
| `thud` | A short heavy thud: someone hitting the floor |
| `thud_soft` | A bag dropped on the floor: a slow, sleepy fall |
| `ding` | A desk bell ding: an idea, a correct answer, the end |
| `boing` | A springy boing: a jump, something silly |
| `gasp` | A sharp gasp: shock |
| `scratch` | A record scratch: everything stops, the twist |
| `snore` | Snoring: someone asleep on screen |
| `yawn` | A long tired yawn |
| `squeak` | A squeaky toy: something small and silly |
| `fail` | A falling sad little tune: a fail |
| `win` | A short bright fanfare: a win |
| `riser` | A reversed whoosh swelling up: right before a reveal |
| `laugh` | A small group laughing |
| `cheer` | A crowd cheering |
| `honk` | A car horn |
| `steps` | A few footsteps |

**Actions:** `idle` · `talk` · `wave` · `cheer` · `jump` · `shrug` · `point` · `facepalm` · `think` · `scared` · `walk` · `run` · `sleep` · `faint` · `asleep` · `wake` · `bounce` · `startle`

- `bounce` is a happy reaction hop: a little squat, a springy hop with arms up, a bouncy landing. `startle` jumps
  out of their skin: a jolt up, arms flung out, then a wobbly, shaky settle. Great for reaction shots.

- `sleep` nods off and topples slowly onto their back. `faint` goes stiff and falls flat like a plank. Both stay
  on the floor, eyes shut, in the next shots of the scene (`asleep`), until they talk (they get up first), get
  `wake`, or the story moves to another place. Their close-ups look down at them lying there.

- Walk somewhere: `{"do": "walk", "to": [2, 1]}`
- Then face someone: `{"do": "walk", "to": [2, 1], "then_look_at": "mia"}`
- Bigger moves: add `"energy": 1.4`

**Pops:** a list of props that spring in during the shot, like
`"pops": [{"asset": "kaykit/plate_A", "at": [1, -1], "time": 0.6}]`

| Pop option | What it does |
|---|---|
| `asset` | the prop: a Kenney piece (`commercial/...`), a KayKit piece (`kaykit/...`), a ready-made prop (`prop/NAME`, list below), or your own (`prop/NAME` from `My Drive/BLOX_VID/my_props/NAME.glb`, made with the notebook's step 2c) |
| `at` | where it lands, [left/right, forward/back] from the place's centre |
| `time` | seconds into the shot when it pops (default 0) |
| `scale` | size (for your own `prop/` pieces this is the height in studs) |
| `turn`, `z` | turn in degrees, and height off the ground |
| `ease` | the pop curve: `springBouncy` (default), `springPlayful`, `springSnappy`, `easeOutBack`, ... |
| `keep` | `true` keeps it there for the rest of the video (default: gone after this shot) |

Ready-made props (in `assets/pack_props/`), with a good `scale` for each:
- `prop/backpack` 1.6, `prop/fire_hydrant` 2.4, `prop/fruit_snacks_pouch` 0.9, `prop/game_controller` 0.7
- `prop/gift_box` 1.6, `prop/money_bag` 1.6, `prop/piggy_bank` 1.2, `prop/pizza` 0.22 (about 2.2 across)
- `prop/power_core` 1.4, `prop/trophy` 1.4, `prop/vending_machine` 6.6

A prop of your own with the same name in `my_props` is used instead of the ready-made one.


---

## 4. Small example

```json
{
  "title": "Lost Homework", "size": [1080, 1920], "fps": 30,
  "set": "suburb", "time": "golden",
  "cast": {
    "max": { "skin": "#f2c79b", "top": "hoodie", "shirt": "#3a7bd5",
             "hair": "spiky_mess", "face_style": "glossy", "iris": "#3a8bff",
             "at": [-1.5, 0], "look_at": "mia" },
    "mia": { "skin": "#c98e63", "top": "tee", "shirt": "#ff7aa8", "graphic": "heart",
             "hair": "ponytail", "hair_color": "#2a1a12",
             "at": [1.5, 0], "look_at": "max" }
  },
  "shots": [
    { "dur": 1.8, "cam": "two", "say": "max", "line": "Where's my homework?!",
      "acts": {"max": "shrug"} },
    { "dur": 1.6, "cam": "close:mia", "say": "mia", "line": "The dog ate it. [smug]" }
  ]
}
```

---

## 5. If something looks wrong

| What you see | Try this |
|---|---|
| Someone is cut off at the edge | Move them closer together (`at`), or use `close:` / `ots:` shots |
| A face is hidden, or the camera is in a tree | The camera check fixes this by itself. If the preview says "needs a look", move the people (`at`) or pick another angle |
| The camera moved more than you wanted | Add `"cam_fix": false` to that shot |
| Mouth doesn't move | Add `"say": "name"` to that shot |
| The wrong face shows up | Put the face you want in brackets on that word, e.g. `[sad]`, or lock it with `faces` |
| Mouth runs out of time | The line is too long for `dur`; make the shot longer or split the line |
| Character slides instead of walking | Use `{"do": "walk", "to": [...]}` |
| A shot feels slow | Make it shorter or split it into two angles |
| An error names a camera or expression | Check the spelling against the lists above |
| Video takes very long to make | In Colab choose Runtime → Change runtime type → T4 GPU |

---

## 6. Your own stuff *(coming soon)*

- **Your own hairstyles:** make 7 pictures of a hairstyle (front, back, left, right, top, front from below, back from below), drop them in, and the notebook builds a matching hair for your characters.
- **Your own faces:** ready now, see `FACE_PACKS.md`.
- **Your own assets folder:** add your own hair and clothes.
  Use only assets you have the rights to use.
- **Your own Roblox items:** if you own paid Roblox items you can use them yourself. They can't be shared in this notebook, so the built-in look is a little simpler than what you may see in big channels.

---

*Voices: Kokoro (free, open, Apache 2.0). Characters and code: BLOX_VID (original). Toon faces: made for BLOX_VID, used with permission. Buildings and street pieces: Kenney (kenney.nl), free CC0. Café furniture: KayKit Restaurant Bits by Kay Lousberg (kaylousberg.com), free CC0.*
