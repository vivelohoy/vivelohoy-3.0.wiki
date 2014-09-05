We have an awful lot of categories carried over from the old content. To be precise, with the following SQL query we can determine exactly how many:

```SQL
SELECT COUNT(*) FROM `wp_terms`
JOIN `wp_term_taxonomy`
    ON wp_terms.term_id = wp_term_taxonomy.term_id
WHERE wp_term_taxonomy.taxonomy = "category";
```

__1059 categories__. Holy cow. Let's see how they're actually used.

With this query we can find out how many posts belong to each category, ordered in descending popularity:

```SQL
SELECT COUNT(*) AS Count, wp_terms.name as Category
FROM  `wp_terms` 
JOIN  `wp_term_taxonomy` 
JOIN  `wp_term_relationships` 
JOIN  `wp_posts` 
    ON wp_terms.term_id = wp_term_taxonomy.term_id
    AND wp_term_taxonomy.term_taxonomy_id = wp_term_relationships.term_taxonomy_id
    AND wp_term_relationships.object_id = wp_posts.ID
WHERE wp_term_taxonomy.taxonomy = "category"
GROUP BY Category
ORDER BY Count DESC;
```

### Results:

| Count | Category |
| -----:| -------- |
| 10220 | Noticias |
| 5745 | Deportes |
| 5481 | Chicago |
| 4429 | Entretenimiento |
| 3095 | Mundo |
| 2971 | EEUU |
| 2770 | Fútbol |
| 1584 | Los Ángeles |
| 1322 | Música |
| 1062 | Fotogalerías |
| 818 | Cine |
| 782 | Boxeo |
| 699 | Negocios |
| 465 | NFL |
| 465 | Uncategorized |
| 427 | Béisbol |
| 420 | Cultura |
| 417 | Vida |
| 372 | Basquetbol |
| 335 | English |
| 168 | Olimpiadas |
| 157 | Opinión |
| 106 | Literatura |
| 97 | Automovilismo |
| 79 | América Latina |
| 69 | Padres |
| 64 | MMA |
| 61 | Tenis |
| 60 | México |
| 44 | Atletismo |
| 29 | Technologia |
| 28 | immigration |
| 26 | Ciclismo |
| 25 | politics |
| 17 | government |
| 16 | patrocinado |
| 16 | election |
| 13 | crime, law and justice |
| 13 | politics (general) |
| 12 | Inmigración |
| 11 | crime |
| 11 | music |
| 10 | arts, culture and entertainment |
| 10 | lifestyle and leisure |
| 10 | basketball |
| 9 | culture (general) |
| 9 | cinema |
| 8 | people |
| 8 | Emprendedores |
| 7 | health |
| 7 | government debt |
| 7 | Sin categoría |
| 7 | political campaigns |
| 7 | drug trafficking |
| 7 | technology (general) |
| 6 | economy (general) |
| 6 | sport |
| 6 | political candidates |
| 6 | Narcotráfico |
| 6 | Política |
| 6 | law enforcement |
| 6 | religion and belief |
| 6 | Violencia Domestica |
| 6 | human interest |
| 5 | diplomacy |
| 5 | Baloncesto |
| 5 | human rights |
| 5 | Deporte |
| 5 | national elections |
| 5 | national government |
| 5 | labour |
| 5 | Bazar |
| 5 | company information |
| 4 | social issues (general) |
| 4 | food |
| 4 | minority group |
| 4 | islam |
| 4 | family |
| 4 | education |
| 4 | racism |
| 4 | economy, business and finance |
| 4 | migration |
| 4 | police |
| 4 | religious conflict |
| 4 | genocide |
| 4 | Illinois |
| 4 | healthcare policy |
| 4 | debt market |
| 4 | Arte, cultura e espectáculos |
| 4 | arrest |
| 4 | arts (general) |
| 4 | population |
| 4 | social issue |
| 4 | civil rights |
| 4 | political systems |
| 3 | senior citizens |
| 3 | government health care |
| 3 | demographics |
| 3 | crisis |
| 3 | refugee |
| 3 | ethics |
| 3 | discrimination |
| 3 | voting |
| 3 | civil war |
| 3 | Eleccións nacionais |
| 3 | Espectáculos (xeral) |
| 3 | Fotografía |
| 3 | Moda |
| 3 | Eleccións |
| 3 | natural disasters |
| 3 | computing and information technology |
| 3 | mass media |
| 3 | literature |
| 3 | boxing |
| 3 | history |
| 3 | conflict (general) |
| 3 | National Basketball Association (North American Professional) |
| 3 | justice and rights |
| 3 | gays and lesbians |
| 3 | belief (faith) |
| 3 | macro economics |
| 2 | energy |
| 2 | oil and gas - upstream activities |
| 2 | award and prize |
| 2 | economic indicator |
| 2 | (US) National Football League (NFL) (North American) |
| 2 | illegal immigrants |
| 2 | population and census |
| 2 | accomplishment |
| 2 | political dissent |
| 2 | photography |
| 2 | religious event |
| 2 | employment |
| 2 | government aid |
| 2 | Inmigrantes ilegais |
| 2 | treaty and international organisation-DEPRECATED |
| 2 | parties and movements |
| 2 | national or ethnic minority |
| 2 | language |
| 2 | entertainment (general) |
| 2 | state budget and tax |
| 2 | corruption |
| 2 | customs and tradition |
| 2 | Homosexualidade |
| 2 | disaster and accident |
| 2 | cultural development |
| 2 | democracy |
| 2 | commodity markets |
| 2 | war |
| 2 | Familia |
| 2 | Negocios (xeral) |
| 2 | christianity |
| 2 | film festival |
| 2 | Papa |
| 2 | religious leader |
| 2 | Migración |
| 2 | civil unrest |
| 2 | judaism |
| 2 | marriage |
| 2 | Automobilismo |
| 2 | Música popular |
| 1 | international military intervention |
| 1 | gaming and lottery |
| 1 | Funeral |
| 1 | Estudantes |
| 1 | engineering |
| 1 | telecommunication service |
| 1 | Racismo |
| 1 | festive event (including carnival) |
| 1 | Crime organizado |
| 1 | relief and aid organisation |
| 1 | defence |
| 1 | celebrity |
| 1 | Política económica |
| 1 | news agency |
| 1 | criminal |
| 1 | pollution |
| 1 | human mishap |
| 1 | Economía (xeral) |
| 1 | Teatro |
| 1 | death and dying |
| 1 | music industry |
| 1 | consultancy service |
| 1 | shooting |
| 1 | cinema industry |
| 1 | Extradición |
| 1 | Sida |
| 1 | Adiccións |
| 1 | environmental issue |
| 1 | securities |
| 1 | Rock and Roll |
| 1 | unrest, conflicts and war |
| 1 | health insurance |
| 1 | Investigación |
| 1 | oil and gas - downstream activities |
| 1 | religious festival or holiday |
| 1 | television |
| 1 | medicine |
| 1 | laws |
| 1 | financial and business service |
| 1 | disaster (general) |
| 1 | security measures |
| 1 | Bibliotecas e museos |
| 1 | environmental politics |
| 1 | manufacturing and engineering |
| 1 | unemployment |
| 1 | business (general) |
| 1 | pope |
| 1 | Candidatos políticos |
| 1 | Campañas políticas |
| 1 | software |
| 1 | retail |
| 1 | online |
| 1 | abusive behaviour |
| 1 | process industry |
| 1 | social problems |
| 1 | inflation and deflation |
| 1 | media |
| 1 | abortion |
| 1 | consumer goods |
| 1 | society |
| 1 | family planning |
| 1 | war crime |
| 1 | energy and resource |
| 1 | church and state relations |
| 1 | stock activity |
| 1 | fishing |
| 1 | television industry |
| 1 | disabled |
| 1 | teen-agers |
| 1 | values |
| 1 | environmental pollution |
| 1 | students |
| 1 | credit and debt |
| 1 | economic policy |
| 1 | parliament |
| 1 | constitution |
| 1 | fashion |
| 1 | international relations-DEPRECATED |
| 1 | global warming |
| 1 | peace negotiations-DEPRECATED |
| 1 | road transport |
| 1 | health treatment |
| 1 | AIDS |
| 1 | massacre |
| 1 | personal weapon control |
| 1 | telecommunication equipment |

