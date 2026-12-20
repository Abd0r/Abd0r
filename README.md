# Syed Abdur Rehman Ali

`17 · India · self-taught` · independent AI researcher

[GitHub](https://github.com/Abd0r) · [X](https://x.com/SyedAbdurR2hman) · [Hugging Face](https://huggingface.co/Abd0r) · [PyPI](https://pypi.org/user/SyedAbdurR2hman/) · [ORCID](https://orcid.org/0009-0004-6611-2918) · [Email](mailto:ra2157218@gmail.com) · [Sponsor](https://github.com/sponsors/Abd0r)

## Work

### [ FEA ] Free Electron Absorption Architecture

Transistor-free computing on hydrogen-terminated silicon. Electrons hop along bare-dimer dangling-bond wires; blocks capture single electrons incoherently, and storage is kept alive by in-fabric error-correcting refresh — memory and logic share the same atoms.

**Current revision: V4 (`v4.0.0`) — a first-principles device contract. All results are simulations; nothing here has been fabricated or measured.**

- **Pattern stability (DFT + HTST):** single DBs on half-passivated dimers flip 15–32×/yr at 82 °C; bare-dimer sites have no side to flip. The neighbouring-H damage hop is uphill (1.683 eV in, 0.326 eV uphill, 1.357 eV back) and self-heals: under 10⁻⁴ damaged over 10 yr up to 110 °C (neutral, g = 2).
- **Wire transport:** π* hopping t = 188 meV (DFT); 0.27–0.35 µm (3C-SiC) to 0.92–1.97 µm (Si) wires, 1.5–9 ps transit.
- **Thermal broadening:** σ = 139 meV at 300 K on Si → coherent logic retired; incoherent capture + destructive read/write-back; capture-state contract λ_c ≤ 60–95 meV.
- **Storage:** DFT bare-dimer reorganisation energy λ = 0.36 eV (PBE). PC4 [4,3]⁴ peeling needs 23,040 ops/Word vs 126,816 for BCH(120,64) (5.5× fewer), closing 300 K retention for 0.5–1 ns steps (ceiling 28.8–32.1 °C; PC4 [5,4]⁴: 49.7–57.1 °C). Wider-gap route at λ = 0.05 eV (3C-SiC): τ ≈ 4.8×10⁷ s at 300 K.
- **Density:** 7.68 × 16.1 nm pitch (2.8 meV budget); 5.38 × 15.36 nm Si and 3.70–4.93 × 11.70–14.17 nm 3C-SiC with 10 nm image-charge screening; 70 % array area efficiency → 0.89–1.44 TB in 16 stacked 3C-SiC layers.
- **Logic:** 3-step dual-rail NAND at 5.9 aJ / 12.6 ns (adiabatic) or 21.5 aJ / 3.6 ns (fast); 283 / 78 TOPS/W local INT8 MAC.
- **Whole chip:** 16-zone-group 24 h electro-thermal solver → Si gaming-ambient margin up to 69 °C (phone), 77 °C (laptop), 78 °C (desktop) at λ_s = 1.5 eV.

Still open: capture state on Si, 300 K electron–phonon scattering along the wire, 3D buried-gate electrostatics, wafer-scale atomic lithography. No independent group has reproduced these calculations. Headline numbers from earlier revisions (e.g. 2.34 TB, 9.54 GHz, 52 ms retention) are superseded and withdrawn by V4.

[Repository](https://github.com/Abd0r/FEA) · [Zenodo v4.0.0](https://doi.org/10.5281/zenodo.24948304) · [Concept DOI](https://doi.org/10.5281/zenodo.21902251)

### [ QUATRIX ] Q-Compass + SAVO

Three attention projections instead of four. Content routes through a rank-*r* `state ⊙ action` matrix grounded in RL navigation. 16× smaller KV-cache than standard attention at ≤1.6 ppl penalty. Trains across text, vision, audio, world states, and cancer genomics under one block class. Validated at small scale only.

[Repository](https://github.com/Abd0r/quatrix) · [PyPI](https://pypi.org/project/quatrix/) · [Zenodo — Quatrix](https://doi.org/10.5281/zenodo.19839718) · [Zenodo — Q-Compass](https://doi.org/10.5281/zenodo.19104202)

### [ ANM ] Artificial Neural Mesh V0

Modular multi-agent cognitive architecture. 12 specialized domain experts collaborating through Web-of-Thought reasoning.

[Repository](https://github.com/Abd0r/Artificial-Neural-Mesh-V0) · [Zenodo](https://zenodo.org/records/17664259)

### [ GEKO ] Gradient-Efficient Knowledge Optimization

Fine-tuning that skips samples the model already knows. Compute is routed to hard samples; mastered ones are frozen. Up to 80% compute savings at scale.

[Repository](https://github.com/Abd0r/GEKO) · [PyPI](https://pypi.org/project/gekolib/) · [Demo](https://huggingface.co/spaces/Abd0r/GEKO) · [Zenodo](https://zenodo.org/records/18177743)

### [ CS ] Porcupine

Safe autonomous AI agent, terminal-first. Sub-agents with live Web-of-Thought messaging, Ask/Normal/Auto permission modes, a fail-closed safety gate, evidence-backed learning with rollback, MCP client, 64 skills across 18 stacks — one npm package. Published harness results: Aider Polyglot 86.2%, Terminal-Bench 80.8% (DeepSeek V4 Flash).

[Repository](https://github.com/Abd0r/porcupineai) · [npm](https://www.npmjs.com/package/@porcupineai/porcupineai)

### [ NANOG1 ] Cancer Foundation Model

~200–300M parameter model trained on multimodal oncology data (histopathology, radiology, TCGA) via Quatrix. Still training, still loading.

## Notes

Study notes in [Abd0r/Notes](https://github.com/Abd0r/Notes): [C Theory (self-taught)](https://github.com/Abd0r/Notes/tree/main/C%20Theory%20(Self%20Thaught)) · [C++](https://github.com/Abd0r/Notes/tree/main/C%2B%2B)
