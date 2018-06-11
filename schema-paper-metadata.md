This file (metadata.json) contains some extracted information from "front" part of papers in the downloaded corpus of PLOS one. It includes information on 184545 documents and includes the following columns:

Additionaly we added classifications from different sources

The http://193.175.238.110/Scientotextdata/metadata.json file is updated.

Now it contains following columns: 

| column             | attribute group | remarks                  | source          | Example       |
| :----------------: | --------------- | -------------------------|---------------- |---------------|
| doi                | identifier      |                          | nxml (PLOS ONE) |               |
| file_name          | identifier      |                          | nxml (PLOS ONE) |               |
| doi                | identifier      |                          | nxml (PLOS ONE) |               |
| pmc                | identifier      |                          |  nxml (PLOS ONE)|               |
| pmid               | identifier      |                          |  nxml (PLOS ONE)|               |
| publisher-id       | identifier      |                          |  nxml (PLOS ONE)|               |
| has_relevant_contexts | general      | a flag for identifying papers which contain most cited bibliographic sources (cited more than 100 times in our corpus) | calculated on citations| |
| article_title      | general         |                          | nxml (PLOS ONE) |               |
| year               | general         | cleaned                  | nxml (PLOS ONE) |               |
| abstract           | general         |                          | nxml (PLOS ONE) |               |
| Discipline         | category        | only 8861 records        | nxml (PLOS ONE) |               |
| abstract_kw        | keywords        | keywords extracted from abstract (by Ashraf) based on MAS| abstracts MAS-KW match |
| keyword_w          | keywords        | keywords from WOS (keyword+)| WOS          |               |
| keywords_in_papers | keywords        | extracted from papers (only 6 papers contain such information) | nxml (PLOS ONE) ||
| title_kw           | keywords        | keywords extracted from title (by Ashraf) based on MAS | title MAS-KW match||
| cluster_topic_modeling | category    | clustering based on topic modelling* (by wolf) into 20 groups | gensim ||
| categories_plosone | category        | Behnam harvested them from PLOS ONE site for each paper | PLOS ONE Website |
| citationcount_w    | metrics         | citation count from WOS  | WOS             |               |


"*" (find more info in:http://193.175.238.110/Scientotextdata/topic_modeling/)

 