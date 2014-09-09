### User Count

To find the total number of users:

```sql
SELECT COUNT(*)
FROM wp_users;
```

This gives us **1721** users.

### Count of Users with Email Addresses

To find the total number of users with email addresses:

```sql
SELECT COUNT(*)
FROM wp_users
WHERE user_email <> '';
```

This gives us **1696** users. That is, there are only 25 users without email addresses.

### Authored Users, Post Count

To get a listing of users who have published articles along with how many articles they have published, we can use the following SQL query that outputs to `/tmp/wp_users.csv`:

```sql
SELECT count(*) as posts,
    wp_users.ID,
    wp_users.display_name,
    wp_users.user_email
FROM
    wp_posts
    JOIN wp_users
    ON wp_posts.post_author = wp_users.ID
WHERE wp_posts.post_status = 'publish'
GROUP BY wp_users.ID
ORDER BY posts DESC
INTO OUTFILE '/tmp/wp_users.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

The output shows there are 113 authors in all time:

posts | user_id | username | email
----- | ------- | -------- | -----
3831 | 22 | Agencia EFE | efe@efeservicios.com
3258 | 6 | Jose Luis Sanchez Pando | jlsanchez@vivelohoy.com
3133 | 3 | Gisela Orozco | gorozco@vivelohoy.com
2609 | 4 | Jaime Reyes | jreyes@vivelohoy.com
2339 | 11 | Octavio López | olopez@vivelohoy.com
2308 | 9 | Leticia Espinosa | lespinosa@tribune.com
1156 | 23 | AFP | afp@vivelohoy.com
743 | 12 | Víctor Pérez | vrperez@vivelohoy.com
696 | 5 | Gerardo Lopez | blake@blakevaz.com
584 | 18 | Agencia Reforma | agenciareforma@vivelohoy.com
529 | 53 | Reuters | reuters@vivelohoy.com
480 | 7 | Francisco Castro | fcastro@hoyllc.com
352 | 24 | Chicago Tribune | 
293 | 20 | Alejandro Yanún | aayanun@gmail.com
290 | 62 | Jeff Kelly Lowenstein | jkellylowenstein@vivelohoy.com
287 | 15 | Selene Rivera | srivera@hoyllc.com
242 | 44 | Agencias | 
225 | 10 | Tommy Calle | jcalle@hoyllc.com
160 | 48 | Diario Hoy | 
150 | 16 | Andrea Carrion | acarrion@hoyllc.com
128 | 77 | Catalina Maria Johnson | catalinamariajohnson@gmail.com
113 | 1 | vivelohoy | hola.vivelo.hoy@gmail.com
101 | 358 | Roger Tino Morales | rmorales@vivelohoy.com
99 | 232 | Carlos D. Corredor | cdcorredor@u.northwestern.edu
88 | 73 | Erick Morelos | morelos@wisc.edu
86 | 330 | Jaime Pitillas | jaipitillas@gmail.com
86 | 19 | Antonio Garcia | 
83 | 74 | Eduard Cauich | ecauich@hoyllc.com
81 | 45 | Sergio Burstein | sbursteinr@yahoo.com
68 | 43 | Los Angeles Times | 
66 | 8 | Jesse Linares | jlinares@hoyllc.com
66 | 13 | Mariano Correa | mcorrea@hoyllc.com
59 | 42 | Ricardo López Juárez | ricardo_loju@yahoo.com
53 | 112 | María Alejandra Rodríguez | mrodriguez10@luc.edu
44 | 2 | Fernando Díaz | fediaz@tribune.com
43 | 187 | Lorena Villa Parkman | lvparkman@u.northwestern.edu
39 | 707 | Gregory Pratt | gregoryroyalpratt@gmail.com
35 | 54 | Enrique Rodriguez | 
34 | 14 | Reynaldo Mena | rmena@hoyllc.com
31 | 17 | hoylosangeles | 
29 | 51 | Mariano Gielis | 
25 | 685 | The New York Times | nyt@vivelohoy.com
23 | 34 | EFE LOS ANGELES | promociones@vivelohoy.com
22 | 71 | Alejandro Benito | abenitophoto@gmail.com
21 | 407 | Rocio Robles | roro.0818@gmail.com
20 | 1534 | Luke Barber | LukeBarber@gmail.com
18 | 46 | Rodolfo Jimenez | rjimenez@vivelohoy.com
18 | 59 | Daniel Arreola | daniel.arreola@hoyllc.com
16 | 1173 | publish2 | scott.karp@publish2.com
13 | 1536 | Keith Daboll | KeithDaboll@gmail.com
12 | 1543 | Ezekiel Gomez | Ezekiel-Gomez@gmail.com
12 | 57 | Jacqueline Marrero | jamarrero@vivelohoy.com
12 | 1535 | Lance Holifield | LanceHolifield@gmail.com
10 | 357 | samueljvega | samueljvega@gmail.com
10 | 1040 | Eloy Bleifuss Prados | elbleifussprados@vassar.edu
9 | 87 | María de los Ángeles Martínez | mariangelesmartinez13@gmail.com
9 | 1537 | Casey Dudt-Multzet | CaseyDudt-Multzet@gmail.com
9 | 1542 | Ryan Fay | ryanfay@gmail.com
7 | 58 | Lorena Gonzalez | lggonzalez@vivelohoy.com
7 | 687 | Jorge Ramos | jorge.ramos@nytimes.com
7 | 60 | Carlos de los Cobos | ccobos@vivelohoy.com
7 | 1539 | Gaelan McQuison | GaelanMcQuiston@gmail.com
6 | 203 | Pepe Vargas | pvargas@latinoculturalcenter.org
6 | 156 | Elias Cepeda | reliascepeda@gmail.com
6 | 146 | Alejandro A. Riera | alejandroriera@sbcglobal.net
5 | 1541 | Jose Galvan | Jose-Galvan-1979@gmail.com
5 | 688 | azrahalilovic | azrahali@gmail.com
4 | 97 | Raul Dorantes | rdorantes@vivelohoy.com
4 | 50 | Raul Benoit | 
4 | 1473 | Bernat Coll | bernat.coll@gmail.com
4 | 63 | Eduardo Estala Rojas | eduardoestalarojas@gmail.com
4 | 49 | Notimex | 
4 | 88 | Rafael Prieto Zartha | rprieto@vivelohoy.com
4 | 992 | ProPublica | info@propublica.org
3 | 82 | Gerardo Cardenas | gcardenas@vivelohoy.com
3 | 182 | Tribune Media Services | tms@vivelohoy.com
3 | 230 | hoymarketing | hoymarketing@gmail.com
3 | 79 | Hard Rock Chick | hrc@hardrockchick.com
2 | 488 | Elio Leturia | eleturia@colum.edu
2 | 280 | Omar Robles | contact@paumestudio.biz
2 | 1538 | Eamon Anderson | EamonAnderson@gmail.com
2 | 1544 | Anthony Wilkerson | Anthony-Wilkerson@gmail.com
2 | 72 | Denis Jiménez | denjimen@gmail.com
2 | 93 | El Sentinel | elsentinel@vivelohoy.com
2 | 99 | admin | admin@vivelohoy.com
1 | 38 | Notimex LOS ANGELES | 
1 | 895 | Anthony Freud | mariachi.opera@lyricopera.org
1 | 30 | Por Carlos Sadovi CHICAGO TRIBUNECHICAGO | 
1 | 25 | Notimex WASHINGTON | 
1 | 78 | Mark Corece | mark@gozamos.com
1 | 39 | EFE MONTEVIDEO | 
1 | 90 | Spencer Irvine | sirvine@vivelohoy.com
1 | 32 | Notimex MAXICO | 
1 | 84 | Ray Suarez | rsuarez@vivelohoy.com
1 | 26 | Notimex LONDRES | 
1 | 33 | Agencias CIUDAD DE MAXICO | 
1 | 85 | Kristen Bruce | kbruce@vivelohoy.com
1 | 233 | Benjamin Ortiz | ben@benortiz.com
1 | 27 | Notimex LIMA | 
1 | 76 | Gozamos.com | abraham@gozamos.com
1 | 89 | Heriberto Quiroz | heriberto.quiroz@loop.colum.edu
1 | 86 | Janet Napolitano | jnapolitano@vivelohoy.com
1 | 835 | Karen Herrejón | karen.herrejon@loop.colum.edu
1 | 66 | sylviapuente | sylviapuente@vivelohoy.com
1 | 28 | Notimex EL VATICANO | 
1 | 52 | Joshua Hoyt | 
1 | 37 | Notimex DALLAS | 
1 | 240 | Carmen Rivera | carmenenchicago@gmail.com
1 | 67 | Barack Obama | barack@vivelohoy.com
1 | 29 | Agencia Reforma SANTIAGO CHILE | 
1 | 83 | Ericka Andersen | eandersen@vivelohoy.com
1 | 167 | ysanchez | yoani@vivelohoy.com
1 | 61 | Rey Emmanuel Andujar | remmanuel@vivelohoy.com

With 1721 total users and 113 of them being authors, this leaves 1608 users who are just subscribers. 22 of the 113 author user accounts have no email address, leaving 3 other users without email addresses. This means we have 1605 subscriber users with email addresses.