The JavaScript code we use to insert ads between every Nth image in photo gallery posts is complicated by the fact that the ad container IDs are different depending on the category of the photo gallery and are not numerically ordered. 

For example, we use the following chunk of code to insert an ad after the 4th item in a gallery in the *Noticias/Chicago* category:

```javascript
$('.gallery-item:nth-child(4)').after('<div class="gallery-leaderboard"><hr><div id="div-gpt-ad-640611892278301770-5"></div><hr></div>');
googletag.cmd.push(function() { googletag.display("div-gpt-ad-640611892278301770-5"); });
```

Because we have 16 ad positions possible in each category of photo gallery, we would need 16 of the above chunks ordered in reverse with the right value for nth-child matched up with the right unique container ID. Take this and multiply by the 7 categories and we have a great deal of text to manage.

I managed this by compiling a Google spreadsheet that contains all ad container IDs matched up with category, type of page (photo gallery, section front, story, or home page), ad position, ad slot number, and description here: https://docs.google.com/spreadsheets/d/1HEx4xcebug5p0QhE3v1t1fNwYLkprYNMzdyyND310f0/edit?usp=sharing

I exported this to a TSV file to use as source data for a script:

```
Page Type	Category	Ad Size	Ad Slot	Position	div id	Description
Fotogalerias (Gallery)	Chicago	728x90	1	1	div-gpt-ad-640611892278301770-1	middle1
Fotogalerias (Gallery)	Chicago	728x90	5	2	div-gpt-ad-640611892278301770-5	middle2
Fotogalerias (Gallery)	Chicago	728x90	6	3	div-gpt-ad-640611892278301770-6	middle3
Fotogalerias (Gallery)	Chicago	728x90	7	4	div-gpt-ad-640611892278301770-7	middle4
Fotogalerias (Gallery)	Chicago	728x90	8	5	div-gpt-ad-640611892278301770-8	middle5
Fotogalerias (Gallery)	Chicago	728x90	9	6	div-gpt-ad-640611892278301770-9	middle6
Fotogalerias (Gallery)	Chicago	728x90	10	7	div-gpt-ad-640611892278301770-10	middle7
Fotogalerias (Gallery)	Chicago	728x90	11	8	div-gpt-ad-640611892278301770-11	middle8
Fotogalerias (Gallery)	Chicago	728x90	12	9	div-gpt-ad-640611892278301770-12	middle9
Fotogalerias (Gallery)	Chicago	728x90	13	10	div-gpt-ad-640611892278301770-13	middle10
Fotogalerias (Gallery)	Chicago	728x90	14	11	div-gpt-ad-640611892278301770-14	middle11
Fotogalerias (Gallery)	Chicago	728x90	15	12	div-gpt-ad-640611892278301770-15	middle12
Fotogalerias (Gallery)	Chicago	728x90	16	13	div-gpt-ad-640611892278301770-16	middle13
Fotogalerias (Gallery)	Chicago	728x90	2	14	div-gpt-ad-640611892278301770-2	middle14
Fotogalerias (Gallery)	Chicago	728x90	3	15	div-gpt-ad-640611892278301770-3	middle15
Fotogalerias (Gallery)	Chicago	728x90	4	16	div-gpt-ad-640611892278301770-4	middle16
Fotogalerias (Gallery)	Deportes	728x90	1	1	div-gpt-ad-775616950546064912-1	middle1
Fotogalerias (Gallery)	Deportes	728x90	13	2	div-gpt-ad-775616950546064912-13	middle2
Fotogalerias (Gallery)	Deportes	728x90	14	3	div-gpt-ad-775616950546064912-14	middle3
Fotogalerias (Gallery)	Deportes	728x90	15	4	div-gpt-ad-775616950546064912-15	middle4
Fotogalerias (Gallery)	Deportes	728x90	16	5	div-gpt-ad-775616950546064912-16	middle5
Fotogalerias (Gallery)	Deportes	728x90	2	6	div-gpt-ad-775616950546064912-2	middle6
Fotogalerias (Gallery)	Deportes	728x90	3	7	div-gpt-ad-775616950546064912-3	middle7
Fotogalerias (Gallery)	Deportes	728x90	4	8	div-gpt-ad-775616950546064912-4	middle8
Fotogalerias (Gallery)	Deportes	728x90	5	9	div-gpt-ad-775616950546064912-5	middle9
Fotogalerias (Gallery)	Deportes	728x90	6	10	div-gpt-ad-775616950546064912-6	middle10
Fotogalerias (Gallery)	Deportes	728x90	7	11	div-gpt-ad-775616950546064912-7	middle11
Fotogalerias (Gallery)	Deportes	728x90	8	12	div-gpt-ad-775616950546064912-8	middle12
Fotogalerias (Gallery)	Deportes	728x90	9	13	div-gpt-ad-775616950546064912-9	middle13
Fotogalerias (Gallery)	Deportes	728x90	10	14	div-gpt-ad-775616950546064912-10	middle14
Fotogalerias (Gallery)	Deportes	728x90	11	15	div-gpt-ad-775616950546064912-11	middle15
Fotogalerias (Gallery)	Deportes	728x90	12	16	div-gpt-ad-775616950546064912-12	middle16
Fotogalerias (Gallery)	EEUU	728x90	1	1	div-gpt-ad-156269006571408592-1	middle1
Fotogalerias (Gallery)	EEUU	728x90	14	2	div-gpt-ad-156269006571408592-14	middle2
Fotogalerias (Gallery)	EEUU	728x90	15	3	div-gpt-ad-156269006571408592-15	middle3
Fotogalerias (Gallery)	EEUU	728x90	16	4	div-gpt-ad-156269006571408592-16	middle4
Fotogalerias (Gallery)	EEUU	728x90	2	5	div-gpt-ad-156269006571408592-2	middle5
Fotogalerias (Gallery)	EEUU	728x90	3	6	div-gpt-ad-156269006571408592-3	middle6
Fotogalerias (Gallery)	EEUU	728x90	4	7	div-gpt-ad-156269006571408592-4	middle7
Fotogalerias (Gallery)	EEUU	728x90	5	8	div-gpt-ad-156269006571408592-5	middle8
Fotogalerias (Gallery)	EEUU	728x90	6	9	div-gpt-ad-156269006571408592-6	middle9
Fotogalerias (Gallery)	EEUU	728x90	7	10	div-gpt-ad-156269006571408592-7	middle10
Fotogalerias (Gallery)	EEUU	728x90	8	11	div-gpt-ad-156269006571408592-8	middle11
Fotogalerias (Gallery)	EEUU	728x90	9	12	div-gpt-ad-156269006571408592-9	middle12
Fotogalerias (Gallery)	EEUU	728x90	10	13	div-gpt-ad-156269006571408592-10	middle13
Fotogalerias (Gallery)	EEUU	728x90	11	14	div-gpt-ad-156269006571408592-11	middle14
Fotogalerias (Gallery)	EEUU	728x90	12	15	div-gpt-ad-156269006571408592-12	middle15
Fotogalerias (Gallery)	EEUU	728x90	13	16	div-gpt-ad-156269006571408592-13	middle16
Fotogalerias (Gallery)	Entretenimiento	728x90	1	1	div-gpt-ad-999761946179076310-1	middle1
Fotogalerias (Gallery)	Entretenimiento	728x90	6	2	div-gpt-ad-999761946179076310-6	middle2
Fotogalerias (Gallery)	Entretenimiento	728x90	7	3	div-gpt-ad-999761946179076310-7	middle3
Fotogalerias (Gallery)	Entretenimiento	728x90	8	4	div-gpt-ad-999761946179076310-8	middle4
Fotogalerias (Gallery)	Entretenimiento	728x90	9	5	div-gpt-ad-999761946179076310-9	middle5
Fotogalerias (Gallery)	Entretenimiento	728x90	10	6	div-gpt-ad-999761946179076310-10	middle6
Fotogalerias (Gallery)	Entretenimiento	728x90	11	7	div-gpt-ad-999761946179076310-11	middle7
Fotogalerias (Gallery)	Entretenimiento	728x90	12	8	div-gpt-ad-999761946179076310-12	middle8
Fotogalerias (Gallery)	Entretenimiento	728x90	13	9	div-gpt-ad-999761946179076310-13	middle9
Fotogalerias (Gallery)	Entretenimiento	728x90	14	10	div-gpt-ad-999761946179076310-14	middle10
Fotogalerias (Gallery)	Entretenimiento	728x90	15	11	div-gpt-ad-999761946179076310-15	middle11
Fotogalerias (Gallery)	Entretenimiento	728x90	16	12	div-gpt-ad-999761946179076310-16	middle12
Fotogalerias (Gallery)	Entretenimiento	728x90	2	13	div-gpt-ad-999761946179076310-2	middle13
Fotogalerias (Gallery)	Entretenimiento	728x90	3	14	div-gpt-ad-999761946179076310-3	middle14
Fotogalerias (Gallery)	Entretenimiento	728x90	4	15	div-gpt-ad-999761946179076310-4	middle15
Fotogalerias (Gallery)	Entretenimiento	728x90	5	16	div-gpt-ad-999761946179076310-5	middle16
Fotogalerias (Gallery)	Mundo	728x90	1	1	div-gpt-ad-137471396238342565-1	middle1
Fotogalerias (Gallery)	Mundo	728x90	7	2	div-gpt-ad-137471396238342565-7	middle2
Fotogalerias (Gallery)	Mundo	728x90	8	3	div-gpt-ad-137471396238342565-8	middle3
Fotogalerias (Gallery)	Mundo	728x90	9	4	div-gpt-ad-137471396238342565-9	middle4
Fotogalerias (Gallery)	Mundo	728x90	10	5	div-gpt-ad-137471396238342565-10	middle5
Fotogalerias (Gallery)	Mundo	728x90	11	6	div-gpt-ad-137471396238342565-11	middle6
Fotogalerias (Gallery)	Mundo	728x90	12	7	div-gpt-ad-137471396238342565-12	middle7
Fotogalerias (Gallery)	Mundo	728x90	13	8	div-gpt-ad-137471396238342565-13	middle8
Fotogalerias (Gallery)	Mundo	728x90	14	9	div-gpt-ad-137471396238342565-14	middle9
Fotogalerias (Gallery)	Mundo	728x90	15	10	div-gpt-ad-137471396238342565-15	middle10
Fotogalerias (Gallery)	Mundo	728x90	16	11	div-gpt-ad-137471396238342565-16	middle11
Fotogalerias (Gallery)	Mundo	728x90	2	12	div-gpt-ad-137471396238342565-2	middle12
Fotogalerias (Gallery)	Mundo	728x90	3	13	div-gpt-ad-137471396238342565-3	middle13
Fotogalerias (Gallery)	Mundo	728x90	4	14	div-gpt-ad-137471396238342565-4	middle14
Fotogalerias (Gallery)	Mundo	728x90	5	15	div-gpt-ad-137471396238342565-5	middle15
Fotogalerias (Gallery)	Mundo	728x90	6	16	div-gpt-ad-137471396238342565-6	middle16
Fotogalerias (Gallery)	Opinion	728x90	1	1	div-gpt-ad-173756793731432301-1	middle1
Fotogalerias (Gallery)	Opinion	728x90	8	2	div-gpt-ad-173756793731432301-8	middle2
Fotogalerias (Gallery)	Opinion	728x90	9	3	div-gpt-ad-173756793731432301-9	middle3
Fotogalerias (Gallery)	Opinion	728x90	10	4	div-gpt-ad-173756793731432301-10	middle4
Fotogalerias (Gallery)	Opinion	728x90	11	5	div-gpt-ad-173756793731432301-11	middle5
Fotogalerias (Gallery)	Opinion	728x90	12	6	div-gpt-ad-173756793731432301-12	middle6
Fotogalerias (Gallery)	Opinion	728x90	13	7	div-gpt-ad-173756793731432301-13	middle7
Fotogalerias (Gallery)	Opinion	728x90	14	8	div-gpt-ad-173756793731432301-14	middle8
Fotogalerias (Gallery)	Opinion	728x90	15	9	div-gpt-ad-173756793731432301-15	middle9
Fotogalerias (Gallery)	Opinion	728x90	16	10	div-gpt-ad-173756793731432301-16	middle10
Fotogalerias (Gallery)	Opinion	728x90	2	11	div-gpt-ad-173756793731432301-2	middle11
Fotogalerias (Gallery)	Opinion	728x90	3	12	div-gpt-ad-173756793731432301-3	middle12
Fotogalerias (Gallery)	Opinion	728x90	4	13	div-gpt-ad-173756793731432301-4	middle13
Fotogalerias (Gallery)	Opinion	728x90	5	14	div-gpt-ad-173756793731432301-5	middle14
Fotogalerias (Gallery)	Opinion	728x90	6	15	div-gpt-ad-173756793731432301-6	middle15
Fotogalerias (Gallery)	Opinion	728x90	7	16	div-gpt-ad-173756793731432301-7	middle16
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	1	1	div-gpt-ad-995152023498742912-1	middle1
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	9	2	div-gpt-ad-995152023498742912-9	middle2
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	10	3	div-gpt-ad-995152023498742912-10	middle3
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	11	4	div-gpt-ad-995152023498742912-11	middle4
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	12	5	div-gpt-ad-995152023498742912-12	middle5
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	13	6	div-gpt-ad-995152023498742912-13	middle6
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	14	7	div-gpt-ad-995152023498742912-14	middle7
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	15	8	div-gpt-ad-995152023498742912-15	middle8
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	16	9	div-gpt-ad-995152023498742912-16	middle9
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	2	10	div-gpt-ad-995152023498742912-2	middle10
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	3	11	div-gpt-ad-995152023498742912-3	middle11
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	4	12	div-gpt-ad-995152023498742912-4	middle12
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	5	13	div-gpt-ad-995152023498742912-5	middle13
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	6	14	div-gpt-ad-995152023498742912-6	middle14
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	7	15	div-gpt-ad-995152023498742912-7	middle15
Fotogalerias (Gallery)	Others (Run Of Site)	728x90	8	16	div-gpt-ad-995152023498742912-8	middle16
Home Page		728x90	1	1	div-gpt-ad-856043657983405949-1	top leaderboard
Home Page		728x90	2	2	div-gpt-ad-856043657983405949-2	middle1
Home Page		728x90	3	3	div-gpt-ad-856043657983405949-3	middle2
Home Page		728x90	4	4	div-gpt-ad-856043657983405949-4	bottom leaderboard
Section Front	Chicago	728x90	1	1	div-gpt-ad-397217213140450908-1	top leaderboard
Section Front	Chicago	728x90	2	2	div-gpt-ad-397217213140450908-2	middle1
Section Front	Chicago	728x90	3	3	div-gpt-ad-397217213140450908-3	middle2
Section Front	Chicago	728x90	4	4	div-gpt-ad-397217213140450908-4	bottom leaderboard
Section Front	Deportes	728x90	1	1	div-gpt-ad-373909649000370341-1	top leaderboard
Section Front	Deportes	728x90	2	2	div-gpt-ad-373909649000370341-2	middle1
Section Front	Deportes	728x90	3	3	div-gpt-ad-373909649000370341-3	middle2
Section Front	Deportes	728x90	4	4	div-gpt-ad-373909649000370341-4	bottom leaderboard
Section Front	EEUU	728x90	1	1	div-gpt-ad-494842353933549437-1	top leaderboard
Section Front	EEUU	728x90	2	2	div-gpt-ad-494842353933549437-2	middle1
Section Front	EEUU	728x90	3	3	div-gpt-ad-494842353933549437-3	middle2
Section Front	EEUU	728x90	4	4	div-gpt-ad-494842353933549437-4	bottom leaderboard
Section Front	Entretenimiento	728x90	1	1	div-gpt-ad-317393757098521244-1	top leaderboard
Section Front	Entretenimiento	728x90	2	2	div-gpt-ad-317393757098521244-2	middle1
Section Front	Entretenimiento	728x90	3	3	div-gpt-ad-317393757098521244-3	middle2
Section Front	Entretenimiento	728x90	4	4	div-gpt-ad-317393757098521244-4	bottom leaderboard
Section Front	Mundo	728x90	1	1	div-gpt-ad-832903405327097869-1	top leaderboard
Section Front	Mundo	728x90	3	2	div-gpt-ad-832903405327097869-3	middle1
Section Front	Mundo	728x90	4	3	div-gpt-ad-832903405327097869-4	middle2
Section Front	Mundo	728x90	2	4	div-gpt-ad-832903405327097869-2	bottom leaderboard
Section Front	Opinion	728x90	1	1	div-gpt-ad-852248557877728958-1	top leaderboard
Section Front	Opinion	728x90	2	2	div-gpt-ad-852248557877728958-2	middle1
Section Front	Opinion	728x90	3	3	div-gpt-ad-852248557877728958-3	middle2
Section Front	Opinion	728x90	4	4	div-gpt-ad-852248557877728958-4	bottom leaderboard
Section Front	Others (Run Of Site)	728x90	1	1	div-gpt-ad-340518583735305265-1	top leaderboard
Section Front	Others (Run Of Site)	728x90	2	2	div-gpt-ad-340518583735305265-2	middle1
Section Front	Others (Run Of Site)	728x90	3	3	div-gpt-ad-340518583735305265-3	middle2
Section Front	Others (Run Of Site)	728x90	4	4	div-gpt-ad-340518583735305265-4	bottom leaderboard
Story	Chicago	728x90	1	1	div-gpt-ad-748401326137094431-1	top leaderboard
Story	Chicago	300x250	3	1	div-gpt-ad-748401326137094431-3	cube before second paragraph
Story	Chicago	728x90	2	2	div-gpt-ad-748401326137094431-2	bottom leaderboard
Story	Deportes	728x90	1	1	div-gpt-ad-620216329994082504-1	top leaderboard
Story	Deportes	300x250	3	1	div-gpt-ad-620216329994082504-3	cube before second paragraph
Story	Deportes	728x90	2	2	div-gpt-ad-620216329994082504-2	bottom leaderboard
Story	EEUU	728x90	1	1	div-gpt-ad-164770466101460252-1	top leaderboard
Story	EEUU	300x250	3	1	div-gpt-ad-164770466101460252-3	cube before second paragraph
Story	EEUU	728x90	2	2	div-gpt-ad-164770466101460252-2	bottom leaderboard
Story	Entretenimiento	728x90	1	1	div-gpt-ad-877045850363442397-1	top leaderboard
Story	Entretenimiento	300x250	3	1	div-gpt-ad-877045850363442397-3	cube before second paragraph
Story	Entretenimiento	728x90	2	2	div-gpt-ad-877045850363442397-2	bottom leaderboard
Story	Mundo	728x90	1	1	div-gpt-ad-324892860807243856-1	top leaderboard
Story	Mundo	300x250	3	1	div-gpt-ad-324892860807243856-3	cube before second paragraph
Story	Mundo	728x90	2	2	div-gpt-ad-324892860807243856-2	bottom leaderboard
Story	Opinion	728x90	1	1	div-gpt-ad-587798549212885747-1	top leaderboard
Story	Opinion	300x250	3	1	div-gpt-ad-587798549212885747-3	cube before second paragraph
Story	Opinion	728x90	2	2	div-gpt-ad-587798549212885747-2	bottom leaderboard
Story	Others (Run Of Site)	728x90	1	1	div-gpt-ad-930890610326643866-1	top leaderboard
Story	Others (Run Of Site)	300x250	2	1	div-gpt-ad-930890610326643866-2	cube before second paragraph
Story	Others (Run Of Site)	728x90	3	2	div-gpt-ad-930890610326643866-3	bottom leaderboard
```

