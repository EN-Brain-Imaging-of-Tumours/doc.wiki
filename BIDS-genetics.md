# BIDS Genetic information Extension 
_Available under the CC-BY 4.0 International license_  
_Extension leads: Cyril R Pernet, Clara Moreau, Thomas Nichols_

## Background

As brain tumour patients often have biopsies and genetic information is obtained about tumours, and sometimes about patients, it was important to encode this information. To this purpose, we developed the BIDS Genetic information Extension which is now part of the generic [BIDS](http://bids.neuroimaging.io/). 

The goal of the metadata is to link brain imaging and genetic data by providing minimal information about  
1. where to find genetic relation information associated with the imaging data,  
2. what type of genetic information is available. 

## `dataset_description.json`

`{`  
    `"Name": "xxxxx",`  
    `"BIDSVersion":  "1.0.3",`  
    `"License": "CC0",`  
    `"Authors": ["1st author", "2nd author"],`  
    `"Funding": "list your funding sources",`  
    `"LinkToGeneticDataBase": ["Name", "www",],`  
    `"LinkToGeneticDescriptor": ["data paper", "10.0.2.3/dfjj.10"]`  
`}`  

The key `"LinkToGeneticDataBase"` must link to the name of the database and web address.   
The key `"LinkToGeneticDescriptor"` refers to the descriptor (e.g. journal article) of the genetic data 

## sub- and `participant.tsv`

One issue is naming of subjects. A simple solution is to encode the `GeneticID` used in the GeneticDataBase, in the participant.tsv. Alternatively, use the same ID as in the genetic database.  
  
Information about the presence/absence of specific genetic markers can be and should be shared simply in the `participants.tsv` file.  
  
`participant_id	Age	Sex	GeneticID   IDH mutations `  
`sub-001	        57	M	124587      yes`  
`sub-002	        56	M	548936      yes`  
`sub-003	        63	F	489634      no`  
  
## `genotype/<measurement_tool_name>.json`

This file is the descriptor of the genetic information available.  
  
`{`  
`"genetic level": "xxxx",`  
`["analytical approach"]: "xxxx",`  
`Sample origin:`  
`["tissue origin"]: "xxxx",`  
`[cell type]:  "xxxx",`  
`"brain location": "xxxx",`  
`}`  

The key `genetic level` can be `Genetic`, `Genomic`, `Epigenomic`, `Transcriptomic`, `Metabolomic`, or `Proteomic`   
  
The optional key `analytical approach` refers to the methodology used in analyse the `genetic level` data, e.g. `SNP Genotypes (Array)`, `Methylation (CpG)`. The key value must be taken from https://www.ncbi.nlm.nih.gov/projects/gapsolr/facets.html / Study / Molecular Data Type  
  
The key `Sample origin` can be `blood`, `saliva`, or `brain`, describing from which tissue the genetic information was extracted from.  
  
The optional key `tissue origin` describes the type of tissue analyzed for sample origin `brain`, the value must `gray matter`, `white matter, `csf` or `meninges`  
  
The optional key `brain location` refers to the location in space of the tissue type, this can be an MNI coordinate or a <label> taken from the [Allen Brain Atlas](http://atlas.brain-map.org/atlas?atlas=265297125#atlas=265297125&plate=112360888&structure=4392&x=40348.15104166667&y=46928.75&zoom=-7&resolution=206.60&z=3)
  
The optional key `cell type` describes the type of cell analyzed, the value must be referenced in the [cell ontology](http://obofoundry.org/ontology/cl.html)
