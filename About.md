# OMEGA — Unified Artificial Life, Evolutionary Intelligence & Synthetic Neuroscience Platform

**Primary simulation subsystem:** `GENESIS`  
**Version:** `4.0.0`  
**Owner:** Kai Piper  
**License:** MIT  

OMEGA is a local-first scientific simulation and observatory platform combining spatially explicit artificial life, multi-trophic ecology, typed genetic evolution, synthetic spiking/plastic connectomes, online reinforcement learning, predictive world models, reproducible paired-seed experiments, and a real-time Three.js WebGL2 research observatory.

> **Scientific Scope:** Every neural, neuromodulatory, genetic, and ecological mechanism in OMEGA is a documented computational model with explicit equations, parameter bounds, and conservation checks. OMEGA does not claim biological fidelity, human-level intelligence, or consciousness.

---

## Installation & Startup

### Requirements
- Python `>= 3.11` (verified on Python `3.12.10`)
- Dependencies in [requirements.txt](requirements.txt) (`numpy`, `scipy`, `torch`, `pydantic`, `fastapi`, `uvicorn`, `PyYAML`, `websockets`, `pytest`, `httpx`)
- Local vendored frontend libraries (`three.js` `0.187.0` and `chart.js` `4.6.1`) under `frontend/vendor/` — **no internet connection, cloud account, or API key required**.

### Install

```powershell
python -m pip install -r requirements.txt
```

### Start the Local Observatory Server

```powershell
python omega.py serve --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000` in a modern WebGL2 browser.

### Headless CLI Usage

```powershell
# Run deterministic headless simulation with 100 organisms for 120 ticks
python omega.py run --seed 42 --ticks 120 --population 100 --save-snapshot output/snapshots/cli_run.json

# Run GEN-001 (3-arm paired-seed study with mid-run climate shift)
python omega.py experiment --protocol gen_001 --seeds 11,29,47 --ticks 180 --shift-tick 90

# Run v2.0/v3.0/v4.0 protocols (topology, lesion/repair, Active Inference, culture, SHY criticality, Red Queen, epigenetics, Prometheus regen, holobiont/communication) with multiprocessing
python omega.py experiment --protocol gen_004_active_inference --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_005_culture_baldwin --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_006_sleep_criticality --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_007_trophic_red_queen --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_008_epigenetic_baldwin --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_009_prometheus_regeneration --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_010_holobiont_communication --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2

# Run Chrono-Twin counterfactual timeline branch divergence study
python omega.py counterfactual --intervention predator_extinction --seed 42 --ticks 20

# Run one-change model-assumption sensitivity lens audit across 4 stress lenses
python omega.py sensitivity --protocol gen_005_culture_baldwin --seeds 11,29 --ticks 60 --shift-tick 30

# Run 2D Mutation Rate x Climate Shift parameter sweep
python omega.py sweep --mutation-rates 0.05,0.25,0.55 --deltas 0.0,7.5,13.0 --seeds 11,29 --ticks 80

# Run throughput benchmarks
python omega.py bench --ticks 30
```

### Automated Validation Suite

```powershell
python -m pytest -v
```

---

## Key Subsystems

