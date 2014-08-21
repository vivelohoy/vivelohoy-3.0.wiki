## Vivelohoy 3.0 TypeKit Use

Embed the following in the `<head>` element for every page that will use the TypeKit fonts:

```html
<script type="text/javascript" src="//use.typekit.net/ozj6nrg.js"></script>
<script type="text/javascript">try{Typekit.load();}catch(e){}</script>
```

## Vivelohoy 2.0 TypeKit Use

TypeKit fonts currently used on Vivelohoy 2.0:
* [ff-tisa-web-pro](https://typekit.com/fonts/ff-tisa-web-pro) - requires Personal plan ($24.99/year)
* [freight-sans-pro](https://typekit.com/fonts/freight-sans-pro) - requires Portfolio plan ($49.99/year)
* [arvo](https://typekit.com/fonts/arvo) - requires Personal plan ($24.99/year)

Script that's included: http://use.typekit.com/oqk1tfp.js

Code in above script that specifies the fonts and their respective features:

```javascript
    $.addFontFamily(new N("ff-tisa-web-pro", ["n4", "n7"]));
    $.addFontFamily(new N("freight-sans-pro", ["n4", "i4", "n7", "i7"]));
    $.addFontFamily(new N("arvo", ["n4", "i4", "n7", "i7"]));
    $.addCssRule(new M(["#footer-content ul li a", "#root", "#section-browser li li", ".gs-snippet", ".gs-title", ".headline", ".link_source", ".sub-menu-posts", ".tk-ff-tisa-web-pro", "body", "h1", "h2", "h3.featured_story", "h4", "p"], [{
        name: "font-family",
        value: '"ff-tisa-web-pro",serif'
    }]));
    $.addCssRule(new M([".tk-freight-sans-pro"], [{
        name: "font-family",
        value: '"freight-sans-pro",sans-serif'
    }]));
    $.addCssRule(new M([".tk-arvo", "body h3", "ul#more_featured li .more"], [{
        name: "font-family",
        value: '"arvo",sans-serif'
    }]));
```

## Current TypeKit Account

```
Hello Fernando Diaz,

We’ve activated your subscription. Thank you for using Typekit!

Name: Fernando Diaz
Plan: Personal Plan
Amount: $24.99
Date: August 21, 2014
Transaction ID: 9mxz7b2

You can view and print an invoice for this charge at https://typekit.com/account/invoices/9mxz7b2.

Your next charge from Typekit will be on August 21, 2015 in the amount of $24.99.

You may cancel, upgrade, or downgrade your plan at any time at https://typekit.com/account.

Best,
The Typekit Team

Questions? support@typekit.com
```

### TypeKit Plan Pricing and Features

https://typekit.com/plans

* Personal
  * Choose from 2500+ fonts
  * 50,000 pageviews/month
  * 2 websites
  * 5 fonts per site
  * $24.99/year
* Portfolio
  * Choose from 4200+ fonts
  * 500,000 pageviews/month
  * Unlimited websites
  * Unlimited fonts per site
  * $49.99/year
* Performance
  * Choose from 4200+ fonts
  * 1 M pageviews/month
  * Unlimited websites
  * Unlimited fonts per site
  * $99.99/year
* [Business](https://typekit.com/plans/business)
  * More fonts synced
  * Guaranteed Uptime
  * VIP Support
  * Pricing:
    * $40/month - 2 M pageviews/month
    * $100/month - 5 M pageviews/month
    * $200/month - 10 M pageviews/month