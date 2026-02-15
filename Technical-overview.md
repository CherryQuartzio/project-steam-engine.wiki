Welcome to this deep dive of how Project Steam Engine works in the background!

Our goal is to provide Steam game recommendations to users. In order to truly do this, we have to take into account of what the user's been playing as opposed to just relying on data from the storefront. This involved data collections from several different sources to then combine them into one list of results through a ranking system.

## Part 1: Database building

A DBMS provides a quicker way to retrieve data on a criteria when we have to generate the recommendation in real-time. Within a database, we have two tables: one for storing the store index (120000+ of entries) fetched from the Kaggle JSON file, and one for storing the user's library, in which we have to rely on the Steam Web API to obtain the user's library data.

The store table will feature all attributes as it is present on the original Kaggle data set. We will only chose some of the column when looking up records during the querying phase.

The user data table will primarily contain the game's AppID, playtime_forever, and playtime_2weeks attributes.

Once the database is ready, we are ready for the querying process, which all happens locally on the device.

## Part 2: User's input

The pre-query questionnaire on the main interface have 3 fields:
- Genres: Game genres assigned by the developer
- Player count: Any, single-player, multi-player
- Keywords: Certain words to lookout for within the storefront data set

When the user hits the query button, anything entered will be sent to the back-end via an HTTP get request, to which the remaining tasks are then handled there. Genres will be sent as an array of strings, while player count and keywords are plain string.

## Part 3: Initial filtering with SQL

At this point, you have:
- SQL table of games from the store front
- SQL table of games from the user's library with playtime stats
- Questionnaire entry.

All of these are all that we needed to do the ranking. Before we do that, it would be very costly to calculate the score for all 120000+ games within the data set, so we should filter out some first.

Because we give the user the option to specify the kinds of genres they want to play as well as the intended player count of the game, we can first filter out the data set to only keep games that fits the specified genres and player count. We can also filter out games for our user's operating system here. In code, the filtering can be done as a SQL query that would return an array that corresponds to the resulting relation. Below is an example of what it can look like:

```js
[
   {appID: 1, name: "Game 1", price: 20, longDesc: "Play as a rat", supportLinux: false, genres: ['Adventure']},
   {appID: 2, name: "Game 2", price: 10, longDesc: "World War II simulator", supportLinux: true, genres: ['Action']},
   {appID: 3, name: "Game 4", price: 20, longDesc: "Explore the silent hill of Japan", supportLinux: false, genres: ['RPG','Horror']}
]
```

## Part 4: Scoring on game details

This is the start to where we will take the preliminary table we have from the previous part and refine it further into a ranked list. We will score based on the attributes for each of those games and how it compares to our initial keywords entry.

1. Textual information are located within the long description as well as the list of tags associated with the game. This where we can compute the TF-IDF against the keywords from the user.
2. User ratings, positive and negative, are numeric values, which means that we can easily assign weights to reward higher positive rating and penalize higher negative ratings. The same can also apply to other available numeric ratings like from Metacritic.
3. Price is also numeric, where we can give a higher scoring to games that are cheaper than more expensive one. In addition, treat any games already in the user's library as 'free'.

## Part 5: Scoring against user's profile

Now, let's take the user context into view. We know that for each games available in the user's library we know the overall playtime as well as the playtime in the past two weeks.

Games with lesser two weeks playtime indicates that the user have not played it much lately, or it's been a while. We may want to recommend games that has not been recently played.

The overall playtime indicates how much the user has spent playing the game. For any games that has a high playtime, it could mean two things:
- Combined with high recent playtime means that the user has been playing the game a lot already, so it might not be helpful to recommend it to them
- If recent playtime is low, they might have already done playing the game, so recommendation would be a suggestion to revisit it.
For this reason, we would favor games with lower playtime more.

Similarly to the last part, we can use weights of a varying degree to affect the scoring. In this case, we would use a negative value to penalize higher playtime.

## Part 6: Reorganize and return

We combine the scores from the previous two parts into an overall score for the game. We then sort the final list by decreasing score and return it to the front end to be display.




