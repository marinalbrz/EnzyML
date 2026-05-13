# EnzyML
EnzyML
Predicting enzyme variant activity from sequence using machine learning

What this project is
EnzyML explores whether machine learning models can predict the functional activity of enzyme variants from their amino acid sequences alone — without running a single assay.
The motivation is practical: high-throughput enzyme screening is expensive and slow. Even with automation, physically testing thousands of variants takes weeks and significant resource. If a model can reliably rank variants by predicted activity before any lab work is done, it could dramatically improve the hit rate of directed evolution campaigns.
This project uses publicly available protein fitness datasets, pre-trained protein language model embeddings, and interpretable ML models to build and evaluate that kind of predictor.

Background
This project sits at the intersection of two things I have direct experience with:

Wet-lab enzyme engineering: at Syndex Bio I contributed to a high-throughput enzyme screening platform running ~2,000 variants per quarter, including cloning, assay execution, and ONT sequencing workflows
Lab automation and data tools: Python scripting, DoE-based experimental design, and sequence analysis using Geneious

EnzyML is my first step into applying ML to the kind of data I have been generating in the lab.

Approach

Dataset: ProteinGym or FLIP — curated benchmarks of protein variant fitness measurements from published deep mutational scanning studies
Sequence embeddings: ESM-2 (Meta AI) — a protein language model that converts amino acid sequences into numerical representations without requiring structural data
Models: scikit-learn Random Forest and XGBoost regressors, trained to predict fitness scores from embeddings
Interpretability: SHAP values to identify which sequence positions most influence predicted activity
Evaluation: Spearman correlation between predicted and measured fitness scores across held-out variants


#Project structure
#EnzyML/
├── data/               # Raw and processed dataset files
├── notebooks/          # Exploratory analysis and model development
├── src/                # Core scripts (embedding generation, training, evaluation)
├── results/            # Figures and output metrics
├── requirements.txt
└── README.md

Tech stack
ComponentToolLanguagePython 3.10+EmbeddingsESM-2 (esm library)ML modelsscikit-learn, XGBoostInterpretabilitySHAPVisualisationmatplotlib, seabornVersion controlGit / GitHubEnvironmentconda / venv

Status
🔧 In progress — currently working through the Python foundations needed to implement this properly. Building in public as I go.
Planned milestones:

 Load and explore a ProteinGym dataset
 Generate ESM-2 embeddings for variant sequences
 Train and evaluate a baseline Random Forest model
 Compare XGBoost performance
 SHAP analysis of position-level contributions
 Write up findings with biological interpretation


Why this matters
Directed evolution and high-throughput screening are central to modern enzyme engineering, antibody discovery, and protein therapeutics. ML-guided variant prioritisation — using models like the one built here — is increasingly being adopted in industry to reduce the experimental burden and accelerate design-build-test-learn cycles.
Projects like LevSeq (2025) have shown that combining Nanopore sequencing with ML-guided directed evolution can dramatically speed up this process — directly relevant to the ONT sequencing workflows I have run in the lab.

About me
Molecular biologist with 6+ years of industry experience in enzyme engineering, antibody workflows, and lab automation. Currently building computational skills to work at the interface of wet-lab biology and machine learning.
LinkedIn · Email
