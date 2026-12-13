![Hardik · Machine learning and systems](assets/profile-header.png)

I build machine learning experiments and the software to run, inspect, and reproduce them.

[Featured work](#featured-work) · [Benchmark](#benchmark) · [Toolkit](#toolkit)

> **Current question**  
> How small can a gradient sketch get before training data attribution stops being reliable?

## Featured work

### [lowrank-lab](https://github.com/hardik17906/lowrank-lab)
LoRA, DoRA, and PiSSA implemented from scratch in PyTorch. Includes adapter merging, checkpoint resume, and numerical validation.

[Source](https://github.com/hardik17906/lowrank-lab) · [Benchmark records](https://github.com/hardik17906/lowrank-lab/tree/main/benchmarks/sms-pilot-2026-10-28) · [Reproduce](https://github.com/hardik17906/lowrank-lab/blob/main/reports/REPRODUCTION_GUIDE.md)

### [ML Experiment Detective](https://github.com/hardik17906/ml-experiment-detective)
A local Streamlit app for investigating saved Fashion-MNIST runs. It compares training curves, retrieves experiment evidence, and records follow-up investigations.

[Explore the app and workflows](https://github.com/hardik17906/ml-experiment-detective#try-these-workflows)

### [RISC-V Assembler and Simulator](https://github.com/hardik17906/CO-Project)
A team-built Python toolchain for a subset of 32-bit RISC-V. It translates assembly into machine code and produces register and memory traces as programs run.

[Step through an example](https://github.com/hardik17906/CO-Project#run-a-small-example)

## Benchmark

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/benchmark.png">
  <img src="assets/benchmark.gif" alt="Measured peak GPU memory. LoRA 799 MiB, PiSSA 801 MiB, DoRA 1,003 MiB, full fine-tuning 2,671 MiB.">
</picture>

Measured in separate processes on a GTX 1650 Ti. All four runs used SmolLM2-135M and the same 12-step budget. The benchmark records include held-out classification results alongside memory. [Open the pilot results](https://github.com/hardik17906/lowrank-lab#results-a-short-budget-sms-pilot)

## Toolkit

**ML experiments** · Python, PyTorch, NumPy, SciPy  
**Local AI tooling** · Streamlit, Ollama  
**Applications and data** · Flask, MySQL, React, TypeScript

<details>
<summary>More systems projects</summary>

- [BeatSync DBMS](https://github.com/hardik17906/beatsync-dbms) demonstrates MySQL row locking in a collaborative music queue.
- Team work includes a [Java/MySQL university ERP](https://github.com/hardik17906/AP_ERP_SYSTEM) and [operating systems coursework](https://github.com/hardik17906/OS_SYSTEM).

</details>
