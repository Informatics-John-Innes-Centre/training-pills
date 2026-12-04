# AI Image Models at JIC: Start Here

## What image models can do for your research, and which pill to read next

**Time:** about 10 minutes
**Level:** No experience needed. This page has no commands; the pills it points to have as many as each task needs.

By the end of this page, you will know:

- What kind of questions an image model can answer for you
- What you bring, what you get back, and who does what
- Which pill to read for what you want to do today, whether that is adding five new photos or starting a new project

The main idea to take away:

> **An image model learns to do a task you already do by eye, such as counting wheat heads or scoring disease, from examples you have labelled. It is only as good as those examples, so most of the work, and most of the value, is in the images and what they mean.**

---

## 1. What it is for

If your project involves looking at many photos and writing down a number or a category for each, a model can learn to do that. Two kinds of task are supported:

| Task | The model answers | Examples |
| --- | --- | --- |
| **Counting** | How many of each thing are in this image? | Wheat heads in a field plot, flea beetle larvae at three stages on a leaf |
| **Classification** | Which category or score does this image belong to? | Disease score 0 to 4 for a pea line, which of 15 wheat diseases a leaf shows |

The model does not replace your judgement. It does the repetitive part at scale and the same way every time, and you check how well it does before relying on it.

## 2. Four real examples

These were built at JIC from data that groups already had, to test the whole route from images to a model.

| Study | Images | Task | What we learned |
| --- | --- | --- | --- |
| **Pea disease scores** (Apha) | 1,306 photos, 0 to 4 scores | Classification | Six models compared. The best gets 91% of test photos exactly right or one step off. Score 1 has only 82 example photos, and the model never gives it: more photos of score 1 plants would help most. |
| **Wheat disease** | 10,698 photos, 15 diseases | Classification | The original collection had 2,790 duplicate photos and 666 photos filed under two different diseases. Checking the data before training found them. The best model gets 79% of test photos right, but calls 43 of the 50 healthy test photos yellow rust. Every yellow rust training photo came from one source (all 256 by 256 pixels), and all the healthy test photos appear to come from that same source, so the model partly learned the source instead of the disease. |
| **Wheat heads** | 6,515 field photos, 275,371 heads | Counting | Three models compared. Test photos have about 49 heads each. The best model is off by about 10 heads per photo (20%) and usually counts too few, while on the validation photos it was off by only 3. The test photos come from other sites than the training photos: a model that works in one field needs checking before it is trusted in another. |
| **Flea beetle larvae** | 266 microscope images, 9,757 larvae | Counting, 3 stages | Four models compared. Images have about 47 larvae each, and the best model is off by less than one larva per image (1.4%): about 0.5 for L1, 0.7 for L2 and 0.15 for L3. Larger images did not help. |

Each study has a one-page report: the models compared, how each one trained, where the best one goes wrong, and how to read the scores.

## 3. Who does what

Three roles. One person can hold more than one.

| Role | Who | Does |
| --- | --- | --- |
| **Data contributor** | The scientist who took or scored the images | Provides the images and explains what the labels mean: how scores were given, what to leave out, which photos belong together (same plant, plot or line) |
| **Model builder** | Someone comfortable on the HPC, in your group or in Informatics | Sets up the project, trains and compares models, and keeps every result on record |
| **Group leader** | Whoever decides whether a model is good enough | Reads the report, not the code |

Most problems we met came from the gap between the first two roles: rules that lived in someone's head, duplicates nobody knew about, labels in a format nobody expected. The pills below are written to close that gap.

## 4. What do you want to do?

| I want to... | Read | You need |
| --- | --- | --- |
| Add my latest images to a dataset that already has a model | [Add Images to a Dataset](add-images-to-a-dataset) | A folder of images (and labels, for counting). About 10 minutes. |
| Count or score new images with an existing model | [Count or Score New Images](count-or-score-new-images) | A folder of images. |
| Start a model for a new question or dataset | [Describe a New Image Dataset](describe-a-new-image-dataset) | Your images and an hour to describe them. |
| Understand a results report | [Read Model Results](read-model-results) | The report. |
| Train and compare models myself | [Training Image Models](training-image-models) | HPC experience: the model builder's reference. |

Each pill starts with the one thing to do, and keeps the detail underneath for when you need it.

## 5. What you can expect

**What you bring:** labelled examples. As a rough guide, a few hundred images per category for classification, or a couple of hundred well-labelled images for counting. Fewer can work for easy tasks, and more is needed when categories look alike.

**What you get back:**

- A model, with its test scores on images it never saw during training
- A report you can show your group, explaining where the model is reliable and where it isn't
- A record of exactly which images, settings and code produced it, so a result in a paper can be explained and repeated
- Predictions for your new images, as a spreadsheet

**What it can't do:** a model can't be more consistent than its labels. If two people would score the same photo differently, the model will be unsure there too. The report shows where this happens.

A model also can't be trusted on photos unlike the ones it learned from: a new site, camera, microscope or lighting set-up. Both wheat studies above show this. When you add images, add some of every category from every source, and test on photos from the new source before relying on it.

## 6. Getting help

Email [informatics@jic.ac.uk](mailto:informatics@jic.ac.uk), or come to the Wednesday 11:00 drop-in at the REC. Bring a few example images and a sentence about what you want to measure.
