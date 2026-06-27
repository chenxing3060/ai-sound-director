# AI Sound Director (ai-sound-director)

A **TRAE Skill** that turns a sentence, a scene, a character, or a line of dialogue into a complete, ready-to-use AI sound generation prompt.

## What It Does

Professional sound director capability that automatically fills in the full sound design from minimal user input:

| Dimension | Covered |
|-----------|---------|
| Spatial acoustics | Physical space, size, materials, reverb |
| Ambient sound | Sparse and precise — only what serves the emotion |
| Music entry | Fade-in, hard cut, emerging from ambience, revealed by silence |
| Instrument layers | Single layer to multi-layer progression |
| Vocal texture | Gender/age, timbre, distance, breath, pace, pauses, tremor/burst positions |
| Breathing state | Resting, rapid, held, irregular, dying |
| Pacing & pauses | Rhythm changes mapped to emotional progression |
| Emotional arc | How sound carries the rise and fall of feeling |
| Key SFX nodes | Sound events that drive plot or emotional turns |
| Climax release | Burst, silence, choke, sudden freeze, music lift, ambience swallow, or one quiet but crucial line |
| Ending resonance | What fades, what stays, the final feeling |

## When to Invoke

- User asks for "sound prompts", "music prompts", "SFX design", or "scene score descriptions"
- User mentions AI sound generation, audio design, sound directing, or scoring
- User wants to break down a script, scene, or interactive game into per-scene sound design
- User uploads a document (script, storyboard, scene description) and asks for sound design

## Rules

1. **No keyword stuffing** — all sound design grows from the user's input, not from a fixed style template
2. **Single deliverable** — one finished prompt, not an outline or multiple options
3. **Natural process** — open with space, enter with subject, build, turn, release, leave resonance
4. **Sparse ambience** — only keep sounds that serve the emotion
5. **Complete vocal state** — gender, timbre, distance, breath, pace, pauses, dynamics
6. **Natural dialogue** — three-part structure when none provided: setup, conflict, punchline
7. **Specific music** — how it enters, holds, layers, releases, and closes
8. **Varied climax** — not always loud; silence and stillness are valid releases
9. **Mandatory ending** — what fades, what stays, what feeling remains

## Installation

### For TRAE users

Copy the `SKILL.md` file into your TRAE skills directory:

```bash
mkdir -p ~/.trae-cn/skills/ai-sound-director
cp SKILL.md ~/.trae-cn/skills/ai-sound-director/SKILL.md
```

Restart TRAE, and the skill will be available.

### Verification

After restarting, ask TRAE something like:

> "Help me generate a sound design prompt for a rainy night scene"

The skill should be automatically triggered.

## File Structure

```
ai-sound-director/
├── SKILL.md      # The complete skill definition
└── README.md     # This file
```

## Language Support

- Chinese input → Chinese sound design description + Chinese dialogue (unless another language is specified)
- English input → all English
- Specified dialogue language (e.g., "dialogue in English") → dialogue in the specified language, design description matches user input language

## License

MIT — free to use, modify, and distribute.

## Author

Created as a TRAE Skill for AI sound generation workflows.
