# Add or Remove Images

## Adding your latest photos to a dataset in the central repository, or taking some out

**Time:** about 10 minutes, plus copying time for large batches
**Level:** Beginner. You need an HPC account.

Anyone at JIC can add images to any dataset in the repository (`/jic/research-projects/image-datasets`). Put the new photos in a folder of their own on the HPC storage. Then, from an `interactive` session:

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

`imgds show pea-disease-scores` shows the dataset's description, its numbers, and who added what and why. Only add images that can be shared with everyone at JIC.

## Try it first: a practice run

This takes about ten minutes, in a practice store of your own: the real datasets are not touched. The practice photos are small copies of pea disease photos, scored 0 to 4. From an `interactive` session:

```bash
module load image-datasets
export IMAGE_DATASETS=/tmp/$USER/practice-store      # imgds now works in your practice store
mkdir -p $IMAGE_DATASETS
cp -r /jic/research-projects/image-datasets/demo-photos/new_photos /tmp/$USER/new_photos
```

**1. Make a small dataset** from 15 photos, five each of scores 0, 2 and 4:

```bash
imgds new practice-pea /jic/research-projects/image-datasets/demo-photos/starter --task classify --title "Practice: pea scores"
imgds list
```

It asks you to fill in `DATASET.md`; for practice you can skip that.

**2. Add new photos.** `/tmp/$USER/new_photos` has seven photos of score 2. Look at them with `ls`, then add them:

```bash
imgds add practice-pea /tmp/$USER/new_photos --class score_2 --note "my first photos"
```

Three of the photos have something wrong, as often happens:

```text
  skip: Ambassador-Ae2.jpg: already in the dataset as score_2/Ambassador-Ae2.jpg, left out

2 problem(s); nothing has been changed:
  - Ambassador-C2b.jpg: already in the dataset as score_0/Ambassador-C2.jpg, under another class (label conflict)
  - JI0074-Ae2_001.jpg: JPEG is cut short (incomplete copy or download)
```

The first is harmless: a photo that is already there is left out. The other two stop everything. One photo is filed as score 0 in the dataset but you say score 2, so one label is wrong; the other is a broken copy. Check with `imgds list` that nothing changed.

**3. Fix the folder and add again.** Here, remove the two problem photos (with real photos you would check the label or copy the file again), then run the same command:

```bash
rm /tmp/$USER/new_photos/Ambassador-C2b.jpg /tmp/$USER/new_photos/JI0074-Ae2_001.jpg
imgds add practice-pea /tmp/$USER/new_photos --class score_2 --note "my first photos"
```

It lists the four photos it will add and asks `Add them? [y/N]`. Type `y`.

**4. Look at the result:**

```bash
imgds list                  # 19 images now
imgds show practice-pea     # the description, the numbers and the history
```

The history has two versions: the dataset as it started, and your addition, with your name and your note.

**5. Remove a photo.** Say this one turned out to be of the wrong plant:

```bash
imgds remove practice-pea score_2/Ambassador-Ae2.jpg --note "wrong plant"
imgds list                  # 18 images now
```

It shows what it will remove and asks `Remove them? [y/N]`. The history now has a third version. The second version still has the photo.

**Clean up** when you're done, and point `imgds` back at the real datasets:

```bash
rm -rf /tmp/$USER/practice-store /tmp/$USER/new_photos
export IMAGE_DATASETS=/jic/research-projects/image-datasets     # or start a new session
```

## Remove images

To take images out of a dataset, name them and say why:

```bash
imgds remove pea-disease-scores score_2/JI0077-Ae1.jpg --note "photo of the wrong plant"
```

Give each image as its path in the dataset (`score_2/JI0077-Ae1.jpg`), or just its name if no other image has it. You can also give a copy of the image, or a folder of copies: they are matched by their contents, so the names don't matter. For a long list, put one name per line in a text file and use `--list names.txt`. In a counting dataset the image's label file goes with it. As with `add`, it finds every image first and asks before changing anything.

The removal is a new version, with your name and your note. Earlier versions keep the images, so a model trained on one of them can still be explained and rebuilt, and a removal can be undone by adding the images again. Model projects only see the change after `dvc update`.

To fix a wrong score, remove the photo and add it again with the right `--class`.

Removed images are still in the dataset's earlier versions, which anyone at JIC can read. If an image must go for good (it should never have been shared), email Informatics instead: it has to be deleted from every version.

## Photos for a model project

New photos go into the dataset, not into the model project. A project that uses the dataset brings in the new version with `dvc update data/<dataset>.dvc`, commits it and trains again (see *Your images* in [Training Image Models](training-image-models)). If you try to add photos to the project directly, its script stops and tells you where they go.

## Other folder layouts

Photos labelled in Labelme can go in as they are, with their `.json` files: see [Label Your Images](label-your-images).

If your folder already has one subfolder per category (`new_photos/score_1/`, `new_photos/score_2/` ...), leave out `--class`. Category names must match the dataset's exactly; the command lists them if one doesn't.

For counting projects, every photo needs its label file from the annotation tool (`photo1.jpg` and `photo1.txt`), either side by side or in `images/` and `labels/` subfolders. A photo without labels would teach the model it contains nothing, so the script won't take it. New counting photos go into the training images; add `--split val` or `--split test` to put them elsewhere, for example photos from a new site kept back to test on.

## What gets checked

Before anything changes, the script makes sure each file is a complete, readable image, isn't already in the dataset, and doesn't clash with an existing file name. It also catches a photo already filed under a different category, a category name with a typo, and, for counting, label lines that don't make sense. If anything fails, nothing is changed: fix or remove the files it lists and run the same command again. Photos already in the dataset are skipped, so running it twice is safe.

## What happens to your photos

They are copied into the dataset (your folder is left alone) and recorded as a new version, with a note of who added them, from where and why. Earlier versions are kept, so older models can still be explained. `imgds show <dataset>` lists the history; in a model project it is `git log -- data/<dataset>.dvc`.

The test photos stay as they were (new photos go into training, or take their own place in projects that split automatically), so scores before and after your photos can be compared.

## If it stops

- "imgds: command not found": run `module load image-datasets` first, in each new session.
- "Not a class in this dataset": check the spelling, or add `--new-class` if it really is a new category.
- "JPEG is cut short": the copy didn't finish; copy that file again.
- "already in the dataset ... under another class": one of the two labels is wrong. Tell the dataset's contact (`imgds show <dataset>`).
- "no label file": export the labels for that photo, or leave it out.
- `imgds remove` says "not in the dataset": check the name with `ls /jic/research-projects/image-datasets/<dataset>/images/<category>`.
- `imgds remove` says "more than one image has this name": give the path, such as `score_2/photo.jpg`.
