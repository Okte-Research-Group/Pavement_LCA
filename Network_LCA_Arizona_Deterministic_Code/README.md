# Network-Level Pavement Life Cycle Assessment — Arizona (ADOT) Deterministic Case Study

This folder contains the deterministic, network-level pavement life cycle assessment (LCA) model for the **Arizona case study** in:

> **Extending Environmental Product Declarations to Pavement Management Through Network-Level Life Cycle Assessment**
> S. Mostatab, M. Zeigham, S. Uhde Yildirim, E. Okte (corresponding author), E. Tseng, H. Ozer, and I. L. Al-Qadi.
> Submitted to *Road Materials and Pavement Design*.

The model treats the agency's pavement management system (PMS) as fixed and adds an environmental accounting layer on top of it. For each prioritization strategy and annual budget, it:

1. simulates the Arizona Department of Transportation (ADOT) pavement management process for 10 years;
2. applies ADOT's treatment decision tree and allocates a constrained annual budget;
3. reports the greenhouse gas (GHG) emissions that result.

Emissions are split into two parts:

- **Embodied maintenance and rehabilitation (M&R) emissions**, from an EPD-informed treatment inventory, by ISO 21930 module: A1–A3 material production, A4–A5 construction, and C2 end of life.
- **Use-stage emissions**, from excess vehicle fuel consumption caused by pavement roughness.

GHG emissions are computed as outcomes of the agency decision rules; they are never used to rank projects.

> The companion **Minnesota** application in the manuscript evaluates an agency-supplied work plan (MnDOT CHIP). It is **not** part of this code release.

---

## What the model does

A single Jupyter notebook, `Arizona_Case_Study_Deterministic_LCA.ipynb`, runs the full workflow end to end:

1. **Load and preprocess** the 0.1-mi HPMS reporting units and the ≤ 5-mi management segments, and build the mapping between them.
2. **Build the treatment library.** This combines agency unit costs (ADOT, 2020) with embodied GWP per square yard for each treatment, by module (A1–A5, C2), read from the LCI workbook.
3. **Compute structural inputs**: 20-year ESAL, pavement family, and the seasonal variation factor (SVF).
4. **Project performance** with ADOT's deterministic IRI, cracking, and rutting models.
5. **Select treatments** with the ADOT decision tree, based on condition, functional class, AADT, rehabilitation history, and years since the last treatment.
6. **Allocate the annual budget** under three prioritization strategies (below).
7. **Account for emissions**:
   - embodied M&R GHG = treated area × treatment GWP intensity;
   - use-stage GHG = excess fuel from roughness (Roughness-Speed Impact model), using mid-year IRI against a 60 in/mi (0.95 m/km) baseline, for four vehicle classes.
8. **Compare strategies and budgets**. Outputs include the marginal abatement ratio, $\rho$: use-stage GHG avoided per unit of additional embodied GHG between two budget levels. Results are exported to CSV and per-segment Parquet.
9. **Describe the variability** of the 55 Arizona asphalt-mixture EPDs (A1–A3).

The notebook also computes road-user cost (excess fuel × 2024 fuel prices) for reference. User cost is not reported in the LCA manuscript.

### Prioritization strategies

| Manuscript | Label in run blocks | Internal key / CSV `strategy` value | Ranking metric |
|---|---|---|---|
| **Strategy 1 — Worst-first** | Worst-first | `Worst-first` | Composite distress index from IRI, cracking, and rutting (Eq. 9) |
| **Strategy 2 — Benefit–cost** | Preservation | `Benefit-Cost / AUC` | Benefit / cost. Benefit = area between the do-nothing and post-treatment performance curves (Eq. 10) |
| **Strategy 3 — Traffic-weighted benefit–cost** | Preservation (Considered AADT) | `Benefit-Cost / AUC with AADT` | Same as Strategy 2, with the benefit weighted by AADT² (Eq. 11) |

All three strategies share the decision tree, performance models, unit costs, and emission inventory; only the funding order differs.

### Determinism

