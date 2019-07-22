All game meta data (description, image, ranking, etc) will be retrieved from Boardgamegeek API. Instead of storing data to core database, and managing a data pipeline to sync to Algolia (search engine), game data will be pushed to Algolia directly from BGG API.

As the number of games is over 100k, which makes it very resource-consuming to keep everything up-to-date, we use the following strategy for data fetching.

## Top ranked games
BBG has a [paginated page](https://boardgamegeek.com/browse/boardgame/page/1) to display ranked games. We will fetch games as core data from page 1 to 50, which will give us 5k games. Based on the page number, here is the breakdown of sync frequences.

* Page 1 (top 100 games): sync every day.
* Page 2 to 10: sync every week.
* Page 11 to 50: sync every month.

This plan ensures gamers can find out the latest data of popular games, meanwhile it still fits the free Algolia plan requirement and doesn't require high server load.

## Recent hot games
[BBG homepage](https://boardgamegeek.com) has a section to list the recent hot games (which have been frequently searched by users). It will be good to get data of these games as well because there will be a great number of new listings from buyers/sellers. But some of them are not in ranked section because they are still new to the community and market.

The Hotness section shows 50 games. We should sync them every day.