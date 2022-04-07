# Project Description
[Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2557899)
### What is your project all about? 

There are so many cryptocurrencies that most people have no idea which are credible or worth buying. We are building a reviews website for cryptocurrencies that lets users review different coins. It also helps with portfolio planning by suggesting popular coins. Reviews could be fake, so the platform also removes spam reviews. It uses data from Coin Market Cap to know which coins exist and their basic metadata.

### What are you trying to achieve?

We want to have a simple, anonymous platform that lets users post reviews about cryptocurrencies. This will help small, credible coins gain traction and help people build their crypto portfolio in a safe and informed way.

### What technologies are you using?

We are using the MERN stack (MongoDB, Express, React, NodeJs) deployed to Heroku. The offline jobs are powered by Heroku Scheduler. Our main data source is the Coin Market Cap API.

### How are you deploying your system?

Our system is deployed to Heroku using a combination of Heroku for automated deployment and Github actions for CI build/test runs.

### What design decisions have you made?
* Use case for a Data Collector: ingesting the data offline to improve latency on the website
* Use case for the Data Analyzer: Suggest the coin with the most comments out of the last 30 comments.
* Use case for Event Collaboration: Kick off an offline job for spam detection after every n comments are added.
* Technology choice for offline jobs: went with Heroku Scheduler over alternatives such as a Cron job on a VM or using another cloud provider such as Cloud Scheduler on GCP.
