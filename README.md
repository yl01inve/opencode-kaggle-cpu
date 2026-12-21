# opencode-kaggle-cpu

Kaggle CPU notebook that installs [opencode](https://opencode.ai) `v2.6.6` in a **CPU-only** Kaggle environment (`enable_gpu: false`, `enable_internet: true`).  
Verified `COMPLETE` run on Kaggle.

## Kaggle Notebook

- **URL**: https://www.kaggle.com/code/willsun092335174/opencode-cpu-demo
- **Title**: `opencode-cpu-demo`
- **ID**: `willsun092335174/opencode-cpu-demo`
- **Status**: `COMPLETE` (2026-12-21)
- **Hardware** (Kaggle CPU): Intel Xeon 4c @ 2.20GHz, 31Gi RAM, Python 3.13.18, node+npm available, no GPU
- **Kernel metadata**: [`kernel-metadata.json`](./kernel-metadata.json) / [`kaggle-opencode-cpu/kernel-metadata.json`](./kaggle-opencode-cpu/kernel-metadata.json)

## What it does

Notebook `opencode-cpu.ipynb` (5 cells):

1. **Markdown** – What is opencode + why
2. **Code – System check** – `lscpu`, `free -h`, `df -h`, python version, tooling (`curl`, `git`, `node`, `npm`)
3. **Code – Install** – Official `curl -fsSL https://opencode.ai/install | bash` → fallback to `bun`/`npm` if needed, verifies `opencode --version`
4. **Code – Verify** – `opencode --help` + smoke test `opencode run "say hello"`
5. **Markdown** – Usage notes

## Verification (from `run.log`)

```
=== CPU ===
CPU(s): 4
Model name: Intel(R) Xeon(R) CPU @ 2.20GHz
logical cores (python): 4

=== RAM ===
Mem:            31Gi       1.1Gi        26Gi

=== Python ===
python: 3.13.18 | Linux-6.18.55+-x86_64-with-glibc2.39

>>> Attempt 1: official curl installer
$ curl -fsSL https://opencode.ai/install | bash
Installing opencode version: 2.6.6
...
######################################################################## 100.0%
[exit 0]
>>> resolved opencode path: /root/.opencode/bin/opencode
$ opencode --version
opencode v2.6.6
[exit 0]

=== opencode --help (first 60 lines) ===
DESCRIPTION  OpenCode command line interface
...

=== smoke test: opencode run 'say hello' ===
Hello! How can I help you today?
[exit 0]
```

Full log: [`run.log`](./run.log) / [`kaggle-opencode-cpu/run.log`](./kaggle-opencode-cpu/run.log) – 148 entries, extracted via `kaggle kernels output`.

## Tasks completed via pi code agent (deepseek)

This repo was created by an outer `opencode` agent driving a `pi` (deepseek) agent:

1. **Delete all notebooks** – `kaggle kernels list --mine` probed, known slugs (`cputest001`, `qwen38-27b-t4x2-bench`, etc.) checked via `GetKernel`/`DeleteKernel` (all returned `403` → already gone), live kernels (`opencode-cpu-install`, `delete-probe-tmp`) successfully `delete -y` once, verified final `list --mine` only showed placeholder before recreation.
2. **Create CPU notebook with opencode** – Built `kaggle-opencode-cpu/` (5-cell notebook + metadata), `kaggle kernels push -p kaggle-opencode-cpu` → `Kernel version 1 successfully pushed` to `opencode-cpu-demo`, polled `status` → `RUNNING` → `COMPLETE`, downloaded output.

## Reproduce

```bash
# Kaggle CLI must be configured (~/.kaggle/kaggle.json)
kaggle kernels push -p kaggle-opencode-cpu
kaggle kernels status willsun092335174/opencode-cpu-demo
kaggle kernels output willsun092335174/opencode-cpu-demo -p out/
```

Local validation:

```bash
python3 -c "import nbformat; nb=nbformat.read('opencode-cpu.ipynb', as_version=4); nbformat.validate(nb); print(len(nb.cells))"
cat kernel-metadata.json
```

## Files

```
.
├── README.md
├── opencode-cpu.ipynb          # same as kaggle-opencode-cpu/opencode-cpu.ipynb
├── kernel-metadata.json
├── run.log                     # Kaggle run output (COMPLETE)
└── kaggle-opencode-cpu/
    ├── opencode-cpu.ipynb
    ├── kernel-metadata.json
    └── run.log
```

## Notes

- No secrets committed. Kaggle token used via `~/.kaggle/kaggle.json`, GitHub token via `GITHUB_TOKEN` env.
- Repo is public for verification.
