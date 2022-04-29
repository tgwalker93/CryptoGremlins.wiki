## Use Case
Our data collection entails hitting the [CoinMarketCap](https://coinmarketcap.com/api/) API to collect the data, and writing that data to our MongoDB database. Specifically, we are making a GET request for [Listing Latest](https://coinmarketcap.com/api/documentation/v1/#operation/getV1CryptocurrencyListingsLatest) which responds with a list of all the active cryptocurrencies that the API supports, and their most recent relevant financial statistics. Also, by default it returns the active coins sorted by market cap, which was helpful because we wanted to display the coins on our homepage sorted by market cap. Our data collector grabs only the following statistics for each coin, and sorts them into a [Mongoose](https://mongoosejs.com/docs/) schema which gets written to our MongoDB database.
- Cryptocurrency name
- Ticker
- Price (in USD)
- Market Cap
- Volume (last 24 hours)
- Circulating Supply
- Timestamp (when listing was updated) 

## Workflow
1) We use Heroku Scheduler to execute our data collection as an offline job every 10 minutes

<img width="1216" alt="Screen Shot 2022-04-28 at 6 29 41 PM" src="https://user-images.githubusercontent.com/46763302/165868325-0f1095df-89c4-4d18-8dbf-0485e83ea5d8.png">

2) Use [Axios](https://axios-http.com/docs/intro) to send GET request to the API.

3) The data collector parses the JSON response text to extract the desired stats for each coin, and formats the timestamp to be readable in Mountain Standard Time

4) Find each coin in our Listings database collection, and update with the new statistics

## Links

[Data Collector code](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_collector/src/collectData.js)

[API Request Function](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_collector/src/services/request.js)

[Unit Test](https://github.com/tgwalker93/CryptoGremlins/blob/main/data_collector/test/request.test.js)

[Listing Schema](https://github.com/tgwalker93/CryptoGremlins/blob/main/db/models/listing.js)