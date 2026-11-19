# OMEGA / GENESIS v4.0: A Unified Local-First Computational Platform for Artificial Life, Synthetic Spiking Neuroscience, Multi-Modal Inheritance, and Counterfactual Eco-Evolutionary Science

**Author:** Kai Piper — Independent Computational Science & Synthetic Neuroscience Laboratory (`kai9987kai`)  
**Platform Version:** `4.0.0` | **Primary Simulation Subsystem:** `GENESIS` | **License:** MIT  
**Repository:** `https://github.com/kai9987kai/sonapse-OMEGA`

---

> ### Scientific Scope & Evidence Boundaries Declaration
> All neural, neuromodulatory, synaptic-plasticity, Active Inference, Synaptic Homeostasis Hypothesis (SHY), epigenetic, somatic-engram, cultural, referential-signaling, holobiont, and Red Queen modules implemented in OMEGA / GENESIS are **explicit, bounded mathematical and computational abstractions** designed for reproducible *in-silico* hypothesis testing. OMEGA does **not** claim biological fidelity, pharmacological or clinical validity, human-level general intelligence, or machine consciousness. Every mechanism is documented alongside its exact equations, parameter bounds, conservation invariants, and empirical scope limits.

---

## Abstract

Experimental research spanning artificial life, developmental and spiking neuroscience, multi-channel inheritance, and ecosystem dynamics frequently fragments across isolated simulators: single-file browser sandboxes with non-reproducible random state, abstract population ordinary differential equations without individual energy budgets, or deep reinforcement learning environments lacking heredity and ecological stoichiometry. **OMEGA / GENESIS v4.0** unifies these domains inside a deterministic, local-first scientific runtime written in Python 3.12 and coupled via FastAPI and WebSockets to an offline-vendored Three.js WebGL2 Research Observatory.

Across four architectural generations (`v1.0` through `v4.0`), OMEGA enforces a fixed $\Delta t = 1/60\text{ s}$ scientific timestep decoupled from visualization, six domain-isolated `PCG64` random streams (`environment`, `genetics`, `neural`, `exploration`, `events`, `reproduction`), closed planetary mass-energy proxy conservation across soil minerals, plant biomass, detritus, and organism reserves, strict demographic census conservation ($N_{\text{introduced}} + N_{\text{births}} - N_{\text{deaths}} = N_{\text{living}}$), and bit-exact SHA-256 snapshot replay determinism. Upon this substrate, organisms combine five distinct inheritance and adaptation channels—(1) a typed 15-locus genome with 12 developmental regulatory priors generating four selectable connectome topology families (`modular`, `small_world`, `fractal_hierarchical`, `random_erdos`), (2) reversible transgenerational epigenetic chromatin methylation ($0.55\times$ parental retention without altering `genome_hash`), (3) non-genetic horizontal/vertical cultural traditions requiring multi-lineage ratification, (4) four-guild holobiont microbiome symbiogenesis, and (5) an 8-bit antigenic Red Queen immune memory with $0.35\times$ maternal transfer—paired with four-region Leaky Integrate-and-Fire (LIF) spiking connectomes, neuromodulator-gated spike-timing-dependent plasticity (STDP), neural branching criticality ($\sigma$), rest-phase SHY synaptic downscaling, Sharp-Wave Ripple (SWR) reverse replay, peripheral somatic engrams guiding post-lesion connectome regeneration, discrete context-grounded referential communication, and Expected Free Energy Active Inference.

For causal scientific inference, OMEGA introduces a non-mutating paired-seed suite of ten named protocols (`GEN-001` through `GEN-010`), sign-flip permutation significance testing with bootstrap 95% confidence intervals, exact $2^4 = 16$ subset-factorial Shapley memory-carrier attribution, non-destructive Prometheus somatic regeneration assays, four-lens one-change assumption Sensitivity Audits, and Chrono-Twin counterfactual snapshot timeline branching. Even with all v4.0 biological and cognitive loops active, lossless hot-path vectorization achieves **$110.57\text{ ms/tick}$ ($9.04\text{ ticks/s}$)** at 100 organisms and scales linearly across 500 organisms (`46/46` automated tests passing across 14 validation modules).

---

## 1. Introduction & Architectural Philosophy

### 1.1 Motivation: Unifying Disconnected Paradigms

Modern computational biology and synthetic intelligence research often study individual pieces of adaptive agency in isolation:
1. **Aggregate ecological models** track trophic biomass densities with differential equations, omitting spatial foraging bottlenecks, finite perceptual horizons, and individual genetic-neural variation.
2. **Reinforcement learning and Active Inference testbeds** evaluate policy optimality in static Markov Decision Processes where genomes, developmental priors, immune loads, and transgenerational memory do not exist.
3. **Browser-based artificial-life visualizations** tightly couple numerical stepping to `requestAnimationFrame` delta timers, mixing visual jitter with stochastic biological draws and hindering systematic multi-seed ablation studies.

OMEGA (**Primary Simulation Subsystem: GENESIS**) resolves this split by separating a deterministic, headless Python/NumPy/PyTorch scientific engine from its real-time WebGL2 observatory. Researchers can execute multi-seed comparative protocols headlessly via `omega.py`, serialize SHA-256-verified snapshots, branch counterfactual twin realities without perturbing an ongoing run, or inspect any organism's live connectome, epigenome, holobiont guild, and $2^4$ Shapley memory decomposition interactively at `http://127.0.0.1:8000`.

### 1.2 Core Engineering Invariants

Five architectural invariants govern every module in the platform:

