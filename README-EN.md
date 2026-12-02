# A developer who asks "why?"

[🇰🇷 한국어](README.md) | 🇺🇸 English

I listen to user feedback, share perspectives with teammates, and work through problems together.
I aim to build stable services grounded in technical evidence and measurement.

## Education

- Chung-Ang University · Art & Technology, Software Venture Convergence
- GPA **3.98 / 4.5**
- SSAFY (Samsung Software Academy For Youth), 15th cohort · Jan 2026 –
- Interests: **Backend · Infra · AI/Data Pipelines**
- Blog: [hyunjeekang.github.io](https://hyunjeekang.github.io)

## Tech Stack

### Languages

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Backend & Database

![Spring Boot](<https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white>) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Infra & DevOps

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitLab CI](<https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white>) ![AWS EC2](<https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white>) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)

### AI & Data

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

### Game & Interactive

![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white) ![Unity](https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white) ![Blender](https://img.shields.io/badge/Blender-E87D0D?style=for-the-badge&logo=blender&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![TouchDesigner](https://img.shields.io/badge/TouchDesigner-000000?style=for-the-badge&logoColor=white)

### Tools

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white) ![Claude Code](<https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white>)

## Projects

Implementation scope and measurement conditions are described in each project document (written in Korean).

| Project                                          | Period          | Summary                                                                               |
| ------------------------------------------------ | --------------- | ------------------------------------------------------------------------------------- |
| [SHERLOG](./docs/sherlog.md)                      | Oct – Nov 2026 | Equipment log post-analysis app (SEMES industry collaboration) · 🏆 Excellence Award |
| [SWITH](./docs/swith.md)                          | Aug – Oct 2026 | Algorithm study platform · 🏆 Grand Prize                                            |
| [CallMeBaby](./docs/call-me-baby.md)              | Jul – Aug 2026 | Video calls that keep conversations going with a child's own words                    |
| [Soragae](./docs/soragae.md)                      | Jun 2026        | Property-viewing notes with AI defect analysis and market prices                      |
| [Resonance](./docs/resonance.md)                  | Feb – Jul 2025 | Media art that turns news emotions into visuals and sound                             |
| [Focus On/Off](./docs/focus-on-off.md)            | Sep – Dec 2024 | Neurofeedback game controlled by EEG focus levels                                     |
| [OpenGL SOR Modeler](./docs/computer-graphics.md) | Sep – Dec 2024 | 3D modeler and first-person maze game                                                 |

### SHERLOG · Equipment Log Post-Analysis

![SHERLOG process analysis screen](./assets/sherlog/screen-summary.png)

**Oct 7 – Nov 23, 2026 · 6 people · Vice Team Lead / Backend / Infra** · SSAFY Autonomous Project Excellence Award · Best Member\
Python · FastAPI · SQLite · Electron · GitLab CI · AWS EC2 · Docker

A Windows app that rebuilds execution flows from Etch equipment logs, compares them with a normal baseline, and shows likely causes together with the log lines behind them.

- Traced 21× SQLite write amplification to an index and switched to a partial index: **−63%** disk writes when storing logs, result storage **201 → 95 s**
- Peak analysis memory **9.0 → 1.8 GB** with lightweight events that hold only the fields the analysis reads
- Built EC2 GitLab runners and preview deploys, cut CI wait **40–55%**; **88%** of lines flagged by MR AI review were fixed before merge

[Analysis engine · CI/CD · problem solving (Korean) →](./docs/sherlog.md)

### SWITH · Algorithm Study Platform

![SWITH web IDE screen](./assets/swith/screen-ide.png)

**Aug 12 – Oct 2, 2026 · 6 people · Backend / AI Integration** · SSAFY Specialized Project Grand Prize\
Java 21 · Spring Boot 4 · PostgreSQL · Redis · gpt-5-mini

A study platform that connects problem recommendations, web IDE grading, voice discussion, and AI reports in one flow.

