# Running the pediatric brain tumor whole-tumor segmentation with Docker

This folder runs the whole-tumor segmentation model in a Docker container. You put pre-processed MRI scans in `input/`, start the container, and it writes tumor masks to `output/`.

For background on the models, the citations, and the license, see the main [README](../README.md).

## What you need

- [Docker](https://docs.docker.com/engine/install/) with Docker Compose.
- A pre-processed T2w-FLAIR or T2w NIfTI file (`.nii` or `.nii.gz`) for each patient. We recommend the [BraTS pipeline](https://cbica.github.io/CaPTk/preprocessing_brats.html) so the preprocessing matches the training data.
- Enough disk space and memory. One subject takes about an hour to process, depending on your machine.

## Folder layout

```
Docker/
    docker-compose_T2-or-FLAIR_whole-tumor.yml   <- compose file for this model
    input/       <- put your MRI files here
    output/      <- predictions are written here
```

## Step 1: Name your files

Each file is named `[subID]_[imageID].nii.gz`. The image ID tells the tool which sequence the file contains:

| Sequence  | Image ID |
| --------- | -------- |
| T2w-FLAIR | `FL`     |
| T2w       | `T2`     |

Use one of the two sequences per subject. The separator between the subject ID and the image ID is a single underscore. Example:

```
input/
    sub001_FL.nii.gz
    sub002_T2.nii.gz
    ...
```

Put the files directly in `input/`. Do not nest them in subfolders.

## Step 2: Run

From inside this `Docker/` folder, run:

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

## Step 3: Read the results

Predictions are written to `output/` as `[subID]_pred_wholeTumorSeg.nii.gz`, one file per subject. You can open these files in any NIfTI viewer, such as ITK-SNAP, 3D Slicer, or FSLeyes, and overlay them on the input image.

The output has a single whole-tumor label.

## Other segmentation options

This folder covers only the whole-tumor model. The other two models, which need T1w post-contrast and produce enhancing-tumor or tumor-subregion masks, have their own compose files in [../Code/docker-compose-alternatives/](../Code/docker-compose-alternatives/).

## Troubleshooting

- **No output for a subject.** Check that the file names match the table in Step 1 exactly. The most common mistake is a missing underscore, such as `sub001FL.nii.gz`.
- **Permission errors on `output/`.** Make sure your user can write to the `output/` folder.
- **Out of memory or the container exits early.** Close other memory-heavy programs and try again. Check the container logs with `docker compose -f docker-compose_T2-or-FLAIR_whole-tumor.yml logs`.

## Running on an HPC cluster with Singularity

Most HPC clusters do not allow Docker, because it needs root access. They provide [Singularity](https://sylabs.io/singularity/) (or its successor [Apptainer](https://apptainer.org/), which takes the same commands with `apptainer` in place of `singularity`). Singularity runs the same Docker images as Step 2, with no root access needed. File naming is the same as in Step 1. For the other two models, see the naming table in the main [README](../README.md#organization).

In the commands below, replace the placeholders in braces with paths and names for your site: `{project_dir}` is this repository on the cluster, `{scratch_dir}` is a scratch or work folder with plenty of space, and `{gpu_partition}` is your cluster's GPU partition.

### 1. Load Singularity and keep its cache off your home folder

```
module load singularity        # module name varies by cluster; see `module avail singularity`
export SINGULARITY_CACHEDIR={scratch_dir}/singularity_cache
export SINGULARITY_TMPDIR={scratch_dir}/singularity_tmp
mkdir -p $SINGULARITY_CACHEDIR $SINGULARITY_TMPDIR
```

The images are large (the whole-tumor image is about 9 GB), and home folders on clusters often have small quotas.

### 2. Convert the Docker image to a `.sif` file (once)

Run this on a login node. It downloads the Docker image and saves it as a single `.sif` file:

```
mkdir -p {project_dir}/containers
singularity pull {project_dir}/containers/peds-brain-auto-seg-t2orflair_0.0.0.sif docker://gandhideep22/peds-brain-auto-seg-t2orflair:0.0.0
```

`singularity pull` takes exactly two arguments, the output file and the image. Pull the image that matches your inputs:

| Your inputs | Docker image | `.sif` file name |
| ----------- | ------------ | ---------------- |
| T2w-FLAIR or T2w | `gandhideep22/peds-brain-auto-seg-t2orflair:0.0.0` | `peds-brain-auto-seg-t2orflair_0.0.0.sif` |
| T2w-FLAIR, T1w, T1w post-contrast and T2w | `afam00/peds-brain-auto-seg:1.2.0` | `peds-brain-auto-seg_1.2.0.sif` |
| T1w post-contrast and either T2w-FLAIR or T2w | `gandhideep22/peds-brain-auto-seg-t1ceandt2orflair:0.0.0` | `peds-brain-auto-seg-t1ceandt2orflair_0.0.0.sif` |

### 3. Run the model

Put your input files, named as in Step 1, in an input folder, and create an empty output folder. Then run:

```
singularity run --nv --pwd / \
    -B {project_dir}/Docker/input:/input \
    -B {project_dir}/Docker/output:/output \
    {project_dir}/containers/peds-brain-auto-seg-t2orflair_0.0.0.sif
```

- `-B host_folder:container_folder` does what `volumes:` does in the compose files: it makes your input and output folders visible inside the container as `/input` and `/output`.
- `--pwd /` is required. The image starts its prediction script with a path relative to the container's root folder. Singularity otherwise starts in your current folder, and the run fails with `can't open file '.../dist/nnunet-encrypted.py'`.
- `--nv` gives the container access to the NVIDIA GPU. Without it, the model runs on the CPU, which is much slower.
- The container may rename or add files in the input and output folders during a run. Keep your original images in a separate folder and give the container a copy.

Run this on a GPU compute node, not on a login node: use one of the Slurm options below.

### 4. Submit it as a Slurm batch job

A batch job keeps running after you log out. Save the following as `run_seg.sbatch`. Adjust the resources and the image to your needs:

```
#!/bin/bash
#SBATCH --job-name=peds-brain-seg
#SBATCH --partition={gpu_partition}
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output={project_dir}/logs/%x_%j.out
#SBATCH --error={project_dir}/logs/%x_%j.err

module load singularity

singularity run --nv --pwd / \
    -B {project_dir}/Docker/input:/input \
    -B {project_dir}/Docker/output:/output \
    {project_dir}/containers/peds-brain-auto-seg-t2orflair_0.0.0.sif
```

The log folder must exist before you submit, or the job fails immediately without writing a log. Then submit and monitor the job:

```
mkdir -p {project_dir}/logs
sbatch run_seg.sbatch
squeue -u $USER                # PD = waiting, R = running
scancel <job_id>               # cancel if needed
```

Predictions are written to the output folder, named as in Step 3 (for the other two models, see the output table in the main [README](../README.md#step-2-usage)).

To test interactively instead, open a shell on a GPU node and run the `singularity run` command from step 3 there:

```
srun --partition={gpu_partition} --gres=gpu:1 --cpus-per-task=8 --mem=32G --time=02:00:00 --pty bash
```

Type `exit` when you are done, to release the GPU.

### Singularity troubleshooting

| Problem | Likely cause | Fix |
| ------- | ------------ | --- |
| `accepts between 1 and 2 arg(s), received 3` from `singularity pull` | An extra word or a space in the pull command | Use `singularity pull <file.sif> docker://<image>` |
| `can't open file '.../dist/nnunet-encrypted.py'` | The container started in your current folder | Add `--pwd /` |
| `could not open image ... no such file or directory` | The `.sif` path is wrong | Check it with `ls -la {project_dir}/containers/` |
| Job fails in seconds with no log file | The `--output`/`--error` folder does not exist | Create the log folder first |
| No prediction for a subject | Input file not named `[subID]_[imageID].nii.gz` | Rename the file as described in Step 1 |
| Run stops with no output, or the job state is `OUT_OF_MEMORY` | Not enough memory | Increase `--mem` |

## Data privacy

The `input/` and `output/` folders hold patient MRI data and predictions. Do not commit them to git or share them outside your approved data environment. The repository's `.gitignore` already excludes `*.nii.gz` files in these folders.
