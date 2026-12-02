# Changelog

All notable changes to this pack are recorded here.

## 1.0.0

- Initial release: one `lightning` profile (LightningModule, LightningDataModule over synthetic data,
  Hydra-composed dataclass configuration, seeded runs, CSV logs, offline CPU tests) and one optional
  component, `wandb` (WandbLogger behind `wandb.enabled`, offline in tests).
- Adapted from grok-ai/nn-template (MIT); rewritten for PyTorch Lightning 2, uv, and Python 3.11 to 3.15.
