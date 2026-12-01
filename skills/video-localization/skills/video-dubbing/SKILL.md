---
name: video-dubbing
description: Replace a video's original English vocals with Chinese voiceover on an identity timeline — the video keeps its original speed and duration, each cue's Chinese audio is fitted into its original window. Use when the user wants to dub a video into Chinese — mentions 中配 / 配音 / 中文配音 / 换原声, or has a cooked bilingual video and wants a second Chinese-narrated release, or another skill (e.g. video-cooking) hands off "video is done with subtitles, add a Chinese dub."
---

Replace a video's original English vocals with **Chinese voiceover** on an **identity timeline**: the video is never re-timed — every frame keeps its original timestamp and the dubbed release has exactly the raw video's duration. Each cue's synthesized audio is fitted into its own original window (cue start → next cue's start) with a per-cue atempo; faster or slower synthesis both land in the window. The result is a second release — same picture at the same speed, Chinese audio, bilingual ZH+EN subtitles burned in.

This skill does the two creative parts the CLI can't: **translating for dubbing** (complete sentences written to a char budget, not the subtitle fragmentation) and **running the quality gates** (length gate, cold review, ear gate, subtitle review). Deterministic execution (Demucs, IndexTTS2, assembly, retime, ffmpeg) is handled by the [`cook`](https://github.com/ChHsiching/video-cook) CLI's `cook dub` subcommand. All stage scripts live inside the cook package (`stages/dub/`); every invocation below is a `cook` command. `pip install -U video-cook` once upgrades everything.

## When to reach for this skill

You have a video that already has:
- A **raw video file** (`<output-root>/raw/<name>.raw.mp4`) — the original, with English vocals.
- A **bilingual subtitle run** from `video-subtitle` — specifically `transcript/<name>.en.full.srt` (the full-sentence English transcript, merged from whisperX fragments) and `transcript/translations.txt`.

You want a Chinese-dubbed release. If you don't have these yet, run `video-download` then `video-subtitle` first — this skill reads their outputs.

## What you produce

Three products ship: `cooked/<name>.dubbed.mp4` (raw video untouched, Chinese dub, burned bilingual subtitles — duration identical to the raw), `cloud-srt/zh.dub.srt` + `en.dub.srt` (upload subtitles). Everything else is working files under `dubbed/` — the annotated tree below maps every one of them.

The run is not done until Step 6's checks pass.

## Directory layout

This skill adds `dubbed/` (working directory) and writes the final products to `cooked/` and `cloud-srt/`:

```
<output-root>/
├── raw/                            ← from video-download (this skill reads it)
│   └── <name>.raw.mp4
├── transcript/                     ← from video-subtitle (this skill reads + adds)
│   ├── <name>.en.full.srt          ← full-sentence English (the dub script source)
│   ├── translations_dub.txt        ← this skill writes: one Chinese line per cue
│   └── <name>.zh.dub.srt           ← this skill writes
├── cooked/                         ← final videos live here
│   ├── <name>.cooked.bar.mp4       ← from video-subtitle (untouched)
│   └── <name>.dubbed.mp4           ← this skill's product
├── cloud-srt/                      ← upload subtitles live here
│   ├── zh.srt / en.srt             ← from video-subtitle (untouched)
│   └── zh.dub.srt / en.dub.srt     ← this skill's upload subtitles
└── dubbed/                         ← this skill's working directory
    ├── _reference/
    │   └── ref.wav
    └── _full/
        ├── _segments/              ← per-cue IndexTTS2 cache
        ├── dub.wav                 ← the dub on the original clock
        ├── dubbing.srt             ← working file (ZH, pre-shorten)
        ├── dubbing.short.srt       ← working file (ZH, shorten output)
        ├── dubbing.merged.srt      ← working file (ZH, post-shorten; copied to cloud-srt)
        ├── dubbing.en.srt          ← working file (full-sentence EN)
        ├── dubbing.en.short.srt / dubbing.en.merged.srt  ← its shorten+merge-short outputs
        ├── dubbing.bilingual.srt   ← working file (biliteral union; what gets burned)
        ├── dubbing.cooked.ass     ← working file (ass output, copied to burn.ass)
        └── burn.ass                ← the ASS actually burned
```

