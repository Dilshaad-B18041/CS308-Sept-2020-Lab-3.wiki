### Requirements Specification
The Software provides an interface to navigate into the file system and choose the text file and load it into the project directory.

There will be a GUI to accept two Text files from the local disk. The Software should find the given statistics from
the given text file:

1. Number of Words.
2. Number of Sentences.
3. Most occurring Word.
4. Least occurring Word.

* It should also plot a histogram for various words occurring in the file except for the most common words like articles and prepositions etc.
and plot it on the GUI.
* The Software provides the functionality for dynamically change the file and also a refresh button for refreshing the GUI to see the newly
generated statistics and graphs. 
* It also extracts all the sentences from the main text file which contains the keywords specifies in the second input file and displays all extracted sentences.

***

### Input File Specification
* Main-text-file: A plain ASCII-data file containing sentences.
* Keyword-text-file: A data file containing one Keyword per line.
                     It contains Keywords from the Main-Text-file.