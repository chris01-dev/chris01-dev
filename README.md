# <div align="center">Welcome to my page! 👋</div>
<h1 align="center">
  <img src="https://i.imgur.com/Svfau9M.gif" alt="Welcome to my Page!" width="600">
</h1>

<div align="center">

  **I'm Chris, a full-time software engineer, part-time game developer, and staring at numbers expert.**  
  _I also dibble dabble in financial stuff in my free time._

</div>

<h1 align="center">
  <img src="https://i.imgur.com/l8yfgHq.png" alt="Mini Byte Studio LLC Logo" width="200">


</h1>

---

# <div align="center">Programming Projects 💻</div>

---

## 🔮 Open-Problem Oracle (Dec 2026)
**Retrieval and forecasting system for open math problems. Reads the public record of Left to Solve (62,000 formal problems and every machine-checked proof AI provers have submitted against them) and forecasts, for each problem and reduction step, the chance of an accepted proof within 1, 3 and 7 days, which AI system is most likely to deliver it, and how likely a given system is to finish a problem once it takes it on. Hybrid search with a reranker over 324,000 indexed chunks finds formal statements, similar problems and the lemmas their proofs used. Every forecast is logged before its outcome and scored after, and the track record is shown next to each number.**\
🛠️ Tools used: Python, DuckDB, LanceDB, PyTorch, Huggingface Transformers, LightGBM, FastAPI, React, TypeScript\
🔗 Documentation/Demo: https://github.com/chris01-dev/open-problem-oracle

## 🧩 Glimmer MoE Experiment (Dec 2026)
**Experiment on the real Muse Glimmer 1.5 30B (official 4-bit release) on a single RTX 5090: regroup each layer's feed-forward neurons into routed "experts" by which ones fire together, without changing any weights, train a tiny router, and chain drafter, fast mode and full mode into one decoder. Full mode stays bit-identical to the original model and every lossless chain reproduced plain greedy output on 20 of 20 prompts. Result: the regrouped fast mode reaches 0.92x to 0.99x of the speed of the drafter + full pair the model already ships with (itself 2.9x faster than plain decoding), and the write-up shows where the limit comes from. Includes a PyTorch port of the DFlash-2 drafter, a loader that keeps the 4-bit weights packed on the GPU, a trace replay simulator and a quality audit, with every number marked measured or modelled.**\
🛠️ Tools used: Python, PyTorch, Huggingface Transformers, safetensors\
🔗 Documentation/Demo: https://github.com/chris01-dev/glimmer-moe

## 🏘️ Neuron Village (Dec 2026)
**Pixel art village where every villager is a different small open LLM (3 to 4B, 4-bit) and its personality is a sparse set of neuron pushes in its MLPs instead of a prompt. Interactions between villagers move those neurons, a genetic algorithm with Wisdom of Crowds breeds personas across different model families through a shared activation space, and a built-in 3D neuron explorer shows every steered neuron and replays each turn token by token. Also has an economy, relationships and art the models make themselves.**\
🛠️ Tools used: Python, PyTorch, Huggingface Transformers, llama.cpp, FastAPI, Three.js\
🔗 Documentation/Demo: https://github.com/chris01-dev/neuron-village

## 📐 Erdős Problem #111: the n^(1+ε) Conjecture (Nov 2026)
**Lean 4 proof of a 1981 conjecture of Erdős: for every ε > 0 there is a graph of chromatic number ℵ₁ whose n-vertex subgraphs can be made bipartite by deleting O(n^(1+ε)) edges. Five-page paper with the full argument, plus the 731-line Lean file accepted by the Lean kernel. Not yet peer reviewed.**\
🛠️ Tools used: Lean 4, Mathlib, Claude Code\
🔗 Documentation/Demo: https://github.com/chris01-dev/erdos-111-conjecture ([paper, PDF](https://github.com/chris01-dev/erdos-111-conjecture/blob/main/paper/erdos111.pdf))

