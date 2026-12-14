# Find and Use a Dataset

## Looking at the datasets, their history, and getting a copy to work with

**Time:** about 10 minutes
**Level:** Beginner. The web page needs nothing; the rest needs an HPC account.

## On the web

The [Image Datasets page](https://informatics.jic.ac.uk/ai-image-models/) lists every dataset. Each has its own page with its description (what the labels mean, who owns it, who to ask), its numbers and its history: every version, who made it and why.

## On the HPC

From an `interactive` session:

```bash
module load image-datasets
imgds list                       # every dataset, with what is in it
imgds show pea-disease-scores    # its description, numbers and history
```

To look at the photos themselves, open the dataset's `images` folder: `/jic/research-projects/image-datasets/<dataset>/images` on the HPC, or `\\jic-hpc-data\Research-Projects\image-datasets\<dataset>\images` from Windows. Look, but don't change anything there by hand: use `imgds add` and `imgds remove`, so every change is checked and recorded.

## Get a copy to work with

To analyse the photos, copy them out rather than working in the dataset:

```bash
module load image-datasets
dvc get /jic/research-projects/image-datasets/pea-disease-scores images -o ~/pea-photos
```

For an earlier version, give its commit from the history (`imgds show` lists them):

```bash
dvc get /jic/research-projects/image-datasets/pea-disease-scores images --rev 18bd7eb -o ~/pea-photos-v1
```

## Use it for a model

A model project doesn't copy the photos: it links to one version of the dataset and records which. `dvc update` later brings in the newest version, when you choose. The steps are in *Your images* in [Training Image Models](training-image-models), or ask Informatics to train and compare models for you.

## In a paper

Give the dataset's name and the commit of the version you used, for example "pea-disease-scores, version 18bd7eb". Anyone at JIC can then get exactly the same photos.

## Changing a dataset

Adding or removing photos: [Add or Remove Images](add-images-to-a-dataset). Something wrong in the description or the labels: tell the dataset's contact, shown on its page.
