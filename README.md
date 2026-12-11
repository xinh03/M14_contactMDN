# M14-contactMDN: cold-start MMP Δ-activity prediction

Public code snapshot of **M14-contactMDN**, the best-performing cold-start
model in the M14 study: the M14-B5 backbone plus OT-hybrid cross-attention,
hop/MORGAN and Uni-Mol side adapters, and a contact-MDN auxiliary branch.

The repository contains **source code, configuration, and scripts only**. It
does not contain model weights, datasets, feature caches, contact caches,
ligand LMDBs, or prediction files.

## Model

```text
M14-B5 backbone
  + OT_HYBRID cross-attention in all three cross blocks
  + hop/MORGAN side adapter
  + Uni-Mol 128-d protein/ligand side adapter
  + contact-MDN auxiliary branch
```

All three additions are zero-initialised residuals, so training starts from
the exact M14 baseline and learns the increments.

### M14-B5 backbone

- GraphMVP atom features (300 → 384) and molecular graph encoder.
- Frozen ESM-2 mean/max → 2-layer Perceiver → 16 × 384 protein latents.
- Three bidirectional interaction layers with three cross blocks each.
- Multi-scale fragment readout → 1,936-d pair representation.
- Endpoint-conditioned Gaussian head (`μ`, `σ`) and five-class CDF output.
- B5 loss: detached mean/scale Gaussian NLL, Huber, decoupled loss terms.

### OT-hybrid cross-attention

A log-domain Sinkhorn transport plan is computed with cosine cost
(`epsilon=0.1`, 20 iterations, balanced marginals). The OT branch runs in
parallel with the original softmax cross-attention and is added through a
zero-initialised gate. The transport plan is row-normalised before use.

### hop/MORGAN side adapter

`[hop 16, Morgan 256, context 256] → Linear 576→64 → SiLU → Dropout →
Linear 64→384`, with the output projection zero-initialised. The 16-d hop
features and 256-d Morgan fingerprint come from the V5 MORGAN feature bank.

### Uni-Mol branch

The branch consumes the 128-d L2-normalised protein and ligand embeddings
shipped with the LigUnity release (ESM2-35M protein encoder and Uni-Mol ligand
encoder):

```text
[p(128), l(128), p⊙l(128), cos(p,l)(1)]
  → LayerNorm → Linear 385→64 → SiLU → Dropout → Linear 64→384
```

The 64→384 projection is zero-initialised. This is a side residual, not a
full LigUnity model or a pocket-ranking ensemble. LigUnity release weights and
embedding caches are not bundled. The code retains the historical
`ligunity_*` identifiers and `USE_LIGUNITY` flag for checkpoint/config
compatibility; the architecture branch is the Uni-Mol branch.

### contact-MDN branch

A contact mixture-density branch over ligand-atom ↔ all-atom-pocket contacts:

- top-8 contacts per ligand atom;
- 12 RBF contact-distance centres;
- 5-Gaussian mixture over contact distances;
- auxiliary atom/bond reconstruction terms;
- `contact_aux_weight=0.05`, zero-initialised gate;
- side bias added to the A/B fragment readout.

The contact cache is a PBCNet2 template-aligned complex sidecar and is **not**
included; build it with `experiments/contact_mdn/scripts/build_contact_cache.py`.

## Recipe

`run_config.txt` records the reference run:

```text
mode=hybrid module=ot_hybrid seed=42 epochs=80 batch=4096
```

Reported runs use seeds `42 / 1234 / 4321`, 80 epochs, batch size 4096.

## Reported cold-start result

M12 `sequence_cluster_cold`, full-116 evaluation, 3 seeds
(`42 / 1234 / 4321`), mean ± sd:

| R² | MAE | Spearman | NDCG@3 | lift | AUROC | AUPRC |
|---:|---:|---:|---:|---:|---:|---:|
| −0.0199 ± 0.0095 | 0.5123 ± 0.0033 | 0.2620 ± 0.0085 | 0.6353 ± 0.0129 | +0.0655 | 0.6162 ± 0.0088 | 0.2800 ± 0.0109 |

NDCG is anchor NDCG@3 with `min_size=10`; lift is relative to chance 0.5698.
The model is not uniformly better on every seed/metric; see the accompanying
study for full comparisons.

## Layout

```text
m13-m14-reproduction/bioisostere-m14/
  src/bioisostere_pipeline/       # M14 model, contact-MDN, OT loader, data
  scripts/application/            # training entrypoints
  configs/                        # JSON configs
src/bioisostere_pipeline/coldstart/ot/
                                  # Sinkhorn and transport attention
scripts/coldstart/run_ot_m14.sh   # train + validation evaluation
scripts/coldstart/evaluate_ot_m14.py
experiments/contact_mdn/scripts/  # contact cache, context bank, queues
docs/                             # contact-MDN and optimizer notes
run_config.txt                    # exact reference recipe
```

## Environment

```bash
pip install -r m13-m14-reproduction/bioisostere-m14/requirements-model.txt
```

Data, GraphMVP/ESM-2 caches, V5 hop/MORGAN features, Uni-Mol/LigUnity embeddings, and
contact caches are not included. The runner's default `ROOT` is an internal
path; override it.

## Train

```bash
ROOT=$PWD \
BATCH_SIZE=4096 \
EPOCHS=80 \
USE_HOP_MORGAN=1 \
USE_LIGUNITY=1 \
USE_CONTACT_MDN=1 \
CONTACT_AUX_WEIGHT=0.05 \
CONTACT_CACHE=/path/to/contact_cache/train \
bash scripts/coldstart/run_ot_m14.sh hybrid 42
```

Additional environment variables for feature roots:

```text
HOP_MORGAN_TRAIN_DIR, HOP_MORGAN_VALIDATION_DIR
LIGUNITY_TRAIN_DIR, LIGUNITY_VALIDATION_DIR
CONTACT_CACHE
```

Outputs go to `repro-m14/train/m14-b5-hybrid-seed42-e80-hopmorgan-ligunity-contactmdn/`
by default.

## Notes

- M14-contactMDN is an architectural variant of M14-B5, not a separate
  pretraining run.
- The contact-MDN and Uni-Mol branches require external feature/cache
  construction; missing caches will fail at startup rather than silently
  disabling the branch.
- No license is granted by default; contact the repository owner before
  redistribution.
