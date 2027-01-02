## Hi, I'm Vinayak

I'm a Data Science master's student at Brown University's [Data Science Institute](https://dsi.brown.edu/), and I previously worked at Accenture. I build machine-learning and LLM systems that show their work. Case studies, with every figure linked to its source: **[vinayakmokashi.github.io](https://vinayakmokashi.github.io)**.

**Open to Summer 2027 internships, and full-time roles from January 2028, in AI engineering, ML engineering and data science.** The best way to reach me is [LinkedIn](https://www.linkedin.com/in/vinayak-mokashi-36b1b1214/) or email: [vinayakmokashi305@gmail.com](mailto:vinayakmokashi305@gmail.com) or [vinayak_mokashi@brown.edu](mailto:vinayak_mokashi@brown.edu).

**Tools I use most:**

- **Languages and data:** Python, SQL (PostgreSQL, DuckDB), R and Julia
- **Machine learning:** PyTorch, Hugging Face Transformers and PEFT (LoRA) · scikit-learn, XGBoost and LightGBM · Optuna and SHAP
- **LLMs and agents:** LangGraph, LangChain and MCP · the Claude API, plus open-weight models on Groq and Ollama · guardrails and structured outputs with Pydantic
- **RAG and evaluation:** hybrid search (BM25 + dense) with cross-encoder re-ranking · Qdrant and ChromaDB · Ragas and LLM-as-a-judge · tracing with Langfuse
- **Engineering and MLOps:** FastAPI, Streamlit and Docker · pytest and GitHub Actions (CI/CD) · ONNX Runtime and drift monitoring · Terraform, Google Cloud (Cloud Run) and AWS
- **AI-assisted development:** Claude Code

### Featured projects

| Project | What it is |
|:--|:--|
| **[Filings Research Copilot](https://github.com/VinayakMokashi/filings-research-copilot)** | An agentic research copilot for SEC 10-K and 10-Q filings. Every claim is cited to the page or query it came from, and every reported number on FinanceBench comes with a 95% confidence interval. Live on Google Cloud: [demo](https://ui-499690143794.asia-south1.run.app) · [project page](https://vinayakmokashi.github.io/filings-research-copilot/)<br><sub>LangGraph · Qdrant · Text-to-SQL · MCP · Cloud Run · Terraform</sub> |
| **[Lug to Lug](https://github.com/VinayakMokashi/lug-to-lug)** | A true-to-scale watch try-on (in progress) that will use the watch you already wear as the ruler for your wrist. Built so far: the foundations and a deployment skeleton; sizing isn't measured yet.<br><sub>Computer vision · Next.js · FastAPI · Cloud Run · Terraform</sub> |
| **[Text2SQL Analyst](https://github.com/VinayakMokashi/text2sql-analyst)** | Ask a database a question in plain English and get an answer, a short analysis and a chart, with the generated SQL one click away. Runs entirely on free, open-weight models. [Live demo](https://text2sql-analyst-88gmykwbxbueyfjt6db6px.streamlit.app/)<br><sub>Retrieval-augmented Text-to-SQL · Groq / Ollama · ChromaDB · SQLite · Streamlit</sub> |
| **[Retail Pricing Agent](https://github.com/VinayakMokashi/retail-pricing-agent)** | An LLM pricing agent built in six measured stages: from a prompt-only baseline, through RAG, tools and a self-correcting LangGraph agent, to a validated agent where the model chooses a price and code enforces the hard pricing rules.<br><sub>LangChain · LangGraph · RAG · Self-RAG · LLM-as-a-judge · structured output</sub> |
| **[Season or Change?](https://github.com/VinayakMokashi/season-or-change)** | An independent study of change-aware contrastive learning (CACo, CVPR 2023) for satellite imagery. It reproduces the paper's ablation, then finds no measurable gain from change-awareness at small scale. Team project for Brown's CSCI 1470 Deep Learning.<br><sub>PyTorch · self-supervised learning · remote sensing</sub> |
| **[Animal Shelter Outcome Prediction](https://github.com/VinayakMokashi/shelter-outcome-prediction)** | Predicts what will happen to a cat or dog from what is known at intake: six imbalanced outcomes, four model families tuned against an always-adoption baseline over five seeds. Final project for Brown's DATA 1030.<br><sub>scikit-learn · XGBoost · SHAP</sub> |

### LLM engineering series

Runnable, step-by-step repos that build up LLM engineering from the ground up.

- **Foundations:** [gpt-from-scratch](https://github.com/VinayakMokashi/gpt-from-scratch) (a GPT in one PyTorch file) · [byte-pair-encoding](https://github.com/VinayakMokashi/byte-pair-encoding) · [basic-language-model](https://github.com/VinayakMokashi/basic-language-model) · [basic-music-model](https://github.com/VinayakMokashi/basic-music-model) · [genai-setup](https://github.com/VinayakMokashi/genai-setup) · [website-summarizer](https://github.com/VinayakMokashi/website-summarizer)
- **Prompting:** [prompt-engineering-techniques](https://github.com/VinayakMokashi/prompt-engineering-techniques) (few-shot, chain-of-thought, self-consistency, structured output)
- **Retrieval (RAG):** [rag-embeddings-basics](https://github.com/VinayakMokashi/rag-embeddings-basics) → [rag-ragas-evaluation](https://github.com/VinayakMokashi/rag-ragas-evaluation) → [rag-advanced-techniques](https://github.com/VinayakMokashi/rag-advanced-techniques) (chunking, reranking, HyDE, agentic RAG) · [inventory-rag-agent](https://github.com/VinayakMokashi/inventory-rag-agent) (policy PDFs, live SQL and a calculator in one agent)
- **Agents:** [llm-tool-calling](https://github.com/VinayakMokashi/llm-tool-calling) (tool loops and an MCP server) · [agentic-patterns-from-scratch](https://github.com/VinayakMokashi/agentic-patterns-from-scratch) (Tool Use and ReAct, no framework) · [langgraph-workflows](https://github.com/VinayakMokashi/langgraph-workflows) · [llm-agent-memory](https://github.com/VinayakMokashi/llm-agent-memory) (short-term, semantic, episodic and long-term memory) · [inventory-planning-agent](https://github.com/VinayakMokashi/inventory-planning-agent) (from one prompt to a guarded agent on Google Cloud Run, then three agents working over A2A)
- **Evaluation:** [llm-agent-evals](https://github.com/VinayakMokashi/llm-agent-evals) (an LLM judge spot-checked against human labels, RAG, tool-use and planning evals, a 50-task benchmark)
- **Observability and guardrails:** [llm-observability-guardrails](https://github.com/VinayakMokashi/llm-observability-guardrails) (LangSmith tracing, prompt versions in Opik, layered NeMo Guardrails)
- **Fine-tuning:** [finetuning-part1](https://github.com/VinayakMokashi/finetuning-part1) (sentence embeddings and a BERT classifier) · [finetuning-part2](https://github.com/VinayakMokashi/finetuning-part2) (LoRA from the SVD up, instruction tuning)
- **Speed and cost:** [llm-inference-optimization](https://github.com/VinayakMokashi/llm-inference-optimization) (distillation, caching, quantization, KV caching, speculative decoding, model cascades)

### Classic ML and statistics

| Project | Methods |
|:--|:--|
| [brain-tumor-detection-localization](https://github.com/VinayakMokashi/brain-tumor-detection-localization) | ResNet50 detection and ResUNet segmentation of brain tumors in MRI scans |
| [diabetic-retinopathy-detection](https://github.com/VinayakMokashi/diabetic-retinopathy-detection) | EfficientNet-B0 grading of diabetic retinopathy (ICDR 0–4) from fundus photographs, with a patient-level split, kappa-tuned thresholds and Grad-CAM |
| [movie-matchmaker](https://github.com/VinayakMokashi/movie-matchmaker) | Item-based collaborative filtering on MovieLens 100K |
| [retail-customer-segmentation](https://github.com/VinayakMokashi/retail-customer-segmentation) | K-means on autoencoder- and PCA-reduced purchase behaviour |
| [kidney-disease-detection](https://github.com/VinayakMokashi/kidney-disease-detection) | Feature selection and a comparison of classifiers on clinical data |
| [disaster-tweet-prediction](https://github.com/VinayakMokashi/disaster-tweet-prediction) | TF-IDF and Word2Vec features with SVM and Naive Bayes |
| [contender-popularity-analysis](https://github.com/VinayakMokashi/contender-popularity-analysis) | VADER sentiment and machine learning on election tweets |
| [attrition-survival-analysis](https://github.com/VinayakMokashi/attrition-survival-analysis) | Kaplan-Meier, Cox proportional hazards and random survival forests (R) |
| [nikkei-225-var-cointegration](https://github.com/VinayakMokashi/nikkei-225-var-cointegration) | Vector autoregression and Engle-Granger cointegration (R) |
| [starbucks-experiential-marketing-sem](https://github.com/VinayakMokashi/starbucks-experiential-marketing-sem) | Structural equation modeling and mediation analysis with lavaan (R) |
| [image-denoising-gibbs-sampling](https://github.com/VinayakMokashi/image-denoising-gibbs-sampling) | Gibbs sampling on a Markov random field |
| [gridworld-q-learning](https://github.com/VinayakMokashi/gridworld-q-learning) | Tabular Q-learning, from scratch |

### Scientific machine learning (Julia)

| Project | What it asks |
|:--|:--|
| [hodgkin-huxley-sciml](https://github.com/VinayakMokashi/hodgkin-huxley-sciml) | When can a universal differential equation recover a hidden ionic current in a Hodgkin-Huxley neuron? (paper and code) |
| [qsir-model](https://github.com/VinayakMokashi/qsir-model) | Can an SIR model with a small neural network inside learn quarantine strength from COVID-19 data? |
| [missing-physics-discovery-lotka-volterra](https://github.com/VinayakMokashi/missing-physics-discovery-lotka-volterra) | Can a UDE plus sparse symbolic regression rediscover the missing predator-prey term from noisy data? |

### Tools and side projects

- [information-verifier](https://github.com/VinayakMokashi/information-verifier): fact-checks a WhatsApp forward, screenshot, voice note or video link, checking vetted fact-checkers first and labeling anything from the open web; runs as a web app and a Telegram bot (Claude, FastAPI, OCR and speech-to-text)
- [supportorbit](https://github.com/VinayakMokashi/supportorbit): a customer support agent (in progress) with cited answers, MCP tools, guardrails, memory that follows a customer from chat to email and handoff to a human, built one tested step at a time on made-up company data (Claude API, pytest)
- [pawlock](https://github.com/VinayakMokashi/pawlock): locks the keyboard and trackpad when a cat walks on them, with installers for Windows, macOS and Linux
- [tokenlens](https://github.com/VinayakMokashi/tokenlens): shows what your Claude Code sessions cost, and why
- [VinayakMokashi.github.io](https://github.com/VinayakMokashi/VinayakMokashi.github.io): the source of my portfolio site (Astro), where every figure opens an evidence card linked to its source file and commit
- [deep-work-tracker](https://github.com/VinayakMokashi/deep-work-tracker): an Excel deep-work log where you type one number a day and formulas fill in streaks, weekly and monthly totals and charts (built with openpyxl)
- [lecture-notes-creator](https://github.com/VinayakMokashi/lecture-notes-creator): turns a lecture recording and its slides into detailed study notes (Whisper and Claude)
- [backing-tracks](https://github.com/VinayakMokashi/backing-tracks): turns a YouTube or Instagram song into a karaoke backing track in your key and tempo (Demucs vocal removal, pitch-shifting and time-stretching)
- [resume-analyzer-app](https://github.com/VinayakMokashi/resume-analyzer-app): scores a resume against a job description (Groq, Streamlit, AWS)
- [cheese-podcast-pipeline](https://github.com/VinayakMokashi/cheese-podcast-pipeline): a containerized transcribe, generate, translate and synthesize pipeline on Google Cloud
- [cheese-rag-app](https://github.com/VinayakMokashi/cheese-rag-app): a web app and CLI that answer questions about 11 cheese books with RAG, built on course tutorials, plus my experiments on retrieval misses, hallucination, chunking and agent tool choice (ChromaDB, Gemini on Vertex AI, FastAPI, Next.js)
- [cheese-agents](https://github.com/VinayakMokashi/cheese-agents): three LLM agent notebooks adapted from a course to run on Cerebras gpt-oss-120b: a multi-agent quiz guild, a travel planner with guardrails and a newsletter harness, plus my findings (OpenAI Agents SDK, Microsoft Agent Framework)
- [cheese-agent-harness](https://github.com/VinayakMokashi/cheese-agent-harness): an agent harness for a cheese-shop assistant, adapted from a course tutorial to run on Cerebras gpt-oss-120b: context engineering, guarded workflows with human review, skills, agent systems and evaluation, plus my findings
- [google-adk-agents](https://github.com/VinayakMokashi/google-adk-agents): a course tutorial on Google's Agent Development Kit, updated for ADK 2.x with Gemini on Vertex AI: sequential agents, LiteLLM, MCP tools, a FastAPI service, custom agents and RAG, plus my findings
- [cheese-llm-finetuning](https://github.com/VinayakMokashi/cheese-llm-finetuning): a course tutorial on LLM fine-tuning, changed to run in your own Google Cloud project: supervised tuning of Gemini on a generated question-answer dataset and a QLoRA notebook that runs on a CPU, plus my running notes and findings
- [cheese-app-ci](https://github.com/VinayakMokashi/cheese-app-ci): a course tutorial on CI for a containerized FastAPI cheese app: pytest unit, integration and system tests, pre-commit hooks and a GitHub Actions pipeline, fixed so its CI passes, plus my running notes and findings
- [babykev-walk-windows](https://github.com/VinayakMokashi/babykev-walk-windows): a course's walk through software development for ML, made to run on Windows in its Docker dev image: uv, just, Pydantic, pytest, ruff, git hooks and Docker, every command replayed, plus my running notes and findings
- [cheese-data-labeling](https://github.com/VinayakMokashi/cheese-data-labeling): a course tutorial on data labeling: Label Studio in Docker with Google Cloud Storage, changed to run in your own Google Cloud project and from Windows, plus my running notes and findings
- [cheese-data-versioning](https://github.com/VinayakMokashi/cheese-data-versioning): a course tutorial on data versioning: DVC with Google Cloud Storage and gcsfuse in Docker and two tagged dataset versions, changed to run in your own Google Cloud project and from Windows, plus my running notes and findings
