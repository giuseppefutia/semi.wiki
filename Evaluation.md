This page reports all details to perform the experiments, in order to evaluate SeMi against different approaches for the semantic model generation.

# Software X
The results presented in the manuscript submitted to the [Software X Journal](https://www.journals.elsevier.com/softwarex) (currently "Under Review") are obtained performing the experiment described in this section.

Evaluation data are currently available in the Semi [repository](https://github.com/giuseppefutia/semi), however you can run the scripts reported in section entitled "[Data Preparation](https://github.com/giuseppefutia/semi/wiki/Evaluation#data-preparation-taheryan-2016-datasets)", in order to create all the data from scratch.

Let's see in details which data are involved in the semantic models generation performed with SeMi. The starting [directory](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04) is `semi/data/taheriyan/task_04/`. This directory comprises the following folders (in alphabetical order):
* [background](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/background): it stores the background linked data related to each target source; 
* [learning_datasets](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/learning_datasets): it stores the splitted version of background linked data (training, validation, and test data set) and includes the output of the best model resulting from the training process:
    * entity embeddings;
    * object property embeddings;
    * scores of the reconstructed facts included in the test dataset; 
* [ontology](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/ontology): it stores the ontology and a list of the related classes;
* [refined_semantic_models](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/refined_semantic_models): it includes the semantic models obtained exploiting embeddings produced by the training process;
* [semantic_models](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/semantic_models): it includes the plausible and the initial semantic models obtained before the the training process;
* [semantic_types](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/semantic_types): it includes the semantic types, already available for the experiment;
* [sources](https://github.com/giuseppefutia/semi/tree/master/data/taheriyan2016/task_04/sources): it includes the target sources.

## Data Preparation (Taheryan 2016 Datasets)

> **WARNING**: _this step has been already performed, so all data is available in the repository._

For the data preparation, you can follow the instructions available below.

### Source Generation in JSON format
Currently, SeMi is able to process only JSON files, because it adopts the JARQL engine for the serialization of the semantic model. For such reason, CSV and XML files included in Taheriyan data need to be converted in JSON format. To perform this operation you can run:

```bash
$ node preparation/taheriyan2016/convert_source_in_json.js task_01
$ node preparation/taheriyan2016/convert_source_in_json.js task_02
$ node preparation/taheriyan2016/convert_source_in_json.js task_03
$ node preparation/taheriyan2016/convert_source_in_json.js task_04
```

The output of this step is stored in the `data/taheriyan2016/{task}/sources/original_json` folder.

### Automatic Semantic Types
Ground truth from the original data of Taheriyan can be exploited to automatically create an initial version of **semantic types**. To create such semantic types, you can run:

```bash
$ node preparation/taheriyan2016/create_gt_st.js task_01
$ node preparation/taheriyan2016/create_gt_st.js task_02
$ node preparation/taheriyan2016/create_gt_st.js task_03
$ node preparation/taheriyan2016/create_gt_st.js task_04
```

The output of this step is stored in the `data/taheriyan2016/{task}/semantic_types/auto` folder.

### Cleaning and Enriching

#### Input Sources Analysis
The semantic type extraction from ground truth data shows that some attributes or _columnNodes_, as defined by Taheriyan, are added to the semantic types to trigger specific parsing operations. 

For instance, if an attribute of the source is called "artist" and we want to generate a URI from this field, a new node called "artistURI" is added among the semantic type nodes. As a consequence, to maintain the coherence between semantic types and source attributes, we need to enrich the source data with an attribute corresponding to the "artistURI" semantic type.

Other issues are related to the conversion step in JSON format. In particular, in the case of the conversion from XML files, redundant fields are added in the JSON file.

#### Semantic Types Analysis
As reported in the previous section, special keywords have been introduced within semantic types to trigger specific parsing operations. For instance, the keyword `value` has been injected by Taheriyan within the JSON file to enable the parsing of an array of objects.

For this reason, [semantic types generated automatically](https://github.com/giuseppefutia/semi/wiki/Evaluation#automatic-semantic-types) require minor updates.

#### Scripts for Cleaning
To address both these issues, we perform some changes in order to prepare and clean data for SeMi ingestion and processing. To run the script, you can execute:

```bash
$ node preparation/taheriyan2016/clean.js task_01
$ node preparation/taheriyan2016/clean.js task_02
$ node preparation/taheriyan2016/clean.js task_03
$ node preparation/taheriyan2016/clean.js task_04
```

Updated sources are available in the `data/taheriyan2016/{task}/sources/update_json` folder.
Updated semantic types are available in the `data/taheriyan2016/{task}/semantic_types/updated` folder.

> **WARNING**: the generated JSON file `s21-s-met.json` is broken, so it is removed from the evaluation. As a consequence, the related semantic type file `s21-s-met_st.json` is removed too.

> **WARNING**: the generate input JSON file `data/taheriyan2016/task_04/sources/updated_json/tennesseegunexchange.json` has been updated due to bug in the generation of refined semantic model. The change is available in the following commit: https://github.com/giuseppefutia/semi/commit/70441d4e29086c62f8307f0064908a5c15ab41b5. I noticed that it is a recurrent bug, so I manually updated other sources of task_04: https://github.com/giuseppefutia/semi/commit/c18c18f6949301171b681b0956711c0a4790165b.

### SeMi Semantic Models (Initial)
After the data cleaning step, it is possible to create the initial semantic models using SeMi. This task is based on the generation of a [multi-edge and weighted graph](https://github.com/giuseppefutia/semi#multi-edge-and-weighted-graph) based on the ontology structure. A [steiner detection algorithm](https://github.com/giuseppefutia/semi#steiner-tree) is performed on this graph in order to create the initial semantic model. You can run the following scripts:

```bash
$ node preparation/taheriyan2016/create_semi_sm.js task_01
$ node preparation/taheriyan2016/create_semi_sm.js task_02
$ node preparation/taheriyan2016/create_semi_sm.js task_03
$ node preparation/taheriyan2016/create_semi_sm.js task_04
```

This graph is serialized in three different ways:
* .json
* .dot
* .jarql

Details of these serializations can be explored in the examples available [here](https://github.com/giuseppefutia/semi#steiner-tree).

The output of this folder are available in the `data/taheriyan2016/{task}/semantic_models/` folder and in the `evaluation/taheriyan2016/{task}/semantic_models_steiner/` folder.

### Ground Truth Semantic Models
Now it is possible to serialize the ground truth semantic models in the SeMi format (JARQL) and, from these models, generate the RDF files.

This step has a twofold contribution:
1. enabling the comparison of the semantic models created automatically by SeMi against the ground truth semantic models; 
2. creating the KGs to train and validate the deep learning model adopted for the link prediction.

#### Ground Truth Serialization into SeMi format (JARQL).

To serialize the ground truth semantic models in the SeMi format (JARQL), you can run the following command:

```bash
$ node preparation/taheriyan2016/create_gt_sm.js task_01
$ node preparation/taheriyan2016/create_gt_sm.js task_02
$ node preparation/taheriyan2016/create_gt_sm.js task_03
$ node preparation/taheriyan2016/create_gt_sm.js task_04
```

The JARQL version of the ground truth semantic models is available in the `evaluation/taheriyan2016/{task}/semantic_models_gt/jarql` folder. This representation is directly exploited for the evaluation. You will also create a JARQL serialization of the semantic types. The JARQL representation of semantic types is stored in the `evaluation/taheriyan2016/{task}/semantic_models_gt/jarql_st`. These semantic types will be integrated in the background knowledge for training purposes.

### Background Knowledge
> **WARNING**: The current implementation of JARQL has problems with [nested arrays](https://github.com/giuseppefutia/jarql#current-limitations). For this reason, we need to apply some manual fixes to the `s19-s-indianapolis-artworks.query` in `task_03` in order to create the background knowledge. These fixes are available in the following commit: https://github.com/giuseppefutia/semi/commit/e0c1def0e5c465d1399f7be21d9609d5d058f915?diff=unified.
This fixes will not impact the evaluation, but only the quality of the background knowledge used for training.

> **WARNING**: We encountered issues in the generation of the background knowledge due to the URI generation (binding process) within the file `s08-s-17-edited`. Therefore, we apply some fixes available in the following commit: https://github.com/giuseppefutia/semi/commit/e3da5896d0f2f9bd5a8a384fd2e97db4bc9cc235.  

In order to train the link prediction model, we have to produce the background knowledge. For `task_01`, `task_03`, and `task_04` we adopted the leave-one-out setting. It means that, given a target source for the semantic, the background is built on the other sources included in the dataset. As mentioned before, in the background knowledge related to the target source are included also the target semantic types.

#### RDF Generation
To produce RDF data from through the ground truth semantic models, run the following commands:

```bash
$ node preparation/taheriyan2016/create_gt_rdf.js task_01
$ node preparation/taheriyan2016/create_gt_rdf.js task_03
$ node preparation/taheriyan2016/create_gt_rdf.js task_04
```

The RDF output files built using JARQL serialization of semantic models are available in the `evaluation/taheriyan2016/{task}/semantic_models_gt/rdf` folder. The RDF files created from the JARQL serialization of the semantic types are available in the `evaluation/taheriyan2016/{task}/semantic_models_gt/rdf_st` folder.

### Background knowledge for the leave-one-out setting
In order to create the background knowledge in the case of leave-one-out setting, you can run the following command:

```bash
$ node preparation/taheriyan2016/create_gt_background.js task_01
$ node preparation/taheriyan2016/create_gt_background.js task_03
$ node preparation/taheriyan2016/create_gt_background.js task_04
```

### Split background knowledge for building training, test, and validation sets
To split the background knowledge in training, test, and validation sets you can run the following commands:

```bash
$ python preparation/taheriyan2016/split_gt_background.py task_01
$ python preparation/taheriyan2016/split_gt_background.py task_03
$ python preparation/taheriyan2016/split_gt_background.py task_04
```

##

##

DA PULIRE DA QUI IN AVANTI

```bash
$ python src/link_prediction/link_predict.py \
--directory data/taheriyan2016/task_04/learning_datasets/alaskaslist/ \
--train data/taheriyan2016/task_04/learning_datasets/alaskaslist/train.nt \
--valid data/taheriyan2016/task_04/learning_datasets/alaskaslist/valid.nt \
--test data/taheriyan2016/task_04/learning_datasets/alaskaslist/test.nt \
--score alaskalist \
--parser TAH \
--gpu 0 \
--graph-batch-size 1000 \
--n-hidden 100 \
--graph-split-size 1 \
--evaluate-every 10 \
--n-epochs 20
```

#### RDF Generation

**Warning**: _the variable_ `?Object Work Type URI` _in the_ `evaluation/taheriyan2016/.../semantic_models_gt/jarql/s02-dma.query` _file has to be updated before the generation of the RDF file._

To produce RDF data from [cleaned and enriched input sources](https://github.com/giuseppefutia/semi/wiki/Evaluation#source-cleaning-and-enriching) (see `sources/update_json` folder) through the ground truth semantic models, run the following command.

```bash
$ node preparation/taheriyan2016/rdf_gt.js task_one
```

The RDF output files of this process are available in the `semantic_models_gt/rdf` folder.

### Background KGs for model training
TODO

# TODO

QUELLO CHE SEGUE E' DA RIMAPPARE POI SULLE SEZIONI PRECEDENTI.

The automatic-generated semantic types must be modified by hand. Taheriyan data, in fact, include metadata that can be adopted by the Karma parser to compute advanced operations, for instance the URI generation. Conversely, SeMi adopts a different representation of the data to compute this type of operation, without adding new attributes (or column nodes).

```bash
$ node preparation/taheriyan2016/semantic_modeling_gt.js task_one
$ node preparation/taheriyan2016/semantic_modeling_gt.js museum-edm
```

For each task such scripts create 3 different categories of semantic models:
* `semantic_models_gt/json`: original semantic models from Taheriyan data.
* `semantic_models_gt/graph`: original semantic models converted in graph format.
* `semantic_models_gt/jarql`: original semantic models converted in JARQL format.

The conversion in the JARQL format is a necessary step to perform the evaluation.

The manual-revised version of semantic types is available in the `semantic_types/updated` folder.

### SeMi Data

#### Data Cleaning
To compare the performance of SeMi against the Taheriyan approach, we need to generate semantic models with SeMi from Taheriyan input sources, that are available in the following folders:

* `data/taheriyan2016/task_one/sources/original_json`
* `data/taheriyan2016/museum-edm/sources/original`

The semantic model generation requires the conversion of original data (CSV, XML, JSON) in JSON format. Such conversion is performed with the following commands:

```bash
$ node preparation/taheriyan2016/json_generation.js task_one
$ node preparation/taheriyan2016/json_generation.js museum-edm
```

TODO: AUTO VS MANUAL

The effective generation can be manually performed as in the following example (to understand the meaning of each command you can read: https://github.com/giuseppefutia/semi/blob/master/README.md):

```bash
$ node run/graph.js data/taheriyan2016/task_one/semantic_types/updated/s01-cb_st.json data/taheriyan2016/task_one/ontology/ontology.ttl rdfs:domain rdfs:range owl:Class data/taheriyan2016/task_one/semantic_models/s01-cb
$ node run/steiner_tree.js data/taheriyan2016/task_one/semantic_types/updated/s01-cb_st.json data/taheriyan2016/task_one/semantic_models/s01-cb_graph.json data/taheriyan2016/task_one/semantic_models/s01-cb
$ node run/jarql.js data/taheriyan2016/task_one/semantic_types/updated/s01-cb_st.json data/taheriyan2016/task_one/semantic_models/s01-cb_steiner.json data/pc/ontology/classes.json data/taheriyan2016/task_one/semantic_models/s01-cb
$ ./jarql data/taheriyan2016/task_one/sources/json/s01-cb.json data/taheriyan2016/task_one/semantic_models/s01-cb.query > data/taheriyan2016/task_one/output/s01-cb.ttl
```

## Evaluation Performance