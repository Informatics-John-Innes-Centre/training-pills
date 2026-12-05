# Read Model Results

## Understanding a model report, and deciding whether a model is good enough

**Time:** about 20 minutes
**Level:** Beginner. No command line needed.

Every time models are trained and compared, the project writes one page, `nf-results/report.html`. Open it from a drive mapped to the HPC storage, or ask for it by email: it's a single file and works offline. It shows which model came out best, how good it is, and where it goes wrong.

## Test photos

Your photos are split three ways. The model learns from the training photos; the validation photos are used along the way to decide when to stop. The test photos are kept out of all of that, and the scores used to rank the models come from them. Think of the test score as the model's exam result.

## The main number

For counting, the main number is the count error: how many objects the model miscounts per photo, on average. Our flea beetle model is off by 0.7 larvae on photos with about 47. The report also shows whether it tends to count too few or too many.

For classification, the main number is F1, which gives every category equal weight however many photos it has. Accuracy, the share of photos given the right category, is shown too. For scores, the report also shows how often the model is right or one step off; for our pea disease model that is 98%.

## Where it goes wrong

This matters more than the main number. For classification, look at the confusion matrix: each row is the true category and each column the model's answer, so a dark square off the diagonal shows two categories being mixed up. For counting, look at the chart of predicted against true counts: dots below the line are photos the model undercounted.

## Warning signs

From our first four studies:

- Accuracy much higher than F1 means a small category is being ignored. Our pea model has 82% accuracy, but an F1 of only 0.49: it never gives score 1 or score 4, the two rarest.
- One category mostly sent to one wrong answer often means its photos differ in some way other than the biology. Our wheat disease model called 43 of 50 healthy plants yellow rust because of where the photos came from.
- A model that did much better on validation than on test doesn't carry over to new photos. Our wheat heads model was off by 3 heads on validation and 10 on test.
- Models within a few percent of each other are a tie, especially with few test photos. Pick the smaller, faster one.

None of these means the model is useless. Each one tells you what to do next: more photos of a category, photos from a new source, or a hand-checked sample before using it.

## Good enough for what?

There's no fixed pass mark. It depends on what you'll do with the numbers. Two useful comparisons: how often two people agree when scoring the same photos (a model can't do much better than that), and the error of the manual method it would replace. A model that is consistently a little off can still compare treatments fairly; one that fails on a category can't be used for that category.

If you're not sure, bring the report to the drop-in, or ask: which photos were the test set, which ones does it get wrong, and which photos would help most?
