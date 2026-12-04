# Describe a New Image Dataset

## What to write down before a model is built from your images

**Time:** about an hour, mostly thinking about your own data
**Level:** Beginner. No command line needed.

Before any training, we need a short description of your images from the person who knows them. In our first four studies, training worked first time; what took the time was everything nobody had written down. Untreated controls had no score but should have counted as 0. A downloaded collection was one fifth duplicates. One disease came entirely from a single photo source, and the model learned the source instead of the disease. Each of these would have been one line in a description.

The description is a file called `DATASET.md` that lives with the images. Its top part is a short form whose answers appear on the [dataset's page](https://informatics.jic.ac.uk/ai-image-models/); below that are a few questions in plain words.

## Pick a template

There are three, one for each kind of labelling:

| Template | For photos that are | Example |
|---|---|---|
| `scoring` | given a score on a scale | pea leaves scored 0 to 4 for disease |
| `counting` | marked with boxes around each object | wheat ears in plot photos |
| `categories` | sorted into named groups | types of leaf damage, growth stages |

Download the one you need from [the templates on GitLab](https://git.nbi.ac.uk/image-datasets/tools/-/tree/main/templates), or, on the HPC, print it with your own score or category names already in:

```bash
module load image-datasets
imgds template scoring --classes score_0,score_1,score_2,score_3,score_4 > DATASET.md
```

Save it as `DATASET.md` in the folder with your images.

## Fill it in

All three templates share the same first fields: what the photos show, who owns them and who to ask, the species and lines, the trait, where and when the photos were taken, the camera or microscope, and who did the labelling. Then each template asks what only it needs:

- **scoring:** what each score means, where the written scoring guide is, and any controls.
- **counting:** what each kind of object is, what counts as one, whether objects cut by the edge of the photo were marked, and the annotation tool.
- **categories:** what each category means, and the growth stage of the plants if it matters.

Leave a field empty if you don't know; a wrong answer is worse than none. For the trait you can add a [Crop Ontology](https://cropontology.org) ID if one clearly matches what you measured, but don't guess one.

Then answer the questions underneath in your own words. "Don't know" is a fine answer, and questions you leave unanswered are left off the page.

## An example: the pea disease scores

This is the start of the card for the pea dataset that is already in the repository, filled in with what we know so far:

```yaml
title: Pea disease scores
summary: Pea plants from 85 lines, each photo scored 0 to 4 for disease
species: Pisum sativum
trait: disease score, 0 (none) to 4
template: scoring
scale:
  score_0: "no disease; untreated controls also count as 0"
  score_1: ""
  score_2: ""
  score_3: ""
  score_4: ""
```

And one of the questions underneath:

```markdown
Which photos were left out, and why? (no score, NA, damaged, controls)

Photos with no score were left out. Untreated controls were kept and scored 0.

Which photos belong together (same plant, plot or line), and how can you tell from the file name?

Photos of the same line share the first part of the name, before the dash:
JI0015-Ae1.jpg and JI0015-Ae2.jpg are both line JI0015.
```

The empty meanings for scores 1 to 4 are honest: nobody has written them down yet. The owner fills them in, and they appear on the page as soon as they do.

## Three things worth getting right

Keep photos of the same plant together. If one plant's photos end up in both training and test, the test is partly a repeat and the score looks better than it is. Give related photos a shared part in their names, like `JI0281-Ae1.jpg` and `JI0281-Ae2.jpg`, and say which part it is.

Mix your sources. If every photo of one category comes from one camera or site, the model can learn the camera. Where you can, have every category from every source; where you can't, say so on the card.

Think about the test now. The best test looks like the photos you'll use the model on later, ideally including a site or year it never learned from.

As a rough guide, a few hundred photos per category is enough for classification, and a couple of hundred well-labelled images for counting. The smallest category matters most.

## What happens next

Send the folder's path to Informatics, or start the dataset yourself on the HPC:

```bash
module load image-datasets
imgds new pea-disease-scores /jic/scratch/groups/your-group/pea-photos --task classify --group-pattern '^([^-]+)-'
```

The `DATASET.md` in the folder becomes the dataset's description; without one, `imgds new` starts it from the right template. The images are checked for unreadable files, duplicates and photos with two different labels, and become the first version of the dataset, which everyone at JIC can see and add to. Several models are then trained and compared, and you get a one-page report to read with [Read Model Results](read-model-results).

To change the description later, edit `DATASET.md` in the dataset's folder and record it with `git commit -am "Describe the dataset"` there. The page updates within 15 minutes.
