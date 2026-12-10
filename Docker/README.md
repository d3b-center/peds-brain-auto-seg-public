# Running the pediatric brain tumor segmentation tool with Docker

This folder runs the pediatric brain tumor segmentation models in a Docker container. You put pre-processed MRI scans in `input/`, start a container, and it writes segmentation masks to `output/`.

For background on the models, the citations, and the license, see the main [README](../README.md).

## What you need

- [Docker](https://docs.docker.com/engine/install/) with Docker Compose.
- Pre-processed NIfTI MRI files (`.nii` or `.nii.gz`) for each patient. We recommend the [BraTS pipeline](https://cbica.github.io/CaPTk/preprocessing_brats.html) so the preprocessing matches the training data.
- Enough disk space and memory. One subject takes about an hour to process, depending on your machine.

## Folder layout

```
Docker/
    docker-compose_T2-or-FLAIR_whole-tumor.yml   <- compose file for whole-tumor segmentation
    input/       <- put your MRI files here
    output/      <- predictions are written here
```

The two other compose files (`4seq` and `T1CE-and-T2-or-FLAIR`) are kept in [../ModalityDropout_nnUnet/docker-compose-alternatives/](../ModalityDropout_nnUnet/docker-compose-alternatives/). See [Other segmentation options](#other-segmentation-options) below.

## Step 1: Name your files

Each file is named `[subID]_[imageID].nii.gz`. The image ID tells the tool which sequence the file contains:

| Sequence | Image ID |
| -------- | -------- |
| T2w-FLAIR | `FL` |
| T1w | `T1` |
| T1w post-contrast | `T1CE` |
| T2w | `T2` |

The separator between the subject ID and the image ID is a single underscore. Example:

```
input/
    sub001_FL.nii.gz
    sub001_T1.nii.gz
    sub001_T1CE.nii.gz
    sub001_T2.nii.gz
    sub002_FL.nii.gz
    ...
```

Put the files directly in `input/`. Do not nest them in subfolders.

## Step 2: Choose a compose file

Pick the compose file that matches the sequences you have:

| Your inputs | Compose file | Output file |
| ----------- | ------------ | ----------- |
| T2w-FLAIR **or** T2w | `docker-compose_T2-or-FLAIR_whole-tumor.yml` (this folder) | `[subID]_pred_wholeTumorSeg.nii.gz` |
| T1w post-contrast **and** (T2w-FLAIR or T2w) | `docker-compose_T1CE-and-T2-or-FLAIR_enhancing-tumor.yml` | `[subID]_pred_enhancingTumorSeg.nii.gz` |
| T2w-FLAIR, T1w, T1w post-contrast **and** T2w | `docker-compose_4seq_FL-T1-T1CE-T2_tumor-subregions.yml` | `[subID]_pred_brainTumorSeg.nii.gz` |

The whole-tumor file is the only one in this folder, so it is the default for most runs.

## Step 3: Run

From inside this `Docker/` folder, run the compose file you chose:

```bash
cd Docker
docker compose -f docker-compose_T2-or-FLAIR_whole-tumor.yml up
```

Docker pulls the image the first time you run it. The console shows progress. To stop early, press `Ctrl+C`.

To run it in the background:

```bash
docker compose -f docker-compose_T2-or-FLAIR_whole-tumor.yml up -d
docker compose -f docker-compose_T2-or-FLAIR_whole-tumor.yml logs -f
```

When the run finishes, stop the container:

```bash
docker compose -f docker-compose_T2-or-FLAIR_whole-tumor.yml down
```

## Step 4: Read the results

Predictions are written to `output/`. Each subject gets one file, named with the subject ID and the output type from the table in Step 2. You can open these files in any NIfTI viewer, such as ITK-SNAP, 3D Slicer, or FSLeyes, and overlay them on the input image.

## Segmentation labels

Labels for the multi-parametric (4-sequence) output:

| Label | Region | Description |
| ----- | ------ | ----------- |
| 1 | Enhancing tumor (ET) | Areas that brighten on T1w post-contrast compared with pre-contrast T1w |
| 2 | Non-enhancing tumor (NET) | Abnormal signal inside the tumor that does not enhance and is not cystic |
| 3 | Cystic component (CC) | Very bright on T2w and dark on T1w post-contrast, close to CSF brightness |
| 4 | Peritumoral edema (ED) | Bright on T2-FLAIR, surrounding the tumor and preserving the brain structure |

The whole-tumor and enhancing-tumor outputs use a single tumor label.

## Troubleshooting

- **No output for a subject.** Check that the file names match the table in Step 1 exactly. The most common mistake is a missing underscore, such as `sub001FL.nii.gz`.
- **A sequence is missing.** Use the compose file that matches the sequences you have (Step 2). Do not leave a sequence out of a file that expects it.
- **Permission errors on `output/`.** Make sure your user can write to the `output/` folder.
- **Out of memory or the container exits early.** Close other memory-heavy programs and try again. Check the container logs with `docker compose -f <file> logs`.

## Data privacy

The `input/` and `output/` folders hold patient MRI data and predictions. Do not commit them to git or share them outside your approved data environment. The repository's `.gitignore` already excludes `*.nii.gz` files in these folders.