## 🖱️ Untitled Idle Clicker (Alpha 0.1.0) (Start Nov 2026)
**Windows 98-styled 2D pixel art idle game developed in Godot. Click icon.exe to earn Compute, and every big upgrade installs a new program on the desktop that's a game of its own: a brick breaker, a text adventure run by a small AI on your own PC, a dungeon crawler, a coin pusher, and a few more I'd rather you find yourself. Reboot when a run slows down to unlock a big tree of permanent skills.**\
🛠️ Tools used: Godot, GDScript, Python\
🔗 Documentation/Demo: https://github.com/chris01-dev/Untitled-Idle-Clicker

## 🦅 Project Kestrel (In-Progress) (Start Oct 2026)
**Research project combining custom hardware and machine learning.**\
🛠️ Tools used: Python, PyTorch, C++\
🔗 Documentation/Demo: [Contains Confidential Information]

## 🧠 LCT Neuron Explorer (Oct 2026)
**Local research tool that turns natural language into neuron activations: steer Qwen3.5-4B through individual neurons and compare steered, neutral, and inverted replies side by side. A built-in steering brain (Gemma-4 12B) turns plain-language wishes into measured, verified neuron recipes, shown live on a 3D map of the model.**\
🛠️ Tools used: Python, PyTorch, Huggingface Transformers, FastAPI, Three.js, PyWebView, PyInstaller\
🔗 Documentation/Demo: https://github.com/chris01-dev/LCT-Neuron-Explorer-V5

## ⚔️ Unnamed Roguelike RPG Game (Shelved)
**Top-down 2d pixel art video game developed in GameMaker, inspired from various games within the genre. Founded Mini Byte LLC and created company website.**\
🛠️ Tools used: GameMaker/GML, Aesprite, Audacity

## 📝 PDF Query LLM (Jan 2025)
**PDF text extraction and querying using LangChain and OpenAI embeddings.**\
🛠️ Tools used: Jupyter Notebook, Langchain, OpenAI Embeddings, PyPDF2, FAISS (Facebook AI Similarity Search), Tiktoken\
🔗 Documentation/Demo: [Contains Confidential Information]

## 🗣️ MyFinancingUSA LLM Chatbot (Dec 2024)
**Custom-trained LLM chatbot for training loan officers, part of machine learning college course.**\
🛠️ Tools used: Python, Huggingface\
🔗 Documentation/Demo: https://drive.google.com/file/d/1D_nqNSt8fC3ISBvc2nvMPyx5XsNnJCtf/view?usp=sharing

## ♟️ N-Queens Genetic Algorithm + Wisdom of Crowds (Nov 2024)
**Developed a genetic algorithm with wisdom of crowds implementation to solve N-Queens NP-complete problem, part of artificial intelligence college course.**\
🛠️ Tools used: Python\
🔗 Documentation/Demo: [Contains Personal Information] , https://drive.google.com/file/d/1_MxrSY1BQYMGk7JIqHEV1jkrWZXlaj-7/view?usp=sharing

## 🐴 Contract Robotic Process Automation (Aug 2023 - Present)
**Developed a robotic process automation solution that extracts key information from ever-changing contract forms. Continuously updated for over 2 years, part of software engineering internship.**\
🛠️ Tools used: Pega Robot Studio, Microsoft Power Automate, Java, Azure, Apache Spark\
🔗 Documentation/Demo: [Contains Personal Information]

## 🤑 Greedy Heuristic Algorithm (Oct 2024)
**Implemented a Greedy Heuristic algorithm to solve TSP problem, part of algorithm college course.**\
🛠️ Tools used: Python\
🔗 Documentation/Demo: https://drive.google.com/file/d/1L47I8n2yKf-332jbH1X7FBtO1Eo0Ami7/view?usp=sharing