Rule: **`dubbed/` is the working directory; `cooked/<name>.dubbed.mp4` and `cloud-srt/{zh,en}.dub.srt` are the products.** Never touch `raw/`, `transcript/<name>.zh.srt`, `cooked/<name>.cooked.mp4`, or `cloud-srt/{zh,en}.srt` — those belong to `video-subtitle`. If this skill fails halfway, the bilingual cooked shipment is still complete.

## The pipeline

Two stages after the creative work: **synth** then **assemble**, invoked through cook:

```
cook dub synth    <root> <name> --python <indextts-venv>/Scripts/python.exe
cook dub assemble <root> <name> --python <indextts-venv>/Scripts/python.exe --subs-only   # dub track + subtitles, no encode
cook dub assemble <root> <name> --python <indextts-venv>/Scripts/python.exe --keep-subs   # the encode, after the subtitle review
```

The steps below describe what each stage does internally (so you can verify outputs and diagnose failures); the `cook dub <stage>` commands are how you run them.

### Step 0 — Resolve the environments

There are **two** Python environments in play, and confusing them is the failure mode this step exists to prevent:

- **cook's environment** (system Python or `~/.venvs/video-tools/`) — where the `cook` CLI lives, with whisperX/yt-dlp/torch for the subtitle pipeline.
- **IndexTTS2's environment** (`~/Git/index-tts/.venv`) — a separate venv holding `indextts`, `torch`, `demucs`, and `whisperx` (the dub pipeline adds the last two on top of upstream's lockfile). These deps are heavy and isolated on purpose; do **not** try to install them into cook's environment.

cook runs each dub stage as a subprocess under the IndexTTS2 venv via `--python`, so `from indextts import ...` resolves there. **The subprocess stages — `separate`, `synth`, `assemble`, `full`, `retime` — take `--python <indextts-venv>/Scripts/python.exe`**. `scan-reference` takes it optionally, because its whisper and embedding dependencies are installed in that venv. Resolve the venv path once (default `~/Git/index-tts/.venv`) and reuse it for the whole run. Every other `cook dub` command runs in cook's own interpreter with no `--python`. The whisperx install that Step 0a already guarantees includes faster-whisper for the commands that need it.

**0a. Probe both environments are reachable:**

```
<cook-venv>/Scripts/cook doctor                                    # whisperX/yt-dlp/ffmpeg
<indextts-venv>/Scripts/python -c "from indextts.infer_v2_5 import IndexTTS2; import demucs, whisperx; print('ok')"   # indextts (v2.5) + demucs + whisperx
```

**0b. Single-thread constraint.** IndexTTS2 must run single-threaded (`OMP_NUM_THREADS=1`), or it produces garbage audio. cook sets this internally before importing torch, so you don't need to export it yourself.

Done when cook's doctor reports whisperX/yt-dlp/ffmpeg installed, the IndexTTS2 venv imports `indextts` (v2.5) + `demucs` + `whisperx`, and you know the absolute path to `<indextts-venv>/Scripts/python.exe` to pass as `--python`.

### Step 1 — Separate vocals from the raw video

The original audio is one mixed track (vocals + BGM + SFX). Demucs splits it so we can extract a clean reference and check for BGM later.

```
cook dub separate <output-root> <name> [--model htdemucs] --python <indextts-venv>/Scripts/python.exe
```

Demucs lives in the IndexTTS2 venv, so `--python` points there. Use `htdemucs` (single model, ~3GB RAM), not `htdemucs_ft` (bag of 4 models, ~20GB RAM — OOMs on 32GB machines). Quality is slightly lower but adequate for reference extraction.

In foreground mode (default), cook moves the separated stems to `dubbed/vocals.wav` + `dubbed/no_vocals.wav` automatically; in `--detach` mode you move them yourself after the done marker appears.

Done when `dubbed/vocals.wav` AND `dubbed/no_vocals.wav` both exist with duration matching raw ±0.5s.

### Step 2 — Extract the reference clip

IndexTTS2 needs a **14-30 second** clean clip of the original speaker — it reads at most the first 15s, so a full-cap window beats a short one. IndexTTS2 clones **prosody, not just timbre**: the window's delivery pace becomes the whole dub's delivery pace. The default picker takes the longest continuous speech, which tends to select the slowest, most deliberate passage — often wrong. Prefer the scanner:

```bash
cook dub scan-reference <output-root> <name> \
    [--full-band] [--python <indextts-venv>/Scripts/python.exe]
```

