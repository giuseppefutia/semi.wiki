# Experiment 
Secondo me da qualche parte bisogna infilare in formazioni sui dati
In this section we report details on the experiment to compare our approach with 



scripts to generate data to compare with Taheriyan results.

## Preprocessing

## Multi-edge and Weighted Graph

```bash
$ node run/graph.js data/taheriyan2016/museum-crm/semantic_types/s01-cb_st.json data/taheriyan2016/museum-crm/ontology/ontology.ttl rdfs:domain rdfs:range owl:Class data/taheriyan2016/museum-crm/semantic_models/s01-cb
```

## Initial Semantic Model

```bash
$ node run/steiner_tree.js data/taheriyan2016/museum-crm/semantic_types/s01-cb_st.json data/taheriyan2016/museum-crm/semantic_models/s01-cb_graph.json data/taheriyan2016/museum-crm/semantic_models/s01-cb
```

## Steiner Tree Representation of the Initial Semantic Model

```bash
$ node run/jarql.js data/taheriyan2016/museum-crm/semantic_types/s01-cb_st.json data/taheriyan2016/museum-crm/semantic_models/s01-cb_steiner.json data/pc/ontology/classes.json data/taheriyan2016/museum-crm/semantic_models/s01-cb
```

## RDF Generation

```bash
$ ./jarql data/taheriyan2016/museum-crm/sources/json/s01-cb.json data/taheriyan2016/museum-crm/semantic_models/s01-cb.query > data/taheriyan2016/museum-crm/output/s01-cb.ttl
```
