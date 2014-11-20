# Sponsored Content Meta Tag options

Google has a a guideline on how to block sponsored content from appearing on Google News and Google Search. Options listed below from: https://support.google.com/news/publisher/answer/93977

## Creating meta tags

Rather than use a robots.txt file to block crawler access to areas of your site, you can add a meta tag to an HTML page to tell robots not to crawl specific pages. This standard is described at our Webmaster Help Center.

 Please note:

 - To prevent specific articles on your site from appearing in Google News, block access to Googlebot-News using the following meta tag:
`<meta name="Googlebot-News" content="noindex, nofollow">`

 - To prevent specific articles on your site from appearing in Google News and Google Search, block access to Googlebot using the following meta tag: `<meta name="googlebot" content="noindex, nofollow">`

 - To prevent specific articles on your site from being crawled by all robots, block access using the following meta tag: `<meta name="robots" content="noindex, nofollow">`

 - To prevent robots from crawling images on a specific article, block access using the following meta tag: `<meta name="robots" content="noimageindex">`

 - To inform us that an article will expire at a certain time, at which point it should be removed from the Google index, you'd use the following tag: `<meta name="googlebot" content="unavailable_after: 25-Aug-2011 15:00:00 EST">`

The date and time must be specified in the RFC 850 format. This information is treated as a removal request: it will take about a day after the removal date passes for the page to disappear from the search results. However, in order for the tag to function properly, it must be included with your article at the time that it is first crawled.

## Examples of sponsored content meta tags used in news sites

 - Huffington Post: `<meta name="googlebot" content="nofollow">` `<meta name="Googlebot-News" content="noindex, nofollow”>`

 - Forbes: `<meta name="googlebot-news" content="noindex,nofollow" />`

 - New York Times: `<meta name="robots" content="nofollow" />` `<meta name="googlebot-news" content="noindex" />`

### And Google will not like you if you mix sponsored content with news content
 - More info here: 
http://googlenewsblog.blogspot.com/2013/03/a-reminder-about-promotional-and.html