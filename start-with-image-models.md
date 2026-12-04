# AI Image Models at JIC: Start Here

## What an image model can do for your research, and where to go next

**Time:** about 5 minutes
**Level:** No experience needed. This page has no commands.

If your work means looking at a lot of photos and writing down a number or a category for each one, a model can learn to do it from examples you have already labelled. It can count things (wheat heads in a plot, larvae on a leaf) or put images into categories (a disease score from 0 to 4). It does the repetitive part the same way every time; you still check how well it does before relying on it.

## Where this is going

We are building a central image repository for JIC. Everyone will be able to see which datasets exist and who to ask about them, but the images stay with the group that owns them unless that group shares them or makes them public. Models are then built from those datasets. A searchable catalogue is coming; for now, ask Informatics.

## What we have tried so far

We built models from four datasets that groups already had.

- **Pea disease scores.** 1,306 photos scored 0 to 4. The best model is exactly right or one step off on 91% of test photos, but it never gives score 1, which has only 82 examples.
- **Wheat disease.** 10,698 photos of 15 diseases, after removing 2,790 duplicates and 666 photos filed under two diseases. The model gets 79% right, but calls most healthy plants yellow rust: all its yellow rust photos came from one source, and so did the healthy test photos.
- **Wheat heads.** 6,515 field photos. The best model miscounts by about 10 heads per photo (out of about 49) on photos from sites it never saw, against about 3 on photos like its training set.
- **Flea beetle larvae.** 266 images, about 47 larvae each. The best model is off by less than one larva per image.

Two lessons: most of the work is in the data, and a model needs checking on photos from any new site, camera or set-up before you trust it.

## What do you want to do?

- Add your latest photos to an existing dataset: [Add Images to a Dataset](add-images-to-a-dataset)
- Count or score new photos with a model that exists: [Count or Score New Images](count-or-score-new-images)
- Start something new with your own images: [Describe a New Image Dataset](describe-a-new-image-dataset)
- Understand a results report: [Read Model Results](read-model-results)
- Train and compare models yourself (needs HPC experience): [Training Image Models](training-image-models)

You don't need to use the command line for any of the first four. Send your images, or the report, to the person who looks after the project, or to us, and we'll run the commands with you.

## Getting help

Email [informatics@jic.ac.uk](mailto:informatics@jic.ac.uk), or come to the Wednesday 11:00 drop-in at the REC. Bring a few example images and a sentence about what you want to measure.
