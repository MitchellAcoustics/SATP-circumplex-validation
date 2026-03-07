# API Improvement Notes — soundscapy, circumplex, rthor

Notes accumulated during the migration of the SATP circumplex validation supplementary
materials (SuppMatB and SuppMatC) from R to Python.  Each section lists bugs, design
issues, and opportunities for improvement.  Entries marked **Bug** represent incorrect
behaviour; **API gap** represents missing functionality; **Opportunity** represents
usability improvements.

Priority ratings: 🔴 High · 🟡 Medium · 🟢 Low

---

## 1  soundscapy.satp

### 1.1  🔴 [Bug] `person_center` docstring claims false correspondence to original R implementation

**Symptom:** `person_center` docstring states it "corresponds to the `ipsatize`
preprocessing step in the original R implementation."

**Actual behaviour:**
`person_center` applies **column-wise** within-person centering: for every PAQ column
independently, the participant's mean across all their observations is subtracted (8
centering scalars per participant).

The original R analysis text and code (SuppMatB) describe and implement
**grand-participant-mean centering**: one scalar per participant — the mean across
*all* PAQ scales and *all* recordings — subtracted from every PAQ value.  These are
different operations and produce different correlation matrices.  When SATP data is
processed with column-wise centering, SRMR values are systematically ~0.005 higher
than the canonical R values; with grand-mean centering the values match exactly.

**Recommended fix:**

1. Add `centering="grand_mean"` as the default in `fit_circe`, with `"column_wise"` as
   an alternative, and expose a unified `ipsatize(data, method=...)` function covering
   all three variants (see §5 for design proposal).
2. Update the `person_center` docstring to accurately describe what it does without
   claiming correspondence to a different operation.

**Workaround used in this repo:**

```python
def grand_center(data, participant_col="participant"):
    grand_means = (
        data.groupby(participant_col)[scales]
        .apply(lambda df: df.values.mean())
    )
    grand_mean_per_row = data[participant_col].map(grand_means)
    data[scales] = data[scales].subtract(grand_mean_per_row, axis=0)
    return data
```

---

### 1.2  🔴 [Bug] `SATPSchema` validation silently drops pre-centered data

**Symptom:** `SATPSchema` enforces `PAQ1`–`PAQ8 ∈ [0, 100]` with
`drop_invalid_rows = True`.  After any centering, PAQ values go negative; the schema
silently drops all rows, leaving an empty DataFrame that triggers a `ValueError` with
a confusing message.

**Consequence:** It is impossible to pre-center data and then call `fit_circe`.

**Recommended fix:** Apply centering *inside* the validation flow (current behaviour),
and make `center_by_participant=False` also skip range validation — or at minimum raise
a clear error rather than silently dropping rows.

---

### 1.3  🟡 [API gap] No batch helper for fitting multiple languages

**Symptom:** Every caller writes the same loop: split by language → call `fit_circe` →
concat. A convenience function would eliminate this across the codebase.

```python
def fit_circe_all_languages(
    data: pd.DataFrame,
    language_col: str = "Language",
    datasource: str = "SATP",
    centering: str = "grand_mean",
    **kwargs,
) -> pd.DataFrame:
    ...
```

---

### 1.4  🟢 [Documentation] `gdiff` omitted from example display

`gdiff` (RMSD between fitted polar angles and ideal 45° spacing) is present in
`circe.to_dict()` output but was missing from the tutorial's `display_cols`.  Include
it in example code and documentation.

---

### 1.5  🟢 [Notebook-only] LNC institution exclusion note

The Zenodo SATP Dataset v1.4 (used by the original R analysis) does not include LNC
institution data; the local dataset does.  The Python supplementary material applies
`satp[satp["Institution"] != "LNC"]` to reproduce canonical n counts.  This is a
dataset-loading concern, not a package concern, but it is worth documenting in the
soundscapy SATP data-loading guide so users are aware.

---

