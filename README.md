<h2 align="center">Hi, I'm Kim 👋 · AI Engineer (LLMOps · Vision · MLOps)</h2>

<p align="center">
  PyTorch · TensorFlow로 모델을 만들고, LangChain · LangGraph로 에이전트를 설계하고,<br/>
  FastAPI · Docker · MLflow로 <b>운영 가능한 형태</b>까지 가져가는 것을 목표로 공부하고 만듭니다.
</p>

---

### 🛠 Tech Stack

**Core**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?logo=huggingface&logoColor=black)

**LLM / Agent**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C)
![FAISS](https://img.shields.io/badge/FAISS-0467DF)
![Chroma](https://img.shields.io/badge/ChromaDB-FF6446)
![Gradio](https://img.shields.io/badge/Gradio-F97316)
![FuriosaAI](https://img.shields.io/badge/FuriosaAI%20RNGD%20NPU-6A1B9A)

**Ops / Serving**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)

---

### 🤖 LLMOps

| Project | 한 줄 요약 | Stack |
|---|---|---|
| [**rag-agent-llmops**](https://github.com/sams452725-eng/rag-agent-llmops) | BM25 + bge-m3 하이브리드 검색(RRF 직접 구현) + LangGraph 멀티에이전트(병렬 검색·Grounding 재생성) + 프롬프트 버전관리·시맨틱 캐시·Prometheus 모니터링·LLM-as-a-Judge 평가 | LangGraph, FAISS, FastAPI(SSE), Prometheus, Docker |
| [**furiosa-npu-llm-serving-study**](https://github.com/sams452725-eng/furiosa-npu-llm-serving-study) | FuriosaAI RNGD NPU에서 `furiosa-llm`으로 Qwen3-8B-FP8 서빙, TTFT·TPS·RPS·KV/Prefix Cache 실측 (동시성 1→8에서 Output TPS 91.9 → 580.6) | furiosa-llm, OpenAI API, LangChain |
| [**lora-paper-implementation**](https://github.com/sams452725-eng/lora-paper-implementation) | **LoRA 논문 구현** — PEFT 없이 LoRALinear(merge/unmerge) 직접 구현, Full FT·HF PEFT·QLoRA 비교 실험 설계 | PyTorch, Transformers |

### 👁 Vision

| Project | 한 줄 요약 | Stack |
|---|---|---|
| [**vit-paper-implementation**](https://github.com/sams452725-eng/vit-paper-implementation) | **ViT 논문 구현** — MHSA·Patch Embedding 직접 구현, Attention Rollout 시각화, AMP·Warmup-Cosine 학습 파이프라인 | PyTorch |
| [**resnet-tensorflow-implementation**](https://github.com/sams452725-eng/resnet-tensorflow-implementation) | **ResNet 논문 구현** — Residual Block 서브클래싱, Plain vs Residual degradation 실험 재현, TFLite INT8 양자화 | TensorFlow / Keras |
| [**vision-transfer-learning-serving**](https://github.com/sams452725-eng/vision-transfer-learning-serving) | Keras Applications 5종 × 동결 전략 3종 전이학습 벤치마크, Grad-CAM, ONNX/TFLite 변환·지연 벤치마크, FastAPI 서빙 | TensorFlow, ONNX Runtime, FastAPI |

### ⚙️ MLOps

| Project | 한 줄 요약 | Stack |
|---|---|---|
| [**mlops-demand-forecast-pipeline**](https://github.com/sams452725-eng/mlops-demand-forecast-pipeline) | Dacon 따릉이 / Kaggle Bike 수요예측을 End-to-End MLOps로 재설계: pandera 검증 → Optuna 튜닝 → MLflow Registry 메트릭 게이트 → FastAPI → Evidently 드리프트 → 자동 재학습 | MLflow, Optuna, Prefect, DVC, K8s, GitHub Actions |

---

### 🏭 Team Project
**제조 Physical AI PoC (FuriosaAI NPU 기반, 기업 연계)** — 저항 점용접(RSW) 공정의 비전 결함 검사·공정 이상 경고·설비 예지보전 ML, LangGraph 공장운영 에이전트, FastAPI 중앙제어 백엔드, MQTT 설비 연동, 운영 대시보드를 팀으로 구축 중 *(기업 데이터 보호로 저장소 비공개)*

### 📚 Study Log & Competitions
- [**ai-engineering-study-log**](https://github.com/sams452725-eng/ai-engineering-study-log) — Python · pandas · ML · Keras(DNN/CNN/RNN/전이학습) · RAG · LangGraph 실습 400여 개
- **Dacon** 따릉이 대여량 예측 · **Kaggle** Bike Sharing Demand · Santander Customer Transaction Prediction · Jena Climate 시계열 예측

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sams452725-eng&show_icons=true&hide_border=true" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sams452725-eng&layout=compact&hide_border=true" height="150"/>
</p>
