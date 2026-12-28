# Hi there, I'm Arun Siddardha 👋

<p align="center">
  <img src="assets/hero.png" width="100%" alt="Arun Siddardha. I make AI models run fast, cheap and private on GPUs. Founder of Feynix AI, ex-Blackbox AI, ex-Microsoft, IIT Hyderabad.">
</p>

### Founder at Feynix AI | GPU Inference & Systems Engineer

**Making AI models run fast, cheap and private on GPUs, building [Veto](https://github.com/ArunSiddardha/veto-ai) to keep AI agents safe, and getting ready for a post-quantum world.**

<p>
  <img src="assets/badge-feynix.png" height="28" alt="Founder, Feynix AI">
  <img src="assets/badge-socc.png" height="28" alt="PerfMon, ACM SoCC 2025">
  <a href="https://github.com/ArunSiddardha/veto-ai"><img src="assets/badge-veto.png" height="28" alt="Veto, AI agent safety"></a>
  <a href="https://github.com/ArunSiddardha/notch"><img src="assets/badge-notch.png" height="28" alt="Notch, open source"></a>
  <a href="https://github.com/ArunSiddardha/pqc-probe"><img src="assets/badge-pqc.png" height="28" alt="pqc-probe, post-quantum"></a>
  <a href="https://blindspot-deck.vercel.app"><img src="assets/badge-blindspot.png" height="28" alt="Blindspot Impulse buildathon demo"></a>
</p>

---

## 👨‍💻 About Me

I work on the layer under the model. Before Feynix I worked on LLM inference at Blackbox AI. I'm ex-Microsoft and studied at IIT Hyderabad. My work centers on:

- **Fast, cheap LLM serving:** getting more users out of every GPU, from one L40S to fleets of Blackwell GPUs.
- **Confidential AI:** running LLMs inside hardware enclaves, so prompts and weights stay private even from the cloud.
- **AI agent safety:** small models that check what an agent is about to do, before it does it.
- **Physics on GPUs:** a side interest; at a buildathon I helped build a GPU-native crash solver that makes simulation data in seconds, not hours.
- **On the side:** exploring quantum computing and contributing to open source.
- **Quantum:** quantum computing is a big interest of mine, and so is what it breaks first: today's encryption. I scanned about 5,000 companies for post-quantum TLS readiness.

<p align="center">
  <img src="assets/work.png" width="100%" alt="At a glance: world-first secured LLM inference on B300s inside Intel TDX, 3x work per GPU across about 345 Blackwell GPUs, 2.25x throughput on one L40S, number 1 of 7 on Artificial Analysis, PerfMon at ACM SoCC 2025, about 5,000 companies scanned for post-quantum TLS, Notch, and the Blindspot Impulse buildathon project.">
</p>

---

## 🌟 Featured Work

### 🔐 Confidential Inference at Blackbox AI

- **World first:** secured LLM inference on NVIDIA **B300s**, running inside an Intel TDX enclave.
- **At fleet scale:** **3×** the work per GPU across about 345 Blackwell GPUs, taking cost from $0.14 to **$0.036 per million tokens**.
- **Artificial Analysis:** **#1 of 7** serving Nemotron 3 Ultra, at 436 tokens/s.

### ⚡ Feynix AI - More Users per GPU

- **Results:** **2.25×** goodput on one NVIDIA L40S, twice the users inside the latency target, and p95 time to first token down from 1.93 s to 0.50 s.

### 💥 [Blindspot Impulse](https://blindspot-deck.vercel.app) - GPU Crash Physics (Buildathon Project)

- **The problem:** physics AI is limited by simulation data, and one full-vehicle crash run takes 10 to 15 hours on a CPU cluster.
- **What we built:** a GPU-native solver for nonlinear mechanics, with Bishal Naik at the EF buildathon.
- **Results:** a Toyota Yaris into a rigid wall at 56.3 km/h in **48 s**, against 22 min on OpenRadioss with the same mesh (**27.7×**, without contact modelling yet). Deformation matches OpenRadioss at r = 0.997. 2,400 crashes generated and a neural-operator model trained on them in **1.5 h**.
- [Live demo](https://blindspot-deck.vercel.app)

---

## 🛠️ Open Source

### 🚦 [Veto](https://github.com/ArunSiddardha/veto-ai) - Checks What Your AI Agent Is About to Do

- A small 68M model that looks at each command, file edit and tool call before it runs, then lets it through, asks you or blocks it.
- Runs on your own computer without a GPU, and learns how you work.
- Did better than five other small open safety models on four public tests of AI agent attacks. [Every result](https://github.com/ArunSiddardha/veto-ai#full-results) is on the page, including the weak ones.
- Works with Claude Code. Apache-2.0. [Model on Hugging Face](https://huggingface.co/ArunSIddu/veto-68m).

### 🟣 [Notch](https://github.com/ArunSiddardha/notch) - An AI That Lives in Your Mac's Notch

- Sees what's on your screen and explains it by drawing on it, in 2D and 3D, by voice or text.
- Takes Mac actions only after you say yes, and runs on your own Claude plan. MIT licensed.

### 🛡️ [pqc-probe](https://github.com/ArunSiddardha/pqc-probe) - Is Your Server Post-Quantum Ready?

- Checks whether a TLS server accepts post-quantum key exchange. One file, no dependencies.

### 🛕 [darshan-rush](https://github.com/ArunSiddardha/darshan-rush) - Voice-First Temple Darshan Booking

- Slot booking and crowd management you can talk to in Telugu, Tamil, Malayalam, Kannada, Hindi or English.

---

## 📚 Research

1. **PerfMon**: eBPF-based performance monitoring. Co-author · ACM SoCC '25

---

## 🧰 What I Work With

`GPU kernels` `vLLM` `Speculative decoding` `Quantization` `Intel TDX` `Post-quantum TLS` `eBPF` `Neural operators` `Python` `TypeScript` `Swift`

## 📫 Reach Me

<p>
  <a href="https://www.linkedin.com/in/arun-siddardha/"><img src="assets/badge-linkedin.png" height="28" alt="LinkedIn: arun-siddardha"></a>
  <a href="mailto:admin@feynixai.com"><img src="assets/badge-work.png" height="28" alt="Work email: admin@feynixai.com"></a>
  <a href="mailto:arunsiddardha19@gmail.com"><img src="assets/badge-personal.png" height="28" alt="Personal email: arunsiddardha19@gmail.com"></a>
</p>

<br>

<p align="center"><sub>Ask me about winning a campus election by knocking on 3,000 hostel doors.</sub></p>
