# Stepan Kharitonov

**Machine Learning Engineer · NLP, information retrieval and scientific computing**

I build search systems for internal documents and evaluate where retrieval and generation fail. I also write C++ solvers for pulmonary biomechanics. I study Mathematical Modeling at Perm National Research Polytechnic University and expect to graduate in 2029.

[GitHub](https://github.com/stepkhop) · [Telegram](https://t.me/kra23z) · [Email](mailto:stepanharitonov01@gmail.com)

## Experience

### ZaAI | LLM/RAG Engineer

*August 2026 to present*

I develop ZaAI-know, an internal Telegram assistant that answers staff questions using company documents.

- Fine-tuned **Gemma 4 12B** to classify presentation slides by type. Built a PPTX parser that extracts text, tables and charts for the knowledge base.
- Combined keyword search with **BGE-M3** vector retrieval in **Qdrant**. The language model runs locally through Ollama, selects relevant passages and answers with citations.
- Implemented document-level access filters and verified generated quotations against source passages. Added a model-based check that scores answers from 1 to 10 and flags potential hallucinations.
- Integrated **faster-whisper** to transcribe audio recordings.

### Federal Research Center, Rospotrebnadzor | Research Software Developer

*September 2025 to present*

I built a **C++ finite-element and finite-volume solver** to estimate where inhaled dust settles over a breathing cycle. The model couples deformation of lung tissue with airflow through its pores. I used finite elements for tissue mechanics, solved the implicit pressure system with BiCGSTAB and calculated airflow across cell faces using Darcy’s law.

I implemented finite-volume dust transport on a mesh of **36,994 tetrahedra** and calculated deposition rates for **20 airway generations**. In the simulation, 1 µm particles settled an average of **20.4 mm** from the nearest bronchial inlet, compared with **7.7 mm** for 10 µm particles. I co-authored a paper on the ventilation model presented in Perm in May 2026. [Conference paper, p. 247](https://fcrisk.ru/sites/default/files/upload/conference/3159/fcrisk_conf_2026-05_materials-1.pdf#page=247)

<details>
<summary>Solver implementation</summary>

- The tetrahedral mesh has 7,572 nodes. Diaphragm motion drives a four-second breathing cycle, with atmospheric pressure prescribed at 18 segmental bronchial inlets.
- Runtime options select the permeability law and enable anatomical segmentation. With segmentation enabled, the model blocks airflow across segment boundaries.
- I fixed two issues affecting the simulated airflow. One produced spurious pressure drops at segment boundaries. The other prevented two segments from receiving air because the source indices used inconsistent numbering.
- The solver exports spatial fields to VTU for ParaView and per-segment time series to CSV. I use Eigen, VTK and OpenMP in the solver and Python to analyse the output.

</details>

### Skolkovo | Python Developer Intern, AI Pulse

*June to September 2026*

I wrote Python adapters for a monitoring system covering five indicators of AI research and education in Russia. Each adapter returns the value, source and collection method for a given year. The shared SQLite schema keeps API results, figures extracted from reports and manual entries traceable through the CSV, PDF and DOCX exports.

I fixed pagination in the **AAAI, DBLP and OpenReview** collectors so they could retrieve records beyond the **1,000-result cutoff**. I also added publication deduplication across sources. A collection run took about **30 seconds**. [AI Pulse repository](https://github.com/stepkhop/skolkovo-pulsAI)

## Projects

### RAGNAROK

*SMILES, 2026 · RAG evaluation*

I built diagnostics to trace retrieval failures across five stages, from document availability and chunking through embedding quality, retrieval and reranking. I implemented **Hit Rate@k, Precision@k, Recall@k, NDCG@k and MRR@k**. On the QASPER development split, adding a cross-encoder reranker to E5 vector search improved **MRR from 0.457 to 0.494** and **Recall@5 from 0.576 to 0.618**.

For generation, I implemented three metrics. **Faithfulness** checks whether the retrieved evidence supports each answer claim using natural language inference (NLI). **Semantic Footprint Coverage** measures which clusters of context claims the answer covers. **Information Density Score** measures claim novelty per token and penalizes repetition. A configurable **Business Score** combines evaluation signals on a scale from 0 to 100.

- My rule-based classifier identified the expected fault in **26 of 30** synthetic scenarios.
- Evaluating **1,000 queries** took about **15 minutes** with the framework’s local metrics, compared with about **two hours** with an LLM judge.
- In a separate experiment, I compared E5 cosine similarity with bidirectional NLI. NLI made **two ranking errors in 626 synthetic pairs** of correct and altered answers.

[Repository](https://github.com/aameliig/RAGNAROK) · [Paper on OpenReview](https://openreview.net/forum?id=L2qddwHELk)

### CHIRON

*Sirius University, November 2026 · OCR for handwritten medical records*

I developed an interface for comparing each line of OCR output with the original scan. I introduced **semCER** into the evaluation. To compute it, I apply the same text normalization to the prediction and reference, then recompute the character error rate.

I evaluated post-correction with general and medical dictionaries and morphological analysis on the same **500 handwritten lines**.

| Metric | Raw OCR | After correction |
| --- | ---: | ---: |
| Word error rate | 27.35% | **25.00%** |
| semCER | 5.31% | **5.22%** |
| Exact line matches | 349/500 | **358/500** |
| Total processing time | 4.565 s | 4.573 s |

### Zeroth-order fine-tuning of ResNet18

*SMILES, 2026 · PyTorch*

I fine-tuned an ImageNet-pretrained ResNet18 on CIFAR-100 with a budget of **256 training forward passes**. At each step, I estimated the gradient using two loss evaluations at opposite random perturbations (SPSA), then updated the weights with Adam. I trained the replacement classifier head first and unfroze selected layers in the final residual block.

The original ImageNet head scored **4.12%** top-1 accuracy in the project evaluation. The replacement head scored **3.18% before fine-tuning** and **21.47% after 128 optimization steps**. [Code and evaluation](https://github.com/stepkhop/Solving-the-problem-on-SMILE)

### Modeling paraffin deposition in oil wells

*LUKOIL-Siberia, 2024 to 2025 · scikit-learn*

I compared polynomial degrees 1 through 10 on experimental paraffin deposition data and selected a **fourth-degree polynomial approximation**. On a random holdout of **860 measurements**, the polynomial had **62% lower RMSE** than linear regression.

| Model | Holdout RMSE | Holdout R² |
| --- | ---: | ---: |
| Linear regression | 0.01519 | 0.976 |
| Fourth-degree polynomial | **0.00576** | **0.996** |

The work received first-degree diplomas at the *New Look at the World* and *Chemistry, Ecology and Urban Studies* conferences. [Code and dataset](https://github.com/stepkhop/Modeling-of-paraffin-deposition-processes)

### Earlier projects

- **Aortic valve leaflet tracking.** I used Python to track leaflet motion across frames in echocardiography videos and analyse the resulting time series. The project reached the final of Central University’s technical project competition in 2025.
- **VR training simulator for a refinery desalting unit.** On a team project for LUKOIL-Permnefteorgsintez, I coordinated development, built the Unity scene from engineering drawings and modeled equipment in Blender. I implemented VR navigation and equipment interactions for Oculus and HTC Vive. The team designed the simulator to link operator actions to process responses in UniSim Design.

## Tools

| Area | Tools |
| --- | --- |
| ML and data | Python, PyTorch, scikit-learn, NumPy, pandas |
| Search and language models | Qdrant, BGE-M3, Ollama, Gemma, faster-whisper |
| Scientific computing | C++, Eigen, OpenMP, VTK, ParaView |
| Data and development | SQL, SQLite, REST APIs, Git, Linux, CMake, pytest |
