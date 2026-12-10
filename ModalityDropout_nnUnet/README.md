# AI-powered segmentation and prognosis with missing MRI in pediatric brain tumors

Code for training and running nnU-Net brain tumor segmentation models with **modality dropout**, so that the models still segment well when some MRI sequences are missing.

Paper: Chrysochoou, D., Gandhi, D.B., Adib, S. et al. *npj Precision Oncology* (2026). https://doi.org/10.1038/s41698-025-01269-x

## Repository layout

```
ModalityDropout_nnUnet/
├── environment.yml        # conda environment
├── dataset.json           # example nnU-Net dataset.json
├── nnUNet/                # nnU-Net v2 with the modality dropout trainers added (see nnUNet/readme.md)
├── batchgeneratorsv2/     # batchgeneratorsv2 with the modality dropout transforms added (see batchgeneratorsv2/readme.md)
└── scripts/
    ├── preprocess/        # nnU-Net planning and preprocessing
    ├── train/             # one training script per dropout level
    ├── inference/         # input preparation and one inference script per model
    └── evaluate/          # Dice score helper
```

## Installation

```bash
git clone https://github.com/d3b-center/peds-brain-auto-seg-public.git
cd peds-brain-auto-seg-public/ModalityDropout_nnUnet
conda env create -f environment.yml
conda activate drp_nnUNet
pip install -e nnUNet
pip install -e batchgeneratorsv2
```

Before creating the environment, edit or delete the `prefix:` line at the end of `environment.yml`. If it is removed, conda installs the environment in its default location.

The environment installs PyTorch 2.6.0 built for CUDA 11.8. Training and inference need an NVIDIA GPU.

## Data format

The code follows the [nnU-Net v2 dataset format](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/dataset_format.md). Each case has four images, identified by a channel suffix:

| Suffix | Sequence |
| ------ | -------- |
| `_0000` | T2w-FLAIR |
| `_0001` | T1w (pre-contrast) |
| `_0002` | T1w post-contrast |
| `_0003` | T2w |

An example `dataset.json` is included. Organize the data as follows:

```
data/
├── raw/
│   └── Dataset001_BrainTumor/
│       ├── dataset.json
│       ├── imagesTr/
│       │   ├── Case001_0000.nii.gz
│       │   ├── Case001_0001.nii.gz
│       │   ├── Case001_0002.nii.gz
│       │   ├── Case001_0003.nii.gz
│       │   └── ...
│       ├── labelsTr/
│       │   ├── Case001.nii.gz
│       │   └── ...
│       ├── imagesTs/
│       │   ├── Case101_0000.nii.gz
│       │   └── ...
│       └── labelsTs/
│           ├── Case101.nii.gz
│           └── ...
├── preprocessed/
│   └── Dataset001_BrainTumor/
└── results/
    └── Dataset001_BrainTumor/
```

The scripts are Slurm job files. Before running one, replace the placeholders `{your_conda_directory}` and `{parent_directory}`, and set the `#SBATCH` log paths and partition for your cluster.

## Training

1. Plan and preprocess the dataset. This fills `data/preprocessed/`.

    ```bash
    sbatch scripts/preprocess/plan_and_preprocess.sh
    ```

2. Train a `3d_fullres` model. During training, modality dropout sets channel 0 (FLAIR) and channel 1 (T1w pre-contrast) to zero, each independently with probability *p*. There is one script per dropout level, from `train_nnUNet_dropout_p0.sh` (p = 0) to `train_nnUNet_dropout_p100.sh` (p = 1.0) in steps of 0.1. The best level on the 85 CBTN validation patients was p = 0.4:

    ```bash
    sbatch scripts/train/train_nnUNet_dropout_p40.sh
    ```

    Trained models are saved in `data/results/`.

The dropout is implemented in:

- `nnUNet/nnunetv2/training/nnUNetTrainer/nnUNetTrainerDropout_pX.py`: one trainer per dropout level, where `X` is *p* × 100
- `batchgeneratorsv2/batchgeneratorsv2/transforms/custom/missing_modality_transform_per_image.py`: the transform that zeroes the channels

## Inference

The model always expects all four images per case, using the suffixes above. A missing sequence is replaced by an all-zero image.

1. Prepare the inputs. `prepare_missing_modality_inputs.py` copies the available T1w post-contrast and T2w images and creates zero images for FLAIR and T1w. Adapt it to the sequences you have.

    ```bash
    python scripts/inference/prepare_missing_modality_inputs.py
    ```

2. Run the inference script for the model you trained, for example p = 0.4:

    ```bash
    sbatch scripts/inference/infer_nnUNet_dropout_p40.sh
    ```

## Evaluation

`scripts/evaluate/dice.py` computes Dice scores for the whole tumor and for each subregion (enhancing tumor, non-enhancing tumor, cyst, edema). Adapt it to your evaluation pipeline.

## Model with dropout on all four sequences

In the paper, dropout was applied only to FLAIR and T1w pre-contrast. This repository also includes a model trained with dropout on all four sequences, which can segment from any combination of available sequences (set the missing ones to zero images).

- Trainer: `nnUNet/nnunetv2/training/nnUNetTrainer/nnUNetTrainerDropout_full_p40.py`
- Transform: `batchgeneratorsv2/batchgeneratorsv2/transforms/custom/missing_modality_transform_per_image_full.py`
- Inference: `scripts/inference/infer_nnUNet_dropout_full_p40.sh`

## Trained models

Each download contains the full nnU-Net results folder (weights and configuration) needed for inference.

| Model | nnU-Net dataset | Download |
| ----- | --------------- | -------- |
| Dropout on FLAIR and T1w pre-contrast, p = 0.4 (paper model) | `Dataset001_BrainTumor` | [Google Drive](https://drive.google.com/drive/folders/1Db1gEEH24Z9p-pZR4cFL7hnFK_RXfmPo?usp=drive_link) |
| Dropout on all four sequences, p = 0.4 | `Dataset508_V12-dropout` | [Google Drive](https://drive.google.com/drive/folders/1Db1gEEH24Z9p-pZR4cFL7hnFK_RXfmPo?usp=drive_link) |

## Developer

Dimosthenis Chrysochoou

## Usage and citation

Use of this software is available to academic and non-profit institutions for research purposes only subject to the terms of the 2-Clause BSD License (see License). For use or transfers of the software to commercial entities, please inquire with Dr. Anahita Fathi Kazerooni - fathikazea@chop.edu.

If you use any of the models in this repository in your research, please cite:

1. Chrysochoou, D., Gandhi, D.B., Adib, S. et al. AI-powered segmentation and prognosis with missing MRI in pediatric brain tumors. npj Precis. Onc. (2026). https://doi.org/10.1038/s41698-025-01269-x
