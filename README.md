<a name="top"></a>

<img src="profile-media/stepan.png" width="100%" alt="Stepan Kharitonov | Machine learning engineer | Deep learning and scientific computing">

I build ML systems and numerical models. My work ranges from training neural networks on a fixed compute budget to measuring where a RAG pipeline loses the evidence for an answer.

[GitHub](https://github.com/stepkhop) · [Telegram @kra23z](https://t.me/kra23z) · [stepanharitonov01@gmail.com](mailto:stepanharitonov01@gmail.com)

[<img src="profile-media/rag.png" width="48%" alt="RAGNAROK: compare retrieval scores">][retrieval-chart] [<img src="profile-media/ocr.png" width="48%" alt="CHIRON: compare OCR error rates">][ocr-chart]

[<img src="profile-media/paper.png" width="48%" alt="Read the RAGNAROK paper on OpenReview">](https://openreview.net/forum?id=L2qddwHELk) [<img src="profile-media/dataset.png" width="48%" alt="Browse the Sirius OCR medical dataset">](https://huggingface.co/datasets/mariklolik228/sirius-ocr-datasets/viewer/medical_folder4_opus/dev)

| | Projects |
| --- | --- |
| **Experience** | [ZaAI](#zaai) · [Lung solver](#lung-solver) · [Skolkovo AI Pulse](#ai-pulse) |
| **ML research** | [RAGNAROK](#rag-evaluation) · [CHIRON](#medical-ocr) · [ResNet18](#resnet) |
| **Engineering** | [Paraffin deposition](#paraffin) · [Refinery VR](#refinery) · [Tensor calculator](#tensor) · [Valve tracking](#valve) · [Bus delays](#volnolom) |

<a name="work"></a>

## Work experience

<a name="zaai"></a>

### ZaAI | LLM Engineer
*August 2026 to present*

I built **ZaAI-know**, a Telegram assistant for our internal archive. Staff use it to find a passage in a report, look up a figure in a slide deck or transcribe a meeting.

- **Slide classification.** I wrote the PPTX parser for text, tables and charts, then fine-tuned **Gemma 4 12B** to identify slide types.
- **Retrieval and answers.** The bot combines keyword search with **BGE-M3** embeddings in **Qdrant**. Gemma runs locally through Ollama, selects passages and cites them. The bot checks each quotation against the source. A separate model check scores the answer from 1 to 10 and flags possible hallucinations.
- **Access and ingestion.** I implemented role-based retrieval and filename anonymization. Staff can also upload a PDF or PPTX for a short or detailed summary, or transcribe a recording with **faster-whisper**. I run inference on our own hardware (NVIDIA A40, 48 GB and V100, 16 GB).

<details>
<summary><b>How the bot finds and verifies a quotation</b></summary>

1. The PPTX reader extracts chart labels and values, table rows and speaker notes from the slide XML. The chunker splits text at sentence boundaries and carries one sentence into the next chunk. It preserves abbreviations such as «т.е.» and «гг.» when splitting Russian text.
2. A query runs against the user’s permitted documents. Gemma scores candidate passages for relevance. The prompt builder budgets space separately for retrieved evidence and conversation history.
3. I check the proposed quotation against a normalized copy of the passage. If the text fails that check, the bot selects a quotation directly from the source. For tables it can return a row with its column labels.

</details>

---

<a name="lung-solver"></a>

### Federal Research Center, Rospotrebnadzor | Research Software Developer
*September 2025 to present*

I wrote a **C++ solver** for airflow and inhaled dust in a deforming lung. It tracks particles through the modeled lung and records where they settle. Over one simulated breath, **1 µm** particles settled an average of **20.4 mm** from the nearest bronchial inlet. For **10 µm** particles, the mean distance was **7.7 mm**.

| Part of the solver | Numerical method |
| --- | --- |
| Lung deformation | Finite elements for hyperelastic tissue. Diaphragm displacement drives a four-second breathing cycle. |
| Airflow | Darcy flux across tetrahedron faces. I solve the implicit pressure system with BiCGSTAB and use LU as a fallback. |
| Dust transport | An upwind finite-volume scheme tracks suspended and deposited dust separately. I calculated size-dependent deposition rates for 20 airway generations. |

<details>
<summary><b>Mesh, permeability and boundary conditions</b></summary>

The mesh has 7,572 nodes and 36,994 tetrahedra, with atmospheric pressure at 18 segmental bronchial inlets. I compared constant permeability with permeability that increases as the tissue expands. A separate switch blocks flow between the 18 anatomical segments (10 right, 8 left). The time step for tissue motion is 2 ms. I moved inlet definitions and boundary conditions into configuration files so I could change the experimental setup without recompiling.

$$
\mathbf{v}_f=-\frac{k}{\mu}\nabla p,\qquad k=k_0\left(\frac{V}{V_0}\right)^2
$$

Here $k$ is permeability, $\mu$ is air viscosity and $V/V_0$ is the local volume ratio. I fixed a face-neighbor error that produced pressure drops at segment boundaries and an indexing error that cut off two inlets. The solver exports spatial fields to VTU for ParaView and per-segment time series to CSV.

</details>

**Dust deposition over one simulated breath**

I ran the same breathing cycle twice for each particle size, first with a single deposition coefficient, then with a coefficient for each airway generation. The values below are shares of inhaled dust mass.

| Particle diameter | Deposited, single coefficient | Deposited, by generation | Exhaled, by generation |
| --- | ---: | ---: | ---: |
| 1 µm | 15.8% | 37.9% | 50.4% |
| 10 µm | 67.8% | 99.7% | 0.3% |

I co-authored the paper on the underlying ventilation model presented in Perm in May 2026. [Conference proceedings, pp. 246–249](https://fcrisk.ru/sites/default/files/upload/conference/3159/fcrisk_conf_2026-05_materials-1.pdf#page=247)

---

<a name="ai-pulse"></a>

### Skolkovo | Python Developer Intern, AI Pulse
*June to September 2026*

I wrote collectors for five indicators of AI research and education in Russia. Each observation in SQLite carries its year, source and collection method. Those fields follow the value into the CSV, PDF and DOCX reports.

OpenAlex supplied publication records. For indicators without an API, the collectors read PDF, HTML or XLSX reports or accepted a manual YAML entry. I fixed pagination in AAAI, DBLP and OpenReview, where results stopped at 1,000 records, added retries with backoff and deduplicated papers across sources.

<details>
<summary><b>The five indicators and the 2026 project snapshot</b></summary>

| Indicator | Recorded value |
| --- | ---: |
| Publications with a Russian affiliation at selected venues | 23 |
| Researchers identified as holding a PhD | 105 |
| School leavers with high exam scores and Olympiad participants | 47,000 |
| Share of researchers under 39 | 46.5% |
| Student researchers at the selected AI centers | 800 |

The publication-based count yielded 313 authors. It measures a different population from the PhD count. The project keeps the source and method for each figure, including manual entries. A collection run took about 30 seconds.

Each adapter implements `fetch(year)` and returns a value, its source and the collection method. For papers, I cross-checked OpenAlex records against CVF Open Access and ACL Anthology. For the PhD figure, matches inferred from publication text need manual review. Reports that move to a new URL also need a source update.

</details>

[Collectors, schema and sample reports](https://github.com/stepkhop/skolkovo-pulsAI)

<a name="research"></a>

## ML research

<a name="rag-evaluation"></a>

### RAGNAROK | Diagnosing RAG failures
*SMILES, 2026 · Python, Hugging Face, NLI*

I built RAGNAROK to trace a wrong answer back to the stage that lost its evidence. It checks corpus coverage, chunking, embeddings, retrieval and reranking separately. My rule-based classifier located the expected fault in **26 of 30** synthetic scenarios.

**Retrieval**  
I implemented Hit Rate@k, Precision@k, Recall@k, NDCG@k and MRR@k. In a separate experiment on QASPER dev (866 questions), I compared BM25, E5 cosine similarity and cross-encoder reranking.

| Retriever | MRR | Recall@5 |
| --- | ---: | ---: |
| BM25 | 0.350 | 0.471 |
| E5-base-v2 | 0.457 | 0.576 |
| E5 + MiniLM cross-encoder | **0.494** | **0.618** |

[Explore MRR, Recall@5 and full-evidence coverage][retrieval-chart]

In the 165 annotations that needed at least three passages, E5 retrieved all of them in the top five only **0.6%** of the time. Reranking raised that to **2.4%**.

**Answer quality**  
I implemented NLI-based faithfulness to check claims against the evidence, **Semantic Footprint Coverage** to find missing topics, and **Information Density Score** to flag repetition. Local evaluation took about **15 minutes for 1,000 queries** on a GPU. The LLM judge took about **two hours**. In my separate test of 626 correct/altered answer pairs, bidirectional NLI made **two ranking errors**.

<details>
<summary><b>Retrieval formulas and evaluation reports</b></summary>

For query $q$, let $R_q$ be the set of relevant passages and $T_q^k$ the top $k$ retrieved. I average over queries with at least one relevant passage.

$$
\mathrm{Recall}@k=\frac{1}{|Q|}\sum_{q\in Q}\frac{|T_q^k\cap R_q|}{|R_q|}
$$

$$
\mathrm{MRR}@k=\frac{1}{|Q|}\sum_{q\in Q}\frac{1}{r_q}
$$

Here $r_q$ is the rank of the first relevant passage within the top $k$, or $\infty$ for a miss. I also tested multi-hop retrieval on synthetic questions with invented names. On 119 path-finding questions, a graph retriever with Personalized PageRank found the target person in the top two results **99%** of the time. E5 cosine search did so **8%** of the time. On 200 path-following questions, the graph retrieved both required passages in the top five **52%** of the time, compared with **2.5%** for E5.

For deployment comparisons, a configurable **Business Score** combines quality, latency and cost on a 0 to 100 scale. I wrote YAML presets for different cost, latency and quality priorities. Reports can be generated locally as Markdown, HTML or Python dictionaries. I use pytest and labeled synthetic failures to check the diagnosis after changes.

</details>

[Source code](https://github.com/aameliig/RAGNAROK) · [Paper with Ameliia Alaeva](https://openreview.net/forum?id=L2qddwHELk)

---

<a name="medical-ocr"></a>

### CHIRON | Reading handwritten Russian medical records
*Sirius University, November 2026 · PP-OCRv6, CTC, SymSpell, pymorphy3*

I built the review interface that puts each transcription next to its scanned line. I also introduced and implemented **semCER for CHIRON**. It counts character edits after applying the same normalization to the reference and the OCR output. Lowercasing makes “МГ” and “мг” equivalent. Stripping punctuation can also make “0,5 мг” and “05 мг” look identical, so I report raw CER alongside semCER.

$$
\mathrm{semCER}=\frac{\sum_i d\!\left(N(y_i),N(\hat y_i)\right)}{\sum_i |N(y_i)|}
$$

Here $N$ is the normalizer and $d$ is Levenshtein distance. The denominator counts normalized reference characters across all lines.

**Post-correction**  
I evaluated general and medical dictionaries on the same OCR predictions. The corrector protects known word forms, searches for candidates one edit away and keeps the original word on a frequency tie. One actual correction was `Оирение` → `Ожирение`. The medical dictionary draws on complaint and history text from RuMedPrimeData and drug and diagnosis names from Wikidata. pymorphy3 protects recognized word forms.

| Evaluation set | Metric | Raw OCR | With correction |
| --- | --- | ---: | ---: |
| Werner16k step 4000, 496 crops | CER | 5.81% | **5.48%** |
| | WER | 20.36% | **17.81%** |
| | semCER | 3.64% | **3.49%** |
| | Exact line matches | 327/496 | **339/496** |
| Separate 500-crop run | CER | 8.35% | **8.02%** |
| | WER | 27.35% | **25.00%** |
| | semCER | 5.31% | **5.22%** |
| | Exact line matches | 349/500 | **358/500** |
| | Processing time | 4.565 s | 4.573 s |

[Compare all three dictionary settings across both evaluation sets][ocr-chart]

<details>
<summary><b>Dataset, checkpoint and evaluation splits</b></summary>

Our team released **Sirius OCR**, including transcribed crops from Russian medical forms. One page-split subset contains 9,779 training crops and 590 development crops from 356 pages, covering printed, handwritten and mixed text.

For the Werner16k run, the team selected checkpoint 4000 retrospectively on 40 handwritten crops from 11 documents. It scored 15.83% CER and 51.30% WER there. Those 40 crops also belong to the 496-crop MAS Medical set, where raw CER was 5.81% and WER was 20.36%.

</details>

[Model weights and evaluation protocol](https://huggingface.co/mariklolik228/sirius-ppocrv6-replay-encoder/blob/werner16k-step4000/README.md) · [Browse medical crops and transcriptions](https://huggingface.co/datasets/mariklolik228/sirius-ocr-datasets/viewer/medical_folder4_opus/dev) · [Dataset and frozen splits](https://huggingface.co/datasets/mariklolik228/sirius-ocr-datasets/tree/399c47528717be5c0ef22483d63a727bf915e7bd)

---

<a name="resnet"></a>

### ResNet18 | Fine-tuning with 256 forward passes
*SMILES, 2026 · PyTorch, CIFAR-100*

My training loop had two loss evaluations per update and no access to backpropagation. I perturbed the weights in opposite directions on the **same augmented mini-batch**, estimated the gradient with SPSA and passed it to Adam.

$$
\widehat g_{t,j}=\frac{L_B(\theta_t+c_t\Delta_t)-L_B(\theta_t-c_t\Delta_t)}{2c_t\Delta_{t,j}},\qquad \Delta_{t,j}\in\{-1,+1\}
$$

| Checkpoint | Top-1 accuracy |
| --- | ---: |
| Original ImageNet head, project evaluation | 4.12% |
| New CIFAR-100 head, Xavier initialization scaled by 0.1 | 3.18% |
| After 128 SPSA + Adam updates | **21.47%** |

For steps 1 to 45 I trained only the classifier. For steps 46 to 128 I also trained the final block’s second convolution and batch normalization. The run used 128 batches of 64 images. I sampled each component of the perturbation independently as +1 or −1. Random crops, flips and color jitter were drawn once per batch so both loss evaluations saw exactly the same images. [Optimizer and evaluation code](https://github.com/stepkhop/Solving-the-problem-on-SMILE)

<a name="engineering"></a>

## Engineering projects

[Paraffin deposition](#paraffin) · [Refinery VR](#refinery) · [Tensor calculator](#tensor) · [Aortic valve tracking](#valve) · [Bus delays](#volnolom)

<a name="paraffin"></a>

### LUKOIL-Siberia | Paraffin deposition in oil wells
*2024 to 2025 · Python, pandas, scikit-learn*

I fitted polynomial approximations of degrees 1 through 10 to experimental deposition measurements and selected a **fourth-degree polynomial**. I compared it with linear regression on the same random holdout of **860 measurements**. RMSE fell by **62%**.

| Model | RMSE | R² |
| --- | ---: | ---: |
| Linear regression | 0.01519 | 0.976 |
| Fourth-degree polynomial | **0.00576** | **0.996** |

$$
\hat y(x)=\beta_0+\beta_1 x+\beta_2 x^2+\beta_3 x^3+\beta_4 x^4
$$

$$
\mathrm{RMSE}=\sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2}
$$

I cleaned the production time series, checked for anomalies and compared Ridge, Lasso and linear regression with stochastic gradient descent alongside the polynomial fits. The original dataset contains 2,149 measurements. I selected the polynomial degree before the random split, so the holdout figures describe this dataset.

This work earned first-degree diplomas at *New Look at the World* and *Chemistry, Ecology and Urban Studies*. [Code and dataset](https://github.com/stepkhop/Modeling-of-paraffin-deposition-processes)

---

<a name="refinery"></a>

### LUKOIL-Permnefteorgsintez | Refinery VR simulator
*Sirius Summer, 2023 to 2024 · Unity, Blender, UniSim Design*

I led the team building a VR trainer for a crude-oil desalting unit. I worked from the plant drawings, modeled the horizontal electrostatic dehydrator and air receiver in Blender, and assembled the equipment at its drawing coordinates in Unity.

I textured and optimized the models, built the navigation interface and implemented movement and equipment interactions for Oculus and HTC Vive. As team lead, I broke the work into tasks, kept the build schedule and documented the handoff between the 3D scene and the process simulation. We designed the UniSim link so that closing a valve in VR sends a change to the process model and returns the simulated pipe pressure to Unity.

---

<a name="tensor"></a>

### Tensor calculator | Exact arithmetic in arbitrary bases
*Python, Tkinter, Matplotlib*

I extended a tensor algebra library into a desktop calculator for tensors of type $(p,q)$. It keeps rational components as fractions, raises and lowers indices with the metric, and plots eigenspaces in oblique coordinates. The test suite covers 84 cases. For rank-two tensors the calculator returns characteristic roots, their multiplicities and a basis for each eigenspace. For higher ranks it can display a slice with selected indices fixed. For example, `ddot(C, e)` contracts a fourth-order tensor with a second-order tensor.

<a href="https://github.com/stepkhop/tensor-calculator/blob/main/tensor-calculator/docs/skew-basis.png"><img src="profile-media/tensor-basis.png" width="550" alt="Tensor calculator showing eigenspaces and basis vectors in oblique coordinates"></a>

[Code and examples](https://github.com/stepkhop/tensor-calculator) · [Windows build](https://github.com/stepkhop/tensor-calculator/releases) · [Original RecurTensor library](https://github.com/avtakhov/tensor)

---

<a name="valve"></a>

### Tracking an aortic valve leaflet
*Central University technical project competition, 2025 · Python, computer vision*

I processed echocardiography frames, extracted image features and tracked the leaflet across successive frames. The resulting time series shows how its position changes through the recording. The project reached the competition final.

---

<a name="volnolom"></a>

### Volnolom | Bus delay forecasts
*Moscow Transport Hackathon, 2026 · Python, NDTP telemetry, BI*

Our team built a dispatcher dashboard that flags likely bus delays **10 to 15 minutes ahead** using streaming NDTP telemetry. The prototype also used an open Russian language model with 7 to 9 billion parameters.

<a name="tools"></a>

## Education

**Perm National Research Polytechnic University**, Perm, Russia  
BSc in Mathematical Modeling, Faculty of Applied Mathematics and Mechanics · 2025 to 2029 (expected)

## Tools & languages

<a href="#ai-pulse"><img width="35" alt="Python" src="profile-media/python.svg"></a> <a href="#resnet"><img width="35" alt="PyTorch" src="profile-media/pytorch.svg"></a> <a href="#lung-solver"><img width="35" alt="C++" src="profile-media/cplusplus.svg"></a> <a href="#paraffin"><img width="35" alt="NumPy" src="profile-media/numpy.svg"></a> <a href="#ai-pulse"><img width="35" alt="SQLite" src="profile-media/sqlite.svg"></a> <a href="#refinery"><img width="35" alt="Blender" src="profile-media/blender.svg"></a>

| Area | Tools I use |
| --- | --- |
| Language models and search | PyTorch, Hugging Face, BGE-M3, Qdrant, Ollama, faster-whisper |
| Modeling and analysis | Python, NumPy, pandas, scikit-learn, Matplotlib |
| Simulation and graphics | C++, Eigen, OpenMP, VTK, ParaView, CMake, Unity, Blender |
| Data and development | SQL, SQLite, Git, Linux, REST APIs, pytest |

Russian (native) · English (B1/B2) · Chinese (HSK 2)

[Back to top ↑](#top)

[retrieval-chart]: https://vega.github.io/editor/#/url/vega-lite/N4IgJAzgxgFgpgWwIYgFwhgF0wBwqgegIDc4BzJAOjIEtMYBXAI0poHsDp5kTykBaADZ04JAGyUAVhDYA7EABoQAEzjQATjRyZ289AFFiNVbKhwABOriZNcYkkHm55gIoBBAMoAFfQCVzqsSKIDqYgnBoIIbGcKYWVjY0dg5Osq6ePv6BwQDuxvRoAEwAzAAMSvA0ZFhooBCYcDhoxQAcAL5KykiYKKig9oIMamgA2qAI1jBsypEAQgCyhQCswROJUJHzvr7B0GxWaKWUxUsd45PTc4srSmuaG+i+cFAOggACNyB7B6hHACwAdgAjGcQGspjN0AtlqtrPdIm5BI47DE4uYaGlMGwcOZPt8Ir9KH8gQDQeDLlDrrD1gikeYUSYzOjMdjzEDSrsoPsCUclu0FOd6BSop87jQHiAtjslPjDkSlqSBWCLpCRdT4Y9nq8PpzuXKFWIySrIvpRXDxbTkUZGRYMeYsTi8VyfryQUryarTeqLehEVbUUy7Q62RyZc6eZQxADTu7jQYluYANTmKDqNgQCD8WJc1Tqb0SqW6l1EgCcfyNQs9CeTqfTmez0zgedu5olTxeSJ1Yb1hLEQP5gohJurKbTGazpkbzeVNN9dIZ2dtLMdRYjSz+A5nQ-jSdHdYnOab+ct9Oti+Z9tZ7NXcoBpXaAF0OiAcEh1EgEBBRqBZB+CcqkAgBgDiUAYhk2bZgiYDFIVADEcAYTBIggOBwigJClGxHQ5C-VARklSClHbbVPj9U8AyXS8VyUMiFzRIMrw5B8lF-CZNlbcwQDaNpmJCd9ZAgAAzfYEG-EBBJoQQGjzdAukwBgEEoMUoHMABedTzAmQDgIiHjbjfABrWoQgATxwf8mDfYJnVkJtfCQZQaAYCB9FkSFigqOAqhqVBCjdEAG0c2QyGMkzjIk1DVQ9YJMDM-9ZDYBAMQcXZ9iQvCQGhT4vSUU1d1rcdAqPXjQnCNBZAYJElCQAAPGhcNAQQkCYVCABkaCS9KgTKbilBq8KkkEVVZSUWLzMiABHBgkFkUJuhoUhOQcAlQGURKkAxUZyiBJ9qrqhrxJE7pImOQSuNGugyvQDxw3OkAuUEfYBsiyJotGuLIgSpLf0EJartW9bNoyrLghykV8rHetJ1zEBeP4sgCXwgBiMQFT5WZgiR4pCgBAAREsADFMaBHGxDEfRYefcIEbc8rKsEZ8sTYKStDEiKhte40LrCf95mNUF2ai1sYsu3nhYFwbhtu7mrpAAA1BxwKUYT1GQdKQFOrjdvuuQJJCvoQCMOAcmM+o0wMgkKqRZ9hNm5CZszFDNDOvb6uMshNGUABhZmnvQJG4EKOAWjgF2VEBvRBIcFClCalrBC8Bygv1w0ZZWkAZtgP2vh6dQMMO2aPBoAAvAkgTETDBMElCusKbi2iAA/view
[ocr-chart]: https://vega.github.io/editor/#/url/vega-lite/N4IgJAzgxgFgpgWwIYgFwhgF0wBwqgegIDc4BzJAOjIEtMYBXAI0poHsDp5kTykBaADZ04JAGyUAVhDYA7EABoQAEzjQATjRyZ289ACUGECDSSyABAjjKaUJIPMB5AML7zONhEz8obdergoHTlFEB1MQTg0EENjUwsrGzsHFzcPLx8-AKDdUIB3GmV6NAAmAGYABiV4GjIsNFAvOBw0MoAOAF8lZSRMFFRQYnsGNTQAbVArejZlaP0kPKdXUKnNKGiAdQBRfVCIOExogBYATjFzKHU2PD3fALQKyhKKsrEuyYOYGbmFpd2lVa2aLOHZ7A7HM4XK43JTQPxRVCPCoAVjaAEZ3iApl9ZgZfqkVgc1tF9ggQf8QPtDuhTudLtcILd4Q9KC8xEdMdjvnjFgSAUSgegtgAPJBBSy9WBg6kgWlQhlM+6IyhiZEnEoAdiOaJOZWRRza7Q1GIUH2muJAAHE4LI4Op7OYksFZEh1ABPQmYYnobYUqkQunQxmwu4Ix46iolTmfblWm12h1O3Suj38r2CkDk6UB+UwymhlkojXR83Ra22+0OJNyFOe72UxBZ2HgmmQ+l5uFKpGvKOmrExi3lhNV2zO2tp+sisWYCWYKXNmVy9vB-PM5ViY1lDUVM4arU6vXIks4svxyvmADUlmstnsdYzvuzrcDCpDa-DGraO5OP9-f5OnR9lyg5ng6V6JLegj3us6BNg2i5tkGiphqy+qAWaJ7oEO57gTeyTQSSjagguObLshhZlKcx6xthYHXkkd4ThmU7isgc4wE+sqIa+q5diqhpHBu+66mhZQnNRFrzLyyxMTBICPiR6DIhUFS5iunYoZqeoST80kUoCclwf6SkqWp5HKhUAn-tZP46TyfwEegpJGS2IDKapZFvnxKKVDZ1kckBA66Q5snRCxM5sfO8HRO5ZleShYgAXZcYVomo7Ju6jnycR0UmR5SHxSyJTIiUbyBaWWGgSOOQ1ploWwTlxluaZnm8Shlk7sltHVWOdX9umcnOY1rmxa1GmFiVZUYTRVWOultWpv1k6iqxkocYpzX5Tx43KsavbTSBqUOLhDFQfV2V+iNLUFW1RVHuVmEpcOl70ZBWUuTKo03TtSJfvt-WPd1L0Qfh51DZdn3XdtBYWSVOp+X+U0AzNR3A3hjFLcxK0RWtnFfdD76UMabwALpdCAOCukgCCMqgEwgC6VgktTOCRKEQyCCMpE3UwNCyLioB8zgDAyvskRBKE1zOrTYxcS+eb4zcJNKIzCIgFsHMML0ujmFS5ggB0mKq9EVhIBADD3EomtqwpIC8-zDQgELIuEeLhxKFLugyxdoQuWSOXhbOUrKwz1NqwAsgKUD64bIdemYEAAGZ+Ag4ygInNCCJgdrRD0mAMAglAGeYAC8ZfXmbFtRJiGdZzn6B5wXlB62XJe6yzbMdCHyDqAA1o7mBujgatMK6oR3BW8w2EYWwO6gZTVHAtT1KgJQmiANq+DYshkI7HoDCAGdwIIFrAaEg-D9EshsAgfMYzI6jUrLUkhU957Vi6fVAydb1x3QbOoFkAwQQgglBIGFDQWmoBBBICYMfAAMjQW+1I0SVENkoYUjsj4nxJAWJQF81YAEctayHCNrUgtx7AIlAAALztGwNAXoRjk3AZArBKdejRCeAAUgNvg-+at5jZz4SAXwgg-BYJoMfU+QV8FDzVtfW+Lozr5ioY7ZQN8kB83GDEfEMk35pRqp-Ra39Xr4RDvaHeCJZYAGJVQalRAAIVCDYsomoAAiJwABiLi0SajEGILYIAyZKEiGQG0uIgEgPJpgNgbAs5aDTofKROD0Bn34RECOQUa4pJkQNc+AjoiR3yTk6RuDmQZIASAAAasMKIShk7qDYlwkovCu7k18LIDOu8D7ECkXkR2Xgri9wRFEwQ5Nk6kOZrICA-B9iaETqEVhUCQBkE0MoZw8SJHoBsXAEocA2hwEWd0TR2jUCJ3sPsUJsDj4AAUkDKG3j0sqYRCkHzMLAbZlI+iP1CJMzAABlGgdC0BojEB7ROidjJ+MNh0IAA/view
