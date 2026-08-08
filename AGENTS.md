# AGENTS.md

## Project Overview

**Optical Oud** (العود الضوئي) is a virtual, air-based Oud instrument. Using a
standard camera and computer vision, it tracks colored finger markers and
translates hand gestures into realistic Arabic Oud sounds, including
quarter-tones, vibrato, slides, and tremolo.

**Current state:** Specification-only. The authoritative spec is in
`DOC/PRD.Md`. No source code exists yet. When implementing, follow the PRD's
technical specifications and class contracts exactly (FR/NFR IDs, performance
targets, algorithm parameters).

## Tech Stack (from PRD)

- Python 3.8+
- OpenCV 4.5+ (`cv2`) — camera capture, color detection, rendering
- NumPy 1.19+ (`np`) — array math, signal processing
- Pygame 2.0+ — real-time audio playback
- Matplotlib 3.3+ (optional) — debug visualization
- JSON for calibration/settings, SQLite for progress
- Packaging via PyInstaller (`--onefile --windowed`, name `OpticalOud`)

## Build & Run Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Create a virtual environment first (recommended)
python -m venv .venv && .venv/Scripts/activate  # Windows
source .venv/bin/activate                        # macOS / Linux

# Run the application
python main.py
```

No lint/format config exists yet. Adopt the following once tools are added
(do not surface new tools without calling them out as new conventions):

```bash
# Lint / format (proposed)
ruff check .
ruff format . --check

# Type checking
mypy src
```

## Test Commands

Tests are `unittest` based (see PRD §11). Proposed layout with a `tests/`
package mirroring `src/`; a `Makefile` or `pyproject.toml` carrying these is not
required until CI is set up.

```bash
# Run full suite
python -m unittest discover -s tests -p "test_*.py"

# Run full suite (pytest, if installed)
pytest

# Run a single test file
python -m unittest tests.test_color_detection
pytest tests/test_color_detection.py

# Run a single test class
python -m unittest tests.test_vibrato_detection.TestVibratoDetection

# Run a single test method (most common during development)
python -m unittest tests.test_vibrato_detection.TestVibratoDetection.test_valid_vibrato
pytest tests/test_vibrato_detection.py::TestVibratoDetection::test_valid_vibrato

# Coverage (target >80%)
pytest --cov=src --cov-report=term-missing
```

Performance-sensitive tests (see `benchmark_frame_processing`,
`benchmark_audio_latency`) must assert hard latency budgets: frame processing
<16ms (60 FPS sustained) and gesture-to-sound latency <50ms.

## Project Structure (per PRD)

```
main.py                      # Entry point; PyInstaller target
src/                         # Application modules
  calibration/               # VirtualOudCalibration, CalibrationTutorial
  tracking/                  # ColorBasedHandTracking, ZoneStabilization
  techniques/                # VibratoDetector, SlideDetector, PickStrokeDetector,
                             # TremoloDetector, Hammer/ArpeggioDetectors
  audio/                     # OudSynthesizer, AudioEngine, effects
  rendering/                 # VirtualOudRenderer, HUD, motion trails
  learning/                  # lessons, TechniqueEvaluator, song library
  session/                   # settings, progress, error handling
