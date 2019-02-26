# Results
At the end of this test, the user should be able to search a string and see annotations that contain that string in them somewhere

# Pre-conditions
1. The user is on the website

# Notes
The search works by looking up strings separated by a space.  So typing Mutate Arabidopsis will search for annotations that contain "Mutate" or "Arabidposis".  Combining multiple words in quotes like "John King" will only bring up annotations that contain the whole string of John King.

# Steps
1. Type in a string to the search bar  
Any annotations with that substring will appear in the chart with relevant information displayed. 
2. Type in a space and then another string  
Any annotations that contain either the first string or the second string in the search bar will show up
3. Type in quotes around both strings  
Any annotations that contain both strings in the way typed will show up

# Suggested Extra Steps
- Try many variations of things typed into the search bar
- Make sure that the annotations appearing have the substring entered in some shape or form
- Test this both logged in and logged out, as it should work for both