I wrote the following script to read from this TSV file, pull out just the rows relevant to galleries, create the chunks of JS code as described above, and write to a PHP file using a template:

```python
# This generates the JavaScript code that inserts ads in galleries between gallery items.
# Because the ad container IDs are not ordered numerically in relation to order of appearance,
# and the IDs are different for each category, generating the JavaScript code for 16
# ad containers across 7 categories would be cumbersome and error-prone.
from collections import defaultdict
import jinja2
import csv


def js_chunk(id, index):
    return jinja2.Template("""
        $('.gallery-item:nth-child({{ index }})').after('<div class="gallery-leaderboard"><hr><div id="{{ id }}"></div><hr></div>');
        googletag.cmd.push(function() { googletag.display("{{ id }}"); });
""").render(id=id, index=index)


gallery_ad_ids_by_category = defaultdict(lambda: {})
with open('admap.tsv', 'rb') as f:
    data_rows = csv.DictReader(f, dialect='excel-tab')
    gallery_rows = filter(lambda row: row['Page Type']=='Fotogalerias (Gallery)' and row['div id'].strip()!='', data_rows)
    for row in gallery_rows:
        category = row['Category']
        position = int(row['Position'])
        gallery_ad_ids_by_category[category][position] = row['div id']


with open('insert_ads.php.jinja2', 'rb') as f:
    file_template = jinja2.Template(f.read())

for category in gallery_ad_ids_by_category:
    filename = 'pg_{0}_insert_ads.php'.format(category)
    # We need to insert ads in reverse order, from last to first, because
    # inserting ads will change the indexing of elements later
    positions = sorted(gallery_ad_ids_by_category[category], reverse=True)
    # Because ads appear after every 2nd image, we need to multiply the
    # position value
    js_code = ''.join([js_chunk(gallery_ad_ids_by_category[category][position], 2*position) for position in positions])
    with open(filename, 'wb') as f:
        f.write(file_template.render(js_code=js_code))
```

