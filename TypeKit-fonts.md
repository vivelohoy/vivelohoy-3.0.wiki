TypeKit fonts currently used on Vivelohoy 2.0:
* ff-tisa-web-pro
* freight-sans-pro
* arvo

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