1. **Decoupled Fixed-Timestep Clock (`engine/time_manager.py`, `engine/scheduler.py`):** Scientific state advances in strict increments of $\Delta t = 1/60\text{ s}$ across a 16-stage deterministic pipeline. Browser FPS never alters $\Delta t$ or stochastic draws.
2. **Domain-Isolated Pseudorandomness (`engine/deterministic_rng.py`):** Each domain receives an independent `numpy.random.PCG64` generator keyed deterministically via `SHA-256(f"OMEGA:{master_seed}:{stream_name}")` across six named streams: `environment`, `genetics`, `neural`, `exploration`, `events`, and `reproduction`. Perturbing visual jitter or adding an experimental event probe cannot shift genetic mutations or neural plasticity.
3. **Closed Mass-Energy & Census Accounting (`engine/simulation.py`, `ecology/nutrient_cycles.py`):** Planetary matter is tracked explicitly across `soil.nutrients`, `plant_biomass`, `soil.detritus`, and individual living energy reserves, accompanied by a per-tick census invariant:
   $$N_{\text{introduced}} + N_{\text{births}} - N_{\text{deaths}} = N_{\text{living}}$$
4. **Strict Developmental vs. Lifetime Separation (`organisms/development.py`, `evolution/inheritance.py`):** Offspring inherit typed `Genome` loci and developmental regulatory priors (`regulatory_weights`); lifetime `Connectome` STDP weights, actor-critic weights, episodic memory traces, and working memory buffers are never Lamarckian-copied into offspring DNA or `genome_hash`. Non-genetic transgenerational channels (epigenetic marks, maternal immune antibodies, and optional vertical culture) remain explicitly segregated and inspectable.
5. **Clean-Room MIT Architectural Synthesis:** As documented in [`documentation/INTEGRATION_AUDIT.md`](../documentation/INTEGRATION_AUDIT.md), OMEGA synthesizes mathematical and architectural insights inspected across MIT and Apache-2.0 prior repositories—spanning multi-stream `PCG64` determinism (`DIAMOND-SIM`, `EvoSim 6.1`), computational abstraction honesty (`Sonapse-LAB`), 4-region STDP connectomes (`NEUROWEAVE-LAB`, `SYNAPSE-ATLAS`), Active Inference planning (`OMNIS-COGNITIVE`), connectome topology comparison (`sonapse-evo`), lesion bypass repair & somatic engrams (`morpheus`, `FAULTLINE`, `prometheus-alpha`), SWR replay & eDNA sentinels (`SONAPSE-CONNECTOME`), SHY criticality (`ODDITY-LAB`, `Mnemorph`), $2^k$ memory-carrier archaeology (`MEMORY-CARRIER-OBSERVATORY`), cultural ratification (`TESSERA`, `NEUROHIVE`), assumption auditing (`Causeway`), epigenetic chromatin marks (`MVM-Metabolic-Virtual-Machine`, `GenesisEngine`), referential communication mutual information (`CROSSWIRE`, `Supermix-Aether`), and twin-world counterfactual branching (`Chrono-Gravity`, `COUNTERFORM`)—while rejecting GPL-3.0 code reuse in favor of clean-room modular MIT implementations.

---

## 2. Biophysical Environment, Spatial Signal PDEs & Closed Conservation Laws

### 2.1 Procedural Terrain, Biomes & Habitat Fragmentation

Space is modeled over a toroidal or bordered 2D terrain grid ($64 \times 64$ default in observatory runs; $48 \times 48$ in rapid multi-seed sweeps) paired with continuous 2D organism coordinates $(x, z) \in [0, W) \times [0, H)$ (`environment/terrain.py`). Terrain elevation $H(x, z)$ combines five sinusoidal/noise octaves with carved river channels and basins:

$$H(x, z) = \sum_{k=0}^{4} a_k N(f_k x, f_k z) - \operatorname{channel}(x, z) - \operatorname{basin}(x, z)$$

with persistence $0.5$ and lacunarity $2.05$, partitioning cells into six biomes (`deep_water`, `shallow_water`, `riparian`, `grassland`, `forest`, `alpine`).

To support metapopulation fragmentation and wildlife corridor experiments (**GEN-007** and live interventions), v3.0 introduced configurable East/West terrain barriers (`barrier_mode` $\in \{\text{none}, \text{split\_wall}, \text{corridor\_bridge}\}$). Impassable barrier cells enforce reflective movement boundaries on continuous locomotion and act as zero-flux masks on diffusive spatial signal stencils.

### 2.2 CFL-Clamped Climate, Hydrology & Stigmergic Signal Fields

Atmospheric temperature $T(x, z, t)$, soil moisture $M(x, z, t)$, and v2.0 spatial ecological feedback fields $S_k(x, z, t)$ (`environment/temperature.py`, `environment/hydrology.py`, `environment/spatial_fields.py`) evolve on the grid via 5-point Neumann Laplacian diffusion with seasonal sinusoidal forcing:

$$\frac{\partial T}{\partial t} = D_T \nabla^2 T + Q_{\text{relax}}, \qquad \frac{\partial M}{\partial t} = D_M \nabla^2 M + P - E, \qquad \frac{\partial S_k}{\partial t} = D_k \nabla^2 S_k - \lambda_k S_k + I_k(x, z, t)$$

where numerical stability is guaranteed at every step by an explicit Courant–Friedrichs–Lewy (CFL) clamp:

$$\alpha = \min\!\left(\frac{D\,\Delta t}{\Delta x^2},\; 0.20\right)$$

Four stigmergic fields couple individual actions to collective environmental state:
- `fear`: deposited by predator kills and predatory pursuits, generating an adaptive **Ecology of Fear** landscape (`gradient_at`).
- `food_trail` and `alarm_signal`: transient foraging and distress pheromones diffused across passable terrain cells.
- `niche_memory`: slowly decaying terrestrial trace deposited by grazing activity that augments local moisture capacity (`niche_moisture_bonus`).

### 2.3 Primary Production & Closed Nutrient-Energy Budget

