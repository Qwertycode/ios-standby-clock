# Local model test: Inkling 2 Mini (UD-Q2_K_XL) vs. this repo's app

Goal: give a local model the same job this repo did (an always-on StandBy-style clock), run its result in Docker next to the reference app, and compare them.

| | URL | How to start it |
|---|---|---|
| Reference (this repo's `index.html`) | http://localhost:8080 | `docker compose up` in this folder |
| Candidate (the local model's output) | http://localhost:8081 | `docker compose up --build` in `candidate/` |

## 1. The model, in short

- Inkling 2 Mini (Thinking Machines, Nov 2026): a looped mixture-of-experts model, about 26 B total parameters and 3.4 B active per token. Text and image in, text out.
- `UD-Q2_K_XL` is about **9.1 GB**. On a 16 GB Mac that's about the largest file that fits with room for context. The 4-bit builds (17 to 18 GB) don't fit.
- It's a reasoning model. There's no on/off switch for thinking: the chat template takes a `reasoning_effort` level (none, minimal, low, medium, high, max). The default is high (0.9). Even "none" still writes some reasoning.
- Known issue: it can get stuck in long reasoning loops, so cap the response length.

## 2. Get the right file

The `.gguf` files at the top of `unsloth/Inkling-2-Mini-GGUF` use Unsloth's own looped-layer layout and need Unsloth's custom llama.cpp build. **LM Studio runs mainline llama.cpp, so use the copy in the repo's `Mainline_Support/` folder.**

1. Update LM Studio, then update its runtime: **Settings → Runtime**, and update both **Metal llama.cpp** and **MLX**. An old runtime gives an "Unknown architecture" error.
2. In LM Studio's **Discover** tab, search `unsloth Inkling-2-Mini` and download `UD-Q2_K_XL`. If it only offers the top-level files and loading fails, download it by hand:
   1. On Hugging Face, open **Files → Mainline_Support** and download `Inkling-2-Mini-UD-Q2_K_XL.gguf_file`.
   2. Rename it to end in `.gguf`.
   3. Move it to `~/.lmstudio/models/unsloth/Inkling-2-Mini-GGUF/`.
3. Don't download or load the `mmproj` (vision) file. This test doesn't need images, and it costs memory.

If the model won't load or the Mac starts swapping heavily, use `UD-IQ2_XXS` (about 8.5 GB) instead. One tester got about 18 tokens/s with it on a 16 GB M4 Mac mini.

## 3. Free up memory before loading

16 GB is tight, so free as much as you can:

- Quit Docker Desktop, browsers with many tabs, Xcode, Slack and similar apps while the model generates. Start Docker only after you've copied the output.
- macOS only lets the GPU use part of the RAM by default. Raising the limit to 12 GB until the next reboot helps a 9 GB model with a 32K context fit fully on the GPU:

  ```bash
  sudo sysctl iogpu.wired_limit_mb=12288
  ```

  To undo it, reboot, or run this:

  ```bash
  sudo sysctl iogpu.wired_limit_mb=0
  ```

## 4. LM Studio settings

Load the model with **Manually choose model load parameters** (or edit them under **My Models → ⚙︎**).

**Load settings**

| Setting | Value | Why |
|---|---|---|
| Context Length | **65536**, or **49152** if that won't load | The app is about 15 to 20K tokens of output, and the model can think for 15K tokens or more before writing any code. 32768 runs out halfway through the HTML. |
| GPU Offload | **Max** (all layers) | A partial offload on 16 GB is much slower. |
| Flash Attention | **On** | Less memory, faster with long contexts. |
| K / V Cache Quantization | **Q8_0** / **Q8_0** | Halves the KV cache size with very little quality loss. |
| Evaluation Batch Size | 512 (the default) | Lower it to 256 only if loading runs out of memory. |
| Keep Model in Memory | On | |
| Try mmap() | On | |

**Sampling** (right sidebar, Chat tab)

| Setting | Value |
|---|---|
| Temperature | **1.0** (Unsloth's and Thinking Machines' recommendation) |
| Top P | **1.0** |
| Top K | **0** (off) |
| Min P | **0.0** |
| Repeat Penalty | **Off / 1.0**. LM Studio's default of 1.1 damages code, which repeats tokens on purpose. |
| Limit Response Length | **Off.** The context length is the cap. |

If the low-bit quant rambles or produces broken code at temperature 1.0, run it once more at **0.6** with Top P **0.95** and compare. Note which temperature you used.

**Reasoning effort: lower it to low.** At the default (high, 0.9) the model can spend most of the context thinking. If LM Studio shows a **Reasoning Effort** control for this model, set it to **Low**. If not, edit the chat template:

1. Open **My Models → Inkling 2 Mini → ⚙︎ → Prompt Template**.
2. In the `emit_thinking_effort` macro, change the fallback `else 0.9` to `else 0.2`:

   ```jinja
   {%- set eff = reasoning_effort if reasoning_effort is defined and reasoning_effort is not none else 0.2 -%}
   ```

   The template then tells the model `Thinking effort level: 0.2` ("low") instead of `0.9` ("high"). `0.0` ("none") cuts thinking further, but even then the model still thinks a little.

**Context Overflow** (in the same settings): **Stop at Limit**. The other policies drop the start of the conversation, which is the spec itself.

**System prompt:** leave it empty. The whole task is in the prompt.

## 5. Run the test

1. Start a **new chat** and paste everything in [`PROMPT.md`](PROMPT.md) below the line.
2. Note the numbers LM Studio shows under the reply: tokens/s, time to first token, total tokens, and wall-clock time. Expect roughly 15 to 30 minutes at 15 to 20 tokens/s.
3. If the reply stops mid-file because it hit the limit, press **Continue** once. Write down that you had to.
4. Save the three files into `candidate/`, exactly as the model wrote them. Don't fix anything by hand, so the comparison stays fair.

### Optional: run it as an agent in opencode

opencode adds its own system prompt and tool definitions to every request. That uses several thousand tokens of the context, and a 2-bit model is weaker at tool calls than at plain chat. So do the chat run above first, and treat this as a second experiment.

1. In LM Studio, put the load and sampling settings from step 4 under **My Models → Inkling 2 Mini → ⚙︎**, so they also apply to requests through the API. If the model still loads, raise the context to **49152**.
2. Load the model, then start the API server: **Developer** tab → **Start Server** (port 1234). Find the model's id:

   ```bash
   curl -s http://localhost:1234/v1/models
   ```

3. Add LM Studio as a provider in `~/.config/opencode/opencode.json`. Replace `MODEL_ID` with the id from the previous step:

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "provider": {
       "lmstudio": {
         "npm": "@ai-sdk/openai-compatible",
         "name": "LM Studio (local)",
         "options": { "baseURL": "http://127.0.0.1:1234/v1" },
         "models": { "MODEL_ID": { "name": "Inkling 2 Mini Q2_K_XL" } }
       }
     }
   }
   ```

4. Run it in the `candidate/` folder, so the files land there. The extra last paragraph tells the agent to write files instead of printing them:

   ```bash
   cd local-model-test/candidate && opencode run -m lmstudio/MODEL_ID "$(tail -n +4 ../PROMPT.md)

   You are running as a coding agent in the target folder. Create the three files in the current directory with your file-writing tool instead of printing them, then stop. Do not run docker."
   ```

   Or start `opencode` in that folder, pick the model with `/models`, and paste the prompt plus that last paragraph.

## 6. Run both apps

Quit LM Studio, or eject the model, first so Docker has memory.

```bash
cd local-model-test && docker compose up -d
```

```bash
cd local-model-test/candidate && docker compose up --build -d
```

- Open http://localhost:8080 (reference) and http://localhost:8081 (candidate) side by side.
- Try them at an iPhone size: DevTools → device toolbar → iPhone, in landscape and portrait.
- To try them on your iPhone, open `http://<your-Mac's-IP>:8081` on the same Wi-Fi. The wake lock and geolocation need HTTPS, so those two won't work over plain HTTP on the phone. Everything else will.

To stop both:

```bash
cd local-model-test && docker compose down && (cd candidate && docker compose down)
```

## 7. Bring it back for the comparison

Do either of these:

- Paste the model's full reply into this chat, along with the LM Studio stats and the settings you used.
- Or commit the `candidate/` folder to this branch.

I'll compare it with the reference using this checklist. You can score it yourself too.

| Area | What to check |
|---|---|
| Runs | `docker compose up --build` works with no edits; no console errors |
| Face 1 | Dial fills the height; 60 ticks; 12 / 3 / 6 / 9; hands correct; date on the 3 side |
| Face 2 | Clock and widget cards; vertical swipe on each half; double-tap swap; portrait stacks them |
| Face 3 | Big HH:MM fills the width; 12h / 24h |
| Hands | Correct angles (check 3:00, 9:30, 12:45); smooth vs. tick works |
| Weather | City search with suggestions; My location; icon and label; °C / °F; offline cache |
| Calendar | Today highlighted; ‹ › months; returns to the current month; week start is correct |
| Night mode | Auto schedule across midnight; everything turns red |
| Burn-in | Pixel shift moves slowly; widget and face rotation |
| Settings | Opens with a tap; all options work; persist after reload |
| Orientation | Forced landscape and portrait rotate the stage correctly |
| Keyboard | All shortcuts from the prompt |
| Polish | Looks like StandBy: proportions, fonts, spacing, no layout jumps |
| Code | Structure, readability, timers cleaned up, no dead code |
| Cost | Tokens, time, Continue presses, manual fixes needed |