The run is **fully deterministic**. The inventory does not include pavement age, rehabilitation count, or years since the last treatment. These are drawn once from a fixed seed (`SEED`) and reused, unchanged, for every strategy and budget. Nothing is sampled afterward, and traffic is held constant, so results are exactly reproducible.

---

## Repository and data layout

The notebook resolves all paths relative to the current working directory (`Path.cwd()`). **If the data folder sits next to the notebook, it runs as-is.** After downloading and extracting the data, the folder should look like this:

```
project_folder/
├── Arizona_Case_Study_Deterministic_LCA.ipynb
├── requirements.txt
├── README.md
└── adot_data/
    ├── gis/
    │   ├── before_merge_0p1miles_arizona/
    │   │   ├── Arizona.shp
    │   │   ├── Arizona.dbf
    │   │   ├── Arizona.shx
    │   │   ├── Arizona.prj
    │   │   └── ...                       # remaining shapefile sidecar files
    │   └── merged_5miles_arizona/
    │       ├── Merged_Arizona.shp
    │       ├── Merged_Arizona.dbf
    │       ├── Merged_Arizona.shx
    │       ├── Merged_Arizona.prj
    │       └── ...
    └── lci/
        └── Network_GHG_LCI.xlsm          # life-cycle inventory and EPD workbook
```

The notebook checks that the shapefiles and the LCI workbook exist. If anything under `adot_data/` is missing, it stops with a clear message.

> **Note on shapefiles:** a shapefile is not a single file. Keep every sidecar file (`.shp`, `.shx`, `.dbf`, `.prj`, and any others) together in the same folder, or GeoPandas will fail to read it.

### Expected input fields

Shapefile column names follow the 10-character DBF convention.

**Reporting units — `Arizona.shp`** (143,468 HPMS sections, nominally 0.1 mi):

