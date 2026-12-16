# 01 · The Immersive Audio Showrunner Playbook

> **Built for Gemini Notebook's Immersive Audio (`BETA`)** — Turn any notes, links, bios, PDFs, lectures, or research papers into broadcast-grade audio shows, audio dramas, live newsrooms, chamber debates, game shows, and scored documentaries in **80 languages**.

---

## Why Immersive Audio Changes Everything

Standard Audio Overviews give you one familiar two-host conversational podcast. **Immersive Audio (`BETA`)** hands you an entire broadcast control room inside **Studio → Audio Overview → Immersive (`BETA`) → Custom**:

- **Original Musical Scoring:** From lo-fi Rhodes jazz and smoky solo muted trumpet to 1980s brass fanfares, chamber cello strings, urgent newsroom stingers, vintage analog sci-fi synths, and Spanish nylon guitar — **or strictly `No music`** for pure acoustic room reverb.
- **Contextual Synced Sound Effects & Soundscapes:** Immersive Audio can place hosts *inside a physical acoustic room* and synchronize live sound effects directly to dialogue (ceramic coffee cups clinking right as a host laughs *"Oh, our cups are here!"*, a ticking quiz countdown + buzzer right before an answer, wooden gavels + hall laughter, street traffic + espresso steam, or starship telemetry chimes + airlock pressure sighs).
- **Complete Format & Cast Freedom:** Break completely out of the two-host podcast mold — solo noir detective monologues, live game shows with studio audiences, breaking news anchors tossing to field correspondents, two-sided historic hall debates, or narrator + archival quote reader pairs.
- **Fast `5 min` Showcases Up to `40 min` Deep Dives Across 80 Languages:** Default to **`5 min`** for rapid generation and effortless sharing via **`⋮ → Download video`**, or scale all the way up to `40 min` across `80` languages with culturally authentic instrumentation and natural native vocal cadence.

---

## The 6 Native Control Levers (Inside `Custom Prompt` → `Try out`)

1. **Music (2):** `Include music` · `No music`
2. **Speed (3):** `Fast` · `Natural` · `Slow`
3. **Voice (7):** `Curious Questioner` · `Field Chronicler` · `Midnight Storyteller` · `Desk Anchor` · `Case Investigator` · `Favorite Professor` · `Skeptical Strategist`
4. **Format (9):** `Concept explainer` · `Straightforward analysis` · `Documentary` · `News briefing` · `Expert interview` · `Two-sided debate` · `Trivia show` · `On-location tour` · `Investigative report`
5. **Hosts (5):** `Solo host` · `Two contrasting hosts` · `Host + expert guest` · `Narrator + quote reader` · `Anchor + correspondents`
6. **Tone (6):** `Warm & conversational` · `Clear & engaging` · `Analytical & measured` · `Calm & authoritative` · `Curious & inquisitive` · `Playful & energetic`

---

## Two Proven Workflows (Tested Empirically in Beta)

### Workflow A · Direct Custom Prompt (Fastest — Under 2 Minutes)
Paste a structured 6-part prompt (under 5,000 characters) directly into **Custom Prompt**:
1. **0:00–0:08 Cold-Open Hook:** Name the opening acoustic cue + instant hook so the very first seconds land hard.
2. **Format & Cast:** Exact format + host count + distinct voice personas.
3. **Acoustic Setting:** The physical room, weather, microphone distance, and background ambience.
4. **Musical Instrumentation & Arc:** Specific real instruments (e.g. *"smoky solo muted trumpet + walking upright bass"*, NOT vague words like *"good music"*) + when music swells or drops out.
5. **Syncable Sound Effect Anchors:** 2–3 concrete acoustic moments tied to show beats (e.g., *"ceramic cup clinks"*, *"countdown clock + buzzer"*, *"wooden gavel + applause"*).
6. **Grounding Rule:** Instruct the show to deliver every real fact and detail from your selected sources naturally inside the format.

### Workflow B · Drop-In `.md` Audio Style Cartridges (Reusable Forever!)
You can attach a standalone **Audio Production Bible (`.md`)** directly into **Sources** alongside your notes, check BOTH your topic source + cartridge source, and paste this crisp 2-line steering prompt into **Custom Prompt**:

```text
Follow the "[Your Cartridge Name]" source strictly as your Audio Production Bible (sonic setting, soundscape, sound effects, cast, musical arc, and pacing). Present ONLY the factual content from my other selected sources through that production style — never mention or explain the production bible or cartridge itself.
```

**Why Cartridges Shine:**
- **Zero prompt leakage:** Verified end-to-end across BOTH full-length Beta test cartridges (verified across multiple full-length genres) — the hosts never mention the cartridge or production bible.
- **Full 4-Act Musical Architecture:** Cartridges let you define Act I → Act II → Act III → Act IV musical dynamics cleanly across any topic you ever drop into a notebook.
- **Shareable & Versionable:** Save your favorite `.md` Audio Cartridges once and reuse them on personal sites, lecture notes, research papers, resumes, book summaries, or onboarding docs forever.

---

## 5 Golden Rules From Empirical Stress Testing

1. **Always Design a `0:00–0:08` Cold-Open Hook:** Open with a signature sonic cue (trumpet note, gavel triple-knock, brass fanfare, felt piano chord) and an immediate hook so exported **`⋮ → Download video`** clips pop from second zero.
2. **Name Concrete Instruments, Never Generic Vibes:** Write *"muted solo jazz trumpet, brushed snare, walking upright bass"* instead of *"jazz music."* Write *"solo felt piano transitioning into bowed cello pulse"* instead of *"cinematic score."*
3. **Design Silence & Dynamic Contrast:** Explicitly instruct brief `1-second` musical breathers or an Act III hush before a big twist — or test **`No music`** with rich acoustic hall reverb + live crowd sound effects for jaw-dropping realism.
4. **Give Every Speaker a Distinct Role & Cadence:** Contrast vocal pacing, perspective, and warmth (e.g., *"energetic quiz announcer + quick-witted contestant"*, *"calm starship archivist + crisp ship computer"*).
5. **Keep Prompts Completely Topic-Agnostic & Grounded:** Never hardcode unrelated example topics into a reusable prompt or cartridge — always point strictly to *"my selected notebook sources."*