It ranks fixed 15s windows by syllable rate (density- and pause-filtered) and cuts the top 3 candidates (plus full-band 48k copies with `--full-band`). Density is only half the story — IndexTTS2 clones the window's prosody too, so rank candidates by **liveliness** as well: pyin F0 std and semitone range per window (a flat window dubs flat; use `librosa.pyin`, NOT `detect_pitch_frequency`, which reports voicing on silence). But liveliness is a ranking input, not the target: **the window's emotion clones to every line that speaker gets** — a peak-excitement window (banter, laughter) dubs the entire role as laughing (shipped once, rejected on the spot). Pick candidate windows from the register the speaker mostly holds (a calm interview question beats the joke segment for an interviewer), letting liveliness rank within that register. **Reuse ruling: a previous run's reference is the fallback, not the default.** Scan THIS run's audio and audition its candidates every time; a prior winner may be reused only when this-run candidates lose the user's ear. Recording conditions and separation quality shift per episode, and a stale winner ships a degraded voice nobody auditioned. Authenticate any legacy reference file before reusing it: a reprocessed derivative keeps its speaker embedding and pitch statistics but loses waveform correlation, so correlation near zero does NOT mean "different speaker" — score it against an anchor clip with `cook dub scan-reference --score <file> --anchor <anchor.wav>` (same-speaker real audio lands near 0.94; synthesized takes 0.66-0.76 is the normal band) and compare pyin stats. Either way: **the user's ear picks the reference, always** — synthesize the pilot sentences once per candidate (Step 3a), prescreen each take with a small-model ASR round-trip (dropped words flag garble; traditional-Chinese output flags an accent the window bleeds into the take), score with `cook dub scan-reference --score`, then hand the loudness-matched wavs to the user **stating the cloning consequence**: they are choosing delivery and emotion, not just timbre.

Done when `dubbed/_reference/ref.wav` exists, is 14-30s, and has no silence gap > 0.3s (`ffmpeg -af silencedetect`).

### Step 3 — Translate for dubbing (the agent does this)

**Rate-lock order (hard: translation written before the rate is a draft,
not a script).** The locked sequence is:

1. Ear gate locks BOTH speakers' final reference clips (Step 2/3a).
2. `cook dub measure-rate --write dubbed/_reference/rate.json` on the
   WINNING pilot takes, per speaker when speakers.txt exists. The sidecar
   carries the provenance: rates, duration_factor, ref md5s.
3. Translate to budget (below), against the sidecar's rates.
4. `cook dub gate <output_root> <name> --rate-file dubbed/_reference/rate.json`.
   The gate computes each cue's budget from the transcript windows and
   the sidecar rates, shaves the breathing reserve, and checks every line
   and the coverage total. A typed `--rate` needs `--rate-override`.
5. Only now synthesize (Step 4).

A translation drafted before step 2 must be re-gated against the measured
rates, and re-written wherever the measured budget says so. An assumed
rate passes every line check and still dubs to dead air.

This is where dubbing diverges from subtitles. **Do not use `translations.txt`** (the subtitle translation) — it follows whisperX's fragment cuts, which split sentences. Dubbing needs **complete sentences** so the Chinese flows naturally when spoken.

**Coverage audit — before trusting the transcript.** The transcript is the ceiling of the dub: speech whisperX never captured (music-masked soundbites, montage voiceovers under title stings) has no cue, no translation, and no take — it ships as silence. A 19-second montage over the intro music shipped as a blank window in three delivery rounds before anyone diffed audio against transcript. Run the audit before translating:

```bash
cook dub audit-coverage <output-root> <name>
```

It ASRs the source audio (separated vocals first, raw track too) and reports every speech segment no transcript cue covers (exit 1 names the gaps). Resolve every gap first: real dropped speech splices into `en.full.srt` as new cues at its real timestamps — updating `translations_dub.txt` line count and any speaker map in the same edit — while non-speech detections (credits tails, audience noise) are dismissed as false positives. Then translate. When the user later reports a silent stretch in a dubbed video, this audit is the first move, ahead of pacing fixes or bed mixing: establish what the original says there before adjusting anything.

Read `<output-root>/transcript/<name>.en.full.srt` (the full-sentence English transcript). Translate each cue yourself, writing to `transcript/translations_dub.txt` — **one Chinese line per English cue, line N = cue N**.