This uses a template file for the resultant PHP file, just providing the context for the JavaScript code it generates:

```
<script>
(function($) {
    $(document).ready(function() {
{{ js_code }}
    });
})(jQuery);
</script> 
```

Running this script with `admap.tsv` and `insert_ads.php.jinja2` in the same directory will produce 7 PHP files, one for each category. These I concatenated to the end of the ad slot definition code for each category and a shim of code for ad debugging. For instance, this is the ad slot definition code for the *Noticias/Chicago* category:

```php
<?php
/*
This variable is set in functions.php for the theme.
*/
global $AD_TAG_DEV;
if ($AD_TAG_DEV) {
    $ptype = 'dev';
} else {
    $ptype = 'pg';
}
?>

<script type="text/javascript">
    googletag.cmd.push(function() {

        //Adslot 1 declaration
        gptadslots[1]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-1').setTargeting('pos',['1']).addService(googletag.pubads());

        //Adslot 5 declaration
        gptadslots[5]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-5').setTargeting('pos',['2']).addService(googletag.pubads());

        //Adslot 6 declaration
        gptadslots[6]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-6').setTargeting('pos',['3']).addService(googletag.pubads());

        //Adslot 7 declaration
        gptadslots[7]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-7').setTargeting('pos',['4']).addService(googletag.pubads());

        //Adslot 8 declaration
        gptadslots[8]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-8').setTargeting('pos',['5']).addService(googletag.pubads());

        //Adslot 9 declaration
        gptadslots[9]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-9').setTargeting('pos',['6']).addService(googletag.pubads());

        //Adslot 10 declaration
        gptadslots[10]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-10').setTargeting('pos',['7']).addService(googletag.pubads());

        //Adslot 11 declaration
        gptadslots[11]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-11').setTargeting('pos',['8']).addService(googletag.pubads());

        //Adslot 12 declaration
        gptadslots[12]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-12').setTargeting('pos',['9']).addService(googletag.pubads());

        //Adslot 13 declaration
        gptadslots[13]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-13').setTargeting('pos',['10']).addService(googletag.pubads());

        //Adslot 14 declaration
        gptadslots[14]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-14').setTargeting('pos',['11']).addService(googletag.pubads());

        //Adslot 15 declaration
        gptadslots[15]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-15').setTargeting('pos',['12']).addService(googletag.pubads());

        //Adslot 16 declaration
        gptadslots[16]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-16').setTargeting('pos',['13']).addService(googletag.pubads());

        //Adslot 2 declaration
        gptadslots[2]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-2').setTargeting('pos',['14']).addService(googletag.pubads());

        //Adslot 3 declaration
        gptadslots[3]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-3').setTargeting('pos',['15']).addService(googletag.pubads());

        //Adslot 4 declaration
        gptadslots[4]= googletag.defineSlot('/4011/trb.vivelohoy2/chicago', [[728,90]],'div-gpt-ad-640611892278301770-4').setTargeting('pos',['16']).addService(googletag.pubads());

        googletag.pubads().setTargeting('ptype',['<?php echo $ptype; ?>']);
        googletag.pubads().enableAsyncRendering();
        googletag.enableServices();
    });
</script>
<!-- End: GPT -->
```

The end result of the concatenation is the file `inc/ads/pg/noticias-chicago/header.php` which is then included in the header of photo gallery pages in the *Noticias/Chicago* category via the `print_ad_script()` function defined in [inc/ads.php](https://github.com/vivelohoy/vivelohoy-3.0/blob/master/wp-content/themes/twentythirteen-child/inc/ads.php). This function is called via `print_ad_script("photo gallery");` found in [header.php](https://github.com/vivelohoy/vivelohoy-3.0/blob/master/wp-content/themes/twentythirteen-child/header.php#L49) when the post is determined to have a gallery post format.