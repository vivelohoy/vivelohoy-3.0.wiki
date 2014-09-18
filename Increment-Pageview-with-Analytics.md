In photo galleries, we want to count a pageview for each image viewed. Since we're showing all images on one page instead of one image per page, we would otherwise get only one pageview now rather than as many pageviews as there are images. In order to do this, we need to use JavaScript to trigger a pageview action with each analytics suite we're using when an image enters the viewport.

We can use [jquery-waypoints](http://imakewebthings.com/jquery-waypoints/examples/scroll-analytics/) for triggering JavaScript when an element scrolls into the viewport.

## Analytics

### Adobe Omniture Analytics



### Google Analytics

Instantiating Google Analytics happens in [analyticstracking.php](https://github.com/vivelohoy/vivelohoy-3.0/blob/master/wp-content/themes/twentythirteen-child/analyticstracking.php):

```javascript
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-19836893-1', 'auto');
  ga('send', 'pageview');

</script>
```

This creates a `ga` object that can be used elsewhere on the page as long as this is loaded first. `analyticstracking.php` is loaded in the header file.

The [Methods Reference](https://developers.google.com/analytics/devguides/collection/analyticsjs/method-reference#send) for Google Analytics shows that you can trigger a pageview event with simply the following:

```javascript
ga('send', 'pageview');
```

### Chartbeat Analytics