- **`config/`**: Versioned YAML parameter definitions separated from code (`default.yaml`, `organisms.yaml`, `environment.yaml`, `evolution.yaml`, `cognition.yaml`, `experiments.yaml`).
- **`engine/`**: Fixed-timestep (`dt = 1/60` s) deterministic 16-stage scheduler, 6 isolated `PCG64` RNG streams, deterministic `SpatialHash`, Chrono-Twin counterfactual timeline branching (`engine/counterfactual.py`), entity census conservation (`introduced + births - deaths == living`), and finite-value validator.
- **`environment/`**: Multi-octave fractal terrain with 6 biomes, configurable East/West habitat fragmentation & wildlife corridors (`split_wall`, `corridor_bridge`, `none`) blocking agent movement and pheromone diffusion (`environment/terrain.py`, `environment/spatial_fields.py`), CFL-bounded finite-difference heat, moisture, and spatial signal fields (`fear`, `food_trail`, `alarm_signal`, `niche_memory`), diurnal/seasonal climate cycles, soil mineral & detritus pools, multiplicative plant growth, and configurable natural disturbances.
- **`organisms/` & `evolution/`**: Typed 15-locus `Genome` + 12 regulatory priors + SHA-256 hash, developmental `Connectome` topologies (`modular`, `small_world`, `fractal_hierarchical`, `random_erdos`) kept strictly separate from lifetime learned weights, reversible transgenerational epigenetic chromatin marks (`organisms/epigenetics.py`), homeostatic drive physiology, conserved energy metabolism, sexual crossover + mutation, weighted genetic-distance speciation, `8x8` MAP-Elites behavioral niche archive (`evolution/qd_archive.py`), Baldwin assimilation metrics (`evolution/baldwin.py`), multi-lineage `CulturalCommons` (`evolution/culture.py`), Bedau–Packard evolutionary activity & Multi-Scale Path Divergence (`evolution/open_endedness.py`), East/West metapopulation $F_{ST}$ differentiation (`compute_metapopulation_metrics`), and navigable lineage DAG.
- **`cognition/`**: Multi-region LIF neuron groups, directed signed synapses with 16-bin regional wiring JSD tracking (`connectome.py`), dopamine/ACh-gated STDP & budgeted structural plasticity, neural branching ratio ($\sigma$) & rest-phase SHY homeostatic synaptic downscaling (`consolidate_sleep_cycle`, `homeostatic_sleep_downscale`), synthetic lesion & somatic-engram-guided bypass repair (`cognition/repair.py`), counterfactual $2^4$ Shapley Memory-Carrier Archaeology & Prometheus regeneration assays (`cognition/memory_assay.py`), 4-symbol referential communication with mutual information $I(C;S)$ & causal flip attribution (`cognition/communication.py`), 4 computational neuromodulation channels, working & episodic/associative memory with SWR reverse rest replay (`consolidate_rest_replay`), online predictive world model with bounded curiosity & epistemic uncertainty, and switchable controllers (`random`, `fixed_rule`, `q_learning`, `actor_critic`, `hybrid_neural_rl`, `active_inference`).
- **`ecology/`**: Coupled trophic food web (producers, herbivores, predators, omnivores, decomposers/microorganisms, 8-bit antigenic host–pathogen Red Queen co-evolution with Hamming cross-immunity and transient maternal immune memory in `ecology/disease.py`, plus 4-guild holobiont microbiome symbiogenesis in `ecology/holobiont.py`), closed planetary nutrient budget, Shannon diversity $H'$ / evenness metrics, Critical Slowing Down `AC(1)` early warning monitoring, and noisy Sentinel eDNA surveys (`ecology/early_warning.py`).
- **`experiments/`**: Non-mutating paired-seed experimental suite including **GEN-001** through **GEN-010** (`gen_002_topology`..`gen_010_holobiont_communication`), 2D parameter sweeps (`experiments/sweep.py`), one-change assumption Sensitivity Lens Audits (`experiments/sensitivity.py`), Windows-safe parallel workers (`experiments/parallel_runner.py`), bootstrap 95% CIs, paired Cohen's $d_z$, sign-flip permutation p-values + `evidence_verdict`, and CSV/JSON/Markdown exports.
- **`persistence/`**: Full deterministic JSON + compressed NPZ snapshots with strict finite/schema/SHA-256 verification (backward-compatible with v1.0, v2.0, and v3.0 snapshots) and SQLite experiment/snapshot indexing.
- **`api/` & `frontend/`**: FastAPI REST + WebSocket telemetry server powering a 9-module dark-graphite scientific observatory (`GENESIS v4.0`), interactive `8x8` MAP-Elites heatmap (`qd_viz.js`), Neural Lesion/Repair + $2^4$ Shapley Memory Archaeology + Prometheus Regeneration assays, Cultural Commons + Epigenetic Chromatin + Open-Endedness MSPD views, Red Queen + Holobiont + Referential MI + Habitat Fragmentation / Predator guild intervention controls, 6 Chart.js analytics charts, Sentinel eDNA survey view, 2D Sweep UI, Sensitivity Lens Audit card, Counterfactual Timeline Portal, and Three.js 3D biosphere with barrier/corridor geometry, fear/pheromone overlays, pooled trails, and dynamic weather atmosphere.

---

## Research Paper & Documentation

- **Full Research Paper:** [OMEGA / GENESIS v4.0 Monograph](paper/OMEGA_GENESIS_v4_Paper.md)
- **Mathematical Foundations:** [documentation/MATHEMATICAL_FOUNDATIONS.md](documentation/MATHEMATICAL_FOUNDATIONS.md)
- **Neural Architecture:** [documentation/NEURAL_ARCHITECTURE.md](documentation/NEURAL_ARCHITECTURE.md)
- **Experimental Methodology:** [documentation/EXPERIMENTAL_METHODOLOGY.md](documentation/EXPERIMENTAL_METHODOLOGY.md)
- **Genetics & Evolution:** [documentation/GENETICS_AND_EVOLUTION.md](documentation/GENETICS_AND_EVOLUTION.md)
- **Ecological Models:** [documentation/ECOLOGICAL_MODELS.md](documentation/ECOLOGICAL_MODELS.md)
- **API & WebSocket Reference:** [documentation/API_REFERENCE.md](documentation/API_REFERENCE.md)
- **Performance & Scaling:** [documentation/PERFORMANCE.md](documentation/PERFORMANCE.md)
- **Validation Suite:** [documentation/VALIDATION.md](documentation/VALIDATION.md)
- **Prior Repository Integration Audit:** [documentation/INTEGRATION_AUDIT.md](documentation/INTEGRATION_AUDIT.md)
- **Scientific Scope & Limitations:** [documentation/LIMITATIONS.md](documentation/LIMITATIONS.md)
- **Changelog:** [documentation/CHANGELOG.md](documentation/CHANGELOG.md)
