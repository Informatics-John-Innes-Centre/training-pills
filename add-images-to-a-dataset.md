# Add Images to a Dataset

## Adding your latest photos to an image-model project, checked and on record

**Time:** about 10 minutes, plus copying time for large batches
**Level:** Beginner. You need an HPC account; the [AI Image Models: Start Here](start-with-image-models) page explains the bigger picture.

By the end of this pill, you will be able to:

- Add a folder of new images to an existing project in one command
- Understand what is checked before anything changes, and fix what the check finds
- See the history of a dataset: who added what, when and why

The main idea to take away:

> **New images become a new version of the dataset, never a silent change. Every model records which version it was trained on, so results before and after your images stay comparable and explainable.**

---

## 1. The short version

Put the new images in a folder of their own, anywhere on the HPC storage, for example `new_photos/` in your scratch space. Then, from an `interactive` session:

```bash
conda activate /jic/common/workflows/ai/envs/vision-dvc
cd /path/to/the/project
./scripts/add_images.sh ~/new_photos --class score_2 --note "trial 2026, plot 4"
```

`--class` says which class all the images belong to (for classification). `--note` says why you are adding them, in your own words; it is kept with the dataset's history.

The script checks everything, shows what it is about to do, and asks before changing anything:

```text
Checking /home/you/new_photos ...
  note: 1 file(s) that are not images left out, e.g. Thumbs.db

Ready to add 5 image(s):
       5 -> data/apha_pea/score_2/
Add them? [y/N] y
Recording the new version of data/apha_pea (dvc add) ...

Done: 5 image(s) added, new data version recorded as commit b30f305.
```

That's it. The next models trained in the project will use the new images.

> **Not comfortable with the command line?** Put the images in a folder, write down which class they are and why you took them, and send both to the project's model builder. They run the same command.

## 2. Folder layouts the script understands

| Project type | Your folder | Command |
| --- | --- | --- |
| Classification, all images one class | `new_photos/*.jpg` | `add_images.sh new_photos --class <class>` |
| Classification, several classes | `new_photos/<class>/*.jpg` | `add_images.sh new_photos` |
| Counting | images and their label files: `new_photos/*.jpg` + `*.txt`, or `new_photos/images/` + `new_photos/labels/` | `add_images.sh new_photos` |

Class names must match the project's, letter for letter (`score_2`, not `Score 2`). The script lists the project's classes if one doesn't match. To start a new class on purpose, add `--new-class`.

For counting, each image needs its label file (`photo1.jpg` and `photo1.txt`), as exported by the annotation tool. An image without labels would teach the model that it contains nothing, so the script refuses it.

## 3. What is checked before anything changes

| Check | Why it matters |
| --- | --- |
| Every file is a complete, readable image | A half-copied file stops training hours later, on a GPU node |
| The image isn't already in the dataset | A duplicate in both training and test makes the scores look better than they are. Duplicates are left out and listed |
| The same image isn't filed under another class | The model can't learn from a photo labelled two ways. This is reported as a label conflict for you to resolve |
| No file of the same name is already there | Nothing is ever overwritten |
| The class exists | Catches typos before they become a new class |
| File names match the project's grouping pattern | Photos of the same plant or line must stay together; the project finds them by name |
| Counting: every label line is valid | Unknown class numbers or coordinates outside the image would be silently wrong |

If any check fails, nothing is changed. Fix the files listed, or move them out of the folder, and run the same command again. Images that are already in the dataset are skipped, so running it twice is safe.

## 4. What happens to your images

1. They are copied into the project's dataset folder (your folder is left as it was).
2. `dvc add` records a new version of the dataset. The previous version is kept, so a model trained before can still be explained and retrained.
3. git records the change with a message saying how many images were added, where to, from which folder, by whom and why.

To see the history of the dataset:

```bash
git log -- data/apha_pea.dvc
```

```text
Add 5 image(s) to data/apha_pea: 5 to score_2

From: /home/you/new_photos
By: you
Why: trial 2026, plot 4
```

## 5. Will the new images end up in the test set?

**Projects with their own train/val/test folders:** new images go into training (`train`) by default. The test images stay exactly the same, so test scores before and after your images can be compared directly. Use `--split val` or `--split test` only if you mean to change those sets; the model builder will want to know.

**Projects that split automatically:** each image's set (train, val or test) follows from its file name. New images take their own place, and almost all existing images stay where they were, so scores remain comparable.

## 6. When something goes wrong

| Message | What to do |
| --- | --- |
| `A sweep of this project is queued or running` | Wait until it finishes (`squeue --me`). Adding images mid-sweep would record models against data they weren't trained on |
| `Not a class in this dataset: …` | Check the spelling against the classes listed; `--new-class` if it really is new |
| `JPEG is cut short` | The copy or download didn't finish. Copy that file again |
| `already in the dataset as …, under another class (label conflict)` | Decide which label is right. If the one in the dataset is wrong, tell the model builder |
| `doesn't match data.group_pattern` | Rename the file to follow the project's naming, e.g. `JI0281-Ae3.jpg` |
| `no label file … .txt` | Export the labels for that image from your annotation tool, or leave the image out |
| `data.path … is not versioned in this project` | The project reads images from elsewhere; ask its model builder |
| `No environment` / `command not found` | Start an `interactive` session and activate the environment (Section 1) |

## 7. Your add-images survival kit

| Command | Does |
| --- | --- |
| `./scripts/add_images.sh <folder> --class <class> --note "why"` | Add images of one class |
| `./scripts/add_images.sh <folder>` | Add class subfolders, or images with labels (counting) |
| `git log -- data/<dataset>.dvc` | History of the dataset |
| `squeue --me` | Is a sweep running? |

## Practice exercise

- [ ] In a copy of a project (ask the model builder for one), add three images and check the history with `git log`
- [ ] Run the same command again and see the three images skipped as already present
- [ ] Copy one of the dataset's own images into a new folder under a different class name, and see the label conflict reported
