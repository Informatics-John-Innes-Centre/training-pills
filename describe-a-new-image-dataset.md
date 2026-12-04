# Describe a New Image Dataset

## What to write down before a model is built from your images

**Time:** about an hour, mostly thinking about your own data
**Level:** Beginner. No command line needed.

Before any training, we need a short description of your images from the person who knows them. In our first four studies, training worked first time; what took the time was everything nobody had written down. Untreated controls had no score but should have counted as 0. A downloaded collection was one fifth duplicates. One disease came entirely from a single photo source, and the model learned the source instead of the disease. Each of these would have been one line in a description.

## The dataset card

Copy this into a file called `DATASET.md`, save it next to your images, and fill it in. Short answers are fine, and "don't know" is a useful answer.

```markdown
# <short name for the dataset>

What should a model do with these images? (score, name, count ...)
Where are the images, and roughly how many?
How were they taken? (camera or microscope, field or glasshouse, dates)
Did they come from more than one site, camera, person or year? Which from which?
What do the labels mean? Is there a scoring guide?
Where are the labels? (folder names, a spreadsheet, an annotation tool)
Any special cases? (controls, NA, damaged samples, photos to leave out)
Are there several photos of the same plant, plot or line? How can we tell from the name?
Which photos would make a fair test of the model?
Who owns the images? Can everyone at JIC see them?
Who should we ask when something is unclear?
```

Send the card and the folder's path to Informatics, or to whoever builds models in your group.

## Three things worth getting right

Keep photos of the same plant together. If one plant's photos end up in both training and test, the test is partly a repeat and the score looks better than it is. Give related photos a shared part in their names, like `JI0281-Ae1.jpg` and `JI0281-Ae2.jpg`, and say which part it is.

Mix your sources. If every photo of one category comes from one camera or site, the model can learn the camera. Where you can, have every category from every source; where you can't, say so on the card.

Think about the test now. The best test looks like the photos you'll use the model on later, ideally including a site or year it never learned from.

As a rough guide, a few hundred photos per category is enough for classification, and a couple of hundred well-labelled images for counting. The smallest category matters most.

## What happens next

The images are checked for unreadable files, duplicates and photos with two different labels, and you decide what to do about anything found. The checked images become the first version of the dataset, kept with your group's access. Several models are then trained and compared, and you get a one-page report to read with [Read Model Results](read-model-results).
