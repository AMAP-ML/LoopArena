<p align="center">
  <img src="docs/assets/looparena-hero.jpg" width="100%" alt="LoopArena runtime control of coding agents">
  <img src="docs/assets/looparena-wordmark.png" width="100%" alt="LoopArena">
</p>

<p align="center">
  Official implementation of <a href="https://arxiv.org/abs/2608.28281"><strong>LoopArena: Benchmarking Models as Runtime Controllers for Loop Engineering</strong></a> (ICLR 2027).
</p>
<p align="center">
  <strong>DreamX Team</strong><br>
  AMAP, Alibaba Group
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2608.28281">Paper</a> ·
  <a href="https://amap-ml.github.io/LoopArena/">Project website</a> ·
  <a href="https://amap-ml.github.io/LoopArena/#results">Results</a> ·
  <a href="docs/setup.md">Get started</a>
</p>

<p align="center">
  <a href="#citation"><img alt="ICLR 2027" src="https://img.shields.io/badge/ICLR-2027-1579A5"></a>
  <a href="setup.cfg"><img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white"></a>
  <a href="LICENSE"><img alt="Apache 2.0" src="https://img.shields.io/badge/License-Apache--2.0-D22128"></a>
</p>

**LoopArena** measures how well a model can guide a separate coding agent.
The model under test (the Controller) reviews progress, decides what the
Worker should do or verify next, and determines when to stop.

## News

- **December 24, 2026** 🎉 Our [paper](https://arxiv.org/abs/2608.28281) has been accepted at **ICLR 2027**! Merry Christmas! 🎄
- **December 24, 2026** We added **Kimi K3** and **GPT-5.6 Luna** to the
  [leaderboard](https://amap-ml.github.io/LoopArena/#results). You can now compare eight Controllers across all three settings.
- **October 14, 2026** We expanded LoopArena from 90 to **160 Type I questions**
  and from 27 to **80 paired Type II/III coding tasks**. The coding tasks span
  SCBench, BeyondSWE, and LoopsBench. See the updated
  [leaderboard](https://amap-ml.github.io/LoopArena/#results) and
  [setup guide](docs/setup.md).
- **August 28, 2026** The [LoopArena paper](https://arxiv.org/abs/2608.28281) and
  open-source benchmark were released.

## Benchmark

| Setting | Controller task | Scope | Size | Metric |
| --- | --- | --- | ---: | --- |
| **Type I** | Choose the best of four complete Loop Contracts | One frozen control point | 160 questions | Contract Accuracy |
| **Type II** | Guide a Worker through a condensed coding task | One task slice | 80 tasks × 3 repeats | Strict Success Rate |
| **Type III** | Guide a Worker through a full coding task | Original task state | 80 tasks × 3 repeats | Strict Success Rate |

Type II and III are paired across **21 SCBench**, **29 BeyondSWE**, and
**30 LoopsBench** tasks. Type I evaluates one multiple-choice decision without
running a Worker. The coding settings retain Controller–Worker interaction and
use source-native terminal evaluation. For SCBench, the primary success
criterion is Core checks; protocol and budget validity are required for every
source.

<p><img src="docs/assets/looparena-harness.png" width="100%" alt="Worker, Reporter, and Controller in the LoopArena harness"></p>

The Worker changes the repository. A read-only Reporter summarizes observable
progress, and the Controller receives an Evidence Packet and returns the next
Loop Contract. No-control and fixed-control policies are reported as references;
they are not included in the Controller-model ranking. See the
[protocol](docs/protocol.md) for role boundaries, budgets, and scoring.

## Results

We evaluated eight Controllers on all 160 Type I questions and 80 paired
coding tasks. In Types II and III, Qwen3.7-Plus serves as both Worker and
Reporter. Each coding score covers 240 runs and uses Core checks for SCBench.

| Controller | Type I accuracy | Type II SSR | Type III SSR |
| --- | ---: | ---: | ---: |
| Qwen3.6-35B-A3B | 43.125% | 55.83% | 33.75% |
| Qwen3.7-Plus | 60.625% | 56.67% | 34.17% |
| DeepSeek-V4-Flash-0731 | 45.625% | 50.83% | 28.33% |
| GLM 5.2 | 54.375% | 40.42% | 24.17% |
| GPT-5.5 | **61.875%** | 56.67% | **36.25%** |
| Claude Opus 4.8 | 56.250% | **58.75%** | 33.75% |
| Kimi K3 | 61.250% | 56.67% | 34.58% |
| GPT-5.6 Luna | 47.500% | 52.92% | 30.83% |

The [interactive leaderboard](https://amap-ml.github.io/LoopArena/#results)
also shows reference policies and estimated costs. Its
[aggregate data](docs/data/results.json) covers all three settings. Costs are
normalized no-cache inference estimates, not invoices.

## Quick start

To try one Type I question, use Python 3.10+ and run the following commands.

```sh
git clone https://github.com/AMAP-ML/LoopArena.git
cd LoopArena
python -m pip install -e '.[gateway]'
```

Set your OpenAI-compatible endpoint and key as shown in [`.env.example`](.env.example).
Replace `MODEL_ID` with a model available at that endpoint.

```sh
export OPENAI_API_KEY=YOUR_API_KEY
export OPENAI_BASE_URL=YOUR_BASE_URL

looparena-type1-run --data benchmarks/type1/questions \
  --model MODEL_ID --preflight-only

looparena-type1-run --data benchmarks/type1/questions \
  --model MODEL_ID --output runs/type1-smoke.jsonl --limit 1 --concurrency 1
```

The preflight makes no model calls. The second command sends one question.
For Types II and III, follow the [setup guide](docs/setup.md) to prepare
upstream tasks, workspaces and Docker images. For SCBench, install the host
evaluator dependency with `python -m pip install -e '.[gateway,scbench]'`.

## Repository guide

- [`benchmarks/type1/`](benchmarks/type1/): 160 questions and scoring format.
- [`benchmarks/type2/`](benchmarks/type2/): 80 condensed coding tasks.
- [`benchmarks/type3/`](benchmarks/type3/): 80 paired full coding tasks.
- [`src/looparena/`](src/looparena/): preparation, execution, and evaluation code.
- [`docs/setup.md`](docs/setup.md): installation and resource preparation.
- [`docs/protocol.md`](docs/protocol.md): experimental protocol.

## Citation

If you use LoopArena, please cite our [ICLR 2027 paper](https://arxiv.org/abs/2608.28281).

```bibtex
@inproceedings{wang2027looparena,
  title = {{LoopArena}: Benchmarking Models as Runtime Controllers for Loop Engineering},
  author = {Yi Wang and Haopeng Zhang and Chengxiang Huang and Rui Dai and
            Kaikui Liu and Piotr Koniusz and Xiangxiang Chu},
  booktitle = {International Conference on Learning Representations},
  year = {2027},
  url = {https://arxiv.org/abs/2608.28281}
}
```

LoopArena code and documentation are licensed under [Apache-2.0](LICENSE).
Third-party task material retains its own terms; see
[third-party notices](THIRD_PARTY_NOTICES.md).
