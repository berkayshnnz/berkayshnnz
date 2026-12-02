<img src="assets/cover.jpg" alt="AI on hardware people can own. Illustration of a graphite accelerator chip with copper traces." width="100%" />

# Berkay Şahin

I founded **Valerois** to build AI products and research language models that can train and run on consumer hardware. My work spans multi-agent desktop and web apps, language-model training and inference, and computer architecture.

[Valerois](https://valerois.com/) · [GitHub organization](https://github.com/ValeroisAI) · [Research publications](https://zenodo.org/communities/valerois) · [LinkedIn](https://www.linkedin.com/in/berkayshnnz/)

## Products and research

### Nova · AI agents for desktop and web

A workspace where multiple AI models plan tasks together, work with files, use tools, and check their results. Explore [Nova](https://nova.valerois.com/) or open the [browser workspace](https://studio.valerois.com/).

### Heimdall-Bit & Bifrost · Language models on one GPU

**Heimdall-Bit** combines recurrent layers and attention with 1-bit feed-forward layers. The 337M-parameter model was trained from scratch on 3.7B tokens using one AMD Radeon RX 9070 XT.

**Bifrost** replaces selected attention layers in existing models with fixed-size state. For Qwen3.8-27B at 128K tokens, the calculated f16 KV cache falls from 8.0 GB to 2.5 GB. The published evaluation also reports a drop in exact retrieval at longer contexts.

<a href="https://valerois.com/research/bifrost/qwen/"><img src="assets/bifrost-cache.png" alt="Calculated f16 KV cache at 128K tokens for Qwen3.8-27B. Original, 8.0 GB. Bifrost, 2.5 GB." width="760" /></a>

[Code &amp; reproduction](https://github.com/ValeroisAI/Heimdall2) · [Benchmarks](https://valerois.com/benchmarks/) · [Model cards](https://huggingface.co/valerois)

### Saturn · Bounded-memory sequence modeling

A PyTorch research project that tests recall and prediction under fixed carried-state budgets. It includes one-million-token synthetic recall experiments and WikiText-2 evaluations with reproduction commands. [Code and experiments](https://github.com/ValeroisAI/Saturn)

### Mercury-1 · RISC-V accelerator research

An open-source, pre-silicon GPU design for AI training. The repository includes a virtual machine that runs FP8 kernels, SystemVerilog prototypes, and a browser workbench for exploring simulation results.

<a href="https://github.com/ValeroisAI/Mercury"><img src="assets/mercury-concept.jpg" alt="Mercury-1D concept rendering with two compute chiplets on an accelerator module" width="760" /></a>

[Code &amp; runnable kernels](https://github.com/ValeroisAI/Mercury) · [Architecture &amp; pre-silicon status](https://valerois.com/research/mercury/)

## Other public work

- [TypoGuard](https://github.com/ValeroisAI/TypoGuard) — a browser extension prototype for mistyped domains, with a React frontend and FastAPI backend in the public repository.
- [EduConnect](https://github.com/ValeroisAI/EduConnect) — a Firebase school communication prototype for messaging and appointments. The public repository contains part of the project.
- [HyperPoll](https://github.com/ValeroisAI/HyperPoll) — an experimental Windows input utility written in C++.
- [Contiunne](https://github.com/ValeroisAI/Valerois-Architecture), [Otoya](https://github.com/ValeroisAI/Otoya-Architecture), and [Valkir 16L](https://huggingface.co/valerois/valkir-16l-early-train) — early architecture experiments and model research notes.

## Tools I work with

- **AI systems** · Python, PyTorch, ROCm, model evaluation, quantization, and Model Context Protocol (MCP)
- **Web and apps** · JavaScript, React, HTML/CSS, FastAPI, REST APIs, MongoDB, and Firebase
- **Systems** · C++, RISC-V, SystemVerilog, FPGA prototyping, and simulation

I’m open to remote, part-time, and project-based work in AI engineering, automation, and full-stack development. [Connect on LinkedIn](https://www.linkedin.com/in/berkayshnnz/)
