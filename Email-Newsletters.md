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

In order to allow people to subscribe to updates on the front page (i.e. new posts on the site in general) we must create an [RSS-to-email](http://mailchimp.com/features/rss-to-email/) group in MailChimp using the RSS address `http://vivelohoy.com/feed/`. As described in [this third party blog post](http://sispg.com/rss-campaigns-with-mailchimp/) on using RSS feeds from WordPress with MailChimp, there's still a fair bit of customization that needs to be done on the output of the WordPress RSS feed. For instance, the RSS feed doesn't display images by default suitable for email delivery. The blog post recommends editing a core WordPress file which is a big no-no with WordPress development. [This blog post](http://voodoopress.com/include-images-in-your-wordpress-rss-feed/) describes a better way to customize your RSS feed content to include an image in the excerpt. More information [on this blog post](http://digwp.com/2012/10/customizing-wordpress-feeds/) and [in the WordPress Codex](http://codex.wordpress.org/Plugin_API/Action_Reference/rss2_item). 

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

#### more research on image insertion

- More info from MailChimp on customizing your RSS feed: http://blog.mailchimp.com/rss-to-email-enhancement-for-publishers/
- Some simple example code for adding an image to the RSS feed can be found in the source to this plugin: https://wordpress.org/plugins/wp-rss-images/
- This thread on the WordPress support forums has to do with including images in MailChimp using the RSS-to-email feature: https://wordpress.org/support/topic/rss-feed-in-mail-chimp-featured-images
- Similar discussion thread on StackOverflow: http://stackoverflow.com/questions/9123531/add-wordpress-featured-image-to-rss-feed
- guide to adding an image to your WordPress RSS Feed for use with MailChimp: http://www.chykalophia.com/adding-wp-featured-image-to-mailchimp-rss-campaign/

### Creating the campaigns

MailChimp uses its own terminology to refer to tags in the RSS XML, which is [explained here](http://kb.mailchimp.com/merge-tags/rss-merge-tags). 

Here's an example of an item from [the RSS feed for the front page](http://vivelohoy.com/feed/):

```xml
<item>
<title>
Redes sociales y móviles, claves para predecir la expansión del ébola
</title>
<link>
http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola
</link>
<comments>
http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola#comments
</comments>
<pubDate>Wed, 15 Oct 2014 19:08:31 +0000</pubDate>
<dc:creator>
<![CDATA[ Agencia EFE ]]>
</dc:creator>
<category>
<![CDATA[ Mundo ]]>
</category>
<category>
<![CDATA[ Ebola ]]>
</category>
<category>
<![CDATA[ internet ]]>
</category>
<category>
<![CDATA[ redes sociales ]]>
</category>
<guid isPermaLink="false">http://www.vivelohoy.com/?p=8422290</guid>
<description>
<![CDATA[
<p>Las tecnologías, junto con el análisis de las ingentes cantidades de datos en blogs, webs, tuits o redes sociales sanitarias y de expertos revolucionan la estadística y la forma de hacer predicciones científicas.</p> <p>The post <a rel="nofollow" href="http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola">Redes sociales y móviles, claves para predecir la expansión del ébola</a> appeared first on <a rel="nofollow" href="http://www.vivelohoy.com">Vivelohoy</a>.</p>
]]>
</description>
<content:encoded>
<![CDATA[
<figure id="attachment_8422291" style="width: 860px;" class="wp-caption aligncenter"><img class="size-large wp-image-8422291" src="http://www.vivelohoy.com/wp-content/uploads/2014/10/Screen-Shot-2014-10-15-at-2.06.27-PM-860x428.png" alt="Imagen de la aplicación desarrollada para rastrear las alerta
]]>
<![CDATA[
s y contagios por el ébola. HEALTHMAP.ORG" width="860" height="428" /><figcaption class="wp-caption-text">Imagen de la aplicación desarrollada para rastrear las alertas y contagios por el ébola. HEALTHMAP.ORG</figcaption></figure> <p><strong>MADRID —</strong> La predicción de la expansión de epidemias como el ébola en África tiene aliados como la tecnología y las redes sociales, que permiten el análisis de palabras claves en Internet tipo &#8220;fiebre&#8221; para monitorizar enfermedades o el seguimiento de llamadas telefónicas para detectar traslados a hospitales.</p> <p>Las tecnologías, junto con el análisis de las ingentes cantidades de datos en blogs, webs, tuits o redes sociales sanitarias y de expertos, que son todo un filón de información en expansión, están revolucionando la estadística y la forma de hacer predicciones científicas.</p> <p>&#8220;Cuanta más información, mejores predicciones, es decir, con mucha mayor celeridad y calidad&#8221;, aseguró la catedrática Rosa Elvira Lillo Rodríguez, del Departamento de Estadística de la Universidad Carlos III de Madrid.</p> <p>Los nuevos datos con los que trabaja ahora la Estadística aportan mucho conocimiento y además en tiempo real: resultados de búsquedas en Google, palabras claves sobre estados de salud compartidos en redes sociales, información de sanitarios en internet, control de llamadas telefónicas para trazar recorridos y saber qué población se traslada al hospital, entre otros, señaló la experta.</p> <p>La catedrática se refirió al potencial de herramientas en funcionamiento como &#8220;Health Map&#8221;, una aplicación desarrollada por epidemiólogos y expertos de software en el Hospital Infantil de Boston (EEUU), que monitoriza información digital y contribuye en la vigilancia y detección de &#8220;amenazas&#8221; sanitarias públicas.</p> <p>Esta herramienta, ya popular para el seguimiento de otras epidemias, utiliza algoritmos para recorrer redes sociales, webs de noticias locales, prensa en internet, blogs, sitios gubernamentales, información compartida en redes sociales médicas y otras fuentes, con el fin de rastrear posibles brotes de enfermedades.</p> <p>Con miles y miles de datos, además de una serie de algoritmos, la aplicación detectó hace unos meses que una misteriosa fiebre hemorrágica se esparcía por África, y además lo hizo nueve días antes de que lo anunciara la Organización Mundial de la Salud (OMS).</p> <p>La experta explicó que este tipo de herramientas aplican &#8220;procesos estocásticos&#8221;, que son los que buscan &#8220;patrones matemáticos para modelizar el azar con parámetros calculados mediante datos de distintas fuentes de información&#8221;.</p> <p>Pese a que los sistemas sanitarios en África son &#8220;muy débiles&#8221;, sin apenas infraestructuras, los teléfonos móviles proliferan sin parar, especialmente en las ciudades, lo que podría aprovecharse para establecer nuevas estrategias en la lucha contra enfermedades.</p> <p>El tráfico de direcciones IP en internet en el continente africano se habrá multiplicado por cinco en 2018, según Cisco. De acuerdo a sus previsiones, en el conjunto de esa región y Oriente Próximo, en el período de 2013 a 2018 se habrá doblado el número de internautas hasta los 431 millones, y la cifra de dispositivos conectados será de 2.000 millones.</p> <p>En medicina, según la experta, el papel de la estadística está siendo determinante no solo para predecir la expansión de enfermedades sino especialmente en el desarrollo de vacunas.</p> <p>Asimismo, en procedimientos sanitarios tan populares como la clasificación en hospitales de grupos de riesgo de embarazadas que podrían estar gestando un hijo con Síndrome de Down.</p> <p>Recordó que, además en la crisis del ébola, el funcionamiento cada vez más frecuente de escáneres en aeropuertos para controlar posibles estados febriles de la gente se sustentan también en modelos estadísticos.</p> <p>La experta admitió que en ocasiones, sin embargo, se está &#8220;sobreestimando&#8221; el potencial de las predicciones a partir del Big Data; por ejemplo, con ciertos estudios anteriores para monitorizar la expansión de epidemias de gripe común a partir de búsquedas en Google.</p> <p>Las técnicas estadísticas vinculadas al espectro digital no avanzan tan rápido como el volcado de información en internet, advirtió la experta, tras destacar que, en las redes sociales se puede mentir para adulterar datos, pero la estadística tiene muy calculada esa posibilidad.</p> <p>Para terminar, se refirió a estos mapas digitales de salud que se están desarrollando a partir de Big Data como herramientas claramente eficaces para controlar enfermedades, aunque, otra cosa, ha añadido, es que se llegue a tiempo en la actual crisis del ébola.</p> <p><strong>—Este artículo fue escrito por Amaya Quincoces Riesco</strong></p> <p>The post <a rel="nofollow" href="http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola">Redes sociales y móviles, claves para predecir la expansión del ébola</a> appeared first on <a rel="nofollow" href="http://www.vivelohoy.com">Vivelohoy</a>.</p>
]]>
</content:encoded>
<wfw:commentRss>
http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola/feed
</wfw:commentRss>
<slash:comments>0</slash:comments>
</item>
```

Let's break this down and map it to WordPress fields.

#### WordPress Field: Title

##### MailChimp RSS Merge Tag

```
*|RSSITEM:TITLE|*
```

##### Original RSS Example Code

```xml
<title>
Redes sociales y móviles, claves para predecir la expansión del ébola
</title>
```

#### WordPress Field: Permalink

##### MailChimp RSS Merge Tag

```
*|RSSITEM:URL|*
```

##### Original RSS Example Code

```xml
<link>
http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola
</link>
```

#### WordPress Field: Date Published

##### MailChimp RSS Merge Tag

```
*|RSSITEM:DATE|*
```

##### Original RSS Example Code

```xml
<pubDate>Wed, 15 Oct 2014 19:08:31 +0000</pubDate>
```

#### WordPress Field: Author

##### MailChimp RSS Merge Tag

```
*|RSSITEM:AUTHOR|*
```

##### Original RSS Example Code

```xml
<dc:creator>
<![CDATA[ Agencia EFE ]]>
</dc:creator>
```

#### WordPress Field: Categories

##### MailChimp RSS Merge Tag

```
*|RSSITEM:CATEGORIES|*
```

##### Original RSS Example Code

```xml
<category>
<![CDATA[ Mundo ]]>
</category>
<category>
<![CDATA[ Ebola ]]>
</category>
<category>
<![CDATA[ internet ]]>
</category>
<category>
<![CDATA[ redes sociales ]]>
</category>
```

#### WordPress Field: Excerpt

##### MailChimp RSS Merge Tag

```
*|RSSITEM:CONTENT|*
```

##### Original RSS Example Code

```xml
<description>
<![CDATA[
<p>Las tecnologías, junto con el análisis de las ingentes cantidades de datos en blogs, webs, tuits o redes sociales sanitarias y de expertos revolucionan la estadística y la forma de hacer predicciones científicas.</p> <p>The post <a rel="nofollow" href="http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola">Redes sociales y móviles, claves para predecir la expansión del ébola</a> appeared first on <a rel="nofollow" href="http://www.vivelohoy.com">Vivelohoy</a>.</p>
]]>
</description>
```

(**NOTE**: In this example, the text `<p>The post <a rel="nofollow" href="http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola">Redes sociales y móviles, claves para predecir la expansión del ébola</a> appeared first on <a rel="nofollow" href="http://www.vivelohoy.com">Vivelohoy</a>.</p>` was added by the WordPress SEO plugin. In order to remove that, you must go into the RSS settings section in the WordPress SEO plugin ([as noted in this stackoverflow thread](http://wordpress.stackexchange.com/a/111253)))

#### WordPress Field: Post Content

##### MailChimp RSS Merge Tag

```
*|RSSITEM:CONTENT_FULL|*
```

##### Original RSS Example Code

```xml
<content:encoded>
<![CDATA[
<figure id="attachment_8422291" style="width: 860px;" class="wp-caption aligncenter"><img class="size-large wp-image-8422291" src="http://www.vivelohoy.com/wp-content/uploads/2014/10/Screen-Shot-2014-10-15-at-2.06.27-PM-860x428.png" alt="Imagen de la aplicación desarrollada para rastrear las alerta
]]>
<![CDATA[
s y contagios por el ébola. HEALTHMAP.ORG" width="860" height="428" /><figcaption class="wp-caption-text">Imagen de la aplicación desarrollada para rastrear las alertas y contagios por el ébola. HEALTHMAP.ORG</figcaption></figure> <p><strong>MADRID —</strong> La predicción de la expansión de epidemias como el ébola en África tiene aliados como la tecnología y las redes sociales, que permiten el análisis de palabras claves en Internet tipo &#8220;fiebre&#8221; para monitorizar enfermedades o el seguimiento de llamadas telefónicas para detectar traslados a hospitales.</p> <p>Las tecnologías, junto con el análisis de las ingentes cantidades de datos en blogs, webs, tuits o redes sociales sanitarias y de expertos, que son todo un filón de información en expansión, están revolucionando la estadística y la forma de hacer predicciones científicas.</p> <p>&#8220;Cuanta más información, mejores predicciones, es decir, con mucha mayor celeridad y calidad&#8221;, aseguró la catedrática Rosa Elvira Lillo Rodríguez, del Departamento de Estadística de la Universidad Carlos III de Madrid.</p> <p>Los nuevos datos con los que trabaja ahora la Estadística aportan mucho conocimiento y además en tiempo real: resultados de búsquedas en Google, palabras claves sobre estados de salud compartidos en redes sociales, información de sanitarios en internet, control de llamadas telefónicas para trazar recorridos y saber qué población se traslada al hospital, entre otros, señaló la experta.</p> <p>La catedrática se refirió al potencial de herramientas en funcionamiento como &#8220;Health Map&#8221;, una aplicación desarrollada por epidemiólogos y expertos de software en el Hospital Infantil de Boston (EEUU), que monitoriza información digital y contribuye en la vigilancia y detección de &#8220;amenazas&#8221; sanitarias públicas.</p> <p>Esta herramienta, ya popular para el seguimiento de otras epidemias, utiliza algoritmos para recorrer redes sociales, webs de noticias locales, prensa en internet, blogs, sitios gubernamentales, información compartida en redes sociales médicas y otras fuentes, con el fin de rastrear posibles brotes de enfermedades.</p> <p>Con miles y miles de datos, además de una serie de algoritmos, la aplicación detectó hace unos meses que una misteriosa fiebre hemorrágica se esparcía por África, y además lo hizo nueve días antes de que lo anunciara la Organización Mundial de la Salud (OMS).</p> <p>La experta explicó que este tipo de herramientas aplican &#8220;procesos estocásticos&#8221;, que son los que buscan &#8220;patrones matemáticos para modelizar el azar con parámetros calculados mediante datos de distintas fuentes de información&#8221;.</p> <p>Pese a que los sistemas sanitarios en África son &#8220;muy débiles&#8221;, sin apenas infraestructuras, los teléfonos móviles proliferan sin parar, especialmente en las ciudades, lo que podría aprovecharse para establecer nuevas estrategias en la lucha contra enfermedades.</p> <p>El tráfico de direcciones IP en internet en el continente africano se habrá multiplicado por cinco en 2018, según Cisco. De acuerdo a sus previsiones, en el conjunto de esa región y Oriente Próximo, en el período de 2013 a 2018 se habrá doblado el número de internautas hasta los 431 millones, y la cifra de dispositivos conectados será de 2.000 millones.</p> <p>En medicina, según la experta, el papel de la estadística está siendo determinante no solo para predecir la expansión de enfermedades sino especialmente en el desarrollo de vacunas.</p> <p>Asimismo, en procedimientos sanitarios tan populares como la clasificación en hospitales de grupos de riesgo de embarazadas que podrían estar gestando un hijo con Síndrome de Down.</p> <p>Recordó que, además en la crisis del ébola, el funcionamiento cada vez más frecuente de escáneres en aeropuertos para controlar posibles estados febriles de la gente se sustentan también en modelos estadísticos.</p> <p>La experta admitió que en ocasiones, sin embargo, se está &#8220;sobreestimando&#8221; el potencial de las predicciones a partir del Big Data; por ejemplo, con ciertos estudios anteriores para monitorizar la expansión de epidemias de gripe común a partir de búsquedas en Google.</p> <p>Las técnicas estadísticas vinculadas al espectro digital no avanzan tan rápido como el volcado de información en internet, advirtió la experta, tras destacar que, en las redes sociales se puede mentir para adulterar datos, pero la estadística tiene muy calculada esa posibilidad.</p> <p>Para terminar, se refirió a estos mapas digitales de salud que se están desarrollando a partir de Big Data como herramientas claramente eficaces para controlar enfermedades, aunque, otra cosa, ha añadido, es que se llegue a tiempo en la actual crisis del ébola.</p> <p><strong>—Este artículo fue escrito por Amaya Quincoces Riesco</strong></p> <p>The post <a rel="nofollow" href="http://www.vivelohoy.com/noticias/mundo/8422290/redes-sociales-y-moviles-claves-para-predecir-la-expansion-del-ebola">Redes sociales y móviles, claves para predecir la expansión del ébola</a> appeared first on <a rel="nofollow" href="http://www.vivelohoy.com">Vivelohoy</a>.</p>
]]>
</content:encoded>
```