Only 247 categories are listed here, indicating that __812 categories exist but aren't even being used__. All 1059 categories are shown in the tiny All Categories box every time a user creates a post, which, besides making category selection cumbersome, just adds to the weight of that admin page being served every time.

To find all posts associated with a given category, let's use the example of the "basketball" category with 10 posts, we can use this query:

```SQL
SELECT  CONCAT(  "http://vivelohoy3.wpengine.com/basketball/", wp_posts.ID,  "/", wp_posts.post_name ) AS URL
FROM  `wp_terms` 
JOIN  `wp_term_taxonomy` 
JOIN  `wp_term_relationships` 
JOIN  `wp_posts` 
    ON wp_terms.term_id = wp_term_taxonomy.term_id
    AND wp_term_taxonomy.term_taxonomy_id = wp_term_relationships.term_taxonomy_id
    AND wp_term_relationships.object_id = wp_posts.ID
WHERE wp_term_taxonomy.taxonomy = "category"
    AND wp_terms.name =  "basketball"
```

| URL |
| --- |
| http://vivelohoy3.wpengine.com/basketball/8173398/nba-miami-heat-y-lakers-comprometidos-con-etiqueta-de-favoritos |
| http://vivelohoy3.wpengine.com/basketball/8181697/nba-spurs-y-bulls-debutan-con-buen-pie-en-la-nba-lakers-en-noche-de-brujas |
| http://vivelohoy3.wpengine.com/basketball/8202379/nba-new-lakers-coach-dantoni-aims-for-return-of-showtime |
| http://vivelohoy3.wpengine.com/basketball/8254911/los-clippers-consiguen-su-decimocuarto-triunfo-consecutivo |
| http://vivelohoy3.wpengine.com/basketball/8255450/126-114-lakers-pierden-en-denver-howard-es-expulsado |
| http://vivelohoy3.wpengine.com/basketball/8258321/chris-paul-keeps-clippers-on-top-in-battle-of-los-angeles |
| http://vivelohoy3.wpengine.com/basketball/8262862/harden-brilla-y-guia-a-los-rockets-en-triunfo-125-112-ante-los-lakers |
| http://vivelohoy3.wpengine.com/basketball/8321846/nba-all-star-media-day-en-vivo-desde-houston |
| http://vivelohoy3.wpengine.com/basketball/8325234/fallece-jerry-buss-propietario-de-los-angeles-lakers |
| http://vivelohoy3.wpengine.com/basketball/8350171/rodman-estos-heat-no-tendria-opcion-de-ganar-a-nuestros-chicago-bulls |

