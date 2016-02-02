+ [[Scanning|ingesting#scanning]]
    + [[Scan vs Discovery vs. Preview|ingesting#scan-vs-discovery-vs-preview-real-time-ingestion]]
    + [[Scanning/Discovery of a single language on multi-language sites|ingesting#scanning/discovery-of-a-single-language-on-multi-language-sites]]
    + [[Cache (Source, Binary, Keep)|ingesting#cache-source-binary-keep]]
+ [[Translation|ingesting#translation]]
    + [[Using the online editor|ingesting#using-the-online-editor]]
        * [[List view|ingesting#list-view]]
        * [[Highlight view|ingesting#highlight-view]]
    + [[Using your preferred CAT tool for translation|ingesting#using-your-preferred-cat-tool-for-translation]]
        * [[XLIFF export + work packages|ingesting#xliff-export--work-packages]]
        * [[XLIFF import + log|ingesting#xliff-import--log]]
    + [[Translation workflow integration|ingesting#translation-workflow-integration-client-approval-proofreading]]
        * [[Roles|ingesting#roles]]
            * [[workflow roles|ingesting#workflow-roles]]
            * [[project roles|ingesting#project-roles]]
        * [[Client approval|ingesting#client-approval]]
    + [[Entry level exclusion|ingesting#entry-level-exclusion]]
    + [[Page freeze and Dictionary Freeze|ingesting#page-freeze-and-dictionary-freeze]]
+ [[Translation memory|ingesting#translation-memory-populate-and-confirm]]  
    * [[Populate|ingesting#populate]]
    * [[Concordance search|ingesting#concordance-search]]
    * [[Inter-availability|ingesting#inter-availability]]
+ [[Pre-translation|ingesting#pre-translation-with-a-tm]]
+ [[Layout issues|ingesting#layout-issues-text-expansion-rtl]]
+ [[Localization of resources|ingesting#localization-of-resources]]

##Scanning  

Scanning is practically extracting content from the website for translation. Ideally it is done after Discovery, when you already have a clear idea on what to translate, and maybe a priority list as well. It is always a good idea to start with limited content, and use an incremental model to widen the scope of  translated pages.  
  
| Scanning |
|-------------|
|[[https://github.com/easyling/public/wiki/img/scan.jpg|alt=Scanning]]|  
  
You can initiate Scanning under Content. The process is similar to Discovery, but this time content is stored, and this process costs 2EUR per thousand *source* words. Once again, you will receive an e-mail notification once content extraction is ready. You will again receive a list of URL addresses, and the status of the pages will change to **NEW** after extraction. 

| Scanning |
|-------------|
|[[https://github.com/easyling/public/wiki/img/scan_list.jpg|alt=Scanning]]|  
  
 
### Scan vs Discovery vs Preview (real-time ingestion)

Discovery does not extract or store content. It is used for merely statistical purposes - such as providing a word count, or mapping a site's URL structure.
A Scan writes into the database. It extracts and stores the source content.  

When you visit a page with the preview proxy, real-time ingestion occurs.
Pages with new content downloaded through the proxy will be ingested automatically. When Easyling encounters content without matching source entries, it will create a new entry - new content will show up. Read below for ways to circumvent bleed through in these cases.  
  
###Scanning/Discovery of a single language on multi-language sites  
  
How to set Scanning/Discovery to a single language on a multi-lingual site depends on how the different languages are handled by the website - and also on your available resources.

If the languages are on different subdomains (like "**es.**example.com" and "**de.**example.com"), you can simply create the project for the subdomain corresponding the language you need as a source. 

If they are on subpaths (such as "example.com/es" and "example.com/en"), you can use the Rule Editor in Easyling (the "gear" icon to the left of the search field on the Pages list) to include only the appropriate "**/lg**" path, and no other language paths will be considered.

Alternatively, if you have a subscription to the **Google Translate API**, you can use its language detection feature to detect the language of each page visited, and instruct Easyling to process only those that match the source language of the project.   
**Please note that Google Translate API is a paying service.**

### Cache (Source, Target, Keep)

After running a Scan and making sure everything is in order, it's the perfect time to build source cache to avoid future bleed through.  
  

| Build source cache |
|-------------|
|[[https://github.com/easyling/public/wiki/img/build_source_cache.jpg|alt=Build source cache]]|  
  
 
**Source cache** will take a snapshot of the site, and use that to serve any further requests.
Source cache stores CSS and HTML. Easyling does not store images, form data, etc.
When a website owner removes images from a banner slideshow for example, even if a Source cache is live and serving, the images are removed and they will show up as missing.

Target and Keep cache:
If you think of Source cache as input, then Target (formerly Binary) cache is the output - it's the translated page at the end of the translation process. The **Target cache**'s primary goal is to speed up the site.
**Keep cache**'s primary goal is to prevent premature translations from appearing on the site in question - even if the source site changes unexpectedly, Easyling will keep serving the Target cache's contents, until the cache is cleared, maintaining the illusion of a fully translated site.  
  
It is now possible to use several Source and Target caches, combined with Keep cache strategy, to serve fully translated content to target-language users, without compromising the freedom to add new content to the original site and the translation workflow. More information [here](https://github.com/easyling/public/wiki/multicache).


##Translation  
Once you have the content, you can start translating right away. For the translation process you can either use the built-in online editor, or you can export the extracted content for translation in your preferred CAT tool.  
  
With easyling you don't have any limitations on the number of target languages; you can add as many as required, on the project Dashboard, under Languages.  
  
| Adding a target language|
|-------------|
|[[https://github.com/easyling/public/wiki/img/add_target_language.jpg|alt=Add target language]]|   
  
###Using the online editor 
Right after scanning you can open the online editor from the Dashboard, by selecting the **Translation in list view** or the **Highlight view** option next to the target language.  
  
| Opening the text for online translation|
|-------------|
|[[https://github.com/easyling/public/wiki/img/dashboard_translate.jpg|alt=Open for translation]]|  
  
You can also open the pages for online translation from **Content / Pages** list. Please note that the **Translation in list view** and the **Highlight view** options are only available if you select one of the target languages under **Language**. By default it is set to the source language, to avoid confusion in case of several target languages.  
  
| Opening the text for online translation|
|-------------|
|[[https://github.com/easyling/public/wiki/img/scan_list_target.jpg|alt=Open for translation]]|  
  
The online editor is called Workbench. Although the recommended workflow is to use an external CAT-tool for translation and then do in-context post-editing and review online, our editor still offers very powerful features. It has two views: **List view** and **Highlight view**. 

#####List view  
List-view is a simple editor that you can use for translation. It takes care of the tags for you, to preserve the integrity of the code. You can, of course, use the project translation memory, and you can also import your own translation memories into the project. In List view you can take advantage of several other functions, like various filtering options, bulk operations and pre-translation.  
  
| List view|
|-------------|
|[[https://github.com/easyling/public/wiki/img/listView.jpg|alt=List view]]|  

#####Highlight view  
  
The Highlight view allows for in-context review and post-editing. It shows exactly how the website would look with the translation at its current state - and as such, it might reveal some issues that need attention - like text length, images, etc.  
Please note that some sites might interfere with the Highlight view's operation via their internal JavaScript defense mechanisms, and render it inoperable. However, this does not affect the translation itself, and the List view remains fully functional.
 

###Using your preferred CAT tool for translation  
As easyling supports the standard XLIFF format, you can export a bilingual file for translation in an external CAT tool. The available export formats are standard XLIFF and CSV, and some pre-configured export options are also available  for the most commonly used CAT-tools.  
  
  
| XLIFF export|
|-------------|
|[[https://github.com/easyling/public/wiki/img/export_XLIFF.jpg|alt=XLIFF export]]|  

Once translation is ready, you can import the translated XLIFF back to review and check the layout on the online editor interface in Highlight View, and make all the necessary correction.
  
##### XLIFF export + work packages

You can export the content for translation right away, or you can choose to create a work package first. By creating a work package you can take advantage of several filtering options for the content to be exported, so work package generation is the recommended method for handling exports.  
You can create a work package under Content / Work packages by clicking the "+" icon, Add new work package. You will receive an e-mail notification when your package is ready. 

| Add new work package|
|-------------|
|[[https://github.com/easyling/public/wiki/img/package.jpg|alt=Add new work package]]|  

Once you create a work package, after naming it Easyling creates an internal package in our database which then may be be filtered further. 
Once a Work package is generated it becomes accessible in other parts of Easyling. Just to name one, you can filter for Work packages in the Workbench, making it easier to edit only select content - like entries translated by MT solutions. 
Work packages can be exported as XLIFF. Exports can be done automatically on creation, or manually via the work packages menu.  
  
| Creating packages|
|-------------|
|[[https://github.com/easyling/public/wiki/img/package_create.jpg|alt=Creating packages]]| 

When creating a work package you can filter for several aspects. You can create work packages from select pages or folders, but you also have the option to create a separate work package for every page.  

A timeline can also be set. This can range from project creation to the latest action taken on the project.
This lets you filter for content picked up in a desired time-frame.

##### XLIFF import + log

When the translation of your XLIFF is ready, you can import the file back under Content / Import translation. You can import your files one-by-one, or several files in one single .ZIP file. When the import is done an email is sent out containing an import log.  
  
| Import XLIFF|
|-------------|
|[[https://github.com/easyling/public/wiki/img/import_XLIFF.jpg|alt=Import XLIFF]]|  

Usually the import log only consists of two lines: import started and import finished.
However the log can be of great use should anything go wrong during an import. (See [import errors](https://github.com/easyling/public/wiki/import-errors))

Using the log, you can search for a problematic segment in the XLIFF imported by searching for it's unique ID, the TM key. 

Here's an example log containing an error:

````
info Processing www.somedomain.com_en-US_projectcode_1432654611173.xlf
error The XML structure has been changed so much that it is now unmappable from the source (projectcode_tm:m+vULvNWZF5teJg4zV8q5RV4frz0HYjyBOWeeQEkBdc=mJAJOo+O1NoLJDdf+n1AI5eE3u9lBEqLcLyqDjhi/s4=)
````

The XML structure has been changed so much that it is now unmappable from the source usually means that the tag placement is does not match the source. 
Searching for the TM key in the XLIFF in question will help you identify the problematic segment, and hopefully fix it. Comparing the source and the target against each other usually reveals the problem.

The TM key is the string which comes after the 'projectcode_tm:', in this case: 
`m+vULvNWZF5teJg4zV8q5RV4frz0HYjyBOWeeQEkBdc=mJAJOo+O1NoLJDdf+n1AI5eE3u9lBEqLcLyqDjhi/s4=`

A good online tool for comparing texts: 
* http://text-compare.com

### Translation Workflow integration (client approval, proofreading)
Easyling offers 4 different pre-defined workflow options:  
- Simple translation  
- Translation + Proofreading  
- Translation + Proofreading + Client approval  
- Translation + 2xProofreading + Client approval  
    
| Translation workflow|
|-------------|
|[[https://github.com/easyling/public/wiki/img/translation_workflow.jpg|alt=Translation workflow]]|
  
You can select the appropriate workflow on the Dashboard, under Project workflow. This setting can be changed at any stage of the project, and the available roles will be determined by this workflow setting.  
  
You can invite as many participants to the translation project as needed,from the Dashboard / Sharing settings. When you send the invitation, you can add several settings that determine the rights of the user you invite, such as: role, assigned languages, features, workflow role(s). You can also enable e-mail notifications by checking the notification icon in the last column.    
    
| Invite|
|-------------|
|[[https://github.com/easyling/public/wiki/img/invite.jpg|alt=Invite]]|  

#### Roles
######workflow roles
The translation workflow in Easyling is split into a maximum of four steps:  
**Translation** (marked by a T and the color yellow),  
two steps of **Proofreading** (first and second marked by a P and Q, and the colors cyan and violet, respectively), and  
**Client approval** (marked by the letter C and the color aqua).  
You can specify these workflow roles when you invite users, and you can also edit them at any later stage under Dashboard / Sharing settings.  Any user may be assigned any combination of these steps, useful for restricting access to entries in the List View.  
  
| Workflow roles|
|-------------|
|[[https://github.com/easyling/public/wiki/img/invite_roles.jpg|alt=Workflow roles]]| 
  
######Project roles
Based on the project features that are available for a user, the following project ropes are available:  

* **Owner**: Every project has an owner, who has unlimited powers over the project: the owner may add or remove anyone on the project, edit any entry in any language, including adding new languages, any change any setting, including the advanced ones. There can only be one owner on a project, but owners may renounce ownership, designating another user and setting their own privileges.
* **Customer** (see next section below also): Customers are designated by the Customer role, and are intended to be representatives of the customer exercising oversight over the content for translation. This role is read-only, meaning despite the target language added to the user, they are unable to actually edit the translation, instead, they are able to move pending segments to either the approved or the excluded state using the “Manage segments” item in the Content menu.
* **Linguist**s are designated using the Simplified Dashboard feature: this limits the user’s access to the dashboard and the Content menu, only permitting segment editing, and only in their designated language and phase. Linguists can also receive notification emails on project updates, and may be given the power to import/export XLIFF files.
* **Contributor**s are the default users, capable of editing any entry in their selected language and workflow step, but are prevented from doing anything else on the project. They may receive notification emails and project update emails, but they may not edit their features, nor invite anyone else, nor access any of the advanced settings.
* **Project Manager**s are designated by their power to invite others onto the project. Other features and roles can be added as well, but care must be exercised not to include other, conflicting roles, which could re-restrict their access.
* **Advanced Project Manager**s are designated by the eponymous feature. They are given the power to edit languages, as well as any entry in the project, and editing most setting, up to, and including, the URL inclusion-exclusion rules. However, they cannot change segmentation settings, publishing settings, and certain advanced settings.
* **Admin**s are designated by their Backup Owner role. Their powers equal that of project owners, being able to change any setting and entry, adding or removing users, and modifying the language settings.  

You can specify these project roles when you invite people to participate by enabling the appropriate features, and you can also modify them at any later stage under Dashboard / Sharing settings. 
   
| Project roles|
|-------------|
|[[https://github.com/easyling/public/wiki/img/invite_features.jpg|alt=Project roles]]|   

#### Client approval

Sometimes there is need for the client to view and check new segments before they enter the translation workflow.

In the Advanced Settings menu, default state of new segments can be set to the following:
- Pending
- Excluded
- Approved

When set to Pending or Excluded, new segments picked up will acquire that state automatically and manual approval is needed.
In the Sharing Settings menu, the customer role can be assigned for this purpose.
Important: The client role is read-only. Anyone assigned this role won't be able to edit content, but approve them for translation. If you are unable to edit segments on the Workbench, please check Sharing Settings first.

#### Entry level exclusion

There are three translation states that segments can be set to: approved, excluded and pending. 
The customer role under Dashboard / Sharing Settings is used to give the client access to approve segments. The customer role is a read-only role. 

Clicking the Manage Segments link will show Externalized entries only. The client can choose to approve them for translation, or leave them out of the process.
This feature is useful, when the client requests to control what goes into the translation process.

#### Page Freeze and Dictionary Freeze

These two functions go hand-in-hand. Page freeze prevents picking up pages and adding them to the pages list.
TM freeze prevents addition of new content, when it's turned on no new content makes it to the dictionary.

See this tutorial for more information on freezes: http://lesson102.tutorial.easyling.com/

### Translation Memory (populate and confirm)

You can create your own TMs in Easyling on the Dashboard, under Translation memory.  
  
| Create translation memory|
|-------------|
|[[https://github.com/easyling/public/wiki/img/create_TM.jpg|alt=Create translation memory]]|   

The translation memory has no language restrictions, so it can handle as many languages as easyling offers, and it can be used in any project. Please note that by default no translation memory is created, so you have to create it manually, and assign to the project where you intend to use it. A translation memory can be assigned only by the person who created the memory (the owner), and only to projects where the translation memory owner is the project owner or has backup owner project role.  
using a translation memory is optional, but it has clear advantages. Without a translation memory you can take advantage only of 102% matches, you can't import your own translation memories for use in the project. It is also useful when transferring from a staging site's project to a live site's project.

######Populate:
Translation memory population is done with the populate button. After clicking Populate, all previously translated content from the project is pushed into the TM.
  
| Populate translation memory|
|-------------|
|[[https://github.com/easyling/public/wiki/img/tm_options.jpg|alt=Populate translation memory]]|   

Easyling can then export the TM into a standard TMX file to be integrated into your offline TMs, while the same TMX standard can be used to import your TM and make use of it within Easyling.

######Concordance search:
You can input a search string in the "Search for suggestions" text area, under the Translation Memory menu. Suggestions also come up in the Workbench.  

######Inter-availability:
Translation memories created by user under a project can be attached to another project (where the same user is owner or backup owner) without the need to export and import.


#### Pre-translation (with a TM)

Easyling can use translation memories to aid in the pre-translation of the site. Memories can be imported from standards-compliant TMX files, or can be populated from the project itself. Once a memory has been created, it will remain accessible to the user across projects, to be used for pre-translation. Memories can also be exported in the same TMX format they are imported in.  
  
| Pre-translation|
|-------------|
|[[https://github.com/easyling/public/wiki/img/pre-translate.jpg|alt=Pre-translation]]|   

During pre-translation, confidence level thresholds can be set for using the memory contents, as well as for automatically confirming these entries. Several memories can be assigned to a given project, and pre-translation will use all of them at once to draw translations from, however, only the default memory can be written to on the project.



### Layout issues (text expansion, RTL)

Easyling can inject custom CSS and JS to the proxied sites. 
The injection applies to every single page served by Easyling.

CSS Editor: Easyling can be used to insert locale-specific CSS rules into the site being served. The most common use of this feature is to alter the writing direction for non-Latin scripts, such as Arabic.

JavaScript Editor: the JavaScript edited here is inserted into the `<head>` element of every page being served through Easyling. By default, it does not replace any previously present `<script>` elements, being inserted as its own element, but can be used to modify the page behavior in many ways.

Both injected JavaScript and CSS are placed at the very end of the `<head>`, thus can be used to override earlier rules and logic.  
  
###Scanning/Discovery of a single language on multi-language sites  
  
It depends on how the different languages are handled by the website, and also on your available resources.

If the languages are on different subdomains (like "**es.**example.com" and "**de.**example.com"), you can simply create the project for the subdomain corresponding the language you need as a source. 

If they are on subpaths (such as "example.com/es" and "example.com/en"), you can use the Rule Editor in Easyling (the "gear" icon to the left of the search field on the Pages list) to include only the appropriate "**/lg**" path, and no other language paths will be considered.

Alternatively, if you have a subscription to the **Google Translate API**, you can use its language detection feature to detect the language of each page visited, and instruct Easyling to process only those that match the source language of the project.   
**Please note that Google Translate API is a paying service.**
### Cache (Source, Target, Keep)

After running a Scan and making sure everything is in order, it's the perfect time to build source cache to avoid future bleed through.  
  

| Build source cache |
|-------------|
|[[https://github.com/easyling/public/wiki/img/build_source_cache.jpg|alt=Build source cache]]|  
  
 
**Source cache** will take a snapshot of the site, and use that to serve any further requests.
Source cache stores CSS and HTML. Easyling does not store images, form data, etc.
When a website owner removes images from a banner slideshow for example, even if a Source cache is live and serving, the images are removed and they will show up as missing.

Target and Keep cache:
If you think of Source cache as input, then Target (formerly Binary) cache is the output - it's the translated page at the end of the translation process. The **Target cache**'s primary goal is to speed up the site.
**Keep cache**'s primary goal is to prevent premature translations from appearing on the site in question - even if the source site changes unexpectedly, Easyling will keep serving the Target cache's contents, until the cache is cleared, maintaining the illusion of a fully translated site.  
  
It is now possible to use several Source and Target caches, combined with Keep cache strategy, to serve fully translated content to target-language users, without compromising the freedom to add new content to the original site and the translation workflow. More information [here](https://github.com/easyling/public/wiki/multicache).


##Translation  
Once you have the content, you can start translating right away. For the translation process you can either use the built-in online editor, or you can export the extracted content for translation in your preferred CAT tool.  
  
With easyling you don't have any limitations on the number of target languages; you can add as many as required, on the project Dashboard, under Languages.  
  
| Adding a target language|
|-------------|
|[[https://github.com/easyling/public/wiki/img/add_target_language.jpg|alt=Add target language]]|   
  
###Using the online editor 
Right after scanning you can open the online editor from the Dashboard, by selecting the **Translation in list view** or the **Highlight view** option next to the target language.  
  
| Opening the text for online translation|
|-------------|
|[[https://github.com/easyling/public/wiki/img/dashboard_translate.jpg|alt=Open for translation]]|  
  
You can also open the pages for online translation from **Content / Pages** list. Please note that the **Translation in list view** and the **Highlight view** options are only available if you select one of the target languages under **Language**. By default it is set to the source language, to avoid confusion in case of several target languages.  
  
| Opening the text for online translation|
|-------------|
|[[https://github.com/easyling/public/wiki/img/scan_list_target.jpg|alt=Open for translation]]|  
  
The online editor is called Workbench. Although the recommended workflow is to use an external CAT-tool for translation and then do in-context post-editing and review online, our editor still offers very powerful features. It has two views: **List view** and **Highlight view**. 

#####List view  
List-view is a simple editor that you can use for translation. It takes care of the tags for you, to preserve the integrity of the code. You can, of course, use the project translation memory, and you can also import your own translation memories into the project. In List view you can take advantage of several other functions, like various filtering options, bulk operations and pre-translation.  
  
| List view|
|-------------|
|[[https://github.com/easyling/public/wiki/img/listView.jpg|alt=List view]]|  

#####Highlight view  
  
The Highlight view allows for in-context review and post-editing. It shows exactly how the website would look with the translation at its current state - and as such, it might reveal some issues that need attention - like text length, images, etc.  
Please note that some sites might interfere with the Highlight view's operation via their internal JavaScript defense mechanisms, and render it inoperable. However, this does not affect the translation itself, and the List view remains fully functional.
 

###Using your preferred CAT tool for translation  
As easyling supports the standard XLIFF format, you can export a bilingual file for translation in an external CAT tool. The available export formats are standard XLIFF and CSV, and some pre-configured export options are also available  for the most commonly used CAT-tools.  
  
  
| XLIFF export|
|-------------|
|[[https://github.com/easyling/public/wiki/img/export_XLIFF.jpg|alt=XLIFF export]]|  

Once translation is ready, you can import the translated XLIFF back to review and check the layout on the online editor interface in Highlight View, and make all the necessary correction.
  
##### XLIFF export + work packages

You can export the content for translation right away, or you can choose to create a work package first. By creating a work package you can take advantage of several filtering options for the content to be exported, so work package generation is the recommended method for handling exports.  
You can create a work package under Content / Work packages by clicking the "+" icon, Add new work package. You will receive an e-mail notification when your package is ready. 

| Add new work package|
|-------------|
|[[https://github.com/easyling/public/wiki/img/package.jpg|alt=Add new work package]]|  

Once you create a work package, after naming it Easyling creates an internal package in our database which then may be be filtered further. 
Once a Work package is generated it becomes accessible in other parts of Easyling. Just to name one, you can filter for Work packages in the Workbench, making it easier to edit only select content - like entries translated by MT solutions. 
Work packages can be exported as XLIFF. Exports can be done automatically on creation, or manually via the work packages menu.  
  
| Creating packages|
|-------------|
|[[https://github.com/easyling/public/wiki/img/package_create.jpg|alt=Creating packages]]| 

When creating a work package you can filter for several aspects. You can create work packages from select pages or folders, but you also have the option to create a separate work package for every page.  

A timeline can also be set. This can range from project creation to the latest action taken on the project.
This lets you filter for content picked up in a desired time-frame.

##### XLIFF import + log

When the translation of your XLIFF is ready, you can import the file back under Content / Import translation. You can import your files one-by-one, or several files in one single .ZIP file. When the import is done an email is sent out containing an import log.  
  
| Import XLIFF|
|-------------|
|[[https://github.com/easyling/public/wiki/img/import_XLIFF.jpg|alt=Import XLIFF]]|  

Usually the import log only consists of two lines: import started and import finished.
However the log can be of great use should anything go wrong during an import. (See [import errors](https://github.com/easyling/public/wiki/import-errors))

Using the log, you can search for a problematic segment in the XLIFF imported by searching for it's unique ID, the TM key. 

Here's an example log containing an error:

````
info Processing www.somedomain.com_en-US_projectcode_1432654611173.xlf
error The XML structure has been changed so much that it is now unmappable from the source (projectcode_tm:m+vULvNWZF5teJg4zV8q5RV4frz0HYjyBOWeeQEkBdc=mJAJOo+O1NoLJDdf+n1AI5eE3u9lBEqLcLyqDjhi/s4=)
````

The XML structure has been changed so much that it is now unmappable from the source usually means that the tag placement is does not match the source. 
Searching for the TM key in the XLIFF in question will help you identify the problematic segment, and hopefully fix it. Comparing the source and the target against each other usually reveals the problem.

The TM key is the string which comes after the 'projectcode_tm:', in this case: 
`m+vULvNWZF5teJg4zV8q5RV4frz0HYjyBOWeeQEkBdc=mJAJOo+O1NoLJDdf+n1AI5eE3u9lBEqLcLyqDjhi/s4=`

A good online tool for comparing texts: 
* http://text-compare.com

### Translation Workflow integration (client approval, proofreading)
Easyling offers 4 different pre-defined workflow options:  
- Simple translation  
- Translation + Proofreading  
- Translation + Proofreading + Client approval  
- Translation + 2xProofreading + Client approval  
    
| Translation workflow|
|-------------|
|[[https://github.com/easyling/public/wiki/img/translation_workflow.jpg|alt=Translation workflow]]|
  
You can select the appropriate workflow on the Dashboard, under Project workflow. This setting can be changed at any stage of the project, and the available roles will be determined by this workflow setting.  
  
You can invite as many participants to the translation project as needed,from the Dashboard / Sharing settings. When you send the invitation, you can add several settings that determine the rights of the user you invite, such as: role, assigned languages, features, workflow role(s). You can also enable e-mail notifications by checking the notification icon in the last column.    
    
| Invite|
|-------------|
|[[https://github.com/easyling/public/wiki/img/invite.jpg|alt=Invite]]|  

#### Roles
######workflow roles
The translation workflow in Easyling is split into a maximum of four steps:  
**Translation** (marked by a T and the color yellow),  
two steps of **Proofreading** (first and second marked by a P and Q, and the colors cyan and violet, respectively), and  
**Client approval** (marked by the letter C and the color aqua).  
You can specify these workflow roles when you invite users, and you can also edit them at any later stage under Dashboard / Sharing settings.  Any user may be assigned any combination of these steps, useful for restricting access to entries in the List View.  
  
| Workflow roles|
|-------------|
|[[https://github.com/easyling/public/wiki/img/invite_roles.jpg|alt=Workflow roles]]| 
  
######Project roles
Based on the project features that are available for a user, the following project ropes are available:  

* **Owner**: Every project has an owner, who has unlimited powers over the project: the owner may add or remove anyone on the project, edit any entry in any language, including adding new languages, any change any setting, including the advanced ones. There can only be one owner on a project, but owners may renounce ownership, designating another user and setting their own privileges.
* **Customer** (see next section below also): Customers are designated by the Customer role, and are intended to be representatives of the customer exercising oversight over the content for translation. This role is read-only, meaning despite the target language added to the user, they are unable to actually edit the translation, instead, they are able to move pending segments to either the approved or the excluded state using the “Manage segments” item in the Content menu.
* **Linguist**s are designated using the Simplified Dashboard feature: this limits the user’s access to the dashboard and the Content menu, only permitting segment editing, and only in their designated language and phase. Linguists can also receive notification emails on project updates, and may be given the power to import/export XLIFF files.
* **Contributor**s are the default users, capable of editing any entry in their selected language and workflow step, but are prevented from doing anything else on the project. They may receive notification emails and project update emails, but they may not edit their features, nor invite anyone else, nor access any of the advanced settings.
* **Project Manager**s are designated by their power to invite others onto the project. Other features and roles can be added as well, but care must be exercised not to include other, conflicting roles, which could re-restrict their access.
* **Advanced Project Manager**s are designated by the eponymous feature. They are given the power to edit languages, as well as any entry in the project, and editing most setting, up to, and including, the URL inclusion-exclusion rules. However, they cannot change segmentation settings, publishing settings, and certain advanced settings.
* **Admin**s are designated by their Backup Owner role. Their powers equal that of project owners, being able to change any setting and entry, adding or removing users, and modifying the language settings.  

You can specify these project roles when you invite people to participate by enabling the appropriate features, and you can also modify them at any later stage under Dashboard / Sharing settings. 
   
| Project roles|
|-------------|
|[[https://github.com/easyling/public/wiki/img/invite_features.jpg|alt=Project roles]]|   

#### Client approval

Sometimes there is need for the client to view and check new segments before they enter the translation workflow.

In the Advanced Settings menu, default state of new segments can be set to the following:
- Pending
- Excluded
- Approved

When set to Pending or Excluded, new segments picked up will acquire that state automatically and manual approval is needed.
In the Sharing Settings menu, the customer role can be assigned for this purpose.
Important: The client role is read-only. Anyone assigned this role won't be able to edit content, but approve them for translation. If you are unable to edit segments on the Workbench, please check Sharing Settings first.

#### Entry level exclusion

There are three translation states that segments can be set to: approved, excluded and pending. 
The customer role under Dashboard / Sharing Settings is used to give the client access to approve segments. The customer role is a read-only role. 

Clicking the Manage Segments link will show Externalized entries only. The client can choose to approve them for translation, or leave them out of the process.
This feature is useful, when the client requests to control what goes into the translation process.

#### Page Freeze and Dictionary Freeze

These two functions go hand-in-hand. Page freeze prevents picking up pages and adding them to the pages list.
TM freeze prevents addition of new content, when it's turned on no new content makes it to the dictionary.

See this tutorial for more information on freezes: http://lesson102.tutorial.easyling.com/

### Translation Memory (populate and confirm)

You can create your own TMs in Easyling on the Dashboard, under Translation memory.  
  
| Create translation memory|
|-------------|
|[[https://github.com/easyling/public/wiki/img/create_TM.jpg|alt=Create translation memory]]|   

The translation memory has no language restrictions, so it can handle as many languages as easyling offers, and it can be used in any project. Please note that by default no translation memory is created, so you have to create it manually, and assign to the project where you intend to use it. A translation memory can be assigned only by the person who created the memory (the owner), and only to projects where the translation memory owner is the project owner or has backup owner project role.  
using a translation memory is optional, but it has clear advantages. Without a translation memory you can take advantage only of 102% matches, you can't import your own translation memories for use in the project. It is also useful when transferring from a staging site's project to a live site's project.

######Populate:
Translation memory population is done with the populate button. After clicking Populate, all previously translated content from the project is pushed into the TM.
  
| Populate translation memory|
|-------------|
|[[https://github.com/easyling/public/wiki/img/tm_options.jpg|alt=Populate translation memory]]|   

Easyling can then export the TM into a standard TMX file to be integrated into your offline TMs, while the same TMX standard can be used to import your TM and make use of it within Easyling.

######Concordance search:
You can input a search string in the "Search for suggestions" text area, under the Translation Memory menu. Suggestions also come up in the Workbench.  

######Inter-availability:
Translation memories created by user under a project can be attached to another project (where the same user is owner or backup owner) without the need to export and import.


#### Pre-translation (with a TM)

Easyling can use translation memories to aid in the pre-translation of the site. Memories can be imported from standards-compliant TMX files, or can be populated from the project itself. Once a memory has been created, it will remain accessible to the user across projects, to be used for pre-translation. Memories can also be exported in the same TMX format they are imported in.  
  
| Pre-translation|
|-------------|
|[[https://github.com/easyling/public/wiki/img/pre-translate.jpg|alt=Pre-translation]]|   

During pre-translation, confidence level thresholds can be set for using the memory contents, as well as for automatically confirming these entries. Several memories can be assigned to a given project, and pre-translation will use all of them at once to draw translations from, however, only the default memory can be written to on the project.



### Layout issues (text expansion, RTL)

Easyling can inject custom CSS and JS to the proxied sites. 
The injection applies to every single page served by Easyling.

CSS Editor: Easyling can be used to insert locale-specific CSS rules into the site being served. The most common use of this feature is to alter the writing direction for non-Latin scripts, such as Arabic.

JavaScript Editor: the JavaScript edited here is inserted into the `<head>` element of every page being served through Easyling. By default, it does not replace any previously present `<script>` elements, being inserted as its own element, but can be used to modify the page behavior in many ways.

Both injected JavaScript and CSS are placed at the very end of the `<head>`, thus can be used to override earlier rules and logic.  
  
###Localization of resources
You have the option to replace images, downloadable files and other resources with their localized version. Please note that the content of these resources is not extracted for translation, so you have to translate / edit them separately.

+ Please make sure that you see the appropriate target language selected on the left side menu.
+ Navigate to the original resource in the **Resources** view of the **Content** section. 
+ Hover over the thumbnail of the resource. A green '+' icon should appear.
+ Click this icon. It marks the image as 'localizable', i.e. a candidate for replacement.
+ Select the replacement file and upload it. It will immediately replace the original, and the new resource will show up on te translated site.
+ Check the Preview to see if the image was replaced properly.
+ Repeat these steps for all images and all target languages that need localized versions.  
***Please note that you can replace only 1 resource, for 1 target language at one time.***