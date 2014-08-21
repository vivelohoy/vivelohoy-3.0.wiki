## Incrementing Pageviews Per Photo in Gallery

### How it was done in vivelohoy 2.0

In `themes/vivelohoy/assets/coffee/vivelohoy.views.coffee` of vivelohoy 2.0, the coffeescript binds the `change()` function to the `click` event on items with the class `thumbnail-image`:

```javascript
Vivelohoy.Gallery = Backbone.View.extend
    events:
        "click .thumbnail-image": "change"
```

The `change()` function is defined elsewhere in `vivelohoy.views.coffee` and calls the function `switch_to()`:

```javascript
    change: (e) ->
        target = $(e.currentTarget)
        number = target.attr('class').match(/image-(\d+)/)[1]
        @switch_to(number)
        true
```

The `change_to()` function is also defined elsewhere in `vivelohoy.views.coffee`:

```javascript
    switch_to: (number) ->
        new_img = window.gallery_images[number - 1]
        $('#main-image img').attr('src', new_img.src) 

        $('#main-image figcaption').html(new_img.caption)

        @update_next_prev(number)
        true
```

This calls the function `update_next_prev()` defined in `vivelohoy.views.coffee`:

```javascript
    update_next_prev: (current_img) ->

        current_img = parseInt(current_img)

        next = current_img + 1
        prev = current_img - 1

        @$('.next a, .prev a').removeClass('disabled')

        if current_img == window.gallery_images.length
            next = current_img
            @$('.next a').addClass('disabled')

        if current_img == 1
            prev = current_img
            @$('.prev a').addClass('disabled')

        @$('.gallery-items').text("#{current_img}/#{window.gallery_images.length}")

        @$('.next a').attr('href', "#image/#{ next }")
        @$('.prev a').attr('href', "#image/#{ prev }")

        Newsapps.Util.refresh_ads()

        if window.initial_load then Newsapps.Util.increment_pageview(current_img)

        window.initial_load = true
```

The function `increment_pageview()` is defined in `plugins/newsapps-general/assets/coffee/newsapps.util.coffee`:

```javascript
    increment_pageview: (idx) ->
        s.prop37 = "Photo " + idx
        s.events = ""
        s.t()
        undefined
```

These three lines, that modify two properties of the `s` object and then call the `t()` method on the object, are related to Omniture.