### Deletion

Let's say we wanted to delete the "basketball" category. I think it would happen something like this (to be revised and experimented with on safe data - 27/8/2014):

```SQL
DELETE FROM wp_term_relationships
WHERE term_taxonomy_id = (SELECT taxonomy_id 
                            FROM wp_term_taxonomy 
                            WHERE term_id = (SELECT term_id 
                                                FROM wp_terms 
                                                WHERE name = "basketball"));

DELETE FROM wp_term_taxonomy
WHERE term_id = (SELECT term_id 
                    FROM wp_terms 
                    WHERE name = "basketball");

DELETE FROM wp_terms
WHERE name = "basketball";
```

Since the relationship of a post to a given category is stored in the `wp_term_relationships` table only, then I *think* this should remove the category without screwing up the associated posts.

### Considering Orphans

Let's say that we want to cull our categories down to the following:

* Deportes
* Entretenimiento
* Noticias/Chicago
* Noticias/EEUU
* Noticias/Mundo
* Opinión

If we simply delete every other category, and remove associations with posts in the process, how many posts will end up with no category? That is, how many posts don't belong to at least one of the above chosen categories?

Let's first create a table of just all published posts:

```sql
CREATE TABLE tmp_published_posts AS
    SELECT *
    FROM wp_posts
    WHERE post_status = "publish"
        AND post_type = "post";
CREATE INDEX id_index ON tmp_published_posts(ID);
```

