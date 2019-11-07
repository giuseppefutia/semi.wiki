# Taheriyan2016

The experiment based on Taheriyan2016 research work is conducted using the following material:
* Original paper: http://usc-isi-i2.github.io/papers/taheriyan16-iswc.pdf
* Original data: https://github.com/giuseppefutia/iswc-2016
* Original source code: https://github.com/usc-isi-i2/Web-Karma/tree/master/karma-research/src/main/java/edu/isi/karma/research/modeling

## Data Preparation

For the data preparation, you can run commands available below.

### Ground Truth

To prepare the ground truth from the original data of Taheriyan:

```
node preparation/taheriyan2016/graph_gt.js museum-crm
node preparation/taheriyan2016/graph_gt.js museum-edm
```

For each scenario (museum-crm and museum-edm) such scripts create 3 different categories of semantic models:
* `semantic_models_gt/json_format`: original semantic models from Taheriyan data.
* `semantic_models_gt/graph_format`: original semantic models converted in graph format.
* `semantic_models_gt/jarql_format`: original semantic models converted in JARQL format.

The conversion in the JARQL format is a necessary step to perform the evaluation.

During this process an automatic-generated version of semantic types is produced in the `semantic_types/auto` folder.

The manual-revised version of semantic types is available in the `semantic_types/manual` folder.