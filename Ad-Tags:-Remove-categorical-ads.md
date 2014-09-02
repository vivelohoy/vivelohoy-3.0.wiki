Currently (September 2, 2014), the way that we have requested ad tags is for special ad codes depending on the type of page of the site and further broken down by category of content. Our ad tag requests are distinguished as follows:

* Home Page
* Section Front (in terms of WordPress, listing of posts by category)
  * Deportes
  * Entretenimiento
  * Opinion
  * Noticias (not matching one of the specific Noticias subcategories below)
  * Chicago (Noticias)
  * EEUU (Noticias)
  * Mundo (Noticias)
  * Fotogalerias
  * Default (not matching one of the above categories)
* Story (in terms of WordPress, a post)
  * Deportes
  * Entretenimiento
  * Opinion
  * Noticias (not matching one of the specific Noticias subcategories below)
  * Chicago (Noticias)
  * EEUU (Noticias)
  * Mundo (Noticias)
  * Default (not matching one of the above categories)
* Fotogalerias (in terms of WordPress, a post in the Gallery format)
  * Deportes
  * Entretenimiento
  * Opinion
  * Noticias (not matching one of the specific Noticias subcategories below)
  * Chicago (Noticias)
  * EEUU (Noticias)
  * Mundo (Noticias)
  * Default (not matching one of the above categories)

This breakdown is at odds with the way our content is organized in WordPress, and with the way WordPress itself works. Since there are no hard restrictions in WordPress that a post belong to only one of the above categories, there arise complications. Consider a story that belongs to WordPress categories "Deportes", "Noticias", and "Chicago". Which ads should be shown on this story?

It is also rather complex to implement these ads, as we have specific JavaScript header code to provide for each category and type of page (26 in all), specific ad types and ad positions for each type of page, and specific ad container IDs for each ad position and type.

We should restrict the categories that are available to our writers to:

* Chicago (Noticias)
* EEUU (Noticias)
* Mundo (Noticias)
* Deportes
* Entretenimiento
* Opinion

Any further subcategorization, such as Futbol within Deportes, should be denoted using a WordPress Tag instead of a Category. The writers should each choose only one of the above categories so we do not have to deal with category confusion.

Our breakdown would then be:

* Home Page
* Section Front
  * Chicago (Noticias)
  * EEUU (Noticias)
  * Mundo (Noticias)
  * Deportes
  * Entretenimiento
  * Opinion
  * General/Other
* Story
  * Chicago (Noticias)
  * EEUU (Noticias)
  * Mundo (Noticias)
  * Deportes
  * Entretenimiento
  * Opinion
  * General/Other
* Photo Gallery (Fotogalerias)
  * Chicago (Noticias)
  * EEUU (Noticias)
  * Mundo (Noticias)
  * Deportes
  * Entretenimiento
  * Opinion
  * General/Other