To get a count of the published posts, we can run:

```sql
SELECT COUNT(*) FROM tmp_published_posts;
```

With a database dump from 2014-09-05, this number is 25414.

Let's now create a list of post IDs corresponding to posts that belong to at least one of the categories we care about:

```sql
CREATE TABLE tmp_categorized_post_ids AS
    SELECT DISTINCT tmp_published_posts.ID as ID
    FROM  `wp_terms` 
    JOIN  `wp_term_taxonomy` 
    JOIN  `wp_term_relationships` 
    JOIN  `tmp_published_posts` 
        ON wp_terms.term_id = wp_term_taxonomy.term_id
        AND wp_term_taxonomy.term_taxonomy_id = wp_term_relationships.term_taxonomy_id
        AND wp_term_relationships.object_id = tmp_published_posts.ID
    WHERE wp_term_taxonomy.taxonomy = "category"
        AND wp_terms.name IN ('Deportes', 'Chicago', 'Entretenimiento', 'Mundo', 'EEUU', 'Opinión')
    ORDER BY ID;
CREATE INDEX id_index ON tmp_categorized_post_ids(ID);
```

By running `SELECT COUNT(*) from tmp_categorized_post_ids;` we see that there are 21510 categorized posts.

Let's also create a list of published posts and all categories associated with each:

```sql
CREATE TABLE tmp_post_categories AS
    SELECT wp_terms.name AS Category, tmp_published_posts.ID AS ID
    FROM  `wp_terms` 
    JOIN  `wp_term_taxonomy` 
    JOIN  `wp_term_relationships` 
    JOIN  `tmp_published_posts` 
        ON wp_terms.term_id = wp_term_taxonomy.term_id
        AND wp_term_taxonomy.term_taxonomy_id = wp_term_relationships.term_taxonomy_id
        AND wp_term_relationships.object_id = tmp_published_posts.ID
    WHERE wp_term_taxonomy.taxonomy = "category"
    ORDER BY ID, Category;
CREATE INDEX id_index ON tmp_post_categories(ID);
CREATE INDEX category_index ON tmp_post_categories(Category);
```

Using this table, we can get a list of categories for a given post by ID (in this example the post ID is 8419086):

```sql
SELECT wp_terms.name AS Category
FROM  `wp_terms` 
JOIN  `wp_term_taxonomy` 
JOIN  `wp_term_relationships` 
JOIN  `tmp_published_posts` 
    ON wp_terms.term_id = wp_term_taxonomy.term_id
    AND wp_term_taxonomy.term_taxonomy_id = wp_term_relationships.term_taxonomy_id
    AND wp_term_relationships.object_id = tmp_published_posts.ID
WHERE wp_term_taxonomy.taxonomy = "category"
    AND tmp_published_posts.ID = 8419086
ORDER BY Category;
```

Now let's create a list of posts that do not belong to any of the categories we care about:

```sql
CREATE TABLE tmp_uncategorized_posts AS
    SELECT *
    FROM tmp_published_posts
    WHERE ID NOT IN (SELECT ID
                     FROM tmp_categorized_post_ids);
CREATE INDEX id_index ON tmp_uncategorized_posts(ID);
```

We get 3904 for the number of such posts (`SELECT COUNT(*) FROM tmp_uncategorized_posts;`), which checks out given that we found there were 25414 total published posts with 21510 of those having at least one of the categories we care about.

Let's create a list of these posts and their associated categories:

```sql
CREATE TABLE tmp_irrelevant_post_categories AS
    SELECT *
    FROM tmp_post_categories 
    WHERE ID IN (SELECT ID
                 FROM tmp_uncategorized_posts);
CREATE INDEX id_index ON tmp_irrelevant_post_categories(ID);
CREATE INDEX category_index ON tmp_irrelevant_post_categories(Category);
```

