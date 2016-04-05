+ [[Publishing, domain names (CNAME)|Publishing#publishing-domain-names-cname]]
  * [[Serving domain name|Publishing#serving-domain-mode]]
  * [[Subdirectory publishing mode|Publishing#subdirectory-publishing-mode]]
+ [[Language selector|Publishing#language-selector]]
+ [[Cache maintenance|Publishing#cache-maintenance]]  
+ [[Easyling for Wordpress|Publishing#easyling-for-wordpress]]
+ [[Different content versions|Publishing#different-content-versions]]
+ [[Google Analytics and Easyling|Publishing#google-analytics-and-easyling]]

### Publishing, Domain names (CNAME)

The publishing interface has two options to make the site available to the web at large: serving domain mode and subdirectory publishing mode.

#### Serving domain mode

In the serving domain mode, Easyling will publish the translated site either on a subdomain of the original (the default behavior, such as `de.example.com`), or on a completely separate naked domain (such as `example.com`). In order to use this mode, you (or the client) will have to modify the DNS settings corresponding to the original domain - the three to five records (three for subdomains, five for new naked domains) that need to be inserted in your DNS settings are found below the two input fields, and will change as you enter the desired serving domain.

Each line of the table has a distinct function:
- The first line allows mapping of the subdomain in Google AppEngine, enabling us to alter the datastream and translate the site. This row is computed from the serving domain entered in the second input field, and needs to be added once per serving domain.
- The second line determines where the currently selected target language will be published. This defaults to the language code, but you are not obligated to keep it that way. This has to be entered separately for every target language you publish.
- The third line verifies ownership of the original domain. This is computed from the user's ID who is currently looking at the publishing page (i.e. different users will see different values, so one person should communicate this to the client and hit the Verify button), and needs to be added only once per serving domain as well.
You can set the subdomain and domain where the translated site will appear.

After all the settings have been entered into the DNS records, there is short time while the changes propagate and are replicated across the world. This can vary wildly with the DNS and hosting providers, taking anywhere between one and twenty-four hours. It is recommended to wait out the twenty-four hours, as Easyling will not be able to save the published domain until all checks are passed.

Additionally, if the original site was HTTPS, or the translated sites will be served over a secure channel, an appropriate certificate and its associated key will also be needed. Ideally, this would be a wildcard certificate (one certificate for all subdomain), but Extended Validation certificates can also be used, though they require more setup work.    
If needed, the Easyling support team can provide the Certificate Signing Requests needed to generate these certificates.

#### Subdirectory publishing mode

The alternative to subdomain-based publishing is to publish the site to retain your own domain, and publish the site as a subdirectory of the existing domain, i.e. the translated pages will be available on separate paths under your own domain.
However, due to the way the proxy operates, this will require a specifically configured nginx reverse proxy server to be prepared and placed in front of your own webserver. An example configuration snippet is available on the publishing interface, but this should be treated as only a guideline, to be customized according to your specific setup!

### Language selector

Easyling offers two different language selectors out-of-the-box: a sidebar-based version and a dropdown version.    
The first variant attaches itself to the right or left side of the screen, scrolling with the view, and display a set of flags allowing the user to jump between different language versions.    
The second variant is a bit more complex and feature-rich, requiring a `div` element (for example, `<div class="langselector-dropdown"></div>`) to be specified at setup, based on a CSS class (for the example, `langselector-dropdown`). The dropdown will anchor onto this element, injecting its own contents. It then displays a dropdown of all the selected target languages, with each being configurable in its display name (the language name only, language *and* locale name, or a custom name that you can define).
Both language selectors require you to insert a single line into the original site's `head`, which takes care of displaying the selectors on every page.

Although it's not strictly Easyling-based, there is a third option, implementing a language selector from scratch. While this requires development resources, it also allows practically infinite customization options regarding the look and feel of the widget. All that is required is a set of links, each pointing to a target language that you've already published; with the link pointing to the original site annotated with the `__ptNoRemap` class - otherwise, the proxy will relativize that link as well, and map it to the translated domain.

### Cache maintenance

If caches are being used on the project, care must be taken to maintain them so that the correct content is being served at all times. Cache statuses can be queried by page, from the Pages list, using the toolbar that appears when hovering over any given row in the list.

Aside from displaying the status of the caches and which cache is being served at the moment of the query, the dialog that appears also allows deleting the cache for a single page instead of a the entire project. This is useful if you change translations on a single page and want it to be displayed without affecting the rest of the site.

Checking the cache status for individual pages from the Pages List:  

[[https://github.com/easyling/public/wiki/img/dashboard-cache-status.png|alt=Cache Status]]
  
### Easyling for Wordpress  
  
If the content owner uses WordPress, Easyling provides an option to install the Translation Proxy directly to the CMS. In this case no Translation Proxy fee will be charged by Easyling, but the foreign traffic shall be handled by the content owner’s infrastructure.    
For more information see our [blog](https://www.easyling.com/blog/easyling-for-wordpress/) or [WordPress.org](https://wordpress.org/plugins/easyling-for-wp/screenshots/).  
  
**How does it work?**  
The content is scanned and extracted for translation by Easyling.  
The translation itself can be done on Easyling's editor interface or in an external CAT tool. In the latter case the XLIFF has to be imported back to Easyling.  
Once the translation is ready, the translated content is downloaded by the Easyling plugin to the WP server, and the translated site is served from this server. However, the translated content is not editable in WordPress, and the plugin doesn't allow for resource replacement either.

  
### Different content versions
Companies with global presence might need flexibility to tailor their publicly available content. They might want to offer different product ranges in different regions - and they might want to launch content in various languages at the same time. Easyling offers this flexibility.

#####Different content for different regions
It is not unusual for companies to offer different product-ranges in different countries or regions; certain models might might be available for customers, let's say, in Europe, but not in the Americas, or vice versa. Also, they need to make sure that they provide the regionally adapted content in the appropriate language, so that, e.g. the Spanish and Portuguese pages in Europe would show the same content in different languages, and also customers in Canada and France would see different content in the same language, French.  
  
In this case both language and region affect the website, and the combination of the two determines the content to be displayed. Thus, both have to be indicated in the URL in a way. In Easyling you can choose one of the following two approaches:  

1: use the domain name to indicate the language, and the URL to indicate the region. In this case you would get URLs like `fr.company.com/es/digitalcamera_list` for a product catalogue in French for Spanish visitors, and  `en.company.com/de/digitalcamera_list` displaying a different product listing targeted at visitors from Germany, in English.  
  
2: use the domain name to indicate the language, and use URL parameters to indicate the region; e.g. `en.company.com/digitalcamera_list?region=nl`

With this approach content owners can provide different language versions for different regions in the required language, where the source of the content is always provided on the source-language domain. The translation proxy can easily pick up all the source, while serving the visitors with the region and language-specific content.  
  
#####Different content in different workflow phases

In the simplest translation proxy model once the initial translation of the website is published, all target-language queries go through the proxy, fetch the responses from the original site, and the proxy replaces them with the  stored translation as they travel back to the translated site. This is all simple, easy and swift. It works nicely, until new content is added on the original site. In this case the proxy doesn't have the translation, so it has nothing to replace the response with - so the original response is passed to the target site. This results in a mixed-language content on the translated site, and it is called source-language bleedthrough. For some sites it is not a problem at all, but others might be governed by strict policies that render it unacceptable.

To avoid source-language bleedthrough, you have to maintain different content versions for different workflow phases. You can do so by using a Keep cache strategy, or a staging domain. The basic difference between the two approaches lies in how they treat changes to the **original** site.  
  
If you use Keep cache strategy, you practically create a snapshot of the translated site when the translation is ready, and you serve the translated sites from this snapshot. The queries from the translated sites go through the proxy, but they are directed to this snapshot instead of the original site - so even if new content is added to the original site, there's no source-language bleedthrough. Obviously, it is at the cost of the new information not reaching the translated site, at least until translation is ready and published, and the snapshot is updated.

If you use a staging domain, newly added content is not published right away, only when the translation is fully completed. In this scenario all language versions of the page display the same information, and there's no source-language bleedthrough either. However, adding new content to the original site needs more planning and coordination.   

You might want to set up a workflow where you publish your initial translation, and then do a monthly check for new content. You also would like to use in-context translation and fine-tuning, and would like to avoid source language bleedthrough. In this scenario, these are the steps to follow:  
1. create the initial snapshot and store it in your cache (e.g. 5Apr16)   
2. make a full translation, publish it, and use your initial cache (5Apr16) to serve the published site + live test mode   
3. run a new scan for new content and store it in your second cache (e.g. 5May16), and enable it for preview, highlight and all other modes   
4. when translation is ready, enable the new cache (5May) for the live site + live testing mode   
5. run a new scan and store content in your original cache (5Apr16), and enable it for preview, highlight and all other modes   
**Important!** If you use a Target cache as well to speed up serving of the translated site, please don't forget to clear its content as well every time you update your source cache.

###Google Analytics and Easyling

Google’s Analytics platform is a great tool for measuring site impact and coming up with new ways of improving your site. If your site is already using Analytics, you’ll be able to track both the original and the translated site with the same tracking code (in fact, this is already happening), but by default, Analytics will group the hits from both domains, original and translated, into the same view, and you’ll be unable to separate the impacts of both from one another. Fortunately, it is possible to set up Analytics to do just that for you!

If you already have a tracking code on your site, you’re already pumping data into Analytics. That same tracking code is replicated onto the translated site when proxying the site. However, in its default setup, Google’s Analytics platform will collect all the visitor data under the same view, and only capture the page name the visitor is landing on, not the domain name under which the visitor is viewing the page, which means that a visit to the original site and the translated site will show up as two visits, but to the same page, meaning you can’t accurately judge the effect the translated site has on your impact.

If you want to have a complete picture of your site’s visitors, including which domain they’re using to reach your site, you’ll have to set up a custom view in Analytics, and specify a filter to override the page attribute (properly called the Request URI in Analytics) to include the domain (hostname) as well. Once you do that, however, you won’t be able to go back to the old way (should you want to), so before setting up the filter, it’s good practice to clone the view and work on the clone.

For a detailed setup guide click [here](https://www.easyling.com/blog/analytics-easyling-and-you/#more-865).