Vegetation biomass $B(x, z, t)$ (`environment/vegetation.py`) grows multiplicatively as a product of bounded environmental response curves $[0, 1]$ for light $f_L(L)$, moisture $f_W(W)$, soil mineral nutrients $f_N(N) = N / (N + 2)$, and Gaussian thermal optimality $f_T(T) = \exp\!\left(-\frac{1}{2}\left(\frac{T - T_{\text{opt}}}{\sigma_T}\right)^2\right)$:

$$G = G_{\max}\, f_L(L)\, f_W(W)\, f_N(N)\, f_T(T)\, \left(1 - \frac{B}{B_{\max}}\right)$$

Nutrient mass follows explicit book-keeping across `soil.nutrients`, `plant_biomass`, and `soil.detritus` (`environment/soil.py`): plant uptake subtracts directly from `soil.nutrients`; plant senescence, grazing losses, and organism carcasses enter `soil.detritus`, which mineralizes back into `soil.nutrients`. Meanwhile, organism reserves evolve via:

$$E_{t+1} = \operatorname{clip}\!\left(E_t + E_{\text{intake}} - E_{\text{basal}} - E_{\text{movement}} - E_{\text{cognition}} - E_{\text{reproduction}},\; 0,\; E_{\max}\right)$$

where sexual reproduction debits parent energy directly (`reproduction_energy_transfer_fraction` + `offspring_birth_cost_overhead`) rather than creating energy *ex nihilo*.

---

## 3. Multi-Modal Inheritance Architecture

A defining research hypothesis tested by OMEGA v4.0 is how fast phenotypic plasticity, medium-timescale transgenerational smoothing, social transmission, microbiome symbiosis, and slow genetic assimilation interact under sudden environmental stress. Figure 1 summarizes the five parallel inheritance and adaptation channels separated inside every organism.

```text
               ┌────────────────────────────────────────────────────────────┐
               │                     PARENTAL ORGANISM(S)                   │
               └─┬──────────────┬─────────────────┬──────────────┬──────────┘
                 │ (1) Genetic  │ (2) Epigenetic  │ (3) Maternal │ (4) Holo-
                 │ Crossover +  │ 0.55x Chromatin │ Immune 0.35x │ biont 4-Guild
                 │ Mutation     │ Marks (No DNA Δ)│ Cross-Imm.   │ Symbiosis
                 ▼              ▼                 ▼              ▼
        ┌────────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────────┐
        │ Typed 15-Locus │ │ 4 Reversible │ │ 8-Bit Antigen│ │ Endosymbiont   │
        │ Genome + 12    │ │ Marks m ∈[0,1│ │ Memory Map   │ │ Guild + Symb.  │
        │ Reg. Priors    │ │ (Basal/Therm)│ │ w_k = 0.35m_k│ │ Index S_holo   │
        └────────┬───────┘ └──────┬───────┘ └──────┬───────┘ └───────┬────────┘
                 │                │                │                 │
                 ▼                ▼                ▼                 ▼
        ┌─────────────────────────────────────────────────────────────────────┐
        │               OFFSPRING DEVELOPED PHENOTYPE & LIFETIME              │
        │   + Channel (5): Non-Genetic CulturalCommons (Horizontal/Vertical)  │
        │   + Lifetime Neural Weights W^learn (Strictly Non-Lamarckian DNA)   │
        └─────────────────────────────────────────────────────────────────────┘
```

### 3.1 Genetic & Developmental Connectome Channel (`organisms/genome.py`, `organisms/development.py`)

Each organism carries a validated Pydantic `Genome` containing **15 continuous core loci** in $[0.01, 1.0]$ (`body_size`, `metabolic_efficiency`, `movement_speed`, `visual_range`, `sensory_sensitivity`, `learning_rate`, `memory_capacity`, `exploration_bias`, `social_tendency`, `predator_awareness`, `reproductive_efficiency`, `environmental_tolerance`, `hidden_neurons`, `recurrent_density`, `plasticity_rate`), **12 developmental regulatory weights** in $[-2.0, 2.0]$, auxiliary trait loci, trophic role (`herbivore`, `predator`, `omnivore`), and a deterministic 16-character SHA-256 `genome_hash`.

Speciation (`evolution/speciation.py`) tracks Euclidean genetic distance $d(G_a, G_b) = \sqrt{\frac{1}{n}\sum_i (g_{ai} - g_{bi})^2}$, biodiversity tracks binned heterozygosity proxy $H = 1 - \sum_i p_i^2$ (`evolution/genetic_diversity.py`), and spatial division tracks Wright's fixation index proxy across West ($x < W/2$) and East ($x \ge W/2$) halves:

$$F_{ST} = \operatorname{clip}\!\left(\frac{\mathrm{Var}_{\text{total}} - \frac{N_W \mathrm{Var}_W + N_E \mathrm{Var}_E}{N_{\text{total}}}}{\mathrm{Var}_{\text{total}}},\; 0,\; 1\right)$$

Behavioral diversity is indexed via an $8 \times 8$ **MAP-Elites** Quality-Diversity archive (`evolution/qd_archive.py`), while genetic assimilation is measured via **Baldwin Alignment** (`evolution/baldwin.py`), comparing developmental actor priors $\mathbf{w}_{\text{innate}}$ with lifetime learned actor weights $\mathbf{w}_{\text{learned}}$ (cosine similarity and L2 plasticity shift).

### 3.2 Epigenetic Chromatin Regulation & Transgenerational Washout (`organisms/epigenetics.py`)

