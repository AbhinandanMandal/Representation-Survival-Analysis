# Visual Representation Survival Analysis

**Do vision model representations degrade uniformly as models get smaller, or do different capabilities collapse at different rates?** This project runs a battery of ten complementary evaluation methods — from linear probing to spectral analysis — across a range of vision models to map out *which* aspects of a learned representation survive compression, and which break first.

---

## Key Features

- **10-method evaluation suite** covering the full spectrum of representation quality:
  - **Linear probing** — tests linear separability of embeddings
  - **k-NN evaluation** — measures natural neighborhood/cluster structure
  - **Retrieval analysis** — Recall@3 / Recall@5 / Recall@7 across model scales
  - **Clustering analysis** — KMeans / DBSCAN with NMI, ARI, and Silhouette scoring
  - **UMAP visualization** — side-by-side embedding-space plots per model
  - **Robustness analysis** — cosine similarity under noise, occlusion, blur, and rotation
  - **Representation drift** — embedding-space displacement under corruption
  - **Spectral analysis** — eigenvalue decay, rank collapse, and effective rank of the embedding covariance
  - **Centered Kernel Alignment (CKA)** — cross-model representational similarity (e.g., DINO vs. TinyCLIP)
  - **Scaling law fitting** — representation quality vs. model size across all metrics above
- **Model-agnostic evaluation harness** — plug in any vision backbone that returns embeddings
- **Reproducible reports** — per-model and cross-model comparison outputs (plots + metrics tables)
- **Designed for constrained compute** — runs on a single GPU (e.g., Kaggle T4)

<!-- ASSUMPTION: adjust the two bullets above if your harness/report format differs -->


> *More to add later basis as the project goes on*



