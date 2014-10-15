We will be surfacing a subscription form to our readers so that they can sign up to receive updates from our site via email newsletter. We want these newsletters to automatically generate based on new posts in certain categories:

* Deportes
* Entretenimiento
* Opinion
* Chicago
* EEUU
* Mundo

We would also like to have a general email newsletter for updates anywhere on the site.

In addition, we'd like to have an email newsletter generated for each of the authors. We would like newsletters to be created dynamically, rather than having to manually create a newsletter for a particular author in MailChimp and then surfacing that registration page specially on that author's index page. For example, when visiting the article index for the **AFP** author we would like there to be a registration form there to subscribe to updates from this author.

## MailChimp

We are using [MailChimp](http://mailchimp.com/) to manage a master list of subscribers for the site, to label the subscribers in the list so that we can send newsletters to them based on their interests, and to compose the newsletter content itself.

The MailChimp terminology is as follows:

* **List** - The master list of all people who have signed up to receive any email content from us. There should only be one list, and it can be divided up into who wants what using groups and segments.
* **Group** - This is surfaced to the user when registering, to ask what kind of content they're interested in receiving. For instance, there could be "Entretenimiento" and "Deportes" groups and a contact could belong to one, both, or neither of these groups. More info about [groups and segments here](http://kb.mailchimp.com/lists/groups-and-segments/about-segments-and-groups).
* **Segment** - This is for internal use and the user never sees this. Let's say you're specifically interested in the people who indicated when they signed up that they primarily speak English at home. You could create a segment based on this criteria, and later send an email just to these people inquiring if they'd be interested in a new English-only newsletter that wasn't available when they first signed up. 

### WordPress RSS Feeds

In order to allow people to subscribe to updates on the front page (i.e. new posts on the site in general) we must create an [RSS-to-email](http://mailchimp.com/features/rss-to-email/) group in MailChimp using the RSS address `http://vivelohoy.com/?feed=rss2`. As described in [this third party blog post](http://sispg.com/rss-campaigns-with-mailchimp/) on using RSS feeds from WordPress with MailChimp, there's still a fair bit of customization that needs to be done on the output of the WordPress RSS feed. For instance, the RSS feed doesn't display images by default suitable for email delivery. The blog post recommends editing a core WordPress file which is a big no-no with WordPress development. [This blog post](http://voodoopress.com/include-images-in-your-wordpress-rss-feed/) describes a better way to customize your RSS feed content to include an image in the excerpt. More information [on this blog post](http://digwp.com/2012/10/customizing-wordpress-feeds/) and [in the WordPress Codex](http://codex.wordpress.org/Plugin_API/Action_Reference/rss2_item). 

It would make most sense to initially work within the MailChimp system to get a feel for how things work, and later try to integrate more deeply with WordPress (if needed). We should try to create RSS-to-email groups for the following content channels:

* Main Page - http://vivelohoy.com/feed/
* Category:
  * Deportes - http://vivelohoy.com/temas/deportes/feed/
  * Opinion - http://vivelohoy.com/temas/opinion/feed/
  * Entretenimiento - http://vivelohoy.com/temas/entretenimiento/feed/
  * Chicago - http://vivelohoy.com/temas/noticias/chicago/feed/
  * EEUU - http://vivelohoy.com/temas/noticias/eeuu/feed/
  * Mundo - http://vivelohoy.com/temas/noticias/mundo/feed/
* Author:
  * Gisela Orozco - http://vivelohoy.com/author/gisela-orozco/feed/
  * Jose Luis Sanchez Pando - http://vivelohoy.com/author/jose-luis-sanchez-pando/feed/
  * Jaime Reyes - http://vivelohoy.com/author/jaime-reyes/feed/
  * Leticia Espinosa - http://vivelohoy.com/author/leticia-espinosa/feed/
  * Octavio Lopez - http://vivelohoy.com/author/octavio-lopez/feed/

#### more research

- More info from MailChimp on customizing your RSS feed: http://blog.mailchimp.com/rss-to-email-enhancement-for-publishers/
- Some simple example code for adding an image to the RSS feed can be found in the source to this plugin: https://wordpress.org/plugins/wp-rss-images/
- This thread on the WordPress support forums has to do with including images in MailChimp using the RSS-to-email feature: https://wordpress.org/support/topic/rss-feed-in-mail-chimp-featured-images
- Similar discussion thread on StackOverflow: http://stackoverflow.com/questions/9123531/add-wordpress-featured-image-to-rss-feed
- guide to adding an image to your WordPress RSS Feed for use with MailChimp: http://www.chykalophia.com/adding-wp-featured-image-to-mailchimp-rss-campaign/