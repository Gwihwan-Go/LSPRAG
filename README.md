# CORASSERT

## Introduction

This repository contains the codebase and experiment artifact for **CorAssert**, our approach for reducing false positive assertion failures in LLM-generated unit tests.

Large language models can generate unit tests with assertions, but many assertion failures are false positives: the assertion fails because the model hallucinated the expected behavior rather than exposing a real defect. CorAssert studies this problem systematically and provides an end-to-end pipeline to:

- construct symbol-level datasets from real-world repositories,
- characterize recurring false-positive assertion patterns, and
- run a context-aware auto-reflection workflow that improves assertion reliability.

The codebase combines VS Code / Language Server based program analysis with experiment runners and execution pipelines. Most large-scale workflows are implemented as VS Code extension tests so they can reuse live language-server features in batch mode.

**Naming Note (for reproducibility).** This artifact implements **CorAssert**. Some identifiers in the current codebase still use legacy internal names (for example, `/LSPRAG`, `lsprag-workspace`, and `--testType=lsprag`). These are naming artifacts only; they refer to the same method. The commands below keep these exact names because they are required by the current implementation.

Key directories:

- `src/lsp/`: symbol lookup, definition/reference search, token extraction, and language-server utilities.
- `src/strategy/`: unit-test generation strategies, including the CorAssert generation and reflection logic.
- `src/ut_runner/`: test execution, failure analysis, and post-generation reflection / fixing workflows.
- `src/experiment/`: experiment CLI and baseline runners for `baseline`, `opencode`, and `claudecode`.
- `src/test/suite/exp/`: experiment entry points used for dataset construction and paper workflows.
- `experiments/config/`: curated task lists and symbol datasets used in experiments.

## Main Goal

The main goal of this codebase is to support the full workflow behind the paper:

1. Build a reliable dataset of developer-tested symbols from widely used real-world projects.
2. Analyze false positive assertion failures and their focal methods.
3. Reduce those failures with a context-aware reflection strategy that injects code-level semantic evidence.
4. Reproduce the paper's generation, reflection, and evaluation workflows across projects, tools, and models.

In practice, the repository supports two major artifact flows:

- **Symbol dataset construction**: collect repository symbols, measure robustness, and produce task lists for downstream experiments.
- **Auto-reflect unit testing**: generate or reuse tests, execute them, diagnose assertion failures, and rewrite tests with additional context.

## How to Use

### 1. Download the Repository

Use Linux and keep the repository path as `/LSPRAG`, because several project paths are hardcoded in the current implementation.

Install the basic dependencies:

```bash
apt-get update
apt-get install -y git wget xvfb
```

Clone and build the repository:

```bash
cd /
git clone https://github.com/THU-WingTecher/LSPRAG.git /LSPRAG
cd /LSPRAG
git checkout nightly
npm install --force
npm run compile
```

For Python experiments, install Miniconda:

```bash
cd /tmp
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -p $HOME/miniconda3
$HOME/miniconda3/bin/conda init bash
source ~/.bashrc
conda --version
```

Set the provider credentials before running experiments. You can export them directly:

```bash
export OPENAI_API_KEY="your-openai-key"
export DEEPSEEK_API_KEY="your-deepseek-key"
export ANTHROPIC_API_KEY="your-anthropic-key"
```

If you already have a helper script, you can also load it with:

```bash
source /LSPRAG/.env.sh
```

### 2. Symbol Dataset Construction

#### 2.1 Build Environment for Projects

For Python projects, the current code expects fixed project locations and conda environment names. Keep these names unchanged:

- `black` -> workspace: `/LSPRAG/experiments/projects/black`, env: `black`
- `tornado` -> workspace: `/LSPRAG/experiments/projects/tornado`, env: `tornado`
- `tqdm` -> workspace: `/LSPRAG/experiments/projects/tqdm`, env: `tqdm`
- `thefuck` -> workspace: `/LSPRAG/experiments/projects/thefuck`, env: `thefuck`
- `youtube-dl` -> workspace: `/LSPRAG/experiments/projects/youtube-dl`, env: `youtube-dl`
- `dataclasses-json` -> workspace: `/LSPRAG/experiments/projects/dataclasses-json`, env: `dataclasses-json`
- `sanic` -> workspace: `/LSPRAG/experiments/projects/sanic`, env: `sanic`