- Made refresh-token rotation atomic with Redis Lua and idempotent for 10-second retries, which **ended logouts on rapid refresh**
- Compared 5 models on an evaluation set and chose gpt-5-mini: **51.8 → 21.2 credits** per call, comparison calls per problem **4 → 1**
- AI analysis pipeline that computes a comparison table before the LLM and verifies citations after it

[Auth · AI pipeline · problem solving (Korean) →](./docs/swith.md)

### CallMeBaby · Video Calls Driven by a Child's Words

![CallMeBaby topic suggestion during a call](./assets/callmebaby/screen-call.jpg)

**Jul 6 – Aug 10, 2026 · 6 people · Team Lead / AI** · Best Member\
Python · Whisper-small + LoRA · Kiwi · E5 · GPT-4.1 · Spring Boot · Redis · LiveKit

A video-call service that suggests topics from what the child says and creates a picture diary after the call.

- Trained Whisper-small with LoRA: child speech error rate (raw CER) **13.22 → 8.98%**
- Replaced a global call-room lock with Redis CAS: **0** lost writes out of 100 concurrent saves, other rooms answer **within 1 s**
- Interests are confirmed only after parent approval, and diaries without evidence fail instead of guessing, so the AI never decides alone

[STT training · AI pipeline · concurrency (Korean) →](./docs/call-me-baby.md)

### Soragae · AI Property-Viewing Notes

![Soragae AI report screen](./assets/soragae/screen-report.png)

**Jun 2026 · 2 people · Team Lead / Backend** · SSAFY 1st-semester capstone\
Java · Spring Boot · JPA · MySQL · FastAPI · Qwen-VL (llama.cpp) · Vue 3

Record checklists, photos, and memos on site, and get a report that combines AI defect analysis and nearby market prices into what to check before signing.

- Found sequential government API calls as the bottleneck through step-by-step timing; caching, input hashing, and bounded parallel calls cut price analysis **7.1 → 2.4 s**
- Switched defect analysis from YOLO to a VLM: **11.3 → 5.1 s** per photo, with photo upload and analysis split by an after-commit async event

[Price optimization · VLM switch (Korean) →](./docs/soragae.md)

### Resonance · News Emotion Media Art

![Resonance exhibition visuals](./assets/resonance/main.jpg)

**Feb – Jul 2025 · 4 people · Developer / Data Pipeline** · Chung-Ang University graduation exhibition\
Python · Transformers · SQLite · OSC · TouchDesigner

Analyzed the emotions of world news headlines and expressed them through moon-jar visuals and resonance sounds.

- Combined two models and penalized neutral probability: neutral classifications **over 80% → under 15%**
- Swapped only the collection source after an API outage one week before opening, then ran **3 days without downtime**

[Analysis and exhibition operation (Korean) →](./docs/resonance.md)

### Focus On/Off · EEG Neurofeedback Game

![Focus On/Off result screen](./assets/portfolio/focus-on-off.png)

**Sep – Dec 2024 · 4 people · Team Lead / Web**\
Unity · NeuroSky MindWave · Express · React · Chart.js

Connected focus data to gameplay and a results graph.

- Designed the Unity ↔ Express JSON contract and fixed failing Base64 image uploads, completing a **50-user test** without failures

[Game · web integration (Korean) →](./docs/focus-on-off.md)

### OpenGL SOR Modeler · 3D Maze Game

![SOR modeler and 3D maze](./assets/portfolio/opengl-sor.png)

**Sep – Dec 2024 · 3 people · Team Lead / Developer**\
C++ · OpenGL · GLUT

Built 3D medical-tool models from 2D points and placed them in a first-person maze.

- Owned SOR rotation, triangle faces, cross-product normals, and shading; rendering and collision share one grid so visible walls always match movement limits

[Model generation and maze (Korean) →](./docs/computer-graphics.md)

## Contact

- Email: [its.hyunjee@gmail.com](mailto:its.hyunjee@gmail.com)
- Blog: [hyunjeekang.github.io](https://hyunjeekang.github.io)
- GitHub: [github.com/hyunnni](https://github.com/hyunnni)
