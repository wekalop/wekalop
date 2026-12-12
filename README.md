<h1 align="center">Hassan Medhat</h1>

<h3 align="center">AI Engineer @ FlairsTech | AI Agents & RAG Systems | AI Major at Nile University</h3>

<p align="center"><strong>I turn AI capabilities into useful products - combining retrieval, agent workflows, backend services, and interfaces that people can actually rely on.</strong></p>

<p align="center">
  <a href="https://wekalop.xyz"><strong>Portfolio: wekalop.xyz</strong></a> |
  <a href="https://www.linkedin.com/in/hassan-medhat-a999a7273/">LinkedIn</a> |
  <a href="mailto:h.medhat2446@nu.edu.eg">Email</a>
</p>

---

## About me

I am an **AI Engineer at FlairsTech**, working with AI agents, and a third-year student at **Nile University**, pursuing a B.Sc. in Information Technology & Computer Science with an **AI major** (expected July 2028, GPA: 3.59/4.00).

I start with the real workflow, define the knowledge and decisions the system needs, ground AI behavior in retrieval, then build the surrounding full-stack product that makes it practical to use.

My work spans several layers of computing: real-time voice AI agents, optimization algorithms, desktop and web applications, data analysis, browser extensions, and digital hardware. Alongside building software, I qualified for the **2025 ICPC ECPC**, taught discrete mathematics as a junior teaching assistant, and mentor students in algorithms and competitive programming.

**Currently:** open to collaborations.

## Flagship project

### [Jev Voice Agent](https://github.com/wekalop/jev-voice-agent)

A real-time, speech-to-speech customer-service agent where a fast decision model routes every turn and an LLM only writes the reply, with safety rules enforced in code. It is built for Nabda, a fictional Egyptian telecom.

- **How it works:** Whisper transcribes the caller. TypeSafe's Jev model scores intent, sentiment, urgency, hand-off and account needs. Code enforces identity checks and picks the knowledge files, a second Jev check decides whether the question is answerable, Qwen writes a reply of at most three sentences, and Cartesia voices it sentence by sentence.
- **Safety in code, not the prompt:** a customer record never reaches the LLM until the caller's identity is verified, so it cannot leak what it never received.
- **Benchmarked on 100 labelled questions:**
  - The decision step took **190 ms median / 227 ms p95** with Jev, against 484 ms / 1,504 ms for an LLM classifier.
  - Accuracy on whether a question can be answered was **97%**, against 77% for the classifier.
- **Honest caveats:**
  - Those timings measure TypeSafe's Jev model inside my pipeline. My work is the agent design, routing, safety rules, voice pipeline and benchmark harness.
  - The test labels were written by the same side as the questions.
