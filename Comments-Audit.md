### Count unique email addresses associated with comments

```sql
SELECT COUNT(DISTINCT comment_author_email) AS unique_emails
FROM wp_comments;
```

    +---------------+
    | unique_emails |
    +---------------+
    |          8559 |
    +---------------+

### Count commenters who are registered WordPress users

```sql
SELECT COUNT(DISTINCT user_id) AS users_who_comment
FROM wp_comments;
```

    +-------------------+
    | users_who_comment |
    +-------------------+
    |               544 |
    +-------------------+

### Count number of stories with comments on them

```sql
SELECT COUNT(DISTINCT comment_post_ID) AS stories_with_comments
FROM wp_comments;
```

    +-----------------------+
    | stories_with_comments |
    +-----------------------+
    |                  2789 |
    +-----------------------+

### All comment authors

```sql
SELECT comment_post_ID,
        user_id,
        comment_author,
        comment_author_email,
        comment_date
FROM wp_comments
INTO OUTFILE '/tmp/wp_comments.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n';    
```

https://docs.google.com/spreadsheets/d/1M_REv1S830RP4mLZyMRJ3oukw6qsSE-BEH1Y4PKCvHc/edit?usp=sharing

### Comment count by author (and last comment date)

```sql
SELECT comment_author_email,
        COUNT(*) AS comments,
        MAX(comment_date) AS last_comment_date
FROM wp_comments
GROUP BY comment_author_email
ORDER BY comments DESC
INTO OUTFILE '/tmp/wp_comments-counts.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

https://docs.google.com/spreadsheets/d/1_f1ecCSukwRc9S3lP-4UmszP4-xh8V1ScUFM7Je1AY0/edit?usp=sharing
