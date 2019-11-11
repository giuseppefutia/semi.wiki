# Taheriyan2016

The experiment based on Taheriyan2016 research work is conducted starting from the following material:
* Original paper: http://usc-isi-i2.github.io/papers/taheriyan16-iswc.pdf
* Original data: https://github.com/giuseppefutia/iswc-2016
* Original source code: https://github.com/usc-isi-i2/Web-Karma/tree/master/karma-research/src/main/java/edu/isi/karma/research/modeling

## Data Preparation

**ATTENTION**: _this step has been already performed, so all data is available in the repository._

For the data preparation, you can run commands available below.

### Automatic Semantic Types

Ground truth from the original data of Taheriyan can be exploited to create an initial (automatic) version of **semantic types**. To create such semantic types, you can run:

```bash
$ node preparation/taheriyan2016/semantic_typing_gt.js museum-crm
$ node preparation/taheriyan2016/semantic_typing_gt.js museum-edm
```

The output of this process is stored in the `semantic_types/auto` folder.

### Source Generation in JSON format
Currently, SeMi is able to process only JSON files, because it adopts the JARQL engine for the searialization of the semantic model. For such reason, CSV and XML files included in Taheriyan data need to be converted in JSON format. To perform this operation you can run:

```bash
$ node preparation/taheriyan2016/source_json_generation.js museum-crm
$ node preparation/taheriyan2016/source_json_generation.js museum-edm
```

### Manual Semantic Types
The automatic-generated semantic types must be modified by hand. Taheriyan data, in fact, include metadata that can be adopted by the Karma parser to compute advanced operations, for instance the URI generation. Conversely, SeMi adopts a different representation of the data to compute this type of operation, without adding new attributes (or column nodes).

```bash
$ node preparation/taheriyan2016/semantic_modeling_gt.js museum-crm
$ node preparation/taheriyan2016/semantic_modeling_gt.js museum-edm
```

For each scenario (museum-crm and museum-edm) such scripts create 3 different categories of semantic models:
* `semantic_models_gt/json`: original semantic models from Taheriyan data.
* `semantic_models_gt/graph`: original semantic models converted in graph format.
* `semantic_models_gt/jarql`: original semantic models converted in JARQL format.

The conversion in the JARQL format is a necessary step to perform the evaluation.

The manual-revised version of semantic types is available in the `semantic_types/updated` folder.

### SeMi Data

#### Data Cleaning
To compare the performance of SeMi against the Taheriyan approach, we need to generate semantic models with SeMi from Taheriyan input sources, that are available in the following folders:

* `data/taheriyan2016/museum-crm/sources/original`
* `data/taheriyan2016/museum-edm/sources/original`

The semantic model generation requires the conversion of original data (CSV, XML, JSON) in JSON format. Such conversion is performed with the following commands:

```bash
$ node preparation/taheriyan2016/json_generation.js museum-crm
$ node preparation/taheriyan2016/json_generation.js museum-edm
```

TODO: AUTO VS MANUAL

The effective generation can be manually performed as in the following example (to understand the meaning of each command you can read: https://github.com/giuseppefutia/semi/blob/master/README.md):

```bash
$ node run/graph.js data/taheriyan2016/museum-crm/semantic_types/updated/s01-cb_st.json data/taheriyan2016/museum-crm/ontology/ontology.ttl rdfs:domain rdfs:range owl:Class data/taheriyan2016/museum-crm/semantic_models/s01-cb
$ node run/steiner_tree.js data/taheriyan2016/museum-crm/semantic_types/updated/s01-cb_st.json data/taheriyan2016/museum-crm/semantic_models/s01-cb_graph.json data/taheriyan2016/museum-crm/semantic_models/s01-cb
$ node run/jarql.js data/taheriyan2016/museum-crm/semantic_types/updated/s01-cb_st.json data/taheriyan2016/museum-crm/semantic_models/s01-cb_steiner.json data/pc/ontology/classes.json data/taheriyan2016/museum-crm/semantic_models/s01-cb
$ ./jarql data/taheriyan2016/museum-crm/sources/json/s01-cb.json data/taheriyan2016/museum-crm/semantic_models/s01-cb.query > data/taheriyan2016/museum-crm/output/s01-cb.ttl
```

### Evaluation Performance