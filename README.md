# Slanguage

[![CI](https://github.com/VuMadeIt/slanguage/actions/workflows/ci.yml/badge.svg)](https://github.com/VuMadeIt/slanguage/actions/workflows/ci.yml)

**A galaxy of slang.** Travel planet to planet learning how internet slang actually works — through branching video stories where the wrong word has consequences.

Think Duolingo meets Urban Dictionary meets Telltale, wrapped in a playful space theme: each planet is a dialect world (hallway slang, workplace tone, dating chat…), and you land on one to learn by _being in the room_.

![The planet map, and the opening screen of the First Bell story](docs/screens.jpg)

## The problem

Slang is hard to learn from a word list. What matters is who says it, when, and what happens if you get it wrong. Slanguage puts you in the room and lets the wrong word cost you something.

**Built with** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand, Zod, the Claude API and ElevenLabs.

This repo is a **demoable v1 prototype**: mobile-first web app, space-themed UI, crude cutout visuals in the spirit of South Park, one fully authored school scenario with Higgsfield + ElevenLabs generation specs, stub screens for the rest.

---

## Quick start

```bash
npm install
cp .env.example .env.local   # optional — defaults work out of the box
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

**Try the core loop:** Galaxy → **Touch down** on _First Bell_ (or Planets → Scholaris). Make choices, hunt endings, watch aura points swing.

Other commands:

```bash
npm run build
npm run lint
npm run format
npm run scenarios:check                              # graph + dialogue-timing lint
npm run generate:assets                              # dry-run the video/audio worklist
npm run voices:check                                 # validate key, model + every cast voice
npm run voices:design                                # preview original persona designs
npm run voices:design -- --run                       # create them + update .env.local
npm run generate:assets -- --run                     # call Higgsfield + ElevenLabs
npm run generate:assets -- --run --scenario first-day-of-class
npm run preview:art                                  # render scene art to .preview/*.png
npm run preview:art -- lunch-table ending-table      # …or specific nodes
```

---

## The vibe

- **Deep space UI** — void indigo, plasma cyan, nova violet, nebula magenta
- **Starfield + bobbing planets** — each dialect is a world you travel to
- **Nav labels** — Galaxy / Planets / Comms / Logbook / Cadet
- **Aura points** — playful score for how a choice lands
- **Freshness tags** — every slang term is `trending` / `classic` / `fading`
- **Cutout animation** — construction-paper kids with jerky two-frame bobbing; each beat draws the room it is actually in

### Planets (content packs)

| Planet          | Dialect          | Status                     |
| --------------- | ---------------- | -------------------------- |
| **Scholaris**   | Hallway Standard | Live — _First Bell_        |
| **Clout Prime** | Camera-Facing    | Live — _Kanye in the Wild_ |
| Cubicle IX      | Workplace Casual | Coming soon                |
| Situationship   | Dry-Text Dialect | Coming soon                |
| Irie            | Patois Basics    | Coming soon                |

---

## Sample scenario: _First Bell_

`src/data/scenarios/first-day-of-class.ts` — immigrant student, one full day at a US high school, bus stop to last bell.

- **26 nodes**, **8 decisions deep**, **6 endings** (table / almost / glazer / NPC / solo / big yikes)
- Five acts: arrival → homeroom → lunch → afternoon → last bell. ~3m20s of clip time on the longest path
- Teaches hallway essentials: _bet, no cap, lowkey, bruh, vibe check, bussin', mid, fanum tax, cook, glaze, sigma, NPC, big yikes…_
- Failure is about using _more_ slang than the moment asked for — fluency ≠ volume

`npm run scenarios:check` is the authoring net: it walks every branch for dangling
pointers and unknown slang ids, and flags dialogue scheduled after the clock stops
or lines that would talk over each other.
- Comedy is South Park-shaped (deadpan kids, catastrophically fast social fallout, an adult who never notices) but the feedback and lessons play straight
- Every node carries **cutout `art`**, a **Higgsfield video prompt** (locked cast + seed + cutout style contract), and **ElevenLabs dialogue lines**

---

## Cutout art (why the videos finally relate)

Until real Higgsfield clips exist, every beat used to fall back to the same stock footage. That broke the branching illusion at exactly the moment it needed to sell.

Now each clip carries a structured `art` spec — setting, cast, expression, prop, optional gag card — and `SceneArtStage` draws it as crude SVG cutout animation while mock mode is on. The same art doubles as structured direction for the Higgsfield prompt, so the generated clip and the placeholder depict the same thing.

- `NEXT_PUBLIC_USE_SCENE_ART=true` (default) + mock videos → cutout stage
- Flip `NEXT_PUBLIC_USE_MOCK_VIDEOS=false` once the CDN is filled → real video stage, art stays as a fallback for any unresolved clip

`npm run preview:art` rasterises beats to `.preview/` so you can eyeball geometry without a browser.

---

## Higgsfield + ElevenLabs pipeline

Higgsfield returns **silent** video. ElevenLabs supplies character dialogue as
separate, timed lines. Mock mode calls the secure `/api/story-audio` route on
demand; generated mode loads the same per-line MP3s from the CDN. If credentials
are missing, character-tuned browser speech takes over instead of leaving a
silent scene.

Each voice has its own persona, Eleven v3 performance direction, stability/style
settings, and browser fallback profile in `src/data/voice-personas.ts`. Kanye
uses an original licensed/designed theatrical rapper voice — never a clone of
his real voice.

Casting is driven by **who a character is** — age, region, energy, status in the
room — never by how they look. Ari is careful and quiet because they are reading a
new room; Tyler is fast and nasal because he cannot stop helping. The nine
`rate`/`pitch` fallback values are deliberately spread so the cast stays
distinguishable with your eyes shut, and so two characters who look alike never
sound alike.

That split is intentional:

- Re-record a line after a slang term ages out → one TTS call, no re-shoot
- Re-render a shot with a better prompt → video swap, audio stays
- Cast consistency across nodes via a shared character block + per-node `seed`
- Visual consistency via one shared style contract (`src/data/scenarios/style.ts`) appended to every prompt

### Generate assets

1. Put `ELEVENLABS_API_KEY` in `.env.local`
2. Add licensed voice ids manually, or run `npm run voices:design -- --run`
   to create the nine original character personas and update `.env.local`
3. `npm run voices:check` — validates the key, model and every voice id
4. `npm run generate:assets` — prints the worklist
5. `npm run generate:assets -- --run` — writes every line into `public/generated/`
6. Set `NEXT_PUBLIC_VIDEO_BASE_URL` (CDN, or `/generated` via your host) and `NEXT_PUBLIC_USE_MOCK_VIDEOS=false`

> **Note on Higgsfield:** their public API surface has shifted as the product matured. The client in `src/services/video/higgsfield.ts` is deliberately thin (create + poll) so endpoint paths can be adjusted in one file when their API moves. Same idea for ElevenLabs voice ids — scenarios reference _keys_ (`dez`, `priya`…), never raw ids.

---

## Architectural decisions

### Stack: Next.js (App Router) + TypeScript + Tailwind

Web-first for TikTok/IG link-in-bio traffic. Server routes keep Claude / ElevenLabs / Higgsfield keys off the client. Capacitor wrap later is additive.

### Video: double-buffered HTML5 `<video>` + cutout art stage + separate audio track

- `VideoStage` parks the next clip in an idle buffer
- `SceneArtStage` stands in with cutout animation while clips are un-generated — same cue/out-point contract as the video stage
- `preload.ts` warms every reachable branch
- `StoryAudioTrack` plays the ElevenLabs dialogue in sync
- Trim/cue points clamp to real asset duration so a short re-render never stalls the story

### State: Zustand + persist + local story reducer

Run state dies with the player. Journal, progress, and entitlements persist to localStorage.

### Scenario data: directed graph + Zod + generation specs + art

`scene` / `beat` / `ending` nodes. Generation metadata and `art` live _on the node_, so a clip can never drift from the beat it illustrates.

### Entitlements: pure gate functions

`gatePlanet()` / `gatePlaygroundMessage()` / `gateFluencyScoring()`. Billing only calls `setTier()`.

---

## Project structure

```
src/
├── app/                     # Routes: Galaxy, Planets, Comms, Logbook, Cadet
├── components/
│   ├── layout/              # AppShell, BottomNav
│   ├── space/               # Starfield, PlanetOrb
│   └── ui/                  # Button, Card, Badge…
├── config/                  # Public + server env
├── data/
│   ├── planets.ts           # The galaxy
│   ├── characters.ts        # Cutout cast visual defs
│   ├── scenarios/           # Story graphs (art + generation specs)
│   ├── slang/terms.ts       # Term library + freshness
│   └── voices.ts            # ElevenLabs cast
├── domain/                  # Zod schemas, graph utils, gates
├── features/story/          # Player, cutout stage, overlays, audio, engine
├── services/
│   ├── ai/                  # Playground providers
│   ├── audio/               # ElevenLabs + audio URL resolver
│   ├── video/               # Higgsfield, clip resolver, preload
│   ├── storage/             # Persist adapter seam
│   └── analytics/
└── stores/
scripts/
├── generate-assets.ts       # Higgsfield + ElevenLabs batch runner
└── preview-scene-art.tsx    # Rasterise cutout beats to .preview/
```

---

## Environment variables

See `.env.example`. Highlights:

| Variable                                    | Purpose                                             |
| ------------------------------------------- | --------------------------------------------------- |
| `NEXT_PUBLIC_USE_MOCK_VIDEOS`               | Stock / art stand-ins (default `true`)              |
| `NEXT_PUBLIC_USE_SCENE_ART`                 | Draw un-generated beats as cutouts (default `true`) |
| `NEXT_PUBLIC_VIDEO_BASE_URL`                | CDN / generated-assets origin                       |
| `ELEVENLABS_API_KEY` + `ELEVENLABS_VOICE_*` | Dialogue TTS                                        |
| `HIGGSFIELD_API_KEY`                        | Text-to-video                                       |
| `ANTHROPIC_API_KEY`                         | Live Comms replies                                  |

---

## Assumptions

- Web-first for pitch/demo; native is a wrap later
- Videos are CDN-hosted vertical MP4s; Higgsfield prompts target 9:16 cutout style
- Higgsfield API paths may need a one-file tweak against their latest docs
- Payment is stubbed — Cadet page tier toggle demos entitlements
- Until you run `generate:assets`, mock mode draws each beat as cutout art rather than stock video

## License

[MIT](LICENSE)
