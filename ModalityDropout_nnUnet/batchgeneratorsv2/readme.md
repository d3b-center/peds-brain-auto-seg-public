# batchgeneratorsv2 (modified copy)

This folder contains a copy of [batchgeneratorsv2](https://github.com/MIC-DKFZ/batchgeneratorsv2) (version 0.2.1), the data augmentation library used by nnU-Net v2, with the modality dropout transforms used in this project added. For how to use the project, see the [README one level up](../README.md).

## Changes

Added `batchgeneratorsv2/transforms/custom/`:

| File | What it does |
| ---- | ------------ |
| `missing_modality_transform_per_image.py` | Sets channel 0 (FLAIR) and channel 1 (T1w pre-contrast) to zero, each independently with probability *p*. Used by the `nnUNetTrainerDropout_pX` trainers. |
| `missing_modality_transform_per_image_full.py` | Sets each of the four channels to zero independently with probability *p*, always keeping at least one. Used by `nnUNetTrainerDropout_full_p40`. |
| `missing_modality_transform.py` | Earlier version of the FLAIR/T1w transform. Not used by the current trainers. |

The segmentation labels are never changed by these transforms.

`transforms/utils/nnunet_masking.py`, which nnU-Net needs, is copied unchanged from the batchgeneratorsv2 0.2.1 release. No original batchgeneratorsv2 files were modified. See [NOTICE](NOTICE) for details.

## Installation

From the `ModalityDropout_nnUnet/` folder:

```bash
pip install -e batchgeneratorsv2
```

## License

batchgeneratorsv2 is licensed under the Apache License 2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). It was developed by the Applied Computer Vision Lab of [Helmholtz Imaging](https://www.helmholtz-imaging.de) and the [Division of Medical Image Computing](https://www.dkfz.de/en/mic/index.php) at the German Cancer Research Center (DKFZ).
