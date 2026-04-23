# 📓 Mini-Projet Text Mining — Notes & Decisions

> **Sujet** : Comparer K-Means vs Clustering Hiérarchique
> **Embedding** : Word2Vec
> **Dataset 1** : SMS Spam Collection (EN) — 5 572 msgs, 87% ham / 13% spam
> **Dataset 2** : Arabic Sentiment Twitter (AR) — 31 753 tweets, ~50/50 pos/neg

---

## 📋 Decision Log

### D1 — Python Environment
- **Decision**: Use Python 3.13 venv (`.venv`) — gensim has no binary for 3.14
- **Kernel**: `textmining` registered for Jupyter

### D2 — Preprocessing Strategy
- **English**: lowercase → remove punctuation → remove stopwords → lemmatize (WordNet)
- **Arabic**: remove diacritics → normalize alef/ya → remove tatweel → remove emojis/mentions/URLs → remove stopwords
- **⚠️ No stemming for Arabic** initially — ISRIStemmer is too aggressive and degrades Word2Vec quality
- **TODO**: Test with/without stemming, measure impact on clustering metrics

### D3 — Word2Vec Configuration
- **Approach**: Train on own corpus (both datasets are large enough for decent embeddings)
- **Architecture**: Skip-gram (`sg=1`) — better for rare words, our corpora have slang/abbreviations
- **vector_size**: 200 (compromise between quality and training time)
- **window**: 7 (larger context for short texts)
- **min_count**: 2 (filter hapax legomena)
- **epochs**: 20
- **TODO**: Explore using AraVec pre-trained model for Arabic as a comparison

### D4 — Document Embedding
- **Primary**: TF-IDF weighted average of word vectors
- **Baseline**: Simple mean (for comparison)
- **L2 normalize** all doc vectors before clustering — critical for cosine-like behavior with euclidean K-Means

### D5 — Clustering
- **K-Means**: k-means++, n_init=10, test K=2..10
- **Hierarchical**: Ward linkage, euclidean distance
- **⚠️ Arabic dataset**: Subsample to ~8000 docs for hierarchical (O(n³) too slow at 31K)

### D6 — Evaluation
- Use **both** internal (Silhouette, Davies-Bouldin) and external (ARI, NMI) metrics
- We have ground truth labels → external metrics are the primary indicator of quality

---

## 🔬 Exploration Ideas

### E1 — Preprocessing Variations
- [ ] Compare results WITH vs WITHOUT number removal (phone numbers are a spam signal!)
- [ ] Compare WITH vs WITHOUT Arabic stemming (ISRIStemmer)
- [ ] Try keeping hashtag text vs removing entirely
- [ ] Experiment with min token length (2 vs 3 chars)

### E2 — Embedding Alternatives
- [ ] **AraVec Twitter model** for Arabic — pre-trained on same domain (Twitter)
  - Download from: https://github.com/bakrianoo/aravec
  - Should significantly improve Arabic embeddings
- [ ] **SIF (Smooth Inverse Frequency)** weighting instead of TF-IDF
  - Paper: Arora et al., "A Simple but Tough-to-Beat Baseline for Sentence Embeddings"
  - Implementation: weight = a / (a + freq(w)), then remove 1st principal component
- [ ] **Min-Max pooling** — concatenate min & max across each dimension → 2×vector_size features
- [ ] Compare CBOW vs Skip-gram on both datasets

### E3 — Clustering Tuning
- [ ] Test different linkage methods: ward vs complete vs average
- [ ] Try **cosine distance** for hierarchical (instead of euclidean)
- [ ] **MiniBatchKMeans** for speed comparison on Arabic dataset
- [ ] Try K=3,5,7 — maybe there are sub-clusters beyond the 2 known classes
- [ ] Experiment with different random seeds to check stability

### E4 — Visualization Experiments
- [ ] t-SNE with different perplexity values (5, 30, 50)
- [ ] UMAP if installed — often better than t-SNE for global structure
- [ ] PCA variance explained plot — how much variance do first 2 components capture?
- [ ] Arabic wordclouds — need `arabic_reshaper` + `python-bidi` for RTL rendering

### E5 — Advanced (If Time Permits)
- [ ] **DBSCAN** as a 3rd clustering method (density-based, no need to specify K)
- [ ] **Gaussian Mixture Models** — soft clustering alternative to K-Means
- [ ] Effect of dataset **balancing** (undersample ham in spam dataset)
- [ ] **Doc2Vec** (Paragraph Vectors) instead of averaging Word2Vec
- [ ] Cross-lingual: train Word2Vec on combined corpus — do languages cluster separately?

---

## 🐛 Known Issues & Gotchas

### G1 — Gensim + Python 3.14
- gensim 4.4.0 C extensions fail to compile on Python 3.14
- **Workaround**: `.venv` with Python 3.13

### G2 — Arabic Console Encoding
- `print()` of Arabic text fails on Windows cp1252 console
- **Workaround**: `sys.stdout.reconfigure(encoding='utf-8')` or save to file

### G3 — Hierarchical Clustering Memory
- 31K docs × 200 dims → distance matrix = 31K × 31K × 8 bytes ≈ **7.7 GB RAM**
- **Solution**: Subsample OR use `AgglomerativeClustering` with `connectivity` parameter

### G4 — Spam Dataset Imbalance
- 87% ham / 13% spam → K-Means will be biased toward the majority class
- Don't expect perfect ARI — the imbalance naturally limits clustering quality
- Consider reporting purity per cluster, not just global metrics

### G5 — OOV Words in Document Vectors
- Some documents may have ALL words out of vocabulary → zero vector
- Must handle gracefully: either drop those docs or assign to nearest cluster
- Log how many docs are zero-vector after embedding

---

## 📊 Results Tracker

### Spam Dataset (EN)

| Experiment | Embedding | K | Algorithm | Silhouette | ARI | NMI | DB Index | Notes |
|---|---|---|---|---|---|---|---|---|
| Baseline | Mean W2V | 2 | K-Means | | | | | |
| Baseline | Mean W2V | 2 | Hierarchical | | | | | |
| TF-IDF weighted | TF-IDF W2V | 2 | K-Means | | | | | |
| TF-IDF weighted | TF-IDF W2V | 2 | Hierarchical | | | | | |

### Arabic Tweets Dataset (AR)

| Experiment | Embedding | K | Algorithm | Silhouette | ARI | NMI | DB Index | Notes |
|---|---|---|---|---|---|---|---|---|
| Baseline | Mean W2V | 2 | K-Means | | | | | |
| Baseline | Mean W2V | 2 | Hierarchical | | | | | |
| TF-IDF weighted | TF-IDF W2V | 2 | K-Means | | | | | |
| TF-IDF weighted | TF-IDF W2V | 2 | Hierarchical | | | | | |

---

## 📅 Progress Log

| Date | What was done | Next steps |
|---|---|---|
| 2026-04-23 | Project setup, env creation, plan written | Build notebook, run EDA |
| | | |
