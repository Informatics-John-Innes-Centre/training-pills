# Image Datasets and Models at JIC: Start Here

## A central repository for annotated images, and the models built from it

**Time:** about 5 minutes
**Level:** No experience needed. This page has no commands.

Many groups at JIC hold collections of labelled images: disease scores, counts, growth stages. Today they sit in separate folders, often in a single copy, with the rules behind the labels in someone's head. We are bringing them into one repository, where each dataset has its labels, a short description and a full history of every change.

The aim is a long-term collection of curated phenotyping data: images whose labels have been checked and explained by the people who scored them. Each dataset that goes in can train models that take over repetitive scoring and counting, and gives a shared reference that makes manual phenotyping more consistent where it is still done by eye.

Everyone at JIC can see the datasets, use them and add images to them, so the repository is for images that can be shared within JIC. Each dataset names its owner and who to ask about it. Models are trained from these datasets and can then count or score new images for you; each model records exactly which version of the images it learned from.

The repository is at the proof-of-concept stage. Adding images to a dataset takes one command on the HPC, and a ten-minute practice run shows how ([Add Images to a Dataset](add-images-to-a-dataset)). For a new dataset, talk to Informatics first.

## How a dataset gets in

![Four steps: describe it: what the labels mean and who owns them. Check it: broken photos, duplicates and clashing labels are fixed. Store it: each change becomes a new version. Share it: everyone at JIC can use it and add to it.](images/start-with-image-models/how-a-dataset-gets-in.svg)

## Current datasets

We tried this with four datasets that groups already had, and trained a model on each.

- **Pea disease scores.** 1,306 photos of 85 lines, scored 0 to 4. The scoring rules (controls count as 0, missing scores left out) were only in the contributor's head until we wrote them down. The model gets 98% of photos right or one step off, but never gives the two rarest scores, 1 (82 photos) and 4 (62 photos): the dataset needs more of those plants.
- **Wheat disease.** 10,698 photos of 15 diseases and pests. Of the 14,154 we started with, 2,790 were duplicates and 666 were filed under two diseases. The model names 79% correctly, but calls most healthy plants yellow rust, because all the yellow rust photos came from one collection. A dataset should record where each photo came from.
- **Wheat heads.** 6,515 field photos with 275,371 heads marked. The model is off by about 10 heads in 49 on photos from other sites, against 3 on photos like its training set. Adding labelled photos from new sites is what improves it.
- **Flea beetle larvae.** 266 images with 9,757 larvae marked at three stages. The labels needed converting and the stage order working out. The model is off by less than one larva in 47.

The lesson from all four: most of the work is in the data, and a good, versioned dataset outlasts any one model. The [Image Datasets page](https://informatics.jic.ac.uk/ai-image-models/) has the model report for each.

## Your own photos: who sees them

There are three ways to start, depending on who should see the photos.

- **Everyone at JIC.** The photos become a dataset in the central repository, where others can use them and add to them. We train and compare the first models and send you the report. Start with [Describe a New Image Dataset](describe-a-new-image-dataset).
- **Only you and Informatics, for now.** For unpublished data. We work with you on the photos and the models, and once the results are published the photos can go into the repository with their history. Email us to start.
- **Only you.** You train the models yourself with the training template on the HPC. This needs some command-line experience: see [Training Image Models](training-image-models).

Only photos that can be shared within JIC go in the repository.

## What do you want to do?

- Bring a new set of labelled images: [Describe a New Image Dataset](describe-a-new-image-dataset)
- Add your latest photos to a dataset: [Add Images to a Dataset](add-images-to-a-dataset)
- Count or score new photos with an existing model: [Count or Score New Images](count-or-score-new-images)
- Understand a model report: [Read Model Results](read-model-results)
- Train and compare models yourself (needs HPC experience): [Training Image Models](training-image-models)

You don't need the command line for any of the first four. Send your images or questions to us and we'll go through it with you.

## Getting help

Email [informatics@jic.ac.uk](mailto:informatics@jic.ac.uk), or come to the Wednesday 11:00 drop-in at the REC. Bring a few example images and a sentence about what you want to measure.
