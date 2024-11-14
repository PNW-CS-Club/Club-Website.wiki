One of the primary focuses of this design is maintaining cost-effective operations.

Any constructive criticism or suggestions are welcome!

# Design logic

I designed the database assuming that we will use AWS s3 buckets to store the text data. If we use an alternative solution, it might be a good idea to change this design. 


![club_website_schema drawio](https://github.com/user-attachments/assets/af48b5e2-8532-4783-9539-93c6fcdff353)


It is costly (and slow) to read small string data from s3 buckets. I think we should store the title and author info in the database. It is a faster lookup.

When navigating the website, a user should see each blogs title and author. We should only perform a s3 lookup if the user clicks on the title. Once the blog/event text data has been requested, then we can render the text info on the webpage. This design strategy minimizes s3 read requests to only those needed, significantly reducing costs if users only read a subset of blogs or events.

Displaying the title and author information by fetching from the PostgreSQL database is quicker and cheaper compared to repetitive s3 access.

Using this strategy, scrolling through the blogs/events page will not trigger s3 reads.


# Schema Design Reasoning

### Users
I think it's best to use "username" instead of just the "password_hash" as the primary key of users, because I want to avoid errors occurring if/when a user forgets their password and changes it.

Using this strategy, usernames must be unique.

### Blogs
Blogs use "blog_id" to abstract the s3_pointer to an attribute, rather than part of the primary key. 

### Events
Practically identical to "blogs"



I abstracted the s_3 pointers to an attribute and created unique "id" primary keys to keep back-end logic simple and easy to manage.

If this was a bad idea, please let me know. I'd be glad to remove the "id" primary keys from the design and use the hashed passwords and s3 pointers as primary keys instead.