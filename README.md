# PyTorch Lightning training project

A reference pack provided by the pytemplate-hub maintainer. Adapted from
[grok-ai/nn-template](https://github.com/grok-ai/nn-template) (MIT); not affiliated with or endorsed by its authors.

A small, typed PyTorch Lightning 2 training project: a LightningModule, a LightningDataModule over a
synthetic dataset generated in code (no downloads), dataclass configuration composed by Hydra, seeded
runs, CSV logs under `./logs`, and offline CPU tests that run `Trainer(fast_dev_run=True)`.

## What you get

Generated project with `-p lightning`:

```text
my_app/
  pyproject.toml          # uv_build, torch CPU index on Linux, ruff, strict mypy, pytest
  README.md  AGENTS.md  CLAUDE.md  .gitignore
  my_app/
    config.py             # dataclasses and load_config() (Hydra compose + OmegaConf validation)
    conf/train.yaml       # defaults; every key must exist in config.py
    model.py              # LightningModule: a two-layer classifier
    datamodule.py         # LightningDataModule over a seeded synthetic dataset
    train.py              # entry point: seeding, Trainer, CSV logger, --print-config
    py.typed
  tests/                  # config, datamodule, model with fast_dev_run, train entry point
```

With the `wandb` component, the tree also gains `my_app/wandb_logging.py` and
`tests/test_wandb_logging.py`, and the config gains a `wandb` section.

## Profiles and components

| Kind | Id | Status | What it adds |
| --- | --- | --- | --- |
| Profile | `lightning` | stable | Lightning 2, Hydra, OmegaConf, torch; CSV logs; offline CPU tests |
| Component | `wandb` | stable | `wandb>=0.18` and a `WandbLogger` behind `wandb.enabled` (off by default); offline in tests |

## Supported Python versions

The profile supports Python 3.11, 3.12, 3.13, 3.14, and 3.15. Verified for each version: `uv lock`
resolved torch 2.15.0 with Linux CPU wheels (x86_64 and aarch64) from the PyTorch index, and with
macOS wheels from PyPI. Installed and ran the generated checks (`uv sync`, the lint, format, and
type checks, and the tests) on Python 3.15 through the hub's check, and ran the tests on Python 3.11.
Python 3.12 to 3.14 were verified at the lock level only. Versions before 3.11 are not offered
because the pack's `requires-python` floor is 3.11.

## Create a project

```bash
uvx pytemplate-uv@latest create my-app -p lightning --template gh:yuxuzi/nn-template --template-ref v1.0.0 -y
```

The generated project's `pyproject.toml` points uv at the PyTorch CPU index for Linux only, so
`uv sync` downloads a small CPU build of torch there. Other platforms install torch from PyPI.

Add the optional Weights & Biases component with `-c wandb`.

## What the generated checks run

The `lightning` profile's lifecycle runs, in order:

- `uv sync`
- `uv run ruff check .`
- `uv run ruff format --check .`
- `uv run mypy <package> tests`
- `uv run pytest`
- `uv run python -m <package>.train --print-config` (a framework check that loads the configuration)

The tests are offline and CPU-only. They do not test GPU or multi-device training, checkpoint
restore, online Weights & Biases logging, or real datasets.

## Customizing

Fork the repository or copy the profile, edit the files under `lightning/template/`, and tag your own
version. Keep `pytemplate-pack.toml`, `copier.yml`, `questions.yml`, `components/*.toml`, and
`lightning/profile.toml` consistent with the template files.

## Differences from the original

- PyTorch Lightning 2 APIs and a `uv` project with `pyproject.toml`; no `setup.py`, `setup.cfg`,
  `requirements.txt`, or `pip`.
- Typed dataclasses define every setting, and Hydra composes `conf/train.yaml` with overrides, so a
  misspelled key fails before training.
- The example model and data are a small classifier over synthetic data, not the original's
  neural-network-core framework, storage layout, notebook or Streamlit integrations, or DVC and
  Hugging Face helpers.
- ruff and strict mypy replace black, isort, flake8, and pydocstyle.
- Weights & Biases is an optional component instead of an always-on logger.

## License

The pack is MIT: see [LICENSE](LICENSE), which keeps the original copyright line. The generated
project's license is the `license` answer you give when creating it.