Introduced in v4.0 (`MVM-Metabolic-Virtual-Machine` & `GenesisEngine` inspirations), every organism carries four reversible chromatin methylation marks $\mathbf{m}_t = [m_{\text{therm}}, m_{\text{metab}}, m_{\text{imm}}, m_{\text{plast}}] \in [0, 1]^4$ governed by first-order relaxation plus thresholded physiological stress drives:
- $m_{\text{therm}}$ increases when $|T_{\text{env}} - T_{\text{opt}}| > 0.75\,T_{\text{tol}}$ and expands effective thermal tolerance by $(1 + 0.30\,m_{\text{therm}})$.
- $m_{\text{metab}}$ increases under starvation stress ($E / E_{\max} < 0.38$) and reduces basal energy expenditure by $(1 - 0.18\,m_{\text{metab}})$ (`organisms/metabolism.py`).
- $m_{\text{imm}}$ activates when infected or under high physiological stress ($> 0.35$), adding $+0.18\,m_{\text{imm}}$ to antigenic pathogen cross-immunity.
- $m_{\text{plast}}$ activates under sustained world-model prediction error ($e_t > 0.18$).

Mean chromatin condensation $C_{\text{chrom}} = \frac{1}{4}\sum_k m_k$ classifies heterochromatin states ($C_{\text{chrom}} \ge 0.25$). Upon reproduction, offspring inherit attenuated parental marks:

$$\mathbf{m}_{\text{child}} = 0.55\,\bar{\mathbf{m}}_{\text{parents}}$$

(zeroed below $0.01$), enabling rapid multi-generation stress buffering that naturally washes out when stress subsides—without ever altering `genome_hash`.

### 3.3 Cultural Commons & Multi-Lineage Ratification (`evolution/culture.py`)

To separate social learning from genetic evolution (**GEN-005**), `CulturalCommons` maps organism observations onto 16 discrete context keys (`f{0,1}t{0,1}h{0,1,2}w{0,1}`). When an organism experiences step reward $r > 0.035$, it may originate a context-action convention. Same-trophic-role neighbors adopt higher-reward conventions horizontally with probability $p_{\text{horiz}} = 0.25\,g_{\text{social}}$, and optionally vertically ($p_{\text{vert}} = 0.85$) when `cultural_vertical_enabled` is active. Crucially, a tradition becomes **`ratified`** only when independently adopted across $\ge 2$ distinct founder lineages with cumulative payoff $> 0.05$, applying an additive behavioral prior (`+0.28` ratified, `+0.14` unratified) and expiring automatically if inactive for $> 300$ ticks with zero adopters.

### 3.4 Holobiont Microbiome Symbiogenesis (`ecology/holobiont.py`)

In v4.0, each organism hosts an endosymbiont community summarized by `symbiosis_index` $S_{\text{holo}} \in [0.05, 1.0]$ and a dominant metabolic guild $g \in \{\text{cellulolytic}, \text{proteolytic}, \text{immunogenic}, \text{thermophilic}\}$. Symbiosis relaxes toward ecologically enriched targets $0.35 + 0.15\,\text{niche\_memory} + 0.04\,\text{soil\_nutrients}$ under healthy states and decays into dysbiosis ($S_{\text{holo}} < 0.30$) under infection or severe hunger ($E/E_{\max} < 0.22$). Functionally, healthy `symbiosis_index` scales herbivore grazing assimilation by $(0.92 + 0.16\,S_{\text{holo}})$ (`ecology/herbivores.py`) and boosts pathogen cross-immunity by $+0.12\max(0, S_{\text{holo}} - 0.5)$.

### 3.5 Red Queen Antigenic Co-Evolution & Maternal Immune Transfer (`ecology/disease.py`)

Pathogens are represented as 8-bit antigenic strings $s \in [0, 255]$. Each organism derives an innate antigen $a_o \in [0, 255]$ from its `genome_hash[:2]` and stores up to six decaying adaptive immune memory entries $m_k$. Normalized Hamming bit distance $d_H$ governs cross-immunity:

$$I(o, s) = \operatorname{clip}\!\left(\max\!\left(0.25\,e^{-d_H(a_o, s)/2.2},\; \max_k m_k\,e^{-d_H(k, s)/2.2}\right) + 0.18\,m_{\text{imm}} + 0.12\max(0, S_{\text{holo}} - 0.5),\; 0,\; 1\right)$$

Transmission risk scales as $\max(0.08, 1 - 0.85\,I(o, s))$, with single-bit pathogen antigenic mutation occurring at probability $p_{\text{mut}} = 0.14$ on transmission. Upon birth, mothers transfer transient non-genetic immunity at $0.35\,m_k$ (`>= 0.05` threshold).

---

## 4. Synthetic Spiking Neuroscience, Criticality, Sleep Consolidation & Somatic Regeneration

### 4.1 Multi-Region LIF Connectome & Topology Families (`cognition/connectome.py`, `cognition/neuron.py`)

Each organism develops a four-region directed signed spiking network (`sensory` $\to$ `association` / `memory` $\to$ `motor`) supporting four selectable developmental priors (**GEN-002**): `modular`, `small_world`, `fractal_hierarchical`, and `random_erdos`. Membrane potentials follow Leaky Integrate-and-Fire dynamics:

$$\tau_m \frac{dV}{dt} = -(V - V_{\text{rest}}) + R I, \qquad V \ge V_{\text{th}} + \theta_{\text{adapt}} \implies \text{spike},\; V \leftarrow V_{\text{reset}}$$

Synapses strictly preserve Dale's Law signs ($\text{sgn}(w_e) \in \{-1, +1\}$) across lifetime plasticity. To quantify developmental vs. experience-driven structural drift, OMEGA v4.0 computes a 16-bin regional `wiring_fingerprint()` over all 16 directed `(src_region, dst_region)` pairs and measures base-2 Jensen–Shannon divergence against the organism's innate birth connectome (`wiring_jsd_from_innate()` $\in [0, 1]$).

### 4.2 Neuromodulated STDP, Branching Criticality ($\sigma$) & SHY Sleep Downscaling