Below are self-contained setup commands for the projects currently used in the paper workflow.

`tqdm` is still part of the fixed-name mapping and curated task lists, but this README does not include a full pinned setup block for it.

**black**

```bash
mkdir -p /LSPRAG/experiments/projects
cd /LSPRAG/experiments/projects
git clone https://github.com/psf/black.git
cd /LSPRAG/experiments/projects/black
git checkout 8dc912774e322a2cd46f691f19fb91d2237d06e2

conda create -n black python=3.10 -y
conda activate black

pip install coverage pytest pytest-json-report
pip install -r docs/requirements.txt
pip install -r test_requirements.txt
pip install click mypy_extensions packaging urllib3 pathspec platformdirs aiohttp

echo "version = '00.0.0'" > src/black/_black_version.py
rm pyproject.toml
```

**tornado**

```bash
mkdir -p /LSPRAG/experiments/projects
cd /LSPRAG/experiments/projects
git clone https://github.com/tornadoweb/tornado.git
cd /LSPRAG/experiments/projects/tornado

conda create -n tornado python=3.11 -y
conda activate tornado

pip install coverage pytest pytest-json-report
pip install -r requirements.txt
```

**thefuck**

```bash
mkdir -p /LSPRAG/experiments/projects
cd /LSPRAG/experiments/projects
git clone https://github.com/nvbn/thefuck.git
cd /LSPRAG/experiments/projects/thefuck
git checkout c7e7e1d

conda create -n thefuck python=3.8 -y
conda activate thefuck

pip install -r requirements.txt
python setup.py develop
pip install coverage pytest pytest-json-report
pytest
```

**youtube-dl**

```bash
mkdir -p /LSPRAG/experiments/projects
cd /LSPRAG/experiments/projects
git clone https://github.com/ytdl-org/youtube-dl.git
cd /LSPRAG/experiments/projects/youtube-dl
git checkout 956b8c585

conda create -n youtube-dl python=3.10 -y
conda activate youtube-dl

pip install -U pip setuptools wheel
pip install -e .
pip install pytest nose pynose brotli pycryptodome
pip install coverage pytest pytest-json-report
```

**dataclasses-json**

```bash
mkdir -p /LSPRAG/experiments/projects
cd /LSPRAG/experiments/projects
git clone https://github.com/lidatong/dataclasses-json.git
cd /LSPRAG/experiments/projects/dataclasses-json
git checkout dc63902

conda create -n dataclasses-json python=3.10 -y
conda activate dataclasses-json

pip install coverage pytest pytest-json-report
pip install -e .
pip install mypy hypothesis
pytest
```

**sanic**

```bash
mkdir -p /LSPRAG/experiments/projects
cd /LSPRAG/experiments/projects
git clone https://github.com/sanic-org/sanic.git
cd /LSPRAG/experiments/projects/sanic
git checkout 785d77f8

conda create -n sanic python=3.10 -y
conda activate sanic

pip install -e ".[dev]"
pip install aioquic
pip install coverage pytest pytest-json-report
```

The curated task lists already included in this repository are:

- `/LSPRAG/experiments/config/black-robust-final.json`
- `/LSPRAG/experiments/config/tornado-robust-final.json`
- `/LSPRAG/experiments/config/thefuck-robust-final.json`
- `/LSPRAG/experiments/config/youtube-dl-robust-final.json`
- `/LSPRAG/experiments/config/dataclass-json-robust-final.json`
- `/LSPRAG/experiments/config/sanic-robust-final.json`
- `/LSPRAG/experiments/config/tqdm-robust-final.json`

The `dataclass-json-robust-final.json` filename is a legacy naming artifact; it corresponds to the `dataclasses-json` project setup above.

#### 2.2 Build the Repository Map and Extract Symbols

The symbol extraction entry point is implemented in `src/test/suite/exp/collectRobustSymbol.test.ts`.

