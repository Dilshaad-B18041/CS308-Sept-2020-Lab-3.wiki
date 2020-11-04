## Design Document
This document gives the design of the software.

### Environment
- The Software is implemented in Python3 with tkinter for The GUI. 
- Matplotlib is used to plot histograms.

### Required Applications and Softwares
- Python3
- tkinter
- nltk
- Pandas
- Matplotlib
### Design
- Accepts input text file from the user and saves it in the current directory.
- Refines the text file and separates words in the file based on
     - Punctuations `. / ' "`
     - Spaces and prepositions.
- Keywords from the given file.
- Saves the refined data in a new txt file in the current directory.
- Create graphs based on the data obtained from the refined file.
- Feature to edit the file again and then refresh the screen to display statistics wrt new changes
- Accepts second input file from the User, file containing only Keywords.
- Extract all the sentences containing given keywords.
- Gives output the all extracted sentences from first input file. 