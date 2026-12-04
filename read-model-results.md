# Read Model Results

## Understanding a model report, and deciding whether a model is good enough

**Time:** about 30 minutes
**Level:** Beginner. No command line needed; the [AI Image Models: Start Here](start-with-image-models) page explains the bigger picture.

By the end of this pill, you will be able to:

- Find your way around the one-page report written for every comparison of models
- Read the main scores for counting and for classification
- Recognise the warning signs that a model looks better than it is

The main idea to take away:

> **One number never tells you whether a model is good. Look at where it goes wrong, and ask whether that matters for what you want to do with it.**

---

## 1. Opening the report

Every comparison of models (a "sweep") writes one file, `nf-results/report.html`, in the project folder. Double-click it on a drive mapped to the HPC storage (the [Training Image Models](training-image-models) pill explains the mapping), or ask the model builder to email it: it is a single file and works offline.

## 2. What is in it, top to bottom

| Section | What it tells you |
| --- | --- |
| **Tiles at the top** | The best model and its main score, how many models were compared and what differed between them, how many test images, and which version of the dataset was used |
| **Ranking** | Every model, best first, on the main score. The table also shows the other scores and the training time |
| **How each one trained** | One small chart per model: its score on the validation images after each round of training. The dashed line marks the round that was kept |
| **The best experiment** | Where the best model goes right and wrong, in detail (Section 4) |
| **How to read the scores** | A short reminder of what each score means |
| **Where these results come from** | The code version, settings and dataset behind every model, so a result can be found and repeated later |

**Validation and test images.** Your images are split into three sets. The model learns from the *training* images. The *validation* images are used while training, to decide when to stop and which settings to keep. The *test* images play no part in any of that; every score in the ranking is measured on them. Treat the test score as the model's exam result.

## 3. The main scores

**Counting**

| Score | Meaning | Example (flea beetle, best model) |
| --- | --- | --- |
| Count error (MAE) | The average number of objects miscounted per image. Lower is better | 0.67 larvae per image |
| Relative error | The same, as a % of the true count | 1.4% |
| Bias | The direction: negative means it undercounts, positive overcounts | -0.2, almost none |
| R² | How closely predicted counts follow the true ones; 1 is perfect | 0.9995 |
| mAP50 | How well the boxes match the marked objects. It can be high while counting is poor, and the other way round | 0.98 |

**Classification**

| Score | Meaning | Example (pea disease, best model) |
| --- | --- | --- |
| F1 (macro) | The main score: how well each category is found, averaged so that every category counts the same however many images it has | 0.44 |
| Accuracy | The share of test images given the right category | 71% |
| Within one step | For scores only: the share exactly right or one step off | 91% |
| Steps off | For scores only: how many steps a prediction is off by, on average | 0.4 |
| Recall per category | For each category, the share of its test images the model got right | score 1: 0% |

## 4. Where the best model goes wrong

**Classification: the confusion matrix.** Each row is the true category, each column the model's answer. A good model has dark squares along the diagonal. Read it row by row: a row with a dark square off the diagonal is a category the model mixes up with another one. Next to it, the recall chart shows the same per category as one bar each.

**Counting: predicted against true count.** One dot per test image. Dots on the diagonal line are counted exactly; dots below it are undercounted. Look for a pattern: if the crowded images fall below the line, the model misses objects where they overlap.

**Counting: count error against confidence threshold.** The model gives every object a confidence; the threshold decides which ones are counted. This chart shows how the count error changes with the threshold. The threshold is chosen on the validation images, so the test score stays honest.

## 5. Warning signs

These are all from our four example studies. Each one was visible in the report.

| What you see | What it means | Example |
| --- | --- | --- |
| Accuracy much higher than F1 | A small category is mostly ignored, and the large ones carry the accuracy | Pea disease: 71% accuracy, F1 0.44. Score 1 (82 photos) is never given |
| A recall bar near zero, or a confusion row sent to one wrong column | The model can't tell that category apart. Check whether its photos differ in source, camera or size | Wheat disease: 43 of 50 healthy photos called yellow rust, because the photos came from a source the model only knew from yellow rust |
| Validation score in the training charts much better than the test score | The test images differ from the training images, and the model doesn't carry over | Wheat heads: off by 3 heads on validation, 10 on test. Wheat disease: 92% on validation, 79% on test |
| Bias far from zero | Every image is miscounted in the same direction | Wheat heads: about 6 heads too few per photo |
| The training chart still rising at the last round | More training might help | Wheat disease: the best round was the last of 30 |
| Models within a few % of each other | With a small test set, that's a tie. Prefer the smaller, faster model | Flea beetle: 27 test images, the top two models 0.2 larvae apart |

None of these means the model is useless. Each one tells you what to do next: more photos of a category, photos from a new source, a check on a labelled sample, or a longer training run.

## 6. Is it good enough?

That depends on what you'll do with the answers, not on a fixed number. Some questions to ask:

- **How well do people agree?** If two people give the same score to 80% of photos, a model at 75% is close to the limit of what the labels allow. Score 20 photos twice, blind, to find out.
- **Is the error random or systematic?** A model that always counts 5% low can still compare treatments fairly, as long as all plots are counted by the same model. One that fails on one category can't be used for that category.
- **Are your new images like the test images?** If not, check a labelled sample first ([Count or Score New Images](count-or-score-new-images), Section 4).
- **What is the alternative?** Compare the model's error with the time it saves and with the error of the manual method it replaces.

## 7. Questions to bring to the model builder

- Which images were the test set, and do they look like the images I'll use the model on?
- Which categories or images does the best model get wrong, and can I see some of them?
- Would more images help, and which ones?
- Which experiment and commit should I quote in my methods?

## Practice exercise

- [ ] Open a report and find the best model, the number of test images and the dataset version in the tiles
- [ ] In the confusion matrix or the predicted-against-true chart, find the worst category or image, and say in one sentence why the model might struggle with it
- [ ] Compare the last point of the best model's training chart with its test score. Are they close?