tests/                       # unittest suite mirroring src/
assets/                      # icons, visuals
sounds/                      # pref-registered samples
```

## Code Style Guidelines

### Imports

- Group stdlib `collections`, `logging`, `time` then third-party
  `cv2, np, pygame` then local modules, one blank line between each group.
- Import `numpy` as `np` and `cv2` as-is. Never `from pygame import *`.
- Import classes/functions directly (from the module path the class owns) rather
  than re-exporting from `__init__`.

### Formatting

- PEP 8, 4-space indent, ~88 character lines, trailing `\` for long boolean or
  arithmetic expressions inside function calls exactly as the PRD shows.
- Blank lines (PEP 8) 2 around top-level defs / classes, 1 inside methods.

### Types

- Annotate every public function/method parameter and return value (PRD
  examples: `Dict[str, Tuple[int, int]]`, `Optional[SlideData]`,
  `np.ndarray`).
- Use `List[int]`, `Dict[str, ...]`, `Tuple[int, int]`. Prefer `deque`
  for capture history buffered with `maxlen` (default 30 frames).
- Missing type annotations on new code should be added; legacy or data-return
  dictionaries may be expressed as `dict` only when the shape is already
  documented in the docstring.

### Naming Conventions

- Classes: `PascalCase` (e.g. `ColorBasedHandTracking`, `PickStrokeDetector`).
- Functions/methods: `snake_case`, private helpers prefixed `_`
  (e.g. `_calculate_frequency`, `_load_color_calibration`).
- Constants: `UPPER_SNAKE` module-level (e.g. `ZONE_SIZE`, `HARMONIC_PROFILE`,
  `OUD_TUNING`, `QUARTER_TONE_ADJUSTMENTS`).
- Position variables: prefer `x`/`y` short names inside tight loops, but keep
  descriptive names elsewhere.
- Filenames snake_case; endpoints in modules named after the owning class.

### Error Handling

- Graceful degradation: camera disconnect, poor lighting, tracking loss must
  never crash the app. Return `None`/`False` from detection instead of raising.
- Forced errors (invalid update checksum etc.) raise domain-specific exceptions
  (e.g. `SecurityError`) an update/playback layer can catch.
- Use `logging`; a dedicated logger, NOT `print()`, for all diagnostic and
  class-level messages.
- Debounce fast input: strokes need ≥50ms min interval; slides require 50–400px
  / 3–20 px·frame⁻¹ ranges.
- Everything is local-only: no camera frames, personal data, or analytics
  written to disk or network (see PRD §9.2).

### Docstrings & Comments

- Every public class and method needs a FAQ-style docstring:
  description, then `Args:`, `Returns:`, `Raises:`, `Performance:` and an
  `Example:` block where useful (PRD §13.2).
- Return dictionaries must document their keys inline (see
  `detect_fingers`, `VibratoDetector.detect` in the PRD).
- Use `#` comments sparingly and only to explain musical semantics (string
  names, Arabic maqam notes like `C3_quarter_flat`) or the "why" behind a
  magic constant — not to restate the code.

### Audio Constants (shared across modules)

- Sample rate 44.1kHz, 16-bit signed, stereo, buffer 256, polyphony 10.
- Quarter-tones represent pitch bending in *cents* (−50 = half-semitone down)
  via `2 ** (−0.5/12)`. Keep `MIDI` velocities and intensity scaled 0–127.

## Housekeeping

- Keep calibration, settings JSON under `~/.optical_oud/` per PRD §9.1.
- Camera footage must never be saved (privacy requirement).
- Prefer `deque(old=30)` windows for all detector state; frames expected to
  arrive at 60 FPS.

## Cursor / Copilot support

No `.cursor/rules/`, `.cursorrules`, or `.github/copilot-instructions.md`
exist for this repository. This AGENTS.md is the authoritative agent
instructions.

## النصوص والمصطلحات
| المصطلح الإنجليزي | الترجمة العربية المقترحة  |
| ----------------- | ------------------------- |
| Calibration       | معايرة / ضبط              |
| String            | وتر                       |
| Fret              | بُرْية / درجة             |
| Vibrato           | اهتزاز                    |
| Slide             | انزلاق                    |
| Tremolo           | رجّ                       |
| Pick Stroke       | ضربة الريشة               |
| Maqam             | مقام                      |
| Quarter-tone      | ربع-نغمة                  |
| Play              | عزف / تشغيل               |
| Pause             | إيقاف مؤقت                |
| Settings          | الإعدادات                 |
| Tutorial          | الدليل التفاعلي / التعليم |
| Score             | النتيجة                   |
| Accuracy          | الدقة                     |
