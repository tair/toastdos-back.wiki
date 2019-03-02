(TBCompleted)

# Results
Use case is: Submitter makes an annotation and selects an ECO method from the drop down menu that corresponds to an IGI or IPI annotation. For these type of methods the 'evidence with' field is REQUIRED.  


# Pre-conditions
1. User must be logged in
2. User has Submitter role or curator role

# Notes
The default evidence with relationship should be OR.
One IGI or IPI annotation can have 1 or more evidence with

# Steps
1. Enter in PMID 30589221
Title is 'A methylated ..., Author is Zhao, QQ  
2. Enter in Gene ID #1 AT2G01710 , #2 AT1G62970  
Add at least two genes as the first gene probably interacts with the second. IT IS NOT REQUIRED TO ADD GENE SYMBOL/NAME   
3. Add an annotation
* Choose type biological process  
* Choose gene "AT2G01710"
* Enter in term "regulation of leaf formation'
* Enter in evidence "genetic interaction evidence used in manual assertion"  
4. Enter data for  interacting gene into evidence with (AT1G62970)
After selecting the relevant method in step 3,  a new field should display for the same annotation 'Evidence with', that field accepts a gene ID (identical rules to the gene ids entered above). Entering the gene ID should trigger similar validation as in step 2.
5. ADDITIONAL TEST. Add a second interactor to the annotation by clicking [+ Evidence With] button.
Choose relation OR and enter in the second interacting gene ID (AT5G04940)  
6. Review and submit

# Suggested Extra Steps
- These are suggestions on what else the user can do to test this functionality
- Ex: Try reading over a created test page before submitting to make sure that information and readability are good.