As laid out in [[Category Usage Analysis]], we have a large number of categories with very sparse usage. We want to reduce the categories to just the following seven:

* Noticias (the default category)
* Chicago
* Deportes
* EEUU
* Entretenimiento
* Mundo
* Opinion

First, we can save ourselves a lot of work by removing categories that have no posts associated with them. We can use the following SQL query against our database in phpMyAdmin (as provided by WPEngine):

```sql
DELETE FROM wp_term_taxonomy WHERE taxonomy = 'category' AND count = 0;
```

This removes about 800 categories.

Next, we can use the plugin [Categories to Tags Converter](https://wordpress.org/plugins/wpcat2tag-importer/) to convert the rest of the categories, save for the seven we care about, into tags and add those tags to the associated posts. After activating and loading this plugin, it presents a list of all categories with a checkbox for each category and a single submit button. Trying to select all the categories at once times out the server, so we need to select smaller subsets of categories and process them piecemeal.

We can lean on jQuery being present in the WordPress admin to select subsets of the checkboxes, avoiding the categories we care about, and submit the form. This code we can execute in the Developer Console in the browser (I'm using Chrome):

```javascript
var category_subset_size = 40;
var category_ids_we_want = ["4", "5", "12", "13", "19", "22", "24"];
var eligible_checkboxes = jQuery('.wrap ul li input:checkbox')
                            .filter(function(index, element) {
                                return jQuery.inArray(jQuery(element).prop('value'), category_ids_we_want) === -1;
                            });
jQuery(eligible_checkboxes).slice(0, category_subset_size).prop('checked', true);
jQuery('input:submit').click();
```

We need to run this repeatedly, coming back to the list of checkboxes page each time to load this code again on the trimmed down list.

If we want to be really sure that the categories we want to avoid are still all present on the page, we can run the following code and check that the value returned is 7:

```javascript
var category_ids_we_want = ["4", "5", "12", "13", "19", "22", "24"];
jQuery('input:checkbox')
    .filter(function(index, element) {
        return jQuery.inArray(jQuery(element).prop('value'), category_ids_we_want) > -1;
    })
    .length;
```

After all categories are processed in this manner, there are still categories left that already existed in the same name as Tags and need to be removed by hand. This can be done quickly from phpMyAdmin using the following query that avoids deleting the categories we care about:

```sql
DELETE FROM wp_term_taxonomy WHERE taxonomy = 'category' AND term_id NOT IN (4, 5, 12, 13, 19, 22, 24);
```

When this is done on Production, the cache needs to be purged from the WP Engine general settings control panel accessible from the WP Admin.