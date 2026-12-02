# DRC Agent

[![DRC Agent architecture](assets/architecture.png)](assets/architecture.pdf)

DRC Agent implements **Physics-Grounded Graph Agents for Coordinated DRC Closure**, a framework for repairing design rule violations in physically coupled layout regions. Graph State captures dependencies between repair regions, Graph Experience retrieves applicable knowledge from verified repair attempts, and Graph Action coordinates compatible repair candidates. A Region Repair Engine combines LLM-based symbolic planning with deterministic geometric execution. KLayout DRC, layout sanity checks, and connectivity verification evaluate the resulting repairs before they are committed.

## Deployment

### Python environment

Use Linux x86_64 with Python 3.12 and glibc 2.31 or newer. From the project root, create an environment and install the Python dependencies:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python3.12 -m pip install -r requirements.txt
```

`requirements-tested.txt` provides pinned versions of the direct Python dependencies.

### Docker and EDA tools

Install [Docker Engine](https://docs.docker.com/engine/install/) for your Linux distribution, start the daemon, and configure access for the account that will run the experiments. Verify that Docker is available:

```bash
docker run --rm hello-world
```

The experiments use **KLayout 0.30.1** and the DAC26 repair environment. KLayout can be downloaded from its [official download page](https://www.klayout.de/build.html). The benchmark's `Dockerfile.repair` installs KLayout and its supporting tools inside the repair image, so a separate host installation of KLayout is not required when using that image. Build the image after obtaining the benchmark as described below.

### Benchmark data and repair guidance

Install Git and [Git LFS](https://git-lfs.com/). Download [EvoDRC](https://github.com/ASU-VDA-Lab/EvoDRC) and its [DAC26 DRC Benchmark](https://github.com/ASU-VDA-Lab/DAC26_DRC_Benchmark) dependency from the project root:

```bash
git lfs install
mkdir -p benchmarks
git clone --recurse-submodules https://github.com/ASU-VDA-Lab/EvoDRC.git benchmarks/EvoDRC
git -C benchmarks/EvoDRC submodule update --init --recursive
git -C benchmarks/EvoDRC/DAC26_DRC_Benchmark lfs pull
```

If the EvoDRC checkout does not provide the benchmark submodule, clone the benchmark directly into `benchmarks/EvoDRC/DAC26_DRC_Benchmark` before running the last command.

The runtime reads layer-wise repair guidance from `benchmarks/EvoDRC/agent/knowledge/cla`. The benchmark must provide its evaluator helpers, ASAP7 rule deck, and the Block1–Block7 layout scripts, GDS files, DRC reports, and reference connectivity data in the standard `testcase/asap7/block` directories. Ensure that Git LFS has downloaded the actual data files.

Build and verify the repair image using the benchmark's Dockerfile:

```bash
(
  cd benchmarks/EvoDRC/DAC26_DRC_Benchmark
  docker build -f Dockerfile.repair -t drc-benchmark-repair:latest .
)
docker run --rm --entrypoint klayout drc-benchmark-repair:latest -v
```

Use the upstream benchmark's installation instructions for any additional build prerequisites. The image name is configured by `backend.image` in `configs/base.yaml`. Use a local Docker daemon for the commands in this guide.

### Synthetic designs

After configuring the repair image, prepare Synth1–Synth4:

```bash
./bin/drc-agent prepare-synthetic
```

This command places the supplied synthetic layout scripts into the benchmark directories and generates their initial GDS, DRC reports, and reference connectivity data using the configured tools. To use a different image name:

```bash
./bin/drc-agent prepare-synthetic --image your-repair-image:latest
```

## Running experiments

### Configure the LLM

Provide an OpenAI-compatible endpoint and model name in `configs/llm/provider.yaml`:

```yaml
llm:
  provider: openai
  enabled: true
  base_url: https://api.example.com/v1
  model: YOUR_MODEL_NAME
  api_key_env: DRC_LLM_API_KEY
```

Set the API key in the environment, then check the resolved configuration:

```bash
export DRC_LLM_API_KEY='your-api-key'
./bin/drc-agent check-config
```

The endpoint and model can also be set through `DRC_LLM_BASE_URL` and `DRC_LLM_MODEL`, or supplied as `--base-url` and `--model` command-line arguments. Use `--api-key-env` to specify a different environment variable containing the key.

### Select a case and run the full model

Use `--case` to select **Block1–Block7** or **Synth1–Synth4**, and assign a unique `--run-id` to each experiment:

```bash
./bin/drc-agent run --case Block1 --run-id full-block1
./bin/drc-agent run --case Synth1 --run-id full-synth1
```

To specify the endpoint and model for an individual experiment:

```bash
./bin/drc-agent run \
  --case Block2 \
  --run-id full-block2 \
  --base-url https://api.example.com/v1 \
  --model YOUR_MODEL_NAME
```

Repair settings, including the five-iteration budget, are defined in `configs/base.yaml`. Results, detailed logs, token usage, and checkpoints are written to `runs/<run-id>/`.

To run all supported cases sequentially:

```bash
for case in Block1 Block2 Block3 Block4 Block5 Block6 Block7 Synth1 Synth2 Synth3 Synth4; do
  ./bin/drc-agent run --case "$case" --run-id "full-$case" || break
done
```

### Background execution and resume

For an experiment that continues after the terminal closes:

```bash
nohup ./bin/drc-agent run --case Block1 --run-id full-block1 \
  > full-block1.log 2>&1 &
```

Resume an interrupted experiment from its saved checkpoint:

```bash
./bin/drc-agent resume --run-id full-block1
```

Use the same LLM configuration, project installation, benchmark inputs, and repair image when resuming. View a run summary with:

```bash
./bin/drc-agent summarize-run --run-id full-block1
```

## Directory structure

```text
DRC-Agent/
├── README.md
├── assets/
│   ├── architecture.pdf          # Paper architecture figure
│   └── architecture.png          # README figure preview
├── bin/
│   └── drc-agent                 # Command-line entry point
├── lib/
│   └── drc_agent/                # Runtime modules
├── configs/
│   ├── base.yaml                 # Repair and execution settings
│   ├── llm/provider.yaml         # LLM endpoint and model configuration
│   └── rules/                    # Rule catalog
├── knowledge/                    # Prior repair knowledge
├── benchmarks/
│   ├── synthetic/layout_script/  # Synth1–Synth4 layout scripts
│   └── EvoDRC/                   # Downloaded separately
│       └── DAC26_DRC_Benchmark/   # Downloaded separately
├── requirements.txt              # Python dependencies
├── requirements-tested.txt       # Pinned dependency versions
└── runs/                         # Created when experiments run
```

## Citation

If you use DRC Agent in your research, please cite our paper:

```bibtex
@inproceedings{zeng2027physicsgrounded,
  author    = {Zihao Zeng and Xiaoyang Du and Haiyang Liu and Qing He and Yuyang Ye},
  title     = {Physics-Grounded Graph Agents for Coordinated DRC Closure},
  booktitle = {Proceedings of the Design, Automation and Test in Europe Conference (DATE)},
  address   = {Dresden, Germany},
  month     = mar,
  year      = {2027}
}
```
