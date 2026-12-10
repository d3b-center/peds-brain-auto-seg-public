# Alternative Docker compose files

This folder holds two Docker Compose files for pediatric brain tumor segmentation models. They are used less often than the whole-tumor model in [Docker/](../../Docker/). Use them when you have the sequences listed below.

| Compose file | Inputs needed | Output file | Output content |
| ------------ | ------------- | ----------- | -------------- |
| `docker-compose_4seq_FL-T1-T1CE-T2_tumor-subregions.yml` | T2w-FLAIR, T1w, T1w post-contrast and T2w | `[subID]_pred_brainTumorSeg.nii.gz` | Four tumor subregions (labels 1 to 4) |
| `docker-compose_T1CE-and-T2-or-FLAIR_enhancing-tumor.yml` | T1w post-contrast and either T2w-FLAIR or T2w | `[subID]_pred_enhancingTumorSeg.nii.gz` | Enhancing tumor only (single label) |

The 4-sequence model is the multi-parametric model. Its labels are described in the [main Docker README](../../Docker/README.md#segmentation-labels). The enhancing-tumor model outputs one label for the enhancing tumor.

## Before you start

- [Docker](https://docs.docker.com/engine/install/) with Docker Compose installed.
- Pre-processed NIfTI files (`.nii` or `.nii.gz`) for each patient. We recommend the [BraTS pipeline](https://cbica.github.io/CaPTk/preprocessing_brats.html) so the preprocessing matches the training data.
- Read [Step 1 in the Docker README](../../Docker/README.md#step-1-name-your-files) for the file naming rules. The rules are the same here: `[subID]_[imageID].nii.gz` with `FL`, `T1`, `T1CE` and `T2` as image IDs.

## Input and output folders

This folder already contains an `input/` and an `output/` folder, next to the compose files. The compose files mount these folders, so the containers read from `input/` and write to `output/`. Each folder holds a `.gitkeep` placeholder so git keeps the folder. You can leave the placeholder in place.

Put your pre-processed files in `input/`. Do not put them in subfolders.

If you delete these folders, recreate them in this folder before you run a compose file:

```bash
cd ModalityDropout_nnUnet/docker-compose-alternatives
mkdir -p input output
```

```
docker-compose-alternatives/
    docker-compose_4seq_FL-T1-T1CE-T2_tumor-subregions.yml
    docker-compose_T1CE-and-T2-or-FLAIR_enhancing-tumor.yml
    input/      <- put your MRI files here
        sub001_FL.nii.gz
        sub001_T1.nii.gz
        sub001_T1CE.nii.gz
        sub001_T2.nii.gz
    output/     <- predictions are written here
```

The `input/` and `output/` folders are git-ignored, so the patient data stays out of the repository. Do not change that.

## Run

Choose the compose file that matches your sequences, then run it from this folder:

```bash
docker compose -f docker-compose_4seq_FL-T1-T1CE-T2_tumor-subregions.yml up
```

or

```bash
docker compose -f docker-compose_T1CE-and-T2-or-FLAIR_enhancing-tumor.yml up
```

To run in the background, add `-d`. To follow the logs, use `docker compose -f <file> logs -f`. When the run is finished, stop the container with `docker compose -f <file> down`.

Each subject takes about an hour to process, depending on your machine. Results are written to `output/`.

## Alternative: run from Docker/

If you prefer to keep everything in one place, copy the compose file you need into [Docker/](../../Docker/), create or use its `input/` and `output/` folders, and run it from there. The commands are the same.

## Troubleshooting

- **No output for a subject.** Check that the file names match the naming rules exactly. A missing underscore is the most common mistake.
- **The compose file does not find your files.** Make sure `input/` is next to the compose file you are running, not in a parent folder.
- **Permission errors on `output/`.** Make sure your user can write to the `output/` folder.
- **The container exits early or runs out of memory.** Close other memory-heavy programs and check the logs with `docker compose -f <file> logs`.

## Data privacy

`input/` and `output/` hold patient MRI data and predictions. Do not commit them to git or share them outside your approved data environment.
