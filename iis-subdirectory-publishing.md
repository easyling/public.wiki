# Subdirectory publishing with IIS

The goal we would like to achieve is to make the translated website available under a subfolder of the original site. So if the original English website is "roccoforte.equator-staging.com", have the Spanish and the Portugese translation appearing under  roccoforte.equator-staging.com/es/ and roccoforte.equator-staging.com/pt/, respectively.

The steps along the road:
- Create new Inbound rule (using regular expression)
- Add Server Variables
- Enable these server variables
- Set a Rewrite action


## Prerequisites
To make the magic happen, the following modules must be installed in IIS

- [Application Request Routing (ARR)](http://www.iis.net/learn/extensions/installing-application-request-routing-%28arr%29/install-application-request-routing)
- [URL Rewrite](http://www.iis.net/learn/extensions/url-rewrite-module/using-the-url-rewrite-module)


## Inbound rules

Add a new Inbound rule:
- Requested URL: Matches the Pattern
- Using: Regular Expressions

Pattern: `^(es|pt)/(.*)$`

## Server Variables

```
X-TranslationProxy-Cache-Info: disable
X-TranslationProxy-EnableDeepRoot: true
X-TranslationProxy-AllowRobots: true
X-TranslationProxy-ServingDomain: roccoforte.equator-staging.com
```

## Enable these Server Variables

![IIS: Manage Server Variables / View Server Variables](http://i1.iis.net/media/7190290/setting-http-request-headers-and-iis-server-variables-686-OpenServerVars.png?cdn_id=2015-07-21-001)

Then use the "Add..." action to add (enable) all the server variables listed above

![IIS: Add Server Variables](http://i2.iis.net/media/7190296/setting-http-request-headers-and-iis-server-variables-686-AddServerVars.png?cdn_id=2015-07-21-001)

For more details, see the [original iis.net site](http://www.iis.net/learn/extensions/url-rewrite-module/setting-http-request-headers-and-iis-server-variables).


## Action

The goal here is to redirect the request to the proxy, indicating the actual locale code in the subdomain:

```
Action type: Rewrite
Rewrite URL: http://{R:1}-{R:1}-x1qkrwd9.app.easyling.com/{R:0}
```

Also tick the `Stop processing of subsequent rules` checkbox