Synaptic plasticity (`cognition/plasticity.py`) implements pair-based STDP modulated by computational dopamine (TD reward error) and acetylcholine (attentional novelty):

$$\Delta w = \begin{cases} A_+ \exp(-\Delta t/\tau_+), & \Delta t > 0 \\ -A_- \exp(\Delta t/\tau_-), & \Delta t < 0 \end{cases}$$

To investigate sleep homeostasis and critical dynamics (**GEN-006**), `Connectome` tracks an exponential moving average of the neural branching ratio $\sigma_t = \min(3.0, S_t / S_{t-1})$ and avalanche size $\hat{A}_t$. Sustained waking criticality deviation adds physiological fatigue ($\Delta f = 0.015\,|\hat{\sigma}_t - 1.0|\,\Delta t$). Whenever an organism selects `rest` on every sixth tick (`consolidate_sleep_cycle`), OMEGA triggers **SHY synaptic downscaling** alongside **Sharp-Wave Ripple (SWR)** reverse prioritized episodic replay (`consolidate_rest_replay`):

$$w_e \leftarrow \operatorname{clip}\!\left(c(\hat{\sigma})\,w_e,\; w_{\min}, w_{\max}\right), \qquad c(\hat{\sigma}) = \begin{cases} 0.94 & \text{if } \hat{\sigma} > 1.08 \\ 1.03 & \text{if } \hat{\sigma} < 0.82 \\ 0.985 & \text{otherwise} \end{cases}$$

decaying adaptive firing thresholds $\theta_{\text{adapt}} \leftarrow 0.85\,\theta_{\text{adapt}}$ and gently pulling $\hat{\sigma}$ toward $1.0$.

### 4.3 Predictive World Model, RL & Active Inference Expected Free Energy

Six selectable cognitive controllers operate over the 10D sensory vector (`decision_system.py`): `random`, `fixed_rule`, `q_learning`, `actor_critic`, `hybrid_neural_rl`, and `active_inference`. A linear online predictive world model (`world_model.py`) computes bounded prediction surprise $e_t = \min(\|s_{t+1} - \hat{s}_{t+1}\|_2^2, e_{\max})$ and curiosity reward $r_{\text{int}} = \eta\,e_t$. Under `active_inference` (`cognition/planning.py`), Expected Free Energy $G(a)$ scores $H$-step rollouts combining pragmatic homeostatic risk (hunger, thirst, threat vs. critic value) minus epistemic state-action novelty $U(s, a) = (1 + N(s, a))^{-1/2}\min(2, 0.5 + 0.5\,\hat{\sigma}_e^2)$:

$$G(a) = \tau \sum_{h=1}^{H} \gamma^{h-1} \Big(w_{\text{threat}} \hat{s}_{\text{threat}} + w_{\text{hunger}} \hat{s}_{\text{hunger}} + w_{\text{thirst}} \hat{s}_{\text{thirst}} - 0.35 V(\hat{s}_h)\Big) - w_{\text{epi}} \sum_{h=1}^{H} \gamma^{h-1} U(s_{h-1}, a_{h-1})$$

### 4.4 Prometheus Somatic Engrams & Autonomous Lesion Repair (`cognition/repair.py`, `engine/scheduler.py`)

When high-degree association/memory hubs are synthetically lesioned (**GEN-003**, **GEN-009**), `autonomous_repair_step` detects synaptic deficits and grows compensatory bypass edges from active sensory/association sources to under-driven targets. Inspired by `prometheus-alpha`, v4.0 equips organisms with a peripheral 6-action motor **somatic engram** $\mathbf{e}_t \in [-1.5, 1.5]^6$ (`ACTION_NAMES` = `forage`, `drink`, `rest`, `flee`, `hunt_or_mate`, `explore`) updated extracellularly on every executed step (`engine/scheduler.py`):

$$e_{a, t} = \operatorname{clip}\!\left(0.985\,e_{a, t-1} + 0.015\,(4\,r_t + m_{a, t}),\; -1.5,\; 1.5\right)$$

During post-lesion repair, when `somatic_engram_enabled` is active, new bypass motor weights scale by $(1 + 0.35\,e_a)$ and actor biases relax toward $\mathbf{e}_t$ (`0.82 * b_actor + 0.18 * e`), allowing non-neural peripheral traces to steer connectome regrowth toward preserved behavioral preferences.

### 4.5 Emergent Referential Signaling & Causal Flip Attribution (`cognition/communication.py`)

To distinguish mere noise broadcasts from causally effective communication (**GEN-010**), `CommunicationHub` tracks four ecological contexts (`food_rich`, `threat_high`, `water_need`, `social_contact`) and four discrete channel symbols (`food_call`, `alarm_cry`, `water_beacon`, `rally_chirp`) over an empirical $4 \times 4$ contingency table, reporting channel entropy $H(S)$ and mutual information in bits:

$$I(C; S) = \sum_{c, s} p(c, s)\log_2\!\frac{p(c, s)}{p(c)p(s)}$$

Crucially, during receiver action selection (`CognitiveSystem.decide`), the controller explicitly tests whether adding `comm_hint` (scaled by `0.24 * social_tendency`) alters `argmax(logits)`, recording exact **causal receiver decision flips** and flip rate rather than assuming signal utility.

---

## 5. Causal, Counterfactual & Open-Ended Experimental Methodology

### 5.1 Ten Paired-Seed Protocols (`GEN-001`–`GEN-010`), Statistical Rigor & Sensitivity Audits

OMEGA executes all comparative experiments (`experiments/protocols.py`, `experiments/paired_seeds.py`) over **distinct matched random seeds** across arms with deterministic multiprocessing (`parallel_workers`), reporting per-metric paired differences alongside non-parametric **sign-flip permutation p-values** (`perm_p`), paired Cohen's $d_z$, bootstrap 95% confidence intervals, and discrete `evidence_verdict` (`supported`, `null`, `inconclusive` — avoiding false certainty on underpowered short horizons):

