# Results
The expected result is that when a user (submitter or curator) is logged in and viewing an in progress submission (their OWN submission), clicking RESET form should clear ALL of the data from the form.

# Relevant images can be found in this issue #335

# Pre-conditions
1. User is logged in as either curator or submitter role
2. User has a previous submission that is in progress (i.e. not submitted)


# Notes
This section is optional.  Any additional notes to keep in mind when performing the steps.

# Steps
1. Create an in progress submission  
2. Log in with ORCID  
3. Start submission  
* Enter PMID 30737509
* Enter gene ID AT1G05577 
* Optional: Create some basic annotation
* Logout

4. Log in again with ORCID  
5. Click on submission to review in progress submission (all previously entered data should be displayed)  
6. Click on reset form  
The user should see at a minimum a blank form again. The previous version included an error validation informing the user that publication cannot be blank.



# Suggested Extra Steps
