# 🎨 Color Analysis Skill

A Claude skill that delivers professional personal color analysis from a selfie or hex codes — the same caliber of analysis people pay $200+ for at in-person consultations — and packages the result as a polished, swatch-rich PDF report.

Determines your exact seasonal sub-type from the **12-season system**, then gives you specific, actionable styling recommendations across wardrobe, makeup, jewelry, hair, and event-specific looks.

---

## ✨ What It Does

Upload a selfie (or provide hex codes) and ask "what colors look good on me?" The skill will:

1. **Extract your real coloring** — 3 skin tones, 2–3 eye colors, 2–3 hair colors as precise hex codes
2. **Run the color math** — undertone (warm/cool/neutral/olive), intensity, depth, contrast ratio
3. **Determine your season** — one of 12 sub-types (Light Spring, Cool Summer, Deep Autumn, Clear Winter, etc.)
4. **Build your full palette** — 12–16 colors that make you glow, plus the ones that drain you
5. **Style you head to toe** — jewelry metals, makeup shades, hair colors, prints, outfit combinations
6. **Generate a PDF report** — visual reference with every color as an actual swatch, ready to show a stylist or use while shopping

---

## 🎯 When to Use It

The skill activates on a wide range of natural phrases:

- "What's my color season?"
- "What colors suit me?"
- "Help me pick a saree / dress / suit color for [event]"
- "Do a color analysis"
- "What makeup shades work for me?"
- "I don't know what colors look good on me"
- Or just type `/color-analysis`

It handles styling for **weddings, job interviews, date nights, everyday wardrobes, formal events, photoshoots, and cultural festivals** — and adapts the report's emphasis based on what you're styling for.

---

## 📦 What's Inside

```
color-analysis/
├── SKILL.md                          # The skill prompt + workflow
├── references/
│   └── color-theory.md               # Deep technical reference: undertones, 12 seasons, 
│                                     # contrast math, metal-skin harmony, cultural symbolism
└── scripts/
    └── generate_color_report.py      # PDF generator (reportlab) — turns a JSON config 
                                      # into a multi-page swatch-rich report
```

---

## 🔬 How the Analysis Works

### 1. Color Dimensions

The skill analyzes the RGB values of your skin hex codes and shows the math:

```
#CE8253 → R:206, G:130, B:83
  R - B = 123 (large positive gap → warm)
  G component = 130 (strong → golden cast)
  Verdict: clearly warm, golden-peach undertone
```

Four dimensions get mapped:
- **Undertone** — warm, cool, neutral, or olive
- **Intensity** — high-chroma (vivid) vs low-chroma (muted)
- **Value** — depth on a 1–10 scale across skin, hair, eyes
- **Contrast** — luminance gap between your lightest and darkest features (WCAG-style ratio)

### 2. The 12-Season System

A decision tree narrows you to one of twelve sub-types:

| Family | Sub-types |
|--------|-----------|
| 🌸 **Spring** (warm) | Light Spring · Warm Spring · Clear Spring |
| 💙 **Summer** (cool, soft) | Light Summer · Cool Summer · Soft Summer |
| 🍂 **Autumn** (warm, muted) | Soft Autumn · Warm Autumn · Deep Autumn |
| ❄️ **Winter** (cool, clear) | Deep Winter · Cool Winter · Clear Winter |

Each sub-type comes with a color superpower, signature shades, and celebrity reference points.

### 3. The Full Report

The chat delivers a deep conversational analysis. The PDF locks it in visually:

- Cover page with your season prominently displayed
- Color dimensions with extracted hex codes as real swatches
- Personal palette (12–16 colors, organized by neutrals / core / accents)
- Colors to avoid (with explanations of *why* they drain you)
- Jewelry metals tested against your skin tone
- Wardrobe pages: prints, neutrals, mix-and-match outfit formulas, capsule palettes
- Full makeup recommendations (foundation undertone, lipstick, blush, eyeshadow, liner, mascara)
- Hair color do's and don'ts
- 6–8 complete outfit combinations
- Event-specific styling (if applicable)

---

## 🚀 Usage

### As a Claude Skill

Install the skill into your Claude environment and trigger it naturally:

```
You: [uploads selfie] What's my color season?
Claude: [activates color-analysis skill, runs the full workflow]
```

Or invoke the slash command:

```
/color-analysis
```

### Running the PDF Generator Standalone

The PDF script can also be run directly if you already have a JSON config:

```bash
python scripts/generate_color_report.py --config config.json --output report.pdf
```

The JSON config structure mirrors the analysis sections — see the `SAMPLE_CONFIG` at the bottom of `scripts/generate_color_report.py` for the full schema. Every color entry has `hex` and `name` fields; the script gracefully skips missing sections.

---

## 🛠 Requirements

- **Claude** with skills support (this is a Claude skill, not a standalone CLI tool)
- **Python 3.8+** for the PDF generator
- **reportlab** — `pip install reportlab`

---

## 💡 Design Principles

The skill is built around a few non-negotiables:

- **Celebrate every coloring.** No season is "better." The goal is to enhance, never to imply something is wrong.
- **Show the math.** RGB analysis and contrast ratios build credibility and help you understand your own coloring.
- **Be specific.** "Wear warm colors" is useless. "Try #C6191D — a deep warm scarlet that echoes the golden warmth in your skin" is what makes the analysis worth something.
- **Cultural context matters.** A South Asian bride has different needs than a Scandinavian one. The skill asks before assuming.
- **It's a guide, not a prison.** If you love a "wrong" color, the skill finds the closest version in your season rather than telling you no.

---

## 📸 Best Results

For the most accurate analysis:

- **Natural light** — daylight near a window is ideal. Avoid yellow indoor bulbs and harsh fluorescents.
- **No filters or heavy makeup** — they obscure your true undertone.
- **Face clearly visible** — forehead, cheeks, and jawline all in frame.
- **Hair partly visible** — including roots if possible, so the skill can read your base hair color.

If your photo isn't ideal, the skill will say so and suggest a better one — but it'll still do its best with what you have.

---

## 📄 License

Personal/educational use. Adapt freely for your own Claude setup.

---

*Built as a Claude skill. Activates automatically on color, season, or styling questions — or use `/color-analysis` to invoke it directly.*
