# Count or Score New Images

## Running a trained model on your latest photos

**Time:** about 20 minutes, plus the GPU job
**Level:** Beginner. You need an HPC account and a project that already has a trained model.

From an `interactive` session, in the project folder:

```bash
conda activate /jic/common/workflows/ai/envs/vision-dvc
cd /path/to/the/project
ls models/trained/
sbatch scripts/predict.sh models/trained/<model> /path/to/new/photos analysis/trial_2026.csv --save-images
```

`models/trained/` holds the models ready to use. If it's empty, ask whoever looks after the project, or export the best one yourself with `./scripts/export_model.sh <experiment>` (the best is at the top of `nf-results/leaderboard.md`).

The job runs on a GPU node. When `squeue --me` no longer lists it, you have:

- `analysis/trial_2026.csv`, one row per photo
- `analysis/trial_2026.json`, a record of which model and settings produced the numbers
- for counting, `analysis/trial_2026_images/`, each photo with its boxes drawn on

Photos can be in subfolders (one per date or plot). Each row keeps the photo's path, so you can join the CSV to your plot sheet.

## Reading the CSV

For counting, each row has the total `count` and, if the model counts several kinds of object, one column for each. For classification, each row has the `predicted` category, its `confidence`, and a probability for every category. Sort by confidence and look at the lowest ones yourself.

## Check before you trust it

A model's test score only holds for photos like the ones it learned from. On photos from a new site, camera, season or growth stage it can do worse without any warning: our wheat heads model miscounted by about 3 heads on familiar photos and by about 10 on photos from other sites.

So whenever your photos are new in some way, pick 20 or 30 that cover the range, count or score them by hand, and compare with the CSV. If the model is close, carry on. If it's consistently off, those photos are exactly what the next model needs; see [Add Images to a Dataset](add-images-to-a-dataset).

A count that is always a little low can still compare treatments fairly, as long as every plot is counted by the same model. Say so in your methods.

## For your methods

Keep the `.json` with your results. It names the experiment and git commit behind the model, its settings and its test scores. Quote the experiment name and commit in your methods so the exact model can be found again.

## If something goes wrong

The log is in `logs/vision-predict-<job number>.out`. "No trained model in ..." means the path should be a folder under `models/trained/`. If the job sits waiting for a GPU, small sets can also run straight away with `bash scripts/predict.sh ...` in an `interactive` session.
