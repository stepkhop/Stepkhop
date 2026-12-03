# Stepan Kharitonov

**ML Engineer | NLP, information retrieval and scientific computing**

At ZaAI I build search tools for internal documents. At the Federal Research Center I write C++ code to simulate airflow and dust deposition in the lungs. I study Mathematical Modeling at Perm National Research Polytechnic University and expect to graduate in 2029.

[![GitHub](https://img.shields.io/badge/GitHub-stepkhop-24292f?logo=github&logoColor=white)](https://github.com/stepkhop) [![Telegram](https://img.shields.io/badge/Telegram-kra23z-1677a5?logo=telegram&logoColor=white)](https://t.me/kra23z) [![Email](https://img.shields.io/badge/Email-Contact-326456?logo=gmail&logoColor=white)](mailto:stepanharitonov01@gmail.com)

[Experience](#experience) · [RAGNAROK](#ragnarok) · [CHIRON](#chiron) · [ResNet18](#spsa) · [LUKOIL](#oil) · [Toolbox](#tools)

<a name="experience"></a>

## 🧰 Experience

### ZaAI · LLM/RAG Engineer

*August 2026–present*

ZaAI-know lets staff ask questions about company documents in Telegram. I wrote the PPTX parser to extract text, tables and charts, and fine-tuned **Gemma 4 12B** to classify slides. For recordings, I integrated **faster-whisper**.

The search combines keyword matches with **BGE-M3** embeddings in **Qdrant**. I added permission filters so each user can retrieve only documents they can access. Gemma runs locally through Ollama, selects passages and cites them in its answer. The assistant checks quotations against the source text. A separate model-based check scores answers from 1 to 10 and flags possible hallucinations.

### Federal Research Center, Rospotrebnadzor · Research Software Developer

*September 2025–present*

I wrote a **C++ solver** to estimate how far inhaled dust travels before it settles. I calculated deposition rates for **20 airway generations** and used them to simulate dust transport on a mesh of **36,994 tetrahedra**. Over one simulated breathing cycle, 1 µm particles settled an average of **20.4 mm** from the nearest bronchial inlet. For 10 µm particles, that distance was **7.7 mm**.

I used finite elements for lung tissue deformation, finite volumes for dust transport and BiCGSTAB for the implicit pressure system. I computed airflow across cell faces using Darcy’s law.

```math
\mathbf{v}_f=-\frac{k}{\mu}\nabla p
```

I co-authored a paper on the ventilation model presented in Perm in May 2026. [Conference paper, p. 247](https://fcrisk.ru/sites/default/files/upload/conference/3159/fcrisk_conf_2026-05_materials-1.pdf#page=247)

<details>
<summary>Mesh, boundary conditions and implementation</summary>

- The mesh has 7,572 nodes. Diaphragm motion drives a four-second breathing cycle, with atmospheric pressure at 18 segmental bronchial inlets. At runtime I can switch permeability laws or block flow across anatomical segment boundaries.
- I fixed two airflow errors. One caused spurious pressure drops at segment boundaries. In the other, inconsistent source indices cut off flow to two segments.
- The solver uses Eigen, OpenMP and VTK. It writes spatial fields to VTU for ParaView and per-segment time series to CSV for analysis in Python.

</details>

### Skolkovo · Python Developer Intern, AI Pulse

*June–September 2026*

I wrote Python collectors for five indicators of AI research and education in Russia. For each value, I stored the year, source and collection method in SQLite. The CSV, PDF and DOCX exports retain those fields, so readers can trace a number back to an API, a report or a manual entry.

I fixed pagination in the **AAAI, DBLP and OpenReview** collectors so they could retrieve more than **1,000 records**, and added deduplication for papers listed by multiple sources. A collection run took about **30 seconds**. [AI Pulse repository](https://github.com/stepkhop/skolkovo-pulsAI)

## 🔬 Projects

<a name="ragnarok"></a>

### RAGNAROK

*SMILES, 2026 · RAG evaluation*

I wrote checks for five places a search can fail: the document collection, chunking, embeddings, retrieval and reranking. My rule-based classifier identified the expected fault in **26 of 30 synthetic scenarios**.

I implemented Hit Rate@k, Precision@k, Recall@k, NDCG@k and MRR@k. On the QASPER development split, reranking E5 vector search results with a cross-encoder raised **MRR from 0.457 to 0.494** and **Recall@5 from 0.576 to 0.618**.

I average over queries $Q$ with at least one relevant passage. For each query $q$, $R_q$ is the set of relevant passages, $T_q^k$ the top $k$ results and $r_q$ the rank of the first relevant result. A miss in the top $k$ contributes zero to MRR@k.

```math
\mathrm{Recall}@k=\frac{1}{|Q|}\sum_{q\in Q}\frac{|T_q^k\cap R_q|}{|R_q|}
```

```math
\mathrm{MRR}@k=\frac{1}{|Q|}\sum_{q\in Q}\frac{\mathbf{1}[r_q\le k]}{r_q}
```

I implemented three metrics for generated answers:

- **Faithfulness** uses natural language inference (NLI) to check each claim against the retrieved passages.
- **Semantic Footprint Coverage** groups claims from the passages into clusters and measures how many of those clusters the answer covers, weighted by cluster size.
- **Information Density Score** measures how much new information each claim adds per token and penalizes repetition.

The **Business Score** combines evaluation metrics on a scale from 0 to 100. Users can change the weights.

The local metrics scored **1,000 queries in about 15 minutes**. An LLM judge took about two hours. In a separate comparison with E5 cosine similarity, bidirectional NLI misranked **2 of 626 synthetic pairs** of correct and altered answers. [Code](https://github.com/aameliig/RAGNAROK) · [Paper](https://openreview.net/forum?id=L2qddwHELk)

<a name="chiron"></a>

### CHIRON

*Sirius University, November 2026 · Handwritten medical OCR*

Our team released **Sirius OCR**, a collection of Russian OCR datasets. It includes medical text crops paired with transcriptions. The dataset card lists the medical splits by experiment and gives the source of the school-notebook data. [Datasets and splits](https://huggingface.co/datasets/mariklolik228/sirius-ocr-datasets/tree/399c47528717be5c0ef22483d63a727bf915e7bd)

I built a review interface that shows each OCR line beside its scan. I also introduced **semCER** and implemented it for CHIRON. It applies the same normalization $N$ to the reference $y_i$ and prediction $\hat y_i$ before computing their Levenshtein distance $d$. I also report raw CER because normalization can hide a missing decimal comma in a dosage.

```math
