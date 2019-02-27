# Results
At the end of this test, there should be a successfully submitted annotation with no errors.

# Pre-conditions
1. The user is on the website
2. The user is signed in

# Steps
1. Click on the "Submission" link at the top  
User should now be at the submission page
2. Enter "23415" into the publication ID textbox  
The box to the right of the textbox should display a green check. The textboxes underneath should display "Stimulation of brain acetyl-CoA hydrolase by ATP and ATP analogues." in the Title and "Matsuda T" in the Author
3. Enter "AT2G23380" into the Locus 1 textbox  
The box to the right of the textbox should display a green check
4. Enter "CLF" into the Gene Symbol textbox  
The text should enter correctly
5. Enter "Curly Leaf" into the Full Gene Name textbox  
The text should enter correctly
6. Click the dropdown next to Annotation 1 and select "Molecular Function"  
Molecular Function should now be selected. The displayed fields below should be Gene, Molecular Function (Go Function), and Method
7. Click on the dropdown next to gene and select the gene you entered  
The gene you entered should be the only gene available
8. Enter "muta" into the Molecular Function (GO Function) textbox.  Select a dropdown item  
Suggested items should drop down that contain the sub-string "muta" in them. The selected item should be displayed in the textbox
9. Enter "manual" into the Method textbox.  Select a dropdown item  
Suggested items should drop down that contain the sub-string "manual" in them. The selected item should be displayed in the textbox. **NOTE** the default behavior for the methods selection is a RESTRICTED set of methods (that there should ONLY be methods that have manual annotation phrase in them).
10. Click Review Submission at the bottom  
The form returns a shortened version of the annotation display with all the information you entered listed. The information should be displayed showing the correct gene name; qualifier (e.g. located in), the GO term and the GO ID (which should also link out to the AMIGO database, GO evidence long form (e.g. inferred from direct assay) and GO evidence code (e.g. IDA), ECO evidence method and ECO ID (as a link out to the ECO website). There should be links to information pages in the Annotations section

11. Click Submit Annotations  
A green textbox should appear at the top with a checkmark saying "Submitted". A green button should appear saying "Start New Submission". The annotation should appear in the curation section.

# Suggested Extra Steps
- Try clicking on the Review Submission button without entering information like the comment. Error popups should appear saying you need that information.
- Try clicking on the Review Submission button with genes or Pubmed IDs that aren't accepted entered
- Try different types of entries for the keywords under the annotation section. See what pops up in the dropdown menu
- Try leaving the submission page and coming back. The information should still be entered into the fields