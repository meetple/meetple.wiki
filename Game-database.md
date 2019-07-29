All game meta data (description, image, ranking, etc) will be retrieved from Boardgamegeek API and pushed to MongoDB.

As the number of games is over 100k, which makes it very resource-consuming to keep everything up-to-date, we use the following strategy for data fetching.

## Top ranked games of each category
BBG has a [paginated page](https://boardgamegeek.com/browse/boardgame/page/1) to display ranked games. Same for all categories. We will fetch games as core data from page 1 to 10 of each category. Based on the page number, here is the breakdown of sync schedule.

|                | pg 1-2         | pg 3-4         | pg 5-6         | pg 7-8         | pg 9-10        |
|----------------|----------------|----------------|----------------|----------------|----------------|
| general        | Everyday 0:00  | Everyday 0:15  | Everyday 0:30  | Everyday 0:45  | Everyday 1:00  |
| strategygames  | Monday 2:00    | Monday 2:15    | Monday 2:30    | Monday 2:45    | Monday 3:00    |
| partygames     | Tuesday 2:00   | Tuesday 2:15   | Tuesday 2:30   | Tuesday 2:45   | Tuesday 3:00   |
| familygames    | Wednesday 2:00 | Wednesday 2:15 | Wednesday 2:30 | Wednesday 2:45 | Wednesday 3:00 |
| abstracts      | Thursday 2:00  | Thursday 2:15  | Thursday 2:30  | Thursday 2:45  | Thursday 3:00  |
| wargames       | Friday 2:00    | Friday 2:15    | Friday 2:30    | Friday 2:45    | Friday 3:00    |
| childrensgames | Saturday 2:00  | Saturday 2:15  | Saturday 2:30  | Saturday 2:45  | Saturday 3:00  |
| thematic       | Sunday 2:00    | Sunday 2:15    | Sunday 2:30    | Sunday 2:45    | Sunday 3:00    |

This plan ensures gamers can find out the latest data of popular games, meanwhile it still fits the free Algolia plan requirement and doesn't require high server load.

## Recent hot games
[BBG homepage](https://boardgamegeek.com) has a section to list the recent hot games (which have been frequently searched by users). It will be good to get data of these games as well because there will be a great number of new listings from buyers/sellers. But some of them are not in ranked section because they are still new to the community and market.

The Hotness section shows 50 games. We should sync them every day.