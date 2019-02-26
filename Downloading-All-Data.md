# Results
At the end of this test, the user should be able to have any files downloaded and those files should contain correct information

# Pre-conditions
1. The user is on the website

# Steps
1. Click on "Download Data" link at the top of the page  
The user is brought to a download page with links to "README.txt", "otherAnnotations.json", and "reviewedGOPOAnnotations.gaf". The README is displayed on the page under the links
2. Click on the "README.txt" link  
A file named README.txt downloads and the information in it contains information on how to read the other files.
3. Click on the "otherAnnotations.json" link
A file named otherAnnotations.json is downloaded and contains information on comment annotations and miscellaneous information as described on the page
4. Click on the "reviewedGOPOAnnotations.gaf" link
A file name reviewedGOPOAnnotations.gaf is downloaded and contains all of the approved annotations. Annotations are only added once a day so testing with new annotations will need to wait until the next day

# Suggested Extra Steps
- Add two new submissions and curate one of them as approved. Wait a day. The approved submission should appear in the files but the one that still needs to be curated should not.
- Test this when both logged in and logged out, as it should work for both.