- **Built with:** Python, JavaScript, Cloudflare Workers, Groq (Whisper, Qwen), Cartesia TTS, Silero VAD, Pipecat / WebRTC
- **Case study:** [wekalop.xyz/work/jev-voice-agent](https://wekalop.xyz/work/jev-voice-agent)

## Products I shipped

### [Azkar Extension](https://chromewebstore.google.com/detail/dfgallpiiognljchphiapbmoaifflmkg) - live on the Chrome Web Store

[![Chrome Web Store version](https://img.shields.io/chrome-web-store/v/dfgallpiiognljchphiapbmoaifflmkg?label=Chrome%20Web%20Store)](https://chromewebstore.google.com/detail/dfgallpiiognljchphiapbmoaifflmkg)
[![Chrome Web Store rating](https://img.shields.io/chrome-web-store/stars/dfgallpiiognljchphiapbmoaifflmkg)](https://chromewebstore.google.com/detail/dfgallpiiognljchphiapbmoaifflmkg)

Daily Islamic azkar reminders and accurate, location-based prayer times, right in the browser. It is published as **AzkarV1 - أذكار ومواقيت الصلاة**.

- **Features:**
  - random azkar popups from a curated set;
  - a floating widget with the next prayer and a live countdown;
  - GPS or manual-city prayer times via the Aladhan API;
  - a visual and sound alert 15 minutes before each prayer.
- **Built with:** JavaScript, Chrome Extensions API (Manifest V3), HTML/CSS, Aladhan Prayer Times API
- **Links:** [Add to Chrome](https://chromewebstore.google.com/detail/dfgallpiiognljchphiapbmoaifflmkg) | [Source](https://github.com/wekalop/Azkar-extension-chrome) | [Case study](https://wekalop.xyz/work/azkar-extension)

## Featured public projects

### [PixelCopy](https://github.com/wekalop/PixelCopy)

A privacy-first Windows desktop application that extracts editable English and Arabic text from images, screenshots, clipboard content, and screen selections using local OCR, without uploading source content.

- **Why it is interesting:** It uses a typed, layered architecture with presentation, domain, service, infrastructure, controller, and worker boundaries. OCR and other expensive work run on cancellable background workers, and tests, static typing, CI, and release verification support maintainability.
- **Built with:** Python 3.12+, PySide6, PaddleOCR, OpenCV, Pillow, pytest, Ruff, mypy, PyInstaller, GitHub Actions
- **Status:** Pre-alpha. Implemented so far:
  - image import and global screen capture;
  - English/Arabic OCR;
  - editing and copy/export actions;
  - themes and a portable Windows build.

### [MonitorFusion](https://github.com/wekalop/MonitorFusion)

A Windows multi-monitor compositor that captures connected displays and renders them onto one GPU-backed canvas for screen sharing and streaming workflows.

- **Why it is interesting:** It works directly with DXGI Desktop Duplication and D3D11 textures, keeping frames in GPU memory and composing them through vertex and pixel shaders without CPU frame readback. The codebase separates capture, rendering, canvas, sharing, UI, and OBS integration concerns.
- **Built with:** C++, DirectX 11, DXGI, D3D11, HLSL, ImGui, CMake

### [Online Course Enrollment System](https://github.com/wekalop/OnlineCourseEnrollmentSystem)

A complete Java desktop application for managing students, courses, schedules, authentication, and enrollments with persistent storage.

- **Why it is interesting:**
  - It goes beyond CRUD with capacity rules, student and instructor conflict detection, salted password hashes, dashboard charts, and CSV/PDF reporting.
  - Its controllers, models, DAO-style database layer, utilities, and views keep responsibilities separated.
- **Built with:** Java 17+, Swing, SQLite, JDBC, JFreeChart, OpenPDF, Maven

## Additional engineering work

These projects are documented in my resume but do not currently have public repositories on this profile:

- **OptiSchedule AI:** a FastAPI and Next.js scheduling platform built around a genetic algorithm and a greedy baseline.
  - In a 235-exam test case covering 4,265 students and 38 rooms, the documented GA result cut conflicts from 785 to 11.
  - The same run reached 92.8% schedule quality in about 41 seconds.
- **RISC-V processor control unit:** Verilog instruction decoding, control-signal generation, and datapath coordination for RV32I, verified with processor simulation and instruction-level testbenches in Vivado.
- **Sports analytics dashboard:** a Python data pipeline that collected European football data from six sources and analyzed possession, salary-performance alignment, and squad age using Pandas and statistical visualizations.

## Experience

| Role | Organization | Dates |
| --- | --- | --- |
| **AI Engineer** - building with AI agents | FlairsTech | Present |
| **Junior Teaching Assistant, Discrete Mathematics** - weekly labs for about 30 students | Nile University | Oct 2025 - Feb 2026 |
| **Junior Mentor, ICPC Club** - algorithms, data structures, contest training | Nile University | Oct 2024 - Present |
| **Software Development Trainee** - collaborative OOP projects in C# and .NET | Microsoft Student Clubs on Campus | Dec 2025 - Feb 2026 |

## Technical toolkit

| Area | Technologies |
| --- | --- |
| **AI agents & retrieval** | AI agents, RAG, hybrid retrieval, LangChain, Groq (Whisper, Qwen), Cartesia TTS, Silero VAD, Pipecat |
| **Programming languages** | Python, TypeScript, JavaScript, C++, Java, C#, C, SQL, Verilog, HTML/CSS |
| **Backend & web** | NestJS, FastAPI, Prisma, PostgreSQL, React, Next.js, Cloudflare Workers |
| **AI, optimization & data** | Genetic algorithms, constraint optimization, PaddleOCR, OpenCV, Pandas, Matplotlib, Seaborn, BeautifulSoup |
| **Desktop & extensions** | PySide6, Java Swing, .NET, Chrome Extensions (Manifest V3) |
| **Systems & graphics** | DirectX 11, DXGI Desktop Duplication, D3D11, HLSL, ImGui |
| **Databases** | PostgreSQL, SQLite, JDBC |
| **Engineering tools** | Git/GitHub, CMake, Maven, pytest, Ruff, mypy, GitHub Actions, PyInstaller, Vivado |

## Current focus

- **AI agents** that make fast, checkable decisions mid-workflow, with safety rules in code rather than in prompts.
- **RAG systems** that retrieve approved context first and stay useful when the model is unavailable.
- **Applied AI and full-stack engineering:** the APIs, data, and interfaces that turn a model into a product people rely on.

## Let's work together

I am **open to collaborations**, especially on AI agents, retrieval systems, voice AI, and products that have to work for real users. You can also ask the AI assistant on my portfolio about my work: [wekalop.xyz/hassan-ai](https://wekalop.xyz/hassan-ai).

- **Portfolio:** [wekalop.xyz](https://wekalop.xyz)
- **LinkedIn:** [hassan-medhat-a999a7273](https://www.linkedin.com/in/hassan-medhat-a999a7273/)
- **Email:** [h.medhat2446@nu.edu.eg](mailto:h.medhat2446@nu.edu.eg)

---

<p align="center"><strong>Build the algorithm. Understand the system. Ship the result.</strong></p>
