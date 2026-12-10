# nnU-Net v2 (modified copy)

This folder contains a copy of [nnU-Net v2](https://github.com/MIC-DKFZ/nnUNet), version 2.5.2, with the modality dropout trainers used in this project added. For how to use the project, see the [README one level up](../README.md).

## Changes from nnU-Net 2.5.2

- **Added:** `nnunetv2/training/nnUNetTrainer/nnUNetTrainerDropout*.py`. These trainers add the modality dropout transform from the bundled `batchgeneratorsv2` to the standard nnU-Net training augmentation.
- **Changed:** `nnunetv2/training/nnUNetTrainer/nnUNetTrainer.py` imports `GradScaler` from `torch` instead of `torch.cuda.amp`, for compatibility with newer PyTorch versions.

Everything else, including the `documentation/` folder, comes unchanged from nnU-Net's GitHub repository. See [NOTICE](NOTICE) for details.

## Installation

From the `ModalityDropout_nnUnet/` folder:

```bash
pip install -e nnUNet
```

## Documentation

nnU-Net's own documentation is included in [`documentation/`](documentation/). Start with [how_to_use_nnunet.md](documentation/how_to_use_nnunet.md) and [dataset_format.md](documentation/dataset_format.md).

## License and citation

nnU-Net is licensed under the Apache License 2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). It was developed by the Division of Medical Image Computing at the German Cancer Research Center (DKFZ) and the Applied Computer Vision Lab of Helmholtz Imaging. If you use it, please also cite:

Isensee, F., Jaeger, P. F., Kohl, S. A., Petersen, J., & Maier-Hein, K. H. (2021). nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation. *Nature Methods*, 18(2), 203-211. https://doi.org/10.1038/s41592-020-01008-z
