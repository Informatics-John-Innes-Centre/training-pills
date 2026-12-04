# Add Images to a Dataset

## Adding your latest photos to a dataset in the central repository

**Time:** about 10 minutes, plus copying time for large batches
**Level:** Beginner. You need an HPC account.

Anyone at JIC can add images to any dataset in the repository (`/jic/common/image-datasets`). Put the new photos in a folder of their own on the HPC storage. Then, from an `interactive` session:

```bash
module load image-datasets
imgds list                       # the datasets, with what is in them
imgds add pea-disease-scores ~/new_photos --class score_2 --note "trial 2026, plot 4"
```

`--class` is the category all the photos belong to. `--note` says why you are adding them, in your own words. `imgds` checks everything, tells you what it is about to do, and asks before changing anything:

```text
Ready to add 5 image(s):
       5 -> images/score_2/
Add them? [y/N] y
Done: 5 image(s) added, new data version recorded as commit b30f305.
```

`imgds show pea-disease-scores` shows the dataset's description, its numbers and who added what. Only add images that can be shared with everyone at JIC.

## Adding photos to a model project

A project made from the training template has the same command, run inside the project:

```bash
conda activate /jic/common/workflows/ai/envs/vision-dvc
cd /path/to/the/project
./scripts/add_images.sh ~/new_photos --class score_2 --note "trial 2026, plot 4"
```

The next models trained in the project will use them. If the project takes its images from the central repository, the script stops and tells you to add them there; the project then picks up the new version with `dvc update`.

## Other folder layouts

If your folder already has one subfolder per category (`new_photos/score_1/`, `new_photos/score_2/` ...), leave out `--class`. Category names must match the dataset's exactly; the command lists them if one doesn't.

For counting projects, every photo needs its label file from the annotation tool (`photo1.jpg` and `photo1.txt`), either side by side or in `images/` and `labels/` subfolders. A photo without labels would teach the model it contains nothing, so the script won't take it.

## What gets checked

Before anything changes, the script makes sure each file is a complete, readable image, isn't already in the dataset, and doesn't clash with an existing file name. It also catches a photo already filed under a different category, a category name with a typo, and, for counting, label lines that don't make sense. If anything fails, nothing is changed: fix or remove the files it lists and run the same command again. Photos already in the dataset are skipped, so running it twice is safe.

## What happens to your photos

They are copied into the dataset (your folder is left alone) and recorded as a new version, with a note of who added them, from where and why. Earlier versions are kept, so older models can still be explained. `imgds show <dataset>` lists the history; in a model project it is `git log -- data/<dataset>.dvc`.

The test photos stay as they were (new photos go into training, or take their own place in projects that split automatically), so scores before and after your photos can be compared.

## If it stops

- "imgds: command not found": run `module load image-datasets` first, in each new session.
- "A sweep of this project is queued or running" (model projects): wait until `squeue --me` no longer shows it.
- "Not a class in this dataset": check the spelling, or add `--new-class` if it really is a new category.
- "JPEG is cut short": the copy didn't finish; copy that file again.
- "already in the dataset ... under another class": one of the two labels is wrong. Tell the dataset's contact (`imgds show <dataset>`).
- "no label file": export the labels for that photo, or leave it out.