## 📊 DFS & BFS Algorithm (Sep 2024)
**Implemented a Depth-First-Search and Breath-First-Search algorithm to solve TSP problem, part of algorithm college course.**\
🛠️ Tools used: Python\
🔗 Documentation/Demo: https://drive.google.com/file/d/115HjkG3tf9YSzPmw1_zpKxDrM0d_A8R5/view?usp=sharing

## 💊 "Pharma Pet" Game Jam (July 2024)
**Collaborated with a team in the creation of a user-friendly solution that helps individuals manage and maintain their medication orders.**\
🛠️ Tools used: Godot, Aesprite\
🔗 Documentation/Demo: https://drive.google.com/file/d/1g2NPDeeRI9Mw5Ic8XZAXA-21SQzWLi7R/view?usp=sharing

## 💽 Linux Database Engineering (Apr 2024)
**Various demonstrations of process/thread management, cpu/disk scheduling algorithms, inter-process communication techniques, part of operating systems college course.**\
🛠️ Tools used: Ubuntu Linux, C\
🔗 Documentation/Demo: [Contains Personal Information]

## 🎯 "Cave Keep" RPG Game (Apr 2024)
**Top-down 2d pixel art video game developed in Godot, part of game design college course.**\
Tools used: Unity, C++, Aesprite\
🔗 Documentation/Demo: https://drive.google.com/file/d/1MfCIJ45g1lsMtERzvbKp4NfrTY9lNfP0/view?usp=sharing

## 🍽️ "Kitchen Ware" FPS Game (Apr 2024)
**First-person 3d action game developed in Unity, part of game design college course.**\
Tools used: Unity, C++\
🔗 Documentation/Demo: [Contains Personal Information]

## 🚗 Used Vehicle Database Analysis (Apr 2023)
**Collaborated with a team in creating a user-friendly and informative platform for consumers looking to purchase pre-owned automobiles, part of database college course.**\
🛠️ Tools used: Python, SQL, PHP\
🔗 Documentation/Demo: [Contains Personal Information]

## 😎 Chaos Theory Lorenz Attractor (Mar 2023)
**Created an interactive showcase for the Lorenz Attractor algorithm developed in python.**\
🛠️ Tools used: Python\
🔗 Documentation/Demo: [Located on LinkedIn]

---

# <div align="center">Finance Projects 💻</div>

---

## 🌏 "Geoengineering the Future" Economic Research Paper (Dec 2024)
**Extensive research documentation investigating the potential use-case for geoengineering and the economic and environmental viability as climate change mitigation strategies, part of environmental economics college course.**\
🔗 Documentation/Demo: https://drive.google.com/file/d/1GnT0AKrabO5sd4fhr7AKTYdc-a508Chf/view?usp=sharing

## 📱 "Buy Now Pay Later - Too Good to be True?" Macroeconomic Research Paper (Dec 2024)
**Extensive documentation about the current consumer debt issue caused by BNPL platforms and possible policy solutions to mitigate/fix the issue, part of macroeconomics college course.**\
🔗 Documentation/Demo: https://drive.google.com/file/d/11ZKN3uir2YoReVgFullvP2LFsBsIEowK/view?usp=sharing

## 📈 Investing Thesis Log (Feb 2024)
**Personal semi-annually updated list revising my investing philosophy and financial goal setting.**\
🔗 Documentation/Demo: [Located on LinkedIn]

## ☢️ Energy Fuels Inc. Stock Analysis (Feb 2021)
**Stock analysis on the company Energy Fuels Inc. includes a industry summary, risk assessment, and growth opportunity.**\
🔗 Documentation/Demo: [Located on LinkedIn]

## 🧪 Hims and Hers Inc. Stock Analysis (Feb 2021)
**Stock analysis on the company Hims and Hers Inc. includes a industry summary, risk assessment, and growth opportunity.**\
🔗 Documentation/Demo: [Located on LinkedIn]


<!--
**chris01-dev/chris01-dev** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
