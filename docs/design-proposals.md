# Design Proposals — soundscapy, circumplex, rthor

*General API and data structure improvement proposals, grounded in hands-on use
during the SATP validation analysis but framed as independent scientific Python
package feedback.*

---

## 1  circumplex

The package is already in a strong state: bootstrap CIs with circular quantiles for
displacement, a well-designed `SSM` results dataclass with `.summary()` and built-in
plotting, a seed parameter for reproducibility, full type annotations, and an
`Instrument` registry that already bundles scales and angles together.  The gaps are
narrower than first appeared.

### 1.1  Input modality: no path for pre-computed statistics

`ssm_analyze()` requires raw observations.  A substantial fraction of real use cases
involve pre-computed statistics — correlation matrices from published papers, summary
statistics from legacy datasets, meta-analytic inputs.  The R `circumplex` package has
`ssm_analyze_correlations()` for this reason.

A `from_correlations` class method on the main analysis path, or a separate entry
point, would make the package accessible to these use cases without touching the
primary API:

```python
# Proposed: alternative entry point accepting pre-computed correlations
ssm_analyze_correlations(
    cors: pd.DataFrame | np.ndarray,  # correlation matrix or vector of corrs per scale
    n: int,                            # sample size for CI calculation
    angles: list[float],
    measures_labels: list[str] | None = None,
    boots: int = 2000,
    seed: int | None = None,
) -> SSM
```

### 1.2  `measures` parameter name does not communicate the model

The call `ssm_analyze(data, scales=["PA", ...], measures=["Extroversion"])` leaves
a new user unable to understand the relationship between `scales` and `measures`
without reading the documentation.  These are conceptually distinct: `scales` define
the circumplex coordinate system; `measures` are external variables being *located*
within that space by fitting SSM to their correlations with the scales.

Alternative names that communicate this more clearly:
- `outcome_variables` / `criteria` (from the psychometric literature)
- `external` or `locate` (short, action-oriented)
- Or at minimum, the docstring should lead with a one-sentence model explanation before
  listing parameters.

This is a documentation issue as much as a naming issue: the distinction between
"mean-based SSM" (profiling group means) and "correlation-based SSM" (locating an
external variable) is the most fundamental choice a user makes, and neither the
function name nor the parameter names reflect it.

### 1.3  `grouped_angles` support when `grouping` is used

When different groups have different underlying angle structures (e.g. translations of
a circumplex instrument fitted separately), `ssm_analyze` currently cannot apply
per-group angles in a single call.  The workaround is an explicit loop:

```python
for group, group_angles in angles_by_group.items():
    result = ssm_analyze(data[data["lang"] == group], scales=scales, angles=group_angles)
```

Adding `grouped_angles: dict[str, list[float]] | None = None` alongside `grouping`
would handle this case cleanly and is the single most impactful missing feature for
multi-instrument or multi-translation analyses.

### 1.4  Visualization composability: no `ax=` parameter

All three plot functions (`plot_circle`, `plot_curve`, `plot_contrast`) create their
own `Figure` and return it.  They do not accept a pre-existing `Axes` or `Figure`
argument.  This means they cannot be embedded in multi-panel figures, combined with
other matplotlib content, or integrated into a figure with a shared style.

The standard scientific Python convention (matplotlib, seaborn, pingouin, statsmodels)
is to accept `ax=None` and return `(fig, ax)` — or at minimum accept `ax=` and plot
into it when provided.  For `plot_circle` (which creates a full `Figure` rather than
a single `Axes`), accepting a `fig=` argument or `gridspec_kw` would be the
equivalent.

### 1.5  Scale ordering is not validated

`ssm_analyze` requires that `scales` are listed in angular order matching `angles`.
Passing them out of order — a common mistake when column order in a DataFrame doesn't
match angular order — silently produces wrong results with no error or warning.  A
validation step comparing the order of `scales` column indices against the sorted
`angles` would catch this early.

### 1.6  The `Instrument` registry is a strength worth surfacing more prominently

The `Instrument` / `InstrumentScale` dataclass hierarchy, the pre-registered
instruments (`csig`, `iipsc`, `ipipipc`), and `score()` / `norm_standardize()` for
going from raw items to scale scores are genuinely distinctive features.  They are
currently documented but not prominent.  Making `get_instrument()` the natural starting
point in tutorials ("start here if you have IPC or CSIG data") would raise discoverability.

