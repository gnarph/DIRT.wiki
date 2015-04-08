## Step 1: Start DIRT
After setting up DIRT, you can run DIRT through the command line:   

`	$ cd ~/[directory]`   
	`$ python DIRT.py –gui`   

The main window of DIRT should pop-up:
    
[[images/Figure2.png]]  
Figure 2. Main Window  

## Step 2: Setting Match Parameters
To change match parameters, selected “File” >> “Run Dialogue”:
 
[[images/Figure3.png]]  
Figure 3. File Menu >> Run Dialogue  

The parameters window should pop-up. Select the setting for how you want your matches to be made:
 
[[images/Figure4.png]]  
Figure 4. RunDialogue  
    
**Input File/Directory:** The directory in which the corpus of raw text you wish to compare is stored.  
**Preprocessed Directory:** The directory in which preprocessed text is stored.  
**Output Directory:** The directory in which matches are stored.  
**Min. Match Length**: The minimum number of characters that matches between two text for the constitution of a match.  
**Gap Length:** The number of character that can be ignored within the ‘Min. Match Length’ for the constitution of a match.  
**Language:** Zhi – Chinese, Eng – English   

After you have made your setting adjustments, press ‘DiRT Start’. This will start DIRT in finding matches between documents using the parameters you have just entered. 
This may take a few minutes depending on the size of the documents.

## Step 3: View Matches
Once complete, go to ‘File’ >> ‘Open MatchIndex’, and select the Output Directory from the previous step:

[[images/Figure5.png]]
Figure 5. File Menu >> Open MatchIndex

Then, select the focus document: 
   
[[images/Figure6.png]]   
Figure 6. Focus Document Selection

You should then be brought back to the main window with different data being displayed. 
