CMI-PB challenge is a system immunology competition where bioinformaticians and general practitioners of data science are invited to develop models to predict immune responses (tasks) from multi-source immunological datasets (features). Ideally, these models will use sophisticated methods for integrating multi-source datasets and may also permit the interpretation of the underlying factors. 

## CMI-PB prediction challenge evaluation
All predictions made will be in the form of ranking readouts from the highest response (=rank 1) to the lowest response in the N donors tested (=rank N). We will compare these to experimental readouts using

1. Spearman correlation

2. AUC value for a ROC curve where the top half of observed measurements are considered ‘positive’, and the lower half are considered ‘negative’

This will facilitate constructive discussions between modelers and experimentalists based on transparent metrics. The outcomes of these contests will support or refute our hypotheses that immune responses to PT booster vaccination are predictable. If they are, the successful models will be analyzed to determine how different immune response variables are interlinked. To the best of our knowledge, this would represent the first attempt at a rigorous and comprehensive evaluation of multi-omics prediction tools found on immune responses.


## Tracking the models with a spreadsheet
Ideally, we would like to use a database system but expect ~15 contestants which should be manageable with a comprehensive Google Spreadsheet. [Model Tracker Link](https://docs.google.com/spreadsheets/d/1NjLY2U7x01Sp1iQ56nXf3WX5blttM0m26YAmLmad17M/edit?usp=sharing)