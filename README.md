# BLOX_VID (free)

Make blocky, Roblox-style story videos for free on a Google Colab GPU. It works from a phone.

**[▶ Open the notebook in Colab](https://colab.research.google.com/github/cheever-aiinfluencer/blox-vid-free/blob/main/BLOX_VID.ipynb)**

> This is a rough project that's still growing. Some things will look off or break. When they do, step 9 in the
> notebook packs up what's needed to work out why.

## What you need
- A Google account. The notebook saves your videos to your own Google Drive.
- About 35 minutes for a 40-second video. Keep the page open while it runs.
- A little patience with the free GPU: Google limits how long free accounts can use one, and the limit changes. If it says no
  GPU is available, try again later.

## How to use it
1. Open the notebook with the link above. Colab warns that Google didn't write it: tap **Run anyway**.
2. Check that **Runtime → Change runtime type** says **T4 GPU**.
3. Run steps **1 → 4 → 5 → 6 → 7 → 8**, one at a time. Everything marked *optional* can wait.

If Colab disconnects, run **1 → 4 → 7 → 8** with the same choices. It carries on from the last piece it saved.

## Three ways to get a story
- **Use a ready-made one:** pick `m1_demo.json` (a short demo) or `not_it.json` (77 seconds, so it takes about twice as long) in step 4.
- **Use your own .json:** put it in `My Drive/BLOX_VID/stories/`, then type its name in step 4.
- **Build one with Gemini:** answer the questions in step 3. No Gemini? The notebook has a prompt to paste into any AI chat.

## Use your own AI
Works with AI agents like Claude Code, Codex or Gemini CLI, and with AI chats that can open links. Give it this line with
your idea at the end:

```
Read https://raw.githubusercontent.com/cheever-aiinfluencer/blox-vid-free/main/AGENTS.md and make me a BLOX_VID story about
```

It writes the story and tells you where to put it. If your AI can't open links, paste in the text of
[AGENTS.md](AGENTS.md) instead. To write a story by hand, every option is in [STORY_OPTIONS.md](STORY_OPTIONS.md).

## Credits
- Town and road models by [Kenney](https://kenney.nl) (CC0)
- Restaurant models by [KayKit](https://kaylousberg.com) (CC0)
- Voices by [Kokoro](https://github.com/thewh1teagle/kokoro-onnx), rendering by [Blender](https://www.blender.org)

BLOX_VID isn't made by or connected to Roblox or Google.
