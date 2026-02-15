Welcome to this deep dive of how Project Steam Engine works in the background!

Our goal is to provide Steam game recommendations to users. In order to truly do this, we have to take into account of what the user's been playing as opposed to just relying on data from the storefront. This involved data collections from several different sources to then combine them into one list of results through a ranking system.

## Part 1: Database building

A DBMS provides a quicker way to retrieve data on a criteria when we have to generate the recommendation in real-time. Within a database, we have two tables: one for storing the store index (120000+ of entries) fetched from the Kaggle JSON file, and one for storing the user's library, in which we have to rely on the Steam Web API to obtain the user's library data.



