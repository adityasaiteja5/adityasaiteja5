<p align="center">
  <img src="https://raw.githubusercontent.com/aditya25058/aditya25058/main/assets/banner.png" alt="Aditya Sai Teja B: AI systems, LLM inference, GPU computing" width="100%">
</p>

<h2 align="center">Hi, I'm Aditya 👋</h2>

<p align="center">
  I build systems that run giant AI models on everyday hardware: <b>LLM inference</b>, <b>Mixture-of-Experts serving</b>, and <b>CPU/GPU kernels that agree bit for bit</b>.<br>
  M.Tech CSE (AI) at <b>IIIT-Delhi</b>, NESt Lab.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aditya-sai-teja-b-013a98251/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://dev.to/vahana"><img src="https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="dev.to"></a>
  <a href="https://medium.com/@vahana"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://vahana.hashnode.dev"><img src="https://img.shields.io/badge/Hashnode-2962FF?style=for-the-badge&logo=hashnode&logoColor=white" alt="Hashnode"></a>
  <a href="https://pypi.org/project/vahana/"><img src="https://img.shields.io/badge/PyPI-vahana-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="PyPI"></a>
</p>

---

## <img src="https://raw.githubusercontent.com/aditya25058/aditya25058/main/assets/vahana.png" width="28" align="top"> Vahana: exact MoE inference, open source

**[vahana-ai/Vahana](https://github.com/vahana-ai/Vahana)** runs Mixture-of-Experts language models that are bigger than your GPU, with **bit-identical output on any CPU or GPU**: a laptop GPU, an H100, x86, ARM or a Mac, under any batching. Any answer can be re-checked on another machine with `vahana verify`: PASS or FAIL, no tolerance.

<table>
<tr>
<td width="50%">

**What it does**
- Qwen3-30B (4-bit) on a **4 GB laptop GPU**: **1.6–1.9×** faster decode than llama.cpp, first token **2.8×** sooner
- **16 GB M4 Mac:** up to **5.4×** faster than llama.cpp on Metal
- **DeepSeek-Coder-V2 236B:** 7.49 tok/s on a 16 GB GPU budget
- Continuous batching where every response equals the request run alone
- 18 MoE families; verifiable inference receipts

</td>
<td width="50%">

**How**
- One dot-product rule (16 fp32 lanes, ascending order, fixed sum tree) implemented identically in **C++ (AVX-512, AVX2, NEON)** and **Triton**
- GPU expert cache + exact CPU kernels + disk streaming
- Every benchmark pre-registered, losses published too: on a plain 2-core CPU, llama.cpp is 3.5× faster

```bash
pip install vahana
vahana selftest
```

</td>
</tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/vahana-ai/Vahana/main/docs/demo.gif" alt="Vahana: generate on a 4 GB GPU, verify bit for bit on the CPU" width="85%">
</p>

---

## 🔬 What I work on

- **LLM inference & serving:** expert offloading, GPU/CPU/RAM/disk placement, continuous batching, speculative decoding
- **Numerics:** reproducible, batch-invariant, cross-device exact arithmetic
- **Systems for AI:** research with Dr. Bapi Chatterjee (MoE inference systems) and Dr. Rinku Shah (NESt Lab: networks and systems for AI)
- **NLP:** built a Hindi GPT and sentiment classifier from scratch in PyTorch

## 📄 Publication

**EmoConsult: Emotion-Based Content and Wellness Solutions Using MediaPipe and DL**, Springer, *Information Systems Engineering and Management* vol. 42 (ICAISE), 2025. [Read it](https://link.springer.com/chapter/10.1007/978-3-031-90482-0_4)

## ✍️ Recent writing

- [Introducing Vahana: run MoE models bigger than your GPU, with the same bits on every device](https://dev.to/vahana/introducing-vahana-run-moe-models-bigger-than-your-gpu-with-the-same-bits-on-every-device-4d67)
- [Same model, same prompt, different answer: where LLM nondeterminism really comes from](https://dev.to/vahana/same-model-same-prompt-different-answer-where-llm-nondeterminism-really-comes-from-480m)

## 🛠️ Tools I use

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Triton-000000?style=flat-square&logo=openai&logoColor=white" alt="Triton">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

---

<p align="center"><i>Open to AI infrastructure, inference and ML systems roles. If you run Vahana on your hardware, I'd love to see the numbers.</i></p>