## 2  circumplex

### 2.1  🟡 [API gap] No `grouped_angles` parameter in `ssm_analyze`

When locating circumplex scales in multiple languages using per-language corrected
angles, the analysis must loop over languages:

```python
for lang in languages:
    result = ssm_analyze(data[data["Language"]==lang], scales=scales,
                          angles=ang_dict[lang])
```

**Recommended fix (potential improvement):** Add
`grouped_angles: dict[str, list[float]] | None = None` to `ssm_analyze`, applied when
`grouping` is specified.  This would also allow soundscapy to wrap a single grouped
SSM call at a higher level.

---

### 2.2  🟢 [API gap] No correlation-vector entry point

The workaround of merging reference means as measure columns to pass `measures=ref_cols`
works, but the intent is non-obvious for users coming from the R `circumplex` package.
A low-priority addition:

```python
ssm_analyze_correlations(correlations: pd.Series | np.ndarray, n: int, angles, ...)
```

---

### 2.3  [Documentation] `OCTANTS` constant matches IPC, not SATP angle ordering

`OCTANTS` starts at 90° (IPC convention: pleasant at 90°).  SATP uses pleasant at 0°.
The constant is *correct for IPC* and should remain unchanged to mirror the R
`circumplex` package.  The appropriate fix is prominent documentation in both the
`circumplex` package and any soundscapy SATP guide that SATP users must always pass
`angles=` explicitly.

---

### 2.4  🟡 [Parity] `plot_circle` group labelling should mirror R behaviour

When `grouping` is used with `ssm_analyze`, profile labels in `plot_circle()` should
default to the group values (e.g. language codes), mirroring the R `circumplex`
`ssm_plot()` behaviour.

---

## 3  rthor

### 3.1  🟢 [Documentation] Clarify output column names

`rthor.test()` uses pythonic snake_case columns (`ci`, `p_value`, `label`).  A column
reference in the docstring showing all output columns and their types would simplify
migration from `RTHORR` (R) where casing differs.

---

### 3.2  🟡 [Opportunity] Accept grouped DataFrame input

Current verbose pattern:
```python
matrices = [satp[scales].dropna()]
labels = ["SATP"]
for lang in sorted(satp["Language"].unique()):
    matrices.append(satp[satp["Language"] == lang][scales].dropna())
    labels.append(lang)
rthor_results = rthor.test(matrices, order="circular8", labels=labels)
```

Proposed grouped API:
```python
rthor_results = rthor.test(
    satp, scales=scales, groupby="Language",
    order="circular8", overall_label="SATP",
)
```

---

### 3.3  🟢 [Opportunity] Use `label` as DataFrame index

Setting `label` as the index of the results DataFrame would simplify `.loc["eng"]`
access and downstream merges.

---

## 4  Cross-package: ipsatization taxonomy

Both soundscapy and circumplex provide centering functions that do different things.
The distinction should be clearly documented in soundscapy (as the main user entry
point) with cross-references:

| Function                        | Operation                    | Scope                 |
| ------------------------------- | ---------------------------- | --------------------- |
| `soundscapy.satp.person_center` | Column-wise participant mean | 8 scalars/participant |
| `circumplex.ipsatize`           | Row-wise cross-scale mean    | 1 scalar/observation  |
| Grand-mean (this repo)          | Grand participant mean       | 1 scalar/participant  |

The grand-mean variant should be added to soundscapy as the default for SATP analysis
(see §1.1).  The full taxonomy with use-case guidance is most appropriate in
soundscapy's documentation, since it is the higher-level user-facing package.

---

## 5  Larger architecture proposals for soundscapy

*These go beyond bug-fixes and individual API gaps — they address the overall user
experience of running a multi-stage circumplex validation analysis in Python.*

See **[design-proposals.md](design-proposals.md)** for the full discussion.

---

*Document generated from the SATP circumplex validation analysis, 2026-03-01.*