| Field | Meaning |
|---|---|
| `FID_N` | Unique reporting-unit ID (links to the merged network's `Original_I`) |
| `PAVEMENT_T` | Surface type (`AC`, `Other`, `JPCP`, `CRCP`, …) |
| `AvgIRI`, `HPMS_Crack`, `Rutting` | Initial condition: IRI (in/mi), HPMS cracking (%), rut depth (in) |
| `IRI_Rating`, `Cracking_R`, `Rutting_Ra` | Condition ratings (1 = Good, 2 = Fair, 3 = Poor) |
| `FromMeasur`, `ToMeasure` | Begin and end milepost (segment length = difference) |
| `Number_of_` | Number of through lanes |
| `LaneWidth` | Lane width (ft), used for treated area; 12 ft is assumed where missing or outside 8–20 ft |
| `Functional` | ADOT functional-class code |
| `AADT` | Annual average daily traffic |
| `AVERAGE_SP` | Average operating speed (mph), used in the use-stage model |
| `Length_Mil`, `TARGET_FID` | Segment length (mi) and target ID |

**Management segments — `Merged_Arizona.shp`** (10,166 segments of ≤ 5 mi; adjacent units with the same route, pavement type, and functional class):

| Field | Meaning |
|---|---|
| `Original_I` | List of reporting-unit `FID_N` values in the management segment |
| `PAVEMENT_T` | Surface type of the management segment |
| `Length_Mil` | Management-segment length (mi) |

**LCI workbook — `Network_GHG_LCI.xlsm`:**

| Sheet | Content |
|---|---|
| `Library` | Unit GWP factors (TRACI, kg CO₂-eq per unit). Materials, transport, and equipment come from FHWA LCA Pave; asphalt mixtures come from the Arizona EPDs. |
| `Treat` | Per-square-yard inventory of each treatment by module (A1–A5, C2). Material quantities come from PSAT, adjusted to ADOT specifications; equipment and operating times come from FAALCAn. |
| `AC Mixes` | Asphalt-mixture EPD records (A1–A3, kg CO₂-eq per short ton), used for the descriptive EPD analysis |

The `Treat` sheet is parsed by fixed column positions. If the workbook layout changes, the notebook raises an error instead of returning wrong values.

---

## Installation

The notebook was developed with Python 3.13; Python 3.10 or later is recommended.

```bash
# (optional) create an isolated environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

> **Important:**
> - **NumPy ≥ 2.0** is required. The benefit (area-under-curve) calculations use `numpy.trapezoid()`, which does not exist in NumPy 1.x.
> - Reading the shapefiles requires GeoPandas with a vector engine (`pyogrio`).
> - Reading the `.xlsm` workbook requires `openpyxl`.
>
> All three are listed in `requirements.txt`.

---

## Running

1. Place the `adot_data/` folder next to the notebook (see the layout above).
2. Launch Jupyter and open the notebook:

   ```bash
   jupyter lab        # or: jupyter notebook
   ```

3. **Run all cells, top to bottom.** Sections 11–16 compare strategies and need the outputs of all three strategy blocks. Do not skip any run block if you want the comparison figures, the marginal abatement ratio, and the combined CSV exports.

Each strategy runs once at the reference budget and once for each of the five sensitivity budgets.

### Configuration

All user-tunable settings are in the **Configuration** cell at the top of the notebook:

| Setting | Default | Description |
|---|---|---|
| `RUN_WORST_FIRST`, `RUN_BENEFIT_COST`, `RUN_BENEFIT_COST_AADT` | `1` | Turn Strategy 1, 2, or 3 on (`1`) or off (`0`) |
| `SEED` | `123` | Fixes the single draw of the initial PMS state; makes the run reproducible |
| `YEARS` | `10` | Analysis period (years) |
| `BUDGET` | `440_000_000` | Reference annual budget (constant 2024 USD) |
| `BUDGETS_MULTI` | `[20M, 100M, 300M, 500M, 800M]` | Annual budgets for the sensitivity analysis |
| `COMPOSITE_*` | — | Scale factors and weights of the composite condition index (same as the Strategy 1 ranking) |
| `TREATMENT_TO_CATEGORY` | — | Maps each treatment to a budget category (Preservation / Major Projects / Reconstruction) for treated-length summaries |
| `RUN_LCA` | `1` | `1` computes embodied M&R emissions from the LCI workbook; `0` skips them |
| `USE_STAGE_BASE_IRI` | `60.0` | Baseline IRI for the use stage, in/mi (0.95 m/km) |
| `CO2_EMISSION_FACTORS` | — | Fuel GHG intensity by vehicle class (kg CO₂-eq/gal; 2.863 kg/L gasoline, 3.122 kg/L diesel) |
| `DEFAULT_LANE_WIDTH_FT` | `12.0` | Fallback lane width for the treated-area conversion |
| `LCA_STRICT_COVERAGE` | `True` | Raise an error if a selected treatment has no emission factor |
| `SAVE_SEGMENT_RESULTS` | `1` | Write per-segment, per-year results to Parquet |
| `SEGMENT_RESULTS_COMPRESSION` | `"snappy"` | Parquet compression codec |

The output-folder behavior for the Parquet files (`SEGMENT_RESULTS_MODE`) is set in Section 2. The default, `"timestamp"`, creates a new folder for every run; the other options are `"overwrite"`, `"archive"`, and `"reuse"`.

The USD 440 million reference budget and the 10-year period match the manuscript's Arizona case study. That budget is the average annual pavement-preservation funding in the Arizona TAMP, in constant 2024 dollars.

---

## Outputs

Running the notebook writes the following files to the working directory:

- **`single_budget_simulation_results_deterministic_lca.csv`**: one row per strategy and year at the reference budget, with columns for:
  - lane-mile-weighted IRI, rutting, cracking, and composite index;
  - user cost;
  - use-stage, M&R, and total GHG;
  - M&R GHG by module (`mr_co2_A1_mmt` … `mr_co2_C2_mmt`).
- **`multi_budget_simulation_results_deterministic_lca.csv`**: the same metrics for every budget in `BUDGETS_MULTI`.
- **`segment_results_<timestamp>/`** (when `SAVE_SEGMENT_RESULTS = 1`): per-segment Parquet files, partitioned as `strategy=<name>/budget=<value>/simulation=0000.parquet`.
  - Strategy names are `worst_first`, `preservation`, and `preservation_aadt`.
  - Each file holds yearly IRI, cracking, rutting, and M&R GHG for every reporting unit; see the units note below.
  - A `segments.parquet` table holds segment metadata.
- **Inline figures and tables**, including:
  - condition and GHG trajectories by strategy;
  - treated length by budget category;
  - use-stage GHG by vehicle class;
  - budget-sensitivity plots;
  - GHG by stage, strategy, and budget;
  - the marginal-abatement-ratio table;
  - the EPD distribution plots.

### Units

| Quantity | Unit |
|---|---|
| IRI | in/mi (some figures convert to m/km; 1 in/mi = 0.0158 m/km) |
| Rutting | in |
| Cracking | % (HPMS) |
| GHG in CSV files and result tables | million metric tonnes CO₂-eq (MMT CO₂-eq) |
| M&R GHG in the per-segment Parquet files (`mr_co2_y*`) | kg CO₂-eq |
| Costs | constant 2024 USD |

Years run 1–`YEARS` in the CSV files.

---

## Method notes

- **Two resolutions.** Treatment selection, prioritization, and budget allocation happen at the management-segment level (≤ 5 mi). Deterioration, treatment effects, and emissions are tracked for each 0.1-mi reporting unit. Condition is aggregated back up with lane-mile weights.
- **Embodied (M&R) emissions.** For each treated reporting unit:
  - emissions = treated area (length × lanes × lane width) × the treatment's GWP intensity, by module;
  - haul distances: 40 km (25 mi) for materials and removed material, 24 km (15 mi) for equipment mobilization;
  - asphalt-mixture factors use the mean of the Arizona EPDs. EPD variability is described in the notebook but is not carried through the network simulation.
- **Use-stage emissions.** Excess fuel per vehicle class from the Roughness-Speed Impact model (Ziyadi et al., 2018):
  - roughness is the mid-year IRI, measured against a 60 in/mi baseline;
  - sections smoother than the baseline get no credit;
  - fleet split: passenger vehicles 70 %, small trucks 10 %, medium trucks 15 %, large trucks 5 %;
  - fuel GHG intensity and energy content follow manuscript Table 1.
- **Budget allocation.** A skip-and-continue greedy scan:
  - projects are funded in priority order if they fit within the remaining budget;
  - a project that does not fit is skipped rather than blocking lower-priority projects;
  - unspent funds do not carry over.
- **Marginal abatement ratio.** For budgets $B_1 < B_2$:

  $$\rho_{B_1 \to B_2} = \frac{E^{use}(B_1) - E^{use}(B_2)}{E^{M\&R}(B_2) - E^{M\&R}(B_1)}$$

  $\rho > 1$ means the added funding reduces total GHG.

---

## Data and code availability

- **Code:** https://github.com/Okte-Research-Group/Pavement_LCA (Arizona LCA folder: `<ADD FOLDER / COMMIT LINK>`), archived on Zenodo: `<ADD DOI>`.
- **Data:** the network shapefiles and the LCI workbook are archived on Zenodo: `<ADD DOI>`.

Data sources:

- Network data come from the 2022 ADOT Highway Performance Monitoring System (HPMS) pavement inventory.
- Treatment costs come from the ADOT pavement management guide (ADOT, 2020).
- Asphalt-mixture EPDs come from the NAPA Emerald Eco-Label program.
- Other inventory data come from PSAT, FAALCAn, and FHWA LCA Pave.

---

## How to cite

If you use this code or data, please cite the manuscript and the archived release:

> Mostatab, S., Zeigham, M., Uhde Yildirim, S., Okte, E., Tseng, E., Ozer, H., & Al-Qadi, I. L. Extending Environmental Product Declarations to Pavement Management Through Network-Level Life Cycle Assessment. *Road Materials and Pavement Design* (submitted).

The same network, decision tree, performance models, and prioritization strategies were used in companion economic and probabilistic analyses of this network (Yildirim et al., 2026; Zeigham et al., 2026).

---

## Acknowledgments

The authors acknowledge:

- Steven Olmsted and Maria Burton-Sunder of the Arizona Department of Transportation;
- Curt Turgeon and Emil Bautista of the Minnesota Department of Transportation.
