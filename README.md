# Hi, I'm Hardik

I build machine learning experiments and the software to run, inspect, and reproduce them. I also work on databases and systems projects.

**Current focus**  
 How much can we shrink a gradient sketch before training data attribution becomes unreliable?

## Featured projects

| Project | What you can explore |
| --- | --- |
| **[lowrank-lab](https://github.com/hardik17906/lowrank-lab)** | LoRA, DoRA, and PiSSA implemented from scratch in PyTorch. Includes tests for initialization, gradient flow, adapter merging, and checkpoint resume. |
| **[ML Experiment Detective](https://github.com/hardik17906/ml-experiment-detective)** | A local Streamlit app that retrieves evidence from saved Fashion-MNIST runs and helps investigate unexpected results using Ollama. |
| **[RISC-V Assembler and Simulator](https://github.com/hardik17906/CO-Project)** | A team-built Python assembler and simulator for a subset of 32-bit RISC-V, with machine-code fixtures and execution traces. |

## Benchmark spotlight

**32 recorded runs · 3 adapter methods · 1 consumer GPU**

In a short-budget SmolLM2 pilot, LoRA trained **460,800 parameters** and peaked at **799 MiB** of GPU memory. Full fine-tuning trained **134.5 million parameters** and peaked at **2,671 MiB**.

<details>
<summary>Measurement context</summary>

Both runs used SmolLM2-135M on a GTX 1650 Ti with the same 12-step training budget. The pilot also measured classification quality. The memory and parameter counts describe resource use for that setup.

[Benchmark snapshot](https://github.com/hardik17906/lowrank-lab/tree/main/benchmarks/sms-pilot-2026-10-28) · [Reproduction guide](https://github.com/hardik17906/lowrank-lab/blob/main/reports/REPRODUCTION_GUIDE.md)

</details>

## Systems and coursework

- [BeatSync DBMS](https://github.com/hardik17906/beatsync-dbms) demonstrates MySQL row locking in a collaborative music queue.
- Team projects include a [Java/MySQL university ERP](https://github.com/hardik17906/AP_ERP_SYSTEM) and [operating systems coursework](https://github.com/hardik17906/OS_SYSTEM).
