This document describes the additional fields to use either in file names or in json file

# Tumour Terminology 
Let’s use BioPortal for tumour terminology  (http://bioportal.bioontology.org/ontologies/DOID?p=classes&conceptid=DOID%3A1319)

# metadata

## Participant.tsv
  
Date of Birth  
Country of residence  
Country of origin  
Gender  
Handedness (for example using Edinburgh Handedness Inventory, range -1 [left] to 1 [right])  
Tumour type  
Tumour Grade  
Tumour volume (for example calculated from tumour lesion mask)  
Tumour location (in terms of lobes or supra- vs. subtentorial [I have a couple of subtentorial tumors in brainstem and cerebellum])  
Genetic/molecular info (1p/19q LOH, MGMT, IDH mutation, p53 mutation, EGFR mutation)  
Surgical intervention scheduled (full resection, partial resection, biopsy)  
Interventions prior to neuroimaging (prior neurosurgery/chemotherapy/radiotherapy)  
Standard reporting ??  


Dataset_description.json (this is for the all dataset)

Values must be from  
http://www.ontobee.org/ontology/DOID?iri=http://purl.obolibrary.org/obo/DOID_3073

{  
 "tumour_histology": {  
"Description": "xxxxxxxxx",   
"Grade":  
 { "1": "Well differentiated",  
 "2": "Moderately differentiated",  
 "3": "Poorly differentiated",  
 "4": "Undifferentiated"  
"X": "undetermined"}  
}  
"tumour_genetics": {  
	"Database": "xxx",   
	}  

}




