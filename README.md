# IEEE Diffusion Workshop — Diffusion Augmentation + Agentic RAG

This repo contains:
1) An **APS failure prediction pipeline** (data prep → optional failure clustering → diffusion-based minority augmentation → cost-sensitive evaluation), and  
2) A standalone **RAG demo** using **Ollama + Chroma**, upgraded with **agentic fallback web search** (DuckDuckGo + Trafilatura) to automatically expand the knowledge base when retrieval is weak.

---

## Repository contents

### Notebooks (recommended run order)

**APS pipeline**
- `01_DataExploration_Preprocessing_TUTORIAL.ipynb`  
  Loads raw APS CSVs, cleans + imputes, scales, runs PCA, saves processed datasets.
- `02_Failure_Clustering_TUTORIAL.ipynb` *(optional)*  
  Explores whether the failure class contains sub-types (clustering + visualization).
- `03_Diffusion_Minority_Augmentation_TUTORIAL.ipynb`  
  Trains a diffusion model on failure-only PCA vectors and generates synthetic failures.
- `04_Cost_Sensitive_Evaluation_TUTORIAL.ipynb`  
  Trains baseline vs augmented models and selects a cost-minimizing threshold.

**RAG demo**
- `90_Llama_RAG_WebURL_TUTORIAL_AGENTIC.ipynb`  
  Builds a RAG system from a seed URL + a persisted Chroma vector DB, and adds **agentic fallback search**:
  - Try retrieving context from Chroma
  - If context is too thin → web search → extract text → ingest → retry retrieval → answer

---

## Recommended folder layout