| Protocol ID | Research Question / Arms Compared | Primary Channels Isolated |
|---|---|---|
| `gen_001` | Learning vs. Evolution (`evolution_only`, `learning_only`, `evolution_and_learning`) under mid-run climate shift | Genetic selection + lifetime RL/STDP |
| `gen_002_topology` | Structural Connectome Priors (`modular`, `small_world`, `fractal_hierarchical`, `random_erdos`) | Graph clustering, modularity & adaptation |
| `gen_003_lesion_repair` | 35% High-Degree Hub Lesion (`intact`, `lesioned_no_repair`, `lesioned_autonomous_repair`) | Compensatory bypass synaptogenesis |
| `gen_004_active_inference` | Six Controllers (`random`, `fixed_rule`, `q_learning`, `actor_critic`, `hybrid_neural_rl`, `active_inference`) | EFE planning + SWR prioritized replay |
| `gen_005_culture_baldwin` | Social vs. Genetic Inheritance (`no_culture`, `horizontal_only`, `full_ratified`, `culture_no_evolution`) | Multi-lineage cultural ratification |
| `gen_006_sleep_criticality` | Sleep Homeostasis (`waking_only`, `swr_replay_only`, `full_sleep_shy_and_swr`) | Branching $\sigma$, SHY downscaling, SWR |
| `gen_007_trophic_red_queen` | Trophic Cascades & Landscapes (`intact`, `predator_removal_cascade`, `fragmented_wall`, `wildlife_corridor`) | Red Queen 8-bit immunity & $F_{ST}$ |
| `gen_008_epigenetic_baldwin` | Epigenetic Plasticity Bridge (`genetic_only`, `epigenetic_no_mutation`, `full_epigenetic_baldwin_bridge`) | Chromatin methylation & $0.55\times$ washout |
| `gen_009_prometheus_regeneration` | 55% Severe Lesion Recovery (`intact`, `no_repair`, `naive_repair`, `somatic_regen`) | Peripheral somatic engram repair |
| `gen_010_holobiont_communication` | Symbiosis & Signaling (`azoic_mute`, `holobiont_only`, `referential_comm_only`, `full_coupled`) | 4-guild microbiome & $I(C;S)$ flips |

Every major claim can be stress-tested via `experiments/sensitivity.py` across four one-change assumption lenses: `baseline`, `high_mutation_2x` ($p_{\text{mut}} = 0.56$), `resource_scarcity` ($G_{\max} = 0.14$), and `metabolic_stress` (`basal_rate` $= 0.72$), classifying findings automatically as `robust`, `assumption_sensitive`, `null`, or `abstained_extinction`. Additionally, **Critical Slowing Down (`AC(1)` + variance ratio)** and **noisy Sentinel eDNA sampling** (`ecology/early_warning.py`), plus **Bedau–Packard cumulative genotype activity ($A_{\text{cum}}$) and Multi-Scale Path Divergence (`mspd_score`)** (`evolution/open_endedness.py`), monitor regime transitions and open-ended innovation.

### 5.2 $2^4 = 16$ Shapley Memory-Carrier Archaeology & Prometheus Regeneration Assay

Rather than single-substrate leave-one-out ablation (which misses inter-carrier epistasis), `run_memory_carrier_ablation` (`cognition/memory_assay.py`) forks an isolated deep clone of an organism's live `CognitiveSystem` across **all $2^4 = 16$ coalition subsets** $S \subseteq \{0, 1, 2, 3\}$ of the four memory substrates (`working_memory`, `episodic_memory`, `synaptic_stdp`, `actor_critic_learned`). Let $v(S) = \mathrm{TV}(P_{\text{intact}} \| P_S) = \frac{1}{2}\sum_{a=1}^{6}|P_{\text{intact}}(a) - P_S(a)|$. Each substrate $i$ receives its exact coalition Shapley attribution and epistatic synergy:

$$\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(4 - |S| - 1)!}{4!}\,\big(v(S \cup \{i\}) - v(S)\big), \qquad \Delta_{\text{synergy}} = v(N) - \sum_{i=0}^{3} v(\{i\})$$

Similarly, `run_prometheus_regeneration_assay` applies an identical $65\%$ high-degree hub connectome lesion plus actor attenuation (`0.45 * w_actor`, `0.25 * b_actor`) to twin clones, contrasting naive repair against somatic-engram-guided repair via memory retention $\mathrm{Retention} = \operatorname{clip}(1 - \mathrm{TV}_{\text{somatic}} / \mathrm{TV}_{\text{lesioned}}, 0, 1)$.

### 5.3 Chrono-Twin Counterfactual Timeline Branching (`engine/counterfactual.py`)

Given any live simulation state, `run_counterfactual_branch` serializes a verified snapshot and runs two bit-identical parallel timelines (`sim_base` vs. `sim_cf`) over a configurable horizon ($5$–$60$ ticks), injecting exactly one counterfactual intervention into `sim_cf`: `predator_extinction`, `climate_shock_plus_8c`, `epigenetic_reset`, `corridor_opening`, `communication_blackout`, or `pathogen_wave`. Trajectory divergence is quantified as:

$$D_{L2} = \sqrt{\frac{1}{T}\sum_{t=1}^{T}\left[\left(\frac{\Delta N_t}{N_{B,t}}\right)^2 + \left(\frac{\Delta \bar{E}_t}{\bar{E}_{B,t}}\right)^2 + \left(\frac{\Delta B_t}{B_{B,t}}\right)^2\right]}$$

