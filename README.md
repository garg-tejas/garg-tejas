# Hey, I'm Tejas 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=3B82F6&vCenter=true&width=600&lines=Building+AI+systems+that+work+in+production;Agentic+systems+%26+multi-agent+RL;Diffusion+models+%2C+XAI+%26+LLM+post-training" alt="Typing SVG" />

Final year CSE (AI/ML) at IIIT Nagpur. I build AI systems that hold up outside the notebook: real constraints, real data, real failure modes.

Right now I'm deep into agentic systems, LLM post-training, and multi-agent RL.

---

## What I've been building

**Start here:**
- Do recent ML papers' repos still install? An audit in disposable sandboxes over random samples of cs.LG / cs.CL papers: of the repos with an install file, dependencies installed for 85% from October 2026 (53/62) vs 48% from October 2023 (36/75). Over three runs each, seven models repaired 18 to 28 of 50 broken repos on average, vs 13 for the best rule-based script, but only 6 to 18 with the authors' declared versions kept ([RepairGym](https://github.com/garg-tejas/repairGym))
- Does RL teach a small model new math problems, or just find known answers more often? GRPO raised Qwen3-0.6B's MATH-500 pass@1 from 27.6% to 46.4%, GSPO to 44.5%, but pass@64 by only 3 to 7 points: mostly it finds solutions more often ([experiment](https://github.com/garg-tejas/teaching-mistral-to-think)). In an earlier Mistral-7B GRPO run, an apparent drop from 58.0% to 45.4% on an internal split traced back to two evaluation faults that hit only the GRPO model
- Emergency-dispatch environment where one LLM agent runs six units, as a 20-node city POMDP. GRPO on Qwen3-4B, adversarial curriculum, radio delays, ghost calls ([DispatchR](https://github.com/garg-tejas/dispatchR)). Three-person hackathon team project; a later audit found the reward let a policy score +0.60 while every patient died, now -1.64
- Prompt versioning + eval platform with A/B testing and LLM-as-judge scoring ([PromptLab](https://github.com/garg-tejas/prompt-lab)). On 1,600 Spider answers the judge agreed with running the SQL only 71.8% of the time (kappa 0.44; passing everything gets 68.2%). Paired statistical comparison of runs, a CI eval gate, and a pipeline tested by killing workers mid-run

**Agents & RL:**
- Research assistant that drafts a survey from a topic or one paper. LangGraph pipelines over arXiv + Semantic Scholar, with every citation checked in code ([ArXiv Scout](https://github.com/garg-tejas/arxiv-scout))
- Environment where an LLM agent investigates log anomalies from a shell sandboxed with Landlock, graded on what broke, which service and when. 72 escape attempts in the test suite ([Log Anomaly Investigation Environment](https://github.com/garg-tejas/log-anomaly-openenv))

**Research:**
- XAI framework for diffusion-based medical classifiers. Interpretability across 1000 denoising timesteps ([repo](https://github.com/garg-tejas/xai-diffusion-based-models))
- DiffMIC-v2 from scratch. Diabetic retinopathy grading with dual-granularity conditioning, 84.1% on APTOS-2019 ([repo](https://github.com/garg-tejas/diffmic-from-scratch))

**Systems:**
- Sales call intelligence with streamed transcription, speaker diarization and Q&A over the transcript. Hybrid search with speaker labels lifts MRR from 0.620 to 0.670 on 244 QMSum questions ([SalesLens](https://github.com/garg-tejas/sales-lens))
- RAG-based CS interview prep platform. Structured output pipeline; found a vector index returning only 15.5% of the true top-20 matches and replaced it with one that finds 99.1% ([Recall.cs](https://github.com/garg-tejas/recall-cs))
- Real-time PPE compliance monitoring. Event-driven, with EMA fusion and hysteresis to ride out missed detections: event precision 0.04 → 0.85 and recall 0.41 → 0.99 under simulated light noise ([SentinelVision](https://github.com/garg-tejas/lab-safety-monitor))
- NL→SQL with read-only and schema checks, 82.6% execution accuracy on 1,034 Spider dev questions (DeepSeek V4.1 Flash) ([NL2SQL](https://github.com/garg-tejas/nl2sql))
- Medical report parser with Gemini vision, OCR + Gemini and on-device paths. Code recomputes every High/Low/Normal instead of trusting the model ([BloodParser](https://github.com/garg-tejas/blood-report-parser))

**For myself:**
- Knowledge curation tool with contradiction detection, where every conflict must quote both sources word for word. Because saving tabs isn't the same as learning ([Noesis](https://github.com/garg-tejas/noesis))

---

## Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)


**ML/AI**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/🤗_Hugging_Face-FFD21E?style=flat-square&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)



**Frameworks & Tools**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)



---

## What I care about

- Interpretability, not just accuracy
- Systems that handle real constraints: occlusion, latency, limited compute
- Honest reporting, including the parts that didn't work
- READMEs that actually explain the tradeoffs

---

[tejas@tejasgarg.in](mailto:tejas@tejasgarg.in) • [Portfolio](https://tejasgarg.in) • [LinkedIn](https://linkedin.com/in/tejas-garg)

<sub>📍 Bangalore • IIIT Nagpur '27</sub>
