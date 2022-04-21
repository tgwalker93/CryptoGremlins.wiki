We used NewRelic for production monitoring that provides a variety of telemetry out of the box. 

### Setup
* We installed as a Heroku addon
* Installed into the project using npm install newrelic
* The line of code that makes NewRelic run is here https://github.com/tgwalker93/CryptoGremlins/blob/main/server.js#L8

### Dashboard
It provides a variety of helpful monitoring data
![image](https://user-images.githubusercontent.com/70919282/163502971-80597b63-2a3d-4f7b-acbf-024fd472997c.png)


### Key Data Points Tracked
* Error rates for http responses
* Throughput
* Web transaction latency
* Top slowest transactions

There's a ton of additional data points that can be configured with New Relic, but many of them cost additional money so we didn't more than what's above. 