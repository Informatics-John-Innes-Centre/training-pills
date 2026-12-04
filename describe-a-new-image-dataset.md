# Describe a New Image Dataset

## Starting a model for a new question: what to write down before any training

**Time:** about an hour, mostly thinking about your own data
**Level:** Beginner. No command line needed; the [AI Image Models: Start Here](start-with-image-models) page explains the bigger picture.

By the end of this pill, you will be able to:

- Fill in a one-page dataset card that tells a model builder everything they need
- Spot the problems in your own images that cost the most time later: duplicates, mixed sources, photos that belong together
- Decide which images should be kept back as a fair test

The main idea to take away:

> **Most of the work in a model is in the data, and most data problems are things the person who took the photos already knows. Write them down first.**

---

## 1. Why a dataset card

In the four example studies on the [start page](start-with-image-models), training itself worked first time. What took the time was the back-and-forth before it:

- **Pea disease scores.** Untreated controls had no score in the spreadsheet. They should count as 0, but only the contributor knew that.
- **Wheat disease.** A fifth of the downloaded collection (2,790 photos) was duplicates, and 666 photos were filed under two different diseases.
- **Flea beetle.** The labels were outlines rather than boxes, and the stage order (L1, L3, L2) had to be worked out from the files.
- **Wheat disease, again.** One disease came from a single photo source. The model learned the source instead of the disease.

Each of these is one line on a dataset card. Written down at the start, they cost minutes. Found later, they cost days, or a model that looks good and isn't.

## 2. The dataset card

Copy this into a text file called `DATASET.md`, save it next to your images, and fill it in. Short answers are fine; "don't know" is a useful answer too.

```markdown
# Dataset card: <short name>

## The question
What should the model do? (score 0-4 / name the disease / count heads / ...)
What will you do with its answers? (compare treatments, screen lines, ...)

## The images
Where are they? (path on the HPC storage)
How many, roughly, and in how many folders?
What do they show, and how were they taken? (camera or microscope, field or
glasshouse, distance, lighting, dates)
Did they come from more than one source (sites, cameras, people, years)?
Which images came from which?

## The labels
What are the categories, or what is counted?
Where are the labels? (folder names, a spreadsheet, files from an
annotation tool such as CVAT or Roboflow)
For scores: what does each score mean? Is there a written scoring guide?
Who labelled them? Would two people agree on most images?
Are there images with no label, or a label of "NA"? What should happen to them?
Special cases: controls, blanks, damaged samples, images to leave out.

## Photos that belong together
Are there several photos of the same plant, plot, line or sample?
How can we tell from the file name? (e.g. JI0281-Ae1.jpg and JI0281-Ae2.jpg
are the same line)

## A fair test
Is there a set of images the model should never learn from, to test it
honestly? (e.g. a different site or year, the way you will use it)

## Ownership
Who owns the images, and can they be shared within JIC?
Who should we ask when something is unclear?
```

Send the card and the folder path to the model builder, or to Informatics if your group doesn't have one ([Getting help](start-with-image-models)).

## 3. How much data, and how to organise it

**How many images.** As a rough guide: a few hundred per category for classification, or a couple of hundred well-labelled images for counting. Fewer can work when the categories look clearly different. The smallest category matters most: in the pea disease study, score 1 had 82 photos and the model never learned to give it.

**Folders for classification.** One folder per category is all the model needs:

```text
my_dataset/
  score_0/  *.jpg
  score_1/  *.jpg
  ...
```

If you score in a spreadsheet instead, that's fine: say so on the card, and the model builder sorts the photos into folders.

**Counting.** Each image needs a label file from an annotation tool, marking every object. An object left unmarked teaches the model that it isn't there. Export in YOLO format if the tool offers it, and say on the card which tool you used.

## 4. Three things to get right

**Keep photos of the same plant together.** If three photos of one plant end up split between training and test, the model is tested partly on photos it has effectively seen, and the score looks better than it is. Give related photos a shared part in their file names (line, plant or plot number) and say on the card which part it is. The project keeps every group in one set.

**Mix your sources across categories.** If all photos of one disease come from one camera or site, the model can learn the camera instead of the disease. Where you can, have every category from every source. Where you can't, say so on the card, so the test can check for it.

**Decide on the test images now.** The test images are the model's exam. They should look like the images you'll use the model on: if you'll run it on next year's field photos, the best test is some of this year's field photos from a site it didn't learn from. In the wheat heads study, a model that was off by 3 heads on photos like its training set was off by 10 on photos from other sites. Only a test like that tells you.

## 5. What happens next

1. The model builder reads the card and asks about anything unclear.
2. The images are copied into a project and checked: unreadable files, duplicates, photos with two different labels, label files that don't match. You get the list of problems back to decide on, before any GPU time is spent.
3. The checked images become version 1 of the dataset. Every model trained from now on records which version it learned from.
4. Several models are trained and compared. You get a one-page report: the [Read Model Results](read-model-results) pill explains it.
5. Later photos go in with the [Add Images to a Dataset](add-images-to-a-dataset) pill, and the model is used with the [Count or Score New Images](count-or-score-new-images) pill.

## 6. Your checklist

| Before you send it | Done |
| --- | --- |
| `DATASET.md` filled in and saved next to the images | [ ] |
| Every category has as many images as you can give it, the smallest especially | [ ] |
| Related photos share a part of their file name, and the card says which | [ ] |
| The card lists every source (site, camera, year), and which images came from which | [ ] |
| Images with no label or "NA" are either removed or explained | [ ] |
| You know which images would make a fair test | [ ] |

## Practice exercise

- [ ] Fill in the card for a set of images you already have, even if you don't plan a model yet
- [ ] Ask a colleague to label 20 of the images without seeing your labels, and count how often you agree. That agreement is about the best any model can do on your data
