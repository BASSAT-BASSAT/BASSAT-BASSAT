<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Mohamed ElBassat. AI researcher and engineer, Alexandria University. Re-identification, open-set recognition, multilingual NLI. 1st place, AnimalCLEF 2026." src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="https://orcid.org/0009-0006-3917-1319"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-0009--0006--3917--1319-A6CE39?style=flat-square&logo=orcid&logoColor=white"></a>
  <a href="https://huggingface.co/bassatbassat"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-bassatbassat-FFD21E?style=flat-square&logo=huggingface&logoColor=black"></a>
  <a href="https://www.kaggle.com/mohamedbassat"><img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-mohamedbassat-20BEFF?style=flat-square&logo=kaggle&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/mohamed-bassat-18487a2b5/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Mohamed_Bassat-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://www.researchgate.net/profile/Mohamed-Bassat"><img alt="ResearchGate" src="https://img.shields.io/badge/ResearchGate-profile-00CCBB?style=flat-square&logo=researchgate&logoColor=white"></a>
  <a href="mailto:mohamed77bassat@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-mohamed77bassat@gmail.com-555?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

I study computer science at Alexandria University and build models that tell individuals apart: the same animal across camera traps, the same person across cameras it has never seen. I co-lead competition teams in [M.I.A AI](https://github.com/MIA-AI-Team), and I ship the whole thing: the model, the paper, and the code that reproduces it.

**Now:** multilingual, direction-aware natural language inference (English, Spanish, Basque) with open LLMs, for SemEval-2027.

## Wins

| | Competition | Task |
|:--|:--|:--|
| **1st** | [AnimalCLEF 2026](https://www.kaggle.com/competitions/animal-clef-2026/leaderboard) · CVPR × CLEF | Open-set re-identification of individual animals across species. Team co-lead. [Solution](https://github.com/MIA-AI-Team/AnimalCLEF26) |
| **1st** | Fawry AI Competition 2025 · Kaggle leaderboard | Face re-identification and pedestrian tracking. [Solution](https://github.com/MIA-AI-Team/Fawry-Surveillance-Competition) |

## Papers

**ApexID: Hierarchical Learning for Multi-Species Animal Re-Identification** · 2026 · co-first author<br>One loss learns identities and animal categories together, trained on 132,533 images from 19 public datasets; three released encoders.<br>[arXiv](https://arxiv.org/abs/2611.29723) · [Project page](https://mia-ai-team.github.io/ApexID-Hierarchical-Learning-for-Multi-Species-Animal-Re-Identification-Official-Repo/) · [Code](https://github.com/MIA-AI-Team/ApexID-Hierarchical-Learning-for-Multi-Species-Animal-Re-Identification-Official-Repo) · [Dataset](https://huggingface.co/datasets/Made-In-Alexandria-AI/ApexID-Dataset)

**Calibrated Similarity and Graph Clustering for Open-Set Animal Re-Identification** · 2026 · first author<br>The AnimalCLEF 2026 winning method: fine-tuned MiewID backbones, calibrated WildFusion similarities and Chinese Whispers clustering.<br>[arXiv](https://arxiv.org/abs/2608.02469) · [Code](https://github.com/MIA-AI-Team/AnimalCLEF26) · [Dataset](https://huggingface.co/datasets/bassatbassat/animalclef2026-segmented)

**Beyond In-Domain Discrimination for Person Re-ID** · accepted at ICIPS<br>One recipe trained on nine sources (782k images), tested on four benchmarks never seen in training: ArcFace reaches 44.8% mAP, +4.2 over the FastReID default.<br>[Project page](https://bassat-bassat.github.io/Beyond-In-Domain-Discrimination-For-Person-Re-ID-Official-Repo/) · [Code](https://github.com/BASSAT-BASSAT/Beyond-In-Domain-Discrimination-For-Person-Re-ID-Official-Repo) · [Checkpoints](https://huggingface.co/reid-research-hub)

**V-Rush: an interactive workbench for reproducible computer-vision pipelines** · 2026 · software, first author<br>OpenCV operations, ONNX inference, feature matching and video Re-ID annotation in one browser workspace.<br>[Live demo](https://v-rush.vercel.app/) · [Code](https://github.com/BASSAT-BASSAT/V_Rush) · [DOI](https://doi.org/10.5281/zenodo.23137374)

## Projects

| Project | What it does | Built with |
|:--|:--|:--|
| [SHAWAF tracklet retrieval](https://github.com/BASSAT-BASSAT/Benchmarking-Video-Image-language-models-for-Tracklet-retrieval-) | Finds a pedestrian's video track from a text description; benchmarks IRRA, SigLIP 2, Perception Encoder and InternVideo2 zero-shot | PyTorch, Qdrant, Gradio |
| [CLINITO](https://github.com/BASSAT-BASSAT/clinito) · [live](https://clinito.vercel.app) | Medical copilot: segments X-ray, MRI and CT with SAM 3, answers with retrieval over medical literature, by text or voice | SAM 3, RAG, Convex |
| [AI Smart Home](https://github.com/BASSAT-BASSAT/Ai_Smart_Home) | ESP32 sensors, MQTT and a voice agent that answers questions about the home's history | ESP32, LangChain, Supabase, Docker |
| [Clamp Detection](https://github.com/BASSAT-BASSAT/Clamp-Detection) | Detects clamps in workshop video, from frame extraction to a fine-tuned detector | YOLO11, Roboflow |
| [Shell from scratch](https://github.com/BASSAT-BASSAT/Shell-From-Scratch) | A Unix shell with pipes, redirection, background jobs and signal handling | C, POSIX |

## Datasets on Hugging Face

[TVPReid](https://huggingface.co/datasets/bassatbassat/TVPReid) (text-to-video person retrieval, mirror) · [GroOT-MOT17 tracklets](https://huggingface.co/datasets/bassatbassat/GroOT-MOT17) · [AnimalCLEF 2026, segmented](https://huggingface.co/datasets/bassatbassat/animalclef2026-segmented) · [UCF shoplifting, VLM fine-tune pack](https://huggingface.co/datasets/bassatbassat/shoplifting-vlm-finetune-ucf)

## Tools

Python · PyTorch · Hugging Face Transformers and PEFT · FastReID · OpenCV · ONNX · FastAPI · React and TypeScript · Docker · C and C++
