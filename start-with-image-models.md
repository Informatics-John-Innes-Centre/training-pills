# Start Here: Image Datasets at JIC

## A central repository for annotated images: data first, models second

**Time:** about 5 minutes
**Level:** No experience needed. This page has no commands.

Image models keep getting better, but a model is only as good as the images it learns from, and images are only as good as what is known about them. At JIC, that is where the problems are:

- **Little is written down.** Image collections sit in group folders, on external disks and on instruments, often in a single copy, with the rules behind the labels in someone's head.
- **Labels are missing or kept apart.** Many images have never been labelled, and many scores live in Excel sheets, separate from the photos.
- **Nothing is traceable.** There is no record of who labelled what, or when, or what changed since.

The repository fixes these. Each dataset is in one place, `/jic/research-projects/image-datasets`, which everyone at JIC can see, use and add to. Each has a short description of what its labels mean and who owns it. Every addition or change is a new version, recorded with who made it and why. Models come second: each one records exactly which version of a dataset it learned from, so its results can be traced and repeated.

The data doesn't depend on any one tool. A dataset is a plain folder of images with text files beside it. Git and DVC keep the history, and if a better tool comes along, the data moves with no loss.

The repository is at the proof-of-concept stage. Adding images to a dataset takes one command on the HPC, and a ten-minute practice run shows how ([Add or Remove Images](add-images-to-a-dataset)). For a new dataset, talk to Informatics first.

## How a dataset gets in

![Four steps: describe it: what the labels mean and who owns them. Check it: broken photos, duplicates and clashing labels are fixed. Store it: each change becomes a new version. Share it: everyone at JIC can use it and add to it.](images/start-with-image-models/how-a-dataset-gets-in.svg)

## Current datasets

We tried this with four datasets that groups already had, and trained a model on each.

- **Pea disease scores.** 1,306 photos of 85 lines, scored 0 to 4. The scoring rules (controls count as 0, missing scores left out) were only in the contributor's head until we wrote them down. The model gets 98% of photos right or one step off, but never gives the two rarest scores, 1 (82 photos) and 4 (62 photos): the dataset needs more of those plants.
- **Wheat disease.** 10,698 photos of 15 diseases and pests. Of the 14,154 we started with, 2,790 were duplicates and 666 were filed under two diseases. The model names 79% correctly, but calls most healthy plants yellow rust, because all the yellow rust photos came from one collection. A dataset should record where each photo came from.
- **Wheat heads.** 6,515 field photos with 275,371 heads marked. The model is off by about 10 heads in 49 on photos from other sites, against 3 on photos like its training set. Adding labelled photos from new sites is what improves it.
- **Flea beetle larvae.** 266 images with 9,757 larvae marked at three stages. The labels needed converting and the stage order working out. The model is off by less than one larva in 47.

The lesson from all four: most of the work is in the data, and a good, versioned dataset outlasts any one model.

## Why it's worth the effort

Labelling and describing images takes time now. In return, it gives you models that take over repetitive scoring and counting, data you and others can analyse again, and a shared reference that makes scoring by eye more consistent. You are the first to benefit: less time on repetitive phenotyping, more on research. The [Image Datasets page](https://informatics.jic.ac.uk/ai-image-models/) has the model report for each.

## Your own photos: who sees them

There are three ways to start, depending on who should see the photos.

- **Everyone at JIC.** The photos become a dataset in the central repository, where others can use them and add to them. We train and compare the first models and send you the report. Start with [Describe a New Image Dataset](describe-a-new-image-dataset).
- **Only you and Informatics, for now.** For unpublished data. We work with you on the photos and the models, and once the results are published the photos can go into the repository with their history. Email us to start.
- **Only you.** You train the models yourself with the training template on the HPC. This needs some command-line experience: see [Training Image Models](training-image-models).

Only photos that can be shared within JIC go in the repository.

## What do you want to do?

- Look at the datasets, their history, or use one: [Find and Use a Dataset](find-and-use-a-dataset)
- Label your photos, by category or by marking objects: [Label Your Images](label-your-images)
- Bring a new set of labelled images: [Describe a New Image Dataset](describe-a-new-image-dataset)
- Add photos to a dataset, or take some out: [Add or Remove Images](add-images-to-a-dataset)
- Count or score new photos with an existing model: [Count or Score New Images](count-or-score-new-images)
- Understand a model report: [Read Model Results](read-model-results)
- Train and compare models yourself (needs HPC experience): [Training Image Models](training-image-models)

You don't need the command line to label photos, describe a dataset or read a report. Send your images or questions to us and we'll go through it with you.

## Getting help

Email [informatics@jic.ac.uk](mailto:informatics@jic.ac.uk), or come to the Wednesday 11:00 drop-in at the REC. Bring a few example images and a sentence about what you want to measure.