With `SELECT COUNT(DISTINCT Category) FROM tmp_irrelevant_post_categories;` we find that there are 97 such categories that we'll need to re-map if we want to avoid orphaning these posts.

We can create a histogram of the the categories and how many posts are related to each with this code:

```sql
SELECT COUNT(Category) as Count, Category
FROM tmp_irrelevant_post_categories
GROUP BY Category
ORDER BY Count DESC;
```

With output:

Count  | Category | Map To
------:| -------- | ------
1550   | Noticias | 
1205   | Los Ángeles | EEUU
532    | Negocios | 
410    | Uncategorized | 
251    | Vida | 
164    | English | 
162    | Música | Entretenimiento
105    | Basquetbol | Deportes
96     | Cultura | Entretenimiento
80     | Boxeo | Deportes
76     | Cine | Entretenimiento
58     | Fotogalerías | 
55     | América Latina | Mundo
53     | Fútbol | Deportes
53     | México | Mundo
37     | Padres | 
29     | NFL | Deportes
25     | Literatura | Entretenimiento
22     | Technologia | 
16     | patrocinado | 
13     | Emprendedores | 
12     | Automovilismo | 
11     | Béisbol | Deportes
10     | MMA | Deportes
7      | basketball | Deportes
6      | Sin categoría | 
6      | sport | Deportes
5      | technology (general) | 
5      | Baloncesto | 
4      | health | 
4      | cinema | Entretenimiento
4      | lifestyle and leisure | Entretenimiento
4      | Deporte | Deportes
4      | immigration | 
4      | Narcotráfico | 
3      | drug trafficking | 
3      | National Basketball Association (North American Professional) | Deportes
3      | Bazar | 
3      | politics | 
3      | crime | 
3      | music | Entretenimiento
2      | labour | 
2      | Inmigración | EEUU
2      | people | 
2      | crime, law and justice | 
2      | education | 
2      | (US) National Football League (NFL) (North American) | Deportes
2      | arts, culture and entertainment | Entretenimiento
1      | human interest | 
1      | politics (general) | 
1      | Crime organizado | 
1      | debt market | 
1      | mass media | 
1      | election | 
1      | music industry | Entretenimiento
1      | accomplishment | 
1      | ethics | 
1      | Negocios (xeral) | 
1      | Automobilismo | 
1      | food | 
1      | political campaigns | 
1      | business (general) | 
1      | shooting | 
1      | company information | 
1      | state budget and tax | 
1      | Moda | 
1      | Arte, cultura e espectáculos | Entretenimiento
1      | fashion | Entretenimiento
1      | human rights | 
1      | religious event | 
1      | social issue | 
1      | telecommunication equipment | 
1      | AIDS | 
1      | Familia | 
1      | news agency | 
1      | Papa | 
1      | health treatment | 
1      | Ciclismo | 
1      | Inmigrantes ilegais | 
1      | Sida | 
1      | culture (general) | Entretenimiento
1      | macro economics | 
1      | Estudantes | 
1      | film festival | 
1      | Olimpiadas | 
1      | government debt | 
1      | Política económica | 
1      | boxing | 
1      | senior citizens | 
1      | cinema industry | 
1      | criminal | 
1      | disaster and accident | 
1      | telecommunication service | 
1      | engineering | 
1      | family planning | 
1      | award and prize | 
1      | Fotografía | 

### Mapping Categories

Let's say we want to assign all posts currently categorized with "music" to the category "Entretenimiento". We can do accomplish that with the following:

```sql
INSERT INTO wp_term_relationships (object_id, term_taxonomy_id, term_order)
SELECT posts.ID, taxonomy.term_taxonomy_id, 0
FROM
    (SELECT DISTINCT ID
     FROM tmp_irrelevant_post_categories
     WHERE Category = "music") AS posts,
    (SELECT wp_term_taxonomy.term_taxonomy_id AS term_taxonomy_id
     FROM wp_term_taxonomy
     JOIN wp_terms
         ON wp_terms.term_id = wp_term_taxonomy.term_id
     WHERE wp_term_taxonomy.taxonomy = "category"
         AND wp_terms.name = "Entretenimiento") AS taxonomy;
```