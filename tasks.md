# Optical Oud — Milestones & Tasks

Source of truth: `DOC/PRD.Md` (v1.0).

**Additional requirement (owner: PM):** All user interfaces must be **fully
Arabic** — HUD, menus, calibration wizard, settings, lessons, songs, errors,
and notifications. Apply RTL layout and connected/ligature Arabic script
rendering everywhere. Shortcuts, identifiers, and audio frequency names remain
ASCII/musical.

---

## M0 — Foundation (Sprint 0)

**Tasks**
- Scaffold repo: `main.py`, `src/`, `tests/`, `assets/`, `sounds/`.
- Write `requirements.txt` (OpenCV, NumPy, Pygame, Matplotlib optional),
  virtualenv guide, `python main.py` run path.
- Setup `unittest` discover + coverage (>80%) tooling.
- Baseline lint/format/typechecking (ruff, mypy).
- Add arabic localization module: `arabic_reshaper` + `python-bidi` or PIL
  Arabic-capable rendering, bundle an Arabic font (e.g. Cairo/Tajawal) in
  `assets/fonts/`.
- Centralize all UI strings in `src/locale/ar.py` (single Arabic string table).
- Convention note: complex Arabic string rendering documented in
  AGENTS/conventions.

**Exit:** `python main.py` launches an empty window; test suite passes; Arabic
font renders a sample string in a scratch window.

---

## M1 — Camera & Color Tracking (MVP, P0)

PRD §2.1–§2.2.

**Tasks:**
- Camera capture loop target 60 FPS with safe reconnect on disconnect.
- HSV detection of 4 markers (blue/green/yellow/orange) using PRD ranges.
- Kalman filter + moving-average + zone stabilization for jitter.
- Adaptive HSV thresholds for 100–1000 lux brightness ranges.
- Arabic `رصد الألوان` status/log strings through localization layer.

**Acceptance:** 4 markers detected with <5px error; <16ms/frame; no crash on
camera loss.

---

## M2 — Calibration & Single-Note Playback (MVP, P0)

PRD §1.1, §4.

**Tasks:**
- 3-step calibration wizard (hands, strings, frets) — Arabic guidance text.
- Save/load `~/.optical_oud/calibration.json` (<1s load).
- Additive Oud synth + ADSR + body resonance (§4.1).
- Quarter-tone frequency mapping (`get_frequency`, `2**(−0.5/12)`).
- `OUD_TUNING` / `MAQAM_RAST` note mapping for string+fret.
- Bilingual-safe note labels (Arabic note names above staff, EN fallback).

**Acceptance:** new user calibrates and plays first note within 5 minutes.

---

## M3 — Basic Playing Pipeline (MVP, P0)

PRD §3.2.1, §3.1.1, §4.2.

**Tasks:**
- `PickStrokeDetector` (down/up, 50ms debounce, MIDI velocity).
- String+fret→note computation from finger positions.
- `AudioEngine.play_note` with polyphony ≤10, buffer 256, no underruns.
- Arabic `تقنية`/`أوتار` technique names in HUD callback layer.

**Acceptance:** gesture→sound <50ms; no double triggers.

---

## M4 — Vibrato & Slide (MVP, P0/P1)

PRD §3.1.2, §3.1.3, §5.3.

**Tasks:**
- `VibratoDetector` (4–8 Hz, 5–15px, sustained only, intensity 0–127).
- `SlideDetector` (direction, speed, 50px min / 3px/frame).
- Continuous pitch bend on slide; vibrato only on sustained notes.
- Motion trails renderer (fade, §5.3).

**Acceptance:** simulated 6Hz/10px vibrato detected with intensity ≈80; valid
slides reported.

---

## M5 — Visual Overlay, HUD & UI Shell (MVP, P0)

PRD §5, §8.

**Tasks:**
- `VirtualOudRenderer` — body/neck/5 strings/8 frets aligned to calibration.
- Finger markers + active-note labels (Arabic note names).
- HUD in Arabic: current note, maqam, vibrato, technique (§5.4).
- Settings panel (camera/audio/detection/perf/gameplay) fully Arabic.
- Keyboard shortcuts (§8.3); UI style pinned to Arabic fonts + RTL layout.

**Acceptance:** overlay matches calibration; 60 FPS; every visible label Arabic.

---

## M6 — Learning System (P1)

PRD §6.

**Tasks:**
- `CalibrationTutorial` wizard steps with challenges & feedback.
- `TechniqueEvaluator` scoring (vibrato, note accuracy).
- 10 Arabic lessons + exercises + practice mode.
- Progress in SQLite; Arabic lesson titles/instructions/results.
- Localized success/wrong-feedback messages.

**Acceptance:** lessons resumable; >80% correct scoring; lessons fully
delivered in Arabic.

---

## M7 — Advanced Techniques (Phase 2, P1/P2)

PRD §3.2.2, §3.1.4, §3.2.3.

**Tasks:**
- Tremolo detection (>5 direction changes / 30 frames) fast repeated notes.
- Hammer-on/pull-off via sudden motion (speed>15 then <5, etc.)
- Arpeggio crossing strings; chord support (FR-3.1.3).
- Arabic technique names reflect in HUD + lessons.

---

## M8 — Sound Effects & Maqams (Phase 2, P1)

PRD §4.3.

**Tasks:**
- Vibrato pitch LFO, reverb, volume dynamics.
- Maqam scales (Rast, Bayati, Saba, Hijaz, Nahawand) + quarter-tone audio.
- Benchmark: 58–62 FPS, latency 28–45ms (Appendix B).
- Arabic maqam selector lists (مقامات).

---

## M9 — Hardening & Privacy (Phase 2)

PRD §7.3, §9.

**Tasks:**
- Camera/lighting/tracking-loss recovery flows (Arabic notifications).
- Local-only data in `~/.optical_oud/`; never persist camera FPS scratch.
- Edge cases: ambiguous gesture, occlusion, fast-play debounce.
- Privacy audit + unit tests for data-flow.

**Acceptance:** graceful degradation; Arabic errors; no recorded footage.

---

## M10 — Song Library & Follow-Along (Phase 3, P2)

PRD §6.3.

**Tasks:**
- 10+ Arabic songs in JSON (maqam, tempo, notes).
- Tempo 50–150%, Guitar-Hero style guidance (Arabic UI).
- End-of-song scoring; Arabic song titles/metadata.
- Follow Along + local leaderboard.

---

## M11 — Arabic UAT, Beta & Release (v1.0)

PRD §11.4, §12, §14, §15.

**Tasks:**
- UAT scenarios incl. Arabic UI completeness (accessibility a11y) check.
- PyInstaller builds (Win/macOS/Linux) with Arabic font bundled.
- AutoUpdater v0 with checksum (SecurityError, §12.3).
- Beta + community in Arabic markets; NPS/app-store feedback tracking.

**Acceptance:** UAT accepted; v1.0 tagged; ArabicUI screenshots verified.

---

## M12 — Post-1.0 Stretch

PRD §Future. AI coaching, multiplayer, VR/AR, mobile, DAW plugins — all gated
on business decision.