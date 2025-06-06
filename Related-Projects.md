# Rough Notes on the Minecraft AI Landscape

This is my rough understanding. There are likely errors. Please correct me.

---

## Research Platforms & Projects

### **MineRL**
- Goal: Learn complex tasks from human demonstration and reward.
- Most similar to **MCio** — MCio aims to offer a similar interface but built on modern modding infrastructure.
- Created at **CMU**.
- Used in the **MineRL BASALT** and **MineRL Diamond** competitions.

### **Project Malmo**
- Created by **Microsoft Research** (2016).
- [Malmo Website](https://microsoft.github.io/malmo/blog/Getting_Started/)
- Original basis for MineRL
- **MalmoEnv**: Python Gym interface.
- **MARLO**: Multi-agent extension; launched via crowdAI (2018).

### **MineDojo**
- Extended/forked from MineRL with additional Internet-scale data and knowledge grounding.
- [Paper (NeurIPS 2022)](https://arxiv.org/abs/2206.08853): _Building Open-Ended Embodied Agents with Internet-Scale Knowledge_
- Includes **MineCLIP**: Foundation model trained on gameplay videos.
- Created by researchers at **Nvidia**, **Stanford**, **UT Austin**, etc.
- Core authors: Linxi (Jim) Fan, Guanzhi Wang, Yunfan Jiang, Anima Anandkumar...

### **Dreamer**
- World model-based RL framework (not Minecraft-specific, but relevant to MC AI).
- Authors: Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, Timothy Lillicrap
- [Dreamer site](https://danijar.com/project/dreamer/)
- Paper: _Mastering Diverse Domains through World Models_

### **VPT (Video PreTraining)**
- By **OpenAI** (2022).
- Trains on YouTube videos of Minecraft to imitate human play.
- Uses behavioral cloning from unlabeled data.
- [OpenAI blog](https://openai.com/research/vpt)

### **Voyager**
- LLM-driven agent that autonomously explores and learns in Minecraft.
- Uses **Mineflayer** (JS bot API) with an LLM agent loop.
- Authors: Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Anima Anandkumar...
- Paper: _Voyager: An Open-Ended Embodied Agent with Large Language Models_ (2023)
- [GitHub](https://github.com/MineDojo/Voyager)

#### Voyager forks:
- **QuestLlama**: [atomwalk12/QuestLlama](https://github.com/atomwalk12/QuestLlama) — uses LLaMA 3 models.
- **Voyager-Ollama**: [Janmorgen/Voyager-Ollama](https://github.com/Janmorgen/Voyager-Ollama) — local LLM with Ollama.
- **MindAgent** (see below)

### **MindAgent**
- [Website](https://mindagent.github.io/)
- Built by Microsoft + Stanford (Fei-Fei Li).
- Similar LLM+API control via Minecraft.
- Related to the **World Labs** project.

### **STEVE-1**
- [GitHub](https://github.com/Shalev-Lifshitz/STEVE-1)
- By University of Toronto.
- Learns from Internet-scale video demonstrations.
- Integrates **MineRL**, **MineCLIP**, **MineDojo**.

### **CraftJarvis**
- Paper: _GROOT: Learning to Follow Instructions by Watching Gameplay Videos_
- LLM + Vision model to execute instructions in Minecraft.
- Similar in spirit to VPT.

---

## Tools, APIs & Other Projects

### **Mineflayer**
- JavaScript bot API for Minecraft (used by Voyager).
- Has Python bindings via WebSocket wrappers.

### CraftGround
- In a similar vein to MCio
- "CraftGround provides a lightweight and customizable environment for reinforcement learning experiments using Minecraft."
- [GitHub](https://github.com/yhs0602/CraftGround)

### **Baritone**
- [GitHub](https://github.com/cabaletta/baritone)
- Heuristic-based Minecraft pathfinding bot.
- Often used in client mods like Impact or with automation agents.

### **Minepal**
- [Minepal Website](https://minepal.net/)
- “Your AI companion in Minecraft” — LLM-based chatbot player?

### **Altera**
- [altera.al](https://altera.al/)
- Effort to build “machines with human qualities” for games.
- Seems to use LLMs to drive Minecraft characters.

### **World Labs**
- [worldlabs.ai](https://www.worldlabs.ai/)
- Research lab from Fei-Fei Li's group.
- Focused on **Spatial AI** and **Large World Models**.
- Minecraft is one of their interactive 3D testbeds.
