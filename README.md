# Pitch Control and Support Detection

Turning raw tracking data into two tactical measures: **pitch control** — which
team would reach any given point on the field first, and therefore who really
owns the space — and **support detection** — which teammates have made themselves
a genuine passing option for the player on the ball, when that option appeared,
and what kind of support it is.

Built in the analytics department of a professional football club, against
tracking and event feeds from the Bepro API.

## No real data is published here

The original notebook ran against a specific club's matches. This public version
has been rebuilt so that nothing traceable remains:

- Team names replaced with `Mi Equipo` and `Equipo A`–`Equipo D`.
- Real match IDs replaced with `1001`–`1004`.
- The five club crests that were embedded in the notebook as base64 removed and
  replaced with generic placeholders (`assets/`). This alone took the notebook
  from 886 KB to 296 KB.
- All cell outputs cleared — they contained a Colab session URL and a local path
  naming a real club.
- The Bepro API key, which was **hardcoded in the notebook**, replaced with a
  read from the environment.

The pipeline itself is unchanged. Point it at a real Bepro account and it does
what it always did.

## What it does

The notebook works from the raw feed up, and each stage exists because the one
before it is not usable on its own:

**Download and assembly.** Tracking is pulled from Bepro in time chunks, in
parallel, with the two halves and stoppage time reconciled into a single
continuous timeline — the API does not hand you a whole match in one piece.

**Temporal reduction.** Frames are grouped into 250 ms blocks. Raw tracking is
far finer than the phenomena being measured, and the reduction makes everything
downstream tractable without losing anything tactically meaningful.

**Velocity and direction.** Positions converted from normalised coordinates to
metres, then displacements, speeds and headings for every player and for the
ball, with quality filters for impossible jumps and smoothing over the noise.
Pitch control depends on where a player *can get to*, so velocity is the input
that matters, not position.

**Distance matrices.** A full player-to-player distance matrix per frame.

**Possessor identification.** Who has the ball at each instant, resolved from
three signals: physical proximity, agreement with the event feed, and a neutral
state for when the ball genuinely belongs to nobody. This is the step everything
tactical hangs off — a wrong possessor makes every support around it wrong.

**Support detection and classification.** Supports are detected relative to the
possessor and classified by function: *seguridad* (safety), *continuidad*
(continuity), *progresión* (progression) and *superación* (beating a line).

**Dashboard.** A self-contained HTML/JS interface, served from Flask, for
stepping through matches and inspecting supports and passes — deliberately not
Streamlit, so it can be dropped anywhere without a Python runtime on the viewing
end.

## Running it

```bash
python -m pip install -r requirements.txt
export BEPRO_API_KEY="your-key"      # never hardcode it
jupyter lab notebooks/pitch_control_and_support_detection.ipynb
```

Access to a Bepro account is required — the tracking and event feeds are not
public, and no sample data is bundled. Without credentials the notebook is
readable as a description of the method but will not execute past the download
cells.

## Stack

Python · pandas · NumPy · SciPy · Matplotlib · mplsoccer · Flask · Bepro tracking
and event API

## Layout

```
notebooks/pitch_control_and_support_detection.ipynb   the full pipeline
assets/                                              placeholder crests
requirements.txt
```

## Related

The sequence-level work built on top of this — detecting entries into the
opposition box, reconstructing the attacking sequence that led there, and
clustering those sequences into patterns — is in a separate repository.
