# HOME PAGE THUMB VIEW

## Description

These ads should appear on the home page when displaying in thumbnail view. This is an experimental view that contains top and bottom leaderboards along with 3 cube ads that appear among the story thumbnail cubes.

## Ad Tags Organization

| Position | Adslot | Size    | Notes              | div id                          |
| -------- | ------ | ------- | ------------------ | ------------------------------- |
| 1        | 1      | 728x90  | Top Leaderboard    | div-gpt-ad-766297934540924626-1 |
| 1        | 2      | 300x250 | Cube               | div-gpt-ad-766297934540924626-2 |
| 2        | 3      | 300x250 | Cube               | div-gpt-ad-766297934540924626-3 |
| 3        | 4      | 300x250 | Cube               | div-gpt-ad-766297934540924626-4 |
| 2        | 5      | 728x90  | Bottom Leaderboard | div-gpt-ad-766297934540924626-5 |

## Code

```html
<!--
HOME PAGE (Thumb view)
▗  ▖ ▄▄ ▗  ▖▗▄▄▖    ▗▄▄  ▗▖  ▗▄ ▗▄▄▖
▐  ▌▗▘▝▖▐▌▐▌▐       ▐ ▝▌ ▐▌ ▗▘ ▘▐
▐▄▄▌▐  ▌▐▐▌▌▐▄▄▖    ▐▄▟▘ ▌▐ ▐ ▗▖▐▄▄▖
▐  ▌▐  ▌▐▝▘▌▐       ▐    ▙▟ ▐  ▌▐
▐  ▌ ▙▟ ▐  ▌▐▄▄▖    ▐   ▐  ▌ ▚▄▘▐▄▄▖
-->
<!--
HEADER CODE
▗  ▖▗▄▄▖ ▗▖ ▗▄▖ ▗▄▄▖▗▄▄      ▗▄  ▄▄ ▗▄▖ ▗▄▄▖
▐  ▌▐    ▐▌ ▐ ▝▖▐   ▐ ▝▌    ▗▘ ▘▗▘▝▖▐ ▝▖▐
▐▄▄▌▐▄▄▖ ▌▐ ▐  ▌▐▄▄▖▐▄▄▘    ▐   ▐  ▌▐  ▌▐▄▄▖
▐  ▌▐    ▙▟ ▐  ▌▐   ▐ ▝▖    ▐   ▐  ▌▐  ▌▐
▐  ▌▐▄▄▖▐  ▌▐▄▞ ▐▄▄▖▐  ▘     ▚▄▘ ▙▟ ▐▄▞ ▐▄▄▖
-->

<!-- Start: GPT Async -->
<script type='text/javascript'>
    var gptadslots=[];
    var googletag = googletag || {};
    googletag.cmd = googletag.cmd || [];
    (function(){ var gads = document.createElement('script');
        gads.async = true; gads.type = 'text/javascript';
        var useSSL = 'https:' == document.location.protocol;
        gads.src = (useSSL ? 'https:' : 'http:') + '//www.googletagservices.com/tag/js/gpt.js';
        var node = document.getElementsByTagName('script')[0];
        node.parentNode.insertBefore(gads, node);
    })();
</script>

<script type="text/javascript">
    googletag.cmd.push(function() {

        //Adslot 1 declaration
        gptadslots[1]= googletag.defineSlot('/4011/trb.vivelohoy2/hp', [[728,90]],'div-gpt-ad-766297934540924626-1').setTargeting('pos',['1']).addService(googletag.pubads());

        //Adslot 2 declaration
        gptadslots[2]= googletag.defineSlot('/4011/trb.vivelohoy2/hp', [[300,250]],'div-gpt-ad-766297934540924626-2').setTargeting('pos',['1']).addService(googletag.pubads());

        //Adslot 3 declaration
        gptadslots[3]= googletag.defineSlot('/4011/trb.vivelohoy2/hp', [[300,250]],'div-gpt-ad-766297934540924626-3').setTargeting('pos',['2']).addService(googletag.pubads());

        //Adslot 4 declaration
        gptadslots[4]= googletag.defineSlot('/4011/trb.vivelohoy2/hp', [[300,250]],'div-gpt-ad-766297934540924626-4').setTargeting('pos',['3']).addService(googletag.pubads());

        //Adslot 5 declaration
        gptadslots[5]= googletag.defineSlot('/4011/trb.vivelohoy2/hp', [[728,90]],'div-gpt-ad-766297934540924626-5').setTargeting('pos',['2']).addService(googletag.pubads());

        googletag.pubads().setTargeting('ptype',['sf']);
        googletag.pubads().enableAsyncRendering();
        googletag.enableServices();
    });
</script>
<!-- End: GPT -->
<!-- 
BODY TAGS
▗▄▄  ▄▄ ▗▄▖ ▖  ▖    ▄▄▄▖ ▗▖  ▗▄  ▄▄
▐  ▌▗▘▝▖▐ ▝▖▝▖▞      ▐   ▐▌ ▗▘ ▘▐▘ ▘
▐▄▄▘▐  ▌▐  ▌ ▜▘      ▐   ▌▐ ▐ ▗▖▝▙▄
▐  ▌▐  ▌▐  ▌ ▐       ▐   ▙▟ ▐  ▌  ▝▌
▐▄▄▘ ▙▟ ▐▄▞  ▐       ▐  ▐  ▌ ▚▄▘▝▄▟▘ 
-->

<!-- Beginning Async AdSlot 1 for Ad unit trb.vivelohoy2/hp  ### size: [[728,90]] -->
<!-- Adslot's refresh function: googletag.pubads().refresh([gptadslots[1]]) -->
<div id='div-gpt-ad-766297934540924626-1'>
    <script type='text/javascript'>
        googletag.cmd.push(function() { googletag.display('div-gpt-ad-766297934540924626-1'); });
    </script>
</div>
<!-- End AdSlot 1 -->

<!-- Beginning Async AdSlot 2 for Ad unit trb.vivelohoy2/hp  ### size: [[300,250]] -->
<!-- Adslot's refresh function: googletag.pubads().refresh([gptadslots[2]]) -->
<div id='div-gpt-ad-766297934540924626-2'>
    <script type='text/javascript'>
        googletag.cmd.push(function() { googletag.display('div-gpt-ad-766297934540924626-2'); });
    </script>
</div>
<!-- End AdSlot 2 -->

<!-- Beginning Async AdSlot 3 for Ad unit trb.vivelohoy2/hp  ### size: [[300,250]] -->
<!-- Adslot's refresh function: googletag.pubads().refresh([gptadslots[3]]) -->
<div id='div-gpt-ad-766297934540924626-3'>
    <script type='text/javascript'>
        googletag.cmd.push(function() { googletag.display('div-gpt-ad-766297934540924626-3'); });
    </script>
</div>
<!-- End AdSlot 3 -->

<

!-- Beginning Async AdSlot 4 for Ad unit trb.vivelohoy2/hp  ### size: [[300,250]] -->
<!-- Adslot's refresh function: googletag.pubads().refresh([gptadslots[4]]) -->
<div id='div-gpt-ad-766297934540924626-4'>
    <script type='text/javascript'>
        googletag.cmd.push(function() { googletag.display('div-gpt-ad-766297934540924626-4'); });
    </script>
</div>
<!-- End AdSlot 4 -->

<!-- Beginning Async AdSlot 5 for Ad unit trb.vivelohoy2/hp  ### size: [[728,90]] -->
<!-- Adslot's refresh function: googletag.pubads().refresh([gptadslots[5]]) -->
<div id='div-gpt-ad-766297934540924626-5'>
    <script type='text/javascript'>
        googletag.cmd.push(function() { googletag.display('div-gpt-ad-766297934540924626-5'); });
    </script>
</div>
<!-- End AdSlot 5 -->
```