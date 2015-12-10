- Easyling doesn't process Flash content
- Easyling easily process HTML, and with proper configuration it can handle JavaScript/AJAX/JSON, XML
- Use the X-Proxy to determine what'd be currently translated. If it doesn't, use the Advanced Settings to fine-tune the JSON/XML path settings
- The crawler can discover static pages / HTML content only. You have to manually add any kind of extra AJAX URLs, with the proper parameters.
- When you run the crawler, always use Discovery first, and be incremental: "Unlimited" means unlimited, and as such, can yield to very-very high cost. Running an unlimited crawl on an e-commerce website is a very-very bad idea.
- Based on the initial, limited crawls, fine-tune the "Ignore query" parameters, to help the crawler decide what URLs to handle as same, and what to visit in hope of new content to be discovered.
- Always check all the forms for error messages, congratulation messages, etc.
- Check all the images; some website like to bake the text into the image. Those will require your attention.
- Pay attention to forms etc included from domains outside of Easyling. Typical examples: Marketo, optimizely.com, etc. You'll have to create new Easyling project for them, then linking together the projects.
- Never underestimate the power of injecting CSS and/or JS into the translated pages 
- Regular expression is a great way to reduce the amount of content to be translated
- Do read through and watch all the available documentation:

- https://www.youtube.com/watch?v=S47kArNiJ1o
- https://www.youtube.com/watch?v=8VsBy2bGo64
- https://gitlab.com/easyling/public/wikis/home
- https://drive.google.com/open?id=0Bw53oZELMrf8V1FIUnhmNEtubTA

- http://lesson101.tutorial.easyling.com/
- http://lesson102.tutorial.easyling.com/
- http://lesson103.tutorial.easyling.com/
- http://lesson105.tutorial.easyling.com/


Follow the monthly Release Notes, along with the frequently updated ChangeLog

- https://www.easyling.com/category/blogpost/release-notes/
- https://www.easyling.com/change-logs/
