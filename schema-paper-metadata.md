This file (metadata.json) contains some extracted information from "front" part of papers in the downloaded corpus of PLOS one. It includes information on 184545 documents and includes the following columns:

Additionaly we added classifications from different sources

The http://193.175.238.110/Scientotextdata/metadata.json file is updated.

Now it contains following columns: 

| column             | attribute group | remarks                  | source          | Example       |
| :----------------: | --------------- | -------------------------|---------------- |---------------|
| article_title      | general         |                          | nxml (PLOS ONE) |               |
| abstract           | general         |                          | nxml (PLOS ONE) |               |
| doi                | identifier      |                          | nxml (PLOS ONE) |               |
| file_name          | identifier      |                          | nxml (PLOS ONE) |               |
| doi                | identifier      |                          | nxml (PLOS ONE) |               |
| Discipline         | category        | only 8861 records        | nxml (PLOS ONE) |               |
| abstract_kw        | keywords        | keywords extracted from abstract (by Ashraf) based on MAS| abstracts MAS-KW match |
| categories_plosone | category        | Behnam harvested them from PLOS ONE site for each paper       | PLOS ONE Website |
| citationcount_w    | metrics | citation count from WS       | ws |
| cluster_topic_modeling | category    | clustering based on topic modelling* (by wolf) into 20 groups | gensim ||

"*" (find more info in:http://193.175.238.110/Scientotextdata/topic_modeling/)



10-'has_relevant_contexts': a flag for identifying papers which contain most cited bibliographic sources (cited more than 100 times in our corpus)

11-'keyword_w': keywords from WOS

12-'keywords_in_papers': keywords extracted from papers (only 6 papers contain such information)

13-'pmc': extracted from PLOS One papers

14-'pmid': extracted from PLOS One papers

15-'publisher-id': extracted from PLOS One papers

16-'title_kw': keywords extracted from title (by Ashraf) based on MAS

17-'year': extracted from PLOS One papers (bearbeitet)

1. 'Discipline': 8868 record contains the information, and in the whole corpus we have 616 different discipline. It means the field that the paper is published in. (e.g., 1-Pathology/Cellular Pathology, 2-Immunology/Immune Response, 3-Marine, and Aquatic Sciences, etc.)

2. 'article_title': All records contain information about their title (184545),
3. 'doi': all items have DOI (digital object identifier),
4. 'file_name': it is the name of file in the downloaded corpus that we extract information from,
5. 'pmc': the index of each paper in Pubmed, (all items have pmc)
6. 'pmid': 180297 items have pmid. It is the index of each paper in Pubmed centeral - for better understanding of PMC vs PMID, please look at : https://nexus.od.nih.gov/all/2015/08/31/pmid-vs-pmcid-whats-the-difference/
7. 'publisher-id': this field contains information about ID of the publisher of each paper. 181615 records have this information
8. 'year': it is the publication year of each record. All items have this information
 