
+ [Dashboard](Menu-overview#dashboard)

   - [Website settings](Menu-overview#website-settings)

   - [Project statistics](Menu-overview#project-statistics)

   - [Alarm](Menu-overview#alarm)
  
   - [Audit log](Menu-overview#audit-log)  

   - [Sharing settings](Menu-overview#sharing-settings)

   - [Link projects](Menu-overview#link-projects)

   - [Page cache](Menu-overview#page-cache)

   - [Path settings](Menu-overview#path-settings)

   - [Advanced settings](Menu-overview#advanced-settings)
  
   - [Translation memory](Menu-overview#translation-memory)

   - [Pre-translate](Menu-overview#pre-translate)

   - [Auto pre-translate](Menu-overview#auto-pre-translate)

   - [Delete project](Menu-overview#delete-project)

+ [Discovery](Menu-overview#discovery)
  
   - [Resources](Menu-overview#resources)

   - [External links](Menu-overview#external-links)

+ [Content](Menu-overview#content)

   - [Pages](Menu-overview#pages)

   - [Resources](Menu-overview#resources)

   - [External links](Menu-overview#external links)

   - [Manage segments](Menu-overview#manage-segments)

   - [Work packages](Menu-overview#work-packages)

   - [Import translation](Menu-overview#import-translation)

   - [Export translation](Menu-overview#export-translation)

   - [Previous exports](Menu-overview#previous-exports)
  
+ [Page modifiers](Menu-overview#page-modofiers)

   - [CSS editor](Menu-overview#css-editor)
 
   - [JavaScript editor](Menu-overview#javascript-editor)
 
   - [Content override](Menu-overview#content-override)
  
+ [Publish website](Menu-overview#publish-website)

   - [Domain settings](Menu-overview#domain-settings)

   - [Language selector](Menu-overview#language-selector)
  
   - [Wordpress plugin](Menu-overview#wordpress-plugin)
  

###Dashboard

Dashboard is available right after you create or select your project, and this is where you have access to your project-specific settings.
You have 11 menu items under Dashboard, and the most important project settings are available on the main page of Dashboard. 

#####Website settings

**Project alias:** you can give a name to your project that is easy to remember. It is very useful when you need to handle several projects from the same account.

**Website address:** this is the URL of the website linked to your project. You can't change it.

**Alternative domains:** by default content is only collected from pages where the domain name matches exactly the pattern visible in the 'website address' filed. However, in many cases content is available in slightly different domain names, such as www.domain.com and domain.com, and links are mixed up. For such cases you can instruct the proxy to process pages from the other domain as well. This works well only if the content is available on both domains.

**Basic authentication:** If the website served under http:// protocol is login-protected, you can enter the user name and password here, and the proxy will automatically use these login credentials when accessing the website.
Please note that it works only for basic authentication; a different method shall be applied for websites served under secure https:// protocol

**Project workflow:** here you can select one of the pre-defined project workflows for your project. The available options include:  
- simple translation  
- translation + proofreading  
- translation + proofreading + client approval  
- translation + 2xproofreading + client approval  

You can find the explanation of these roles in the Workflow overview section, under [Workflow roles](ingesting#workflow-roles)

**Staging domains**  
You can list the domain names you intend to use as staging domains during your website translation work.

**Languages**  
**Website language**: here you can see the source language of the website you specified. It can be changed, if needed, but please note that changing the source language will render all previous XLIFF exports invalid, as languages will not match.  
**Translate to:** here you can add the required target languages. There is no limitation as regards the number of languages, and for each language you have to choose the sublanguage or locale as well. So if you are translating the website to French, French-Canada and French-France are treated as 2 separate target languages.  

Please note that charges are based on ***source*** language wordcount, so it doesn't impose any extra cost on you, and if your CAT supports this option, you can use the same TM for both variants. At the same time it also gives you the potential to localise the translated content to your target audience, and show different content in Frech to visitors from France and Canada.

#####Project statistics
The **Project Statistics** shows you the proxy usage in the specified time interval. You can check Page Views, Page Writes, and Words added and translated. The statistics cover usage in live and preview proxy modes, discoveries, scans and SEO robot traffic. If you enter a Google Analytics Universal Tracking ID, you can get a detailed overview in Analytics of your actual site usage, broken down to languages, countries, etc. It is also possible to export your statistics for the desired period; again, you receive an e-mail notification once export is ready.  
  
#####Alarm
You can set up various Alarm conditions, like excessive use of memory and page views, for triggering increased usage notification e-mails. This way you have the option to check in and intervene, if necessary, before an error generates unnecessary costs. the Snooze timer is set to 60 minutes by default, but you can change it to any comfortable time, not less than 15 minutes.  
  
#####Audit log  
The audit log shows you all activities in a project. You can see who did what and when, and the outcome of the activity. 
If you have several people working on the project, please avoid using a shared account. For security reasons and tracking purposes it is always best if all users log in with their own e-mail addresses.  
  
#####Sharing settings
You can invite contributors to your project under Sharing settings, by typing in their e-mail addresses. For each person invited you can specify the languages, workflow and project roles, enable / disable certain features, and select if you would like to send automatic e-mail notification about project activities. Any setting can later be modified.  
It is also possible to re-assign project ownership. Once the new project owner accepts the invitation, the original project owner becomes a backup owner.  
(You can find detailed information on the available project and workflow roles under [Roles](ingesting#roles).)  
  
#####Link projects
If you are Owner in several different projects, you can link them together. This linking must be bi-directional, so if you link Project1 with Projec2 in Project1, you need to repeat this linking in Project2 as well.
By linking projects together domains pointing from one to the other are automatically mapped on the proxied versions. There are a few restrictions:  
- you can only link projects in your ownership  
- the target language has to be available in both projects for the mapping  
- mapping is only possible within the same  proxy-mode, such as live-live, or preview-preview, but not possible across different proxy modes (live-preview).

This linking can be particularly useful if the website uses solutions like HubSpot forms.  
  
#####Page cache
Page caches can be placed between the original or source website and the Proxy, this is called the source cache, and between the Proxy and the visitor of the translated site, this is called the target cache. You can also enable keep cache strategy to avoid bleedthrough  on the translated sites.
You can find detailed information on the function and use of page caches under [Multicache](multicache).

#####Path settings
Path settings is used to define certain rules based on paths, like exclusion rules, or to force public/private properties.


#####Advanced settings
The Advanced settings page offers a wide variety of settings that can enhance the operation of Easyling. These include:

**Pattern matching**
You can specify regular expressions in Easyling to handle automatically generated text. Automatically generated text (segments) tend to have a static and a dynamic part, where the latter don't need translation. To save cost and avoid source language bleed through, you can enter the Regular expression here, and texts matching the capturing group will be considered as non-translatable (translation invariant, i.e. the translation is exactly the same as the original).  
**Please note that this will not delete your existing source segments, only block adding new segments that match the specifications.**   
As an alternative, if you have access to the source, you can always use the `translate="no"` HTML5 attribute.
You can find detailed instructions on pattern matching under Discovery / pattern matching.  

Using newlines for multiple expressions has the same effect as using the Vertical Bar or Pipe Symbol (|).
Use the external Regex101 tester to test & optimize patterns on small input snippets, or our Proxy Regex tester (Chrome only) tool to test patterns in large, on content ingested and exported to CSV file.


**Freeze**  
Once the translation has been started or finished, you might want to stop adding new pages and words to your project. Easyling offers you the possibility to freeze the project pagelist and translation memory, i.e. block adding new elements. The following options are available:  
-  Freeze pagelist  
-  Handle unknown pages as externalized  
-  Freeze translation memory  
**Please note that freezing the translation memory without freezing the pagelist first would result in an error, therefore it is not permitted.** In such attempts Easyling will automatically take corrective steps.
You can find detailed information on page freeze under Discovery / Freezing.

**Group pages**  
It is possible to group automatically generated pages together and treat them as if they were a single page, if the URL of the pages matches any of the rules specified here. New pages will be translated, but will not appear in the Pages list. Please note that pages already in the list will not be removed! This is particularly useful when translating certain types of webshops, where the same (or very similar) content is served on many different URLs. 
Example: to group pages like this (`/_el/frontend/project/g3r3b1ye/advanced-settings`) together, use `/_el/frontend/project/*/advanced-settings`. The rules need to start with "/". The "*" character is wildcard.
You can find detailed information on page freeze under [Group pages](quoting#group-pages-ignore-query-parameters).

**JavaScript translation options (JSON / variables)**  
This field is available only on newly created projects, and contains the capture-group definitions used to extract attribute-value pairs from JavaScript files selected for translation / localization.  After entering the capture parameters and re-crawling the site, Easyling will display the selected JavaScript files as translatable pages in the pagelist, from where they can be selected for translation in the List View like regular pages, and any values for the selected attributes will be made available as translatable entries, which are treated identical to regular entries. Entering `“ html ”` (**Please note that the switch is separated by a space!**) after the path specification will result in Easyling applying its HTML parser to the match instead of a plain text parser, stripping out HTML markup and only offering the actual content for translation (otherwise, should the match contain markup, the translator must take care not to alter it, or risk breaking the translated site).  
The URLs providing the data must be explicitly selected using the 'Translate' button on the Resources tab in list view or with a prefix using the "Mark multiple resources as translatable" section below. JSON formatted responses to AJAX requests must be prefixed with "json.".

You can test the filter expressions with our JSON Path tester tool


**XPath Translation**  
Easyling is able to translate XML (eXtensible Markup Language) files sent by the remote server, according to the XPath standard of specifying elements of the XML structure. Similar to JavaScript translation, entering the `“ html ”` switch will result in the HTML parser being applied, while no switch will parse the match as plain text.


**Mark multiple resources as translatable**  
Mark multiple resources as translatable, using URL prefixes. **Please note that this requires fully qualified URL prefixes, including protocol, host, and possibly path structures!**  
With this feature Easyling can enforce dictionaries over multiple resources in a single rule. This is particularly useful if the site to be translated has an API (especially CREST APIs), the response of which also needs translation, and each endpoint is served on a different path. In such cases entering the root of the API here will automatically capture all responses from that path, without the need to mark them individually as translatable from the Resources menu.


**Additional remote request headers**  
If the remote server requires that certain headers be present in order to respond, by default discovery/scanning will not be possible here, as the crawler will not supply these headers. If you enter the required header here, the will be added to each and every request sent out by Easyling to the server, including the crawler requests as well, and thus enabling discovery/scanning as required.


**Additional local response headers**  
Add the following headers to each and every response the proxy sends back to browsers.


**Ignore classes**  
If certain classes of elements shouldn't be translated, they can be specified here. Element classes listed here will be treated as if they had the `<translate=no>` attribute, and will be treated as translation invariant (i.e. the translation is exactly the same as the original). You can enter the class names in a comma-separated list.


**Ignore IDs**  
Similarly to classes, you can specify certain elements to be treated as translation-invariant through their HTML IDs You can enter the required IDs in a  comma-separated list.


**Process custom HTML attributes**  
Some CMSs might employ non-standard HTML attributes on elements for styling purposes or to influence certain aspects of their operation. 
If any of these attributes contain translatable text, you can enter them in the "As text" field to get them extracted for translation. It they contain URLs that need to be mapped to the translate domain, you can use the "As link" field to force the proxy to map these non-standard link elements as well to the desired serving domain.

As text: data-content, data-text  
As link: data-src, data-link, data-url


**Tweaks**  
These features are small alterations to the general operation of Easyling. Generally, activating them is not necessary for translation, but in some cases strange server behavior or page structure may require their use. They can be enabled/disabled as required. 

These include: 
 
+ **JavaScript rewriter**: Modify fully qualified URLs in JavaScripts embedded into the HTML source to always refer to the proxied domain.  
This automated tool will re-write JavaScript files passing through the proxy, changing fully qualified URLs (beginning with "http://", containing a top-level domain, followed by a "/", and optionally any further URIs) to refer to the proxied domain instead of the original domain, thus preserving the integrity of the translation.

+ **Keep original doctype declaration**.
By default, Easyling generates an HTML5 standards compliant file to send to the client. If, for some reason, this causes problems, e.g. due to the site relying on HTML4 standards for operation, enabling this option will instruct Easyling to retain the original DOCTYPE declaration of the source page.

+  **Use HTTP GET requests for document type detection, instead of HEAD requests**.  
Some servers may return different responses to the HEAD request we use to determine document type than the GET request used to download content. Enabling this option will instruct Easyling to use GET requests for all operations, and as such, resulting in getting the correct type from the server (as far as server-side configuration allows).

+  **Detect JavaScript content type based on actual contents instead of headers**.  
JavaScript may not be explicitly declared as such on the server, being sent to the client with misleading content types. This causes Easyling to mis-identify such strings and fail to offer operations reserved for JS files. Enabling this option will force a deep check on each file sent to the client, to determine if they are indeed JavaScript code, regardless of their content type declared. 

+  **Download images through the proxy**.  
This will instruct Easyling to attempt to map all `<img src>` attributes to the proxied domain. This is particularly useful if the images are served only after authentication.
  
+  **Attempt to place tags according to punctuation when using TM-based pre-translation**.  
When using TM-based pre-translation, Easyling might come across segments where it cannot replace the XLIFF tags automatically, due to large difference between the contexts (possibly resulting from site modification). If this option is enabled, the translator process will attempt to replace XLIFF tags in accordance with their position relative to the punctuation marks within the segment. If the attempt is successful, the confidence score of the TM entry will increase by by 0.1.

+  **Translate excluded pages when viewing them in Preview mode (but still not in live serving mode)**.  
At times it might be necessary to view excluded pages as if they were translated, in order to check their layout, without actually making them available on the live site. Enabling this option allows just that. It propagates translation to the excluded pages when viewed in Preview mode, but keeping them untranslated in Live serving mode.

+  Translate `javascript:` attributes (onclick).
Easyling is capable of extracting and translating code from the `onclick` attribute of elements. This feature can be used when a site uses this attribute to store translatable content inlined into the attribute, and requires this content to be translated. Currently Easyling processes the content of only the `onclick` event; all other events in the `javascript:` attribute will be ignored.

+  Detect and handle JSON-in-string responses, like "`{\"ResponseCode\":\"BadRequest\"}`".  
+  Make content in `<script type="text/html"></script>` translatable as a whole (don't try to parse it as HTML). Useful for jQuery templating and alike.  
+  Send a canonical link http header pointing to the original page on externalized pages.


**Default state of new segments**  
By default, Easyling will add new segments during a crawl as **"Approved"**, making them immediately available for translation. However, this can be changed, if needed. Here you can change this to either of the two other options: **"Pending"** or **"Excluded"**. By changing the default status of new segments to either of these they will not be available for translation until manually approved by the project owner, one of the backup owners, or any f the users with Customer role. 
"Pending" segments are those awaiting decision whether or not to translate them. They will not be included in the exports, and will not be available for translation, unless explicitly specified otherwise. Any user with right to change segment status can move Pending segments to either of the other states.
"Excluded" segments are those marked as not requiring translation. They will not be included in the exports, and will not be available for translation, unless explicitly specified otherwise. Any user with right to change segment status can move Pending segments to either of the other states

**Manual publishing**  
This advanced project control feature gives project owners the power to block automatic publishing of new translation on the live site without their explicit instruction. Please note that this applies only to the live site, and not to Preview, where translation is immediately available.  
Once this feature is activated, new pages will not be published without intervention. However, it has no effect on pages already published.


**Force source language detection**  
Ignore project's source language setting and enforce language detection for Pre-Translate, Auto Pre-Translate and MT-based suggestion. Useful for mixed source language content website such as forums.

Force source language detection for GeoFluent
  
#####Translation memory
This is the page where you can manage the translation memories attached to your project, e.g. create and delete translation memories, add new target languages to existing memories, import or export TM content, or populate memories. You can also run a concordance search for words and phrases.  
You can find more information on translation memories and their usage under [Translation memory](ingesting#translation-memory-populate-and-confirm).
  
#####Pre-translate
You can run a pre-translation on your project with your existing translation memories or with the help of machine translation services (if enabled).  

Memories can be imported from standards-compliant TMX files, or can be populated from the project itself. Once a memory has been created, it will remain accessible to the user across projects, to be used for pre-translation. Memories can also be exported in the same TMX format they are imported in.

During pre-translation, confidence level thresholds can be set for using the memory contents, as well as for automatically confirming these entries. Several memories can be assigned to a given project, and pre-translation will use all of them at once to draw translations from, however, only the default memory can be written to on the project.  
  
#####Auto pre-translate
This option is available under Dashboard. If you already have translation memories, and/or subscription with MT providers, you can automate pre-translation of your website.  
  
#####Delete project
This option is available under Dashboard. Please note that this action can't be undone; once the project is deleted, all your project data will be permanently lost, and and there's no option available to recover them.  
**Please make sure to use Delete only if you don't need any data from your project any longer**.  
However, before deleting your project you can make an export of your project TMs for future use.  

If you accidentally deleted one of your projects, please contact support.  
  
###Discovery
Discovery collects the URL list and the word count for all individual pages of the website. Easyling will visit all the pages and follow all the links within the original domain in order to show you where the content is. As a next step, you can **exclude individual pages or entire folders** (by their URL path prefix) to get a final word and repetition count. Finally, proceed to Content to download the text for the selected pages only.

On this page you can find the **settings** overview, including:

- **Ignore queries**: Listed query parameters will be ignored. You can find a detailed explanation under [Discovery](quoting).

- **Group pages by ignoring query parameters**: Matching source segments are merged across pages in the group. You can find a detailed explanation under [Discovery](quoting).

- **Discovery cookies**: Enter the extracted cookie header to be used for Discovery in this field . You can find a detailed explanation under [Discovery](quoting).

- **Discovery page limit**: here you can specify the maximum number of pages to be discovered. By default it is set to 100; leaving the field empty would initiate Unlimited discovery. You can find a detailed explanation under [Discovery](quoting).

Under **Statistics** you can find the word- and character count of the discovered pages, as well as the number of referred external domain.  You can find a detailed explanation under [Discovery](quoting).  
Checking for JavaScript generated content can also be initiated from here. 
  
#####Pages
You can find all the discovered pages listed here. You can set up rules to include/exclude pages in a batch, or you can do so one-by-one.  
The **Start translation in Workbench / Highlight view** options menu items are available, but you can only start working after the content is extracted for translation. You can find the detailed explanation under [Discovery](quoting).  
  
#####Resources
Discovery collects external resources as well, like images, downloadable files, etc. Here, under Resources, you can mark them as translatable, i.e. mark them for replacement. Please note that Easyling does not extract the content of these resources for translation, it only provides the option to replace them with the localized version. 

#####External links
Here you can see all the links to external domains that were found during Discovery. You can replace these links with any other link that you would like to use on the translated site.  

###Content
Content is extracted by running a Scan from this page. This process is very similar to Discovery, with the exception that this time content is stored in the database. If you excluded certain pages during Discovery, Scanning will only extract content from the pages that were not excluded. 

On this page you can find the **settings** overview, including:

- **Ignore queries**: Listed query parameters will be ignored. You can find a detailed explanation under [Discovery](quoting).

- **Group pages by ignoring query parameters**: Matching source segments are merged across pages in the group. You can find a detailed explanation under [Discovery](quoting).

- **Scanning cookies**: Enter the extracted cookie header to be used for Scanning in this field . You can find a detailed explanation under [Automated scan](Automated-scan).

- **Scan page limit**: here you can specify the maximum number of pages to be discovered. By default it is set to 100; leaving the field empty would initiate Unlimited scanning. You can find a detailed explanation under [Discovery](quoting).

- **Look for changes**: You can enable automatic scanning of new content at a daily, weekly, monthly frequency, or leave it on manual scanning. You can also find all the important Scanning information below this field: date and time of last scan, Number of pages visited, time elapsed, and the result of the scan. If automatic scanning is enabled, you also find the time and date of the next scheduled scan, and here you can view scanning history as well. 

Under **Statistics** you can find the word- and character count of the discovered pages, as well as the number of referred external domain.  You can find a detailed explanation under [Discovery](quoting).  
Checking for JavaScript generated content can also be initiated from here. 
  
#####Pages
You can find all the discovered pages listed here. You can set up rules to include/exclude pages in a batch, or you can do so one-by-one.
The Start translation in Workbench / Highlight view options menu items are available, but you can only start working after the content is extracted for translation. You can find the detailed explanation under [Discovery](quoting).  
  
#####Resources
Scanning collects external resources as well, like images, downloadable files, etc. Here, under Resources, you can mark them as translatable, i.e. mark them for replacement. Please note that Easyling does not extract the content of these resources for translation, it only provides the option to replace them with the localized version.  
  
#####External links
Here you can see all the links to external domains that were found during Scanning. You can replace these links with any other link that you would like to use on the translated site.  
  
#####Manage segments
This menu item opens the Workbench in List View, where you can change the segment status. The available segment statuses are:
- approved: approved for translation
- pending: awaiting approval for translation
- excluded: marked as excluded from translation.
Any segment states can be modified by any user who has the appropriate rights.
**Please note that 'Approved' means that the segment is selected for translation, not that the translation of the segment is approved in the TM.**   
  
#####Work packages
You can create work packages here for XLIFF export. Although you can directly export content for translation in XLIFF format, by creating a work package you can take advantage of several filtering options for the content to be exported, so this is the recommended method for handling exports.
You can find detailed explanation under [Translation](ingesting#translation).  
  
#####Import translation
This is the place where you import your translated XLIFF file back to Easyling. You can import your files one-by-one, or several files in one single .ZIP file. When the import is done an email is sent out containing an import log. You can find detailed explanation under [Translation](ingesting#translation).  
  
#####Export translation
You can export the content for translation right away in an XLIFF format, or you can choose to create a work package first. Creating a work package is the recommended method for handling exports (package creation automatically makes an XLIFF export), but you also also choose to work without packages.
You can find detailed explanation under [Translation](ingesting#translation).  
  
#####Previous exports
This pop-up lists all previous XLIFF exports created, showing date and time, format, file name, target language and word count. You can download any previous exports from this list, and you can also export them directly to XTM and/or XTRF.  
  
###Page modifiers
Due to the way Easyling operates, it is fairly easy to modify pages as they are served. As the datastream must pass through the proxy for the translation to be inserted, Easyling can equally insert JavaSript modifiers, modify style sheets, and even embed completely new pages. These features are available in this menu.
  
#####CSS editor
You can use Easyling to insert locale-specific CSS rules into the proxied site at serving time; the injection applies to every single page served by Easyling. As the injected CSS rules are placed at the very end of the `<head>`, they can be used to override earlier rules and logic. The most common use of this feature is to change writing direction for languages where the writing direction of the source and target languages are different.  
  
#####JavaScript editor
The JavaScript edited in this editor is inserted into the `<head>` element of every page being served through Easyling. By default, it does not replace any previously present `<script>` elements, being inserted as its own element, but can be used to modify the page behavior in many ways.
As the injected JavaScript are placed at the very end of the `<head>`, they can be used to override earlier rules and logic.  
  
#####Content override
Easyling can create a "virtual" page in the site to override an existing one with custom code. The new code can be entered in a fully featured HTML editor here. After saving, the new page will appear in the Pages list, ready for translation, with the corresponding translation memory entries already created.  
  
###Publish website
You can find the detailed explanation under [Publishing](Publishing).
#####Domain settings
The publishing interface has two options to make the site available to the web at large: serving domain mode and subdirectory publishing mode.
In the serving domain mode, Easyling will publish the translated site either on a subdomain of the original (the default behavior, such as de.example.com), or on a completely separate naked domain (such as example.com).

The alternative to subdomain-based publishing is to publish the site to retain your own domain, and publish the site as a subdirectory of the existing domain, i.e. the translated pages will be available on separate paths under your own domain. 

#####Language selector
Here you can use one of the pre-defined settings for the language selector.
Available options include:  

- sidebar (left or right) or dropdown  
- text of the selector: Language (Country), Language, or custom name  
- the target languages to be included in the selector
  
#####Wordpress plugin
This is practically a link to Wordpress.org, to download the Wordpress Plugin. 