The PAQ instrument (SATP) is not currently registered.  Adding it — even as an
optional extra requiring soundscapy — would let circumplex users work with soundscape
data without needing soundscapy for the angle/scale configuration.

### 1.7  `ipsatize()` is row-wise — the taxonomy should be documented

`circumplex.ipsatize()` subtracts the cross-scale mean within each observation (row).
This is the appropriate within-observation centering that removes the general
impression of each stimulus.  It is correct for its purpose.

What is missing is documentation that names and distinguishes the three centering
strategies and when each applies:

| Method | Removes | Appropriate when |
|---|---|---|
| Row-wise (`circumplex.ipsatize`) | Per-observation cross-scale mean | Removing stimulus-level acquiescence |
| Column-wise | Per-participant per-scale mean | Removing scale-specific response bias |
| Grand-mean | Per-participant grand mean across all observations and scales | Removing overall response-level differences |

A docstring note explaining this taxonomy — and pointing to column-wise centering for
multi-observation designs — would significantly reduce confusion.

---

## 2  rthor

### 2.1  Return type should follow scipy conventions

`rthor.test()` returning a raw DataFrame for a hypothesis test is inconsistent with
scientific Python conventions.  `scipy.stats` functions return named result objects
(`Chi2ContingencyResult`, `KstestResult`) — dataclasses or namedtuples with clearly
named fields that support `result.pvalue < 0.05` patterns.

For the single-group case, a `CircularOrderResult` dataclass would be clean:

```python
@dataclasses.dataclass
class CircularOrderResult:
    label: str
    ci: float          # Hubert's correspondence index
    p_value: float
    statistic: float
    predictions: int
    agreements: int
    ties: int

    def __repr__(self) -> str: ...
    def _repr_html_(self) -> str: ...
```

For the multi-group case, returning a DataFrame (with label as index) is appropriate.

### 2.2  Grouped DataFrame input

Current API requires the user to split data, build a list of matrices, and maintain a
parallel list of labels.  For grouped data — the near-universal use case — a
`groupby=` parameter would be far more natural:

```python
rthor.test(
    data,
    items=scales,           # column names or indices
    groupby="Language",     # column to split on
    order="circular8",
    include_overall=True,   # prepend overall-data test
    overall_label="Overall",
)
```

This pattern matches how `pingouin` and `scipy` handle grouped tests and would remove
5-10 lines of boilerplate from every use.

### 2.3  The `order` parameter should be an Enum or have documented literals

`order="circular8"` is a magic string.  A user cannot discover valid values from the
function signature.  An `Enum` (`CircularOrder.OCTANTS`) or `Literal["circular8", ...]`
type annotation with documented values would make the API self-documenting.

### 2.4  No visualization

The test has a natural geometric interpretation.  A plot showing predicted vs. observed
inter-variable correlations arranged in a circle — with the Hubert correspondence index
visualised — would make results immediately interpretable.  The circumplex package
already has the plotting infrastructure that rthor could lean on.

---

## 3  soundscapy

### 3.1  Module organisation should reflect use-case, not internal structure

The current submodule split (`soundscapy.satp`, `soundscapy.binaural`, etc.) is
organised by data source and processing type.  Users approaching the package think in
terms of what they want to do, not how the code is organised.  A use-case-oriented
structure would improve discoverability:

```
soundscapy.datasets       ← data loading (SATP, ISD, ISO examples)
soundscapy.acoustics      ← binaural / psychoacoustic metrics
soundscapy.perception     ← circumplex SEM, SSM, ISO validation pipeline
soundscapy.viz            ← plotting (soundscape-specific)
```

The current `soundscapy.satp` name ties the module to a specific project; the
methods within it (`fit_circe`, `ssm_analyze` orchestration, circular order testing)
are general-purpose circumplex validation tools that would be useful for any
circumplex soundscape instrument.

### 3.2  Schema validation should raise loudly, not silently filter