accompanied by deltas in population ($\Delta N$), mean energy ($\Delta \bar{E}$), plant biomass ($\Delta B$), Shannon diversity ($\Delta H'$), discrete impact verdict (`high_causal_impact`, `moderate_divergence`, `invariant`), and a 16-character SHA-256 verification receipt.

---

## 6. Verified Empirical Results & Computational Scaling

### 6.1 CPU Scaling Across Architectural Generations (`v1.0`–`v4.0`)

Table 1 summarizes verified CPU wall-clock benchmarks executed via `python omega.py bench --ticks 30` on Python `3.12.10` + NumPy `2.4.3` on a single CPU host (`64x64` grid, $\Delta t = 1/60\text{ s}$, full LIF connectome + STDP + WorldModel + Actor-Critic + Episodic Memory per agent; see [`documentation/PERFORMANCE.md`](../documentation/PERFORMANCE.md)).

| Platform Generation | Init Population | Final Living | Ticks | Init Time (s) | Run Time (s) | Latency (ms / tick) | Throughput (ticks / s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **v1.0 Baseline** | 100 | 100 | 30 | 0.5490 | 1.7491 | 58.30 | 17.15 |
| **v1.0 Baseline** | 300 | 300 | 30 | 0.4011 | 5.4065 | 180.22 | 5.55 |
| **v1.0 Baseline** | 500 | 496 | 30 | 0.6605 | 9.4736 | 315.79 | 3.17 |
| **v2.0 Full Stack** (+ Signals, SWR, Active Inf., QD, CSD) | 100 | 100 | 30 | 0.9157 | 3.4136 | 113.79 | 8.79 |
| **v2.0 Full Stack** | 300 | 300 | 30 | 0.9830 | 10.6234 | 354.11 | 2.82 |
| **v2.0 Full Stack** | 500 | 496 | 30 | 1.5057 | 18.7738 | 625.79 | 1.60 |
| **v3.0 Full Stack** (+ SHY Criticality, Culture, Red Queen, $F_{ST}$) | 100 | 100 | 30 | 1.0111 | 3.4036 | 113.45 | 8.81 |
| **v3.0 Full Stack** | 300 | 300 | 30 | 0.8913 | 11.4005 | 380.02 | 2.63 |
| **v3.0 Full Stack** | 500 | 494 | 30 | 1.5033 | 21.0007 | 700.02 | 1.43 |
| **v4.0 Full Stack** (+ Epigenetics, Somatic Engram, Comm, Holobiont, MSPD) | **100** | **100** | **30** | **1.1524** | **3.3172** | **110.57** | **9.04** |
| **v4.0 Full Stack** | **300** | **300** | **30** | **1.0816** | **12.3901** | **413.00** | **2.42** |
| **v4.0 Full Stack** | **500** | **497** | **30** | **1.9030** | **19.9920** | **666.40** | **1.50** |

Lossless `cProfile`-guided vectorization—replacing ~67,000 inner-loop NumPy `.clip` Python wrapper calls with direct `np.maximum`/`np.minimum(..., out=...)` ufuncs, replacing `np.add.at` scatter inside `SynapseNetwork.propagate` with `np.bincount`, caching Dale's-law bounds (`_w_low`/`_w_high`), and eliminating redundant working-memory copies—made **v4.0 faster at 100 organisms (`110.57 ms/tick`, `9.04 ticks/s`) than both v2.0 and v3.0** despite adding five new biological and diagnostic layers.

### 6.2 Observed Observatory Measurements (Seed 42 Live Verification)

During live browser observatory inspection at `http://127.0.0.1:8000` (seed `42`, default biosphere configuration, zero console or API errors), direct instrumentation recorded the following exact empirical readings across OMEGA v4.0's new diagnostic assays:

1. **Multi-Carrier $2^4 = 16$ Shapley Memory-Carrier Attribution (Organism `#1`, intact action = `forage`):**
   - `working_memory`: Shapley $\phi = 0.0392$ ($\mathrm{KL} = 0.0041$) — identified as **`dominant_carrier`**.
   - `synaptic_stdp`: Shapley $\phi = 0.0215$ ($\mathrm{KL} = 0.0020$).
   - `episodic_memory`: Shapley $\phi = 0.0111$ ($\mathrm{KL} = 0.0004$).
   - `actor_critic_learned`: Shapley $\phi = -0.0043$ ($\mathrm{KL} = 0.0004$) — slight negative marginal coalition contribution reflecting redundancy/interaction with STDP & working context on that probe.
   - Epistatic Synergy Index: $\Delta_{\text{synergy}} = -0.0304$ (sub-additive overlapping redundancy across memory carriers).
2. **Prometheus Somatic Regeneration Assay (`65%` high-degree lesion on Organism `#1`):**
   - Severely lesioned policy shift: `lesioned_tv = 0.1658`.
   - Naive bypass repair (3 cycles without somatic engram): `naive_regen_tv = 0.1662`.
   - Somatic-engram-guided regeneration (somatic norm $\|\mathbf{e}\|_2 \in [0.5017, 0.5036]$): `somatic_regen_tv = 0.1268`, achieving **`memory_retention_ratio = 24%`** (`0.24`) and a **`+0.0394` TV somatic recovery advantage** over naive connectome regrowth.
3. **Connectome Drift, Epigenetics, Holobiont, Referential Communication & Open-Endedness:**
   - Regional Connectome Wiring JSD vs. Innate: `0.0172`.
   - Population Mean Chromatin Condensation: `0.0084` (`mean_thermal_mark = 0.000`, `mean_metabolic_mark = 0.016`).
   - Holobiont Microbiome: `mean_symbiosis_index = 0.5645` (`0` dysbiosis organisms, dominant guild `cellulolytic`).
   - Referential Discrete Signaling: mutual information $I(C; S) = 0.9720\text{ bits}$ at channel entropy $H(S) = 1.0756\text{ bits}$ across `26,153` emissions, producing **`3,620` directly measured causal receiver decision flips (`7%` causal flip rate)**.
   - Bedau–Packard & MSPD Open-Ended Evolution: `cumulative_activity = 4958` across `146` unique genome hashes, `novel_activity_fraction = 34%`, $\mathrm{MSPD} = 1.1552$, regime classified as **`open_ended_innovation`**.
4. **Chrono-Twin Counterfactual Branching (`predator_extinction`, horizon = `12` ticks, SHA-256 receipt `f3989ba6d1a7f626`):**
   - Removing apex predators on the branched twin yielded `105` living organisms vs. `124` in the unperturbed baseline ($\Delta = -19$), $\Delta\bar{E} = +9.458$, $\Delta B = -3.48$, $\Delta H' = -0.4418$, and Trajectory Divergence $D_{L2} = 0.18459$ (**`high_causal_impact`**).

### 6.3 Conservation Checks & Automated Validation (`46/46` Passing Tests)

In addition to a 60-tick closed-world conservation smoke test (`Living=95`, `finite=True`, `census_invariant=True`, `soil_nutrients=18333.60`, `plant_biomass=5455.53`, `detritus_pool=170.45`, `organism_energy=10118.06`, `total_matter_proxy=23959.59`), the complete validation suite passes **`46 / 46` tests across 14 modules** (`tests/test_engine.py`, `test_determinism.py`, `test_genetics.py`, `test_neural.py`, `test_cognition_v2.py`, `test_neuro_criticality_assay.py`, `test_ecology.py`, `test_culture_red_queen_meta.py`, `test_spatial_signals.py`, `test_qd_ews.py`, `test_v4_epigenetics_prometheus_cf.py`, `test_experiments.py`, `test_persistence.py`, `test_integration.py`) plus static linter verification (`ruff --select E9,F63,F7,F82`) with zero errors (see [`documentation/VALIDATION.md`](../documentation/VALIDATION.md)).

---

## 7. Limitations, Negative Results & Future Directions

Scientific transparency requires reporting structural bounds alongside positive instrumentation:

1. **Short-Horizon Statistical Nulls:** Paired-seed runs evaluated at small sample counts or short horizons ($30$–$60$ ticks, before multi-generation selection amplifies phenotypic separation) routinely report `inconclusive` or `null` under sign-flip permutation testing (`perm_p >= 0.05`). For example, early-generation chromatin marks (`0.0084` condensation under mild initial conditions) only create statistically strong survival separation over longer multi-generation climate shocks (`GEN-008`, $180$+ ticks).
2. **Spatial & Physical Simplifications:** Grid-based climate and soil dynamics ($64 \times 64$) discretize continuous terrain fluxes, and organism-organism collisions use soft neighbor separation rather than rigid-body polygon mechanics. Metabolic losses convert implicitly to environmental heat while elemental mass recycles strictly across soil, detritus, and flora.
3. **Single-Process CPU Ceiling Above ~1,000 Organisms:** Per-agent NumPy connectomes, world models, and episodic matrices execute interactively at $100$–$500$ organisms (`110.57`–`666.40 ms/tick`) and support process-parallel multi-seed experiments via `ProcessPoolExecutor`, but scaling single worlds to $1{,}000$–$5{,}000$ agents will require batched sparse PyTorch GPU kernels or compiled Cython/Rust state steps.
4. **Future Research Directions:** Key extensions unlocked directly by v4.0's modular architecture include (a) compositional multi-symbol grammar extensions inside `CommunicationHub` measuring combinatorial compositionality vs. holistic signaling, (b) spatial metapopulation epigenetics testing washout persistence across wildlife corridor migrations, and (c) batched GPU tensor execution for thousand-organism co-evolutionary runs over $10^4$+ ticks.

---

## 8. Reproducibility Commands & Technical Documentation Index

To reproduce benchmarks, automated tests, counterfactual timelines, or launch the Research Observatory locally:

```powershell
# Verify all 46 unit, determinism, persistence, and FastAPI integration tests
python -m pytest -v

# Reproduce Table 1 CPU scaling benchmark
python omega.py bench --ticks 30

# Execute paired-seed protocols GEN-008..GEN-010 headlessly
python omega.py experiment --protocol gen_008_epigenetic_baldwin --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_009_prometheus_regeneration --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2
python omega.py experiment --protocol gen_010_holobiont_communication --seeds 11,29,47 --ticks 180 --shift-tick 90 --workers 2

# Run Chrono-Twin counterfactual divergence and 4-lens Sensitivity Audit
python omega.py counterfactual --intervention predator_extinction --seed 42 --ticks 20
python omega.py sensitivity --protocol gen_005_culture_baldwin --seeds 11,29 --ticks 60 --shift-tick 30

# Start local WebGL2 Observatory at http://127.0.0.1:8000
python omega.py serve --host 127.0.0.1 --port 8000
```

Full companion documentation resides in [`documentation/`](../documentation/):
- [`MATHEMATICAL_FOUNDATIONS.md`](../documentation/MATHEMATICAL_FOUNDATIONS.md) — Sections 1–17 exact equation reference
- [`NEURAL_ARCHITECTURE.md`](../documentation/NEURAL_ARCHITECTURE.md) — Connectome, STDP, SHY criticality & Shapley assays
- [`API_REFERENCE.md`](../documentation/API_REFERENCE.md) — FastAPI REST & WebSocket telemetry contract
- [`PERFORMANCE.md`](../documentation/PERFORMANCE.md) — Scaling benchmarks & profiling history
- [`VALIDATION.md`](../documentation/VALIDATION.md) — Test matrix across all 14 suites
- [`INTEGRATION_AUDIT.md`](../documentation/INTEGRATION_AUDIT.md) — Provenance audit of MIT/Apache-2.0 influences
- [`LIMITATIONS.md`](../documentation/LIMITATIONS.md) — Scope boundaries & known constraints
