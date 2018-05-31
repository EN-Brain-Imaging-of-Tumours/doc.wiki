# what are the useful imaging sequences and associated metadata?

## minimal dataset

Following clinical recommendations: 
* Anatomic images should be 3D (if possible) and isotropic
* Non-3D images should be planned along the AC-PC line, and should be 3mm
* No gaps
* T1w -/+ ce (resolution 1mm^3)
* T2w (resolution 1mm^3)
* FLAIR (resolution 1mm^3)
* DWI (resolution 3mm tra)
* DSC perfusion (resolution 3-6mm tra)

* Existing protcols from centers (e.g. Swiss, Austrian, Munich, Tilburg) to be gathered
* clinical assessement
* neuropsychological assessement


## extended protocol
* DTI for structural connectivity, the minimum number of directions is 32
* SWI / T2*
* resting state fMRI
* [task fMRI](https://github.com/EN-Brain-Imaging-of-Tumours/doc/wiki/task-fMRI-for-brain-tumour-presurgical-mapping)
* paradigm design to be discussed / harmonized
 => Language and motor are essential
 => Attention, memory etc. are more research-oriented
* vascular response mapping (CVR) and/or hrf retrieval

## recommended post-processing
* DTI (Motion / EC correction, non-linear / robust fitting)
* Leakage-correction for rCBV estimation (Boxerman et al.)
* fMRI tbd