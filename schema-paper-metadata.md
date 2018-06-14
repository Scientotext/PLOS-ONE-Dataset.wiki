This file (<url>/metadata.json) contains some extracted information from "front" part of papers in the downloaded corpus of PLOS one. It includes information on 184545 documents and includes the following columns:

Additionaly we added classifications from different sources

| column             | attribute group | remarks                  | source          | Example       |
| ------------------ | :--------------:| -------------------------|---------------- |---------------|
| filename          | identifier      |                          | nxml (PLOS ONE) |               |
| doi                | identifier      |                          | nxml (PLOS ONE) |               |
| pmc                | identifier      |                          | nxml (PLOS ONE) |               |
| pmid               | identifier      |                          | nxml (PLOS ONE) |               |
| publisher-id       | identifier      |                          | nxml (PLOS ONE) |               |
| has_relevant_contexts | general      | a flag for identifying papers which contain most cited bibliographic sources (cited more than 100 times in our corpus) | calculated on citations| |
| article_title      | general         |                          | nxml (PLOS ONE) |               |
| year               | general         | cleaned                  | nxml (PLOS ONE) |               |
| abstract           | general         |                          | nxml (PLOS ONE) |               |
| wos_keyword        | keywords        | keywords from WOS (keyword+)| WOS          |               |
| mas_title_kw       | keywords        | keywords extracted from title (by Ashraf) based on MAS | title MAS-KW match||
| mas_abstract_kw    | keywords        | keywords extracted from abstract (by Ashraf) based on MAS| abstracts MAS-KW match |
| mas_num_kw_found | keyword_info ||||
| mas_num_matched_kw | keyword_info ||||
| mas_discipline     | category        | classifier trained on mas data by Ashraf |  own classifier | |
| pone_discipline    | category        | only 8861 records        | nxml (PLOS ONE) |               |
| cluster_topic_modeling | category    | clustering based on topic modelling* (by wolf) into 20 groups | gensim ||
| pone_categories    | category        | Behnam harvested them from PLOS ONE site for each paper [Thesaurus description]: https://github.com/PLOS/plos-thesaurus/blob/develop/README.md| PLOS ONE Website |
| wos_citationcount  | metrics         | citation count from WOS  | WOS             |               |


"*" (find topic words and labels  in: <url>/topic_modeling/)

 