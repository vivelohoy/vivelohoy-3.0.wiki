Soft Launch - Saturday, September 13 (Lucio is out of town September 4-8)
Hard Launch - November 15

Time between soft and hard launch: 9 weeks

For soft launch:
Saturday - Switch
Friday - DB Load
Thursday - DB Dump / Media sync
[Checklist](https://github.com/vivelohoy/wp-migrate-scripts/)

##Soft Launch
* HOME PAGE
 * typekit font in the body serif font - **REPLACED BY GOOGLE FONTS**
 * helvetica font for sans-serif font
 * on the front page loop, have the category meta line align with social media icons
 * verify font size for category and timestamp, make timestamp font-weight 100 [they are the same size]

* NAV
 * homepage mobile nav= menu vivelohoy search
 * homepage desktop= menu vivelohoy search
 * story level desktop on load= menu vivelohoy share/search
 * story level desktop when scrolled down=  menu VH CAT/HEADLINE share/search
 * category level desktop= menu vivelohoy CATEGORY search
 * category level mobile= menu VH CATEGORY search
 * author level desktop = menu vivelohoy AUTHOR search
 * author level mobile= menu VH AUTHOR search

* MENU
 * keep the look of the menu from my vagrant
 * remove videos
 * rename Fotos to Fotogalerias
 * add Local Ads
 * have same font style like the headline font on the front page
 * add social media icons on top of footer, align center; Facebook, twitter, instagram, youtube channel
 * add border-shadow on the right 

* take out switch of home page (between list view and thumb view)
* [[Omniture]]
  * Implement code
  * Test functionality with Eli Schiff
* [[Google Analytics]]
  * Implement code
  * Test functionality
* ads on desktop
  * [[Simplify ads to not be based on category|Ad Tags: Remove categorical ads]]
* jetpack social syndication
* attachment page
* author page
  * add instagram option field
  * remove email and put email icon
  * consistent color with social media icons
* training
* [[TypeKit fonts]] - **replaced by Google Fonts due to high expense of licensing for our volume of traffic**
* [File bug in JetPack support forums for admin showing in Spanish](https://github.com/Automattic/jetpack/issues/1027) - **RESOLVED**

## Post-Soft Launch Priorities
1. [[Responsive Ads]]
2. Jetpack Social Syndication Training
3. [[User Registration]]
4. Comments
5. Contributors
6. [[Attachment Page Plus]]
7. [[Email Newsletters]]
8. [[EditFlow]]
9. ACF/CPT
10. [[Atomic Sharing]]
11. [[Content Creation Style Guide]]

## THIRD COLUMN
* Performance testing ([[Browserstack]])
* ratings for homepage - vote up/down
* better analytics
* endless scroll
* [Barley](http://getbarley.com/)
* Photosite(attachment page with carousel, showing all attachment photos, exif)
* [PhoneGap](http://phonegap.com/)
* Carousel for gallery post type
* text ads captions 
* auto publish wires
* breaking news “blog/div"
* showing popularity on homepage - number of views, shares

## FOURTH COLUMN
* Analytics reports on content broken down by author