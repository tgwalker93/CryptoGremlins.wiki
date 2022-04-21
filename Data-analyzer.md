### Use Case
The system needed to highlight exciting or up and coming coins, which requires aggregate operations across all comments and coins in the database. This is too large of a job for an online api call, so we determined that an offline data analyzer should determine trending coins.

### Design
![image](https://user-images.githubusercontent.com/70919282/164360833-8973adb0-329c-4d5f-a611-75b243830f03.png)

### Algorithm
* Select the last 30 comments
* Count of comments by coin -> frequency map via hash table
* Delete all records from trending table
* Insert coin with the most comments into trending

### Trending endpoint
It reads from the trending table without worrying about when it was last updated and without doing any extra calculations.

### Links
* [Analyzer code](https://github.com/tgwalker93/CryptoGremlins/blob/main/dataanalyzer/analyzer.js)
* [Heroku Scheduler](https://dashboard.heroku.com/apps/crypto-gremlins/scheduler)
* [Trending endpoint](https://github.com/tgwalker93/CryptoGremlins/blob/main/routes/api/trending.js)
* [Trending DB Schema](https://github.com/tgwalker93/CryptoGremlins/blob/main/db/models/trending.js)