# Results
Use Case is a user wants to submit annotations for more than one gene described in a paper. They need to enter in all of the relevant genes and then as many annotations as required for each of the genes.

# Pre-conditions
1. User or curator role (e.g. any role that can submit data)
2. User must be logged in to website
3. User must be on Submission interface

# Notes
Relevant images can be found in[#337](https://github.com/tair/toastdos-back/issues/337)

# Steps
1. Enter in PMID  30589221
2. Enter in FIRST gene id  AT2G01710  
It is NOT required to include a gene name or symbol. All that is required is a valid gene ID.  
3. Enter in SECOND gene id AT1G62970  
4. Enter in THIRD gene AT5G04940 
5. Enter in FIRST annotation
* Select Molecular Function 
* Select AT2G01710 from drop down menu
* Enter in term "DNA-binding transcription factor activity"
* Enter in method "mutant phenotype evidence used in manual assertion"
6. Click add another annotation to enter in SECOND annotation  
This should display another data entry form with complete set of fields for entering data with
* Annotation type drop down
* Gene selection drop down
* Term entry 
* Method entry

# Suggested Extra Steps
- These are suggestions on what else the user can do to test this functionality
- Ex: Try reading over a created test page before submitting to make sure that information and readability are good.