# Loop Studio · String Ensemble Loop Game

> A drag-and-drop string ensemble tool that runs right in your browser — drag high/mid/low phrases onto 5 performers, hit play, and they loop together in sync. 

---

## Track

`A`

---

## Key Features

- **Drag-to-loop composing**: Drag phrase cards from the bottom panel onto 5 string performers on stage (Violin 1 / Violin 2 / Viola / Cello / Bass) — they start looping immediately.
- **Register isolation rule**: High-range phrases can only go to the two violins, Mid-range to viola and cello, Low-range to the bass. This hard constraint prevents frequency clashes, so even someone with zero music theory can build a pleasant ensemble.
- **Swap & clear**: Dropping a new sample onto a performer overwrites the old one. Drag the badge back to the panel to unbind. The top-bar Clear button resets the whole band at once.
- **Record & export**: Hit Record to capture the live mix; click again to stop and auto-download a `.webm` file.
- **Keyboard shortcuts**: `Space` play/pause · `C` clear · `R` record.

---

## How to Run

Just **double-click `index.html`** — it opens in any modern browser. No dependencies, no server, no installation.

> A splash screen (title + register rules + quick tips) appears on first launch. Click **Enter** to enter the main interface.

---

## Project Structure

```
loop-studio/
├── index.html              # single file, everything inlined (HTML + CSS + JS)
├── actors/                 # 5 transparent PNG character images
│   ├── violin1.png
│   ├── violin2.png
│   ├── viola.png
│   ├── cello.png
│   └── bass.png
├── audio/                  # 23 MP3 loop phrases
│   ├── high/               # 12 clips
│   ├── med/                # 8 clips
│   └── low/                # 3 clips
└── screenshots/            # WorkBuddy collaboration screenshots
    ├── screenshot-1-requirements.png
    ├── screenshot-2-architecture.png
    └── screenshot-3-intro.png
```

---

## WorkBuddy Collaboration

Below are screenshots from the WorkBuddy conversation that shaped this project.

### 1. Early requirements discussion

We clarified the core gameplay: drag audio clips onto fixed stage positions, enforce one track per position, and provide global playback controls.

![Requirements discussion](screenshots/screenshot-1-requirements.png)

### 2. Architecture decision

We compared Web Audio API precision scheduling against the simpler HTML5 `<audio loop>` approach, eventually choosing the latter to keep the project dependency-free and easy to run by double-clicking `index.html`.

![Architecture decision](screenshots/screenshot-2-architecture.png)

### 3. Splash intro copywriting

We iterated on the splash screen copy to make the opening feel more inviting and "conduct-like" before the user enters the main stage.

![Intro copywriting](screenshots/screenshot-3-intro.png)

---

## Design Philosophy

- **Zero barrier**: No music theory needed — the register isolation rule keeps harsh or muddy combos impossible.
- **Zero dependency**: Single file, copy to any computer and double-click to run.
- **Immersive**: Dark-purple gradient + frosted glass + large rounded corners, no dividers of any kind — the stage is the visual centerpiece.