Run it with:

```bash
xvfb-run -a npm run test \
  --testFile=exp.collectRobustSymbol \
  --projectName="${project_name}" \
  --parallelCount="${PARALLEL_COUNT}"
```

This step loads symbols from the target repository through the language server, measures symbol robustness, and exports the raw results to:

```text
/LSPRAG/experiments/projects/<project_name>/symbol_robustness_results-all.json
```

If you only want to reproduce the paper workflow, you can directly use the curated task lists under `/LSPRAG/experiments/config/` instead of rebuilding them from scratch.

### 3. How to Create Auto-Reflect Unit Tests

The auto-reflection workflow is implemented in `src/test/suite/exp/python/reflectRunner.test.ts`.

There are two common ways to use it.

**Option A: reflect on previously generated tests**

First, generate cached tests. For example, for `black` with `claudecode`:

```bash
npm install -g @anthropic-ai/claude-code
npm i -g opencode-ai@latest

npm run experiment -- --type claudecode --task-list /LSPRAG/experiments/config/black-robust-final.json --project-root /LSPRAG/experiments/projects/black --model deepseek-chat --provider deepseek --parallel true --concurrency 30 --output-name claudecode-deepseek-black

npm run experiment -- --type claudecode --task-list /LSPRAG/experiments/config/black-robust-final.json --project-root /LSPRAG/experiments/projects/black --model deepseek-chat --provider deepseek --parallel true --concurrency 30 --output-name claudecode-deepseek-black-cfg --prompt-template cfg
```

Then create a reflection config file, for example `/LSPRAG/expRun3Config.json`:

```json
[
  {
    "cachedDir": "/LSPRAG/claudecode-tests/deepseek-chat/claudecode-deepseek-black-cfg/deepseek-chat/codes",
    "testFileMapPath": "/LSPRAG/claudecode-tests/deepseek-chat/claudecode-deepseek-black-cfg/test_file_map.json",
    "promptType": "WITHCONTEXT",
    "saveName": "claudecode_cfg_vars_deepseek"
  },
  {
    "cachedDir": "/LSPRAG/claudecode-tests/deepseek-chat/claudecode-deepseek-black/deepseek-chat/codes",
    "testFileMapPath": "/LSPRAG/claudecode-tests/deepseek-chat/claudecode-deepseek-black/test_file_map.json",
    "promptType": "NAIVE",
    "saveName": "claudecode_naive"
  }
]
```

Now run the auto-reflection workflow:

```bash
xvfb-run -a npm run test \
  --testFile=exp.python.reflectRunner \
  --projectName="${project_name}" \
  --taskListPath="${task_list_path}" \
  --parallelCount="${PARALLEL_COUNT}" \
  --model="${model_name}" \
  --provider="${provider_name}" \
  --testType=config \
  --testConfigPath="${config_path}"
```

Concrete example:

```bash
xvfb-run -a npm run test \
  --testFile=exp.python.reflectRunner \
  --projectName=black \
  --taskListPath=/LSPRAG/experiments/config/black-robust-final.json \
  --parallelCount=30 \
  --model=deepseek-chat \
  --provider=deepseek \
  --testType=config \
  --testConfigPath=/LSPRAG/expRun3Config.json
```

**Option B: run the built-in CorAssert generation path directly**

The current implementation still uses the legacy internal runtime flag `lsprag`:

```bash
xvfb-run -a npm run test \
  --testFile=exp.python.reflectRunner \
  --projectName=black \
  --taskListPath=/LSPRAG/experiments/config/black-robust-final.json \
  --parallelCount=40 \
  --model=deepseek-chat \
  --provider=deepseek \
  --testType=lsprag
```

Generated outputs are written under:

```text
/LSPRAG/experiments/projects/<project>/lsprag-workspace/<timestamp>/...
```

The key report for reflected results is typically:

```text
final-final-report/assertion_analysis_summary.json
```

Important runtime note:

- `xvfb-run -a npm run test` should be run as a single process per container.
- If you need higher throughput, use multiple containers rather than starting multiple concurrent xvfb-based test runners in one container.
