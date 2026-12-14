# Sami · 0c33 · SBM Labs

AI Systems Engineer based in Riyadh, SA.

I design agentic pipelines in **pure Python** — no framework bloat, no abstraction overhead.  
Everything runs locally on AMD GPUs via ROCm: RDNA4 with llama.cpp, and two 2018-era MI50s with vLLM and custom engines.  
Security isn't an afterthought: eJPT · eMAPT · eWPT-level web pentesting.

---

## Now

Running big models on old hardware: **Qwen3.8-27B** with a 200k-token context and 74 tok/s with speculative
decoding, and **DeepSeek-V4.1-Flash (552B MoE) at ~10 tok/s**, both on two AMD MI50 16 GB cards from 2018.
Now also **Qwen3.8-Flash-Next (125B MoE)** on my gfx906 port of the Strata engine (~41 tok/s decode, 535 tok/s prompt
reading at 32k), with Hy4-Flash and Inkling-2-Mini ports on the same cards.
Custom HIP kernels, inference-engine ports and every number from a logged run.

---

## Technical Focus

- **Agentic AI**  
  Multi-agent orchestration, pipeline design, local LLM inference, pure Python systems

- **LLM Inference on AMD**  
  vLLM · llama.cpp · custom HIP kernels for gfx906 · speculative decoding (DFlash2, MTP) · MoE expert offloading

- **Infrastructure**  
  Proxmox · OPNsense · LXC · WireGuard · Cloudflare Tunnel · multi-VLAN homelab

- **Security**  
  Web pentesting (eWPT-level) · network analysis · eJPT certified · eMAPT completed

- **Systems & Tooling**  
  ESP32-CAM · YOLO · ROCm/AMD · SQLite · Go · static-first web (no frameworks unless earned)

---

## Projects

| Project | Description |
|---|---|
| [mi50-vllm-lab](https://github.com/0c33/mi50-vllm-lab) | Qwen3.8-27B on 2× AMD MI50: 200k-token agent context, 74 tok/s with speculative decoding, five custom HIP kernels |
| [DeepSeek on MI50](https://github.com/0c33/project-maya/tree/gfx906-deepseek) | Project Maya's DeepSeek-V4.1-Flash engine ported to gfx906: ~10 tok/s on 32 GB of VRAM, plus a page-cache fix for decode freezes |
| [mi50-strata](https://github.com/0c33/mi50-strata) | The Strata engine on gfx906: Qwen3.8-Flash-Next 125B MoE at ~41 tok/s on 2× MI50 with custom expert/router kernels and disk KV parking; Hy4-Flash and Inkling-2-Mini (54.6 tok/s) ports |
| [mi50-strata-tuning](https://github.com/0c33/mi50-strata-tuning) | How it was tuned: A/B and decision benches, 160+ engine configs, raw results, a 5-task coding-agent benchmark, decode expert kernels |
| [gfx906-moe-kit](https://github.com/0c33/gfx906-moe-kit) | Recipes, Docker builds and gfx906 patches for big MoE models on 2× MI50: Strata, Xolotl (DeepSeek-V4.1), Avalon, llama.cpp |
| [mi50-gpu-tune](https://github.com/0c33/mi50-gpu-tune) | Keeping passively cooled MI50s under 90 °C: a power-cap guard daemon, a job watchdog, thermal and power sweeps |
| [Agentic AI Architect](https://github.com/0c33/Agentic-Ai) | Framework-free multi-agent orchestration in pure Python |
| [agent-fitness](https://github.com/0c33/agent-fitness) | Phase-based reasoning pipeline: Analyze → Think → Summarize → Decide |
| [AI Agent Subtitle Downloader](https://github.com/0c33/Ai-Agent-Subtitle-Downloader) | 9-agent LangGraph pipeline · Sonarr + SubDL APIs |

---

## Writing

[blog.sbm-labs.com](https://blog.sbm-labs.com): write-ups in Arabic and English, including the dual-MI50 series on running LLMs on old AMD GPUs.

---

*Design for clarity. Build for control. Ship without the bloat.*
