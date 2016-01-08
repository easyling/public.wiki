##XLIFF import errors##
  
When you import your translated XLIFF file back to easyling, you will receive an e-mail notification when the process is ready. This mail contains the URL of the import log, and an overview of the log entries:  
- Error:  
- Warning:  
- Info:  
  
If you see other than ‘**Error: 0**’ in your notification mail, the XLIFF file needs fixing. Usually these are tag placement errors that can be easily fixed in a text editor like Notepad++ or Sublime (the ones that have syntax highlighting, to make this fixing job easier), yet they do need attention, as the corresponding translation will not show up on the website.  
- Open the XLIFF in your text editor  
- Open the log file and check the error message(s)  
- Do the necessary corrections in your XLIFF (see ‘Troubleshooting’)  
- Save & upload the corrected XLIFF  
  
In more serious cases the import might fail.

### Troubleshooting   
**Error**:  
***The xml structure has been changed so much that it is now unmappable from the source***  
  
**Fixing**:  
1) Open both the **XLIFF file** and the **error log** in a text editor  
2) Select & copy the ***TM-key*** of the faulty entry, the part after ‘(trans-unit id="xxxxx)_tm:’ in parenthesis right after the error message  

[[https://github.com/easyling/public/wiki/img/select_ID.jpg|alt=Select TM-key]]   

3) Search for this key in the **XLIFF file** by pasting it into the ‘Find’ field. Only 1 translation unit will match.  
  
[[https://github.com/easyling/public/wiki/img/find_ID.jpg|alt=Find TM-key]]   

4) Compare the tags in the source and target languages, and fix the mismatch by editing the **target text**.  
(You can also use an online text comparison tool for this task: copy-paste `<source>  …  </source> `in one pane and `<target> … </target>` in the other one.)  
5) Save the corrected XLIFF file and upload again. It should give no error message now.  

***OR, alternatively,***  
1. Go back to your CAT tool, where you did the translation and open the faulty file for editing  
2. Run QA. It will list you all the tag mismatches  
3. Navigate to the faulty segment(s) and fix the tags  
4. Export the corrected file and upload it. It should give no error message now.


**Error**:  
***Content found outside of outermost element***  
  

**Fixing**:  
Practically this means that there is an extra space before the starting `<target><g*> `or after the closing `</g></target>`  
  
1) Open both the **XLIFF file** and the **error log** in a text editor  
2) Select & copy the ***TM-key*** of the faulty entry, the part after ‘(trans-unit id="xxxxx)_tm:’ in parenthesis right after the error message  

[[https://github.com/easyling/public/wiki/img/select_ID.jpg|alt=Select TM-key]]   

3) Search for this key in the **XLIFF file** by pasting it into the ‘Find’ field. Only 1 translation unit will match.  
  
[[https://github.com/easyling/public/wiki/img/find_ID.jpg|alt=Find TM-key]]  

4) Delete the extra space around the tags  
5) Save the corrected XLIFF file and upload again. It should give no error message now.  


***OR, alternatively,***  
1. Go back to your CAT tool, where you did the translation and open the faulty file for editing  
2. Run QA. It will list you all the tag mismatches  
3. Navigate to the faulty segment(s) and fix the tags  
4. Export the corrected file and upload it. It should give no error message now.  
  
  

###IMPORTANT!  
**Most of these issues can be avoided if the QA parameters of your CAT tool are set up properly, and you run QA before exporting your XLIFF files. Please make sure to check your translation for tag consistency and extra spaces; these are critical errors in website translation that can spoil the code.**
