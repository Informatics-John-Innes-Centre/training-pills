# Count or Score New Images

## Running a trained model on your latest photos, and knowing when to trust the numbers

**Time:** about 20 minutes, plus the GPU job (minutes for hundreds of images, an hour or two for many thousands)
**Level:** Beginner. You need an HPC account and a project that already has a trained model; the [AI Image Models: Start Here](start-with-image-models) page explains the bigger picture.

By the end of this pill, you will be able to:

- Run a project's model on a folder of new images and get a spreadsheet back
- Read the spreadsheet, and keep the record that says which model produced it
- Check a sample by eye before you rely on thousands of numbers

The main idea to take away:

> **A model's test score only holds for images like the ones it learned from. Before you trust it on photos from a new site, camera or season, check a small labelled sample.**

---

## 1. The short version

From an `interactive` session, in the project folder:

```bash
conda activate /jic/common/workflows/ai/envs/vision-dvc
cd /path/to/the/project
ls models/trained/                          # the models ready to use
sbatch scripts/predict.sh models/trained/<model> /path/to/new/images analysis/trial_2026.csv --save-images
```

`predict.sh` runs as a GPU job. When it finishes (`squeue --me` no longer lists `vision-predict`), you have:

```text
analysis/trial_2026.csv          one row per image
analysis/trial_2026.json         which model, settings and test scores produced the CSV
analysis/trial_2026_images/      counting only, with --save-images: each image with its boxes drawn
```

The image folder can have subfolders (one per date, plot or flight). Each row keeps the image's path inside the folder, so you can join the CSV to your plot or sample sheet.

> **Not comfortable with the command line?** Put the images in a folder on the HPC storage and send its path to the project's model builder. They run the same command and send you the CSV.

## 2. Which model to use

`models/trained/` holds the models the model builder has exported for use, one folder each. If it is empty or missing, ask them, or export the best one yourself:

```bash
cat nf-results/leaderboard.md               # the last comparison, best first
./scripts/export_model.sh <experiment>      # copies that model to models/trained/<experiment>/
```

Each exported folder also holds `metrics.json`, the model's scores on its test images. Those are the numbers to quote for how good the model is, and the [Read Model Results](read-model-results) pill explains them.

## 3. What is in the spreadsheet

**Counting:**

```text
image,count,L1,L3,L2
2026-05-12/plot04.tif,52,38,3,11
```

`count` is the total, then one column per class when the model counts more than one kind of object, in the project's class order (here the flea beetle stages, whose labels list L3 before L2). With `--save-images`, open a few of the drawn images: a box on every object, and none on the background, is what you want to see.

**Classification (scores, diseases):**

```text
image,predicted,confidence,score_0,score_1,score_2,score_3,score_4
plot04/JI0281-Ae1.jpg,score_2,0.71,0.02,0.10,0.71,0.15,0.02
```

`predicted` is the most likely class and `confidence` its probability. The last columns give the probability of every class. Sort by `confidence` and look at the lowest ones yourself: these are the photos the model is least sure about.

## 4. Before you trust the numbers

The model's test score was measured on photos like the ones it was trained on. On photos from somewhere new it can do worse, and it doesn't warn you. Two of our four example studies show this:

- **Wheat heads.** The model miscounted by about 3 heads per photo on photos like its training set, and by about 10 on photos from other sites.
- **Wheat disease.** It called most healthy plants yellow rust, because the healthy test photos came from a source it had only seen yellow rust from.

So, whenever your new images differ from the training images (another site, camera, microscope, growth stage, season or lighting):

1. Pick 20 to 30 images that cover the range: crowded and sparse, early and late, good and bad light.
2. Count or score them by hand, as you would have without the model.
3. Compare with the CSV. If the model is close, carry on. If it is consistently off, send the comparison to the model builder: those images are exactly what the next model needs. The [Add Images to a Dataset](add-images-to-a-dataset) pill shows how to add them.

For counting, a model that is consistently a bit low or a bit high is often still useful for comparing treatments, as long as every plot is counted by the same model. Say so in your methods.

## 5. Cite what produced your numbers

Keep the `.json` written next to the CSV with your results. It records the experiment and git commit of the model, its settings (including the counting threshold), its test scores and a fingerprint of the model file. In your methods, give the experiment name and commit; with them, the model builder can find the exact model and data again, years later.

## 6. When something goes wrong

| Message | What to do |
| --- | --- |
| `No trained model in …` | The path should be a folder under `models/trained/`. Export one first (Section 2) |
| `No training container found` | The project can't find the software image. Ask the model builder |
| The job stays `PD` in `squeue --me` | It is waiting for a GPU. Small sets can also run without the queue: `bash scripts/predict.sh …` in an `interactive` session |
| The CSV has fewer rows than you expected | Only image files are read (`.jpg`, `.png`, `.tif` …). Check the log in `logs/vision-predict-<job>.out` for the number of images found |
| Counts are far off on a few images | Open those images in `_images/`. Very different photos (blurred, another scale) are worth sending to the model builder |
| `--conf` | Counting only: overrides the confidence threshold chosen in training. Leave it unless the model builder suggests a value |

## 7. Your survival kit

| Command | Does |
| --- | --- |
| `ls models/trained/` | Models ready to use |
| `sbatch scripts/predict.sh <model> <images> <out.csv> --save-images` | Run the model as a GPU job |
| `bash scripts/predict.sh <model> <images> <out.csv>` | Same, in an `interactive` session, for small sets |
| `squeue --me` | Is the job still running? |
| `cat logs/vision-predict-<job>.out` | What the job did |

## Practice exercise

- [ ] Run a project's model on a folder of 20 of its own test images, and compare the CSV with the known counts or scores
- [ ] Open five of the drawn images (counting) or sort by `confidence` (classification) and look at the weakest results
- [ ] Find the experiment name and commit in the `.json`, and write the sentence you would put in your methods
