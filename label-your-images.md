# Label Your Images

## Sorting photos into categories, or marking objects to count, so they can go into a dataset

**Time:** about 15 minutes to learn, then as long as your photos take
**Level:** Beginner. No command line needed until you add the photos.

A model learns from labels, so every photo in a dataset needs one. There are two kinds:

- **Categories** (classification): each photo gets one label, such as a disease score from 0 to 4 or a growth stage.
- **Counting**: each object in the photo gets a box, such as every wheat head or every larva.

Labels belong with the photos, not in a separate spreadsheet. A score in an Excel sheet is easily lost, mixed up or changed without anyone knowing. A photo in a `score_2` folder carries its label wherever it goes, and once it's in a dataset every change is on record.

## Categories: one folder per category

The simplest way needs nothing but File Explorer. Make one folder per category and move each photo into its folder:

```text
new_photos/
  score_0/   healthy plants, untreated controls
  score_1/
  score_2/
  ...
```

Use the dataset's own folder names, exactly as they are (`imgds show <dataset>` lists them). Then add the whole folder:

```bash
imgds add pea-disease-scores new_photos --note "trial 2026, plot 4"
```

If your scores are already in a spreadsheet, send it to Informatics with the photo folder: we can sort the photos from it.

## Categories in Labelme

If you'd rather look at each photo and tick its category, use Labelme's flags.

1. Install Labelme from the **Software Centre**.
2. Tell it your categories. After the first start, open `C:\Users\<you>\.labelmerc` in Notepad and set `flags: [score_0, score_1, score_2, score_3, score_4]`. Restart Labelme.
3. **Open Dir** on your photo folder. For each photo, tick one flag in the Flags panel and save (Ctrl+S).

Labelme saves a `.json` file next to each photo. `imgds add` reads the ticked flag and puts the photo in that category. Leave the photos in one folder, with no category folders.

## Counting: boxes in Labelme

1. Install Labelme from the **Software Centre**, and **Open Dir** on your photo folder.
2. In the File menu, untick **Save With Image Data**. The `.json` files stay small.
3. Draw a rectangle around each object (**Create Rectangle**, or Ctrl+R) and give it the dataset's label, spelled exactly as in the dataset, such as `wheat_head` or `L1`. Polygons and circles also work; they become boxes.
4. Save each photo (Ctrl+S). A photo with nothing to count is still saved, with no shapes.

Then add the folder of photos and `.json` files:

```bash
imgds add wheat-heads new_photos --note "drone flight, June 2026"
```

`imgds` turns each shape into a box in the format the dataset keeps (one `.txt` per photo). Keep your `.json` files if you may want to change the boxes later.

Before you start a large batch, write down what counts as one object: is a head half out of the photo marked or not? Put the answer in the dataset's description (see [Describe a New Image Dataset](describe-a-new-image-dataset)), so everyone marks them the same way.

## What gets checked

As always, nothing changes until every photo passes. For Labelme files, `imgds add` stops if a photo has no flag or more than one ticked, if a shape's label isn't one of the dataset's, or if a shape is a point or a line. It names the photo and the problem. Fix it in Labelme and run the same command again.

More on adding photos: [Add or Remove Images](add-images-to-a-dataset).
