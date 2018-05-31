This document describes the additional fields to use either in file names or in json file

# metadata

## Participant.tsv
  
[Age of radiological diagnosis]
[Age at scanning] 
Gender  
Handedness (for example using Edinburgh Handedness Inventory, range -1 [left] to 1 [right])  
Tumour histopathology WHO 2007
Tumour molecular classification   WHO 2016
Tumour volume (for example calculated from tumour lesion mask)  
Tumour location in [x,y,z] coordinaye mm mni space
resection none full or partial resection 
pre-surgical interventions chemotherapy/radiotherapy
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