**The char budget rule — the core of dub translation.** Each cue's budget is `window seconds × normal speech rate`, fixed **before** you write: the window is cue start to the next cue's start (window + following pause), the rate is **measured, never assumed** — `cook dub measure-rate --write` on the pilot takes the user picked (procedure: Step 3a; the gate consumes the sidecar via `--rate-file`). The gate's budget shaves a breathing reserve (`--breath`) so a fully-filled budget still leaves an audible gap before the next cue. Defaults are calibration starting points, tune per voice (`cook dub gate --help`). An assumed rate passes every gate and dubs to seconds of dead air: a 45-min lecture budgeted at an assumed 5.0 chars/s against a real 6.93 left 83 cues with >2.5s of silence and cost an 82-cue re-synthesis. The rate is **per length band, not one global number** — synthesis runs slower on short lines and faster on chunked long cues, so a single mid-band rate over-fills the slow short band (audible compression) and under-fills the fast long band (tail silences that read as rushed-then-waiting); the measured band rates live in **[REFERENCE.md → "Rate recalibration"](REFERENCE.md)**. A draft written before the reference is picked is **provisional**: write the natural translation and leave budget fitting for after the measured rate exists (one run budget-fitted its draft to a borrowed rate, re-fitted twice more under two measured rates, and landed within one percent of its untouched first draft). Write **to the budget**: slightly over is fine, notably under is not — a short take now keeps its natural pace and leaves a breathing pause, so under-budget text means dead air and over-budget text means audible compression. **Recalibrate on any reference or duration-factor change** — the moment a different candidate wins the ear gate, the old rate is retired: re-run `cook dub measure-rate --write` on the new winner's takes and re-gate with `--rate-file` before any further gate call. A budget calibrated to a retired reference survives every gate and still dubs to dead air. Synthesize a stratified probe (5-10 typical cues per speaker across length bands) and re-check the script against windows at the measured rates — procedure in **[REFERENCE.md → "Rate recalibration"](REFERENCE.md)**. How to fill a budget legitimately (and what "filling" is *not* allowed to invent): **[REFERENCE.md → "Filling the char budget"](REFERENCE.md)**.

**Translation principles** (beyond the budget):

- **Translate complete thoughts, not fragments.** The English is already full sentences; your Chinese cue is one complete thought.
- **Keep technical terms in English where Chinese devs do** — spec, plan, prototype, agent, token, skill, session, branch, route, etc. See **[REFERENCE.md → "Term retention list"](REFERENCE.md)**.
- **Keep English for anything shown on screen** — UI labels, code, URLs, filenames. Examples in **[REFERENCE.md → "Term retention list"](REFERENCE.md)**.
- **Translate concepts that have standard Chinese names** when they aren't shown on screen — the worked examples live in the term-retention list.
- **Line count must equal cue count.** The sanctioned way to change counts is Step 3a's `cook dub merge`: `--plan`, or `--group` with `--expect`. It rewrites both files together.

Then generate the pre-assembly SRT (timestamps inherited from `en.full.srt`):

```bash
cook dub make-srt <output-root> <name>
```

**Self-review — two passes, before the mechanical gate:** read every line aloud in your head as a spoken sentence (does it sound like something a person would say?); then scan the term list below against every line (anything on-screen stays English, standard concepts go Chinese). These are you checking your own work; the subagent review below is the cold read.

**Length gate — mechanical** (pure arithmetic, takes a second):

```bash
cook dub gate <output-root> <name> --rate <measured chars/s>
```

