# Image Datasets and Models at JIC: Start Here

## A central repository for annotated images, and the models built from it

**Time:** about 5 minutes
**Level:** No experience needed. This page has no commands.

Many groups at JIC hold collections of labelled images: disease scores, counts, growth stages. Today they sit in separate folders, often in a single copy, with the rules behind the labels in someone's head. We are bringing them into one repository, where each dataset has its labels, a short description and a full history of every change.

The aim is a long-term collection of curated phenotyping data: images whose labels have been checked and explained by the people who scored them. Each dataset that goes in can train models that take over repetitive scoring and counting, and gives a shared reference that makes manual phenotyping more consistent where it is still done by eye.

Everyone at JIC can see the datasets, use them and add images to them, so the repository is for images that can be shared within JIC. Each dataset names its owner and who to ask about it. Models are trained from these datasets and can then count or score new images for you; each model records exactly which version of the images it learned from.

The repository is at the proof-of-concept stage. Adding images to a dataset takes one command on the HPC, and a ten-minute practice run shows how ([Add Images to a Dataset](add-images-to-a-dataset)). For a new dataset, talk to Informatics first.

## How a dataset gets in

1. **Describe it.** What the images show, what each label means, who owns them, which photos belong together.
2. **Check it.** Unreadable files, duplicates and photos with two different labels are found and resolved first.
3. **Store it.** The dataset gets its first version. New images later become new versions, so earlier results stay explainable.
4. **Share it.** Everyone at JIC can find it, build on it and add their own images as new versions.

## Current datasets

We tried this with four datasets that groups already had, and trained a model on each.

- **Pea disease scores.** 1,306 photos of 85 lines, scored 0 to 4. The scoring rules (controls count as 0, missing scores left out) were only in the contributor's head until we wrote them down. The model gets 98% of photos right or one step off, but never gives the two rarest scores, 1 (82 photos) and 4 (62 photos): the dataset needs more of those plants.
- **Wheat disease.** 10,698 photos of 15 diseases and pests. Of the 14,154 we started with, 2,790 were duplicates and 666 were filed under two diseases. The model names 79% correctly, but calls most healthy plants yellow rust, because all the yellow rust photos came from one collection. A dataset should record where each photo came from.
- **Wheat heads.** 6,515 field photos with 275,371 heads marked. The model is off by about 10 heads in 49 on photos from other sites, against 3 on photos like its training set. Adding labelled photos from new sites is what improves it.
- **Flea beetle larvae.** 266 images with 9,757 larvae marked at three stages. The labels needed converting and the stage order working out. The model is off by less than one larva in 47.

The lesson from all four: most of the work is in the data, and a good, versioned dataset outlasts any one model. The [Image Datasets page](https://informatics.jic.ac.uk/ai-image-models/) has the model report for each.

## What do you want to do?

- Bring a new set of labelled images: [Describe a New Image Dataset](describe-a-new-image-dataset)
- Add your latest photos to a dataset: [Add Images to a Dataset](add-images-to-a-dataset)
- Count or score new photos with an existing model: [Count or Score New Images](count-or-score-new-images)
- Understand a model report: [Read Model Results](read-model-results)
- Train and compare models yourself (needs HPC experience): [Training Image Models](training-image-models)

You don't need the command line for any of the first four. Send your images or questions to us and we'll go through it with you.

## Getting help

Email [informatics@jic.ac.uk](mailto:informatics@jic.ac.uk), or come to the Wednesday 11:00 drop-in at the REC. Bring a few example images and a sentence about what you want to measure.
