We used Node.js for our backend framework, and Express.js for our middleware. We set up API endpoints that the React app would communicate with for getting data from the database, and saving comments into the database. We also used these API endpoints for our Data Analyzer and Data Collector to communicate with. 

The "Routes" folder contains all of our API routes that we used to communicate between our Node server and our React App, our Data Collector, or our Data Analyzer. <br />
![image](https://user-images.githubusercontent.com/23727813/166103074-d70fee5f-e155-46f6-9832-c5c01dcdea53.png)

Below are links to each file that is important for the web application, the data analyzer, or the data collector. 
* [comments.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/routes/api/comment.js)
* [listing.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/routes/api/listing.js)
* [trending.js](https://github.com/tgwalker93/CryptoGremlins/blob/main/routes/api/trending.js)