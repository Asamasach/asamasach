<h1 align="center">Mehdi Sadat Hosseini</h1>
<h3 align="center">I build computer vision and LLM systems that run on real factory floors.</h3>

<p align="center">
AI engineer with <b>6+ years</b> and <b>100+ industrial projects</b>: from camera and lighting setup, to data and model training, to edge deployment and the screen the operator looks at. Lately also LLM agents that answer operators' questions from live production data.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/asamasach/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="https://www.kaggle.com/asamasach"><img src="https://img.shields.io/badge/Kaggle-1st_place_GeoHab_2026-20BEFF?logo=kaggle&logoColor=white"></a>
  <a href="https://huggingface.co/spaces/smartfalcon-ai/Industrial-Defect-Detection"><img src="https://img.shields.io/badge/HuggingFace-Live_demo-FFD21E?logo=huggingface&logoColor=black"></a>
  <a href="https://monitait.com"><img src="https://img.shields.io/badge/Monitait.com-Product-orange"></a>
  <a href="mailto:s.mehdi.sadat.h@gmail.com"><img src="https://img.shields.io/badge/Email-s.mehdi.sadat.h%40gmail.com-D14836?logo=gmail&logoColor=white"></a>
</p>

---

### Deployed, not just demoed

These are inspection machines I built, filmed on live production lines.

| | |
|:---:|:---:|
| <img src="assets/glass.gif" width="360"><br><sub><b>Car rear-glass defect inspection</b></sub> | <img src="assets/pvb.gif" width="360"><br><sub><b>PVB film inspection</b></sub> |
| <img src="assets/barcode.gif" width="360"><br><sub><b>Barcode reading on a moving conveyor</b></sub> | <img src="assets/shipment.gif" width="360"><br><sub><b>Shipment detection and verification</b></sub> |

<sub>Full-length videos in <a href="https://github.com/Asamasach/industrial-defect-detection">industrial-defect-detection</a>.</sub>

---

### What I can do for your team

| Capability | Proof |
|---|---|
| **Production computer vision, end to end** (data, model, deployment, monitoring) | **20 inspection machines** in production, **over 99% uptime**, **more than 1 billion goods** inspected |
| **Real-time detection on edge devices** (YOLO, ONNX Runtime, TensorRT, int8 / fp16) | **mAP@0.5 above 92% at 60 fps**, with class imbalance of about **1:500** over **50,000+ images** |
| **Foundation models and VLMs** (SAM, YOLOE, Qwen3) | Multi-modal auto-labeling pipeline: **~90% less annotation effort**, **250,000+ annotations** on [ai-trainer.monitait.com](https://ai-trainer.monitait.com) |
| **LLM agents with tool calling** (SQL, live data, internal APIs, MCP, human approval) | Production assistant in [monitait_vision_engine](https://github.com/SMART-FALCON-AI/monitait_vision_engine): multi-step tool-calling agent with a read-only SQL sandbox, prompt-injection handling and operator-approved config changes |
| **Fine-tuning and evaluation** (SFT with QLoRA, LangGraph, Ollama) | [Offline assistant experiment](https://github.com/SMART-FALCON-AI/monitait_vision_engine/blob/main/llm_finetune/report/REPORT.md): Qwen2.5-1.5B fine-tuned on one 8 GB laptop GPU; right first tool **25% to 71%**, SQL on the real schema **21% to 82%** on 150 held-out questions (synthetic data, measured) |
| **Hard data problems** (noisy labels, imbalance, spatial evaluation) | **1st place**, [GeoHab 2026 Kaggle competition](https://github.com/Asamasach/geohab-mlwg) |
| **Classical image processing when deep learning is overkill** | DataMatrix decoding on patterned surfaces: **76.0% to 99.8%** on **6,198 images** |
| **Platforms and MLOps** (Docker, Kafka, ELK, Jenkins, Ansible) | [Monitait.com](https://monitait.com): factory teams upload data, train defect models and deploy real-time inference to production lines |
| **Research and writing** | 1 peer-reviewed paper, 1 journal paper in review (see below) |

---

### Featured projects

| Project | What it is |
|---|---|
| [**monitait_vision_engine**](https://github.com/SMART-FALCON-AI/monitait_vision_engine) | Industrial inspection and quality control platform for manufacturing: the engine behind the inspection machines shown above |
| [**llm_finetune**](https://github.com/SMART-FALCON-AI/monitait_vision_engine/tree/main/llm_finetune) | Offline AI assistant for factories: QLoRA fine-tune of Qwen2.5-1.5B for tool calling, served by Ollama, plus a LangGraph agent with per-operator memory and an approval pause. [Report](https://github.com/SMART-FALCON-AI/monitait_vision_engine/blob/main/llm_finetune/report/REPORT.md) with measured results and known problems |
| [**geohab-mlwg**](https://github.com/Asamasach/geohab-mlwg) | **1st place**, GeoHab 2026 Kaggle competition: benthic habitat classification from multibeam sonar (GBDT + CNN ensemble, spatial CV) |
| [**industrial-defect-detection**](https://github.com/Asamasach/industrial-defect-detection) | Real-time YOLO defect detection, with demo videos from live production lines ([live demo](https://huggingface.co/spaces/smartfalcon-ai/Industrial-Defect-Detection)) |
| **Remote Sensing Label Noise Analysis** | Methods to reduce the effect of noisy labels in remote sensing imagery |
| [**monitait_watcher_jet**](https://github.com/SMART-FALCON-AI/monitait_watcher_jet) | Hardware and software for monitoring industrial applications |
| [**vlm-evaluation-kit**](https://github.com/Asamasach/vlm-evaluation-kit) | Benchmarking Vision-Language Models on industrial inspection tasks |
| [**skin-lesion-classification**](https://github.com/Asamasach/skin-lesion-classification) | 7-class dermoscopy classifier with Grad-CAM, t-SNE and an ablation study |
| [**barcode-scanner-preprocessing**](https://github.com/Asamasach/barcode-scanner-preprocessing) | DataMatrix decoding on patterned surfaces: direct decoding raised from 76.0% to 99.8% on 6,198 images |
| [**thesis**](https://github.com/Asamasach/thesis) | Driver drowsiness detection on a mobile phone (eye state, blink rate, yawning, head pose) |

---

### Publications

- Sadat Hosseini, S. M., et al. *Robust DataMatrix Barcode Localisation and Decoding under Industrial Occlusion.* Submitted to Machine Vision and Applications (Springer), in peer review. [Preprint](https://www.researchsquare.com/article/rs-9784665/v1)
- Khairy, M., Sadat Hosseini, S. M., Aghili, M. S. (2023). *Design and Implementation of an Intelligent Fabric Quality Control System.* [Paper](https://civilica.com/doc/1954579)

---

### Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?logo=nvidia&logoColor=white)
![SAM](https://img.shields.io/badge/SAM-0467DF)
![VLMs](https://img.shields.io/badge/VLMs-Qwen3-6E40C9)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Kafka](https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white)
![Elastic](https://img.shields.io/badge/ELK-005571?logo=elastic&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