`SATPSchema` with `drop_invalid_rows = True` silently removes rows that fail
validation, producing a confusing downstream error rather than a clear message at the
point of failure.  Scientific data pipelines should follow the principle of explicit
failure: validation should raise a `ValidationError` listing the failing rows,
columns, and violated constraints, with an `errors="raise"` / `errors="warn"` /
`errors="coerce"` parameter for opt-in relaxation.

This is not a soundscapy-specific pattern — it should be the default for any
scientific package doing data validation.

### 3.3  Ipsatization: unify under `soundscapy.satp.ipsatize(method=...)`

With `circumplex.ipsatize()` (row-wise), `soundscapy.satp.person_center()` (column-wise),
and the grand-mean centering implemented in this repo, three different operations share
an overlapping name and purpose.  soundscapy, as the higher-level user-facing package,
should provide a single `ipsatize(data, method=...)` entry point that covers all three
and explains the distinction in its docstring.

```python
def ipsatize(
    data: pd.DataFrame,
    method: Literal["grand_mean", "column_wise", "row_wise"] = "grand_mean",
    participant_col: str = "participant",
    scales: list[str] | None = None,
) -> pd.DataFrame:
    """Participant-level ipsatization for circumplex analysis.

    grand_mean   — 1 scalar per participant (mean across all scales × all obs).
                   Removes overall response-level differences. Matches the SATP
                   analysis text and standard circumplex research practice.
    column_wise  — 8 scalars per participant (per-scale mean across obs).
                   Removes scale-specific response biases. Current soundscapy default.
    row_wise     — 1 scalar per observation (mean across scales for that obs).
                   Removes per-stimulus general impression. Equivalent to circumplex.ipsatize().
    """
```

The `method="grand_mean"` default matches the published SATP analysis.

### 3.4  `fit_circe` return type should be a results object, not a bare DataFrame

The soundscapy.satp CircE fitting functions return plain DataFrames.  For a function
that runs a multi-model SEM and produces fit statistics, angle estimates, and
convergence diagnostics, a typed results object — following the pattern that the
`circumplex` package already uses for `SSM` — would be more navigable.

Key methods the object should have:
- `.table` — the full tidy DataFrame (4 rows × n columns per language)
- `.for_model(model)` — slice to a single model type
- `.passing_languages(thresholds=...)` — convenience filter
- `.angles(model="equal_com")` — extract per-language angle dict for SSM, with a clear
  error if the model has no free angles
- `._repr_html_()` — colour-coded Jupyter display showing pass/fail per language

### 3.5  Opportunity: soundscapy as the custodian of the ISO 12913 data format

ISO 12913 defines a standard data collection format for soundscape assessment.
soundscapy is well-positioned to own this format in the Python ecosystem — providing a
`SoundscapeDataset` class that validates against the ISO schema, tracks metadata
(location, recording conditions, participant demographics), and converts between
collection formats.  This is the role `astropy` plays for FITS files, or `mne` for
EEG data.  A standardised container class would make soundscapy the obvious choice
for any ISO-compliant dataset, independent of which analyses a user wants to run.

---

## 4  Cross-package conventions

### 4.1  Consistent `ax=` / `fig=` handling for visualisation

None of the three packages accept a pre-existing `Axes` or `Figure` argument in their
plotting functions.  This is the single most common matplotlib integration pattern,
and its absence means every plot is an island.  Adopting `ax=None` (returns `fig, ax`)
as the standard across all three packages would make their plots composable with each
other and with user figures.

### 4.2  Shared vocabulary for circumplex concepts

"Scales", "measures", "items", "scores" mean different things across the three packages
— sometimes in conflict.  A shared glossary page (linked from all three package docs)
would reduce the cognitive overhead of switching between them.

### 4.3  The `Instrument` class in circumplex should be the shared anchor

The `circumplex.Instrument` class already bundles scales, angles, items, normative
data, and scoring logic into a single frozen dataclass.  soundscapy.satp currently
duplicates parts of this (scales list, angle list, participant centering).  A better
integration would be: soundscapy accepts a `circumplex.Instrument` directly wherever
it currently takes `scales=` and `angles=` separately, and the PAQ instrument is
registered upstream in circumplex (or in a shared `soundscapy.instruments` submodule).

---

*Document revised 2026-03-01 against circumplex dev branch source (commit-level review).*
