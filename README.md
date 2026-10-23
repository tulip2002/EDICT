# EDICT
Effector Domain Identification via Context-aware Transformers — prediction and de novo design of plant transcriptional effector domains.

EDICT predicts whether a 40-residue protein tile acts as a transcriptional activation domain (AD) or repression domain (RD) in plants, and how strongly it represses. EDICT-D, a class-conditional denoising diffusion model trained on the same landscape, generates new effector domains from scratch, with optional motif-constrained sampling.

Both models were trained on the RAISIN landscape: 73,456 40-aa tiles spanning all 2,408 splice isoforms of the 1,862 rice transcription factor genes, assayed in planta, from which 2,280 ADs and 4,049 RDs were annotated.

Code and models accompanying: A rice effector domain landscape enables de novo design of plant transcriptional repressors (2026).

**What this repository provides**

| Input | Output |
| EDICT-AD | 40-aa sequence	P(activation domain) |
| EDICT-RD | 40-aa sequence	continuous repression z-score (lower = stronger); a binary classifier variant is also provided |
| EDICT-D | desired activity class (± a repressor motif)	new 40-aa sequences |

