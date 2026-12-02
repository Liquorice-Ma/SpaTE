# SpaTE

**Learning-Based Traffic Engineering from Sparse Traffic Observations in LEO Satellite Constellations**

Linhui Wei, He Ma, Yumei Wang, and Guangteng Fan

SpaTE allocates traffic across candidate paths in low Earth orbit satellite networks using sparse flow measurements. It represents missing measurements with learnable mask embeddings, uses gated message passing between paths and links, and combines recent traffic observations with current path features through cross-attention. An optional refinement step uses link loads estimated from same-source traffic observations.

The paper evaluates SpaTE on population-weighted (POP) and GDP-weighted traffic matrices on the same 1,584-satellite constellation. The evaluation metric is realized maximum link utilization (MLU), calculated using the full demand volumes at test time.

## Download and setup

Download the [SpaTE source archive](./SpaTE_GitHub_code_only_20261202.zip). It contains the model, experiment and plotting scripts, dependency list, and a detailed run guide. Traffic traces and topology inputs are supplied locally by the user.

From the repository root after cloning, or from the directory containing the downloaded archive, run:

```bash
unzip SpaTE_GitHub_code_only_20261202.zip -d spate-code
cd spate-code
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Install PyTorch, `torch-scatter`, and `torch-sparse` for the allocator. The README inside the archive provides a CUDA setup example.

## Run an experiment

Supply a local `.npz` file with a `tm` array of shape `(101, 1584, 1584)` and the matching directed NetworkX node-link topology JSON. The paper setup uses 2,000 Mbps per directed link.

```bash
python experiments/prepare_data.py --trace pop \
  --traffic /path/to/pop.npz --topology /path/to/pop-topology.json

python experiments/reproduce.py --trace pop --suite main \
  --method ours --rho 0.1 --seed 42
```

Use `--trace gdp` with the corresponding GDP input files for the other traffic matrix. Each completed run writes per-snapshot results and mean test MLU under `outputs/`. The `initial`, `components`, and `refinement` suites run the corresponding controls and ablations. Use `collect_results.py` and `plot_results.py` to summarize and plot completed runs.

## License and acknowledgments

See the [MIT License](./LICENSE). SpaTE builds on [Teal](https://github.com/harvard-cns/teal) by Xu et al. (ACM SIGCOMM 2023). The source archive includes the original license notice. If you use this code in research, please cite the SpaTE manuscript and acknowledge Teal.