It cross-checks every line against its cue window three ways: **short lines** (≤8 syllables — IndexTTS2's narration-pace trap, rewrite fuller or let Step 3a merge), **budget misses** (estimated speech far over its window — text must be cut back — or far under — the window gets dead air, fill it), and the **coverage total** (Σ estimated speech / Σ windows — a uniformly thin translation passes every line check and still dubs to long silences; healthy 90-105%). `--rate` is **required** (the measured value; `--self-measure` re-derives it from existing takes). Exit 1 lists the lines and the coverage verdict; rewrite and rerun until it passes. An over-budget line is fixed by rewriting shorter or folding into its neighbour with `cook dub merge` — never by leaving it to be atempo-compressed.

**Synth input and display text diverge on purpose in two places.** Apply each in `translations_dub.txt` before synth. After synth, before assemble, restore the display text and re-run `cook dub make-srt`.

- **Acronyms the viewer hears letter by letter**: write them with a space between the letters (`P H P`). IndexTTS2 reads "PHP" as a word. That mispronunciation shipped once. The user caught it by ear. The agent re-synthesized 7 cues.
- **A sentence that opens on one short syllable right after a full stop** opens on a comma in the synth input. IndexTTS2 drops that syllable. It dropped the 对 at the start of "这一点毫无疑问。对，我想就这些了" in every take.

**Quality gate — fan-out subagent review (mandatory, before synth).** The ear gate and this review are the only gates before hours of synthesis. Fan out a subagent with read access to both `<name>.en.full.srt` and `translations_dub.txt`, and ask it to check, for every cue:

1. **Translation accuracy** — does the Chinese faithfully convey the English? No dropped clauses, no added content (nothing the English doesn't say), no mistranslations.
2. **Proper-noun spelling** — names (people, products, companies) exactly as the source uses them. "Claude" not "克劳德", "IndexTTS" not "索引TTS", unless a standard Chinese name genuinely exists.
3. **TTS readability** — will IndexTTS2 pronounce this naturally? No awkward character sequences, no orphaned punctuation, numbers written the way they should be spoken, and both synth-input divergences above applied where they are relevant.

**Read every line of both files; do not pattern-match against known-error shapes.** The subagent's completion criterion: it has read every cue pair end-to-end and either confirms each is correct or lists the specific cue indices that need fixing. Fix anything it flags, then re-run the gate on the changed lines only.

**The running agent's own verdicts are claims.** Before the synth go, a fresh subagent re-derives them: re-runs the gate and measure-rate commands, recounts lines against cues, and re-checks file-level claims against the artifacts themselves (one run's "no silence gap over 0.3s" claim fell to the auditor's silencedetect; the same audit caught a dozen script defects the running agent had passed).

Done when `translations_dub.txt` has the same line count as `en.full.srt` cues, `<name>.zh.dub.srt` exists, the length gate passes (including coverage), both self-review passes pass, the fan-out subagent review has confirmed every cue, **and** a fresh subagent has re-derived the gate evidence.

### Step 3a — Pace the script and win the ear gate

IndexTTS2 renders standalone short lines (≤8 ZH syllables) at narration pace, regardless of the reference clip (the length gate's **short-line trap**). Banter-heavy talks are full of such lines. Handle them BEFORE synth: **write fuller sentences while translating** ("这一段是真的太熬人了" not "太熬人了"), then run `cook dub merge <output-root> <name> --plan` to merge what remains short into 9-24-syllable units. It backs up the originals as `*.v1` and pre-populates the synth cache. When `dubbed/_reference/speakers.txt` exists, `merge --plan` never puts two speakers in one group, so every group keeps one reference clip. It also rewrites the map to the merged cue count. Re-run `cook dub make-srt` after merging.

**The length band.** Lines just above the trap swing take to take: give lines under ~15 chars budget headroom or let merging absorb them (Step 4's `verify-takes` catches the ones that still overrun). At the long end, single takes of roughly 60+ chars speed up and flatten, and the synth stage chunks those automatically (Step 4). Cue length has a healthy band of roughly 10-60 chars: merge short lines up, let long ones be chunked down, write inside the band when the window allows.

**Manual merges.** To fold a line into its neighbour by hand, use `cook dub merge <output-root> <name> --group "a,b" --expect "substring of the group's first ZH line"`. It edits `en.full.srt` and `translations_dub.txt` together under pairing invariants. `--expect` pins the address. Every merge renumbers the file. A group computed against the old numbering is legal but wrong, and one shipped exactly that way. A one-sided hand merge once misaligned 8 cues by a full sentence and no text gate caught it. A manual merge also leaves `dubbed/_reference/speakers.txt` at the old count. On a multi-speaker run, rewrite the map to the new cue count in the same edit. Synth ignores a map whose count no longer matches and voices the whole video with the default reference.

**Ear gate — two tiers.** Synthesis costs ~3.5 min per cue and nothing downstream hears audio — the only gate before that spend is the user's ear.
**Pilot gate (raw takes — picks voice and pace):** a temp output-root holding a 3-line `en.full.srt` + `translations_dub.txt` (a short interjection, a mid sentence, a long one — the same tiers the real script has), the candidate `ref.wav` in `dubbed/_reference/`, then `cook dub synth` on it (~10 min). Hand the loudness-matched wavs to the user and get an explicit OK on voice AND pace. The pilot doubles as the rate measurement for Step 3's budget: once the user picks a voice, run `cook dub measure-rate` on the winning pilot takes and feed that number to every `cook dub gate` call — one pilot, two jobs. Delivery pace is also tunable globally via the `DUB_DURATION_FACTOR` env (IndexTTS2 `duration_factor`; ~0.85 is a brisk pace, 1.0 neutral) — set it before synth; same value must have been behind any rate the budget used.
**Delivery gate (assembled product — the final say):** raw takes are not what ships — the fit pass, the loudness bed, and the encode all sit between a pilot and the video, and a round of raw-take approvals once shipped a video rejected on the spot as robotic. Before declaring the dub done, cut the ear-check samples **from the assembled `cooked/<name>.dubbed.mp4` itself**, and include the longest cue you have — long-take collapse and assembly artifacts only show up there.

Done when `*.v1` backups exist (when merging ran), line count equals cue count post-merge, `<name>.zh.dub.srt` is regenerated, `dubbed/_reference/speakers.txt` carries one label per cue on a multi-speaker run, and the ear gate has an explicit user OK on voice AND pace.

### Step 4 — Synthesize the Chinese dub (the slow step)

**Use `cook dub synth`; do not hand-roll worker scripts.** It already
ships everything a run-local worker reinvents (see the flags below).
Every adapted copy is a fork this document's fixes never reach.

```
cook dub synth <output-root> <name> --python <indextts-venv>/Scripts/python.exe \
    [--workers N --stagger S]
```

`--workers N` runs N-1 band workers alongside the ascending supervisor (each descends its band; `--stagger S` seconds spaces their model loads — N simultaneous IndexTTS2 loads spike disk IO and memory, the user's standing constraint). **Size N by free RAM: each worker is a full model process at ~8 GB (one observed incident's figure)** — `workers = min(requested, (free_ram_gb - 4) / 8)` keeps headroom; on a 32 GB machine already running the editor's tooling, 2 workers leaves comfortable headroom and 3 only fits a quiet machine (an oversized pool once pinned free RAM to 0.4 GB and the user had to ask for the workers back). Each process (supervisor or band worker) loads IndexTTS2 once and synthesizes single-threaded (Step 0b; **[REFERENCE.md → "The single-thread constraint"](REFERENCE.md)** — the constraint is per-process, not global). Cues over ~60 chars are automatically split at sentence punctuation into ≤70-char chunks, synthesized separately, and concatenated (the long-line collapse guard; chunk cache in `dubbed/_full/_chunkcache/`) — a 158-char single take measured 10.3 chars/s against the 5.7 its window was budgeted for. Output is `dubbed/_full/_segments/sent_NNNN.wav`, cached by cue index — the cache is **NOT text-aware**: a cue whose text (or reference) changed re-synthesizes only after `cook dub synth <output-root> <name> --resynth N` drops it and makes it again. The cache is also **index-keyed, not content-keyed**: inserting or removing cues mid-file shifts every later index onto the wrong take — splice new cues only at the end, or renumber the cache files to match (descending renames).

**After synth, before assemble.** Two steps run on the real takes. The length gate plans from characters, so a take's real length is known only after synth. The assembler compresses any take that overruns and reports nothing when the compression factor is below 1.5.

- `cook dub loudness-match <output-root> <name>` pulls every cue to the -18.7 LUFS anchor with -1.5 dBFS peak protection. The assembler's global loudnorm lands the track, not the voices. Two clone references can sit 25 dB apart, and only per-cue matching closes that spread. Skipping it is how one speaker ends up a whisper.
- `cook dub verify-takes <output-root> <name>` checks the takes two ways. Its `fit` block measures every cached take against its real window, which runs from the cue start to the next cue's start, and names the takes the assembler would compress by more than `--max-factor`. Its `low` block transcribes each take back and names the takes whose text drifted from the script line.
- Re-synthesize an over-long or drifted cue with `cook dub synth <output-root> <name> --resynth N…`. That command drops its cached take and chunks and makes it again, because synth skips any cue whose take exists. Then run `cook dub loudness-match` again. It skips cues already at the anchor. Then run `verify-takes --cues N…` on those cues alone. The `fit` block's `compressed` list also shows the milder overruns. Add those cues to the ear-check samples you hand the user.

**Cost is per CUE, not per minute of video** (~3.5 min/cue regardless of length; 240 cues ≈ 14h). Quote the user `cues × 3.5 min` before starting. The synth log's completion line is `Stage 1 DONE: <n> cues synthesized`.

**A dense reference clip under-rates long lines.** When most of one speaker's long takes come out shorter than the time that speaker spent on the same lines, synth is rushing the long lines. At the locked pace they run 10-20% faster than the band rates predicted. Synthesize those lines a second time at `DUB_DURATION_FACTOR` 1.0 and keep, per line, the take that matches the original speaking time. The procedure is in **[REFERENCE.md → "Dense reference clips under-rate long lines"](REFERENCE.md)**. It covers the loudness-match that follows the picks.

Done when `cook dub loudness-match` has run after the last synth, any cue given a synth-input form in Step 3 has its display text back in `translations_dub.txt`, and `cook dub verify-takes <output-root> <name>` exits 0. It also fails on a missing or truncated take (1000 bytes or fewer).

### Step 5 — Assemble on the identity timeline

```
cook dub assemble <output-root> <name> --python <indextts-venv>/Scripts/python.exe --subs-only
# the encode, once the subtitle review has passed:
cook dub assemble <output-root> <name> --python <indextts-venv>/Scripts/python.exe --keep-subs
```

One command, seven moves (each logged with its step letter). The seventh is **retime**, on by default since cook's 2026-10 reflux. `--subs-only` stops after move 2e, with `dub.wav`, the subtitle files and the upload copies on disk, and burns nothing. `cook dub full` runs synth and the encode back to back. It skips the subtitle review, so do not use it:

- **Retime — subtitles follow the voice, not the window.** After the biliteral union and before the ASS build, `cook dub retime` runs in-process: word timestamps from the clean per-cue VO pads place each display cue at its spoken moment, with exact end-to-next-start handover (a 20ms gap blanks a frame at 30fps — the visible blink). Timing sources and mechanics: **[REFERENCE.md → "Retime timing sources"](REFERENCE.md)**. JSON reports `retime: applied|degraded|skipped`; `--no-retime` reverts to the proportional spread (long cues drift seconds late).

- **Fit pass — automatic, compress only, never stretch.** Synthesis edge-trims every take at publish (true silence below -45dB, 80ms margins), so the fit pass measures durations without the pad silence. A take that still runs past its window (cue start → next cue's start) is atempo'd down to fit. A residual beyond the atempo cap is hard-cut to the window end with a 30ms fade, the broadcast-ducking shape (the cue is over budget and buried under the next speaker), and logged `CUT idx N`. Audio shorter than its window keeps its natural pace and the window gets a breathing pause (2b pads the tail with silence). Time-stretching short audio to fill a window is forbidden — slowed TTS reads as robotic, and stretch-to-fill shipped and was rejected three runs running before this rule landed. A compression factor over 1.5 logs a **budget-miss warning naming the cue** — the fix is editing that sentence and re-synthesizing that cue — never re-timing the video instead (why: **[REFERENCE.md → "The retired re-timing path"](REFERENCE.md)**).
- **Place** — cues at their original starts, silence in between; the placement invariant is enforced inside the loop: a take overrunning past the next cue's start fails the assemble instead of silently starting the next cue late (that exact defect shipped 46 late cues in 0.9.0). `dub.wav` comes out exactly the raw duration (asserted; the stage aborts rather than emit a different-length track).
- **Subtitles on the original clock** — ZH windows span the audio (cue start → max(cue end, audio end)); EN full sentences likewise; then the same shorten → merge-short → biliteral → ass pipeline as the bilingual release. The union's repetition is role-swapped: **EN repeats across consecutive ZH cues by design** — the mirror of the bilingual release, where ZH repeats across EN fragments.
- **Upload subtitles** — the merged ZH + EN SRTs copy to `cloud-srt/zh.dub.srt` + `en.dub.srt`.
- **Geometry** — the ASS coordinate system adapts to the frame: `PlayResX = W × 1080 / H`, real bar = `220 × H / 1080` px, so the bar starts exactly at the video's bottom edge with uniform glyph scaling on any frame size.
- **Encode** — the raw video stream untouched (identity), pad + burn, dub (+ `no_vocals` bed at -18dB **only when it really carries signal**, mean > -50dB), loudnorm to -18 LUFS. The dub track is normalized to house level, **not** matched to the source master — a quiet source (screencast mics are often -30s LUFS) must not drag the dub down to a whisper.

`--keep-subs` skips subtitle regeneration and reuses the on-disk files. It is the encode step after `--subs-only`, and the recovery path after a hand edit; the ASS is still rebuilt from the on-disk bilingual SRT. The mirror rule: **a plain assemble regenerates every subtitle file from scratch and wipes hand edits**. Any product-layer patch applied after a previous assemble (a split-word fix in the union, an EN-in-ZH-slot repair) is gone the moment a plain assemble runs — after it, re-apply the patch to the regenerated files, then run `--keep-subs` to burn with the fixes. The synth cache is safe by construction (the fit pass writes its atempo products to a per-run `_segments_fitted/` sidecar; `_segments/` is read-only to assemble), but it is **index-keyed, not content-keyed** — see Step 4 before renumbering cues.

**Review the dub subtitles before the encode.** Once `--subs-only` has run and `cook verify-shipment <output-root> <name> --stage dub --text-only` exits 0, fan out a subagent to read `dubbed/_full/dubbing.bilingual.srt` and `dubbed/_full/burn.ass` end to end. The text check proves that the dub script's text is intact after shorten, merge-short and the union, that each cue reads Chinese first and English second, and that the ASS carries the SRT. A whole subtitle line once went missing while every file check passed. Fix a named issue where it originates. If the issue is in `translations_dub.txt`, edit that file, run `cook dub make-srt` and run `--subs-only` again. If the issue is in the union product, edit that file by hand. Then run the check again and the review again.

**Subtitle review — fan-out subagent (mandatory, before the encode).** What gets burned is the biliteral union. Both languages ship as upload subtitles, so errors here are the most visible kind. Fan out a subagent reading `dubbed/_full/dubbing.bilingual.srt` end-to-end (every cue), checking:

1. **Split words** — a Chinese word or English term broken across two cues by `shorten` (each cue must read as a complete, self-contained thought).
2. **Adjacent duplicates** — the defect is a cue whose ZH **and** EN are both verbatim identical to the previous cue; one language repeating across the other's breakpoints is the union's design.
3. **EN text in the ZH slot** — when the ZH stream has a gap window, the union can backfill the ZH line with the EN text (a known union defect). Fix it **in the union product**: edit that line in `dubbing.bilingual.srt` (continue the previous ZH line across the window). `--keep-subs` rebuilds the ASS from the fixed SRT before the encode. Rerunning `biliteral` recreates the same defect — the generator, not the input, is wrong.
4. **Lost tails** — `shorten`'s long-cue splitting can silently drop a cue's tail fragment (the window goes bilingual-blank mid-sentence). Check the union's long ZH cues against `translations_dub.txt`: every source line's ending survives in the burned stream.

**Encode.** `cook dub assemble <output-root> <name> --python <indextts-venv>/Scripts/python.exe --keep-subs` burns the reviewed files. Done when `cook verify-shipment <output-root> <name> --stage dub --content` exits 0. The command fails on a missing or mis-timed dubbed video (identity violated = error, not a variant), on a picture area that differs from the raw, on a bar strip that renders wrong, and on a subtitle file that changed after the burn. Nobody reads frames: the content was reviewed before the encode.

### Step 6 — Verify

```
cook dub verify <output-root> <name> --placement
```

It checks the dub shipment's files and durations, including the reference clips synth used. With `--placement` it also measures, on the dub track, the time from each cue's start to its first speech. A cue fails if its speech starts more than 0.35 s after the cue or if the cue stays silent. A failed cue is a placement defect. Re-run `cook dub assemble` with the log visible, and check those cues again with `--cues N…` before reporting.
Then report to the user: the absolute path of `<name>.dubbed.mp4`, the reference clip used, and the cue count. Done when `cook dub verify --placement` exits 0 and the report has been given to the user.

## Reference

Details pushed out of this file because they're consulted on demand:

- **[REFERENCE.md](REFERENCE.md)** — the **char-budget filling rules** (what expansion material is legitimate, and the invented-content ban), the full **term-retention list**, IndexTTS2 install (single-thread constraint, the garbage-audio bug), the **v2.5 API differences** (silent garbage via `infer_v2`, `use_bf16`/`use_qwen_emo`, required `lang`), Demucs raw commands, **window-level bed dropout** (Demucs misroutes title stings into vocals; the additive-mix repair), the IndexTTS2 vs VoxCPM2 comparison, and the **retired re-timing path** (why per-segment video retiming was abandoned — archived in `deprecated/`), **rate recalibration** when the reference or duration factor changes, the **IndexTTS2 sampling knobs** (`use_random` is a no-op in pure clone), **reference authentication** (derivatives fool waveform correlation), and **editing the burned bilingual SRT** (replace-all traps, block-based cross-cue edits).
